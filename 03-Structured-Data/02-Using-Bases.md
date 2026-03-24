---
title: "02 — Using Bases"
layer: 3
topic: structured-data
tags: [tutorial, structured-data, bases]
---

# Using Bases

Obsidian Bases are `.base` files that define **filtered, sorted database views** over your notes. Rather than duplicating data, a Base reads the frontmatter of existing notes and presents them as a structured table, card gallery, list, or map — automatically updating as you add or edit notes.

## What Is a `.base` File?

A `.base` file is a YAML configuration file. It has two top-level sections:

- `filters` — which notes to include
- `views` — how to display them (columns, sort order, view type)

Open [[People-Database]] to see the simplest possible example:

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

This Base says: "Find every note inside `Sample-Project/People/` that has the tag `person`. Display it as a table with these columns, sorted by birth year ascending."

## Filter Functions

The two most useful filter functions are:

| Filter | Meaning |
|--------|---------|
| `file.inFolder("path/to/folder")` | Notes located in that folder |
| `file.hasTag("tagname")` | Notes carrying that tag |

You can combine filters with `and` (all conditions must match) or `or` (any condition matches). You can also filter on property values directly, for example to show only events of a specific type.

## View Types

Bases support several display modes. Specify `type` inside the `views` block:

- `table` — rows and columns, best for comparison and sorting
- `cards` — visual card gallery, useful for browsing
- `list` — minimal list of note names with key properties
- `map` — geographic map, requires notes to have `coordinates` in frontmatter

## Worked Example: People Database

[[People-Database]] collects all entries in `Sample-Project/People/` — [[Qian-Qianyi]], [[Chen-Zilong]], [[Dong-Qichang]], [[Zhang-Pu]], and others — into a single sortable table. Because every Person note uses the same frontmatter schema (see [[01-Frontmatter-Design]]), every row has the same columns. You can instantly sort by `birth` to see who was oldest, or sort by `native_place` to group figures by region.

> [!tip] Bases Are Live
> You do not need to refresh a Base manually. Add a new Person note with the correct tag and folder, and it appears in the Base automatically on the next render.

## Timeline Construction

[[Events-Timeline]] uses the same principle applied to the `Events/` folder:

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

Sorting by `date` ascending turns the table into a chronological timeline. All events — from the [[Fushe-Founding]] in 1629 through the fall of dynasties in 1644–1645 — appear in sequence with their locations and types visible at a glance.

### Building Custom Timeline Views

You can create **specialized timeline slices** by adding property filters. For example, to see only literary-society events:

```yaml
filters:
  and:
    - 'file.inFolder("Sample-Project/Events")'
    - 'file.hasTag("event")'
    - 'type = "literary-society"'

views:
  - type: table
    name: "Literary Society Timeline"
    order:
      - date
      - name
      - location
    sort:
      - property: date
        direction: asc
```

Or to focus on the crisis years after 1640, you can filter `date >= 1640`. This lets you build purpose-specific views — a dynasty-collapse timeline, a Fushe activity timeline, a geographic timeline — all from the same underlying Event notes.

> [!note] One Set of Notes, Many Views
> The power of Bases is that you write your research once and view it many ways. A single Event note can appear in a general timeline, a type-filtered timeline, and a location-filtered map view simultaneously.

---

## Exercise

> [!example] Build a Post-1640 Events Base
> Create a new Base file at `My-Research/Late-Ming-Crisis.base` that shows all Events with `date >= 1640`, sorted chronologically. Add a second view of type `cards` to the same file. Open both views and observe how the same data looks different in each.

When you are ready, continue to [[03-Geographic-Data]] to learn how to add coordinates to Place entries and visualize them on a map.
