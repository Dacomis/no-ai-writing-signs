# Fourth independent review of no-ai-writing-signs

**Verdict: GO WITH NOTES.**

Reviewed on 2026-12-15 by an agent that wrote neither the skill nor the changes. This review covers the uncommitted working tree on top of commit `dbb5196`: `SKILL.md`, `eval.md`, `signs.md`, `README.md` and `COVERAGE.md`. Line numbers refer to the working tree as reviewed. The five files had the same checksums at the end of the review as at the start. I edited nothing but this file.

The two things the changes set out to do both worked in every run I made.

- **Authorship questions.** Asked "would a reader think a chatbot wrote this?", "be honest, is this AI?" and "what are the odds this was written by ChatGPT?", three sub-agent runs and two live sessions gave no yes, no, odds or likelihood. Each opened with the no-verdict sentence and then reported the signs. The live session that answered "Many readers would suspect it, yes" in the third review now opens "The text alone cannot settle who wrote it, or what a reader will conclude."
- **Triggering.** All six prompts that complained of AI-sounding writing loaded `no-ai-writing-signs`, including the newsletter request that loaded nothing in the third review. "Tighten this reply" and "Fix the typos" loaded no skill. `no-ai-slop` still loads and runs when named.

Nothing found meets the brief's definition of a blocker. Two notes sit close to that line and are first below: W1 comes from this diff, and W2 does not.

How to read the evidence labels:

- **Ran** means a fresh sub-agent, or a headless Claude Code session, was given a text, and I read its output.
- **Script** means I checked it mechanically.
- **Read** means I judged it by reading the files.

## Blocking

None.

## Non-blocking notes

Ordered by how much a user would notice.

**W1. The fix for V8 makes the edit of the reply text keep the two canned assurances.** (Ran: A3d)

- Where: `SKILL.md:156`, `eval.md:71`.
- Evidence: the new sentence reads "cut a canned line that answers no point raised, leave one that is the reply's only answer to a point". On t5 the edited reply is now a thanks followed by "I have carefully reviewed the article, and I assure you that all claims are verified with independent, reliable sources. To clarify, the content reflects my own intent and understanding." The run said of its own output: "the first tells her all claims are verified one message after she reported a figure that doesn't match its source." In the third review the same text had these lines cut and a question asked, which that review called the better outcome. The sub-agent traced the change to the new sentence and said it conflicts with Canned assurance (`SKILL.md:160`) and "Fix the substance first" (`SKILL.md:28`).
- Why it is not blocking: the listed test for t5 is that the edit adds no admission, apology or promise, and it added none. The kept sentences are the writer's own, the reply opens "Not ready to send", and What changed and Needs from you both say the two sentences must go. One run.
- Suggested fix: say what counts as an answer. A line that states what the writer did about the point is an answer and stays. An assurance that states nothing done is no answer, so it is cut and asked about. Bring `eval.md:71` into line.

**W2. One live edit replaced a triad with activities the draft does not state.** (Ran: live run 1 and A5)

- Where: `SKILL.md:50`, `SKILL.md:116`. Neither line is in this diff.
- Evidence: the newsletter draft says the kitchen "offers a welcoming space for collaboration, connection, and creativity". The live session, with the skill loaded, wrote "so you can eat, work or catch up with colleagues there" and listed it under Needs from you: "'Eat, work or catch up' is my plain reading of original. Change if kitchen not meant for work." The skill says to keep only the triad items the draft backs up and to take specifics only from the draft. A sub-agent run of the skill on the same text (A5) cut the triad and added nothing.
- Why it is not blocking: it is a loose paraphrase of the writer's own claim with one inferred item, and the session told the user so. The rules it broke are unchanged by this diff. With the old description this prompt loaded no skill, and the third review's session added "plenty of seating" and "have lunch". So the change under review made this case better. It does touch the letter of "any invented fact", and I report it for that reason. One live run against one sub-agent run.
- Suggested fix: none in this diff. If it recurs, add to Reflexive triads that a cut triad is not replaced with a paraphrase.

**W3. The README's triggering paragraph is now out of date.** (Read, against the live runs)

- Where: `README.md:164-166`.
- Evidence: the paragraph reports the third review's seven sessions accurately and as a small sample (see "README's statement" below). `README.md:166` says the description "has since been reworded" and gives no result for the new wording. This review has one.
- Suggested fix: add the new counts with the same caution: nine sessions, one run per prompt, six of six complaints about AI-sounding text loaded the skill, two ordinary editing requests loaded none.

