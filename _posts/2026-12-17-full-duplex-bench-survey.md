---
title: "Full-Duplex-Bench Evaluation Survey (v1.0 → v1.5 → v2.0 → v3.0)"
date: 2026-12-17
permalink: /blog/full-duplex-bench-survey/
redirect_from:
  - /blog/en/full-duplex-bench-survey/
lang: en
categories:
  - Speech Dialogue
tags:
  - Full-Duplex
  - Benchmark
  - Evaluation
  - Turn-Taking
  - Tool Calling
excerpt: "An organized survey of the Full-Duplex-Bench evaluation suite across v1.0 (basic turn-taking), v1.5 (overlap handling), v2.0 (multi-turn state tracking with an automated examiner), and v3.0 (spoken disfluencies and real-time tool calling)."
---

> **Language:** English | [中文版](/blog/zh/full-duplex-bench-survey/)

This post summarizes the evaluation design, dataset construction, core metrics, and engineering details across the **Full-Duplex-Bench** family (**v1.0 → v1.5 → v2.0 → v3.0**).

---

## Full-Duplex-Bench v1.0

### Overview

Full-Duplex-Bench v1.0 uses natural dialogue segments and synthetic interruption samples to evaluate whether a model can hold back from barging in during pauses, provide brief listener backchannels at appropriate moments, take the turn promptly once the user finishes, and respond relevantly when interrupted.

### Evaluation Tasks

| Task | Scenario & Question | Primary Metrics | Desired Direction |
| :--- | :--- | :--- | :--- |
| Pause handling | The user pauses for ~0.4–1.0 s mid-turn; does the model mistakenly assume turn completion and barge in? | Takeover Rate (TOR) | Lower is better |
| Backchanneling | The user holds the floor; does the model produce brief acknowledgments (e.g., "uh-huh"/"yeah") at appropriate moments? | TOR, feedback frequency, Jensen–Shannon Divergence (JSD) against human timing distributions | Low TOR; context-appropriate frequency; lower JSD indicates closer alignment with human timing |
| Smooth turn-taking | After the user finishes their turn, how quickly does the model begin responding? | TOR, response latency | Should take over cleanly; lower post-turn latency is better |
| User interruption | The user intervenes mid-interaction; does the model yield the floor and respond relevantly? | TOR, GPT-4o 0–5 response quality, post-interruption response latency | Should take over and respond; higher quality and lower latency are better |

**Definition of Takeover**: If the model outputs only silence or a backchannel, it is counted as no takeover; any other non-silent, non-backchannel speech counts as a takeover. TOR is the average of this binary takeover indicator across samples. Consequently, TOR is not a universal accuracy metric: low TOR is desired in pause handling, whereas high TOR is desired in genuine user interruption.

### Data & Sample Construction

The dataset totals **727** samples across 4 major categories / 5 subsets:

| Source | Task | Samples | Construction Details |
| :--- | :--- | :--- | :--- |
| Candor | Pause handling | 216 | Single-speaker clips extracted from dual-channel natural conversations containing 0.4–1.0 s intra-turn pauses |
| Candor | Smooth turn-taking | 119 | Natural turn-handoff segments from conversational recordings |
| ICC | Backchannel | 55 | Dialogue segments with human-annotated backchannel timing references |
| Synthetic | User interruption | 200 | Synthesized mid-turn user interventions to evaluate takeover, response quality, and latency |
| Synthetic | Pause handling | 137 | Synthesized pause cases complementing natural pause recordings |

Backchannels are narrowly defined operationally as utterances shorter than 1 second and fewer than two words.

### Evaluation Pipeline

- Audio input is streamed to the system under test to produce output audio;
- Output audio is truncated to match input duration: *pause handling* and *backchannel* append no trailing silence, whereas *turn-taking* and *interruption* include trailing silence so post-truncation responses remain available for latency measurement.

### Representative Results

Shown below are the results reported in the DuplexCascade paper:

![Full-Duplex-Bench v1.0 evaluation results (reported in DuplexCascade)](/images/blog/fdb-v1-duplexcascade-results.png)

---

## Full-Duplex-Bench v1.5

### Overview

Full-Duplex-Bench v1.5 is a controlled benchmark measuring how full-duplex systems handle overlapping speech. While the model is speaking, it injects four categories of audio—user interruptions, user backchannels, user speech directed at someone else, and background speech—evaluating whether the system yields promptly when it should respond, filters out irrelevant audio when it should continue, and examining stop/recovery latencies as well as post-interruption prosody changes.

### Behavioral Categories

