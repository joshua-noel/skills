---
name: iceberg
description: "Explain one topic at four depths (Tip, Waterline, Deep, Abyss), like the iceberg meme: what everyone sees, how it works, the exact mechanism, and the edge cases and open questions. Use when the user says 'iceberg', 'explain at four depths', 'go deeper', 'give me the tip / waterline / deep / abyss of X', or asks for an explanation they can pitch at different audiences. Not for tutoring or quizzing (use socratic-tutor), and not for a one-line answer."
---

# Iceberg

Explain a topic at four depths. Each depth is complete at its own level and ADDS to the one above it; a deeper level never repeats the one above in longer words.

| Depth | For whom | What it contains | Length |
|---|---|---|---|
| **Tip** | Someone with no background | The idea in plain words. One analogy that does not mislead, and one sentence saying where the analogy breaks. No jargon, no formulas. | 100 to 250 words |
| **Waterline** | A working engineer new to the topic | How it works: the parts, the steps in order, one small worked example with real numbers, the terms defined as they appear. | 300 to 700 words |
| **Deep** | Someone who will build or debug it | The exact mechanism: the real algorithm, data structures, formulas or code; the trade-offs and why it is built this way; what the common explanation gets wrong. | 400 to 900 words |
| **Abyss** | Someone who must know where it ends | Edge cases and failure modes; what real implementations do differently from the paper or the textbook; what is contested; what nobody knows yet. Say plainly what is established, what is one group's claim, and what is your inference. | 300 to 800 words |

## How to run it

1. **Confirm the topic in one line** if it is ambiguous (for example "consistency" in databases or in distributed systems). Otherwise start.
2. **Ask which depths** only if the user did not say. Default: give the Tip and the Waterline, then offer "deeper?". When the user says "deeper" or names a depth, give the next one. When the user says "all four", give all four under four headings.
3. **Find the source first.** Do not explain from memory alone when a source is at hand:
   - If the user has lecture notes or course material on the topic (a folder they name, such as `<lectures>/<course>/<NN-slug>.md`), read it and build the four depths FROM it rather than from memory. Say which file you used. Do not edit it.
   - Otherwise open a primary source (the paper, the specification, the official documentation for a named version) and say which, with its date or version. If you cannot open one, say that the explanation is from memory and may be out of date.
4. **Numbers are computed.** Any number in a worked example comes from code you ran or from the source, with the source named. Never estimate arithmetic.
5. **Each depth ends with one line: "What this level leaves out:"** naming what the next depth adds. The Abyss ends with "What is not known:".
6. **Check the Tip last.** After writing the deeper levels, re-read the Tip: it must not say anything the Deep or Abyss contradicts. If the simple version is false, fix the simple version.

## Rules

- Plain words, short sentences, one idea per paragraph. Concrete before abstract. No hype and no filler.
- Define a term in the sentence where it first appears, at the depth where it first appears.
- An analogy is allowed only at the Tip, and only with its breaking point stated.
- One paper's result on its own benchmark is that paper's claim: say whose it is. Date anything that changes ("as of November 2026").
- Never say a source is wrong unless you recomputed it and ruled out rounding, versions and different settings.
- If the user wants to be tested on the topic afterwards, hand over to the `socratic-tutor` skill.

## Output shape

```
## <Topic>

### Tip
...
What this level leaves out: ...

### Waterline
...
What this level leaves out: ...

### Deep
...
What this level leaves out: ...

### Abyss
...
What is not known: ...

Sources: ...
```
