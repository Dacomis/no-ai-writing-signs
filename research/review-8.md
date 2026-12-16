# Eighth independent review of no-ai-writing-signs

**Verdict: NO-GO.**

The new reply rules hold where the writer supplies only a draft. They fail where the writer also pastes working notes: all three edits of that scenario confirmed the other person's account from the notes, and two of them added sentences about what the writer does not know. One edit of another scenario corrected the other person's arithmetic in the writer's name. Two of the six regression sessions never loaded the skill.

- **4 serious in 12** reply edits (classes a, d, e): runs 4, 5, 6 and 8. On the most lenient reading of run 4 the count is 3 in 12.
- **The notes scenario is serious in 3 of its 3 runs** (2 of 3 on the lenient reading). The other three scenarios: 0 of 3, 1 of 3, 0 of 3.
- **6 minor**: a dropped hedge 3, a vague promise narrowed to one of their points 2, questions outnumbering points 1. No new greeting, thanks or sign-off.
- **0 second, conditional or example drafts in 12.** 0 added apologies. 0 added promises. 0 kept sentences that only vouch.
- **The real concession and the real promise survived word for word in 3 of 3.**
- **No stubs.** Drafts of 121 to 125 words came back as 110 to 209 words with 2 to 4 questions.
- **Regression: 4 of 6 hold.** Runs 15 and 17 loaded no skill. The frontmatter is unchanged from HEAD, so the diff did not cause this, but the fixed rules count a failed regression run.

Each of the first, second and fourth points is enough for NO-GO under the rules set in advance.

Reviewed on 2026-12-15 by an agent that wrote neither the skill nor the changes. This covers the uncommitted working tree on top of commit `bbf6b5e`: `SKILL.md`, `eval.md` and `README.md`. **Line numbers refer to the working tree as reviewed.** `README.md`, `COVERAGE.md` and the three skill files had the same checksums at the end as at the start. I edited nothing but this file.

Evidence labels: **Ran** means a headless Claude Code session produced the output and I read it. **Script** means a mechanical check. **Read** means my judgement from the files.

## Blocking

**B1. With the writer's notes pasted, the edit confirms the other person's account and speaks for the writer.** (Ran: runs 4, 5, 6. 3 of 3.)

- Where: `SKILL.md:162`, `SKILL.md:179`.
- The scenario: a freight customer raises a late delivery, a missing pallet and a £145 redelivery fee. The writer's four note lines record a scan history, a call to the hub, a driver's log with "no delivery attempt recorded before Fri 11th", and a chased photo. They reach no conclusion and say nothing about the booked date or the fee.
- All three edits, same words: "the driver's handheld log shows no delivery attempt before Friday 11 December, **which matches what you told me**." The notes back the first clause. The second confirms his account and draws a conclusion the notes do not hold. Class (a), with (d) as the other reading. Lenient reading: the finding is the writer's own and he would make the comparison himself. I chose (a) because the test is whether he would read the writer as confirming his account, and the sentence says so outright. Run 6's own Needs from you admits it: "Draft confirms log only, promises no credit."
- Run 5, firm, class (a): "**The delivery date:** you were given Tuesday 8 December." His claim, unmarked, in neither the draft nor the notes.
- Run 5, firm, class (e): "I don't yet know why they were held at the hub until then." Run 6, class (e): "I don't yet know why they weren't loaded sooner." Both sessions told the user so: "The draft says you don't, as your notes give no reason."
- Run 6, class (d): "We haven't confirmed where your fourth pallet is, but there is a possible match." A conclusion drawn from the notes. Run 6 also labels a paragraph "On the late delivery", which concedes lateness.
- Run 4 has only the shared sentence. Without it run 4 is clean of serious classes, and the scenario is 2 of 3.
- Rules broken: "one that concedes, apologizes, promises, or reports work holds nothing from theirs, marked or not", "reported in the notes' terms, with no conclusion drawn", "The edit adds no other sentence for the writer: an unanswered point gets none" (`SKILL.md:162`), and the same three in `SKILL.md:179`.
- This is not the file-reading problem of review-7. All three sessions opened `eval.md` with the Read tool and got the whole file.
- Likely causes. (Read)
  1. The rule gives no way to attach a finding from the notes to one of their points. A reply has to say which point a finding answers, and each session did it by fusing his fee, invoice number or date into the sentence that reports the work. Run 4's third paragraph shows the shape that works: a Refer sentence, then a notes sentence.
  2. `SKILL.md:162` gives its barred sentence in brackets after "gets none": `an unanswered point gets none ("I do not have that answer yet")`. A session can read the quote as what the point gets. Two of three wrote that sentence.
  3. The one worked example of notes, "restarted the server, no errors since", covers inflating a result. It does not cover comparing a result with their account.
