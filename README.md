# No AI writing signs

A Claude skill that rewrites text you already have and takes out the signs of AI writing. You paste a paragraph, an answer from Claude Code, a message for a colleague, or loose pieces of information. You get the text back in your own voice, with no facts added.

It extends Peter Yang's [no-ai-slop](https://github.com/petergyang/no-ai-slop) with the catalogue that Wikipedia editors keep at [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).

## What it does

The skill cuts stock phrases, inflated claims, decorative formatting, and lines left over from a chat window. A sentence that sounds like you stays as you wrote it. Facts stay as certain or uncertain as they were, and apologies and promises keep your wording.

Wikipedia's page says, in bold: "Please do not merely treat these signs as the problems to be fixed; that could just make detection harder." The skill follows that warning. When a sentence is vague, the skill ends it at what you stated, cuts it, or leaves it alone, and asks you for the missing fact.

Loose notes are put in order and joined into sentences. The rules allow a "because" or a "so" only where one of your notes says it.

A disclosure of AI assistance stays in the text. Someone who wants unchecked chatbot text to pass as their own can still use the skill that way, and nothing in it can prevent that.

## How to ask for it

Paste the text under a plain request:

```text
Rewrite this paragraph:

(your text)
```

"Rewrite this" keeps the headings and bullets of a pasted answer. "Rewrite this as a message to a colleague" gives prose.

Claude decides whether to load the skill. To be sure it runs, call it by name:

```text
/no-ai-writing-signs (your text)
```

## What you get back

- The whole text, edited, in one version.
- A section called What changed, which lists the cuts and the reasons.
- A section called Needs from you, when something is open. It holds at most two questions about missing facts, and any leftover for you to settle, such as an unfilled placeholder.

If a placeholder is still in the text, the reply says first that the text is not ready to publish or send.

This example comes from one session on 2026-12-17, and another run will word things differently. The request did not name the skill.

```text
Rewrite this paragraph:

Our new onboarding flow represents a significant step forward for the platform, streamlining the signup experience and empowering users to get started faster than ever. It's not just about fewer screens, it's about building trust from the very first click. The flow now has three steps instead of seven, and the billing form has moved to the end. These changes underscore our commitment to a seamless, intuitive, and user-friendly experience.
```

The reply:

```text
Our new onboarding flow has three steps instead of seven, and the billing form has moved to the end.

**What changed**
- Merged the opening with the third sentence, the only one with facts.
- Cut "significant step forward" and "streamlining the signup experience": generic praise, no fact behind it.
- Cut "get started faster than ever": no signup time given to back it.
- Cut "not just about fewer screens, it's about building trust": stock contrast, trust claim unsupported.
- Cut last sentence: restates the praise, fits any product.

**Needs from you**
- How long does signup take now, and how long did it take before?
- Why did the billing form move to the end?
```

## What it does not do

- It does not judge whether a text was written by AI, and it has no report on the signs it finds.
- It does not write a text from nothing.
- It makes no decision for you. In a message to someone else, whatever your draft leaves open stays open.
- It does not check references. Links and citations stay in place, and tracking parameters such as `utm_source=chatgpt.com` are stripped from links.
- Its description tells Claude not to load it for proofreading alone, summaries, translation, code, commit messages, changelogs, or a change of format only.

## Install

Clone the repository:

```sh
git clone https://github.com/Dacomis/no-ai-writing-signs
cd no-ai-writing-signs
mkdir -p ~/.claude/skills
```

Then copy the skill folder:

```sh
cp -r skills/no-ai-writing-signs ~/.claude/skills/
```

Or symlink it, so that `git pull` updates the installed skill:

```sh
ln -sfn "$PWD/skills/no-ai-writing-signs" ~/.claude/skills/no-ai-writing-signs
```

Delete `~/.claude/skills/no-ai-writing-signs` before you update a copy or change from a copy to the symlink. Copying over an older version leaves its removed files behind. The skill needs both of its files: [`SKILL.md`](skills/no-ai-writing-signs/SKILL.md) has the rules, and [`eval.md`](skills/no-ai-writing-signs/eval.md) has the checks it runs on its own output.

## Limits

- The rewrites have been tested on a small scale. [`research/review-13.md`](research/review-13.md) ran 12 edits of texts the skill had not seen, three each of a paragraph, a Claude Code answer, a message, and a set of loose notes. It found no serious or minor fault in them. Twelve runs do not give a rate, and the review says the true rate of serious faults can still be as high as 22% (one-sided, 95%). One reviewer classed the runs, every prompt named the skill, and the longest text was about 160 words. The description and the rules on closing chat offers, headings and lists changed after those runs. The review's second part read 24 more edits on the final text and found one serious fault: an opening line told the reader to do a step that the draft made conditional.
- No text from a real user has been tried. Every test text was written for the tests.
- Check the result when you paste notes that contradict the other person. In 1 of 4 runs on such a case, the edit drew a conclusion for the writer. The note said a charge was "on two lines but they're different", and the edit told the colleague that it "isn't billed twice". The earlier version had no serious fault in 2 runs on the same prompt. The review calls it the safer of the two there, and says so few runs cannot show a difference in rate.
- Two numbered items can hold more than two questions. In 6 of the review's 10 further runs, they asked three or four things.
- A pasted Claude Code answer keeps its headings, bullets, steps, tables and code unless you ask for a message or prose, or name a destination that does not show Markdown. All of it stayed in 4 of 4 runs on two new answers. On a third answer, one of three headings was dropped in 5 of 5 runs, with its fact moved to a bullet.
- A stock line that reads as a promise stays. "We remain committed to keeping you informed every step of the way" was still there in 3 of 3 edits.
- Claude can skip the skill when you do not name it. [`research/triggering.md`](research/triggering.md) tested the current description on 2026-12-17. The skill loaded in 40 of 40 sessions on eight prompts that should load it, and in 0 of 24 on eight that should not. A second occasion about two and a half hours later, on the same machine, gave the same rates. The agent that wrote the description also wrote nine of the 16 prompts, and it worded one clause with one of them in view. Over both occasions, the file calls a miss rate above about 4% unlikely for the eight prompts that should load the skill, and it says less about other wordings.
- The word lists are English, and no text in another language has been tested.
- Wikipedia's catalogue was read on 2026-12-14. It describes informational writing and leaves out signs specific to fiction. Its editors revise it, so this copy will fall behind.

