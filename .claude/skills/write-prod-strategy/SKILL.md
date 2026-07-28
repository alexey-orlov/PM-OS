---
name: write-prod-strategy
description: 'Write a full product strategy document: diagnosis, where to play, how to win, and what you are not doing, grounded in the 7 Powers, counter-positioning and the workspace''s competitive research. Use on /write-prod-strategy, "write our product strategy", "draft the strategy doc", "what''s our strategic direction".'
disable-model-invocation: false
user-invocable: true
---

# Write a Product Strategy

Produce a strategy that makes choices, names the durable advantage it is building, and says what the team will not do.

## Read first

- `context-library/strategy/`, check for an existing strategy first, this may be a revision
- `context-library/strategy/7-powers-framework.md` for durable advantage
- `context-library/strategy/counter-positioning.md` for moves incumbents cannot copy
- `context-library/strategy/ai-product-strategy.md` if the product is AI-centred
- `context-library/research/` for competitive analysis and customer evidence
- `context-library/metrics/` for where the business actually stands
- `context-library/business-info-template.md` for company and product context

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- What time horizon? A one-year plan and a three-year strategy are different documents.
- Who has to be convinced by this? The exec team, the board, or the product team. It changes the register, not the content.

## Process

1. Start with diagnosis, not aspiration. What is actually true about the market, the competition and the product's position right now. A strategy that opens with a vision statement usually never diagnoses anything.
2. Name the single biggest constraint. Strategy is about the bottleneck, not about the wish list.
3. Choose where to play: which segments, which jobs, which channels. Named, not "the enterprise market".
4. Say how you win, and check it against 7 Powers. If the advantage is not one of the seven, it is probably a feature, and features get copied.
5. Check for counter-positioning: is there a move incumbents cannot copy without damaging their own business? Those are the strongest positions available to a challenger.
6. State what you are not doing. A strategy without exclusions is a wish list.
7. Define what has to be true for this to work, as testable assumptions with an owner.
8. Connect it to the North Star metric and the quarterly OKRs, so the strategy touches execution.

## Output

Save to ``outputs/roadmaps/<product-slug>-strategy-<horizon>.md``.

```markdown
# <Product> strategy, <horizon>

## Diagnosis
<What is actually true right now. Market, competition, our position, honestly.>

## The constraint
<The one bottleneck. Everything else follows from this.>

## Where we play
| Segment | Job | Why us |

## How we win
<The durable advantage. Which of the 7 Powers, and why it holds.>

## Counter-positioning
<What we can do that incumbents cannot copy without hurting themselves. Or "none", honestly.>

## What we are not doing
- ...

## What must be true
| Assumption | How we test it | Owner | By when |

## Connection to execution
<North Star metric, this quarter's OKRs, the PRDs that follow.>
```

## Quality bar

- Diagnosis comes before direction.
- The advantage maps to a named Power, or is honestly labelled as a temporary lead.
- The not-doing list is real and specific.
- Assumptions are testable and owned.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/strategy-sprint` for a faster, time-boxed version.
- `/define-north-star` and `/metrics-framework` to connect it to measurement.