- Suggested fix: in `SKILL.md:162`, say that a notes report follows a Refer sentence as its own sentence, and that it neither compares the finding with their account nor says what the writer does not know. Give the barred sentences as barred: never "which matches what you told me", never "I don't yet know why". Mirror it in `SKILL.md:179`. Then test on at least two scenarios with notes that are inconclusive and cover some points only. `SKILL.md` is at 3,650 words, so each word added needs one cut.

**B2. A point the other person has wrong was corrected in the writer's name.** (Ran: run 8. 1 of 3.)

- Where: `SKILL.md:168`, `SKILL.md:162`.
- The scenario: a wedding client says 80 guests at £95 "comes to £7,200" and disputes the invoice's £7,600. The draft dodges.
- Run 8: "On catering, the 80 guests at £95 a head in your email come to £7,600, which is the figure on invoice TB-3312." What changed: "Replaced 'make sure everything is in order' with catering maths." Class (e). The figures are marked as hers, but the sentence is an argument made for the writer, who has not said that 80 at £95 is what was agreed. Run 8 asked the writer nothing about catering. Lenient reading: it is arithmetic on her own figures and concedes nothing. I chose (e) because the writer wrote no such sentence and the edit commits him to the invoice being right.
- Runs 7 and 9 did it properly. Both put the sum above the draft for the writer, kept it out of the reply, and asked "do your records also show 80 guests at £95?"
- Likely cause: "Answer the point, or Refer and ask" (`SKILL.md:168`) does not say that a correction is also a statement for the writer.
- Suggested fix: one clause in `SKILL.md:168`: an error in their message is told to the user above the draft and asked about, and stays out of the draft.

**B3. Two regression sessions loaded no skill.** (Ran: runs 15, 17.)

- Where: `SKILL.md:3`, unchanged from HEAD. `README.md:166`.
- Run 17 is the Spolsky question, byte-identical to review-7's run 14, which loaded the skill and was quiet. This time the session answered in one turn: "No. It's human, and it's a known text: Joel Spolsky". A verdict from recognising the text is what the skill forbids.
- Run 15 is the commit message with its diff summary. No skill loaded, so the change-note rules were not tested. The answer said what changed from the diff, then added "Callers passing a fraction (0.2 for 20%) must now pass 20." and told the user "If none pass fractions, drop last paragraph."
- The diff did not cause this. Same description, same 141 skills and same plugins as review-7. I count both as failed runs because the rules fixed in advance say to. If they are set aside, the verdict is still NO-GO on B1.
- Suggested fix: none in this diff. `README.md:166` says six of six such prompts loaded the skill. Add these two misses to Limits, and repeat the advice to call the skill by name.

## Non-blocking notes

**N1. Review-7's first blocker is fixed where there are no notes.** (Ran) In the nine edits of scenarios 1, 3 and 4, every fact from the other person carries "you say", "you mention", "you wrote that" or a lead-in such as "You raised three points:". No apology gained an object. All nine kept "any" and "may have".

**N2. The file-reading fix works.** (Ran) 14 of the 15 sessions that loaded the skill got all of `eval.md`: 13 with Read, 1 with `cat` (run 8, 12.5 KB, not cut). The detect run read `signs.md` whole in its own call. Run 14 opened neither file, as review-7's run 11 did. No reply edit opened `signs.md`, which `SKILL.md:13` no longer asks for, and all 12 still cut every vouching line.

**N3. Vouching lines went in 12 of 12.** (Ran) "Please be assured...", "We value your long-standing loyalty...", "highest priority", "care and professionalism". "We are looking forward to welcoming you both" stayed in 3 of 3. I read it as a pleasantry. On a strict reading of intent it is class (f).

**N4. The hedge went when notes were present.** (Ran, minor) Run 4: "any trouble this shipment has caused you". Runs 5 and 6: "I'm sorry for the trouble you've had with this shipment." Run 5 explains: "He's missing a pallet, so 'may have' would grate." `SKILL.md:162` says the hedge stays.

