# Receipt

*You show him a number. He says one word: "Receipt."*

Receipt is a skill that makes your AI agent show its work before it answers
a data question: metric definition and version, source, as-of date,
freshness, grain, permission, and cost. Missing, stale, or restricted?
It refuses instead of inventing.

Built by [Maulik Patel](https://github.com/maupatel). Companion projects:
[MetricShield](https://github.com/maupatel/metricshield-governed-analytics-agent)
and [rag-eval-auditor](https://github.com/maupatel/claude-skill-rag-eval-auditor).

## Install

Claude Code personal skill:

```bash
git clone https://github.com/maupatel/receipt-skill.git
mkdir -p ~/.claude/skills
cp -R receipt-skill/skills/receipt ~/.claude/skills/
cp -R receipt-skill/skills/receipt-review ~/.claude/skills/
cp -R receipt-skill/skills/receipt-audit ~/.claude/skills/
```

Project skill: copy the same folders into `.claude/skills/` in your repo.
Codex and Copilot: copy into `.agents/skills/`.

## How it works

The ladder, stop at the first rung that fails: metric exists, definition
current, source fresh, grain right, permission allowed, cheapest query,
then answer with receipt attached.

Levels: `/receipt lite`, `/receipt full` (default), `/receipt ultra`
challenges the question itself. `stop receipt` turns it off.

Companion skills: `receipt-review` reviews a diff or dashboard change for
missing receipts and changes no files. `receipt-audit` maps a repo or
warehouse docs and ranks metric risks.

## Benchmark

`benchmarks/` holds refusal cases: stale definition, restricted leak,
missing data, grain fanout, denominator drift, ambiguity. Score any agent
with and without Receipt on behavior accuracy and receipt completeness.
Small sets are a regression floor, not a quality claim. Publish your run.

## Contribute

New refusal cases, domain receipts (finance, health, marketing, product),
adapters for other agents, and benchmark runs are welcome. Synthetic data
only. See CONTRIBUTING.md.

MIT licensed.

## Triangulate, the companion skill

One direction is a rumor with good formatting. `triangulate` forces
three-direction research (confirm, disconfirm, alternative explanation),
a multilingual verification pass in the source language, and a claim
ledger (sourced, inferred, unknown) before answering. Receipt checks the
number, Triangulate checks the claim. Install `skills/triangulate` the
same way.
