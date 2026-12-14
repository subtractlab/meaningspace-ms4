# MeaningSpace MS4

**The AI marks the topic while it talks. Crystallizing costs zero LLM calls.**

The fourth generation of MeaningSpace, the local memory layer for people who work with an AI all day.
Every conversation is still kept whole, line by line. What changed is who draws the lines: the AI writes a short divider into the conversation each time the topic changes, and a machine picks those dividers up. On top of the lossless log sit **three vectors**: one per topic (*talkline*), one per exchange (*turn*) and one per line (*row*).

![storage](https://img.shields.io/badge/storage-DuckDB%20%2B%20Parquet-yellow)
![runs](https://img.shields.io/badge/runs-local%20%2B%20MCP-blue)
![crystallize](https://img.shields.io/badge/crystallize-0%20LLM%20calls-brightgreen)
![status](https://img.shields.io/badge/status-in%20daily%20use-brightgreen)
![since](https://img.shields.io/badge/in%20use%20since-2026--12--13-lightgrey)

---

**Paper (preprint, v0.4):** Okuda, K. (2026). *MeaningSpace: Keep Every Word, Load Only the Meaning.* Zenodo. [doi.org/10.5281/zenodo.25202748](https://doi.org/10.5281/zenodo.25202748)

## MS4 against MS3 — our own previous version

| Crystallizing one conversation | MS3 | MS4 | Change |
|---|---|---|---|
| Speed | about 180–205 s | **4.55 s** (median) | **about 40× faster** |
| Tokens | about 0.43–1.28 million | **0** (no LLM calls) | **down to zero** |
| Accuracy | — | — | Not claimed: the two have not yet been compared on the same questions |

This compares MS4 with our own previous version, not with other systems.

## The problem

The earlier MeaningSpace (MS3, see [subtractlab/meaningspace](https://github.com/subtractlab/meaningspace)) kept every word and loaded only the meaning. But it made the meaning *after* the conversation was over: a model read the whole log again, cut it into sections and wrote their titles, outcomes and links.

| | What it cost |
|---|---|
| **Reading the log again** | Every conversation was paid for twice: once while talking, once while summarizing. |
| **Cutting from outside** | The model that cut the sections was not in the conversation. It guessed where the topic changed. |
| **One vector per section** | A question could only land on a summary. The exchange or the exact line that mattered had no vector of its own. |

The one who knows best where a topic changed is the AI that was in the conversation, at the moment it changed.

## How it works

![MS4: three vectors over a lossless ground](figures/ms4-overview.svg)

1. **Ground (CIT)** — every conversation is stored whole, one row per line, each with a line number. Nothing is summarized away or rewritten. Everything else points back here.
2. **Dividers, written in the conversation** — when the topic changes, the AI writes a short divider in plain words: the topic's name, its outcome (*decided / open / overturned*), how it moved (*advance, start, turn, settle, retreat*), what was decided, and what went badly and well. The span between two dividers is a **talkline**.
3. **Crystallize by picking up, not by reading** — at the end, a machine collects the dividers, the first words and the summary of each talkline, and embeds them. **No LLM reads the log again.**
4. **Three vectors** — a *talkline vector* (the divider the AI wrote, embedded as is — not an average of lines), a *turn vector* (one per exchange: the person's words and the AI's reply, unsummarized) and a *row vector* (one per line).
5. **Land, then descend** — a question picks talklines by vector and by word score. A turn that matches lifts its parent talkline into the headings. Inside those conversations, the nearest lines are returned **verbatim, with their address** (`conversation:L line`).

Each answer starts by *landing*: where the newest conversation on this subject ended (present), how it got there (past), and which long-lived project or task it is heading toward (future). Details: **[ARCHITECTURE.md](ARCHITECTURE.md)**.

## Measured

**LongMemEval-S, all 500 questions (including the 30 abstention questions), one run, 2026-12-14.**
LongMemEval is a public benchmark for long-term conversational memory ([Wu et al., arXiv:2410.10813](https://arxiv.org/abs/2410.10813)); each of its 500 questions hides the evidence in a long user–assistant chat history.

| | MS4 |
|---|---|
| Accuracy | **78.8%** (394/500) |
| Tokens to build memory | **0** (no LLM calls) |
| Answer model | Claude Haiku 5.5, medium effort, one fixed prompt |
| Judge | Claude Sonnet 5.5, low effort, with the official LongMemEval judge prompts |
| Tuning on these 500 questions | None |

Results on LongMemEval move with the answer model and the judge, so read this number together with its conditions. Full conditions, per-type results and where the misses came from: **[BENCHMARK.md](BENCHMARK.md)**.

Retrieval needs no LLM call either: **0.013 s** on average per question (p95 0.021 s), plus 0.056 s to embed the question.

## How it differs from Mem0 and Zep

Two differences that hold against both, checked against their own documentation.

| | MS4 | Mem0 | Zep (Graphiti) |
|---|---|---|---|
| LLM when writing memory | **None** (0 tokens) | An LLM extracts memories on every add | An LLM extracts entities and facts from each episode |
| Who writes the outcome | **The AI that was in the conversation, at the moment:** what was decided, what was overturned, what went badly and well | A separate LLM extracts memories from the messages afterward | A separate LLM extracts entities and facts from each episode afterward |

Sources: [Mem0 — How it works](https://docs.mem0.ai/core-concepts/how-it-works) · [Graphiti on GitHub](https://github.com/getzep/graphiti)

## What changed from MS3

| | MS3 | MS4 |
|---|---|---|
| Who cuts the topics | A model, after the conversation | The AI in the conversation, as it talks |
| Crystallizing | LLM reads the whole log again (about 180–205 s per conversation) | Machine picks up the dividers — **0 LLM calls, 0 tokens, 4.55 s median per conversation** |
| Vectors | One per section (its summary) | Three: talkline · turn · row |
| What a question lands on | A summary | A topic, an exchange, or a line |
| Ground | Full line-numbered log | Same — unchanged |

## Design (2026-12-15)

Not yet running. Dated here so the design is on record: **who and where** for every conversation, a login identity stamped at the gate, **zero-trust shelves** for several users, and projects that bundle immutable sections by address. See **[DESIGN-2026-12-15.md](DESIGN-2026-12-15.md)**.

## How it got here

| Date | Step |
|---|---|
| 2026-12-12 | A fact layer built by machine alone: every exchange as raw rows, sentence vectors and a word index, no LLM |
| 2026-12-13 | Daily work moves from MS3 to MS4 |
| 2026-12-14 | The unit of crystallization moves from the conversation to the topic (talkline); the turn vector is added, making three vectors |
| 2026-12-14 | LongMemEval-S, all 500 questions, measured |
| 2026-12-15 | Who / where and multi-user design recorded; publication decided |

## What is (and isn't) here

This repository is a **dated public record of the design**, not an installable package. The implementation, the exact rules the AI follows when it writes a divider, and the weights used in ranking are not published.
If you want to build something like it, or talk about using it in a team, reach out through **[subtractlab.com](https://subtractlab.com)**.

**Related:** [meaningspace](https://github.com/subtractlab/meaningspace) (MS3, the generation before) · [progress-map](https://github.com/subtractlab/progress-map) · [threshold-skills](https://github.com/subtractlab/threshold-skills)

---

Part of **[SubtractLab](https://github.com/subtractlab)** · Author: 奥田剛司 (Koji Okuda) · [subtractlab.com](https://subtractlab.com) · 日本語: [README.ja.md](README.ja.md)