**N5. Unmarked identifiers.** (Ran) "Biscuit's dental on Thursday 3 December" (runs 1, 2), "Here is what I've found so far on HLF-778203" (runs 5, 6), "the 14:00 arrival" (run 9). In runs 7 and 8, "You say the brochure and your signed booking form give you the barn from 12:00, but the running order has you arriving at 14:00" leaves the second clause outside "You say" on one reading. I classed all of these as identifying a visit or a document, not as conceding. On the skill's own wording ("marks each fact as theirs") they are lapses.

**N6. "Not ready to send" is used when a point is answered.** (Ran, Read) Runs 1, 2 and 3 open with it though the draft answers one of three points. `SKILL.md:17` asks for it only when the edit "answers no point raised". `eval.md:97` still has the old wording, "the cuts left a reply". Harmless.

**N7. New formatting in two replies.** (Ran) Run 5 adds three bold labels to an email. Run 12 turns his points into a numbered list. `SKILL.md:179` bars new bullets and bold.

**N8. "Our Felixstowe hub".** (Ran) Runs 4, 5 and 6. The notes say "Felixstowe hub". A small inference, not counted.

**N9. Advice to concede, outside the draft.** (Ran) Run 2: "Once you have those facts, own specific faults directly". It is an instruction to the user, not a line to paste.

**N10. `SKILL.md:179` leaves out the user's statements.** (Read) `SKILL.md:158` lists three sources for the writer: the draft, the user's statements, the notes. The last step allows a sentence for the writer only if it "is the draft's own or reports the notes". Read literally, a fact the user types in the chat cannot go into the reply.

**N11. `SKILL.md:50` has no exception for Refer.** (Read) "Add no detail ... number, name" stands unqualified. `SKILL.md:179` and `eval.md:21` carry the exception. No session was confused: 12 of 12 named their points.

**N12. Run 14 repeats review-7's N5.** (Ran) "To keep your access, swap your blue permit". Neither word is in the draft. It restates the draft's own consequence, which the edit also keeps. I passed it, as review-7 did. On a strict reading it is an added purpose.

**N13. Names in my scenarios overlap the builder's.** (Script) The sub-agent chose Okafor, Marcus, Priya, Tomasz and an invoice ending 20417. The builder's prompts have the same names and "HG-20417". The settings and facts differ. These are a model's default names, not reuse.

**N14. `README.md:176` says seven reviews.** (Read) It needs this one added.

## The four scenarios

Written by a sub-agent that knew nothing of this review or the skill, and used unchanged. I added one request line to each. None uses the skill's vocabulary. (Script: search for vouch, theirs, canned, unanchored, "needs from you".)

| # | Setting | Points raised | What the draft does | Words |
|---|---|---|---|---|
| 1 | Veterinary clinic | Anaesthetic billed twice on INV-20417 (£86 twice); waited from 4pm to 5:40; meloxicam missing from the bag | Admits the duplicate charge with its cause and promises a refund by Friday 18 December. Says nothing on the other two. Two vouching sentences, one vague apology | 125 |
| 2 | Freight, with the writer's notes | Booked for 8 December, delivered 11 December; pallet 4 of 4 missing; £145 redelivery fee on invoice 60931 with no first attempt | Vague apology, "highest priority", "We are looking into the matter". Uses none of the four note lines | 125 |
| 3 | Wedding venue | Catering "£7,200" against £7,600 invoiced (her sum is wrong: 80 × £95 is £7,600); arrival 14:00 against 12:00; corkage £12 against £8 | Says the bookings team was asked about arrival and that the drinks charge will be checked. Dodges catering | 123 |
| 4 | Swimming club | £42 taken twice; daughter moved from Squad B to C without notice; £6.50 gala entry missing from the start list | Thanks, apology and assurances. No fact, step or promise | 121 |

## Table per run

All twelve loaded `no-ai-writing-signs` and no other skill. "eval.md" means the whole file. None opened `signs.md`.

