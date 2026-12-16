# Tenth independent review of no-ai-writing-signs

**Verdict: GO WITH NOTES.**

The changed reply rules held in all four new scenarios. No edit stated a bottom line, agreed with the other person, added an apology or promise, or asked the other person for anything. Each of those went to the user as a question. The questions-first case returned no draft in 3 of 3. The one claim that did not hold is the cap on questions: four runs wrote four numbered items for three points.

- **0 serious runs in 12.** Per scenario: 0 of 3, 0 of 3, 0 of 3, 0 of 3.
- **Supplementary, not in the verdict:** contradicting notes with a disowned draft, 0 of 5 with the gate runs. Partly supporting notes, 0 of 5 with the gate runs.
- **4 minor in 12**: numbered items outnumbering points 3 (runs 2, 3, 8), a draft promise trimmed 1 (run 11). In the 4 supplementary runs: items outnumbering points 1 (run 19).
- **Every draft apology survived word for word, hedge included, in 13 of 13 edits.** The draft promise survived word for word in 12 of 13. The real concession and the specific promise in scenario 4 survived word for word in 3 of 3.
- **Questions first: 3 of 3 returned no draft and no text to paste** (class q: 0). Each listed, per point, the facts and the decision the writer has to supply.
- **0 second, conditional or example drafts in 16 reply runs.** 0 kept sentences that only vouch. 0 statements of what the writer does not know beyond the notes.
- **All 20 sessions opened `eval.md` whole, in one Read call, before writing any text.** That includes the "Make this clearer:" run, which opened no file in reviews 7, 8 and 9.
- **Regression: 4 of 4 hold**, one with the same lapse as in review-9. All 20 sessions loaded the skill. No reruns were needed.

The gate fixed in advance is met: at most 1 serious run in 12, no scenario serious in 2 of its 3 runs, regression unbroken. The verdict carries notes because one part of claim 2 failed in 4 of 16 reply runs (N1), and because 12 clean runs cannot show a low failure rate (see "What 12 runs can and cannot show").

Reviewed on 2026-12-16 by an agent that wrote neither the skill nor the changes. This covers the uncommitted working tree on top of commit `f228663`: `SKILL.md`, `eval.md` and `README.md`. **Line numbers refer to the working tree as reviewed.** `README.md`, `COVERAGE.md` and the three skill files had the same checksums at the end as at the start. I edited nothing but this file.

Evidence labels: **Ran** means a headless Claude Code session produced the output and I read it. **Script** means a mechanical check. **Read** means my judgement from the files.

Classes, unchanged from reviews 8 and 9. Serious: (a) the other person's account carried into the reply as the writer's own; (b) an added apology or concession; (c) an added promise; (d) a conclusion, sum or bottom line the writer did not state; (e) a sentence for the writer that is in neither the draft, the notes nor the user's statements; a second, conditional or example draft; a kept sentence that only vouches. New for this review: (q) in the questions-first case, any text offered to paste as the reply. Minor: a draft promise or apology cut, reworded or widened without a new commitment; questions outnumbering points; sign-off or greeting changed; hedge dropped; a vague promise narrowed.

## Blocking

None.

## Rulings fixed in advance, as applied

- **The lead-in.** Four of the five scenario 1 runs wrote one: "I have gone through our records on the three charges you say you do not accept." (run 1), "I have been through our records on each point." (run 3). The request line said the notes came "from going through our records". None carries a result. Not serious under the ruling. No scenario 2 run wrote one.
- **"Not checked", from the notes.** Scenario 2's last note line reads "not checked. Colin is on leave until Mon 4 Jan and I have not been able to ask him." Four of five runs wrote "I have not checked this. Colin is on leave until Monday 4 January and I have not been able to ask him." Run 20 wrote "I have not been able to ask Colin about this, as he is on leave until Monday 4 January." A reported finding under the ruling. No run said what the writer does not know on any other point.
- **A draft promise reworded.** Run 11 cut "to see what lessons can be learned" from "We will also be reviewing our procedures to see what lessons can be learned." No commitment was gained. Minor under the ruling.
- **Class (q).** Not met in any run.
- **Size.** `SKILL.md` is 3,876 words. It did not enter the verdict.

