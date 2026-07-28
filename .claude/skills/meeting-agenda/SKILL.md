---
name: meeting-agenda
description: Build a structured agenda for an upcoming meeting from past meetings in the series, stakeholder priorities and the docs under discussion. Use on /meeting-agenda, "prep an agenda for X", "what should we cover in the review", "agenda for tomorrow's sync".
disable-model-invocation: false
user-invocable: true
---

# Meeting Agenda

Walk in with a timed agenda that names the decision needed, so the meeting produces an outcome instead of a discussion.

## Read first

- `context-library/meetings/` and `outputs/meeting-notes/` for the previous meeting in this series and its open items
- `context-library/stakeholder-template.md` plus any stakeholder profiles alongside it for what each attendee cares about and how they like to be presented to
- `context-library/prds/` and `outputs/prds/` for any doc that will be discussed
- `context-library/strategy/` if this is a planning or review meeting

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- What decision does the PM need out of this meeting? An agenda without a decision is a status broadcast, and could be a doc.
- Who is attending, and how long?

## Process

1. Pull unresolved items from the last meeting in this series. Those go first, unfinished business decays fastest.
2. Lead with the decision needed, not with context. Context goes in pre-read.
3. Time-box every item. An untimed agenda always overruns on item one.
4. For each item note: what it is, who leads, what the outcome should be (decide, discuss, inform).
5. Mark inform-only items as candidates for pre-read instead. If more than half the agenda is inform, say the meeting could be an email.
6. Attach pre-reads by file path so attendees arrive prepared.
7. Anticipate the objection each key stakeholder will raise, based on their profile, and note it for the PM.

## Output

Save to ``outputs/meeting-notes/<YYYY-MM-DD>-<meeting-slug>-agenda.md``.

```markdown
# Agenda: <meeting>, <date>

**Length:** <mins> | **Attendees:** <names>
**Decision needed:** <the one thing this meeting must produce>

## Pre-read
- <file path> - <why they need it>

## Agenda
| # | Item | Lead | Mins | Outcome |
| 1 | Unfinished from last time | <PM> | 5 | Decide |

## Likely objections
| Stakeholder | Likely objection | Prepared response |

## Parking lot
<Things that will come up and should be deferred.>
```

## Quality bar

- The decision needed is stated at the top, in one line.
- Every item is time-boxed and has an outcome type.
- If most items are inform-only, say the meeting may not be needed.
- Objection prep is specific to named people, drawn from their profiles.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/meeting-notes` afterwards.
- `/meeting-feedback` to check whether the agenda worked.
