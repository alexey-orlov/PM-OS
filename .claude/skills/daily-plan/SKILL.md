---
name: daily-plan
description: Generate a prioritized plan for today from the PM's active PRDs, recent meetings, weekly priorities, stakeholder commitments and connected tools. Use on /daily-plan, "what should I work on today", "plan my day", "what's on my plate".
disable-model-invocation: false
user-invocable: true
---

# Daily Plan

Start the day with a short list of what actually matters, drawn from real commitments rather than a blank page.

## Read first

- `outputs/weekly-plans/` for this week's stated priorities, today should serve them
- `context-library/meetings/` and `outputs/meeting-notes/`, especially open action items assigned to the PM
- `context-library/prds/` and `outputs/prds/` for what is mid-flight
- `context-library/stakeholder-template.md` plus any stakeholder profiles alongside it for who is waiting on what
- Calendar and task MCPs if connected, for today's meetings and open tickets

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Only ask if the week's priorities are missing or stale. Otherwise just produce the plan, a daily planner that interrogates you is worse than no planner.

## Process

1. Pull today's meetings from the calendar MCP if connected. Meeting-heavy days need a different plan than open days, say which one this is.
2. Gather open action items from recent meeting notes where the owner is the PM.
3. Check the weekly plan and classify today's candidates against it. Anything that serves no weekly priority goes in a separate "pulls" list rather than the main plan.
4. Apply LNO thinking: mark each item Leverage, Neutral or Overhead. Protect at least one block for a Leverage item.
5. Cap the plan at three to five real items. A ten-item daily plan is a wish list.
6. Call out what is waiting on someone else, with a nudge suggestion where a follow-up is overdue.
7. Flag conflicts, for example a PRD due today with four hours of meetings booked.

## Output

Save to ``outputs/weekly-plans/daily-<YYYY-MM-DD>.md``.

```markdown
# Daily plan, <date>

**Shape of the day:** <meeting-heavy | open | mixed> | **Meetings:** <count, hours>

## Top 3
1. <Item> (Leverage) - serves <weekly priority>
2. ...

## If time allows
- ...

## Waiting on others
| What | Who | Since | Nudge? |

## Watch out
<Conflicts, overcommitments, a deadline that will not survive the meeting load.>
```

## Quality bar

- Three to five items, never ten.
- Every item traces to a weekly priority, a commitment made in a meeting, or an explicit decision to do it anyway.
- Say plainly when the day is overcommitted rather than producing a plan that cannot be executed.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/weekly-plan` sets the priorities this plan serves.
- `/prioritize` for the full LNO pass on a backlog.
