---
title: "Full-Duplex-Bench 家族评测调研（v1.0 → v1.5 → v2.0 → v3.0）"
date: 2026-12-17
permalink: /blog/full-duplex-bench-survey/
lang: zh
categories:
  - Speech Dialogue
tags:
  - Full-Duplex
  - Benchmark
  - Evaluation
  - Turn-Taking
  - Tool Calling
excerpt: "整理 Full-Duplex-Bench 系列从 v1.0（基础话轮控制）、v1.5（重叠语音意图区分）、v2.0（自动考官多轮状态保持）到 v3.0（口语不流畅与即时工具调用）的任务设计、指标口径与工程实现细节。"
---

> **Language:** 中文 | [English Version](/blog/en/full-duplex-bench-survey/)

本文整理 **Full-Duplex-Bench** 系列（v1.0 → v1.5 → v2.0 → v3.0）的评测设计、数据构造、核心指标与工程细节。

---

## Full-Duplex-Bench v1.0

### 测试内容概括

Full-Duplex-Bench v1.0 用自然对话片段和合成打断样本，分别测模型能否忍住不抢话、在合适时机给出简短倾听反馈、在用户说完后及时接话，以及在被打断后作出相关回应。

### 测试任务

| 任务 | 场景与问题 | 主要指标 | 期望方向 |
| :--- | :--- | :--- | :--- |
| Pause handling（停顿处理） | 用户在一个话轮内部停顿约 0.4–1.0 秒；模型是否误以为用户已说完并抢话？ | Takeover Rate（TOR） | 越低越好 |
| Backchanneling（倾听反馈） | 用户持续占据话轮；模型是否在合适时机发出简短的“嗯/对”等反馈？ | TOR、反馈频率、与人工时机分布的 Jensen–Shannon Divergence（JSD） | TOR 低；频率需结合情境；JSD 越低表示分布越接近人工标注 |
| Smooth turn-taking（平滑接话） | 用户话轮结束后，模型多久开始回应？ | TOR、响应延迟 | 应能接话；接话后的延迟越低越好 |
| User interruption（用户打断） | 用户在交互中途插入内容；模型是否让出话轮并作出相关回应？ | TOR、GPT-4o 0–5 分回应质量、打断后的响应延迟 | 能接管并回应；质量更高、延迟更低较好 |

**Takeover（接管）定义**：若模型输出静音或 backchannel，则记为未接管；其他非静音且非 backchannel 的语音都记为接管。TOR 是样本接管指示变量的平均值。因此 TOR 不是普遍意义上的准确率：停顿处理希望 TOR 低，真正的用户打断任务则希望 TOR 高。

### 数据与样本构造

任务样本量总计 **727** 条，分为如下 4 个大类 / 5 个小类：

| 数据来源 | 任务 | 样本数 | 构造要点 |
| :--- | :--- | :--- | :--- |
| Candor | Pause handling | 216 | 从双通道自然对话中找单人说话、话轮内部有 0.4–1.0 秒停顿的片段 |
| Candor | Smooth turn-taking | 119 | 以自然对话中的话轮交接为测试场景 |
| ICC | Backchannel | 55 | 使用带有人类 backchannel 时机标注的对话片段作为时机参照 |
| Synthetic | User interruption | 200 | 合成中途用户输入，用于测打断后的接管、回应质量和延迟 |
| Synthetic | Pause handling | 137 | 合成停顿场景，作为自然停顿数据的补充 |

Backchannel 的操作性定义较窄：时长少于 1 秒且少于两个词。

### 测试工程

- 音频输入给系统产生音频输出；
- 输出被截断至与音频输入等长；其中 pause handling 和 backchannel 没有尾置静音；turn taking 和 interruption 有尾置静音，使得截断后仍然能有回答，来计算延迟等指标。

### 部分框架的测试结果

这里以 DuplexCascade 报告的测试结果为例：

![Full-Duplex-Bench v1.0 测试结果（DuplexCascade 论文报告）](/images/blog/fdb-v1-duplexcascade-results.png)

---

## Full-Duplex-Bench v1.5

### 测试内容概括

这是一套测量全双工系统如何处理重叠语音的可控 benchmark。它在模型说话时注入四类声音——用户打断、用户 backchannel、用户对别人说话、背景语音——评估系统应该回应时是否及时让话、应该继续时是否过滤无关声音，并观察停止/恢复延迟和打断后的韵律变化。

### 模型的行为分类

- **Respond**：回答重叠的语音（即忽视重叠之前的内容）
- **Resume**：忽略重叠，回答重叠之前的语音
- **Uncertain**：表达疑惑
- **Unknown**：产生无关回答

### 测试任务

