# paraOS

An open-source, agent-agnostic AI Operating System for your digital life. Markdown files, [PARA](https://fortelabs.com/blog/para/) folders, and a set of workflow playbooks any AI agent can run.

Fork it. Personalize in fifteen minutes. Point your agent of choice at it.

## What this is

paraOS is a base template for running your second brain with AI. It bundles three things:

1. **A PARA-organized folder structure.** Projects, Areas, Resources, Archives, plus inbox, templates, and attachments. The structure Tiago Forte teaches in *Building a Second Brain*.
2. **An agent control surface.** `AGENTS.md` (the cross-tool standard from the Linux Foundation) at the root, nested in each PARA bucket. Your agent reads these instead of needing prompt engineering.
3. **Workflow playbooks** under `workflows/`. Capture, triage, plan a project, weekly review, distill, express, archive. Numbered steps an agent executes when you ask.

No CLI. No build step. No editor lock-in. The vault works in VS Code, Obsidian, plain `vim`, or anything that opens markdown.

## Why agent-agnostic matters

**Existing PARA-plus-AI templates are locked to one agent and usually one editor.** paraOS ships shims for every major coding agent on launch:

- Claude Code (`CLAUDE.md` symlink to `AGENTS.md`)
- Cursor (`.cursor/rules/main.mdc`)
- GitHub Copilot (`.github/copilot-instructions.md`)
- Gemini CLI (`GEMINI.md` symlink)
- opencode (`.opencode/AGENTS.md`)
- Qwen Code (`.qwen/AGENTS.md`)
- Aider (`.aider.conf.yml`)
- Windsurf (`.windsurfrules`)

Every shim is a one-liner pointing to the canonical root `AGENTS.md`. Switch agents, the vault behaves the same. Add a new agent in 2027, write a one-line shim.

## Fifteen-minute quickstart

```bash
# 1. Clone via GitHub template (or fork manually).
gh repo create my-paraos --template=wetinkerco/para-os --private --clone
cd my-paraos

# 2. Delete the example seeds (every _example-* in one shot).
find . -name '_example-*' -maxdepth 4 -exec rm -rf {} +

# 3. Edit the identity block in AGENTS.md.
#    Replace {{OWNER_NAME}} and {{IANA_TZ}} with your values.
$EDITOR AGENTS.md

# 4. Commit your personalized base.
git add -A && git commit -m "chore: personalize paraOS base"
```

Open the vault in your agent of choice and try:

> "Read AGENTS.md, then follow `workflows/capture.md` to save this thought: I want to learn Rust this quarter."

The agent reads the instructions, creates an inbox note with frontmatter, and tells you what it did.

## Repository tour

```
para-os/
├── AGENTS.md              # Canonical agent instructions (start here)
├── memory/constitution.md # Seven articles. Read once.
├── specs/                 # SDD artifacts for paraOS itself (kept as a worked example)
│
├── 00-inbox/              # Drop unsorted thoughts here
├── 01-projects/           # Active work with goals and deadlines
├── 02-areas/              # Ongoing responsibilities (incl. journal, people)
├── 03-resources/          # Reference material
├── 04-archive/            # Completed / dormant
│
├── _templates/            # Note scaffolds
├── _attachments/          # Binaries
├── workflows/             # Numbered-step playbooks
│
├── docs/                  # PARA Cheat Sheet (scoping notes live on the develop branch)
└── [agent-shim files]     # CLAUDE.md, GEMINI.md, .cursor/, .github/, .opencode/, ...
```

## Spec-driven by construction

paraOS was built using Spec-Driven Development (SDD), following GitHub Spec Kit's artifact layout. The proof lives in `specs/001-foundation/`: `spec.md` (problem and acceptance criteria), `plan.md` (technical plan), `tasks.md` (executable task list). The conversation behind those artifacts lives on the project's `develop` branch under `docs/specs/scoping-plan.md` — kept off the fork-clean `main` you just cloned.

**Material changes to paraOS itself go through the same process.** A new feature gets a `specs/00X-feature/` folder before any file moves. This isn't paperwork; it's how the system stays coherent for the next person who forks it.

You can use the same pattern for your own projects. When an idea in `01-projects/` warrants spec-level rigor, drop a `spec.md` in the project folder. The `_example-project/` (delete it after fork) shows the shape.

## What paraOS is not

- Not an Obsidian plugin. Markdown is the only contract.
- Not a CLI tool. There's nothing to install.
- Not multi-user. One vault, one owner.
- Not a sync layer. Use git, iCloud, Dropbox, syncthing, whatever you prefer.
- Not opinionated about tagging, naming, or journaling cadence. Those are your call.

## Status

v1 base template. Stable enough to fork. The constitution and frontmatter contract are not expected to change in v1.x.

## Updating paraOS

"Use this template" creates a fresh repo with no shared history, so there's no `git pull` from upstream. Updates are still clean, because paraOS separates **scaffolding** (upstream owns it) from **your content** (you own it):

- Scaffolding: `AGENTS.md`, `workflows/`, `_templates/`, `memory/constitution.md`, the folder `README.md`s, the shim files.
- Your content: everything inside `00-inbox/`, `01-projects/`, `02-areas/`, `03-resources/`, `04-archive/`.

To pull a newer version, sync the scaffolding and leave your buckets untouched:

```bash
# one-time: point at the template repo
git remote add upstream https://github.com/wetinkerco/para-os.git
git fetch upstream

# pull only the scaffolding you didn't personalize
git checkout upstream/main -- workflows/ _templates/ memory/constitution.md

# review, then re-apply your identity block if AGENTS.md changed
git diff --cached
$EDITOR AGENTS.md
git commit -m "chore: update paraOS scaffolding from upstream"
```

The only files that can conflict are the ones you edited: root `AGENTS.md` (your identity block) and any README you customized. Your notes never conflict — upstream never touches the PARA buckets. Check `CHANGELOG.md` before updating to see whether a release touches files you personalized.

## License

MIT. The vault's contents are yours; the template is free for anyone.

## Acknowledgments

- Tiago Forte for [PARA](https://fortelabs.com/blog/para/) and *Building a Second Brain*.
- The Linux Foundation [AGENTS.md](https://agents.md) working group.
- GitHub's [spec-kit](https://github.com/github/spec-kit) for the SDD reference implementation.
- James Croft's [obsidian-ai-second-brain](https://github.com/jamesmcroft/obsidian-ai-second-brain): the closest prior art. paraOS exists because we wanted the same idea without the Obsidian-plus-Claude lock-in.
