---
name: feature-metrics
description: Define the success metrics for a specific feature, laddered to the North Star, with baselines, targets, counter-metrics and STEDII-checked measurement. Use on /feature-metrics, "what metrics for this feature", "how do we measure success here", "define success criteria".
disable-model-invocation: false
user-invocable: true
---

# Feature Success Metrics

Decide before launch what success means, in numbers, so the post-launch review is not an argument.

## Read first

- `outputs/analyses/metrics-framework.md` and `north-star-metric.md`, features must ladder to something
- `context-library/metrics/` or the analytics MCP for baselines and existing dashboards
- `context-library/prds/` and `outputs/prds/` for what the feature is meant to do
- `context-library/strategy/` for the STEDII framing used by `/experiment-metrics`

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- What is this feature supposed to change about user behaviour? Metrics follow the behaviour change, not the feature.
- When will you judge it? A metric with no evaluation date never gets evaluated.

## Process

1. Start from the behaviour change, not from what is easy to instrument.
2. Pick one primary metric. Features with three primary metrics have none.
3. Add two or three secondary metrics, and be clear they inform rather than decide.
4. Add counter-metrics. Anything that could get worse while the primary improves: latency, support volume, retention of an adjacent segment.
5. Set a baseline for every metric with a source and a date, and a target with the reasoning behind the number.
6. Check measurability against STEDII: sensitive enough to move, trustworthy, efficient to compute, debuggable, interpretable, inclusive across segments.
7. Flag instrumentation gaps now, with an owner. Discovering after launch that the event was never fired is the standard failure.
8. Set the evaluation date and say what result would mean roll back.

## Output

Save to ``outputs/analyses/<feature-slug>-metrics.md``.

```markdown
# Success metrics: <feature>

**Behaviour change targeted:** <one line> | **Judged on:** <date>
**Ladders to:** <North Star or input metric>

## Primary
| Metric | Baseline | Target | Source | Why this target |

## Secondary
| Metric | Baseline | Watch for |

## Counter-metrics
| Metric | Must not exceed | Why it could get worse |

## STEDII check
| Criterion | Pass? | Note |

## Instrumentation gaps
| Event needed | Owner | By when |

## Roll-back trigger
<The result that means undo this.>
```

## Quality bar

- Exactly one primary metric.
- Counter-metrics are present and specific.
- Every target has reasoning, not just a round number.
- Instrumentation gaps are found before launch, with owners.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/experiment-metrics` for the full STEDII treatment.
- `/feature-results` after launch.
