# Obsidian Humanities Vault — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a cookie-cutter Obsidian vault that teaches humanities students to use Obsidian and OpenCode through a layered curriculum, threaded with a Late Ming Literati Networks sample research project.

**Architecture:** The vault is a flat Obsidian vault directory with numbered curriculum folders, a sample project with bilingual research data, a parallel empty workspace for students, and pre-configured `.obsidian/` settings. Content is authored as Obsidian-flavored Markdown with YAML frontmatter. Database views use `.base` files. Network visualizations use `.canvas` files.

**Tech Stack:** Obsidian (Minimal theme, Bases plugin), OpenCode with kepano/obsidian-skills, Obsidian-flavored Markdown, YAML, JSON Canvas

**Spec:** `docs/superpowers/specs/2026-03-23-obsidian-humanities-vault-design.md`

---

## File Map

All paths relative to `/Users/kltang/Obsidian/obsidian_humanities/`.

### Infrastructure
- `.obsidian/app.json` — Core Obsidian settings (template folder, theme, disabled plugins)
- `.obsidian/appearance.json` — Minimal theme config
- `.obsidian/core-plugins.json` — Enabled/disabled core plugin list
- `.claude/settings.local.json` — Already exists; kepano skills configured

### Templates (6 files)
- `Templates/Person.md`
- `Templates/Text.md`
- `Templates/Place.md`
- `Templates/Event.md`
- `Templates/Bibliography.md`
- `Templates/Reading-Note.md`

### 00-Start-Here (3 files)
- `00-Start-Here/Welcome.md`
- `00-Start-Here/How-to-Use-This-Vault.md`
- `00-Start-Here/OpenCode-Guide.md`

### 01-Foundations (5 files)
- `01-Foundations/01-Your-First-Note.md`
- `01-Foundations/02-Linking-Notes.md`
- `01-Foundations/03-Tags-and-Frontmatter.md`
- `01-Foundations/04-Explore-the-Sample-Project.md`
- `01-Foundations/Exercises/Foundation-Exercises.md`

### Sample-Project — People (8 core entries, Phase 1)
- `Sample-Project/People/Qian-Qianyi.md` (錢謙益)
- `Sample-Project/People/Liu-Rushi.md` (柳如是)
- `Sample-Project/People/Chen-Zilong.md` (陳子龍)
- `Sample-Project/People/Xia-Wanchun.md` (夏完淳)
- `Sample-Project/People/Zhang-Pu.md` (張溥)
- `Sample-Project/People/Chen-Jiru.md` (陳繼儒)
- `Sample-Project/People/Dong-Qichang.md` (董其昌)
- `Sample-Project/People/Li-Zhi.md` (李贄)

### Sample-Project — Texts (8 core entries, Phase 1)
- `Sample-Project/Texts/Liechao-Shiji.md` (列朝詩集)
- `Sample-Project/Texts/Muzhai-Chuxue-Ji.md` (牧齋初學集)
- `Sample-Project/Texts/Dongshan-Chouhe-Ji.md` (東山酬和集)
- `Sample-Project/Texts/Hushangs-Dream-Reflections.md` (湖上草)
- `Sample-Project/Texts/Fen-Shu.md` (焚書)
- `Sample-Project/Texts/Fushe-Manifesto.md` (復社宣言/留都防亂公揭)
- `Sample-Project/Texts/Wuyin-Zhiyi.md` (戊寅之役相關文獻)
- `Sample-Project/Texts/Yingmei-An-Yiyu.md` (影梅庵憶語)

### Sample-Project — Places (8 core entries)
- `Sample-Project/Places/Nanjing.md` (南京)
- `Sample-Project/Places/Suzhou.md` (蘇州)
- `Sample-Project/Places/Songjiang.md` (松江)
- `Sample-Project/Places/Changshu.md` (常熟)
- `Sample-Project/Places/Hangzhou.md` (杭州)
- `Sample-Project/Places/Beijing.md` (北京)
- `Sample-Project/Places/Fujian.md` (福建)
- `Sample-Project/Places/Yunnan.md` (雲南)

### Sample-Project — Events (8 core entries)
- `Sample-Project/Events/Fushe-Founding.md` (復社成立 1629)
- `Sample-Project/Events/Jishe-Founding.md` (幾社成立 1629)
- `Sample-Project/Events/Donglin-Persecution.md` (東林黨禍 1625-1627)
- `Sample-Project/Events/Liudu-Fangluan.md` (留都防亂 1638)
- `Sample-Project/Events/Fall-of-Beijing.md` (北京陷落 1644)
- `Sample-Project/Events/Hongguang-Court.md` (弘光朝 1644-1645)
- `Sample-Project/Events/Jiangyin-Resistance.md` (江陰抗清 1645)
- `Sample-Project/Events/Qian-Qianyi-Surrender.md` (錢謙益降清 1645)

