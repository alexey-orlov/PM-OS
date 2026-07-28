---
name: competitor-analysis
description: 'Research a competitor or the competitive set, in two modes: a deep comprehensive analysis, or a lightweight recurring tracking pass on what changed. Checks user research and sales feedback for competitor mentions, not just their website. Use on /competitor-analysis, "analyze competitor X", "what''s the competition doing", "monthly competitive tracking".'
disable-model-invocation: false
user-invocable: true
---

# Competitor Analysis

Build a view of the competition from what customers and sales actually say, plus what competitors actually shipped, rather than from their marketing site.

## Read first

- `context-library/research/` for prior competitive analysis and, importantly, competitor mentions inside user interviews
- Sales and support notes in `context-library/meetings/` for win-loss language, this is the most underused source available
- `context-library/strategy/` and `context-library/strategy/counter-positioning.md` and `7-powers-framework.md`
- `context-library/business-info-template.md` for the positioning being defended
- Web search for the competitor's changelog, pricing page, job postings and recent launches

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Deep analysis or tracking pass? Deep is a one-off study, tracking is the monthly what-changed.
- Which competitors? If unspecified, propose a set from research mentions and win-loss data rather than the ones marketing lists.

## Process

1. Start inside the workspace, not on the web. Search research and meeting notes for competitor mentions. What customers say about a competitor beats what the competitor says about themselves.
2. Pull win-loss reasons if there are any sales notes. Losses name the real competitive gap.
3. For the deep mode: cover positioning, target segment, pricing and packaging, core product strengths and gaps, and go-to-market motion.
4. Read their job postings. Hiring tells you what they are building six months before they ship it, and it is public.
5. Read their changelog and release notes for what actually shipped, not what was announced.
6. Assess durability with 7 Powers: is their advantage structural or a temporary feature lead? Feature leads close, structural advantages do not.
7. Look for counter-positioning opportunities: what could this product do that they cannot copy without damaging their existing business?
8. For the tracking mode: only what changed since the last analysis, with a short so-what per item. Keep it to a page.
9. End with implications: what this changes for strategy, roadmap or positioning. An analysis with no implications is a briefing.

## Output

Save to ``outputs/research-synthesis/competitor-<name>-<YYYY-MM-DD>.md` (deep) or `outputs/research-synthesis/competitive-tracking-<YYYY-MM>.md` (tracking)`.

```markdown
# Competitor analysis: <name>, <date>

**Mode:** deep | tracking | **Sources:** <workspace research, win-loss, web>

## Answer first
<What matters about them, in three sentences.>

## What customers say about them
> "<quote from research or sales notes>" - <source>

## Win-loss
| We lose to them when | We beat them when |

## Positioning and segment
<Who they target and how they frame it.>

## Pricing and packaging
| Tier | Price | What it unlocks |

## What they shipped recently
| Date | Change | So what |

## What they are hiring for
<Roles and locations, and what it implies they are building.>

## Durability of their advantage
<7 Powers read. Structural, or a feature lead that will close?>

## Counter-positioning opportunity
<What we can do that they cannot copy without hurting themselves. Or "none", honestly.>

## Implications for us
| Implication | Affects | Recommended action |
```

## Quality bar

- Workspace sources (research, win-loss) are checked before web sources.
- Claims are sourced and dated. Competitive intelligence goes stale fast.
- Advantage durability is assessed, not just feature parity listed.
- Ends with implications and actions, never a feature comparison table alone.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/write-prod-strategy` consumes this.
- `/user-research-synthesis` for the customer-side evidence.
