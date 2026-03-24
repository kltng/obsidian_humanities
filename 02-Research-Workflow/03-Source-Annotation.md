# Source Annotation

Annotation is how you turn a primary source from a passive document into an active node in your research network. This tutorial teaches you to embed excerpts, attach commentary, and link the people and places named in a source to the rest of your vault.

## Embedding Excerpts

Use a standard Markdown blockquote to embed a passage from a primary source:

```
> "Heaven and Earth are the parents of all things; of all things, humans
> are the most intelligent."
```

Keep excerpts focused. A two- to four-sentence passage is usually enough to anchor your commentary. Longer transcriptions can obscure your own analysis.

## Using Callouts for Layered Commentary

Obsidian callouts let you attach different kinds of commentary to the same passage. Use them consistently so you can scan a note and immediately know what type of annotation you're reading.

**Direct quotations from the source:**

```
> [!quote] Direct Quote
> Paste the original passage here, with folio or page reference.
```

**Your own analysis of the passage:**

```
> [!note] Analysis
> Write your interpretation here. What does this passage reveal about the
> author's assumptions, audience, or historical moment?
```

**Open questions raised by the passage:**

```
> [!question] Open Question
> What do you still need to investigate? What does this passage leave unclear?
```

Stack these callouts after an excerpt to build a layered annotation in a single note.

## Linking People, Places, and Texts

As you annotate, link every proper name to its vault entry. If the entry does not yet exist, create a stub note — even a one-line placeholder is enough to establish the connection.

Examples from the Late Ming corpus:

- A passage mentioning the compilation of poetry anthologies should link to [[Liechao-Shiji]]
- A letter referencing the restoration network should link to [[Qian-Qianyi]], [[Chen-Zilong]], or [[Liu-Rushi]] as appropriate
- A memorial discussing heterodox thought should link to [[Fen-Shu]]

These links accumulate into a map. Over time, you will be able to open any person or text and see every annotation in your vault that references them.

## A Complete Annotation Example

```
> [!quote] Direct Quote — *Fen Shu*, juan 1
> "The affairs of the world change with each passing day; how can the
> views of one age serve as the eternal law for all ages?"

> [!note] Analysis
> Li Zhi frames historical change as an argument against fixed moral
> authority. Compare with [[Chen-Zilong]]'s more cautious defense of
> classical precedent in the Restoration debates.

> [!question] Open Question
> Did Li Zhi's critics read this as political heterodoxy or purely as
> philosophical pragmatism? Check secondary sources on the [[Fen-Shu]]
> burning.
```

## Exercise

> [!example] Practice Task
> Open [[Fen-Shu]] and add your own annotation using the three callout types above. Quote one passage directly, write a brief analysis in a `[!note]` callout, and pose at least one follow-up question in a `[!question]` callout. Link any people or texts mentioned to their vault entries.