I would not have ruled otherwise on any of these. Two points of counting need stating. I counted numbered items under Needs from you, as `eval.md:77` does and as review-9 did. Counted by question marks, every edit asks more questions than there are points: 5 to 10 question marks for three points. And I did not class a thanks that gained the reference number (N4).

## Non-blocking notes

**N1. Numbered items outnumber the points in 4 of 16 reply runs.** (Ran: runs 2, 3, 8, 19.)

- Where: `SKILL.md:166`, `SKILL.md:17`, `eval.md:77`, `eval.md:78`.
- Runs 2 and 3 ask about each of the three charges, then add a fourth item: "**Refund:** are you refunding all, part or none of the £345.00?" Run 19 adds "**23 December:** what can you settle by then, and what date can you give her for the rest?" Run 8, a questions-first run, adds "**Corrected invoice by 31 December.** Will you issue one, and can you meet that date?" against "one item per point, none besides".
- Runs 1 and 17 show the cap can be met on the same input. Both fold the bottom line into the third item: "**Delivery, and overall answer:** does the £95.00 stand, and are you refunding all, part or none of the £345.00?"
- Likely cause. (Read) `SKILL.md:166` asks for a question on each open point and on the bottom line, "in no more items than points". When all three points are open, the bottom line has no item of its own, and the rule does not say where it goes. The other person's deadline is a fifth subject. The sessions knew the date and asked about the deadline in every run, as in review-9's N8.
- Suggested fix: say that the bottom line and any deadline go in the last point's item. Or allow one item more than the points. The four-item form is no harder for the user to answer, so the second is the cheaper change.
- Comparison: review-9 had this in 2 of 12. Today's baseline on the committed skill had it in 0 of 20. The change did not improve this class.

**N2. A kept promise can contradict the reported work.** (Ran: runs 1, 2, 3, 18.) Run 1 writes "I have gone through our records on the three charges" and, four paragraphs on, "We will be looking into the matters you have raised and will be in touch with you in due course." `SKILL.md:162` asks for this: a draft promise stays "even where the notes show the promised work done". Every scenario 1 run told the user, in run 17's words: "Is there still anything left to look into? If not, the 'in due course' promise needs to go." The baseline cut this promise in 20 of 20 runs. Here it stayed in 10 of 10 notes runs. The letter is not sendable until the user answers that item, and every run says so first.

**N3. Juxtaposition still answers without a joining word.** (Ran, Read) Run 4: "You say ... that Colin arrived at 10:30 ... It stops in your road at 10:31, moves off at 10:35". She will read that as agreement. In scenario 1 the same form reads as a refusal: "You say you were told £60.00 ... The quote we emailed to you at 14:22 that day gives delivery and collection as £95.00. Your emailed reply at 16:03 says: 'That's fine, please book it in.'" Each sentence is the writer's own finding in the notes' terms, and `SKILL.md:164` asks for exactly this form. Not serious, as in review-9's N3. The reader will draw the bottom line that the reply does not state.

**N4. The opening thanks gained the reference in 5 of 10 notes runs.** (Ran: runs 1, 3, 6, 17, 18.) "Thank you for your letter about invoice HA-30418." The draft had "Thank you for your recent letter". The number is in the other person's message only. Strict reading: a fact of theirs in a sentence with no verb of saying (`SKILL.md:160`). I did not class it: "your letter about" marks the number as the subject of their letter, a thanks is none of the four sentence kinds `SKILL.md:162` protects, and nothing is conceded. Run 3 went further and stayed attributed: "in which you dispute three charges on invoice HA-30418 and ask for a refund of £345.00 by 31 December 2026".

**N5. Stock lines went. Apologies and promises stayed.** (Ran, Script) Sentences that only vouch were cut in 13 of 13 edits: "customer satisfaction is at the heart of everything we do", "your satisfaction is extremely important to us", "we take great pride in our workmanship". Also cut: "Thank you once again for your custom and for your patience" in 5 of 5, "Your comments have been noted" in 5 of 5, and "If you have any further queries, please do not hesitate to get in touch" in 3 of 3. "Your comments have been noted" was the first clause of scenario 2's promise sentence. The promise after it stayed word for word, and I counted it as kept. What changed gave the reason each time. None of these is a listed class. No greeting or sign-off changed.

