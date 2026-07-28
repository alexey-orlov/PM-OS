---
name: meeting-feedback
description: Assess how effective a meeting actually was, spot recurring patterns across meetings, and suggest concrete changes to the format, cadence or invite list. Use on /meeting-feedback, "was that meeting useful", "how do I make this sync better", "do we still need this meeting".
disable-model-invocation: false
user-invocable: true
---

# Meeting Feedback

Treat recurring meetings as a product with a cost. Measure whether they produce outcomes, and change or kill the ones that do not.

## Read first

- `context-library/meetings/` and `outputs/meeting-notes/` for this meeting and the last several in the series
- The agenda for the meeting, if one exists, to compare intent against outcome
- `context-library/stakeholder-template.md` plus any stakeholder profiles alongside it for attendee context

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- How did it feel? The PM's read on energy and engagement is data the transcript does not carry.

## Process

1. Compare the agenda against what actually got covered. Overrun on item one is the most common failure and the easiest to fix.
2. Count outcomes: decisions made, actions assigned, questions closed. A 60-minute meeting with zero decisions is worth flagging.
3. Compute a rough cost: attendees times duration. Put the number in the output, it changes the conversation about a weekly 12-person sync.
4. Check attendance necessity. Who spoke, who did not, who could have read the notes instead.
5. Look across the last several meetings in the series for patterns: same topic recurring unresolved, same person dominating, actions never closing.
6. Recommend a specific change: shorter, less often, fewer people, async instead, or cancel. Vague advice to "improve facilitation" changes nothing.

## Output

Save to ``outputs/meeting-notes/<YYYY-MM-DD>-<meeting-slug>-feedback.md``.

```markdown
# Meeting effectiveness: <meeting>, <date>

**Cost:** <n attendees x m mins = X person-hours>
**Outcomes:** <n decisions, n actions, n questions closed>

## Agenda vs actual
| Planned | Time given | Covered? |

## Participation
| Attendee | Spoke | Needed? |

## Pattern across the series
<What keeps happening. Look at the last 3 to 5.>

## Recommendation
<One specific change. Shorter, fewer people, async, or cancel.>
```

## Quality bar

- Put the person-hour cost in numbers.
- One specific recommendation, not a list of general improvements.
- Patterns come from at least three meetings in the series, not one bad day.
- Be willing to recommend cancelling the meeting.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/meeting-agenda` to apply the fix next time.
