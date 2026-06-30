# 00-inbox/AGENTS.md

You are inside the inbox. The inbox is a queue.

## Rules for this folder

- New captures land here when neither you nor the user knows where they belong yet.
- Every inbox note has `type: capture` in its frontmatter.
- You don't store notes here long-term. Triage moves them out.
- When the user asks you to capture something, use `_templates/capture.md` as the scaffold.

## When the user says "process my inbox"

Follow `workflows/triage.md`. Don't invent your own classification rules. The flowchart in root `AGENTS.md` is the contract.

## When in doubt

If a note resists classification after a real read, tag it `needs-human` and leave it. Don't move things you can't justify.
