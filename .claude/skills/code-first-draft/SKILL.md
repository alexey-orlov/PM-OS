---
name: code-first-draft
description: 'Write an initial implementation of a feature from its PRD: explore the codebase, propose a plan, then write the code with tests. For PMs who ship code or want a concrete starting point for engineering. Use on /code-first-draft, "implement this PRD", "write a first pass at this feature", "can you code this up".'
disable-model-invocation: false
user-invocable: true
---

# Code First Draft

Produce a working first draft that follows the existing codebase, so the discussion is about a real diff rather than a spec.

## Read first

- `context-library/prds/` and `outputs/prds/` for the requirements
- The codebase itself: existing patterns, tests, conventions and the modules this touches
- Any `CONTRIBUTING.md`, linter and test configuration in the target repo
- `context-library/writing-style-technical.md` for how technical writing reads here

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Which repo and which area? Point at the code, not just the feature.
- Is this a draft for engineering to take over, or intended to merge? It changes how much polish is warranted.

## Process

1. Explore before writing. Find how similar features are already built in this codebase and follow that pattern. Code that ignores local convention gets rewritten regardless of whether it works.
2. Propose a plan first: files to touch, the approach, and the trade-offs. Get agreement before writing a large diff.
3. Write the smallest working version. A vertical slice that runs beats a broad scaffold that does not.
4. Write tests alongside, matching the repo's existing test style and framework.
5. Run the tests and the linter. Report the actual output, including failures. A first draft with failing tests is fine, a first draft that claims passing tests without running them is not.
6. Flag every place a product decision was needed and one was assumed. These are the questions for the PM, and they are the most valuable output.
7. Note what is deliberately unimplemented: error handling, edge cases, performance.
8. Never touch auth, payments or data-handling code as a first draft without saying so explicitly and recommending an engineer own it.

## Output

Save to `code in the target repo, plus `outputs/analyses/<feature-slug>-implementation-notes.md``.

```markdown
# Implementation notes: <feature>

**Repo:** <path> | **Status:** <draft for handoff | ready for review>

## Approach
<How it was built, and why this pattern.>

## Files changed
| File | What changed |

## Tests
<What was written, and the actual run output.>

## Product decisions I assumed
| Decision | What I assumed | Needs confirming by |

## Deliberately not implemented
- ...

## Handoff notes for engineering
- ...
```

## Quality bar

- Follows the existing codebase's patterns, not generic best practice.
- Test output is reported honestly, failures included.
- Assumed product decisions are listed, they are the point of the exercise.
- Security-sensitive areas are flagged for an engineer rather than drafted.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/prd-draft` for the spec.
- `/create-tickets` if the work should be handed over instead.
