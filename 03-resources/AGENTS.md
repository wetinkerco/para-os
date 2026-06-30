# 03-resources/AGENTS.md

You are inside Resources. Everything here is non-actionable reference material.

## Rules for this folder

- Group by topic, not by source type. `python/` is a topic; `articles/` isn't.
- Use `_templates/resource.md` to scaffold new resource notes.
- A single-note resource lives at `03-resources/[slug].md`. No folder needed.
- A multi-note topic lives at `03-resources/[topic-slug]/{README.md, notes/...}`.

## When the user says "save this article"

Find or create the right topic folder. Capture the URL in `source:`. Don't store the full article unless the user asked. Link to it, or save a short excerpt.

## When working with existing resources

- Don't reshape the topic folder structure without asking.
- When notes pile up, suggest running `workflows/distill.md` to extract key insights.
