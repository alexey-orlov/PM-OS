---
name: user-research-synthesis
description: Turn a set of interviews or research sessions into ranked themes with evidence strength, showing what recurs, what contradicts, and what it means for PRDs and decisions. Use on /user-research-synthesis, "synthesize this research", "what are the themes across these interviews", "pull my user research together".
disable-model-invocation: false
user-invocable: true
---

# User Research Synthesis

Get from a pile of interviews to a small number of themes strong enough to build on, with the evidence attached.

## Read first

- `context-library/research/` and `outputs/research-synthesis/` for every session in the study
- The original interview guide, to check which assumptions were actually tested
- `context-library/prds/` and `outputs/prds/` and `context-library/decisions/` that this research should inform
- `context-library/metrics/` to check whether behavioural data agrees with what people said

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Which sessions are in scope? A study, a date range, or a folder.
- What decision is waiting on this?

## Process

1. Read every session before theming. Themes derived from the first three interviews and confirmed against the rest is a known way to find what you expected.
2. Cluster findings into themes, and name each theme in the participants' language.
3. Rate evidence strength per theme: how many participants, how consistent, how strong the signal (a stated preference is weak, an elaborate workaround is strong).
4. Explicitly surface contradictions, both between participants and between what people said and what the metrics show.
5. Separate what was validated, what was invalidated, and what is still open, against the original assumptions.
6. Say what each theme means for the product, and which PRD or decision it should change.
7. Note who was not in the sample. A synthesis that does not state its sampling gap overclaims.
8. Keep the top themes to five or fewer. A synthesis with twelve equal themes has not synthesized.

## Output

Save to ``outputs/research-synthesis/<study-slug>-synthesis.md``.

```markdown
# Research synthesis: <study>

**Sessions:** <n> | **Segments:** <who> | **Dates:** <range>
**Decision this informs:** <one line>

## Answer first
<What the research says, in three sentences.>

## Themes
### 1. <Theme in participants' language>
**Evidence:** <n of m participants> | **Strength:** strong | moderate | weak
> "<quote>" - <participant>

**So what:** <what this changes>

## Assumptions tested
| Assumption | Validated / Invalidated / Open | Evidence |

## Contradictions
<Between participants, and between stated and observed behaviour.>

## Who we did not talk to
<Sampling gaps, and what that means for confidence.>

## Recommended changes
| Doc | Change |
```

## Quality bar

- Five themes maximum.
- Every theme carries a participant count and a strength rating.
- Sampling gaps are stated, always.
- Contradictions between what people say and what they do are surfaced, not smoothed.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/user-interview` per session.
- `/prd-draft` and `/journey-map` consume this.
