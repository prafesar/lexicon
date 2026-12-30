# Editorial corpus format

Approved editorial direction; implementation contracts remain provisional until A3 validation.

## Layout
Language directories contain alphabetic lexicon YAML, source YAML (books, movies, series, quotes), tags.yaml and publications/year/month/day-slug.md. Publications and collections are one editorial-material entity, authored as Markdown with YAML frontmatter. YAML is JSON-compatible editorial input; JSON is the intended distribution format. Contexts stay in their originating material; no parallel context tree.

## Lexicon and contexts
Lexical entries retain slug, text, optional forms (plain array), meanings (key, partOfSpeech, translations, optional tags), and optional contexts. Forms must correspond to represented meanings. Translations are language-keyed arrays. Contexts use text, translations, optional tags and notes (Markdown). Inline Markdown emphasis is permitted in context text; identity uses normalized plain text, not formatting. Sources may have description (Markdown). Source hierarchy is inherited from containing material. A material is identified by its language and stable slug, independent of title and file path. Material and context UUIDs are not required.

Context identity follows the existing known-app `content_hash` contract: normalize the ordinary text after removing Markdown markup, apply Unicode NFC, trim leading/trailing whitespace, collapse whitespace runs to one space, preserve case and punctuation, then SHA-256 the JSON tuple `["nabyta/content-hash", 1, "en", normalizedText]`. The language component is currently fixed to `en` by that contract. A context may appear in multiple materials; identical content hashes identify the same original text across those inclusions. Translation, tags and notes are not part of this content hash.

When a person copies an editorial context, the copy's provenance hash records the original context and is immutable. Its current-content hash is calculated from the copy's current text and changes when that text is edited. These hashes serve different purposes and must not be conflated. Tags may describe themes or grammatical constructions.

### Editorial rules for forms

For every new or edited single-word entry, explicitly populate `forms` with common grammatical forms and common spelling variants relevant to its represented meanings. Use `forms: []` when no additional forms apply. Keep the field a plain array of strings; exclude the canonical text, duplicate values, derived lexical units and analytical constructions.

For multiword entries, `forms` remains optional; normally omit it for new entries and preserve valid existing forms. A form matching another entry's canonical text or forms is not sufficient evidence of duplication or grounds for merging entries. Forms need not be globally unique.

These are editorial requirements, not a new implementation contract. Existing entries may omit the field until edited; no bulk rewrite is required.

### Optional lexical enrichment

- `definition`: string on a meaning, written in the language of the lexical entry. Explain the concept in simple, natural language suitable for speech; avoid circular definitions where practical.
- `distractors`: language-keyed arrays of plausible incorrect translations on a meaning, with the same shape as `translations`. Correct translations remain exclusively in `translations`. For whole-entry Yes/No questions, exclude candidates that are valid translations of any meaning of that entry, including meanings not selected for the question. Editorial distractors are optional; existing question generation may be used when none are suitable.
- `soundsLike`: array of lexical slugs on the entry, referencing other entries in the same language. Use for homophones and easily confused pronunciations; no phonetic scores or separate relation model. Do not reference the entry itself. References must resolve in the corpus; reciprocal links may be authored explicitly. For entries with multiple pronunciations, avoid implying that every pronunciation matches.

All three fields are optional. A3 should preserve them in distribution data; audio lessons, monolingual practice and pronunciation exercises are not required for A3. See bank.yaml and accept.yaml / except.yaml for examples.

## Publications
Markdown body is a complete article or short teaser, not a structured lesson. YAML frontmatter contains slug, title, publishedAt (quoted date), optional kind, tags, lexicon (array of lexical slugs), contexts, contextFilters and sourceRefs. All study supplements are optional. Kinds initially include comparison, construction, expression and topic; they classify content, not behavior. Dates in prototypes are illustrative. Lexicon is presented as compact links to cards; contexts are the main study list. Named collections are filters, not explicit membership lists. Context filters and source references are provisional shapes illustrated by examples.

Only explicitly authored contexts enter the catalog; do not extract Markdown examples, incorrect sentences, grammar patterns or exercise answers automatically. Preserve author grouping in the body. Support ordinary Markdown, headings, nested lists, emphasis, tables, links, and a small Obsidian-style callout subset (info, tip, warning, example); folded answers use `> [!example]-`. No lesson-specific directives or progress. Publication links use stable slugs independent of physical file paths; provisional relative Markdown links in authoring files must resolve to stable application routes at compilation. No separate relationship graph. Safe rendering is required.

Publications and source pages reuse shared lists, collection actions and free practice by editorial selection; no embedded lesson engine. Guest practice is temporary, separate from personal FSRS. Frontmatter `lexicon` contains ordered stable lexical slugs; `sourceRefs` records provenance and citations, not context identity. Do not invent UUIDs for a material or context. If two source materials have the same language and slug, resolve the editorial collision explicitly in one material while preserving both intended contents; never silently replace the existing publication.

## Provenance
Distinguish context identity from editorial provenance (origin or source citations in `sourceRefs` or article body). Before open publication, verify that the material is original or that its license/public-domain status permits reuse, and record attribution and license where required. A public repository or an earlier publication by itself does not establish reuse permission. No bulk import of private archives, PDFs or transcripts.

When an editorial context is copied into personal knowledge, its origin hash is immutable provenance. Its current-content hash is recomputed from the person's present text and changes on edits. Neither hash is a material or context UUID.

No schema, build infrastructure, dictionary migration or deployment in this branch.
