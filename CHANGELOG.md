# Changelog

## 1.5.0 (2026-12-03)

These changes come from one job: translating an English research report of about 250 lines, with 180 citation markers and a 52-entry source list, into Russian.

- `translate` mode in `SKILL.md` has a routing table for material that a rewrite never has to decide about: quotations, titles of works, source lists and citation markers, names and terms with no established spelling, numbers and units, and facts the target grammar needs that the source never states.
- `references/russian.md` has a new section, Translating into Russian. A past-tense verb, a declined surname, and «я нашёл» each assert a person's gender. The translation asserted it for five people whose gender the report never gives, and none of them was on its review list.
- Dashes: a colon put where a тире is required is now named as an error next to «является», and a long Russian text with no тире is a prompt to look for the ones that were avoided. The translation had two such colons, and its tool check reported "0 em dashes" as a clean result.
- Coined words: the check now covers adjectives built from a name or a loanword («афродизиакальный»), and spellings that read as another word («лазер» for Latin *laser*, «уже» for "narrower").
- False friends and calques: evidence and «доказательство», anecdote and «анекдот», thesis and «диссертация», "this suggests that" and «это предполагает, что».
- Conventions: Roman numerals for centuries, «до н. э.», «ок.», «и др.», and ranges written in full.
- The edit check says how to count a translated item whose form changed ("1,500" and «1500»), and to do the countable rows with a tool on a long text when one is available.
- The Choices to review list now includes the facts that the target grammar made the translator supply, and whether the quotations are the translator's own rendering.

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
