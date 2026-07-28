---
name: connect-mcps
description: Connect Model Context Protocol servers (Amplitude, Mixpanel, Linear, Jira, Figma, Notion, Dovetail, Slack) so PM OS skills can query real product data instead of asking the PM to paste numbers. Use on /connect-mcps, "connect to amplitude", "hook up Linear", "set up my analytics MCP", or when a skill needs live metrics and none are connected.
disable-model-invocation: false
user-invocable: true
---

# Connect MCPs

Get the PM's real tools wired into this workspace, then record what got connected so every other skill knows it can query live data.

## Read first

- The current MCP list via `claude mcp list` before suggesting anything, the tool may already be connected
- The Connected MCPs table in `CLAUDE.md`, that is the registry this skill maintains
- `setup/environment-keys.md` for how this workspace handles credentials

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Which tool, and what does the PM actually want to ask it? The question determines whether a read-only connection is enough.
- Do they have admin rights in that tool? OAuth flows and API tokens often need them.

## Process

1. Check for an official **remote** MCP server first. Those need no API key, just an OAuth sign-in, and are the simplest path. Figma, Notion and Linear all publish one.
2. If a remote server exists, give the exact command: `claude mcp add --transport http <name> <url>`. Then tell the PM to run `/mcp` and authenticate.
3. If only a local server exists, give the `claude mcp add` command with the right package and flag the credential it needs.
4. Never put a live token in a file in this repo. Point at an environment variable and note it in `setup/environment-keys.md`.
5. Verify the connection by running one real query against it, for example pull a single metric or list three open issues. A connection that has never returned data is not connected.
6. Update the Connected MCPs table in `CLAUDE.md` with the MCP name, purpose, category, which skills should use it, and its key tools.
7. Tell the PM which skills just got smarter, for example activation and retention analysis now pull real cohort curves.

## Output

Save to `the Connected MCPs table in `CLAUDE.md` (edit in place, no new file)`.

```markdown
| MCP | Purpose | Category | Used In | Key Tools |
|-----|---------|----------|---------|-----------|
| Amplitude | Product analytics, funnels, cohorts | Analytics | /activation-analysis, /retention-analysis, /feature-results | query_chart, get_events |
```

## Quality bar

- Prefer remote servers over local ones, they are one sign-in instead of a token rotation problem.
- A connection is only done once a real query has returned real data.
- Never commit a token, an API key, or an authenticated webhook URL.
- If the tool has no MCP server, say so plainly and name the fallback (export a CSV into `context-library/metrics/`).
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/activation-analysis`, `/retention-analysis`, `/feature-results` are the biggest beneficiaries of an analytics MCP.
- `/create-tickets` needs a Linear or Jira MCP to write tickets directly.
