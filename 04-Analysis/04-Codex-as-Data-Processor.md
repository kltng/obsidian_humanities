# Codex CLI as Data Processor

So far you have used Codex CLI as a writing assistant — a tool for drafting notes and suggesting links. But Codex CLI can also act as a data processor: reading across many vault entries, identifying patterns, generating structured outputs, and building new content from existing data. This tutorial introduces that capability through a set of concrete prompts.

## What "Data Processor" Means

When you ask Codex CLI to read your vault and produce a structured output — a canvas, a timeline, a summary note — it is performing a form of computational analysis on your data. The difference from a conventional script is that you give instructions in plain language, and the output arrives in a format you can immediately use in Obsidian.

> [!warning] Always Verify AI-Generated Analysis
> Codex CLI processes your notes quickly, but it can misread frontmatter, miss entries, or draw plausible-sounding connections that do not hold up under scrutiny. Treat every AI-generated output as a draft for your review, not a finished result. Check claims against your source material before relying on them in your research.

## Useful Slash Commands and Prompts

### Generate a Canvas

Type `/json-canvas` in Codex CLI and follow with a description of what you want:

> `/json-canvas` Generate a canvas showing all People entries and their `native_place` connections. Group people from the same province together.

Codex CLI will produce a `.canvas`-format JSON file. Save it to `Sample-Project/Canvas/` and open it in Obsidian to review the result. Correct any misplaced nodes or wrong edges before using the diagram in your analysis.

### Extract Names from a Text

> Read [[Fushe-Manifesto]] and extract all person names mentioned in the body of the note. For each name, check whether a People entry already exists in `Sample-Project/People/`. List any names that do not have an entry yet, and create a minimal stub note for each one using the Person template.

This prompt combines reading, cross-referencing, and writing. Review each stub Codex CLI creates: confirm the name is spelled correctly, the dates are plausible, and the stub is linked back to [[Fushe-Manifesto]].

### Build a Timeline and Identify Gaps

> Read all entries in `Sample-Project/Events/` and build a chronological timeline from earliest to latest. Then identify gaps: which periods have no events recorded? Pay particular attention to the interval between 1630 and 1638 — what was happening in late Ming intellectual and political life that this vault does not yet capture?

The gap analysis is as important as the timeline itself. Gaps reveal the limits of your current dataset and point toward future research.

### Analyze Role Distribution

> Read all entries in `Sample-Project/People/` and count the values in the `roles` frontmatter field. Produce a summary showing how many people hold each role (poet, official, publisher, merchant, etc.). Then create a new note in `My-Research/` titled `Roles-Distribution-Summary` with the counts and a brief paragraph interpreting what the distribution suggests about the social composition of late Ming literary networks.

Review the counts against [[People-Database]] before accepting them — Codex CLI may count multi-value fields differently than you expect.

## A Workflow for AI-Assisted Analysis

1. **Draft the prompt** — be specific about which notes to read, what to count or extract, and what format you want the output in.
2. **Run the prompt** and save the output to a clearly named draft note or file.
3. **Verify** — open the source entries and check at least a sample of the claims or counts.
4. **Revise** — correct errors, add context, and integrate the verified output into your research.

> [!tip] Iterative Prompting
> If the first output is not quite right, refine the prompt rather than starting over. Add constraints ("only include people who are tagged `#Fushe`") or ask for a different format ("present this as a markdown table instead of a list").
