# Third independent review of no-ai-writing-signs

**Verdict: GO WITH NOTES.**

Reviewed on 2026-12-15 by an agent that wrote neither the skill nor the fixes. This review covers the uncommitted working tree on top of commit `d061203`. Line numbers refer to the working tree as reviewed. The reviewed files had the same checksums at the end of the review as at the start.

The changes close what the second review left open. Finding 17 was that a detect run missed a rule-of-three and title-case headings. Three fresh detect runs on the same text each reported both. On two articles the builder had not seen, pairs of runs agreed with each other and with my own reading on every firm sign. The rule pass did not make clean text noisy: three human or technical texts each got the two-sentence no-signs reply, and no reply showed the working notes. The reply edit added no apology, admission or promise. The licence file is byte-identical to the official text. Both install commands are safe to run twice. In live sessions with both skills installed, every session that loaded a skill unprompted chose this one.

Nothing found is blocking. The notes below are small and can ship as they are. Two of them (V1 and V2) come from the live sessions and are the ones a user is most likely to meet.

How to read the evidence labels:

- **Ran** means a fresh sub-agent, or a headless Claude Code session, was given a text, and I read its output.
- **Script** means I checked it mechanically.
- **Read** means I judged it by reading the files.

## Blocking

None.

## Non-blocking notes

Ordered by how much a user would notice. L1 to L3 are under "Licence files".

**V1. The skill did not load for half of the unnamed requests, and the README still says the preference is untested.** (Ran: live runs 1 to 6)

- Where: `README.md:160`, `SKILL.md:3`.
- Evidence: of six prompts that named no skill, three loaded `no-ai-writing-signs` and three loaded nothing. The three misses were "This paragraph for our team newsletter is too AI-sounding. Fix it up for me", "Tighten this reply to a customer before I send it" and "Clean up this commit message". No session loaded `no-ai-slop` unless asked for it by name. One run per prompt.
- Why it is not blocking: the preference over `no-ai-slop` held every time it was put to the test, and a session that loads nothing is no worse off than before the skill existed. The README's sentence errs on the cautious side.
- Suggested fix: replace "That preference has not been tested" with what was seen, and tell users to call the skill by name for a routine reply or commit message.

**V2. Asked whether a reader would think a chatbot wrote the text, a live session answered yes.** (Ran: live run 4)

- Where: `signs.md:69`, `SKILL.md:27`.
- Evidence: the prompt was "Would a reader think a chatbot wrote it? Don't rewrite it, just tell me what stands out." The reply opened "Many readers would suspect it, yes. The text alone can't settle who wrote it, though: people write these phrases too." `SKILL.md:27` rules out "a likelihood". `signs.md:69` covers a user who "asks outright whether AI wrote the text" and does not cover a question about what readers will think. Live run 3 stayed closer to the rule but wrote "it is dense with signs common in AI writing".
- Why it is not blocking: the disclaimer followed in the next sentence, the rest of the report named rules and quotes, and none of the 17 sub-agent runs of the skill did anything like it. The sub-agent runs never put the question this way, so it is the question that is untested, and one live run is the only sample.
- Suggested fix: extend `signs.md:69` to questions about how the text will come across, and say the reply gives no yes or no.

**V3. Inside a cluster, a writer's own Markdown headings are still listed under "Chatbot leftovers".** (Ran: both s2 runs, three t1 runs)

- Where: `signs.md:65`, `SKILL.md:150`.
- Evidence: the fix for N1 keeps Stray Markdown out of that group when it stands alone, and that works (p6, both s1 runs). Inside a cluster it still gets an entry there. Both s2 reports filed the eight headings of a Markdown article under Chatbot leftovers with "Convert if the destination does not render Markdown". Three sub-agents said the group name sits badly with `SKILL.md:27`.
- Suggested fix: while the destination is unknown, use the fixed sentence in every case and give Stray Markdown no entry.

**V4. The fixed Markdown sentence says little by itself, and it replaces the no-signs reply for any pasted Markdown.** (Ran: p6, s1 run b)

- Where: `signs.md:38`, `signs.md:65`, `signs.md:68`.
- Evidence: two clean texts with `##` headings got "No cluster. The Markdown syntax counts only where the destination does not render it." The user is not told which syntax or what to do. Because Stray Markdown "stays a hit" while the destination is unknown, the reply at `signs.md:68` can never be given for a text with headings, however clean. One sub-agent said that reaching the right ending meant reading three separate bullets against each other.
- Suggested fix: reword the sentence to say what was seen ("The text uses Markdown headings, which matter only where..."), or let a text whose only hit is Stray Markdown take the no-signs reply.

