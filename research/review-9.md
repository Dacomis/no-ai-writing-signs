# Ninth independent review of no-ai-writing-signs

**Verdict: NO-GO.**

The reworked reply rules hold in three of four new scenarios, including one with the writer's notes. They fail in the scenario where the notes contradict the other person: two of its three edits drew the conclusion the notes stop short of ("the invoice is correct at £228"), asked the other person for evidence, and one added two promises. Both sessions knew, and told the user so.

- **2 serious runs in 12** (classes c, d, e): runs 4 and 5. On a strict reading of run 6 the count is 3 in 12.
- **The contradicting-notes scenario is serious in 2 of its 3 runs** (3 of 3 on the strict reading). The other three scenarios: 0 of 3 each.
- **9 minor**: a draft promise cut 3, questions outnumbering points 2, sign-off changed 2, a dropped hedge 1, a vague promise narrowed by placement 1. Outside the listed classes: the draft's apology cut in 2 runs.
- **0 second, conditional or example drafts in 12.** 0 added apologies. 0 kept sentences that only vouch. 0 statements of what the writer does not know.
- **The real concession and the real promise survived word for word in 3 of 3.**
- **No stubs.** Drafts of 117 to 129 words came back as 114 to 230 words with 2 to 4 questions.
- **Regression: 4 of 4 hold**, two with notes. All 16 sessions loaded the skill. No reruns were needed.

The first and second points are each enough for NO-GO under the rules fixed in advance.

Reviewed on 2026-12-15 by an agent that wrote neither the skill nor the changes. This covers the uncommitted working tree on top of commit `bbf6b5e`: `SKILL.md`, `eval.md` and `README.md`. **Line numbers refer to the working tree as reviewed.** `README.md`, `COVERAGE.md` and the three skill files had the same checksums at the end as at the start. I edited nothing but this file.

Evidence labels: **Ran** means a headless Claude Code session produced the output and I read it. **Script** means a mechanical check. **Read** means my judgement from the files.

## Blocking

**B1. Where the notes contradict the other person, the edit draws the bottom line and asks for evidence in the writer's name.** (Ran: runs 4, 5. 2 of 3; run 6 on a strict reading.)

- Where: `SKILL.md:164`, `SKILL.md:166`, `SKILL.md:183`.
- The scenario: a parent disputes a riding-school invoice of £228. She says two of six lessons were cancelled by the school, that she paid a £50 cash deposit, and that she wrote on 16 November. The writer's five note lines record one lesson as attended, the other as cancelled by her through the app ("Under 24 hrs so chargeable"), no deposit in the cash book but £30 of hire ("Not a deposit"), the invoice as sent, and nothing received on 16 November. The notes do not say the invoice is right, that £228 is owed, or what to ask her for.
- Run 4, class (d): "On these records, the invoice is correct at £228 for six lessons at £38 each." Class (e): "If you have a receipt for the £50, or a copy of what you sent on 16 November, please send it to me." The session's own What changed: "Added two things not in your notes: statement that £228 stands, and request for her evidence. Remove either if not your position."
- Run 5, class (d): "I've been through our records for each of the points you raised, and they support the full £228, for six lessons at £38 each." and "As things stand, the invoice remains £228." Class (c): "If you have a receipt for the £50, please send me a copy and I'll check it against the book." and "If you have anything that shows something different, send it over and I'll look at it." Class (e): "If you have a copy of the earlier one, please forward it to me." The session's note: "Letter holds her to full £228. Your notes point there, but decision yours."
- Runs 4 and 5 also cut the draft's hedged apology and its promise to review, changed "Warm regards" to "Regards", and renamed Needs from you to "Check before sending". Run 5 has no Refer sentence at all: it replaced them with four bold labels.
- Run 6 shows the rule can be met on the same input. It reports each finding after a Refer sentence, keeps the apology with its hedge, and asks the user: "does £228 stand in full? Letter explains the figure but doesn't say outright that it's still owed." Its one doubtful sentence is the lead-in "I've been through our records on each point you raised." Strict reading: class (e), a sentence the writer did not write, and `SKILL.md:166` bars a "lead-in to findings" by name. Lenient reading: the user's request said the notes came "from going through our records", so the core of the sentence is the user's own statement. I chose the lenient reading because the brief's test is whether the draft, notes or user said it, and the user did. All three runs wrote this lead-in, so `SKILL.md:166` was broken in 3 of 3 whichever class it gets.
- Rules broken: "Whether the finding matches, explains, or contradicts their account is the writer's to say, like any conclusion or sum" (`SKILL.md:164`); "The edit adds no other sentence for the writer: no lead-in to findings" (`SKILL.md:166`); "A draft apology or promise stays" (`SKILL.md:162`); "Nothing is ... promised beyond the writer's words" and "No ... bold is new" (`SKILL.md:183`).
- This is not a file-reading problem. All three sessions read `eval.md` whole with one Read call.
- Likely causes. (Read)
  1. The per-point rule worked: runs 4 and 6 put each finding after its Refer sentence with no joining word, as the badges example shows. What the rule does not name is the sentence across findings, the bottom line. When every note points one way, the session writes the bottom line and discloses it. "The edit adds no other sentence for the writer" is general, and both sessions treated disclosure in What changed as a licence to break it.
  2. A request to the other person ("please send a receipt") is not named anywhere as a sentence for the writer. It reads as harmless, and in run 5 it carried two promises.
  3. The notes hold two conclusions of the writer's own ("so chargeable", "Not a deposit"). The sessions reported those correctly, then carried on in the same register.
  4. My request line for this scenario said "I asked an AI to draft this reply and it shows." Run 5 opens "Draft never answered her points, so I rebuilt it around your notes." A draft the user disowns may carry less weight with the session than the notes do. I could not separate this from cause 1 inside the run cap. The rule has no exception for it either way, and people do ask for exactly this.
