---
name: retention-analysis
description: Analyze retention cohorts, find where the curve flattens or fails to, segment by behaviour, and connect churn causes to activation and product gaps. Use on /retention-analysis, "analyze our retention", "why are users churning", "look at our cohort curves".
disable-model-invocation: false
user-invocable: true
---

# Retention Analysis

Read the retention curve properly, find which users stay and what they do differently, and locate the churn cause instead of guessing at it.

## Read first

- `context-library/metrics/` or the analytics MCP for cohort curves, ideally by weekly or monthly cohort
- `context-library/research/` for churn interviews and cancellation reasons
- `outputs/analyses/activation-analysis-*.md`, activation and retention are usually the same problem
- `context-library/strategy/hook-retain-expand-model.md` for the lifecycle frame

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- What is the retention event? Logging in and getting value are very different curves.
- Which cohorts and what window? Monthly cohorts over 12 months is a normal starting point.

## Process

1. Pull the curve and check whether it flattens. A curve that flattens has a product-market fit core, a curve that goes to zero does not. This is the single most important read.
2. Find where the flattening happens, and what percentage it flattens at. That number is the retained core.
3. Compare cohorts over time. Improving cohorts mean the product is getting better, flat cohorts mean shipping is not moving retention.
4. Segment by behaviour, not just by demographics. Find the actions that retained users take in their first week that churned users do not.
5. Be careful with the correlation. The feature that retained users use is not automatically the cause of retention, say which of these you have evidence for.
6. Pull churn reasons from research and cancellation data, and match them to the curve shape. Early churn usually means an onboarding or expectation problem, late churn usually means a value or competition problem.
7. Check whether the churn is concentrated in a segment that was never a good fit. That is a targeting fix, not a product fix.
8. Recommend interventions split by curve phase, early churn and late churn need different fixes.

## Output

Save to ``outputs/analyses/retention-analysis-<YYYY-MM-DD>.md``.

```markdown
# Retention analysis, <date>

**Retention event:** <definition> | **Cohorts:** <range> | **Source:** <analytics>

## Answer first
<Does the curve flatten, where, at what level, and what is driving churn.>

## Curve
| Cohort | D1 | D7 | D30 | D90 | Flattens at |

## Cohort trend
<Are newer cohorts better? If not, shipping is not moving retention.>

## The retained core
<What % flattens out, and who they are.>

## Behavioural split
| Action in week 1 | Retained D30 | Not retained D30 | Causal evidence? |

## Churn reasons
| Reason | Source | Early or late churn |

## Interventions
| Fix | Targets early or late churn | Expected impact |
```

## Quality bar

- Says clearly whether the curve flattens, that read comes first.
- Correlation and causation are separated explicitly in the behavioural split.
- Early churn and late churn are treated as different problems.
- Cohort-over-time trend is included, not just a single curve.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/activation-analysis` for the front of the funnel.
- `/expansion-strategy` for revenue retention.
