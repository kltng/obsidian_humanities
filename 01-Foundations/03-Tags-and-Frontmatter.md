---
title: "03 — Tags and Frontmatter"
layer: 1
topic: metadata
tags: [tutorial, foundations]
---

# Tags and Frontmatter

Wikilinks connect notes together. **Tags** and **frontmatter** give you a second layer of organization — structured metadata that lets you filter, sort, and query your notes across the entire vault.

## Tags

A tag is a word prefixed with `#`. You can place tags anywhere in the body of a note:

```markdown
This is a note about #person Liu Rushi, a #poet active in #late-ming society.
```

Tags appear in the **Tags panel** in the left sidebar, where you can click any tag to see all notes that use it. This vault uses a consistent set of tags:

| Tag | Used for |
|---|---|
| `#person` | Biographical entries |
| `#place` | Geographic entries |
| `#event` | Historical events |
| `#text` | Primary and secondary sources |
| `#late-ming` | Period marker |

> [!tip] Nested Tags
> Obsidian supports nested tags with a slash: `#person/official`, `#person/poet`, `#place/city`. These let you be specific while still grouping related notes under a parent tag.

## YAML Frontmatter

**Frontmatter** is a structured block of metadata at the very top of a note, enclosed by triple dashes (`---`). It must come before any other content:

```yaml
---
name: Liu Rushi
born: 1618
died: 1664
role: [poet, courtesan, loyalist]
location: Songjiang
tags: [person, late-ming]
---
```

Frontmatter uses **YAML syntax**: key–value pairs separated by colons. Values can be:

- Plain text: `name: Liu Rushi`
- Numbers: `born: 1618`
- Lists: `role: [poet, courtesan]` or a multi-line list with `-`
- Booleans: `notable: true`

> [!note] Properties Panel
> Obsidian has a visual **Properties panel** (Ctrl/Cmd+; or the list icon at the top of a note in Editing view) that lets you add and edit frontmatter fields without writing raw YAML. Each field shows its type — text, number, date, list — and you can change field types by clicking the icon next to the field name.

## Why Frontmatter Matters for Research

Frontmatter is what makes [[People-Database]] and [[Events-Timeline]] work. These **Bases views** read the frontmatter fields of every note in a folder and display them as a sortable, filterable table or calendar. If your frontmatter is consistent, Bases can answer questions like:

- Which figures were born before 1600?
- Which events occurred in [[Nanjing]]?
- Which texts were written after the [[Fall-of-Beijing]]?

---

## Exercise

> [!example] Compare Frontmatter Across Note Types
> 1. Open any Person note in `Sample-Project/People/` (try [[Liu-Rushi]] or [[Chen-Zilong]]). Look at the frontmatter. What fields does it have? List them.
> 2. Now open a Place note in `Sample-Project/Places/` (try [[Nanjing]] or [[Suzhou]]). How is its frontmatter different from a Person note? What fields are unique to places?
> 3. Open an Event note in `Sample-Project/Events/` (try [[Fushe-Founding]]). What date-related fields does it use?
> 4. Return to the note you created in [[01-Your-First-Note]]. Add a frontmatter block at the top with at least three fields appropriate for a historical figure.

When you are ready, continue to [[04-Explore-the-Sample-Project]].
