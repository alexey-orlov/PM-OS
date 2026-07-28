---
name: prd-review-panel
description: Run a PRD or any product document past seven specialist reviewers (engineer, designer, executive, legal, UX researcher, skeptic, customer voice) and synthesize their feedback into a prioritized fix list. Use on /prd-review-panel, "review this PRD from all angles", "what would engineering say about this", "pressure-test this doc".
disable-model-invocation: false
user-invocable: true
---

# PRD Review Panel

Catch the objection in the doc review instead of in the launch meeting. Seven perspectives, one prioritized list of what to fix.

## Read first

- The document under review, in full, before spawning anything
- The seven reviewer briefs in `sub-agents/`: `engineer-reviewer.md`, `designer-reviewer.md`, `executive-reviewer.md`, `legal-advisor.md`, `uxr-analyst.md`, `skeptic.md`, `customer-voice.md`
- `context-library/strategy/` so the executive reviewer can judge strategic fit for real
- `context-library/research/` so the UXR reviewer can check claims against actual research

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Which perspectives matter for this doc? A pricing change needs legal, an internal tooling spec probably does not. Default to all seven if the PM does not say.
- Is this pre-decision (looking for holes) or pre-launch (looking for gaps)? It changes what the panel weights.

## Process

1. Read the document fully yourself first. A panel run on a doc you have not read produces seven summaries, not seven critiques.
2. Spawn the reviewers in parallel, one sub-agent per perspective, each given the full document plus its brief from `sub-agents/`.
3. State which reviewers you are invoking before you start, so the PM knows what is coming.
4. Collect the feedback and deduplicate. If four reviewers flag the same missing metric, that is one finding with four votes, not four findings.
5. Flag conflicts explicitly. When the engineer says "too big for one quarter" and the executive says "too small to matter", that tension is the most useful output of the whole panel. Do not average it away.
6. Rank findings by whether they block the decision, block the build, or are polish.
7. Offer to apply the blocking fixes directly to the PRD.

## Output

Save to ``outputs/prds/<feature-slug>-review-panel.md` (and offer to edit the PRD in place)`.

```markdown
# Review panel: <doc name>

**Reviewed:** <date> | **Panel:** <which perspectives ran>

## Verdict
<Two sentences. Ship, fix first, or rethink.>

## Blocking (fix before this moves)
| # | Finding | Raised by | Suggested fix |

## Should fix
| # | Finding | Raised by | Suggested fix |

## Conflicts between reviewers
<Where perspectives genuinely disagree, and what the PM has to decide.>

## Polish
<Nice to have. Keep short.>
```

## Quality bar

- Deduplicate across reviewers, then note how many raised each point. Repetition is signal, not volume.
- Never smooth over a genuine conflict between two reviewers, surface it as a decision the PM owns.
- Every finding names a specific section or line, not "the doc is vague".
- Blocking means blocking. If everything is blocking, nothing is.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/ralph-wiggum` for a single sharper, funnier devil's advocate pass.
- `/prd-draft` to apply the fixes.