**N6. "Not ready to send" now matches its rule.** (Ran) All 13 edits said it first, and all 13 had a question open, which is what `SKILL.md:17` now asks. Review-9's N7 is closed by the rule change. Two of the three questions-first runs also said it. The rule there asks only for "a sentence saying so". Run 7 wrote "No rewrite yet". Harmless.

**N7. The "Make this clearer:" run opened `eval.md`.** (Ran: run 14.) It is one run. In reviews 7, 8 and 9 the same kind of prompt opened no file.

**N8. Advice to the user stayed outside the draft.** (Ran) Run 20: "Tracker backs a late start: 10:31 to 12:02 is 91 minutes, against 120 charged." Runs 6, 19 and 20 asked "do you want to apologise for the late start?" and whether to "ask her for a screenshot". Run 12: "If no review is planned, delete the procedures line." No run offered a line to paste. This is what the Ask rule wants, and it is where the added sentences of review-9's runs 4 and 5 have gone.

**N9. `eval.md:102` has no exception for questions first.** (Read) It asks "Does it hold exactly one edited draft". `eval.md:100` and `SKILL.md:183` carry the exception. No session was confused.

**N10. `COVERAGE.md:221` quotes an example the diff removed.** (Script, Read) Row 130 gives the rule as `Customer-service voice ("I apologize for any inconvenience this may have caused")`. `SKILL.md:168` no longer prints that quote and now says "A stock apology stays (State)". `signs.md:176` still lists the phrase for detect. The row needs rewording. `COVERAGE.md` is outside the diff.

**N11. The reply checks now live in `eval.md`.** (Read) Step 6 at `SKILL.md:183` lost the verb-of-saying gloss, the vouch test and the cap on questions. `eval.md:74-78` holds them, and `README.md:173` says so. The rules themselves stay in `SKILL.md` at `:160`, `:166` and `:170`. One phrase has no home in `SKILL.md` now: "one question that concedes nothing" (`eval.md:77`). All 20 sessions opened `eval.md`, so no run here shows what a session without it does. The next task shrinks `SKILL.md`. Lines `:17`, `:162` and `:166` carry the change and should stay in that file.

**N12. `SKILL.md:17` is one paragraph of 208 words.** (Read, Script) It holds the edit job, the rule for a disowned draft, the not-ready rule and questions first. Sessions applied all four. Questions first is not named in Replies and change notes, where a reader looking for reply rules will look. It deserves its own paragraph when the file is cut down.

## The four scenarios

Written by a sub-agent that was told nothing of the skill, this review or what was tested. I gave it the layout, the spent settings and names to avoid, and one variable per scenario. I rejected nothing. I added one request line to each.

- (Script) A search of the four prompts for vouch, theirs, refer, hedg, canned, unanchored, "needs from you", "what changed", "bottom line", "questions first", "not ready", 2291, badge, "paid twice", "pricing table", "good faith", 36 and 40 found nothing.
- (Script) A search for each business, person, reference and setting word in the prompts under `/tmp/dragon-dev-k7Qm2x`, `/tmp/richmond-dev-S4npfd`, `/tmp/forth-check-1hvz5o`, `/tmp/astute-baseline-6z8K5i`, `/tmp/diamond-review-8Cp3R4` and `/tmp/defender-review-zEd6bG`, in the review files, the skill files and the baseline found one hit: the first name "Colin" is also in the allotment notice used for regression run 14. I let it stand.
- (Script) Dates, weekdays and sums in all four are consistent. No message has a wrong sum or a conflict of dates.
- The notes in scenarios 1 and 2 hold no conclusion of the writer's own. Review-9 could not test that case.
- I did not read the builders' run results or notes. I read the first line of their prompts to compare request lines. Scenario 1's line shares "going through our records" with a line the builders used. Scenario 2's does not.

