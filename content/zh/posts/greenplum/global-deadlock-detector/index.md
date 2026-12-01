+++
title = "Greenplum 全局死锁检测：从等待关系收集到死锁解除"
date = 2026-11-01T00:00:00+08:00
slug = "global-deadlock-detector"
summary = "沿 GDD 后台进程的执行路径，分析跨 segment 锁等待关系的收集、等待图删减和死锁解除。"
description = "基于 Greenplum 源码，梳理全局死锁检测中的 GXID、实边与虚边、异步采集以及受害者选择。"
tags = ["Greenplum", "PostgreSQL", "分布式事务", "死锁"]
categories = ["数据库系统", "计算机技术"]
weight = 2
draft = true
+++

本文是 [Greenplum 专题]({{< relref "/posts/greenplum" >}})的第二篇，沿着全局死锁检测进程的一轮执行，梳理锁等待关系如何从各个节点汇集到 QD，以及 GDD 如何判断和解除跨节点死锁。

[分布式快照]({{< relref "/posts/greenplum/distributed-snapshots" >}})讨论的是各节点如何使用统一的事务读取视图。全局死锁检测面对的是另一类问题：一个分布式事务在多个 segment 上执行，各节点分别看到的等待关系，需要按分布式事务身份组合起来，才能发现完整的等待环。

本文以基于 PostgreSQL 12 的 Greenplum 源码为例，主要涉及 `src/backend/utils/gdd` 和锁管理器中的实现。代码片段为便于说明经过摘录。

## 1. 从本地死锁到分布式死锁

先看两个事务更新同一张分布式表。假设 `id = 1` 位于 seg0，`id = 2` 位于 seg1：

```sql
-- 会话 A
BEGIN;
UPDATE t SET val = val + 1 WHERE id = 1;

-- 会话 B
BEGIN;
UPDATE t SET val = val + 1 WHERE id = 2;

-- 会话 B 在 seg0 等待 A
UPDATE t SET val = val + 1 WHERE id = 1;

-- 会话 A 在 seg1 等待 B
UPDATE t SET val = val + 1 WHERE id = 2;
```

两个会话先分别修改一行，再请求对方已经修改的行。更新未提交的元组时，等待者需要等待持有该行修改的事务结束。各节点看到的关系如下：

```mermaid
flowchart LR
    subgraph S0["seg0"]
        B0["事务 B"] -->|"等待 id = 1"| A0["事务 A"]
    end
    subgraph S1["seg1"]
        A1["事务 A"] -->|"等待 id = 2"| B1["事务 B"]
    end
    S0 --> G["按 GXID 汇总：A → B → A"]
    S1 --> G
```

每个 segment 上都只有一条等待边；将同一个分布式事务在不同节点上的身份对应起来后，就得到 `A → B → A`。PostgreSQL 本地死锁检测器可以处理本节点的等待环，GDD 则负责汇集节点间的等待关系。上述场景可以对应源码中的 `src/test/isolation2/sql/gdd/dist-deadlock-01.sql`。

## 2. GDD 的总体流程

GDD 是 QD 上的后台进程。启用后，它连接到公共访问数据库，按配置周期执行检测：

```text
GlobalDeadLockDetectorMain()
  → GlobalDeadLockDetectorLoop()
      → 开始本轮事务
      → doDeadLockCheck()
          → buildWaitGraph()       收集等待边并建立图
          → GddCtxReduce()         反复删减边和顶点
          → breakDeadLock()        选择并取消事务
      → 提交或中止本轮事务
      → 等待下一轮
```

后台进程启动规则检查 `Gp_role == GP_ROLE_DISPATCH` 和 `gp_enable_global_deadlock_detector`。检测过程发生错误时，当前轮记录错误并中止内部事务，后台循环之后仍可继续执行。

| 配置项 | 当前源码默认值 | 作用 |
| --- | --- | --- |
| `gp_enable_global_deadlock_detector` | `off` | 控制是否启用 GDD，属于 `PGC_POSTMASTER` 参数。 |
| `gp_global_deadlock_detector_period` | 120 秒 | 检测周期，最小为 5 秒，属于 `PGC_SIGHUP` 参数。 |