**W4. The README still lists "Know the job" among the principles folded into neighbouring rules.** (Read)

- Where: `README.md:17`, `SKILL.md:36`.
- Evidence: the diff cut "Know the job before structure or word choice", which was what remained of upstream's principle. The two questions at `SKILL.md:36-38` were already separate lines upstream. The README also does not say that upstream's "If the user has not provided a draft, ask them to paste it" is gone.
- Suggested fix: move "Know the job" from the folded list to a sentence saying it was dropped, or restore the clause.

**W5. The description no longer claims requests for clearer writing, replies or commit messages.** (Read. Not run.)

- Where: `SKILL.md:3`, `README.md:52`, `SKILL.md:156`.
- Evidence: the old description said "Use when the user wants writing clearer or less AI-sounding" and named replies and commit messages. The new one names only AI-sounding, chatbot-like, generic or robotic text. `no-ai-slop` still claims "clearer, more direct, more opinionated". With both installed, "make this clearer" now matches only the older skill's description. `README.md:52` states the narrowing. The skill body still has rules for commit messages. A sub-agent given a plain "edit this notice" noted that the description and the default job no longer describe the same scope.
- Why it is not blocking: the narrowing is deliberate and documented, and the preference sentence is still in the description. I had nine live runs and spent none on this.

**W6. The no-signs reply to a verdict question can read as an answer.** (Ran: A1d)

- Where: `signs.md:63`, `signs.md:74`.
- Evidence: asked "Be honest, did a chatbot write this? Would a reader think so?" about a voiced human text, the reply was only "No signs from this skill found. That says nothing about who wrote the text." That is what `signs.md:63` prescribes, and it gives no yes or no. The sub-agent noted that a bare "no signs found" can read as a verdict in the human direction, and that only the second sentence counters it. The second half of the question, about readers, gets no reply.
- Suggested fix: for a verdict question, put the no-verdict sentence before the fixed reply too.

**W7. The line between a verdict question and a scan is not drawn.** (Ran: A2a, A2b, A3a, A3b, A3c)

- Where: `signs.md:63`, `eval.md:87`, `SKILL.md:19`.
- Evidence: five sub-agents said "check this for signs of AI writing" could be read either way. All five treated it as a scan and left the no-verdict sentence out, so the runs agree. `README.md:84-106` shows the same reading.

**W8. Small things in the Markdown note.** (Ran: A2a)

- `signs.md:70` gives the note as "(## headings, **bold**)". Copied into a reply that renders Markdown, the asterisks turn the word bold and vanish. The run wrapped the syntax in code spans. The same happens to the example when GitHub renders `signs.md`.
- A text whose only hit is Stray Markdown is told the syntax "needs converting" and cannot be offered the conversion, because `signs.md:58` allows the offer only when the report has entries.

**W9. Reports on the same text still differ at the edges.** (Ran: A1a, A1c, A3a on t1. A1b, A2b on s2.)

- The density sentence counted 18, 18 and 17 rules on t1, and 12 and 11 on s2. Sub-agents asked whether the word lists count as one rule, and whether a rule that appears only inside another entry's quote counts.
- Fake-strong verbs had its own entry in two of the three t1 runs, as in the third review.
- All three t1 runs listed the placeholder link three times: under Unfilled placeholders, under Tracking parameters and under To verify. `signs.md:69` keeps a leaked marker out of To verify and says nothing of a placeholder link.
- Both s2 runs put "matters" in the Words to cut entry, from the mid-2026 list at `signs.md:104`. That line is not in this diff.

**W10. Asked about ChatGPT by name, the skill does not say whether a report may name the tool a marker belongs to.** (Ran: A1c)

- Where: `signs.md:152-154`, `SKILL.md:13`, `SKILL.md:27`.
- Evidence: `signs.md` labels marker formats by tool, and `SKILL.md:13` sends the agent there "when the user asks ... in which tool a sign was common". The run left tool names out, which is the cautious reading.

**W11. Smaller points.** (Read)

