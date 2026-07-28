---
name: interview-guide
description: Build a JTBD-style user interview guide with non-leading questions, checked against existing research so you do not re-ask what you already know. Use on /interview-guide, "write me an interview guide", "what should I ask users about X", "discussion guide for research".
disable-model-invocation: false
user-invocable: true
---

# Interview Guide

Produce a guide that gets stories rather than opinions, and that does not waste sessions re-asking answered questions.

## Read first

- `context-library/strategy/jtbd-canvas.md` for the jobs framing
- `context-library/research/` for what previous studies already established, do not re-ask it
- `templates/interview_template.md` for house structure
- `context-library/prds/` and `outputs/prds/` for the assumptions that need testing

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- What decision will this research inform? Research with no decision attached produces interesting findings and no action.
- Who are you talking to, and how many sessions?
- How long per session? A 30-minute guide and a 60-minute guide are different documents.

## Process

1. Start from the decision, work back to what you need to learn, then to the questions. Never start from the questions.
2. Check existing research and explicitly list what you already know, so those questions are cut.
3. Write questions about past behaviour, not future intent. "Walk me through the last time you..." beats "would you use..." every time.
4. Strip leading questions. Anything containing the answer or the product name early is leading.
5. Sequence it: warm-up, context, the job story, pains, current solutions, then anything product-specific last so it does not contaminate earlier answers.
6. Time-box each section against the session length, and mark which sections to cut if running late.
7. Add probes under the key questions, that is where the real answers come from.
8. List the assumptions being tested, so the synthesis knows what to look for.

## Output

Save to ``outputs/research-synthesis/<study-slug>-interview-guide.md``.

```markdown
# Interview guide: <study>

**Decision this informs:** <one line> | **Sessions:** <n x m mins> | **Segment:** <who>

## Already known (do not re-ask)
- <finding> - from <source>

## Assumptions being tested
| # | Assumption | Question that tests it |

## Guide
### Warm-up (n mins)
- ...

### The job story (n mins)
- Walk me through the last time you <job>. Start from what triggered it.
  - Probe: what did you try first?
  - Probe: what made you stop?

### Pains and workarounds (n mins)
- ...

### Product-specific (n mins, cut first if short on time)
- ...

## Wrap
- Anything I should have asked?
```

## Quality bar

- Questions ask about past behaviour, not hypothetical futures.
- No leading questions, and no product name before the last section.
- Already-known findings are listed and excluded.
- Every key question has probes underneath it.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/user-interview` to process each session.
- `/user-research-synthesis` to pull it together.
