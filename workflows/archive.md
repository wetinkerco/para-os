# Workflow: Archive

Move a completed (or abandoned) project to `04-archive/` cleanly. One-way.

## When to run

- The user says "this project is done," "we shipped it," "archive this."
- A project's deadline has passed and the user wants to close it out (won or lost).
- Weekly review identifies a dormant project the user wants to stop tracking.

## Inputs

- The project to archive: a folder under `01-projects/`.
- Optionally, a one-line retro the user wants captured before move.

## Steps

1. **Confirm the project.** Print: "Archiving `01-projects/[slug]/`. Goal was: [from README]. Status: [done | abandoned]?" Wait for confirmation.

2. **Ask for a one-line retro.** "What's the one thing worth remembering about this project?" Capture the answer at the bottom of the project README under a new heading:

   ```markdown
   ## Retro (closed YYYY-MM-DD)

   {{One line.}}
   ```

   Skip this step if the user declines or says nothing useful.

3. **Update frontmatter on the project README.** Set:
   - `type: archive`
   - `status: done` (or `abandoned` if the goal wasn't met)
   - `updated:` to today

   Don't strip `deadline:`, `owner:`, `created:`, `tags:`. They're history.

4. **Pick the archive year folder.** Use the current year, not the year the project started. Create `04-archive/YYYY/` if it doesn't exist (with a minimal README explaining "Projects archived in YYYY").

5. **Move the entire project folder** to `04-archive/YYYY/[slug]/`. Keep the folder name as-is. Don't add date prefixes; the year folder is enough.

6. **Update cross-references.** Run grep for `01-projects/[slug]` and `[[slug]]` in the rest of the vault. For each match, update the path to point at the new archive location, or leave a stub note in `01-projects/[slug]-stub.md` pointing to the archive. Stubs only when there are many incoming references.

7. **Report.** One paragraph: project archived to `04-archive/YYYY/[slug]/`, retro captured (or not), N cross-references updated.

## Output

- The project folder is gone from `01-projects/` and now lives at `04-archive/YYYY/[slug]/`.
- Frontmatter on the project README reflects archived status.
- Optional retro added.
- Cross-references updated.

## Failure modes

- **User changes their mind mid-archive.** Roll back: move the folder back, revert the frontmatter. Don't leave it half-moved.
- **Year folder doesn't exist.** Create it with a one-line README ("Projects archived in YYYY").
- **The project has open `tasks.md` items.** Surface them: "This project has 4 open tasks. Archive anyway?" If yes, leave them. The archive is a snapshot, not a tidy-up.

## What this is not

Archive isn't deletion. PARA's rule: never delete archived content. The only exception is sensitive content (credentials, personal data on others). Delete those, don't archive them.