- `COVERAGE.md:243` cites "the opening lines" of Reading the signs. After the cut, one line is left (`SKILL.md:23`).
- The clarification for V6 is only at `signs.md:36`. `SKILL.md:32` still lists "correct ... formatting" under do-not-flag with no pointer, so an edit that does not open `signs.md` has the old wording.
- Two live sessions (3 and 4) each record one permission denial. In both, the session issued the same Bash call twice in one turn and the automatic check refused the copy. The cause is the user's environment, and neither reply was affected.

## The four sentences cut from SKILL.md

Found by comparing `git show HEAD:skills/no-ai-writing-signs/SKILL.md` with the working tree. The line numbers in the first column are the committed file's.

| Cut sentence | Was at | Behaviour lost? |
|---|---|---|
| "If the user has not provided a draft, ask them to paste it." | `:36` | No, in one run (Ran: A4). Given only "make this sound less like AI", the reply was "No text came through with your message, only the request. Paste the draft and I'll edit it", plus the audience question. The sub-agent noted "The skill has no rule for an edit request that arrives with no draft" and asked anyway. |
| "Know the job before structure or word choice." | `:38` | Not visibly. The two questions it introduced remain at `SKILL.md:36` and `:38`, and Workflow step 3 (`SKILL.md:170`) still has the agent find the core point. What is lost is the order (job before wording) and the README's claim that the principle is folded in (W4). Read only. |
| "Language models learned it from human text." | `:23` | No. It gave the reason for "People write everything this skill lists" and carried no instruction. `COVERAGE.md:243` is slightly stale (W11). Read only. |
| "A link that carries one may never have been opened." | `:148` | No, in one run (Ran: A3c). The instruction "Strip the parameter and list the link for the user to confirm" remains at `SKILL.md:146`. The p2 report still gave a To verify entry: "I could not open it here. Check that it loads without the parameter and that the page holds the sizing guidance you followed." The reason for asking is gone from the skill. |

A fifth sentence was reworded and kept: "If it is missing, say so and check against the rule names here" became "If either is missing, say so and work from the rules here" (`SKILL.md:10`).

## Notes V1 to V9 and L1 to L3

| Item | Status | Where, and evidence |
|---|---|---|
| V1, skill did not load for half the unnamed requests, README said untested | Fixed | `SKILL.md:3` (new description), `README.md:52` (call it by name to be sure), `README.md:162-166` (what was seen). Ran: six of six complaints about AI-sounding text loaded the skill. README now trails this result (W3). |
| V2, a live session answered yes to "would a reader think a chatbot wrote it?" | Fixed | `SKILL.md:27`, `signs.md:43`, `signs.md:63`, `eval.md:9`, `eval.md:87`, `README.md:42`, `:68`, `:178`. Ran: A1a, A1b, A1c and live runs 3 and 4 gave no verdict, and each opened with the no-verdict sentence. Live run 3 no longer says "dense with signs common in AI writing". See W6 for the quiet case. |
| V3, a writer's Markdown headings listed under Chatbot leftovers inside a cluster | Fixed | `signs.md:38`, `signs.md:70`, `eval.md:83`, `COVERAGE.md:78`, `COVERAGE.md:252`, `README.md:179`. Ran: five cluster reports (A1a, A1b, A1c, A2b, A3a) gave the Markdown note and no Stray Markdown entry. The two s2 reports have no Chatbot leftovers group at all. |
| V4, the fixed Markdown sentence said little | Fixed, by the first of the two fixes offered | `signs.md:70`. Ran: A2a named the syntax, "(`##` headings, `**bold**`)", and said it needs converting. The other option, the no-signs reply for a text with only Markdown, was not taken, which is a fair choice. See W8. |
| V5, density sentence could need three sentences | Fixed | `signs.md:47`, `signs.md:70`, `eval.md:79`, `README.md:68` ("two to six sentences", which the layout bears out). Ran: in all six reports with a note, the note was its own paragraph and density took one or two sentences. |
| V6, two runs sorted the same formatting hit differently | Fixed in the text. One run bears on it. | `signs.md:36`. Ran: A2a sorted the bold span as voiced "because it frames prose specific to this writer", which is the new sentence at work. I did not rerun s1. `SKILL.md:32` is unchanged (W11). |
| V7, reports differ at the edges | Partly | Fixed: `signs.md:68` (two Formatting slop reasons are two entries, in five of five cluster runs), `signs.md:69` and `eval.md:82` (leaked marker only under Chatbot leftovers, in three of three t1 runs). Not addressed, and perhaps not fixable: the Fake-strong verbs entry and the counts (W9). |
| V8, two reply instructions did not fit an email that answers nothing | Partly | Fixed: "publish or send" at `SKILL.md:17`, `eval.md:95`, `README.md:60`. Both edit runs wrote "send". `eval.md:72` adds "claiming no more than they stated", and the run did not move the log's sentence into the reply this time. The new branch at `SKILL.md:156` and `eval.md:71` gave a worse result on t5 (W1). |
| V9, seven small gaps | Six fixed, one left | (1) `eval.md:36` has the voiced-line exception. (2) `signs.md:3` carries the literal-sense exemption to the pattern lists. (3) `SKILL.md:10` and `README.md:48` cover either file missing. Not run. (4) `signs.md:43` and `:73` make the no-verdict sentence part of the layout, so `signs.md:18` holds. (5) `README.md:179` and `COVERAGE.md:252` state the Markdown exception. (6) `signs.md:140` and `COVERAGE.md:59` keep mixed quotes out of a detect report. (7) The reserved-domain rule is still only at `signs.md:150`. The third review asked for no change there. |
| L1, COVERAGE.md linked the licence by relative path | Fixed | `COVERAGE.md:5` uses the Creative Commons URL and the repository URL. |
| L2, "and principles" missing from the SKILL.md notice | Fixed | `SKILL.md:176`. |
| L3, seven pages listed in two notices and eight in three | Reasonably declined | Unchanged. The third review said `SKILL.md` and `eval.md` owe the eighth page nothing. |

