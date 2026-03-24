---
title: "01 — Frontmatter Design"
layer: 3
topic: structured-data
tags: [tutorial, structured-data, frontmatter]
---

# Frontmatter Design

Frontmatter is the YAML block at the top of every note, enclosed between two lines of `---`. It is where you store **structured metadata** about a note — facts that need to be queryable, sortable, and filterable. This tutorial teaches you how to design good frontmatter schemas so that your notes become a true research database.

## Property Types

Obsidian supports several property types. Choose the right type for each field:

| Type | Example | Use for |
|------|---------|---------|
| `text` | `name: Qian Qianyi` | Names, labels, single values |
| `number` | `birth: 1582` | Years, counts, quantities |
| `date` | `date: 1629-01-01` | Precise calendar dates (ISO format) |
| `list` | `roles: [poet, official]` | Multiple values for one field |
| `link` | `location: "[[Nanjing]]"` | Relations to other notes |

> [!tip] Dates vs. Numbers for Years
> For historical research, storing years as plain numbers (e.g., `birth: 1582`) is often sufficient and easier to sort. Use ISO date format (`1629-01-01`) only when you need month and day precision.

## Designing a Schema

A **schema** is the set of fields you decide to use consistently across a category of notes. Look at the [[Person]] template as a worked example:

```yaml
---
name:
name_zh:
courtesy_name:
art_name:
birth:
death:
native_place:
roles: []
jinshi_year:
tags:
  - person
---
```

Every field serves a research purpose: `birth` and `death` enable chronological sorting; `native_place` enables geographic filtering; `roles` enables filtering by occupation or social position; `jinshi_year` tracks examination success, a central concern for late Ming biography.

Compare this with the [[Event]] template, which uses `date`, `location`, `participants`, and `type` — a completely different schema suited to events rather than people.

## Why Schema Consistency Matters

If some Person notes use `birth` and others use `birth_year` or `born`, Obsidian Bases cannot aggregate them into a single column. **Inconsistency breaks your database.** The practical rules are:

1. Always use the same field name for the same kind of data.
2. Define your schema in a template and create all new notes from that template.
3. When you need to add a new field, update the template and batch-edit existing notes.

> [!warning] Avoid Ad-Hoc Fields
> Resist the temptation to add one-off properties to individual notes. If a field is worth storing, it belongs in the template and should appear in every note of that type (even if left blank).

## Linking Between Note Types

Fields of type `link` (e.g., `location: "[[Suzhou]]"`) create navigable connections between notes and enable cross-type filtering in Bases. The People entries for [[Qian-Qianyi]] and [[Chen-Zilong]] both link to place notes; the [[Fushe-Founding]] event links to [[Suzhou]] as its location. This network of structured links is what makes the vault a relational research environment rather than a flat collection of files.

---

## Exercise

> [!example] Design a New Schema
> Design a frontmatter schema for one of the following new entity types:
>
> - **Institution** (書院/學社) — e.g., the Donglin Academy, the Fushe revival society
> - **Artwork** (書畫作品) — e.g., a painting, calligraphy work, or illustrated book
>
> For each field you include, note: what property type would you use, and why does a researcher need it? Aim for 6–10 fields. Then create a template note at `Templates/Institution.md` or `Templates/Artwork.md` with your schema.

When you are ready, continue to [[02-Using-Bases]] to learn how to build database views over your structured notes.
