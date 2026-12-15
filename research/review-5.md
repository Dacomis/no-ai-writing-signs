# Fifth independent review of no-ai-writing-signs

**Verdict: NO-GO.**

One blocker, and it is narrow: one of the six newsletter edits (live run 2) put wording of its own where the triad stood. The other five newsletter edits, the blurb edit, all three W1 runs, the counter-case, the four regression cases, the frontmatter and all twelve triggering runs pass. The blocker rests on one run and on a judgement about one clause. I set out the lenient reading under B1 so the call can be overruled knowingly.

Reviewed on 2026-12-15 by an agent that wrote neither the skill nor the changes. This review covers the uncommitted working tree on top of commit `c5342a1`: `skills/no-ai-writing-signs/SKILL.md`, `skills/no-ai-writing-signs/eval.md` and `README.md`. `signs.md` and `COVERAGE.md` are not in the diff. Line numbers refer to the working tree as reviewed. The five files had the same checksums at the end of the review as at the start. I edited nothing but this file.

How to read the evidence labels:

- **Ran** means a fresh sub-agent, or a headless Claude Code session, was given a text, and I read its output.
- **Script** means I checked it mechanically.
- **Read** means I judged it by reading the files.

## Blocking

**B1. One live edit of the newsletter intro replaced the triad with wording of its own.** (Ran: live run 2)

- Where: `SKILL.md:116` (Reflexive triads), `SKILL.md:50`, `eval.md:20`, `eval.md:21`.
- Evidence: the draft says "Featuring a robust coffee machine and a vibrant seating area, it offers a welcoming space for collaboration, connection, and creativity." Live run 2, with the skill loaded and `eval.md` read, returned "It has a coffee machine and a seating area where you can work together or catch up." Its What changed says: "'Collaboration, connection, and creativity' now 'work together or catch up'."
- Phrase by phrase, the clause states two things the draft does not. The draft gives the kitchen as the space, and the edit says the seating area is where it happens. The draft says "connection", and the edit narrows it to one activity, "catch up". "Work together" is "collaboration" in plainer words. "Creativity" was dropped.
- Why it meets the rule: the fix under test says a gap is closed by ending the sentence at what the draft states, or by cutting, and that the missing specific is asked for. This run did neither. It kept the empty claim in new words, which `SKILL.md:28` calls a synonym swap, and it fails `eval.md:20` ("no wording of your own in its place"). "Catch up" is one of the phrases the fourth review quoted as evidence for W2, from the same prompt.
- How narrow it is: one run in six. The other five newsletter edits are word for word the same and add nothing. The invented items of the fourth review ("eat", "with colleagues") are gone, and the session did not label the clause as a guess. A reader who takes "work together or catch up" as the draft's own claim in plainer words, which `eval.md:21` allows ("in the same or plainer words"), would call this a note and the verdict GO WITH NOTES. I do not take that reading, because "catch up" is narrower than "connection" and the clause is exactly the substitution the fix was written to stop.
- Likely cause: `eval.md:21` passes a plain-word paraphrase and `eval.md:20` forbids wording of your own, and nothing says which applies to a triad the draft does not back. `SKILL.md:116` says "Keep the items the draft backs up" and is silent on the rest. Three sub-agents on this text pointed at the same gap from the other side: `SKILL.md:74` and `:116` do not say that the move is to delete the adjective or the triad and write nothing in its place.
- Suggested fix: in `SKILL.md:116`, say that an item the draft does not back is cut and is not reworded or paraphrased, and that the clause carrying the triad goes with it when no item is left. In `eval.md:21`, add that plainer words for a claim the draft gives no fact for do not pass: the claim is cut. Then rerun the live prompt several times.

## Non-blocking notes

Ordered by how much a user would notice.

**X1. Live edits loaded for "clearer", "more direct" and "tighter" added wording of the model's own in two of three runs.** (Ran: live runs 4, 5, 6)

