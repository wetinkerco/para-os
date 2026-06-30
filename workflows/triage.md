# Workflow: Triage

Drain the inbox into PARA.

## When to run

- The user says "process my inbox," "triage," "sort my notes."
- The inbox has more than five items and is starting to feel like a graveyard.
- It's part of the weekly review.

## Inputs

- The contents of `00-inbox/`.
- The flowchart from root `AGENTS.md`:

```
Will this help close a project with a deadline?  → 01-projects/
Will this uphold an ongoing responsibility?      → 02-areas/
Is this reference material I'd want later?       → 03-resources/
Is it really worth keeping?                      → 04-archive/ or delete
```

## Steps

1. **List the inbox.** Read every file in `00-inbox/`. Build a short list: filename, one-sentence summary.

2. **Classify each note.** Apply the flowchart. For each note, decide one of:
   - **Project.** Needs a deadline. Identify which project (existing or new).
   - **Area.** Needs an ongoing area. Identify which one.
   - **Resource.** Needs a topic folder. Identify which.
   - **Archive.** Was actionable once, no longer is.
   - **Delete.** Not worth keeping.
   - **Leave.** Resists classification. Tag `needs-human`, leave in inbox.

3. **Confirm placements with the user.** Print the proposed move list:

   ```
   - 00-inbox/2026-05-14-rust-book-link.md → 03-resources/rust/notes/
   - 00-inbox/2026-05-15-q3-launch-idea.md → 01-projects/q3-launch/notes/
   - 00-inbox/2026-05-13-old-typo.md → delete
   ```

   Ask: "Apply all of these, or want changes?" Don't move before approval.

4. **Apply the moves.** For each approved move:
   a. Update the note's frontmatter:
      - `type:` → new type (`project` | `area` | `resource` | `archive`)
      - `status:` → `active` (or `done` for archives)
      - `updated:` → today
   b. If moving into a new project that doesn't exist, scaffold it via `workflows/plan-project.md` first (ask the user for deadline if not in the capture).
   c. Move the file.

5. **Report.** One paragraph: how many notes moved, where, how many left in inbox.

## Output

- An empty (or near-empty) inbox.
- New or updated notes in the right PARA folders.
- A short report to the user.

## Failure modes

- **Note resists classification.** Add tag `needs-human`, leave in inbox, flag it in the report.
- **Note implies a project but has no deadline.** Suggest the user add one, or place it in `02-areas/` as ongoing.
- **The user disagrees with a placement.** Move per the user's instruction; don't re-litigate.

## What this is not

Triage isn't a creative act. You're applying the flowchart, not redesigning the user's life. Resist the urge to consolidate, reframe, or "improve" notes during triage. That's `distill.md`'s job.
