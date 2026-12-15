# Technical and report prose

Read this file when the text reports on code, data, or work done: a README or doc page, a PR description, a commit message, a postmortem, a results write-up, release notes, a status or session report, including one about your own work. The editing contract in `SKILL.md` governs everything here.

Prose that has been cleaned of stock phrasing tends to come out flat, sure of itself, and compressed. That prose has tells of its own. They are common in short technical texts, this skill's own rewrites drift into them, and no word list finds them, because every word in them is ordinary.

Most of this file is adapted from declauding, a prose-editing skill by Oskar Austegard (`oaustegard/claude-skills`, MIT; see `NOTICE.md`).

Each check below is keyed to a shape you can see. A match is a candidate, not a verdict: the gates in `SKILL.md` still decide, and every shape has a use that is earned.

## Stated or settled

`SKILL.md` asks whether a sentence states its point or stages it. Flat technical prose needs the same question one step over: does the sentence state the finding, or perform having settled it? In the shapes below, an adverb, a courtroom word, a compound, or an absolute negative stands where the evidence should be.

| Shape | Looks like | Ask | Fix | Earned when |
| --- | --- | --- | --- | --- |
| Certainty adverb | "provably safe", "quietly dropped", "plainly wrong", "outright", "demonstrably", "structurally", "silently", "precisely" | The adverb makes a claim of its own: that a proof exists, that nobody was told, that the matter is obvious. Does the sentence show it? | Delete the adverb, or put what makes it true beside it. "The retry is provably safe" becomes "The retry is idempotent: the handler keys on the request id." | It names a contrast the reader can check: "silently" against a version that logs |
| Courtroom words for a program | "the guard refuses", "ruling", "verdict", "carve-out", "honors", "standing", "sanctioned" | Did anything adjudicate, or did code run? | Name the mechanism and its exit condition. "The guard refuses any caller without standing" becomes "The guard returns 403 when the token has no `write` scope." | The word is the system's own: a policy engine whose API says `deny`, an RFC's MUST |
| Verification compound | "byte-identical", "mutation-checked", "hand-verified", "cross-checked", "re-derived", "re-verified" | Is the method on the page? | Say what was run and what came back. "The rewrite is byte-identical and mutation-checked" becomes "`diff` reports no change. The mutation run killed 14 of 15." | The number or the diff is beside it. A "re-" verb is earned when the first pass is on the page and the second one disagreed with it |
| Adjective coined for a lack | "unwired", "ungated", "unguarded", "unmeasured", "vacuous", "inert" | What is missing, and where? Would the word exist outside this text? | Say what is missing. "Three of the paths are unguarded" becomes "Three of the paths have no length check before the index." | The field's own term ("unsatisfiable", an "unbuilt" target), or the absence is the finding and is named once before the detail |
| Absolute negative | "nothing in it does X", "no path reaches", "nowhere else for it to be", "nobody noticed" | What was searched, and how far? Do the grounds reach as far as the claim? | Say what was checked, or state the mechanism that rules the rest out. "Nothing in the fit varies with time" becomes "The fit has one parameter per cluster and none per week." | The scope is bounded and named, and the claim stays inside it ("none of the 46 chunks exceeds 0.57%"), or a mechanism makes it exhaustive ("the enum has three members and the switch covers all three") |

Where the grounds come from decides the fix:

- **Your own report:** write what you ran, what it returned, and how far you looked. If you did not run a check, say so.
- **Someone else's text, and the source shows the grounds:** move them beside the claim.
- **Someone else's text, and the source shows none:** keep the word and flag the gap. Deleting it would change how sure the author sounds, and the method is not yours to invent.

One adverb that carries a comparison is information; three in a paragraph is a register.

**Say how each result is known.** "The cache is never hit on cold start" reads the same whether you counted it, saw it once, or expect it from the code. In a results write-up, a postmortem, or a status report, give each finding its kind:

| The result was… | Write |
| --- | --- |
| Counted | The count with its denominator, and what was counted: "the skill loaded in 0 of 18 runs" |
| Seen, not counted | That it was seen, and where: "in both sessions I read". No rate, and no "always" |
| Reasoned from the code or the design, not run | That it is an expectation: "the handler has no retry, so a timeout should surface as a 504; I did not trigger one" |
| Reported by someone else | Who reported it, and whether you checked |

