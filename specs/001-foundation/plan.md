# Plan 001: Foundation

How we build what `spec.md` describes. Architecture, file contracts, content strategy, distribution.

## Architecture in one line

paraOS is a directory tree of markdown files plus an agent-instruction layer (AGENTS.md, nested). No runtime. No build step. Forking it is `git clone`.

## Repository layout

```
para-os/                               # repo slug; brand: paraOS
├── AGENTS.md                          # Canonical agent instructions
├── CLAUDE.md                          # → AGENTS.md (symlink)
├── GEMINI.md                          # → AGENTS.md (symlink)
├── README.md                          # Product README, fork-and-personalize flow
├── LICENSE                            # MIT (existing)
│
├── memory/
│   └── constitution.md                # Seven articles
│
├── specs/
│   └── 001-foundation/
│       ├── spec.md
│       ├── plan.md
│       └── tasks.md
│
├── 00-inbox/
│   ├── README.md
│   └── AGENTS.md
│
├── 01-projects/
│   ├── README.md
│   ├── AGENTS.md
│   └── _example-project/
│       ├── README.md                  # Goal, deadline, status, owner
│       ├── notes/
│       │   └── kickoff.md
│       ├── tasks.md
│       └── spec.md                    # Demonstrates project-level SDD
│
├── 02-areas/
│   ├── README.md
│   ├── AGENTS.md
│   ├── _example-area/
│   │   ├── README.md
│   │   └── notes/
│   │       └── habits.md
│   ├── journal/
│   │   ├── README.md
│   │   ├── daily/
│   │   │   └── 2026-05-15.md
│   │   ├── weekly/
│   │   │   └── 2026-W20.md
│   │   └── meetings/
│   │       └── _example-meeting.md
│   └── people/
│       ├── README.md
│       └── _example-person.md
│
├── 03-resources/
│   ├── README.md
│   ├── AGENTS.md
│   └── _example-topic/
│       ├── README.md
│       └── notes/
│           └── reference-snippet.md
│
├── 04-archive/
│   ├── README.md
│   └── AGENTS.md
│
├── _templates/
│   ├── project.md
│   ├── area.md
│   ├── resource.md
│   ├── capture.md
│   ├── daily.md
│   ├── weekly-review.md
│   ├── meeting.md
│   └── person.md
│
├── _attachments/
│   └── README.md
│
├── workflows/
│   ├── README.md                      # Index + CODE mental model
│   ├── capture.md
│   ├── triage.md
│   ├── plan-project.md
│   ├── weekly-review.md
│   ├── distill.md
│   ├── express.md
│   └── archive.md
│
├── docs/
│   ├── PARA Cheat Sheet.pdf
│   └── specs/                         # paraOS-meta (develop branch only; never on main)
│       ├── README.md                  # the dev-meta / branch-split notice
│       ├── maintaining.md             # branch model, sync flow, releases
│       └── scoping-plan.md            # narrative behind specs/001-foundation/
│
├── .cursor/rules/main.mdc             # Shim → AGENTS.md
├── .github/copilot-instructions.md    # Shim → AGENTS.md
├── .opencode/AGENTS.md                # Shim → root AGENTS.md
├── .qwen/AGENTS.md                    # Shim → root AGENTS.md
├── .aider.conf.yml                    # read: [AGENTS.md]
└── .windsurfrules                     # Shim → AGENTS.md
```

## Frontmatter schema

Every note carries YAML frontmatter. The schema lives in this plan and is referenced verbatim by root AGENTS.md and `_templates/*.md`.

**Required keys.**

```yaml
title: "Human-readable note title"
type: project | area | resource | archive | capture | journal | person
created: YYYY-MM-DD
updated: YYYY-MM-DD
status: active | dormant | done
tags: [tag1, tag2]
```

**Optional keys.**

```yaml
related: ["[[other-note]]", "[[another-note]]"]
deadline: YYYY-MM-DD          # projects only; absence means it's an area
owner: name                   # for shared vaults or person attribution
source: url-or-citation       # resources, when applicable
```

Anything else (project-specific keys, custom tags) is allowed. Agents ignore unknown keys without complaint.

## AGENTS.md content strategy

**Root AGENTS.md** carries the full instructions: identity placeholders, the PARA model in two paragraphs, the where-to-put-a-note flowchart in markdown, the frontmatter schema (copied from this plan), the contract for following a workflow, and what NOT to do.

**Folder-scoped AGENTS.md** each contain 10–25 lines. They answer the local question only. `01-projects/AGENTS.md` says "every project is a folder with a README and a deadline. No deadline means it belongs in 02-areas. Use `_templates/project.md` to scaffold." Nothing more. Agents reading their content also have the root file loaded by precedence.

