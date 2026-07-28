---
name: impact-sizing
description: Quantify the likely value of a feature or bet before committing to it, using real baselines, an explicit model, and a calibration check against how past estimates turned out. Use on /impact-sizing, "how much is this worth", "size the opportunity", "is this feature worth building".
disable-model-invocation: false
user-invocable: true
---

# Impact Sizing

Put a defensible number on a bet before the team spends a quarter on it, and show the assumptions the number rests on.

## Read first

- `context-library/metrics/` or the analytics MCP for the baseline, sizing without a baseline is guessing
- `outputs/analyses/` for past sizings and their actual outcomes, that is the calibration data
- `context-library/prds/` and `outputs/prds/` for what is being sized
- `context-library/research/` for demand evidence
- `context-library/business-info-template.md` for pricing, margins and segment sizes

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- What is the metric this is supposed to move? Sizing without a target metric produces a number with no units.
- What is the build cost, roughly? Impact without cost is half an answer.

## Process

1. Get the baseline from real data. If analytics are connected, query them. If not, say which number is assumed and mark it.
2. Write the model explicitly as a chain: reach, times conversion, times value. Every step visible and challengeable.
3. Give three scenarios: conservative, expected, optimistic. A single point estimate hides the uncertainty that matters.
4. Name the single assumption the estimate is most sensitive to, and say how wrong it can be before the decision flips.
5. Check calibration against past sizings in `outputs/analyses/`. If this PM's estimates have run 2x optimistic, apply that and say so.
6. Compare against build cost to give a rough return, and against the other things the team could build instead.
7. State the confidence level and what would raise it. Sometimes a one-week test beats a better spreadsheet.

## Output

Save to ``outputs/analyses/<feature-slug>-impact-sizing.md``.

```markdown
# Impact sizing: <feature>

**Target metric:** <metric> | **Baseline:** <number, source, date>

## Model
<reach> x <conversion> x <value> = <impact>

| Step | Value | Source | Confidence |

## Scenarios
| | Conservative | Expected | Optimistic |
| Impact | | | |

## Most sensitive assumption
<Which one, and how wrong it can be before the decision changes.>

## Calibration
<How past estimates from this workspace compared to actuals, and the adjustment applied.>

## Cost and return
<Build cost, rough return, and what else the team could build instead.>

## Confidence
<Level, and the cheapest thing that would raise it.>
```

## Quality bar

- The model is a visible chain, not a single number.
- Baselines cite a source and a date.
- Three scenarios, always.
- Past calibration is checked and applied.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/prd-draft` after sizing justifies the build.
- `/feature-results` closes the loop on whether the estimate held.