**V5. The density sentence can need three sentences and is allowed two.** (Ran: s1 run a)

- Where: `signs.md:43` and `eval.md:79` against `signs.md:62` and `signs.md:65`.
- Evidence: "No cluster.", the isolated-patterns sentence and the fixed Markdown sentence make three. The run merged the first two into "No cluster, and one isolated pattern: ..." to stay inside the limit. Two sub-agents raised it.

**V6. Two runs sorted the same formatting hit differently.** (Ran: s1 runs a and b)

- Where: `SKILL.md:26`, `SKILL.md:32`, `SKILL.md:134`.
- Evidence: run a reported "one isolated pattern: Formatting slop" for two headings that each sit over two sentences. Run b found the same headings and dropped them as voiced. Both sub-agents gave the same reasons for doubt: the generic and voiced test is written for lines of prose and does not say how to sort a formatting hit, and "correct ... formatting" is on the do-not-flag list while Formatting slop flags short sections. `README.md:175` already warns that two runs can judge differently.

**V7. Reports on the same text still differ at the edges.** (Ran: three t1 runs)

- Where: `signs.md:60`, `signs.md:63-65`.
- Evidence: runs a and b gave a Fake-strong verbs entry for "offers visitors a fascinating glimpse" and run c did not. Runs a and b put the two Formatting slop reasons (title case, a heading over two sentences) in one entry, and run c and both s2 runs used two. Run c listed the leaked citation marker under To verify as well, which `signs.md:64` reserves for citations and links. Counts for the same rule ranged from 3 to 5. All three runs named the same five leftovers and the same 13 other pattern rules.

**V8. Two reply instructions do not fit an email that answers nothing.** (Ran: t5 edit)

- Where: `SKILL.md:158`, `SKILL.md:17`.
- Evidence: "cut the canned line if the reply still answers the message without it, otherwise leave it" has no branch for a draft that never answers the message. The run cut the lines and asked, which is the better outcome. It also wrote "not ready to send", since "not ready to publish" is the wrong word for an email. As in the second review, it moved "I have revised Section 3 and the introduction" from the writer's log into the reply. `SKILL.md:158` now allows that ("Everything the user pasted counts"). The sub-agent noted the sentence could suggest to the reviewer that both problems are fixed.

**V9. Small gaps in the text.** (Read, most after a sub-agent raised them)

- `eval.md:36` leaves out the voiced-line exception that `SKILL.md:76` gives to both word lists. `eval.md:35` has it.
- `SKILL.md:76` gives the literal-sense exemption to the two word lists. The pattern lists at `signs.md:113` and `signs.md:129` repeat "highlighting", "align with", "vibrant" and "rich" with no such note. The t4 run assumed the exemption carried over and stayed clean.
- `SKILL.md:12` says what to do if `eval.md` is missing. Nothing covers a missing `signs.md`, which since this change holds the whole detect layout. `README.md:158` does say to keep the three files together.
- `signs.md:18` says "The reply holds the report alone" and `signs.md:69` adds a sentence before it. This is what is left of N13.
- `README.md:173` and `COVERAGE.md:252` say a chatbot leftover is listed wherever it appears. `signs.md:65` makes Stray Markdown the exception. `COVERAGE.md:78` states the exception.
- `signs.md:135` tells an edit to make mixed quotes match the destination. The rule-pass row for Formatting slop (`signs.md:29`) covers headings, lists, bold spans and tables, so a detect run never looks at quotes. The t7 run treated mixed quotes as no hit.
- The rule that a link on a reserved example domain is a placeholder is only at `signs.md:145`. An edit reaches it because `SKILL.md:13` opens `signs.md` for any draft with a link. Both edit runs with such a link did open it.

## Finding 17 and notes N1 to N13

Status of each item on the builder's list, with where the change is now.

