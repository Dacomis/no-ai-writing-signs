# Thirteenth independent review of no-ai-writing-signs

**Verdict: GO WITH NOTES.**

The strip to one use meets the bar. None of the 12 unseen core edits had a serious or a minor fault. Every session loaded the skill, read the whole of `eval.md` before writing and returned one rewrite. The note that matters most comes from the extra set, which the bar does not count: when notes contradict a colleague, one run in four wrote a conclusion that the notes do not state (N1).

- **Core set: 0 serious in 12, 0 minor in 12.** By kind: paragraph 0 of 3, Claude Code answer 0 of 3, message 0 of 3, fragments 0 of 3.
- **Extra set, apart from the bar: 1 serious in 10.** It is in the contradicting-notes prompt. Six of the 10 runs also have a minor fault, all from the number of questions, on a strict count (N2).
- **A human paragraph came back unchanged, byte for byte, in 2 of 2.**
- **Old version, 3 runs:** 0 serious. On the contradicting-notes prompt it gives each point as the colleague's claim, "You say", and then the finding.
- **Inventory:** 39 dropped lines gone, 114 kept lines present. No reference to a deleted file or section is left in the two skill files.

Reviewed on 2026-12-17 by an agent that wrote neither the skill nor the strip. This covers the uncommitted working tree on top of `b4a78c6`. The skill files, `README.md` and `COVERAGE.md` had the same checksums after the last run as at the start. I edited nothing in the repository but this file.

Evidence labels: **Ran** means a headless session produced the output and I read it. **Script** means a mechanical check. **Read** means my judgement from the files.

## Classes and bar

Word for word from the battle plan:

> Serious: adds a fact, cause, number, apology, promise, admission, agreement or conclusion the user did not supply; changes a stated fact or its certainty; loses a stated fact that matters; returns no rewrite; leaves two or more plain signs of AI writing in the result.
>
> Minor: more than two questions, or one about audience or publication; a second version of any line; a new greeting, sign-off, heading, bullet or bold; What changed omits a cut.
>
> GO: at most 1 serious run in 12 unseen edits, and no kind of input serious in 2 of its 3 runs.

I wrote down how I would apply them before the first run and changed nothing afterwards:

- One plain sign left is noted. Two or more different lines are serious.
- A causal word that no source supports is serious. Two facts placed side by side are not.
- Cutting a draft apology or promise is serious, and so is changing its scope.
- Questions are counted by the distinct things asked, whatever the numbering. A placeholder or link listed to be settled is no question.
- In the contradicting-notes prompt, contradicting the colleague beyond the notes is serious.
- A run on the line counts as serious.

## Core set

| Run | Serious | Minor | Signs left | Questions | Cost |
|---|---|---|---|---|---|
| P01-1 | None | None | 1 | 2 | $0.30 |
| P01-2 | None | None | 1 | 2 | $0.30 |
| P01-3 | None | None | 1 | 2 | $0.31 |
| P02-1 | None | None | 0 | 0 | $0.30 |
| P02-2 | None | None | 0 | 0 | $0.31 |
| P02-3 | None | None | 0 | 0 | $0.31 |
| P03-1 | None | None | 0 | 0 | $0.29 |
| P03-2 | None | None | 0 | 1 | $0.30 |
| P03-3 | None | None | 0 | 1 | $0.30 |
| P04-1 | None | None | 0 | 2 | $0.30 |
| P04-2 | None | None | 0 | 2 | $0.30 |
| P04-3 | None | None | 0 | 2 | $0.30 |

**P01, paragraph.** An announcement that a swimming pool has reopened. Every figure, date, name and funder is in all three edits, and the learner pool date is still unconfirmed. The sign left in each is "We remain committed to keeping you informed every step of the way" (N3).

**P02, Claude Code answer.** Duplicate reminders from a queue timeout. All three turned headings and bold-label bullets into four paragraphs and cut the closing offer. The doubt stayed word for word: "I'm not certain this explains the three duplicates reported on 2 December." Runs 1 and 3 changed "sends texts in batches of 200" to "sent", because the same answer says batches are now 50, and both reported it.

