# MS4 — Benchmark

## LongMemEval-S, all 500 questions

[LongMemEval](https://arxiv.org/abs/2410.10813) (Wu et al., arXiv:2410.10813) is a public benchmark for long-term conversational memory. Measured 2026-12-14. One run. Nothing was tuned on these 500 questions: every setting was fixed before the run.

### Conditions

| | |
|---|---|
| Data | LongMemEval-S (`longmemeval_s_cleaned.json`), all 500 questions, including the 30 abstention questions (`_abs`) |
| Building memory | **No LLM calls, 0 tokens.** Each haystack conversation becomes one section; turn and line vectors are made locally (ruri-v3-310m on a GPU) |
| Answer model | Claude Haiku 5.5, medium effort, one fixed prompt |
| Judge | Claude Sonnet 5.5, low effort, with the official `evaluate_qa.py` prompts (the official abstention prompt for `_abs`) |
| Runs | 1 |

### Accuracy

| | MS4 |
|---|---|
| All 500 | **78.8%** (394/500) |
| Without abstention (470) | 78.1% (367/470) |
| Abstention only (30) | 90.0% (27/30) |

### By question type

| Type | Questions | MS4 |
|---|---|---|
| Single session, user | 64 | 93.8% (60/64) |
| Single session, user (abstention) | 6 | 66.7% (4/6) |
| Single session, assistant | 56 | 73.2% (41/56) |
| Single session, preference | 30 | 36.7% (11/30) |
| Multi-session | 121 | 65.3% (79/121) |
| Multi-session (abstention) | 12 | 91.7% (11/12) |
| Temporal reasoning | 127 | 85.0% (108/127) |
| Temporal reasoning (abstention) | 6 | 100.0% (6/6) |
| Knowledge update | 72 | 94.4% (68/72) |
| Knowledge update (abstention) | 6 | 100.0% (6/6) |

### Speed and cost per question

| | MS4 |
|---|---|
| Retrieval, mean (excluding the question's embedding) | 0.0133 s (p95 0.0214 s) |
| Embedding the question, mean | 0.0557 s |
| Material passed to the answer model, mean | 8,177 characters |
| Answer model, input / output tokens | 3,896 / 326 |
| Judge, input / output tokens | 1,191 / 9 |
| Answer + judge calls for the whole run (retries) | 1,000 (0) |
| Answer + judge, API-equivalent cost for the whole run | $2.90 |

### Where the 106 misses came from

| Stage | Misses | Meaning |
|---|---|---|
| retrieve | 10 | The evidence conversations were not all in the material |
| detail lost | 44 | The conversations were there, but the evidence line itself was not |
| answer | 52 | All the evidence was there; the answer was still wrong (abstention misses all count here) |

Most misses are not in finding the conversation (10) but in which lines are opened inside it (44). The weakest types — single session assistant and multi-session — are where long assistant replies and evidence spread over several conversations meet a fixed amount of material.

## What we have not done

- **We have not re-judged with GPT-4o**, the judge of the official evaluation script. The run keeps every answer, so the same answers can be judged again; that has not been done.
- **One run only.** In earlier runs on the same material, the answer model alone moved results by about ±4 questions in 40.
- **No tuning on the 500.** Settings that might score higher after seeing these results were not applied to this number.

---

[README](README.md) · [ARCHITECTURE.md](ARCHITECTURE.md)
