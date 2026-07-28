---
name: prototype
description: 'Run the full prototyping workflow: pick the right tool (Claude Artifacts, Figma, Lovable, v0, Bolt) for the fidelity needed, turn a PRD or feature description into a working prototype, and iterate on it. Use on /prototype, "prototype this", "build me a working version of this", "let''s mock this up".'
disable-model-invocation: false
user-invocable: true
---

# Prototype

Get from a written idea to something clickable fast, with the tool chosen for the job rather than out of habit.

## Read first

- `context-library/prds/` and `outputs/prds/` for what is being prototyped
- `outputs/prototypes/` for past prototypes and what worked
- `context-library/research/` for real user data to populate it
- `outputs/journey-maps/` if the prototype covers a flow

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- What question should the prototype answer? "Does this flow make sense" and "does this look right" need very different artifacts.
- Who sees it, and when?

## Process

1. Pick the tool for the question. Claude Artifacts for a fast interactive single-screen concept, v0 or Lovable for a multi-screen React app, Figma for visual fidelity without behaviour, Bolt or Replit when it needs a backend.
2. Say why you picked it in one line, and note the cheaper alternative if there is one. Sometimes the answer is a napkin sketch, not a React app.
3. Scope to the single flow that answers the question. Prototypes that try to cover the product never get finished.
4. Build it, or generate the prompt via `/generate-ai-prototype` if the PM is driving the builder themselves.
5. Populate with realistic data drawn from research, not placeholders.
6. Build the happy path first and make it complete before adding any edge case.
7. Note explicitly what the prototype fakes, so nobody demos a hardcoded number as a real one.
8. Set up the next iteration: what feedback to collect and from whom.

## Output

Save to ``outputs/prototypes/<feature-slug>/` (prototype files plus a `README.md` describing it)`.

```markdown
# Prototype: <feature>

**Tool:** <choice> | **Why:** <one line> | **Question it answers:** <one line>

## Scope
**In:** <the one flow> | **Out:** <everything else>

## What is faked
| Element | Faked how | Do not demo as real |

## How to run it
<Commands or link.>

## Feedback to collect
| Question | From whom |

## Next iteration
- ...
```

## Quality bar

- Tool choice is justified in one line, and a cheaper option is named where one exists.
- One flow, complete, beats five flows half-built.
- Faked elements are listed so nobody presents a hardcoded number as data.
- Real content throughout.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/napkin-sketch` when a wireframe answers the question.
- `/generate-ai-prototype` for the builder prompt.
- `/prototype-feedback` for the review loop.
