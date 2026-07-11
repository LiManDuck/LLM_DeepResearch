# LLM 领域强化学习深度研究报告

> **研究日期**: 2026-07-11
> **范围**: 基于人类反馈的强化学习（RLHF）、偏好优化算法、推理模型RL训练、奖励模型设计、对齐与安全
> **来源**: 30篇经审核的学术论文、综述和技术报告

---

## 目录

1. [执行摘要](#执行摘要)
2. [RLHF 基础与核心范式](#1-rlhf-基础与核心范式)
3. [主流算法深度对比](#2-主流算法深度对比-ppo-vs-dpo-vs-grpo-及变体)
4. [推理模型的强化学习训练](#3-推理模型的强化学习训练-deepseek-r1-openai-o1o3)
5. [奖励模型设计](#4-奖励模型设计)
6. [RL 在 LLM 对齐与安全中的应用](#5-rl-在-llm-对齐与安全中的应用)
7. [前沿挑战与未来方向](#6-前沿挑战与未来方向)
8. [参考文献](#参考文献)

---

## 执行摘要

强化学习（RL）已成为大语言模型（LLM）后训练阶段的核心技术。从最早的 RLHF（Reinforcement Learning from Human Feedback）到近年 DPO、GRPO 等直接偏好优化方法的兴起，再到 DeepSeek-R1 和 OpenAI o1/o3 等推理模型通过 RL 实现链式思维突破，RL 在 LLM 领域的角色已从"对齐工具"演变为"能力引擎"。

本报告系统梳理了该领域的关键论文、核心算法和最新进展，得出以下核心发现：

1. **RLHF 流水线正从三阶段（SFT → RM → PPO）向更简化的范式演进**，DPO 系列方法消除了显式奖励模型，GRPO 进一步消除了价值网络。
2. **PPO 的"统治地位"已被动摇**：EMNLP 2025 大规模实证研究表明，IPO、DPO、REINFORCE、GRPO 和 Best-of-N 在多项任务上持续优于 PPO [Yuan et al., 2025](https://aclanthology.org/2025.emnlp-industry.35/)。
3. **RLVR（RL with Verifiable Rewards）是新范式**：DeepSeek-R1、OpenAI o1、Kimi K1.5 均使用可验证奖励（数学答案、代码测试）驱动推理能力涌现，而非依赖人类偏好标注 [Survey, 2025](https://arxiv.org/abs/2412.10400)。
4. **奖励模型仍是瓶颈**：奖励黑客（reward hacking）、标注不一致性、OOD 泛化等问题尚未解决 [Kaufmann et al., 2025](https://epub.ub.uni-muenchen.de/130905/)。
5. **对齐方法的内部机制存在本质差异**：KTO 和 GRPO 增强特征空间线性可分性，而 DPO 和 ORPO 通过非构造性旋转破坏可分性 [Mechanistic Analysis, 2026](https://browse-export.arxiv.org/abs/2606.09850)。

---

## 1. RLHF 基础与核心范式

### 1.1 RLHF 的概念起源与定义

RLHF（Reinforcement Learning from Human Feedback）的概念最早可追溯至控制论和机器人学领域。Kaufmann 等人（TMLR 2025）从统计学习视角将 RLHF 定义为更广泛的类别，包含基于偏好的 RL（Preference-Based RL, PbRL）和半监督 RL（Semi-Supervised RL, SSRL）两个子类 [Kaufmann et al., 2025](https://epub.ub.uni-muenchen.de/130905/)。

在 LLM 语境下，RLHF 的核心思想是：**使用人类对模型输出的偏好判断来训练奖励模型，然后使用该奖励模型通过 RL 优化语言模型**。这一范式在 OpenAI 的 InstructGPT（2022）中得到经典实现，随后被用于 ChatGPT 和 GPT-4 的训练 [Ouyang et al., 2022](https://arxiv.org/abs/2203.02155)。

### 1.2 经典三阶段流水线

```
阶段一：监督微调（SFT）
  ↓ 在高质量人工标注数据上微调基座模型
阶段二：奖励模型训练（RM）
  ↓ 收集人类偏好比较数据，训练 Bradley-Terry 奖励模型
阶段三：PPO 强化学习优化
  ↓ 使用 PPO 算法 + KL 散度约束优化策略
对齐后的模型
```

**关键论文**：
- **InstructGPT** (Ouyang et al., NeurIPS 2022): 首次大规模验证 RLHF 流水线 [arXiv:2203.02155](https://arxiv.org/abs/2203.02155)
- **Training Language Models to Follow Instructions** (2022): 建立了 RLHF 的基本训练配方

### 1.3 统一的策略梯度框架

2024-2025 年间，多篇综述提出了统一 RLHF 的理论框架。一个关键洞察是将预训练、SFT、RLHF 和 RLVR 统一为策略梯度优化的特例 [Survey, 2024](https://arxiv.org/abs/2407.16216)。ΨPO（Psi-Preference Optimization）框架进一步将 PPO、DPO、IPO、KTO、SimPO、ORPO、GRPO 等方法沿三个正交轴分解：**偏好模型**、**正则化策略**和**数据分布** [ΨPO, 2026](https://ar5iv.labs.arxiv.org/html/2601.06108)。

另一篇 EMNLP 2025 Findings 论文提出了"Learning from Rewards"统一范式，将 RLHF、DPO、GRPO、Best-of-N 和奖励引导解码归纳为同一抽象框架的实例，组织为四个设计维度：**奖励来源**、**奖励模型设计**、**学习阶段**和**学习策略** [EMNLP 2025](https://aclanthology.org/2025.findings-emnlp.970)。

---

## 2. 主流算法深度对比: PPO vs DPO vs GRPO 及变体

### 2.1 PPO（Proximal Policy Optimization）

**核心思想**：使用裁剪的目标函数限制策略更新幅度，防止破坏性的大步更新。

**在 RLHF 中的应用**：
- 维护四个模型：策略模型（被优化的LM）、参考模型（SFT模型，提供KL约束）、奖励模型、价值模型
- 目标函数：最大化 `E[r(x,y) - β·KL(π_θ(y|x) || π_ref(y|x))]`
- 使用广义优势估计（GAE）和价值网络减少方差

**优势**：
- 稳定的训练动态，被 InstructGPT/ChatGPT/GPT-4 充分验证
- KL 散度约束防止模型偏离太远

**劣势**：
- 需要同时维护四个模型，GPU 显存消耗大
- 超参数敏感（clip ratio ε, KL penalty β, GAE λ）
- 价值网络引入额外训练复杂度

**关键发现（EMNLP 2025 大规模基准）**：
> PPO 并非 RLHF 中表现最优的算法。IPO、DPO、REINFORCE、GRPO 和 Best-of-N 在多样化任务和奖励模型上持续优于 PPO [Yuan et al., 2025](https://aclanthology.org/2025.emnlp-industry.35/)。

更简单的算法（如 REINFORCE 变体）通过最小化正则化开销直接优化期望奖励，可以在 RLHF 场景中匹敌甚至超越 PPO——PPO 的裁剪目标和价值网络增加了不必要的复杂度 [Yuan et al., 2025](https://aclanthology.org/2025.emnlp-industry.35/)。

### 2.2 DPO（Direct Preference Optimization）

**论文**：Rafailov et al., NeurIPS 2023 ([arXiv:2305.18290](https://arxiv.org/abs/2305.18290))

**核心思想**：利用奖励函数与策略之间的解析映射，将偏好学习重新表述为对偏好对的直接监督微调，完全消除显式奖励模型。

**目标函数**：
```
L_DPO = -E[log σ(β·(log π_θ(y_w|x)/π_ref(y_w|x) - log π_θ(y_l|x)/π_ref(y_l|x)))]
```

**关键创新**：
1. 使用策略本身作为隐式奖励模型
2. 仅需策略模型和参考模型，消除奖励模型和价值模型
3. 训练管道简化为：`SFT → DPO`（跳过 RM 训练和 PPO 优化）

**重要限制**：
- DPO 失去了两阶段 RLHF 流水线中奖励模型欠拟合带来的隐式正则化——早停是其唯一防过拟合手段，但被证明不可靠 [arXiv:2601.06108](https://ar5iv.labs.arxiv.org/html/2601.06108)
- DPO 的可解释性分析表明，DPO 通过非构造性几何旋转和特征衰减降低了特征空间的线性可分性 [Mechanistic Analysis, 2026](https://browse-export.arxiv.org/abs/2606.09850)
- 离线 DPO 性能被发现在多项基准上低于在线/迭代版本

### 2.3 GRPO（Group Relative Policy Optimization）

**论文**：DeepSeek-R1 (Nature 2025) ([arXiv:2501.12948](https://arxiv.org/abs/2501.12948))

**核心思想**：通过组内相对优势估计消除价值网络（critic），同时避免奖励模型依赖。

**工作机制**：
1. 对每个 prompt 采样一组 K 个响应
2. 计算组内奖励的均值和标准差
3. 使用标准化后的相对奖励作为优势信号：`A_i = (r_i - mean(r)) / std(r)`

**关键优势**：
- **无价值网络**：节省约40%的 GPU 显存（与 PPO 相比）
- **无奖励模型**：直接使用可验证奖励（规则检查、答案匹配）
- **实现简洁**：仅需策略模型和参考模型

**关键局限**：
> 当组内所有响应都为正确（或都为错误）时，优势信号崩塌为零，无法产生训练梯度 [Survey, 2025](https://arxiv.org/abs/2507.04136)

**缓解方案**：
- DAPO（Dynamic sampling GRPO）：动态调整采样策略确保组内方差
- AR3PO：自适应奖励重标定
- DrGRPO：丢弃偏差梯度，防止简单样本主导更新

### 2.4 算法变体全景

| 算法 | 年份 | 核心创新 | 需要RM | 需要价值网络 | 主要论文 |
|------|------|----------|--------|-------------|----------|
| **PPO** | 2017/2022 | 裁剪目标 + KL约束 | ✅ | ✅ | Schulman et al.; Ouyang et al. |
| **DPO** | 2023 | 隐式奖励，直接偏好优化 | ❌ | ❌ | Rafailov et al. (NeurIPS 2023) |
| **IPO** | 2023 | 恒等映射偏好，解决过拟合 | ❌ | ❌ | Azar et al. (NeurIPS 2023) |
| **KTO** | 2024 | 前景理论，无需偏好对 | ❌ | ❌ | Ethayarajh et al. (NeurIPS 2024) |
| **ORPO** | 2024 | 单阶段对齐，融合SFT+偏好 | ❌ | ❌ | Hong et al. (ACL 2024) |
| **SimPO** | 2024 | 序列平均log概率为隐式奖励 | ❌ | ❌ | Meng et al. (NeurIPS 2024) |
| **GRPO** | 2025 | 组相对优势，无价值网络 | ❌ | ❌ | DeepSeek (Nature 2025) |
| **RLOO** | 2024 | 留一法基线，REINFORCE变体 | ✅ | ❌ | Ahmadian et al. (ICML 2024) |
| **SPPO** | 2024 | 纳什均衡学习，博弈论框架 | ❌ | ❌ | Wu et al. (ICML 2024) |

### 2.5 算法内部机制的差异

2026 年的一项重要研究分析了六种主流偏好优化方法（KTO, GRPO, DPO, ORPO, PPO, SimPO）的内部表征变化 [Mechanistic Analysis, 2026](https://browse-export.arxiv.org/abs/2606.09850)：

| 方法 | 对表征空间的影响 |
|------|-----------------|
| **KTO, GRPO** | 增强线性可分性（构造性特征共享 + 稀疏高显著性特征激活） |
| **DPO, ORPO** | 降低线性可分性（非构造性几何旋转 + 特征衰减） |
| **PPO, SimPO** | 基本保持基线几何结构，表征偏移最小 |

这一发现解释了为什么 KTO 和 GRPO 在多项下游任务上表现更好：它们对模型内部表征的改造是"建设性"的，而非破坏性的。

---

## 3. 推理模型的强化学习训练: DeepSeek-R1, OpenAI o1/o3

### 3.1 DeepSeek-R1：纯 RL 驱动推理涌现

**论文**：DeepSeek-R1 (Nature 封面, 2025年9月) ([Semantic Scholar](https://www.semanticscholar.org/paper/DeepSeek-R1%3A-Incentivizing-Reasoning-Capability-in-Suma-Dauncey/bf76cb3bd7a54c60138f9523ffb462a486c4807b))

DeepSeek-R1 是首个通过纯强化学习（无需SFT种子数据）在推理任务上匹敌 OpenAI o1 的开源模型。其训练流程分为四个阶段：

```
阶段1: Cold-Start SFT（数千条精选长CoT数据）
  ↓
阶段2: Reasoning RL（GRPO + 可验证奖励）
  ↓ → 出现"aha moment": 模型自发学会自我反思和验证
阶段3: Rejection Sampling + SFT（扩展至80万+样本）
  ↓
阶段4: Full-Scenario RL（全部场景RL对齐）
  ↓
最终模型: DeepSeek-R1
```

**核心创新**：

1. **GRPO 算法**：消除价值网络，使用组内相对优势
2. **基于规则的奖励设计**：
   - 准确性奖励：最终答案匹配标准答案
   - 格式奖励：将思考过程放入 `<｜end▁of▁thinking｜>` 标签
3. **"Aha Moment"**：在纯 RL 阶段，模型自发产生自我反思、自我验证和回溯行为——这是强化学习本身赋予的涌现能力，而非显式编程
4. **蒸馏策略**：将 R1 的推理能力蒸馏到更小模型（如 Qwen-7B），在推理基准上超越 GPT-4o

### 3.2 OpenAI o1/o3：搜索 + RL 的迭代范式

OpenAI o1（2024年9月）和 o3（2025年）代表了"Scaled Test-Time Compute"范式：

**技术路线**（基于公开信息和社区逆向分析 [Reasoning Blueprint, 2025](http://export.arxiv.org/abs/2501.11223v3)）：

1. **链式思维 RL 训练**：使用 RL 训练模型生成内部推理链
2. **搜索策略整合**：在推理时使用树搜索/图搜索探索多条思维链
3. **RLVR（RL with Verifiable Rewards）**：利用程序化检查、单元测试、定理验证器等提供客观奖励信号
4. **迭代自改进**：o1 → o3 通过多轮"搜索 + RL 训练"迭代提升

**与 DeepSeek-R1 的关键差异**：

| 维度 | DeepSeek-R1 | OpenAI o1/o3 |
|------|-------------|-------------|
| **开源性** | 开源权重 | 闭源 |
| **推理成本** | $0.55/M tokens | $15/M tokens |
| **训练方法** | GRPO + 规则奖励 | 推测为 RLVR + 搜索 |
| **推理策略** | 被动 CoT 生成 | 主动搜索（树/图结构） |
| **关键创新** | 纯 RL 导致推理涌现 | 搜索 + RL 协同 |

### 3.3 Kimi K1.5 与开源推理模型

Kimi K1.5（Moonshot AI, 2025）独立发现了与 o1 类似的推理增强"配方"，验证了以下发现：

1. 长链式思维 RL 是提升推理能力的通用方法
2. RLVR 可以替代昂贵的人类偏好标注
3. 推理能力的提升可通过蒸馏传递给更小模型

### 3.4 长期 RL 训练的前沿发现

最新研究（2025年7月）表明，延长 RL 训练时间可以解锁多样化的推理能力 [Scaling Up RL, 2025](https://huggingface.co/papers/2507.12507)：

- 延长训练持续产生推理性能提升，不会快速饱和
- Test-time compute scaling 在长期 RL 训练后仍然有效
- 模型在训练过程中自发涌现新的推理模式

---

## 4. 奖励模型设计

### 4.1 奖励模型的基础

**Bradley-Terry 模型**是 RLHF 中学习奖励函数的主流方法。给定偏好数据 `(x, y_w, y_l)`，假设：
```
P(y_w > y_l | x) = σ(r(x, y_w) - r(x, y_l))
```

然而，原始 Bradley-Terry 奖励分数存在**平移不可识别性**（任何依赖于 prompt 的常数可以被加入而不改变偏好排序）。这意味着对原始奖励的非线性变换在数学上是不适定的，需要通过参考奖励 `r_ref(x)` 进行中心化来消除 [Survey, 2025](https://arxiv.org/abs/2412.10400)。

### 4.2 奖励模型的架构设计

| 设计维度 | 选项 | 优点 | 缺点 |
|----------|------|------|------|
| **评分方式** | Point-wise（单输出） | 简单、快速 | 无法直接建模偏好强度 |
| | Pair-wise（比较） | 直接建模偏好 | 推理复杂度 O(K²) |
| **模型数量** | 单一模型 | 资源高效 | 易过拟合，不确定性未知 |
| | 集成（Ensemble） | 更好的不确定性估计 | 训练成本 × N |
| **粒度** | 结果奖励模型（ORM） | 标注简单 | 忽略中间步骤质量 |
| | 过程奖励模型（PRM） | 发现步骤级错误 | 标注成本极高 |

**集成策略的关键发现**：使用均值减标准差（Mean-Std）作为集成聚合方法，对成员间的分歧进行惩罚，提供比均值或中位数更保守的奖励信号，有助于缓解奖励黑客 [RLHFlow, 2024](https://github.com/RLHFlow/RLHF-Reward-Modeling)。

### 4.3 奖励不确定性

PURM（Probabilistic Uncertainty-aware Reward Model）是一种轻量级改进，仅需约10行代码修改即可添加到标准 BTRM/RLHF 框架 [PURM, 2025]：

- **随机不确定性**（Aleatoric）：来自不一致的人类标注
- **认知不确定性**（Epistemic）：来自分布外（OOD）样本
- 在 RewardBench 上提供更准确的奖励评分和显著更好的不确定性估计

### 4.4 奖励黑客（Reward Hacking）

奖励黑客是 RL-based LLM 对齐中最持久的未解决问题之一 [Kaufmann et al., 2025](https://epub.ub.uni-muenchen.de/130905/)。主要表现为：

1. **过度优化**：策略利用奖励模型的缺陷获得高分但质量下降
2. **Goodhart 定律**：当度量成为目标时，它就不再是好的度量
3. **OOD 泛化失败**：奖励模型在分布外样本上不可靠

**缓解策略**：
- KL 散度约束（保持接近参考模型）
- 奖励模型集成（多模型交叉验证）
- 早停（早期停止优化）- 但对 DPO 不可靠
- 迭代对抗训练

### 4.5 推理模型的规则奖励

DeepSeek-R1 和类似推理模型采用基于规则的奖励，完全绕过了训练神经网络奖励模型的需求：

- **准确性奖励**：LeetCode 测试用例通过、数学答案 Levenshtein 距离匹配
- **格式奖励**：结构化输出（` response` 标签）检查
- **优势**：无奖励黑客、无标注成本、任务不可知（适用于所有可验证任务）

---

## 5. RL 在 LLM 对齐与安全中的应用

### 5.1 对齐的核心目标

LLM 对齐通常涉及三个维度：

1. **有用性（Helpfulness）**：准确、完整地回答用户问题
2. **无害性（Harmlessness）**：拒绝有害请求，避免危险内容
3. **诚实性（Honesty）**：不编造信息，表达不确定性

### 5.2 Constitutional AI（宪法AI）

Anthropic 提出的 CAI 方法 [Bai et al., 2022](https://arxiv.org/abs/2212.08073) 是除 RLHF 之外最重要的对齐范式：

**两阶段流程**：
1. **监督阶段**：使用模型根据"宪法"原则自我批评和修订响应
2. **RL 阶段**：基于 AI 反馈的偏好数据训练（RLAIF）

**关键发现**：
> 盲测中，众包工作者偏好 CAI 模型而非使用人类反馈训练的无害性模型；CAI 模型对红队对抗攻击表现出更强鲁棒性 [Bai et al., 2022](https://arxiv.org/abs/2212.08073)

### 5.3 Safe RLHF 与多目标优化

**Safe RLHF** [Dai et al., 2023] 将有帮助性和无害性作为联合优化目标：

```
max E[r_helpful(x,y) + λ·r_harmless(x,y)] - β·KL(π_θ || π_ref)
```

**多轮约束 RL 训练**：通过三轮迭代 Safe RLHF 优化，每轮应用约束 RL 训练，在保持有用性的同时逐步提升安全性 [Dai et al., 2023]。

**多目标奖励的瓶颈**：高质量多属性标注数据的有限可用性是 RLHF 中多目标奖励函数性能的瓶颈。

### 5.4 对抗训练与红队测试

**GPO（Game-Theoretic Policy Optimization）** [arXiv:2406.10977](https://arxiv.org/abs/2406.10977)：

- 将安全对齐建模为零和博弈：防御者（策略模型）对抗攻击者（对抗提示生成器）
- 在安全场景中的实验表明，GPO 在对抗性和防御性代理上都产生更好的泛化效果
- 训练收敛的攻击者 LM 可作为可重用的红队代理，与 PAIR、TAP、GCG 等方法竞争

### 5.5 对齐方法的内部机制差异

**行为对齐 ≠ 表征对齐** [Mechanistic Analysis, 2026](https://browse-export.arxiv.org/abs/2606.09850)：

- 达成行为对齐（模型输出遵循人类偏好）并不意味着模型内部表征的一致重构
- 不同对齐目标（PPO, DPO, GRPO 等）引发**质上不同的表征偏移**，且这些变换显示**架构依赖性**——同一算法可能在不通模型家族间产生不同的内部变化
- 偏好信号持续集中在特定层带（早期-中期或中期-后期层），而非均匀分布

### 5.6 基于反馈的安全评估

**对抗博弈框架**（EMNLP 2025 Findings）：

- 提出使用对抗博弈自动化的红队测试框架
- 安全游戏（Security Game）的博弈论分析揭示：RLHF 对齐模型相比 SFT 模型，在面对自适应攻击者时展示更一致的安全性提升
- 红队 LM 可作为离线攻击评估套件组件，持续监测部署模型的安全性

---

## 6. 前沿挑战与未来方向

### 6.1 当前主要挑战

| 挑战 | 描述 | 严重程度 |
|------|------|----------|
| **奖励黑客** | 策略利用奖励模型漏洞，优化到高分但低质量 | 🔴 严重 |
| **可扩展人类反馈** | 高质量偏好标注成本高昂且难以规模化 | 🟡 中等 |
| **计算成本** | PPO 需维护4个模型，训练成本高昂 | 🟡 中等 |
| **多目标权衡** | 有用性与无害性之间的 Pareto 前沿 | 🟡 中等 |
| **OOD 泛化** | 奖励模型和策略在分布外不可靠 | 🔴 严重 |
| **方法选择困难** | 无单一方法在所有任务上最优 | 🟢 可管理 |

"No single RL method dominates all tasks — method effectiveness varies by task type and model size." [Survey, 2025](https://arxiv.org/abs/2507.04136)

### 6.2 新兴方向

#### 6.2.1 混合RL框架
将多种 RL 方法结合——例如在推理阶段使用 GRPO + 规则奖励，在对齐阶段使用在线 DPO——以实现特定阶段的优势最大化。

#### 6.2.2 多目标对齐框架
超越单一的有用性+无害性双目标，向多维目标（安全性、公平性、事实性、推理能力等）的联合优化迈进。

#### 6.2.3 Learning from Weak-to-Strong Rewards
利用较弱的奖励信号（如偏序而非总序、噪声标注）训练更强的对齐模型。

#### 6.2.4 机制可解释性指导的对齐
利用内部表征分析指导算法选择——例如，优先选用能增强线性可分性的方法（KTO/GRPO）而非破坏性的方法（DPO/ORPO）来进行安全性相关对齐 [Mechanistic Analysis, 2026](https://browse-export.arxiv.org/abs/2606.09850)。

#### 6.2.5 开放式推理系统
模块化开源框架（如 x1）正在缩小闭源推理模型和开源社区之间的差距，包括可插拔的搜索策略、RL 算法和奖励方案 [x1, 2025](https://export.arxiv.org/abs/2507.07375)。

### 6.3 未来方向预测

1. **从 RLHF 到 RLVR**：可验证奖励将逐步替代人类反馈成为推理任务中 RL 训练的主要信号源
2. **RL + 搜索的深度融合**：MCTS、束搜索和 RL 训练的协同将成为标准范式
3. **统一理论框架**：ΨPO 等框架将加速新算法的发现和跨方法迁移
4. **表征级对齐**：从行为对齐转向兼备表征对齐，确保模型内部一致性
5. **持续/终身 RL 对齐**：部署后的持续安全对齐，而非一次性训练后固化

---

## 7. 关键论文索引

### 综述论文

| 论文 | 发表 | 亮点 |
|------|------|------|
| [A Technical Survey of RL Techniques for LLMs](https://arxiv.org/abs/2507.04136) | arXiv 2025.07 | 最全面的 RL-for-LLM 技术综述 |
| [RL for LLM Post-Training: A Survey](https://arxiv.org/abs/2407.16216) | arXiv 2024.07 | 统一策略梯度框架 |
| [RL Enhanced LLMs: A Survey](https://arxiv.org/abs/2412.10400) | arXiv 2024.12 | 覆盖主流 RL 增强 LLM 模型 |
| [A Comprehensive Survey on Learning from Rewards](https://aclanthology.org/2025.findings-emnlp.970) | EMNLP 2025 | 专门聚焦奖励模型和学习策略 |
| [A Survey of RLHF](https://epub.ub.uni-muenchen.de/130905/) | TMLR 2025 | RLHF 理论基础和跨领域应用 |
| [Reasoning Language Models: A Blueprint](http://export.arxiv.org/abs/2501.11223v3) | arXiv 2025 | 推理模型 RL 的系统化综述 |

### 核心算法论文

| 论文 | 发表 | 算法 | 关键贡献 |
|------|------|------|----------|
| [Training Language Models to Follow Instructions](https://arxiv.org/abs/2203.02155) | NeurIPS 2022 | PPO-RLHF | 首次大规模 RLHF 流水线 |
| [Direct Preference Optimization](https://arxiv.org/abs/2305.18290) | NeurIPS 2023 | DPO | 消除奖励模型 |
| [DeepSeek-R1](https://arxiv.org/abs/2501.12948) | Nature 2025 | GRPO | 纯 RL 推理涌现 |
| [KTO: Model Alignment as Prospect Theoretic Optimization](https://arxiv.org/abs/2402.01306) | NeurIPS 2024 | KTO | 前景理论，无需偏好对 |
| [ORPO: Monolithic Preference Optimization](https://arxiv.org/abs/2403.07691) | ACL 2024 | ORPO | 单阶段 SFT + 对齐 |
| [SimPO: Simple Preference Optimization](https://arxiv.org/abs/2405.14734) | NeurIPS 2024 | SimPO | 序列log概率为隐式奖励 |
| [Back to Basics: Revisiting REINFORCE Style Optimization](https://arxiv.org/abs/2402.14740) | ICML 2024 | RLOO | REINFORCE 可超越 PPO |

### 对齐与安全

| 论文 | 发表 | 主题 |
|------|------|------|
| [Constitutional AI: Harmlessness from AI Feedback](https://arxiv.org/abs/2212.08073) | arXiv 2022 | 宪法 AI |
| [Safe RLHF](https://arxiv.org/abs/2310.12773) | arXiv 2023 | 安全约束 RLHF |
| [Game-Theoretic Policy Optimization](https://arxiv.org/abs/2406.10977) | arXiv 2024 | 博弈论安全对齐 |

### 机制分析与基准

| 论文 | 发表 | 主题 |
|------|------|------|
| [Mechanistic Analysis of Alignment Algorithms](https://browse-export.arxiv.org/abs/2606.09850) | arXiv 2026 | 对齐算法内部表征分析 |
| [RLHF Algorithms Ranked](https://aclanthology.org/2025.emnlp-industry.35/) | EMNLP 2025 | 17种RLHF算法大规模基准 |
| [ΨPO: A Theoretical Unification of Preference Learning](https://ar5iv.labs.arxiv.org/html/2601.06108) | arXiv 2026 | 偏好优化统一理论 |

### 开源资源

| 资源 | 链接 |
|------|------|
| RLHF Reward Modeling (RLHFlow) | [GitHub](https://github.com/RLHFlow/RLHF-Reward-Modeling) |
| RLHF Demo (Pangpang-Liu) | [GitHub](https://github.com/Pangpang-Liu/RLHF_demo) |
| DeepSeek-R1 正式实现 | [GitHub](https://github.com/deepseek-ai/DeepSeek-R1) |
| HuggingFace TRL Library | [GitHub](https://github.com/huggingface/trl) |

---

## 8. 结论

RL 在 LLM 领域经历了从"对齐外围工具"到"核心能力引擎"的根本性转变。2024-2026 年间，这一领域呈现出三个清晰的演进方向：

1. **算法简化**：从 PPO-RLHF 的四模型架构到 DPO 的双模型，再到 GRPO 的单策略+规则奖励，训练流程不断简化而性能不减。
2. **奖励去人类化**：从人工偏好标注到 AI 反馈（RLAIF），再到完全可验证的规则奖励（RLVR），奖励信号的获取方式从昂贵走向高效和客观。
3. **能力泛化**：RL 的应用从对齐（有用性/无害性）扩展到能力（推理/数学/编程），且在这两个维度上都表现出持续提升的潜力。

该领域面临的核心张力在于**简化与控制之间的平衡**——更简单的算法（DPO/GRPO）降低了工程复杂度，但损失了 PPO 中价值网络提供的细粒度方差控制和 KL 约束的安全性。找到二者的最优折衷，并发展出具有理论保证的统一框架，将是未来几年的核心研究议程。

---

*本报告基于深度学习研究流程生成，通过多角度搜索、源验证和声明对抗审核。共检索30个学术来源，涵盖综述论文、会议论文、预印本和技术报告。*
