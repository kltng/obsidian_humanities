# Bibliography Management

A bibliography entry is the authoritative record of a source in your vault. It stores publication metadata, connects to your reading note, and serves as the anchor point when you cite the same work across multiple notes. This tutorial covers how to create and maintain bibliography entries.

## Creating a Bibliography Entry

1. Create a new note named after the source using the pattern `[AuthorLastName]-[ShortTitle]`, e.g. `Brook-Confusions-of-Pleasure`
2. Press **Cmd+T / Ctrl+T**, select **"Bibliography Entry"** from the template list, and let it populate
3. Fill in the frontmatter fields: `title`, `author`, `year`, `publisher`, `type` (book, article, chapter, etc.), and `tags`

The template will also include a **Notes** section where you can add a brief abstract or your own description of the source's relevance to your research.

## Linking Reading Notes to Their Source

The connection between a reading note and its bibliography entry runs through the `source` frontmatter field. In any reading note, set:

```
source: "[[Brook-Confusions-of-Pleasure]]"
```

This creates a navigable link from the reading note back to the bibliography entry. Because Obsidian tracks backlinks, opening `Brook-Confusions-of-Pleasure` will also show you every note that references it — useful when you've read the same source for multiple projects.

## Organizing Your References

Bibliography entries live in `Sample-Project/Bibliography/`. Browse the existing entries to see the conventions in action:

- [[Chang-Late-Ming-Poet]] — intellectual and literary biography
- [[Brook-Confusions-of-Pleasure]] — social and economic history
- [[Wakeman-Great-Enterprise]] — military and political history

You can use tags to group references by period, methodology, or topic. A source might carry tags like `#Ming-dynasty`, `#social-history`, and `#secondary-source` simultaneously.

> [!tip] Consistent Naming Pays Off
> The `[AuthorLastName]-[ShortTitle]` naming convention ensures that wikilinks are easy to type from memory and never collide. Establish this habit early; renaming bibliography entries later means updating every note that links to them.

## Keeping Entries Current

Bibliography entries are living documents. Return to them to:

- Add a reading note link once you've finished the source
- Note subsequent editions or translations you've consulted
- Flag conflicting claims found in later reading

## Advanced Option: Zotero Integration

If you already maintain a Zotero library, you can sync references directly into Obsidian using the **Zotero Integration** plugin. This workflow — including automatic import of annotations — is covered in **Layer 5: Advanced Integrations**. For now, manual entries are sufficient and give you full control over metadata.

## Exercise

> [!example] Practice Task
> Create a bibliography entry for a source you are currently using in your research. Use the Bibliography Entry template, fill in all frontmatter fields, and link it from an existing or new reading note via the `source` field.
