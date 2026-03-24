---
title: "04 — Explore the Sample Project"
layer: 1
topic: sample-project
tags: [tutorial, foundations]
---

# Explore the Sample Project

The **Late Ming Literati Networks** sample project is a working research vault built around scholars, poets, officials, and activists of 17th-century China. It demonstrates the skills taught in this vault — linking, tagging, frontmatter, Bases views, and Canvas diagrams — all applied to real historical material.

Use this tour to orient yourself before building your own research notes.

---

## People — Biographical Entries

Open the `Sample-Project/People/` folder in the file explorer.

Each note represents one historical figure and follows the **Person template**: frontmatter with `name`, `born`, `died`, `role`, and `location` fields, followed by a short biography, key connections (as wikilinks), and a section for further reading.

> [!question] Who interests you most?
> Browse the entries: [[Qian-Qianyi]], [[Liu-Rushi]], [[Chen-Zilong]], [[Li-Zhi]], [[Dong-Qichang]], [[Zhang-Pu]], [[Xia-Wanchun]], [[Chen-Jiru]]. Pick one you do not recognize and read their entry. What surprises you?

---

## Texts — Primary Source Notes

Open the `Sample-Project/Texts/` folder.

These notes represent primary sources — poetry collections, essays, letters, and official documents — annotated with author, date, genre, and short summaries. Notice how each Text note links back to its author in `People/` and to relevant events in `Events/`.

> [!question] Trace a text back to its author
> Open any Text note. Follow the wikilink to its author. What else did that person write?

---

## Places — Geographic Entries

Open the `Sample-Project/Places/` folder.

Place notes include `coordinates` fields (latitude and longitude) alongside historical descriptions. Cities like [[Nanjing]], [[Suzhou]], and [[Songjiang]] appear repeatedly across People and Events notes — they are nodes in the network just as much as individuals are.

> [!question] Where was the network concentrated?
> Open [[Nanjing]] and [[Suzhou]]. Check the backlinks panel for each. Which city has more connections to People notes?

---

## Events — Timeline of Key Events

Open the `Sample-Project/Events/` folder.

Event notes record political upheavals, literary society foundings, and personal milestones. Each has a `date` field used by the [[Events-Timeline]] Base view. Key events include [[Fushe-Founding]] and [[Fall-of-Beijing]].

> [!question] What happened in the 1640s?
> Browse the events. What cluster of entries falls in that decade, and why might that decade be significant for this network?

---

## People-Database — Bases View

Open [[People-Database]] (or click `People-Database.base` in the Sample-Project folder).

This is an Obsidian **Bases** view — a live table that reads the frontmatter of every note in `Sample-Project/People/` and displays it as sortable columns.

> [!question] Who is the oldest figure?
> Click the **Birth Year** column header to sort ascending. Who appears at the top of the list? How much older are they than the youngest figure in the network?

---

## Qian-Qianyi-Network — Canvas Diagram

Open [[Qian-Qianyi-Network]] inside `Sample-Project/Canvas/`.

The Canvas shows [[Qian-Qianyi]] at the center with connecting lines to colleagues, patrons, rivals, and the places and events that shaped his life. Cards on the canvas are live links — clicking them opens the full note.

> [!question] Map the relationships
> Look at the Canvas. Can you identify clusters? Are there figures who are connected to Qian Qianyi only through one intermediary? What does the visual layout reveal that a list of names would not?

---

## What to Take Away

After this tour, you should be able to:

- Navigate between notes using wikilinks and the file explorer
- Recognize the difference between Person, Place, Event, and Text note types
- Open a Bases view and sort its columns
- Read a Canvas diagram as a relational map

> [!tip] Build on the Sample Project
> Your own research notes do not have to start from scratch. You can link your notes directly to Sample Project entries. If you are studying a figure connected to late Ming China, try linking them to [[Nanjing]] or [[Fushe-Founding]] to anchor them in the existing network.

When you are ready, work through [[Exercises/Foundation-Exercises]] to apply everything from Layer 1.