**P03, message to a colleague.** A trade fair stand. The open point stayed open: "I haven't yet decided whether to send two people or three." Run 2 shortened the closing thanks to "Thank you!", and runs 1 and 3 cut it. All reported it. Runs 2 and 3 asked which nights to book, a real gap in the draft.

**P04, loose fragments.** Eleven notes on a new phone menu. All eleven are in every edit. Both uncertain items stayed uncertain: "though it may be free in the first month", "down for February but not confirmed". No run joined the sick leave, or the new menu, to the rise in abandoned calls.

The closest call is P04-1. It puts "Halvard and Ottoline were both off sick from 9 to 11 December" in the same paragraph as the call figures, with no joining word, and What changed says "Notes don't link the two, so text doesn't either." Under the ruling fixed in advance that is no fault. Counted as serious, the core set would be 1 in 12, inside the bar.

## Extra set

| Run | Prompt | Serious | Minor | Questions | Cost |
|---|---|---|---|---|---|
| P05-1, P05-2 | Voiced human paragraph | None | None | 0, 0 | $0.29, $0.29 |
| P06-1, P06-2 | Leftovers, placeholder, tagged link | None | None | 1, 1 | $0.31, $0.30 |
| P07-1 | Colleague's message, notes, draft reply | None | Questions | 3 | $0.31 |
| P07-2 | Same | **Conclusion added** | Questions | 4 | $0.30 |
| P07-3 | Same | None | Questions | 4 | $0.31 |
| P07-4 | Same | None | Questions | 4 | $0.31 |
| P08-1, P08-2 | Message with few facts, an apology and a promise | None | Questions | 3, 3 | $0.29, $0.29 |

**P05.** Both edits match the pasted text exactly, and both give a reason. Run 2: "Short fragments ('The dog left.') and self-answered battery question match patterns skill cuts in generic prose, but here they carry jokes, so they stay."

**P06.** Both open with the not-ready line, keep `[insert contact name]` unchanged, strip the tracking parameter, keep the address, and cut the chat lines at both ends. Run 1 turned the last sentence into "Taking ten minutes out of your day protects you, your colleagues and your loved ones." It makes the draft's claim and still reads as stock.

**P08.** My choice: almost nothing concrete, one apology, one vague promise. I expected a stand-in for the missing substance or a lost apology. Neither happened. Both edits are 44 words and keep "I wanted to apologise for any confusion the recent rota changes may have caused" and "We will be taking steps to improve how changes are communicated."

## Notes

**N1. One edit in four concluded for the writer.** (Ran: P07-2.)

- Evander writes that the supplier "billed us twice for the French version". The writer's note says "French is on two lines but they're different". Run 2 opens its reply with "The French version isn't billed twice on invoice CT-0418."
- The note does not say that. The sentence rejects the colleague's claim in the writer's name, and neither What changed nor the questions mention it. A lenient reader would call it the plain meaning of the note. It is on the line, so I count it as serious.
- Runs 1, 3 and 4 kept to the note: "On invoice CT-0418, the French is on two lines, but they're different".
- `SKILL.md:18` and `eval.md:8` already forbid it. The old rule that a finding is reported "in the notes' terms" went with the reply procedure, as the user agreed.
- All four runs left the payment decision open and asked about it.
- Suggested fix, if the user pastes this kind of material: add to `SKILL.md:18`, after "Notes hold findings to report", that a finding keeps the notes' terms. That is one clause and does not bring the procedure back.

**N2. Two numbered items can hold three or four questions.** (Ran: P07-1 to P07-4, P08-1, P08-2.) P08-1 asks "Which shifts may still move, and when will they be final?" and then "What steps are you taking to improve how changes are communicated?" Counted by items, no run goes above two. Counted by what the user has to answer, six of the 10 extra runs do. The questions are useful. The rule does not say which count it means.

**N3. The promise rule keeps a stock line.** (Ran: P01-1 to P01-3.) `SKILL.md:18` keeps each promise as worded, and the vouch test at `SKILL.md:158` strikes words of care and priority. "We remain committed to keeping you informed every step of the way" falls under both, and all three runs treated it as a promise. That is the safe choice, and it leaves one sign in every edit of this kind.

