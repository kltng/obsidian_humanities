# Obsidian Humanities Vault — Codex CLI Instructions

You are working inside an Obsidian vault designed for humanities research. This vault uses structured Markdown notes with YAML frontmatter, wikilinks, and Obsidian-specific features.

## Vault Structure

- `Sample-Project/` — Complete example project on Late Ming Literati Networks
- `My-Research/` — User's personal research workspace
- `Templates/` — Note templates (Person, Text, Place, Event, Bibliography, Reading-Note)
- `00-Start-Here/` through `05-Customization/` — Tutorial layers

## Key Conventions

- All notes use YAML frontmatter with typed fields (`name`, `name_zh`, `born`, `died`, `roles`, `tags`, etc.)
- Link between notes using `[[wikilinks]]`, not Markdown links
- Use Obsidian callout syntax: `> [!type]` (tip, warning, example, note, summary, question)
- Place coordinates as YAML lists: `coordinates: [lat, lng]`
- Templates are in `Templates/` — always use them when creating new entries
- Tags go in frontmatter `tags:` field, not inline

## Skills Available

Skills are installed in `.agents/skills/`. Use the corresponding slash commands:

- `/obsidian-markdown` — Obsidian-flavored Markdown syntax
- `/obsidian-bases` — Create and edit `.base` database views
- `/obsidian-cli` — Vault operations from the command line
- `/json-canvas` — Create `.canvas` relationship diagrams
- `/defuddle` — Extract clean content from web pages

## Important

- Always verify AI-generated historical content against primary sources
- Preserve existing wikilinks and frontmatter when editing notes
- Use the Person, Text, Place, Event templates for consistency
- Chinese characters should appear alongside romanized names (e.g., `name_zh: 錢謙益`)