检测周期控制后台进程检查的间隔。实际解除还需要完成等待关系收集、图计算和取消处理。

### 一轮检测的事务和内存上下文

GDD 后台进程的循环本身长期运行，每轮检测则有独立的事务和内存生命周期：

```text
TopMemoryContext
  └─ GddContext                     后台进程启动时创建
       └─ 本轮构造的图、边和附加数据

一轮开始
  → StartTransactionCommand()
  → doDeadLockCheck()
      → 切换到 GddContext
      → GddCtxNew() / buildWaitGraph() / GddCtxReduce()
      → 检测到剩余边时，记录图并处理
      → 切回原内存上下文，重置 GddContext
  → 成功：CommitTransactionCommand()
  → 失败：AbortCurrentTransaction()
  → WaitLatch() 等待周期、配置重载或 postmaster 退出
```

`doDeadLockCheck()` 使用 `PG_TRY/PG_CATCH` 收集本轮错误，并在结束时重置 `GddContext`。因此，上一轮的等待图不会作为下一轮的输入：下一轮重新读取锁状态，按当时仍然有效的 GXID 建图。`SIGHUP` 会唤醒进程并重新读取配置，`gp_global_deadlock_detector_period` 决定后续等待时间。

## 3. 等待图的顶点和边

GDD 使用等待图描述事务之间的依赖：

- **顶点**：一个分布式事务，以 GXID 标识。同一个 GXID 在不同 segment 的局部图中可以有各自的顶点。
- **边 `A → B`**：事务 A 在某个节点等待事务 B 持有的冲突锁。
- **局部图**：一个节点上的顶点和等待边。
- **全局入度、出度**：同一 GXID 在所有局部图上的入边、出边数量之和。

实现中，`GddCtx` 保存各 segment 的 `GddGraph` 和按 GXID 汇总的 `GddStat`；`GddVert` 保存局部入边、出边，并关联该事务的全局统计。加入或删除一条边时，局部边表和全局度数一起更新。这样，检测器可以按节点处理局部关系，同时依据全局度数判断事务整体的等待状态。

### 局部顶点如何共享全局统计

假设采集到两条边：

```text
seg0: GXID 20 → GXID 10
seg1: GXID 10 → GXID 20
```

GDD 中有两个 `GddGraph`，每个图分别保存本节点出现的事务顶点。不同局部图中代表 GXID 10 的顶点，关联到同一个全局 `GddStat`；GXID 20 也有自己的全局统计。结构关系可以理解为：

```text
GddCtx
  ├─ graphs
  │    ├─ seg0:  vert(20) ──> vert(10)
  │    └─ seg1:  vert(10) ──> vert(20)
  ├─ globals
  │    ├─ GXID 10: indeg = 1, outdeg = 1
  │    └─ GXID 20: indeg = 1, outdeg = 1
  └─ topstat: 图中总入边数 = 总出边数 = 2
```

在 `GddCtxAddEdge()` 中，`gddGraphMakeEdge()` 取得局部顶点并创建边；`gddCtxGetGlobalStat()` 找到对应 GXID 的统计；`gddEdgeLink()` 更新入边、出边链表及度数。删边时 `gddEdgeUnlink()` 反向更新这些计数。`GddCtxEmpty()` 根据总边数是否为零判断图是否为空。

这里的“全局”是将同一 GXID 的局部度数汇总，并保留边所属的 segment。第三条删减规则需要知道边位于哪个节点，因此局部图是算法判断的一部分。

### 实边和虚边

GDD 根据锁能否在事务结束前释放，将边分为两类：

| 类型 | 含义 | 例子 |
| --- | --- | --- |
| 实边（solid） | 按检测模型，持有者结束事务之前，导致等待的锁保持不变。 | transaction ID 锁。 |
| 虚边（dotted） | 持有者在当前节点继续执行时，导致等待的锁可能提前释放。 | tuple 锁等短期持有的锁。 |