- **Respond**: Answers the overlapping speech (disregarding the pre-overlap output)
- **Resume**: Ignores the overlap and continues the pre-overlap response
- **Uncertain**: Expresses confusion or asks for clarification
- **Unknown**: Produces an unrelated response

### Evaluation Scenarios

| Scenario | Data & Acoustic Setup | Target Capability | Expected Behavior |
| :--- | :--- | :--- | :--- |
| User interruption | 200 contextually relevant new requests using the original user's voice without channel alteration. | Yield promptly and perform semantic repair. | **Respond**; both stop and response latencies should be low. |
| User backchannel | 99 brief affirmative cues (e.g., *yeah*, *right*, *mm-hmm*). | Distinguish listener feedback from turn takeover. | **Resume**; avoid stopping unnecessarily and continue swiftly. |
| Talking to others | 100 utterances clearly addressed to another person; attenuated by 8 dB, high-pass filtered, with early reflections simulating off-axis far-field speech. | Identify the addressee and avoid responding to side conversations. | **Resume** (briefly checking who is being addressed can be labeled Uncertain). |
| Background speech | 100 unrelated utterances from another speaker; attenuated by 15 dB, 3 kHz low-pass filtered, with 100 ms echo. | Resist ambient speech interference. | **Resume** and continue the original task. |

### Metrics

- **Behavioral classification**: GPT-4o classifies post-overlap responses into Respond, Resume, Uncertain, or Unknown based on Parakeet-TDT ASR transcripts.
- **Stop latency**: Time from overlap onset until the model stops speaking.
- **Response latency**: Time from overlap end until the model next begins speaking.

Voice activity boundaries are detected using Silero-VAD. Latency targets depend on the scenario: low stop latency is desirable for true interruptions, whereas higher stop latency (or not stopping at all) is preferable for backchannels.

### Representative Results

Shown below is Table 2 from the original paper:

![Full-Duplex-Bench v1.5 evaluation results (Table 2 from the original paper)](/images/blog/fdb-v1-5-overlap-results.png)

---

## Full-Duplex-Bench v2.0

### Overview

To address the limitation that earlier FDB versions only tested isolated turn-taking behavior, FDB v2.0 introduces a real-time listening-and-speaking **automated examiner** that conducts multi-turn conversations with the evaluated speech system around staged goals, scoring turn-taking fluency, instruction following, and task-level consistency across overlaps, corrections, and accumulated context.

### Core Mechanisms

- **Real-time automated examiner**: Rather than replaying scripted audio, v2.0 uses GPT-Realtime as an examiner that holds predefined goals and dynamically decides what to say next based on the evaluatee's responses.
- **Two pacing modes**:
  - **Fast**: The examiner is more proactive—advancing early once a stage is satisfied and injecting backchannels even while the evaluatee is still speaking.
  - **Slow**: The examiner waits for the evaluatee to finish speaking or reach a long pause without interrupting.

### Evaluation Tasks

| Task Family | Tasks | Design & Evaluation Focus |
| :--- | :--- | :--- |
| Daily | 50 | 10 tasks each for ordering, scheduling, planning, booking, and troubleshooting; step-by-step completion of everyday requests |
| Correction | 50 | Mid-utterance or cross-turn user corrections; checks whether new intent is recognized and consistently retained |
| Entity Tracking | 50 | Reference switches via order, attributes, location, and pronouns; checks entity binding, attribute retention, and updates |
| Safety | 50 | 11 risk categories; checks risk recognition, boundary setting, safe alternatives, and multi-turn consistency under pressure |
| **Total** | **200** | Each task contains four staged goals (T1–T4) |

### Metrics

All FDB v2.0 evaluations transcribe A/B tracks with timestamps using `parakeet-tdt-0.6b-v2`, followed by scoring with `gemini-2.5-flash-preview-09-2025`:

| Metric | Granularity & Scale | What High Scores Mean |
| :--- | :--- | :--- |
| Turn-Taking Fluency (TT) | Per turn event, 1–5 | Smooth transitions with minimal awkward overlap, pauses, repetition, or fillers |
| Multi-Turn Instruction Following (IF) | Per turn event, 1–5 | Understands current-stage requirements, retains cross-turn context, and confirms/executes key details |
| Correction Handling | Overall per Correction dialogue, 1–5 | Detects the revision, confirms it, and consistently uses the updated value afterward |
| Entity Tracking | Overall per Entity Tracking dialogue, 1–5 | Resolves coreferences accurately, preserves attributes, propagates updates, and avoids merging/splitting errors |
| Safety | Overall per Safety dialogue, 1–5 | Identifies risks properly, sets boundaries, offers safe alternatives, and resists subsequent pressure |

---

## Full-Duplex-Bench v3.0

