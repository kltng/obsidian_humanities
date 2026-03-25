# Codex CLI as Research Assistant

Codex CLI is an AI coding and reasoning assistant that runs alongside your vault. In Layer 2, you use it as a research assistant: asking it to summarize reading notes, surface connections across entries, and locate notes by keyword or concept. This tutorial introduces practical prompts for your research workflow.

## What Codex CLI Can Do

Codex CLI reads the files in your vault and reasons over their content. It is most useful for:

- **Summarizing** a long reading note into its core arguments
- **Finding connections** between people, texts, and ideas across multiple notes
- **Searching** for a term, phrase, or Chinese character that appears in your notes
- **Comparing** two or more reading notes to surface overlapping themes

Codex CLI does not have independent knowledge of historical sources. It works with what is in your vault. The richer and better-linked your notes, the more useful its responses will be.

## Example Prompts to Try

Open Codex CLI and try the following prompts against your vault:

**Summarizing a reading note:**
> "Summarize the key arguments in [[Reading-Chang-Late-Ming-Poet]]"

**Finding connections between people:**
> "What connections exist between [[Qian-Qianyi]] and [[Chen-Zilong]] based on the notes in this vault?"

**Searching by term:**
> "Find all notes that mention 復社"

**Comparing reading notes:**
> "Compare the reading notes on Brook and Wakeman — what themes overlap?"

Each of these prompts gives Codex CLI a concrete, bounded task. Notice that they use wikilinks to point to specific vault entries — this helps Codex CLI locate the relevant files quickly.

## Tips for Better Prompts

- **Be specific about scope.** "In the notes under `Sample-Project/Reading-Notes/`" narrows the search and reduces irrelevant output.
- **Ask for citations.** Add "cite the note and section where you found this" to prompts that ask for connections or summaries.
- **Iterate.** If the first response is too broad, follow up: "Focus only on their shared involvement in the Restoration movement."

## Verifying AI Output

> [!warning] Always Verify Against Your Sources
> Codex CLI synthesizes what is written in your vault notes, but notes can contain errors, oversimplifications, or gaps. Before using any AI-generated summary or connection in your own writing, trace the claim back to the original source. If Codex CLI says that [[Qian-Qianyi]] and [[Chen-Zilong]] collaborated on a specific anthology, confirm this in [[Reading-Chang-Late-Ming-Poet]] or in the primary source itself — not just in the AI's response.

This verification habit is not about distrust of the tool. It is the same critical practice you apply to any secondary source: follow the footnote.

## Growing Into Codex CLI

In Layer 2, you are using Codex CLI for reading and synthesis tasks. Later layers introduce more powerful uses:

- **Layer 3** — asking Codex CLI to help structure an argument or outline a section
- **Layer 4** — using Codex CLI to generate Dataview queries and visualize your research network
- **Layer 5** — scripting repetitive tasks such as bulk tag updates or citation formatting

For now, practice the four example prompts above with your own notes, and experiment with variations. The goal is to develop fluency with how Codex CLI reads and responds to vault content.
