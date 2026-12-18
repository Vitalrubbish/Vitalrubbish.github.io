---
title: "Evolution of Cascaded Full-Duplex Spoken Dialogue Systems: From Neural FSM to Adaptive Micro-Turn"
date: 2026-12-18
permalink: /blog/cascaded-full-duplex-dialogue-evolution/
redirect_from:
  - /blog/en/cascaded-full-duplex-dialogue-evolution/
lang: en
categories:
  - Speech Dialogue
tags:
  - Full-Duplex
  - Spoken Dialogue Systems
  - Cascaded Architecture
  - Micro-Turn
  - LLM
excerpt: "A technical overview of how LLM-based cascaded full-duplex spoken dialogue systems evolved from Neural FSM state control and VAD-free fixed-window Micro-Turns (DuplexCascade) to adaptive time windows with asynchronous cognitive calls (AdaptDuplex)."
---

> **Language:** English | [中文版](/blog/zh/cascaded-full-duplex-dialogue-evolution/)

Traditional spoken dialogue systems typically operate in a **half-duplex (turn-based)** manner: the system must wait until the user finishes an entire utterance, rely on Voice Activity Detection (VAD) for segmentation, and only then pass the speech sequentially through an ASR–LLM–TTS pipeline. This serial design inherently introduces noticeable latency and struggles to handle user interruptions or listener backchannels naturally.

Drawing on several representative studies, this post traces how **LLM-based cascaded full-duplex spoken dialogue systems** have evolved.

## 1. What Is Full-Duplex Spoken Dialogue?

Synthesizing across prior full-duplex studies, a full-duplex spoken dialogue system is characterized by two core capabilities:

1. **Simultaneous listening and speaking**: Input (listening) and output (speaking) run concurrently in parallel.
2. **Real-time turn-taking control**: Input received during overlapping speech (such as a user interruption) can immediately influence and update the system's turn-taking state.

Earlier definitions (such as *A Full-duplex Speech Dialogue Scheme Based On Large Language Models*) framed the ideal goals of full-duplex systems around three pillars: **turn-taking control, bidirectional simultaneous interaction between user and system (the user can interrupt the system, and the system can also proactively interrupt the user), and low latency**.

However, reviewing subsequent full-duplex systems and benchmarks reveals that not all systems implement or evaluate *system-initiated interruptions*. For practical deployment and research baselines, a full-duplex system should at minimum satisfy three requirements:
- Support user interruptions;
- Achieve accurate turn-taking control;
- Maintain low interaction latency.

```mermaid
flowchart LR
    H["Half-Duplex: Wait -> VAD -> ASR -> LLM -> TTS -> Play"] -->|"Parallel I/O + LLM state control"| F1["Neural FSM Cascade (2024)"]
    F1 -->|"Drop VAD boundaries, fixed-tick slicing"| F2["Micro-Turn: DuplexCascade (2026)"]
    F2 -->|"Dynamic window + async cognitive calls"| F3["Adaptive Micro-Turn: AdaptDuplex (2026)"]
```

---

## 2. Stage 1: Handing Turn-Taking Control to the LLM — Neural FSM (2024)

