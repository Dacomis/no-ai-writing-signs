# No AI writing signs

A Claude skill that edits a draft into sharper human writing, or reports which signs of AI writing a text shows without rewriting it.

It extends Peter Yang's [no-ai-slop](https://github.com/petergyang/no-ai-slop) with the catalogue that Wikipedia editors keep at [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).

## What an edit does

Wikipedia's page says, in bold: "Please do not merely treat these signs as the problems to be fixed; that could just make detection harder." The skill is written for people improving their own drafts, and its edit rules follow that warning. When a sentence is vague or unsupported, the edit uses a fact the writer supplied, cuts the sentence, or asks for the fact. It never invents a fact, swaps a listed word for a synonym, or removes a disclosure of AI assistance.

An edit also deletes leaked citation markers and tracking parameters, which are the only signs Wikipedia calls unambiguous. It lists each deletion for the user, with the sentence or link that still needs checking. Someone who wants unchecked chatbot text to pass as their own can use the skill that way, and nothing in it can prevent that.

## How it differs from no-ai-slop

The base is upstream's: the two modes, the rules for preserving the writer's voice, the ban on invented facts, the patterns, and the word lists. Every upstream banned word, filler adverb, filler phrase, and pattern name is kept.

Some upstream text was shortened to make room. Six principles are folded into neighbouring rules: Front-load only when it improves clarity; Untangle sentences without flattening the cadence; Always show, don't tell; Protect the specific fact; Preserve useful edge and character; Know the job. The folded versions are shorter, and some of upstream's examples and explanatory sentences are gone.

Seven upstream rules are softer here:

- Banned words are banned in the figurative sense. A literal or technical use stays, such as a test harness or robust statistics.
- Every pattern rule applies to generic prose only. A line that carries the writer's voice stays as written. Upstream's pattern rules have no such exception.
- A binary contrast stays when it answers a claim made in the draft or in the message it replies to.
- A colon after a full clause counts as ordinary punctuation. Upstream keeps colons for lists, labels, and quotes.
- "Never let inanimate things do human verbs" is now "When a person acted, name the person."
- A piece of 100 words or more keeps up to two em dashes. Upstream allows one or two only where they clearly beat other punctuation. Shorter copy still gets none.
- A detect report lists patterns only where they cluster, quotes the first two hits for a rule and counts the rest, and skips a lone filler adverb or phrase. Upstream names every pattern.

The skill adds the signs Wikipedia documents and upstream lacks:

- Seven patterns in prose: vague association, source narration, hedging disclaimers, reflexive triads, brochure prose, stock outlines, and a shift in style from the writer's own paragraphs.
- Five kinds of chatbot leftover: chat residue, unfilled placeholders, leaked citation markers, tracking parameters on links, and Markdown syntax in a destination that does not render it.
- References that cannot be verified. The skill lists them for the user and leaves them in place.
- Four patterns in replies and change notes: customer-service voice, canned assurance, replies that would fit any message or that set a point aside, and formulaic change notes.

Where a Wikipedia sign matches an upstream pattern, the two are one rule. [COVERAGE.md](COVERAGE.md) maps every sign in the catalogue to its rule, or gives the reason it was dropped.

It also carries Wikipedia's cautions as rules the agent must follow:

- A sign is evidence to weigh. One or two can be coincidence. A cluster carries weight, and the skill defines one as three or more different rules firing within a few paragraphs. A detect report lists patterns only from inside a cluster.
- People write every one of these patterns. A joke, a spoken aside, or repetition built to make a point is the writer's voice, and the skill neither edits nor reports it.
- The skill names the signs present. It never states or implies who or what wrote a text.
- Correct grammar, formal style, a lone transition word, curly quotes, and one or two em dashes are on a list of things the skill does not flag.
- Signs go out of date. Wikipedia now files em-dash overuse and blatant puffery under historical signs and names newer ones. `signs.md` has the years. No rule changes by era.

Two of Wikipedia's notes are set aside. The page says that text written before 30 November 2022 can be treated as not AI-generated. The skill draws no conclusion from a date, because that would be a verdict on who wrote the text. The page also calls itself descriptive, a record of observations, and the skill uses those observations as editing rules.

Two upstream gaps are closed. Detect mode has a fixed report layout and a case for finding nothing. `SKILL.md` states that it depends on `eval.md` and says what to do if that file is missing.

## The two modes

Edit is the default. Give the skill a draft:

```text
/no-ai-writing-signs (your draft)
```

It returns the edited draft, a What changed section, and a Needs from you section when it has questions or references it could not check. If a placeholder or a failed reference is still in the draft, the reply says first that the draft is not ready to publish.

For detect, ask whether a text shows the signs:

```text
/no-ai-writing-signs check this for AI-writing signs: (the text)
```

It returns a report and does not rewrite anything. On a text with no cluster and no chatbot leftovers, the report is a sentence or two.

## Example

The reports below were written by hand to show the layout. A real run will word things differently.

Input:

```text
Certainly! Here is the bio you asked for. Dr. Lena Ortiz is associated with the
university's robotics program. Her work has been featured in Wired and other
major outlets, highlighting her commitment to innovation. While specific
details about her early career are limited, she likely began in industry.
Source: https://example.org/profile?utm_source=chatgpt.com
```

Detect:

