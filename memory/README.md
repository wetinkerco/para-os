# memory/

Long-lived state for paraOS. Currently one file:

- `constitution.md`: the seven articles. Read once, then rely on it.

This folder takes its name from GitHub Spec Kit, which places immutable principles under `memory/`. paraOS adopts the convention so forkers familiar with Spec Kit feel at home.

Don't add files here lightly. Anything that lives in `memory/` is supposed to outlast individual projects and survive material rewrites of the system. If a piece of state is project-scoped, it belongs in the project folder. If it's session-scoped, it doesn't belong in the repo at all.