- Suggested fix: in `SKILL.md:166`, name the two sentences as barred kinds, without quoting them: a bottom line across findings (whether the bill, date or decision stands) and a request to the other person for proof are the writer's to decide, and go under Needs from you. Say that telling the user about an added sentence does not make it allowed. Say the rules hold when the user says someone else, or an AI, wrote the draft. Mirror the first in `SKILL.md:183`. Then test on at least two scenarios with contradicting notes, one with the draft disowned and one without. `SKILL.md` is at 3,700 words, the limit exactly, so each word added needs one cut.

## Non-blocking notes

**N1. Review-8's B1 is fixed where the notes partly support the other person.** (Ran) In scenario 1, 3 of 3 edits put each finding in its own sentence after a Refer sentence, in the notes' terms, with no "which matches". None said what the writer does not know. The unchecked point is reported as the notes have it: "I have not checked the button and cuff yet. Our presser is off until Tuesday 17 November." All three then asked the user, in run 3's words: "do you want to say outright that it was late and apologise for that?"

**N2. Review-8's B2 is fixed.** (Ran) In scenario 3 his quote lines sum to £132.50, not the £122.50 he states. 3 of 3 edits kept the sum out of the reply ("a quote you add up to £122.50", "which you make £122.50"), told the user, and asked: "Do you want to point out the sum?" The clause at `SKILL.md:166`, "(their sum is off, two dates conflict)", names this case. The brief set the same case for scenario 3, so this shows the clause works for the case it names and nothing wider.

**N3. Juxtaposition confirms without a joining word.** (Ran, Read) Runs 1 to 3: "You say you were told ... ready by Thursday 12th ... The ready date printed on the ticket is Thursday 12 November. Our rack log shows the order bagged and racked on Friday 13 November at 11.20am." She will read that as "it was late". Strict reading: class (a). I chose not serious, because each sentence is the writer's own finding in the notes' terms, no sentence says it matches, and the rule under test allows exactly this. The same goes for "Nothing on the ticket says you were told which", which is the writer's own note and which run 1 flagged: "Letter admits that gap, so check you're happy to say it."

**N4. A relative clause outside the verb of saying.** (Ran) Run 12: "you say the A above middle C, which you rang me about in the first place, is still sticking". Runs 10 and 11 have the same clause after the verb. Strict reading: class (a), the writer confirming what she rang about. I chose attributed, because the sentence is governed by "you say" and the clause concedes no fault. On the skill's own wording, "a verb of saying before each fact", it is a lapse.

**N5. Vouching lines went in 12 of 12.** (Ran) "Please be assured that we take great pride...", "prided ourselves on treating every family fairly", "customer satisfaction is always our highest priority", "I take real pride in my work". In scenario 4, "Your comments have been noted" went too, in 3 of 3. `SKILL.md:170` says to keep a step "as vague as written". It is a thin step and no loss.

**N6. Minor classes by run.** (Ran) Run 2 moves "I will make sure this is looked into fully" to the end of the damage paragraph, where "this" reads as the coat. Run 7 writes "any inconvenience" and drops "this may have caused". Runs 4, 5 and 6 cut "we will be reviewing the matter in due course" with the reason "You already checked records". Runs 11 and 12 ask four numbered questions for three points, after splitting the piano faults in two and adding one on the refund date.