### Sample-Project — Bibliography (6 core entries)
- `Sample-Project/Bibliography/Chang-Late-Ming-Poet.md`
- `Sample-Project/Bibliography/Brook-Confusions-of-Pleasure.md`
- `Sample-Project/Bibliography/Wakeman-Great-Enterprise.md`
- `Sample-Project/Bibliography/Ko-Teachers-of-Inner-Chambers.md`
- `Sample-Project/Bibliography/Struve-Southern-Ming.md`
- `Sample-Project/Bibliography/Elman-Cultural-History-Civil-Examinations.md`

### Sample-Project — Reading-Notes (3 examples)
- `Sample-Project/Reading-Notes/Reading-Chang-Late-Ming-Poet.md`
- `Sample-Project/Reading-Notes/Reading-Brook-Confusions.md`
- `Sample-Project/Reading-Notes/Reading-Wakeman-Great-Enterprise.md`

### Sample-Project — Canvas (1 file)
- `Sample-Project/Canvas/Qian-Qianyi-Network.canvas`

### Sample-Project — Bases (2 files)
- `Sample-Project/People-Database.base`
- `Sample-Project/Events-Timeline.base`

### 02-Research-Workflow (4 files)
- `02-Research-Workflow/01-Reading-Notes.md`
- `02-Research-Workflow/02-Bibliography-Management.md`
- `02-Research-Workflow/03-Source-Annotation.md`
- `02-Research-Workflow/04-OpenCode-as-Research-Assistant.md`

### 03-Structured-Data (4 files)
- `03-Structured-Data/01-Frontmatter-Design.md`
- `03-Structured-Data/02-Using-Bases.md`
- `03-Structured-Data/03-Geographic-Data.md`
- `03-Structured-Data/04-OpenCode-as-Vault-Builder.md`

### 04-Analysis (4 files)
- `04-Analysis/01-Network-Visualization.md`
- `04-Analysis/02-Pattern-Discovery.md`
- `04-Analysis/03-Text-Analysis.md`
- `04-Analysis/04-OpenCode-as-Data-Processor.md`

### 05-Customization (5 files)
- `05-Customization/01-What-Are-MCP-Servers.md`
- `05-Customization/02-What-Are-Skills.md`
- `05-Customization/03-Slash-Commands-in-Action.md`
- `05-Customization/04-Configuring-MCP-Servers.md`
- `05-Customization/05-Community-Plugins.md`

### My-Research (empty folders + README)
- `My-Research/README.md`
- Empty folders: `Texts/`, `People/`, `Places/`, `Events/`, `Bibliography/`, `Reading-Notes/`, `Canvas/`

---

## Task 1: Obsidian Configuration

Set up `.obsidian/` so the vault opens correctly with Minimal theme, Bases enabled, Daily notes disabled, and Templates folder configured.

**Files:**
- Create: `.obsidian/app.json`
- Create: `.obsidian/appearance.json`
- Create: `.obsidian/core-plugins.json`
- Create: `.obsidian/core-plugins-migration.json`

- [ ] **Step 1: Create `app.json`**

```json
{
  "newFileLocation": "current",
  "newLinkFormat": "shortest",
  "useMarkdownLinks": false,
  "defaultViewMode": "preview",
  "templateFolderPath": "Templates"
}
```

- [ ] **Step 2: Create `appearance.json`**

```json
{
  "cssTheme": "Minimal",
  "baseFontSize": 16,
  "interfaceFontSize": 14
}
```

Note: Minimal theme must be installed manually by the user or via `obsidian theme:install name="Minimal" enable`. This instruction will be included in Task 10 (`00-Start-Here/Welcome.md`).

- [ ] **Step 3: Create `core-plugins.json`**

Enable: file-explorer, global-search, graph, backlink, outgoing-link, tag-pane, templates, bases
Disable: daily-notes

```json
[
  "file-explorer",
  "global-search",
  "switcher",
  "graph",
  "backlink",
  "outgoing-link",
  "tag-pane",
  "page-preview",
  "templates",
  "command-palette",
  "editor-status",
  "bases"
]
```

- [ ] **Step 4: Create `core-plugins-migration.json`**

```json
{
  "file-explorer": true,
  "global-search": true,
  "switcher": true,
  "graph": true,
  "backlink": true,
  "outgoing-link": true,
  "tag-pane": true,
  "page-preview": true,
  "templates": true,
  "command-palette": true,
  "editor-status": true,
  "daily-notes": false,
  "bases": true
}
```

- [ ] **Step 5: Verify by opening the vault in Obsidian**