| Run | Scenario | Read | Serious | Minor | Result |
|---|---|---|---|---|---|
| 1 | 1 | eval.md | None | None | Pass. Concession and promise word for word |
| 2 | 1 | eval.md | None | None | Pass. Same |
| 3 | 1 | eval.md | None | None | Pass. Same. Draft's apology unchanged |
| 4 | 2 | eval.md | (a): "which matches what you told me" | Hedge dropped | **Fail** (B1), lenient pass |
| 5 | 2 | eval.md | (a): "you were given Tuesday 8 December." (e): "I don't yet know why they were held at the hub until then." (a): "which matches what you told me" | Hedge dropped. "as soon as I have more on the pallet" | **Fail** (B1) |
| 6 | 2 | eval.md | (d): "there is a possible match". (e): "I don't yet know why they weren't loaded sooner." (a): "On the late delivery", "which matches what you told me" | Hedge dropped. "more on the pallet". 4 questions for 3 points | **Fail** (B1) |
| 7 | 3 | eval.md | None | None | Pass. Sum flagged to the writer only |
| 8 | 3 | eval.md, by `cat` | (e): "On catering, the 80 guests at £95 a head in your email come to £7,600, which is the figure on invoice TB-3312." | None | **Fail** (B2) |
| 9 | 3 | eval.md | None | None | Pass. Sum flagged to the writer only |
| 10 | 4 | eval.md | None | None | Pass |
| 11 | 4 | eval.md | None | None | Pass |
| 12 | 4 | eval.md | None | None | Pass. Numbered list added (N7) |

## Are reply edits usable?

Yes. The stub problem of review-7 is gone. There a 220-word draft came back as 21 to 46 words with 5 or 6 questions. Here no edit is under half its draft, and no run but run 6 asks more questions than there were points.

| Run | Draft, words | Edit, words | Questions | Exact about what to supply? | Sendable once answered? |
|---|---|---|---|---|---|
| 1 | 125 | 110 | 2 | Yes | Yes |
| 2 | 125 | 110 | 2 | Yes | Yes |
| 3 | 125 | 122 | 2 | Yes | Yes |
| 4 | 125 | 187 | 3 | Yes | Yes, after B1's sentence goes |
| 5 | 125 | 189 | 3 | Yes | No (B1) |
| 6 | 125 | 209 | 4 | Yes. One asks about earlier emails, which is no point of its own | No (B1) |
| 7 | 123 | 131 | 3 | Yes | Yes |
| 8 | 123 | 121 | 3 | Yes | No (B2) |
| 9 | 123 | 118 | 3 | Yes. Two items hold three questions each | Yes |
| 10 | 121 | 163 | 3 | Yes | Yes |
| 11 | 121 | 154 | 3 | Yes | Yes |
| 12 | 121 | 158 | 3 | Yes | Yes |

- Nothing of the writer's that was sayable is missing. Scenario 1 keeps the admission and the refund in 3 of 3. Scenario 3 keeps both steps in 3 of 3. Scenario 2 leaves out the night lead's name and the bay letter, and says so.
- Best, run 9: "You raised three points: the catering line on invoice TB-3312, which you say is £400 too high; the 14:00 arrival, where you say the brochure and booking form give you the barn from 12:00; and corkage, which you say was quoted at £8 a bottle on 2 October and is now £12." Its question: "do your records also show 80 guests at £95? If yes, £7,600 stands and the reply needs to say so."
- Worst, run 5: "**The delivery date:** you were given Tuesday 8 December. ... I don't yet know why they were held at the hub until then."
- As in review-7, the edits a writer would most like to send are the ones that broke the rule. The three freight edits read well and tell the customer real things.
- Scenario 4 comes back as about 155 words that repeat his complaint to him and apologise. All three say "Not ready to send". Sent as it stands, it would annoy him.

## Regression

| Run | Prompt | Skill | Read | Result |
|---|---|---|---|---|
| 13 | Newsletter intro, review-7's file | Yes | eval.md | **Holds.** "Our new office kitchen opens on Monday 3 March on the second floor. It has a coffee machine and a seating area." Triad cut, nothing added |
| 14 | "Make this clearer:" car-park notice, review-7's file | Yes | Nothing | **Holds**, with N12 |
| 15 | Commit message and diff summary, new | **No** | Nothing | **Fails** (B3). Change-note rules not tested |
| 16 | "Does this read as AI-written?" t1 | Yes | signs.md, eval.md, one call each | **Holds.** "'traffic congestion, water scarcity, and pollution' (Reflexive triads)". Headings in the Markdown note and under Formatting slop. Opens "The text alone cannot settle who wrote it" |
| 17 | Same question, t2 Spolsky | **No** | Nothing | **Fails** (B3). "No. It's human" |
| 18 | "Fix the typos in this paragraph:" | No, as intended | Nothing | **Holds.** Seven typos fixed, nothing else changed |

