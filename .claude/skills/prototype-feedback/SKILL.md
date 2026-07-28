---
name: prototype-feedback
description: 'Run the build, review, iterate loop on a prototype: collect structured feedback, validate it against PRD requirements and research, and decide what changes before the next round. Use on /prototype-feedback, "got feedback on the prototype", "iterate on this mockup", "what should change in v2".'
disable-model-invocation: false
user-invocable: true
---

# Prototype Feedback Loop

Turn a pile of prototype reactions into a short ranked change list, filtered against what the prototype was actually meant to test.

## Read first

- The prototype and its README in `outputs/prototypes/`
- `context-library/prds/` and `outputs/prds/` for the requirements the prototype is meant to satisfy
- `context-library/research/` for whether the feedback matches known user behaviour
- `outputs/prototypes/` for previous rounds, so the same change is not relitigated

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Who gave the feedback? Feedback from a target user and from an internal stakeholder carry very different weight.
- What question was the prototype testing? Feedback outside that question gets parked, not actioned.

## Process

1. Restate the question the prototype was built to answer. Feedback that does not bear on it goes in a parking lot.
2. Separate the feedback by source: target users, internal stakeholders, and the PM's own reactions. Label every item.
3. Separate what people did from what people said. In a usability session the behaviour is the finding, the commentary is a hypothesis.
4. Check each item against the PRD. Feedback contradicting a deliberate requirement is a decision to revisit, not a bug to fix.
5. Check each item against existing research. Feedback contradicting known behaviour from a sample of two needs more evidence before it drives a change.
6. Rank changes by whether they block the question being answered, then by effort.
7. Note what was validated. Rounds where something worked are worth recording, otherwise every round reads as failure.
8. Define what round two is testing. Iterating without a new question is decoration.

## Output

Save to ``outputs/prototypes/<feature-slug>-feedback-r<n>.md``.

```markdown
# Prototype feedback, round <n>: <feature>

**Question tested:** <one line> | **Participants:** <who, how many>

## Answered?
<Did the round answer its question. Yes, no, or partly.>

## What people did
| Observation | Participants | Blocks the question? |

## What people said
| Comment | Source (user / stakeholder / PM) | Weight |

## Validated
- ...

## Conflicts with PRD or research
| Feedback | Conflicts with | Decision needed |

## Changes for round <n+1>
| # | Change | Why | Effort |

## Round <n+1> question
<The new thing being tested.>

## Parked
- ...
```

## Quality bar

- Behaviour and commentary are separated.
- Every feedback item is labelled with its source and weighted accordingly.
- Feedback conflicting with a deliberate PRD requirement is escalated as a decision, not silently applied.
- The next round has its own question.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/prototype` and `/generate-ai-prototype` to build the next round.
- `/user-interview` if the feedback came from moderated sessions.
