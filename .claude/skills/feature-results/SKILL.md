---
name: feature-results
description: Analyze how a shipped feature actually performed against its predicted impact and success metrics, and extract the calibration lesson for the next estimate. Use on /feature-results, "how did the launch go", "did the feature work", "post-launch analysis".
disable-model-invocation: false
user-invocable: true
---

# Post-Launch Feature Results

Find out whether the feature did what it was supposed to, and feed the estimate-versus-actual gap back so the next sizing is better.

## Read first

- `outputs/analyses/<feature>-metrics.md` for what success was defined as, before looking at any data
- `outputs/analyses/<feature>-impact-sizing.md` for what was predicted
- `context-library/metrics/` or the analytics MCP for what actually happened
- `context-library/prds/` and `outputs/prds/` for the original intent
- `context-library/launches/` for launch context that might explain the numbers

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- How long has it been live? Judging a retention feature after a week produces a wrong answer confidently.

## Process

1. Read the pre-launch success criteria before pulling any data. Reading the data first makes it very easy to discover that the goalposts were always where the ball landed.
2. Pull actuals for the primary, secondary and counter-metrics.
3. Compare against target and against the impact sizing. Report the ratio, for example "delivered 40% of the estimated impact".
4. Check the counter-metrics honestly. A primary metric win with a support-volume blowout is not a win.
5. Segment the results. An average that hides a strong win in one segment and a regression in another is the most common way a post-launch read goes wrong.
6. Explain the gap between predicted and actual. Which assumption in the sizing model was wrong, specifically.
7. Write the calibration lesson into the output so `/impact-sizing` can use it next time.
8. Recommend: double down, iterate, or roll back. Take a position.

## Output

Save to ``outputs/analyses/<feature-slug>-results.md``.

```markdown
# Results: <feature>

**Launched:** <date> | **Measured over:** <window> | **Verdict:** <double down | iterate | roll back>

## Against target
| Metric | Baseline | Target | Actual | Hit? |

## Against the estimate
<Predicted impact vs actual, as a ratio. Which assumption was wrong.>

## Counter-metrics
| Metric | Before | After | Concern? |

## By segment
| Segment | Result | Note |

## Calibration lesson
<What to adjust in the next impact sizing. Be specific.>

## Recommendation
<Double down, iterate, or roll back, and why.>
```

## Quality bar

- Success criteria are read before the data.
- Results are segmented, not just averaged.
- Counter-metrics are reported even when the primary won.
- The calibration lesson is specific enough to change the next estimate.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/impact-sizing` consumes the calibration lesson.
- `/experiment-decision` if the result is ambiguous.
