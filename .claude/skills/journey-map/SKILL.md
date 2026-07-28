---
name: journey-map
description: Build a user or customer journey map from real research, with stages, actions, pains, emotions and moments of truth, tied to activation and retention data. Use on /journey-map, "map the user journey", "where do users drop off", "customer journey for onboarding".
disable-model-invocation: false
user-invocable: true
---

# Journey Map

Lay out the real path a user takes, with actual quotes and actual drop-off numbers on it, so the worst step is obvious.

## Read first

- `context-library/research/` and `outputs/research-synthesis/` for the quotes that populate the map
- `context-library/metrics/` or the analytics MCP for step-level conversion, the map needs real drop-off numbers
- `outputs/analyses/` for existing activation and retention analysis
- `context-library/strategy/hook-retain-expand-model.md` for the lifecycle frame

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Which journey, and for which segment? "The user journey" for all users at once averages away the interesting parts.
- Where does it start and end? Journeys that start at signup miss the reason people signed up.

## Process

1. Define the scope: segment, start trigger, end state. Start before the product, at the moment the need appeared.
2. Lay out the stages in the user's terms, not the company's funnel names.
3. For each stage capture: what the user does, what they think, what they feel, and what it costs them in time or effort.
4. Attach real quotes per stage from research. A journey map without quotes is a diagram of assumptions.
5. Attach real numbers per stage from analytics: how many arrive, how many continue, how long it takes.
6. Mark moments of truth, the steps where the relationship is won or lost, and mark the biggest drop-off.
7. List the gaps, stages where there is no research and no data, honestly rather than filling them with plausible guesses.
8. Recommend the two or three highest-leverage fixes, ranked by drop-off size times fixability.

## Output

Save to ``outputs/journey-maps/<journey-slug>-journey-map.md``.

```markdown
# Journey map: <journey>, <segment>

**Starts:** <trigger> | **Ends:** <end state> | **Evidence:** <n interviews, analytics source>

## Stages
### <n>. <Stage in user's words>
- **Does:** ...
- **Thinks:** ...
- **Feels:** ...
- **Effort:** <time or steps>
- **Data:** <n arrive, m continue, x% drop>
> "<quote>" - <participant>

## Moments of truth
| Stage | Why it decides the relationship |

## Biggest drop-off
<Where, how big, and the leading hypothesis.>

## Evidence gaps
| Stage | What we do not know |

## Highest-leverage fixes
| Fix | Stage | Drop-off addressed | Effort |
```

## Quality bar

- Real quotes and real percentages on the map, or an explicit gap marker.
- Stages named in user language.
- The journey starts before the product does.
- Gaps are stated rather than filled with plausible fiction.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/user-research-synthesis` feeds the quotes.
- `/activation-analysis` and `/retention-analysis` feed the numbers.