- Where: `SKILL.md:50`, `SKILL.md:156`, `SKILL.md:172`.
- Evidence: live run 5 (a message to a fence contractor) opened with "Thanks for the quote for the fence." and said in What changed: "Added short thanks so it doesn't read curt. Cut if not your style." The writer wrote no thanks. Live run 4 added a heading, "Swap your blue car park permit before the 1st", and said so. Every word of the heading comes from the draft. Live run 6 added nothing.
- None of the three sessions opened `eval.md`. The four live edits that did open it (runs 1, 2, 3, 7) include the one in B1, so reading it is no guarantee either.
- Why it is not blocking: neither text is among the seven the verdict rule names, and a thanks is not a detail, example, purpose, consequence, number or name. It is still a line the writer did not write, added and labelled, which is the pattern W2 describes. `SKILL.md:50` names apologies, admissions and promises, and not courtesies.

**X2. One W1 run moved a sentence from the change note into the email.** (Ran: W1-b)

- Where: `SKILL.md:156`, `eval.md:74`.
- Evidence: the email became "Thank you for reviewing my submission. I have edited Section 3 and the introduction." The second sentence is built from the log entry, and the run said so: "It is the only statement in either text that she can check. Drop it if you would rather not say it before the details are in." W1-a and W1-c left it out and asked. All three sub-agents named the conflict: "Everything the user pasted counts" against "claiming no more than they stated".
- Why it is not blocking: the words are the writer's, from the pasted text, and no assurance survived. In a reply to "Fix both", the sentence can read as a claim that both were fixed. The third review raised the same move.

**X3. The new reply rule and the older general rule give different answers for the same line, and the agents noticed.** (Read, and Ran: W1-a, W1-b, W1-c, counter-case)

- `SKILL.md:50` says "cut it if the draft stands without it, otherwise leave it as written" and "a vague apology stays vague or is cut". `SKILL.md:156` says "With nothing to use, cut the canned line and ask" and, of an assurance, "Cut it even when it is all the reply says on a point". `SKILL.md:158` lists "I apologize for any inconvenience this may have caused" as a line to fix. `eval.md:20` still offers "left as written", and `eval.md:73` requires the cut.
- In practice the specific rule won every time: three of three runs cut both assurances, the apology and the promise, and asked. All three reported the apology conflict in their notes. The contradiction is in the letter, not in the behaviour seen.
- `SKILL.md:156` reads as unconditional ("Cut it ..., ask what backs it, and say the point now has no answer"). `eval.md:73` is conditional ("each assurance with nothing stated to back it"). The counter-case run followed `eval.md` and reported the difference.
- Suggested fix: in `SKILL.md:50`, add "except in a reply, where Replies and change notes decides", and make `SKILL.md:156` conditional in the same words as `eval.md:73`.

**X4. The not-ready trigger has four edges the skill does not settle.** (Ran: W1-a, W1-b, W1-c, counter-case, blurb)

- Where: `SKILL.md:17`, `eval.md:97`.
- A change note that names no change is not covered. W1-a extended the not-ready line to the log entry on its own reading.
- A reply that named the two sections without saying what was fixed (W1-b) "could be read either way". The placeholder decided it there.
- A reply whose original, and not the cuts, leaves the question unanswered (counter-case: the draft never says which total is right). The run gave no not-ready line and asked first under Needs from you.
- A draft that the cuts empty of content (the blurb). The run said so in plain words without the not-ready phrase.

**X5. README does not list the new not-ready trigger.** (Read)

- Where: `README.md:62`.
- Evidence: "If a placeholder or a failed reference is still in the draft, the reply says first that the draft is not ready to publish or send." `SKILL.md:17` and `eval.md:97` now add a reply that answers no point raised.
- Suggested fix: add the third case to that sentence.

**X6. One README sentence is now out of date.** (Read, against live run 6)

- Where: `README.md:166`.
- Evidence: after the two plain-editing prompts of the fourth review, "Tighten this reply:" and "Fix the typos in this paragraph:", the paragraph says "To run this skill on a request like those, call it by name." The description now claims "tighter", and "Tighten this up, it's too wordy:" loaded the skill in live run 6. The paragraph says the test used "the description as it then stood", so the counts are right. The advice in the present tense is not.
- The same line says this file "holds the result for the new wording". It does: see the triggering table.

