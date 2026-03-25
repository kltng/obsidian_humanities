---
tags:
  - meta
---

# How to Use This Vault 如何使用本 Vault

This vault is organized around a **5-layer curriculum** that progressively builds your skills in Obsidian and Codex CLI for humanities research. Each layer builds on the last, and all layers use the Sample Project on Late Ming Literati Networks as a shared reference point.

## The 5-Layer Curriculum 五層課程

### Layer 1 — Foundations 基礎
**[[01-Your-First-Note|Start here: Your First Note]]**

Learn the essentials of Obsidian: creating notes, using wikilinks, applying templates, and navigating the vault. No prior experience needed.

- Creating and organizing notes
- Wikilinks and backlinks
- Using the graph view
- Applying templates with `Ctrl/Cmd+T`

### Layer 2 — Research Workflow 研究工作流程
**[[01-Reading-Notes|Start here: Reading Notes]]**

Build a working research practice: managing bibliography, writing reading notes, and using Codex CLI as a research assistant to summarize and connect sources.

- Bibliography management
- Structured reading notes
- Codex CLI as a research assistant (summarizing, connecting ideas)
- Linking sources to people, places, and events

### Layer 3 — Structured Data 結構化資料
**[[01-Frontmatter-Design|Start here: Frontmatter Design]]**

Turn your notes into a queryable database using YAML frontmatter and Obsidian Bases. Use Codex CLI as a vault builder to batch-create entries from raw data.

- Designing frontmatter schemas
- Creating `.base` database views
- Geographic data and place entries
- Codex CLI as a vault builder

### Layer 4 — Analysis 分析
**[[01-Network-Visualization|Start here: Network Visualization]]**

Analyze patterns in your data using Canvas diagrams and Obsidian's graph view. Use Codex CLI as a data processor to extract structured information from texts.

- Canvas network diagrams
- Discovering patterns in linked data
- Extracting place names, dates, and people from texts
- Codex CLI as a data processor

### Layer 5 — Customization 客製化
**[[01-What-Are-MCP-Servers|Start here: What Are MCP Servers?]]**

Extend your vault with MCP servers, Codex CLI skills, and slash commands. Connect your vault to external databases like CBDB.

- Understanding MCP servers
- Installing and using Codex CLI skills
- Custom slash commands
- Connecting to external research databases

---

## The Sample Project 示例項目

The `Sample-Project/` folder contains a **complete research project** on Late Ming Literati Networks (晚明文人網絡). It demonstrates how all vault features work together in a real humanities research context.

Explore it to see:
- Fully filled-out People, Texts, Places, and Events entries
- A working `.base` database view
- Canvas network diagrams
- Reading notes linked to bibliography entries

Start with [[Qian-Qianyi]] for a representative example of a Person entry.

---

## Your Workspace 你的工作空間

The `My-Research/` folder is **your personal workspace**. It mirrors the Sample Project structure with empty folders ready for your own project:

```
My-Research/
├── People/
├── Texts/
├── Places/
├── Events/
├── Bibliography/
├── Reading-Notes/
└── Canvas/
```

Work in `My-Research/` as you progress through the curriculum layers.

---

## Templates 模板

The `Templates/` folder contains ready-to-use templates for every note type:

| Template | Use for |
|----------|---------|
| `Person.md` | Historical figures, biographical entries |
| `Text.md` | Primary sources, monographs |
| `Place.md` | Geographic locations with coordinates |
| `Event.md` | Dated historical events |
| `Bibliography.md` | Bibliographic references |
| `Reading-Note.md` | Structured notes on sources |

**To use a template:** Open the command palette with `Ctrl/Cmd+P`, type "Templates: Insert template", and select the template you want. Or press `Ctrl/Cmd+T` if you have a hotkey configured.

---

> [!example] A Typical Learning Path
> 1. **Day 1** — Read [[Welcome]] and this guide. Open the Sample Project. Browse [[Qian-Qianyi]] and one or two other entries.
> 2. **Week 1** — Work through Layer 1 ([[01-Your-First-Note]]). Create your first 3 notes in `My-Research/` using templates.
> 3. **Week 2** — Start Layer 2 ([[01-Reading-Notes]]). Add a bibliography entry and a reading note for a source you're working with.
> 4. **Week 3+** — Progress through Layers 3–5 as your research project develops.

> [!tip] You don't need to follow the layers in order
> If you already know Obsidian basics, jump to Layer 3 or 4. Use the layers as reference material, not a strict sequence.
