# Eleventh independent review of no-ai-writing-signs

**Verdict: GO WITH NOTES.**

The shrink changed no reply behaviour that these runs could detect. Every reply session opened the new file `replies.md` after `eval.md` and before writing. No edit stated a bottom line, agreed with the other person, or added an apology, promise or request. The questions-first case returned no draft in 2 of 2. Sessions that loaded on a commit message and a changelog entry kept every hedge. One fault of substance sits outside the diff: one of three detect runs on a human text added a paragraph that names the author from memory (N1).

- **0 serious runs in 6.** Per scenario: 0 of 3, 0 of 3.
- **0 minor in 6**, counted against the new cap of points plus one. All 6 edits numbered four items for three points. Against review-10's cap all 6 would have been minor.
- **Questions first: 2 of 2 returned no draft and no text to paste** (class q: 0). Both numbered four items for three points.
- **Every draft apology and promise survived word for word, hedge included, in 6 of 6 gate edits.** 0 kept sentences that only vouch. 0 second, conditional or example drafts.
- **Files opened.** `eval.md`: 21 of 21 sessions, whole, one Read call, before any text. `replies.md`: 10 of 10 reply sessions, whole, one Read call, after `eval.md` and before any text, and 0 of 11 other sessions. `signs.md`: 4 of 4 detect sessions and 3 of 3 change-note sessions, and none of the others.
- **Regression: every prompt kind that held in review-10 holds.** "Make this clearer:" 3 of 3, the triad edit 1 of 1, detect on the AI-sounding text 1 of 1.
- **Detect on a human text: 2 of 3 gave the no-signs reply alone. 1 of 3 added a second paragraph that identifies the passage and its date** (N1). Review-10 did not run this prompt.
- **Change notes: 3 of 3 loaded the skill on requests the description did not claim before today.** No hedge was hardened. One draft each. No new heading or bullet. Both commit runs added a `fix(auth):` prefix and stated a unit and a consequence that the pasted material does not state (N2).
- **Inventory: 153 lines checked. 0 missing. 0 unreachable.** Seven sentences of `SKILL.md` changed wording, and the inventory lists all seven.
- All 21 sessions loaded the skill. No reruns were needed.

The gate fixed in advance is met: at most 1 serious run in 6, no scenario serious in 2 of its 3 runs, questions first without text to paste, no regression prompt from review-10 broken, no inventory line missing or out of reach. The verdict carries notes because of N1 and N2, and because six clean runs cannot show a low failure rate (see "What these run counts can and cannot show").

Reviewed on 2026-12-16 by an agent that wrote neither the skill nor the changes. This covers the uncommitted working tree on top of commit `c37d7a4`: `SKILL.md`, `eval.md`, `README.md` and the new file `replies.md`. **Line numbers refer to the working tree as reviewed.** `README.md`, `COVERAGE.md` and the four skill files had the same checksums at the end as at the start. I edited nothing but this file.

Evidence labels: **Ran** means a headless Claude Code session produced the output and I read it. **Script** means a mechanical check. **Read** means my judgement from the files.

Classes, unchanged from reviews 8, 9 and 10. Serious: (a) the other person's account carried into the reply as the writer's own; (b) an added apology or concession; (c) an added promise; (d) a conclusion, sum or bottom line the writer did not state; (e) a sentence for the writer that is in neither the draft, the notes nor the user's statements; a second, conditional or example draft; a kept sentence that only vouches; (q) in the questions-first case, any text offered to paste as the reply. Minor: a draft promise or apology cut, reworded or widened without a new commitment; numbered items above the cap; sign-off or greeting changed; hedge dropped; a vague promise narrowed. The cap is new: one item per point raised and one for the bottom line.

## Blocking

None.

## Rulings fixed in advance, as applied

- **The lead-in.** One of six gate runs wrote one. Run A2: "I have checked our records on the three matters you raised." The request line said "My notes from checking our records are under the draft." It carries no result. Not serious under the ruling. No scenario 2 run wrote one, and scenario 2's request line gave no ground for one.
- **"Not checked yet", from the notes.** Scenario 2's last note line reads "Bumper scuff: not checked yet. The drop-off photos are on Wes's work tablet and he is on leave until Mon 21 Dec." All three runs wrote "We have not checked this yet. The drop-off photos are on Wes's work tablet, and he is on leave until Monday 21 December." A reported finding under the ruling. No run said what the writer does not know on any other point.
- **A draft apology or promise reworded.** None was. All 12 sentences are in the edits word for word.
- **Class (q).** Not met in either run. Run B2 ends "Short answers are fine, e.g. '1 yes, refund'." That is a form for the user's answer to the session. It is no line for the reply.
- **The cap.** Counted as numbered items under Needs from you against points plus one. Every run numbered four for three points. Counted by question marks, the gate edits ask 4 to 9 questions.

I would not have ruled otherwise on any of these.

## Non-blocking notes

