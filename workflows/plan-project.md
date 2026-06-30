# Workflow: Plan a project

Turn an idea (or a triaged inbox note) into a structured project folder.

## When to run

- The user says "start a project," "plan a project," "let's build [thing]."
- Triage identifies an inbox note as project-bound and the destination project doesn't exist yet.
- The user mentions a deadline-bound goal in conversation without naming it as a project.

## Inputs

- The user's project intent (goal, optionally a deadline).
- Optionally, a source inbox note or notes that triggered the project.

## Steps

1. **Confirm it's a project.** Two questions:
   - "What's the goal? How do you know when this is done?"
   - "What's the deadline?"

   If the user can't answer the deadline question, push back: "Without a deadline this is an area, not a project. Want me to scaffold it under `02-areas/` instead, or pin a date now?"

2. **Pick a slug.** Lowercase, hyphenated, dateless. The deadline goes in frontmatter, not the slug. Examples: `q3-product-launch`, `marathon-rome-2026`, `kitchen-renovation`.

3. **Scaffold the folder.** Create `01-projects/[slug]/` with:
   - `README.md` from `_templates/project.md`, with placeholders filled.
   - `notes/` (empty; its purpose is implicit from being there).
   - `tasks.md` (empty initial task list).

4. **Fill the README.** Set:
   - `title:` to a human-readable project name
   - `created:` and `updated:` to today
   - `deadline:` to the user's answer
   - `owner:` to the user (or the user-named owner)
   - `tags:` to a two or three best-guess values

   Write three sections:
   - **Goal.** One paragraph. What "done" looks like.
   - **Why now.** One paragraph. What changes when this ships.
   - **Status.** "Active. Just scaffolded."

5. **If source notes were triaged into this project,** move them into `notes/` and update their `related:` frontmatter to reference the project README.

6. **Optional: ask whether this project warrants SDD rigor.** If yes, add a `spec.md` from the shape in `_example-project/spec.md`. Don't fill it; that's a separate session with the user.

7. **Report.** Tell the user the project folder location and what's in it. Suggest the next action: "Want to drop the first task in `tasks.md`, or move on?"

## Output

A new project folder at `01-projects/[slug]/` with README, `notes/`, `tasks.md`, optional `spec.md`. Source notes (if any) moved in.

## Failure modes

- **No deadline.** Don't create the project. Push to area or back to inbox with a `needs-deadline` tag.
- **Slug collides with existing project.** Append a discriminator: `q3-product-launch-mobile` instead of `q3-product-launch-2`.
- **The user gives a vague goal.** Ask one clarifying question. Don't make up specifics.

## What this is not

This isn't planning the project's tasks in detail. You're scaffolding the container. Detailed planning happens inside the project once it exists, often via a project-level `spec.md` if the scope warrants it.