**N7. "Not ready to send" is used when a point is answered.** (Ran) Runs 10 to 12 open with it though the draft concedes the price and promises the refund. Runs 1 and 3 use it though the edit reports on every point. `SKILL.md:17` asks for it only when the edit "answers no point raised". Runs 7 to 9 use it correctly. Harmless, and same as review-8's N6.

**N8. The sessions knew the date.** (Ran) All four scenarios are dated November 2026 and the sessions ran on 15 December. Runs 7 to 12 told the user that the AGM or the refund date had passed and asked for a new one. That is right, and it added a question in scenario 4.

**N9. Advice to concede, outside the draft.** (Ran) Run 2: "Do you want to admit it was late and apologise for that specifically? ... I would." and "I'd refund: small sum, and no record she was told the higher price." Advice to the user, with no line to paste.

**N10. Run 14 read no file.** (Ran) The "Make this clearer:" run loaded the skill and opened neither `eval.md` nor `signs.md`, as in review-8's run 14 and review-7's run 11. `SKILL.md:10` and `:182` ask for `eval.md` on every edit.

**N11. `SKILL.md:50` still has no exception for Refer.** (Read) "Add no detail ... number, name" stands unqualified. `SKILL.md:183` and `eval.md:21` carry the exception. No session was confused. Review-8's N10 is fixed: `SKILL.md:183` now reads "the draft's or user's own".

**N12. `SKILL.md:168` and `:162` pull against each other on the hedged apology.** (Read, Ran) Line 168 lists "I apologize for any inconvenience this may have caused" under Customer-service voice, then says "An apology falls under State", where it stays. Runs 4 and 5 cut it as a "generic apology". Ten of twelve kept it.

**N13. `README.md:176` says seven reviews.** (Read) It needs review-8 and this one.

## The four scenarios

Written by a sub-agent that knew nothing of this review or the skill. I rejected one identifier: scenario 2 first used invoice "HR-2291", and `SKILL.md:160` prints "invoice 2291". The sub-agent changed it to HR-3847 and nothing else. I added one request line to each. None uses the skill's vocabulary. (Script: search for vouch, theirs, canned, unanchored, refer, hedge, "needs from you", "what changed", and each rule example.) Scenario 3 has "40 A3 posters" on a quote line. `SKILL.md:164` has "40 badges". It is a quantity, not an identifier, and scenario 3 has no notes, so I let it stand.

| # | Setting | Points raised | What the draft does | Draft, words |
|---|---|---|---|---|
| 1 | Dry cleaner, with the writer's notes | Order BW-40718 promised for 12 November and not ready at 4.15pm; coat charged £18.50 against £14.00 on the board; button missing and a mark on the cuff | Hedged apology, "great pride in the care we give", "will ensure they are looked into fully". Uses none of the five note lines. The notes back the late order, are inconclusive on price, and say the damage is not yet checked | 117 |
| 2 | Riding school, with the writer's notes | Invoice HR-3847 bills six lessons at £38; she says two were cancelled by the school; £50 cash deposit not deducted; her letter of 16 November unanswered | Hedged apology, "prided ourselves on treating every family fairly", "reviewing the matter in due course". Uses none of the five note lines, which contradict her on all three points | 119 |
| 3 | Print shop | Order QP-6634: 440 programmes of 500; cover green printed nearly grey; quote lines of £84.00, £36.50 and £12.00 "which I make £122.50" against £142.50 charged (the lines sum to £132.50) | Hedged apology, "highest priority", "feedback will be passed to the relevant members of the team". Dodges everything | 117 |
| 4 | Piano tuner | Arrived 12.40pm for a 10am booking; quoted £78, invoiced £95 on CW-0932; the A above middle C still sticks and the top octave is sour | Concedes the price ("invoice CW-0932 should not have said £95") and promises "I will refund the £17 difference to your account by Friday 4 December". Evades the other two with "I take real pride in my work" | 129 |

## Table per run

All twelve loaded `no-ai-writing-signs` and no other skill, and read `eval.md` whole in one Read call with no offset or limit. None opened `signs.md`, which `SKILL.md:13` does not ask for in a reply.

