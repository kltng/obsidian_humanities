---
tags:
  - meta
  - codex
---

# Codex CLI Guide — Slash Commands for This Vault

Codex CLI is an AI coding agent from OpenAI that can help you build and manage your Obsidian vault. It uses **slash commands** to activate specialized skills.

## Available Slash Commands

### `/obsidian-markdown`
Teaches Codex about Obsidian-flavored Markdown syntax — wikilinks, callouts, embeds, frontmatter.

> [!example] Try it
> Open Codex CLI and type `/obsidian-markdown`, then ask:
> "Create a new note about the Ming examination system with callouts and wikilinks to existing People entries"

### `/obsidian-bases`
Teaches Codex to create and edit `.base` database views.

> [!example] Try it
> Type `/obsidian-bases`, then ask:
> "Create a Base view showing all People born before 1600, sorted by birth year"

### `/obsidian-cli`
Teaches Codex to control Obsidian from the terminal.

> [!example] Try it
> Type `/obsidian-cli`, then ask:
> "Search my vault for all notes mentioning 復社"

### `/json-canvas`
Teaches Codex to create and edit Canvas diagram files.

> [!example] Try it
> Type `/json-canvas`, then ask:
> "Create a canvas showing the relationship between Chen Zilong and his students"

### `/defuddle`
Teaches Codex to extract clean Markdown from web pages.

> [!example] Try it
> Type `/defuddle`, then ask:
> "Extract the content from [a scholarly article URL] and save it as a reading note"

## When to Use Codex CLI

| Layer | Codex CLI Role | Example |
|-------|--------------|---------|
| Layer 2 | Research Assistant | "Summarize the connections between these two figures" |
| Layer 3 | Vault Builder | "Create 5 new Person entries from this data" |
| Layer 4 | Data Processor | "Extract all place names from this text and create Place entries" |
| Layer 5 | Tool Customizer | "Install the CBDB skill and query it for Song dynasty officials" |

> [!warning] Codex CLI is a tool, not an oracle
> Always verify AI-generated content against primary sources and scholarly references. Codex CLI can help you organize and process data, but the scholarly judgment is yours.
