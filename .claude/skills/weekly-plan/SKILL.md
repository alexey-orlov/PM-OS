---
name: weekly-plan
description: Set next week's priorities and tie them to quarterly goals, so daily planning has something to serve. Use on /weekly-plan, "plan my week", "what are my priorities this week", typically Monday morning.
disable-model-invocation: false
user-invocable: true
---

# Weekly Plan

Pick the three to five things that will matter this week and connect each one to a quarterly goal. Everything else is negotiable.

## Read first

- `outputs/weekly-reviews/` for last week's review, especially what slipped
- `context-library/strategy/`, the quarterly OKRs are what priorities must ladder to
- `context-library/prds/` and `outputs/prds/` for what is mid-flight and what is due
- `context-library/meetings/` and `outputs/meeting-notes/` for commitments made last week
- Calendar MCP for the week's meeting load, it is a real capacity constraint

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Anything landing this week that is not visible in the workspace? Launches, board reviews, someone's last week.
- Only if the quarterly goals are missing: what is the team actually being measured on this quarter?

## Process

1. Start from last week's review. What slipped carries forward with an explicit decision: still a priority, or dropped?
2. Read the quarterly goals. Any candidate priority that serves none of them needs a reason to be on the list.
3. Check the calendar load. A week with 20 hours of meetings holds two priorities, not five. Say the number.
4. Pick three to five priorities. For each: the outcome (not the activity), why it matters this week, and what "done" looks like Friday.
5. Name what you are explicitly not doing. A weekly plan without a not-doing list is a to-do list.
6. Flag dependencies on other people early, so the ask goes out Monday rather than Thursday.

## Output

Save to ``outputs/weekly-plans/week-of-<YYYY-MM-DD>.md``.

```markdown
# Week of <date>

**Capacity:** <meeting hours vs focus hours> | **Quarter:** <Q, and the goals in play>

## Priorities
| # | Outcome | Serves | Done looks like | Risk |

## Carried from last week
| Item | Why it slipped | Still a priority? |

## Explicitly not doing
- ...

## Dependencies to unblock Monday
| Ask | Who | By when |
```

## Quality bar

- Priorities are outcomes ("pricing PRD approved") not activities ("work on pricing").
- Each one names the quarterly goal it serves, or an explicit reason it does not.
- The not-doing list is filled in.
- Capacity is stated in hours, and the priority count respects it.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/daily-plan` executes against this.
- `/weekly-review` closes the loop on Friday.
