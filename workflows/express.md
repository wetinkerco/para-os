# Workflow: Express

Turn distilled knowledge from the vault into external output: a post, an email, a deck, a talk, a piece of code.

## When to run

- The user says "draft a post from…", "I need to write…", "turn my notes on X into a Y."
- A project's spec or notes are mature enough to ship something based on them.
- The user is sitting in front of a blinking cursor and has a vault full of relevant material.

## Inputs

- A target output (post, email, talk, code, deck, doc).
- A target audience.
- A scope: which notes, projects, or resources are in play.

## Steps

1. **Get the brief.** Confirm three things before drafting:
   - **Output format.** Blog post? Slack message? Conference talk? Pull request description? Each has a different shape.
   - **Audience.** Internal team? External strangers? A specific person?
   - **Source material.** Which folders or notes should ground the draft?

   If any of these are unclear, ask. Don't draft into a vacuum.

2. **Gather sources.** Read the relevant material in the vault. Prefer distilled notes (`distilled.md`) over raw sources when both exist. Build a one-paragraph mental model of what the user actually has to say.

3. **Pick a shape.** The shape comes from the output format and the audience, not from a template. A blog post for the user's newsletter probably leads with a personal experience; a PR description leads with the problem; a talk leads with a hook. Decide before drafting.

4. **Draft.** Write the first pass. Use the user's own language where the vault has it. Don't fill in claims the source notes don't support. If you need to assert something the vault doesn't, flag it explicitly: "[needs source]."

5. **Show your work.** Surface which notes you pulled from. If the output is long-form, include a section at the bottom: "Sources from your vault." Lets the user verify.

6. **Hand back.** Output the draft inline (for short outputs) or as a new file (for long ones). Long outputs go in the relevant project folder: `01-projects/[project]/drafts/[slug].md`.

## Output

A first-pass draft, grounded in the vault, with sources surfaced. The user edits from here.

## Failure modes

- **No relevant source material.** Don't make it up. Tell the user: "I don't see notes that ground a post on X. Want to capture some first?"
- **User wants you to write in their voice.** Use samples from the vault as voice reference. Don't impersonate; produce a draft the user can rewrite in their voice.
- **The output format is a code file.** Treat the source notes as a spec. Same workflow.

## What this is not

Express isn't ghostwriting. The vault is yours; the words are yours. The agent's job is to assemble a draft from material you already wrote and surface the gaps. The final version is your call.