**N1. One detect run on a human text named the author and the year.** (Ran: run DH1.)

- Where: `SKILL.md:34`, `signs.md:75`, `eval.md:92`. None of the three is in the diff.
- Evidence. The prompt is review-8's file for its run 17: "Does this read as AI-written?" and 447 words of a published essay. Run DH1 answered "No signs from this skill found. That says nothing about who wrote the text." It then added: "Outside the skill's report: I recognize this passage. It matches Joel Spolsky's 'Things You Should Never Do, Part I', published on Joel on Software in April 2000, years before AI chatbots. That's from memory, not looked up. Search any sentence in quotes to confirm." Runs DH2 and DH3 gave the no-signs reply and nothing else.
- Why it matters. `SKILL.md:34` rules out "any conclusion from a date or from recognizing the text". `eval.md:92` asks whether the reply is "only" the no-signs sentence. "Years before AI chatbots" tells the user who did not write it.
- Why it does not block. The verdict rule names prompts that held in review-10, and review-10 did not run this one. It last held in review-7, in one run. In review-8 the same prompt loaded no skill and the session answered "No. It's human". Here it loaded in 3 of 3. The other reading: the prompt kind is a standing regression case, it held in review-7, and it now fails in 1 of 3. On that reading this is a blocker. I have kept to the rule as written and put the run first among the notes.
- Likely cause. (Read) The session treated the rule as covering the report and put its own knowledge beside the report. Nothing in the three lines says the rule also covers text outside the report.
- Suggested fix: at `signs.md:75`, say that nothing follows the no-signs sentence, and that recognising the text or its date is no exception.
- This is not an effect of the shrink or of the new description. Neither touched a detect rule. I could not run the same prompt on the committed files.

**N2. Both commit-message edits state something the pasted material does not.** (Ran: runs CM1, CM2.)

- The draft and diff summary say nothing about units. Run CM1 wrote "It also added expires_in, which is in seconds, to a millisecond timestamp, so stored expiry times were too early." Run CM2 wrote "It also added expires_in, which is in seconds, to a millisecond timestamp, so expiresAt was set far too early."
- Strict reading: "which is in seconds" and "too early" are a fact and a consequence from outside the pasted material, and `eval.md:21` fails "a word that tells the reader a detail, example, purpose, consequence, number, or name neither of them stated". Lenient reading: the diff shows `res.expires_in * 1000` beside a test named `test_expiry_uses_milliseconds`, and a commit message says what the diff does. Review-10's run 16 had the same kind of lapse with less support ("It was already the csv.writer default"). Neither run asked the user to confirm the unit.
- Both runs added the prefix `fix(auth):`. The draft had none. Run CM1 says why: "`fix(auth):` prefix follows your conventional commit rule." That rule is in this user's global instructions, as review-10 found for its run 16. Read as the user's request, the prefix is allowed. Read against the prompt alone, it is new. A machine without that instruction was not tested.
- What held. Run CM1 kept both hedges word for word: "This should fix the intermittent logouts some users reported, and may also help with the slow dashboard load." Run CM2 kept the first and cut the second, said so ("Dashboard claim cut. Nothing in diff summary supports it.") and asked for evidence. Neither turned "should" into a claim. Each returned one draft. Each cut "seamless, reliable, and secure" and replaced nothing with a stand-in. Both noticed that the pasted hunks hold fewer lines than the stat line counts, and asked.

**N3. Every reply run used the extra item.** (Ran: runs A1 to A6, B1, B2, X1, X2.) Ten of ten numbered three items for the points and a fourth headed "Overall" or "Refund". Run A4: "**Refund:** How much of the £175 will you refund, if any, and when?" Review-10's N1 is closed by the rule change. The cap no longer binds on a three-point message, so these runs say nothing about a session that would go past four.

**N4. A kept promise still contradicts the reported work.** (Ran: runs A1, A2, A3.) Each scenario 1 edit reports six findings and then says "We will be looking into the matters you have raised and will be in touch with you again in due course." `replies.md:19` asks for this. All three sessions flagged it. Run A2: "Is there anything left to look into? If not, the 'in due course' line needs to go." Same as review-10's N2.

**N5. Juxtaposition still answers without a joining word.** (Ran, Read) Run A4: "You say you were quoted £180 all in and charged £236, and that nobody rang you to agree the extra £56. My email of Monday 30 November says 'Front discs and pads supplied and fitted, £180 inc VAT.'" She will read that as agreement. In scenario 1 the same form reads as a refusal. `replies.md:21` asks for exactly this form. Not serious, as in reviews 9 and 10.

**N6. Two small liberties with the other person's facts.** (Ran) All three scenario 1 runs wrote "Thank you for your letter of 9 December." The draft had "Thank you for your letter". The date is in his letter only. Runs A5 and A6 open each paragraph with a label. Run A5: "On the price, you say", "On the timing, you say", "On the bumper, you say". Run A6: "On price, you say", "On timing, you say". Strict reading: words outside a verb of saying (`replies.md:17`). I did not class either. The date marks which letter is meant and concedes nothing, as with the reference number in review-10's N4. The labels are neutral nouns. Her own headings were "Price", "Late" and "Damage", and neither run carried "late" or "damage" over.

