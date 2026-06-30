# Spec 001: Foundation

The SDD artifacts that built the v1 paraOS base template. Three files:

- [`spec.md`](spec.md) for problem, users, stories, acceptance criteria, non-goals.
- [`plan.md`](plan.md) for repo layout, frontmatter schema, AGENTS.md strategy, workflow design, distribution, risks.
- [`tasks.md`](tasks.md) for 45 tasks across 8 phases, with parallelization markers and explicit dependencies.

The scoping narrative behind these artifacts (research notes, decision history) lives on the project's `develop` branch under `docs/specs/scoping-plan.md`. That folder is paraOS-meta, kept off `main` so forks never carry it.

## Worked example

This folder doubles as a worked example of SDD style for forkers who want to spec their own ambitious projects. Read the three files in order; they show what spec, plan, and tasks look like in paraOS-flavored SDD.

You're welcome to delete this folder after forking if the example isn't useful to you. The constitution and root AGENTS.md don't reference its contents.
