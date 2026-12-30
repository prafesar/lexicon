# Editorial corpus format

Approved editorial direction; implementation contracts remain provisional until A3 validation.

## Layout
Keep the corpus organized by language under `languages/<language-code>/`. Within each language, place thematic and communicative materials in `topics/<slug>.md`, grammar materials in `grammar/<slug>.md`, and extended vocabulary learning materials in `vocabulary/<slug>.md`. Materials about works live with their work: `books/<work-slug>/`, `movies/<work-slug>/` and `series/<work-slug>/`. Song materials live under `songs/<artist-slug>/`; third-party authored publications live under `publications/<author-slug>/<year>/<month>/`; sequential learning materials live under `courses/`. Create directories only when they contain material. Keep alphabetic lexicon YAML, source YAML, tags and other work metadata in their existing language-scoped locations.

Materials and collections are one editorial-material entity, authored as Markdown with YAML frontmatter. A material is identified by language and stable `slug`, independent of its title or file path. Moving it must not change its slug or contents. YAML is JSON-compatible editorial input; JSON is the intended distribution format. Contexts stay in their originating material; no parallel context tree.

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

## Publications
Markdown body is a complete article or short teaser, not a structured lesson. YAML frontmatter contains slug, title, publishedAt (quoted date), optional kind, tags, lexicon (array of lexical slugs), contexts, contextFilters and sourceRefs. All study supplements are optional. Kinds initially include comparison, construction, expression and topic; they classify content, not behavior. Dates in prototypes are illustrative. Lexicon is presented as compact links to cards; contexts are the main study list. Named collections are filters, not explicit membership lists. Context filters and source references are provisional shapes illustrated by examples.

Use `topics/`, `grammar/` and `vocabulary/` according to the material's primary learning purpose. Put a work-specific reading or viewing material inside that work's directory. Use `publications/<author-slug>/<year>/<month>/<slug>.md` only when the third-party author's identity is established; do not infer or invent an author. Use `songs/<artist-slug>/<slug>.md` for song materials, where the artist slug identifies the performer and does not imply song authorship. A path is organizational metadata, not part of material identity.

Only explicitly authored contexts enter the catalog; do not extract Markdown examples, incorrect sentences, grammar patterns or exercise answers automatically. Preserve author grouping in the body. Support ordinary Markdown, headings, nested lists, emphasis, tables, links, and a small Obsidian-style callout subset (info, tip, warning, example); folded answers use `> [!example]-`. No lesson-specific directives or progress. Publication links use stable slugs independent of physical file paths; provisional relative Markdown links in authoring files must resolve to stable application routes at compilation. No separate relationship graph. Safe rendering is required.

Publications and source pages reuse shared lists, collection actions and free practice by editorial selection; no embedded lesson engine. Guest practice is temporary, separate from personal FSRS. Frontmatter `lexicon` contains ordered stable lexical slugs; `sourceRefs` records provenance and citations, not context identity. Do not invent UUIDs for a material or context. If two source materials have the same language and slug, resolve the editorial collision explicitly in one material while preserving both intended contents; never silently replace the existing publication.

## Provenance
Distinguish context identity from editorial provenance (origin or source citations in `sourceRefs` or article body). Before open publication, verify that the material is original or that its license/public-domain status permits reuse, and record the author, source, attribution and license where required. A public repository or an earlier publication by itself does not establish reuse permission. For third-party publications, preserve author attribution and license terms. For song materials, identify the performer and the songwriter where known; do not assume the performer owns the composition. Reproduce lyrics, translations or other protected song text only when the applicable permission or license allows it, and preserve required attribution. No bulk import of private archives, PDFs or transcripts.

When an editorial context is copied into personal knowledge, its origin hash is immutable provenance. Its current-content hash is recomputed from the person's present text and changes on edits. Neither hash is a material or context UUID.

No schema, build infrastructure, dictionary migration or deployment in this branch.