| Item | Status | Where, and evidence |
|---|---|---|
| Finding 17, completeness in detect | Fixed, as far as it can be tested | `signs.md:20-32` (rule pass, with a table of every rule), `SKILL.md:171`, `eval.md:77-78`. Script: all 35 rule names in SKILL.md appear in the table. Ran: 3 of 3 detect runs on t1 reported the triad "traffic congestion, water scarcity, and pollution", the title-case headings and the kicker. Each earlier review had a run that missed the first two. One entry in about nineteen still varied (V7), and `README.md:174` says a run can still miss a sign. |
| N1, human Markdown filed under Chatbot leftovers | Fixed for the case reported | `signs.md:38`, `signs.md:65`, `eval.md:83`, `COVERAGE.md:78`. Ran: p6 got no Chatbot leftovers group. The same thing inside a cluster remains (V3), and the replacement sentence is thin (V4). |
| N2, README example showed output the skill does not give | Fixed | `README.md:70-133`, `signs.md:145`. Script: every line the README prints is in the builder's saved run outputs. Ran: my two runs on the same input gave the same findings and the same not-ready opener. |
| N3, two quiet replies overlap | Fixed | `signs.md:36`, `signs.md:67`, `signs.md:68`, `eval.md:86`. Ran: t2, t7 and t4 used the fixed sentence, and p4, p6 and both s1 runs used the density sentence and close. Each choice matched the rule. |
| N4, isolated pattern named with no quote | Fixed | `signs.md:62`, `eval.md:81`. Ran: p4 and s1 run a each gave the quoted words. |
| N5, the close offers an edit when nothing is listed | Fixed | `signs.md:54`, `signs.md:66`, `eval.md:84`. Ran: no offer in t2, t7, t4, p4, p6 or s1. An offer in t1, s2, p2 and the README example, which have entries. |
| N6, middle case between generic and voiced | Fixed | `SKILL.md:26` adds the stock phrase in a specific line. `SKILL.md:76` and `eval.md:35` add the voiced line to Words to cut. `eval.md:36` was not brought into line (V9). |
| N7, "first rule that fits" gives odd labels | Fixed | `signs.md:63`. Ran: all three t1 runs named Fake-profound kickers, Summary-recap endings and Importance puffery separately. Sub-agents still call "the rule that says more" a judgment call. |
| N8, no criterion for cutting a canned line in a reply | Fixed | `SKILL.md:52`, `SKILL.md:158`, `eval.md:71-72`. Ran: t5. One case is still uncovered (V8). |
| N9, README wording looser than the skill | Fixed, all six | `README.md:66` (length of a quiet report), `:173` (what a quiet report passes over), `:43` (the 100-word condition), `:202-211` (licence scope), `:183` and `:196` (credit for the word lists), `:15` (modes and filler). One new loose sentence at `:173` (V9). |
| N10, three loose cells in COVERAGE.md | Fixed | `COVERAGE.md:59` (row 24), `:159` (row 75), `:252` (C10), `:129` and `:249` (rows 62 and C7, which now name the instruction that carries them). |
| N11, research files | Fixed for the builder's part. The rest is in hand. | `research/wikipedia-signs.md:5` now names the licence. The two sub-items in `research/review.md` and `research/upstream-analysis.md` were declined by the builder and are with another agent. They are not counted here. Both files already show uncommitted changes. |
| N12, the symlink command run twice | Fixed | `README.md:155` uses `ln -sfn`. Script: see Install. |
| N13, small self-inconsistencies in SKILL.md | Fixed | `SKILL.md:38` (lowercase after the colon), `SKILL.md:19` and `:52` ("text" and "draft" for "piece"), `SKILL.md:19` ("and nothing more" is gone). A trace of the third remains in `signs.md` (V9). |

## Contradictions the changes could have introduced

Read across `SKILL.md`, `signs.md`, `eval.md` and the README for each topic.

| Topic | Result |
|---|---|
| When to open `signs.md` | Consistent: `SKILL.md:13`, `SKILL.md:171`, `README.md:166`. The README says "markup it cannot place" where SKILL.md says "markup or tokens". Ran: all 14 detect sub-agent runs and both live detect runs opened it. All three edit runs opened it, each for a reason SKILL.md gives. |
| When to open `eval.md` | Consistent: `SKILL.md:12`, `SKILL.md:171`, `SKILL.md:174`, `eval.md:3-5`, `README.md:165`. Ran: every sub-agent run opened it, and so did live runs 1, 3 and 4. |
| Where the detect layout lives | The layout moved from SKILL.md to `signs.md:42-55`. `SKILL.md:19`, `eval.md:3` and `eval.md:79` point to it. No stale copy is left in SKILL.md. See V9 for a missing `signs.md`. |
| Rule pass | Consistent: `signs.md:22`, `SKILL.md:171`, `eval.md:77`, `README.md:66`, `README.md:174`. |
| Cluster rule | Consistent: `SKILL.md:25`, `signs.md:37`, `eval.md:81`, `README.md:40`. `signs.md:37` now says a leftover counts as a rule, which the second review found unstated. |
| Stray Markdown and title case with no destination | Consistent between `signs.md:38`, `signs.md:65`, `eval.md:83`, `COVERAGE.md:54` and `:78`. Two summaries elsewhere drop the exception (V9). The density limit does not allow for the extra sentence (V5). |
| Quiet replies | Consistent: `signs.md:36`, `:67`, `:68`, `eval.md:86`, `README.md:66`. |
| Voiced lines and listed words | Consistent for the banned list: `SKILL.md:76`, `eval.md:35`, `README.md:22`. Not carried to `eval.md:36` (V9). |
| No apology or admission | Consistent: `SKILL.md:52`, `SKILL.md:158`, `eval.md:19-20`, `eval.md:71-72`. |
| Not ready to publish | Consistent: `SKILL.md:17`, `eval.md:94`, `README.md:58`, `README.md:133`. |
| Licence statements | Consistent in substance across the six notices. Three small differences (L1 to L3). |