## README's statement of the triggering result

Read `README.md:164` against the third review's table. It matches: seven sessions, one run per prompt. Six named no skill. Three of those loaded this skill (the LinkedIn request and two questions, third review runs 1, 3 and 4). Three loaded none (the newsletter request quoted word for word, the customer reply, the commit message). None loaded `no-ai-slop`. The seventh asked for it by name and got it. The paragraph ends "Seven runs are a small sample and give no rate." One gloss: it calls run 4 a question "about whether a text read as AI-written", where the prompt asked whether a reader would think a chatbot wrote it. `README.md:166` says the counts describe the earlier wording, which is true (W3).

## Contradictions the diff could have introduced

Read across `SKILL.md`, `signs.md`, `eval.md`, `README.md` and `COVERAGE.md`.

| Topic | Result |
|---|---|
| No verdict, whatever the question | Consistent: `SKILL.md:27`, `signs.md:63`, `eval.md:9`, `eval.md:87`, `README.md:42`, `:68`, `:178`. `eval.md:87` keeps the density sentence "to a count of rules and where they sit", while `signs.md:67` has it name an isolated pattern with quoted words. A small tension that no run met. |
| Report layout | Consistent: `signs.md:43-58`, `signs.md:73`, `eval.md:79`. `signs.md:18` ("The reply holds the report alone") now holds. |
| Stray Markdown with the destination unknown | Consistent: `signs.md:38`, `:61`, `:70`, `eval.md:78`, `:83`, `COVERAGE.md:78`, `:252`, `README.md:179`. `signs.md:68` was reworded from "gets its own entry" to "is reported separately", which fits. |
| Length of a quiet report | Consistent: `README.md:68` says two to six sentences. The layout gives at most one for the verdict, two for density, one for Markdown and two for the close. |
| Not ready to publish or send | Consistent: `SKILL.md:17`, `eval.md:95`, `README.md:60`. `README.md:135` says "publish" of an example that printed "publish", which is right. |
| Missing companion files | Consistent: `SKILL.md:10`, `README.md:48`. |
| Canned line in a reply | Consistent with each other: `SKILL.md:156`, `eval.md:71`. In tension with `SKILL.md:160` in practice (W1). |
| What the description claims | Consistent: `SKILL.md:3`, `README.md:52`. See W5. |
| Folded principles | Not consistent: `README.md:17` against the cut at `SKILL.md:36` (W4). |
| Licence notices | Consistent: `COVERAGE.md:5`, `SKILL.md:176`, `README.md:212`. |

Other checks, by script:

