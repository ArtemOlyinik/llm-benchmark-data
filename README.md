# Local LLM Benchmark v2 — public data, prompts & methodology

**Live results site:** [https://llmtest.artemoliinyk.com/](https://llmtest.artemoliinyk.com/)

An independent, hands-on comparison of local language models on Apple Silicon. This repository is the public companion to the results site: it contains the compact scored dataset, the exact benchmark prompts and the public methodology. Everything is versioned so results can be checked and cited.

## Latest snapshot

| | |
|---|---:|
| Local model entries evaluated | **9** |
| General V2 blind pairwise comparisons | **750** |
| Translation blind pairs | **360** |
| Coding answers executed against hidden checks | **90** |

The snapshot in [`latest.json`](latest.json) covers the **2026-12-20** results update. Final scores are statistical estimates, not a census or a claim about every local model. See [`METHODOLOGY.md`](METHODOLOGY.md) for the scoring model and limitations.

## What is in this repository

| Path | What it is |
|---|---|
| [`latest.json`](latest.json) | Compact, machine-readable scored snapshot consumed by the site (~30 KB). |
| [`METHODOLOGY.md`](METHODOLOGY.md) | Public methodology: test design, judge protocol, Bradley–Terry scoring, calibration, rubric diagnostics, translation and coding tracks, limitations. |
| [`prompts/v2/prompts.json`](prompts/v2/prompts.json) | V2 general suite v2.0.0 — 30 frozen prompts (10 Ukrainian, 10 English, 10 mixed technical language) with rubrics, references and checks. |
| [`prompts/v2/PROMPTS.md`](prompts/v2/PROMPTS.md) | Human-readable edition of the same 30 prompts. |
| [`prompts/specialized_v1/prompts.json`](prompts/specialized_v1/prompts.json) | Specialized v1 suite — 10 translation tasks and 10 Code Core Python tasks. |
| [`prompts/specialized_v1/PROMPTS.md`](prompts/specialized_v1/PROMPTS.md) | Human-readable edition of the specialized tasks. |

## Results site

The public storefront is a lightweight static site on Cloudflare Workers Static Assets:

- **[Overview](https://llmtest.artemoliinyk.com/)** — overall ranking and filters.
- **[Bars](https://llmtest.artemoliinyk.com/bars/)** — quality and generation-speed views.
- **[Quality × Speed](https://llmtest.artemoliinyk.com/quality-speed/)** — quality/speed scatter plot.
- **[Categories](https://llmtest.artemoliinyk.com/categories/)** — rubric profile by skill category and prompt track.
- **[Models](https://llmtest.artemoliinyk.com/models/)** — profiles, quantization, size, runtime and rubric scores.
- **[Translation](https://llmtest.artemoliinyk.com/translation/)** — separate specialized-v1 translation leaderboard.
- **[Coding](https://llmtest.artemoliinyk.com/coding/)** — Code Core execution results and task matrix.
- **[About](https://llmtest.artemoliinyk.com/about/)** — methodology summary, hardware, limitations and contact.

The browser only formats, sorts, filters and draws already-scored data. It does not compute scores and never downloads raw answers or judge rationales.

## Using the scored data

The site reads `latest.json` from GitHub Raw and keeps a bundled fallback on Cloudflare:

```text
https://raw.githubusercontent.com/ArtemOlyinik/llm-benchmark-data/main/latest.json
```

```bash
curl -sS https://raw.githubusercontent.com/ArtemOlyinik/llm-benchmark-data/main/latest.json | jq '.counts, [.models[] | {rank, label, score, tok_s}]'
```

Schema identifier: `llm-benchmark-site-v1`. The JSON includes:

- final calibrated quality scores, confidence intervals and Bradley–Terry strengths for the general ranking;
- per-language slices, judge-rubric diagnostics and category aggregates;
- separate Translation and Code Core leaderboards;
- small QC metadata and generation timestamps.

The payload itself intentionally contains **no raw model answers, no judge rationales, no credentials, no personal paths and no session identifiers**. GitHub Raw may cache a previous version for up to about five minutes after a data update.

## What is public — and what is not

**Public:** the compact scored JSON, the benchmark prompts/rubrics/reference answers used to run the tests, and the methodology.

**Not public:** raw model responses, raw judge rationales/evidence, pairwise blind keys, private run logs, evaluation source code, secrets or private working notes.

Publishing the prompt suite makes this a **public benchmark**. Future model evaluations on these exact prompts should be treated as public-suite results and interpreted with possible contamination in mind; fresh private prompts are needed for a clean holdout.

## Reproducibility and corrections

The prompts are **frozen for each named suite version**. Result numbers are derived from blind pairwise verdicts and automated checks as described in [`METHODOLOGY.md`](METHODOLOGY.md). If an error is found in documentation or a published artifact, corrections are recorded in the repository history rather than silently overwritten.

New results update `latest.json`; the hosted site reads the fresh Raw file without needing a redeploy. Prompt files change only when a new suite version is introduced.

## Contact

Artem Oliinyk — [info@artemoliinyk.com](mailto:info@artemoliinyk.com)

Corrections, methodology questions and benchmark suggestions are welcome.
