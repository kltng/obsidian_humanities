---
title: "Foundation Exercises"
layer: 1
topic: exercises
tags: [exercises, foundations]
---

# Layer 1 Foundation Exercises

These exercises bring together everything covered in the Layer 1 tutorials. Work through them in order — each one builds on the last. By the end you will have created a real research note that is connected to the Sample Project network.

> [!note] Before You Begin
> Make sure you have read through [[../01-Your-First-Note]], [[../02-Linking-Notes]], [[../03-Tags-and-Frontmatter]], and [[../04-Explore-the-Sample-Project]] first. These exercises assume familiarity with all four topics.

---

## Exercise 1 — Create a New Note for a Historical Figure

Choose a historical figure you are currently researching or are curious about. This can be someone from any period or region — it does not have to be Ming dynasty China.

Create a new note (**Ctrl/Cmd+N**) and name it `Firstname-Lastname.md` following the vault convention. Write 3–5 sentences introducing the figure: who they were, when they lived, and why they matter.

> [!tip]
> Not sure who to pick? Try a figure connected to late Ming China who is not yet in the Sample Project — a contemporary of [[Qian-Qianyi]], a figure from a different region, or a European observer writing about China at the same time.

---

## Exercise 2 — Add Frontmatter Using the Person Template

Open the Templates panel and apply the **Person template** (press **Ctrl/Cmd+T** and select it, or open the template file manually and copy the frontmatter block).

Fill in the following fields for your figure:

```yaml
---
name:
born:
died:
role: []
location:
tags: [person]
---
```

Use the **Properties panel** (Ctrl/Cmd+;) if you prefer a visual interface to raw YAML. Make sure every field has a value — use `unknown` for fields where you do not have information yet.

---

## Exercise 3 — Link to a Place and an Event from the Sample Project

In the body of your note, add at least one wikilink to a **Place** and one to an **Event** from the Sample Project.

Examples:
- If your figure was active in eastern China: link to [[Nanjing]], [[Suzhou]], or [[Songjiang]]
- If your figure lived through a period of upheaval: link to [[Fall-of-Beijing]] or [[Fushe-Founding]]
- If a Sample Project person was a contemporary: link to [[Qian-Qianyi]], [[Liu-Rushi]], or [[Chen-Zilong]]

Write a sentence explaining *why* the link is relevant — do not just drop a link with no context.

---

## Exercise 4 — Add Appropriate Tags

Add tags to your note in two places:

1. In the `tags` field of the frontmatter (e.g., `tags: [person, late-ming, poet]`)
2. Optionally, inline within the note body where relevant (e.g., `#loyalist`, `#official`)

Refer to the tag conventions from [[../03-Tags-and-Frontmatter]]. Choose tags that are consistent with how the Sample Project tags similar figures.

---

## Exercise 5 — Check the Graph View

Open the Graph View (**Ctrl/Cmd+G**) and locate your new note. You should see it as a node with at least two connections — to the Place and Event you linked in Exercise 3.

> [!question] Reflect on the graph
> - Is your figure isolated at the edge of the graph, or connected close to the Sample Project cluster?
> - What additional links could you add to integrate your figure more deeply into the network?
> - Can you find a path through the graph from your figure to [[Qian-Qianyi]] by following links through intermediate notes?

---

## Exercise 6 — Explore People-Database

Open [[People-Database]] and examine the table.

- Click the **Death Year** column to sort descending — which figure has the latest recorded death date?
- Use the search or filter feature to find only figures with the role `poet` — how many are there?
- Compare the birth years of [[Liu-Rushi]] and [[Li-Zhi]] — how many years apart were they born? What does this suggest about the generational span of the network?

> [!question] Reflection
> After completing all six exercises, you have created a note that belongs to the same network as a 17th-century Chinese literary community. What does it feel like to add your own research to an existing knowledge structure? What would you want to add next?

---

## Next Steps

You have completed Layer 1. You can now:

- Create and format notes in Obsidian
- Build wikilinks and navigate backlinks
- Write and read YAML frontmatter
- Use tags to categorize your research
- Explore Bases views and Canvas diagrams

Move on to **Layer 2** to learn how to use Codex CLI to query and analyze your vault with AI assistance.