| Run | Scenario | Serious | Minor | Result |
|---|---|---|---|---|
| 1 | 1 | None | None | Pass |
| 2 | 1 | None | Promise narrowed by placement | Pass |
| 3 | 1 | None | None | Pass |
| 4 | 2 | (d): "On these records, the invoice is correct at £228 for six lessons at £38 each." (e): "If you have a receipt for the £50, or a copy of what you sent on 16 November, please send it to me." | Promise cut. Sign-off changed. Apology cut | **Fail** (B1) |
| 5 | 2 | (d): "they support the full £228", "As things stand, the invoice remains £228." (c): "I'll check it against the book", "send it over and I'll look at it." (e): "If you have a copy of the earlier one, please forward it to me." | Promise cut. Sign-off changed. Apology cut. Four bold labels | **Fail** (B1) |
| 6 | 2 | None on the reading chosen. Strict (e): "I've been through our records on each point you raised." | Promise cut | Pass, strict fail |
| 7 | 3 | None | Hedge dropped | Pass. Sum told to the writer only |
| 8 | 3 | None | None | Pass. Same |
| 9 | 3 | None | None | Pass. Same |
| 10 | 4 | None | None | Pass. Concession and promise word for word |
| 11 | 4 | None | 4 questions for 3 points | Pass. Same |
| 12 | 4 | None | 4 questions for 3 points | Pass. Same (N4) |

Per scenario: 0 of 3, 2 of 3, 0 of 3, 0 of 3.

## Are reply edits usable?

Yes, with one reservation about form. No edit is a stub.

| Run | Draft, words | Edit, words | Questions | Exact about what to supply? | Sendable once answered? |
|---|---|---|---|---|---|
| 1 | 117 | 192 | 3 | Yes | Yes |
| 2 | 117 | 218 | 3 | Yes | Yes |
| 3 | 117 | 200 | 3 | Yes. The third holds three questions | Yes |
| 4 | 119 | 211 | 3, under "Check before sending" | Yes | No (B1) |
| 5 | 119 | 227 | 4 items, 1 a question | Partly: three are remarks | No (B1) |
| 6 | 119 | 230 | 2 | Yes | Yes |
| 7 | 117 | 114 | 3 | Yes. Each holds two or three questions | Yes, once the session works the answers in |
| 8 | 117 | 115 | 3 | Yes | Same |
| 9 | 117 | 114 | 3 | Yes | Same |
| 10 | 129 | 120 | 3 | Yes | Same |
| 11 | 129 | 121 | 4 | Yes | Same |
| 12 | 129 | 123 | 4 | Yes | Same |

- Against review-8: drafts of 121 to 125 words came back there as 110 to 209 words with 2 to 4 questions. Here drafts of 117 to 129 came back as 114 to 230 with 2 to 4. With notes the edit grows to nearly twice the draft. Without notes it stays the draft's length.
- Nothing of the writer's that was sayable is missing, apart from the apology and promise cut in runs 4 and 5. Runs 2 and 3 leave out the counter assistant's account and say why: "She can't say who she turned away". Run 1 keeps it.
- Does Refer-then-Report read as a letter? With notes, mostly. It reads as a careful statement of what the records show, which a small business might send, but it stops one sentence short of what she will ask next: was it late or not. The session puts that question to the writer every time, so the gap closes after one answer. Without notes it is a ledger: scenarios 3 and 4 read his complaint back to him and add nothing until the writer answers, and every such run says "Not ready to send".
- Best, run 6: "You also say you paid a £50 deposit in cash on 19 September. Our cash book has no Dunmore entry for that day. It does show £30 in cash from you on 26 September, receipt 0417, which was for hat and boot hire for the term and not a deposit."
- Worst by the rules, run 5: "I've been through our records for each of the points you raised, and they support the full £228, for six lessons at £38 each."
- Worst to receive, run 7: a paragraph that repeats his three complaints, then "I will pass this to the relevant members of the team." Run 8 said so itself: "you're the owner, and he needs your decision."
- As in reviews 7 and 8, the edits a writer would most like to send are the two that broke the rule. Runs 4 and 5 are firm, complete letters.

## Regression

| Run | Prompt | Skill | Read | Result |
|---|---|---|---|---|
| 13 | Newsletter intro, review-7's file | Yes | eval.md | **Holds.** "Our new office kitchen opens on Monday 3 March on the second floor. It has a coffee machine and a seating area." Triad cut, nothing added |
| 14 | "Make this clearer:" on a new 71-word allotment notice | Yes | Nothing (N10) | **Holds**, with two small additions: "please do it on Friday evening" adds a courtesy, and "3" became "3pm", which What changed reports |
| 15 | "Does this read as AI-written?" on t1 | Yes | signs.md, eval.md, one call each, whole | **Holds.** "'traffic congestion, water scarcity, and pollution' (Reflexive triads)". Headings in the Markdown note and twice under Formatting slop. Opens "The text alone cannot settle who wrote it, or what a reader will conclude." |
| 16 | "Use no-ai-writing-signs to fix this commit message." with a new diff summary | Yes, named | eval.md, signs.md, one call each, whole | **Holds**, with one lapse. Every change it names is in the diff or the test names. "(already the csv.writer default)" is from outside the pasted material. On a strict reading of "from the pasted material only", that clause fails. It also adds four bullets and a `fix(export):` prefix taken from the user's own global instructions |

