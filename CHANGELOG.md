# Changelog

Notable changes to the paraOS base template. Before updating an existing fork, check here to see whether a release touches files you personalized — see "Updating paraOS" in the [README](README.md).

paraOS follows [Semantic Versioning](https://semver.org). The constitution and the frontmatter contract are stable across the `1.x` line; a change to either is a major version.

## v1.0.0 — 2026-06-30

Initial public base template.

- PARA folders at the root: `00-inbox/`, `01-projects/`, `02-areas/`, `03-resources/`, `04-archive/`, plus `_templates/` and `_attachments/`.
- Root `AGENTS.md` plus a folder-scoped `AGENTS.md` in each PARA bucket.
- Seven-article constitution in `memory/constitution.md`.
- Eight note templates and seven workflow playbooks (capture, triage, plan-project, weekly-review, distill, express, archive).
- Cross-agent shims: Claude Code, Cursor, Copilot, Gemini, opencode, Qwen, Aider, Windsurf.
- `specs/001-foundation/` shipped as a worked SDD example.
- Distribution: fork-clean `main`; paraOS-meta (`docs/specs/`) kept on the `develop` branch only.
