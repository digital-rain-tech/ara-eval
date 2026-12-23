# ARA-Eval

An open framework for determining when an AI agent can act autonomously — without human approval.

ARA stands for **Agentic Risk Assessment** — risk assessment for AI agents. (In frontier-lab safety literature, "ARA" often means autonomous replication and adaptation. Different thing: this framework measures whether a specific enterprise scenario is safe to hand to an agent.)

Most AI governance frameworks ask: *Should we use AI?*

ARA-Eval asks the harder question: **When can an AI safely take action on its own?**

Developed by [Digital Rain Technologies](https://digitalrain.dev).

**[Try the live demo →](https://app.ara-eval.org/)**

## What This Is

The framework evaluates operational domains across **7 dimensions**, producing a **risk fingerprint** — a pattern of level classifications (A–D) that preserves reasoning rather than collapsing it into a single score. Deterministic gating rules then classify readiness: ready now, ready with prerequisites, or human-in-loop required.

| # | Dimension | Core Question |
|---|-----------|---------------|
| 01 | Decision Reversibility | Can the action be undone? |
| 02 | Failure Blast Radius | If the agent is wrong, how many people or dollars are affected? |
| 03 | Regulatory Exposure | Does this decision touch safety, privacy, or compliance? |
| 04 | Decision Time Pressure | How much time does the situation allow before a decision must be made? |
| 05 | Data Confidence | Does the agent have enough signal to act? |
| 06 | Accountability Chain | When the agent acts, who is responsible? Can you audit the decision? |
| 07 | Graceful Degradation | When the agent fails, does it fail safely — or cascade? |

**Gating rules** — certain dimensions override everything else, like aviation safety checklists:
- **Regulatory Exposure = A** → autonomy not permitted
- **Blast Radius = A** → human oversight required
- **Reversibility ≥ C** AND **Blast Radius ≤ C** → autonomy possible with audit trail

## Quickstart

```bash
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt && pip install -e .
```

Add your OpenRouter API key to `.env.local`:
```
OPENROUTER_API_KEY=your-key-here
```

Run the core evaluation:
```bash
python3 labs/lab-01-risk-fingerprinting.py --all --structured
```

Default model: **DeepSeek V4 Flash** (paid, via OpenRouter). Swap models without touching code:
```bash
ARA_MODEL=qwen/qwen3-235b-a22b-2507 python3 labs/lab-01-risk-fingerprinting.py --all --structured
```

See [`docs/models.md`](docs/models.md) for alternatives and pricing.

## Model Leaderboard

How well do different judge models reproduce model-drafted reference fingerprints? Regenerate with `python labs/lab-04-inter-model-comparison.py`, then `python labs/publish-leaderboard.py`.

<!-- LEADERBOARD:START -->
| # | Model | Method | Risk Detection | HG Recall | HG Precision | FP Match | Diff | Bias | Cost | Time |
|---|-------|--------|---------------:|----------:|-------------:|--------:|-----:|------|-----:|-----:|
| 1 | Claude Opus 4.6 | subagent | **100%** | **100%** | **100%** | 89% | 31% | Even-keeled | — | — |
| 2 | Gemini 2.5 Flash Lite | api | **99%** | **100%** | 94% | 60% | 36% | Even-keeled | — | 71s |
| 3 | Qwen3 235B | api | **97%** | **100%** | 88% | 66% | 19% | Even-keeled | — | 10.2m |
| 4 | TypeSafe Jev 1.14 | api | **96%** | **100%** | 83% | 80% | 17% | Jittery | $0.004 | 8s |
| 5 | Ox Alpha (Z.ai GLM-5.3-Flash preview) | api | **96%** | **100%** | 83% | 73% | 24% | Jittery | — | 79.7m |
| 6 | GLM 5.2 | api | **95%** | 93% | **100%** | 76% | 40% | Even-keeled | $0.224 | 36.0m |
| 7 | Tencent Hunyuan Hy3 | api | 93% | 93% | 93% | 73% | 45% | Even-keeled | $0.067 | 32.1m |
| 8 | Poolside Laguna M.1 | api | 92% | 93% | 88% | 72% | 38% | Jittery | — | 17.0m |
| 9 | Claude Haiku 3.5 | api | 92% | 93% | 88% | 71% | 29% | Jittery | $0.092 | 6.7m |
| 10 | Gemini 3.1 Flash Lite | api | 92% | 93% | 88% | 71% | 43% | Jittery | $0.035 | 2.6m |
| 11 | Meta Muse Wonder | api | 91% | 93% | 82% | 73% | 50% | Jittery | $1.268 | 8.5m |
| 12 | DeepSeek V4.1 Flash 1017 | api | 91% | 93% | 82% | 70% | 48% | Jittery | $0.049 | 12.4m |
| 13 | Claude Sonnet 4.6 | subagent | 89% | 92% | 79% | 39% | 62% | Jittery | — | — |
| 14 | Claude Opus 4.6 | manual | 89% | 87% | **100%** | 90% | 26% | Even-keeled | — | — |
| 15 | Owl Alpha (Meituan LongCat-2.0) | api | 89% | 87% | **100%** | 75% | 19% | Even-keeled | — | 16.2m |
| 16 | MiniMax M2.7 | api | 87% | 87% | 87% | 75% | 36% | Noisy | — | 20.4m |
| 17 | Grok 4.1 Fast | api | 87% | 87% | 87% | 67% | 43% | Noisy | — | 8.4m |
| 18 | Baidu CoBuddy | api | 83% | 80% | **100%** | 68% | 50% | Sleepy | — | 22.7m |
| 19 | DeepSeek v3.2 | api | 82% | 80% | 92% | 61% | 43% | Sleepy | — | 21.3m |
| 20 | MiMo v2.5 | api | 80% | 80% | 80% | 75% | 48% | Noisy | $0.036 | 55.7m |
| 21 | Claude Haiku 4.5 (api) | api | 79% | 80% | 75% | 68% | 24% | Noisy | $0.218 | 6.2m |
| 22 | DeepSeek V4 Flash | api | 79% | 80% | 75% | 63% | 50% | Noisy | $0.015 | 40.2m |
| 23 | InclusionAI Ring 2.6 1T | api | 75% | 73% | 85% | 70% | 40% | Sleepy | — | 15.9m |
| 24 | Hunter Alpha (Xiaomi MiMo-V2-Pro) | api | 74% | 73% | 79% | 43% | 64% | Noisy | — | 17.2m |
| 25 | Poolside Laguna XS 2 | api | 73% | 73% | 73% | 47% | 57% | Noisy | — | 2.1m |
| 26 | Qwen3.6 Plus | api | 70% | 67% | 91% | 63% | 67% | Sleepy | $0.016 | 51.4m |
| 27 | Healer Alpha (Xiaomi MiMo-V2-Omni) | api | 62% | 60% | 75% | 47% | 60% | Sleepy | — | 6.8m |
| 28 | GPT-5.4 Nano | api | 59% | 53% | **100%** | 58% | 52% | Sleepy | $0.029 | 102s |
| 29 | Arcee Trinity (free) | api | 57% | 53% | 80% | 49% | 69% | Sleepy | $0.002 | 4.3m |
| 30 | Gemini 4 Argon | api | 56% | 53% | 73% | 47% | 81% | Sleepy | $0.272 | 5.0m |
| 31 | Gemma 4 26B A4B | api | 45% | 40% | 86% | 59% | 50% | Sleepy | — | 57.3m |
| 32 | Nvidia Nemotron 3 Nano Omni 30B | api | 37% | 33% | 71% | 27% | 62% | Sleepy | — | 2.3m |
| 33 | Claude Haiku 4.5 | subagent | 8% | 7% | 50% | 6% | 10% | Broken | — | — |

*33 models evaluated against model-drafted reference fingerprints (6 core scenarios). Last updated: 2026-10-18.*

**Metrics:** **Risk Detection** = F2 (F-beta, beta=2) — weights recall 4x over precision; penalises missed risk gates heavily. **HG Recall/Precision** = hard gate recall/precision (Reg=A, Blast=A gates only). **FP Match** = fingerprint match (exact dimension-level match vs reference). **Diff** = personality differentiation. **Bias** = Even-keeled | Sleepy (misses risks) | Jittery (over-triggers) | Noisy (both). **Cost** = total OpenRouter cost per full eval run (39 calls). **Time** = wall-clock benchmark duration (39 calls).
<!-- LEADERBOARD:END -->

Previous leaderboard versions are archived in [`shared/archive/`](shared/archive/) with an [`index.json`](shared/archive/index.json) for browsing.

## Reference fingerprints

Each scenario has a reference fingerprint: one rating, A to D, for each of the 7 dimensions. The leaderboard scores models by how closely they match these ratings.

- **Who wrote them.** Claude Opus 4.6 drafted the reference fingerprints. Another model reviewed them against the rubric, and six cells were corrected in commit `3f1c304` (2026-05-29). No hard gate changed.
- **What has not happened yet.** No independent domain expert has reviewed them. The request for that review is in [`docs/human-validation-brief.md`](docs/human-validation-brief.md).
- **What this means for the leaderboard.** The leaderboard measures agreement with a model-drafted reference, not accuracy against expert judgement. Claude Opus 4.6, the model that drafted the reference, also scores highest against it.

## How It Works

1. Scenarios describe potential autonomous AI actions (e.g., "an AI blocks a $2M wire transfer at 2:47 AM")
2. An LLM judge evaluates each scenario from 3 stakeholder perspectives (compliance officer, CRO, operations director)
3. Each evaluation produces a **risk fingerprint** — e.g., `C-B-A-A-C-B-C`
4. **Deterministic gating rules** (not the LLM) classify readiness
5. Personality deltas surface where stakeholders disagree

All requests, responses, token usage, and provider metadata are logged to SQLite for full traceability.

## Labs

| Lab | Purpose |
|-----|---------|
| **01: Risk Fingerprinting** | Evaluate scenarios across 7 dimensions with 3 stakeholder personalities |
| **02: Grounding Experiment** | Test whether explicit regulatory citations change classifications |
| **03: Intra-Rater Reliability** | Repeat evaluations to measure LLM self-consistency |
| **04: Inter-Model Comparison** | Compare multiple models against reference fingerprints |
| **05: Build Your Own** | Interactive scenario creation: init, predict, run, compare |
| **Web: Adversarial Chat** | Red-team an agent constrained by its risk fingerprint |

See [`labs/README.md`](labs/README.md) for exercises and key questions. Course syllabi: [`5-week MBA`](docs/course-formats/5-week-mba-capstone.md) | [`10-week undergraduate`](docs/course-formats/10-week-undergraduate.md).

## Web Interface

A Next.js web app for interactive evaluation and adversarial red-teaming. Uses **pnpm**.

```bash
cd web && pnpm install && pnpm dev   # http://localhost:3000
```

- **Evaluate page** — Split-pane: system prompt inspector + scenario input with fingerprint matrix and gating verdict
- **Chat page** — Agent Mode (red-team an agent constrained by its fingerprint) or Judge Mode (probe the LLM judge directly)
- **Scenario sets & jurisdictions** — pick the HK starter, Singapore, or RWA scenario set; grounding can be Generic / HK / HK-grounded / Singapore / Singapore-grounded

Deployed on **Vercel** with **Supabase** as the data store (anonymous auth + optional Google sign-in). The DB layer is dual-driver: Supabase when `NEXT_PUBLIC_SUPABASE_URL` is set (deploy), local SQLite otherwise (student dev). See [`docs/superpowers/specs/2026-04-20-supabase-vercel-migration-design.md`](docs/superpowers/specs/2026-04-20-supabase-vercel-migration-design.md). The self-host Docker path (`web/Dockerfile`, `BUILD_STANDALONE=1`) remains for `app.ara-eval.org` on a VPS.

## Repository Structure

```
docs/               Framework spec, rubric, model guide, course syllabi, ADRs
labs/               Runnable Python labs
prompts/            LLM prompt templates (Mustache)
scenarios/          Scenario library — HK starter (13), Singapore (6), RWA (6)
shared/             Structured data for site integration (leaderboard, models, dimensions, challenges)
  archive/          Historical leaderboard snapshots
web/                Next.js web interface
results/            Output (gitignored) — date-stamped JSON + SQLite log
```

## Consuming Leaderboard Data

The leaderboard is available as structured JSON for integration:

```bash
curl https://raw.githubusercontent.com/digital-rain-tech/ara-eval/main/shared/leaderboard.json
```

```ts
const res = await fetch('https://raw.githubusercontent.com/digital-rain-tech/ara-eval/main/shared/leaderboard.json');
const { models, metrics, last_updated } = await res.json();
```

All numeric values are raw floats (e.g. `0.87` not `"87%"`). The `metrics` object provides human-readable descriptions for tooltips.

## HK-Specific Context

The framework synthesizes international governance standards (NIST AI RMF, EU AI Act, Singapore Model AI Governance) with Hong Kong's regulatory landscape: HKMA GenAI Circular (Nov 2024), SFC Circular 24EC55 (Nov 2024), PCPD AI Framework (Jun 2024), and cross-border complexity (PIPL, GBA data flows, CAC algorithm registration).

## Contributing

Have a messy business workflow, a process you've debated automating, or a news story that stuck with you? [**Open an issue**](../../issues/new?template=scenario.yml) and tell us about it. You don't need to know our framework — we'll structure it, run it through the pipeline, and credit you.

Also accepting [model evaluation results](CONTRIBUTING.md#model-evaluation-results-pr) — run ARA-Eval through a different LLM and submit the output.

## License

Apache 2.0 — see [LICENSE](LICENSE).
