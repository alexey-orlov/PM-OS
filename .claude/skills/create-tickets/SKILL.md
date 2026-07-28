---
name: create-tickets
description: Break a PRD or a set of meeting actions into engineering tickets, written directly into Linear or Jira via MCP when connected, or as formatted text to paste. Use on /create-tickets, "turn this PRD into tickets", "create Linear issues for this", "break this down for engineering".
disable-model-invocation: false
user-invocable: true
---

# Create Tickets

Get from a spec to tickets an engineer can pick up without a follow-up conversation.

## Read first

- `context-library/prds/` and `outputs/prds/` for the spec being broken down
- `context-library/meetings/` and `outputs/meeting-notes/` for action items and the context behind them
- The ticket MCP's existing issues, to avoid creating a duplicate of something already in the backlog
- `context-library/writing-style-technical.md` for how tickets should read here

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Linear, Jira, or formatted text? And which project or team?
- What granularity? Epics with sub-tasks, or a flat list. Depends on how the team plans.

## Process

1. Check the backlog through the MCP for existing tickets on this work before creating anything. Duplicate tickets are the standard cost of skipping this step.
2. Break the work along deliverable lines, not along phases. "Build the API" and "build the UI" ship nothing on their own, a thin vertical slice does.
3. Write each ticket so an engineer who was not in the meeting can start: context, what to build, acceptance criteria, and a link to the PRD.
4. Acceptance criteria are testable statements, not restated titles.
5. Mark dependencies between tickets explicitly and flag anything blocked on a decision that is still open.
6. Include the why in one line per ticket. Engineers make better calls on the details when they know the goal.
7. Do not invent estimates. Sizing belongs to the team, leave it blank and say so.
8. Create the tickets via MCP if connected, then report back the created IDs and links. Otherwise output paste-ready text.

## Output

Save to ``outputs/analyses/<feature-slug>-tickets.md` (plus the created tickets when an MCP is connected)`.

```markdown
# Tickets: <feature>

**Source:** <PRD path> | **Target:** <Linear/Jira project, or text>
**Existing tickets found:** <n, with links, or none>

## Ticket <n>: <title>
**Why:** <one line>
**Context:** <what an engineer needs who missed the meeting>
**Build:** <what to do>
**Acceptance criteria:**
- [ ] <testable statement>
**Depends on:** <ticket or decision>
**Links:** <PRD, design, research>

## Dependency order
<Which tickets unblock which.>

## Blocked on open decisions
| Ticket | Waiting on | Owner |
```

## Quality bar

- The backlog is checked for duplicates before anything is created.
- Work is sliced vertically, into things that can ship.
- Acceptance criteria are testable.
- No invented estimates.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/prd-draft` is the usual source.
- `/meeting-cleanup` for actions across several meetings.
- `/connect-mcps` to wire up Linear or Jira.
