# 03-resources/

Reference material you might want later. Things you're interested in, curious about, or want to refer back to. Not actionable; not under active maintenance.

## What goes here

- Articles, papers, talks worth keeping notes on.
- Recipes, code snippets, configuration patterns.
- Books and book notes.
- Topic explorations (a folder for "Rust," a folder for "epistemics," etc.).
- Slide templates, design assets you reuse.

## What does NOT go here

- Anything you're actively maintaining a standard around. That's an area.
- Anything with a deadline. That's a project.
- Personal journals. Those go in `02-areas/journal/`.
- Garbage you'll never read again. Delete it; "might be useful someday" is the most expensive thought in PARA.

## How resources are shaped

Group by topic, not by source type. A folder named `python/` holds python notes regardless of whether they came from articles, books, or working code. A folder named `articles/` is wrong; type isn't a topic.

```
03-resources/[topic-slug]/
├── README.md     # What this topic is, why you care
├── notes/        # Notes and excerpts
└── (optional subfolders)
```

A single-note resource doesn't need a folder. Drop `03-resources/[slug].md` directly.

## Frontmatter for resource notes

```yaml
---
title: "Note title"
type: resource
created: YYYY-MM-DD
updated: YYYY-MM-DD
status: active                # active | dormant
tags: [topic1, topic2]
source: "URL or citation"     # optional but encouraged
---
```

## Lifecycle

Resources don't have a clean lifecycle. They accumulate. The discipline is to distill: run `workflows/distill.md` periodically to extract key insights into shorter, denser notes, and archive the long-form originals.

`_example-topic/` shows the shape. Delete it when you fork.
