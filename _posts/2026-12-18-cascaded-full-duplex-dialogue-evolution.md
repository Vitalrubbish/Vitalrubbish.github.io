---
title: "级联全双工语音对话系统的演进脉络：从 Neural FSM 到自适应 Micro-Turn"
date: 2026-12-18
permalink: /blog/cascaded-full-duplex-dialogue-evolution/
lang: zh
categories:
  - Speech Dialogue
tags:
  - Full-Duplex
  - Spoken Dialogue Systems
  - Cascaded Architecture
  - Micro-Turn
  - LLM
excerpt: "梳理基于 LLM 的级联全双工语音对话系统演进路线：从 Neural FSM 驱动的状态控制、VAD-Free 固定窗口 Micro-Turn（DuplexCascade），到动态时间窗口与异步认知调用（AdaptDuplex），并总结话轮控制与音文对齐两大工程核心。"
---

> **Language:** 中文 | [English Version](/blog/en/cascaded-full-duplex-dialogue-evolution/)

在传统语音对话系统中，模型往往以**半双工（Half-Duplex / Turn-based）**方式运行：必须等用户说完一整轮、经过 VAD（Voice Activity Detection）切分后再送入 ASR–LLM–TTS 管线。这种串行模式天然带来高响应延迟，也无法自然地处理用户中途打断或倾听反馈（backchannel）。

本文将结合近期几篇代表性工作，梳理**基于 LLM 的级联全双工语音对话系统**是如何一步步演进的。

## 1. 什么是全双工语音对话？

综合不同的全双工研究工作，一个全双工语音对话系统核心包含两个特征：

1. **边听边说**：输入端（听）与输出端（说）可以并行运行。
2. **实时话轮控制（Turn-Taking Control）**：在语音重叠期间（例如用户打断），输入端的新信息能够实时影响并改变系统当前的话轮状态。

在早期的定义中（如 *A Full-duplex Speech Dialogue Scheme Based On Large Language Models*），全双工的理想目标包括三点：**话轮控制、用户与系统之间的双向同时交互（用户可打断系统，系统也可主动打断用户）、低延迟**。

但在梳理后续全双工系统与评测工作时可以发现：并不是所有全双工对话系统都会实现或评测“系统主动打断用户”的行为。因此，面向实际落地与研究基线，一个全双工系统至少应当满足：
- 支持用户打断系统；
- 实现精准的话轮控制；
- 保持低交互延迟。

```mermaid
flowchart LR
    H["半双工系统: 听完 -> VAD 切分 -> ASR -> LLM -> TTS -> 播放"] -->|"引入并行收发与 LLM 状态控制"| F1["Neural FSM 级联 (2024)"]
    F1 -->|"放弃 VAD 边界, 固定节拍切片"| F2["Micro-Turn: DuplexCascade (2026)"]
    F2 -->|"动态窗口预测 + 异步认知调用"| F3["自适应 Micro-Turn: AdaptDuplex (2026)"]
```

---

## 2. 第一阶段：将话轮控制交给 LLM —— Neural FSM（2024）

