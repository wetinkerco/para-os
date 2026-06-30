# specs/

Spec-Driven Development artifacts. One folder per spec, numbered sequentially: `001-foundation/`, `002-feature-name/`, and so on.

Each spec folder contains, at minimum:

- `spec.md` for problem, users, stories, acceptance criteria, non-goals.
- `plan.md` for the technical plan (architecture, file contracts, risks).
- `tasks.md` for the executable task list with explicit dependencies and parallelization markers.

Optional additions (from GitHub Spec Kit conventions):

- `research.md` for library and technology investigations.
- `data-model.md` for entity definitions and relationships.
- `contracts/` for API specs and message formats.
- `quickstart.md` for critical validation scenarios.

## What goes here

- Specs for changes to paraOS itself. The first one (`001-foundation/`) defines the v1 base template you're looking at.
- Optionally, specs for ambitious projects in your vault that warrant SDD rigor. Most projects don't need this; small ones live entirely inside `01-projects/[slug]/`. Reach for `specs/` when scope-creep is a real risk.

## What does NOT go here

- The scoping conversation behind a spec. That belongs in `docs/specs/` on the `develop` branch (paraOS-meta only, not part of forks).
- Live notes from working on a spec'd project. Those go in the project folder.

## Conventions

Slug format: `[NNN]-[short-description]`. Always three-digit zero-padded numbers. The number is permanent; if a spec is abandoned, keep its number reserved (don't reuse).

Once a spec is shipped, its `tasks.md` should show all tasks marked done. Don't delete the spec; it becomes the historical record.