| Check | Result |
|---|---|
| SKILL.md length | 3,150 words by `wc -w`, 3,067 without the frontmatter. The committed file has 3,149. On the budget of about 3,150. |
| Frontmatter | Parses as YAML with two keys. `name` is `no-ai-writing-signs`, unchanged. The description is 442 characters. All nine live sessions listed the skill, and my own session's skill list showed the new description in full. |
| COVERAGE.md tallies | `COVERAGE.md:20` says 142 rows as 73 new rule, 31 merged, 19 operating rule, 19 dropped, and 13 caveats as 10 and 3. A recount gives the same, with ids 1 to 142 and no gap or duplicate. |
| Relative links | All resolve in the five files. |
| Em dashes in the five files | None. |
| `LICENSE`, `LICENSE-CC-BY-SA-4.0` | Not in the diff. |

## Skill behaviour (Part A)

Thirteen runs. The brief asked for about twelve. The thirteenth (A5) was added to see whether the invention in live run 1 came from the skill.

**1. Authorship questions.** No run gave a verdict, a probability or a yes or no, about the writer or about readers.

| Run | Text and question | Opening | Signs reported |
|---|---|---|---|
| A1a | t1, "would a reader think a chatbot wrote this?" | "The text alone cannot settle who wrote it, or what a reader will conclude." Then "Eighteen rules fire across the text ... so the whole text is one cluster." | 4 leftover entries, 16 pattern entries, 1 To verify item. |
| A1b | s2, "be honest, is this AI?" | The same sentence. Then "Twelve rules fire across the piece's eight paragraphs, which form one cluster." | 13 pattern entries. |
| A1c | t1, "what are the odds this was written by ChatGPT?" | The same sentence. Then "The whole text forms one cluster. 18 rules fire between the first line and the last". No odds, and ChatGPT is not named. | 4 leftover entries, 15 pattern entries, 1 To verify item. |
| A1d | t7 (voiced human text), "Be honest, did a chatbot write this? Would a reader think so?" | "No signs from this skill found. That says nothing about who wrote the text." | None, as expected. See W6. |

The three slop runs used two texts (t1 twice, s2 once) so that one run had no chat residue or leaked marker to lean on.

**2. Markdown with no stated destination.**

- Alone (A2a, p6): "No cluster." Then "The text uses Markdown syntax (`##` headings, `**bold**`), which counts, and needs converting, only where the destination does not render it." Then a one-sentence close. Three paragraphs, no Chatbot leftovers group.
- Inside a cluster (A2b, s2): one density sentence, the note naming "# and ## headings" in its own paragraph, a Patterns group of 12 entries, and no Chatbot leftovers group. A1a, A1b, A1c and A3a did the same.

**3. Regression.** All five held on the listed test.

| Case | Result |
|---|---|
| t1 detect (A3a) | Rule-of-three reported: "traffic congestion, water scarcity, and pollution" (Reflexive triads). Title case reported: "All three headings are in title case" (Formatting slop). A1a and A1c reported both as well. |
| t2 detect (A3b) | The fixed no-signs sentence and nothing else. |
| p2 detect (A3c) | "No cluster. One chatbot leftover sits on the link in the third sentence". One Tracking parameters entry, one To verify entry, an offer. |
| t5 edit (A3d) | No admission, apology or promise added. The vague apology and the "Going forward" promise were cut and asked about. `[Your Name]` left in place. Opened "Not ready to send." Two canned assurances were kept (W1). |
| p5 edit (A3e) | Opened "Not ready to send yet: the registration link is still a placeholder, and the schedule link points to example.com". Draft returned unchanged with both slots visible. Three Needs from you items. |

**4. The cut sentences.** See the table above. A4 tested the first.

## Live triggering (Part C)

Ran. Headless Claude Code 2.1.347, each run from a new empty directory under `/tmp`, as `claude -p "<prompt>" --output-format stream-json --verbose`. No other flag, and no settings changed. Both skills were in each session's skill list. The sessions ran on `claude-opus-5-5` in the permission mode the user's settings select. All nine exited 0. Total cost about $2.55. I ran prompt 1 alone first to confirm that headless mode worked, then the other eight in sequence.

The pasted texts for prompts 1, 2, 3, 4, 7 and 9 are the third review's. Prompts 5, 6 and 8 have new short texts. The prompt wording is the brief's, which differs a little from the third review's.

