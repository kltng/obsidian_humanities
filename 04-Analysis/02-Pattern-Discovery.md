# Pattern Discovery

Individual notes are data points. Analysis begins when you look across many notes at once and ask: what do these share? What clusters together? What is conspicuously absent? Obsidian gives you three tools for this kind of pattern work: **Graph View**, **Bases filters**, and **backlinks**.

## Graph View

Open Graph View with **Ctrl+G** (Cmd+G on Mac). Every note in the vault appears as a node; every wikilink appears as an edge. Nodes with many connections float toward the center; isolated notes drift to the periphery.

Try these in Graph View:

- Use the **Filters** panel to show only notes tagged `#person`. Which figures are most densely connected?
- Toggle on **Groups** and color nodes by folder. Does the shape of the graph change when you isolate `Sample-Project/People/` from `Sample-Project/Events/`?
- Search for `Nanjing` in the filter bar. The graph collapses to show only notes that link to or from [[Nanjing]]. What other places appear in its immediate neighborhood?

## Backlinks

Open any note and look at the **Backlinks** panel in the right sidebar. This lists every note in the vault that links to the current note.

Open [[Nanjing]] and read its backlinks list. You will see it mentioned in Event entries ([[Fall-of-Beijing]], [[Hongguang-Court]]), in People entries, and in reading notes. That distribution tells you something: Nanjing is not just a location but a site of political consequence. The backlinks are a rough map of its significance.

> [!tip] Unlinked Mentions
> The backlinks panel also shows **unlinked mentions** — places where the word "Nanjing" appears but no wikilink was added. These are opportunities to strengthen your network.

## Bases Filters

Open [[People-Database]] in the `Sample-Project/` folder. This is a Base — a live view of all People entries filtered and sorted by their frontmatter fields.

Try these queries:

- **Filter by role:** Set a filter for `roles contains poet`. How many entries appear? Now change it to `roles contains official`. Do any figures appear under both?
- **Filter by native place:** Group entries by `native_place`. Which provinces produced the most figures in this dataset? What does that distribution suggest about where late Ming intellectual life was centered?

Open [[Events-Timeline]] and try:

- **Filter by date range:** Show only events between 1600 and 1644. Is the distribution of events uniform across that period, or do they cluster?
- **Sort by place:** Which places appear most frequently in Event entries? Compare this with what you found in Graph View.

> [!note] Patterns Are Questions, Not Answers
> A pattern in your data raises a question — it does not settle one. If most figures in [[People-Database]] come from the Jiangnan region, that may reflect the historical reality, or it may reflect the limits of your sources. Always ask both.

## Exercise

> [!example] Practice Task
> Find a pattern in the Sample Project data that surprises you. It might be a cluster in Graph View, an unexpected backlink, or an uneven distribution in a Base filter. Write a brief note (3–5 sentences) describing what you found, what you think it means, and what further evidence you would need to confirm the interpretation.
