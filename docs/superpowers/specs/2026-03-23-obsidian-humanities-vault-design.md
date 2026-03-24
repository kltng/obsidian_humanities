# Obsidian Humanities Vault — Design Spec

## Overview

A cookie-cutter Obsidian vault template that teaches humanities students (undergraduate and graduate, mixed levels) how to use Obsidian and OpenCode as tools for managing research data. The vault follows a layered curriculum approach, threading a sample research project through progressive levels of complexity.

## Target Audience

- Undergraduate and graduate humanities students
- Mixed disciplines: history, literature, philosophy, art history, digital humanities
- No assumption of prior Obsidian or OpenCode experience
- External links provided for installation; vault focuses on usage

## Learning Format

Hybrid approach:
- Embedded tutorials (read and follow along)
- A sample research project to explore and imitate (Late Ming Literati Networks)
- Empty templates and parallel workspace for students' own research

## Sample Research Project: Late Ming Literati Networks (16th–17th century)

The intellectual and social networks of late Ming scholars, officials, publishers, and artists. Chosen because it naturally supports all data types and appeals across humanities disciplines.

### People (~25–30 entries)
- Core figures: 錢謙益, 柳如是, 陳子龍, 夏完淳, 張溥, 陳繼儒, 董其昌, 李贄
- Mix of: officials, poets, painters, publishers, women writers, monks
- Frontmatter: name, name_zh, courtesy_name, art_name, birth, death, native_place, roles, jinshi_year

### Texts (~30–40 entries)
- Poetry, letters, prefaces, gazetteer excerpts, examination essays
- Mix of transcribed excerpts and bibliographic references
- Frontmatter: title, title_zh, author (wikilink), date, genre, source_collection, language

### Places (~10–15 entries)
- Jiangnan core: 南京, 蘇州, 松江, 常熟, 杭州
- Capital: 北京
- Other: 福建, 雲南 (for exile/travel)
- Frontmatter: name, name_zh, coordinates, province, significance

### Events (~15–20 entries)
- Literary society meetings (復社, 幾社)
- Key examinations
- Political events (東林黨, Ming-Qing transition)
- Publication dates of major works
- Frontmatter: name, name_zh, date, location, participants, type

### Bibliography (~15–20 entries)
- Modern scholarship (e.g., Kang-i Sun Chang, Timothy Brook)
- Primary source collections
- Frontmatter: title, author, year, publisher, type (primary/secondary), tags

All data in both Chinese and English where applicable.

### Content Creation Strategy

The sample data will be created in phases:
- **Phase 1 (core)**: ~5–8 entries per type, hand-authored for quality and accuracy. These serve as exemplars.
- **Phase 2 (expansion)**: Remaining entries generated via OpenCode using CBDB and scholarly sources, then reviewed for accuracy.
- This phased approach lets us ship a usable vault quickly while building toward the full dataset.

## Vault Folder Structure

```
obsidian_humanities/
├── .obsidian/               # Pre-configured settings, theme, plugins
├── .claude/                 # OpenCode skill configuration
├── 00-Start-Here/
│   ├── Welcome.md
│   ├── How-to-Use-This-Vault.md
│   └── OpenCode-Guide.md
├── 01-Foundations/
│   ├── 01-Your-First-Note.md
│   ├── 02-Linking-Notes.md
│   ├── 03-Tags-and-Frontmatter.md
│   ├── 04-Explore-the-Sample-Project.md
│   └── Exercises/
├── 02-Research-Workflow/
├── 03-Structured-Data/
├── 04-Analysis/
├── 05-Customization/
├── Sample-Project/
│   ├── Texts/               # Primary source transcriptions and excerpts
│   ├── People/
│   ├── Places/
│   ├── Events/              # Timeline events, meetings, political events
│   ├── Bibliography/
│   ├── Reading-Notes/       # Annotated reading notes on sources
│   └── Canvas/
├── My-Research/
│   ├── Texts/
│   ├── People/
│   ├── Places/
│   ├── Events/
│   ├── Bibliography/
│   ├── Reading-Notes/
│   └── Canvas/
├── Templates/
└── docs/                    # Design specs (not part of vault content)
```

## Layer Curriculum

### Layer 1 — Foundations (`01-Foundations/`)
- **Tutorials**: What is a note, wikilinks, tags, frontmatter properties
- **Exercises**: Explore the Sample Project, follow links between people/texts/places
- **OpenCode role**: None — pure Obsidian orientation