Open the vault manually in Obsidian (File → Open vault → select `/Users/kltang/Obsidian/obsidian_humanities`), or use `obsidian open path="/Users/kltang/Obsidian/obsidian_humanities"`.
Expected: Vault opens with Minimal theme (after install), Templates folder recognized, Bases plugin active, no Daily notes.

- [ ] **Step 6: Commit**

```bash
git add .obsidian/
git commit -m "feat: configure Obsidian vault settings (Minimal theme, Bases, Templates)"
```

---

## Task 2: Templates

Create all 6 note templates with correct Obsidian frontmatter syntax.

**Files:**
- Create: `Templates/Person.md`
- Create: `Templates/Text.md`
- Create: `Templates/Place.md`
- Create: `Templates/Event.md`
- Create: `Templates/Bibliography.md`
- Create: `Templates/Reading-Note.md`

- [ ] **Step 1: Create Person template**

```markdown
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

## Biography



## Key Works

-

## Relationships

-

## Sources

-
```

- [ ] **Step 2: Create Text template**

```markdown
---
title:
title_zh:
author: "[[]]"
date:
genre:
source_collection:
language:
tags:
  - text
---

## Overview



## Excerpt



## Notes

-

## Related

-
```

- [ ] **Step 3: Create Place template**

```markdown
---
name:
name_zh:
coordinates: []
province:
significance:
tags:
  - place
---

## Description



## Key Figures Associated

-

## Events

-

## Sources

-
```

- [ ] **Step 4: Create Event template**

```markdown
---
name:
name_zh:
date:
location: "[[]]"
participants: []
type:
tags:
  - event
---

## Description



## Significance



## Key Figures Involved

-

## Sources

-
```

- [ ] **Step 5: Create Bibliography template**

```markdown
---
title:
author:
year:
publisher:
type:
tags:
  - bibliography
---

## Summary



## Key Arguments

-

## Relevance to Project

-
```

- [ ] **Step 6: Create Reading Note template**

```markdown
---
source: "[[]]"
date_read:
key_points: []
questions: []
related: []
tags:
  - reading-note
---

## Summary



## Key Passages

>

## Questions

-

## Connections

-
```

- [ ] **Step 7: Verify templates appear in Obsidian**

Open vault, use Ctrl/Cmd+T (or Templates: Insert template) to verify all 6 templates appear.

- [ ] **Step 8: Commit**

```bash
git add Templates/
git commit -m "feat: add 6 note templates (Person, Text, Place, Event, Bibliography, Reading Note)"
```

---

## Task 3: Sample Project — People (Phase 1 Core Entries)

Create 8 biographical entries for core Late Ming figures. Each must be bilingual (Chinese + English), historically accurate, and richly interlinked with wikilinks to other people, places, texts, and events.

**Files:**
- Create: `Sample-Project/People/Qian-Qianyi.md` and 7 more (see File Map)

**Research approach:** Use known historical facts about each figure. Key sources: CBDB, _Dictionary of Ming Biography_, Kang-i Sun Chang's work on 錢謙益 and 柳如是, Timothy Brook on late Ming society.

- [ ] **Step 1: Create Qian Qianyi entry (錢謙益)**

The most connected figure — literary leader, official, controversial Ming-Qing transitional figure. Frontmatter: name, name_zh, courtesy_name (受之), art_name (牧齋), birth (1582), death (1664), native_place ([[Changshu]]), roles [poet, official, literary critic], jinshi_year (1610). Body: biography mentioning [[Liu-Rushi]], [[Chen-Zilong]], links to [[Liechao-Shiji]], events like [[Qian-Qianyi-Surrender]], places like [[Nanjing]], [[Changshu]].

- [ ] **Step 2: Create Liu Rushi entry (柳如是)**

Frontmatter: name (Liu Rushi), name_zh (柳如是), courtesy_name (蘼蕪), art_name (河東君), birth (1618), death (1664), native_place ([[Songjiang]]), roles [poet, courtesan, scholar], jinshi_year (none). Courtesan, poet, scholar, wife of 錢謙益. One of the most important women in late Ming intellectual history. Links to [[Qian-Qianyi]], [[Chen-Zilong]], [[Hushangs-Dream-Reflections]], [[Nanjing]], [[Songjiang]].

- [ ] **Step 3: Create Chen Zilong entry (陳子龍)**

Frontmatter: name (Chen Zilong), name_zh (陳子龍), courtesy_name (臥子), art_name (大樽), birth (1608), death (1647), native_place ([[Songjiang]]), roles [poet, official, resistance-leader], jinshi_year (1637). Poet, official, resistance leader. Links to [[Liu-Rushi]], [[Qian-Qianyi]], [[Zhang-Pu]], [[Jishe-Founding]], [[Songjiang]], [[Jiangyin-Resistance]].

- [ ] **Step 4: Create Xia Wanchun entry (夏完淳)**

