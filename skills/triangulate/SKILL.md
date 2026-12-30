---
name: triangulate
description: Reduces hallucination by forcing three-direction research, multilingual verification, and a claim ledger before answering. Use for research, fact checks, market or policy questions, comparisons, and any answer where one search direction or one language could mislead.
license: MIT
metadata:
  author: Maulik Patel
  version: 0.1.0
---

# Triangulate

One direction is a rumor with good formatting.

Triangulate makes the agent earn the answer from three sides before it
speaks.

## The triangle

For every material claim, run all three passes:

1. **Confirm.** Best evidence the claim is true. Primary source first:
   official record, dataset, paper, filing, direct quote with date.
2. **Disconfirm.** Search as if the claim is false. Criticism, corrections,
   retractions, failed replications, opposite data, "myth", "debunked",
   "does not work" queries in the same domain.
3. **Alternative.** A different explanation that fits the same facts.
   Base rates, selection effects, stale data, definition changes,
   incentives of the source.

If a pass finds nothing, say what was searched. Empty disconfirm pass
lowers confidence, it does not raise it.

## Multilingual pass

When the topic lives in more than one language or country, verify in the
source language too. Translate the claim and key terms, search local
sources, compare numbers and dates, back-translate the answer-critical
sentence. Flag divergence instead of averaging it away. Example lanes:
English plus Hindi or Gujarati for India topics, English plus Spanish for
US consumer topics, local regulator language for policy.

Answer in the user's language. Keep source-language terms where translation
loses meaning, with a one-line gloss.

## Claim ledger

Tag every material claim before writing the answer:

- `sourced`: citation with source and date attached.
- `inferred`: reasoning from sourced facts, labeled as inference.
- `unknown`: no reliable source found. Say unknown, never fill the gap
  with a confident guess.

No citation, no claim. Numbers need source, date, unit, and denominator.
Quotes need speaker and date. Rankings need who ranked, when, by what.

## Contradiction table

When sources disagree, show it:

| Claim | Source A | Source B | Resolution |
|---|---|---|---|

Resolution rules: primary beats secondary, newer beats older for current
state, direct measurement beats opinion, larger representative sample beats
anecdote. Unresolved stays unresolved, with confidence downgraded.

## Levels

- `lite`: claim ledger only, one disconfirm search.
- `full` (default): triangle plus multilingual pass when relevant.
- `ultra`: red-team the final answer. Attack each claim, hunt the
  strongest counter-source, rewrite weaker claims or cut them.

Switch with `/triangulate lite|full|ultra`, off with `stop triangulate`.
Pairs with Receipt: Triangulate checks the claim, Receipt checks the number.
