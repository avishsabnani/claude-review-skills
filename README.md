# Claude Review Skills

Three self-contained [Claude](https://claude.ai) skills for tough, evidence-based critique of essays and papers. No scripts, MCP servers, or extra installs — each skill is a single `SKILL.md`.

| Skill | What it does | Try it with |
|---|---|---|
| [`essay-line-review`](skills/essay-line-review/SKILL.md) | Three-level review (sections → transitions → whole document). Every critique must quote the text. Flags AI-sounding prose. | "review my essay" |
| [`paper-referee`](skills/paper-referee/SKILL.md) | Journal-referee report: contribution, logical gaps, internal consistency. Modes: `full`, `light`, `checks`. | "referee this paper, light mode" |
| [`adversarial-review`](skills/adversarial-review/SKILL.md) | Multi-round debate. You defend each claim; it signs off only when every objection is resolved. | "grill me on my thesis" |

## Install

### Claude Code
```bash
git clone https://github.com/avishsabnani/claude-review-skills.git
cp -R claude-review-skills/skills/. ~/.claude/skills/
```
Restart Claude Code, then run `/essay-line-review`, `/paper-referee`, or `/adversarial-review`.

### Claude.ai
Zip a skill folder (e.g. `skills/paper-referee/`) and upload it as a custom skill in Claude's settings.

## Design principles
- **Quote or it didn't happen** — every critique is tied to exact text, so feedback is checkable.
- **Ranked by impact** — critical issues first, not in reading order.
- **Calibrated** — AI reviewers tend to run too harsh; the referee skill guards against reflexive "Reject."
- **Self-contained** — works anywhere Claude skills load, no dependencies.

## Inspired by
- [`edwinhu/workflows`](https://github.com/edwinhu/workflows) — `writing-review`
- [`claesbackman/AI-research-feedback`](https://github.com/claesbackman/AI-research-feedback) — `review-paper`
- [`wanshuiyin/Auto-claude-code-research-in-sleep`](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) — `research-review`

These are independent rewrites, not copies.

## License
MIT