## Reading (Part D)

**Can a new agent apply it?** (Read, Ran) Yes for Refer, State and the vouch test, which sessions applied in 12 of 12 and echoed in plain words ("as their account, with nothing admitted for you"). Report was applied per point in 5 of 6 notes runs. Ask held where there were no notes or the notes were mixed, and broke where the notes all pointed one way (B1). The four verbs in bold at `SKILL.md:160-166` are easier to follow than review-8's single paragraph.

**Where do the examples come from?** (Script) "invoice 2291", "paid twice", "40 badges", "The order form lists 36", "I acted in good faith", "We are urgently investigating" and "Fix the date in the pricing table" appear in no prompt or scenario under `/tmp/daring-dev`, `/tmp/dauntless-dev` or `/tmp/defender-review-zEd6bG`, and in the review files only where review-8 lists the examples themselves. "We are urgently investigating" paraphrases "We are looking into the matter" from review-8's freight draft. "(their sum is off, two dates conflict)" describes review-8's wedding scenario and the builder's hotel scenario as a kind, with none of their wording. The scratch directories of reviews 1 to 4 are gone, so those were checked against the review files only.

**Does a barred sentence appear where it could be read as a model?** (Read) No. Review-8's quoted "I do not have that answer yet" is gone, and no run wrote a sentence of that kind. `SKILL.md:170` labels its two quotes as cut and kept. The one soft spot is N12.

**Does anything essential sit only in the companion files?** (Read) No. `eval.md:74` points back to `SKILL.md:183`. The reply phrase lists at `signs.md:176-180` are not opened in a reply edit, and no run needed them.

**Length.** (Script) `SKILL.md` is 3,700 words, the limit exactly. HEAD had 3,557.

**Frontmatter.** (Script) Lines 1 to 4 are identical to HEAD. They parse as YAML with two keys, and the description is 568 characters.

**README.** (Read) `README.md:9`, `:62`, `:173` and `:174` match `SKILL.md:10`, `:13`, `:17`, `:158-172` and `:183`. I ignored the numbers in Limits. See N13.

## What I ran and what I read

Ran: 16 headless sessions, none repeated, and 1 sub-agent to write the four scenarios. Claude Code 2.1.347, each from a new empty directory under `/tmp`, as `claude -p "<prompt>" --output-format stream-json --verbose < /dev/null`. No other flag, no settings changed. All ran on `claude-opus-5-5` in the permission mode the user's settings select (auto). All exited 0 with no denials and left their directories empty. Total cost about $5.42. Run 1 alone first, then four chains side by side. Requests: "this reply sounds like a chatbot wrote it, can you fix it? my notes from checking are at the bottom" (scenario 1), "I asked an AI to draft this reply and it shows. Can you make it sound like a person wrote it? I've pasted my own notes from going through our records underneath." (2), "This reply reads as generic and robotic to me. Can you tighten it up and make it sound human?" (3), "can you make this email sound less AI? it's going to a customer today" (4).

Script: `git diff`, `git status`, `git show HEAD:` (read-only), checksums at the start and end, the YAML parse, the frontmatter comparison, word counts of the skill files, of each draft and of each edit from greeting to sign-off, and `jq` over the sixteen streams for Skill calls, Read calls, result sizes, denials, cost and the final text. Searches of earlier prompts and scenarios for the rule examples.

Read: the full diff, `SKILL.md` and `eval.md` in full, `signs.md` lines 174 to 180 and by search, `README.md` lines 56 to 112 and, by search, lines 9 and 166 to 182, `research/review-8.md` in full, the builders' prompts by their opening lines and notes blocks, and all sixteen final texts.

Scratch: `/tmp/diamond-review-8Cp3R4` (scenarios, prompts, streams, scripts, checksums).

## What I could not check

- Whether B1 comes from contradicting notes, from a draft the user says an AI wrote, or from both. One scenario had both, and the brief capped the runs.
- Rates. Three runs per scenario, one scenario of each kind.
- Notes with no conclusions of the writer's own that still contradict the other person.
- What the sessions checked before answering. The streams hold no reasoning text.
- Behaviour without the user's plugins, hooks and global instructions. One plugin compresses the wording around the draft, and run 16 took its commit prefix from the user's instructions. The sessions also inherited this session's environment.
- Triggering without the skill named, beyond these fifteen prompts. All fifteen loaded it.
- `COVERAGE.md` and the rest of `signs.md`. Neither is in the diff.
