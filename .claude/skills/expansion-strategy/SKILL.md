---
name: expansion-strategy
description: 'Diagnose and improve revenue expansion: net revenue retention, upsell and cross-sell paths, and the account behaviours that predict growth. Use on /expansion-strategy, "how do we grow existing accounts", "improve NRR", "upsell strategy", "why isn''t expansion working".'
disable-model-invocation: false
user-invocable: true
---

# Expansion Strategy

Find where existing-account revenue actually comes from, and fix the specific blocker rather than adding another upsell prompt.

## Read first

- `context-library/metrics/` or the analytics MCP for NRR, gross retention, expansion by cohort and by segment
- `context-library/business-info-template.md` for pricing, packaging and plan structure
- `context-library/research/` for what customers say about upgrading
- `context-library/strategy/hook-retain-expand-model.md` and `plg-iceberg-framework.md`
- `outputs/analyses/retention-analysis-*.md`, expansion on a leaky base is wasted effort

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- What is the current NRR, and is it split into expansion, contraction and churn? A single NRR number hides which of the three is the problem.
- Is expansion self-serve, sales-led, or both?

## Process

1. Diagnose first. Decompose NRR into expansion, contraction and churn. Low NRR from churn is a retention problem wearing an expansion costume, and no upsell work will fix it.
2. Check the base. If gross retention is weak, say plainly that expansion work is premature.
3. Find the expansion cohorts: which accounts actually expanded, at what point in their lifecycle, and what triggered it.
4. Look for the natural expansion trigger, the moment a customer's usage genuinely outgrows their plan. The best expansion is a limit they hit, not a campaign they receive.
5. Check whether pricing and packaging allow expansion at all. A flat plan with no upgrade path is a packaging problem, not a sales problem.
6. Identify blocked expansion: accounts showing the growth signals but not converting, and what stops them.
7. Segment. Expansion in one segment and contraction in another is a common pattern that averages away.
8. Recommend two or three moves, split into packaging changes, product changes and motion changes.

## Output

Save to ``outputs/analyses/expansion-strategy-<YYYY-MM-DD>.md``.

```markdown
# Expansion strategy, <date>

**NRR:** <n%> = expansion <n%> - contraction <n%> - churn <n%>
**Gross retention:** <n%> | **Motion:** <self-serve | sales-led | both>

## Answer first
<Which of the three components is the real problem, and what fixes it.>

## Is the base sound?
<If gross retention is weak, say expansion work is premature.>

## Who expands
| Segment | Expansion rate | Trigger | Time to expand |

## Natural expansion triggers
| Usage signal | Plan limit hit | Converts at |

## Blocked expansion
| Signal shown | Accounts | What stops them |

## Moves
| Move | Type (packaging / product / motion) | Expected NRR impact |
```

## Quality bar

- NRR is decomposed, never reported as one number.
- Says plainly when retention has to be fixed before expansion is worth working on.
- Expansion triggers are usage-based, not campaign-based.
- Segmented.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/retention-analysis` for the base.
- `/impact-sizing` for the value of each move.
