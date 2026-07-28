---
name: meeting-notes
description: Turn a raw meeting transcript or rough notes into structured notes with decisions, owned action items and follow-ups, linked back to the relevant PRD or strategy doc. Use on /meeting-notes, "process this transcript", "turn these notes into actions", or when the PM pastes meeting content.
disable-model-invocation: false
user-invocable: true
---

# Meeting Notes

Convert a wall of transcript into the four things that matter afterwards: what was decided, who owes what, what is still open, and what changed.

## Read first

- `context-library/stakeholder-template.md` plus any stakeholder profiles alongside it, to get names, roles and known positions right
- `context-library/prds/` and `outputs/prds/` and `context-library/strategy/`, to link the meeting to what it affects
- `context-library/meetings/` and `outputs/meeting-notes/` for the previous meeting in this series, so you can track what moved
- `context-library/decisions/` to check whether this reverses something already decided

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Only if the transcript does not make it clear: who was in the room, and what was the meeting for?

## Process

1. Read the whole transcript before writing. Notes written while reading miss the decision that got reversed on page four.
2. Extract decisions, with the rationale actually given. A decision without its reasoning is useless in three months.
3. Extract action items. Every one needs an owner and a date. If the transcript does not name one, write "owner: unassigned" and flag it, do not silently assign it to the PM.
4. Separate the PM's actions from other people's, they get tracked differently.
5. Capture open questions that were raised and not resolved.
6. Note anything that changes an existing PRD, decision or timeline, and say which file.
7. Pull two or three verbatim quotes that carry real signal, especially customer or exec language worth reusing.
8. Check against the previous meeting in the series: what was supposed to be done by now, and was it?
9. Offer `/create-tickets` for engineering-bound actions.

## Output

Save to ``outputs/meeting-notes/<YYYY-MM-DD>-<meeting-slug>.md``.

```markdown
# <Meeting name>, <date>

**Attendees:** <names and roles> | **Purpose:** <one line>

## TL;DR
<Three bullets. What someone who missed it needs.>

## Decisions
| Decision | Rationale | Decided by |

## Action items, mine
| Action | Due | Related to |

## Action items, others
| Action | Owner | Due | Related to |

## Open questions
| Question | Who can answer | Needed by |

## Changes to existing docs
- <file> - <what changed>

## Notable quotes
> "<quote>" - <name>

## Since last time
<What was due from the previous meeting, and whether it landed.>
```

## Quality bar

- Every action item has an owner and a date, or is explicitly flagged as unassigned.
- Decisions carry their rationale.
- Never invent an owner. Unassigned is a finding, not a gap to paper over.
- Quotes are verbatim. Paraphrase goes in the body, not in quote marks.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/meeting-cleanup` to batch process a whole day of meetings.
- `/create-tickets` for actions that belong in Linear or Jira.
- `/decision-doc` when a decision deserves its own document.
