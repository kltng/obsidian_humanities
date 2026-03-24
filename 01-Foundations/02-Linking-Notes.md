---
title: "02 — Linking Notes"
layer: 1
topic: links
tags: [tutorial, foundations]
---

# Linking Notes

One of the most powerful features of Obsidian is the ability to connect notes with **wikilinks**. Instead of filing notes into rigid folders and forgetting them, you build a web of connections that mirrors how knowledge actually works — through relationships and associations.

## What Is a Wikilink?

A wikilink is a link between two notes written with double square brackets:

```markdown
[[Note Name]]
```

When you type `[[` Obsidian opens an autocomplete menu so you can search for any note in your vault. Click the note you want and the link is inserted. In Reading view, the link becomes clickable — selecting it navigates you directly to that note.

You can also display different text than the filename:

```markdown
[[Qian-Qianyi|Qian Qianyi (1582–1664)]]
```

This shows the friendly label but links to the `Qian-Qianyi` note.

## Backlinks

When you link from Note A to Note B, Obsidian automatically tracks that connection in both directions. Open the **Backlinks panel** by clicking the link icon in the right sidebar (or press **Ctrl/Cmd+Shift+B**).

The backlinks panel shows every note that links *to* the current note. This is invaluable for research: open [[Liu-Rushi]] and check her backlinks — you will see every note in the vault that mentions her, even notes you wrote yourself months ago.

> [!note] Unlinked Mentions
> The backlinks panel also shows **unlinked mentions** — places where a note's name appears as plain text without a formal wikilink. You can convert these to links with a single click.

## Graph View

The Graph View gives you a visual map of your entire vault. Open it with **Ctrl/Cmd+G**.

Each dot is a note. Each line is a link. Notes with many connections appear as larger nodes. The graph is interactive — you can click any node to open that note.

> [!tip] Filtering the Graph
> Use the **Filters** panel (top-left of the Graph View) to show only specific tags or folders. Try filtering by `#person` to see only biographical notes, or by `Sample-Project/People` to focus on the Ming dynasty network.

## Following Links Through the Sample Project

The Sample Project is already richly linked. Starting from one note, you can navigate an entire historical network:

- [[Qian-Qianyi]] links to colleagues, rivals, and the places he lived
- [[Chen-Zilong]] links to political events and the literary societies he joined
- [[Fushe-Founding]] links to the people involved and the city where it occurred

---

## Exercise

> [!example] Explore the Network
> 1. Open [[Qian-Qianyi]] in the Sample Project.
> 2. Count how many People he links to directly. Write down the number.
> 3. Click through to one of those People and check *their* links.
> 4. Open the Graph View (**Ctrl/Cmd+G**) and find `Qian-Qianyi` as a node. How many connections does it have compared to other figures?
> 5. Now add a wikilink from the note you created in [[01-Your-First-Note]] to at least one Sample Project entry (a person, place, or event).

When you are ready, continue to [[03-Tags-and-Frontmatter]].
