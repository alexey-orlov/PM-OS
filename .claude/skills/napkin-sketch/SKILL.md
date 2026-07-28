---
name: napkin-sketch
description: Produce quick ASCII or plain-text wireframes for a screen or flow, matching the solution design in the PRD, for thinking and aligning before anyone opens a design tool. Use on /napkin-sketch, "sketch this screen", "wireframe this flow", "draw me a rough layout".
disable-model-invocation: false
user-invocable: true
---

# Napkin Sketch

Think through a layout in thirty seconds, in a form that pastes into a PRD or a Slack thread and survives being wrong.

## Read first

- `context-library/prds/` and `outputs/prds/` for the solution design being sketched
- `outputs/journey-maps/` for the flow context
- `outputs/prototypes/` for existing patterns in the product

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Which screen or flow, and what is the key interaction? Sketching everything produces nothing useful.

## Process

1. Sketch the primary screen first, with the main action clearly dominant. If the primary action is not obvious in a text sketch, it will not be obvious in the product.
2. Use plain box-drawing characters, keep it under about 60 characters wide so it survives being pasted anywhere.
3. Label regions rather than drawing pixel detail. The point is hierarchy and flow, not visual design.
4. Sketch the states that carry risk: empty, loading, error, and the first-time view. First-time and empty states are where most designs quietly fail.
5. For a flow, put the screens side by side with arrows and the trigger labelled on each arrow.
6. Annotate the two or three open design questions directly under the sketch.
7. Say what you deliberately left out.

## Output

Save to ``outputs/prototypes/<feature-slug>-napkin.md``.

```markdown
# Napkin sketch: <screen or flow>

## Primary screen
```
+--------------------------------------------+
| <header>                          [ user ] |
+--------------------------------------------+
|  <primary action, visually dominant>       |
|                                            |
|  +--------------+  +--------------+        |
|  | <card>       |  | <card>       |        |
|  +--------------+  +--------------+        |
+--------------------------------------------+
```

## Empty state
```
<sketch>
```

## Flow
```
[ screen A ] --(trigger)--> [ screen B ] --(trigger)--> [ done ]
```

## Open questions
1. ...

## Left out on purpose
- ...
```

## Quality bar

- Under 60 characters wide so it pastes anywhere.
- The primary action is visually dominant in the sketch.
- Empty and first-time states are sketched, not just the full state.
- Open questions are annotated under the sketch.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/prototype` when the sketch needs to become clickable.
- `/prd-draft` to paste the sketch into.
