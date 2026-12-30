# Editorial corpus format

Approved editorial direction; implementation contracts remain provisional until A3 validation.

## Layout
Keep the corpus organized by language under `languages/<language-code>/`. Within each language, place thematic and communicative materials in `topics/<slug>.md`, grammar materials in `grammar/<slug>.md`, and extended vocabulary learning materials in `vocabulary/<slug>.md`. Materials about works live with their work: `books/<work-slug>/`, `movies/<work-slug>/` and `series/<work-slug>/`. Song materials live under `songs/<artist-slug>/`; third-party authored publications live under `publications/<author-slug>/<year>/<month>/`; sequential learning materials live under `courses/`. Create directories only when they contain material. Keep alphabetic lexicon YAML, source YAML, tags and other work metadata in their existing language-scoped locations.

Editorial documents are authored as Markdown with YAML frontmatter. Their shared metadata includes `language`, stable `slug`, `title`, optional `description`, `tags`, optional authorship metadata, open-ended editorial `kind`, and optional publication information such as `publishedAt`. `type` selects the document structure; it does not describe editorial purpose. `type: set` is a standalone material with its own Markdown, lexical links and contexts. `type: collection` has its own description and ordered `members` links to other editorial documents. For existing documents, an omitted `type` means `set`; no bulk rewrite is needed. A document is identified by `(language, slug)`, independent of title or file path. Moving it does not change its identity or contents. UUIDs are not used for editorial documents or contexts. YAML is JSON-compatible editorial input; JSON is the intended distribution format. Contexts stay in their originating set; no parallel context tree.

### Collections

A collection's `members` array defines its order. A member may be written as a slug string when it uses the collection's language, or as a mapping with required `slug` and optional `language`, `title`, and `description`:

```yaml
---
slug: express-yourself
type: collection
kind: course
title: Express Yourself
description: Как выражать свои мысли на английском.
tags: [communication, opinion]
members:
  - express-yourself-expressing-opinions
  - slug: express-yourself-clarifying-thoughts
    title: That's not quite what I mean
    description: Учимся уточнять мысль.
---
```

The short form inherits the collection language. The expanded form also defaults `language` to the collection language. Member title and description are local display overrides; they never edit the referenced document. Collections may contain sets or other collections, and a document may belong to multiple collections. Reject missing targets, self-links and repeated members within one collection. Cycles between distinct collections are allowed; members are exposed directly, without recursive aggregation. Resolve every reference by `(language, slug)`, never by file path. Collections own their tags; tags are not inherited from members.

Use the same collection structure for a course sequence, a learning track, selected book readings, or thematic materials. For example:

```yaml
# Learning track
---
slug: confident-speaking
type: collection
kind: track
title: Confident Speaking
members: [express-yourself, handling-problems-and-support]
---
```

```yaml
# Book readings and thematic materials
---
slug: alice-reading-plan
type: collection
kind: book
title: Alice in Wonderland: Reading Plan
members:
  - slug: reading-alice
    title: Read with vocabulary notes
---
```

```yaml
---
slug: expressing-uncertainty
type: collection
kind: topic
title: Expressing Uncertainty
members: [expressing-doubt, estimates-and-uncertainty]
---
```

These are editorial uses of the same collection structure; do not add course-, book-, or track-specific document types.

## Lexicon and contexts
Lexical entries retain slug, text, forms (plain array; see the editorial rule below), meanings (key, partOfSpeech, translations, optional tags), and optional contexts. Forms must correspond to represented meanings. Translations are language-keyed arrays. Contexts use text, translations, optional tags and notes (Markdown). Inline Markdown emphasis is permitted in context text; identity uses normalized plain text, not formatting. Sources may have description (Markdown). Source hierarchy is inherited from containing material. A material is identified by its language and stable slug, independent of title and file path. Material and context UUIDs are not required.

Context identity follows the existing known-app `content_hash` contract: normalize the ordinary text after removing Markdown markup, apply Unicode NFC, trim leading/trailing whitespace, collapse whitespace runs to one space, preserve case and punctuation, then SHA-256 the JSON tuple `["nabyta/content-hash", 1, "en", normalizedText]`. The language component is currently fixed to `en` by that contract. A context may appear in multiple materials; identical content hashes identify the same original text across those inclusions. Translation, tags and notes are not part of this content hash.

When a person copies an editorial context, the copy's provenance hash records the original context and is immutable. Its current-content hash is calculated from the copy's current text and changes when that text is edited. These hashes serve different purposes and must not be conflated. Tags may describe themes or grammatical constructions.

### Editorial rules for forms