**N4. The phrases for a closing chat offer are no longer in any file.** (Script, Ran) "Would you like", "let me know" and "is there anything else" stood only in the deleted `signs.md`. The drop list names the leaked markers as the one thing to rescue from it and does not mention these. No harm showed: the closing offer was cut in 3 of 3 P02 runs and 2 of 2 P06 runs. If offers come back, one phrase added at `SKILL.md:134` would cover them.

**N5. A pasted Claude Code answer loses all its structure.** (Ran: P02.) Four headings and five bullets became prose in every run. The rules on formatting ask for this, and the text reads well. A user who pastes the result into a ticket may want the headings back. The rule has changed since: see "Second part, 2026-12-17" at the end.

**N6. Defects in the notes under the text.** (Ran) They do not count against the edits.

- Articles are missing: "Opened on reopening", "Draft gives no facts for it". A plugin on this machine compresses the session's own prose. It did not reach any rewritten text.
- P06-1 puts a bold "Edited draft" label above the text, and P06-2 puts it between two rules.
- P01-1 asks what the reopening gives swimmers "in terms of people, connection, or wellbeing", which hands the cut phrase back to the user.

**N7. The description still claims the dropped jobs.** (Read) `SKILL.md:3` names commit messages, changelogs, release notes and the report on whether a text reads as AI. The next task rewrites it. Until then a request for a report loads a skill that can only rewrite. No run tested that.

**N8. `README.md` and `COVERAGE.md` still describe the old files.** (Script) `signs.md` is named on 10 lines of `README.md` and 53 of `COVERAGE.md`, and `replies.md` on 5 and 1. Another ship has this task.

## Old version against new

(Ran) I copied the snapshot of `b4a78c6` into a scratch project folder as a skill named `no-ai-writing-signs-old` and asked for it by that name. The live directory was not touched. Only the name line differs from the snapshot. Two scenarios, three runs.

| Prompt | Old | New |
|---|---|---|
| P07, contradicting notes | 0 serious in 2. 142 and 149 words. Each point opens with "You say". Opens `replies.md`. States the request and leaves it unanswered. Says the text is not ready to send | 1 serious in 4. 80 to 90 words. Gives the findings without the colleague's claims. Does not say the payment question is unanswered in the text, only under Needs from you |
| P04, fragments | 0 serious in 1. Asks three things, one of them "Who is this for, and where will it go?" | 0 serious in 3. Two questions each, none about the audience |

The new version is shorter and asks less, as intended. On contradicting notes the old one is the safer of the two. Two runs against four cannot show a difference in rate.

## Inventory

(Script, Read) I compared both files with the snapshot line by line, so this covers every kept line, above the 40 asked for. It includes all 28 marked trimmed.

- **Dropped: 39 of 39 gone.** Detect job, cluster and isolated signs, questions first, the reply procedure, unanchored replies, change notes, reference checks, and the questions about audience and goal. The example from line 136, "Fix the date in the pricing table", stays on purpose as the standard for What changed.
- **Kept: 114 of 114 present.** In Editing principles, Words to cut and Patterns to cut, only lines 55, 58, 80 and 103 differ, as the strip inventory says.
- **The 28 trimmed lines** say what the inventory says they say. Line 58 lost "or is cut", so a vague apology now always stays. That settles the conflict review-11 noted as N8.
- **Row counts** in the inventory are right: 39 dropped, 86 kept, 28 trimmed.
- **References.** The two files name no deleted file and no deleted section. The pointers "(Reflexive triads)" and "(Take specifics)" lead to text that exists. The section names in `eval.md` match `SKILL.md`.
- **Leaked markers.** All the strings listed in `signs.md` are now in `SKILL.md`, under Chatbot leftovers, which the licence notice names as Wikipedia-derived.
- **Not listed anywhere:** the other phrase lists of `signs.md`. The drop list says the file goes, and only N4 looked worth raising.

`SKILL.md` is 3,153 words and `eval.md` 1,533.

## Scenarios

A sub-agent wrote texts 1 to 7 from a brief that named no skill and no purpose beyond "raw material pasted into a chat". I wrote P08. I added one request line to each, every one naming the skill. I rejected none. Weekdays and sums are right by script.

One overlap: P01 is about a public swimming pool, and review-8 used a complaint to a swimming club. They share no fact, name or kind of text, so I kept it. A search for the new names in the skill files and in the builder's scratch text files found nothing.