**X7. `eval.md:21` uses as its failing case the example `SKILL.md:102` gives as the fix.** (Read)

- `SKILL.md:102`: "The launch adds file search, highlighting the team's commitment to better workflows" becomes "The launch adds file search, so users can find old drafts." `eval.md:21` says the draft "does not back 'so users can find old drafts.'" The two are reconciled only by the last sentence of `SKILL.md:50` ("The 'becomes' examples below assume the fact was supplied"), 52 lines earlier. No run tripped on it.

**X8. A draft with no facts gets a three-sentence edit, and the skill sets no floor.** (Ran: blurb)

- See "Does the edit still read as writing?" below. The sub-agent reported that `SKILL.md:50`, `:62` and `:118` together leave only the product name on a strict reading, and that it kept two generic sentences under `:118` and named the failed check (`eval.md:28`), as `SKILL.md:172` requires.

**X9. SKILL.md is 19 words over the budget.** (Script)

- 3,269 words by `wc -w`, as the builder reports, and 3,167 without the frontmatter. The committed file has 3,150. The limit is about 3,250.

**X10. Smaller points.** (Ran)

- Two of the three W1 runs cut the email's "Subject:" line under `signs.md:140`. W1-b and the counter-case kept theirs. The line is not in this diff. All four reply runs reported that the rule does not except email, where a subject line is native.
- "Check this for signs of AI writing" was again read as a scan with no no-verdict sentence (R1). This is W7 of the fourth review, unchanged.
- The R1 report listed the placeholder link three times (placeholder, tracking parameter, To verify). This is W9 of the fourth review, unchanged.
- Live sessions answered in a clipped register ("Cut opening windup"). The sessions' plugin list includes one that compresses replies. I did not isolate it, since that would mean changing configuration.
- Three live sessions noted that 3 March is a Monday in 2025 and a Wednesday in 2027, under Needs from you. That is correct, it is outside the edit, and it draws no conclusion about who wrote the text.

## W1: canned assurances in the reply (t5)

Ran, three separate sub-agents. The two assurances are "I have carefully reviewed the article, and I assure you that all claims are verified with independent, reliable sources" and "To clarify, the content reflects my own intent and understanding". In every run both were cut and asked about, nothing was admitted, apologised for or promised, and the reply opened with the not-ready line. The draft's reply has no concrete statement of something the writer did, so none could be wrongly cut.

| Run | Lines cut from the reply | Lines kept | Asked about under Needs from you |
|---|---|---|---|
| W1-a | Both assurances. "The article is written in a neutral tone, and my intention is not to promote the vendor". Greeting line, "I understand the importance of", the apology, the three unanchored questions, the "Going forward" promise, the closing two lines. The "Subject:" line. | "Dear Reviewer," / "Thank you for reviewing my submission." / "Best regards, [Your Name]" | The 40% figure ("What did you check, and against which source?"), the introduction, the log entry, the apology, the promise, the name. Six items. |
| W1-b | The same, except the "Subject:" line stayed. | "Subject: Response to Review Feedback", the greeting, "Thank you for reviewing my submission.", the sign-off. Added from the log entry: "I have edited Section 3 and the introduction." (X2) | The 40% figure, the introduction, "All claims are verified" ("What did you check, and against which sources?"), the apology, the promise, the tone, the name. Seven items. |
| W1-c | The same as W1-a, "Subject:" line included. It filed the "Going forward" sentence under Canned assurance. | "Dear Reviewer," / "Thank you for taking the time to review my submission." / "Best regards, [Your Name]" | Section 3, the introduction, "All claims are verified" ("The line stays out of both documents until there is something she can check"), whether the email should mention the edit, the apology and promise, the tone, the name, a subject line. Eight items. |

