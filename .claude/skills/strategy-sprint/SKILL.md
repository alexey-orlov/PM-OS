---
name: strategy-sprint
description: Run a time-boxed strategy sprint (one day, one week or one month) that produces a decision rather than a document, building on existing strategy and business goals. Use on /strategy-sprint, "run a strategy sprint", "I have a week to figure out our direction", "quick strategy pass".
disable-model-invocation: false
user-invocable: true
---

# Strategy Sprint

Get to a strategic decision inside a fixed time box, with the depth scaled to the time available.

## Read first

- `context-library/strategy/`, the sprint builds on existing strategy rather than replacing it blind
- `context-library/strategy/` frameworks, pick the one or two that fit the question
- `context-library/research/` and `context-library/metrics/` for the evidence base
- `context-library/business-info-template.md` for company and product context

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- One day, one week, or one month? This sets the entire shape of the sprint.
- What decision has to come out the other end? A sprint without a decision produces a deck.

## Process

1. Confirm the time box and the decision. Write both at the top of the output, they constrain everything else.
2. Scale the plan to the box. One day: diagnose and decide from what is already known. One week: add targeted research and a competitive pass. One month: add customer interviews and a validation test.
3. Day one is always diagnosis. Write down what is true, what is assumed and what is unknown, before generating options.
4. Generate at least three genuinely different options. Two options where one is a straw man is a decision already made.
5. Pick the two or three unknowns that would actually change the answer, and spend the research time only on those.
6. Pressure-test the leading option with `/prd-review-panel` or the skeptic sub-agent before committing.
7. End with the decision, the rationale, and what happens Monday. A sprint that ends with "more analysis needed" has failed its own time box, say so plainly if that is the outcome.

## Output

Save to ``outputs/roadmaps/strategy-sprint-<topic-slug>-<YYYY-MM-DD>.md``.

```markdown
# Strategy sprint: <question>

**Box:** <1 day | 1 week | 1 month> | **Decision needed:** <one line>

## Day 1: diagnosis
**True:** ... | **Assumed:** ... | **Unknown:** ...

## Options
| Option | Bet | Cost | Kills us if |

## Unknowns worth researching
| Unknown | Why it changes the answer | How we resolve it |

## Findings
<What the research turned up.>

## Decision
<The call, and the reasoning that drove it.>

## Monday
| Action | Owner | By when |
```

## Quality bar

- The time box is respected. If the answer is not ready, say what is still open rather than extending silently.
- Three genuinely different options, no straw men.
- Research is scoped only to unknowns that would change the decision.
- Ends with actions and owners, not with next steps to be determined.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/write-prod-strategy` to turn the decision into a full strategy doc.
- `/decision-doc` to record the call.
