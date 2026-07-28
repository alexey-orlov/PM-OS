---
name: interview-feedback
description: 'Debrief a PM job interview while it is fresh: what was asked, what landed, what did not, and what to fix before the next round. Builds a pattern across a job search. Use on /interview-feedback, "debrief my interview", "how did that interview go", "what should I fix for next time".'
disable-model-invocation: false
user-invocable: true
---

# PM Job Interview Debrief

Convert a finished interview into specific improvements, and track the pattern across a whole job search rather than relearning the same lesson.

## Read first

- The prep doc for this interview, if one exists, to compare expectation against reality
- `outputs/research-synthesis/interview-prep-*.md` and prior debriefs, for the cross-interview pattern
- `context-library/personal-context-pm-background.md` for the PM's real experience

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- What was actually asked? Reconstruct the questions before evaluating the answers.
- Where did it feel like it went sideways? The PM's gut is usually right about which answer was weak.

## Process

1. Capture the questions verbatim while memory is fresh. This list is the most reusable output.
2. Rate each answer honestly: strong, adequate, weak. An all-strong debrief is not a debrief.
3. For each weak answer, write the better answer now, while the question is fresh.
4. Note which prepared stories got used and which did not land, so the story set gets pruned.
5. Compare against the prep doc: what did you prepare that never came up, and what came up that you had not prepared?
6. Look across previous debriefs for a repeating weakness. Two interviews with a weak metrics answer is a study plan, not bad luck.
7. Note interviewer signals: what they pushed on, what they seemed to like, anything about the role that changed your read.
8. Decide next actions, with a date.

## Output

Save to ``outputs/research-synthesis/interview-debrief-<company-slug>-<YYYY-MM-DD>.md``.

```markdown
# Interview debrief: <company>, <round>, <date>

**Interviewer(s):** <names, roles> | **Gut read:** <strong | mixed | weak>

## Questions asked
| # | Question | My answer, in one line | Rating |

## Weak answers, rewritten
### <Question>
**What I said:** <summary>
**Better answer:** <the answer to give next time>

## Prep vs reality
| Prepared | Came up? | Unprepared but asked |

## Pattern across interviews
<What keeps being weak. Look at prior debriefs.>

## Signals about the role
<What you learned about the job, the team, the bar.>

## Next actions
| Action | By when |
```

## Quality bar

- Questions captured verbatim, they are reusable.
- Weak answers are rewritten now, not flagged for later.
- The cross-interview pattern section reads prior debriefs, not just this one.
- Ratings are honest. Everything-went-well produces no improvement.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/interview-prep` for the next round.
