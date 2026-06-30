# Spec 001: Foundation

The v1 base template for paraOS. Everything a forker needs to clone the repo, spend fifteen minutes personalizing, and start running their digital life with any AI agent of their choice.

## Problem

People want PARA-organized personal knowledge systems that AI agents can operate against. Existing templates (jamesmcroft/obsidian-ai-second-brain, the various Claude-Code-plus-Obsidian Substack guides from 2025) solve this for exactly one combination: Obsidian as the editor, Claude Code as the agent.

If you use Cursor, Codex CLI, Gemini CLI, opencode, Aider, or Windsurf (or if you prefer plain VS Code over Obsidian) you start from scratch every time. The PARA structure ports easily. The AI integration doesn't.

The result is fragmentation: every developer rolls their own. There's no shared base.

## Goal

Ship a base template that works identically whether the user opens it in Obsidian, VS Code, or a plain filesystem; and whether they point Claude Code, Cursor, Codex, Gemini, opencode, Aider, Windsurf, or Qwen at it.

Forking and personalizing the template takes under fifteen minutes. The first useful agent action (triage the inbox, plan a project, run a weekly review) works on day one.

## Users

**The forker.** Clones the repo via GitHub's "Use this template," edits the AGENTS.md identity block, deletes the example folders, and starts capturing. They want fast time-to-value and zero tool lock-in.

**The daily driver.** Has been using paraOS for weeks or months. Drops captures in the inbox, runs triage weekly, ships projects, archives them. They want the system to stay out of their way and the agent to do the boring parts.

**The agent.** Reads `AGENTS.md` at the root, reads the nearest scoped `AGENTS.md` for whichever folder it's working in, follows a `workflows/[name].md` when the user requests an operation. It needs unambiguous, frontmatter-grounded instructions.

## User stories

As a forker, I click "Use this template," clone the repo, open AGENTS.md, replace the placeholder identity block with my own, delete `_example-*` folders, and have a working paraOS within fifteen minutes.

As a daily driver, I drop a half-formed thought into `00-inbox/` and run "follow `workflows/triage.md`" with any agent. The agent moves the note to the right PARA bucket, files it under the correct project or area, and tells me what it did.

As a daily driver shipping a deadline-driven project, I run "follow `workflows/plan-project.md` for [idea]" and get a populated `01-projects/[slug]/` folder with `README.md` (goal, deadline, status), `notes/`, and `tasks.md`.

As a daily driver every Sunday, I run "follow `workflows/weekly-review.md`." The agent walks me through inbox, active projects, neglected areas, and what to archive.

As the agent, I read root AGENTS.md, see the PARA model and frontmatter contract, then descend into the folder I'm working in and follow the scoped AGENTS.md there.

## Acceptance criteria

A fresh clone of paraOS contains:

1. **A root `AGENTS.md`** explaining the system, the PARA model, where notes go (with the cheat-sheet flowchart), the frontmatter schema, and how to follow a workflow. Plus identity placeholders the forker fills in.

2. **A `memory/constitution.md`** with the seven articles already drafted.

3. **`specs/001-foundation/{spec.md, plan.md, tasks.md}`** (this file and its siblings) proving paraOS dogfoods SDD.

4. **Five PARA-aligned root folders** (`00-inbox/`, `01-projects/`, `02-areas/`, `03-resources/`, `04-archive/`) each with a `README.md` and a scoped `AGENTS.md`. Plus `_templates/` and `_attachments/`.

5. **`02-areas/journal/`** with `daily/`, `weekly/`, `meetings/` subfolders, each with a README. **`02-areas/people/`** with a README and one example person file.

6. **Eight note templates** in `_templates/`: project, area, resource, capture, daily, weekly-review, meeting, person.

7. **Seven workflow playbooks** in `workflows/`: capture, triage, plan-project, weekly-review, distill, express, archive. Plus a `README.md` indexing them and explaining the CODE mental model.

8. **Example seed content**: `_example-project/` (with goal, deadline, three notes), `_example-area/`, `_example-topic/`, `_example-person.md`. All marked with `_` prefix so forkers know to delete.

9. **Cross-agent shims** at the repo root or in dot-folders: `CLAUDE.md` and `GEMINI.md` (symlinks to AGENTS.md), `.cursor/rules/main.mdc`, `.github/copilot-instructions.md`, `.opencode/AGENTS.md`, `.qwen/AGENTS.md`, `.aider.conf.yml`, `.windsurfrules`. Each one-liner pointing to root AGENTS.md.

10. **A user-facing `README.md`** explaining what paraOS is, how to fork and personalize, the agent-agnostic claim, a fifteen-minute quickstart, and how to update an existing fork.

11. **`docs/specs/`** for paraOS-meta documentation (scoping plan, research notes, maintainer guide). Lives only on the `develop` branch — `main` (the default branch "Use this template" copies) never contains it, so forks are clean with no deletion step. It's the working narrative behind `specs/001-foundation/`.

## Verification

**Fork test.** A user clones the repo, runs the quickstart, and reaches a working personalized paraOS in under fifteen minutes. Measured by walking through the README on a fresh clone.

**Cross-agent test.** A populated inbox (three captures of different types) processed by Claude Code, Cursor, and Codex CLI each running "follow workflows/triage.md" produces equivalent PARA placements. Differences should be in style of commentary only, not in placement decisions.

**Constitution test.** Every file in the repo, read against `memory/constitution.md`, passes all seven articles. Audit by grep: no `.gitkeep`, no shell scripts in workflows, no agent-specific code paths.

**Spec round-trip test.** A fresh agent (no prior context, only `specs/001-foundation/{spec.md, plan.md, tasks.md}` in view) can reconstruct the v1 repo layout from the specs alone.

## Non-goals (v1)

- No CLI tool. paraOS is markdown and folders. No `specify`-style bootstrapper, no Node packages.
- No editor plugins. We don't ship Obsidian plugins, VS Code extensions, or Cursor rules beyond the AGENTS.md shim.
- No multi-user features. paraOS is single-user. A "team paraOS" is a future spec, not a v1 concern.
- No sync layer. The user picks git, iCloud, Dropbox, whatever. paraOS doesn't care.
- No GUI installer. The fifteen-minute quickstart is "clone, edit identity, delete examples."
- No opinion on journaling cadence, project-naming conventions, tagging taxonomies. Those are the forker's call.

## Out of scope (deferred to later specs)

- A `specs/002-*` for templating language standardization (Jinja-flavored placeholders vs plain). Default for v1: plain markdown with `{{placeholder}}` strings the forker edits manually.
- A `specs/003-*` for an aggregated `01-projects/_tasks.md` index. Default for v1: per-project tasks only.
- A `specs/004-*` for example-content depth (richer demo project showing all workflows end-to-end).