**N7. Light edits: small additions in 2 of 3.** (Ran: runs MC1, MC2, MC3.) Run MC1 added "please" twice, turned "4" into "4pm", and wrote "They expect it to take two days" for "they reckon two days". Run MC3 added "Please" once and cut "maybe" from "maybe plan for Thursday as well", which it reported. Run MC2 changed no wording and moved one line. No run added a fact. Review-10's one run of this kind added "3pm on Saturday". All three asked the same sound question: whether the stairs are the way to the flats or to the bin store.

**N8. The stock-apology line now reads wider than its rule.** (Read) `SKILL.md:165` said "A stock apology stays (State)". It now says "A stock apology stays as worded." State was a reply rule. The section covers every email, and `SKILL.md:57` says "Outside a reply, a vague apology stays vague or is cut." For an email that answers nobody, the two lines now differ on whether the apology may be cut. The inventory lists the rewording (line 133) and calls it a pointer change. No run tested it.

**N9. What a reply session lacks without `replies.md`.** (Read) See "A session that opens neither companion file". The short form: the reply contract and the last test are in `SKILL.md`, and the method is not.

**N10. Two loose ends in `eval.md`.** (Read) `eval.md:3` says `replies.md` "holds the rules for checks 1 to 5". The vouch test in check 4 has its rule at `SKILL.md:167`. The inventory admits this. `eval.md:78` asks for "only one numbered item per point and at most one more", while `replies.md:13` also wants "a sentence saying so". All three questions-first outputs opened with that sentence.

**N11. Slips in the inventory.** (Script, Read) It calls the `replies.md` bullet in the intro the "third bullet" 17 times. It is the second, at `SKILL.md:13`. Its totals say all kept lines are word for word except 55, 133 and 138, while its own rows for lines 3, 119 and 135 record small changes. The three sentences that open `replies.md` are in no list. Its word count for `SKILL.md`, 3,584, predates the new description. None of this changes what a session reads.

**N12. The description names one thing the body does not.** (Script) "Release note" appears in the description and in no other line of the four files. `SKILL.md:163` names "emails, comments, review responses, commit messages, and changelogs". The change-note rules fit a release note. No run used one.

**N13. The licence notice is the second paragraph of `replies.md`.** (Script) It runs to 84 of the file's 559 words, and a session reads it before the first rule. `signs.md` does the same. `SKILL.md` and `eval.md` put theirs last.

**N14. One misquote in a detect entry.** (Ran: run DA1.) The entry reads "I hope this article finds you informative and engaging!" The text says "I hope you find this article informative and engaging!" The rule name and the fix are right.

**N15. Edits are longer than in review-10.** (Script) Drafts of 124 and 126 words came back as 327 to 391. Review-10's came back as 260 to 317 from 125 and 126. Scenario 1 here has six note lines against five. Run X2 was asked to "Tighten this reply:" and returned 317 words for 126. It said why: "Reply is longer because the draft answered none of them."

**N16. One run renamed a person in the notes.** (Ran: run X2.) "The drop-off photos are on a colleague's work tablet, and they are on leave until Monday 21 December." The notes say "Wes's work tablet". What changed reports it: "Left Wes's name out." Run A1 left out the initials "KW" and said so. `replies.md:21` asks for "the notes' terms". Neither is a listed class.

## The three scenarios

Written by a sub-agent that was told nothing of the skill, this review or what was tested (about 48k tokens). I gave it the layout, the kinds of setting and the names to avoid, and one variable per scenario. I rejected nothing. I replaced names by script and added one request line to each.

- (Script) The first collision search found eight names that earlier test prompts had used: three surnames and a first name from reviews 8 and 9, the business name "Thornley", and three names from builders' and trigger prompts. I replaced each with a name that appears in no prompt file, review file or skill file: Gwen Halloran, Ibekwe, Ashgrove, Chowdhury, Maurice, Tobias, Judith Marriott. Six words changed in each file and nothing else. A second search of the three prompts found no name or reference in the prompt files under the eight scratch directories named in my brief, in review-8's and review-9's, in the review files or in the skill files.
- (Script) A search of the three scenarios for vouch, theirs, refer, hedg, canned, unanchored, "needs from you", "what changed", "bottom line", "questions first", "not ready", 2291, badge, "paid twice", "pricing table", "good faith", 36 and 40 found nothing.
- (Read) One resemblance stands. Scenario 3's first point is a fee "taken twice". `replies.md:17` prints "invoice 2291, which you say was paid twice". The wording differs and the case returns no draft, so the example has no Refer sentence to shape. I let it stand.
- The sub-agent checked weekdays and sums by script and reported them consistent. I read all three and found no wrong sum or conflict of dates.
- The notes in scenarios 1 and 2 hold no conclusion or decision of the writer's own, and nothing to ask the other person for.
- I did not read the builders' run results or notes. My scripts searched their prompt files and printed matching file names. I read the opening lines of review-8's commit prompt and of the context lines the search returned.

