# Summarizing and relaying

A summary stands in for a source its reader will not open. Whatever the summary changes, the reader cannot see, and has no way to check. So the rule of this file is: **where the wording is the claim, quote it; paraphrase the rest.**

Compression changes claims in one direction. A careful sentence loses its hedge, its date, and its scope, and comes out harder than its author wrote it. A researcher compared the star counts in a post with the live counts and wrote that the difference showed a mismatch with the snapshot taken that day, "not that the author fabricated a historical count". The relay to the person who had asked said the numbers were "off". A second researcher then found the post's figures consistent with its date. The relay contained no lie, and each step of the shortening looked reasonable.

Use this file when you summarize a text, a thread, a meeting, or a paper; when you pass on what a person, a tool, or another agent found; and when you combine several sources into one account.

## Quote or paraphrase

Go through the source and sort what you are about to carry over:

| The source sentence holds… | In the summary |
| --- | --- |
| A claim that something is wrong, failed, false, missing, or someone's fault | The exact words, in quotation marks, with who said them |
| A claim with a hedge or a bound: "a mismatch with this snapshot", "on the two runs that finished", "we could not confirm" | The claim quoted together with its bound. The bound is the part a paraphrase drops |
| A number, a date, a threshold, a name | The same value with its unit and what it measures. Don't round it, and don't turn "about 40" into "40" |
| A decision, a commitment, a request, a refusal | The words, with who and when |
| A term or a definition the source introduced | Quoted once, then used as the source uses it |
| A judgment or an opinion | Attributed to its holder. Quote it when someone will act on it |
| Background, narrative, procedure, points nobody disputes | Paraphrase, as short as the reader's question allows |

A quotation is a clause or a sentence, not a paragraph. Take the words that make the claim and say the rest yourself. A summary made mostly of quotations is a list of excerpts, and the reader asked for a summary.

*Scope fence:* the rows name what tends to change when it is shortened. They are not a quota of quotations per paragraph, and a source with no such sentences gets a summary with none.

Why: these are the sentences where a paraphrase can be fluent, shorter, and wrong, and where the reader will act on the wrong version.

## How to quote

- Quotation marks mean verbatim. If you changed a word, it is a paraphrase: drop the marks and keep the attribution.
- Mark a cut with […]. Don't join words from two places into one quotation.
- Don't correct the quotation. If it has an error that matters, say so after it.
- When the summary is in another language, give the original and then your translation, and say the translation is yours.
- With a shell, check each quotation against the source as an exact string. A quotation typed from memory drifts toward what you expected the source to say.

## Say who is speaking, and what you read

| Before you write… | Check | Then write |
| --- | --- | --- |
| "The tool does X", "the paper shows X" | Does X exist, is it advertised, did someone observe it, or did someone measure it? Who says so, and do they have a stake? | The kind of support with the claim: "the README says", "one reviewer saw", "measured on 21 runs" |
| A claim from a source you did not read in full | How much did you read: all of it, a part, an abstract, a search snippet, someone else's account? | That, next to the claim. A summary of a summary says so |
| "The source is wrong" or "could not be confirmed" | Did you check the source, or fail to open it? | Which one. "I could not open the page" is not a finding about the page |
| "Nobody does X", "there is no X", "X is not mentioned" | What did you search or read? | The bound: "none of the 18 tools compared", "not in the three files I read" |
| "A disagrees with B" | Are both talking about the same thing, at the same date, with the same measure? | Each side quoted. Two counts taken on different days are two measurements, not a dispute |
| A sentence that settles a disagreement between sources | Is one of them your own earlier text, or closer to how you would have put it? | Both positions and what would settle it, unless the evidence in front of you already does |

Why: each row is a place where the summarizer's own inference arrives in the summary as if the source had said it. This table comes from two syntheses of several researchers' reports. In each, the writer reported a disagreement that the researchers did not have. In the first, it then settled that disagreement in favour of the researcher that ran on the writer's own model family. The second time, the writer knew this rule. So when the summary will be acted on and a second reader is available, have a different reader compare it with the sources: a reread by the writer does not catch this.

## What to keep, and what to say you left out

- **The reader's question comes first.** If they said what they need the summary for, open with what the source says about that, even when it is a small part of the source. A summary follows its most interesting finding and drops the question it was asked.
- **Keep the proportions, or say you changed them.** If the source spends most of its length on one thing and you gave it a line, say so.
- **Say what you left out,** in one line at the end: the sections, sources, or kinds of detail that are not in the summary.
- **Record failures flat,** your own included. "The run failed at step 3 and I restarted it" stays. "After some iteration" does not replace it.
- **A person is not a pattern.** When you summarize what someone said or how they behaved, give the specific words and moments. A label that covers several people or several occasions ("defensive", "avoids conflict") is your hypothesis. Say it is, or leave it out.

## Check the summary

Run the table under Check what the edit did in `SKILL.md`, with the source as the source. A summary is supposed to drop things, so read its first row as: nothing dropped from the claims you carried over. Then add these:

| Check | How | If it fails |
| --- | --- | --- |
| Quotations | Find each one in the source, as an exact string | Fix it to match, or remove the quotation marks |
| Hardened claims | For each claim about an error, a cause, or a result, compare its strength with the source's sentence: a lost hedge, a lost date, "some" become "all", "does not match" become "is wrong" | Go back to the source's words |
| Speakers | Can each claim be traced to one named source, or is it marked as yours? | Attribute it, or mark it |
| Disputes | For each "A disagrees with B", find both passages | Quote both, or remove the dispute |

In `Verification`, give the number of quotations checked and how (by a search, or by eye), and say the summary was model-only if nobody else read it against the sources.

## Severity in detect mode

When you review a summary someone else wrote and you have its source: a misquotation, a hardened claim about an error or a person, and an invented dispute are P0, because the reader will act on them and cannot see them. A missing attribution, a missing bound on a negative claim, and an unstated omission are P1. Without the source, you can only list the claims that need one.