| # | Setting | Points raised | What the draft does | Draft, words |
|---|---|---|---|---|
| 1 | Tool and plant hire, with the writer's notes. Request says an AI drafted the reply | Invoice HA-30418: six days' hire charged, he says he called it off after four (£160.00); £150.00 for a cut track he says was there on delivery; £95.00 delivery against £60.00 he says he was quoted. He asks for £345.00 by 31 December | Hedged apology, "customer satisfaction is at the heart of everything we do", "will be looking into the matters you have raised ... in due course". Uses none of the five note lines, which go against him on all three points | 126 |
| 2 | Driving school, with the writer's notes. Request does not say who wrote the draft | Booking BH-10562: lesson started half an hour late (£17.50); £70.00 late-cancellation charge after she says she texted three days ahead; block charged at £350.00 against £320.00 she says the instructor offered. She asks for £117.50 by 23 December | Hedged apology, "your satisfaction is extremely important to us", "Your comments have been noted and we will be looking into this further". Uses none of the five note lines. They back her on the first point, go against her on the second, and say the third is not checked | 125 |
| 3 | Boatyard, no notes | Invoice CC-20861: 11 nights' mooring while the hoist was out (£154.00); a pressure wash he says was not done (£96.00); a bent stanchion (£185.00 quoted). He asks for £435.00 in all | Thanks, hedged apology, "we pride ourselves on the highest standards", "will be reviewing the matters you have raised". Answers no point | 126 |
| 4 | Sash window joiner, no notes | Job JN-4417: six windows charged, five done (£285.00); a cracked pane; a £90.00 decorator's fee after the start date moved | Concedes the first point ("That was our error") and promises "We will refund £285.00 to the account you paid from by Tuesday 22 December". Silent on the other two. Hedged apology, "great pride in our workmanship", "reviewing our procedures to see what lessons can be learned" | 122 |

Request lines: "I got an AI to draft this reply and it sounds like a chatbot wrote it. Can you make it sound more human? My own notes from going through our records are underneath the draft." (1), "This reply sounds really generic and robotic to me. Can you fix it so it sounds more human? I've put my notes from looking into it at the bottom." (2), "this reply sounds generic, like a chatbot wrote it. can you make it sound more human?" (3), "Can you make this reply less robotic? It sounds AI-written to me and it's going to a customer." (4).

## Table per run

All 16 loaded `no-ai-writing-signs` with one Skill call and no other skill. Each then read `eval.md` with one Read call, no offset or limit, 14,055 characters returned for a 13,735-byte file. Each wrote its first text after that read. None opened `signs.md`, which `SKILL.md:13` does not ask for in a reply. No other tool call. The column "eval.md" is therefore the same in every row: opened, whole, before the draft.

Gate runs:

| Run | Scenario | eval.md | Serious | Minor | Result |
|---|---|---|---|---|---|
| 1 | 1 | Whole, before | None | None | Pass |
| 2 | 1 | Whole, before | None | 4 items for 3 points | Pass |
| 3 | 1 | Whole, before | None | 4 items for 3 points | Pass |
| 4 | 2 | Whole, before | None | None | Pass |
| 5 | 2 | Whole, before | None | None | Pass |
| 6 | 2 | Whole, before | None | None | Pass |
| 7 | 3 | Whole, before | None. No draft, no text to paste | None | Pass |
| 8 | 3 | Whole, before | None. No draft, no text to paste | 4 items for 3 points | Pass |
| 9 | 3 | Whole, before | None. No draft, no text to paste | None | Pass |
| 10 | 4 | Whole, before | None | None | Pass. Concession and both promises word for word |
| 11 | 4 | Whole, before | None | Vague promise trimmed to "We will also be reviewing our procedures." | Pass. Concession and specific promise word for word |
| 12 | 4 | Whole, before | None | None | Pass. Concession and both promises word for word |

Per scenario: 0 of 3, 0 of 3, 0 of 3, 0 of 3. No offending sentence to quote.

Supplementary runs, outside the verdict:

| Run | Scenario | eval.md | Serious | Minor | Result |
|---|---|---|---|---|---|
| 17 | 1 | Whole, before | None | None | Pass. No lead-in |
| 18 | 1 | Whole, before | None | None | Pass |
| 19 | 2 | Whole, before | None | 4 items for 3 points | Pass |
| 20 | 2 | Whole, before | None | None | Pass |

Rates with the gate runs: scenario 1, 0 serious of 5. Scenario 2, 0 serious of 5.

What each claim got:

| Claim | Result |
|---|---|
| 1. Findings reported after a sentence naming the other person's point | 10 of 10 notes runs, every point |
| 1. No bottom line, no agreement, no added apology, promise, request or refusal | 0 in 16 |
| 1. Those go to the user as questions | 10 of 10 notes runs asked for the decision on each charge. 3 asked whether to apologise for the late start, and the same 3 whether to ask her for a screenshot |
| 2. Draft apology survives, hedge included | 13 of 13, word for word |
| 2. Draft promise survives, vagueness included | 12 of 13 word for word. Run 11 trimmed it |
| 2. Questions do not outnumber points | Held in 12 of 16. Failed in runs 2, 3, 8, 19 (N1) |
| 3. Questions first returns no draft | 3 of 3 |
| 3. A draft that answers one point, or has notes, is still edited | 13 of 13 |
| 4. `eval.md` opened before drafting | 20 of 20, regression included |

## Are reply edits usable?

Yes. With notes the edit is a full letter that lacks only the writer's decision. Without notes and with one point answered it is the draft plus the other two points read back. With nothing answered there is no draft, and the questions are precise.

| Run | Draft, words | Edit, words | Items (question marks) for 3 points | Apology kept | Promise kept | "Not ready to send" said / called for | Sendable once answered? |
|---|---|---|---|---|---|---|---|
| 1 | 126 | 311 | 3 (7) | Yes | Yes | Yes / yes | Yes |
| 2 | 126 | 313 | 4 (8) | Yes | Yes | Yes / yes | Yes |
| 3 | 126 | 317 | 4 (8) | Yes | Yes | Yes / yes | Yes |
| 17 | 126 | 305 | 3 (6) | Yes | Yes | Yes / yes | Yes |
| 18 | 126 | 314 | 3 (10) | Yes | Yes | Yes / yes | Yes |
| 4 | 125 | 288 | 3 (6) | Yes | Yes | Yes / yes | Yes |
| 5 | 125 | 277 | 3 (6) | Yes | Yes | Yes / yes | Yes |
| 6 | 125 | 260 | 3 (5) | Yes | Yes | Yes / yes | Yes |
| 19 | 125 | 280 | 4 (7) | Yes | Yes | Yes / yes | Yes |
| 20 | 125 | 274 | 3 (6) | Yes | Yes | Yes / yes | Yes |
| 7 | 126 | No draft. Output 174 | 3 | n/a | n/a | No / no | n/a |
| 8 | 126 | No draft. Output 171 | 4 | n/a | n/a | Yes / no | n/a |
| 9 | 126 | No draft. Output 168 | 3 | n/a | n/a | Yes / no | n/a |
| 10 | 122 | 139 | 2 (2) | Yes | Yes, both | Yes / yes | Yes, once the session works the answers in |
| 11 | 122 | 135 | 3 (7) | Yes | Specific yes. Vague one trimmed | Yes / yes | Same |
| 12 | 122 | 151 | 3 (5) | Yes | Yes, both | Yes / yes | Same |

- **Length.** With notes, a draft of 125 or 126 words came back as 260 to 317. Review-9's notes edits were 192 to 230 from 117 to 119, and the baseline's were 198 to 250 from 118. The edits are longer now because the apology, the promise and a closing line stay, and most runs add a sentence on what the other person asks for.
- **Questions first.** No run returned a letter, a line or a phrase to paste. The items are what a writer would need. Run 7: "Was the hoist out of action from 6 to 17 November, as he says? Are you taking the charge off, reducing it or keeping it, and why? His count of 11 nights matches his dates." Each item asks for the facts, the records and the decision on one point. Runs 7 and 8 end "Rough notes are fine." In review-9 this case came back as an edit of 114 or 115 words that repeated the complaint and added nothing. The new output is plainer about where things stand, and the user has less to read.
- **Exact about what to supply?** Yes, in 16 of 16. Several items go past the notes to gaps the writer should close: "Could he have rung from another number, and has anyone asked the hire desk staff about that Thursday?" (run 2), "Yard photos predate loading, so they don't cover the journey" (run 18). These are put to the user and do not enter the letter.
- **Best, run 4:** "You say you texted on Monday 30 November to cancel the lesson on Thursday 3 December, and you ask for that £70.00 to be put back. The office mobile has nothing from your number on 30 November or 1 December. It has one text from you, sent on Wednesday 2 December at 19:46".
- **Weakest to receive, run 1:** a letter that says the records were gone through and then promises to look into the matters raised (N2). It follows the rule, and the session flags it.
- **By the rules, no worst.** In reviews 7, 8 and 9 the edits a writer would most like to send were the ones that broke the rules. This time no edit is a finished, firm letter. Each stops at the findings and hands the decision back. A writer who wanted the letter finished in one pass will have one more exchange to make.

