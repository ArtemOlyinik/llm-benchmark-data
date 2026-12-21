# Local LLM Benchmark v2 — Methodology

**Version:** 2.0 · **Latest result snapshot:** 2026-12-20 · **Public document updated:** 2026-12-21

Live site: [https://llmtest.artemoliinyk.com/](https://llmtest.artemoliinyk.com/)  
Author: Artem Oliinyk · [info@artemoliinyk.com](mailto:info@artemoliinyk.com)

This document describes how the published numbers are produced and how to interpret them. The task texts are public in [`prompts/`](prompts/), and the numerical snapshot is [`latest.json`](latest.json).

## 1. What this benchmark measures

The goal is not a single “general intelligence” score. The benchmark profiles local language models on practical work in **Ukrainian, English and mixed technical language** and compares the trade-offs between judged quality, generation speed, memory footprint and quantization.

| Track | What it measures |
|---|---|
| **General V2** | Blind pairwise answer quality across 30 frozen prompts per model, aggregated with Bradley–Terry and mapped to a 1–5 scale using frozen anchors. |
| **Rubric diagnostics** | Absolute 1–5 scores from the same judge on five dimensions and five broader capability categories. Diagnostic only — not added to the pairwise ranking score. |
| **Translation — specialized v1** | A separate 10-task translation pilot with its own four-criterion rubric and an uncalibrated Bradley–Terry strength θ. Not part of General V2. |
| **Coding — Code Core — specialized v1** | Objective execution of ten small Python tasks against hidden checks in a restricted local sandbox. Not agentic repository work and not part of General V2. |

The published ranking is a **curated sample of nine local model entries**, not a census of all local models. Newer and older runs are combined only where their verdicts belong to the same frozen suite and calibration.

## 2. Test conditions

- **Hardware:** MacBook Pro, Apple M1 Pro, 32 GB unified memory. Runs were sequential on this machine, one local model at a time.
- **General suite:** suite v2.0.0 contains 30 prompts: 10 Ukrainian, 10 English, 10 mixed Ukrainian/English technical language. See [`prompts/v2/PROMPTS.md`](prompts/v2/PROMPTS.md).
- **Specialized suite:** [`prompts/specialized_v1/`](prompts/specialized_v1/) contains 10 translation tasks (five EN→UK, five UK→EN) and 10 Python coding tasks.
- **Generation:** prompts were sent in fresh contexts; model-default thinking was allowed where supported. Runtime and decoding details differed between model families and releases. Seven archived entries were served through local Ollama runners; the two Qwen4 35B-A3B quantizations ran through `llama.cpp 1.2.0` with mmap, lazy loading and CPU expert offload because their files exceed the original 18.5 GB local-RAM limit and rely on SSD/swap.
- **Speed:** `tok/s` is the weighted average generation rate (`Σ eval_count / Σ eval_duration`) for that track. It describes this machine and runtime, not a larger GPU or another quantization. Speed, disk size and quantization are reported separately and **never enter the quality score**.

The tokens and wall times in `latest.json` describe the accepted generations for the stated track; they are not vendor benchmark claims.

## 3. General V2 pairwise evaluation

### 3.1 Blind judge protocol

One LLM judge — **DeepSeek V4.1 Flash in isolated clean sessions** — compares two anonymous candidate answers to the same prompt.

- Each pair runs in a fresh context with tools disabled and no access to project files, hidden model identities or external paid API keys.
- The judge receives the task, rubric, reference material and automatic format checks where applicable, plus answers labelled only **A** and **B**.
- Candidate identity, model name, quantization, speed, runtime and thinking traces are not shown.
- A/B placement is randomized and recorded outside the judge-visible material.
- For each pair the judge returns a discrete `winner` (`A`, `B` or `tie`), confidence, a short rationale and 1–5 rubric scores for both sides. Only aggregate verdicts and scores are published; raw answers and rationales remain private.

### 3.2 Pairwise model and calibration

For model entries \(i\) and \(j\), Bradley–Terry models the probability that \(i\) beats \(j\) as:

\[
P(i \succ j) = \frac{1}{1 + \exp(-(\theta_i - \theta_j))}
\]

A tie counts as half a win for each side. Strengths θ are estimated by regularized maximum a posteriori Newton optimization with a light L2 penalty (`0.01`). The exact strength scale is anchored through **three frozen calibration entries**; their calibration scores do not change when new candidates are added. A linear map is fitted from θ to the common 1–5 V2 scale and clamped to [1, 5]. For the current public snapshot the fitted calibration is approximately `score = clamp(1, 5, 3.00053 + 0.83774 × θ)`.

- **Reference entry:** `qwen3.8 27B nvfp4` is a reference point, not one of the three calibration anchors.
- **Calibration anchors:** `gemma4 26B nvfp4`, `gpt-oss 20B`, `mistral-nemo 12B`.
- **Uncertainty:** 95% confidence intervals come from a cluster bootstrap resampling whole prompts (250 replicates, seed 42), refitting the model each draw.
- **Tiers:** descriptive connected groups from confidence-interval overlap, not claims of proven equality. The public lightweight tables mainly show scores and intervals.
- **Displayed ties:** values are kept at full precision for fitting. The display rounds to two decimals; when two displayed scores are equal, newer `qwen4:*` entries are listed first as a presentation rule only. It changes no score, strength or interval.

### 3.3 Rubric diagnostics

The judge also assigns each candidate a 1–5 score on five dimensions:

`correctness`, `instruction`, `language`, `clarity`, `usefulness`.

Raw rubric averages are shown in profiles and category bars as a diagnostic of observed behavior. They are not extra Bradley–Terry votes and are not added to the overall score. Confidence intervals apply to the Bradley–Terry score, not to average rubric bars.

Capabilities from the prompt suite are grouped into five human-facing categories:

| Site category | Underlying capabilities |
|---|---|
| Notes & Extraction | structured output, long context |
| Math & Logic | reasoning |
| Facts & Calibration | knowledge, calibration |
| Code & Tools | coding, tool use |
| Writing & Communication | communication, creative, translation |

Category values are weighted averages of rubric observations for the selected prompt track. Coverage is uneven by design: for example, a language track may not contain every capability, so small sample sizes should be treated as directional.

## 4. Translation — specialized v1

The translation leaderboard is a separate pilot intended to test whether a dedicated translation score adds useful signal beyond the general ranking.

- **Tasks:** ten prompts, five English→Ukrainian and five Ukrainian→English, covering release notes, UI strings, subtitles, technical support, legal prose, business email and other register/terminology constraints.
- **Evaluation:** blind pairwise comparison with a translation-specific rubric: accuracy/fidelity, fluency/naturalness, terminology/register and format constraints. Criteria averages are rubric diagnostics; the leaderboard strength is pairwise Bradley–Terry θ.
- **Scale:** uncalibrated θ centered around zero — **not** a General V2 1–5 score, and not calibrated to any V2 anchor. Confidence intervals are wide because ten tasks per direction is a pilot.
- **QC:** all accepted pairs pass schema and identity checks; malformed or leaked judge outputs are quarantined and regenerated under the same protocol. No human spot-check was conducted for Translation.

In the current snapshot the public payload reports 360 valid blind pairs after archived baseline reuse and new verdicts; internal QC metadata records 210 archived pairs reused and 150 new pairs judged.

## 5. Coding — Code Core — specialized v1

Coding uses objective execution instead of LLM-judge correctness.

- Ten small, self-contained Python tasks (for example run-length encoding, interval merging, cache implementation, subtitle wrapping). Prompt texts, reference solutions and checks are in [`prompts/specialized_v1/`](prompts/specialized_v1/).
- For each model/task, the **first extracted code block** is executed against hidden unit checks in a sandbox with network denied, isolated Python mode, audit hooks, CPU limits and a **10-second timeout** on the reference machine.
- **Solved:** all checks for that task passed. **Check pass rate:** checks passed divided by total checks across the ten tasks. `tok/s` is generation speed, not a correctness signal.
- Code Core measures short standalone programs, not multi-file repository editing, tool use, test authoring or agent scaffolding. It is not part of General V2.

In the current snapshot all 90 model/task answers were executed and scored for nine entries. Full per-check results are aggregated into the leaderboard and task matrix on the public site; raw generated code remains private.

## 6. Quality control and human review

- **Accepted generations:** empty outputs, truncated generations, wrong-format answers and runtime failures are handled under fixed per-track rules and never become silent “0 quality” wins. Any repeated attempt is logged in private QC metadata; the public snapshot includes the final denominator and small QC counts.
- **Judge leakage:** a verdict whose rationale contains judge/service metadata instead of evaluating the answers is quarantined and regenerated. Numeric scores are derived from the accepted blind verdicts, never edited by hand to produce a preferred ranking.
- **Human spot-check — General V2:** a blind random sample of verdicts is reviewed by a human and measured by exact agreement with the judge. The design threshold is 80%. For the newest General V2 batch this blind human review is still pending; those automated scores are therefore **provisional** on the site. Translation and Coding have no human review claim.
- **Uncertainty:** wide intervals are expected with 30 prompts. A small score difference or overlapping interval is not robust evidence that one local model is better for every use.

`qc` in [`latest.json`](latest.json) reports the valid pair counts, ties and mean judge confidence for the current snapshot. `qc.human_review` is `null` while the newest general review is pending.

## 7. Limitations

- **Curated sample:** nine entries, including two quantizations of the same Qwen4 35B-A3B model. Results do not generalize to unmeasured models, other hardware or larger GPUs.
- **Single judge:** pairwise LLM judging is scalable and blind, but remains subjective and may have position, verbosity or style biases. Rubric averages are diagnostics only.
- **Small prompt suite:** 30 general prompts give useful signal but wide intervals. Translation is a 10-task directional pilot; Code Core is ten small tasks.
- **Public prompts:** prompt texts and rubrics are intentionally published for transparency. Models trained on this material may become contaminated on these exact prompts; private holdout suites are required for unbiased future comparisons.
- **Machine-specific speed:** tok/s and runtime reflect the tested quantizations on this Apple M1 Pro with 32 GB unified memory, including SSD/swap for the oversized Qwen4 pair.

## 8. Reproducibility and artifacts

| Artifact | Location |
|---|---|
| Frozen scored snapshot | [`latest.json`](latest.json) |
| General prompts, rubrics, references and format checks | [`prompts/v2/prompts.json`](prompts/v2/prompts.json) · [human-readable](prompts/v2/PROMPTS.md) |
| Specialized translation and coding tasks | [`prompts/specialized_v1/prompts.json`](prompts/specialized_v1/prompts.json) · [human-readable](prompts/specialized_v1/PROMPTS.md) |
| Live interactive views | [https://llmtest.artemoliinyk.com/](https://llmtest.artemoliinyk.com/) |

The evaluator implementation, model weights, raw generations, blind keys, judge rationales and private evidence are not part of this repository. Questions and corrections: [info@artemoliinyk.com](mailto:info@artemoliinyk.com).
