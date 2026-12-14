# Notice

`SKILL.md` and the files in `references/` combine and adapt writing guidance from the sources below. The combined skill is not released under a license of its own, because The Humanizer carries none. Material from the MIT-licensed sources is used under their terms, and their notices follow the table.

| Source | Used for | License |
| --- | --- | --- |
| [Avoid AI Writing](https://github.com/conorbronsdon/avoid-ai-writing) v3.38.0 with its catalog changes through 2026-11-03, and selected entries through v3.42.0, by Conor Bronsdon | Edit contract, modes, severity tiers, output rules; the pattern catalog, decision cards and profiles in `references/patterns.md` | MIT |
| [The Humanizer](https://github.com/adarsh-nellore/cursor-skills/tree/main/the-humanizer) v2.4, by Crazy Marketer | Universal, LinkedIn, email and Slack markers, originality checks, review scoring (`references/channels.md`). Its platform numbers are treated as unverified | None found |
| [Use conversational language](https://github.com/eai-org/agent-toolkit/tree/main/skills/use-conversational-language) v1.12, and the title-length rule from v1.15, by Engineering in the age of AI | Conversational writing, developer messages, code comments, commit messages (`references/conversational.md`) | MIT |
| [anti-slop](https://github.com/miqdadbadjuber/anti-slop) by Miqdad Badjuber | Copywriting and evidence rules (`references/channels.md`). Its UI rules are left out | MIT |
| [declauding](https://github.com/oaustegard/claude-skills) 0.13.2, and selected entries through 0.20.0, by Oskar Austegard | The stating-or-staging test, the check on what an edit did, the slot pass, the rules for contradictions, embedded use and detect-mode findings (`SKILL.md`); `references/technical.md`; catalog entries marked `declauding`. Its scripts, linter, model profiles, design register and annotated HTML mode are left out | MIT |
| [Humanizer](https://github.com/blader/humanizer) by Siqi Chen | Patterns marked `blader/humanizer` in the catalog, including four added in 1.3.0 | MIT |
| [humanizer](https://github.com/brandonwise/humanizer) by Brandon Wise | Vocabulary tier research | MIT |
| [humanizer-skill](https://github.com/Aboudjem/humanizer-skill) by Adam Boudjemaa | Patterns marked `Aboudjem/humanizer-skill` in the catalog | MIT |
| [stop-slop-refined](https://github.com/welttowelt/stop-slop-refined) | Patterns credited to `welttowelt/stop-slop-refined` in the catalog | MIT |

The catalog also credits Simon Willison's [LLM cliché highlighter](https://tools.simonwillison.net/llm-cliche-highlighter) (from simonw/tools, Apache-2.0), a [post by Charity Majors](https://charity.wtf/p/confessions-of-an-unrepentant-slop), and tropes.fyi. Its frequency counts come from Avoid AI Writing's exploratory counts on the [HAP-E corpus](https://huggingface.co/datasets/browndw/human-ai-parallel-corpus); no corpus text is included. `references/technical.md` cites two sources by way of declauding: Clark, Martin and Mahowald, [Why is AI-generated language so hard to understand?](https://arxiv.org/abs/2610.29162) (2026), and Louis Abraham's [load-bearing](https://github.com/louisabraham/load-bearing) analysis of pull request descriptions. No text or data from either is included. Entries ported in 1.6.0 cite, by way of Avoid AI Writing and declauding, Graphite's [AI Tells](https://graphite.io/five-percent/research/ai-tells) study, James Tauber's [Model Register](https://jtauber.github.io/model-register/), Reinhart et al. in *PNAS* 122(8), Wikipedia's "Signs of AI writing", and Anthropic's prompting guide for Claude Fable 5.1. declauding credits the [write-for-humans](https://tangled.org/apex.atproto.ceo/write-for-humans-skill) skill for its entries 57 to 60.

Written for this skill: the Russian-language rules (`references/russian.md`), the fiction rules (`references/fiction.md`), the summarizing rules (`references/summarizing.md`), `translate` mode, and the context-fit check. The guidance on officialese follows Корней Чуковский (*Живой как жизнь*, 1962) and Нора Галь (*Слово живое и мёртвое*).

## MIT license notices

Copyright (c) 2026 Conor Bronsdon (Avoid AI Writing)
Copyright (c) 2026 Engineering in the age of AI (agent-toolkit: Use conversational language)
Copyright (c) 2026 Miqdad Badjuber (antislop)
Copyright (c) 2025 Oskar Austegard (claude-skills: declauding)
Copyright (c) 2025 Siqi Chen (Humanizer)
Copyright (c) 2026 Brandon Wise (humanizer)
Copyright (c) 2026 Adam Boudjemaa (humanizer-skill)
Copyright (c) 2026 Contributors (stop-slop-refined)

Each of the works above is licensed under the MIT License:

> Permission is hereby granted, free of charge, to any person obtaining a copy
> of this software and associated documentation files (the "Software"), to deal
> in the Software without restriction, including without limitation the rights
> to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
> copies of the Software, and to permit persons to whom the Software is
> furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all
> copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
> IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
> FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
> AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
> LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
> OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
> SOFTWARE.
