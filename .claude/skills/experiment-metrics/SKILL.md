---
name: experiment-metrics
description: 'Validate that an experiment''s metrics are trustworthy using the STEDII framework: sensitive, trustworthy, efficient, debuggable, interpretable and inclusive. Use on /experiment-metrics, "is this metric good enough to test on", "STEDII check", "validate our experiment metrics".'
disable-model-invocation: false
user-invocable: true
---

# Experiment Metrics (STEDII)

Check the metric before the experiment runs, so the result means something when it arrives.

## Read first

- The experiment design or PRD under review
- `context-library/metrics/` or the analytics MCP for historical variance and instrumentation quality
- `outputs/analyses/metrics-framework.md` so the experiment metric ladders to something real
- Past experiments in `outputs/analyses/` for known measurement problems

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- What is the primary metric, and what change is expected in it?
- Has this metric been used in an experiment before? Known behaviour beats theory.

## Process

1. **Sensitive:** can the metric move enough to detect the expected effect in the run time? Check historical variance. A metric with high variance and a small expected effect will not resolve.
2. **Trustworthy:** does the instrumentation actually work? Check for known tracking gaps, bot traffic, and whether the metric has ever been validated against a source of truth.
3. **Efficient:** how fast does it become available? A metric that needs 90 days is not an experiment metric, find a leading proxy and note the trade-off.
4. **Debuggable:** when it moves, can you find out why? A composite score that moves without a decomposable cause produces results nobody can act on.
5. **Interpretable:** does everyone agree what up means? Session length going up can be engagement or confusion. State the intended direction and the confound.
6. **Inclusive:** does it hold across segments, devices and locales? A metric that only works for one platform will show a fake result when traffic mix shifts.
7. Give a pass, caution or fail per dimension with a specific reason, then an overall verdict.
8. Where a dimension fails, propose the fix or the alternative metric.

## Output

Save to ``outputs/analyses/<experiment-slug>-stedii.md``.

```markdown
# STEDII check: <experiment>

**Primary metric:** <metric> | **Expected effect:** <size> | **Verdict:** <good to run | fix first | do not run>

| Criterion | Verdict | Reason | Fix |
| Sensitive | | | |
| Trustworthy | | | |
| Efficient | | | |
| Debuggable | | | |
| Interpretable | | | |
| Inclusive | | | |

## Biggest risk
<The dimension most likely to make this result useless.>

## Recommended metric changes
| Current | Proposed | Why |

## Guardrail metrics
| Metric | Must not move beyond |
```

## Quality bar

- Every dimension gets a verdict and a reason, not a checkmark.
- Sensitivity is checked against real historical variance.
- Where a dimension fails there is a concrete fix or alternative metric.
- Guardrail metrics are specified.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/experiment-decision` to decide whether to test at all.
- `/feature-metrics` for non-experiment success criteria.
