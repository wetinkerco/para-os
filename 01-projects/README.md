# 01-projects/

Active work with a **goal** and a **deadline**. The two together are what make something a project. If either is missing, it belongs somewhere else.

## What goes here

- Shipping a feature by end of quarter.
- Planning a trip with specific dates.
- Writing a talk for a named conference.
- Renovating a room before guests arrive.

## What does NOT go here

- "Get healthier": that's an area (`02-areas/health/`).
- "Learn Rust" with no deadline: that's an area, or a resource if you're just collecting links.
- "Marathon training": area until you sign up for a specific race; project once you have the date.

A project without a goal is a hobby. A goal without a project is a dream. paraOS holds projects only.

## How projects are shaped

Each project is its own folder under `01-projects/`. Minimum contents:

```
01-projects/[slug]/
├── README.md          # Goal, deadline, status, owner, why now
├── notes/             # Working notes, meetings, decisions, drafts
└── tasks.md           # What's left to do
```

Optional but encouraged:

- `spec.md` for projects that warrant SDD rigor (specs, plans, and tasks at the project level)
- subfolders inside `notes/` for long projects

Slug naming: lowercase, hyphens, no dates. `q3-product-launch`, not `2026-q3-product-launch`. Dates live in frontmatter.

## Frontmatter for project README.md

```yaml
---
title: "Project name in human form"
type: project
created: YYYY-MM-DD
updated: YYYY-MM-DD
status: active        # active | dormant | done
tags: [team, scope]
deadline: YYYY-MM-DD
owner: name
---
```

`deadline:` is required. If you can't pin one, this isn't a project.

## Lifecycle

1. Created via `workflows/plan-project.md` or directly from a triaged inbox note.
2. Active. Accumulating notes, ticking off tasks.
3. Reviewed weekly via `workflows/weekly-review.md`.
4. Archived via `workflows/archive.md` when the goal is met or abandoned.

`_example-project/` shows the shape. Delete it when you fork.
