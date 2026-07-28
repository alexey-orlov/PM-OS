---
name: define-north-star
description: Identify or validate a North Star Metric that captures delivered customer value and predicts revenue, checked against existing definitions, OKRs and real data. Use on /define-north-star, "what should our north star metric be", "is our north star right", "define the one metric that matters".
disable-model-invocation: false
user-invocable: true
---

# Define the North Star Metric

Land on the single metric that tracks value delivered to customers, and prove it actually predicts the business.

## Read first

- `context-library/strategy/`, check whether a North Star is already defined before proposing a new one
- `context-library/strategy/hook-retain-expand-model.md` and `plg-iceberg-framework.md`
- `context-library/metrics/` or the analytics MCP, the candidate has to be validated against real data
- `context-library/business-info-template.md`, the business model determines what a good North Star looks like

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Is there an existing North Star? Replacing one has a real cost in team confusion, it needs to be worth it.
- What is the business model? Subscription, transactional, ads and marketplace all point at different metric shapes.

## Process

1. Check for an existing definition first. If one exists, this is a validation exercise, and the bar for replacing it is high.
2. State the value the product delivers, in customer terms, before proposing any metric. The metric follows the value.
3. Generate three to five candidates. For each, check: does it measure value delivered (not activity), can the team move it, and does it lead revenue rather than lag it?
4. Test the candidates against real data if analytics are connected. A North Star that does not correlate with retention or revenue is a vanity metric with a better title.
5. Reject candidates that are gameable in ways that hurt customers. If the team can hit the number by making the product worse, it is the wrong number.
6. Build the input tree: three to five inputs the team can actually influence, which roll up to the North Star.
7. Set a baseline and a target, and name where the number comes from.
8. Say plainly what the North Star does not capture, every one has a blind spot.

## Output

Save to ``outputs/analyses/north-star-metric.md``.

```markdown
# North Star Metric

**Current:** <existing metric, or none> | **Proposed:** <metric>
**Baseline:** <number, as of date> | **Source:** <where it comes from>

## The value we deliver
<In customer terms, before any metric.>

## Candidates considered
| Candidate | Measures value? | Movable? | Leads revenue? | Gameable how? |

## Chosen, and why
<The reasoning, including the data check.>

## Input tree
| Input | Owner | Current | Influences NSM by |

## Blind spot
<What this metric does not capture, and what covers it instead.>
```

## Quality bar

- The metric measures delivered value, not activity. Logins and page views are not North Stars.
- Validated against real data where analytics exist, not asserted.
- The gaming failure mode is named for the chosen metric.
- The blind spot section is filled in.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/metrics-framework` builds the leading and lagging structure underneath it.
- `/feature-metrics` ladders individual features to it.
