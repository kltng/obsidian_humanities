---
title: "03 — Geographic Data"
layer: 3
topic: structured-data
tags: [tutorial, structured-data, geography, maps]
---

# Geographic Data

Historical research is always research about places. Where did scholars gather? Which cities fell first? What routes connected the literary networks of Jiangnan? Obsidian Bases can display notes as pins on a map — but only if your Place entries store coordinates in their frontmatter.

## Storing Coordinates in Frontmatter

The [[Place]] template includes a `coordinates` field:

```yaml
coordinates:
  - 32.0603
  - 118.7969
```

The format is a list of two numbers: **latitude first, then longitude**. This is the standard used by most mapping software (including OpenStreetMap and Google Maps). To find coordinates for a historical place:

1. Search the place name in Google Maps or OpenStreetMap.
2. Right-click the location and copy the coordinates.
3. Paste them into the `coordinates` field, latitude on the first line and longitude on the second.

> [!tip] Historical Place Names
> Many historical places have moved or been renamed. Use modern coordinates for the city center as an approximation, and note the historical name in the `name_zh` field. For instance, the late Ming literary hub of 松江 (Songjiang) corresponds to today's Songjiang District in Shanghai — coordinates approximately `[31.0123, 121.2278]`.

## Place Entries in This Vault

Open [[Nanjing]], [[Suzhou]], or [[Songjiang]] in the Sample Project to see how coordinates are stored. For example, [[Nanjing]]:

```yaml
name: Nanjing
name_zh: 南京
coordinates:
  - 32.0603
  - 118.7969
province: Jiangsu / 江蘇
```

Notice that `coordinates` is a YAML list — two values, one per line, indented under the key. Both values must be present for the map view to render the pin correctly.

## Creating a Map View in Bases

Add `type: map` inside the `views` block of any `.base` file. Bases will read the `coordinates` field from each matching note and place a pin on the map:

```yaml
filters:
  and:
    - 'file.inFolder("Sample-Project/Places")'
    - 'file.hasTag("place")'

views:
  - type: map
    name: "Jiangnan Places Map"
```

Open the Base and switch to the map view. Each Place note with valid coordinates appears as a clickable pin; clicking a pin opens the note. Notes missing coordinates simply do not appear on the map — so completeness of your data directly determines completeness of your map.

## Place-Based Research Workflows

Map views unlock spatial thinking that flat lists cannot provide:

- **Network geography** — pin all cities where Fushe gatherings took place and see the Jiangnan network at a glance
- **Resistance geography** — map sites of Ming loyalist resistance (Jiangyin, Yangzhou, Fujian) to understand the spatial pattern of the dynastic collapse
- **Individual itineraries** — for a figure like [[Qian-Qianyi]], a set of Place notes linked from his biography reveals the geography of his career

> [!note] Combining Map and Table Views
> A single Base can have multiple views. Add both a `table` view and a `map` view to the same Base file. The table view lets you sort and filter by province or significance; the map view shows spatial distribution. Toggling between them gives you two complementary perspectives on the same data.

## Geographic Filtering

You can filter your map to a subset of places. For example, to show only places in Jiangsu province:

```yaml
filters:
  and:
    - 'file.inFolder("Sample-Project/Places")'
    - 'file.hasTag("place")'
    - 'province = "Jiangsu / 江蘇"'
```

This kind of provincial or regional filtering is useful when studying a specific locality or tracking how a movement spread across administrative boundaries.

---

## Exercise

> [!example] Map Your Own Places
> In your `My-Research/` folder, create at least three Place notes for locations relevant to your own research. For each:
> 1. Use the [[Place]] template.
> 2. Look up and add coordinates in the `coordinates` field.
> 3. Fill in `name_zh`, `province`, and a brief `significance`.
>
> Then create a Base file at `My-Research/My-Places-Map.base` with a `map` view filtered to your `My-Research/` folder and tagged `place`. Open it and verify your pins appear correctly.

When you are ready, continue to [[04-OpenCode-as-Vault-Builder]] to learn how to use OpenCode slash commands to generate and manage structured notes in bulk.