**Shim files** are one-liners. Example `.windsurfrules`:

```
See AGENTS.md at the repo root for all agent instructions.
```

That's the entire file. No duplication of intent.

## Workflow playbook design

Each `workflows/[name].md` follows this structure:

```markdown
# Workflow: [Name]

One-line description of what this workflow does.

## When to run

Two or three concrete situations.

## Inputs

What state the workflow expects (e.g., "at least one note in 00-inbox/").

## Steps

1. Read the inbox folder.
2. For each note, classify into Projects / Areas / Resources / Archive
   using the flowchart in root AGENTS.md.
3. Update frontmatter (set `type`, `updated`).
4. Move the file to the destination folder.
5. If destination is a project that doesn't exist yet, ask the user to confirm
   creating it.
6. After all moves, report a summary to the user.

## Output

What the user sees when it's done (e.g., "an empty inbox and a summary listing
each move").

## Failure modes

What to do if a note resists classification (default: leave in inbox, tag
`needs-human`).
```

Steps are imperative, addressed to the agent. No prose paragraphs. No `if you're using Claude Code…` branches.

## Template design

Each `_templates/*.md` is a complete, minimal example of its note type. Frontmatter at the top, three or four section headers below, placeholder text the forker overwrites.

Example `_templates/project.md`:

```markdown
---
title: "{{Project name}}"
type: project
created: {{YYYY-MM-DD}}
updated: {{YYYY-MM-DD}}
status: active
tags: []
deadline: {{YYYY-MM-DD}}
owner: {{name}}
---

## Goal

What "done" looks like for this project. One paragraph.

## Why now

What changes when this ships. Why this is on the list.

## Notes

Working space. Link to `notes/*.md` files when this README gets long.

## Tasks

See `tasks.md`.
```

Placeholders use `{{double-brace}}` strings. No templating engine. The forker or the agent does string replacement.

## CODE mental model (in workflows/README.md)

Forte's CODE (Capture, Organize, Distill, Express) maps to workflows but doesn't name them:

- **Capture** → `workflows/capture.md`. Drop into `00-inbox/`.
- **Organize** → `workflows/triage.md`. Sort the inbox into PARA.
- **Distill** → `workflows/distill.md`. Extract key insights from a resource or project into a shorter, denser note.
- **Express** → `workflows/express.md`. Turn distilled knowledge into output (post, email, slide deck, code).

Plus three operational workflows that don't fit a CODE phase:

- **Plan a project** → `workflows/plan-project.md`.
- **Weekly review** → `workflows/weekly-review.md`.
- **Archive a project** → `workflows/archive.md`.

The CODE model lives in `workflows/README.md` as a reading order, not as a folder structure.

## Distribution

Push to a public GitHub repository under the user's account. Flip the "Template repository" toggle in repo settings so forkers get the "Use this template" button.

The README's first action is a single line of copy-paste:

```
gh repo create my-paraos --template=wetinkerco/para-os --private --clone
```

Or the equivalent web UI flow for non-CLI users.

## License

MIT. The forker owns whatever they put in their copy. We make no claim on the contents of anyone's vault.

## What we explicitly don't build

- No `specify`-style CLI. Markdown is the interface.
- No editor plugins. The base works in any editor that opens markdown.
- No content beyond the example seeds. Forkers populate their own life.
- No tests. There's nothing to test in a directory of instructions.
- No CI. Pre-commit hooks are optional and live in user forks if at all.

## Risks

**The agent reach claim could be wrong.** If Cursor or Codex changes how it reads AGENTS.md mid-2026, shims need updating. Mitigation: shim files are one-liners, easy to swap.

**Anthropic still doesn't read AGENTS.md natively.** The `CLAUDE.md` symlink works on macOS and Linux but not Windows out of the box. Mitigation: README's Windows section instructs the user to copy AGENTS.md to CLAUDE.md, or use git's `core.symlinks=true`.

**Forker friction from `_example-*` folders.** If the forker doesn't notice the `_` prefix convention, they ship example content in their personal vault. Mitigation: README quickstart's first step is "delete every `_example-*` folder." A `_DELETE_ME.md` file at the root is overkill but available if the README isn't enough.

**paraOS-meta leaks into forker repos.** `docs/specs/` holds scoping notes about building paraOS itself, not content forkers want. GitHub templates don't support a `.templateignore` mechanism; "Use this template" copies the default branch wholesale. Mitigation: `docs/specs/` lives only on the `develop` branch. `main` — the default branch forks are made from — never contains it, so forks are clean with no deletion step. See `docs/specs/maintaining.md` for the branch model.
