# docs/specs/: paraOS development meta

This folder holds documentation about **building paraOS itself**: scoping plans, research notes, design records, anything that justifies *why* the base template looks the way it does.

It lives **only on the `develop` branch**. The `main` branch — the one "Use this template" copies and forkers clone — never contains it, so forks stay clean with no deletion step. See [`maintaining.md`](maintaining.md) for the branch model.

## What lives here

- `scoping-plan.md` is the conversation and decisions that produced `specs/001-foundation/`. The narrative version of the SDD artifacts.
- `maintaining.md` is the maintainer guide: branches, sync flow, releases.
- (Future) Research notes, alternative-designs-we-rejected, post-mortems on paraOS itself.

## Why it's checked in (not just in someone's notes app)

paraOS is open source. Anyone reading the `develop` branch deserves to see why the decisions were made, not just what they are. The SDD artifacts at `specs/001-foundation/` are the formal output; this folder is the working narrative.
