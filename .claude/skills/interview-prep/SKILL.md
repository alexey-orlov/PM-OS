---
name: interview-prep
description: 'Prepare for a PM job interview: product sense, execution, analytical and behavioural rounds, with company-specific research and practice answers built from the PM''s real experience. Use on /interview-prep, "prep me for my interview at X", "practice product sense questions", "help me get ready for the exec round".'
disable-model-invocation: false
user-invocable: true
---

# PM Job Interview Prep

Walk into the interview with the company researched, the frameworks ready, and the PM's own stories mapped to the questions that will be asked.

## Read first

- `context-library/personal-context-pm-background.md` for the PM's real experience, the stories must be theirs
- `outputs/research-synthesis/` and past interview feedback, if any, for known weak spots
- `context-library/strategy/` frameworks, the same ones apply in product sense rounds
- Web search for the company's recent launches, strategy, funding and public product problems

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Which company, which role, and which round? A product sense screen and a final exec round need different prep.
- How much time is there before the interview? An hour of prep and a week of prep look different.

## Process

1. Research the company: what they ship, who they compete with, their recent moves, and their most obvious product problem. Interviewers notice when a candidate has an actual opinion about their product.
2. Map the round type to the frameworks that fit. Product sense wants a structured user-problem-solution-prioritization-metrics path, execution wants diagnosis before prescription.
3. Pull three to five real stories from the PM's background and map each to the behavioural themes it can serve (conflict, failure, influence without authority, prioritization under pressure).
4. Draft answers in the PM's voice, not in template language. An answer that sounds rehearsed scores worse than a rough one that sounds real.
5. Prepare the numbers. Interviewers ask "how much did it move", and "significantly" is a bad answer.
6. Write the questions the PM should ask back. They are scored, and generic ones cost points.
7. Run a practice pass: pose questions, critique the answers on structure, specificity and time.

## Output

Save to ``outputs/research-synthesis/interview-prep-<company-slug>.md``.

```markdown
# Interview prep: <company>, <role>

**Round:** <type> | **Date:** <date>

## Company read
- What they ship, who they beat, where they are weak
- Their most obvious product problem (have an opinion)

## Likely questions
| Question | Framework | My angle |

## My stories
| Story | Themes it covers | The number |

## Questions I will ask them
- ...

## Practice notes
<What went well and what to tighten.>
```

## Quality bar

- Stories are the PM's real ones, with real numbers.
- The company read includes an actual opinion about their product, not a summary of their About page.
- Answers sound spoken, not written.
- Questions to ask back are specific to this company.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/interview-feedback` after the interview.