```text
A cluster: six signs in a short bio, two of them chatbot leftovers.

Chatbot leftovers
- "Certainly! Here is the bio you asked for." (Chat residue). Delete.
- "?utm_source=chatgpt.com" (Tracking parameters). Strip it, then open the link and confirm it supports the bio.

Patterns
- "is associated with the university's robotics program" (Vague association). Say what she does there.
- "has been featured in Wired and other major outlets" (Source narration). Say what Wired reported, or cut.
- "highlighting her commitment to innovation" (Superficial analysis). Cut.
- "While specific details about her early career are limited, she likely began in industry" (Hedging disclaimers). Cut the guess.

People write all of these patterns, so this report settles nothing about who wrote the bio. Want me to edit it?
```

Edit:

```text
Dr. Lena Ortiz is associated with the university's robotics program.
Source: https://example.org/profile

What changed
- Cut the opening line, which was addressed to whoever asked for the bio.
- Cut the line about Wired, "highlighting her commitment to innovation," and the guess about her early career. None had a fact behind it.
- Removed the tracking parameter from the link.

Needs from you
- What is her role in the robotics program? "Associated with" hides it.
- What did Wired report? I cut that line until it can say.
- Open the profile link and confirm it supports the bio. It carried a tracking parameter, so it may never have been opened.
```

## Install

Clone the repository and make sure the Claude skills directory exists:

```sh
git clone https://github.com/Dacomis/no-ai-writing-signs
cd no-ai-writing-signs
mkdir -p ~/.claude/skills
```

Then either copy the skill folder:

```sh
cp -r skills/no-ai-writing-signs ~/.claude/skills/
```

Or symlink it, so that `git pull` updates the installed skill:

```sh
ln -s "$PWD/skills/no-ai-writing-signs" ~/.claude/skills/no-ai-writing-signs
```

Use one of the two. Keep the three files together.

The skill covers what no-ai-slop covers, so one of the two is enough. Its description asks Claude to prefer it when both are installed. That preference has not been tested.

## What's inside

- [`SKILL.md`](skills/no-ai-writing-signs/SKILL.md) contains the rules and the workflow. The agent reads it on every run.
- [`eval.md`](skills/no-ai-writing-signs/eval.md) contains the checks the skill runs on its own output. The agent reads it on every run.
- [`signs.md`](skills/no-ai-writing-signs/signs.md) contains the rules for a detect report, the full phrase lists, the leaked-marker strings for each chatbot, and the years each sign was common. The agent opens it for every detect request. In an edit it opens the file when the draft is a reply or change note, has citations or links, or holds markup it cannot place, or when the user asks when or in which tool a sign was common.
- [`COVERAGE.md`](COVERAGE.md) maps the catalogue to the skill, sign by sign.
- [`research/`](research/) holds the notes the skill was built from. The raw page scrapes and the clone of upstream are not included. The notes give the page URLs, the revision ids, and the upstream commit.

## Limits

- The skill cannot tell who wrote a text, and its reports say so.
- A detect report is quiet on purpose. It lists patterns only where they cluster and leaves voiced lines alone, so it will pass over a sign that stands by itself.
- The agent judges which lines are generic and which are voiced, and two runs can judge differently.
- The word and phrase lists are English only.
- The catalogue describes informational writing. It leaves out signs specific to fiction, and so does the skill.
- Reference checks go only as far as the agent's tools. Without web access the skill lists references for the user to verify.
- The catalogue was read on 2026-12-14. Wikipedia editors revise it as chatbots change, and this copy will fall behind.

## Credits

The structure, the voice, the editing principles, the base patterns, and the base word lists come from [no-ai-slop](https://github.com/petergyang/no-ai-slop) by Peter Yang, released under the MIT licence.

The added signs come from pages written by Wikipedia contributors:

- [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
- [Wikipedia:Signs of AI writing/Style](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Style)
- [Wikipedia:Signs of AI writing/Markup](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Markup)
- [Wikipedia:Signs of AI use in comments](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_use_in_comments)
- [Wikipedia:Don't be quick to assume that text is AI-generated](https://en.wikipedia.org/wiki/Wikipedia:Don%27t_be_quick_to_assume_that_text_is_AI-generated)
- [Wikipedia:Large language models](https://en.wikipedia.org/wiki/Wikipedia:Large_language_models)
- [Wikipedia:WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup)
- [AI slop](https://en.wikipedia.org/wiki/AI_slop)

The rule descriptions in the skill are written in new words. The word lists, the phrase lists, and the quoted examples come from those pages.

## Licence

Two licences apply.

[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) covers the material adapted from Wikipedia:

- [`research/wikipedia-signs.md`](research/wikipedia-signs.md), a section-by-section paraphrase of the pages with quoted examples.
- The lists and dates in [`signs.md`](skills/no-ai-writing-signs/signs.md), from "When each sign was common" to the end of the file.
- The words, phrases, and headings from those pages that `SKILL.md`, `eval.md`, and `COVERAGE.md` quote.

That material is by Wikipedia contributors, from the pages listed under Credits, at the revisions recorded in `research/wikipedia-signs.md`. It was selected, paraphrased, regrouped, and generalised for use outside Wikipedia. If you reuse it, keep the attribution and the licence.

MIT covers everything else. See [LICENSE](LICENSE), which keeps upstream's copyright notice.