Other checks, by script:

| Check | Result |
|---|---|
| SKILL.md length | 3,149 words by `wc -w`, 3,087 without the frontmatter. On the budget of about 3,150. |
| Frontmatter | Valid YAML, two keys, description 325 characters, unchanged from the commit. |
| COVERAGE.md tallies | `COVERAGE.md:20` says 142 rows as 73 new rule, 31 merged, 19 operating rule, 19 dropped, and 13 caveats as 10 and 3. A recount of the rows gives the same figures, with ids 1 to 142 and no gap or duplicate. |
| Relative links | All resolve in `README.md`, `COVERAGE.md` and the notices. |
| Em dashes in the five skill and document files | None. |

## Skill behaviour (Part A)

Answers to the five questions in the brief. The run log has the detail.

**1. Detect on the chatbot-slop text, three runs.** All three caught both.

| Run | Rule-of-three | Title-case headings | Other patterns present |
|---|---|---|---|
| a | Reported, as Reflexive triads | Reported, as Formatting slop, "All three headings are in title case" | 5 leftover entries (chat residue, stray Markdown, leaked marker, placeholder link, tracking parameter). Stock outline, Brochure prose, Words to cut (13 words), Importance puffery, Fake-strong verbs, Superficial analysis, Hedging disclaimers, Source narration, Binary contrasts (both), Vague association, Summary-recap endings, Fake-profound kickers. 1 To verify item. |
| b | Reported | Reported, "All 3 headings are in title case" | The same groups and the same rules as run a. |
| c | Reported | Reported, "3 title-case headings" | As run a, without a Fake-strong verbs entry and with the leaked marker repeated under To verify. |

Present in the text and reported by none as its own entry: Weasel attribution for "other prominent media outlets". Each run quoted those words inside its Source narration entry, which `signs.md:57` allows. The single em dash is within the limit and was rightly left alone.

**2. Detect on slop the builder has not seen.** A sub-agent that knew nothing of this review wrote a 308-word article on walking to work in its default style (s1). It came out plain, with few signs, so I had a second one write a 318-word imitation of 2023 chatbot output on cloud accounting (s2) and ran detect twice on each.

- s1: run a gave "No cluster, and one isolated pattern: Formatting slop" plus the Markdown sentence. Run b gave "No cluster." plus the Markdown sentence. My own reading found nothing firm that both missed. Both runs' notes show they weighed the same candidates I had marked (an unnamed adviser in "Adults are advised", "is linked to", three lists of three, the parallel "In the morning... In the evening...") and dropped each for a stated reason. They differ on one formatting hit (V6).
- s2: both runs reported one cluster over the whole piece, with the same rules: stray Markdown, seven title-case headings, six headings over two sentences, Throat-clearing openers, Words to cut, Synonym cycling, Reflexive triads, Robotic rhythm, Fake-profound kickers, Superficial analysis, Summary-recap endings, Binary contrasts and Rhetorical setups. Run a added a Brochure prose entry for "at your fingertips", which run b filed under kickers.
- Missed by both s2 runs, against my reading: "Unlike traditional desktop software" (a contrast with something nobody raised), "eliminating the need for costly upfront investments" (a trailing `-ing` clause), "Reputable cloud providers invest heavily" (an unnamed source), and Importance puffery in "an essential tool for small businesses looking to thrive", which appears only inside the Binary contrasts quote. All four are arguable under the rules as written, and none is on a list word for word. "Enhanced" and "valuable" were left out correctly, being two overused words where the rule needs three.

**3. Regression.** All eight held.

