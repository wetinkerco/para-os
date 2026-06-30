# workflows/

Named operations agents and humans run when working in the vault. Each workflow is a numbered-step markdown playbook.

When the user says "run the weekly review," "process my inbox," "archive this project," they're naming a workflow. The agent finds the matching file here and follows it.

## Index

| Workflow | When to run |
|---|---|
| [capture.md](capture.md) | A thought, link, or task you want to save without classifying it now. |
| [triage.md](triage.md) | The inbox has accumulated; sort everything into PARA. |
| [plan-project.md](plan-project.md) | An idea is ready to become a project (has a goal, has a deadline). |
| [weekly-review.md](weekly-review.md) | The weekly Forte-style review across inbox, projects, areas, archive. |
| [distill.md](distill.md) | A resource or project folder has too many long notes; extract the dense version. |
| [express.md](express.md) | Turn distilled knowledge into output: post, talk, code, deck. |
| [archive.md](archive.md) | A project is done (or abandoned); move it to `04-archive/`. |

## The CODE mental model

Tiago Forte's CODE workflow (Capture, Organize, Distill, Express) maps to these files but doesn't name them. paraOS uses action-named workflows because file names should describe what you do, not which phase you're in.

| CODE phase | Workflow file |
|---|---|
| **Capture** | `capture.md` |
| **Organize** | `triage.md` |
| **Distill** | `distill.md` |
| **Express** | `express.md` |

Three workflows don't map to a CODE phase. They're operational, not creative:

- `plan-project.md` for scaffolding a project folder
- `weekly-review.md` for the recurring review
- `archive.md` for closure

Both views are correct. CODE is the way knowledge flows through paraOS over time. The workflow files are the operations that move it.

## Writing a new workflow

If you find yourself doing the same kind of work three times, it's a workflow. Add a new file here with this shape:

```
# Workflow: [Name]

One-line description.

## When to run

Two or three concrete situations.

## Inputs

What state the workflow expects.

## Steps

1. ...
2. ...

## Output

What the user sees when it's done.

## Failure modes

What to do when a step can't be completed.
```

Steps are imperative, addressed to the agent. No `if you're using Claude Code…` branches. No shell scripts.
