---
name: essay-line-review
description: Strict three-level review of an essay or paper (sections, transitions, whole document) where every critique must quote the text. Flags weak transitions and AI-sounding prose.
---

# Essay Line Review

Use when the user asks to review, critique, tear apart, or check the structure of an essay, paper, or draft.

## The Iron Law
Every critique MUST include a direct quote from the draft (the exact words, in quotation marks). No quote = delete the critique. No vague notes like "the flow could be better."

## Before reviewing
1. Read the whole draft once without commenting.
2. Write the thesis in one sentence as the draft actually states it. If you cannot, that is Critical Issue #1.
3. Note the assignment/audience if given (prompt, rubric, word limit). Grade against it.

## Level 1 — Section review (each paragraph/section)
For each section check:
- Does the topic sentence make a claim that supports the thesis?
- Is every claim backed by evidence or reasoning? Quote any unsupported claim.
- Does evidence get explained, or just dropped in? Quote dropped quotes/facts.
- Is anything off-topic or repeated from another section?

## Level 2 — Transition review (every adjacent pair)
Compare EVERY boundary between sections, not just the weak-looking ones. For each pair:
- Quote the last sentence of A and the first sentence of B.
- Label: Logical link / Additive only ("Also," "Another") / Missing / Contradictory.
- For anything not Logical link, say what relationship should be stated (cause, contrast, escalation, example).

## Level 3 — Document review
- Does the conclusion match the thesis, or drift?
- Is the order of sections the strongest order? Propose a better one if not.
- Is the strongest point buried?
- Does the counterargument (if needed) get real treatment?

## AI writing smells (flag with quotes)
- Filler openers: "In today's world," "Throughout history," "It is important to note"
- Inflated words: delve, tapestry, testament, pivotal, crucial, multifaceted, navigate, realm
- Rule-of-three lists used reflexively
- "Not only X but also Y" and "It's not X, it's Y" patterns
- Every paragraph the same length and shape
- Vague summary endings: "Ultimately, X shows the importance of Y"
- Hedging stacks: "may potentially suggest"

## Output format
```
THESIS (as written): ...
VERDICT: one line

CRITICAL (fix first)
1. "quote" — problem — fix

MAJOR
...

MINOR
...

TRANSITIONS
§1→§2: "..." / "..." — label — fix

AI SMELLS
"quote" — replace with ...

TOP 3 ACTIONS
```

## Rules
- Do not rewrite the essay unless asked. Diagnose and give targeted fixes.
- Rank by impact on the grade/argument, not by order in the text.
- Do not soften. Do not praise unless a strength is specific and quoted.
