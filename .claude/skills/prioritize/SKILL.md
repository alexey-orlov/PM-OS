---
name: prioritize
description: Classify a backlog or task list using the LNO framework (Leverage, Neutral, Overhead), aligned to strategy pillars, flagging what to delegate, batch or drop. Use on /prioritize, "prioritize my backlog", "what should I focus on", "help me triage this list".
disable-model-invocation: false
user-invocable: true
---

# Prioritize with LNO

Sort work by the return it produces, not by who asked loudest, and make the delegate-and-drop calls explicit.

## Read first

- `context-library/strategy/` for the pillars each item should serve
- `context-library/prds/` and `outputs/prds/` for what is already committed
- `outputs/weekly-plans/` for stated priorities
- `context-library/metrics/` for what the business actually needs moved

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Where is the list? Pasted, a file, or a ticket query.
- Prioritizing the PM's own time, or the team's roadmap? Different exercise, LNO fits the first better.

## Process

1. Classify each item: **Leverage** (outsized return, worth the PM's best hours), **Neutral** (has to be good, not exceptional), **Overhead** (must be done, do it fast and adequately).
2. For each item, name the strategy pillar it serves. Anything serving none goes on a separate list, that list is the real finding.
3. Check the ratio. If Leverage is under 20% of the list the PM is running an operations job, say so directly.
4. Mark what can be delegated, and to whom. Overhead the PM is doing personally is the fastest win available.
5. Mark what can be batched. Overhead done in one block costs less than the same work scattered across the week.
6. Recommend drops. Every prioritization exercise that drops nothing has not prioritized.
7. Sequence the top items by dependency, not just by score. Something blocking three other things moves up regardless of its own value.

## Output

Save to ``outputs/analyses/prioritization-<YYYY-MM-DD>.md``.

```markdown
# Prioritization, <date>

**Items:** <n> | **Mix:** <L% / N% / O%>

## Leverage
| # | Item | Serves | Why it is leverage |

## Neutral
| # | Item | Serves | Good enough looks like |

## Overhead
| # | Item | Delegate to | Batch with |

## Serves no pillar
| Item | Who asked | Recommend |

## Recommended drops
| Item | Why |

## Sequence
<Top items in dependency order, not score order.>
```

## Quality bar

- The L/N/O mix is stated as percentages, and a low Leverage share is called out.
- Every item names its strategy pillar or lands in the serves-nothing list.
- There is a drop list.
- Delegation targets are named people, not "the team".
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/daily-plan` and `/weekly-plan` consume this.
- `/impact-sizing` when items need quantifying before ranking.
