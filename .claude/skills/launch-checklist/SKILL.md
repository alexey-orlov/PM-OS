---
name: launch-checklist
description: Build a prioritized launch readiness checklist with owners, dependencies and the critical path, covering product, go-to-market, support, legal and measurement. Use on /launch-checklist, "are we ready to launch", "build the launch plan", "what do we need before we ship".
disable-model-invocation: false
user-invocable: true
---

# Launch Checklist

Surface the things that will delay the launch while there is still time to fix them, with a name against each one.

## Read first

- `templates/launch-checklist-template.md` for the house structure
- `context-library/prds/` and `outputs/prds/` for scope and success criteria
- `context-library/launches/` for previous launches, especially what went wrong
- `outputs/analyses/<feature>-metrics.md`, measurement readiness is a launch blocker and gets forgotten
- `context-library/stakeholder-template.md` plus any stakeholder profiles alongside it for who owns what

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Target launch date, and is it fixed or a goal?
- What kind of launch? A silent rollout, a beta, and a marketing launch have very different checklists.

## Process

1. Set the launch type first. Over-checklisting a silent rollout wastes a week, under-checklisting a marketing launch loses one.
2. Cover all the tracks, not just product: engineering readiness, measurement and instrumentation, support and docs, go-to-market and comms, legal and privacy, and rollback.
3. Check instrumentation explicitly. Launching without the events firing means no post-launch analysis, and it is the most common miss.
4. Confirm the rollback plan exists and has been tested. "We can revert" is not a rollback plan.
5. Put a named owner on every item. Items owned by a team are owned by nobody.
6. Mark dependencies and derive the critical path. The critical path, not the item count, is what determines the date.
7. Separate blocking items from nice-to-have, and be strict. A checklist where everything blocks cannot be triaged in the last week.
8. Pull lessons from previous launches in `context-library/launches/` and add the items that were missed last time.
9. Give an honest readiness read against the target date.

## Output

Save to ``outputs/analyses/<feature-slug>-launch-checklist.md``.

```markdown
# Launch checklist: <feature>

**Target:** <date> | **Type:** <silent | beta | full> | **Readiness:** <on track | at risk | not ready>

## Critical path
<The chain that determines the date.>

## Blocking
| # | Item | Track | Owner | Due | Status |

## Non-blocking
| # | Item | Track | Owner |

## Measurement readiness
| Event / metric | Instrumented? | Owner |

## Rollback plan
<How, who decides, how long it takes. Tested?>

## Lessons applied from past launches
| Past miss | Item added |

## Honest read
<Will this date hold, and what would have to be true.>
```

## Quality bar

- Every item has a named person.
- Instrumentation readiness has its own section.
- The rollback plan is specific and states whether it has been tested.
- Blocking and non-blocking are genuinely separated.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/feature-metrics` defines what to instrument.
- `/feature-results` after launch.