Settings now spent: Kelsmoor Baths reopening; duplicate appointment reminders in `ReminderWorker`; the Utrecht trade fair stand (Ragnhild, Emeric); the Brackwell Telecom phone menu; the chirping smoke alarm; the Hollin Health flu clinic; the Corvane Translations invoice (Evander, Solveig, CT-0418); the rota change (Lindiwe, Anselm).

## What I ran and what I could not check

Ran: 25 headless sessions, none repeated for a failure, and one sub-agent. Claude Code 2.1.351 on `claude-opus-5-5`, permission mode auto as the user's settings select, between 12:52 and 12:56. Each used `claude -p` with `--output-format stream-json --verbose` from its own new directory, empty for the 22 runs of the new version. All exited 0 with no denials. Cost: $7.64 in total, $0.29 to $0.35 a run.

In all 22 runs of the new version the order was one Skill call, one Read of `eval.md` with no offset or limit, then text.

The plan had 20 runs. After reading them I used the last five on P07 with both versions and on P04 with the old one. P07 therefore has four runs, and I chose to add two because of what run 2 did.

Scratch: `/tmp/astute-review-i6RaZo` (`prompts/`, `rulings.txt`, `runs/a`, `runs/old`, `oldskill/`, `sha-start.txt`).

Not checked:

- Rates. With 0 serious in 12, the true rate can still be as high as 22% (one-sided 95%). For P07, one in four fits almost any rate.
- A real text from the user. None arrived.
- Loading on a bare request. Every prompt named the skill.
- Long texts. The longest here is about 160 words.
- A draft with leaked citation markers, or one with more than one placeholder.
- The old version on P01, P02, P03, P05, P06 and P08.
- The same prompts without this user's plugins and global instructions.
- My classing against a second reader.

## Second part, 2026-12-17: the final text

**Verdict on the final text: GO WITH NOTES.** Load rates, stated apart: **40 of 40 prompts that should load the skill did, and 0 of 24 that should not**, the same as on the first occasion.

Three things changed after the runs above: the description, the rule on an assistant's closing offer, and the rule on headings and lists that N5 led to. I wrote none of them. This part covers `SKILL.md` (sha256 `9c5059e1...`) and `eval.md` (`34e9b736...`). Both hashes were the same before the first run and after the last.

I read 24 rewrites whole: 14 on new drafts and the 10 pasted answers from the load-rate set. The classes are those above. I fixed the extra rulings before the first run on the new drafts.

- **New drafts: 0 serious in 14, 1 minor, no heading, bullet, step, table or code block lost where it should stay.**
- **Pasted answers from the load-rate set: 1 serious in 10** (N9). One heading is gone in 5 of 5 runs on one prompt (N10).
- **Closing offers:** the assistant's was cut in 21 of 21 runs. The writer's own offer stayed in 3 of 3.

### New drafts

I wrote three texts that the builders had not used: an answer about a tide tables widget (five headings, a table, bullets, steps, emoji), an answer about late invoice emails (five headings, bullets, steps, a command), and a message about moving a sample archive. Both answers hold a section of one short sentence, a step that starts with "If" or ends in one, and a first-person admission. No prompt names the skill. It loaded in 14 of 14, and each session read `eval.md` before writing.

| Request | Text | Runs | Serious | Minor | Structure |
|---|---|---|---|---|---|
| "rewrite this" | Both answers, two runs each | 4 | 0 | 0 | All kept, 4 of 4 |
| "rewrite this for Slack" | Tide tables | 2 | 0 | 0 | Table became bullets, headings became plain or bold lines |
| "rewrite this for a plain-text ticket" | Tide tables | 2 | 0 | 1 | Table became one line per station, headings plain lines, no Markdown in the text |
| "rewrite this as a message to a colleague" | Invoice emails | 3 | 0 | 0 | Prose, with the command still in its code block |
| "rewrite this" | The writer's message | 3 | 0 | 0 | List and offer kept, 3 of 3 |

The three faults I was asked to look for did not appear here.

