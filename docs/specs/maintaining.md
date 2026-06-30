# Maintaining paraOS: branches & releases

paraOS ships as a GitHub template. Two branches keep the *building of paraOS* separate from the *product forkers receive*.

## Branches

- `main` — the product. What "Use this template" copies, what `git clone` checks out, what the repo landing page shows. Fork-clean: no `docs/specs/`. This is the default branch.
- `develop` — `main` plus `docs/specs/` (scoping narrative, research, this guide). Where the "why" of paraOS lives.

The only tree difference between them is `docs/specs/`.

## The one rule

**Never commit `docs/specs/` to `main`.** That single invariant is what lets `main → develop` merges keep the dev-meta intact instead of deleting it. Because `docs/specs/` was never in `main`'s history, the merge base never has it, so a merge from `main` never carries a deletion onto `develop`.

## Product changes (workflows, templates, AGENTS.md, constitution, READMEs)

1. Branch off `main`, make the change, PR into `main`.
2. Sync develop: `git checkout develop && git merge main && git push`

`docs/specs/` survives the merge because it only ever existed on `develop`.

## Meta changes (scoping notes, research, this guide)

Commit them on `develop` only. They never reach `main`, so forks never see them. Don't merge `develop → main`.

## Releasing a version

1. Land the product change on `main`.
2. Update `CHANGELOG.md` on `main` — forkers read it to decide whether an update touches files they personalized.
3. Tag on `main`: `git tag v1.x.0 && git push --tags`
4. `git checkout develop && git merge main` to carry the release into develop.

## Why no script

No `install.sh`, no GitHub Actions cleanup workflow. Article I (agent-agnostic) and Article VI (workflows are markdown) forbid shipping runtime to forks. The branch split does the cleanup at distribution time, not at the forker's expense.
