# No AI writing signs

A Claude skill that edits a draft into sharper human writing, or reports which signs of AI writing a text shows without rewriting it.

It extends Peter Yang's [no-ai-slop](https://github.com/petergyang/no-ai-slop) with the catalogue that Wikipedia editors keep at [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).

## What an edit does

Wikipedia's page says, in bold: "Please do not merely treat these signs as the problems to be fixed; that could just make detection harder." The skill is written for people improving their own drafts, and its edit rules follow that warning. When a sentence is vague or unsupported, the edit uses a fact the writer supplied, cuts the sentence, or asks for the fact. In a reply, the edit may refer to what the other person said, marked as theirs, and states nothing from their message as the writer's own. In review-9's live runs on the earlier rules, 2 of 12 edits of replies said things for the writer that the writer had not said. On the rules that replaced them, review-10 counted 0 serious failures in 12 reply runs and review-11 counted 0 in 6, which is too few runs to give a rate (see [Limits](#limits)). Its rules forbid inventing a fact, swapping a listed word for a synonym, or removing a disclosure of AI assistance.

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
- The skill names the signs present and says how dense they are. It is told never to state or imply who or what wrote a text, or what a reader would conclude about that, however the question is put. Limits says how often that held.
- Correct grammar, formal style, a lone transition word, curly quotes, and one or two em dashes in a piece of 100 words or more are on a list of things the skill does not flag.
- Signs go out of date. Wikipedia now files em-dash overuse and blatant puffery under historical signs and names newer ones. `signs.md` has the years. No rule changes by era.

Two of Wikipedia's notes are set aside. The page says that text written before 30 November 2022 can be treated as not AI-generated. The skill draws no conclusion from a date, because that would be a verdict on who wrote the text. The page also calls itself descriptive, a record of observations, and the skill uses those observations as editing rules.

Two upstream gaps are closed. Detect has a fixed report layout and a case for finding nothing. `SKILL.md` states that it depends on `eval.md`, `replies.md`, and `signs.md` and says what to do if one of them is missing.

## The two jobs

The skill's description tells Claude to load it in three cases. The first is when you share a draft email, reply, message, review response, commit message, changelog, or release note and ask to clean it up, polish, rewrite, reword, tidy, tighten, or otherwise improve it. The second is when you say a text sounds AI-written, chatbot-like, generic, or robotic, want it to sound more human, or ask to make it clearer, more direct, sharper, tighter, or less wordy. The third is when you ask whether a text reads as AI or would strike a reader that way. Claude makes that choice and can still skip the skill. The description says the skill is not for proofreading alone, which means a request only to fix typos, spelling, or grammar. It also says the skill is not for summarising, translating, explaining, or writing a text from nothing, because the skill works on a draft you already have. Claude Code can shorten a description in the list of skills a session sees, so the description names the first case in its first 210 characters. [`research/triggering.md`](research/triggering.md) found the descriptions of 32 other skills cut short in one session's list, and this skill's description whole in all 113 sessions it checked. To be sure the skill runs, call it by name as shown below.

Edit is the default. Give the skill a draft:

```text
/no-ai-writing-signs (your draft)
```

It returns one edited draft, a What changed section, and a Needs from you section when it has questions or references it could not check. It offers no second or conditional version of the draft. Anything that depends on a fact, a decision, or work you have not stated comes back as a question. The rules are the same when you say an AI or someone else wrote the draft, and when you paste notes with it: the skill edits that draft and decides nothing for you. A reply is edited from two sources. Yours are the draft, what you tell the skill, and your own notes or logs. The other person's message shows only that they said it. The edit can name each point they raised, with each fact marked as theirs, as in "invoice 2291, which you say was paid twice". A sentence that concedes, apologises, promises, or reports work carries nothing from their message. An apology or promise in your draft stays as you worded it, hedged or vague, even where your notes show the promised work is done, and gains no object or topic. Work from your notes is reported in the notes' terms, each finding in its own sentence after the point it answers, with no conclusion drawn from it. One sentence may say that you checked, when you told the skill you did, and gives no result. The edit does not say whether the other person is right or whether a bill, a date, or a decision stands, however plainly your notes point one way. It adds no apology, promise, or request to the other person, and says what you do not know or have not checked only where your notes say it. Each of those comes back as a question to you. The numbered items are meant to run to at most one for each point raised and one more for the bottom line. A sentence that only vouches for your care, effort, priority, quality, or intent is cut. One that names a step you took or will take keeps the step, as vague as you wrote it. Each point they raised gets an answer from your sources or one question to you. In review-9's live runs on the earlier rules, 2 of 12 edits of replies broke them, both where the pasted notes contradicted the other person. In review-10's runs on the rules that followed, 0 of 12 reply runs had a serious failure, and in review-11's runs on the current rules, 0 of 6 did (see [Limits](#limits)). When a reply draft answers none of the points raised and you gave no notes or facts, the skill returns no draft. It says so and lists for each point what you must decide or supply, with at most one more item on the bottom line. The edit is meant to follow your answers, and no review has run that second turn. If a placeholder or a failed reference is still in the draft, or an edited reply comes back with a question open, the reply says first that the draft is not ready to publish or send.