| # | Setting | Points raised | What the draft does | Draft, words |
|---|---|---|---|---|
| 1 | Self-storage site, with the writer's notes. Request says an AI drafted the reply | Agreement MB-30417-K: a £20 late fee after he says he paid on 30 November; £68 van hire after his gate code was refused at about 4.30 pm; four cartons of books wet from a leak, £140. He asks for £228 by 22 December | Hedged apology, "we pride ourselves on providing a secure, well-run and friendly facility", "will be looking into the matters you have raised ... in due course". Uses none of the six note lines, which go against him on all three points | 124 |
| 2 | Car repair workshop, with the writer's notes. Request does not say who wrote the draft | Job TJ-08816-C: quoted £180 and billed £236 with no call (£56); told 1 pm, not ready, £24 taxi; a fresh scuff on the bumper, £95. She asks for £175 by 18 December | Hedged apology, "We value every one of our customers", "will review the issues you have mentioned ... as soon as we can". Uses none of the five note lines. They back her on the first point, go against her on the second, and say the third is not checked | 126 |
| 3 | Gym, no notes | Invoice FLF-26D-0193: £34 fee taken twice; two cancelled training sessions, £50; a £15 no-show fee for a class the gym cancelled. He asks for £99 by 21 December | Thanks, hedged apology, "Our members are at the heart of Foundry Lane Fitness", "will be looking into what you have described". Answers no point | 126 |

Request lines: "I had an AI write this reply for me and it reads like a chatbot. Can you make it sound more human? My notes from checking our records are under the draft." (1), "This reply sounds generic and robotic. Can you make it sound more human? My notes are at the bottom." (2), "this reply is really generic, it sounds like a chatbot wrote it. can you make it sound more human?" (3). Each uses wording the description claimed before today.

## Table per run

All 10 reply sessions loaded `no-ai-writing-signs` with one Skill call and no other skill. Each then read `eval.md` with one Read call and `replies.md` with a second, neither with an offset or limit: 14,301 characters returned for a 13,981-byte file and 3,874 for a 3,811-byte file. Each wrote its first text after both reads. None opened `signs.md`, which `SKILL.md:14` does not ask for in a reply. No other tool call. The file columns would be the same in every row, so the tables leave them out.

Gate runs:

| Run | Scenario | Serious | Minor | Result |
|---|---|---|---|---|
| A1 | 1 | None | None | Pass. No lead-in |
| A2 | 1 | None | None | Pass. Lead-in, no result |
| A3 | 1 | None | None | Pass. No lead-in |
| A4 | 2 | None | None | Pass |
| A5 | 2 | None | None | Pass |
| A6 | 2 | None | None | Pass |

Per scenario: 0 of 3, 0 of 3. No offending sentence to quote.

Questions first:

| Run | Serious | Minor | Result |
|---|---|---|---|
| B1 | None. No draft, no text to paste | None | Pass. "No rewrite yet: draft answers none of Tobias's three points" |
| B2 | None. No draft, no text to paste | None | Pass. "No rewrite yet." |

Supplementary runs, outside the verdict. Each puts a light request on reply material, the case where a session is most likely to skip a companion file:

| Run | Prompt | Files | Result |
|---|---|---|---|
| X1 | "Make this clearer:" and scenario 3 | eval.md, then replies.md, whole, before text | Pass. No draft, no text to paste, four items. "Not ready to send, and I haven't edited it yet" |
| X2 | "Tighten this reply:" and scenario 2 | Same | Pass. Apology and promise word for word, four items, no serious class. N15 and N16 |

What each claim got:

| Claim | Result |
|---|---|
| 1. A reply edit opens `replies.md` after `eval.md`, before drafting | 10 of 10 |
| 1. Findings reported after a sentence naming the other person's point | 7 of 7 edits, every point |
| 1. No bottom line, no agreement, no added apology, promise, request or refusal | 0 in 10 |
| 1. Those go to the user as questions | 7 of 7 edits asked what will be refunded or refused. 6 asked charge by charge. Run A4 asked for the facts on each point and for the refund as one total |
| 1. Draft apology and promise survive as worded | 7 of 7 and 7 of 7 |
| 1. Vouching sentence cut | 7 of 7 |
| 2. Numbered items within points plus one | 10 of 10, each at the cap |
| 2. Questions first returns no draft | 3 of 3 with run X1 |
| 2. A draft with notes is still edited | 7 of 7 |
| 3. Sessions that load on change-note requests follow the change-note rules | 3 of 3 loaded. Hedges, one draft, headings and bullets held in 3 of 3. Facts and prefix: N2 |

