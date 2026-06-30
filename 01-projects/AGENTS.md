# 01-projects/AGENTS.md

You are inside Projects. Every direct child folder is one active project.

## Rules for this folder

- Every project folder has a `README.md` with `deadline:` in the frontmatter. No deadline means it isn't a project. Push back if asked to create one without a deadline.
- Project slugs are lowercase, hyphenated, dateless. The date lives in `deadline:`.
- Use `_templates/project.md` to scaffold a new project README.
- Use `_templates/capture.md` for in-project notes when no more specific template fits.

## When the user says "start a project"

Follow `workflows/plan-project.md`. Ask for the goal and the deadline before scaffolding. If the user can't name a deadline, suggest `02-areas/` instead.

## When the user says "this project is done"

Follow `workflows/archive.md`. Move the whole folder to `04-archive/` with the year as prefix. Update `status: done`. Don't delete.

## When working inside an existing project

- Stay in the project's folder. Cross-project moves are the user's call.
- Update `updated:` in the project README whenever you make a material change.
- Notes longer than a screen go in `notes/[slug].md`, not in the README.
