# Awesome VLA Quantization（VLA 量化论文与资源）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![Status](https://img.shields.io/badge/status-curated-blue)
![Topic](https://img.shields.io/badge/topic-VLA%20Quantization-purple)

> 面向 Vision-Language-Action（VLA）模型量化、压缩、动作离散化与机器人部署的论文与资源列表。

## 目标

本仓库旨在建立一个聚焦 **Vision-Language-Action（VLA）模型量化、压缩与高效机器人部署** 的系统化论文列表和技术地图。它不是普通的 VLA/WAM 论文合集，而是从“如何让 VLA 真正部署到机器人端侧设备”这一问题出发，整理模型侧量化、动作侧量化、压缩后恢复、评测基准和部署场景。

本仓库希望服务两个目标：

1. **学术综述引领**：为 VLA 量化综述、方法比较、技术路线归纳和 open problem 总结提供基础文献框架。
2. **行业研发参考**：为机器人端侧部署、低延迟推理、低显存/低功耗运行、嵌入式机器人控制提供方法选型参考。

本列表以 arXiv `quantization VLA` 检索结果和本地论文资料为种子，人工筛选为核心 VLA 量化、动作量化、低比特压缩、压缩恢复、VLA/WAM 待量化对象和通用量化背景等类别。

## 与通用 VLA/WAM 列表的区别

相比通用 VLA/WAM awesome list，本仓库的定位更垂直：

- **更聚焦**：只围绕 VLA quantization、compression、efficient deployment 展开。
- **更技术路线化**：不仅列论文，还按 VLA 推理链路梳理“量化什么、为什么掉点、如何恢复”。
- **更强调动作侧量化**：单独整理 action tokenizer、VQ action codebook、action discretization，这是 VLA 区别于 LLM/VLM 量化的核心维度。
- **更适合综述写作**：提供 taxonomy、核心论文、背景论文、benchmark、open problems 的组织框架。
- **更适合行业落地**：关注 bit-width、latency、memory、edge robot、task success rate 和 real-robot deployment。

## 服务对象

- **研究者**：快速把握 VLA 量化方向的核心论文、技术脉络和待解决问题。
- **综述作者**：直接复用 taxonomy、paper grouping、method comparison 维度。
- **机器人算法工程师**：选择适合 OpenVLA、Qwen-VLA、RT-2、Octo、π0 等模型的压缩和部署方法。
- **端侧部署团队**：关注 1-bit、sub-4-bit、mixed-bit、quantization-aware pruning 和 recovery 方法。

## 开放问题

- VLA 量化应该优先量化哪些模块：LLM backbone、vision encoder、projector、action head，还是 action tokenizer？
- 普通 LLM/VLM 量化指标能否预测机器人任务成功率下降？
- 如何设计 action-aware calibration，使量化过程直接对动作误差和任务成功率敏感？
- 动作侧量化与模型侧量化如何协同设计？
- 1-bit / sub-4-bit VLA 在真实机器人上是否稳定？
- 压缩后是否需要 RL recovery、distillation 或 adapter-based recovery？
- 不同 benchmark（LIBERO、CALVIN、SimplerEnv、real robot）下的量化鲁棒性是否一致？
- 如何构建 hardware-aware VLA quantization，使方法真正适配边缘机器人芯片？

[English README](README.md)

## 演进路线：从静态量化到自适应低比特具身智能

“从 DuQuant 到 Test-Time Training”已经被整理为更准确的前瞻路线。重点不是说 DuQuant 直接推导出 Test-Time Training，而是：**从 DuQuant 式静态分布校准量化，逐步走向部署时可自适应恢复的低比特 VLA 系统**。

```text
Static Quantization
        ↓
VLA-specific Quantization
        ↓
Action-aware Quantization
        ↓
Post-compression Recovery
        ↓
Test-Time Adaptation
        ↓
World-Model-Guided Adaptive Quantized VLA
```

这条路线对应：

- **DuQuant / SmoothQuant / AWQ / GPTQ**：静态量化阶段，解决大模型权重和激活如何更适合低比特表示。
- **QuantVLA / DA-PTQ / Q-QVLA / QVLA / Mix-QVLA**：VLA-specific quantization 阶段，把 PTQ 迁移到 VLA，并关注动作输出、动作漂移和任务成功率。
- **ActQuant / BitVLA / HBVLA / DyQ-VLA**：action-aware quantization 阶段，进入 low-bit、1-bit、temporal-aware 和 action-aware 量化。
- **RLRC / SQAP-VLA / EaqVLA**：post-compression recovery 阶段，研究压缩后如何恢复任务成功率。
- **Test-Time Training / Adaptation**：部署时根据新环境、新相机、新物体、新 embodiment 进行轻量自适应。
- **World-model-guided recovery**：用世界模型或 WAM 预测下一状态/动作可行性，指导量化 VLA 的测试时恢复。

一句话概括：

```text
从静态量化走向自适应低比特具身智能。
```

详细路线见：[papers/roadmap-duquant-to-ttt.md](papers/roadmap-duquant-to-ttt.md)。

## 目录

- [40–50 篇初版论文列表](papers/paper-list.md)
- [演进路线：从静态量化到自适应低比特具身智能](papers/roadmap-duquant-to-ttt.md)
- [目标](#目标)
- [概览](#概览)
- [与通用 VLA/WAM 列表的区别](#与通用-vlawam-列表的区别)
- [服务对象](#服务对象)
- [开放问题](#开放问题)
- [方法分类](#方法分类)
- [重点论文](#重点论文)
- [VLA 后训练量化](#vla-后训练量化)
- [低比特与极低比特量化](#低比特与极低比特量化)
- [动作量化与动作 Tokenizer](#动作量化与动作-tokenizer)
- [压缩后的恢复与鲁棒性](#压缩后的恢复与鲁棒性)
- [综述与背景](#综述与背景)
- [中文笔记](#中文笔记)
- [贡献方式](#贡献方式)

## 概览

VLA 模型同时包含语言模型、视觉编码器、动作头、动作 tokenizer 与策略解码器。相比普通 LLM/VLM，VLA 量化不仅要保持语义理解能力，还要保持连续控制、动作分布和机器人任务成功率，因此需要更关注动作漂移、尺度校准、低比特部署和压缩后的性能恢复。

本仓库覆盖以下方向：

- VLA 后训练量化（PTQ）；
- 1-bit、sub-4-bit、mixed-bit 等低比特 VLA 压缩；
- 面向模仿学习和机器人控制的 saliency/action-guided quantization；
- vector-quantized action tokenizer 与 action discretization；
- 压缩后的恢复、校准与鲁棒性；
- World Action Model、行为克隆等相关背景。

> 覆盖说明：当前初版基于本地目录 `D:\六个月论文\六个月论文\VLA量化综述` 建立。用户提到的 arXiv 搜索页中“与量化有关”的论文原则上应全部纳入；但本次生成过程中联网读取 GitHub/arXiv 被工具权限拦截，发布前需要再次用 arXiv 页面校准标题、年份、作者、arXiv ID 和代码链接。

## VLA 量化逻辑

VLA 量化不是简单的“LLM 量化 + 机器人策略压缩”。它应沿着 VLA 推理链路来组织：

```text
语言指令 / 任务描述
        ↓
LLM / multimodal reasoning backbone
        ↓
视觉编码器 + projector / cross-modal fusion
        ↓
动作表示：连续动作、action chunk、action token、VQ codebook
        ↓
动作头 / policy decoder
        ↓
机器人执行与闭环反馈
```

因此论文逻辑建议按两条主线梳理：

1. **量化什么**：LLM backbone、vision encoder、projector、action head、action tokenizer、完整 VLA 模型。
2. **解决什么问题**：scale mismatch、quantization drift、低比特精度损失、action distribution shift、机器人任务成功率下降、压缩后恢复。

## 方法分类

| 类别 | 核心问题 | 代表方向 |
| --- | --- | --- |
| VLA 模型量化 | 如何直接压缩完整 VLA 或关键模块 | PTQ、scale calibration、drift-aware quantization、robust quantization |
| 低比特 / 极低比特 | 如何压到 4-bit 以下甚至 1-bit | 1-bit VLA、sub-4-bit、mixed-bit allocation |
| Action-aware quantization | 如何让量化目标对机器人动作更敏感 | action-guided calibration、saliency-aware imitation learning |
| Action tokenization | 如何量化动作空间本身 | VQ action tokenizer、多模态 action tokenizer、action discretization |
| Recovery / robustness | 压缩后如何恢复任务成功率 | RL recovery、post-quantization adaptation、robust objectives |
| Background / benchmarks | 在哪些 VLA 模型和任务上验证 | Qwen-VLA、OpenVLA、RT-2、LIBERO、CALVIN、SimplerEnv |

## 条目格式

统一使用下面格式，接近你给的示例：

```markdown
- **Qwen-VLA**, Qwen-VLA: Unifying Vision-Language-Action Modeling across Tasks, Environments, and Robot Embodiments. arXiv. [arXiv] [Website]
```

如果有代码或中文笔记，则追加 `[Code] [Notes]`。

## arXiv `quantization VLA` 检索结果确认

已读取你导出的 `Arxiv-VLA-Quant合集.txt`，并按你提供的非量化编号进行排除：

```text
1, 3, 5, 7, 8, 10, 11, 12, 13, 16, 18, 20, 22, 23, 24, 25, 27, 36, 37
```

保留下来的核心量化/压缩相关论文包括：

- **Mix-QVLA**, Mix-QVLA: Task-Evidence-Aware Mixed-Precision Quantization of Vision-Language-Action Models. arXiv:2606.19565. [arXiv]
- **Q-QVLA**, Q-QVLA: Robust Quantization for Vision-Language-Action Models via Composite Rotation and Perstep Scaling. arXiv:2605.28803. [arXiv]
- **ActQuant**, ActQuant: Sub-4-bit Action-Guided Quantization for Vision-Language-Action Models. arXiv:2605.24011. [arXiv]
- **DA-PTQ**, DA-PTQ: Drift-Aware Post-Training Quantization for Efficient Vision-Language-Action Models. arXiv:2604.11572. [arXiv]
- **DyQ-VLA**, DyQ-VLA: Temporal-Dynamic-Aware Quantization for Embodied Vision-Language-Action Models. arXiv:2603.07904. [arXiv]
- **LiteVLA-Edge**, LiteVLA-Edge: Quantized On-Device Multimodal Control for Embedded Robotics. arXiv:2603.03380. [arXiv]
- **QuantVLA**, QuantVLA: Scale-Calibrated Post-Training Quantization for Vision-Language-Action Models. arXiv:2602.20309. [arXiv]
- **HBVLA**, HBVLA: Pushing 1-Bit Post-Training Quantization for Vision-Language-Action Models. arXiv:2602.13710. [arXiv]
- **QVLA**, QVLA: Not All Channels Are Equal in Vision-Language-Action Model's Quantization. arXiv:2602.03782. [arXiv]
- **QDepth-VLA**, QDepth-VLA: Quantized Depth Prediction as Auxiliary Supervision for Vision-Language-Action Models. arXiv:2510.14836. [arXiv]
- **SQAP-VLA**, SQAP-VLA: A Synergistic Quantization-Aware Pruning Framework for High-Performance Vision-Language-Action Models. arXiv:2509.09090. [arXiv]
- **VQ-VLA**, VQ-VLA: Improving Vision-Language-Action Models Via Scaling Vector-Quantized Action Tokenizers. arXiv:2507.01016. [arXiv]
- **RLRC**, RLRC: Reinforcement Learning-based Recovery for Compressed Vision-Language-Action Models. arXiv:2506.17639. [arXiv]
- **BitVLA**, BitVLA: 1-bit Vision-Language-Action Models for Robotics Manipulation. arXiv:2506.07530. [arXiv]
- **EaqVLA**, EaqVLA: Encoding-aligned Quantization for Vision-Language-Action Models. arXiv:2505.21567. [arXiv]
- **SAQIL**, Saliency-Aware Quantized Imitation Learning for Efficient Robotic Control. arXiv:2505.15304. [arXiv]
- **QAIL**, Quantization-Aware Imitation-Learning for Resource-Efficient Robotic Control. arXiv:2412.01034. [arXiv]

其中 **HybridVLA** 和 **OpenVLA** 更适合作为背景/待量化对象，而不是核心量化论文。

完整整理见：[papers/paper-list.md](papers/paper-list.md)。

## 重点论文

### VLA 模型量化

- **QuantVLA**, QuantVLA: Scale-Calibrated Post-Training Quantization for Vision-Language-Action Models. arXiv. [arXiv] [Code] [Notes]
  - 逻辑：VLA PTQ；重点解决 scale calibration。
  - 本地来源：`QuantVLA Scale-Calibrated Post-Training Quantization for Vision-Language-Action Models.pdf`。

- **DA-PTQ**, DA-PTQ: Drift-Aware Post-Training Quantization for Efficient Vision-Language-Action Models. arXiv. [arXiv] [Code] [Notes]
  - 逻辑：VLA PTQ；重点处理 quantization drift / action drift。
  - 本地来源：`DA-PTQ Drift-Aware Post-Training Quantization for Efficient Vision-Language-Action Models.pdf`。

- **Ω-QVLA**, Ω-QVLA: Robust Quantization for Vision-Language-Action Models. arXiv. [arXiv] [Code] [Notes]
  - 逻辑：VLA robust quantization；强调压缩后的稳定性。
  - 本地来源：`Ω-QVLA Robust Quantization for Vision-Language-Action Models via.pdf`。

- **MIx-QVLA**, MIx-QVLA: Mixed-bit Quantization for Vision-Language-Action Models. arXiv. [arXiv] [Code] [Notes]
  - 逻辑：mixed-bit allocation；在不同模块/层之间分配不同 bit-width。
  - 本地来源：`MIx-QVLA 17 Jun 2606.19565v1.pdf`。

- **BitVLA**, BitVLA: 1-bit Vision-Language-Action Models for Robotics Manipulation. arXiv. [arXiv] [Code] [Notes]
  - 逻辑：极低比特；把 VLA 压缩到 1-bit 级别。
  - 本地来源：`BitVLA 1-bit Vision-Language-Action Models for Robotics Manipulation.pdf`。

- **ActQuant**, ActQuant: Sub-4-bit Action-Guided Quantization for Vision-Language-Action Models. arXiv. [arXiv] [Code] [Notes]
  - 逻辑：action-guided quantization；用动作敏感性指导 sub-4-bit 量化。
  - 本地来源：`ActQuant Sub-4-bit Action-Guided Quantization for Vision-Language-Action Models.pdf`。

- **RLRC**, RLRC: Reinforcement Learning-based Recovery for Compressed Vision-Language-Action Models. arXiv. [arXiv] [Code] [Notes]
  - 逻辑：压缩后恢复；用 RL 恢复压缩 VLA 的任务成功率。
  - 本地来源：`RLRC Reinforcement Learning-based Recovery for Compressed Vision-Language-Action Models.pdf`。

### 动作量化与 Action Tokenizer

- **VQ-VLA**, VQ-VLA: Improving Vision-Language-Action Models via Scaling Vector-Quantized Action Tokenizers. ICCV 2025. [arXiv] [Website] [Code] [Notes]
  - 逻辑：量化动作空间；通过 vector-quantized action tokenizer 改进 VLA。
  - 本地来源：`VQ-VLA Improving Vision-Language-Action Models via Scaling Vector-Quantized Action Tokenizers（ICCV2025）.pdf`。

- **X-Tokenizer**, X-Tokenizer: A Multimodal Action Tokenizer for Vision-Language-Action Pretraining. arXiv. [arXiv] [Website] [Code] [Notes]
  - 逻辑：多模态 action tokenizer；服务 VLA 预训练。
  - 本地来源：`X-Tokenizer A Multimodal Action Tokenizer for Vision-Language-Action Pretraining.pdf`。

- **Behavior Cloning with Action Quantization**, Understanding Behavior Cloning with Action Quantization. arXiv. [arXiv] [Code] [Notes]
  - 逻辑：解释动作量化如何影响 behavior cloning。
  - 本地来源：`Understanding Behavior Cloning with Action Quantization.pdf`。

### 机器人策略量化 / 模仿学习量化

- **SAQIL**, Saliency-Aware Quantized Imitation Learning for Efficient Robotic Control. arXiv. [arXiv] [Code] [Notes]
  - 逻辑：显著性感知的量化模仿学习；是 VLA 量化的近邻方法。
  - 本地来源：`Saliency-Aware Quantized Imitation Learning for Efficient Robotic Control.pdf`。

### VLA Backbone / 待量化对象

- **Qwen-VLA**, Qwen-VLA: Unifying Vision-Language-Action Modeling across Tasks, Environments, and Robot Embodiments. arXiv. [arXiv] [Website]

- **OpenVLA**, OpenVLA: An Open-Source Vision-Language-Action Model. arXiv 2024. [arXiv] [Website] [Code]

- **RT-2**, RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control. arXiv 2023. [arXiv] [Website]

- **Octo**, Octo: An Open-Source Generalist Robot Policy. arXiv 2024. [arXiv] [Website] [Code]

- **π0**, π0: A Vision-Language-Action Flow Model for General Robot Control. arXiv. [arXiv] [Website]

## 详细列表

完整 40–50 篇初版列表见：[papers/paper-list.md](papers/paper-list.md)

## 综述与背景

详见：[papers/survey.md](papers/survey.md)

- **VLA 量化综述 / Review Notes**.  
  *本地来源：* `综述.pdf`。

- **MotuBrain: An Advanced World Action Model**.  
  *重点：* 与具身基础模型相关的 World Action Model 背景。  
  *本地来源：* `MotuBrain  An Advanced World Action Model.pdf`。

## 中文笔记

本地目录还包含以下中文翻译/笔记，可在私有文档中链接，或进一步整理为中文摘要：

- `7.QuantVLA_CN.pdf`
- `8.QVLA中文.pdf`
- `MixQVLA_CN.pdf`
- `X-Tokenizer-ZH.pdf`
- `RLRC_CN.pdf`
- `ACT_Quant_CN.pdf`
- `J-bit_zh_CN.pdf`
- `MotuBrain_CN.pdf`
- `Understanding _CN.pdf`

## 贡献方式

新增论文时建议包含：

1. 标题、作者、年份、venue 或 arXiv ID；
2. paper、code、project page、中文笔记链接；
3. 方法类别与量化对象；
4. bit-width / compression setting；
5. 评测的 VLA 模型和机器人 benchmark。

## 发布前 TODO

- [ ] 重新检查 arXiv 搜索结果，确保所有与 VLA 量化相关的论文都纳入。
- [ ] 添加官方 paper/code/project 链接。
- [ ] 校准年份、venue、作者、arXiv ID、benchmark 和 bit-width。
- [ ] 增加类似参考 awesome list 的 timeline / recent update 区块。
