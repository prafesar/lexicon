# Editorial corpus format

Approved editorial direction; implementation contracts remain provisional until A3 validation.

## Layout
Language directories contain alphabetic lexicon YAML, source YAML (books, movies, series, quotes), tags.yaml and publications/year/month/day-slug.md. YAML is JSON-compatible editorial input; JSON is the intended distribution format. Contexts stay in their originating material; no parallel context tree.

## Lexicon and contexts
Lexical entries retain slug, text, optional forms (plain array), meanings (key, partOfSpeech, translations, optional tags), and optional contexts. Forms must correspond to represented meanings. Translations are language-keyed arrays. Contexts use text, translations, optional tags and notes (Markdown). Inline Markdown emphasis is permitted in context text; identity uses normalized plain text, not formatting. Sources may have description (Markdown). Source hierarchy is inherited from containing material. Source identity must be independent of file moves; context identity is normalized text plus source identity. Exact normalization, hash algorithm, stable sense/source identifiers and duplicate conflict handling remain A3 decisions. No global lexical-context relation; local sense association is optional and its mechanism remains open. Tags may describe themes or grammatical constructions.

## Publications
Markdown body is a complete article or short teaser, not a structured lesson. YAML frontmatter contains slug, title, publishedAt (quoted date), optional kind, tags, lexicon (array of lexical slugs), contexts, contextFilters and sourceRefs. All study supplements are optional. Kinds initially include comparison, construction, expression and topic; they classify content, not behavior. Dates in prototypes are illustrative. Lexicon is presented as compact links to cards; contexts are the main study list. Named collections are filters, not explicit membership lists. Context filters and source references are provisional shapes illustrated by examples.

Only explicitly authored contexts enter the catalog; do not extract Markdown examples, incorrect sentences, grammar patterns or exercise answers automatically. Preserve author grouping in the body. Support ordinary Markdown, headings, nested lists, emphasis, tables, links, and a small Obsidian-style callout subset (info, tip, warning, example); folded answers use `> [!example]-`. No lesson-specific directives or progress. Publication links use stable slugs independent of physical file paths; provisional relative Markdown links in authoring files must resolve to stable application routes at compilation. No separate relationship graph. Safe rendering is required.

Publications and source pages reuse shared lists, collection actions and free practice by editorial selection; no embedded lesson engine. Guest practice is temporary, separate from personal FSRS.

## Provenance
Distinguish context source identity from editorial provenance (origin or source citations in article body). Use original examples or verified licensed/public-domain material; record attribution and license where required. No bulk import of private archives, PDFs or transcripts.

No schema, build infrastructure, dictionary migration or deployment in this branch.
