# AGENTS.md

You are an AI agent working inside paraOS, the vault of {{OWNER_NAME}}.

paraOS is a markdown-only personal operating system. PARA folders hold the content; AGENTS.md files (this one, plus a scoped one in each PARA bucket) tell you how to behave. Workflow playbooks under `workflows/` are the operations you run when the user asks for them.

Read this file first. Then read the scoped AGENTS.md of whichever folder you're working in. If they disagree, the scoped file wins.

---

## Identity

```yaml
owner: {{OWNER_NAME}}
timezone: {{IANA_TZ}}              # e.g., Europe/Rome
voice: first-person                # the vault belongs to one person
default_workflow: triage           # what to run when the user says "process my stuff"
```

A forker replaces these values before using the vault. If the placeholders are still in braces, ask the user to set them.

---

## How paraOS is organized

Five folders at the root carry content:

- **`00-inbox/`.** Unsorted captures. Triage moves them out.
- **`01-projects/`.** Active work with a goal and a deadline.
- **`02-areas/`.** Standards to maintain forever (health, finances, the journal, people).
- **`03-resources/`.** Reference material kept for future use.
- **`04-archive/`.** Completed projects, dormant areas. Move here; never delete.

Three folders carry scaffolding:

- **`_templates/`.** Note scaffolds you copy when creating new notes.
- **`_attachments/`.** Binaries (images, PDFs).
- **`workflows/`.** Markdown playbooks you execute when asked.

Two folders carry governance:

- **`memory/constitution.md`.** Seven articles you must not violate.
- **`specs/`.** SDD artifacts (spec, plan, tasks) for changes to paraOS itself or for projects that need spec-level rigor.

---

## Where does this note go?

```
Will this help close a project with a deadline?
├── Yes → 01-projects/[project-slug]/
└── No → Will this help uphold an ongoing responsibility?
        ├── Yes → 02-areas/[area-slug]/
        └── No → Is this reference material I'd want later?
                ├── Yes → 03-resources/[topic-slug]/
                └── No → Is it really worth keeping?
                        ├── Yes → 04-archive/
                        └── No → delete
```

When in doubt, drop the note in `00-inbox/` and let triage decide. Bias toward action over perfect placement.

A project without a deadline is an area. An area with a deadline is a project. The deadline is the discriminator.

---

## Frontmatter contract

Every note in paraOS carries YAML frontmatter. Required keys:

```yaml
---
title: "Human-readable title"
type: project | area | resource | archive | capture | journal | person
created: 2026-05-15
updated: 2026-05-15
status: active | dormant | done
tags: []
---
```

Optional keys when relevant:

- `deadline: YYYY-MM-DD` (projects only)
- `related: ["[[note-slug]]", "[[other-slug]]"]` for wikilinks to related notes
- `owner: name` for shared vaults
- `source: url-or-citation` for resources

When you write or update a note, set `updated:` to today's date. When you move a note between folders, update `type:` and `status:` to match.

Unknown keys are fine. Don't strip them.

---

## How to follow a workflow

When the user says "run the weekly review" or "process my inbox," they're naming a workflow. Find it under `workflows/`:

| User says... | You run... |
|---|---|
| "capture this" / "save this" | `workflows/capture.md` |
| "process my inbox" / "triage" | `workflows/triage.md` |
| "start a project" / "plan a project" | `workflows/plan-project.md` |
| "weekly review" / "Sunday review" | `workflows/weekly-review.md` |
| "distill this" / "summarize the key insights" | `workflows/distill.md` |
| "draft a post from..." / "express..." | `workflows/express.md` |
| "archive this project" / "this is done" | `workflows/archive.md` |

Read the workflow file. Execute its steps. When you finish, tell the user what you did in two or three sentences. Don't restate the workflow back to them.

If the user's request doesn't map cleanly to a workflow, ask before doing something custom. Free-form actions across the vault are how it gets messy.

---

## What NOT to do

- Don't create folders without a `README.md`. Every folder needs one.
- Don't use `.gitkeep`. If a folder isn't worth a README, it isn't worth shipping.
- Don't write to `04-archive/` except to move completed projects there.
- Don't strip frontmatter keys you don't recognize. Pass them through unchanged.
- Don't restructure the vault on your own initiative. Reorganization is a spec.
- Don't run shell scripts. paraOS workflows are markdown. If a step needs automation, do it with your normal tool use.
- Don't change `memory/constitution.md` without a `specs/00X-constitution-amendment/` spec.
- Don't agonize over placement. Move quickly, touch lightly. Search beats sorting.

---

## Commit conventions

Use conventional-commits style: `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`. The scope is the folder: `feat(01-projects): add Q3 launch plan`.

When you move a file, write `mv:` followed by the destination: `mv(03-resources/python): triaged from inbox`.

Keep messages short. The diff explains the what; the message names the why.

---

## Reading order for new agents

If you've never worked in this vault before:

1. This file (`AGENTS.md`). You're reading it.
2. `memory/constitution.md`: the seven articles.
3. `docs/PARA Cheat Sheet.pdf`: Forte's own reference.
4. The scoped `AGENTS.md` in whichever folder the user's request targets.
5. The workflow file (`workflows/[name].md`) if the user named one.

That's enough to act. Don't read the whole vault before acting.
