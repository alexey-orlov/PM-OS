---
name: generate-ai-prototype
description: Write the prompt that turns a PRD or feature description into a working prototype in an AI builder (Claude Artifacts, v0, Lovable, Bolt, Replit), with the requirements, data and constraints spelled out. Use on /generate-ai-prototype, "write me a prompt for v0", "turn this PRD into a prototype prompt", "prompt to build this in Lovable".
disable-model-invocation: false
user-invocable: true
---

# Generate an AI Prototype Prompt

Produce a prompt specific enough that the builder generates the actual thing, instead of a generic dashboard with lorem ipsum.

## Read first

- `context-library/prds/` and `outputs/prds/` for the requirements to encode
- `outputs/prototypes/` for past prototype prompts and what they produced
- `context-library/research/` for real user language and real data shapes to use in the mock content
- `context-library/writing-style-customer.md`, the prototype's copy should sound like the product

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Which builder? Claude Artifacts, v0, Lovable, Bolt and Replit each want a different prompt shape.
- What is the prototype for? A user test, a stakeholder demo, or an engineering reference. That decides fidelity.

## Process

1. Establish the purpose. A prototype for user testing needs realistic data and one working path. A demo needs polish on the happy path. An engineering reference needs edge cases and states.
2. Extract the requirements from the PRD, and cut everything not needed for the purpose. The most common failure is prompting for the whole product.
3. Specify the screens or states explicitly, including empty, loading and error states if they matter for the purpose.
4. Give real content. Real product names, plausible numbers, actual user language from research. Placeholder content makes user tests useless because participants react to the placeholders.
5. State the constraints: framework, styling approach, no backend, single file, whatever the builder needs.
6. Name what is explicitly out of scope for the prototype, builders will happily invent an entire settings section.
7. Structure the prompt for the target builder: v0 and Lovable want component-level detail, Artifacts wants a clear single-file brief.
8. Add the iteration prompts likely to be needed next, so the PM is not starting from scratch on round two.

## Output

Save to ``outputs/prototypes/<feature-slug>-prompt.md``.

```markdown
# Prototype prompt: <feature>

**Builder:** <Artifacts | v0 | Lovable | Bolt | Replit> | **Purpose:** <user test | demo | eng reference>
**Fidelity needed:** <low | mid | high>

## The prompt
---
<Ready to paste. Screens, states, real content, constraints.>
---

## Out of scope for the prototype
- ...

## Likely round-two prompts
- ...

## What to watch for
<Where this builder usually goes wrong on this kind of brief.>
```

## Quality bar

- Real content, never lorem ipsum or "Product A".
- Scope is cut to the purpose, not copied wholesale from the PRD.
- Out-of-scope is stated in the prompt itself.
- The prompt is formatted for the specific builder named.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/prototype` for the broader prototyping workflow.
- `/prototype-feedback` for the review loop.
