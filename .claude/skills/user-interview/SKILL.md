---
name: user-interview
description: 'Process a raw user or customer interview into structured findings: jobs, pains, quotes, surprises and follow-ups, checked against past interviews so themes accumulate instead of resetting. Use on /user-interview, "process this interview", "here''s a customer call transcript", "what did we learn from this user".'
disable-model-invocation: false
user-invocable: true
---

# Process a User Interview

Turn one interview into evidence that compounds, rather than a transcript nobody reads again.

## Read first

- `templates/interview_template.md` for the structure
- `context-library/research/`, especially past interviews in the same study, so themes build
- `context-library/strategy/jtbd-canvas.md` for the jobs framing
- `context-library/prds/` and `outputs/prds/` if the interview relates to something being specced

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Which study or question is this interview part of? A one-off call and interview 7 of 12 get processed differently.
- Who is this person, in segment terms? Their segment determines how much weight the finding carries.

## Process

1. Read the whole transcript first, then write. The best signal is usually a throwaway line halfway through.
2. Pull the jobs: what was this person trying to get done, and in what circumstance. Use their words, not product categories.
3. Pull the pains, with the workaround they use today. A pain with an elaborate workaround is a strong pain, a pain with no workaround may not be real.
4. Capture verbatim quotes. These are the currency of research, and PRDs need them. Never paraphrase inside quote marks.
5. Flag surprises: anything that contradicts what the team believed. Surprises are the highest-value output of an interview.
6. Check against past interviews in the study. Mark each theme as new, confirming, or contradicting.
7. Note follow-up questions this interview raised for the next one.
8. Separate what the person said from what you concluded. Label conclusions "(inferred)".

## Output

Save to ``outputs/research-synthesis/<YYYY-MM-DD>-interview-<participant-slug>.md``.

```markdown
# Interview: <participant>, <date>

**Segment:** <segment> | **Study:** <study name, interview n of m>

## TL;DR
<Three bullets.>

## Jobs
| Job | Circumstance | Current solution |

## Pains
| Pain | Severity signal | Workaround today |

## Surprises
<Anything that contradicts what the team believed.>

## Quotes
> "<verbatim>" - on <topic>

## Theme check
| Theme | New / Confirms / Contradicts | Seen in |

## Follow-ups for next interview
- ...
```

## Quality bar

- Quotes are verbatim, always.
- Every theme is marked new, confirming or contradicting against prior interviews.
- Observation and inference are separated, inferences labelled.
- Surprises get their own section even when there are none, say "none" rather than dropping the section.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/interview-guide` to design the next one.
- `/user-research-synthesis` once several interviews are done.
