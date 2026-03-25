# Slash Commands in Action

> [!tip] Layer 5 — Customization
> This tutorial is hands-on. You will practice each of the five vault skills in turn. By the end, you will have used every slash command at least once and seen the kind of output each one produces.

## Before You Begin

Open Codex CLI in your terminal from the vault root:

```bash
codex
```

If you are not sure what skills are available, start with:

```
/skill-router
```

This lists all installed skills and explains when to reach for each one.

---

## Exercise 1 — `/obsidian-markdown`

**The skill:** Teaches the AI the full Obsidian-flavored Markdown syntax — callouts, embeds, wikilinks, frontmatter, and more.

**Your task:**

> Ask Codex CLI to create a note with callouts, embeds, and wikilinks about a topic of your choice.

**Steps:**

1. Type `/obsidian-markdown` and press Enter.
2. Follow up with a prompt such as:
   `"Create a reading note about the fall of the Western Roman Empire. Include a [!summary] callout, a [!quote] callout with an invented citation, a wikilink to [[Rome]], and a frontmatter block with tags."`
3. Codex CLI will generate a complete Obsidian note.

**Expected output:** A `.md` file with valid YAML frontmatter, at least two callout blocks, wikilinks connecting to other vault concepts, and clean prose.

---

## Exercise 2 — `/obsidian-bases`

**The skill:** Teaches the AI how Obsidian Bases works — the native structured data layer that lets you query notes like a spreadsheet or database.

**Your task:**

> Ask Codex CLI to create a Base view showing all Texts filtered by genre.

**Steps:**

1. Type `/obsidian-bases` and press Enter.
2. Follow up with:
   `"Create a Bases view file that displays all notes in the Texts folder, filtered to show only entries where the genre field equals 'primary source', with columns for title, author, date, and genre."`
3. Codex CLI will generate a `.base` file you can save directly into your vault.

**Expected output:** A valid `.base` configuration file with the correct filter syntax and column definitions.

---

## Exercise 3 — `/obsidian-cli`

**The skill:** Teaches the AI how to use the Obsidian CLI to perform vault-level operations — searching, listing, opening notes — directly from the terminal.

**Your task:**

> Ask Codex CLI to search your vault for all notes mentioning a specific place.

**Steps:**

1. Type `/obsidian-cli` and press Enter.
2. Follow up with:
   `"Search my vault for every note that contains the word 'Constantinople' and return a list of matching file paths."`
3. Codex CLI will construct and run the appropriate CLI command.

**Expected output:** A terminal command (and its result) listing every note in your vault that mentions the search term.

---

## Exercise 4 — `/json-canvas`

**The skill:** Teaches the AI the JSON Canvas specification — the format Obsidian uses for `.canvas` diagram files.

**Your task:**

> Ask Codex CLI to generate a relationship diagram for your My-Research entries.

**Steps:**

1. Type `/json-canvas` and press Enter.
2. Follow up with:
   `"Generate a JSON Canvas diagram showing the relationships between the entries in My-Research/Texts, My-Research/People, and My-Research/Places. Connect each Text node to its relevant People and Places nodes with labeled edges."`
3. Codex CLI will produce a `.canvas` JSON file.

**Expected output:** A valid JSON Canvas file you can save as `My-Research/overview.canvas` and open directly in Obsidian to see the interactive diagram.

---

## Exercise 5 — `/defuddle`

**The skill:** Teaches the AI how to use Defuddle — a tool that strips away navigation, advertisements, and boilerplate from web pages, leaving only the core article content.

**Your task:**

> Ask Codex CLI to extract content from a scholarly web page and save it as a reading note.

**Steps:**

1. Find a URL for a scholarly article or encyclopedia entry online (e.g., a JSTOR abstract, a Wikipedia article on a historical topic, or a university press book page).
2. Type `/defuddle` and press Enter.
3. Follow up with:
   `"Extract the main content from [your URL here] and format it as an Obsidian reading note with frontmatter, a [!summary] callout containing the key argument, and a [!source] callout with the URL."`

**Expected output:** A clean reading note with the article's core content, stripped of web page clutter, formatted in Obsidian Markdown.

---

> [!summary] What You Have Practiced
> You have now used all five vault skills: creating formatted notes, building Bases views, running CLI searches, generating Canvas diagrams, and extracting web content. Each skill encodes specialized knowledge so you do not have to re-explain conventions every time you ask for help.

**Continue to:** [[04-Configuring-MCP-Servers]] to learn how to connect external tools and data sources to your AI agent.
