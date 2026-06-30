# 02-areas/journal/

Time-based notes. Three subfolders cover the canonical cadences:

- `daily/` for daily logs and morning pages
- `weekly/` for weekly reviews
- `meetings/` for meeting notes

Other cadences (monthly, quarterly, annual) can be added as sibling folders if you want them.

## File naming

- Daily: `YYYY-MM-DD.md`. Example: `2026-05-15.md`.
- Weekly: `YYYY-W##.md` (ISO 8601 week numbering). Example: `2026-W20.md`.
- Meetings: `YYYY-MM-DD-[slug].md`. Example: `2026-05-15-q3-planning.md`.

## Frontmatter

```yaml
---
title: "2026-05-15 daily"          # or "Week 20, 2026" / "Q3 planning meeting"
type: journal
created: YYYY-MM-DD
updated: YYYY-MM-DD
status: active                      # most journal entries stay active forever
tags: [daily | weekly | meeting]
---
```

Meeting notes additionally carry:

```yaml
attendees: ["[[person-slug]]", "[[other-slug]]"]
```

## Templates

- `_templates/daily.md`
- `_templates/weekly-review.md`
- `_templates/meeting.md`

## Why this is in Areas

Journaling is an ongoing responsibility, not a project. You don't ship the journal, you maintain it. Standard: write something every day; review weekly.

If you don't journal, delete this folder. The base template ships with it because most paraOS users will want it on day one.