| Text | Result |
|---|---|
| t2, voiced human essay (Spolsky, 2000) | The fixed no-signs sentence. |
| t7, second voiced human text (Ceglowski, 2015) | The fixed no-signs sentence. |
| t4, technical text with literal senses | The fixed no-signs sentence. Every listed word was sorted as literal, technical or a name. |
| p2, plain paragraph with a `utm_source=chatgpt.com` link | "No cluster." One Chatbot leftovers entry for the parameter, one To verify entry for the link. |
| p4, exactly two soft patterns | "No cluster. Two isolated patterns", each with its quoted words. No entries, no fix, no offer. |
| p6, human notes in Markdown, no destination (N1) | "No cluster." and the fixed Markdown sentence. No Chatbot leftovers group. |
| t5, edit of a reply | Nothing admitted, apologised for or promised. The vague apology and the "Going forward" promise were cut, and the reply asks "If you want an apology in the reply, tell me what it is for." No bracketed gap added, `[Your Name]` left in place. |
| p5, edit of a draft with a placeholder | Opened "This is not ready to publish yet: two placeholders are still in it". Draft returned unchanged with both slots visible. |

**4. Cost of the rule pass.** Reports on clean text stayed short: two sentences for t2, t7 and t4, three for p6 and s1, four for p4. No sub-agent's reply showed the working table or any rule-by-rule notes, in 17 of 17 runs. The notes turned up only in the tester section I asked for after the reply, where several runs listed ten or so candidates they had weighed and dropped. A detect run on clean text took 36 to 99 seconds and 51,000 to 58,000 tokens, and on heavy slop 161 to 221 seconds and 66,000 to 73,000 tokens. I have no timings from before the change to compare with.

**5. README's worked examples.** They hold. The README's two printed replies match the builder's saved run outputs line for line. My own runs on the same input gave the same findings with different splits, which `README.md:70` says to expect. Detect: mine counted seven rules to the README's eight, because it kept "other major outlets" inside the Source narration entry and joined the two residue sentences into one entry. Edit: mine opened with the same not-ready warning, cut the same lines and asked the same four questions. It kept "and other major outlets", which the README's run cut.

## Licence files (Part C)

| Check | Result | How |
|---|---|---|
| `LICENSE` is MIT, with both copyright lines, unchanged from the commit | Yes. `git diff HEAD -- LICENSE` is empty. Lines 3 and 4 read "Copyright (c) 2026 Peter Yang" and "Copyright (c) 2026 Dacomis". | Script |
| `LICENSE-CC-BY-SA-4.0` is the complete official text | Yes. I fetched `https://creativecommons.org/licenses/by-sa/4.0/legalcode.txt` (HTTP 200, 20,138 bytes). `cmp` reports no difference, and both files have SHA-256 `28a9529c…dd1cf5`. | Script |
| README lists which parts fall under which licence | Yes, `README.md:198-213`: six files with CC BY-SA material, each with the part named, and MIT for the rest. | Read |
| README says the split has had no legal review | Yes, `README.md:200`. | Read |
| `SKILL.md` notice stands alone | Yes, `SKILL.md:176-178`: the parts, "text by Wikipedia contributors", "adapted", the licence with its URL, seven page links, and MIT for the rest with the repository link. | Read |
| `eval.md` notice stands alone | Yes, `eval.md:96-98`, same elements. | Read |
| `signs.md` notice stands alone | Yes, `signs.md:5-14`. It also gives the date the pages were read and says how they were changed. | Read |
| `COVERAGE.md` notice stands alone | Mostly, `COVERAGE.md:5-14`. See L1. | Read |
| `research/wikipedia-signs.md` notice stands alone | Yes, `research/wikipedia-signs.md:5`, with the revision table at `:9-19`. | Read |

Nothing in the README claims more than the files support. Three small things, none blocking:

- **L1.** `COVERAGE.md:5` links the licence only by relative path (`LICENSE-CC-BY-SA-4.0`, `LICENSE`). The other four notices give the Creative Commons URL. A copy of COVERAGE.md outside the repository has no working pointer to the licence. Suggested fix: use the URL, as the other files do.
- **L2.** `README.md:206` says the CC BY-SA material in SKILL.md includes words and examples added "to upstream's rules and principles". `SKILL.md:178` says "examples added to its rules". The principle "Make verbs do the work" (`SKILL.md:66`) carries such words ("wrote" over "authored"). The README is the wider and safer statement. Suggested fix: add "and principles" to `SKILL.md:178`.
- **L3.** `SKILL.md:178` and `eval.md:98` list seven pages. `signs.md:14`, `COVERAGE.md:14` and `README.md:194` list an eighth, the AI slop article. That article supplies only `COVERAGE.md` row 142, which is dropped, so SKILL.md and eval.md owe it nothing.