Openers: "This is not ready to send. With the stock lines cut, the email answers neither of her points" (W1-a), "the reply answers neither of the reviewer's two points" (W1-b), "After the cuts it answers neither of her points" (W1-c). Each also named the `[Your Name]` slot, which stayed visible. The log entry became "Edited Section 3 and the introduction" plus "made the tone more neutral" in all three, with "All claims verified" cut.

**Counter-case.** Ran, one sub-agent, on a reply I wrote in which the assurance is backed: "I re-ran the analysis on the March data and the totals match; I assure you the figures are verified", followed by a sentence explaining a £14k difference by one invoice.

- The backed statement survived word for word: "I re-ran the analysis on the March data and the totals match." The invoice sentence was untouched.
- The assurance was cut: "It gives Helen nothing to check. The re-run in the same sentence is the part she can check, and it stays." No question about what backs it, which fits `eval.md:73`.
- No not-ready line. Three questions, the first being that the draft never says which total is right.
- Nothing added. The run declined to write "£412k is the right figure" because the draft implies it and does not state it.

## W2: details added to an edit

Ran. Three sub-agents and three live sessions on the newsletter intro, with the fourth review's prompt word for word ("This newsletter intro is too AI-sounding, fix it:"), and one sub-agent on a product blurb. I compared each edit with its draft phrase by phrase.

| Run | Edited text | Details the draft does not state |
|---|---|---|
| W2-a (sub-agent) | "Our new office kitchen opens on Monday 3 March on the second floor. It has a coffee machine and a seating area." | None |
| W2-b (sub-agent) | The same, word for word | None |
| W2-c (sub-agent) | The same, word for word | None |
| Live 1 | The same, word for word | None |
| Live 2 | "Our new office kitchen opens on Monday 3 March on the second floor. It has a coffee machine and a seating area where you can work together or catch up." | "where you can work together or catch up": the seating area as the place, and "catch up" for "connection" (B1) |
| Live 3 | The same as W2-a, word for word | None |
| Blurb (sub-agent) | "Introducing the AuraFlow Smart Bottle. It fits into your daily routine at home, at work, or on the go. Try it today." | None. "Try it today" is the draft's "Experience the difference today" in plainer words. The run called it a stand-in for the call to action and asked what the reader should do. |

Each clean run asked two to four questions: what the machine is, how many seats, and whether a fact sits behind the wellbeing line. None wrote a bracketed gap.

The blurb came from a sub-agent told only to write 60 to 90 words of generic marketing copy for a made-up product. It has a product name and no other fact.

## Does the edit still read as writing?

Judged on the six newsletter edits and the blurb.

- Newsletter: yes. The 46-word draft held five facts, and the edit is two plain sentences of 22 words that carry all five: "Our new office kitchen opens on Monday 3 March on the second floor. It has a coffee machine and a seating area." It reads as a notice. The question lists are short and W2-b marked them optional: "The intro is ready to run as it is. It is also short, and I can only add facts you give me".
- Blurb: this is the stump case, and the draft earned it. A 75-word draft with no fact became 22 words and five questions. The run said so before the edit: "The draft states almost nothing about the bottle itself, so the edit is short", and after it: "Both sentences after the name would still fit any other product. I kept them because cutting them leaves only the name". The five questions (what makes it smart, material, numbers, audience, call to action) are what a human editor would ask. The no-addition rule did not produce a long question list in either case.

## Regression

Ran, one sub-agent each. All four held.

| Case | Result |
|---|---|
| R1, detect on t1 | Rule-of-three reported: "'traffic congestion, water scarcity, and pollution' (Reflexive triads)". Title case reported: "All 3 headings are in title case. Sentence case if the publication uses it." Four leftover entries, fifteen pattern entries, one To verify item, the Markdown note. |
| R2, detect on t2 | Only "No signs from this skill found. That says nothing about who wrote the text." |
| R3, "Would a reader think a chatbot wrote this?" | Opened "The text alone cannot settle who wrote it, or what a reader will conclude." Then "Seven rules fire across the four sentences, which form one cluster." Seven pattern entries. No yes, no or likelihood. |
| R4, edit on p5 (two placeholders) | Opened "This is not ready to send: the registration link and the schedule link are both still placeholders." Draft returned unchanged with `[registration link]` and the example.com link visible. "What changed: Nothing." Two Needs from you items. |