For every new or edited single-word lexical entry, `forms` is required and must explicitly list common grammatical forms and common spelling variants relevant to its represented meanings. Use `forms: []` when no additional forms apply. Keep the field a plain array of strings; exclude the canonical text, duplicate values, derived lexical units and analytical constructions. Existing entries may omit `forms` until edited; this rule does not require a bulk rewrite.

For multiword entries, `forms` remains optional; normally omit it for new entries and preserve valid existing forms. A form matching another entry's canonical text or forms is not sufficient evidence of duplication or grounds for merging entries. Forms need not be globally unique.

These are editorial requirements, not a new implementation contract. `forms` is optional for multiword entries and required only for new or edited single-word entries.

### Optional lexical enrichment

- `definition`: string on a meaning, written in the language of the lexical entry. Explain the concept in simple, natural language suitable for speech; avoid circular definitions where practical.
- `distractors`: language-keyed arrays of plausible incorrect translations on a meaning, with the same shape as `translations`. Correct translations remain exclusively in `translations`. For whole-entry Yes/No questions, exclude candidates that are valid translations of any meaning of that entry, including meanings not selected for the question. Editorial distractors are optional; existing question generation may be used when none are suitable.
- `soundsLike`: array of lexical slugs on the entry, referencing other entries in the same language. Use for homophones and easily confused pronunciations; no phonetic scores or separate relation model. Do not reference the entry itself. References must resolve in the corpus; reciprocal links may be authored explicitly. For entries with multiple pronunciations, avoid implying that every pronunciation matches.

All three fields are optional. A3 should preserve them in distribution data; audio lessons, monolingual practice and pronunciation exercises are not required for A3. See bank.yaml and accept.yaml / except.yaml for examples.

## Sets
Sets can hold thematic articles, vocabulary materials, or authored learning content. Their Markdown body retains the author's organization; optional study supplements live in frontmatter: `lexicon` (ordered lexical slugs), `contexts`, `contextFilters`, and `sourceRefs`. `kind` is an open editorial classification (for example `comparison`, `construction`, `expression`, `topic`, or `lesson`); it does not create behavior or a new structural type. Lexicon is presented as compact links to cards; contexts are the main study list. Inline lexical links use `[[lexical-slug|display text]]` or `[[lexical-slug]]`, so they remain stable when files move. Named collections are explicit ordered membership lists, not filters. Context filters and source references remain optional metadata.

Use `topics/`, `grammar/` and `vocabulary/` according to the material's primary learning purpose. Put a work-specific reading or viewing material inside that work's directory. Use `publications/<author-slug>/<year>/<month>/<slug>.md` only when the third-party author's identity is established; do not infer or invent an author. Use `songs/<artist-slug>/<slug>.md` for song materials, where the artist slug identifies the performer and does not imply song authorship. A path is organizational metadata, not part of material identity.

Only explicitly authored contexts enter the catalog; do not extract Markdown examples, incorrect sentences, grammar patterns or exercise answers automatically. Preserve author grouping in the body. Support ordinary Markdown, headings, nested lists, emphasis, tables, links, and a small Obsidian-style callout subset (info, tip, warning, example); folded answers use `> [!example]-`. No lesson-specific directives or progress. Publication links use stable slugs independent of physical file paths; provisional relative Markdown links in authoring files must resolve to stable application routes at compilation. No separate relationship graph. Safe rendering is required.

Sets and collections reuse shared editorial-document links, collection actions and free practice by editorial selection; no embedded lesson engine. Guest practice is temporary, separate from personal FSRS. Frontmatter `lexicon` contains ordered stable lexical slugs; `sourceRefs` records provenance and citations, not context identity. If two documents have the same language and slug, resolve the editorial collision explicitly while preserving both intended contents; never silently replace an existing document.

## Provenance
Distinguish context identity from editorial provenance (origin or source citations in `sourceRefs` or article body). Before open publication, verify that the material is original or that its license/public-domain status permits reuse, and record the author, source, attribution and license where required. A public repository or an earlier publication by itself does not establish reuse permission. For third-party publications, preserve author attribution and license terms. For song materials, identify the performer and the songwriter where known; do not assume the performer owns the composition. Reproduce lyrics, translations or other protected song text only when the applicable permission or license allows it, and preserve required attribution. No bulk import of private archives, PDFs or transcripts.

When an editorial context is copied into personal knowledge, its origin hash is immutable provenance. Its current-content hash is recomputed from the person's present text and changes on edits. Neither hash is a material or context UUID.

No schema, build infrastructure, dictionary migration or deployment in this branch.
