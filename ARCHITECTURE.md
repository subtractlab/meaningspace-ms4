# MS4 — Architecture

What runs today (December 2026). The parts that are only designed are in [DESIGN-2026-12-15.md](DESIGN-2026-12-15.md).
Rules, weights and code are not published; this page describes the structure.

![MS4: three vectors over a lossless ground](figures/ms4-overview.svg)

## 1. Ground: the CIT

Every conversation is stored whole, one row per line, each with a line number. Tool calls and their results are lines too. Nothing is summarized away, merged or rewritten.

Every layer above points back here. Any answer can be walked down to the exact lines it came from, written as `conversation:L line` (for example `X:L480`).

## 2. Dividers: the AI marks the topic while it talks

In MS3 a model read the log after the conversation and guessed where the topic changed. In MS4 the AI that is in the conversation marks it, at the moment it happens.

When the topic changes, the AI writes a short divider into the conversation, in plain words. It carries:

| Field | What it holds |
|---|---|
| **Name** | A short name for the topic just closed, and the new one |
| **Outcome** | *decided*, *open* or *overturned* |
| **Evolution** | How the topic moved: *advance, start, turn, settle* or *retreat*, with a few words |
| **Decision** | What was decided in this span, if anything |
| **Negative / positive** | What the person pushed back on or what failed; what worked |

Every reply also ends with the name of the current topic, so the cut points are in the log even when no divider was needed. A gate checks for it: a reply that should carry a divider or a topic name and does not is held back until it is written. The gate's rules are not published.
The span between two cuts is a **talkline**. A talkline belongs to one conversation; one conversation has as many talklines as it had topics.

Because the divider is written in the conversation, it is part of the ground. The person can read it, correct it, and the correction is recorded too.

## 3. Crystallizing with zero LLM calls

At the end of a conversation a machine walks the log and, for each talkline, collects:

- the divider the AI wrote,
- the first words of the talkline,
- its summary line.

That text is the **talkline context**. It is embedded, and stored as one unit of meaning, with the address of its lines.

No model reads the conversation again. In MS3 the same step re-read the full log with a large model and linked it to the past with a second one. In MS4 crystallizing is local work: line rows, embeddings and a small Parquet file.

| | MS3 | MS4 |
|---|---|---|
| Who cuts the topics | A model, after the fact | The AI in the conversation |
| LLM calls to crystallize | Several per conversation | **0** |
| Time to crystallize one conversation | About 180–205 s | **4.55 s** (median) |
| Tokens to crystallize | About 0.43 to 1.28 million per conversation | **0** |
| What it produces | One summary and one vector per section | A talkline context per topic, plus turn and row vectors |

## 4. Three vectors (triple embedding)

| Vector | One per | What is embedded |
|---|---|---|
| **Talkline vector** | Topic | The talkline context the AI wrote. It is *not* an average of the lines below it. |
| **Turn vector** | Exchange | The person's message and the AI's reply, as they were. Not summarized. |
| **Row vector** | Line | The line itself. The older history alone is about two million sentences. |

Each level answers a different kind of question. *What did we decide about X* lands on a talkline. *When did I say that thing about Y* lands on a turn. *What exactly was the error message* lands on a row.

## 5. Finding: land, then descend

1. **Pick talklines.** The question is embedded and compared with every talkline vector, together with a word score. The nearest few become the headings.
2. **Let turns lift their parents.** The question is also compared with turn vectors. A turn that matches brings its parent talkline into the headings, even when the talkline's own words did not match.
3. **Descend into the lines.** Inside the conversations behind the headings, the row vectors find the nearest lines.
4. **Return the lines as they are.** What goes back to the AI is a few headings (name, outcome, date, address) and the nearest lines, verbatim, each with its address.

A talkline whose outcome is *overturned* is never presented as today's fact. For the current state, the newest talkline on the subject is read instead.

## 6. Landing: present, past, future

Before it answers, the AI looks at three things in what came back:

- **Present** — the newest conversation on this subject: where it ended and what state it left.
- **Past** — the headings and lines that explain how it got there.
- **Future** — the long-lived project or task closest to the question, if any.

## 7. The future axis

Above the conversations sits a small tree: **vision → project → task**. It is not a to-do list. Each project or task is a goal for how things should be, and it is stored as a unit of meaning like a talkline, so a question can land on it.

When a question lands near a task, the task's goal is carried into the answer as the direction the conversation is heading. Conversations move toward the future axis; the future axis is how the person and the AI keep that direction between sessions.

## 8. Storage

- **Ground, rows and units of meaning** — Parquet. A section, once emitted, is never rewritten.
- **Future axis** — one JSON file, editable.

## 9. What is not published

- The rules the AI follows when it decides to write a divider, and their exact wording.
- The weights used to mix vector and word scores, and the other ranking numbers.
- The code.

---

[README](README.md) · [BENCHMARK.md](BENCHMARK.md) · [DESIGN-2026-12-15.md](DESIGN-2026-12-15.md)
