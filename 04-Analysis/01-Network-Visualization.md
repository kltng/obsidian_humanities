# Network Visualization with Canvas

A network diagram turns a list of names into a map of relationships. Obsidian's Canvas feature lets you build these maps directly inside your vault, linking nodes to your existing notes so that the diagram and the data stay connected.

## What Is a Canvas?

A Canvas file (`.canvas`) is a freeform board where you can place notes, cards, images, and web content, then draw edges between them. For humanities research, it is especially useful for:

- mapping social networks (who knew whom, who influenced whom)
- tracing intellectual lineages across texts and authors
- visualizing the geography of a movement or event

## Reading the Qian-Qianyi Network

Open [[Qian-Qianyi-Network]] in the `Sample-Project/Canvas/` folder. The canvas shows [[Qian-Qianyi]] at the center, surrounded by the people and institutions most closely connected to him.

**Reading the diagram:**

- **Nodes** represent people, places, or organizations. Nodes that are wikilinks (shown with a blue border) connect directly to vault entries — click one to open its note.
- **Edges** (the lines) represent a relationship. Labels on edges describe the type: `teacher of`, `corresponded with`, `co-founded`, and so on.
- **Groups** (shaded regions) cluster nodes that belong together — for instance, all members of the [[Fushe-Founding|Fushe literary society]] appear in one group, while figures associated with the [[Hongguang-Court]] appear in another.

Notice how [[Liu-Rushi]] and [[Chen-Zilong]] appear on the same side of the diagram. Their proximity reflects shared literary networks, not just proximity in time. The diagram makes this visible in a way that a list of names cannot.

> [!tip] Navigating the Canvas
> Use **Ctrl+Scroll** (Cmd+Scroll on Mac) to zoom. Hold **Space** and drag to pan. Double-click any empty area to create a new card.

## Creating Your Own Canvas

1. In the file explorer, navigate to the folder where you want the canvas (e.g., `Sample-Project/Canvas/`).
2. Right-click and choose **New Canvas**.
3. Name the file with a clear pattern: `[FigureName]-Network`.
4. Drag existing notes from the file explorer directly onto the board to create linked nodes.
5. To draw an edge, hover over the edge of a node until the connection handle appears, then drag to the target node.
6. Add a label to an edge by double-clicking it.

> [!tip] Keep Nodes Linked
> Always drag existing notes onto the canvas rather than creating plain text cards. Linked nodes stay synchronized with your vault data — if you update a People entry, the canvas node reflects it.

## Exercise

> [!example] Practice Task
> Create a Canvas for a different figure's social network. Try [[Chen-Zilong]] or [[Zhang-Pu]] as your central node. Add at least five connections, label each edge with the relationship type, and group related figures into at least one named group. Save the canvas in `Sample-Project/Canvas/`.