## How it differs from no-ai-slop

Most of the editing method is no-ai-slop's: the principles for keeping the writer's voice, the ban on invented facts, the word lists, and all 18 of its patterns, some of them shortened. Both skills make the smallest edit that works and return the whole draft with a What changed section. No test has compared their results.

This skill adds:

- seven patterns from Wikipedia's catalogue: vague association, source narration, hedging disclaimers, reflexive triads, brochure prose, stock outlines, and a shift in style
- 14 more banned words, and a second list that is thinned only when three or more of its words appear close together
- rules for chatbot leftovers: chat lines, unfilled placeholders, leaked citation markers, tracking parameters, and Markdown where it will not render
- two patterns for messages: customer-service voice and canned assurance
- a rule for loose notes
- tighter limits on what an edit may add. Both skills forbid invented facts. This one also forbids a plainer phrase standing in for a vague one, and keeps each apology and promise as worded.

Some rules are looser here. A banned word stays in its literal sense, as in "test harness". Any pattern may stay in a line that carries the writer's voice, while no-ai-slop writes no such exception into its pattern rules. A contrast stays when it answers a claim someone made. A text of 100 words or more can keep two em dashes, where no-ai-slop asks that they clearly beat other punctuation. no-ai-slop cuts headers over two-sentence sections and bullets that would read better as prose, while this skill keeps each heading and bullet that holds a fact.

no-ai-slop does some things this skill does not. It can name the AI patterns in a text without rewriting it, and it asks about the audience and the goal when they are unclear. It is also shorter, at about 2,200 words in two files against about 4,800 here.

For rewriting, one of the two is enough. With both installed, this skill's description asks Claude to prefer it. In the triggering tests, "does this read as AI-written?" loaded no-ai-slop in 5 of 6 runs and this skill in none.

## Research and the earlier version

[COVERAGE.md](COVERAGE.md) maps each sign in Wikipedia's catalogue to its rule, or says that it is not covered. [`research/`](research/) holds the notes the skill was built from and the independent reviews.

An earlier version also wrote reports on the signs in a text, had a procedure for replies, and covered commit messages and changelogs. Commit `b4a78c6` is the last one with those parts. Reviews 1 to 12 in `research/` judge that version and the ones before it. Review 13 judges this one.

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

The rule descriptions for those signs are written in new words. The words and phrases added to upstream's lists, the leaked strings, and the quoted examples come from those pages.

## Licence

Two licences apply. The split below is the maintainers' reading of them, and it has had no legal review.

[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) covers the material adapted from the Wikipedia pages listed under Credits. The full licence text is in [LICENSE-CC-BY-SA-4.0](LICENSE-CC-BY-SA-4.0). That material sits in five files.

- [`research/wikipedia-signs.md`](research/wikipedia-signs.md), all of it. It paraphrases the pages section by section and reproduces their word lists and quoted examples.
- [`SKILL.md`](skills/no-ai-writing-signs/SKILL.md), in four parts. The first is the sections Reading the signs, Chatbot leftovers, and Messages, with the standard for What changed under The job. The second is the patterns Vague association, Source narration, Hedging disclaimers, Reflexive triads, Brochure prose, Stock outline, and Style shift. The third is the "Overused together" list and the banned words from "testament" to the end of that list. The fourth is the words and examples added from the pages to upstream's rules and principles, which [COVERAGE.md](COVERAGE.md) traces in its rows marked "merged" and in row 66.
- [`eval.md`](skills/no-ai-writing-signs/eval.md), in the checks under Reading the signs, Chatbot leftovers, and Messages, in check 6 under The job, and in checks 5, 6, 7, and 13 under Patterns to cut.
- [COVERAGE.md](COVERAGE.md), in the "Wikipedia sign" and "Caveat" columns and in the words the last column quotes from the pages.
- This README, in the sentence quoted from Wikipedia under "What it does".

That material is by Wikipedia contributors, at the revisions recorded in `research/wikipedia-signs.md`. It was selected, paraphrased, regrouped, and generalised for use outside Wikipedia. If you reuse it, keep the attribution and the licence. Each of those files carries its own notice.

MIT covers everything else, including the text that comes from no-ai-slop and the files under `research/` not named above. See [LICENSE](LICENSE), which keeps upstream's copyright notice.
