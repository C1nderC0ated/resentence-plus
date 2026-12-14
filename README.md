# resentence-plus

An agent skill for editing prose: a folder of instructions that Claude or another AI agent loads when a task calls for it. It strips generic AI texture, keeps the author's own voice, and adapts text to where it is going: email, Slack, LinkedIn, blogs, docs, READMEs, PR descriptions, code comments, commit messages, or fiction. It also translates and summarizes, and it has detailed rules for Russian and mixed Russian-English writing.

The skill is a `SKILL.md` plus seven reference files that the agent reads only when a task needs them. There are no scripts and no external APIs.

## What it does

- **Six modes.** `rewrite` cleans up text and is the default. `detect` audits without changing anything. `edit` fixes a named file in place. `draft` writes something new from a brief. `translate` renders text in another language and ends with a list of choices for you to review. `summarize` shortens a source or passes on what someone found. The mode comes from how you ask.
- **An edit contract.** Meaning, facts, uncertainty, quotes, code and the author's voice stay as they are. The skill never invents experience, numbers, quotes or reasons. When a text contradicts itself, it reports both passages and leaves the choice to the author. It stops after two editing passes.
- **A check on its own edits.** After a rewrite it lists the source's numbers, names, quotations, rankings ("the most", "the only") and scope words ("all", "never") and looks for each one in the result. Then it looks for claims the edit changed, and for sentences that got shorter but harder to read.
- **A tiered pattern catalog.** Word and phrase lists come with thresholds and context exceptions, so a match is a candidate to review, not an automatic edit. One question sits behind the lists: does a sentence state its point ("Retries double the load") or stage it ("Here is the part nobody mentions about retries")? The catalog comes from Avoid AI Writing, one of the source projects, and it gives that project's counts where a pattern has been measured, including patterns that are more common in human writing than in model output.
- **Technical and report prose.** In READMEs, PR descriptions and reports it checks certainty words that have no evidence beside them ("provably", "re-verified", "nothing else could cause it") and compressed syntax such as a stack of nouns ("dry-run write prevention").
- **A newcomer read.** Text written right after a change tends to lean on the old version, which its reader never saw. When the skill revises docs for something that just changed, it has the result read by someone who never saw the old version: a second agent where the tool allows one, and otherwise a careful reread that it reports as not independent.
- **A context-fit check.** It catches words and set phrases that are correct but wrong for the scene, such as «задраили люки» ("battened down the hatches") on a wreck that no longer floats.
- **Summaries that quote.** A shortened claim tends to come out harder than its author wrote it: a mismatch with one day's snapshot becomes "the numbers are off". Where the wording is the claim (an error, a hedge, a number, a decision), the skill quotes the source and says who is speaking, and it paraphrases the rest. It also says how much of each source it read and what it left out.
- **Translation.** Before translating a text with terms of its own, it lists the terms and checks each rendering against the identifiers that stay in the source language, so one word does not end up naming two things. It leaves a prompt meant for a model in its own language, with a summary above it.
- **Fiction.** It relaxes the catalog rules that misfire on deliberate story pacing, and adds checks for stock comparisons, a summary where a scene should be, and invented facts about an existing canon.
- **Context and voice profiles.** A context profile sets which rules apply and how strictly: LinkedIn, blog, technical blog, investor email, docs, casual, fiction. A voice profile sets how the result should sound: casual, professional, technical, warm, blunt, or matched to a writing sample. The skill infers both, and you can name either.
- **Russian.** Rare and coined words, rare senses of common words, needless loanwords, calques and false friends, officialese, the Russian rules for dashes and commas, and the facts a translation into Russian has to supply, such as a person's gender.

A pattern match is not evidence that a machine wrote something, and the skill says so. Don't use it to accuse anyone of using AI.

## Use

Once the skill is installed, ask in plain words, or name it ("use resentence-plus on this"):

- "Detect only: what in this email sounds generic?"
- "Rewrite this LinkedIn post and keep my voice."
- "Edit README.md in place, light cleanup only."
- "Clean up this PR description."
- "Draft release notes from these commits."
- "Review this chapter of my fan fiction."
- «Почисти этот текст: убери канцелярит и кальки.» ("Clean up this text: remove the officialese and the calques.")
- "Summarize this thread for someone who missed it."
- «Переведи рассказ на русский.» ("Translate the story into Russian.")

A rewrite comes back as the revised text, a short list of what changed, and a note on what was checked. An audit comes back as a list of findings by severity, each with the passage quoted.

## Layout

| File | The agent reads it when |
| --- | --- |
| `SKILL.md` | Always: the contract, modes, workflow, routing, the check on edits, and the context-fit check |
| `references/patterns.md` | The task is an audit or an in-place file edit, or the English text is over about 150 words |
| `references/technical.md` | READMEs, docs, PR descriptions, commit messages, postmortems, results write-ups, release notes, status reports |
| `references/russian.md` | Any Russian text |
| `references/channels.md` | Email, LinkedIn, Slack, blogs, product copy |
| `references/conversational.md` | Chat, PR comments, code comments, commit messages |
| `references/summarizing.md` | Summaries, recaps, relays of what someone else found |
| `references/fiction.md` | Stories, scenes, scripts, fan fiction |

Loading costs context. `SKILL.md` is about 44 KB and the eight files together about 296 KB. In tokens that is roughly 10,000 to 15,000 for `SKILL.md` and 65,000 to 100,000 for everything, depending on the model's tokenizer.

## Install

**Claude Code:** clone it into your skills folder.

```
git clone https://github.com/C1nderC0ated/resentence-plus ~/.claude/skills/resentence-plus
```

**Claude apps:** download `resentence-plus.zip` from the [latest release](https://github.com/C1nderC0ated/resentence-plus/releases/latest) and upload it as a custom skill. It holds the `resentence-plus` folder with `SKILL.md`, `NOTICE.md`, `CHANGELOG.md` and `references/`.

**Other agents:** point the agent at `SKILL.md`; its routing table says which reference file to read for each task. To paste the skill into a system prompt instead, include `SKILL.md` and the reference files your tasks need.

## Credits and license

The skill combines and adapts material from several projects. [NOTICE.md](NOTICE.md) lists each one, what it contributed, and its license. Eight of the sources are MIT-licensed, and their notices are reproduced there. One source, The Humanizer, carries no license, so no license is offered for the combined skill.

If you wrote one of these sources and want something changed or removed, please open an issue.

[CHANGELOG.md](CHANGELOG.md) has the release history.
