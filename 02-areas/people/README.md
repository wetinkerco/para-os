# 02-areas/people/

Contact pages for the people you want to track deliberately. One file per person.

## File naming

`firstname-lastname.md`, lowercase, hyphenated. Example: `claire-evans.md`. If two people share a name, add a discriminator: `claire-evans-design.md`.

## Frontmatter

```yaml
---
title: "Person full name"
type: person
created: YYYY-MM-DD
updated: YYYY-MM-DD
status: active                # active | dormant
tags: [team | family | friend | client]
related: ["[[other-person]]"]
---
```

## What to capture

The minimum useful page has: how you know them, what they care about, last meaningful interaction. Past a certain point, more detail becomes a surveillance file rather than a relationship aid; trust your taste.

## Why this is in Areas, not at the root

Relationships are an ongoing area of responsibility. They don't have deadlines. Promoting `people/` to a top-level folder would compete with PARA's four buckets for no real benefit.

If you don't want to track people in markdown, delete this folder.

## Cross-linking

Reference people in meeting notes, project notes, and journal entries with `[[firstname-lastname]]`. Wikilinks make the graph traversable. Backlinks in your editor or via grep surface who's involved in what.
