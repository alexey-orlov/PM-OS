---
name: experiment-decision
description: Decide whether a change should be A/B tested or just shipped, based on traffic, expected effect size, reversibility and the cost of being wrong. Use on /experiment-decision, "should we A/B test this", "do we need an experiment here", "can we just ship it".
disable-model-invocation: false
user-invocable: true
---

# Experiment or Ship

Stop the two standard mistakes: testing changes that will never reach significance, and shipping changes whose failure is expensive and invisible.

## Read first

- `context-library/metrics/` or the analytics MCP for traffic volume and baseline conversion on the surface in question
- `outputs/analyses/` for past experiments, their effect sizes and how long they ran
- `context-library/prds/` and `outputs/prds/` for the change being considered
- `context-library/strategy/` for the STEDII framing

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- What is the change, and which metric is it meant to move?
- Is it reversible? A change you can roll back in an hour has a much lower cost of being wrong.

## Process

1. Get real traffic numbers for the affected surface. This is the constraint that usually decides the answer.
2. Estimate the minimum detectable effect at that traffic in a reasonable run time (two to four weeks). If the MDE is larger than the plausible effect, the experiment cannot answer the question, say so and stop there.
3. Weigh the cost of being wrong: revenue exposure, user harm, reversibility, and whether failure would even be visible without a test.
4. Ship without a test when: the change is small and reversible, the effect is obvious, traffic is too low to detect anything, or it is a bug fix or a compliance requirement.
5. Test when: the change is expensive to reverse, the direction is genuinely uncertain, the effect matters commercially, and traffic supports detection.
6. Consider the middle options rather than treating it as binary: a staged rollout with monitoring, a holdback group, or a qualitative test with ten users.
7. If testing, sketch the design: unit of randomization, primary metric, guardrails, duration and stopping rule. A test without a stopping rule gets stopped when someone likes the number.
8. Give a clear recommendation.

## Output

Save to ``outputs/analyses/<change-slug>-experiment-decision.md``.

```markdown
# Experiment or ship: <change>

**Recommendation:** <ship | test | staged rollout | qualitative test>

## The change
<What it is, and the metric it should move.>

## Traffic reality
| Surface | Weekly traffic | Baseline conversion | MDE at 2 weeks | MDE at 4 weeks |

## Plausible effect vs detectable effect
<If plausible < detectable, the test cannot answer the question.>

## Cost of being wrong
| Factor | Read |
| Reversibility | |
| Revenue exposure | |
| Would failure be visible without a test? | |

## Recommendation and why
<Take a position.>

## If testing: design
- Unit of randomization:
- Primary metric:
- Guardrails:
- Duration and stopping rule:
```

## Quality bar

- Minimum detectable effect is computed from real traffic, not assumed.
- Says plainly when an experiment cannot answer the question at current traffic.
- Middle options (staged rollout, holdback) are considered, not just test-or-ship.
- Any proposed test has a stopping rule defined up front.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/experiment-metrics` for the STEDII quality check on the chosen metric.
- `/feature-results` after the change is live.