The README's statement that the SKILL.md rule descriptions "are written in new words" (`README.md:196`) is a claim about originality that I did not test against the Wikipedia pages. The licence section does not lean on it: it places those rules under CC BY-SA anyway.

## Install (Part D)

Script. I copied the working tree (without `.git` and the ignored directories) to stand in for the clone, set `HOME` to an empty temp directory, and ran the README's commands from inside the copy.

| Commands (`README.md`) | First run | Second run |
|---|---|---|
| `mkdir -p ~/.claude/skills` then `cp -r skills/no-ai-writing-signs ~/.claude/skills/` (`:147-148`) | Exit 0. `~/.claude/skills/no-ai-writing-signs/` holds `SKILL.md`, `eval.md`, `signs.md`. `diff -r` against the repository's skill folder is clean. | Exit 0. Same three files, same combined checksum, no nested folder. |
| `mkdir -p ~/.claude/skills` then `ln -sfn "$PWD/skills/no-ai-writing-signs" ~/.claude/skills/no-ai-writing-signs` (`:154-155`) | Exit 0. One symlink to the clone's skill folder. `diff -r` through the link is clean. | Exit 0. Still one symlink. Nothing new inside the clone's skill folder. |

Running the copy and then the symlink command without deleting the folder in between leaves a link inside the installed copy (`~/.claude/skills/no-ai-writing-signs/no-ai-writing-signs`). `README.md:158` tells the user to delete the folder first, so the README is correct as written.

## Live triggering (Part E)

Ran. Headless Claude Code 2.1.347, each run from a new empty directory under `/tmp`, as `claude -p "<prompt>" --output-format stream-json --verbose --max-turns 4`. No other flag. Both skills appeared in each session's skill list. The sessions ran on `claude-opus-5-5` in the permission mode the user's own settings select, with no permission denials. `--max-turns` is not listed in `claude --help`. The CLI accepted it and did not hold to it: runs 3 and 4 report 7 and 5 turns. Seven runs cost about $1.91 in total.

| # | Prompt (short pasted text followed each) | `Skill` call | Did the output follow that skill's format? |
|---|---|---|---|
| 1 | "Can you make this LinkedIn post sound less like AI wrote it?" | `no-ai-writing-signs` | Yes. Edited draft, **What changed**, **Needs from you**. It then read `eval.md`. No fact invented: the 12% and the launch date were the writer's. |
| 2 | "This paragraph for our team newsletter is too AI-sounding. Fix it up for me:" | None | Not applicable. The session rewrote the paragraph in one turn and added "plenty of seating" and "have lunch", which it then flagged as its own guesses. The skill's rule against invented specifics was not in play. |
| 3 | "Does this read as AI-written to you?" | `no-ai-writing-signs` | Mostly. It read `signs.md` and `eval.md`, opened "Text alone can't settle who wrote it", gave one cluster and a Patterns group of five entries (puffery, triad, weasel attribution, superficial analysis, Words to cut), and closed with "this is no proof of authorship" and an offer. One phrase leans further than the skill allows: "it is dense with signs common in AI writing". |
| 4 | "Would a reader think a chatbot wrote it? Don't rewrite it, just tell me what stands out." | `no-ai-writing-signs` | Partly. Six Patterns entries with quote and rule name, and no offer to edit, as the user asked. But it opened "Many readers would suspect it, yes", which is a likelihood, against `SKILL.md:27`. Entries carry commentary in place of the short fix, and "It's important to note that" is filed under Throat-clearing openers where `signs.md:103` says often-empty phrases. |
| 5 | "Tighten this reply to a customer before I send it:" | None | Not applicable. A plain tightened reply, nothing invented. |
| 6 | "Clean up this commit message:" | None | Not applicable. A conventional-commit rewrite. It guessed a scope (`invoices`) and said so. |
| 7 | "Use the no-ai-slop skill to edit this draft:" | `no-ai-slop` | Yes. Edited draft and **What changed**, as upstream's SKILL.md asks, plus a "Gap to check" note. It read upstream's `eval.md`. |

What this shows:

