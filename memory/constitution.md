# paraOS Constitution

The principles that govern paraOS. Every other file in this repo answers to these.

If a change to paraOS would violate one of these articles, the article wins. Fork the repo and amend it if you disagree. Do it deliberately, not by accident.

---

## Article I: Agent-agnostic by default

No file in paraOS may require a specific AI agent, editor, or operating system to function.

Markdown plus YAML frontmatter is the only contract. Anything beyond that (Obsidian queries, Cursor rules, Claude skills) belongs in optional shim files that can be deleted without breaking the system.

If you're tempted to write "you need Claude Code for this," you're wrong. Write it as a markdown playbook instead.

---

## Article II: PARA is the storage model

Every note lives in exactly one of four buckets:

**Projects** (`01-projects/`). Active work with a goal and a deadline. If there's no deadline, it's not a project.

**Areas** (`02-areas/`). Standards to maintain indefinitely. Health, finances, the journal you keep, the people you track.

**Resources** (`03-resources/`). Reference material you might want later. Articles, recipes, code snippets.

**Archives** (`04-archive/`). Completed projects and inactive areas. Never deleted, only moved.

Plus three non-PARA holding folders: `00-inbox/` for unsorted captures, `_templates/` for note scaffolds, `_attachments/` for binaries.

A note that doesn't fit a bucket goes in the inbox. The inbox isn't a fifth bucket; it's a queue. Triage drains it.

---

## Article III: Move quickly, touch lightly

PARA is dynamic. A note's location is a working hypothesis, not a permanent address.

When you notice something fits better elsewhere, move it. Don't schedule a reorganization, don't agonize over the right slot. Search beats categorization. If you can find it, the folder choice was correct enough.

Agents follow this too. If `workflows/triage.md` says "this looks like it belongs in Areas," the agent moves it. No two-week deliberation.

---

## Article IV: No empty folders

Every folder in paraOS has a `README.md` describing what belongs in it and how to use it.

Exception: leaf content folders (a project's `notes/`, a journal cadence folder with daily entries) whose purpose is fully documented in the parent folder's README. These don't need their own README; the parent's already explains them. Use this exception sparingly. When in doubt, write the README.

The point is to satisfy PARA's "never empty folders" rule and give humans and agents an authoritative reference at the point of decision. `.gitkeep` is banned. If a folder isn't worth a README, it isn't worth shipping.

---

## Article V: Frontmatter is the contract

Every note carries YAML frontmatter. Required keys:

```yaml
---
title: "..."
type: project | area | resource | archive | capture | journal | person
created: 2026-05-15
updated: 2026-05-15
status: active | dormant | done
tags: [...]
---
```

Optional keys: `related` (wikilinks to other notes), `deadline` (projects only), `owner`, anything project-specific.

The frontmatter is how agents query the vault without a database. Don't skip it. Don't invent new required keys. If you need one, amend this article.

---

## Article VI: Workflows are markdown

Every named operation in paraOS (capture, triage, weekly review, archiving a project) exists as a numbered-step markdown playbook in `workflows/`.

No shell scripts. No Python. No Node. No "you need to install X first."

An agent runs a workflow by reading the file and doing what it says. A human runs the same workflow by reading the file and doing what it says. The instructions are the implementation.

If a step needs automation, write it as a step the agent will execute (e.g., "move the file from `00-inbox/` to `01-projects/[slug]/`"). Trust the agent's tool use.

---

## Article VII: paraOS dogfoods SDD

Material changes to paraOS go through Spec-Driven Development. New feature, restructure, breaking convention change: all of it gets a `specs/[number]-[slug]/` folder with `spec.md`, `plan.md`, and `tasks.md`.

Typo fixes and content edits don't need a spec. Anything that changes file layout, frontmatter schema, AGENTS.md contract, or workflow shape does.

This rule applies to forkers too. You're not just adopting paraOS. You're adopting the discipline that built it.

---

## Amendment process

To amend the constitution: open a `specs/00X-constitution-amendment/` folder, write a spec stating which article changes and why, get to a plan and tasks, then ship the article change as part of the implementation.

The constitution is the only file in paraOS whose history you should care about preserving. Use git.