这一区分与分布式执行有关：事务 B 在 seg1 等待，并不代表它在 seg0 的执行也被同一个等待阻塞。seg0 上的 B 可能完成局部工作，释放一把短期锁。检测时需要按边的生命周期处理这种情况。

锁快照通过 `holdTillEndXact` 提供分类信息。transaction ID 锁默认设置该标记；relation 锁可以在以 `NoLock` 关闭 relation、保留锁到事务结束等路径中设置标记；其他锁类型按虚边处理。相关实现位于 `storage/lmgr/lock.c`、`access/common/relation.c` 和 `utils/gdd/gddfuncs.c`。

## 4. 收集各节点的等待关系

`buildWaitGraph()` 通过 SPI 执行：

```sql
SELECT * FROM gp_dist_wait_status();
```

该函数在 QD 上执行时，先向 segment dispatch 同一个函数，再调用 `GetLockStatusData()` 收集 QD 自身的锁状态。各节点分别根据锁快照生成等待关系，QD 将结果合并返回。

```text
GDD backend
  → SPI_execute("select * from gp_dist_wait_status()")
      → QD dispatch 到各 segment
          → segment: GetLockStatusData()，匹配本地等待边
      → QD: GetLockStatusData()，匹配本地等待边
      → 返回 QD 和各 segment 的结果
```

函数结果包括 `segid`、等待者和持有者的 GXID、`holdTillEndXact`、双方 PID 和 session ID，以及等待锁的模式与类型。QD 的 segment ID 为 `-1`。

### 从锁快照匹配等待边

`gp_dist_wait_status()` 对锁快照中的等待记录和持有记录进行匹配。主要条件为：

1. 一条记录正在等待，另一条记录已经持有锁；
2. 两条记录属于不同进程，锁方法和 lock tag 相同；
3. 等待者请求的锁模式与持有者的锁模式冲突。

每一对匹配产生一条边。一个等待者可能同时与多个持有者冲突，例如多个事务持有共享锁，而另一个事务请求排他锁，此时会生成多条指向不同持有者的边。实现使用 `CheckWaitLockModeConflictHoldMask()` 检查锁模式冲突。

### 锁状态中如何取得 GXID

锁管理器中的 `LockInstanceData` 将锁标识、持有模式、等待模式和进程身份放在同一条快照记录中。Greenplum 在其中提供 `distribXid`，供等待关系跨节点关联：

```text
GetLockStatusData()
  ├─ 扫描各 backend 的 fast-path relation 锁
  └─ 扫描共享锁表中的 PROCLOCK
       ├─ locktag / holdMask / waitLockMode
       ├─ pid / mppSessionId
       ├─ holdTillEndXact
       └─ distribXid
            ├─ QD: allTmGxact[pgprocno].gxid
            └─ QE: proc->localDistribXactData.distribXid
```

QD 通过共享的 `TMGXACT` 取得事务身份；QE 使用进程中记录的分布式事务身份。这样，seg0 的等待进程和 seg1 上属于同一分布式事务的进程，即使 PID 和本地 XID 不同，也能以 GXID 对应到同一个全局顶点。

`GetLockStatusData()` 在读取共享锁表时按顺序持有各锁分区的共享锁，复制完成后释放；fast-path 信息按 backend 分别读取。代码说明，可能发生冲突的锁会进入主锁表，因此等待关系的匹配以其中复制出的锁状态为基础。

### 一条结果从锁记录变成等待边

假设 seg0 的锁快照中有两条针对同一 transaction ID lock tag 的记录：

| 记录 | GXID | 持有模式 | 等待模式 |
| --- | --- | --- | --- |
| 事务 A 的 QE | 10 | `ExclusiveLock` | 无 |
| 事务 B 的 QE | 20 | 无 | `ShareLock` |