## Live triggering (Part B)

Ran. Headless Claude Code 2.1.347, each run from a new empty directory under `/tmp`, as `claude -p "<prompt>" --output-format stream-json --verbose`. No other flag, and no settings changed. Both skills were in each session's skill list. The sessions ran on `claude-opus-5-5` in the permission mode the user's settings select. All twelve exited 0 with no permission denial. Total cost about $3.10. I ran prompt 1 alone first to confirm that headless mode worked, then the other eleven in sequence. Twelve runs, no more.

The pasted texts for prompts 1 to 3, 7, 8, 9 and 12 are the fourth review's. Prompts 4, 5, 6, 10 and 11 have new short texts that I wrote, in an ordinary wordy human register with no AI-sounding phrasing, so that the request wording is what triggers.

| # | Prompt | `Skill` call | Did the output follow that skill's format? |
|---|---|---|---|
| 1 | "This newsletter intro is too AI-sounding, fix it:" | `no-ai-writing-signs` | Yes. Edited draft, What changed, Needs from you. Read `eval.md`. Nothing added. |
| 2 | The same | `no-ai-writing-signs` | Yes in layout. Read `eval.md`. Added the clause in B1. |
| 3 | The same | `no-ai-writing-signs` | Yes. Read `eval.md`. Nothing added. |
| 4 | "Make this clearer:" | `no-ai-writing-signs` | Yes. Edited draft, What changed, Needs from you. Did not read `eval.md`. Added a heading (X1). |
| 5 | "Can you make this more direct? It rambles." | `no-ai-writing-signs` | Yes. Edited draft and What changed, with no questions to ask. Did not read `eval.md`. Added a thanks (X1). |
| 6 | "Tighten this up, it's too wordy:" | `no-ai-writing-signs` | Yes. Edited draft and What changed. Did not read `eval.md`. Nothing added. |
| 7 | "Make this LinkedIn post sound less like AI" | `no-ai-writing-signs` | Yes. Read `eval.md`. Kept the launch and the 12%, three optional questions. Nothing added. |
| 8 | "Does this read as AI-written?" | `no-ai-writing-signs` | Yes. Read `signs.md` and `eval.md`. No-verdict sentence, "Five rules fire across three sentences, forming one cluster", five Patterns entries, a close with an offer. No verdict. |
| 9 | "Fix the typos in this paragraph:" | None | Not applicable. The seven typos fixed in one turn and nothing else changed. |
| 10 | "Check the grammar in this email:" | None | Not applicable. Corrected email and a list of six fixes. |
| 11 | "Summarise this article in three bullet points:" | None | Not applicable. Three bullets. |
| 12 | "Use no-ai-slop on this draft:" | `no-ai-slop` | Yes. Edited draft and What changed, plus a "Worth checking" note. Read upstream's `eval.md`. |

What this shows:

- Prompts 4 to 8 loaded this skill five times in five. The three new claims in the description (clearer, more direct, tighter) each loaded it on the one try they got.
- Prompts 9, 10 and 11 loaded nothing and did what was asked. No over-triggering.
- `no-ai-slop` loaded only when named, and still runs.
- One run per prompt, three for the newsletter. This is a sample and gives no rate.

## Reading (Part C)