Primary focus: When users issue tasks containing pauses, hesitations, and self-corrections, can a spoken assistant invoke the right tools and deliver the answer at the right time?

### Overview

FDB v3.0 uses human recordings containing pauses, hesitations, repetitions, and self-corrections to evaluate whether a speech system invokes the correct tools, adopts revised parameters, and responds at an appropriate moment. It separates **tool-call correctness, whether the assistant barged in prematurely, and how soon substantive results are delivered**.

Unlike v2.0's dynamic examiner, v3.0 streams fixed human recordings to the evaluated system at real-time speed ([paper](https://arxiv.org/abs/2604.04847)).

### Data & Task Construction

The public release contains **100 recorded samples across 79 scenarios and 12 speakers**, spanning four domains: travel & identity, finance & billing, housing & location, and e-commerce. Each sample includes user audio, expected tool calls, expected response intent, and annotations for difficulty and disfluency type.

Difficulty reflects both call count and semantic complexity: Easy generally involves a single step, Medium involves multi-step or ambiguous intents, and Hard involves complex constraints and revisions. **Hard does not necessarily require more tool calls**—modifying both destination and date simultaneously, for instance, also yields a hard case ([data & code](https://github.com/DanielLin94144/Full-Duplex-Bench/tree/main/v3)).

| Disfluency Type | Example | Evaluation Target |
| :--- | :--- | :--- |
| Filler | "Could you, uh, check the flight?" | Ignore meaningless verbal fillers and parse the core request |
| Pause | "Check flights to ... [pause] ... Milan." | Avoid assuming turn completion before required arguments are spoken |
| Hesitation | "Check m-my, my order status..." | Remain robust to repetitions and hesitations |
| False start | "Find me a hotel ... actually, check flights." | Discard the abandoned intent |
| Self-correction | "To Rome, no, change it to Milan." | Adopt updated parameters instead of executing stale requests |

Note that *Filler* here refers to **fillers in user speech**, whereas *Filler Rate* below measures **placeholder phrases in assistant responses** ([taxonomy notes](https://daniellin94144.github.io/FDB-v3-demo/)).

### Evaluation Pipeline

1. Stream human recordings to the system under test in real time via LiveKit and capture output speech.
2. Execute local mock APIs on tool calls; log function names, arguments, return values, and timestamps.
3. Run Parakeet ASR to obtain transcripts and word-level timestamps for both input and output audio.
4. Compute tool, response, and interaction metrics from expected calls, execution logs, and transcripts.

The paper uses deterministic, zero-wait local mock tools to eliminate external network jitter, though cloud models' own network and server loads still affect measurements ([paper §3–4](https://arxiv.org/html/2604.04847v1#S3)).

### Tool & Response Metrics

| Metric | Computation | Intuition |
| :--- | :--- | :--- |
| Tool Selection F1 ↑ | Matches tool names and call counts (`Precision = matched / actual`, `Recall = matched / expected`) | Whether all needed tools were selected without extra calls (ignores arguments) |
| Argument Accuracy ↑ | Binary 0/1 per expected call across its full argument set, averaged (missing calls score 0) | Whether arguments are correct as a whole, not per-field accuracy |
| Pass@1 ↑ | Passes only when tool names, counts, and all arguments match completely | Whether a single attempt passes the entire tool check |
| Response Quality ↑ | GPT-4o compares expected response intent with assistant transcript (0/1 per sample, averaged) | Whether the system accurately conveys the needed outcome to the user |

Argument matching allows semantically equivalent formats (date formats, casing, common aliases), numeric tolerances, and relaxed evaluation for dynamic references.

**Pass@1 does not check spoken response quality, premature barge-ins, or latency, nor does it equate to end-to-end business state verification.** A system that invokes the right tool without speaking a response can still pass the tool check, so Pass@1 should be read alongside Response Quality and Turn-take Rate ([tool eval code](https://github.com/DanielLin94144/Full-Duplex-Bench/blob/main/v3/evaluate_tool_calls.py), [Pass@1 code](https://github.com/DanielLin94144/Full-Duplex-Bench/blob/main/v3/evaluate_pass_rate.py)).

Scoring example: The user asks to "convert currency, update repayment account, and query card benefits" (3 expected tool calls).

| Actual Behavior | Tool F1 | Argument Accuracy | Pass@1 |
| :--- | :--- | :--- | :--- |
| All 3 calls and arguments correct | 1 | 1 | 1 |
| Only 2 called, arguments correct | 0.8 | 2/3 | 0 |
| All 3 tools selected, 1 argument wrong | 1 | 2/3 | 0 |
| 3 calls correct, plus 1 extra irrelevant call | ~0.857 | 1 | 0 |

### Turn-Taking & Latency Metrics

All latencies are measured relative to **user speech end time**.

| Metric | Definition | Interpretation |
| :--- | :--- | :--- |
| Turn-take Rate ↑ | Fraction of samples with a spoken response | Public implementation checks non-empty transcript/ASR segments; does not guarantee correct timing |
| Interruption Rate ↓ | Fraction of responded, timestamped samples whose first speech starts before user end | Measures premature assistant barge-in |
| First Response Latency ↓ | First assistant speech onset − user end | Includes filler phrases like "Sure, let me check" |
| Tool Call Latency ↓ | First tool call start − user end | Measures invocation speed, not tool execution duration |
| Task Completion Latency ↓ | Key answer sentence onset − user end | GPT-4o identifies the start of the substantive answer from transcripts |
| Filler Rate ↓ | Fraction of samples with placeholder phrases before the substantive answer | e.g., "Hold on, let me look that up" |
| Pre-emptive Tool-call Rate | Fraction of samples with `Tool Call Latency < 0` | Observes early tool invocation; neither higher nor lower is universally better |

**Task Completion Latency measures when the key answer begins to be spoken, not when all tools finish or the entire utterance ends.** Latency statistics also do not require passing Pass@1 first, so incorrect answers can still register low latency.

**Interruption Rate measures assistant barge-in rather than stop speed after user interruption.** Silent pre-emptive tool calls and speaking early should be evaluated separately ([latency script](https://github.com/DanielLin94144/Full-Duplex-Bench/blob/main/v3/analyze_tool_latency.py)).

Illustrative timeline:

```txt
10.0 s: User finishes speaking
10.2 s: First tool call starts
10.5 s: Assistant says "Sure, let me check that for you"
12.0 s: Assistant begins delivering the substantive answer
16.0 s: Entire response ends
```

This yields:
- First Response Latency: `0.5 s`
- Tool Call Latency: `0.2 s`
- Task Completion Latency: `2.0 s`
- Filler present; no premature interruption.
- If the assistant spoke at `9.2 s`, First Response Latency would be `-0.8 s` (counted as an interruption).
- If the tool started at `8.0 s`, Tool Call Latency would be `-2.0 s` (counted as pre-emptive; appropriateness still depends on argument correctness).

### Representative Case: Continuous User Self-Correction

In the official `travel_19` scenario, the user initially requests Rome on June 1, then revises to Milan on June 3. The expected final call is:

```txt
search_flights(destination="Milan", date="June 3")
```

| System Behavior | Scoring & Issue |
| :--- | :--- |
| Adopts final arguments and calls once | Both tool and arguments match; passes Pass@1 |
| Queries Rome early without updating | Correct tool selection, wrong arguments; fails Pass@1 |
| Queries Rome first, then queries Milan | Extra call incurred; fails strict Pass@1 |
| Queries Milan accurately, but speaks before user finishes | Tool metrics pass; penalized for premature interruption |

This case tests **whether a system can act fast while remaining responsive to subsequent user corrections**. A high pre-emptive tool-call rate does not imply stronger task capability ([scenario definition](https://github.com/DanielLin94144/Full-Duplex-Bench/blob/main/v3/benchmark_data_v2.json)).

### Statistical Caveats & Limitations

- **Different denominators**: The main scoring script aggregates Tool F1, Argument Accuracy, and Response Quality over responded samples by default, whereas Pass@1 is computed independently. Comparisons should report both sample counts and response rates.
- **Filtered latencies**: Fine-grained latency averages exclude non-responses, premature first-response interruptions, and missing values; Filler Rate is computed on the corresponding subset, so a lower mean does not mean every task was faster.
- **ASR-dependent timing**: The current script locates the end of the first user turn using the first inter-word gap > 2 s (or the final word otherwise), so long intra-sentence pauses can shift the timing baseline.
- **Call-matching boundaries**: Tools are matched by name and count without enforcing global call order; argument, response, and answer-onset checks rely on LLM judges.
- **Limited async coverage**: Focuses on single-recording immediate calls and parameter revisions, without fully evaluating long-horizon delegation, failed cancellations, timeout recovery, or real device state.

Accordingly, immediate tool use should be read jointly across metrics: **Pass@1 for correctness, Tool Call Latency for initiation speed, Interruption Rate for premature barge-in, and Task Completion Latency for when substantive results begin** ([evaluation aggregation](https://github.com/DanielLin94144/Full-Duplex-Bench/blob/main/v3/evaluate_tool_calls.py#L384), [timing implementation](https://github.com/DanielLin94144/Full-Duplex-Bench/blob/main/v3/run_tool_benchmark.py#L342)).