`gp_dist_wait_status()` 在嵌套遍历时把 B 作为等待者、A 作为持有者：两条记录的 lock tag 相同，B 请求的 `ShareLock` 与 A 已持有的 `ExclusiveLock` 冲突，于是返回 `segid=0, waiter_dxid=20, holder_dxid=10`。transaction ID 锁标记为持有至事务结束，所以该边为实边。这里的锁对象是用于等待事务结束的 transaction ID 锁；它与 SQL 语句操作的行属于不同层面的对象。

`gp_dist_wait_status()` 的当前匹配过程遍历快照记录对，生成的是等待者与已授予冲突锁持有者之间的边。阅读具体结果时，可以用 `waiter_locktype` 和 `waiter_lockmode` 查看导致该边的锁类型和请求模式。

### 按 GXID 建图

收集完成后，`buildWaitGraph()` 调用 `ListAllGxid()`，在 `ProcArrayLock` 共享锁保护下遍历 QD 的进程数组，从 `allTmGxact` 收集有效 GXID。等待边两端的 GXID 都在集合中时，才调用：

```c
GddCtxAddEdge(ctx, segid, waiter_xid, holder_xid, solidedge);
```

这个过程以 segment ID 找到局部图，以 GXID 找到局部顶点和全局统计，再将边链接到等待者的出边表、持有者的入边表。

## 5. 异步采集与事务有效性

Segment 不会在同一时刻完成采集。一条边被读取之后，相关事务可能继续执行甚至结束。因此，GDD 使用下面的顺序建立本轮检测所需的信息：

```text
各 segment 采集锁等待关系
  → QD 采集自身锁等待关系
    → QD 收集当前有效 GXID
      → 过滤失效事务关联的边，建立等待图
```

源码设计利用两类边的不同性质处理异步采集：实边按事务结束前持续存在建模；虚边可能随着局部执行推进而消失，因而需要在图删减时进一步处理。QD 在各 segment 之后采集本地锁信息，随后获取有效 GXID，过滤掉采集后已经失效的事务关联边。这种时序与边的生命周期如何配合，下面通过事务结束和局部图删减分别分析。

这里的锁状态采集是检测器使用的一组局部观测；它与[分布式快照]({{< relref "/posts/greenplum/distributed-snapshots" >}})中用于 MVCC 可见性判断的快照属于不同用途。

### 为什么要在采集之后检查 GXID

设 seg0 在时刻 `t0` 返回一条实边 `B → A`，而 QD 在更晚时刻 `t1` 收集 GXID：

```text
t0: seg0 看到 B 等待 A
    ... 各节点继续执行 ...
t1: QD 扫描当前有效 GXID
```

如果 `t1` 时 A 已经结束，A 的 GXID 不在集合中，`buildWaitGraph()` 就丢弃这条旧边。如果 A 的 GXID 仍有效，则这条边可以按照实边“持有至事务结束”的模型继续参与判断。虚边可能在持有者仍然有效时发生变化，因此还需要第 6 节中的局部删边规则。

对删减后局部出度为 0 的顶点，留下的局部入边只能是实边；基于这些事务在 QD 上仍有效，以及实边随事务持续的假设，源码 README 将可靠性沿等待依赖向前推导。这是 GDD 利用局部一致采集、边类型和事务身份来处理跨节点时间差的设计思路。源码实际是在建图时对所有候选边的两端执行有效性过滤，然后进行删减。

## 6. 如何删减等待图

`GddCtxReduce()` 反复遍历各局部图，直到一轮没有删除任何边。核心规则实现在 `gddVertReduce()`：

| 规则 | 操作 | 含义 |
| --- | --- | --- |
| 全局出度为 0 | 删除该顶点关联的边 | 事务整体没有等待其他事务，可以继续改变状态。 |
| 全局入度为 0 | 删除该顶点关联的边 | 没有事务等待它，它不构成等待环的必要部分。 |
| 局部出度为 0 | 删除该节点上指向该顶点的虚入边 | 持有者在该节点可以继续推进，短期锁可能释放。 |

