---
title: "01 — Your First Note"
layer: 1
topic: basics
tags: [tutorial, foundations]
---

# Your First Note

Welcome to Obsidian. At its core, Obsidian is a note-taking application where every note is a plain text file written in **Markdown** — a lightweight formatting language you can learn in minutes.

## What Is a Note?

A note in Obsidian is simply a `.md` file stored on your computer. Unlike Google Docs or Word, there is no cloud dependency and no proprietary format. Open your vault folder in Finder and you will find every note sitting there as a readable text file. This means your research is always yours.

## Creating a New Note

There are three ways to create a note:

1. Press **Ctrl+N** (Windows/Linux) or **Cmd+N** (Mac)
2. Click the **pencil icon** in the left sidebar
3. Type a `[[wikilink]]` to a note that does not exist yet — Obsidian will create it when you click the link

Give your note a descriptive filename. For historical figures, the convention in this vault is `Firstname-Lastname.md` (e.g., `Liu-Rushi.md`).

## Editing vs. Reading View

Obsidian has two modes:

- **Editing view** — you see and write Markdown syntax directly
- **Reading view** — Markdown is rendered as formatted text

Toggle between them with **Ctrl/Cmd+E**, or click the book icon in the top-right corner of the note. Most of the time you will work in Editing view and switch to Reading view to check how things look.

## Basic Markdown Formatting

Here are the formatting tools you will use most often:

```markdown
# Heading 1
## Heading 2
### Heading 3

**bold text**
*italic text*

- Bullet point
- Another bullet point

1. Numbered item
2. Another item
```

> [!tip] Keep It Simple
> You do not need to memorize all of Markdown at once. Headings, bold, italic, and lists will cover 90% of what you need for research notes.

## Frontmatter

At the very top of a note you can add a **YAML frontmatter block** — a structured header between two sets of `---` dashes. This vault uses frontmatter to store metadata like dates, roles, and locations. You will learn more about this in [[03-Tags-and-Frontmatter]].

---

## Exercise

> [!example] Try It Now
> Create a new note about a historical figure you are currently studying — just 3–5 sentences. Include:
> - A `# Heading` with the person's name
> - One sentence in **bold** summarizing why they matter
> - A short bulleted list of 2–3 key facts about them
>
> Save the note with a filename like `Firstname-Lastname.md`.

When you are ready, continue to [[02-Linking-Notes]] to learn how to connect your notes together.
