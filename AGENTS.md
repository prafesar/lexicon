# Editorial instructions

Follow the approved editorial direction in docs/FORMAT.md; keep unresolved implementation contracts provisional. Use YAML compatible with JSON and Markdown with YAML frontmatter for publications. Keep contexts inside their originating material; do not create parallel context/source trees. Use original examples or verified public-domain/licensed material. Do not add build infrastructure or migrate the existing dictionary yet.

Collections and publications are one editorial-material entity identified by language and stable slug; do not assign UUIDs. Context identity follows the known-app normalized-text `content_hash` contract and one context may be included in multiple materials. Resolve slug collisions explicitly without overwriting either material's contents. Verify provenance and permission before open publication; keep attribution in `sourceRefs` when applicable.

## Editorial skills

Use [add-lexical-units](.agents/skills/add-lexical-units/SKILL.md) when adding, reviewing or enriching lexical entries.