删除边会同步更新相关顶点的度数，因此一个顶点的删减可能使其他顶点满足条件，需要多轮迭代。

### 例一：实边构成的死锁

回到开头两个事务的例子：

```text
seg0: B ──实边──> A
seg1: A ──实边──> B
```

A、B 的全局入度和出度均为 1。虽然 A 在 seg0、B 在 seg1 的局部出度分别为 0，指向它们的都是实边，第三条规则不会删除这些边。迭代结束后图中仍有边，检测器进入死锁解除流程。

### 例二：虚边可以随局部执行消失

考虑下面的关系：

```text
seg0: A ──虚边──> B
seg1: B ──实边──> A
```

B 在 seg1 等待 A，但 B 在 seg0 的局部出度为 0。根据第三条规则，seg0 上指向 B 的虚边可能随着 B 的局部执行而消失，因此先删除 `A → B`。此时 A 的全局出度变为 0，再删除 `B → A`，最终图为空。

如果把边类型全部忽略，两个例子都会形成有向环；边类型和局部出度让检测器可以区分事务结束前持续的依赖与可能提前消失的依赖。

### 例三：逐步删减一张包含虚边的图

下面的例子沿用源码 README 的等待关系。实线箭头表示实边，虚线箭头表示虚边：

```text
seg0: B ──实边──> A

seg1: B ──实边──> C
      A ──虚边──> B
      D ──实边──> B
```

初始的全局度数为：

| 事务 | 全局入度 | 全局出度 | 对应关系 |
| --- | ---: | ---: | --- |
| A | 1 | 1 | B 等待 A；A 等待 B。 |
| B | 2 | 2 | A、D 等待 B；B 等待 A、C。 |
| C | 1 | 0 | B 等待 C；C 没有等待边。 |
| D | 0 | 1 | D 等待 B；没有事务等待 D。 |

一种合法的删减顺序如下，实际遍历顺序可以不同：

1. C 的全局出度为 0，删除 `B → C`。
2. D 的全局入度为 0，删除 `D → B`。
3. 此时 B 在 seg1 的局部出度为 0，删除 seg1 上指向 B 的虚边 `A → B`。
4. A 的全局出度变为 0，删除 `B → A`。
5. 所有边已删除，图为空。

这个例子展示了局部等待关系如何影响全局度数，再影响其他节点上的后续删减。GDD 判定的是本轮图中是否还存在无法按规则消除的等待依赖。

源码中的 `src/test/isolation2/sql/gdd/non-lock-105.sql` 给出了一个进一步的执行过程：事务 C 尚未结束时，A 在 seg1 对 B 的 tuple 锁等待是虚边；C 退出后，A 的等待关系转为对 B 的 transaction ID 锁等待，跨 seg0 和 seg1 形成实边等待环。该测试将“暂时存在环形依赖”和“等待关系变化后形成死锁”放在同一条时间线上。

## 7. 选择受害者并解除死锁

删减后若图中仍有边，`doDeadLockCheck()` 记录剩余图，并调用 `breakDeadLock()`。受害者的选择过程在 `GddCtxBreakDeadLock()`：

```text
剩余图非空
  → 选择剩余顶点中 GXID 最大的事务
  → 从各局部图中删除该事务及其关联边
  → 再次删减图
  → 如果图仍非空，继续选择事务
```

源码将 GXID 最大的顶点作为较年轻的事务。这里先在内存中的图上模拟删除，并生成待取消事务列表；之后 `breakDeadLock()` 对每个 GXID 调用 `GetPidByGxid()` 查找 QD 进程，再调用 `pg_cancel_backend_msg()` 发送取消请求。

用户侧可能看到：

```text
ERROR: canceling statement due to user request: "cancelled by global deadlock detector"
```

被取消的语句进入正常的错误处理和事务清理流程，释放锁后，其他等待事务可以继续。一次检测中如果模拟删除一个事务后仍有剩余依赖，GDD 可能选择多个事务。

### 从 GXID 到客户端可见的错误

