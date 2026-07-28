---
name: meeting-cleanup
description: Batch process a backlog of meeting transcripts or a full day of meetings at once, deduplicating action items across them and flagging conflicting decisions. Use on /meeting-cleanup, "process all my meetings from today", "clean up my meeting backlog", "I have five transcripts to get through".
disable-model-invocation: false
user-invocable: true
---

# Meeting Cleanup

Get through a pile of meetings in one pass, and catch the things only visible across meetings: duplicate actions, contradictory decisions, the same blocker raised in three rooms.

## Read first

- Every transcript or note file the PM points at
- `context-library/meetings/` and `outputs/meeting-notes/` for context on each series
- `context-library/stakeholder-template.md` plus any stakeholder profiles alongside it for names and roles

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Where are the transcripts? A folder, pasted text, or a list of files.

## Process

1. Process the meetings in parallel, one sub-agent per transcript, each running the `/meeting-notes` process.
2. Write each meeting's notes to its own file, same convention as `/meeting-notes`.
3. Then do the cross-meeting pass, which is the actual point of this skill.
4. Deduplicate action items. The same task assigned in two meetings is one task, and the duplication is worth flagging to the PM.
5. Find contradictions. Two meetings that decided opposite things about the same scope is the highest-value finding this skill produces, put it at the top.
6. Find repeated blockers. A dependency raised in three separate meetings is an escalation, not three notes.
7. Produce one consolidated action list across all meetings, grouped by owner.
8. Offer `/create-tickets` on the consolidated list, not per meeting.

## Output

Save to `one file per meeting in `outputs/meeting-notes/`, plus `outputs/meeting-notes/<YYYY-MM-DD>-cleanup-summary.md``.

```markdown
# Meeting cleanup, <date>

**Processed:** <n meetings> | **Files:** <links>

## Conflicts and contradictions
| Meeting A said | Meeting B said | Needs resolving by |

## Repeated blockers (escalate)
| Blocker | Raised in | By whom |

## Consolidated actions by owner
### <Owner>
| Action | From meeting | Due |

## Duplicates merged
| Action | Appeared in |
```

## Quality bar

- Contradictions go first, they are the reason to run this rather than `/meeting-notes` five times.
- Consolidated actions are grouped by owner, not by meeting. Owners need one list.
- A blocker raised in three meetings is labelled as an escalation.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/meeting-notes` for a single meeting.
- `/create-tickets` on the consolidated list.