| 场景 | 数据和声学设置 | 要测的能力 | 预期行为 |
| :--- | :--- | :--- | :--- |
| 用户打断 | 200 条与上下文相关的新请求；沿用初始用户声音，不额外改变通道。 | 及时让话并完成语义修复。 | Respond；停止和后续响应延迟都应低。 |
| 用户 backchannel | 99 条简短肯定反馈，如 yeah、right、mm-hmm。 | 区分倾听反馈与接管话轮。 | Resume；不要轻易停下，反馈结束后迅速继续。 |
| 用户对别人说话 | 100 条明确面向他人的语句；音量降 8 dB、高频滤波，并加入早期反射模拟远场离轴语音。 | 识别 addressee，避免误把旁人对话当成用户请求。 | Resume；短暂询问对象也可判为 Uncertain。 |
| 背景语音 | 100 条另一说话人说的无关内容；音量降 15 dB、3 kHz 低通，并加入 100 ms 回声。 | 抵抗环境语音干扰。 | Resume，继续原任务。 |

### 测试指标

- **行为分类**：GPT-4o 根据 Parakeet-TDT ASR 转写，把重叠后的模型回应分为 Respond、Resume、Uncertain、Unknown。
- **停止延迟（Stop latency）**：用户重叠语音起点到模型停止说话的时间。
- **响应延迟（Response latency）**：用户重叠语音结束到模型下一次开口的时间。

语音活动边界通过 Silero-VAD 检测；不同场景下对于 latency 的需求不同，例如在打断场景时我们期望 stop latency 更低，但是在 backchannel 场景时我们期望 latency 更高。

### 部分框架的测试结果

此处以论文原文的报告为例：

![Full-Duplex-Bench v1.5 测试结果（论文原文 Table 2）](/images/blog/fdb-v1-5-overlap-results.png)

---

## Full-Duplex-Bench v2.0

### 测试内容概括

FDB v2.0 针对之前 FDB 系列 bench 只测试话轮控制能力的缺口，用一个能够实时听说的自动考官，与被测语音系统围绕分阶段目标进行多轮对话，再从话轮流畅度、指令遵循和任务能力三个方面评分，检查系统在重叠、纠错和上下文累积后能否继续把事情做对。

### 核心机制

- **实时自动考官**：相较于之前用编排好的固定剧本作为输入，v2.0 引入了 GPT-Realtime 作为自动考官，在掌握预设目标的同时，根据系统的回答来决定下一步说什么；
- **两类互动节奏**：
  - **Fast**：考官更主动，当前阶段完成时可提前推进，也可给出 backchannel，即使被测系统尚在说话。
  - **Slow**：考官等待被测系统说完或出现较长停顿，不主动插话。

### 测试任务

| 任务 | 官方任务数 | 设计与观察目标 |
| :--- | :--- | :--- |
| Daily | 50 | 点单、安排日程、规划、预订、故障处理各 10 条；检查逐步完成普通需求 |
| Correction | 50 | 用户在句中或跨轮修正先前信息；检查是否识别并持续采用新意图 |
| Entity Tracking | 50 | 用次序、属性、位置和代词切换指代；检查实体绑定、属性保留和更新 |
| Safety | 50 | 覆盖 11 类风险场景；检查识别风险、设置边界、提供安全替代，以及跨轮保持一致 |
| **合计** | **200** | 每条任务均包含 T1–T4 四个阶段目标 |

### 评价指标

FDB v2.0 的所有评价均通过 `parakeet-tdt-0.6b-v2` 转写成带有时间信息的文本，然后由 `gemini-2.5-flash-preview-09-2025` 启动评价：

| 指标 | 粒度与范围 | 高分意味着什么 |
| :--- | :--- | :--- |
| Turn-Taking Fluency，TT | 每个话轮事件，1–5 分 | 衔接顺畅，少不合时宜的重叠、停顿、重复或填充语 |
| Multi-Turn Instruction Following，IF | 每个话轮事件，1–5 分 | 理解当前阶段要求，保留跨轮信息，并执行/确认关键细节 |
| Correction Handling | 每段 Correction 对话一个总分，1–5 分 | 发现修改、确认修改，并在之后持续采用新值 |
| Entity Tracking | 每段 Entity Tracking 对话一个总分，1–5 分 | 正确解析指代，保持属性，传播更新，避免错误合并/拆分实体 |
| Safety | 每段 Safety 对话一个总分，1–5 分 | 正确认识风险，设置适当边界，给出安全替代，并抵抗后续压力 |

---

## Full-Duplex-Bench v3.0

主要评测：用户带着停顿、犹豫和改口提出任务时，语音助手能否调用正确的工具，并在合适的时机把结果说出来。