### Layer 2 — Research Workflow (`02-Research-Workflow/`)
- **Tutorials**: Reading notes workflow, bibliography management, source annotation, using templates
- **Exercises**: Add a new reading note from a provided text, link it to existing people and places
- **OpenCode role**: Research assistant — summarize sources, find connections, suggest related entries

### Layer 3 — Structured Data (`03-Structured-Data/`)
- **Tutorials**: Frontmatter design for prosopography, using Bases (`.base` files that define filtered/sorted database views over notes with frontmatter properties) for database views, geographic data, timeline construction
- **Exercises**: Create a person entry using template, build a Base view filtering officials by jinshi year, create a timeline of 復社 activities
- **OpenCode role**: Vault builder — generate templates, create Base views, batch-create notes from structured data

### Layer 4 — Analysis (`04-Analysis/`)
- **Tutorials**: Network visualization with Canvas, pattern discovery across notes, text analysis of poetry/letters
- **Exercises**: Build a Canvas mapping 錢謙益's social network, extract place names from a gazetteer excerpt, compare poetic themes across authors
- **OpenCode role**: Data processing — entity extraction, batch transformation, generating Canvas files from relationship data

### Layer 5 — Customization (`05-Customization/`)
- **Tutorials**: What are MCP servers, what are Skills, how slash commands give OpenCode specialized knowledge
- **Hands-on**:
  - Installing skills from repos (e.g., `skill-router`)
  - Using `/obsidian-bases` to generate Base views via OpenCode
  - Using `/obsidian-cli` to control Obsidian from the terminal
  - Using `/json-canvas` to generate relationship diagrams
  - Configuring MCP servers (e.g., connecting to CBDB, Zotero, web search)
- **Exercises**: Install a new skill, use a slash command to build something in My-Research/ workspace

## Templates

| Template | Key Frontmatter Fields |
|----------|----------------------|
| Person | name, name_zh, courtesy_name, art_name, birth, death, native_place, roles, jinshi_year |
| Text | title, title_zh, author (wikilink), date, genre, source_collection, language |
| Place | name, name_zh, coordinates, province, significance |
| Event | name, name_zh, date, location, participants, type |
| Bibliography | title, author, year, publisher, type (primary/secondary), tags |
| Reading Note | source (wikilink), date_read, key_points, questions, related |

## Pre-configured `.obsidian/`

- **Theme**: Minimal (by kepano)
- **Core plugins enabled**: Templates, Backlinks, Graph view, Outgoing links, Tags, Bases
- **Core plugins disabled**: Daily notes
- **Community plugins recommended** (linked, not auto-installed): Calendar, Map View. Recommendations surfaced in `05-Customization/` as an exercise for students to install and configure themselves.
- **Settings**: Template folder set to `Templates/`

## OpenCode Integration

### `00-Start-Here/OpenCode-Guide.md`
Quick reference for slash commands in the context of this vault:
- `/obsidian-markdown` — Obsidian-flavored Markdown syntax
- `/obsidian-bases` — Create and edit Base database views
- `/obsidian-cli` — Control Obsidian from the terminal
- `/json-canvas` — Create and edit Canvas diagrams
- `/defuddle` — Extract clean Markdown from web pages

### Skills installed via `.claude/settings.local.json`
All five kepano/obsidian-skills are pre-configured:
1. `obsidian-markdown` — Obsidian-flavored Markdown syntax (wikilinks, callouts, embeds, properties)
2. `obsidian-bases` — Create/edit `.base` database view files
3. `obsidian-cli` — Control running Obsidian instance via `obsidian` CLI
4. `json-canvas` — Create/edit `.canvas` visual diagram files
5. `defuddle` — Extract clean Markdown from web pages via `defuddle` CLI

## Design Decisions

1. **Layered over modular**: Progressive layers ensure students build skills sequentially; the sample project provides narrative continuity across layers.
2. **Late Ming Literati Networks**: Rich enough to demonstrate all data types (people, texts, places, events, networks), with deep CBDB coverage and cross-disciplinary appeal.
3. **Bilingual data**: Chinese and English throughout, modeling real multilingual research workflows.
4. **Bases over Dataview**: Bases is the native Obsidian solution; avoids dependency on community plugins for core functionality.
5. **Minimal theme**: Clean, good CJK typography, maintained by Obsidian's CEO.
6. **External setup links**: Keeps the vault focused on content and workflow rather than installation troubleshooting.
7. **Layer 5 for MCP/Skills**: Teaches students to extend their own tooling — transforms them from users to tool builders.
