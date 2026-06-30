# 04-archive/

Completed projects and dormant areas. The graveyard, but a respectful one. Never delete.

## What goes here

- Projects whose deadline has passed and whose goal was met (or formally abandoned).
- Areas you've stopped maintaining and don't expect to resume.
- Old resources you no longer reference but might want for historical reasons.

## How to structure it

Group by year:

```
04-archive/
├── 2024/
│   └── [project-slug]/
├── 2025/
│   └── [project-slug]/
└── 2026/
    └── [project-slug]/
```

The year is when the item was archived, not when it was created. This makes annual reviews easy: `04-archive/2026/` shows everything you wrapped up this year.

## Frontmatter on archived items

When moving a project to archive, update its frontmatter:

```yaml
type: archive
status: done                    # or "abandoned"
updated: YYYY-MM-DD             # the date of archiving
```

Don't strip the original frontmatter keys (`deadline`, `owner`, `created`). They're history.

## Lifecycle

Archive is one-way. Items move in via `workflows/archive.md`. They don't move out. If you find yourself wanting to resurrect an archived project, create a new project under `01-projects/` that references the archived one. Don't rehydrate the dead folder.

## Why "never delete"

PARA's own rule: archive everything that's run its course, in case future-you finds it useful. Disk space is cheap; lost context is expensive.

The only exception is genuinely sensitive content (passwords, credentials, personal data on others). Delete those; don't archive them.