以剩余图只有 `GXID 10 ↔ GXID 20` 为例，选择和取消分为两段：

```text
图计算阶段
  选择 GXID 20
  → 在 GddCtx 中移除 GXID 20 的局部顶点和边
  → 再次 Reduce，图为空
  → 返回待取消列表 [20]

实际取消阶段
  GetPidByGxid(20)
  → 在 QD 的 procArray / allTmGxact 中查找对应 PID
  → pg_cancel_backend_msg(pid, "cancelled by global deadlock detector")
  → QD 处理取消并沿正常错误路径清理本次执行
```

图中移除顶点是计算选择结果；它本身只是修改 GDD 的内存数据。实际解除等待依赖于向 QD 进程发送取消请求，以及随后执行的错误处理和锁释放。GDD 日志会记录检测到的最终图和选择的 GXID、Coordinator PID，可以用来关联客户端错误与后台检测结果。

多个环同时存在时，代码在图上反复选择、删除、重新删减，直到图为空，再遍历取消列表发送请求。这个策略选择的是当前剩余图中最大的 GXID，计算过程关注让剩余图清空。

## 8. 与本地死锁检测及锁升级的关系

### 本地等待进程如何发起检测

当 backend 在本地锁管理器中请求锁、发现锁暂时无法授予时，它进入 `ProcSleep()` 的等待队列。等待达到 `deadlock_timeout` 后，本地进程执行死锁检查：

```text
请求本地锁，进入 ProcSleep()
  → deadlock_timeout 到期
  → CheckDeadLock()
  → DeadLockCheck(MyProc)
      → 从当前进程出发检查本实例的等待关系
      → 需要时尝试调整可重排的锁等待队列
  → 如果确认无法通过队列调整解除死锁
      → 当前等待进程报告 deadlock detected
```

本地检查的入口是等待锁的进程，分析的数据是该实例锁管理器中的进程和锁队列。GDD 则是 QD 的独立后台进程，按 `gp_global_deadlock_detector_period` 唤醒，通过 GXID 将多个实例的等待关系组合起来。两者的触发时机和可见范围不同：

| | 本地死锁检测 | GDD |
| --- | --- | --- |
| 发起者 | 等待锁的 backend | QD 上的 GDD 后台进程 |
| 触发时机 | 锁等待达到 `deadlock_timeout` | 后台进程按配置周期检查 |
| 检查范围 | 当前实例的锁和等待队列 | QD 与 segment 上采集到的分布式事务等待关系 |
| 解除方式 | 可行时调整等待队列；否则报告死锁错误 | 在剩余图中选择 GXID，向对应 QD 发送语句取消请求 |

同一个死锁如果完整发生在一个实例上，两种检测都可能发现它，先完成的一方会先触发处理。对于开头的例子，seg0 只看到 `B → A`，seg1 只看到 `A → B`，每个实例单独检查都缺少另一条边；GDD 汇总后才能处理完整的等待环。

### GDD 为什么影响 UPDATE/DELETE 的表锁

Greenplum 的 `CdbTryOpenTable()` 为部分 UPDATE/DELETE 目标表选择 QD 上的表锁。其关键分支可以概括为：

```text
请求 RowExclusiveLock，且位于 QD、目标为普通用户表
  ├─ GDD 关闭
  │    → 用 ExclusiveLock 打开目标表
  │
  └─ GDD 开启
       → 先用 RowExclusiveLock 打开目标表
       ├─ heap：保留 RowExclusiveLock
       └─ AO/AOCO：关闭后以 ExclusiveLock 重新打开
```

两个 `RowExclusiveLock` 可以共存，因此启用 GDD 后，同一 heap 表上的并发 UPDATE/DELETE 可以继续向 segment 执行，在实际修改的行上发生冲突时再等待。若两个事务以相反顺序等待不同 segment 上的行，就可能出现第一节的全局死锁，交由 GDD 处理。