**代表工作**：*A Full-duplex Speech Dialogue Scheme Based On Large Language Models*（Wang et al., NeurIPS 2024, [arXiv:2405.19487](https://arxiv.org/abs/2405.19487)）

这是第一篇系统性提出“用 LLM 原生控制全双工话轮”的级联方案。其整体仍然保持 `流式 ASR (Perception) → LLM → 流式 TTS (Motor Function)` 的级联结构，但关键创新在于提出了 **Neural FSM（神经有限状态机）**。

### 核心设计
- **内置双状态机**：系统不再外挂独立的话轮判断模型，而是在训练阶段让 LLM 学会在 `SPEAK` 和 `LISTEN` 两个状态之间输出特殊的话轮控制 token，通过标准的 next-token prediction 统一决定“继续听”、“开始说”、“保持说”或“停止/切换”。
- **Chunk 级交替触发与天然音文对齐**：在推理运行时，每收到一个固定步长的 `ASR_chunk`（例如 640 ms）以及每次生成一个 `TTS_chunk`，都会触发 LLM 生成新的 token，进而驱动：
  1. **状态转移**；
  2. **音频合成**。

```mermaid
flowchart LR
    U["用户语音流"] --> ASR["Perception: 流式 ASR (640 ms chunk)"]
    ASR --> LLM["LLM (Neural FSM: SPEAK / LISTEN)"]
    LLM -->|"Next-token: 状态转移 + 回复文本"| TTS["Motor: 流式 TTS Chunk"]
    TTS --> OUT["音频播放"]
    OUT -.->|"播放进度与 chunk 映射回传"| LLM
```

这种设计的工程红利非常突出：**它天然解决了音频与文本之间的精确对齐问题**。相比于先一次性生成整段文本、再靠估算语速粗粒度切分文本的方案（如部分系统对输出进行粗粒度 chunk 估计），基于 chunk 步进映射并跟踪音频播放状态，系统在被用户中途打断时能够精准知道自己“实际说到哪一个字/词”，从而避免未说出口的内容污染后续对话上下文。

### 评测视角
论文配套构建了测量双向打断行为的测试集，覆盖**句中打断、句末打断、不打断**等场景，并借助 LLM-as-a-Judge 评估打断时机与打断内容的合理性。实验显示该方案相比传统半双工显著降低了响应延迟（平均响应延迟降幅超过 3 倍，半数以上交互达到 500 ms 以内）。

---

## 3. 第二阶段：放弃 VAD 边界，引入固定窗口 Micro-Turn —— DuplexCascade（2026）

**代表工作**：*DuplexCascade: Full-Duplex Speech-to-Speech Dialogue with VAD-Free Cascaded ASR-LLM-TTS Pipeline and Micro-Turn Optimization*（Yang et al., 2026, [arXiv:2603.09180](https://arxiv.org/abs/2603.09180)）

### 为什么传统级联必须放弃 VAD？
尽管传统级联系统可以保留纯文本 LLM 强大的推理与对话智力（这也是纯端到端语音大模型往往容易退化的短板），但传统级联高度依赖 VAD 来切分语义轮界，存在三大顽疾：
1. **句中停顿误判**：用户思考、犹豫时产生的短暂停顿极易被 VAD 误判为话轮结束，导致系统贸然抢话；
2. **重叠与短反馈脆弱**：面对语音重叠或用户的 backchannel（如“嗯”“对”），VAD 无法从语义上判断是否应该让话；
3. **环境噪声敏感**：背景人声或环境噪音容易误触发话轮切换。

### 核心机制：VAD-Free Micro-Turn
`DuplexCascade` 的核心思想是**彻底放弃 VAD 对话轮的控制，改由 LLM 按固定时间节拍直接驱动话轮**：

- 系统每隔一段固定时间窗口（默认 **0.6 s**，论文中对该窗口长度做了消融对比）收集增量 ASR 转写结果，封装为一个 **Micro-Turn**；
- LLM 基于最新的增量输入与对话历史，在当前周期内联合输出**话轮状态控制 token**与**回复文本**；
- 若处于发声状态，回复文本实时送入流式 TTS 合成并播放。

```mermaid
flowchart LR
    U["用户语音流"] --> MT["VAD-Free 固定窗口 (0.6 s Micro-Turn ASR)"]
    MT -->|"增量转写 + 对话历史"| LLM["LLM"]
    LLM -->|"话轮控制 token"| ST["状态切换 (Speak / Listen)"]
    LLM -->|"回复文本"| TTS["流式 TTS 合成"]
    TTS --> OUT["音频播放"]
    OUT -.->|"进入下一 0.6 s Micro-Turn"| MT
```

### 训练数据构造思路
为了教会标准文本 LLM 理解这种细粒度节拍交互，论文从 UltraChat 中抽取 50k 条对话进行 Micro-Turn 化改造：
- 在对话流中随机插入 **backchannel、句中停顿、用户打断** 等双工事件；
- 将用户输入按 1–7 个 token 随机切分，将系统回复按每 10 个 token 切分，构造出密集的 Micro-Turn 交互序列；
- 利用 72B 规模的强模型为系统侧标注合适的 backchannel 插入点。

---

## 4. 第三阶段：从静态节拍到动态窗口与异步认知 —— AdaptDuplex（2026）

**代表工作**：*AdaptDuplex: From Static to Adaptive Full-Duplex Spoken Dialogue*（Zhou et al., 2026, [arXiv:2609.29217](https://arxiv.org/abs/2609.29217)）

### 固定窗口的矛盾
`DuplexCascade` 采用固定周期（如 0.6 s）虽然简洁，但在真实对话中不同阶段对时间粒度的诉求是矛盾的：
- 当用户话语**快要说完**时，决策窗口应当适当缩短，以便第一时间接话、压低响应延迟；
- 当用户**明显处于长句陈述中**、远未说完时，过短的固定窗口不仅带来大量无效的前向推理开销，还会切碎语义；适当拉长窗口反而能一次获取更完整的上下文。

### 核心机制：Thinker-Talker 与自适应 Micro-Turn
`AdaptDuplex` 在多模态全双工框架（扩展自 Qwen3-Omni 的 Thinker-Talker 架构，将语音理解与决策合一作为 Thinker，独立 Talker 负责语音合成）中引入了**自适应窗口长度预测**与**非阻塞异步认知**：

在一个 Micro-Turn 周期内，Thinker 的输出不再只有状态与文本，而是包含四个要素：
1. **当前状态 token**（如 `speak` / `listen`）；
2. **下一周期的时间窗口长度预测**（动态调整节拍）；
3. **当前窗口的回复文本**（通过有界文本前置与语音流对齐）；
4. **异步调用请求**（如记忆检索、外部工具或复杂推理）。

其中，**异步调用的结果会在下一个周期作为输入回注给 Thinker**。这使得系统既能保持前端口语交互的低延迟与实时节奏，又能在后台完成耗时较长的记忆查询或工具调用，并在结果返回后自然地衔接进后续语义。

```mermaid
flowchart LR
    U["用户语音流"] --> TH["Thinker (动态 Micro-Turn)"]
    AR["异步返回结果 (记忆 / 工具)"] --> TH
    TH -->|"1. 状态 token"| ST["Speak / Listen"]
    TH -->|"2. 下一窗口时长"| WIN["动态窗口调度"]
    TH -->|"3. 回复文本"| TK["Talker / 流式 TTS"]
    TH -->|"4. 异步调用"| AS["后台记忆检索 / 工具执行"]
    AS -.->|"下一周期回注"| AR
    WIN -.->|"调节下一周期节拍"| TH
```

### 三阶段训练管线
1. **阶段一**：在固定时间窗口下学习基础的状态 token 输出；
2. **阶段二**：注入双工交互事件（打断、停顿、附和等），训练动态窗口时长预测；
3. **阶段三**：引入异步调用及其返回结果的交织训练，使模型学会在口语流中平滑消费后台返回信息。

*(注：相比之下，如 SyncLLM 等在全时序维度上同步预测下一周期输入与输出的路线，由于时序建模与训练开销过高，在以 LLM 为核心的级联/半级联演进中已逐渐让位于 Micro-Turn 路线。)*

---

## 5. 演进总结：级联全双工的两个核心工程命题

从 Neural FSM 到 DuplexCascade，再到 AdaptDuplex，级联全双工的发展可以浓缩为对以下两个工程命题的持续逼近：

| 核心命题 | 早期做法 | 前沿演进方向 |
| :--- | :--- | :--- |
| **话轮控制由谁决定？** | `VAD + 静音阈值` 或独立小分类器 | 训练 LLM/Thinker 原生输出状态控制 token，结合动态窗口预测与外部异步事件协调 |
| **如何知道“说到哪里了”？** | 整段生成后按语速估算文本进度 | 基于流式 chunk 映射或有界文本前置（bounded text lead）跟踪播放状态，确保被打断后上下文精确截断 |

这两条主线也决定了级联全双工系统的独特优势：**它既能最大限度复用大语言模型的知识、指令遵循与工具调用能力，又能通过显式的话轮状态与音文边界控制，实现工程上可控、可调试的实时全双工体验。**

---

## 参考文献

1. Wang, P., Lu, S., Tang, Y., Yan, S., Xia, W., & Xiong, Y. (2024). *A Full-duplex Speech Dialogue Scheme Based On Large Language Models*. NeurIPS 2024. [arXiv:2405.19487](https://arxiv.org/abs/2405.19487)
2. Yang, J., Fujita, Y., & Sudo, Y. (2026). *DuplexCascade: Full-Duplex Speech-to-Speech Dialogue with VAD-Free Cascaded ASR-LLM-TTS Pipeline and Micro-Turn Optimization*. [arXiv:2603.09180](https://arxiv.org/abs/2603.09180)
3. Zhou, Z., Shang, Y., Wang, Z., et al. (2026). *AdaptDuplex: From Static to Adaptive Full-Duplex Spoken Dialogue*. [arXiv:2609.29217](https://arxiv.org/abs/2609.29217)
