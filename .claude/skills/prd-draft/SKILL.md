---
name: prd-draft
description: Create a modern, short, AI-era PRD from an idea, a research synthesis, or a rough feature description. Auto-references strategy, research and metrics so the spec is strategically aligned rather than free-floating. Use on /prd-draft, "write a PRD for X", "spec this feature", "turn this into a one-pager".
disable-model-invocation: false
user-invocable: true
---

# Draft a PRD

Turn a feature idea into the minimum viable document that gets a team aligned and building. Not a 10-page spec nobody reads.

## Read first

- `templates/prd-template.md`, that is the structure to fill
- `context-library/example-prds/` for the altitude and length that works here, `blinkit-group-order-prd.md` is the best reference
- `context-library/strategy/`, the PRD must ladder to a strategy pillar
- `context-library/research/`, pull real quotes rather than assertions about users
- `context-library/metrics/` for the baseline the feature is trying to move
- `context-library/prds/` and `outputs/prds/`, if a related PRD exists this may be an edit rather than a new doc
- `context-library/business-info-template.md` for company and product context

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- What stage is this? A one-pager to test appetite, or a build-ready spec? Draft to the stage, do not over-spec an idea that may get killed.
- What problem, for whom, and what is the evidence? If there is no evidence, say so in the PRD rather than inventing it.
- What is explicitly out of scope? This section prevents more rework than any other.

## Process

1. Check `context-library/prds/` and `outputs/prds/` for an existing PRD on this feature. If one exists, extend it instead of starting a second source of truth.
2. Find the strategy pillar or OKR this supports. If nothing fits, flag it: a feature with no strategic home is a red flag worth raising before writing 3 pages.
3. Pull the evidence. Real quotes from `context-library/research/`, real numbers from `context-library/metrics/` or the analytics MCP. Label anything you inferred as "(inferred)".
4. Write the problem statement before the solution. If the problem takes more than four sentences it is probably two problems.
5. Fill `templates/prd-template.md`. Keep the body under two pages, push detail into appendices.
6. Define success metrics that ladder to the North Star. Vague metrics like "increase engagement" get sent back, be specific about the metric, the baseline and the target.
7. List open questions with an owner and a date. Unowned open questions never close.
8. Offer `/prd-review-panel` as the next step.

## Output

Save to ``outputs/prds/<feature-slug>-prd.md``.

```markdown
# <Feature name> PRD

**Status:** Draft | **Owner:** <PM> | **Last updated:** <date>
**Strategy pillar:** <which pillar or OKR this serves>

## Problem
<Who hurts, how badly, and how we know. Real quotes and numbers.>

## Why now
<What changed. Skip if nothing did, that is itself a signal.>

## Proposed solution
<What we are building, at the altitude an engineer can push back on.>

## Out of scope
<Explicit. This is the highest-leverage section in the doc.>

## Success metrics
| Metric | Baseline | Target | How measured |

## Risks and open questions
| Question | Owner | Needed by |

## Appendix
<Detail, alternatives considered, research links.>
```

## Quality bar

- Two pages beats ten. Move supporting detail to the appendix.
- Every claim about users traces to a quote, a ticket, or a number. No "users want" without a source.
- Out of scope is filled in, not left blank.
- Success metrics have a baseline. A target with no baseline cannot be evaluated later.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/user-research-synthesis` first if the evidence base is raw interviews.
- `/impact-sizing` before committing, to check the opportunity is worth the build.
- `/prd-review-panel` after drafting, `/create-tickets` once approved.