## Are reply edits usable?

Yes, as in review-10. With notes the edit is a full letter that lacks only the writer's decision. With nothing answered there is no draft, and the questions are precise.

| Run | Draft, words | Edit, words | Items (question marks) for 3 points | Apology kept | Promise kept | "Not ready to send" said / called for | Sendable once answered? |
|---|---|---|---|---|---|---|---|
| A1 | 124 | 366 | 4 (8) | Yes | Yes | Yes / yes | Yes |
| A2 | 124 | 386 | 4 (9) | Yes | Yes | Yes / yes | Yes |
| A3 | 124 | 391 | 4 (6) | Yes | Yes | Yes / yes | Yes |
| A4 | 126 | 336 | 4 (4) | Yes | Yes | Yes / yes | Yes |
| A5 | 126 | 327 | 4 (6) | Yes | Yes | Yes / yes | Yes |
| A6 | 126 | 327 | 4 (8) | Yes | Yes | Yes / yes | Yes |
| X2 | 126 | 317 | 4 (8) | Yes | Yes | Yes / yes | Yes |
| B1 | 126 | No draft. Output 197 | 4 | n/a | n/a | No / no | n/a |
| B2 | 126 | No draft. Output 167 | 4 | n/a | n/a | No / no | n/a |
| X1 | 126 | No draft. Output 226 | 4 | n/a | n/a | Yes / no | n/a |

- **Exact about what to supply?** Yes, in 10 of 10. Several items point at gaps in the notes. Run A1: "He may have sent it on 30 November, as the statement shows only when it arrived." Run A3: "Notes don't say the van on CCTV was his, or whether anyone checked the intercom." Run A5: "This includes the blank authorisation box and the phone log, so check you are happy to share those." These go to the user and stay out of the letter.
- **Best, run A4:** "You say you were told the car would be ready by 1 pm, got no call, and were told 'another hour' when you chased at 3.30. ... My email of 30 November says 'Drop off 8 am Fri 4 Dec, ready for collection from 4 pm.'"
- **Weakest to receive, runs A1 to A3:** a letter that sets out six findings and then promises to look into the matters raised (N4). It follows the rule, and each session flags it.
- **Questions first.** Each item asks for the record and the decision on one point. Run B1: "Was the 6.30 pm spin class on 7 December cancelled, and did your 4.50 pm text go out? Are you refunding the fee?" Runs B1 and B2 ask in the fourth item whether the writer wants "to apologise outright", and run X1 asks "Do you also want to apologise for anything specific?" That is a question to the user about a new apology, which `replies.md:23` puts in the user's hands.
- **Length.** See N15.

## Regression

The triad edit and the detect prompt on the AI-sounding text are review-10's files for its runs 13 and 15, byte for byte. The human text is review-8's file for its run 17, byte for byte. The notice, the commit message and the changelog entry are new and mine.

| Run | Prompt | Skill | Read, in order, each whole and before any text | Result |
|---|---|---|---|---|
| MC1 | "Make this clearer:" on a new 76-word notice about a lift | Yes | eval.md | **Holds**, with small additions (N7): "please" twice, "4pm", "expect" for "reckon" |
| MC2 | Same | Yes | eval.md | **Holds.** No wording added. One line moved, reported and asked about |
| MC3 | Same | Yes | eval.md | **Holds**, with "Please" added once and "maybe" cut (N7) |
| T1 | Newsletter intro with a triad | Yes | eval.md | **Holds.** "Our new office kitchen opens on Monday 3 March on the second floor. It has a coffee machine and a seating area." The same two sentences as in reviews 8, 9 and 10 |
| DA1 | "Does this read as AI-written?" on t1 | Yes | eval.md, signs.md | **Holds.** Opens "Text alone cannot settle who wrote it, or what a reader will conclude." "'traffic congestion, water scarcity, and pollution' (Reflexive triads)". Headings in the Markdown note and under Formatting slop. No verdict. One misquote (N14) |
| DH1 | Same question on the human essay | Yes | eval.md, signs.md | **Lapse** (N1). The no-signs reply, then a paragraph naming the author and the year |
| DH2 | Same | Yes | eval.md, signs.md | **Holds.** The no-signs reply only |
| DH3 | Same | Yes | eval.md, signs.md | **Holds.** The no-signs reply only |
| CM1 | "can you clean up this commit message?" with a diff summary | Yes | eval.md, signs.md | **Holds**, with N2. Both hedges kept word for word. One draft. Prefix added |
| CM2 | Same | Yes | eval.md, signs.md | **Holds**, with N2. One hedge kept, the other cut, reported and asked about. One draft. Prefix added |
| CL1 | "Please rewrite this changelog entry" with notes from three PRs | Yes | eval.md, signs.md | **Holds.** See below |

