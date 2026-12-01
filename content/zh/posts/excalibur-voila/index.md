+++
title = "[译文] Excalibur：基于 VOILA 的自适应细粒度 JIT 编译查询执行虚拟机"
date = 2026-12-01T00:00:00+08:00
slug = "excalibur-voila"
summary = "Excalibur 论文的中文译文，涵盖 VOILA 虚拟机、细粒度 JIT 编译、自适应查询执行与实验。"
tags = ["Excalibur", "VOILA", "查询执行", "JIT", "向量化执行"]
categories = ["数据库系统", "计算机技术"]
draft = false
+++

{{< katex >}}

Tim Gubner（CWI，tim.gubner@cwi.nl）和 Peter Boncz（CWI，boncz@cwi.nl）

## 摘要

近年来，硬件在功能和性能上都日益多样化。这给复杂软件带来了难题，数据库系统尤其如此。要达到一流性能，就需要利用硬件特性，但我们并不完全知道哪些执行方式在当前机器上表现最好，对未来机器就更难判断。为众多硬件平台分别定制查询执行方法，会显著增加数据库软件的复杂度，也会带来一个难以用静态代价模型稳健解决的物理查询优化问题。

本文提出一种新的查询执行架构来解决这些问题。它基于灵活的领域专用语言 VOILA，可以从同一套代码生成数千种执行变体。虚拟机（VM）作为抽象层隐藏物理执行细节，使系统能在单条查询内部以细粒度透明切换执行策略。我们展示了如何用规则描述候选策略的搜索空间，并介绍了能够限制自适应 JIT 代码生成与编译开销的高效搜索方法。

虚拟机以完全向量化的方式启动每条查询，随后用按不同执行变体编译的代码片段，自适应地替换整个查询流水线或其中一部分。虚拟机一边探索搜索空间，一边利用已找到的最佳策略，将自适应查询执行建模为多臂老虎机（MAB）问题。我们的原型 Excalibur 相对开源系统最高达到 28 倍的速度，相对先进系统 Umbra 最高达到 1.8 倍。在特定查询上，Excalibur 相对静态执行变体最高达到 2 倍的速度。

