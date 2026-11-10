# Changelog

## 1.4.0 (2026-11-10)

- Added `references/technical.md` for READMEs, docs, PR descriptions, commit messages, and reports. It covers certainty words that have no evidence beside them, compressed syntax, spec-ese, and a newcomer read for text that describes something that just changed.
- Added an edit check to `SKILL.md`: a table for finding what an edit dropped, invented, or changed (numbers, names, quotations, rankings, scope words, conditions, claims) and for catching sentences that got shorter but harder to read. The same table reviews an edit made by someone else.
- Added the stating-or-staging test, the slot pass (headings, first sentence, paragraph closers, one-sentence paragraphs), a `Factual questions` section for contradictions, output rules for drafts and for embedded use, and rules for writing detect-mode findings.
- Catalog: new entries for deferred nouns, dressed metaphors, announced labels, and welded epigrams, and earned-when conditions on several existing entries.
- A review of text the agent wrote itself is reported as not independent.
- Routing: the fiction trigger no longer fires on a past-tense anecdote, the Russian trigger names Russian instead of any Cyrillic text, and the workflow lists the context profiles, so a short task can pick one without loading the catalog.
- The per-pattern severity lists and the pattern-maintenance rules moved from `SKILL.md` to `references/patterns.md`, the source list moved to `NOTICE.md`, and the release history moved to this file.
- Source: declauding 0.13.2 by Oskar Austegard (MIT). Its scripts, model profiles, and annotated HTML mode are not included.

## 1.3.0 (2026-11-04)

Split the skill into a core `SKILL.md` and five reference files read on demand, so a task loads only the rules it needs; added `references/fiction.md` (what changes for fiction, stock comparisons, canon claims), `translate` mode with a Choices to review list, and the context-fit check for set phrases, rare word senses, and borrowed folklore; ported Avoid AI Writing's catalog changes through 2026-11-03, which replace unmeasured frequency claims with HAP-E counts or drop them, Use conversational language 1.12, and four blader/humanizer patterns; named the real source projects in place of archive file names.

## 1.2.0 (2026-10-30)

Removed references to the upstream detector script, which this skill does not include; rewrote the universal style rules and structural markers as review prompts consistent with the editing contract; replaced the flat AI-vocabulary list with a pointer to the tiered tables; banned em dashes except where Russian grammar requires a тире (en dashes allowed for ranges); expanded the Russian-language section.
