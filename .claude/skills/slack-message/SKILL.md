---
name: slack-message
description: Draft a team communication (Slack, Teams, or any short internal channel) tailored to the audience and the stakeholders reading it, with the context linked rather than pasted. Use on /slack-message, "draft a Slack post about X", "announce this to the team", "how do I phrase this to engineering".
disable-model-invocation: false
user-invocable: true
---

# Slack Message

Write the short internal message that lands: the point up front, the context linked, the ask explicit.

## Read first

- `context-library/stakeholder-template.md` plus any stakeholder profiles alongside it for the people in the channel and their known positions
- `context-library/writing-style-internal.md`, or the technical style if writing to engineering
- `context-library/prds/` and `outputs/prds/` and `context-library/decisions/` for what to link to
- `context-library/meetings/` and `outputs/meeting-notes/` if the message follows a meeting

Skip silently anything that does not exist yet. A missing file is never a reason to stop, note the gap in the output and carry on.

## Ask before drafting

- Which channel and who reads it? A message to #engineering and a message to #general are different drafts.
- Is this inform, ask, or escalate? Each has a different shape.

## Process

1. Put the point in the first line. Slack readers see one line in the sidebar preview, make it carry the message.
2. Link context rather than pasting it. A four-paragraph Slack post should have been a doc with a two-line post pointing at it.
3. Make the ask explicit and name people directly if you need something from them. "Thoughts?" gets nothing.
4. Match the channel's register. Engineering channels tolerate less framing and want the technical detail sooner.
5. For bad news, say it in the first line. Slack is not the place for a slow reveal.
6. Offer a thread structure when the message will generate discussion: short post, detail in thread.
7. Keep it to a screen. If it does not fit, it is a doc.

## Output

Save to ``outputs/slack-messages/<YYYY-MM-DD>-<topic-slug>.md``.

```markdown
# Slack draft: <topic>

**Channel:** #<channel> | **Type:** inform | ask | escalate

---
<The message, ready to paste. First line carries the point.>
---

## Thread follow-up (optional)
<Detail that belongs in the thread, not the post.>

## Notes
<Who to @ mention and why, timing considerations.>
```

## Quality bar

- First line carries the message on its own.
- Fits on one screen. Longer means it should be a doc with a link.
- The ask names people, or there is no ask.
- No corporate throat-clearing. Start at the point.
- Follow the voice rules in `CLAUDE.md`: no em dashes, no "leverage", "utilize", "delve", "robust", "streamline". Vary sentence length, use contractions, prefer real names and real numbers over generic phrasing. Shorter is better.

## Related skills

- `/status-update` for the long-form version.
- `/decision-doc` for the doc to link to.
