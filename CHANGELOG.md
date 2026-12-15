# Changelog

## 1.6.0 (2026-12-14)

- New `summarize` mode and `references/summarizing.md`. Where the wording is the claim (an error, a fault, a hedge, a number, a decision), a summary quotes the source and says who is speaking; the rest is paraphrased. The file also covers what the summarizer read, negative claims, disputes between sources, and checks for quotations and hardened claims. It comes from two research syntheses. In the first, a relay turned a mismatch with one day's snapshot into the numbers being "off". In both, the synthesis reported a disagreement that the researchers did not have.
- In 18 test relays of two researchers' notes (Sonnet 5.5), the 11 replies written with the skill loaded quoted the notes exactly 5 to 8 times each, and the 7 written without it once each; 9 of the 11 said what they left out, and none of the 7 did. Both groups kept the notes' hedges about equally often, and nobody graded the summaries. Only 5 of the 11 included the `Verification` block.
- Translation, from an English-to-Russian translation of an eight-page software guide that was reviewed with 1.5.0:
  - A terms-first step with a collision check. One rendering was the Russian twin of an identifier that named something else, and it passed every check 1.5.0 had.
  - A path for reviewing a translation that already exists.
  - A routing row for a prompt or instruction block addressed to a model.
  - A default for «ты» or «вы» when the source language has no such choice.
  - A search command for the Russian final pass, with a note on which shapes it cannot find. On the guide's first-draft pages it returned 64 hits in 1,296 lines, among them both misplaced colons and all three uses of «позволять» that the review had found.
- The edit check has a row for names or figures that trade places, and asks for a proofread of the seams an edit leaves.
- Two detector citations in `SKILL.md` now say what their sources measured. Avoid AI Writing corrected both in 3.40.0: Jabarian & Imas tested one open-source detector, and Cheng et al. measured a drop in true-positive rate under detector-guided paraphrasing.
- Catalog, folded into existing entries: the single trailing participle and the ", which means" tail (Superficial -ing analyses); stock figures where a literal phrase was available (Dressed metaphor); a benefit with an unnamed cost denied, and "less like X, more like Y" (Promotional language); working names used as established terms (Novelty inflation); test matrices and verification history in user docs (Diff-anchored writing); source-availability hedges now lead Cutoff disclaimers. `references/technical.md` has a row for an arrow or a plus sign standing in for a verb.
- Commit subjects and PR titles stay within about 70 characters.
- `references/technical.md` asks a results write-up to say how each finding is known (counted, seen, reasoned, or reported), and keeps a small count as a count. `references/conversational.md` asks a reply to answer the kind of message it got. Both were written for this skill.
- The frontmatter description names summaries and relays. Its wording is otherwise unchanged from 1.5.0.
- Sources: selected entries from Avoid AI Writing 3.39.0 to 3.42.0 and declauding 0.14.0 to 0.20.0, and one rule from Use conversational language 1.15. Not ported from Avoid AI Writing: the detector, validator, receipts and structure mode; the move from zero em dashes to register-based guidance; the Tier 2 watch words; the additions to notability name-dropping and significance inflation; the minimizer contrasts; and the new rationale for Tier 1A. Not ported from declauding: the linter, the design register, the claudisms variants, and the other changes to its workflow steps. Not ported: anti-slop's new copywriting patterns, and the other changes in Use conversational language 1.13 to 1.16.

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
