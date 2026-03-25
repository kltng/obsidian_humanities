# What Are Skills?

> [!tip] Layer 5 — Customization
> Skills are one of the most powerful ways to shape how your AI assistant works. They let you encode specialized expertise directly into the agent's workflow.

## The Core Idea

A **Skill** is a structured knowledge document — a `SKILL.md` file — that teaches an AI agent how to perform a specific, well-defined task. When you invoke a skill via a slash command, the document is loaded into the AI's context, and it follows the instructions encoded there.

You can think of a skill as a detailed job briefing: instead of explaining your requirements from scratch every time, you write them once in a SKILL.md file and invoke that expertise on demand.

## How Skills Work

1. A SKILL.md file lives in a designated skills folder (typically `.agents/skills/` in your project, or `~/.agents/skills/` for user-level skills).
2. Each file describes a task — its purpose, the steps the AI should follow, the output format expected, and any relevant conventions.
3. When you type a slash command such as `/obsidian-markdown`, the skill router matches the command to the correct SKILL.md and loads it into context.
4. The AI then acts as if it already knows the conventions, formats, and procedures for that task.

This means you do not have to repeat yourself. The skill carries the institutional knowledge.

## Skills vs. MCP Servers — What Is the Difference?

These two extension mechanisms are complementary, not interchangeable.

| | Skills | MCP Servers |
|---|---|---|
| **What they provide** | Specialized knowledge and procedures | Access to external tools and data |
| **Analogy** | A training manual | A new instrument in the lab |
| **Lives in** | A SKILL.md file | A running server process |
| **Invoked by** | Slash command | AI tool-call during a task |

A skill tells the AI *how* to format a JSON Canvas file. An MCP server lets the AI *fetch* data from a live database to put into that file.

## Browsing Available Skills

You can always discover what skills are available by typing:

```
/skill-router
```

The skill router is itself a skill that lists all installed skills and explains when to use each one. If you are not sure which slash command to reach for, start here.

## The 5 Obsidian Skills in This Vault

This teaching vault comes with five skills pre-installed, each targeting a specific Obsidian capability:

| Slash Command | What It Teaches the AI |
|---|---|
| `/obsidian-markdown` | Obsidian-flavored Markdown — callouts, embeds, wikilinks, and frontmatter |
| `/obsidian-bases` | Obsidian Bases — creating and querying structured data views |
| `/obsidian-cli` | The Obsidian CLI — vault-level operations from the command line |
| `/json-canvas` | JSON Canvas — generating relationship diagrams in `.canvas` format |
| `/defuddle` | Defuddle — extracting clean, structured content from web pages |

Each of these is covered in hands-on exercises in [[03-Slash-Commands-in-Action]].

> [!summary] Key Takeaway
> Skills are knowledge documents that give your AI agent specialized expertise on demand. They are invoked with slash commands and complement MCP servers by providing procedural know-how rather than external data access. This vault includes five Obsidian-focused skills you can use immediately.
