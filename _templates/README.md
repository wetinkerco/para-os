# _templates/

Markdown scaffolds for new notes. Eight templates cover the canonical note types:

- `project.md` for new project READMEs
- `area.md` for new area READMEs
- `resource.md` for new resource notes
- `capture.md` for inbox captures
- `daily.md` for daily journal entries
- `weekly-review.md` for weekly review entries
- `meeting.md` for meeting notes
- `person.md` for contact pages

## How to use

Templates use `{{double-brace}}` placeholders. No templating engine. The agent (or you) substitutes them when creating the note.

Workflows reference templates by filename: `workflows/capture.md` uses `_templates/capture.md`, `workflows/plan-project.md` uses `_templates/project.md`, etc.

## Why the underscore prefix

`_templates/` sorts to the top of the file listing alongside `_attachments/`. Both are scaffolding, not content. The underscore signals "system, not yours" without breaking anything if a user ignores the convention.

## Adding a template

If you find yourself creating a new note type repeatedly, drop a template here. Keep them short; five to fifteen lines is typical. Templates aren't documentation. They're starting points the user (or agent) immediately overwrites.