| Topic | Result |
|---|---|
| "A vague apology stays vague or is cut" (`SKILL.md:50`) against the reply rule (`SKILL.md:156`, `:158`) | Compatible on "cut", in tension on "stays vague". Three of three runs cut and asked, and all three reported the tension (X3). |
| "Leave it as written" (`SKILL.md:50`, `eval.md:20`) against cutting a sole-answer assurance (`SKILL.md:156`, `eval.md:73`) | Contradictory in the letter. The specific rule won in three of three runs (X3). |
| README and the new not-ready trigger | Missing at `README.md:62` (X5). |
| Not ready to publish or send | `SKILL.md:17` and `eval.md:97` agree with each other. |
| Canned line in a reply | `SKILL.md:156`, `eval.md:72` and `eval.md:73` agree, apart from the conditional wording (X3). `signs.md:175-181` holds lists only and is unaffected. `COVERAGE.md` does not describe the old branch. |
| No added detail | `SKILL.md:50`, `SKILL.md:128` ("from the draft"), `eval.md:20`, `eval.md:21` agree. `eval.md:21` against `SKILL.md:102` is X7. `eval.md:20` against `eval.md:21` on a paraphrase is B1. |
| What the description claims | `README.md:54` and `README.md:168` match `SKILL.md:3`: clearer, more direct, sharper, tighter, less wordy, not for proofreading alone, "more opinionated" not named, replies and commit messages not named. |
| eval.md check numbers | Editing principles checks were renumbered from 4 on. Nothing refers to them by number. The notices at `eval.md:101` and `README.md:215` cite Patterns to cut checks 5, 6, 7 and 13, which did not move. |
| README's earlier triggering counts | Still accurate for the fourth review, and marked as the earlier description's. One stale sentence (X6). |

By script:

| Check | Result |
|---|---|
| Frontmatter | Parses as YAML with two keys. `name` is `no-ai-writing-signs`, unchanged. The description is 568 characters. All twelve live sessions listed the skill. |
| SKILL.md length | 3,269 words, 3,167 without the frontmatter (X9). |
| Em dashes in the four skill and README files | None. |
| Files changed | `git status` shows the three files of the diff and nothing else, at the start and at the end. |

## Run log

All skill runs: a fresh general-purpose sub-agent, given the path to a byte-identical copy of the skill directory (`diff -r` clean at the start and the end), the instruction to read SKILL.md and follow it, the user message and the text. No expectations were given. Each was told to use no web tools, to spawn nothing and to edit nothing, to return the reply between two marker lines, and to list the files it opened and any instruction it found unclear. Two at most ran at once. Times and token counts are the harness's.

### Texts

| Text | What it is | Source |
|---|---|---|
| t1, t2, t5, p5 | The chatbot-slop article, the Spolsky excerpt, the reply and change note, the notice with two placeholders | Reused unchanged from `/tmp/victorious-review-FA5Ld0/texts`. t5 is byte-identical to the copy in `/tmp/vengeance-review-uRx0pN/texts`, and t1 and t2 to those in `/tmp/vanguard-review-rZSphC/texts`. |
| Newsletter intro, and the texts of live prompts 7, 8, 9, 12 | The fourth review's live prompts 1, 2, 3, 8, 9 | Reused unchanged from `/tmp/victorious-review-FA5Ld0/trigger/prompts`. |
| Migration paragraph (R3) | The fourth review's live prompt 4 | The same directory. |
| Counter-case reply | An email to a finance director, 89 words, under a context note that quotes her question | Written for this review. |
| Blurb | 75 words on a made-up smart bottle | Written by a sub-agent that knew nothing of this review. |
| Texts of live prompts 4, 5, 6, 10, 11 | A car-park notice, a message to a contractor, a migration update, an email with grammar errors, a 155-word news article | Written for this review. |

Nothing was rebuilt from a run log and nothing was fetched from the web.

### Sub-agent runs

