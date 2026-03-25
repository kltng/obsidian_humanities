---
title: "04 — Codex CLI as Vault Builder"
layer: 3
topic: structured-data
tags: [tutorial, structured-data, codex, automation]
---

# Codex CLI as Vault Builder

Once you have designed consistent frontmatter schemas and understand how Bases work, you face a practical challenge: populating your vault with well-structured notes takes time. Codex CLI — the AI-assisted coding environment embedded in this workflow — can act as a **vault builder**, generating batches of correctly formatted notes, creating Base files, and querying your vault contents using slash commands.

## What Are Slash Commands?

In Codex CLI, slash commands are shorthand instructions that invoke specific behaviors. The three most relevant for vault building are:

| Command | Purpose |
|---------|---------|
| `/obsidian-bases` | Generate or modify `.base` files |
| `/obsidian-markdown` | Generate frontmatter-complete Markdown notes |
| `/obsidian-cli` | Run queries and searches against your vault |

Think of these as telling Codex CLI which lens to use: database design, note generation, or vault inspection.

## `/obsidian-bases` — Generating Base Views

Use this command when you want a new database view and do not want to write the YAML by hand.

**Sample prompt:**
```
/obsidian-bases Create a Base view of all Texts grouped by genre,
showing title, title_zh, author, date, and genre columns,
sorted by date ascending.
```

**Expected result:** Codex CLI produces a `.base` file ready to save in your vault. It handles the filter syntax (`file.inFolder`, `file.hasTag`), the `order` list, and the `sort` block. You review it, adjust the folder path to match your vault structure, and save.

> [!tip] Describe the Research Question, Not the Syntax
> You do not need to know the exact YAML syntax for Bases. Describe what you want to see — "a table of all literary-society events after 1620, sorted by date" — and let Codex CLI translate that into valid Base YAML.

## `/obsidian-markdown` — Batch-Generating Notes

Use this command when you need to create multiple structured notes from a list of raw data. Codex CLI will apply your template schema to each item.

**Sample prompt:**
```
/obsidian-markdown Generate 5 new Person entries from this list
of names and dates:

- 黃宗羲 (Huang Zongxi), 1610–1695, native place: Yuyao / 餘姚
- 顧炎武 (Gu Yanwu), 1613–1682, native place: Kunshan / 崑山
- 王夫之 (Wang Fuzhi), 1619–1692, native place: Hengyang / 衡陽
- 陳子龍 (Chen Zilong), 1608–1647, native place: Songjiang / 松江
- 夏完淳 (Xia Wanchun), 1631–1647, native place: Songjiang / 松江

Use the Person template schema: name, name_zh, birth, death,
native_place, roles, tags: [person].
```

**Expected result:** Five complete Markdown files, each with a properly filled frontmatter block and placeholder sections for Biography, Key Works, Relationships, and Sources. You save each file to `My-Research/People/` and they immediately appear in any Base filtered to that folder.

### Batch-Creating Event Entries

The same approach works for events. Provide a list of dates and names, and Codex CLI generates structured Event notes:

**Sample prompt:**
```
/obsidian-markdown Batch-create Event entries for these
Ming dynasty civil examination years:

1610, 1613, 1616, 1619, 1622, 1625

For each, create an event with:
- name: "[Year] Examination"
- name_zh: "[年] 科舉"
- date: [year]
- type: examination
- tags: [event]
```

**Expected result:** Six Event notes, one per examination year, each with complete frontmatter and blank narrative sections ready for you to fill in.

## `/obsidian-cli` — Querying Your Vault

Use this command to inspect what is already in your vault — useful when you want to audit your data or find notes before building a new Base.

**Sample prompts and expected results:**

```
/obsidian-cli List all tags in my vault
```
Returns a frequency-sorted list of every tag used across your notes. Useful for spotting inconsistencies like both `person` and `persons` appearing when only one should exist.

---

```
/obsidian-cli Search for notes about 松江
```
Returns a list of notes that mention 松江 (Songjiang) either in their body text or in frontmatter fields like `native_place`. Useful for gathering all material on a place before creating or refining a Place note.

---

```
/obsidian-cli Find all Person notes missing a birth year
```
Returns a list of Person notes where the `birth` field is blank or absent. Useful for identifying gaps in your data before building a timeline or sorted table.

> [!note] Codex CLI Reads Your Vault Structure
> For `/obsidian-cli` commands to work accurately, Codex CLI needs to be run from within your vault directory so it can access the file system. The more consistently you apply your schemas, the more useful these queries become.

## Combining Commands in a Workflow

A typical vault-building session might look like:

1. `/obsidian-cli` — audit what you have: "List all Person notes and their birth years"
2. `/obsidian-markdown` — fill gaps: "Generate Person entries for these five scholars I am missing"
3. `/obsidian-bases` — build a view: "Create a Base showing all People from Songjiang, sorted by birth year"

Each command builds on the last. The result is a research database that would have taken hours to build manually, constructed in minutes — and because it follows your schemas exactly, every note integrates immediately into your existing Bases.

---

## Exercise

> [!example] Use Codex CLI to Build a Mini-Database
> Choose a topic in your own research (a dynasty, a literary movement, a regional network). Use Codex CLI to:
>
> 1. `/obsidian-markdown` — Generate at least 3 Person or Event notes for figures or events you have not yet entered.
> 2. `/obsidian-bases` — Generate a Base view showing those notes sorted by date or birth year.
> 3. `/obsidian-cli` — Run a tag audit to check that all your new notes are tagged consistently.
>
> Review the generated files before saving them. Correct any errors in the frontmatter — AI-generated content is a starting point, not a finished product.

You have now completed Layer 3. Your vault has structured schemas, queryable databases, geographic visualization, and AI-assisted batch creation. Continue to Layer 4 to learn how to connect your structured data to external sources and build citation workflows.