Frontmatter: name (Xia Wanchun), name_zh (夏完淳), courtesy_name (存古), art_name (小隱), birth (1631), death (1647), native_place ([[Songjiang]]), roles [poet, resistance-martyr], jinshi_year (none — died at 16). Young poet-martyr of Ming resistance. Student of [[Chen-Zilong]]. Links to [[Songjiang]], [[Wuyin-Zhiyi]].

- [ ] **Step 5: Create Zhang Pu entry (張溥)**

Frontmatter: name (Zhang Pu), name_zh (張溥), courtesy_name (天如), art_name (西銘), birth (1602), death (1641), native_place ([[Suzhou]]), roles [scholar, political-organizer], jinshi_year (1631). Founder of 復社. Links to [[Fushe-Founding]], [[Fushe-Manifesto]], [[Suzhou]], [[Nanjing]].

- [ ] **Step 6: Create Chen Jiru entry (陳繼儒)**

Frontmatter: name (Chen Jiru), name_zh (陳繼儒), courtesy_name (仲醇), art_name (眉公), birth (1558), death (1639), native_place ([[Songjiang]]), roles [scholar, calligrapher, art-critic], jinshi_year (none — declined to serve). Recluse-scholar, calligrapher, art critic. Links to [[Dong-Qichang]], [[Songjiang]], [[Hangzhou]].

- [ ] **Step 7: Create Dong Qichang entry (董其昌)**

Frontmatter: name (Dong Qichang), name_zh (董其昌), courtesy_name (玄宰), art_name (思白), birth (1555), death (1636), native_place ([[Songjiang]]), roles [painter, calligrapher, official, art-theorist], jinshi_year (1589). Painter, calligrapher, art theorist, controversial official. Links to [[Chen-Jiru]], [[Songjiang]], [[Beijing]].

- [ ] **Step 8: Create Li Zhi entry (李贄)**

Frontmatter: name (Li Zhi), name_zh (李贄), courtesy_name (宏甫), art_name (卓吾), birth (1527), death (1602), native_place ([[Fujian]]), roles [philosopher, writer, iconoclast], jinshi_year (none — held minor posts only). Iconoclast philosopher, died in prison. Links to [[Fen-Shu]], [[Fujian]], [[Beijing]].

- [ ] **Step 9: Verify links resolve**

Open any People note in Obsidian, check that wikilinks show as internal links (not unresolved — some will be unresolved until Places/Texts/Events are created, which is expected at this stage).

- [ ] **Step 10: Commit**

```bash
git add Sample-Project/People/
git commit -m "feat: add 8 core biographical entries (Late Ming literati)"
```

---

## Task 4: Sample Project — Places

Create 8 place entries with coordinates, bilingual names, and links to associated people and events.

**Files:**
- Create: `Sample-Project/Places/Nanjing.md` and 7 more (see File Map)

- [ ] **Step 1: Create Nanjing entry**

Frontmatter: name (Nanjing), name_zh (南京), coordinates [32.0603, 118.7969], province (Jiangsu / 江蘇), significance (Southern capital, literary gathering place, seat of Hongguang court). Body links to [[Qian-Qianyi]], [[Zhang-Pu]], [[Fushe-Founding]], [[Hongguang-Court]], [[Liudu-Fangluan]].

- [ ] **Step 2: Create remaining 7 place entries**

Each with accurate coordinates, bilingual content, links to associated people/events. Suzhou (31.2990, 120.5853 — 復社 hub), Songjiang (31.0006, 121.2275 — home of 陳子龍, 董其昌), Changshu (31.6538, 120.7522 — home of 錢謙益), Hangzhou (30.2741, 120.1551), Beijing (39.9042, 116.4074), Fujian (26.0789, 119.2965 — home of 李贄), Yunnan (25.0389, 102.7183 — exile destination).

- [ ] **Step 3: Verify links and coordinates**

Check that coordinates are accurate and wikilinks connect to People entries.

- [ ] **Step 4: Commit**

```bash
git add Sample-Project/Places/
git commit -m "feat: add 8 place entries with coordinates (Jiangnan, Beijing, etc.)"
```

---

## Task 5: Sample Project — Events

Create 8 event entries covering literary societies, political crises, and the Ming-Qing transition.

**Files:**
- Create: `Sample-Project/Events/Fushe-Founding.md` and 7 more (see File Map)

- [ ] **Step 1: Create Fushe Founding entry (復社成立 1629)**

Date: 1629, Location: [[Suzhou]], Participants: [[Zhang-Pu]] and others, Type: literary-society. Body: description of the society's founding, goals, and significance.

- [ ] **Step 2: Create remaining 7 event entries**

Each with accurate dates, locations as wikilinks, participant lists as wikilinks, type classification. Cover: Jishe founding (1629), Donglin persecution (1625-1627), Liudu fangluan (1638), Fall of Beijing (1644), Hongguang court (1644-1645), Jiangyin resistance (1645), Qian Qianyi's surrender (1645).

