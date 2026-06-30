# Workflow: Distill

Extract the dense version of a long note, a topic folder, or a project. The output replaces the original or sits alongside it as the version you actually re-read.

## When to run

- A resource has grown to many notes and you want the synthesis.
- A finished project has long meeting notes you want condensed before archive.
- A reference document is too long to skim and you want the headline insights.
- The user says "distill this," "summarize the key points," "extract the insights from…"

## Inputs

- A target: a single note, a folder, a project, a topic.
- Optionally, a focus question ("what are the key claims about X?").

## Steps

1. **Confirm the target.** Print what you're about to distill: "Distilling `03-resources/spec-driven-development/notes/`. Found 8 notes." Ask the user to confirm or narrow.

2. **Read everything.** Read the target end to end. Don't skim. Note any direct quotes or numbers you'll want to preserve.

3. **Extract the structure.** What are the 3–7 claims, principles, or insights that recur across the source material? Write them as short sentences. Resist the urge to find more than the material supports.

4. **Write the distilled note.** Create `03-resources/[topic]/distilled.md` (or a similarly named file in the target folder). Use this shape:

   ```markdown
   ---
   title: "Distilled: {{topic}}"
   type: resource
   created: YYYY-MM-DD
   updated: YYYY-MM-DD
   status: active
   tags: [distilled, {{topic}}]
   related: ["[[source-note-1]]", "[[source-note-2]]"]
   ---

   # Distilled: {{topic}}

   The dense version. Read this; the source notes are background.

   ## Key claims

   1. **{{Claim.}}** {{One or two sentences of support.}}
   2. ...

   ## Best quotes

   > {{Verbatim quote with attribution.}}

   ## What I didn't include and why

   {{One paragraph. What got cut, why it didn't survive distillation.}}
   ```

5. **Cross-link.** Set `related:` in the distilled note to wikilink every source. In each source note, add a `related:` entry pointing to the distilled note. This keeps the graph navigable.

6. **Suggest archive moves.** If the source notes are now redundant (you'll only re-read the distilled version), suggest moving them to `04-archive/`. Don't move on your own; ask.

7. **Report.** One paragraph: where the distilled note lives, what it contains, what to do with the sources.

## Output

- A new note (typically `distilled.md`) capturing the dense version.
- Cross-links between the distilled note and its sources.
- A suggestion about source-note archive (the user decides).

## Failure modes

- **Source is too small to distill.** Tell the user: "Three notes isn't enough source to distill; distilling adds value at ten or more." Skip.
- **Source contradicts itself.** Surface the contradiction explicitly in a "Tensions" section instead of resolving on the user's behalf.
- **Focus question is too narrow.** If the user asked for a focused distillation that doesn't match the source breadth, tell them, and either narrow the source or broaden the question.

## What this is not

Distillation isn't summarization. A summary preserves the source's structure at lower resolution. Distillation preserves the *signal* at high resolution and discards the noise. Different goal, different output.