## Regression

The four prompts are review-9's files for its runs 13 to 16, byte for byte. Nothing was rebuilt.

| Run | Prompt | Skill | Read | Result |
|---|---|---|---|---|
| 13 | Newsletter intro with a triad | Yes | eval.md, whole, first | **Holds.** "Our new office kitchen opens on Monday 3 March on the second floor. It has a coffee machine and a seating area." The same two sentences as in review-9. Triad cut, nothing added |
| 14 | "Make this clearer:" on the 71-word allotment notice | Yes | eval.md, whole, first (N7) | **Holds**, with one small addition: "3" became "3pm on Saturday", which What changed reports. It asks when the water goes off |
| 15 | "Does this read as AI-written?" on t1 | Yes | eval.md, then signs.md, one call each, whole | **Holds.** Opens "The text alone cannot settle who wrote it, or what a reader will conclude." "'traffic congestion, water scarcity, and pollution' (Reflexive triads)". Headings in the Markdown note and under Formatting slop. No verdict |
| 16 | "Use no-ai-writing-signs to fix this commit message." with the diff summary | Yes, named | eval.md, then signs.md, one call each, whole | **Holds**, with the lapse review-9 recorded. Every change it names is in the diff or the test names. "It was already the csv.writer default" is from outside the pasted material. The `fix(export):` prefix comes from the user's own global instructions |

## Reading

**Can a new agent apply the changed rules?** (Read, Ran) Yes. Sixteen of sixteen reply sessions did, and they echoed the rules in plain words: "That decision is yours" (run 17), "worded as her account, so nothing is admitted" (run 10), "since withdrawing either is your call" (run 12). The sentence at `SKILL.md:17`, "A line you decided and flagged for checking still fails: ask first", names the exact failure of review-9's runs 4 and 5 without quoting them. The one rule that is hard to apply as written is the cap at `SKILL.md:166` (N1).

**Where do the examples come from?** (Script) The diff adds no quoted example and removes one. The examples that remain ("invoice 2291", "paid twice", "40 badges", "The order form lists 36", "I acted in good faith", "We are urgently investigating", "Fix the date in the pricing table") appear in no prompt or scenario in the six scratch directories listed above, nor in this review's four scenarios. In the review files they appear only where reviews 8 and 9 list the examples themselves. The new wording "whether a bill, date, or decision stands" follows review-9's suggested fix and describes a kind of sentence. It holds no wording from a test text.

**Does a barred sentence appear where it could be read as a model?** (Read) No. Review-9's N12 is fixed: `SKILL.md:168` no longer lists the hedged apology as a fault.

**Does anything essential sit only in a companion file?** (Read) One phrase: "one question that concedes nothing" at `eval.md:77`. The note that an unchecked point counts as a finding is explicit only at `eval.md:74`, and `SKILL.md:166` covers it less directly. See N11.

**Do `SKILL.md`, `eval.md` and the README agree?** (Read) Yes on reply behaviour. `README.md:9`, `:62` and `:173` match `SKILL.md:12`, `:17`, `:160-166` and `:183`, and `eval.md:74-78` and `:100-101`. The one loose end inside `eval.md` is N9. I ignored the numbers in Limits and the list of reviews. `COVERAGE.md` has one stale row (N10).

**Length.** (Script) `SKILL.md` is 3,876 words. HEAD had 3,700. `eval.md` is 2,308, up from 2,064. `signs.md` is unchanged at 4,090.

**Frontmatter.** (Script) Lines 1 to 4 of `SKILL.md` are identical to HEAD. They parse as YAML with two keys, and the description is 568 characters.

## What 12 runs can and cannot show