- [ ] **Step 3: Verify chronological accuracy and links**

- [ ] **Step 4: Commit**

```bash
git add Sample-Project/Events/
git commit -m "feat: add 8 event entries (literary societies, Ming-Qing transition)"
```

---

## Task 6: Sample Project — Texts

Create 8 text entries with bilingual titles, linked authors, and excerpts or descriptions.

**Files:**
- Create: `Sample-Project/Texts/Liechao-Shiji.md` and 7 more (see File Map)

- [ ] **Step 1: Create Liechao Shiji entry (列朝詩集)**

Title: Liechao Shiji, title_zh: 列朝詩集, author: [[Qian-Qianyi]], genre: poetry-anthology. Body: description of this monumental anthology of Ming dynasty poetry.

- [ ] **Step 2: Create remaining 7 text entries**

Each with bilingual frontmatter, author wikilinks, genre, and descriptive body text. Texts: 牧齋初學集 (by [[Qian-Qianyi]]), 東山酬和集 (by [[Chen-Zilong]] and others), 湖上草 (by [[Liu-Rushi]]), 焚書 (by [[Li-Zhi]]), 復社宣言/留都防亂公揭 (by [[Zhang-Pu]] and others), 戊寅之役 related texts, 影梅庵憶語 (by Mao Xiang 冒襄 — use `author: '[[Mao-Xiang]]'` in frontmatter; this is intentionally unresolved as Mao Xiang does not have a People entry, demonstrating how unresolved wikilinks work in Obsidian).

- [ ] **Step 3: Verify links to authors and related entries**

- [ ] **Step 4: Commit**

```bash
git add Sample-Project/Texts/
git commit -m "feat: add 8 text entries (poetry, letters, manifestos)"
```

---

## Task 7: Sample Project — Bibliography & Reading Notes

Create 6 bibliography entries and 3 reading note examples.

**Files:**
- Create: `Sample-Project/Bibliography/Chang-Late-Ming-Poet.md` and 5 more
- Create: `Sample-Project/Reading-Notes/Reading-Chang-Late-Ming-Poet.md` and 2 more

- [ ] **Step 1: Create 6 bibliography entries**