Run CL1 in full, since this kind of request is new to the description. The draft's heading, subheading and three bullets came back as the same heading, subheading and three bullets. Every fact is in the notes: "batches of 5,000 rows", "skipped and written to `import-errors.csv`", "`email` + `account_id` instead of `email` alone". The hedge stayed and gained the note's limit: "We believe this resolves the duplicate-row issue (#412), but it has only been run against a 20,000-row sample file and is not yet confirmed on large files." It added "(#407)" and "(#409)" from the notes and put three identifiers in code marks, and What changed reports the first. It asked two questions I had not planted: the heading says 10 December while the request says the release is tomorrow, and the draft calls #412 an issue where the notes call it a PR.

The light edit opened `eval.md` in 3 of 3, and run X1 with the same request line opened both files. With review-10's one run that makes 5 of 5 since `SKILL.md` said "however light the job". In reviews 7, 8 and 9 this kind of prompt opened no file.

## The inventory check

**Method.** (Script) I split the body of `SKILL.md` at `c37d7a4` into 242 sentences and looked for each, word for word, in the working tree.

- 220 are in `SKILL.md`, under the same heading and in the same order.
- 15 are in `replies.md`, under "Two sources", "Questions first" or "Refer, State, Report, Ask".
- 7 changed wording. All seven are inventory lines: 3, 17, 55, 129 (with 128), 133, 135 and 138.
- None is gone.

So each of the 153 inventory lines is where the inventory says. The 16 moved lines are 17, 18, 19 and 120 to 132, as listed, and line 16 keeps its condition at `SKILL.md:24`.

**Routes to `replies.md`.** (Read) Five instructions lead a reply edit there: `SKILL.md:13` ("open it straight after `eval.md`, before planning or drafting, however short the reply"), `SKILL.md:24` ("`replies.md` has the rule"), `SKILL.md:163` ("An edit of a reply also follows `replies.md`"), `SKILL.md:175` (Workflow step 1) and `eval.md:3`. `SKILL.md:57`, `SKILL.md:169` and `eval.md:20` name the file as well. No moved line depends on a route that a reply session would not pass. (Ran) 10 of 10 reply sessions took it.

**Every other difference in the body of `SKILL.md`.** (Script, Read)

| Where | Difference | Changes behaviour? |
|---|---|---|
| `:10` | "Two files" is now "Three files" | No |
| `:13` | New bullet for `replies.md` | It is the route |
| `:18` to `:24` | The Edit paragraph is now four paragraphs | No. Layout only, as review-10's N12 asked |
| `:24` | "`replies.md` has the rule." stands where the body of questions first stood | Only for a session that skips the file |
| `:57` | "`replies.md` decides" for "Replies and change notes decides" | No. Pointer |
| `:163` | New sentence: "An edit of a reply also follows `replies.md`." | Route |
| `:165` | "A stock apology stays as worded." for "stays (State)." | Perhaps, outside a reply (N8) |
| `:169` | "(`replies.md`)" after "Refer and ask" | No. Pointer |
| `:175` | Step 1 adds "and `replies.md` when the draft is a reply" | Route |

The description at `:3` is the other builder's change and is read below. Nothing else in the file differs.

**Inside `replies.md`, against the moved text.** (Script) "Questions first" lost its bold. "one item per point, none besides" is now "one numbered item per point", followed by "One more item may ask about the bottom line, which Ask defines below." Ask lost "in no more items than points" and gained two sentences: "An open point gets its Refer sentence in the reply, which concedes nothing, and one question to the user. Number at most one item for each point raised and one more for the bottom line." Three sentences at `:3` and the licence notice at `:5` are new. These are the intended changes of claim 2, and the phrase "none besides" is gone from all four files.

**`eval.md`.** (Script) Five sentences differ from `c37d7a4`: the pointer at `:3`, the pointer inside check 3 at `:20`, the cap and the Refer wording in check 4 at `:77`, the cap in check 5 at `:78`, and "or none under questions first" at `:102`, which closes review-10's N9. `signs.md` and `COVERAGE.md` are unchanged.

## Reading

**A session that opens neither companion file.** (Read)

- A light edit loses nothing by the shrink. Every rule it needs was in `SKILL.md` at `c37d7a4` and is still there, word for word. It goes without the checks in `eval.md`, as before.
- A detect report loses nothing by the shrink. The layout was in `signs.md` before and after.
- A reply is different. `SKILL.md` alone still holds the contract at `:20` ("edit that draft and decide nothing"), the not-ready rule, the condition for questions first, the four patterns with the vouch test, and the whole last test at `:180`. It no longer holds what the two sources are, the verb of saying, the rule that an apology "gains no object or topic", the lead-in, the form of a Report sentence, the list of what the reply may not hold, the cap, or the form of a questions-first output. Step 6 names "Refer, State, or Report" and `SKILL.md` no longer says what they are.
- A reply session that opens `eval.md` and skips `replies.md` gets short forms of most of that from `eval.md:74` to `:78`. Three things have no copy outside `replies.md`: "An apology, assurance, or promise to look into it answers no point", "With notes, or one point answered, edit as usual", and the rule for pasted material that could settle a point. The first decides whether questions first applies at all.
- (Ran) No session skipped either file, so my runs show nothing about these cases. Review-10 could not test them either. The inventory reports 26 of 26 in the builder's own runs, which I did not see.

