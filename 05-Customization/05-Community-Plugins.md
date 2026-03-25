# Community Plugins

> [!tip] Layer 5 — Customization
> MCP servers and Skills extend your AI agent. Community plugins extend Obsidian itself — adding new views, visualizations, and capabilities to the note-taking interface.

## What Are Community Plugins?

Obsidian ships with a powerful core feature set, but the community has built hundreds of additional plugins that can be installed directly from within the app. Community plugins are open-source, peer-reviewed by the Obsidian team before listing, and free to install.

For humanities scholars, two plugins are especially worth installing early.

---

## Recommended Plugin 1 — Map View

**Plugin ID:** `obsidian-map-view`

Map View reads the `coordinates` or `location` field from your note frontmatter and plots each note as a pin on an interactive map. For historians, geographers, literary scholars, and anyone who tracks places in their research, this transforms your [[../03-Structured-Data/03-Places|Places]] data from a flat list into a visual geography.

**What it enables:**
- See all your Place entries on a zoomable world map
- Click a pin to open the corresponding note
- Filter the map by tag or folder
- Overlay multiple datasets (e.g., all places mentioned in a specific text)

---

## Recommended Plugin 2 — Calendar

**Plugin ID:** `calendar`

The Calendar plugin adds a monthly calendar view to Obsidian's sidebar. Each day that has a daily note is highlighted; clicking a date opens or creates the note for that day. For researchers keeping a fieldwork journal, tracking reading sessions, or writing daily notes during an archive visit, Calendar makes temporal navigation immediate and visual.

**What it enables:**
- Navigate your daily notes by clicking on a date
- See at a glance which days have notes and which do not
- Jump quickly to any week or month in your research timeline

---

## How to Install a Plugin

### Method 1 — Via the Obsidian Interface

1. Open **Settings** (gear icon in the left sidebar, or `Cmd/Ctrl + ,`).
2. Navigate to **Community plugins** in the left panel.
3. If this is your first time, click **Turn on community plugins** to enable them.
4. Click **Browse** to open the plugin directory.
5. Search for the plugin by name (e.g., "Map View" or "Calendar").
6. Click **Install**, then click **Enable**.

### Method 2 — Via the Obsidian CLI

If you have the Obsidian CLI configured (see the `/obsidian-cli` skill), you can install and enable a plugin in one command:

```bash
obsidian plugin:install id=obsidian-map-view enable
obsidian plugin:install id=calendar enable
```

Replace the `id=` value with the plugin's official ID from the community directory.

---

## Exercise: Install Map View and Open Your Places on a Map

1. Install the **Map View** plugin using either method above.
2. Open one of your Place notes in `My-Research/Places/`.
3. Confirm the frontmatter includes a `coordinates` field in decimal format, for example:
   ```yaml
   coordinates: [39.9042, 116.4074]
   ```
   (That is Beijing. Adjust for your own places.)
4. After saving, open the Map View panel from the left ribbon (look for the map icon).
5. Your Place note should appear as a pin. Click it to confirm it links back to the note.

> [!tip] Adding Coordinates to Existing Notes
> If your Place notes do not yet have coordinates, ask Codex CLI: `"Add a coordinates field to each note in My-Research/Places using decimal latitude/longitude."` It can look up approximate coordinates and insert the frontmatter field for you.

---

> [!summary] Key Takeaway
> Community plugins extend Obsidian's interface with new views and capabilities. For humanities scholars, Map View and Calendar are high-value starting points — they make your spatial and temporal data immediately visible. Install them via Settings or the Obsidian CLI.

---

## You Have Completed Layer 5

You now know how to:
- Understand what [[01-What-Are-MCP-Servers|MCP servers]] are and why they matter
- Use [[02-What-Are-Skills|Skills]] and slash commands to invoke specialized AI expertise
- Practice all five vault skills in [[03-Slash-Commands-in-Action|hands-on exercises]]
- [[04-Configuring-MCP-Servers|Configure MCP servers]] to connect your AI to external data
- Extend Obsidian itself with community plugins

You have moved from being a user of these tools to someone who can configure, extend, and adapt them for your own research practice.
