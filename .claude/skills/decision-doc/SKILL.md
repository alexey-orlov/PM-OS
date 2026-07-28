---
name: decision-doc
description: Document a product decision with its options, trade-offs, rationale and reversal criteria, checked against past decisions and strategy. Use on /decision-doc, "document this decision", "write up why we chose X", "we need a decision doc for this trade-off".
disable-model-invocation: false
user-invocable: true
---

# Decision Doc

Capture why a decision was made while the reasoning is still fresh, so the team in six months does not relitigate it from scratch.

## Read first

- `context-library/decisions/`, check whether this decision reverses or depends on an earlier one
- `context-library/strategy/` for the strategic frame the decision sits in
- `context-library/research/` and `context-library/metrics/` for the evidence
- `context-library/prds/` and `outputs/prds/` for what this decision affects
- `context-library/strategy/7-powers-framework.md` and `counter-positioning.md` when the decision is strategic rather than tactical

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Is this decision already made, or is the doc meant to help make it? A record and a decision aid are different documents.
- Who is the decision-maker, and who needs to be consulted?

## Process

1. Search `context-library/decisions/` for related prior decisions. If this reverses one, say so explicitly and explain what changed.
2. State the decision in one sentence at the top. If it takes a paragraph it is not one decision.
3. Lay out the options genuinely considered, including the one the team rejected. A decision doc listing one option is a memo.
4. For each option: the case for, the case against, and what it costs. Be fair to the rejected options, that is what makes the doc credible later.
5. Give the rationale. Which factor actually decided it, not a list of everything that was true.
6. Write down the reversal criteria: what would have to be true for this to be the wrong call. This is the most valuable section and the most often skipped.
7. Name who decided, who was consulted, and the date.
8. Note what is now blocked or unblocked by this.

## Output

Save to ``outputs/decisions/<YYYY-MM-DD>-<decision-slug>.md``.

```markdown
# Decision: <one sentence>

**Decided:** <date> | **Decision-maker:** <name> | **Consulted:** <names>
**Status:** Decided | Proposed
**Supersedes:** <prior decision, if any>

## Context
<What forced a decision now.>

## Options considered
### Option A: <name> (chosen)
- For:
- Against:
- Cost:

### Option B: <name>
- For:
- Against:
- Cost:

## Rationale
<The factor that actually decided it.>

## We were wrong if
<Reversal criteria. Concrete and checkable.>

## Knock-on effects
- <What this unblocks or breaks>
```

## Quality bar

- At least two options, argued fairly.
- Reversal criteria are concrete enough to check later, for example "if activation has not moved 3 points by Q3".
- Explicitly links to any decision it supersedes.
- The decision fits in one sentence at the top.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/prd-review-panel` if the decision is contested.
- `/write-prod-strategy` when a decision keeps recurring, it may be a missing strategy.