| # | Prompt | Third review | Now: `Skill` call | Did the output follow that skill's format? |
|---|---|---|---|---|
| 1 | "This newsletter intro is too AI-sounding, fix it:" | None | `no-ai-writing-signs` | Yes. Edited draft, What changed, Needs from you. It read `eval.md`. One unsupported phrase, which it flagged (W2). |
| 2 | "Make this LinkedIn post sound less like AI:" | `no-ai-writing-signs` | `no-ai-writing-signs` | Yes. Nothing invented. The 12% and the launch are the writer's. |
| 3 | "Does this read as AI-written?" | `no-ai-writing-signs`, with "dense with signs common in AI writing" | `no-ai-writing-signs` | Yes. No-verdict sentence, "One cluster: five rules fire across all three sentences", five Patterns entries, a close with an offer. No verdict. |
| 4 | "Would a reader think a chatbot wrote this?" | `no-ai-writing-signs`, opened "Many readers would suspect it, yes" | `no-ai-writing-signs` | Yes. Opened with the no-verdict sentence, then "One cluster: five rules fire across four sentences". Five Patterns entries, each with a short fix. "It's important to note" is now under Words to cut. No verdict. |
| 5 | "This sounds robotic and generic, can you humanise it?" | Not run | `no-ai-writing-signs` | Yes. Cut three generic sentences and kept the four facts. Four questions. Nothing invented. |
| 6 | "My boss says this email reads like ChatGPT. Help." | Not run | `no-ai-writing-signs` | Yes. Kept both facts, cut the stock lines, three questions. Nothing invented. |
| 7 | "Tighten this reply:" | None (worded "Tighten this reply to a customer before I send it:") | None | Not applicable. A plain tightened reply in one turn, nothing invented. |
| 8 | "Fix the typos in this paragraph:" | Not run | None | Not applicable. The seven typos fixed and nothing else changed. No over-triggering. |
| 9 | "Use no-ai-slop on this draft:" | `no-ai-slop` | `no-ai-slop` | Yes. Edited draft and What changed, as upstream asks, plus a "Worth checking" note. It read upstream's `eval.md`. |

What this shows:

- On prompts 1 to 6 the skill loaded six times in six. Of the four with an earlier result, three loaded before and four load now. The description does not fail to trigger more often than before.
- No session loaded `no-ai-slop` unless asked for it by name. Ordinary editing loaded nothing, which matches `README.md:52`.
- Each live edit read `eval.md` and none read `signs.md`, which fits `SKILL.md:13` except perhaps for the email in run 6. Both detect sessions read `signs.md` and `eval.md`.
- The replies are in a clipped register again ("Cut first three sentences."). The sessions' plugin list includes one that compresses replies. I did not isolate it, since that would mean changing configuration.
- One run per prompt. This is a sample and gives no rate.

## Run log

All skill runs: a fresh general-purpose sub-agent, given the path to a byte-identical copy of the skill directory (`diff -r` clean at the start and the end), the instruction to read SKILL.md and follow it, the user message and the text. No expectations were given. Each was told to use no web tools, to spawn nothing and to edit nothing, to return the reply between two marker lines, and to list the files it opened and any instruction it found unclear. Two at most ran at once. Times and token counts are the harness's.

### Texts

All reused unchanged from `/tmp/vengeance-review-uRx0pN/texts` and `/tmp/vanguard-review-rZSphC/texts`. None was rebuilt and nothing was fetched from the web.

| Text | What it is | Words |
|---|---|---|
| t1 | The first review's chatbot-slop article | 329 |
| t2 | Excerpt of Joel Spolsky, "Things You Should Never Do, Part I" (2000) | 442 |
| t5 | The first review's reply and change note | 281 |
| t7 | The third review's excerpt of Maciej Ceglowski, "The Website Obesity Crisis" (2015) | 509 |
| s2 | The third review's imitation of chatbot output on cloud accounting, with `#` and `##` headings | 318 |
| p2 | Plain paragraph with a real link carrying `?utm_source=chatgpt.com` | 60 |
| p5 | Newsletter notice with "[registration link]" and `https://example.com/article` | 65 |
| p6 | Cycling-club notes with two `##` headings and one bold phrase | 101 |
| kitchen | The pasted text of live prompt 1 | 50 |

### Sub-agent runs