**Representative work**: *A Full-duplex Speech Dialogue Scheme Based On Large Language Models* (Wang et al., NeurIPS 2024, [arXiv:2405.19487](https://arxiv.org/abs/2405.19487))

This was the first work to systematically propose a cascaded scheme in which an LLM natively controls full-duplex turn-taking. While retaining the overall `Streaming ASR (Perception) → LLM → Streaming TTS (Motor Function)` cascade, its key innovation lies in the **Neural Finite State Machine (Neural FSM)**.

### Core Design
- **Built-in two-state machine**: Instead of attaching an external turn-taking classifier, the LLM is trained to emit special turn-control tokens between `SPEAK` and `LISTEN` states via standard next-token prediction, unifying decisions such as keep listening, start speaking, keep speaking, or stop/switch.
- **Chunk-level alternating triggers and natural text–audio alignment**: At inference time, each incoming `ASR_chunk` (e.g., 640 ms) and each generated `TTS_chunk` trigger the LLM to produce new tokens that drive:
  1. **State transitions**;
  2. **Audio synthesis**.

```mermaid
flowchart LR
    U["User Audio Stream"] --> ASR["Perception: Streaming ASR (640 ms chunk)"]
    ASR --> LLM["LLM (Neural FSM: SPEAK / LISTEN)"]
    LLM -->|"Next-token: state transition + text"| TTS["Motor: Streaming TTS Chunk"]
    TTS --> OUT["Audio Playback"]
    OUT -.->|"Playback progress & chunk mapping"| LLM
```

This design brings a major engineering benefit: **it naturally solves fine-grained text–audio alignment**. Unlike approaches that generate an entire response at once and estimate the spoken position from an assumed speaking rate (such as coarse chunking estimates), chunk-stepped mapping and playback tracking allow the system to know *exactly* where it stopped when interrupted—preventing unspoken text from polluting subsequent dialogue context.

### Evaluation Perspective
The authors also introduced a benchmark measuring bidirectional interruptions (covering mid-sentence interruptions, end-of-sentence interruptions, and non-interruptions), using an LLM-as-a-Judge to evaluate both timing and content appropriateness. Compared with half-duplex baselines, the scheme reduced average response latency by over 3x, achieving sub-500 ms responses in more than half of evaluated interactions.

---

## 3. Stage 2: Dropping VAD Boundaries via Fixed-Window Micro-Turns — DuplexCascade (2026)

**Representative work**: *DuplexCascade: Full-Duplex Speech-to-Speech Dialogue with VAD-Free Cascaded ASR-LLM-TTS Pipeline and Micro-Turn Optimization* (Yang et al., 2026, [arXiv:2603.09180](https://arxiv.org/abs/2603.09180))

### Why Must Traditional Cascades Abandon VAD?
Although traditional cascaded pipelines preserve the strong reasoning and conversational intelligence of text LLMs (a weakness in many pure end-to-end speech models), relying on VAD to segment turn boundaries suffers from three chronic issues:
1. **False triggers on mid-utterance pauses**: Brief thinking or hesitation pauses are frequently misclassified by VAD as turn completion, causing premature barge-ins;
2. **Instability under overlap and backchannels**: VAD cannot semantically distinguish user backchannels (e.g., "uh-huh", "yeah") from genuine turn takeovers;
3. **Noise sensitivity**: Ambient noise and background chatter easily trigger erroneous turn switches.

### Core Mechanism: VAD-Free Micro-Turn
`DuplexCascade` **eliminates VAD-based turn control altogether and lets the LLM drive turn-taking on a fixed temporal tick**:

- Every fixed interval (default **0.6 s**, with ablation experiments comparing alternative window sizes), incremental ASR transcriptions are collected into a **Micro-Turn**;
- Given the latest incremental input and dialogue history, the LLM jointly outputs a **turn-control token** and **response text** for that cycle;
- Whenever active in the speaking state, the response text is streamed directly to TTS for synthesis and playback.

```mermaid
flowchart LR
    U["User Audio Stream"] --> MT["VAD-Free Fixed Window (0.6 s Micro-Turn ASR)"]
    MT -->|"Incremental transcript + history"| LLM["LLM"]
    LLM -->|"Turn-control token"| ST["State Control (Speak / Listen)"]
    LLM -->|"Response text"| TTS["Streaming TTS"]
    TTS --> OUT["Audio Playback"]
    OUT -.->|"Next 0.6 s Micro-Turn"| MT
```

### Training Data Construction
To teach a standard text LLM to operate on fine-grained ticks, the paper sampled 50k dialogues from UltraChat and converted them into Micro-Turn sequences:
- Randomly inserting duplex events such as **backchannels, mid-utterance pauses, and user interruptions**;
- Splitting user inputs into random 1–7 token chunks and assistant responses into 10-token chunks to construct dense Micro-Turn trajectories;
- Using a 72B-scale model to annotate appropriate system-side backchannel insertion points.

---

## 4. Stage 3: From Static Ticks to Dynamic Windows & Async Cognition — AdaptDuplex (2026)

**Representative work**: *AdaptDuplex: From Static to Adaptive Full-Duplex Spoken Dialogue* (Zhou et al., 2026, [arXiv:2609.29217](https://arxiv.org/abs/2609.29217))

### Limitations of Fixed-Length Windows
While `DuplexCascade`'s fixed interval (e.g., 0.6 s) is clean, different conversational states call for conflicting temporal granularities:
- When the user is **about to finish speaking**, a shorter cycle is desirable so the system can respond immediately with minimal latency;
- When the user is **clearly mid-explanation**, overly short fixed ticks waste inference compute and fragment context; a longer window captures more coherent semantics in a single step.

### Core Mechanism: Thinker–Talker & Adaptive Micro-Turn
Built upon a multimodal Thinker–Talker framework (extending Qwen3-Omni, where understanding and decision-making reside in the Thinker and speech synthesis is handled by a separate Talker/TTS), `AdaptDuplex` introduces **adaptive window duration prediction** and **non-blocking asynchronous cognition**:

Within each Micro-Turn cycle, the Thinker outputs four components:
1. **Current state token** (`speak` / `listen`);
2. **Next window duration prediction** (dynamically adjusting tick length);
3. **Current-window response text** (aligned to speech via a bounded text lead);
4. **Asynchronous call requests** (e.g., memory retrieval or external tool invocation).

Crucially, **results from asynchronous calls are injected back into the Thinker in the following cycle**. This allows the system to preserve low-latency real-time speech interaction in the foreground while performing slower memory or tool reasoning in the background, seamlessly weaving returned results into subsequent speech.

```mermaid
flowchart LR
    U["User Audio Stream"] --> TH["Thinker (Dynamic Micro-Turn)"]
    AR["Async Return (Memory / Tool Result)"] --> TH
    TH -->|"1. State Token"| ST["Speak / Listen"]
    TH -->|"2. Next Window Duration"| WIN["Adaptive Window Scheduler"]
    TH -->|"3. Response Text"| TK["Talker / Streaming TTS"]
    TH -->|"4. Async Call"| AS["Background Memory / Tool Executor"]
    AS -.->|"Next-cycle injection"| AR
    WIN -.->|"Adjusts next tick"| TH
```

### Three-Stage Training Pipeline
1. **Stage 1**: Learn basic state-token emission under fixed time windows;
2. **Stage 2**: Inject duplex events (interruptions, pauses, backchannels) and train dynamic window-duration prediction;
3. **Stage 3**: Interleave asynchronous calls and returned results so the model learns to consume background outputs smoothly mid-dialogue.

*(Note: By contrast, approaches such as SyncLLM—which synchronously predict next-step inputs and outputs across the full timeline—incur heavy temporal modeling and training costs, and have largely given way to Micro-Turn designs in LLM-centric pipelines.)*

---

## 5. Summary: Two Core Engineering Pillars of Cascaded Full-Duplex Systems

From Neural FSM to DuplexCascade and AdaptDuplex, the evolution of cascaded full-duplex dialogue centers on two fundamental engineering problems:

| Core Question | Earlier Approaches | Recent Evolution |
| :--- | :--- | :--- |
| **Who controls turn-taking?** | `VAD + silence thresholds` or a small standalone classifier | Train the LLM/Thinker to natively emit state-control tokens, paired with adaptive window scheduling and async event coordination |
| **How does the system know "where it stopped speaking"?** | Generate the full response and estimate position from speaking rate | Streaming chunk mapping or a bounded text lead tracking actual playback state, ensuring clean context truncation on interruption |

Together, these two threads explain the enduring appeal of cascaded full-duplex architectures: **they retain the full knowledge, instruction-following, and tool-use strengths of large language models while providing explicit, debuggable control over turn states and text–audio boundaries.**

---

## References

1. Wang, P., Lu, S., Tang, Y., Yan, S., Xia, W., & Xiong, Y. (2024). *A Full-duplex Speech Dialogue Scheme Based On Large Language Models*. NeurIPS 2024. [arXiv:2405.19487](https://arxiv.org/abs/2405.19487)
2. Yang, J., Fujita, Y., & Sudo, Y. (2026). *DuplexCascade: Full-Duplex Speech-to-Speech Dialogue with VAD-Free Cascaded ASR-LLM-TTS Pipeline and Micro-Turn Optimization*. [arXiv:2603.09180](https://arxiv.org/abs/2603.09180)
3. Zhou, Z., Shang, Y., Wang, Z., et al. (2026). *AdaptDuplex: From Static to Adaptive Full-Duplex Spoken Dialogue*. [arXiv:2609.29217](https://arxiv.org/abs/2609.29217)