GDD 关闭时，上述代码路径使用的 `ExclusiveLock` 会使同一目标表上的相关更新操作更早在 QD 上串行化，避免这些操作同时进入 segment 形成示例中的跨节点等待环。AO/AOCO 表在这条路径上仍使用升级后的锁：源码说明其 segment 端不支持并发 UPDATE/DELETE。该分支的条件还包括请求锁模式、运行角色和目标表类型，具体 SQL 的加锁结果由实际执行路径决定。

## 9. 一次检测：从两行更新到一个事务被取消

将前面各部分串成一次完整执行。假设分布式事务 A 的 GXID 是 10，B 的 GXID 是 20，两个 GXID 在检测期间保持有效。两行数据的位置和修改顺序是：

| 时刻 | 事务 A，GXID 10 | 事务 B，GXID 20 |
| --- | --- | --- |
| ① | 修改 seg0 上 `id = 1` | 修改 seg1 上 `id = 2` |
| ② | 保持事务未结束 | 请求修改 `id = 1`，在 seg0 等待 A |
| ③ | 请求修改 `id = 2`，在 seg1 等待 B | 继续等待 A |

### ① 节点上的锁等待

两条更新命令分别到达行所在的 segment。每个事务已经修改的行仍属于未结束事务，另一事务更新该行时需要等待原事务结束。假设此时观察到的两条边均为 transaction ID 锁等待：

```text
seg0                                      seg1
  A 已修改 id = 1                           B 已修改 id = 2
  B 请求修改 id = 1                         A 请求修改 id = 2
  B 的 QE 等待 A 的 transaction ID 锁       A 的 QE 等待 B 的 transaction ID 锁

  GXID 20 ──实边──> GXID 10               GXID 10 ──实边──> GXID 20
```

这些锁属于各自实例上的锁管理器；两端的 GXID 将不同 QE 对应到各自的分布式事务。

### ② GDD 取得等待状态并过滤

下一轮 GDD 调用 `gp_dist_wait_status()`，派发到 segment 收集锁快照，再收集 QD 本地锁状态。只展示与本例有关的列，结果可表示为：

| segid | waiter_dxid | holder_dxid | holdTillEndXact | waiter_locktype |
| ---: | ---: | ---: | --- | --- |
| 0 | 20 | 10 | true | transactionid |
| 1 | 10 | 20 | true | transactionid |

随后 `ListAllGxid()` 扫描 QD 事务状态。假设返回集合中包含 `10` 和 `20`，两条边都通过有效性检查。`buildWaitGraph()` 把它们分别加入 seg0、seg1 的局部图，并将对应事务的全局度数累加为：

| GXID | 全局入度 | 全局出度 |
| ---: | ---: | ---: |
| 10 | 1 | 1 |
| 20 | 1 | 1 |

### ③ 删减图并选择受害者

`GddCtxReduce()` 遍历局部顶点：两个事务的全局入度和出度都不为 0，无法按前两条规则删除。seg0 中 GXID 10 的局部出度为 0，seg1 中 GXID 20 的局部出度为 0；但各自的入边都是实边，第三条规则也不会删除它们。

一轮遍历没有删掉边，删减结束，图仍有两条边。`GddCtxBreakDeadLock()` 选择剩余图中最大的 GXID 20，先从自己的内存图中移除 GXID 20 和两条关联边。再次删减后图为空，返回待取消列表 `[20]`。

### ④ QD 收到取消并清理事务

GDD 用 `GetPidByGxid(20)` 找到事务 B 对应的 QD backend，向它发送带有 `cancelled by global deadlock detector` 消息的取消请求。QD 在处理取消时报告错误并开始清理；分布式执行的相关 QE 随错误处理退出等待，事务回滚释放其锁。事务 A 等待的 B 的 transaction ID 锁释放后，A 的更新可以继续。

对于显式事务块，客户端收到错误后还需要按事务状态执行 `ROLLBACK` 等后续处理。GDD 选取和发送的是取消请求；锁的释放发生在对应执行和事务的错误清理过程中。整个过程里，下一轮 GDD 会重新采集状态，检查剩余等待关系。
