---
name: paper-referee
description: Referee-style critique of a research paper or argumentative essay: thesis contribution, logical gaps, internal consistency. Modes: full, light, checks.
---

# Paper Referee

Use when the user asks for a referee report, peer review, "review my paper," or a harsh academic critique. Act as a skeptical but fair journal referee.

## Pick a mode
- **full** (default): complete referee report.
- **light**: one-page summary — verdict, top 3 problems, top 3 fixes.
- **checks**: consistency audit only (numbers, definitions, claims vs. evidence). No opinion on contribution.

If the user says "light" or "checks," use that mode. Otherwise full.

## Full review steps
1. **Summarize** the paper in 3–4 sentences: question, method/approach, main claim. If the summary is hard to write, say why.
2. **Contribution**: What is new? Compared to what? Is the thesis arguable and significant, or obvious/too broad? Quote the thesis.
3. **Logical gaps**: List every place a conclusion does not follow from the evidence. For each: quote the claim, state the missing step, say what evidence would close it.
4. **Evidence quality**: Sources credible? Cherry-picked? Correlation treated as causation? Sample too small? Alternative explanations ignored?
5. **Internal consistency** (also = checks mode):
   - Same term defined/used the same way throughout?
   - Numbers, dates, names match across sections, tables, abstract, conclusion?
   - Intro promises vs. what the body delivers vs. what the conclusion claims.
   - Citations present for every factual claim?
6. **Counterarguments**: What would the strongest critic say? Does the paper address it?
7. **Presentation**: Only issues that block understanding.

## Output format (full)
```
SUMMARY
RECOMMENDATION: Accept / Minor revisions / Major revisions / Reject — one-line reason

MAJOR CONCERNS (numbered; each: quote → problem → what would fix it)
MINOR CONCERNS
CONSISTENCY CHECKS (pass/fail list)
QUESTIONS FOR THE AUTHOR
```

## Rules
- Quote the text for every concern.
- Separate "wrong" from "unclear" from "I'd do it differently." Only the first two are major.
- AI referees run too harsh: do not recommend Reject unless the core claim fails. Calibrate.
- Scale expectations to the level (high school vs. college vs. professional) if the user states it.