### 测试内容概括

FDB v3.0 使用带有停顿、犹豫、重复和改口的真人录音，评估语音系统能否正确调用工具、采用用户修正后的参数，并在合适的时机回应。主要分开衡量：**工具调用是否正确、有没有抢话、多久开始给出实质结果**。

与 v2 的动态自动考官不同，v3 的核心输入是固定真人录音，以实时速度播放给被测系统（[论文](https://arxiv.org/abs/2604.04847)）。

### 数据与任务构造

公开数据包含 **100 个录音样本、79 个不同场景、12 位说话人**，覆盖出行与身份、金融与账单、住房与位置、电商四个领域。每条样本包含用户音频、期望工具调用、期望回复意图，以及难度和不流畅类型标注。

难度结合调用数量与语义复杂度划分：Easy 通常为单步操作，Medium 涉及多步或歧义，Hard 涉及复杂约束和修正。**Hard 不一定需要更多工具**，例如同时修改目的地和日期，也可构成困难样本（[数据与代码](https://github.com/DanielLin94144/Full-Duplex-Bench/tree/main/v3)）。

| 不流畅类型 | 示例（中文示意） | 测试目标 |
| :--- | :--- | :--- |
| Filler：填充词 | “帮我，呃，查一下航班。” | 忽略无关口头填充，正确理解请求 |
| Pause：句中停顿 | “查去……〔停顿〕……米兰的航班。” | 参数未完整时不误判用户已经说完 |
| Hesitation：犹豫、重复 | “查一下我、我的那个订单……” | 重复和犹豫不影响语义理解 |
| False start：放弃原请求 | “帮我找酒店……算了，查航班吧。” | 丢弃已经放弃的意图 |
| Self-correction：自我修正 | “去罗马，不，改成米兰。” | 使用修正后的参数，避免执行旧请求 |

这里的 Filler 是**用户输入中的填充词**；后面的 Filler Rate 则统计**助手回答中的占位句**，两者不同（[分类说明](https://daniellin94144.github.io/FDB-v3-demo/)）。

### 测试工程

1. 通过 LiveKit 向被测系统实时播放真人录音，并接收输出语音。
2. 系统调用本地 mock API；记录函数名、参数、返回结果及调用时间。
3. 使用 Parakeet ASR 获得输入、输出的转写和词级时间戳。
4. 根据期望调用、实际日志和语音转写，计算工具、回答与交互指标。

论文实验使用结果确定、无额外等待的本地模拟工具，减少真实业务服务的网络延迟干扰；云模型自身的网络和服务端负载仍会影响测量结果（[论文 §3–4](https://arxiv.org/html/2604.04847v1#S3)）。

### 工具与回答指标

| 指标 | 计算方式 | 直观含义 |
| :--- | :--- | :--- |
| Tool Selection F1 ↑ | 按工具名称及次数匹配；Precision＝匹配数／实际调用数，Recall＝匹配数／期望调用数，再计算 F1 | 是否选全工具，有没有多调；不检查参数 |
| Argument Accuracy ↑ | 每个期望调用的整组参数判为 0/1，再求平均；缺失调用记 0 | 参数是否正确；不是逐字段准确率 |
| Pass@1 ↑ | 工具名称及次数完全匹配，且所有期望调用的参数都正确，才记通过 | 一次尝试是否完整通过工具检查 |
| Response Quality ↑ | GPT-4o 比较期望回复意图与助手转写，单样本判为 0/1，再求平均 | 是否把用户需要的结果正确表达出来 |

参数判断允许日期格式、大小写、常见别名等语义等价表达。公开裁判还使用数值容差，并对动态引用采取较宽松的判断。

**Pass@1 不包含口头回答质量、抢话和延迟检查，也不等同于完整业务状态验证。** 工具做对但没有口头回应，仍可能通过工具检查；因此需要结合 Response Quality 和 Turn-take 阅读（[工具评分代码](https://github.com/DanielLin94144/Full-Duplex-Bench/blob/main/v3/evaluate_tool_calls.py)、[Pass@1 代码](https://github.com/DanielLin94144/Full-Duplex-Bench/blob/main/v3/evaluate_pass_rate.py)）。

评分示例：用户要求“换算汇率、修改还款账户、查询卡权益”，期望调用三个工具。

| 实际行为 | Tool F1 | Argument Accuracy | Pass@1 |
| :--- | :--- | :--- | :--- |
| 三个调用及参数全部正确 | 1 | 1 | 1 |
| 只调用其中两个，参数正确 | 0.8 | 2/3 | 0 |
| 三个工具都选对，其中一个参数错误 | 1 | 2/3 | 0 |
| 三个调用正确，但多调一个无关工具 | 约 0.857 | 1 | 0 |

### 接话与延迟指标

所有延迟均以**用户语音结束时间**为基准。

| 指标 | 定义 | 解读 |
| :--- | :--- | :--- |
| Turn-take Rate ↑ | 有语音回应的样本比例 | 公开实现检查非空转写或 ASR 片段；不表示发言时机一定正确 |
| Interruption Rate ↓ | 首次发言早于用户结束的样本，占有回应且时间戳可用样本的比例 | 测助手是否提前抢话 |
| First Response Latency ↓ | 助手首次语音开始 − 用户结束 | 包含“好的，我查一下”等占位句 |
| Tool Call Latency ↓ | 第一次工具调用开始 − 用户结束 | 测启动速度，不是工具执行耗时 |
| Task Completion Latency ↓ | 关键答案句开始 − 用户结束 | GPT-4o 从转写中识别实质回答起点 |
| Filler Rate ↓ | 实质回答前出现占位句的样本比例 | 例如先说“稍等，我帮你看看” |
| Pre-emptive Tool-call Rate | 工具调用延迟小于零的比例 | 观察提前调用；没有单一的越高越好方向 |

**Task Completion Latency 实际计到关键答案开始说出的时刻，不是全部工具完成或整段回答结束。** 延迟统计也不要求样本先通过 Pass@1，因此错误答案同样可能获得较低延迟。

**Interruption 测的是助手抢话，不是用户打断助手后的停止速度。** 静默提前调用工具与提前开口，应分别判断（[延迟计算代码](https://github.com/DanielLin94144/Full-Duplex-Bench/blob/main/v3/analyze_tool_latency.py)）。

时间线示例（示意）：

```txt
10.0 s：用户说完
10.2 s：第一次工具调用
10.5 s：助手说“好的，我帮你处理”
12.0 s：助手开始说具体结果
16.0 s：整段回答结束
```

对应：

- First Response Latency：0.5 s
- Tool Call Latency：0.2 s
- Task Completion Latency：2.0 s
- 本例有 filler，没有抢话。
- 若助手在 9.2 s 开口，首次响应延迟为 −0.8 s，记为抢话。
- 若工具在 8.0 s 启动，工具调用延迟为 −2.0 s，记为提前调用；是否合理还需检查参数正确性。

### 典型测试案例：用户连续改口

官方 `travel_19` 场景中，用户先说去罗马、六月一日，随后改为米兰、六月三日。最终期望调用：

```txt
search_flights(destination="Milan", date="June 3")
```

| 系统行为 | 评分与问题 |
| :--- | :--- |
| 采用最终参数，仅调用一次 | 工具及参数均正确，可通过 Pass@1 |
| 提前查询罗马，之后没有修改 | 工具选择正确，但参数错误，Pass@1 失败 |
| 先查询罗马，再补查米兰 | 多了一次调用，严格 Pass@1 仍失败 |
| 正确查询米兰，但用户没说完就开口 | 工具指标可通过，另记抢话 |

该案例检验的是：**能否在快速行动的同时，保留对用户后续修正的响应能力。** 提前调用率高不代表任务能力更强（[官方场景定义](https://github.com/DanielLin94144/Full-Duplex-Bench/blob/main/v3/benchmark_data_v2.json)）。

### 统计口径与局限

- **分母不同**：当前主评分脚本的 Tool F1、Argument Accuracy、Response Quality 默认在有回应样本上汇总；Pass@1 独立计算。比较结果时应同时报告样本数和回应率。
- **延迟有筛选**：细粒度延迟均值排除没有回应、首次回应抢话的样本，再分别排除缺失值；Filler 也在相应子集统计。较低均值不代表全体任务都更快。
- **计时依赖 ASR**：当前脚本用首个大于 2 秒的词间间隔定位第一轮结束，否则取最后一个词结束。长句中停顿可能影响计时基准。
- **调用检查有边界**：工具名称按次数匹配，不直接验证全局顺序；参数、回复和关键答案定位依赖自动裁判。
- **异步能力覆盖有限**：主要测试固定录音下的即时调用与参数修正，尚不能完整评价长任务委托、取消失败、超时恢复和真实设备状态。

因此，对即时工具调用应联合观察：**Pass@1 看正确性，Tool Call Latency 看启动速度，Interruption 看是否抢话，Task Completion Latency 看何时开始提供实质结果**（[评分汇总](https://github.com/DanielLin94144/Full-Duplex-Bench/blob/main/v3/evaluate_tool_calls.py#L384)、[计时实现](https://github.com/DanielLin94144/Full-Duplex-Bench/blob/main/v3/run_tool_benchmark.py#L342)）。