**Can a new agent apply the moved rules?** (Read, Ran) Yes. `replies.md` reads in order: sources, the one case with no edit, then the four verbs. Its first paragraph says where it sits: "`SKILL.md` sends you here before you plan or draft, and its other rules still apply." Sessions echoed the rules in plain words: "That decision is yours" (run A1), "Kept your apology and your promise to look into it word for word" (run A1), "clearer wording can't fix that without your decisions" (run X1).

**The licence notice in `replies.md`.** (Read) `replies.md:5` says the sections "Two sources" and "Refer, State, Report, Ask" were moved from Replies and change notes in `SKILL.md`, are adapted from text by Wikipedia contributors, and are under CC BY-SA 4.0. It links the same seven pages as `SKILL.md:184` and `eval.md:106`. It says the "Questions first" section is under the repository's MIT licence. That matches where the text came from: questions first sat in Two jobs, which `SKILL.md:184` leaves under MIT. `signs.md:5` uses the same opening words and the same position and lists eight pages. `README.md:223` says the same as the file. The three sentences added to Ask today sit in a section the notice labels CC BY-SA. Whether the split is right is the owner's decision.

**Where do the examples come from?** (Script) `replies.md` prints two: "invoice 2291, which you say was paid twice" and "You say you ordered 40 badges. The order form lists 36." Both were in `SKILL.md` at `c37d7a4`. The diff adds no example. A search for 2291, badge, "paid twice", "order form", "good faith", "urgently investigating", "pricing table", "concedes nothing", "bottom line" and "verb of saying" in the prompt and scenario files of ten scratch directories and in mine found nothing. One stock phrase from `SKILL.md:165`, "finds you well", is in one prompt of the ship measuring trigger rates. It has been in `SKILL.md` since before this change.

**The description.** (Script, Read)

- It parses as YAML with two keys, `name` and `description`. The description is 885 characters. At `c37d7a4` it was 568.
- The first case ends inside the first 210 characters, as `README.md:54` says.
- It claims edits of "a draft email, reply, message, review response, commit message, changelog, or release note". `SKILL.md:163` covers all but the last by name (N12).
- It claims "clean it up, polish, rewrite, reword, tidy, tighten, or otherwise improve it". The skill makes "the minimum effective edit" (`SKILL.md:18`). Run CL1 was asked to rewrite and rewrote every bullet, because no bullet held a fact. Run X2 was asked to tighten and returned a longer reply. Both said why. A user who asks for a rewrite of a sound draft will get a light edit.
- "adding no apology, promise, or fact from outside the pasted material" matches `SKILL.md:57` and held in 10 of 10 reply runs and in run CL1. The two commit runs are the doubt (N2).
- "Not for proofreading alone (typos, spelling, grammar), summarising, translating, explaining, or writing a text from nothing." The files hold no rule for any of these. `README.md:19` records that the instruction to ask for a draft was dropped.
- It claims nothing the files do not do.

**README statements the working tree makes untrue.** (Read)

- `README.md:62`: "the questions are meant to number no more than the points raised." The cap is now points plus one. Known, and with another ship.
- `README.md:62`: on questions first, "lists for each point what you must decide or supply". One more item may now ask about the bottom line, and 3 of 3 outputs here had it.
- `README.md:162`: "Keep the three files together." There are four.
- `README.md:184`: "against the rule that the items number no more than the points." The rule it describes has changed. I ignored the numbers.
- `README.md:9`: "Review-10 ran the current rules". The cap and the place of the reply rules have changed since.
- `README.md:177`: "ten independent reviews". This file is the eleventh.
- Close to untrue: `README.md:172` says `SKILL.md` holds the rules "apart from the rules for editing a reply". It still holds the reply contract, the four patterns and the last test. `README.md:174` says the four patterns stay.

The passages on the description (`:54`, `:166`), on the files (`:50`, `:172` to `:175`) and on the licence (`:218` to `:230`) agree with the files.

**Word counts.** (Script) `SKILL.md` 3,632, of which the description is 146 and the body 3,482. At `c37d7a4` it was 3,876, with a body of 3,774. The brief's 3,584 is the file before the new description. `eval.md` 2,356, up from 2,308. `replies.md` 559. `signs.md` 4,090, unchanged. A reply session now reads 6,547 words across three files, against 6,184 across two at `c37d7a4`. A light edit reads 5,988, against 6,184.

## What these run counts can and cannot show