**PVLDB 引用格式。** Tim Gubner and Peter Boncz. Excalibur: A Virtual Machine for Adaptive Fine-grained JIT-Compiled Query Execution based on VOILA. PVLDB, 16(4): 829–841, 2022. [DOI 10.14778/3574245.3574266](https://doi.org/10.14778/3574245.3574266)

**PVLDB 工件可用性。** 源代码、数据及其他相关工件已公开。[Excalibur 工件仓库](https://github.com/t1mm3/db_excalibur)

**原文版权与出版声明。** 本作品采用 Creative Commons BY-NC-ND 4.0 国际许可协议。超出许可范围的使用须通过 info@vldb.org 取得许可。版权归权利人或作者所有，出版权授予 VLDB Endowment。Proceedings of the VLDB Endowment，第 16 卷第 4 期，ISSN 2150-8097。[许可原文](https://creativecommons.org/licenses/by-nc-nd/4.0/)

## 1 引言

分析查询性能是推动数据科学应用增长的重要因素，但软件很快就会遇到重大挑战。其中一个趋势是 CPU 性能提升放缓。摩尔定律和 Dennard 缩放接近极限，提高时钟频率、增加核心数量、加宽 CPU 指令发射宽度等传统性能提升手段逐渐失去空间。为此，硬件迅速走向多样化。计算机架构师试图通过专用化提高性能，通常面向游戏、视频处理和深度学习等高速增长的应用，SQL 系统未必在其中。计算市场的分化加快了硬件异构化。一边是以移动设备为重心的消费级硬件，另一边是开始自研专用服务器硬件的超大型云厂商，而标准化的本地部署服务器市场的重要性正在迅速下降。具体而言，统治数十年的 x86 CPU 面临 ARM 各变体及 RISC-V 等新选择的挑战，同时还出现了面向持久内存、SIMD、加密、压缩和网络通信的专用硬件扩展。对数据库软件来说，硬件碎片化既给优化带来困难，也增加了维护难度。我们此前已经表明，在不同硬件上占优的分析查询引擎设计风格也不同 [21]。那么，如何构建能适应未来硬件的数据库系统？数据库系统是最复杂的软件系统之一，开发通常需要投入多年人力。试图针对不断多样化的硬件逐一优化，会显著扩大代码规模，长远来看会形成技术债，损害系统的稳健性和可维护性。

为应对这一挑战，我们提出了 VOILA [20]。它引入一种领域专用语言（DSL）来描述关系算子，并能据此生成数千种执行变体。这种 DSL 的核心是从逻辑上描述要对数据执行的操作及其数据结构布局，同时尽量让操作彼此独立，为操作顺序和执行方式留下选择空间。如何从数千种可能性中为查询计划选择最佳执行变体，是 [20] 留下的问题，也是本文的主题。传统做法是为 VOILA 建立详细的物理代价模型，把选择最佳变体视为物理查询优化问题，在查询开始前静态求解。然而，我们发现变体的性能随硬件变化很大 [21]，这种做法需要为每种现有硬件建立专门的模型，也很难适应未来硬件。因此我们采取微自适应方法 [42]。它利用了 VOILA 程序生成的所有变体共享数据结构这一关键属性。执行中可以随时切换变体，作用范围可以是整条查询、一条流水线，甚至流水线中的一个片段。

本文介绍自适应查询执行引擎 Excalibur。它以 VOILA 虚拟机为核心，自动生成执行变体，并根据观测到的性能利用其中最快的变体。观测性能由查询、硬件、数据分布和并发工作负载共同决定。

**贡献。** 我们提出一种新的分析引擎架构，具备以下特性。

1. 使用高层 DSL VOILA [20]，在同一套代码中灵活组合向量化、数据中心式（data-centric）等执行变体。VOILA 生成的各变体共享状态和数据结构，因此查询执行到一半也能无缝切换。
2. 用虚拟机架构将自适应机制融入 JIT 编译系统。同一查询可以组合多种执行变体，JIT 编译片段的粒度可以是一条流水线或其中一部分。系统在运行时探索和利用这些组合，我们称其为执行策略。
3. 用变更规则定义执行策略的搜索空间，以启发式搜索、蒙特卡洛树搜索（MCTS）等高效策略稀疏探索这个空间，限制需要编译和测试的代码片段数量，并将问题建模为多臂老虎机（MAB）问题 [32]。

**文章结构。** 下一节简要介绍背景概念。第 3 节说明 Excalibur 的查询执行机制。第 4 节介绍两种基本代码生成变体，即向量化 [12] 和数据中心式 [40]，Excalibur 可以将它们混合成执行策略。第 5 节介绍微自适应执行，第 6 节讨论探索大型设计空间的多种策略，第 7 节给出实验评估，最后讨论相关工作并总结。

## 2 背景

本节介绍领域专用语言 VOILA、多臂老虎机问题和置信上界算法。

**VOILA。** Excalibur 构建于领域专用语言 VOILA [20] 之上。VOILA 的算子描述显式暴露数据并行性，从而能够生成 SIMD 化代码或采用向量化执行。不同后端可用 VOILA 生成风格迥异的代码和查询执行范式。我们已经证明，VOILA 的代码生成框架覆盖了很大的设计空间 [20]。

**多臂老虎机（MAB）。** 实际中，我们经常面对多个选项，只有通过运行时在线学习才能判断哪个最好。我们可以探索，即尝试新选项或重试旧选项，也可以利用，即使用迄今找到的最佳选项。这常常被抽象成 MAB 问题。可以把它想成一排老虎机，目标是通过选择最有利的一台获得尽可能高的回报。首先需要观察所有机器的回报分布，这属于探索。对分布有足够把握后，就可以拉动最有利机器的摇杆获取回报，这属于利用。目标是使遗憾值尽可能低，最好次线性增长。遗憾值是相对最优选择产生的损失。

**置信上界（UCB）。** 置信上界算法 UCB [6] 是能最优求解 MAB 的一种算法。这种方法简洁有效，具有次线性遗憾。对每个臂 <span class="math">&#92;(i&#92;)</span> 定义评分 <span class="math">&#92;(ucb_i(T)&#92;)</span>。在时间步 <span class="math">&#92;(T&#92;)</span>（算法调用次数）总是选择评分最高的臂，即 <span class="math">&#92;(&#92;operatorname{argmax}_i ucb_i(T)&#92;)</span>。令 <span class="math">&#92;(N_i&#92;)</span> 为臂 <span class="math">&#92;(i&#92;)</span> 已收集的样本数，<span class="math">&#92;(X_i&#92;)</span> 为经验平均回报，<span class="math">&#92;(c&#92;)</span> 为独立常数。评分定义如下。

<div class="math">
$$
ucb_i(T)=
\begin{cases}
\infty, &amp; N_i=0,\\
X_i+c\sqrt{\dfrac{\log(T)}{N_i}}, &amp; \text{其他情况}.
\end{cases}
\tag{1}
$$
</div>

## 3 Excalibur

Excalibur 是一个旨在让查询执行更灵活、更动态的系统原型[^1]。它能在查询运行时尝试并利用多种不同的执行变体。下面结合图 1 介绍系统架构。

![图 1 Excalibur 架构](figures/Figure_1.png)

**图 1.** Excalibur 架构。Excalibur 分多层生成代码，并能根据运行时反馈进行自适应再优化。它可以复用已经编译的片段，从而避免完整编译与重新编译。

[^1]: 源代码和脚本见 [Excalibur 工件仓库](https://github.com/t1mm3/db_excalibur)。

执行查询时，Excalibur 接收查询计划和用于扫描所涉基表的 reader。随后，它将计划转换成自己的低层计划表示（Low-Level Plan）。查询在低层计划中被拆成多条流水线，如图中的 Pipeline 1 和 Pipeline 2，每条流水线内部是一条简单的算子链。这些算子以流水方式执行，以尽量缩小中间结果。接着，计划算子被展开为 VOILA 代码，图中以 Pipeline 1 为例。系统从 VOILA 程序生成可以高效解释执行的字节码，也生成字节码调用所需的代码片段。若这些片段已存在于缓存中，便可省去编译。代码生成完成后，流水线以向量化迭代器的方式解释执行。调用算子的 `next()` 方法会返回一批元组，通常为 1024 条。在 `next()` 方法内部，字节码解释器按字节码调用编译好的代码片段。

系统可以在处理一定数量的元组或消耗一定数量的 CPU 周期后暂停流水线。控制器负责驱动算子链顶端的算子，并通过截断扫描来暂停执行，此时 `get_morsel()` 返回 0 条元组。借此可以修改当前执行变体，对应图 1 中的 Trigger Adaptation。预算 <span class="math">&#92;(&#92;beta&#92;)</span> 决定 Excalibur 是探索设计空间的新点（新变体），还是利用已经探索过的点。预算充足时探索新变体，否则运行迄今发现的最佳变体。触发自适应调整后，系统将相关变更应用于 VOILA 字节码，随后恢复流水线。比如，要切换到数据中心式执行，可以把所有算子内联到顶层算子中，将其编译为单个代码片段，再重新配置顶层算子的字节码，同时停用其他算子。

### 3.1 执行模型

Excalibur 使用两层关系算子。一层是 `HashJoin` 等高层算子，另一层是低层算子，描述 `HashJoin` 等高层算子必须执行哪些操作。

高层算子主要是逻辑构造。它拥有低层算子共享的状态，尤其是数据结构，并提供进度估算等后文所需的高层功能。

低层算子指定相应高层算子的物理实现。每个低层算子都采用向量化 Volcano 模型，即带 `next()` 方法的迭代器。该方法返回多条元组，存放在列式向量数组中。我们的低层算子与 LOLEPOPs [37] 有一定相似性，但有别于 DB2 BLU [43] 或 Starburst [23]。具体而言，我们将连接进一步拆成子算子。

在由 `JoinBuild` 构建哈希表后，系统按顺序执行 `JoinProbe`、`JoinCheck` 和 `JoinGather`，以此实现哈希连接。这种结构便于今后扩展连接，例如可将 `JoinProbe` 换成采用完美哈希的实现 [7, 11, 19]。低层算子是物理查询执行的基本单位。算子可以是白盒的，即用 VOILA 表达，也可以是黑盒的。黑盒算子允许集成尚无 VOILA 表示的算子，例如物化查询结果的 `Output`。白盒算子暴露 VOILA 代码，因而可以编译执行，也可以采用解释与编译的混合方式。

Excalibur 中几乎所有关系算子都是用 VOILA 实现的白盒算子。两个显著的黑盒例外是生成查询结果的 `Output`，以及在内侧关系物化后构建连接哈希表的 `JoinBuild`。后者类似于使用共享哈希表的 morsel 驱动并行哈希连接 [35]。Excalibur 是解释执行 VOILA 计划的虚拟机，同时能够利用 VOILA 的灵活性。

### 3.2 解释执行

Excalibur 用按块拉取的迭代器执行查询计划，即向量化执行 [12]。VOILA 程序始终可以表示为一系列向量化原语，这为其提供了一种低延迟、高效率的解释执行起点。

**向量化字节码。** VOILA 代码会被转换成易于高效解释执行的字节码。字节码编码了执行向量化 VOILA 代码所需的辅助操作，VOILA 代码本身则主要封装在代码片段内。系统通过 `CompiledFragment` 调用 VOILA 片段。表 1 列出了所支持的指令。

![表 1 字节码指令](figures/Table_1.png)

**表 1.** 字节码指令。部分指令仅用于改善性能，以星号（*）标注。

| 字节码指令 | 说明 |
| --- | --- |
| `GotoCond` | 条件值等于指定常量时跳转到指定指令行 |
| `GotoUncond` | 无条件跳转到指定指令行 |
| `EndOfFlow` | 发出数据流结束信号 |
| `End` | 结束程序 |
| `Copy` | 复制值或向量 |
| `Emit` | 从算子返回元组 |
| `ScanPos` | 为读取表分配位置 |
| `ScanCol` | 从 `ScanPos` 指定的位置读取列数据块 |
| `SelNum` | 将表内位置转换成谓词 |
| `WritePos` | 为写入表分配位置 |
| `CompiledFragment` | 调用编译好的 VOILA 片段 |
| `BucketInsert*` | 复杂 VOILA 操作 |
| `SelUnion*` | 复杂 VOILA 操作 |

**生成字节码。** 生成字节码时，系统找出需要编译的代码片段。这可以是两列相加等原子操作，也可以是收集多列连接探测结果等复杂片段。对每个片段，系统生成对应的 `CompiledFragment` 指令并触发编译。

### 3.3 编译为向量化原语

VOILA 片段使用广泛用于构建编译器的 LLVM 框架 [33] 编译成机器码。尤其对短查询而言，10–100 ms 的编译开销相当可观。

**缓存。** 缓存常用片段通常可以省去编译。对只含一两个 VOILA 操作等简单片段，这种方法尤其有效，因为小片段常可复用。复用可以发生在同一条流水线内、同一条查询内，或者不同查询之间。缓存机制实质上近似向量化执行，因为只含一个操作的简单缓存片段就相当于向量化原语，同时仍然可以使用专门生成的复杂片段。

**并行编译。** 除了通过缓存缩短编译时间，代码片段还允许并行编译，甚至一条流水线内也是如此。每个片段都是独立的 VOILA 代码，由外围的字节码串联起来。因此各片段能够独立编译，从而实现编译并行化。

**编译向量化原语。** 生成的向量化原语是处理一块块列式数据的函数。数据中心式编译也可以纳入向量化模型，例如 HyPer 使用 morsel [35]，即由解压 DataBlock 的向量化扫描算子 [31] 提供的、类似向量的表数据块。

清单 1 展示了基本函数模板。它遍历输入谓词，即系统中始终存在的选择向量，并逐值求值 VOILA 代码。这个通用模板还支持以下变体。

**清单 1.** 一个经 JIT 编译的向量化原语，计算 <span class="math">&#92;(-x&#92;)</span> 和 <span class="math">&#92;(x&#92;times y&#92;)</span>。只有使用选择向量的标量路径是必需的，可省略其他路径以缩短编译时间。

```cpp
void jit_1(PrimArg* arg) {
    int i = 0;
    // 反序列化输入与输出
    int* sel = arg->sources[0]->first;
    int num = arg->sources[0]->num;
    long* in_val1 = arg->sources[1]->first;
    long* in_val2 = arg->sources[2]->first;
    long* out_val1 = arg->sinks[0]->first;
    long* out_val2 = arg->sinks[1]->first;

    if (ignore_selvector(sel, num, true, 2*64, 2)) { // 可选
        // 可选的循环展开
        for (; i+16<num; i+=16) { /* ... */ }
        for (; i<num; i++) {
            out_val1[i] = -in_val1[i];
            out_val2[i] = in_val1[i]*in_val2[i];
        }
    } else { // 使用选择向量，必需
        // 可选的循环展开
        for (; i+16<num; i+=16) { /* ... */ }
        for (; i<num; i++) {
            out_val1[sel[i]] = -in_val1[sel[i]];
            out_val2[sel[i]] = in_val1[sel[i]]*in_val2[sel[i]];
        }
    }
}
```

- 可以选择忽略谓词。对可能报错的操作等情形，这种做法并不总是可行，但它可以提高 SIMD 性能 [19]。如清单 2 所示，只需快速检查选择向量的密度即可作出选择。
- 可以对重要代码路径展开循环。具体做法是拆成一个每次处理 <span class="math">&#92;(N&#92;)</span> 个值的展开循环（例如使用 SIMD 时可取 16）和一个处理余数的循环。
- 可以给代码加注解，启用或禁用 SIMD 化，或者指定不同 SIMD 宽度。例如在某些处理器上选择 AVX2 而非 AVX-512，以防止降频 [2, 30]。

**清单 2.** 决定是否忽略选择向量。对没有筛掉任何元组的稠密谓词，如果 VOILA 节点的平均位数超过一定阈值，就忽略选择向量。

```cpp
bool ignore_selvector(int* sel, int& num, bool can_full_eval,
                      double sum_bits, double num_nodes) {
    if (!num && !can_full_eval) return false;
    double score = sum_bits / num_nodes / SCORE_DIVISOR;
    double min_size = (scope * VECTOR_SIZE) / (score + 1.0);
    return num > min_size;
}
```

后文会将这个模板扩展到向量化执行、数据中心式执行等具体变体。这些变体的性能很难预判，所以 Excalibur 在查询运行时动态选择最佳变体。

### 3.4 代码缓存

基本思路是为代码片段生成指纹，并在缓存中查找其指纹。对这种缓存来说，发生更新时的查找性能很重要。因此，系统采用异步淘汰机制，查找时无须获取写锁存器。

**异步淘汰。** 独立的异步流程负责清除缓存中超额的片段。这样查找时只需原子地更新引用计数和最近更新时间戳，仅用共享锁存器即可防止并发更新。

**淘汰。** 清理操作会定期触发，每次将最近最少使用的 <span class="math">&#92;(N&#92;)</span> 个片段标记为可淘汰。下次触发淘汰时，可以安全地清除这期间始终没有被访问的片段。

**调整 <span class="math">&#92;(N&#92;)</span>。** 通常希望缓存大小稳定在不超过 <span class="math">&#92;(T&#92;)</span> 个片段，同时为新片段预留一定余量，例如 10%。令 <span class="math">&#92;(F&#92;)</span> 为当前缓存中的片段数。为保持在边界以内，原文给出的淘汰数为 <span class="math">&#92;(T-F&#92;)</span>。不过，淘汰流程无法保证能清除 <span class="math">&#92;(N=T-F&#92;)</span> 个片段，因为这期间有时间差，有些片段可能已被更新或使用。因此，系统测量实际清除的片段数并计算淘汰率。如果 <span class="math">&#92;(X&#92;)</span> 个候选片段中实际淘汰了 <span class="math">&#92;(Y&#92;)</span> 个，下轮就按 <span class="math">&#92;(X/Y&#92;)</span> 的比例增加淘汰候选数。

**每个片段的内存占用。** 理想情况下，所有代码片段都能缓存，从而免除 JIT 开销。实际上需要确定能缓存多少片段，也就是每个片段占用多少内存。

各个代码片段可以并行编译，因此 LLVM 要求每个片段独占 `LLVMContext` 和 `TargetMachine` 实例，后者抽象了硬件相关细节。这样每个片段的内存占用约为 400 kB，即使简单片段的机器码只需约 1 kB。额外开销来自仅在编译时使用的 LLVM 对象，因此编译完成后就可以安全释放。LLVM 的设计没有直接支持这种用法，需要提供自定义内存管理器来保存编译后的机器码。编译后释放 LLVM 编译设施，仅保留由自定义内存管理器持有的机器码。这样单个片段的占用降至约 10 kB，是朴素实现的约四十分之一。目前 1 GB 的代码缓存约能容纳 10 万个片段。

多个片段共享内存页还可以进一步减少占用。要以可移植的方式实现共享并不容易，因为需要分配物理页，修改页标志（先设为可写，再清除可写标志并设为可执行），处理并行编译片段的并发问题，并找到满足 CPU 要求的内存布局。

## 4 代码生成变体

Excalibur 的通用查询执行机制支持差异很大的执行变体。选择查询的最佳变体缺少明确准则，只有大致的经验法则 [21]。变体性能取决于当前环境，包括所用硬件、使用的核心数等，因此无法事先选定最佳变体。我们提供多种执行范式，在运行时自适应地选出最佳变体。下面介绍两种变体：类似于向量化执行 [12] 的原子片段，以及类似于数据中心式编译 [40] 的融合语句。

### 4.1 原子片段（向量化执行）

基本变体也是回退变体，只编译最小的不可分割片段。对 VOILA 算子而言，这些原子片段是 `add`、`bucket_lookup` 和 `seltrue` 等基本操作。值得注意的是，编译原子片段得到的基本上就是向量化执行，非常接近 MonetDB/X100 [12]。MonetDB/X100 后来演变成 Vectorwise，再后来成为 Vector。这种方法会生成大量可并行编译、可能复用的小片段，也继承了向量化执行的高效内存访问，并且很适合进行微自适应优化 [19, 42]，例如忽略选择向量进行全量求值。它是默认的基本变体，短查询或其他变体性能更差时会使用它。

**复杂操作的专用实现。** VOILA 有两种复杂操作。`bucket_insert` 在哈希表中分配新桶，操作可能失败。`selunion` 对两个谓词做逻辑或，在向量化模型中即拼接两个选择向量。我们为这两种操作提供了专用的硬编码实现。

### 4.2 融合语句（数据中心式执行）

数据中心式编译 [40] 是复合原语（或融合表达式）的一个极端，它把整条流水线内联到同一个函数。对采用黑盒算子的静态引擎而言，通常无法跨越算子边界，也就无法这样内联。在 Excalibur 中，算子可以是带有单一静态实现的硬编码黑盒，例如交付查询结果的 `Output`，也可以是产生 VOILA 代码的白盒，其代码能够分析、修改与内联。对性能影响最大的算子，如连接、分组、过滤和投影，都是可内联的白盒算子。遇到黑盒算子时，内联过程就会断开，形成多个片段。之后便可以从内联后的 VOILA 代码生成数据中心式代码 [20]。

## 5 微自适应执行

我们以向量化执行作为基本变体。在查询执行过程中，系统生成其他变体并观察是否带来性能改善。需要选择的既有执行变体，也有应用粒度，即把变体用于计划的哪些部分。两者的组合称为执行策略。

**探索与利用。** 执行中有两件事要做：探索，即找出尽可能好的执行策略，以及利用，即使用已找到的最佳策略来缩短运行时间。要改进运行时间，就必须花费 CPU 周期去尝试一些可能效果不佳的策略，成败没有保证，因此探索带有风险。同时，我们希望学到好的策略，并尽可能多地使用它们。这类问题通常建模为多臂老虎机（MAB）问题。

朴素的 MAB 做法是至少把所有策略试一遍，再利用其中最好的策略。可能的策略集合非常大，尤其因为查询分片与执行变体的每种组合都会被展开成搜索空间中的一个独立点，也就是 MAB 形式化定义中的一个动作[^2]。为限制需要编译和测试的备选代码片段数量，我们重点研究如何稀疏地搜索设计空间，然后利用找到的最佳点。

[^2]: 另一种建模方式是使用组合式 MAB，不展开动作组合，并假设组合的表现等于各部分表现之和。这一方法能力很强，可以学习最短路径或排序等。求解方法通常需要一个 oracle 来预测最好的动作 [32]，而我们无法事先获得这样的信息。一个值得注意的方法是 Follow-the-Perturbed-Leader 算法 [32]，它引入了额外且复杂的调参项，例如需要为扰动选取合适的分布，通过加入随机噪声来平衡探索与利用。

### 5.1 自适应执行的约束

假设我们想缩短某个查询片段的运行时间，有一种方法能把它的时间降到四分之一，即加速比 <span class="math">&#92;(s=4&#92;)</span>。但如果这个片段只占整个查询运行时间的 50%（<span class="math">&#92;(f=0.5&#92;)</span>），预期的整体加速比就会降到只有 1.6。如果查询执行到一半才找到更快的片段，即进度 <span class="math">&#92;(&#92;phi=0.5&#92;)</span>，最终加速比还会进一步下降。下面，我们尝试找出最适合微自适应优化的条件，以指导 Excalibur 的选择。

**Amdahl 定律。** 我们使用 Amdahl 定律 [3] 对自适应选择的影响建模。通常，Amdahl 定律用于计算包含串行部分的可并行计算的加速比。这里，我们把原本视作可并行的部分按给定倍数加速。

先针对进度 <span class="math">&#92;(&#92;phi&#92;)</span> 应用 Amdahl 定律，得到 <span class="math">&#92;(S=(&#92;phi+(1-&#92;phi)/y)^{-1}&#92;)</span>，其中 <span class="math">&#92;(y&#92;)</span> 是在进度 <span class="math">&#92;(&#92;phi&#92;)</span> 处获得的加速比。再对改进的查询占比 <span class="math">&#92;(f&#92;)</span> 运用 Amdahl 定律，得到 <span class="math">&#92;(y=(1-f+f/s)^{-1}&#92;)</span>。合并两式可得

<div class="math">
$$
S = \frac{1}{\phi+(1-\phi)\left(1-f+\frac{f}{s}\right)}.
\tag{2}
$$
</div>

由式（2）可知，理想情况下，应当尽早作出好的决策，并让它覆盖流水线的较大部分。

**探索的限度。** Raducanu 等人 [42] 提出了以固定间隔探索的方法。这种方法的问题在于，即使查询即将结束，它也仍会寻找更好的备选方案。由于找到得太晚，备选方案的潜在收益已无法显著改善整体性能。

为了缓解这个问题，我们设定了探索预算（查询运行时间的 30%）。设定预算有两个主要好处。一是让大部分探索以贪心方式集中在流水线开始时完成，二是限制探索过多带来的负面影响。因此，自适应执行成了一种有利的非对称选择，损失有限，收益没有上限。

执行查询时，系统通过跟踪数据源来估算当前流水线的进度。根据当前进度和达到该进度所花的时间，估算用于探索的绝对预算，单位为 CPU 周期[^3]。绝对预算为 <span class="math">&#92;(B=(t+&#92;frac{&#92;phi}{t}(1-&#92;phi))&#92;beta&#92;)</span>，其中相对预算 <span class="math">&#92;(&#92;beta&#92;)</span> 通常取 0.3，即查询时间的 30%，<span class="math">&#92;(t&#92;)</span> 为时间，进度 <span class="math">&#92;(p&#92;in[0,1]&#92;)</span>。

[^3]: Kohn 等人 [29] 和 Gubner [17] 曾使用这些估算方法。

如果探索及编译超过预算，就取消探索并返还剩余预算。若查询减速，即开始以次优方式运行，预算就会增加，从而提供更多探索机会。此外，进度超过 40% 后，系统停止生成新策略，因为此后的改进预计难以带来显著的整体净收益。

**其他应用。** 式（2）有很多用处，例如分析将工作卸载到加速器的收益。如果某操作占查询运行时间的 40%，加速器从查询开始就将该操作提速到原来的 10 倍，那么整体加速比最高也只有约 1.5。其他条件不变，即使加速器能将该操作提速到原来的 100 倍，整体加速比最高也只有约 1.7。

### 5.2 利用

探索预算耗尽或搜索空间已全部探索完毕后，自适应框架改为利用迄今找到的最佳点。系统选择代价最低的点，代价以每个输入元组所耗费的 CPU 周期数衡量。利用期间仍持续更新性能指标。如果当前最佳点的性能变差，系统仍可重试已经生成的策略。

### 5.3 设计空间的编码

Excalibur 可以在不同执行策略间切换，即将不同变体应用于不同片段。每个执行策略是设计空间中的一个点。本节介绍如何对这些点编码。

**变更序列。** 设计空间中的一个点定义为一串通过规则生成的变更。目前，变更节点可修改计划、修改局部配置、对片段做 JIT 编译或指定执行变体。表 2 列出了具体节点。变更还可以带参数。尤其是 `flavorMod`，它分别为向量化原语使用和不使用选择向量的两条路径指定循环展开因子与 SIMD 宽度。它还可以启用谓词化执行，所用方法可以是 Crotty 等人 [13] 描述的技术，也可以是条件移动指令（`cmov`）。

![表 2 变更节点](figures/Table_2.png)

**表 2.** 变更节点。一个由这些节点组成的序列可以描述设计空间中的一个具体点。

| 变更 | 说明 |
| --- | --- |
| `JitFragm(begin, end, flavorMod)` | 编译 `begin` 至 `end` 之间的片段，应用指定的 `flavorMod` |
| `SetScope(begin, end, flavorMod)` | 为 `begin` 至 `end` 之间的语句和表达式设置 `flavorMod` |
| `Inline()` | 内联所有 VOILA 算子 |
| `SetDefault(flavorMod)` | 为整条流水线设置默认的 `flavorMod` |
| `SetConf(vectorSize, fullEval)` | 设置向量大小和全量求值的各个阈值 |
| `BloomFilter(op)` | 在算子 `op` 启用布隆过滤器 [10, 22] |
| `SwapOps(a, b)` | 交换算子 `a` 和 `b` |

例如，可以组合 `SwapOps` 和 `JitFragm`。`SwapOps` 先修改计划，`JitFragm` 随后对某个片段做 JIT 编译。若用 `JitFragm` 选中整条流水线，就能表示完全数据中心式执行。

**基于规则生成。** 探索期间，系统通过扩展已有序列或扩展空序列来产生变更序列。表 3 展示了 Excalibur 目前使用的规则模板。实际运行时，我们用常见的执行变体和配置参数值对规则模板进行实例化。基于规则生成有两个好处：规则易于扩展，也可以把规则应用于已有变更序列来逐步扩展设计空间。随着规则数日益增多，如果规则彼此不互斥，设计空间就会呈指数增长。表 3 的规则经过筛选，以在不过度扩大设计空间的前提下提供一套最小的实用优化。受编译时间和代码缓存空间开销所限，仍不适合将这个庞大的空间全部物化。

![表 3 变更序列生成规则](figures/Table_3.png)

**表 3.** 规则用于生成与扩展变更序列。

| 规则 | 说明 |
| --- | --- |
| `JitBiggestFragment(flavorMod, reqInline)` | 使用 `flavorMod` 对最大的片段进行 JIT 编译。若 `reqInline` 为真，先引入 `Inline` |
| `ReorderFilterBySel` | 修改计划，按选择率重排过滤算子 |
| `BloomFilterMostSelJoin` | 在选择性最强的哈希连接中引入 `BloomFilter` |
| `SetScopeFlavor(flavorMod)` | 找到代价最高的作用域并引入 `SetScope` |
| `SetScopeFlavorSel(flavorMod)` | 类似 `SetScopeFlavor`，但作用域须包含 VOILA 的 `SelTrue`、`SelFalse` |
| `SetScopeFlavorMem(flavorMod)` | 类似 `SetScopeFlavor`，但作用域须包含 VOILA 的 `BucketLookup`、`BucketNext`、`BucketScatter`、`BucketGather` |
| `SetDefaultFlavor(flavorMod)` | 尚未设置相应的 `flavorMod` 时引入 `SetDefault` |
| `SetConfig(vectorSize, fullEval, scoreDiv, simdOpts)` | 尚未设置相应配置时引入 `SetConf` |

因此，如何探索这个空间十分重要。

## 6 探索策略

本节介绍多种探索策略，从简单的随机搜索，到使用硬编码启发式规则的爬山搜索，再到蒙特卡洛树搜索（MCTS）。

### 6.1 随机探索（rand）

可以随机选择设计空间中的点，理由很充分：随机搜索相对容易实现，能够覆盖整个空间，而且能提供较好的覆盖效果 [15]。但空间极大时，随机探索很容易在其中迷失，无法集中探索值得关注的子空间。要完全探索可能耗时极长，而短查询的预算只够运行有限数量的策略。

### 6.2 硬编码启发式策略（heur）

直观的做法是尝试数据库架构师认为较好的选择。它进一步假定，变更序列更短的简单选择更好，类似于奥卡姆剃刀。我们按顺序应用和尝试以下规则。

1. 按选择率从低到高重排过滤算子。
2. 为选择性强的连接引入布隆过滤器。
3. 按启发式规则对片段做 JIT 编译。
   - 遇到 `SelTrue` 或 `SelFalse`，且 <span class="math">&#92;(5&#92;%&lt;&#92;sigma&lt;95&#92;%&#92;)</span> 时，片段不可跨过该操作。
   - 遇到内存访问，且每元组周期数（Cyc/Tup）大于 <span class="math">&#92;(N_1&#92;)</span> 时，片段不可跨过该操作。
4. 尝试完全数据中心式执行。
5. 尝试不同的向量大小。
6. 结束探索，转入利用。

按顺序运用这些规则迭代改进执行策略，会反映规则制定者的偏好，并可能忽略搜索空间的大片区域。加入新的生成规则时，还必须扩展并重新评估这套启发式方法，这项维护工作会反复耗费时间。其他策略，即随机搜索和接下来介绍的蒙特卡洛树搜索，无须硬编码决策，因此较少受制定者偏好的影响，也无须为这些决策做维护。

### 6.3 蒙特卡洛树搜索（MCTS）

重新思考如何探索大型空间时，可以类比国际象棋、围棋等复杂游戏中的人工智能。AI 作下一步决策时，通常先建立一棵状态树或搜索树，表示未来几步玩家所有可能的选择。对于国际象棋这类复杂游戏，这样的树很快就会变得极其庞大，其规模随步数指数增长。蒙特卡洛树搜索（MCTS）[44] 是一种相对较新的方法，AlphaGo 就结合使用了 MCTS 和神经网络。

通用 MCTS 以随机化方式搜索一棵树。它从探索其中一部分开始，时间充足时最终会探索整棵树。MCTS 反复执行以下四个阶段，通常达到时间限制后停止。

1. **选择。** 按给定策略选出一个节点。
2. **模拟。** 从选中的节点到叶子节点，模拟多条路径。
3. **节点扩展。** 扩展选中的节点。
4. **反向传播。** 将模拟所得信息沿路径传回根节点。

选择阶段极大地影响大树中的哪些区域会被探索。理想情况下，应优先探索最重要的区域。假设有一种回报度量，就可以先访问回报最高的区域，即进行利用，同时需要留出机会进行风险较高的探索。根据回报度量平衡探索和利用，是典型的 MAB 问题。各个臂对应子节点，可以用置信上界算法 UCB（式（1））最优求解。

**将 UCB 应用于树（UCT）。** 对树，特别是对 MCTS，有一种 UCB 变体叫 UCT [28]。在某个时点，令 <span class="math">&#92;(X_i&#92;)</span> 为子节点 <span class="math">&#92;(i&#92;)</span> 的经验平均回报，<span class="math">&#92;(c&#92;)</span> 为常数，<span class="math">&#92;(t&#92;)</span> 为父节点迄今收集的样本数，<span class="math">&#92;(s&#92;)</span> 为当前节点迄今收集的样本数。评分如下。

<div class="math">
$$
uct_i = X_i+c\sqrt{\frac{t}{s}}.
$$
</div>

选择阶段计算每个候选子节点的评分，再选出得分最高的子节点。重复这一过程直到找到叶子。反向传播时，要更新选定节点及其到根的路径上所有节点的回报和样本数。

**应用于执行策略探索。** 将 MCTS 用于高效探索设计空间相对直接。每个变更节点都对应 MCTS 中的一个节点。我们调整了模拟和节点扩展两步。模拟阶段执行树中路径所对应的变更序列，并收集运行时统计数据。扩展阶段将生成规则应用于现有节点。MCTS 对我们有两大好处。第一，除非探索预算极大，MCTS 几乎从不评估整个搜索空间，而会集中探索有潜力的子空间。这对探索大型空间尤为重要。第二，如果同一条流水线多次执行，新一轮可以扩展已有的树，从而实现学习。尤其在冷启动时，树中还没有有用的信息，许多 UCT 评分都是最高可能值 <span class="math">&#92;(&#92;infty&#92;)</span>。下面，我们用启发式方法处理 UCT 评分相同的情形，进一步改进遍历搜索空间的顺序。

**跨分支传播信息。** 假设我们已经掌握了一些信息，例如知道在这套硬件上，整条流水线采用数据中心式执行效果很好，但这些信息位于选择阶段尚未遍历的另一条分支上。这样，我们就得重新发现数据中心式执行的好处。为减少重新发现好选择的成本，我们记录所有变更的回报和样本数。树的不同分支上可以有多个节点编码同一个变更，节点也可以编码变更序列。这样就能把猜测问题建模为 MAB，此时各个臂对应变更及变更序列。使用 UCB 把搜索引向置信度最高的方向。实践中，这种做法效果不错，因为靠近根的树的第一层很可能已经覆盖大部分可能的决策。

**最大距离。** 如果才刚开始建树，还没有上述信息，就要尽量远离已经探索过的节点或节点簇。因此，给定同一父节点下已探索过的一组子节点，下一步优先探索与它们差异最大的点。给定距离函数 <span class="math">&#92;(d&#92;)</span>，我们把节点 <span class="math">&#92;(x&#92;)</span> 和 <span class="math">&#92;(y&#92;)</span> 的相似度定义为 <span class="math">&#92;(1-d(x,y)&#92;)</span>。用 <span class="math">&#92;(d&#92;)</span> 选出与已探索节点距离最大的节点，以打破平局。若这样的节点有多个，则从中随机选择。

**Gower 距离。** 决策链即变更序列是较复杂的对象，包含表示类别的整数、表示数值的整数，以及这些整数的列表。因此，我们使用能处理复杂对象的 Gower 距离 [16]。它定义为各分量 <span class="math">&#92;(K&#92;)</span> 上距离的算术平均。

<div class="math">
$$
d(x,y)=\frac{1}{|K|}\sum_{k\in K}d'(x,y,k).
\tag{3}
$$
</div>

各分量按类型采用略有不同的公式 <span class="math">&#92;(d&#39;&#92;)</span>。这里只介绍数值型分量 <span class="math">&#92;(d&#39;_q&#92;)</span> 与分类型分量 <span class="math">&#92;(d&#39;_c&#92;)</span>。其他类型也有定义，但此处用不到。

对数值型分量 <span class="math">&#92;(k&#92;)</span>，设其取值范围的宽度为 <span class="math">&#92;(r_k&#92;)</span>，定义

<div class="math">
$$
d'_q(x,y,k):=\frac{|x_k-y_k|}{r_k}.
$$
</div>

对分类型分量 <span class="math">&#92;(k&#92;)</span>，定义

<div class="math">
$$
d'_c(x,y,k):=
\begin{cases}
1,&amp;x_k\ne y_k,\\
0,&amp;\text{其他情况}.
\end{cases}
$$
</div>

由于只需度量树中兄弟节点间的距离，可以直接用式（3）计算两个节点 <span class="math">&#92;(x&#92;)</span> 和 <span class="math">&#92;(y&#92;)</span> 之间的距离。要找到距离最大的节点，需要计算所有兄弟节点之间的两两距离。兄弟节点过多时，计算距离可能代价很高。我们创建的树通常不太宽，每个节点大约至多有 40 个兄弟节点。随着变更节点和变更规则逐渐扩充，树会变宽。这时可随机抽样兄弟节点来计算距离。

### 6.4 复用历史信息

上述探索策略在每条查询中都得重新探索搜索空间，才能作出有利的调整。图 2(a) 以 TPC-H Q1 为例展示了这一点。可以调高风险预算，探索更大的空间，但这也可能浪费宝贵的 CPU 周期，从而损害查询的整体性能。

![图 2 风险预算对运行时间的影响](figures/Figure_2.png)

**图 2.** 风险预算 <span class="math">&#92;(&#92;beta&#92;)</span> 的影响。

- **(a) 朴素探索。** <span class="math">&#92;(&#92;beta&#92;)</span> 要足够高才能发现好的选择，又要足够低以免浪费太多时间。
- **(b) 启用快速启动。** 已经有了关于最佳变体的合理猜测，因此可以降低 <span class="math">&#92;(&#92;beta&#92;)</span>。

*持续运行的工作负载可以利用历史信息。*

历史信息的准确性不能完全保证，因为底层数据可能已变化，导致不同的性能表现，但它仍值得参考。

**快速启动（Quick Start）。** 探索完一条流水线或一条查询后，可以记下最好的选择。在下次执行该查询时，优先检查这些选择是否依然最好。这样会把常规探索推迟几步，却能直接将较好的点反馈给探索过程。我们称这种方法为快速启动。

实现快速启动时，先为流水线生成指纹，再把指纹映射到历史数据。历史数据将设计空间中的点映射到运行时间的直方图。两种映射都可能变得很大。超过一定阈值后，就通过抽样决定保留哪些数据点。指纹包含算子类型和算子属性，如全局聚合、键连接。进一步改进时，还可以纳入性能信息，如流水线吞吐量（每周期元组数）和选择率，或者系统状态，如使用的线程数。目前，指纹与历史数据采用精确匹配。如果将性能信息也纳入指纹，尽力寻找相近匹配会更合适。

**增量式蒙特卡洛树搜索（MCTS）。** MCTS 有一个便于复用的特性：同一查询再次执行时，可以继续构建那棵树。因此，MCTS 可以逐轮增量学习，了解设计空间的更多信息。难点在于识别同一条流水线，为此我们沿用了快速启动的指纹方案。

## 7 实验评估

本节简要评估我们用 C++ 实现的 Excalibur 虚拟机。对每个算子，它先生成 VOILA [20] 代码，再按特定变体将其翻译成 LLVM IR，最后通过 LLVM 的 C++ API 即时生成机器码。虚拟机支持多种自适应决策（见表 2）与探索策略（见第 6 节）。

**硬件。** 对于比例因子不超过 50 的小规模实验，我们使用双路 Intel Xeon Gold 6126，每颗 CPU 有 24 个 SMT 硬件线程（12 个物理核心）和 19.25 MB 三级缓存。系统配有 187 GB 主存。对于比例因子至少为 100 的大规模实验，前一台机器的主存不足，所以改用较旧的四路 Xeon E5-4657L v2，共有 96 个 SMT 硬件线程（48 个物理核心），每颗芯片有 30 MB 三级缓存，系统总计 1 TB 主存。

**实验安排。** 首先，将 Excalibur 与其他先进系统以及手写实现比较。然后分析风险预算如何影响找到改进方案的机会，以及由此产生的性能影响。接下来在 TPC-H 数据集上比较不同探索策略，并考察 TPC-H Q6 参数取值变化时的适应能力。最后考察代码缓存的影响，并展示一条查询在运行过程中的自适应调整。

### 7.1 Excalibur 与先进实现的对比

为了评估 Excalibur 的相对性能和绝对性能，我们将它与先进系统和手写实现对比。我们选了多种不同的查询：TPC-H Q1、Q3、Q6 和 Q9。在比例因子为 50 的 TPC-H 数据集上运行这些查询，并使用全部可用的硬件线程。

**系统。** 首先与针对分析性能优化的系统进行比较。我们选取了几种知名的先进系统，其中包括两个开源系统：采用经典列式执行的 MonetDB [24]，以及向量化系统 DuckDB [1]。此外，还比较了数据中心式系统 Umbra [41]。它采用简单的虚拟机机制，在不同的 JIT 编译变体间动态切换 [27]。结果见表 4。Excalibur 在大部分查询上优于另外三个系统。逐列执行、数据中心式和向量化这几种固定策略均无法在所有查询上占优，而 Excalibur 可以自适应地找到较好的策略，VOILA 生成的代码本身也有相当的性能。

![表 4 与分析查询系统比较](figures/Table_4.png)

**表 4.** Excalibur 往往显著优于其他针对分析优化的系统（TPC-H SF50，多线程）。

**手写实现。** 为进一步考察代码本身的性能，我们与 Kersten 等人 [26] 手工优化的两种先进查询执行实现比较。Typer 是数据中心式编译 [40] 的一个实例，Tectorwise 是向量化执行 [12] 的一个实现。Typer 和 Tectorwise 的性能大致与各自范式的先驱系统 HyPer 和 Vectorwise 相当 [26]。结果见表 5。大多数查询的表现大致相当，但我们注意到 Excalibur 的实现略慢。最明显的是 Q1 的数据中心式实现，LLVM 在做优化时将若干分支替换成条件移动指令（`cmov`），而没有合并这些分支。

![表 5 与手工优化的实现比较](figures/Table_5.png)

**表 5.** 与手写并优化的实现相比，Excalibur 的向量化与数据中心式执行实现仍有改进空间。

### 7.2 风险预算的影响

本实验测量风险预算，即分配给自适应探索的预算，对整体性能的影响。我们选择了一条较简单的查询 TPC-H Q1（SF10，单线程），其已知最佳范式为数据中心式执行或其变体。也就是说，系统必须发现并切换到一种完全不同的执行范式。这里区分两类策略：没有历史信息的非学习式探索，即朴素探索，以及能利用历史信息的学习式探索。

**朴素探索。** 图 2(a) 显示了在采用非学习式策略时，不同风险预算对整体查询性能的影响。没有一个明确的最优预算，最合适的预算取决于所用的探索策略。要找到较好的方案，需要最低限度的预算，但分配得太多也会产生反效果。搜索空间越大，就越难及时切换到更好的变体，预算较低时尤其如此。

**学习式探索。** 快速启动可以记住较好的点，在下一次运行中提前探索它们。图 2(b) 表明，快速启动能降低找到好点所需的风险预算。例如，采用 MCTS 时，预算可降到 5%。没有学习机制时，即使风险预算达到 50%，也不太可能找到好点。

### 7.3 不同比例因子与多线程

分析查询的性能通常会随数据集大小以及是否使用多线程并行而改变。较大的表会显著影响查询性能，例如哈希表变大会增加内存访问代价。并行执行也会改变性能表现。

使用单个核心运行时，该核心可占用系统的大部分内存带宽。使用全部可用核心时，它们必须共享内存带宽，导致每个核心的内存访问代价增加，本地花在内存访问及等待内存上的 CPU 周期也更多。由于这些因素会影响性能，可以合理推测它们也会影响查询的最佳执行变体。因此，我们在不同比例因子的 TPC-H 数据集上进行了实验。

**中等规模，多线程。** 首先在比例因子为 50 时进行多线程实验，运行时间如图 3 所示。数据中心式变体和向量化变体的性能差异明显。Q9 和 Q18 尤其突出，Q1 和 Q3 也有较小差距。可以看到，具体取决于使用的探索策略，Excalibur 能够适应最佳变体。值得注意的是，自适应策略有时会超越静态变体。例如在 Q9 上，启发式策略胜过向量化和数据中心式两种变体，加速约 2 倍。由于探索的空间较小，只涉及若干硬编码的点，启发式策略（`heur`）通常表现最好，使用蒙特卡洛树搜索的策略（`mcts`）紧随其后。较简单的随机搜索（`rand`）通常不如 MCTS，原因一是后者具备学习能力，可以在多轮运行间扩展搜索树，二是后者会更有针对性地探索，更有可能重新访问优质候选子树。在这些多线程实验中，由于吞吐量高、查询结束得快，绝对预算相对较低，探索策略没有多少时间发现好点。

![图 3 中等规模数据集上的运行时间](figures/Figure_3.png)

**图 3.** 在中等规模的数据集上，Excalibur 能自适应地找到最佳执行变体（TPC-H SF50，多线程）。

**大规模，多线程。** 在大规模数据集上，查询耗时更长，因此 Excalibur 有更多探索时间。为此，我们用约大 6 倍的数据集运行相同的查询。图 4 给出了运行时间。底层硬件拥有更多主存和核心，但 CPU 较旧，查询运行时间相对更长，各变体的性能表现也不同。在这种环境中，Excalibur 仍能适应最佳变体。现在，MCTS 策略持续优于启发式探索。由于查询运行时间显著延长，正比于运行时间的绝对风险预算也更大，足以探索设计空间中的更多点。

![图 4 大规模数据集上的运行时间](figures/Figure_4.png)

**图 4.** 在较大规模实验所用的较旧硬件平台上，数据中心式与向量化执行的差距缩小。更长的执行时间使 `mcts` 能持续优于 `heur`（TPC-H SF300，多线程）。

### 7.4 适应变化的查询参数

尤其在实际查询中，基数难以预测，估算常常相差几个数量级 [36]。一种可行的方法是用实际观测到的指标在运行时优化查询，例如重排过滤算子，这就是自适应执行。对使用 JIT 编译的系统而言，这是一项挑战，因为可能需要昂贵的重新编译。它也会影响哪种执行变体最佳。因此，我们考察 JIT 编译系统 Excalibur 如何适应变化的选择率，具体做法是用不同参数评估 TPC-H Q6。

```sql
SELECT SUM(l_extendedprice*l_discount) AS revenue FROM lineitem
WHERE l_shipdate >= DATE '[DATE]' AND l_quantity < [QUANTITY]
  AND l_shipdate < DATE '[DATE]' + INTERVAL '1' YEAR
  AND l_discount BETWEEN [DISCOUNT] - 0.01 AND [DISCOUNT] + 0.01
```

不同的参数取值使 `WHERE` 子句中的各个条件具有不同的选择率。为简单起见，我们把 `DATE` 固定为某一年的 1 月 1 日，后面只指定年份 `YEAR`。图 5 给出了结果。我们观察到，完全向量化执行往往是最佳策略，优于完全数据中心式执行。使用启发式搜索策略的自适应执行能够识别这一点，通常与最佳静态策略表现相当，在图 5(b) 中甚至优于它。

![图 5 Q6 在不同参数下的运行时间](figures/Figure_5.png)

**图 5.** Q6 使用不同参数时，自适应执行优于静态执行。图中的 `DISCOUNT` 值乘以了 100，例如 0.01 显示为 1（TPC-H SF300，多线程）。

### 7.5 代码缓存

对短查询而言，编译延迟往往是主要瓶颈。在我们的模型中，许多片段可以缓存，从而降低编译延迟。这里考察代码缓存大小对查询运行时间的影响。缓存大小是指可保存的片段数，0 表示关闭代码缓存。结果见表 6。

![表 6 代码缓存大小与查询运行时间](figures/Table_6.png)

**表 6.** 较小比例因子下，编译延迟会显著影响运行时间，代码缓存或并行编译可以缓解这一问题。表中给出了关闭自适应执行时，代码缓存对 TPC-H SF0.1 查询运行时间的影响。

**总体观察。** 代码缓存越大，查询运行得越快。对 Q1 这样的简单查询，缓存 32 个片段可获得约 6 倍加速，达到约 64 个片段后表现趋于稳定，此时速度约为无缓存时的 26 倍。Q18 等更复杂的查询包含更多代码片段，需要更大的代码缓存。对 Q18 来说，约 128 个片段的缓存即可容纳全部片段，此时速度约为无缓存时的 30 倍。

**多线程编译。** 对比单线程和多线程执行可见，编译速度显著提高，约为原来的 5–6 倍。在 SF0.1 上，单线程执行耗时主要来自编译。不过，编译似乎达不到线性加速。并行编译代码片段时，本系统只在查找代码缓存和预留缓存条目时加锁，执行流水线仍需等待编译完成。我们推测额外开销来自 LLVM。

**无代码缓存时的高编译开销。** 关闭代码缓存（大小为 0）时，初始编译时间极长，因为所有向量化原语即代码片段都必须生成。有多方面原因。Excalibur 的机器码生成尚未优化，目前是从 VOILA 直接生成较简单的 LLVM IR，再依赖编译器优化，例如自动向量化或 SIMD 化，以及 `-O3` 常见的其他优化。这里有改进空间，例如可以直接生成 SIMD 化代码，从而跳过编译器的自动向量化。降低查询编译延迟是一个非常重要的课题，但与我们研究的细粒度运行时搜索是否可行、有何收益相对独立。因此，我们预计其他代码生成系统首创的低延迟查询 JIT 编译技术可使 Excalibur 受益，尤其是 HyPer [40] 和 Umbra [41] 的技术。这两个系统遗憾地都未开源。可借鉴的办法包括改进寄存器分配 [29]、直接生成汇编 [27]，以及避免使用某些优化组合 [40]。降低编译延迟对 Excalibur 的影响甚至会比对 HyPer 和 Umbra 更大，因为我们在执行期间会生成多个备选代码片段。目前，这也导致了额外的 `LLVMContext` 和 `TargetMachine` 初始化与清理成本。

### 7.6 查询运行期间的自适应调整

查询运行期间，Excalibur 会尝试寻找更好的执行策略。为了突出自适应行为，我们绘制了关闭快速启动时 Excalibur 测得的执行轨迹。少于 10 个样本的流水线不画入图中。横轴是查询进度，所以所有流水线都具有从 0% 到 100% 的相同长度。

**Q1。** Q1 的结果见图 6(a)。启发式策略和 MCTS 都从约 60 周期/行开始，并很快选出更好的变体。硬编码启发式策略（`heur`）更快找到速度更高的变体。这符合预期，因为启发式策略有很强的先验偏向，且只探索较小的空间。另一种策略（`mcts`）探索的空间显著更大，在这段时间内没有找到耗费低于 45 周期/行的变体。

![图 6 Q1 与 Q12 的执行轨迹](figures/Figure_6.png)

**图 6.** 随着查询推进，系统尝试并切换到不同的执行变体。<span class="math">&#92;(P_i&#92;)</span> 表示第 <span class="math">&#92;(i&#92;)</span> 条流水线（TPC-H SF50，单线程）。

**Q12。** Q12 的结果见图 6(b)。启发式策略仍然趋于占优。在第一条流水线 <span class="math">&#92;(P_0&#92;)</span> 中，它找到了更快的变体，从初始的 100 周期/行降至 30 周期/行，`mcts` 紧随其后。在图中的第二条流水线 <span class="math">&#92;(P_2&#92;)</span> 中，启发式策略的优势更明显，从初始的 70 周期/行降至 20 周期/行。`mcts` 也找到了更好的变体，耗费约为 40 周期/行，但由于搜索空间较大，它不太可能在这段时间内找到最好的变体。

## 8 相关工作

过去，数据库引擎需要在解释执行和编译执行之间选择。交付哪一种，就必须维护哪一种，也可以同时交付和维护两种引擎，但最终会显著增加维护工作和成本。Excalibur 实际上是一台支持 JIT 编译的虚拟机。它使用一个非常简单、维护成本低的解释器，大多数表达式和语句则由代码生成机制提供可执行实现。此项工作实现了早期研究 [18] 勾勒的许多设想。我们当时提出了一种虚拟机，以衔接解释和编译、支持自适应编译，以及将任务自适应地卸载到异构硬件。异构硬件卸载仍是后续工作。

Kohn 等人 [29] 展示了如何给 HyPer 加入 LLVM 解释器。这样，HyPer 可以高效地通过解释执行处理短查询，省去从 IR 到汇编的编译，同时让长查询受益于优化后的汇编代码。HyPer 以整条流水线为解释或编译的单位，Excalibur 则以更细粒度的代码片段为单位。相对 HyPer，片段粒度有两个主要好处。一是可以缓存代码片段，有效降低编译耗时。二是能轻松替换片段，例如换成优化版，实现微自适应 [42]。加入 Kohn 等人的扩展后，HyPer 实际交付了一个编译器和一个解释器。编译器将物理计划转换为 LLVM IR，解释器执行类 LLVM IR 语言，需要处理该语言的所有表达式。Excalibur 提供的是一个非常简单的解释器，可以插入定制的代码片段。因此，解释器只需显式处理少量辅助语句和表达式，大部分实际需要的表达式可以 JIT 编译并缓存。

Umbra [27] 也使用 LLVM 编译。它还提供一个低延迟的 x86 后端，可直接生成汇编，降低 JIT 延迟。生成的汇编不能移植到其他平台。随着 ARM、RISC-V 和加速器等非 x86 高性能处理器兴起 [21]，这会带来问题。由于架构与 HyPer 相近，Umbra 也继承了 HyPer 的局限，即以整条流水线为编译单位，并固定使用一种数据中心式代码生成变体。

还有一些系统将代码编译到由具备 JIT 编译能力的虚拟机支持的语言。一个典型例子是 Spark。它可以解释执行弹性分布式数据集（RDD）[46] 上的操作，也可以生成 Java 代码 [4]。两者都依赖 Java 虚拟机提供高效解释和编译。这些架构选择在数据库工作负载上的性能不够理想，最终催生了一个用 C++ 实现的新向量化引擎，在 SQL 工作负载上的平均加速为 2–4 倍 [8]。

Collection VM（CVM）项目 [39] 采取了另一种途径。CVM 是一个围绕中间表示构建的编译框架，可以通过不同后端编译到不同目标。它的 IR 围绕集合运算展开，包括多重集、集合、由这些集合组成的结构体以及结构体组成的集合等。CVM 会生成复杂的中间结果。为了确保一流性能，就必须用计算上困难的 Deforestation [45] 消去这些中间结果。VOILA [20] 的中间结果是原子值向量或由这类向量组成的元组，因此没有这项困难。此外，CVM 的目标并非覆盖不同的查询执行范式，目前也不清楚它能否覆盖。不过，CVM 支持在单机或多台机器上自动并行化。

MLIR [34] 是一种灵活的中间表示，可以组合不同语言或编程范式，并跨语言优化。添加一种新的 IR 风格相对容易。MLIR 和 VOILA [20] 可以分别发展，例如可把 VOILA 集成到 MLIR 中 [9]。LingoDB [25] 是一个近期的查询执行器原型，构建于 MLIR 之上，能显著减少软件工程工作，也可将查询优化与代码优化技术结合起来。但它依赖静态规则，使用同一种变体编译流水线。

AWS Redshift 是一个分析数据库服务。它最初源于本地部署的 MPP 引擎 ParAccel，随后有了很大发展 [5]。它通过生成 C++ 源代码进行查询 JIT 编译，并广泛运用代码缓存来缓解编译延迟，其中包括一项云端编译和缓存服务。某片段在本地缓存中未命中时，Redshift 实例会请求云端服务。我们认为，Excalibur 所生成的更细粒度的代码片段适合这类架构，有望进一步提高缓存命中率。

**自适应查询执行。** 除了虚拟机提供的自适应执行，数据处理系统通常还显式实现自适应执行。HyPer [29] 和 Umbra [27] 支持流水线级自适应，可以将整条流水线切换到更好的实现。它们实际是在少数解释与编译后端中做选择。与 Excalibur 相比，它们无法做细粒度的表达式级决策，无法自适应地做高层决策，切换流水线时也无法把编译工作量降到最低（Excalibur 中未受影响的片段会命中代码缓存），而且每一种目标变体都需要重新实现一套后端。

Vectorwise 的微自适应机制仅作用于当前表达式树 [42]，且通常只影响单个代码片段。Excalibur 可在多个层次进行自适应调整，还可以受益于 JIT 编译。

MonetDB [24] 采用逐列执行，可以根据输入列的属性动态选择处理内核。例如，两侧输入都按连接键排序时，可以选用归并连接内核。基于属性的方法忽略了运行时因素的影响，例如哈希表很小时，哈希连接可能受益于数据并行，速度超过归并连接。此外，它的粒度也过大。只有处理完整列后才能调整执行，无法只处理部分列并在运行时找出表现较好的内核。

Menon 等人 [38] 提出了可重排编译查询（Permutable Compiled Queries，PCQ），允许在无需重新编译的情况下进行自适应调整。计划发生变化时，Excalibur 可能重新编译流水线的一小部分，不过所需片段往往已在代码缓存中。例如，若只重排算子，所有代码片段都已在缓存中，无须实际编译，第 7.4 节就是一个例子。PCQ 在查询的特定位置引入一层间接寻址。Excalibur 采用虚拟机，在语言层天然具备一层间接寻址。因此，Excalibur 不受 PCQ 少数几种计划排列的限制，可以用较低的编译开销在运行时持续重新优化计划。

SparkSQL [4] 的查询常包含在节点间重新分发数据的 shuffle 操作。这样的 shuffle 必须先物化所有结果。Spark 的自适应查询执行 [14] 可以利用截至当前已物化 shuffle 时获得的信息，重新优化后续阶段。

## 9 结论

我们提出了 Excalibur，旨在利用日益异构的硬件所带来的性能多样性。它通过同一套代码对多种变体进行自适应执行，避免代码规模膨胀及随之而来的技术债。其核心思想是用一台微自适应虚拟机执行 VOILA 查询计划。VOILA 是描述关系算子算法的高层语言，能够生成多种变体的代码，包括常见的向量化和数据中心式执行。Excalibur 虚拟机在运行时探索查询执行的设计空间，并动态利用其中的好点。探索搜索空间被建模为多臂老虎机（MAB）问题。

在实验中，Excalibur 相对开源系统最高加速 28 倍，相对先进系统 Umbra 最高加速 1.8 倍，相对自身静态执行策略最高加速 2 倍。在这些实验里，自适应执行从未明显慢于其中任何一种。当设计空间较大时，收益取决于探索策略。实验表明，对运行时间较短的查询，启发式探索能找到最好的计划。对运行时间较长的查询，蒙特卡洛树搜索能够找到更好的计划。

**讨论。** 这项研究表明，一个查询代码生成器可以用 VOILA DSL 生成多种执行变体，再通过 Excalibur 虚拟机快速、自适应地找到较好的变体，从而摆脱对脆弱的物理代价估算的依赖。这个想法能够在实践中实现，是个令人鼓舞的结果。不过，Excalibur 仍是功能有限的原型，编译延迟也仍然较高。总体性能收益较为温和，所以现阶段仍有一个问题，即收益是否足以让工业界采用 VOILA 和 Excalibur 这套复杂的基础设施，因为这些软件本身也会形成技术债。然而，我们认为硬件很可能继续走向异构，Excalibur 这类方法的收益也会随之增长。我们的方案还有许多可改进之处。

**后续工作。** Excalibur 在运行时探索设计空间，并在有利时调整物理执行方式。但一条查询的最优执行变体可能不止一种，而且可能随时间变化，即性能行为是非平稳的。目前，Excalibur 只能检测出性能下降，再选用次优变体。

此外，还可以扩展 Excalibur，让它将某些任务动态卸载到 GPU 或 FPGA 等加速设备。

## 参考文献


[1] [n.d.]. https://duckdb.org/.

[2] 2022. https://web.archive.org/web/20220626185617/https://stackoverflow.com/questions/56852812/simd-instructions-lowering-cpu-frequency. Accessed: 2022-02-16.

[3] Gene M. Amdahl. 1967. Validity of the Single Processor Approach to Achieving Large Scale Computing Capabilities (AFIPS ’67 (Spring)). 483–485.

[4] Michael Armbrust, Reynold S. Xin, Cheng Lian, Yin Huai, Davies Liu, Joseph K. Bradley, Xiangrui Meng, Tomer Kaftan, Michael J. Franklin, Ali Ghodsi, and Matei Zaharia. 2015. Spark SQL: Relational Data Processing in Spark. In SIGMOD. 1383–1394.

[5] Nikos Armenatzoglou, Sanuj Basu, Naga Bhanoori, Mengchu Cai, Naresh Chainani, Kiran Chinta, Venkatraman Govindaraju, Todd J. Green, Monish Gupta, Sebastian Hillig, Eric Hotinger, Yan Leshinksy, Jintian Liang, Michael McCreedy, Fabian Nagel, Ippokratis Pandis, Panos Parchas, Rahul Pathak, Orestis Polychroniou, Foyzur Rahman, Gaurav Saxena, Gokul Soundararajan, Sriram Subramanian, and Doug Terry. 2022. Amazon Redshift Re-invented. In SIGMOD. 2205–2217.

[6] Peter Auer, Nicolo Cesa-Bianchi, and Paul Fischer. 2002. Finite-time analysis of the multiarmed bandit problem. Machine learning 47, 2 (2002), 235–256.

[7] Ronald Barber, Guy Lohman, Ippokratis Pandis, Vijayshankar Raman, Richard Sidle, Gopi Attaluri, Naresh Chainani, Sam Lightstone, and David Sharpe. 2014. Memory-efficient hash joins. PVLDB 8, 4 (2014), 353–364.

[8] Alexander Behm, Shoumik Palkar, Utkarsh Agarwal, Timothy Armstrong, David Cashman, Ankur Dave, Todd Greenstein, Shant Hovsepian, Ryan Johnson, Arvind Sai Krishnan, Paul Leventis, Ala Luszczak, Prashanth Menon, Mostafa Mokhtar, Gene Pang, Sameer Paranjpye, Greg Rahn, Bart Samwel, Tom van Bussel, Herman Van Hovell, Maryann Xue, Reynold Xin, and Matei Zaharia. 2022. Photon: A Fast Query Engine for Lakehouse Systems. In SIGMOD ’22: International Conference on Management of Data, Philadelphia, PA, USA, June 12 - 17, 2022, Zachary Ives, Angela Bonifati, and Amr El Abbadi (Eds.). ACM, 2326–2339.

[9] Paul Blockhaus. 2022. A Framework for Adaptive Reprogramming Using a JIT-Compiled Domain Specific Language for Query Execution. Master’s thesis. Otto-von-Guericke University Magdeburg.

[10] Burton H. Bloom. 1970. Space/Time Trade-offs in Hash Coding with Allowable Errors. Commun. ACM 13, 7 (1970), 422–426.

[11] Peter Boncz, Thomas Neumann, and Orri Erling. 2013. TPC-H analyzed: Hidden messages and lessons learned from an influential benchmark. In Technology Conference on Performance Evaluation and Benchmarking. 61–76.

[12] Peter Boncz, Marcin Zukowski, and Niels Nes. 2005. MonetDB/X100: Hyper-Pipelining Query Execution.. In CIDR. 225–237.

[13] Andrew Crotty, Alex Galakatos, and Tim Kraska. 2020. Getting swole: Generating access-aware code with predicate pullups. In ICDE. 1273–1284.

[14] Wenchen Fan, Herman van Hövell, and MaryAnn Xue. 2020. Adaptive Query Execution: Speeding Up Spark SQL at Runtime. https://web.archive.org/web/20200611173835/https://databricks.com/blog/2020/05/29/adaptive-query-execution-speeding-up-spark-sql-at-runtime.html.

[15] César A. Galindo-Legaria, Arjan Pellenkoft, and Martin L. Kersten. 1994. Fast, Randomized Join-Order Selection - Why Use Transformations?. In VLDB’94. 85–95.

[16] John C Gower. 1971. A general coefficient of similarity and some of its properties. Biometrics (1971), 857–871.

[17] Tim Gubner. 2014. Achieving many-core scalability in Vectorwise. Master’s thesis. Technical University of Ilmenau.

[18] Tim Gubner. 2018. Designing an adaptive VM that combines vectorized and JIT execution on heterogeneous hardware. In ICDE. 1684–1688.

[19] Tim Gubner and Peter Boncz. 2017. Exploring Query Execution Strategies for JIT, Vectorization and SIMD. In ADMS.

[20] Tim Gubner and Peter Boncz. 2021. Charting the Design Space of Query Execution using VOILA. In PVLDB, Vol. 14. 1067–1079.

[21] Tim Gubner and Peter Boncz. 2021. Highlighting the Performance Diversity of Analytical Queries using VOILA. In ADMS.

[22] Tim Gubner, Diego Tomé, Harald Lang, and Peter Boncz. 2019. Fluid Co-processing: GPU Bloom-filters for CPU Joins. In DaMoN. 9:1–9:10.

[23] Laura M. Haas, Wendy Chang, Guy M. Lohman, John McPherson, Paul F. Wilms, George Lapis, Bruce Lindsay, Hamid Pirahesh, Michael J. Carey, and Eugene Shekita. 1990. Starburst Mid-Flight: As the Dust Clears. IEEE Trans. on Knowl. and Data Eng. (1990), 143–160.

[24] Stratos Idreos, Fabian Groffen, Niels Nes, Stefan Manegold, Sjoerd Mullender, and Martin Kersten. 2012. MonetDB: Two Decades of Research in Column-oriented Database Architectures. A Quarterly Bulletin of the IEEE Computer Society Technical Committee on Database Engineering 35, 1 (2012), 40–45.

[25] Michael Jungmair, André Kohn, and Jana Giceva. 2022. Designing an Open Framework for Query Optimization and Compilation. Proc. VLDB Endow. 15, 11 (2022), 2389–2401.

[26] Timo Kersten, Viktor Leis, Alfons Kemper, Thomas Neumann, Andrew Pavlo, and Peter Boncz. 2018. Everything you always wanted to know about compiled and vectorized queries but were afraid to ask. PVLDB (2018), 2209–2222.

[27] Timo Kersten, Viktor Leis, and Thomas Neumann. 2021. Tidy Tuples and Flying Start: fast compilation and fast execution of relational queries in Umbra. The VLDB Journal (2021), 1–23.

[28] Levente Kocsis and Csaba Szepesvári. 2006. Bandit based monte-carlo planning. In European conference on machine learning. 282–293.

[29] André Kohn, Viktor Leis, and Thomas Neumann. 2018. Adaptive Execution of Compiled Queries. In ICDE 2018. 197–208.

[30] Vlad Krasnov. 2017. On the dangers of Intel’s frequency scaling. https://web.archive.org/web/20220810211446/https://blog.cloudflare.com/on-the-dangers-of-intels-frequency-scaling/.

[31] Harald Lang, Tobias Mühlbauer, Florian Funke, Peter A. Boncz, Thomas Neumann, and Alfons Kemper. 2016. Data Blocks: Hybrid OLTP and OLAP on Compressed Storage using both Vectorization and Compilation. In SIGMOD. 311–326.

[32] Tor Lattimore and Csaba Szepesvári. 2020. Bandit algorithms. Cambridge University Press.

[33] Chris Lattner and Vikram Adve. 2004. LLVM: A Compilation Framework for Lifelong Program Analysis & Transformation. In Proceedings of the 2004 International Symposium on Code Generation and Optimization (CGO’04).

[34] Chris Lattner, Mehdi Amini, Uday Bondhugula, Albert Cohen, Andy Davis, Jacques Pienaar, River Riddle, Tatiana Shpeisman, Nicolas Vasilache, and Oleksandr Zinenko. 2020. MLIR: A compiler infrastructure for the end of Moore’s law. arXiv preprint arXiv:2002.11054 (2020).

[35] Viktor Leis, Peter Boncz, Alfons Kemper, and Thomas Neumann. 2014. Morsel-driven Parallelism: A NUMA-aware Query Evaluation Framework for the Many-core Age. In SIGMOD. 743–754.

[36] Viktor Leis, Andrey Gubichev, Atanas Mirchev, Peter Boncz, Alfons Kemper, and Thomas Neumann. 2015. How good are query optimizers, really? PVLDB 9, 3 (2015), 204–215.

[37] Guy M. Lohman. 1988. Grammar-like Functional Rules for Representing Query Optimization Alternatives. SIGMOD Rec. (1988), 18–27.

[38] Prashanth Menon, Amadou Ngom, Lin Ma, Todd C Mowry, and Andrew Pavlo. 2020. Permutable compiled queries: dynamically adapting compiled queries without recompiling. PVLDB 14, 2 (2020), 101–113.

[39] Ingo Müller, Renato Marroquín, Dimitrios Koutsoukos, Mike Wawrzoniak, Sabir Akhadov, and Gustavo Alonso. 2020. The Collection Virtual Machine: An Abstraction for Multi-Frontend Multi-Backend Data Analysis (DaMoN ’20). Article 7.

[40] Thomas Neumann. 2011. Efficiently compiling efficient query plans for modern hardware. PVLDB 4, 9 (2011), 539–550.

[41] Thomas Neumann and Michael J Freitag. 2020. Umbra: A Disk-Based System with In-Memory Performance.. In CIDR.

[42] Bogdan Răducanu, Peter Boncz, and Marcin Zukowski. 2013. Micro adaptivity in vectorwise. In SIGMOD. 1231–1242.

[43] Vijayshankar Raman, Gopi Attaluri, Ronald Barber, Naresh Chainani, David Kalmuk, Vincent KulandaiSamy, Jens Leenstra, Sam Lightstone, Shaorong Liu, Guy M Lohman, et al. 2013. DB2 with BLU acceleration: So much more than just a column store. PVLDB 6, 11 (2013), 1080–1091.

[44] David Silver, Aja Huang, Chris J Maddison, Arthur Guez, Laurent Sifre, George Van Den Driessche, Julian Schrittwieser, Ioannis Antonoglou, Veda Panneershelvam, Marc Lanctot, et al. 2016. Mastering the game of Go with deep neural networks and tree search. nature 529 (2016), 484–489.

[45] Philip Wadler. 1988. Deforestation: Transforming Programs to Eliminate Trees. In ESOP. 231–248.

[46] Matei Zaharia, Mosharaf Chowdhury, Michael J Franklin, Scott Shenker, and Ion Stoica. 2010. Spark: Cluster computing with working sets. HotCloud 10, 10-10 (2010), 95.

## 译后注

第 3.4 节的待淘汰片段数写作 <span class="math">&#92;(T-F&#92;)</span>，第 5.1 节的预算公式写作 <span class="math">&#92;(B=(t+&#92;frac{&#92;phi}{t}(1-&#92;phi))&#92;beta&#92;)</span>，同一段又用 <span class="math">&#92;(p&#92;)</span> 表示进度。译文保留了 PDF 原页上的写法。

第 7.3 节用「约 2 倍」概括 Q9 的加速效果。从图 3 的柱高估算，启发式策略相对数据中心式约为 1.8 倍，相对向量化约为 1.2 倍。
