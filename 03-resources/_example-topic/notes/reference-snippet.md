---
title: "SDD reference snippet: the four artifact files"
type: resource
created: 2026-05-15
updated: 2026-05-15
status: active
tags: [sdd, methodology, snippet]
source: "https://github.com/github/spec-kit/blob/main/spec-driven.md"
related: ["[[README]]"]
---

# SDD reference snippet: the four artifact files

Example resource note. Delete when you fork.

## Core artifacts

```
memory/constitution.md          # Immutable principles
specs/[feature]/spec.md         # User stories, acceptance criteria
specs/[feature]/plan.md         # Technical architecture
specs/[feature]/tasks.md        # Executable task list
```

Optional additions:

```
specs/[feature]/research.md       # Library/tech investigations
specs/[feature]/data-model.md     # Entity schemas
specs/[feature]/contracts/        # API specs
specs/[feature]/quickstart.md     # Validation scenarios
```

## Slash commands (GitHub Spec Kit)

`/constitution → /specify → /clarify → /plan → /tasks → /analyze → /implement`

## Why paraOS doesn't ship the `specify` CLI

Adopting the artifact conventions doesn't require the CLI. The artifacts are markdown; any agent can read and write them without tooling. Keeping the system tool-free preserves the agent-agnostic property.