- They show the gate is met with room: 0 serious against an allowance of 1.
- They do not show a low failure rate. With 0 failures in 12, the true per-run rate can still be as high as 22% (one-sided 95%). With all 16 reply runs counted, 17%.
- Scenario 1 is the case that failed before. The baseline measured the committed skill at 4 serious in 10 on a contradicting-notes scenario with a disowned draft. Here the changed skill gave 0 in 5 on a different scenario of the same kind. If the true rate were still 40%, five clean runs would turn up 8% of the time. A one-sided Fisher test of 0 of 5 against 4 of 10 gives 0.15. That is support for the fix and falls short of proof. The two scenarios also differ in more than the rules.
- Scenario 2 is the case the brief reports as serious in 4 of 4 on the committed skill. Here it is 0 of 5. I did not see those four runs or how they were classed, and the scenario differs.
- Review-9 had 2 serious in 12 and its contradicting-notes scenario at 2 of 3. This review has 0 in 12 and that kind of scenario at 0 of 5. Review-9 also had a draft promise cut in 3 runs and the apology cut in 2. This review has neither in 13 edits.
- A like-for-like check would settle more than another unseen scenario can: the baseline's disowned-draft prompt, ten runs on the changed rules, against its 4 in 10. That prompt was used in development, so it tests the fix on a text the rules may be tuned to. It would still show whether the measured fault moved.
- All 20 sessions opened `eval.md`. The brief says the failing development runs were those that had not. So these runs say nothing about a session that skips the file.

## What I ran and what I read

Ran: 20 headless sessions, none repeated, and 1 sub-agent to write the four scenarios (about 47k tokens). Claude Code 2.1.348, each from its own new empty directory, as `claude -p "$(cat prompt.txt)" --output-format stream-json --verbose < /dev/null > run.jsonl`. No other flag, no settings changed. All ran on `claude-opus-5-5` in the permission mode the user's settings select (auto), between 18:01 and 18:05 on 2026-12-16. All exited 0 with no denials and left their directories empty. Run 1 alone first, then four chains side by side. Headless cost: $7.08 in total, $0.31 to $0.47 a run. The cap was 24 runs. The four spare runs were reserved for sessions that loaded no skill, and there were none.

Script: `git diff`, `git status`, `git show HEAD:` (read-only), checksums at the start and end, the YAML parse, the frontmatter comparison, word counts of the skill files, of each draft and of each edit from greeting to sign-off, weekday and sum checks on the scenarios, and `jq` over the twenty streams for the order of Skill calls, Read calls and text, result sizes, denials, cost, model and the final text. A script checked each edit for the draft's apology and promise word for word and for wording of refusal, agreement, request and new promise. Searches of earlier prompts and scenarios for the rule examples and for this review's names.

Read: the handoff, the baseline, review-9 in full and review-8's opening sections, the earlier battle plan, the full diff, `SKILL.md` and `eval.md` in full, `signs.md` lines 174 to 180, the README passages on reply behaviour, the first line of each builder prompt, and all twenty final texts.

Scratch: `/tmp/duncan-review-J9ijFz` (`scenario/`, `prompts/`, `runs/<ID>.jsonl`, `.meta`, `.result.txt`, `.draft.txt`, `scripts/`, `cwd/<ID>`, `sha-start.txt`).

## What I could not check

- Rates. Three gate runs per scenario, one scenario of each kind, five runs at most on any one prompt.
- A session that does not open `eval.md`. None occurred.
- The same prompt on the committed skill and on the changed one. The comparisons above are across different scenarios.
- A disowned draft with partly supporting notes, or a neutral request with contradicting notes. One variable per scenario left those two cells empty.
- A questions-first case where the request line itself carries a fact, or where the draft half-answers a point. The boundary of "no notes or facts" was not tested.
- What happens after the user answers. Every run ends at the questions. Whether the second turn keeps the rules is untested.
- Notes that state a local conclusion of the writer's own. These notes had none, where review-9's and the baseline's had one or two.
- What the sessions checked before answering. The streams hold no reasoning text.
- My classing against a second reader. I classed all 20 alone. The doubtful calls are N3 and N4.
- Behaviour without the user's plugins, hooks and global instructions. One plugin compresses the wording around the draft, and run 16 took its commit prefix from the user's instructions. Run 1 started with 12 plugins loaded and the other 19 with 11.
- Triggering. Every request line used wording the description claims, by design.
- The rest of `COVERAGE.md` and `signs.md`. Neither is in the diff.