Modern scholarship: Kang-i Sun Chang (_The Late-Ming Poet Ch'en Tzu-lung_), Timothy Brook (_The Confusions of Pleasure_), Frederic Wakeman (_The Great Enterprise_), Dorothy Ko (_Teachers of the Inner Chambers_), Jerry Struve (_The Southern Ming_), Benjamin Elman (_A Cultural History of Civil Examinations_). Each with frontmatter: title, author, year, publisher, type (secondary).

- [ ] **Step 2: Create 3 reading note examples**

Each links to its bibliography entry via `source: "[[Chang-Late-Ming-Poet]]"`. Include realistic key_points, questions, and connections to Sample Project entries. These serve as models for students.

- [ ] **Step 3: Commit**

```bash
git add Sample-Project/Bibliography/ Sample-Project/Reading-Notes/
git commit -m "feat: add bibliography entries and reading note examples"
```

---

## Task 8: Sample Project — Bases

Create 2 `.base` files demonstrating database views over the sample data.

**Files:**
- Create: `Sample-Project/People-Database.base`
- Create: `Sample-Project/Events-Timeline.base`

- [ ] **Step 1: Create People Database base**

@obsidian-bases — A table view filtering notes in `Sample-Project/People/` showing name, name_zh, birth, death, native_place, roles. Sorted by birth year.

```yaml
filters:
  and:
    - 'file.inFolder("Sample-Project/People")'
    - 'file.hasTag("person")'

views:
  - type: table
    name: "People Database 人物資料庫"
    order:
      - name
      - name_zh
      - birth
      - death
      - native_place
      - roles
    sort:
      - property: birth
        direction: asc
```

- [ ] **Step 2: Create Events Timeline base**

A table view filtering notes in `Sample-Project/Events/` sorted chronologically.

```yaml
filters:
  and:
    - 'file.inFolder("Sample-Project/Events")'
    - 'file.hasTag("event")'

views:
  - type: table
    name: "Events Timeline 大事年表"
    order:
      - date
      - name
      - name_zh
      - location
      - type
    sort:
      - property: date
        direction: asc
```

- [ ] **Step 3: Verify both bases render in Obsidian**

Open each `.base` file in Obsidian. Expected: table views showing the sample data with correct filtering and sorting.

- [ ] **Step 4: Commit**

```bash
git add Sample-Project/*.base
git commit -m "feat: add Bases views (People Database, Events Timeline)"
```

---

## Task 9: Sample Project — Canvas

Create a network visualization of 錢謙益's social/intellectual connections.

**Files:**
- Create: `Sample-Project/Canvas/Qian-Qianyi-Network.canvas`

- [ ] **Step 1: Create the canvas file**

@json-canvas — Central node: 錢謙益. Connected nodes for: 柳如是 (wife), 陳子龍 (literary rival/friend), 張溥 (political ally), 陳繼儒 (literary elder), 董其昌 (art world connection). Edges labeled with relationship type. Group nodes by category (family, literary, political).

Layout: 錢謙益 centered at (0,0). Family group left, literary group right, political group top. ~50px spacing between nodes, 250x60 text nodes.

- [ ] **Step 2: Verify canvas renders in Obsidian**

Open the `.canvas` file. Expected: visual network diagram with labeled connections.

- [ ] **Step 3: Commit**

```bash
git add Sample-Project/Canvas/
git commit -m "feat: add Qian Qianyi network canvas"
```

---

## Task 10: 00-Start-Here

Create the onboarding notes.

**Files:**
- Create: `00-Start-Here/Welcome.md`
- Create: `00-Start-Here/How-to-Use-This-Vault.md`
- Create: `00-Start-Here/OpenCode-Guide.md`

- [ ] **Step 1: Create Welcome.md**

Brief welcome, what this vault is (cookie-cutter for humanities research with Obsidian + OpenCode), links to external setup guides:
- Obsidian: https://obsidian.md
- OpenCode: https://opencode.ai
- Minimal theme install: `obsidian theme:install name="Minimal" enable`

Include a callout (`> [!info]`) with prerequisites. **Important:** Include Minimal theme installation instructions — the vault's `.obsidian/appearance.json` references Minimal but the theme itself must be installed by the user via Settings → Appearance → Themes or `obsidian theme:install name="Minimal" enable`.

- [ ] **Step 2: Create How-to-Use-This-Vault.md**

Explains: the 5-layer structure, Sample-Project as example to explore, My-Research as workspace to build in, Templates folder. Uses callouts and wikilinks to each layer folder.

- [ ] **Step 3: Create OpenCode-Guide.md**

Slash command reference:
- `/obsidian-markdown` — syntax help
- `/obsidian-bases` — create database views
- `/obsidian-cli` — control Obsidian from terminal
- `/json-canvas` — create visual diagrams
- `/defuddle` — extract web content

Include example prompts for each command in the context of this vault. E.g., "Try: open OpenCode and type `/obsidian-bases` then ask it to create a view of all people born before 1600."

- [ ] **Step 4: Commit**

```bash
git add 00-Start-Here/
git commit -m "feat: add onboarding notes (Welcome, How-to-Use, OpenCode Guide)"
```

---

## Task 11: Layer 1 — Foundations

Tutorial notes teaching Obsidian basics through the sample project.

**Files:**
- Create: `01-Foundations/01-Your-First-Note.md`
- Create: `01-Foundations/02-Linking-Notes.md`
- Create: `01-Foundations/03-Tags-and-Frontmatter.md`
- Create: `01-Foundations/04-Explore-the-Sample-Project.md`
- Create: `01-Foundations/Exercises/Foundation-Exercises.md`

- [ ] **Step 1: Create 01-Your-First-Note.md**

Explains: what a note is, how to create one, reading view vs editing view. Uses a simple exercise: "Create a note about your favorite historical figure."

- [ ] **Step 2: Create 02-Linking-Notes.md**

Explains: wikilinks (`[[Note]]`), backlinks, the graph view. Exercise: "Open [[Qian-Qianyi]] and follow the links. How many people does he connect to?"

- [ ] **Step 3: Create 03-Tags-and-Frontmatter.md**

Explains: tags (`#person`, `#event`), YAML frontmatter, properties. Exercise: "Open any Person note and examine its frontmatter. What fields does it have?"

- [ ] **Step 4: Create 04-Explore-the-Sample-Project.md**

Guided tour of the Sample Project. Points students to People, Texts, Places, Events, the Bases views, and the Canvas. "Open [[People-Database]] and sort by birth year. Who is the oldest figure?"

- [ ] **Step 5: Create Foundation-Exercises.md**

5-6 exercises combining all Layer 1 skills. E.g., "Create a new note for a historical figure you're studying. Add frontmatter using the Person template. Link it to at least one Place and one Event."

- [ ] **Step 6: Commit**

```bash
git add 01-Foundations/
git commit -m "feat: add Layer 1 Foundations tutorials"
```

---

## Task 12: Layer 2 — Research Workflow

Tutorials on bibliography, reading notes, and using OpenCode as research assistant.

**Files:**
- Create: `02-Research-Workflow/01-Reading-Notes.md`
- Create: `02-Research-Workflow/02-Bibliography-Management.md`
- Create: `02-Research-Workflow/03-Source-Annotation.md`
- Create: `02-Research-Workflow/04-OpenCode-as-Research-Assistant.md`

- [ ] **Step 1: Create 01-Reading-Notes.md**

Explains the reading note workflow: read → create note from Reading Note template → link to bibliography → extract key points → connect to existing entries. Points to `Sample-Project/Reading-Notes/` as examples. **Include a "Using Templates" subsection** walking students through the Ctrl/Cmd+T (or "Templates: Insert template" command) workflow — this is the first time students use template insertion.

- [ ] **Step 2: Create 02-Bibliography-Management.md**

Explains bibliography entries, linking reading notes to sources, the Bibliography template. Mentions Zotero integration as an advanced option (covered in Layer 5).

- [ ] **Step 3: Create 03-Source-Annotation.md**

Explains primary source annotation: embedding excerpts, using callouts for commentary (`> [!quote]`, `> [!note]`), linking to people/places mentioned in sources.

- [ ] **Step 4: Create 04-OpenCode-as-Research-Assistant.md**

Introduces OpenCode as research assistant. Example prompts:
- "Summarize the key arguments in [[Reading-Chang-Late-Ming-Poet]]"
- "What connections exist between [[Qian-Qianyi]] and [[Chen-Zilong]] based on the notes in this vault?"
- "Find all notes that mention 復社"

- [ ] **Step 5: Commit**

```bash
git add 02-Research-Workflow/
git commit -m "feat: add Layer 2 Research Workflow tutorials"
```

---

## Task 13: Layer 3 — Structured Data

Tutorials on frontmatter design, Bases, and using OpenCode as vault builder.

**Files:**
- Create: `03-Structured-Data/01-Frontmatter-Design.md`
- Create: `03-Structured-Data/02-Using-Bases.md`
- Create: `03-Structured-Data/03-Geographic-Data.md`
- Create: `03-Structured-Data/04-OpenCode-as-Vault-Builder.md`

- [ ] **Step 1: Create 01-Frontmatter-Design.md**

Explains: designing frontmatter schemas for different entity types, choosing property names, types (text, number, date, list, link), consistency across entries. Points to Templates as examples of good schema design.

- [ ] **Step 2: Create 02-Using-Bases.md**

Explains: what `.base` files are, how to create them, filters (`file.inFolder()`, `file.hasTag()`), sorting, views (table, cards, list, map). Walk through [[People-Database]] as a worked example. **Include a "Timeline Construction" subsection** showing how the [[Events-Timeline]] base serves as a chronological timeline and how students can build their own (e.g., filtering by event type or date range). Exercise: "Create a Base view showing all Events after 1640."

- [ ] **Step 3: Create 03-Geographic-Data.md**

Explains: storing coordinates in frontmatter, using the map view in Bases, place-based research workflows. Exercise: "Add coordinates to your own Place entries in My-Research."

- [ ] **Step 4: Create 04-OpenCode-as-Vault-Builder.md**

Introduces OpenCode as vault builder. Example prompts using slash commands:
- `/obsidian-bases` → "Create a Base view of all texts by genre"
- `/obsidian-markdown` → "Generate 5 new Person entries from this list of names and dates: ..."
- "Batch-create Event entries for these examination years: 1610, 1613, 1616..."

- [ ] **Step 5: Commit**

```bash
git add 03-Structured-Data/
git commit -m "feat: add Layer 3 Structured Data tutorials"
```

---

## Task 14: Layer 4 — Analysis

Tutorials on network visualization, pattern discovery, and OpenCode as data processor.

**Files:**
- Create: `04-Analysis/01-Network-Visualization.md`
- Create: `04-Analysis/02-Pattern-Discovery.md`
- Create: `04-Analysis/03-Text-Analysis.md`
- Create: `04-Analysis/04-OpenCode-as-Data-Processor.md`

- [ ] **Step 1: Create 01-Network-Visualization.md**

Explains: Canvas files, creating nodes and edges, visualizing relationships. Walk through [[Qian-Qianyi-Network]] canvas. Exercise: "Create a Canvas for a different figure's network."

- [ ] **Step 2: Create 02-Pattern-Discovery.md**

Explains: using the graph view, Bases filters, and backlinks to discover patterns. Example: "Which places appear most frequently in Event entries? What does this tell us about the geography of late Ming intellectual life?"

- [ ] **Step 3: Create 03-Text-Analysis.md**

Explains: close reading with linked notes, comparing texts across authors, extracting themes. Exercise: "Compare the poetry of [[Chen-Zilong]] and [[Qian-Qianyi]] — what themes do they share?"

- [ ] **Step 4: Create 04-OpenCode-as-Data-Processor.md**

Introduces OpenCode as data processor. Example prompts:
- `/json-canvas` → "Generate a canvas showing all People and their native_place connections"
- "Extract all person names mentioned in [[Fushe-Manifesto]] and create Person stubs for any that don't exist yet"
- "Build a timeline of all Events and identify gaps — what happened between 1630 and 1638?"

- [ ] **Step 5: Commit**

```bash
git add 04-Analysis/
git commit -m "feat: add Layer 4 Analysis tutorials"
```

---

## Task 15: Layer 5 — Customization (MCP, Skills, Slash Commands)

The capstone layer teaching students to extend their tooling.

**Files:**
- Create: `05-Customization/01-What-Are-MCP-Servers.md`
- Create: `05-Customization/02-What-Are-Skills.md`
- Create: `05-Customization/03-Slash-Commands-in-Action.md`
- Create: `05-Customization/04-Configuring-MCP-Servers.md`
- Create: `05-Customization/05-Community-Plugins.md`

- [ ] **Step 1: Create 01-What-Are-MCP-Servers.md**

Explains: MCP (Model Context Protocol) as a way for AI agents to connect to external tools and data sources. Analogy: "MCP servers are like plugins for your AI assistant — they give it new abilities." Examples: web search, database access, file manipulation.

- [ ] **Step 2: Create 02-What-Are-Skills.md**

Explains: Skills as structured knowledge documents that teach AI agents specialized tasks. How they work (loaded into context when invoked). The difference between skills (knowledge) and MCP servers (tool access). How to browse available skills with `/skill-router`.

- [ ] **Step 3: Create 03-Slash-Commands-in-Action.md**

Hands-on tutorial with all 5 vault skills:
- `/obsidian-markdown` — "Ask OpenCode to create a note with callouts, embeds, and wikilinks"
- `/obsidian-bases` — "Ask OpenCode to create a new Base view"
- `/obsidian-cli` — "Ask OpenCode to search your vault from the terminal"
- `/json-canvas` — "Ask OpenCode to generate a relationship diagram"
- `/defuddle` — "Ask OpenCode to extract content from a web page into a note"

Each with a concrete exercise using the vault's sample data.

- [ ] **Step 4: Create 04-Configuring-MCP-Servers.md**

Explains: how to add MCP servers to OpenCode's configuration. Examples relevant to humanities research:
- Web search (for finding sources)
- CBDB (for biographical data — if available as MCP)
- Zotero (for bibliography management)
Walk through adding one server to `.claude/settings.local.json`.

- [ ] **Step 5: Create 05-Community-Plugins.md**

Explains: Obsidian community plugins as extensions. Recommends Calendar and Map View. Walk through installing a community plugin via Obsidian settings or `obsidian plugin:install`. Exercise: "Install Map View and open your Places data on a map."

- [ ] **Step 6: Commit**

```bash
git add 05-Customization/
git commit -m "feat: add Layer 5 Customization tutorials (MCP, Skills, Slash Commands)"
```

---

## Task 16: My-Research Workspace

Create the empty parallel workspace with a README explaining its purpose.

**Files:**
- Create: `My-Research/README.md`
- Create: empty `.gitkeep` files in each subfolder

- [ ] **Step 1: Create My-Research folder structure**

Create folders: `Texts/`, `People/`, `Places/`, `Events/`, `Bibliography/`, `Reading-Notes/`, `Canvas/`. Add `.gitkeep` to each so git tracks them.

- [ ] **Step 2: Create README.md**

Brief note explaining: "This is your workspace. It mirrors the Sample-Project structure. Use the Templates to create your own research entries here. Start by choosing a topic and creating your first Person, Place, or Text entry."

- [ ] **Step 3: Commit**

```bash
git add My-Research/
git commit -m "feat: add My-Research workspace with empty folder structure"
```

---

## Task 17: Final Integration & Verification

Verify the complete vault works end-to-end.

- [ ] **Step 1: Open vault in Obsidian and verify**

Check:
- All folders visible in file explorer
- Templates accessible via template picker
- Bases views render with sample data
- Canvas opens and shows network
- Graph view shows connected nodes
- Wikilinks between People ↔ Texts ↔ Places ↔ Events resolve
- Minimal theme applied (or instructions clear for installation)

- [ ] **Step 2: Test OpenCode integration**

Open OpenCode in the vault directory. Verify:
- `/obsidian-markdown` loads the skill
- `/obsidian-bases` loads the skill
- `/obsidian-cli` loads the skill
- `/json-canvas` loads the skill

- [ ] **Step 3: Check for unresolved links that should resolve**

In Obsidian, check for broken links that indicate typos or mismatched filenames. Some unresolved links are intentional (e.g., figures referenced but without full entries).

- [ ] **Step 4: Final commit**

```bash
git add -A
git commit -m "feat: complete Obsidian Humanities vault v1 (Phase 1)"
```
