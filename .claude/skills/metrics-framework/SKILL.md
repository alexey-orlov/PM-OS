---
name: metrics-framework
description: Build the leading and lagging indicator hierarchy under the North Star, so teams have inputs they can move weekly rather than outcomes they can only watch. Use on /metrics-framework, "build our metrics framework", "what are our leading indicators", "set up the metric tree".
disable-model-invocation: false
user-invocable: true
---

# Metrics Framework

Give the team a small set of weekly-movable inputs that provably roll up to the outcomes the business cares about.

## Read first

- `outputs/analyses/north-star-metric.md` or the strategy docs, for the North Star this hangs under
- `context-library/metrics/` or the analytics MCP for what is actually instrumented today
- `context-library/strategy/` for the OKRs the framework has to serve
- `context-library/strategy/growth-loops-reference.md` and `plg-iceberg-framework.md`

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Is there a North Star already? Run `/define-north-star` first if not, a metrics framework without one has no apex.
- Which team is this for? Framework scope follows team scope.

## Process

1. Anchor on the North Star and the business outcomes underneath it (revenue, retention, efficiency).
2. Work down: lagging indicators (outcomes, measured monthly or quarterly), then leading indicators (inputs, measured weekly), then operational metrics the team watches daily.
3. For each leading indicator, prove the link to its lagging metric. A leading indicator with no demonstrated correlation is a guess, mark it as unvalidated rather than dropping it.
4. Check instrumentation. Any metric in the framework that is not currently tracked gets an explicit instrumentation task with an owner.
5. Cap the framework. Five to seven leading indicators is a framework, twenty is a dashboard nobody reads.
6. Set review cadence per tier, and name who owns each metric.
7. Add counter-metrics for anything gameable, for example pair activation rate with 30-day retention so nobody games onboarding.
8. Flag which metrics the connected MCPs can serve automatically.

## Output

Save to ``outputs/analyses/metrics-framework.md``.

```markdown
# Metrics framework

**North Star:** <metric> | **Team:** <who> | **Reviewed:** <cadence>

## Tier 1: lagging (monthly/quarterly)
| Metric | Current | Target | Owner |

## Tier 2: leading (weekly)
| Metric | Current | Target | Owner | Link to lagging | Validated? |

## Tier 3: operational (daily)
| Metric | Alert threshold | Owner |

## Counter-metrics
| Primary | Counter | Why |

## Instrumentation gaps
| Metric | Not tracked because | Owner | By when |
```

## Quality bar

- Leading indicators are movable within a week. If it takes a quarter to move, it is lagging.
- Every leading-to-lagging link is either validated against data or marked unvalidated.
- Gameable metrics have counter-metrics.
- Five to seven leading indicators maximum.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/define-north-star` sets the apex.
- `/feature-metrics` for a single feature, `/experiment-metrics` for experiment quality.
