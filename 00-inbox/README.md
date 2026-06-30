# 00-inbox/

Unsorted captures land here. The inbox is a queue, not a bucket. Content moves out; it doesn't accumulate.

## When to drop something here

- You're in the middle of something and an unrelated thought hits.
- You don't yet know whether the note is a project, an area, a resource, or trash.
- You captured something from your phone and haven't classified it yet.

If you already know where the note belongs, skip the inbox and create it in the destination folder.

## How to drain it

Run `workflows/triage.md`. The agent reads each inbox note, applies the where-does-it-go flowchart from root `AGENTS.md`, updates the frontmatter, and moves the file.

Empty the inbox at least weekly. If it grows past twenty notes you're using it as a graveyard, not a queue.

## Frontmatter for inbox notes

```yaml
---
title: "Short label for the thought"
type: capture
created: YYYY-MM-DD
updated: YYYY-MM-DD
status: active
tags: []
---
```

`type: capture` is a transient state. Triage rewrites it to `project`, `area`, `resource`, or `archive` on the way out.
