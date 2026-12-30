# Editorial instructions

Follow the approved editorial direction in docs/FORMAT.md; keep unresolved implementation contracts provisional. Use YAML compatible with JSON and Markdown with YAML frontmatter for publications. Keep contexts inside their originating material; do not create parallel context/source trees. Use original examples or verified public-domain/licensed material. Do not add build infrastructure or migrate the existing dictionary yet.

Collections and publications are one editorial-material entity identified by language and stable slug; do not assign UUIDs. Context identity follows the known-app normalized-text `content_hash` contract and one context may be included in multiple materials. Resolve slug collisions explicitly without overwriting either material's contents. Verify provenance and permission before open publication; keep attribution in `sourceRefs` when applicable.

## Editorial skills

Use [add-lexical-units](.agents/skills/add-lexical-units/SKILL.md) when adding, reviewing or enriching lexical entries.

## Corpus organization

Keep editorial materials under their language directory. Use `topics/`, `grammar/` and `vocabulary/` for thematic/communicative, grammar and extended vocabulary learning materials. Put work-specific materials in `books/<work-slug>/`, `movies/<work-slug>/` or `series/<work-slug>/`; put song materials in `songs/<artist-slug>/`; third-party author publications in `publications/<author-slug>/<year>/<month>/`; and sequential learning materials in `courses/`. Do not create empty directories. Material identity is the language plus stable frontmatter slug, regardless of file location; moving a file does not change its slug or contents.

Do not invent an author or infer one from the directory. Before open publication, verify source and reuse permission, retain required author/source attribution and license terms, and distinguish a song performer from its songwriter. Reproduce protected song text or translations only when permission or license allows it. For single-word lexical entries, `forms` is required for new or edited entries and must be `[]` when no forms apply; it remains optional for multiword entries. See `docs/FORMAT.md` for the detailed contract.
