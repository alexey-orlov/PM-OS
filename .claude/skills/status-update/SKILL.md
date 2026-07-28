---
name: status-update
description: Generate a stakeholder status update by pulling real progress from PRDs, metrics, meetings and shipped work, tailored to the audience reading it. Use on /status-update, "write my weekly update", "update for the exec team", "status for stakeholders".
disable-model-invocation: false
user-invocable: true
---

# Status Update

Write the update from what actually happened, in the register the audience reads in, without the PM having to reconstruct the week from memory.

## Read first

- `outputs/weekly-reviews/` for what shipped and what slipped, this is the source material
- `context-library/prds/` and `outputs/prds/` for status of in-flight work
- `context-library/metrics/` or the analytics MCP for numbers that moved
- `context-library/meetings/` and `outputs/meeting-notes/` for decisions and blockers
- `context-library/stakeholder-template.md` plus any stakeholder profiles alongside it for who is reading and what they care about
- `context-library/writing-style-executive.md` for exec audiences, `context-library/writing-style-internal.md` for team audiences

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Who is the audience? Exec, team, cross-functional partners, or the whole company. It changes everything about the draft.
- Is there an ask? Most updates that need something bury it at the bottom.

## Process

1. Identify the audience and load the matching writing style. An exec update leads with the number, a team update leads with the work.
2. Pull progress from the workspace rather than asking the PM to recall it.
3. Lead with the "so what". For execs that means impact and decisions needed, in the first three lines.
4. Use real numbers. "Activation up" is noise, "activation up 4 points to 38%" is an update.
5. Be straight about what slipped and why. Buried bad news costs more than early bad news.
6. Put any ask in its own section with a name and a date attached.
7. Keep it to the length the audience will actually read. Exec updates are short.

## Output

Save to ``outputs/status-updates/<YYYY-MM-DD>-<audience>-update.md``.

```markdown
# <Initiative or team> update, <date>

## Headline
<One or two sentences. The so-what.>

## Progress
- <What moved, with numbers>

## Slipped
| What | Why | New date |

## Metrics
| Metric | Last | Now | Target |

## Decisions needed
| Decision | Who | By when |

## Next
- ...
```

## Quality bar

- Numbers, not adjectives.
- Slippage is stated plainly with a revised date, never omitted.
- Any ask names a person and a date.
- Length matches the audience. If an exec update runs past a screen, cut it.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/weekly-review` produces the raw material.
- `/slack-message` for the short-form version.