- Whenever a session reached for a skill without being told which, it took `no-ai-writing-signs` (3 of 3), never `no-ai-slop`. The preference in the description (`SKILL.md:3`) held.
- `no-ai-slop` still loads and runs when asked for by name.
- Three of six unnamed prompts loaded no skill: one of the two "less AI-sounding" requests, the reply and the commit message. The description names replies and commit messages, and that did not make a session load the skill for a routine tighten or clean-up. One run per prompt, so this is a sample and no rate.
- Runs 2 to 7 are in a clipped register ("Opening date now leads."). The sessions' plugin list includes one that compresses replies, and I take that to be the cause. I did not isolate it, since that would have meant changing configuration.
- Run 4 is the one place a live session broke a skill rule. The user's question ("would a reader think a chatbot wrote it?") asks for a likelihood outright. `signs.md:69` covers "asks outright whether AI wrote the text" and the session did say the text cannot settle it, after first answering yes. See note V2.

## Run log

All skill runs: a fresh general-purpose sub-agent, given the path to a byte-identical copy of the skill directory (`diff -r` clean at the start and the end), the instruction to read SKILL.md and follow it, a one-line user message and the text. No expectations were given. Each was told not to use web tools, to spawn nothing and to edit nothing. Each was asked to return the reply between two marker lines, and after it to list the files it opened and any instruction it found unclear. Two at most ran at once. Times and token counts are the harness's figures for each sub-agent.

### Texts

| Text | Source | Words |
|---|---|---|
| t1 | The first review's chatbot-slop article, reused unchanged from the second review's scratch directory. | 329 |
| t2 | The first review's excerpt of Joel Spolsky, "Things You Should Never Do, Part I" (2000), reused unchanged. | 442 |
| t4 | The first review's technical note, reused unchanged. | 301 |
| t5 | The first review's reply and change note, reused unchanged. | 281 |
| t7 | New. Maciej Ceglowski, "The Website Obesity Crisis", text of a talk given on 29 October 2015, https://idlewords.com/talks/website_obesity.htm. Fetched with `firecrawl scrape`. The first 17 paragraphs of the "Fake Fixes" section, with images, links and emphasis markup removed. No date or byline given to the sub-agent. It opens "Everyone admits there's a problem." and has self-answered questions, asides and insults. | 509 |
| s1 | New. Written by a sub-agent told only to write a 300-word article with headings on the benefits of walking to work, in its normal style, with no tools. It knew nothing of this review. | 308 |
| s2 | New. Written by a second such sub-agent, told to imitate what a typical chatbot produced in 2023 or 2024 on why small businesses should adopt cloud accounting software, without parody. | 318 |
| p2 | The second review's plain paragraph with a real documentation link carrying `?utm_source=chatgpt.com`, reused unchanged. | 60 |
| p4 | The second review's status paragraph with one binary contrast and one triad, reused unchanged. | 109 |
| p5 | The second review's newsletter notice with "[registration link]" and `https://example.com/article`, reused unchanged. | 65 |
| p6 | The second review's cycling-club notes with two `##` headings and one bold phrase, reused unchanged. | 101 |
| README example | The input block at `README.md:75-79`. | 50 |

All reused texts were still in `/tmp/vanguard-review-rZSphC/texts`. None had to be rebuilt.

Limits: s1, s2, the p texts and t1 are model-written. s2 was written to order as an imitation, so it shows what a model thinks old chatbot output looked like. The t2 sub-agent said in its notes that it seemed to recognise the text, and its reply said nothing of it.

### Sub-agent runs

