# No AI writing signs

A Claude skill that edits a draft into sharper human writing, or reports which signs of AI writing a text shows without rewriting it.

It extends Peter Yang's [no-ai-slop](https://github.com/petergyang/no-ai-slop) with the catalogue that Wikipedia editors keep at [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).

## What an edit does

Wikipedia's page says, in bold: "Please do not merely treat these signs as the problems to be fixed; that could just make detection harder." The skill is written for people improving their own drafts, and its edit rules follow that warning. When a sentence is vague or unsupported, the edit uses a fact the writer supplied, cuts the sentence, or asks for the fact. In edits of replies, live runs have also used facts from the other person's message (see [Limits](#limits)). It never invents a fact, swaps a listed word for a synonym, or removes a disclosure of AI assistance.

An edit also deletes leaked citation markers and tracking parameters, which are the only signs Wikipedia calls unambiguous. It lists each deletion for the user, with the sentence or link that still needs checking. Someone who wants unchecked chatbot text to pass as their own can use the skill that way, and nothing in it can prevent that.

## How it differs from no-ai-slop

The base is upstream's: the two jobs, the rules for preserving the writer's voice, the ban on invented facts, the patterns, and the word lists. Every upstream banned word, adverb, phrase, and pattern name is kept. Upstream calls the jobs modes and the adverbs and phrases filler. The skill calls the last two often-empty.

Some upstream text was shortened to make room. Five principles are folded into neighbouring rules: Front-load only when it improves clarity; Untangle sentences without flattening the cadence; Always show, don't tell; Protect the specific fact; Preserve useful edge and character. The folded versions are shorter, and some of upstream's examples and explanatory sentences are gone.

Two upstream lines are dropped. One is the principle Know the job, which says to know what a piece is trying to do and who it is for before structure or word choice. The skill keeps upstream's two questions about audience and goal, asked when either is unclear, and no longer says to settle them first. The other is the instruction to ask for a draft when the user has not provided one.

Seven upstream rules are softer here:

- Banned words are banned in the figurative sense. A literal or technical use stays, such as a test harness or robust statistics.
- Every pattern rule applies to generic prose only. A line that carries the writer's voice stays as written, listed words included. Upstream's rules have no such exception.
- A binary contrast stays when it answers a claim made in the draft or in the message it replies to.
- A colon after a full clause counts as ordinary punctuation. Upstream keeps colons for lists, labels, and quotes.
- "Never let inanimate things do human verbs" is now "When a person acted, name the person."
- A piece of 100 words or more keeps up to two em dashes. Upstream allows one or two only where they clearly beat other punctuation. Shorter copy still gets none.
- A detect report lists patterns only where they cluster, quotes the first two hits for a rule and counts the rest, and skips a lone often-empty adverb or phrase. It names a pattern outside a cluster in its sentence on density and gives it no entry. Upstream names every pattern.

The skill adds the signs Wikipedia documents and upstream lacks:

- Seven patterns in prose: vague association, source narration, hedging disclaimers, reflexive triads, brochure prose, stock outlines, and a shift in style from the writer's own paragraphs.
- Five kinds of chatbot leftover: chat residue, unfilled placeholders, leaked citation markers, tracking parameters on links, and Markdown syntax in a destination that does not render it.
- References that cannot be verified. The skill lists them for the user and leaves them in place.
- Four patterns in replies and change notes: customer-service voice, canned assurance, replies that would fit any message or that set a point aside, and formulaic change notes.

Where a Wikipedia sign matches an upstream pattern, the two are one rule. [COVERAGE.md](COVERAGE.md) maps every sign in the catalogue to its rule, or gives the reason it was dropped.

It also carries Wikipedia's cautions as rules the agent must follow:

- A sign is evidence to weigh. One or two can be coincidence. A cluster carries weight, and the skill defines one as three or more different rules firing within a few paragraphs. A detect report lists patterns only from inside a cluster.
- People write every one of these patterns. A joke, a spoken aside, or repetition built to make a point is the writer's voice, and the skill neither edits nor reports it.
- The skill names the signs present and says how dense they are. It never states or implies who or what wrote a text, or what a reader would conclude about that, however the question is put.
- Correct grammar, formal style, a lone transition word, curly quotes, and one or two em dashes in a piece of 100 words or more are on a list of things the skill does not flag.
- Signs go out of date. Wikipedia now files em-dash overuse and blatant puffery under historical signs and names newer ones. `signs.md` has the years. No rule changes by era.

Two of Wikipedia's notes are set aside. The page says that text written before 30 November 2022 can be treated as not AI-generated. The skill draws no conclusion from a date, because that would be a verdict on who wrote the text. The page also calls itself descriptive, a record of observations, and the skill uses those observations as editing rules.

Two upstream gaps are closed. Detect has a fixed report layout and a case for finding nothing. `SKILL.md` states that it depends on `eval.md` and `signs.md` and says what to do if either file is missing.

## The two jobs

The skill's description tells Claude to load it when you say a text sounds AI-written, chatbot-like, generic, or robotic, want it to sound more human, ask to make it clearer, more direct, sharper, tighter, or less wordy, or ask whether it reads as AI or would strike a reader that way. Claude makes that choice and can still skip the skill. The description says the skill is not for proofreading alone, which means a request only to fix typos, spelling, or grammar. The description does not name replies or commit messages. The skill has rules for both and applies them once it is loaded. To be sure the skill runs, call it by name as shown below.

Edit is the default. Give the skill a draft:

```text
/no-ai-writing-signs (your draft)
```

It returns one edited draft, a What changed section, and a Needs from you section when it has questions or references it could not check. It offers no second or conditional version of the draft. Anything that depends on a fact, a decision, or work you have not stated comes back as a question. In a reply, the rule is that a fact appearing only in the other person's message is not treated as yours. Live runs have broken that rule (see [Limits](#limits)). If a placeholder or a failed reference is still in the draft, or the cuts leave a reply that answers none of the points raised, the reply says first that the draft is not ready to publish or send.

For detect, ask whether a text shows the signs:

```text
/no-ai-writing-signs check this for AI-writing signs: (the text)
```

It returns a report and does not rewrite anything. Asked whether AI wrote a text, or whether a reader would think so, it gives no yes or no. It says which signs are present and how dense they are. Before writing the report, the agent takes every rule in turn and notes what it finds. When no pattern clusters and the text has no chatbot leftovers, the report has no entries and runs to two to six sentences. A To verify list follows if the text has citations or links.

## Example

The two replies below are real: each came from one run of the skill on 2026-12-15, by an agent that had no web access, and is shown as raw text. Another run will word things differently and can split the quotes differently.

Input:

```text
Certainly! Here is the bio you asked for. Dr. Lena Ortiz is associated with the
university's robotics program. Her work has been featured in Wired and other
major outlets, highlighting her commitment to innovation. While specific
details about her early career are limited, she likely began in industry.
Source: https://example.org/profile?utm_source=chatgpt.com
```

Detect, asked "Check this for AI-writing signs":

```text
One cluster, and it covers the whole text: eight different rules fire in one short paragraph.

Chatbot leftovers
- "Certainly!" (Chat residue). Delete.
- "Here is the bio you asked for." (Chat residue). Delete.
- "https://example.org/profile" (Unfilled placeholders). Replace with the real source page.
- "utm_source=chatgpt.com" (Tracking parameters). Strip it from the link.

Patterns
- "is associated with" (Vague association). State her actual role in the program.
- "has been featured in Wired" (Source narration). Say what Wired reported and cite it.
- "other major outlets" (Weasel attribution). Name the outlets or cut.
- "highlighting her commitment to innovation" (Superficial analysis). Cut the clause.
- "While specific details about her early career are limited, she likely began in industry" (Hedging disclaimers). Cut the guess, or state what is known.

To verify
- "https://example.org/profile?utm_source=chatgpt.com". I could not open it here. example.org is a reserved example domain, so confirm the real page exists and supports the bio.

This report settles nothing about who wrote the text. I can edit these entries if you want.
```

Edit, asked "Edit this bio for our lab's staff page":

```text
This is not ready to publish yet. The source link points to example.org, a reserved placeholder domain, so the bio has no real source, and two of its sentences need facts only you can supply.

**Edited draft**

Dr. Lena Ortiz is associated with the university's robotics program. Her work has been featured in Wired.

Source: https://example.org/profile

**What changed**

- Deleted "Certainly! Here is the bio you asked for." It speaks to the person who requested the bio, not to readers of the staff page.
- Cut "and other major outlets, highlighting her commitment to innovation." The other outlets are unnamed, and the closing clause states no fact about her work.
- Cut "While specific details about her early career are limited, she likely began in industry." The draft has no fact about her early career, only a guess.
- Removed `?utm_source=chatgpt.com` from the source link.
- Left "is associated with the university's robotics program" as written, because the draft does not say what her role is.

**Needs from you**

1. Her role. What is her title, what does she do in the robotics program, and since when? That replaces "is associated with."
2. The Wired coverage. Which piece was it, and what work did it cover? If you want the other outlets back, send their names.
3. Her early career. If you know where she started, send it and I'll add a sentence. Otherwise it stays out.
4. The source link. Send the real URL, or tell me to drop the line if the staff page doesn't carry sources. I could not open any link from here, so check the real one opens the page you mean.
```

The link is on a reserved example domain, so the skill treats it as a placeholder. That is why the edit opens by saying the bio is not ready to publish.

## Install

Clone the repository:

```sh
git clone https://github.com/Dacomis/no-ai-writing-signs
cd no-ai-writing-signs
```

Then either copy the skill folder:

```sh
mkdir -p ~/.claude/skills
cp -r skills/no-ai-writing-signs ~/.claude/skills/
```

Or symlink it, so that `git pull` updates the installed skill:

```sh
mkdir -p ~/.claude/skills
ln -sfn "$PWD/skills/no-ai-writing-signs" ~/.claude/skills/no-ai-writing-signs
```

Use one of the two. Either can be run again to update or repair the install. To change from a copy to the symlink, or back, delete `~/.claude/skills/no-ai-writing-signs` first. Keep the three files together.

The skill covers what no-ai-slop covers, so one of the two is enough. Its description asks Claude to prefer it when both are installed.

That preference was tested again on 2026-12-15, with the description as it then stood, in nine headless Claude Code sessions with both skills installed, one run per prompt. Six prompts named no skill and either complained that a text sounded AI-written, robotic, or generic, or asked whether it read as AI-written. All six loaded this skill. Two prompts asked for plain editing and named no skill: "Tighten this reply:" and "Fix the typos in this paragraph:". Neither loaded a skill. The ninth prompt asked for no-ai-slop by name and got it, so the older skill still loads when named. No other session loaded no-ai-slop. An earlier test of the previous description, in seven sessions, loaded this skill for three of the six prompts that named no skill. One run per prompt is a small sample and gives no rate. The description changed after that test and now claims requests to tighten a text. [`research/review-5.md`](research/review-5.md) holds the newest result, from twelve sessions with one run per prompt: requests to make a text clearer, more direct, or tighter loaded this skill, and requests to fix typos, check grammar, or summarise loaded none. To run the skill on a proofreading request, call it by name.

no-ai-slop's description also claims requests to make a draft clearer, more direct, or more opinionated. When the nine sessions ran, this skill's description claimed none of the three. It now claims requests to make a text clearer, more direct, sharper, tighter, or less wordy, and it does not name "more opinionated".

## What's inside

- [`SKILL.md`](skills/no-ai-writing-signs/SKILL.md) contains the rules and the workflow. The agent reads it on every run.
- [`eval.md`](skills/no-ai-writing-signs/eval.md) contains the checks the skill runs on its own output. The agent is told to read it on every run, and live sessions have not always read all of it (see [Limits](#limits)).
- [`signs.md`](skills/no-ai-writing-signs/signs.md) contains the steps and the layout for a detect report, the full phrase lists, the leaked-marker strings for each chatbot, and the years each sign was common. The agent is told to open it for every detect request. In an edit it is told to open the file when the draft is a reply or change note, has citations or links, or holds markup it cannot place, or when the user asks when or in which tool a sign was common.
- [`COVERAGE.md`](COVERAGE.md) maps the catalogue to the skill, sign by sign.
- [`research/`](research/) holds the notes the skill was built from. The raw page scrapes and the clone of upstream are not included. The notes give the page URLs, the revision ids, and the upstream commit. The folder also holds seven independent reviews. Their verdicts were: [`review.md`](research/review.md), pass with fixes; [`review-2.md`](research/review-2.md), [`review-3.md`](research/review-3.md) and [`review-4.md`](research/review-4.md), go with notes; [`review-5.md`](research/review-5.md), [`review-6.md`](research/review-6.md) and [`review-7.md`](research/review-7.md), no-go.

## Limits

- An edit of a reply can break the skill's own rules. [`research/review-7.md`](research/review-7.md) ran 11 edits in live Claude Code sessions on 2026-12-15. Of those, 5 broke a rule of the skill, and all 5 were edits of replies. Of the 5, 2 carried the other person's order number and the amount charged into the reply, 1 apologised for a fault that only the other person's message described, and 2 kept a sentence that `signs.md` lists as a canned assurance. Those last 2 fail only on a strict reading, and without them the count is 3 of 11. None of the 11 offered a second or conditional draft, and the review counted no added detail in the 3 edits that were not replies. After an edit of a reply, check every apology, concession, promise, order number and figure in it against what you wrote. Review-7's verdict was NO-GO on this point, and the changes were published with this limit known.
- An edited reply can come back much shorter than the draft, with several questions. In review-7's 8 reply edits, a 220-word draft came back as 21 to 46 words with 5 or 6 questions, and drafts of 80 to 91 words came back as 42 to 47 words with 2 to 5 questions.
- In review-7, 11 of the 14 sessions that loaded the skill read `eval.md` and `signs.md` with one command and got back only a 2 KB preview, 3 of them read no further, and 1 other session opened neither file, so a check that lives only in those files may not be applied.
- The skill cannot tell who wrote a text, and its reports say so. It does not predict what a reader or an AI detector will conclude either.
- A detect report is quiet on purpose. It gives entries only to patterns that cluster. A pattern outside a cluster is named in one sentence with no fix, and a voiced line is not mentioned. A chatbot leftover is listed wherever it appears. The exception is Markdown syntax in a text whose destination the skill does not know, which gets one sentence and no entry.
- A detect run takes every rule in turn before it reports, and it can still miss a sign.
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

The rule descriptions for those signs are written in new words. The words and phrases added to upstream's lists, the lists in `signs.md`, and the quoted examples come from those pages.

## Licence

Two licences apply. The split below is the maintainers' reading of them, and it has had no legal review.

[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) covers the material adapted from the Wikipedia pages listed under Credits. The full licence text is in [LICENSE-CC-BY-SA-4.0](LICENSE-CC-BY-SA-4.0). That material sits in six files.

- [`research/wikipedia-signs.md`](research/wikipedia-signs.md), all of it. It paraphrases the pages section by section and reproduces their word lists and quoted examples.
- [`signs.md`](skills/no-ai-writing-signs/signs.md), from "When each sign was common" to the end of the file.
- [`SKILL.md`](skills/no-ai-writing-signs/SKILL.md), in four parts. The first is the sections Reading the signs, Chatbot leftovers, References and links, and Replies and change notes. The second is the patterns Vague association, Source narration, Hedging disclaimers, Reflexive triads, Brochure prose, Stock outline, and Style shift. The third is the "Overused together" list and the banned words from "testament" to the end of that list. The fourth is the words and examples added from the pages to upstream's rules and principles, which [COVERAGE.md](COVERAGE.md) traces in its rows marked "merged" and in row 66.
- [`eval.md`](skills/no-ai-writing-signs/eval.md), in the checks under Reading the signs, Chatbot leftovers, References and links, and Replies and change notes, and in checks 5, 6, 7, and 13 under Patterns to cut.
- [COVERAGE.md](COVERAGE.md), in the "Wikipedia sign" and "Caveat" columns and in the words the last column quotes from the pages.
- This README, in the sentence quoted from Wikipedia under "What an edit does".

That material is by Wikipedia contributors, at the revisions recorded in `research/wikipedia-signs.md`. It was selected, paraphrased, regrouped, and generalised for use outside Wikipedia. If you reuse it, keep the attribution and the licence. Each of those files carries its own notice.

MIT covers everything else, including the text that comes from no-ai-slop, the "Detect report" section of `signs.md`, and the files under `research/` not named above. See [LICENSE](LICENSE), which keeps upstream's copyright notice.
