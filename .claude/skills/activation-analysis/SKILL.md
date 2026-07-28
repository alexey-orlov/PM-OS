---
name: activation-analysis
description: Diagnose the activation funnel using the Setup, Aha, Habit framework, pulling real step conversion and time-to-value from analytics, and connect the findings to retention. Use on /activation-analysis, "why aren't users activating", "analyze our onboarding", "where do new users drop off".
disable-model-invocation: false
user-invocable: true
---

# Activation Analysis

Find the specific step where new users stop, and say why, before anyone redesigns an onboarding flow on instinct.

## Read first

- `context-library/metrics/` or the analytics MCP for step conversion, time-to-value, and D1/D7/D30 by cohort
- `context-library/research/` for onboarding interviews and support themes
- `outputs/journey-maps/` if a journey map exists
- `context-library/strategy/hook-retain-expand-model.md` and `plg-iceberg-framework.md`
- `outputs/analyses/` for prior activation work, so this builds rather than repeats

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- What counts as activated here? If the team has no shared definition, that gap is the first finding.
- Which segment or channel? Activation for self-serve and sales-led users are different funnels.

## Process

1. Diagnose before prescribing. Do not open with onboarding recommendations.
2. Define or confirm the activation event: the moment a user has experienced the core value, not the moment they finished signup.
3. Split the funnel into Setup (getting ready), Aha (first value) and Habit (repeated value), and get conversion for each step.
4. Find the biggest single drop. That step, not the whole funnel, is the subject of the analysis.
5. Measure time-to-value. Long time-to-value causes drop-off even where step conversion looks fine.
6. Segment by channel, plan and use case. Activation problems are usually concentrated, and the average hides them.
7. Cross-check with research and support tickets for why the drop happens. Analytics say where, research says why.
8. Connect to retention: check whether activated users actually retain better. If they do not, the activation definition is wrong and that is the real finding.
9. Recommend two or three specific interventions with expected impact, ranked by drop-size times fixability.

## Output

Save to ``outputs/analyses/activation-analysis-<YYYY-MM-DD>.md``.

```markdown
# Activation analysis, <date>

**Activation event:** <definition> | **Segment:** <who> | **Source:** <analytics source>

## Answer first
<Where users stop and why, in three sentences.>

## Funnel
| Stage | Step | Enter | Continue | Drop | Median time |
| Setup | | | | | |
| Aha | | | | | |
| Habit | | | | | |

## The biggest drop
<Which step, how big, and the evidence for why.>

## By segment
| Segment | Activation rate | Note |

## Does activation predict retention?
<Activated vs non-activated D30. If not, the definition is wrong.>

## Recommended interventions
| Fix | Step | Expected impact | Effort |
```

## Quality bar

- Diagnosis comes before recommendations.
- The activation event is a value moment, not a signup step.
- Segmented, always. Averages hide the finding.
- The activation-to-retention link is checked, not assumed.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/retention-analysis` for what happens after activation.
- `/journey-map` for the qualitative view.
