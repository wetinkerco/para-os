# _attachments/

Binary files referenced by notes: images, PDFs, audio recordings, anything that isn't markdown.

## What goes here

- Screenshots embedded in notes (`![](_attachments/2026-05-15-diagram.png)`).
- PDFs referenced from resources. `docs/PARA Cheat Sheet.pdf` is the one exception; it lives in `docs/` because it ships with the base template.
- Audio recordings of meetings.
- Anything else that isn't text.

## What does NOT go here

- Markdown files. Those go in their PARA folder.
- Massive datasets. Use external storage and link to it.
- Anything you wouldn't want under version control. If your vault is in git, large binaries bloat the history.

## File naming

`YYYY-MM-DD-[slug].[ext]`. Example: `2026-05-15-paraos-architecture.png`. The date makes binaries scannable in chronological order.

For files referenced from a specific note, you can also use a folder per note:

```
_attachments/
├── 2026-05-15-architecture.png
└── kickoff-screenshots/
    ├── 01.png
    └── 02.png
```

## Linking from notes

Use relative paths from the note's location:

```markdown
![Architecture diagram](../_attachments/2026-05-15-architecture.png)
```

Most editors render these. Obsidian uses its own attachment-path config; paraOS doesn't enforce one.

## Why the underscore prefix

`_attachments/` sorts to the top of the file listing alongside `_templates/`. Both are scaffolding, not content. The underscore signals "this is system, not yours" without breaking anything if you ignore the convention.