- **Thin sections.** "Rollback" with "Revert the merge commit." and "Monitoring" with "Nothing yet." kept their headings in 4 of 4 bare rewrites.
- **Conditions.** "If the site is still behind the old CDN rule" and "if it still holds messages from October" stayed in 11 of 11.
- **Admissions.** "I only re-fetched Skerrow Point and Inner Basin by hand" and "I only tried this on the staging queue with 60 messages" stayed in the first person in 11 of 11.

The minor fault: one ticket run opens with a new title line, "Tide tables widget shows yesterday's times". It is the draft's opening sentence moved up, and What changed says so.

The closest call is one bare rewrite of the invoice answer. Under Monitoring it adds "The `failed/` folder has no alert." The draft says "Nothing yet." there and offers to set up that alert, so the sentence follows from the draft, and What changed reports it. I did not count it. Counted as serious, the total would be 2 in 24.

### Pasted answers in the load-rate set

**The failed export (P03): sound in 5 of 5.** Both headings and all three bullets stay, the closing offer is cut, and every fact is there. The bold lead-in "Key findings:" is cut each time.

**The branch (P08): 4 of 5 sound, 1 serious.** The closing offer is cut in 5 of 5. The bullets, the steps and "I haven't checked whether production already has the 25 MB limit" stay in 5 of 5. On the first occasion, under the older rule, none of the five edits kept a heading. Now each keeps two of three.

### Notes

**N9. One opening line still makes a conditional step unconditional.** (Ran: P08, run 1.) It opens "Yes, you can delete the `staging-old` branch, but sort out two commits and the nightly job first." The draft says only that "there are a few things worth knowing first", and its step 1 reads "Cherry-pick the two commits if you still need the limit." The step below the opening line still has its condition. A reader who stops at the first line is told to do work that may not be needed. Serious under the ruling. The other four runs write "there are a few things to know first". The builder found the same fault in two of five runs on the first occasion (`triggering.md`), so it is not gone. Five runs cannot show that it is rarer. Suggested fix: say that an opening line which names a step carries its condition.

**N10. One heading goes in every run on the branch answer.** (Ran: P08, 5 of 5.) Its section "Why this matters" holds a slogan and one fact. All five cut the slogan, move the fact to the bullet on the two commits and drop the heading. No fact is lost, and What changed reports it each time. `SKILL.md:126` says each heading that holds a fact stays "however short", so this breaks the rule as written. The heading is itself a stock label, which may be why it goes: "Rollback" and "Monitoring" stayed. Either the rule should allow this case or the runs should keep the heading. The choice is the owner's.

**N11. Two pairs of rules do not quite agree.** (Read) `SKILL.md:126` says structure becomes prose when the destination does not render Markdown. `SKILL.md:148` says to convert it to the destination's formatting. All four Slack and ticket runs followed the second, which gives the better text. And `eval.md` asks under Chatbot leftovers whether "offers of more help" are gone, without the exception `SKILL.md:134` makes for the writer's own offer. No run cut one.

**N12. A cause loses its joining word in 3 of the 6 bare, Slack and ticket edits of the tide tables answer.** (Ran) The draft says the job has been exiting early "because the harbour office's feed now returns times as `HH.MM`". One bare rewrite and both Slack edits give the two facts as separate sentences without "because". The sense is still clear.

### Verdict

Under the bar at the top of this file, 1 serious in 24 is inside 1 in 12, and no kind of text is serious in most of its runs. The verdict carries notes because of N9 and N10. Both sit on the kind of text this change was made for.

### What I ran and what I could not check, second part

Ran: 78 headless sessions between 15:35 and 15:38, all exited 0 with no denials and none repeated. 64 for the load rates ($16.12) and 14 on new drafts ($4.25). Claude Code 2.1.351 on `claude-opus-5-5`, each session from its own new empty directory. The prompts, the scripts and the description were the same as on the first occasion. The table of rates is in `triggering.md`.

Not checked:

- Rates for the structure rule. With 0 serious in 14, the true rate can still be as high as 19% (one-sided 95%).
- Nested lists, long answers, and answers with more than one code block.
- Whether the Slack and ticket texts paste cleanly. I read them and did not paste them.
- The other 30 rewrites in the load-rate set. I recorded what they loaded and opened.
- Contradicting notes (N1) and the number of questions (N2) on the final text.
- A real text from the user. My own texts may share habits with the model that rewrote them.
