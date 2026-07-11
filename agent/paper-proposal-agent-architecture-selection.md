# 论文提案：多Agent架构选择的耦合-复杂度边界研究

> 提案日期：2026年7月11日
> 目标投稿方向：ACL 2027 / ICML 2027 / NeurIPS 2027 或 EMNLP 2027

---

## 目录

1. [动机与核心洞察](#1-动机与核心洞察)
2. [研究空白：三篇关键论文的交汇处](#2-研究空白三篇关键论文的交汇处)
3. [研究问题](#3-研究问题)
4. [核心假设](#4-核心假设)
5. [方法论](#5-方法论)
6. [实验设计](#6-实验设计)
7. [预期贡献](#7-预期贡献)
8. [相关工作与基线详细分析](#8-相关工作与基线详细分析)
9. [风险与缓解策略](#9-风险与缓解策略)
10. [论文大纲](#10-论文大纲)

---

## 1. 动机与核心洞察

### 1.1 当前领域的矛盾

2026年的Agent架构研究揭示了一个尖锐的矛盾：

| 一方声称 | 另一方声称 |
|---------|-----------|
| "多Agent系统是幻觉——CoT-SC以1/10的成本胜出" | "编排拓扑比模型选择更重要——拓扑优化带来12-23%提升" |
| — *The Illusion of Multi-Agent Advantage* (arXiv:2606.13003) | — *AdaptOrch* (arXiv:2602.16873) |

这两篇论文**并不直接矛盾**，但它们的发现之间存在一个未被探索的关键地带：

- **"Illusion"** 测试的是**自动生成**的多Agent架构（DYLAN, MAS-Zero, ADAS, AFlow, MaAS, MAS-Orchestra），发现它们普遍不如单Agent CoT-SC
- **AdaptOrch** 测试的是**基于DAG任务分解+手动拓扑选择**的架构，发现其优于单模型

**核心洞察**：两者之间的差异不是"MAS有用"vs"MAS无用"，而是——**多Agent架构在什么条件下（任务结构、拓扑选择、成本约束）超越单Agent推理？**

### 1.2 第三个关键发现：SILO-BENCH的通信-推理鸿沟

SILO-BENCH (ACL 2026) 发现：Agent能够自发形成正确的通信拓扑并积极交换信息，但**系统性地无法将分布式状态综合为正确答案**。失败**精确地定位在推理-整合阶段**——Agent通常获取了足够的信息，但无法将其整合为正确解。

这意味着多Agent失效的根本原因是：
- ❌ 不是通信不够
- ❌ 不是信息不足
- ✅ **是推理整合能力不足**——特别是当需要全局综合分散信息时

### 1.3 拼图的最后一块：RGAO

RGAO (arXiv:2605.05657) 将AdaptOrch的拓扑选择扩展到带预算约束的场景，但仅限于代码生成任务。它证明了**预算守恒定理**——在一定条件下，动态拓扑选择可以在不增加总预算的前提下提升性能。

---

## 2. 研究空白：三篇关键论文的交汇处

```
"Illusion of Multi-Agent Advantage" (2026.06)
  ├─ 发现：自动化MAS不敌单Agent CoT-SC（10x成本，更低准确率）
  ├─ 局限：仅测试自动化生成架构；未系统研究"何时MAS有效"
  └─ 未回答：专家设计的拓扑+预算约束下，MAS是否能可靠胜出？

AdaptOrch (2026.02)
  ├─ 发现：拓扑选择 > 模型选择（+12-23%）
  ├─ 局限：未纳入成本约束；基线不含CoT-SC；仅4种拓扑
  └─ 未回答：在固定预算约束下，拓扑选择是否仍然有效？

SILO-BENCH (ACL 2026)
  ├─ 发现：通信-推理鸿沟——Agent会通信但不会整合
  ├─ 局限：仅测试算法任务；未连接编排拓扑选择
  └─ 未回答：通信-推理鸿沟在不同编排拓扑下有差异吗？

                    ↓ 三篇论文的交汇空白 ↓

  ★ 任务耦合度 × 编排拓扑 × 预算约束 的三维交互效应 — 未被系统研究 ★
```

### 2.1 精确的研究空白定义

**没有人系统研究过**：给定一个具有特定任务结构（独立子任务 vs 链式依赖 vs 全局综合）的问题，在固定计算预算下，不同编排拓扑（Sequential, Parallel, Hierarchical, Hybrid）相对于单Agent推理方法（CoT, CoT-SC, ReAct）的性能差异。

具体而言：
1. "Illusion"证明了自动化MAS失败，但没有测试**精心设计的手动拓扑**
2. AdaptOrch证明了拓扑选择重要，但没有进行**严格的单Agent vs 多Agent消融**
3. SILO-BENCH发现了通信-推理鸿沟，但没有探索**不同编排拓扑是否缓解或加剧该鸿沟**
4. 没有人绘制**准确率-成本-任务耦合度**的三维Pareto前沿

---

## 3. 研究问题

### 3.1 核心研究问题 (RQ0)

> **在固定计算预算下，多Agent编排架构相对于单Agent推理方法的性能优势，如何随任务耦合度和编排拓扑而变化？**

### 3.2 子问题

| RQ | 问题 | 预期发现 |
|-----|------|---------|
| **RQ1** | 任务耦合度（独立→链式→全局综合）是否系统性地调节MAS相对于单Agent的相对优势？ | 存在"耦合度阈值"——低于它时MAS并行化有利，高于它时通信开销和推理整合失败占主导 |
| **RQ2** | 不同编排拓扑（Sequential, Parallel, Hierarchical, Hybrid）在不同耦合度水平下的相对排序是否稳定？ | 不稳定——最优拓扑取决于任务耦合度，单一拓扑无法在所有场景胜出 |
| **RQ3** | 在固定Token预算约束下，动态拓扑选择（AdaptOrch风格）与静态最优拓扑的差距有多大？ | 差距随预算收紧而增大——预算越严格，正确的拓扑选择越关键 |
| **RQ4** | SILO-BENCH发现的"通信-推理鸿沟"是否在不同编排拓扑下表现不同？ | 层级式拓扑（Hierarchical）相比扁平拓扑（Parallel）能部分缓解该鸿沟 |
| **RQ5** | 对于同一任务，单Agent CoT-SC的最优采样数（k）在什么k值下与MAS的性价比交汇？ | 存在可预测的交叉点，且该交叉点是任务耦合度的函数 |

---

## 4. 核心假设

### H1：耦合度-优势反比假设

> 多Agent编排相对于单Agent CoT-SC的性能优势，随任务子组件之间的耦合度增加而单调递减。

- **低耦合（独立子任务）**：MAS通过并行化显著优于单Agent → **预期MAS优势明显**
- **中耦合（链式依赖）**：MAS与单Agent性能接近，MAS优势取决于拓扑选择 → **预期性能持平**
- **高耦合（全局综合）**：MAS因通信-推理鸿沟和上下文碎片化劣于单Agent → **预期单Agent胜出**

### H2：拓扑-耦合度适配假设

> 最优编排拓扑是任务耦合结构的函数，具体对应关系为：

| 任务耦合结构 | 最优拓扑 | 原因 |
|-------------|---------|------|
| 独立子任务（宽DAG） | **Parallel** | 无依赖，并行执行减少延迟 |
| 链式依赖（深链） | **Sequential** | 每步需要前一步的完整上下文 |
| 混合结构（复杂DAG） | **Hierarchical** | Planner分解+Executor执行，减少全局综合负担 |
| 高度耦合（全连接） | **单Agent CoT/ReAct** | 任何多Agent拆分都会引入通信-推理鸿沟 |

### H3：预算-拓扑交互假设

> 预算约束越严格，拓扑选择对最终性能的影响越大。在充裕预算下，所有拓扑收敛；在严格预算下，错误拓扑导致显著性能退化。

- 该假设受AdaptOrch的"性能收敛标度律"和RGAO的"预算守恒定理"启发
- 但我们将证明：**预算约束不仅影响拓扑选择，还改变最优拓扑的排序**

### H4：层级拓扑缓解通信-推理鸿沟假设

> 层级式编排（Hierarchical）通过将全局综合任务分解为"局部推理+汇总决策"两层，显著缓解SILO-BENCH发现的通信-推理鸿沟。

- 原因：层级拓扑将全局综合从N个Agent的协同推理转变为一个Leader Agent的集中推理

---

## 5. 方法论

### 5.1 总体框架

我们提出一个**三因素受控实验**（耦合度 × 拓扑 × 预算），系统测量不同架构选择下的性能与成本。

```
实验设计 = 3 (耦合度水平) × 6 (架构选择) × 3 (预算水平) × 3 (模型层级) × N个任务
```

### 5.2 自变量操作化

#### 因素1：任务耦合度（3个水平）

通过选择具有已知结构的Benchmark任务来操作化：

| 耦合度 | 定义 | Benchmark来源 |
|--------|------|--------------|
| **低（独立子任务）** | 任务可分解为完全独立的子问题，答案通过聚合获得 | HotpotQA（多文档但不依赖）、MCP-AgentBench Single-Server Parallel类别、SWE-bench中可在不同文件独立修复的issues |
| **中（链式/条件依赖）** | 子任务有明确的拓扑依赖关系 | GPQA Diamond（需要多步链条推理）、SWE-bench中需要跨文件顺序修改的issues、SILO-BENCH Level-II (Mesh Network) |
| **高（全局综合）** | 需要所有子任务信息的全局综合 | BrowseComp-Plus、SILO-BENCH Level-III (Global Shuffle)、GAIA Level 3 |

#### 因素2：架构选择（6个条件）

| 编号 | 架构 | 类型 | 实现框架 |
|------|------|------|---------|
| **A1** | Chain-of-Thought (CoT) | 单Agent基线 | 直接API调用 |
| **A2** | CoT with Self-Consistency (CoT-SC, k=5) | 单Agent基线 | 直接API调用 + 多数投票 |
| **A3** | ReAct (单Agent + 工具) | 单Agent基线 | LangGraph 或 直接实现 |
| **A4** | Parallel Multi-Agent (τ_P) | 多Agent | CrewAI / LangGraph Parallel |
| **A5** | Sequential Multi-Agent (τ_S) | 多Agent | LangGraph Sequential |
| **A6** | Hierarchical Multi-Agent (τ_H) | 多Agent | LangGraph Supervisor / CrewAI Hierarchical |
| **A7** | AdaptOrch-style Dynamic Selection | 自适应多Agent | 复现AdaptOrch路由逻辑 |

#### 因素3：预算水平（3个水平）

通过硬Token上限操作化（参考Ivchenko 2026的成本数据）：

| 预算水平 | Token预算 | 对应场景 |
|---------|----------|---------|
| **严格** | ≤5K tokens/task | 大规模生产、实时应用 |
| **中等** | 5K-30K tokens/task | 标准企业部署 |
| **充裕** | 30K-100K tokens/task | 离线批处理、研究环境 |

#### 因素4：模型层级（3个层级）

| 层级 | 代表模型 | 使用场景 |
|------|---------|---------|
| **小型** | Qwen3-8B, Llama-4-8B | Tier 1路由目标 |
| **中型** | Qwen3-72B, Llama-4-70B, Claude Haiku 4.5 | Tier 2主体工作 |
| **大型** | Claude Sonnet 4.6, GPT-5, Gemini 3 Pro | Tier 3复杂推理 |

### 5.3 因变量（评估指标）

| 指标 | 缩写 | 定义 | 来源 |
|------|------|------|------|
| **准确率/成功率** | ACC | 任务成功完成的比率 | 各Benchmark原生指标 |
| **Token总消耗** | TTC | 所有Agent调用的总Token（输入+输出） | 直接计量 |
| **成本效率** | CE | ACC / TTC × 1000（每1K Token的准确率提升） | 新定义 |
| **延迟** | LAT | 端到端完成时间（秒） | 直接计量 |
| **通信开销比** | COR | Agent间通信Token / 总Token | 新定义（受SILO-BENCH启发） |
| **首次通过率** | FPR | 不需要重试/修正的成功率 | 新定义 |
| **推理整合成功率** | RIS | Agent成功整合分布式信息的比率 | 受SILO-BENCH Communication-Reasoning Gap启发 |

---

## 6. 实验设计

### 6.1 实验矩阵

```
实验规模：
  3 耦合度 × 7 架构 × 3 预算 × 3 模型层级 × 15 任务 × 3 次重复
  = 3 × 7 × 3 × 3 × 15 × 3 = 8,505 次实验运行
```

### 6.2 任务选择

#### 低耦合任务集（5个）
| 任务ID | 来源 | 描述 | 指标 |
|--------|------|------|------|
| L1 | HotpotQA子集 | 多文档问答（可从独立文档回答） | F1 |
| L2 | MCP-AgentBench (Single-Parallel) | 独立并行API调用 | Success Rate |
| L3 | SWE-bench Verified子集 | 单文件Bug修复 | Resolve Rate |
| L4 | 自定义合成任务 | 统计聚合任务（SILO-BENCH Level-I变体） | Exact Match |
| L5 | GAIA Level 1 | 简单多步但步骤间独立的工具使用 | Success Rate |

#### 中耦合任务集（5个）
| 任务ID | 来源 | 描述 | 指标 |
|--------|------|------|------|
| M1 | GPQA Diamond子集 | 多步推理链 | Exact Match |
| M2 | SWE-bench Verified子集 | 跨2-3文件的Bug修复 | Resolve Rate |
| M3 | SILO-BENCH Level-II | Mesh Network任务 | Exact Match |
| M4 | MCP-AgentBench (Multi-Sequential) | 顺序依赖的多服务调用 | Success Rate |
| M5 | HotpotQA子集 | 需要桥接推理的多跳问答 | F1 |

#### 高耦合任务集（5个）
| 任务ID | 来源 | 描述 | 指标 |
|--------|------|------|------|
| H1 | SILO-BENCH Level-III | Global Shuffle任务 | Exact Match |
| H2 | BrowseComp-Plus子集 | 多源信息综合搜索 | Accuracy |
| H3 | GAIA Level 3 | 需全局综合的工具使用 | Success Rate |
| H5 | SWE-bench Pro子集 | 跨5+文件的复杂重构 | Resolve Rate |

### 6.3 对比基线

#### 主要对比基线

| 基线 | 论文/来源 | 为什么选它 |
|------|----------|-----------|
| **CoT-SC (k=1,3,5,7)** | Wei et al. 2022 / Wang et al. 2023 | "Illusion"论文证明的最强单Agent基线 |
| **ReAct** | Yao et al. 2023 | 事实上的Agent标准循环 |
| **AdaptOrch拓扑** | Yu, arXiv:2602.16873 | 当前最优拓扑选择方法 |
| **RGAO** | arXiv:2605.05657 | 当前最优预算约束拓扑选择 |
| **ADAS** | "Illusion"论文中测试的自动MAS框架之一 | 代表性自动MAS |
| **LangGraph-CrewAI Hybrid** | IEEE Access 2026 | 当前最优手工混合架构 |
| **MAS-Orchestra** | "Illusion"论文中测试 | 代表性自动编排器 |

#### 为什么这些基线是合理的？

1. **CoT-SC** 是"最强基线"——"Illusion"论文证明它在大多数任务上击败自动化MAS
2. **AdaptOrch** 是"最佳拓扑选择"——但它未与CoT-SC进行严格消融
3. **RGAO** 是最接近我们设置的工作，但限定于代码生成
4. **LangGraph-CrewAI Hybrid** 代表当前手工优化的巅峰

### 6.4 控制变量

| 变量 | 控制方式 |
|------|---------|
| **底层模型** | 同一实验中所有架构使用相同模型（每模型层级独立实验） |
| **Temperature** | 固定为0（贪婪解码）用于主要实验；0.7用于Self-Consistency采样 |
| **Prompt模板** | 统一任务描述格式；仅架构逻辑不同 |
| **工具集** | 所有架构可访问相同工具（如适用） |
| **重试次数** | 固定最大3次重试（如适用） |
| **上下文窗口** | 不截断（在模型上下文限制内） |

### 6.5 分析计划

#### 分析1：耦合度-优势曲线

绘制每种架构在不同耦合度水平下的性能变化曲线。关键图表：

```
  ACC
   ↑
   │  MAS优势区         MAS持平区        单Agent优势区
   │   (Parallel)      (Sequential)     (CoT-SC/ReAct)
   │    ╲                ╲
   │     ╲___耦合度阈值___╲_______________
   │      ╲              ╲
   │       ╲              ╲
   └───────┴──────────────┴──────────────→ 任务耦合度
          低              中              高
```

#### 分析2：Pareto前沿

为每个（耦合度, 预算）组合绘制准确率-vs-成本的Pareto前沿，标记不同架构的位置。

#### 分析3：架构排序稳定性

使用Kendall's τ评估不同预算水平下架构排序的一致性。

#### 分析4：通信-推理鸿沟的拓扑依赖性

在SILO-BENCH任务上，测量不同拓扑下的推理整合成功率(RIS)。

#### 分析5：统计检验

- 双因素ANOVA（耦合度 × 架构）检验主效应和交互效应
- 事后Tukey HSD确定显著差异的架构对
- Bootstrap置信区间（95%CI, n=1000）

---

## 7. 预期贡献

### 7.1 理论贡献

1. **耦合度-优势关系的形式化**：首次提出并验证"任务耦合度系统性地调节MAS相对优势"的理论框架

2. **通信-推理鸿沟的拓扑缓解**：证明层级式编排可以部分缓解SILO-BENCH发现的推理整合失败，为该问题提供架构层面的解决方案

3. **预算-拓扑交互效应**：揭示预算约束改变最优拓扑排序的机制，将AdaptOrch和RGAO的发现统一到一个更一般的框架中

4. **架构选择的决策边界**：为实践者提供"何时用MAS、何时用单Agent"的基于任务特征的决策指南

### 7.2 实证贡献

1. **首个系统性的多Agent vs 单Agent成本-性能对比**（覆盖7种架构、3种耦合度、3种预算水平）

2. **"Illusion of Multi-Agent Advantage"的边界条件刻画**：找出自动化MAS失败而手工拓扑成功的精确条件

3. **新的评估指标**：成本效率(CE)、通信开销比(COR)、推理整合成功率(RIS)

4. **开源基准测试套件**：可复现的实验配置和评估代码

### 7.3 实践贡献

1. 面向实践者的**架构选择决策树**
2. **预算约束下的最优拓扑推荐表**
3. 识别**反模式**：哪些条件下不应使用MAS

---

## 8. 相关工作与基线详细分析

### 8.1 直接相关的关键论文

| 论文 | 发表 | 与我们工作的关系 | 我们超越的地方 |
|------|------|----------------|--------------|
| **The Illusion of Multi-Agent Advantage** | arXiv:2606.13003 | 证明了自动化MAS通常不敌CoT-SC | 我们系统研究**手工设计拓扑**，找出MAS有效的条件 |
| **AdaptOrch** | arXiv:2602.16873 | 证明拓扑选择 > 模型选择 | 我们加入**成本约束**和**单Agent基线**，完整刻画交互效应 |
| **SILO-BENCH** | ACL 2026 | 发现通信-推理鸿沟 | 我们测试不同**编排拓扑对该鸿沟的缓解效果** |
| **RGAO** | arXiv:2605.05657 | 预算约束的拓扑选择（仅代码生成） | 我们**推广到多种任务类型**，并添加单Agent基线 |
| **Hybrid LangGraph-CrewAI** | IEEE Access 2026 | 手工混合架构实现96.1%成功率 | 我们进行**严格消融**和**多维度对比** |
| **Cost-Effective Autonomy** | Zenodo 2026 | 识别层级式架构的最佳成本-可靠性比 | 我们提供**系统性实验证据**而非生产经验报告 |

### 8.2 间接相关的影响性论文

| 论文 | 相关性 | 如何用于我们的实验 |
|------|--------|------------------|
| **Chain-of-Thought (Wei et al. 2022)** | A1基线的前身 | A1基线的实现基础 |
| **Self-Consistency (Wang et al. 2023)** | A2基线的核心 | k=1,3,5,7的采样策略 |
| **ReAct (Yao et al. 2023)** | A3基线的核心 | Observe-Think-Act循环实现 |
| **Reflexion (Shinn et al. 2023)** | 反思模式的理论基础 | 排除——我们专注于编排对比，反思是正交维度 |
| **MCP-AgentBench (AAAI 2026)** | 低/中耦合任务来源 | M1, M4任务选择 |
| **MAGMA (ACL 2026)** | 记忆架构 | 固定使用统一记忆策略，排除记忆作为混淆变量 |
| **COSMIC (IEEE Feb 2026)** | 层级式编排的参考实现 | A6的实现参考 |

### 8.3 与每篇关键论文的具体实验差异

#### vs "The Illusion of Multi-Agent Advantage"

| 维度 | "Illusion" | 我们的工作 |
|------|-----------|-----------|
| 测试的MAS | 仅自动生成（ADAS, AFlow, MaAS, MAS-Orchestra等） | 手工设计拓扑（Parallel, Sequential, Hierarchical）+ AdaptOrch动态选择 |
| 单Agent基线 | CoT-SC (k=5) | CoT (k=1), CoT-SC (k=3,5,7), ReAct |
| 成本控制 | 事后分析Token消耗 | **事前预算约束**作为实验自变量 |
| 任务多样性 | 数学、QA、代码、搜索 | 增加**耦合度维度**和**SILO-BENCH通信任务** |
| 理论贡献 | 识别MAS失败现象 | **解释失败原因**（耦合度+通信-推理鸿沟）并**提供解决方案**（何时用何拓扑） |

#### vs AdaptOrch

| 维度 | AdaptOrch | 我们的工作 |
|------|----------|-----------|
| 对比基线 | 单模型baseline、MoA、LLM-Blender | 增加**CoT-SC、ReAct**作为单Agent基线 |
| 成本约束 | 无正式预算约束 | **强加的硬Token预算**，测量交互效应 |
| 任务特征分析 | 拓扑选择基于DAG结构 | 增加**耦合度**作为任务特征维度 |
| 失效分析 | 原子任务和全序依赖 | 增加**通信-推理鸿沟**作为失效机制 |

#### vs SILO-BENCH

| 维度 | SILO-BENCH | 我们的工作 |
|------|-----------|-----------|
| 目标 | 定义基准并发现通信-推理鸿沟 | **测试该鸿沟在不同编排拓扑下是否可缓解** |
| 架构 | 仅测试P2P、Broadcast、SFS协议 | 增加**编排拓扑**作为变量（Parallel, Sequential, Hierarchical） |
| 理论 | 识别鸿沟存在 | **解释鸿沟的拓扑依赖性** |

### 8.4 实验框架选择

| 框架 | 用于 | 原因 |
|------|------|------|
| **LangGraph** | A4-A7的主要实现 | 支持所有四种拓扑的原生表达；图结构便于控制 |
| **CrewAI** | A6的备选实现 | 原生Hierarchical支持（但token成本更高） |
| **自实现AdaptOrch** | A7 | 需要复现拓扑选择逻辑；公开论文描述足以复现 |
| **OpenAI/Anthropic API** | A1-A3 | 直接模型调用，无框架开销 |

---

## 9. 风险与缓解策略

### 9.1 风险矩阵

| 风险 | 概率 | 影响 | 缓解策略 |
|------|------|------|---------|
| **耦合度操作化不准确** | 中 | 高 | 先导实验验证耦合度分类；使用SILO-BENCH的通信复杂度作为客观度量；必要时引入合成数据以精确控制耦合度 |
| **AdaptOrch复现困难** | 低 | 中 | 作者提供了详细的算法描述和拓扑选择逻辑；可联系作者获取代码 |
| **"Illusion"结果在我们的设置中不复现** | 中 | 中 | 这是有价值的结果——说明"幻觉"结论的边界条件；如果手工MAS始终胜出，论文叙事调整但贡献仍然成立 |
| **预算约束过于人为** | 中 | 中 | 同时报告不受限预算结果作为参考；从真实生产数据（Google Cloud/MLflow报告）校准预算水平 |
| **API成本过高** | 高 | 高 | 主要实验优先使用开源模型（Qwen3-72B, Llama-4-70B）；仅关键实验（验证前沿模型泛化）使用商业API |
| **实验规模过大无法完成** | 中 | 高 | 分阶段执行：先导实验仅2耦合度×4架构×1模型层级；完整实验按预算分批运行 |

### 9.2 先导实验设计（降低风险）

在投入完整实验前，先运行缩减版先导实验：

```
先导实验矩阵：
  2 耦合度（低, 高）× 4 架构（A2, A4, A6, A7）× 1 预算（中等）× 1 模型（Qwen3-72B）× 5 任务 × 3 重复
  = 2 × 4 × 1 × 1 × 5 × 3 = 120 次运行
```

**先导实验成功标准**：
- 观察到低耦合下MAS (A4) ≥ 单Agent (A2) 的趋势
- 观察到高耦合下单Agent (A2) ≥ MAS (A4/A6) 的趋势
- 交互效应方向与H1一致

如果先导实验不符合预期：重新审视耦合度操作化，调整后再进入完整实验。

---

## 10. 论文大纲

```
1. Introduction
   1.1. The Multi-Agent Paradox — two opposing findings in 2026
   1.2. The Communication-Reasoning Gap — why MAS fails
   1.3. Our thesis: coupling-complexity determines MAS utility

2. Related Work
   2.1. Multi-Agent Orchestration Frameworks
   2.2. Single-Agent Reasoning Methods
   2.3. Agent Evaluation and Benchmarks
   2.4. Cost-Aware Agent Design

3. A Conceptual Framework for Agent Architecture Selection
   3.1. Task Coupling: A Formal Definition
   3.2. Topology Space: The Four Canonical Patterns
   3.3. The Coupling-Complexity Hypothesis
   3.4. Budget-Constraint Interaction

4. Experimental Design
   4.1. Independent Variables: Coupling × Topology × Budget × Model Tier
   4.2. Dependent Variables: Accuracy, Cost, Latency, Communication Overhead
   4.3. Task Suite: 15 Tasks Across 3 Coupling Levels
   4.4. Architectures: 7 Conditions (3 Single-Agent + 4 Multi-Agent)
   4.5. Implementation Details

5. Results
   5.1. Main Effect: Coupling × Architecture Interaction (RQ1, RQ2)
   5.2. Budget-Constrained Performance (RQ3)
   5.3. The Communication-Reasoning Gap Across Topologies (RQ4)
   5.4. The CoT-SC Crossover Point (RQ5)
   5.5. Model Tier Robustness

6. Analysis
   6.1. The Coupling-Threshold Phenomenon
   6.2. Pareto Frontiers: Accuracy vs. Cost
   6.3. When Self-Consistency Beats Orchestration
   6.4. Topology Stability Under Budget Pressure

7. Implications
   7.1. A Decision Tree for Practitioners
   7.2. Redefining the Multi-Agent Advantage
   7.3. Limitations and Future Work

8. Conclusion
```

---

## 附录A：核心创新性声明

1. **首次系统刻画多Agent vs 单Agent的耦合度-优势关系曲线**——填补"The Illusion of Multi-Agent Advantage"和AdaptOrch之间的概念空白

2. **首次揭示通信-推理鸿沟的拓扑依赖性**——将SILO-BENCH的发现从"问题诊断"推进到"解决方案空间"

3. **首次提供预算约束下架构选择的系统性实证研究**——回应0/15基准缺少成本指标的行业批评

4. **首次建立任务结构→最优架构的映射框架**——超越经验规则(heuristics)，提供基于实验证据的决策支持

## 附录B：与主要投稿目标的适配性

| 会议 | 适配性 | 优势 | 挑战 |
|------|--------|------|------|
| **ACL 2027** | ★★★★★ | NLP社区对Agent评估高度关注；SILO-BENCH和MCP-AgentBench均发表于ACL 2026 | NLP社区可能期望更多语言相关任务 |
| **EMNLP 2027** | ★★★★ | 系统性实证研究是该会议的强项 | 截止日期较晚 |
| **ICML 2027** | ★★★★ | 方法学严谨；统计检验完整 | 偏向方法论创新而非实证研究 |
| **NeurIPS 2027** | ★★★ | 数据集和基准轨道适配良好 | 主轨道偏向算法创新 |
| **ICLR 2028** | ★★★ | 可以发展为包含学习方法的框架 | 时间较远 |

**推荐首选：ACL 2027**（最大化领域相关性和影响力）

---

> **提案方法论说明**：本提案通过对2026年Agent架构研究全景的深度分析，识别出三篇关键论文——"The Illusion of Multi-Agent Advantage"(arXiv:2606.13003)、AdaptOrch(arXiv:2602.16873)和SILO-BENCH(ACL 2026)——之间的概念交汇空白，提出"任务耦合度×编排拓扑×预算约束"三维交互效应的系统研究。实验设计覆盖8,505次运行，7种架构，15个任务，3种耦合度水平。

> **建议的后续步骤**：
> 1. 复现AdaptOrch拓扑选择逻辑（预计1-2周）
> 2. 运行先导实验验证H1（预计1-2周）
> 3. 根据先导实验结果调整实验设计
> 4. 执行完整实验（预计4-6周，使用开源模型控制成本）
> 5. 撰写论文（2-3周）