A small count stays a count: "2 of 3" is not "most runs", and it is not "67%".

A caveat does not take back what a sentence implies. If the sentence says more than you can support, rewrite the sentence; a disclaimer placed after it leaves the first reading in the reader's mind. In one test with a model as the reader, a warmly worded message was still read as a sign that the task could be solved, after an explicit statement that the message was random.

*Scope fence:* the labels are for findings a reader will act on. A changelog line or a one-line reply does not need one.

*Scope fence:* none of these words is banned, and the table is not a blocklist. "Never", "nothing", "refuses", and "silently" are right in sentences that show their grounds. Cutting them on sight removes true claims.

Why: these words borrow finality from places that have procedures for producing it (a proof, a court, a test run). A reader who trusts "re-verified" or "no path reaches" stops checking, and that is the cost when the grounds are missing.

Evidence: Louis Abraham's [load-bearing](https://github.com/louisabraham/load-bearing) project groups GitHub pull request descriptions by the words they use. The group written in this vocabulary (`plainly`, `quietly`, `refusal`, `re-derived`, `byte-identical`, `nobody`) grew from about 1% of the sample in early 2025 to 40% or more by mid-2026. People who choose this register land in that group too, so a high density of these words locates a register and says nothing about who wrote the text.

## Compressed syntax

A cleanup that aims only at brevity produces these shapes. Each packs a claim into fewer words than a reader can parse, and the fix makes the sentence longer. If a rewrite is shorter and takes longer to read, it is worse.

| Shape | Looks like | What it costs the reader | Fix | Earned when |
| --- | --- | --- | --- | --- |
| Noun stack | Three or more nouns in a row, often with a hyphen fusing two: "dry-run write prevention", "reader-patience budget" | English doesn't mark how the nouns group or how they relate, so the reader guesses both | Unstack with prepositions or a clause: "check that a dry run writes nothing" | An established term in the reader's field ("foreign key constraint"), or a name the document defines once and then reuses |
| Noun used as a verb | "footnote it", "calendar it", "ticket that" | The reader parses the word as a noun first and has to back up | A plain verb with the noun as its object: "move it to a footnote" | The conversion is standard in the field: "to scope", "to gate a release", "to shard" |
| Dropped "that" | "the others check behaviour the old code never reached", "we found the cache key omitted the locale" | Two noun phrases sit side by side and nothing marks where the clause begins | Put "that" back when the clause runs past a few words or its subject is new to the reader | A short clause after a common verb: "the book I read", "I think the build is broken" |
| Subject far from its verb | "Class time, where a total blackout policy would apply under Policy 1, remains protected" | The reader holds the subject in mind until the verb arrives | Give the verb early. Move the list or the aside after the main clause, or into its own sentence | Two or three short items in between, or a subject that is long because it is a quoted name |
| Mind-or-body verb on a thing | "this asymmetry bites", "the docstring promises", "`is_file()` swallows that" | Readers use animacy to parse, and the verb stands in for a longer plain phrase | Say what happens: "According to the docstring, …", "this causes a problem when…" | The pairing is conventional: "the function expects an int", "the table shows" |
| Pointer to something not yet introduced | "the three real cases", "that pass", "the first", where nothing earlier in the text names them | The reader has to guess what is meant, or go looking for it | Name the thing, or introduce it before you point at it | The text introduced it earlier, or it is common knowledge for every reader of this text |
| Arrow or plus sign standing in for a verb | "ladders gemini → claude → self", "request → router → worker", "Built with FastAPI + Jinja2 + HTMX" | `A → B` can mean A calls B, becomes B, falls back to B, or is followed by B, and the reader has to pick one. A plus-sign stack names parts and says nothing about what each does | Write the verb: "tries Gemini first, then Claude, then the calling model". Say what each component is for | A value changing ("115,717 → 60,147"), a menu path, a diagram, or a sequence the reader will follow step by step, which can also be a numbered list |

*Scope fence:* one-line comments, commit subjects, and feature lists are clipped on purpose and stay that way. These checks are for sentences that explain or report.

