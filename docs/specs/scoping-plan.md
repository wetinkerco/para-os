# paraOS: Scoping Plan

> This is the working narrative behind `specs/001-foundation/`. It records the conversation, research, and decisions that produced the formal SDD artifacts. It lives only on the `develop` branch, never shipped to forks; it documents the building of paraOS, not the use of it.

## Context

paraOS is an open-source, agent-agnostic, markdown-first base template anyone can fork to run their digital life with AI. It combines:

- **PARA** (Projects / Areas / Resources / Archives, from Tiago Forte) as the storage and organization model.
- **Execution workflows** (capture, triage, plan a project, weekly review, distill, express, archive) baked in as markdown playbooks so the system *does work*, not just stores info.
- **AGENTS.md** (the Linux Foundation cross-tool standard, adopted by 60K+ repos) as the agent control surface, nested per-folder so each PARA bucket gets scoped instructions.
- **SDD** (Spec-Driven Development), using GitHub Spec Kit's artifact layout, as the methodology to design and evolve paraOS itself.

## Why now

Prior art exists (`jamesmcroft/obsidian-ai-second-brain`, the various 2025 Substack guides) but every example is locked to Obsidian as the editor and Claude Code as the agent. Drop one of those repos into Cursor or Codex CLI and you start from scratch.

The gap is a truly agent-agnostic, editor-agnostic, spec-driven base. paraOS fills it.

## Locked decisions

| Decision | Choice | Reason |
|---|---|---|
| Brand | `paraOS` (repo slug `para-os`) | Short, marketable, clearly anchored to PARA |
| SDD flavor | GitHub Spec Kit artifact layout (`memory/constitution.md`, `specs/[feature]/{spec,plan,tasks}.md`) | De facto standard in 2026; works across every major agent |
| Agent control file | AGENTS.md canonical, ship shims for every major agent | Single source of truth, max reach, near-zero maintenance |
| PARA shape | Vanilla 4 buckets at root plus `00-inbox/`, `_templates/`, `_attachments/` | Loyal to the cheat sheet; numeric prefixes keep filesystem order legible |
| CODE layer | Hybrid: mental model in docs/AGENTS.md, workflows stay action-named | Keeps Forte's framing recognizable without forcing rigid phase mapping |
| Journal & People | Live inside `02-areas/`, not promoted to root | Strict PARA loyalty; only the four buckets compete at the top |
| Cross-agent reach | Ship shims for Claude, Cursor, Copilot, Gemini, opencode, Qwen, Aider, Windsurf | Max adoption reach; one-liner shims so maintenance is cheap |
| Workflow layer | Markdown playbooks under `workflows/`, no shell scripts | Agent-agnostic by construction |
| Project structure | Each project is a folder with `README.md` (goal, deadline, status), `notes/`, `tasks.md`, optional `spec.md` | Lets the OS dogfood SDD |
| Frontmatter | YAML required on every note, schema specified once and reused | Machine-readable agent queries without a database |
| Empty folders | Every folder ships with a `README.md`; `.gitkeep` is banned | PARA rule: "never create empty folders"; the README is the content |
| Distribution | GitHub template repo with "Use this template" toggle | Lowest-friction adoption |

## Repository layout

The full layout lives in [`specs/001-foundation/plan.md`](../../specs/001-foundation/plan.md). The short version: four PARA folders at the root, plus `00-inbox/`, `_templates/`, `_attachments/`, `workflows/`, `memory/`, `specs/`, and eight cross-agent shim files.

## SDD artifacts produced

The formal output of this scoping conversation is:

1. [`memory/constitution.md`](../../memory/constitution.md): seven articles.
2. [`specs/001-foundation/spec.md`](../../specs/001-foundation/spec.md): problem, users, stories, acceptance criteria, non-goals.
3. [`specs/001-foundation/plan.md`](../../specs/001-foundation/plan.md): repo layout, frontmatter schema, AGENTS.md strategy, workflow design, distribution, risks.
4. [`specs/001-foundation/tasks.md`](../../specs/001-foundation/tasks.md): 45 tasks across 8 phases.

## Open decisions deferred to implementation

1. Per-project `tasks.md` only, or also a global `01-projects/_tasks.md` index. Default: per-project until pain emerges.
2. License. Current `LICENSE` confirmed as MIT.
3. GitHub template flag. Toggle at publish time.

## Research notes

Three pieces of research grounded this scoping.

**SDD methodology.** GitHub Spec Kit, open-sourced September 2025, is the de facto SDD reference in 2026. Workflow: `/constitution → /specify → /clarify → /plan → /tasks → /analyze → /implement`. Artifact layout: `memory/constitution.md`, `specs/[feature]/spec.md`, `plan.md`, `tasks.md`, optional `research.md`, `data-model.md`, `contracts/`, `quickstart.md`. paraOS adopts the conventions, not the `specify` CLI, keeping the system tool-free.

**Agent-agnostic conventions.** AGENTS.md emerged from a 2025 Sourcegraph/OpenAI/Google/Cursor/Factory collaboration, now under the Linux Foundation. Adopted by over 60,000 GitHub repos including n8n, awesome-go, LangFlow. Format is unopinionated: standard markdown, no required sections, nested files for monorepos with nearest-file precedence. Anthropic's Claude Code still doesn't natively read AGENTS.md as of April 2026 (active GitHub issue with thousands of upvotes), so we ship a `CLAUDE.md` symlink as a workaround.

**PARA + AI prior art.** `jamesmcroft/obsidian-ai-second-brain` is the closest existing template: an Obsidian vault with PARA folders, `.github/skills/` for Claude-style AI skills, typed templates with frontmatter. Substack guides ("Steal My AI Second Brain Setup With Obsidian + Claude Code", "How I Turned Tiago Forte's PARA Method Into an AI-Powered Productivity OS With Claude Code + Obsidian") all share the same Obsidian-plus-Claude lock-in. paraOS differentiates on agent-agnostic and editor-agnostic.

## Conversation history (decisions in order they were made)

1. **System type.** User chose a personal Second Brain with AI plus execution workflows and tasks. Asked for web research.
2. **SDD interpretation.** User confirmed "Spec Driven Development." Recommended GitHub Spec Kit layout based on research.
3. **Runtime.** Markdown plus AI agents. **Agent-agnostic is a MUST.**
4. **Audience.** Product for others. Others use it as a base.
5. **Naming.** Chose `paraOS` from a shortlist of four options.
6. **CODE layer.** Hybrid: mental model only, no phase-named files.
7. **Journal/People.** Inside Areas, not promoted to top-level.
8. **Agent shims.** Ship shims for every major agent (max reach).
9. **Stop after specs.** Build the v1 base in a later session after spec review.
10. **This folder.** Add `docs/specs/` for paraOS development meta. Not part of what forkers inherit.
