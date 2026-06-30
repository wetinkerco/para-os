# 02-areas/

Ongoing responsibilities. Standards to maintain. No end date.

## What goes here

- Health, fitness, sleep.
- Finances: budget tracking, investments, taxes.
- Career and work-as-an-area (distinct from any specific project).
- Relationships. `people/` lives here.
- Daily and weekly journaling. `journal/` lives here.
- Home, vehicles, gear maintenance.

If you'd be embarrassed to ignore it for six months, it's probably an area.

## What does NOT go here

- Anything with a deadline. That's a project (`01-projects/`).
- Pure reference material you don't actively maintain. That's a resource (`03-resources/`).
- Interests you're curious about but don't have obligations around. Also resources.

The discriminator is **standard**. An area has a standard you uphold. A resource has information you might want later. A project has a goal you ship.

## How areas are shaped

Each area is a folder under `02-areas/`. Two ship with the base template as first-class citizens:

- `journal/` for time-based notes (`daily/`, `weekly/`, `meetings/`). Promoted because journaling has its own cadence and most people want it on day one.
- `people/` for contact pages. Promoted because relationships are an area everyone has, whether they track them deliberately or not.

Everything else you create under `02-areas/` follows the same shape:

```
02-areas/[area-slug]/
├── README.md     # The standard you maintain
├── notes/        # Working notes
└── (optional subfolders)
```

## Frontmatter for area README.md

```yaml
---
title: "Area name"
type: area
created: YYYY-MM-DD
updated: YYYY-MM-DD
status: active
tags: [...]
---
```

No `deadline:` key. If you find yourself wanting one, the thing under your fingers is a project, not an area.

## Lifecycle

Areas don't end. They go dormant when you stop actively maintaining them. At that point either reactivate them or archive the folder.

`_example-area/` shows the shape. Delete it when you fork.
