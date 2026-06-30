# 02-areas/AGENTS.md

You are inside Areas. Every direct child folder is an ongoing responsibility.

## Rules for this folder

- No frontmatter `deadline:` on area README files. If something here grows a deadline, it's a project. Move it to `01-projects/`.
- Use `_templates/area.md` to scaffold a new area.
- `journal/` and `people/` are first-class subfolders. They have their own conventions; read their READMEs before working inside them.

## When the user says "track me on [topic]"

If the topic has a deadline, suggest making it a project instead. Otherwise scaffold `02-areas/[slug]/` from the template.

## When working inside an existing area

- Notes go in `notes/[slug].md`. Don't dump everything into the README.
- Update `updated:` on the README when you make a material change to the area's scope or standard.