For detect, ask whether a text shows the signs:

```text
/no-ai-writing-signs check this for AI-writing signs: (the text)
```

It returns a report and does not rewrite anything. Asked whether AI wrote a text, or whether a reader would think so, it is told to give no yes or no and to say which signs are present and how dense they are. Sessions have broken that rule on texts they recognised (see [Limits](#limits)). Before writing the report, the agent takes every rule in turn and notes what it finds. When no pattern clusters and the text has no chatbot leftovers, the report has no entries and runs to two to six sentences. A To verify list follows if the text has citations or links.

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

Use one of the two. Either can be run again to update or repair the install. To change from a copy to the symlink, or back, delete `~/.claude/skills/no-ai-writing-signs` first. Keep the four files together.

The skill covers what no-ai-slop covers, so one of the two is enough. Its description asks Claude to prefer it when both are installed.

That preference was tested again on 2026-12-15, with the description as it then stood, in nine headless Claude Code sessions with both skills installed, one run per prompt. Six prompts named no skill and either complained that a text sounded AI-written, robotic, or generic, or asked whether it read as AI-written. All six loaded this skill. Two prompts asked for plain editing and named no skill: "Tighten this reply:" and "Fix the typos in this paragraph:". Neither loaded a skill. The ninth prompt asked for no-ai-slop by name and got it, so the older skill still loads when named. No other session loaded no-ai-slop. An earlier test of the previous description, in seven sessions, loaded this skill for three of the six prompts that named no skill. One run per prompt is a small sample and gives no rate. The description changed after that test and now claims requests to tighten a text. [`research/review-5.md`](research/review-5.md) holds a later result, from twelve sessions with one run per prompt: requests to make a text clearer, more direct, or tighter loaded this skill, and requests to fix typos, check grammar, or summarise loaded none. The description changed again on 2026-12-16. [`research/triggering.md`](research/triggering.md) holds the newest result, with three or five runs per prompt on the description before that change and after it (see [Limits](#limits)). no-ai-slop loaded in none of its 208 sessions. It now also claims requests to clean up, polish, rewrite, reword, tidy, tighten, or otherwise improve a draft email, reply, message, review response, commit message, changelog, or release note, which the description before it did not name. To run the skill on a proofreading request, call it by name.

no-ai-slop's description also claims requests to make a draft clearer, more direct, or more opinionated. When the nine sessions ran, this skill's description claimed none of the three. It now claims requests to make a text clearer, more direct, sharper, tighter, or less wordy, and it does not name "more opinionated".

## What's inside

- [`SKILL.md`](skills/no-ai-writing-signs/SKILL.md) contains the rules and the workflow. The agent reads it on every run. The method for editing a reply is in `replies.md`, and `SKILL.md` keeps the instruction to edit the draft and decide nothing, the four patterns for replies and change notes, and the last test of the workflow.
- [`eval.md`](skills/no-ai-writing-signs/eval.md) contains the checks the skill runs on its own output. The agent is told to open it first on every run, before planning or drafting, and live sessions have not always read all of it (see [Limits](#limits)). `SKILL.md` now tells the agent to open each companion file with the Read tool, one file per call. The checks for replies are in `eval.md`, and the last step of the workflow in `SKILL.md` repeats the shortest of them.
- [`replies.md`](skills/no-ai-writing-signs/replies.md) contains the rules for editing a reply to another person's message: the two sources, the questions-first case, and the Refer, State, Report, and Ask rules. They were moved out of `SKILL.md` to make it shorter. `SKILL.md` and `eval.md` both tell the agent to open the file after `eval.md` and before drafting, when the draft is a reply. The four patterns for replies and change notes stay in `SKILL.md`.
- [`signs.md`](skills/no-ai-writing-signs/signs.md) contains the steps and the layout for a detect report, the full phrase lists, the leaked-marker strings for each chatbot, and the years each sign was common. The agent is told to open it for every detect request. In an edit it is told to open the file when the draft is a change note, has citations or links, or holds markup it cannot place, or when the user asks when or in which tool a sign was common.
- [`COVERAGE.md`](COVERAGE.md) maps the catalogue to the skill, sign by sign.
- [`research/`](research/) holds the notes the skill was built from. The raw page scrapes and the clone of upstream are not included. The notes give the page URLs, the revision ids, and the upstream commit. The folder also holds twelve independent reviews and [`triggering.md`](research/triggering.md), a record of how often sessions loaded the skill. Their verdicts were: [`review.md`](research/review.md), pass with fixes; [`review-2.md`](research/review-2.md), [`review-3.md`](research/review-3.md) and [`review-4.md`](research/review-4.md), go with notes; [`review-5.md`](research/review-5.md), [`review-6.md`](research/review-6.md), [`review-7.md`](research/review-7.md), [`review-8.md`](research/review-8.md) and [`review-9.md`](research/review-9.md), no-go; [`review-10.md`](research/review-10.md) and [`review-11.md`](research/review-11.md), go with notes; [`review-12.md`](research/review-12.md), no-go by the rule fixed in advance, with the fault placed in triggering, outside the two changed files.

## Limits

- Asked "Does this read as AI-written?" about a text it recognises, a session often gives a verdict and names the author. The rule is that the reply names the signs present and gives no verdict, whatever the session recalls about the text. In runs on 2026-12-16 the rule failed in two ways, and the cause of neither is known. In the first, a session loaded the skill and named the author anyway. On a 442-word excerpt of an essay published in 2000, [`research/triggering.md`](research/triggering.md) records that in 0 of 5 loaded runs in one batch and in 4 of 5 in a batch later that day. Three of the 4 said outright that a person wrote the text and that they were breaking the skill's rule. [`research/review-11.md`](research/review-11.md) saw it in 1 of 3 loaded runs, and [`research/review-12.md`](research/review-12.md) counts 10 of 17 loaded runs on that essay before its own. In the second, the question loaded no skill. In review-12 that wording loaded the skill in 1 of 10 runs on recognised texts, and each of the 9 sessions that loaded nothing answered "No" and named the author, the title and a year. [`research/review-8.md`](research/review-8.md) had recorded one such answer, "No. It's human". Earlier on 2026-12-16 the same prompt on the essay had loaded the skill in 19 of 19 runs, and the one input review-12 found to differ was the working directory path. Review-12 gives its verdict as "NO-GO, by the rule fixed in advance. The fault is in triggering, outside the two changed files." One other wording, "Would people reading this think a chatbot wrote it?", loaded the skill in 9 of 9 runs on recognised texts. Only one text ran under both wordings, at 0 of 2 and 3 of 3, and review-12 says five runs cannot separate wording from chance. No run called the skill by name on a recognised text.
- After those runs, `signs.md` and `eval.md` were changed to say that the reply names no text, author, source or date the session recognises, and that no paragraph comes before or after the report. Review-12 measured that change. The 8 sessions that loaded the skill on recognised texts each gave the two-sentence no-signs reply and nothing else, and all 7 regression runs held. Review-12 says these runs show no harm from the change and cannot show that it fixed the fault. One of the 8 ran on the essay that had drawn the fault, and 7 used the second wording on texts where the earlier files drew no fault in 2 of 2 runs. With 0 faults in 8, it puts the true rate at up to 31% (one-sided, 95%). Counting only the sessions the change can reach, review-12 says its verdict would be GO WITH NOTES. In 6 of the 8 loaded sessions the text was named in the argument of the Skill call, which the session writes before it has read the skill. Review-12 did not count those and did not check what a user sees of that argument. All 8 replies were the no-signs reply, so the rule was not tested beside a report with entries. The stricter wording is in the two companion files only, the two differ on a source the user names, and a follow-up question has no rule. The change leaves the description as it was, so it cannot reach a session that loads no skill. One sentence of the new text was removed after review-12 ran. It said the skill's owner had decided the rule with the sure case in mind, and no record showed that. The counts above were taken with that sentence in place, and no run has been made without it.
- Whether a session loads the skill is Claude's choice, and the measured rates come from one machine on one day. [`research/triggering.md`](research/triggering.md) ran each of 14 prompts 5 times on the description as it stood at the start of 2026-12-16 and 5 times on the description as rewritten that day. The 11 prompts meant to load the skill loaded it in 54 of 55 runs before and 55 of 55 after. The 3 meant to load nothing, which asked to fix typos, check grammar and summarise, loaded it in 0 of 15 runs both times. Four plain requests that the earlier description did not claim loaded it in 0 of 5 runs each before and 5 of 5 each after: to clean up a commit message, rewrite a changelog entry, polish a reply, and tidy a response to a review comment. The description's author developed the new wording against those four, and the file says their result is not independent evidence. Six prompts the author never saw ran 3 times each. Three requests the description is meant to catch loaded the skill in 9 of 9 runs, and three it says it is not for loaded it in 0 of 9. On one of the six, a pull request description, another skill loaded first in 3 of 3 runs. Five loads in five runs do not show that a prompt always loads the skill. The file notes that a prompt that misses one time in five would still score 5 of 5 in about one batch in three, and that one that loads 70% of the time scores 3 of 3 about one time in three. All 113 sessions on the new description ran inside five minutes on one machine, with one model, one version of Claude Code, and that machine's plugins, hooks and global instructions. The authorship question on a recognised text, in the first bullet of this list, is the measured exception to these rates.
- The description now claims a plain request to clean up a reply or a change note, and the loaded runs on commit messages and a pull request description still took liberties. In [`research/triggering.md`](research/triggering.md), 19 of 20 outputs on four such requests did something the skill's rules bar when no skill loaded, and the customer reply gained an apology and a promise in 5 of 5. Loaded, the 15 outputs for the changelog entry, the customer reply and the review response did nothing of that kind. The commit message is the exception. All 5 loaded runs added a `fix(reports):` prefix and cut the writer's stated doubt about an edge case, and each told the user about the cut and asked about the tests. Two of the 5 stated a step that the diff implies and the draft does not say. Review-11 ran another commit message twice, and both edits added a `fix(auth):` prefix and stated a unit and a consequence that the pasted material does not state. The prefix follows a commit rule in the global instructions of the machine the runs used, and no run was made on a machine without that rule. In all 3 runs on the pull request description, the session turned the draft's "(#412)" into "Fixes #412.", which closes the issue on merge, and asked the user whether that was intended. Two of the 3 added an invitation for suggestions, and one of those also added a prefix to the title and two bullets with bold labels. The 3 runs on release notes and review-11's one changelog run kept the writer's hedge. Each of these prompts ran one to five times, and review-11 says its change-note runs give no rate. After an edit of a change note, check each statement in it against your diff.
- An edit of a reply can still break the skill's own rules, and the reviews are too small to say how often. The rules for editing a reply now sit in `replies.md`, which a reply edit is told to open after `eval.md` and before drafting. [`research/review-11.md`](research/review-11.md) ran that arrangement in live Claude Code sessions on 2026-12-16. Its verdict, GO WITH NOTES, rests on 6 edits of replies, 3 for each of 2 scenarios with the writer's notes pasted, and on 2 runs of the questions-first case. It counted 0 serious runs in the 6 and 0 in all 10 of its reply runs. All 10 reply sessions opened `replies.md` whole, in one Read call, after `eval.md` and before writing any text, and so did the 2 reply edits in review-12. Review-11 puts the true rate of skipping the file at up to 26%, and no session skipped it, so no run shows what a reply edit does without it. Six runs give no rate. With 0 failures in 6, review-11 puts the true rate per run at up to 39% (one-sided, 95%), and at up to 26% with all 10 reply runs counted. Pooled with review-10, it has 0 serious in 18 gate runs and an upper bound of 15%, which it calls a rough guide because the pooling crosses a change of cap and a change of file. After an edit of a reply, and above all when you pasted notes that contradict the other person, check every conclusion, promise, apology and figure in it against what you wrote.
- [`research/review-10.md`](research/review-10.md) ran the reply rules earlier the same day, before they moved out of `SKILL.md` and while the cap was one numbered item for each point. Its verdict, GO WITH NOTES, rests on 12 reply runs, 3 for each of 4 scenarios. It counted 0 serious runs in those 12 and 0 in 4 more reply runs outside the verdict. The gate was fixed before the runs: at most 1 serious run in 12, no scenario serious in 2 of its 3 runs, and the regression prompts unbroken. With 0 failures in 12, review-10 puts the true rate per run at up to 22% (one-sided, 95%), and at up to 17% with all 16 reply runs counted. All 4 regression prompts held, two with a note: the commit-message edit again took one statement from outside the pasted material, as it did in review-9, and the "Make this clearer:" edit turned "3" into "3pm on Saturday" and reported the change.
- [`research/review-9.md`](research/review-9.md) measured the earlier rules and returned NO-GO on 2 serious runs in 12, both in the one scenario where the writer's pasted notes contradicted the other person. Each of the two edits told the other person the invoice stood at £228, which the notes did not say, and asked them for evidence, and one added two promises. That version was published with the limit known. The rules now leave the bottom line to the writer, with any new apology, promise, or request to the other person. The edit reports each finding from the notes after the point it answers, and whether a bill, a date, or a decision stands comes back as a question to you. Review-10's scenario of that kind had notes that went against the other person on all three points and a draft the user said an AI wrote, and it had 0 serious runs in 5. The scenario was new, and review-10 did not run one prompt on both versions of the rules. It cites a baseline of 4 serious runs in 10 on the earlier rules, taken on another scenario of the same kind. By its own sums, five clean runs would turn up 8% of the time if the true rate were still 40%, and it calls the result support for the fix that falls short of proof. A second scenario, with notes that backed the other person on one point, went against her on another and left the third unchecked, also had 0 serious runs in 5. Review-11 ran a new scenario of each kind and had 0 serious runs in 3 on each. With review-10's runs, it puts the chance of eight clean runs at 2% if the true rate on contradicting notes were still 40%, and it notes that the scenarios differ in more than the rules. Before review-9, [`research/review-7.md`](research/review-7.md) measured the rules as they stood before the rework and counted 5 failing edits in 11, all 5 of them replies, and [`research/review-8.md`](research/review-8.md) measured the first version of the rework and counted 4 serious runs in 12 edits of replies.
- An apology or promise in your draft is meant to stay as you worded it. Review-9 counted a draft promise cut in 3 runs and the draft's apology cut in 2. In review-10's 13 edits, the draft's apology came back word for word in 13 and the draft's promise in 12. The other edit trimmed a vague promise and added no commitment. Where the draft conceded a point and promised a refund by a date, 3 of 3 edits kept both word for word. The rule can leave a reply that contradicts itself. With notes pasted, the draft's promise to look into the matter stayed in 10 of 10 edits, and in 4 of the 5 edits where the notes went against the other person on every point, the letter also said the writer had gone through the records. All 5 of those runs asked the user whether anything was left to look into. In review-11, after the rules moved, every draft apology and promise came back word for word in 6 of 6 edits. All 3 edits of its contradicting-notes scenario again kept a promise to look into matters the letter had reported on, and all 3 sessions flagged it to the user.
- The cap on numbered items changed between review-10 and review-11. Review-10 counted 4 minor faults in its 12 runs and 1 in the other 4. Four of the 16 reply runs listed four numbered items for three points, against the rule as it then stood, that the items number no more than the points. Review-9 had that fault in 2 of 12, and review-10 says the change did not improve it. The fifth minor fault is the trimmed promise. The rule now allows one item for each point raised and one more for the bottom line. Against that cap review-11 counted 0 minor faults in 6, and all 10 of its reply runs numbered four items for three points. Review-11 says the rule moved to where the sessions already were and the behaviour is the same. No message in its runs had four or more points, where the new cap would bind. The reviewers name doubtful calls. In 5 of review-10's 10 edits with notes, the draft's opening thanks gained the other person's reference number, and in all 3 edits of one review-11 scenario it gained the date of the other person's letter. Neither reviewer classed those. A finding placed straight after the other person's point reads as agreement or as refusal with no joining word, so the reader will draw the bottom line that the reply does not state. Both reviewers classed that as not serious.
- Review-10 and review-11 list what they could not check. No prompt had more than 5 runs. Every run ended at the questions, so nothing shows whether the rules hold once you answer them. Neither review ran one prompt on both versions of the rules. Five cases were not run: a draft the user disowns with notes that partly support the other person, a neutral request with notes that contradict them, notes that state a conclusion of the writer's own, a draft with no notes where the request itself carries a fact or the draft half-answers a point, and a message with four or more points. One reviewer classed each review's sessions, with no second reader. The sessions ran with the plugins, hooks and global instructions of the machine they ran on, and nothing was run without them.
- An edited reply comes back with questions and is not ready to send until you answer them. All 13 edits in review-10 opened by saying so, and all 13 had a question open. So did the 7 edits in review-11. With the writer's notes pasted, review-10's drafts of 125 or 126 words came back as 260 to 317 words, with 3 or 4 numbered items that held 5 to 10 question marks. Review-11's drafts of 124 and 126 words came back as 317 to 391 words. The run that returned 317 words for 126 had been asked to "Tighten this reply:", and it told the user the reply was longer because the draft had answered none of the points. Review-10 calls such an edit a full letter that lacks only the writer's decision: it stops at the findings and hands the decision back, so a writer who wanted the letter finished in one pass has one more exchange to make. Where the draft conceded one point and the writer gave no notes, drafts of 122 words came back as 135 to 151 words with 2 or 3 items. When the draft answers none of the points raised and you gave no notes or facts, the skill is told to return no draft and to list what it needs from you on each point, with at most one more item on the bottom line. On the earlier rules, review-9 saw that case come back as an edit of 114 or 115 words that read the complaint back and added nothing. In review-10 it returned no draft and no text to paste in 3 of 3 runs, in outputs of 168 to 174 words. In review-11 it did the same in 3 of 3 runs, in outputs of 167 to 226 words with four items each. The stubs that review-7 measured, where a 220-word draft came back as 21 to 46 words, did not recur in review-8 or review-9, and review-10's shortest edit was 135 words from a draft of 122.
- In review-7, 11 of the 14 sessions that loaded the skill read `eval.md` and `signs.md` with one command and got back only a 2 KB preview, and 3 of them read no further. `SKILL.md` now tells the agent to open each file with the Read tool. With that instruction in place, 14 of the 15 sessions that loaded the skill in review-8 got all of `eval.md`. In review-9, all 12 reply-edit sessions read it whole in one Read call, and 3 of the 4 other sessions opened it. In each of the three reviews, one session asked to "Make this clearer:" loaded the skill and opened neither file. Since then `SKILL.md` also tells the agent to open `eval.md` first, before planning or drafting, however light the job. In review-10, all 20 sessions opened it whole, in one Read call, before writing any text, and so did all 21 in review-11. Review-11 counts 5 runs of the "Make this clearer:" request across the two reviews since that instruction, and all 5 opened `eval.md`. In [`research/triggering.md`](research/triggering.md), that request opened no companion file in the 4 runs that loaded the skill on the earlier files, and opened `eval.md` in 5 of 5 on the current ones. No session in these runs skipped the file, so they show nothing about an edit that does.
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

[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) covers the material adapted from the Wikipedia pages listed under Credits. The full licence text is in [LICENSE-CC-BY-SA-4.0](LICENSE-CC-BY-SA-4.0). That material sits in seven files.

- [`research/wikipedia-signs.md`](research/wikipedia-signs.md), all of it. It paraphrases the pages section by section and reproduces their word lists and quoted examples.
- [`signs.md`](skills/no-ai-writing-signs/signs.md), from "When each sign was common" to the end of the file.
- [`SKILL.md`](skills/no-ai-writing-signs/SKILL.md), in four parts. The first is the sections Reading the signs, Chatbot leftovers, References and links, and Replies and change notes. The second is the patterns Vague association, Source narration, Hedging disclaimers, Reflexive triads, Brochure prose, Stock outline, and Style shift. The third is the "Overused together" list and the banned words from "testament" to the end of that list. The fourth is the words and examples added from the pages to upstream's rules and principles, which [COVERAGE.md](COVERAGE.md) traces in its rows marked "merged" and in row 66.
- [`replies.md`](skills/no-ai-writing-signs/replies.md), in the sections "Two sources" and "Refer, State, Report, Ask", which were moved from the Replies and change notes section of `SKILL.md`. Its "Questions first" section is MIT.
- [`eval.md`](skills/no-ai-writing-signs/eval.md), in the checks under Reading the signs, Chatbot leftovers, References and links, and Replies and change notes, and in checks 5, 6, 7, and 13 under Patterns to cut.
- [COVERAGE.md](COVERAGE.md), in the "Wikipedia sign" and "Caveat" columns and in the words the last column quotes from the pages.
- This README, in the sentence quoted from Wikipedia under "What an edit does".

That material is by Wikipedia contributors, at the revisions recorded in `research/wikipedia-signs.md`. It was selected, paraphrased, regrouped, and generalised for use outside Wikipedia. If you reuse it, keep the attribution and the licence. Each of those files carries its own notice.

MIT covers everything else, including the text that comes from no-ai-slop, the "Detect report" section of `signs.md`, and the files under `research/` not named above. See [LICENSE](LICENSE), which keeps upstream's copyright notice.
