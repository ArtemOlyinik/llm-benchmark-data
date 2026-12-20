# LLM Benchmark — public data

This repository is the **public data origin** for the lightweight storefront at **https://llmtest.artemoliinyk.com/**.

## Files

- **`latest.json`** — one compact, machine-readable snapshot of already-computed benchmark results. The site fetches this file from GitHub Raw and falls back to a bundled copy on Cloudflare if GitHub is unavailable.

Raw URL:

```text
https://raw.githubusercontent.com/ArtemOlyinik/llm-benchmark-data/main/latest.json
```

## What is inside

- final scores, confidence intervals and Bradley–Terry strengths for the tested local-model entries;
- per-language scores, rubric profiles and per-category aggregates;
- separate Translation and Code Core leaderboards;
- small QC metadata and the generation timestamp.

Typical size is about **30 KB**. The payload is intentionally compact and contains **no raw model answers, no judge rationales, no prompts, no credentials, no personal paths and no session identifiers**. The benchmark pipeline computes and validates these values locally; the browser only formats, sorts, filters and renders the charts.

Schema identifier: `llm-benchmark-site-v1`.

## Updates

New test results are published by updating `latest.json` here. The public site reads the fresh file from `main`; GitHub Raw may cache a version for up to about five minutes. The site's Cloudflare fallback snapshot is refreshed only when the static storefront is redeployed.