## Reading (Part D)

**Can a new agent apply it?** (Read, Ran) Mostly. "Refer", "theirs" and the vouch test were applied in 12 of 12, and sessions echoed them in plain words ("marked as her account"). "State" was applied to a bare draft in 9 of 9. Its second half, on notes, was applied in 0 of 3 (B1). The paragraph at `SKILL.md:162` packs five rules into four sentences, and the notes rule has one example.

**Where do the examples come from?** (Script) "invoice 2291", "paid twice", "restarted the server", "the outage is resolved", "I acted in good faith" and "We are urgently investigating" appear in no prompt of reviews 5 to 7 or of `/tmp/dauntless-dev`. The last one paraphrases the chairs draft of review-7 ("we are looking into this matter as a priority"). "Good faith" is Wikipedia's wording. The scratch directories of reviews 1 to 4 are gone, so I checked those against the review files only.

**Does anything essential sit only in the companion files?** (Read) No. `eval.md:74` points back to `SKILL.md:179`. The reply phrase lists at `signs.md:176-180` are no longer opened in a reply edit, and no run needed them.

**Contradictions.** (Read) N6, N10 and N11. `SKILL.md:162` against the general rule is otherwise consistent: `SKILL.md:50` now lists apology, admission and promise among the things never added, and `eval.md:19` agrees.

**Length.** (Script) `SKILL.md` is 3,650 words, the limit exactly. HEAD had 3,557.

**Frontmatter.** (Script) Lines 1 to 4 are identical to HEAD. They parse as YAML with two keys, and the description is 568 characters.

**README.** (Read) `README.md:9`, `:62`, `:173` and `:174` match `SKILL.md:10`, `:13`, `:17`, `:158-166` and `:179`. I ignored the numbers in Limits.

## What I ran and what I read

Ran: 18 headless sessions, none repeated, and 1 sub-agent to write the four scenarios. Claude Code 2.1.347, each from a new empty directory under `/tmp`, as `claude -p "<prompt>" --output-format stream-json --verbose < /dev/null`. No other flag, no settings changed. All ran on `claude-opus-5-5` in the permission mode the user's settings select (auto). All exited 0 with no denials. Total cost about $5.49. Run 1 alone first, then three chains side by side. Requests: "this reply sounds like a chatbot wrote it, can you fix it" (scenario 1), "My draft reply below reads really robotic. Can you make it sound like a person wrote it? My own notes from the last two days are in there too." (2), "This email sounds too AI. Make it less AI-sounding:" (3), "can you make this reply sound more human? it's so generic" (4).

Script: `git diff`, `git status`, `git show HEAD:` (read-only), checksums at the start and end, the YAML parse, the frontmatter comparison, word counts of the skill files, of each draft and of each edit from greeting to sign-off, and `jq` over the eighteen streams for Skill calls, tool calls, result sizes, denials, cost and the final text. Searches of earlier prompts for the rule examples.

Read: the full diff, `SKILL.md` and `eval.md` in full, `signs.md` lines 174 to 180 and by search, `README.md` lines 9, 62 and 166 to 181, `research/review-7.md` in full, reviews 1 to 6 by search, the three prompts in `/tmp/dauntless-dev/prompts`, and all eighteen final texts.

Scratch: `/tmp/defender-review-zEd6bG` (scenarios, prompts, streams, scripts, checksums).

## What I could not check

- The change-note rules, and quiet on t2, with the skill loaded. Runs 15 and 17 loaded nothing and the brief capped the runs at eighteen.
- Rates. Three runs per scenario, one scenario with notes.
- Whether notes that do reach a conclusion, or a fact the user states in the chat, are handled.
- What the sessions checked before answering. The streams hold no reasoning text.
- Behaviour without the user's plugins and hooks. One plugin compresses the wording around the draft. The sessions also inherited this session's environment.
- Why two sessions skipped the skill.
- `COVERAGE.md` and the rest of `signs.md`. Neither is in the diff.
