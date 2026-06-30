# Workflow: Capture

Drop a thought, link, or task into `00-inbox/` for later triage.

## When to run

- The user says "capture this," "save this," "remember this," "note that…"
- The user shares a URL, a quote, a half-formed idea without telling you where it belongs.
- You're mid-conversation and a tangent surfaces that's worth keeping but isn't this task.

## Inputs

- The content to capture (text the user wrote or pasted).
- Optionally, a hint about context (what the user was working on).

## Steps

1. **Pick a slug.** Three to five words, lowercase, hyphen-separated. Examples: `learn-rust-q3`, `idea-product-feedback-loop`, `link-spec-kit-launch`.

2. **Pick a filename.** Use `YYYY-MM-DD-[slug].md`. Date is today.

3. **Create the file at `00-inbox/[filename].md`** using `_templates/capture.md`. Fill in:
   - `title:` as a human-readable label
   - `created:` and `updated:` as today
   - `type: capture`
   - `status: active`
   - `tags: []` (or one or two if obvious)

4. **Write the content.** One paragraph minimum. Don't over-format. If the user gave a URL, save it with one or two sentences of context.

5. **If the user hinted at destination** (e.g., "this is for the Q3 launch project"), add it to the "Maybe links to" section, but **don't move the file**. Triage decides placement.

6. **Tell the user where the capture landed.** One sentence: "Saved to `00-inbox/2026-05-15-learn-rust-q3.md`."

## Output

A single new file in `00-inbox/` with valid frontmatter and the user's content. The inbox grows by one.

## Failure modes

- **No content to capture.** Ask the user what they want to save. Don't invent.
- **Slug collision** (file with that name already exists today). Append `-2`, `-3`, etc. Don't overwrite.
- **The user clearly knows the destination.** Push back gently: "This sounds like it belongs in `01-projects/q3-launch/`. Want me to put it there directly, or in the inbox first?"

## What this is not

This workflow is not classification. The capture is deliberately unclassified. Triage is what reads it later and decides. Resist the urge to short-circuit by guessing placement.
