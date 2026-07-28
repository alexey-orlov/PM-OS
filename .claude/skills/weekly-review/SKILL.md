---
name: weekly-review
description: 'Review the week: what shipped, what slipped, what was learned, and how the plan compared to reality. Use on /weekly-review, "review my week", "weekly retro", typically Friday afternoon.'
disable-model-invocation: false
user-invocable: true
---

# Weekly Review

Close the loop between what the PM planned and what actually happened, and carry the learning forward instead of losing it.

## Read first

- `outputs/weekly-plans/week-of-*.md` for this week's stated priorities, the review compares against these
- `context-library/meetings/` and `outputs/meeting-notes/` from this week
- `outputs/` broadly, for what was actually produced
- `context-library/decisions/` for decisions made this week
- Git history or ticket MCP for what shipped, if the PM works close to the code

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Anything significant that happened off-workspace? A hallway conversation that changed a decision, a stakeholder mood shift.

## Process

1. Load this week's plan and go priority by priority: done, partly done, or slipped. Be honest, a review that marks everything green teaches nothing.
2. For each slip, name the cause. Underestimated, blocked, deprioritized, or interrupted. The pattern across weeks is the real output.
3. List what actually shipped, including work that was not on the plan. Unplanned work that ate the week is the most useful thing to surface.
4. Pull decisions made and note which ones deserve a `/decision-doc`.
5. Capture learnings: calibration (what took longer than estimated), stakeholder patterns, process friction.
6. Note wins worth telling someone about, they feed straight into `/status-update`.
7. Carry unfinished priorities into a candidate list for `/weekly-plan`.

## Output

Save to ``outputs/weekly-reviews/week-of-<YYYY-MM-DD>.md``.

```markdown
# Week in review, <date>

## Plan vs actual
| Priority | Status | Note |

## Shipped
- ...

## Unplanned work that ate time
| What | Hours (est) | Could it have been avoided? |

## Why things slipped
<Causes, not excuses. Look for the pattern across recent weeks.>

## Learnings
- Calibration: <estimate vs actual>
- Stakeholders: <what you noticed>
- Process: <what to change>

## Wins worth sharing
- ...

## Carrying forward
- ...
```

## Quality bar

- Compare against the written plan, not against memory.
- Name causes for slips. "Ran out of time" is not a cause.
- Track estimate versus actual over time, that calibration data makes `/impact-sizing` better.
- Unplanned work gets its own section, it is usually the biggest finding.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/weekly-plan` consumes the carry-forward list.
- `/status-update` reuses the shipped and wins sections.