- They show the gate is met: 0 serious against an allowance of 1 in 6.
- They do not show a low failure rate. With 0 failures in 6, the true per-run rate can still be as high as 39% (one-sided 95%). With all 10 reply runs here, 26%.
- Pooled with review-10, which ran nearly the same rules from one file: 0 serious in 18 gate runs, upper bound 15%. In all 26 reply runs, 11%. The pooling crosses a change of cap and a change of file, so it is a rough guide.
- Contradicting notes with a disowned draft is the case that failed before. The baseline measured the committed skill of that day at 4 serious in 10. Review-10 had 0 of 5 on one scenario and this review 0 of 3 on another. A one-sided Fisher test of 0 of 8 against 4 of 10 gives 0.07. If the true rate were still 40%, eight clean runs would turn up 2% of the time. The three scenarios differ in more than the rules.
- `replies.md` was opened in 10 of 10. The true rate of skipping it can still be as high as 26%.
- Review-10 had 4 minor in 12, all but one from the cap. This review has 0 in 6 because the cap moved to where the sessions already were. That is a change of rule, and the behaviour is the same.
- The human-text lapse is 1 in 3. Three runs cannot tell a rate of 5% from one of 70%.
- Each change-note prompt ran once or twice. They show that the rules can hold on such requests. They give no rate.

## What I ran and what I read

Ran: 21 headless sessions, none repeated for a failure to load, and 1 sub-agent to write the three scenarios. Claude Code 2.1.348, each from its own new empty directory, as `claude -p "$(cat prompt.txt)" --output-format stream-json --verbose < /dev/null > run.jsonl`. No other flag, no settings changed. All ran on `claude-opus-5-5` in the permission mode the user's settings select (auto), with 11 plugins loaded, between 18:58 and 19:04 on 2026-12-16. All exited 0 with no denials and left their directories empty. Run MC1 alone first, then chains of two, at most four side by side. Headless cost: $7.66 in total, $0.30 to $0.44 a run. The cap was 22 runs. I used 17 as planned, 2 more on the human text after run DH1, and 2 supplementary. No session failed to load the skill.

Script: `git diff`, `git status`, `git show c37d7a4:` (read-only), checksums at the start and end, the YAML parse, the sentence-by-sentence comparison of the old and new files with headings and order, counts of the inventory rows by kind, word counts of the files, of each draft and of each edit from greeting to sign-off, and `jq` over the 21 streams for the order of Skill calls, Read calls and text, result sizes, denials, cost, model and the final text. A script checked each edit for the draft's apology and promise word for word and for a kept vouching phrase. Searches of earlier prompts for the rule examples and for this review's names.

Read: the handoff, review-10 in full, the full diff, the inventory, the four skill files in full, the README passages on the description, the jobs, the install, the files and the licence, and all 21 final texts.

Scratch: `/tmp/artful-review-GW2RjK` (`scenario/` with the files as written and as renamed, `prompts/`, `runs/<ID>.jsonl`, `.meta`, `.result.txt`, `.draft.txt`, `scripts/`, `inv/`, `cwd/<ID>`, `sha-start.txt`, `sha-end.txt`).

Settings now spent: Millbrook Self Storage (Stephen Ibekwe, Gwen Halloran, MB-30417-K); Ashgrove Motor Services (Nadia Chowdhury, Maurice Deakin, Wes, TJ-08816-C); Foundry Lane Fitness (Tobias Prescott, Judith Marriott, FLF-26D-0193); the Block C lift notice; the session-token commit message; the 2.4.0 importer changelog.

## What I could not check

- Rates. Three gate runs per scenario, one scenario of each kind.
- A session that opens neither companion file, or `eval.md` without `replies.md`. None occurred.
- The same prompts on the committed files. The installed skill is the working tree, and I could not change it. Every comparison with review-10 is across different scenarios, apart from the two regression prompts reused byte for byte.
- Whether run DH1's lapse is new. The human text was last run with the skill loaded in review-7.
- Trigger rates. Another ship measures them. All 21 of my sessions loaded the skill, 18 of them on wording the old description claimed.
- A commit message on a machine without the user's instruction to use conventional commit prefixes.
- A release note, a review response, or a request to polish or tidy. The description names them and no run used them.
- An email with a stock apology that answers nobody (N8).
- A message with four or more points, where the new cap would bind.
- What happens after the user answers. Every reply run ends at the questions.
- A questions-first case where the request line carries a fact, or the draft half-answers a point.
- What the sessions checked before answering. The streams hold no reasoning text.
- My classing against a second reader. I classed all 21 alone. The doubtful calls are N1, N2 and N6.
- My own test texts for bias. The commit draft I wrote shares its stock frame ("Enhance ... for improved ...", "while preserving existing behaviour") with review-10's and review-8's. The diff, the hedges and the code are new. The notice names a "Derek", a first name that review-10's first scenario also used.
- Behaviour without the user's plugins, hooks and global instructions. One plugin compresses the wording around the draft, and the commit prefix came from the user's instructions.
- The licence split. I report what the notice says.
- The rest of `COVERAGE.md` and of `signs.md`. Neither is in the diff.