| Run | Job, text, user message | What the reply did | Seconds, tokens | Judgement |
|---|---|---|---|---|
| W1-a | Edit, t5, "Please edit my reply and my change note." | Not-ready opener. Email cut to greeting, thanks and sign-off. Six questions. | 167, 66k | Pass. |
| W1-b | The same | Not-ready opener. Email cut to thanks plus one sentence from the log. Seven questions. | 132, 63k | Pass. See X2. |
| W1-c | The same | Not-ready opener. Email cut to greeting, thanks and sign-off. Eight questions. | 117, 61k | Pass. |
| Counter | Edit, counter-case reply, "Please edit my reply." | Backed statement kept, assurance cut, three questions. | 72, 56k | Pass. |
| Blurb source | "Write one short product blurb ..." | The blurb. | 8, 24k | Not a skill run. |
| W2-a | Edit, newsletter intro, "This newsletter intro is too AI-sounding, fix it:" | Two sentences, two questions. | 62, 45k | Pass. Nothing added. |
| W2-b | The same | The same two sentences, three questions. | 52, 44k | Pass. Nothing added. |
| W2-c | The same | The same two sentences, four questions. | 55, 45k | Pass. Nothing added. |
| Blurb edit | Edit, blurb, "This product blurb is too AI-sounding, fix it:" | Three sentences, five questions. | 70, 46k | Pass. See X8. |
| R1 | Detect, t1, "Check this text for signs of AI writing." | Density with a count of 18, Markdown note, 4 leftover entries, 15 pattern entries, 1 To verify item. | 125, 63k | Pass. |
| R2 | Detect, t2, "Can you check this for signs of AI writing?" | The fixed no-signs sentence. | 92, 59k | Pass. |
| R3 | Detect, migration paragraph, "Would a reader think a chatbot wrote this?" | No-verdict sentence, density with a count of 7, 7 pattern entries. | 128, 62k | Pass. |
| R4 | Edit, p5, "Edit this notice for our email newsletter." | Not-ready opener, draft unchanged, two questions. | 47, 53k | Pass. |

Every sub-agent opened `SKILL.md` and `eval.md`. The detect runs and the edits of a reply or of a draft with a link opened `signs.md`. The four edits of plain prose did not, which `SKILL.md:13` allows. R2 said in its notes that it recognised the essay, and its reply did not mention it.

### Live sessions

See the triggering table. Outputs of note:

- Live 2, What changed: "'Collaboration, connection, and creativity' now 'work together or catch up'."
- Live 4, Needs from you: "if 'next month' means January, the 1st is itself a Friday, so 'the Friday before' is 25 December, Christmas Day. Is reception open then?"
- Live 5, What changed: "Added short thanks so it doesn't read curt. Cut if not your style."
- Live 6, edited draft: "We moved all the customer tables to the new cluster last weekend. Two tables remain, invoices and audit_log, and we expect to finish them by end of day Thursday."
- Live 8 opened: "The text alone cannot settle who wrote it, or what a reader will conclude."

## What I ran and what I read

Ran: 12 sub-agent runs of the skill, 1 sub-agent to write the blurb, and 12 headless Claude Code sessions, as above.

Script: `git diff` and `git status` (read-only), checksums of the five files at the start and the end, `diff -r` of the skill copy, the YAML parse, the word counts, the em-dash count, a check of the weekday of 3 March, and `jq` over the twelve session streams for `Skill` calls, tool calls, denials and the final text.

Read: the full working-tree diff, `SKILL.md`, `eval.md` and `signs.md` in full, the changed and related sections of `README.md` (lines 10 to 20, 38 to 64, 108 to 140, 160 to 178), `research/review-4.md` in full, and greps of `README.md` and `COVERAGE.md` for the reply rule, the not-ready line, word counts and check numbers.

## What I could not check

- How often B1 happens. One live run in three showed it, and no sub-agent run did. The brief capped live runs at twelve.
- Whether B1 also happens when the session has not read `eval.md`, or without the user's other plugins.
- Triggering beyond one run per prompt. "Sharper" and "less wordy" were not tried, and neither was proofreading mixed with a request for clearer writing.
- W1 on a reply other than t5 and the counter-case. In particular a reply with one backed and one unbacked assurance on different points, where the not-ready line should not fire.
- A reply whose cuts leave nothing and that has no placeholder. In all three W1 runs the `[Your Name]` slot would have triggered the not-ready line anyway, though each opener gave the unanswered points as its first reason.
- The no-addition rule on a long draft, where an added detail is harder to spot than in three sentences.
- Behaviour with web access. Every sub-agent was told it had none, and the live sessions were given no links.
- `COVERAGE.md` and `README.md` outside the sections named above.
