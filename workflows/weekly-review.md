# Workflow: Weekly review

Forte-style review across inbox, projects, areas, and archive. The single most important workflow.

## When to run

- Once a week. Sunday or Monday morning are typical, but pick a slot and hold it.
- When the user says "weekly review," "Sunday review," "let's check in on everything."

## Inputs

- The current state of `00-inbox/`, `01-projects/`, `02-areas/`, `04-archive/`.
- The previous weekly review under `02-areas/journal/weekly/` (for continuity).

## Steps

1. **Open the previous weekly review** (if any). Note any "Next week" items from it. Carry forward what wasn't done.

2. **Triage the inbox.** Run `workflows/triage.md` end-to-end. The weekly review starts with an empty (or near-empty) inbox.

3. **Walk each active project.** For every folder under `01-projects/`:
   - Read its README.
   - Check `tasks.md` for done/open items.
   - Decide its weekly status: **on track**, **slipping**, **blocked**, **done** (run archive workflow), or **needs reshape** (deadline moved, scope changed).
   - If the project hasn't been touched in the last two weeks, flag it for the user. Dormant projects belong in areas or archive.

4. **Walk each area.** For every folder under `02-areas/`:
   - Read its README's standard.
   - Ask the user: did you hold this standard? If no, decide whether to (a) recommit, (b) lower the standard, or (c) accept the slip without changing the standard.
   - If an area's standard has slipped two consecutive weeks, suggest escalating to a project ("Reset [standard] by [date]").

5. **Scan recent resources.** List notes added to `03-resources/` this week. Flag any that warrant `workflows/distill.md`: too long, too many points, deserves a denser version.

6. **Review the archive.** Note projects archived this week. No action required; this is just for the record.

7. **Write the weekly review note.** Create `02-areas/journal/weekly/YYYY-W##.md` from `_templates/weekly-review.md`. Fill it with what you found in steps 1–6.

8. **Set up next week.** End the review note with a "Next week" section. Three to five items. These get carried forward in the next review.

9. **Report.** Tell the user the review is done, the file path, and any items they should look at before next week.

## Output

- An empty inbox.
- Updated project statuses.
- A new weekly review note at `02-areas/journal/weekly/YYYY-W##.md`.
- A short report to the user.

## Failure modes

- **User is short on time.** Offer the abbreviated version: triage + project status only. Skip areas and resources, note the skip in the review file.
- **User disagrees with a status call.** Use their call. The review is the user's view of their week.
- **Many slipping projects.** Don't lecture. Surface the count, ask which one matters most this week.

## What this is not

Weekly review isn't a punishment. The point isn't to feel bad about what didn't get done. It's to update your view of what's true and decide what to do next.