Evidence: Clark, Martin and Mahowald, [Why is AI-generated language so hard to understand?](https://arxiv.org/abs/2610.29162) (2026), compared output from fourteen models with paraphrases of the same text and with human writing. Most models used more of constructions like these, which psycholinguistics links to slower reading, and the gap was wider in chat and coding sessions than in essays. The paper gives no editing advice; the fixes are declauding's. The last two rows are not from the paper. The pointer row comes from the rule against unexplained shorthand in `references/conversational.md` and from a test read of real release notes; the arrow row is declauding entry 57. The evidence is for English. For Russian, the nearest checks are the genitive chains and officialese in `references/russian.md`.

## Spec-ese

The register of a standards document, used where a person would explain. Look for a demonstrative subject where "it" would do ("That session holds no repository"), reflexive emphasis ("does not itself hold"), and formal verbs for a program that is doing nothing ("idles", "holds", "carries", "awaits").

- **Check:** would you say it aloud in those words?
- **Fix:** use "it" and the verb you would say, and name the reader as the actor where the reader acts: "It comes up with no repo and does nothing until you send it a message."
- **Earned when** the word is the system's own: a queue whose documented states are `waiting` and `held`, a flag named `AWAIT`.
- **Why:** the formality signals precision without adding any. The plain version usually says more, because it names who does the thing.

## Text that describes something that just changed: the newcomer read

**Trigger:** reader-facing text (a README, a doc page, on-screen text, a results section) describes something that just changed, and you know what it was like before, because you made the change or read its diff. Instructions for an agent count as reader-facing; the agent is the reader.

Text written at that moment leans on the old version. After a phone game's options moved off a sideways screen, its first step read "Lock rotation in portrait and pick your options here, upright." "Here" and "upright" answer a layout the player never saw; the step a new player needs is "Lock rotation in portrait, then choose your options below." The same failure shows up as a fix described where the reader needs the behaviour, or as one section updated while another still describes the old flow. Words that mark a change, such as "now" and "no longer", are usually absent, so no pattern finds it. You can't find it by rereading either: you know the old version, so "upright" reads as obvious. A reader who never saw the old version catches it.

1. **Can you start a subagent or a fresh session that has not seen this conversation?**
   - **Yes:** give it every reader-facing file you touched (the paths, or the text pasted in when it lives inside code or the reader can't open files), with this prompt, verbatim:

     > You are meeting this project for the first time. Read only the text you were given, as it stands now. Do not look at git history, earlier versions, or other files. For each section, list what a newcomer would stumble on, quoting the phrase: a word or detail that refers to something you were never told (such as "here", "still", "instead", "the fix"); a passage about what changed or was fixed where you needed what the thing is and does; a comparison with a version you never saw; a part given more space than it deserves for a newcomer; anything a newcomer needs to use or understand the thing that the text leaves out. If a section reads cleanly, say so in one line. Report only; do not edit anything.

   - **No:** reread the final text yourself, top to bottom, as if it were all you had. At each "here", "still", "instead", "now", and each thing mentioned as if already known, ask where this text explains it. Say in your report that the read was not independent.
2. **Fix each point, or say in one line why it stands.** These fixes are the one corrective pass that the iteration budget in `SKILL.md` allows.
3. **If a fix added or rewrote a sentence, have the whole text read once more,** by a new reader when you can start one: the first has now seen the earlier wording. Report anything that read leaves open; do not start a third round.

Skip the read for text whose subject is the change (a changelog, release notes, a migration guide, a commit message), for edits that change no visible prose, and for a typo or a link.

*Scope fence:* the game example teaches the failure. The check is for anything a newcomer cannot resolve from the text alone, whatever its wording.

Why a reader and not a rule: declauding tried three automatic checks on doc commits (a phrase list, a model comparing before and after, a model scoring the new text on its own), and none reliably separated real cases from false alarms. A reader given a whole current README found two sections that contradicted each other.

Text that narrates its own change does carry marker words ("was added to replace", "we now use", a README telling its own history). Describe the current behaviour there, and move the history to the changelog or the commit message when the scope allows.

## Severity in detect mode

A verification compound or an absolute negative that the text gives no grounds for is P1 when a reader would act on it. When grounds are given but fall short of the claim, it is P2, and so are the other shapes in the two tables and spec-ese. What a newcomer read turns up gets fixed or answered, not tiered. A document that contradicts itself goes under `Factual questions` (see `SKILL.md`).
