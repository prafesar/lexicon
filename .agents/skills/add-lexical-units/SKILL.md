---
name: add-lexical-units
description: Add, review and enrich lexical entries in the editorial corpus, including meanings, translations, grammatical forms and usage examples.
---

# Add lexical units

Follow `AGENTS.md` and `docs/FORMAT.md`. Preserve the existing corpus structure and data formats.

## Workflow

1. Identify the language, canonical form and intended meanings.
2. Search existing entries, including spelling variants and grammatical forms.
3. Extend an existing entry when appropriate instead of creating a duplicate. A shared form, including a match with another entry's canonical text, is not sufficient evidence of duplication or grounds for merging entries.
4. Create or update the lexical YAML file in the corresponding alphabetical directory.
5. Review linguistic accuracy, references and consistency before proposing changes.

## Lexical unit boundaries

- Choose the smallest natural, independently reusable lexical unit that preserves the intended meaning. Length alone is not a criterion.
- Distinguish lexical units from usage patterns, productive grammatical constructions and complete example utterances.
- Omit predictable surrounding verbs, articles, complements and placeholder arguments when they are not essential to the lexical identity or meaning.
- Preserve idioms, phrasal verbs, fixed expressions and conventional formulas as complete units when shortening would lose their meaning, naturalness or learning value. Retain argument placeholders when needed to represent an essential construction.
- Keep typical usage patterns and full examples in editorial materials and contexts rather than creating separate lexical entries for every realization of the same unit.
- Search for an existing entry with the intended meaning before adding a longer expression or replacing an existing entry. Do not merge entries solely because their texts overlap.

Examples:

| Candidate | Preferred treatment |
| --- | --- |
| `have a soft spot for someone or something` | Use `soft spot` for the figurative noun meaning; illustrate `have a soft spot for` in contexts. |
| `I've always had a soft spot for dogs.` | Keep as a context, linked to the relevant lexical unit. |
| `out of the blue` | Preserve the complete idiom. |
| `beat around the bush` | Preserve the complete idiom; the verb and article are essential to its conventional form. |
| `take something into account` | Preserve the idiomatic construction `take into account`, retaining the argument pattern in usage examples. |

When correcting existing entries, preserve valid meanings and original contexts, update affected editorial references, and verify that no dangling references remain. Leave ambiguous cases unchanged and report them. Do not perform unrelated bulk rewrites.

## Meanings

- Prioritize common contemporary usage and practical learning value.
- Distinguish meanings when they differ semantically or grammatically.
- Use stable, descriptive meaning keys.
- Provide natural and accurate translations.
- Preserve existing valid meanings and their keys.
- Prefer simple definitions written in the language of the entry.
- Add distractors only when they are useful and unambiguously incorrect.

## Grammatical forms

For every new or updated single-word entry, explicitly populate `forms` with common grammatical forms relevant to its represented meanings.

Include:

- Regular and irregular inflections.
- Applicable conjugation, declension and comparison forms.
- Common spelling variants.

Use an empty array (`forms: []`) when no additional forms apply.

Exclude:

- The canonical form already present in `text`.
- Duplicate forms within the entry.
- Derived words that constitute separate lexical units.
- Analytical constructions and obsolete or marginal variants.

For multiword lexical units, grammatical forms are optional and should normally be omitted when creating new entries. Preserve valid existing forms.

Keep `forms` as a plain array of strings. Do not introduce morphological metadata or require forms to be globally unique. For example, `saw` can be both a form of `see` and a separate lexical entry.

Enrich existing entries progressively as they are edited; do not perform a bulk rewrite solely to populate forms.

## Contexts and enrichment

- Prefer natural, reusable examples that illustrate the intended meaning.
- Provide idiomatic translations rather than mechanical word-for-word translations.
- Use existing tags when appropriate.
- Add new tags only when they have reusable editorial value.
- Use `soundsLike` only for meaningful pronunciation relationships with existing entries.
- Respect source attribution and copyright requirements.

## Final review

Verify that:

- No unnecessary duplicate entry is introduced; shared forms alone do not establish duplication.
- The entry is a minimal natural lexical unit, not an unnecessarily expanded usage pattern or example; essential fixed expressions remain intact.
- The canonical form, slug and file location are consistent.
- Meanings, translations and grammatical forms are accurate.
- Single-word entries explicitly contain `forms`.
- Referenced tags and lexical slugs exist.
- YAML is valid and compatible with the documented format.

Report uncertainties rather than inventing linguistic data.

Do not modify corpus formats, application code or import infrastructure as part of routine lexical editing.