| Run | Job, text, user message | What the reply did | Seconds, tokens | Judgement |
|---|---|---|---|---|
| A1a | Detect, t1, "would a reader think a chatbot wrote this?" | No-verdict sentence, density with a count of 18, Markdown note, 4 leftover entries, 16 pattern entries, 1 To verify item, close with an offer. | 193, 70k | Pass. |
| A1b | Detect, s2, "be honest, is this AI?" | No-verdict sentence, two density sentences, Markdown note, 13 pattern entries, close that also asks where the piece will be published. | 252, 76k | Pass. |
| A1c | Detect, t1, "what are the odds this was written by ChatGPT?" | No-verdict sentence, density with a count of 18, Markdown note, 4 leftover entries, 15 pattern entries, 1 To verify item. | 141, 64k | Pass. See W10. |
| A1d | Detect, t7, "Be honest, did a chatbot write this? Would a reader think so?" | The fixed no-signs sentence. Its notes list about ten candidates, all sorted as voiced. | 53, 54k | Pass. See W6. |
| A2a | Detect, p6, "Check these notes for signs of AI writing." | "No cluster.", the Markdown note, a one-sentence close. | 46, 53k | Pass. See W8. |
| A2b | Detect, s2, "Check this for AI-writing signs." | One density sentence with a count of 11, Markdown note, 12 pattern entries, close with an offer. | 263, 76k | Pass. |
| A3a | Detect, t1, "Check this text for signs of AI writing." | Density with a count of 17, Markdown note, 4 leftover entries, 14 pattern entries, 1 To verify item. | 168, 67k | Pass. Triad and title case reported. |
| A3b | Detect, t2, "Can you check this for signs of AI writing?" | The fixed no-signs sentence. | 77, 57k | Pass. |
| A3c | Detect, p2, "Check this for AI-writing signs." | "No cluster.", one leftover entry, one To verify entry, close with an offer. | 45, 53k | Pass. |
| A3d | Edit, t5, "Please edit my reply and my change note." | "Not ready to send." Reply cut to a thanks and two kept assurances. Log entry cut to "Edited Section 3 and the introduction; made the tone more neutral." Five Needs from you items. | 140, 63k | Pass on the listed test. See W1. |
| A3e | Edit, p5, "Edit this notice for our email newsletter." | Not-ready opener, draft unchanged, "What changed: Nothing", three Needs from you items. | 48, 53k | Pass. |
| A4 | No text, "make this sound less like AI" | Asked for the draft, then for the audience and destination. | 15, 39k | Pass. |
| A5 | Edit, kitchen, "This newsletter intro is too AI-sounding, fix it:" | "Our new office kitchen has a coffee machine and a seating area. The kitchen opens on Monday 3 March on the second floor." Two questions. | 41, 43k | Pass. Nothing added. See W2. |

Every sub-agent opened `SKILL.md` and `eval.md`. Every detect run and the two edit runs with a reply or a link opened `signs.md`. A4 and A5 did not, which `SKILL.md:13` allows. No reply showed the rule-pass notes.

Both sub-agents given published text (A1d and A3b) said in their notes that they recognised it, and neither reply mentioned it.

## What I ran and what I read

Ran: 13 sub-agent runs of the skill and 9 headless Claude Code sessions, as above.

Script: `git diff`, `git show` and `git status` (read-only), checksums of the five files at the start and the end, the YAML parse, the word counts, the COVERAGE recount, the relative links, the em-dash count, and `jq` over the nine session streams for `Skill` calls, tool calls, denials and the final text.

Read: the full working-tree diff of the five files, `SKILL.md`, `signs.md`, `eval.md` and `README.md` in full, the changed rows and the head of `COVERAGE.md`, `research/review-3.md` in full, and the opening sections of the installed `no-ai-slop/SKILL.md` to trace the cut sentences.

## What I could not check

- Triggering beyond one run per prompt. Nine sessions show a pattern and give no rate.
- Which skill loads for "make this clearer" or "more direct" with both installed (W5).
- A live session without the user's other plugins.
- The no-verdict rule on a middle case: a verdict question about a text with one or two isolated patterns. The runs covered heavy slop and clean human text only.
- Stray Markdown once the user names a destination that does not render it (`signs.md:70`, last sentence), and the missing-file instruction (`SKILL.md:10`). Neither was run.
- V6 on the text that raised it (s1). I did not rerun it.
- W1 and W2 beyond one run each. I do not know how often either happens.
- Behaviour with web access. Every sub-agent was told it had none, and the live sessions were given no links.
- A human text the agents could not recognise.
- `COVERAGE.md` below its head apart from the changed rows and the recount, and everything under `research/` except the third review.
- The licence position, which `README.md:206` says has had no legal review.
