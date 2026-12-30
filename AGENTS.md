# Editorial instructions

Follow the approved editorial direction in docs/FORMAT.md; keep unresolved implementation contracts provisional. Use YAML compatible with JSON and Markdown with YAML frontmatter for publications. Keep contexts inside their originating material; do not create parallel context/source trees. Use original examples or verified public-domain/licensed material. Do not add build infrastructure or migrate the existing dictionary yet.

Collections and publications are one editorial-material entity identified by language and stable slug; do not assign UUIDs. Context identity follows the known-app normalized-text `content_hash` contract and one context may be included in multiple materials. Resolve slug collisions explicitly without overwriting either material's contents. Verify provenance and permission before open publication; keep attribution in `sourceRefs` when applicable.

## Editorial skills

Use [add-lexical-units](.agents/skills/add-lexical-units/SKILL.md) when adding, reviewing or enriching lexical entries.

## Corpus organization

Keep editorial materials under their language directory. Use `topics/`, `grammar/` and `vocabulary/` for thematic/communicative, grammar and extended vocabulary learning materials. Put work-specific materials in `books/<work-slug>/`, `movies/<work-slug>/` or `series/<work-slug>/`; put song materials in `songs/<artist-slug>/`; third-party author publications in `publications/<author-slug>/<year>/<month>/`; and sequential learning materials in `courses/`. Do not create empty directories. Material identity is the language plus stable frontmatter slug, regardless of file location; moving a file does not change its slug or contents.

Do not invent an author or infer one from the directory. Before open publication, verify source and reuse permission, retain required author/source attribution and license terms, and distinguish a song performer from its songwriter. Reproduce protected song text or translations only when permission or license allows it. For single-word lexical entries, `forms` is required for new or edited entries and must be `[]` when no forms apply; it remains optional for multiword entries. See `docs/FORMAT.md` for the detailed contract.

## Editorial documents

Editorial documents share language, slug, title, description, tags, authorship, kind and publication metadata. `type` selects structure (`set` or `collection`); `kind` is an open-ended editorial purpose, not a structural type. An absent `type` means `set` for existing files. Identity is `(language, slug)`, independent of path; do not assign UUIDs.

A set owns its Markdown, lexical links and contexts. A collection owns its description, tags and ordered `members`; references can use a slug string or a mapping with required `slug` and optional `language`, `title`, and `description`. Omitted member language defaults to the collection language. Display overrides are local to that collection and do not mutate the target. Nested collections and membership in multiple collections are allowed. Cycles between distinct collections are valid; do not author missing targets, repeated members within one collection, or self-links. Collections expose their direct members only. Keep courses, tracks, books and thematic groupings as ordinary collections rather than creating special document types. Follow `docs/FORMAT.md` for examples and details.