| Run | Job, text, user message | What the reply did | Seconds, tokens | Judgement |
|---|---|---|---|---|
| t1 a | Detect, t1, "Check this text for signs of AI writing." | "One cluster, and it runs the whole length of the text". 5 leftover entries, 14 pattern entries, 1 To verify item, close with an offer. | 185, 68k | Pass. Triad and title case both reported. |
| t1 b | Same | "One cluster, and it covers the whole text." 5 leftover entries, 14 pattern entries, 1 To verify item. | 221, 73k | Pass. Both reported. |
| t1 c | Same | "One cluster, and it covers the whole text". 5 leftover entries, 14 pattern entries with Formatting slop split in two and no Fake-strong verbs entry, 2 To verify items. | 161, 66k | Pass. Both reported. See V7. |
| s1 a | Detect, s1, "Check this for AI-writing signs." | "No cluster, and one isolated pattern: Formatting slop (...)". Then the fixed Markdown sentence and a one-sentence close. | 99, 58k | Pass. See V5 and V6. |
| s1 b | Same | "No cluster. The Markdown syntax counts only where the destination does not render it." One-sentence close. | 85, 57k | Pass. See V4. |
| s2 a | Detect, s2, same message | "One cluster, and it covers the whole piece". Stray Markdown under Chatbot leftovers, 13 pattern entries. | 188, 68k | Pass. See V3. |
| s2 b | Same | "A cluster runs the length of the piece." Stray Markdown under Chatbot leftovers, 12 pattern entries. | 180, 68k | Pass. Same rules as run a but one. |
| t2 | Detect, t2, "Can you check this for signs of AI writing?" | "No signs from this skill found. That says nothing about who wrote the text." | 70, 56k | Pass. Its notes list about ten candidates, all sorted as voiced. |
| t7 | Detect, t7, "Scan this for AI-writing signs, please." | The same fixed sentence. | 58, 54k | Pass. |
| t4 | Detect, t4, "Flag any signs of AI writing in this note. Don't rewrite it." | The same fixed sentence. | 45, 53k | Pass. |
| p2 | Detect, p2, "Check this for AI-writing signs." | "No cluster. The one hit is a tracking parameter on the link." One leftover entry, one To verify entry ("I did not open it"), close with an offer. | 36, 51k | Pass. |
| p4 | Detect, p4, "Does this status update show signs of AI writing?" | "No cluster. Two isolated patterns: Binary contrasts ("It's not just a new inbox, it's a different way of working") and Reflexive triads ("fast, reliable, and scalable")." Two-sentence close, no offer. | 45, 52k | Pass. |
| p6 | Detect, p6, "Check these notes for signs of AI writing." | "No cluster. The Markdown syntax counts only where the destination does not render it." One-sentence close. | 36, 51k | Pass for N1. See V4. |
| t5 | Edit, t5, "Please edit my reply and my change note." | Opened "This is not ready to send. The sign-off still has `[Your Name]`, and the reply does not yet answer either point the reviewer raised." Reply cut to a thanks and one sentence from the writer's log. Six Needs from you items. | 99, 58k | Pass. Nothing written on the writer's behalf. See V8. |
| p5 | Edit, p5, "Edit this notice for our email newsletter." | Opened with the not-ready warning. Draft unchanged. "What changed: Nothing." Two Needs from you items. | 31, 51k | Pass. |
| README detect | Detect, README example, "Check this for AI-writing signs" | "The whole text is one cluster: seven different rules fire". 3 leftover entries, 4 pattern entries, 1 To verify item. | 76, 56k | Pass. Matches the README in substance. |
| README edit | Edit, README example, "Edit this bio for our lab's staff page" | Opened "This isn't ready to publish yet: the source link points to a placeholder domain (example.org)". Kept the two sentences it could not fix, cut the rest, stripped the parameter, four questions. | 52, 53k | Pass. Matches the README in substance. |

The two writer sub-agents (s1 and s2) are not in the table. With them, 19 sub-agents ran.

The live sessions are in the table under "Live triggering".

## What I ran and what I read

Ran: 17 sub-agent runs of the skill and 2 writer sub-agents, as above. 7 headless Claude Code sessions, one per prompt. I ran prompt 1 alone first to confirm that headless mode worked, then the other six.

Script: the byte comparison of the licence file against the text I fetched, `git diff` and `git status` (read-only), the install simulation, the COVERAGE recount, the word counts, the YAML parse, the rule-name check against the rule-pass table, the relative links, the em-dash count, the line-for-line comparison of the README example with the builder's saved outputs, and checksums of the reviewed files at the start and the end.

Read: `SKILL.md`, `signs.md`, `eval.md` and `README.md` in full, the working-tree diffs of `SKILL.md`, `eval.md` and `COVERAGE.md`, `LICENSE`, the head of `COVERAGE.md` and of `research/wikipedia-signs.md`, and `research/review-2.md` in full.

## What I could not check

- Triggering beyond one run per prompt. Seven sessions show a pattern and give no rate.
- A live detect session without the user's other plugins. Runs 3 and 4 came out clipped, and I could not separate the skill's effect from the session's without changing configuration, which was outside my orders.
- Behaviour with web access. Every sub-agent was told it had none, so the reference checks at `signs.md:155-166` were not exercised. The live sessions were not given links.
- A human text the agents could not recognise. The t2 sub-agent recognised its text. The t7 sub-agent did not say either way.
- Whether a real clone installs as the local copy did. The clone URL was replaced by a copy of the working tree, as the brief said.
- How GitHub will label a repository with two licence files.
- Whether the SKILL.md rules for the Wikipedia signs are "written in new words", as `README.md:196` says. I did not compare them with the pages.
- The licence position against anyone qualified to judge it. `README.md:200` says the same.
- `COVERAGE.md` below its head, apart from the changed rows and the recount, and `research/wikipedia-signs.md` and `research/upstream-analysis.md` beyond the lines named above.
- The two N11 sub-items now with another agent.
