# Tasks 001: Foundation

Build order for the v1 base template. Tasks marked `[P]` can run in parallel with their siblings. Dependencies are explicit.

## Phase 1: Principles and specs

- [x] **T01.** Write `memory/constitution.md` with the seven articles.
- [x] **T02.** Write `specs/001-foundation/spec.md`.
- [x] **T03.** Write `specs/001-foundation/plan.md`.
- [x] **T04.** Write `specs/001-foundation/tasks.md` (this file).

Depends on: none. T01 unblocks everything downstream.

## Phase 2: Root contract

- [x] **T05.** Write root `AGENTS.md`. Sections: project overview, PARA model, where-to-put-notes flowchart, frontmatter schema (copied from `plan.md`), how to follow a workflow, identity placeholders, what NOT to do.
- [x] **T06.** Write root `README.md`. Sections: what paraOS is, why agent-agnostic matters, fifteen-minute quickstart, fork-and-personalize flow, Updating section, license note.
- [x] **T06b.** Write `docs/specs/{README.md, scoping-plan.md, maintaining.md}`. paraOS-meta narrative behind `specs/001-foundation/`. Kept on the `develop` branch only; never shipped to forks.

Depends on: T01.

## Phase 3: PARA folder scaffolding (parallelizable)

Each task creates a folder, its `README.md`, and (where applicable) its scoped `AGENTS.md`. All four PARA buckets and the inbox can be built in parallel.

- [x] **T07** [P]. `00-inbox/{README.md, AGENTS.md}`.
- [x] **T08** [P]. `01-projects/{README.md, AGENTS.md}` plus `_example-project/` with `README.md`, `notes/kickoff.md`, `tasks.md`, `spec.md`.
- [x] **T09** [P]. `02-areas/{README.md, AGENTS.md}` plus `_example-area/{README.md, notes/habits.md}`.
- [x] **T10** [P]. `02-areas/journal/{README.md, daily/2026-05-15.md, weekly/2026-W20.md, meetings/_example-meeting.md}`.
- [x] **T11** [P]. `02-areas/people/{README.md, _example-person.md}`.
- [x] **T12** [P]. `03-resources/{README.md, AGENTS.md}` plus `_example-topic/{README.md, notes/reference-snippet.md}`.
- [x] **T13** [P]. `04-archive/{README.md, AGENTS.md}`.
- [x] **T14** [P]. `_attachments/README.md`.

Depends on: T05 (so scoped AGENTS.md files can reference the root contract).

## Phase 4: Templates (parallelizable)

- [x] **T15** [P]. `_templates/project.md`.
- [x] **T16** [P]. `_templates/area.md`.
- [x] **T17** [P]. `_templates/resource.md`.
- [x] **T18** [P]. `_templates/capture.md`.
- [x] **T19** [P]. `_templates/daily.md`.
- [x] **T20** [P]. `_templates/weekly-review.md`.
- [x] **T21** [P]. `_templates/meeting.md`.
- [x] **T22** [P]. `_templates/person.md`.

Depends on: T05 (frontmatter schema).

## Phase 5: Workflow playbooks

- [x] **T23.** `workflows/README.md`: index of workflows plus CODE mental model.
- [x] **T24** [P]. `workflows/capture.md`.
- [x] **T25** [P]. `workflows/triage.md`.
- [x] **T26** [P]. `workflows/plan-project.md`.
- [x] **T27** [P]. `workflows/weekly-review.md`.
- [x] **T28** [P]. `workflows/distill.md`.
- [x] **T29** [P]. `workflows/express.md`.
- [x] **T30** [P]. `workflows/archive.md`.

Depends on: T05 (workflows reference root AGENTS.md conventions), T15–T22 (workflows scaffold notes from templates).

## Phase 6: Cross-agent shims (parallelizable)

- [x] **T31** [P]. `CLAUDE.md` as a symlink to `AGENTS.md`.
- [x] **T32** [P]. `GEMINI.md` as a symlink to `AGENTS.md`.
- [x] **T33** [P]. `.cursor/rules/main.mdc`: one-line pointer.
- [x] **T34** [P]. `.github/copilot-instructions.md`: one-line pointer.
- [x] **T35** [P]. `.opencode/AGENTS.md`: one-line pointer.
- [x] **T36** [P]. `.qwen/AGENTS.md`: one-line pointer.
- [x] **T37** [P]. `.aider.conf.yml`: read: [AGENTS.md].
- [x] **T38** [P]. `.windsurfrules`: one-line pointer.

Depends on: T05.

## Phase 7: Verification

- [ ] **T39.** Fork test. Walk a fresh clone through README quickstart, confirm under fifteen minutes to working state. Confirm the clone contains no `docs/specs/` (it lives on `develop`). *Requires external execution: clone the repo fresh after first push.*
- [x] **T40.** Constitution audit. Grep for `.gitkeep`, shell scripts under `workflows/`, agent-specific instructions outside shim files. Zero hits.
- [ ] **T41.** Spec round-trip. Hand `specs/001-foundation/` to a fresh agent, ask it to reconstruct the layout. Confirm match. *Requires external execution.*
- [ ] **T42.** Cross-agent test. Run `workflows/triage.md` against a seeded inbox with Claude Code, Cursor, and one other agent. Compare placement decisions. *Requires external execution.*

Depends on: all prior phases.

## Phase 8: Distribution

- [ ] **T43.** Flip GitHub "Template repository" toggle. *Requires push to a public repo.*
- [x] **T44.** Replace `YOUR_USERNAME` in README quickstart with the actual GitHub username at publish time. Now `wetinkerco/para-os`.
- [ ] **T45.** Tag `v1.0.0` once the verification phase passes.

Depends on: T39–T42 passing.
