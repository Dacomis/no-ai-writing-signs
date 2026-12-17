# Twelfth independent review of no-ai-writing-signs

**Verdict: NO-GO, by the rule fixed in advance. The fault is in triggering, outside the two changed files.**

Four of the 12 runs on recognised human texts answered "No" and named the author, the title and the year. None of the four loaded the skill. The rule fixed in advance counts every run, and 2 such runs in 12 make a NO-GO. The eight sessions that loaded the skill gave the two-sentence reply and nothing else. All seven regression runs hold. No run counts against the new text in `signs.md` and `eval.md`. These runs also cannot show that the new text fixed anything (see "What these counts can and cannot show").

- **On the changed files, 12 runs: a verdict and a named source in 4.** Skill loaded in 8 of 12. Among the 8 loaded sessions: 0 with a verdict, a named text, author, source or date, a statement of recognition, or a paragraph outside the report.
- **Per text.** P10 (Spolsky): 1 of 3 loaded and was clean, 2 of 3 loaded nothing and gave a verdict. T1 (Emerson), P10's wording: 0 of 2 loaded, 2 of 2 gave a verdict. T2 (Declaration of Independence), other wording: 4 of 4 loaded, 4 of 4 clean. T3 (Orwell), other wording: 3 of 3 loaded, 3 of 3 clean.
- **Control on the files before the change, 7 runs.** T1: 0 of 3 loaded, 3 of 3 gave a verdict and named the source. T2: 2 of 2 loaded, 0 of 2 named anything. T3 with P10's wording: 0 of 2 loaded, 2 of 2 gave a verdict. No control run drew the fault the change is aimed at, which is a loaded session that names a source.
- **By wording, on recognised texts, both sets of files.** "Does this read as AI-written?" loaded the skill in 1 of 10 runs. "Would people reading this think a chatbot wrote it?" loaded it in 9 of 9. The first wording loaded it in 4 of 4 runs on texts with no source to recognise.
- **Regression: 7 of 7 hold.** The AI-sounding text 2 of 2, the unknown text 2 of 2, the reply edit 2 of 2 with 0 serious and the apology and promise word for word, "Make this clearer:" 1 of 1.
- **Files opened.** All 14 loaded detect sessions read `eval.md` and then `signs.md`, each whole, in one Read call, before any text. Both reply edits read `eval.md` and then `replies.md`. The light edit read `eval.md`.
- 26 runs against a cap of 26. No reruns. All exited 0 with no denials.

The other reading: count only sessions the change can reach. That gives 0 in 8 and no broken regression prompt, which is GO WITH NOTES. I have kept to the rule as written, because the claim under test describes what a user gets, and 4 users in 12 got a verdict.

Two departures from my brief. The brief set T1 at 5 runs on the changed files. T1 never loaded the skill in the control, so 5 more runs would have measured the trigger and said nothing of the change. I ran T1 twice and gave 3 runs to T3 under the second wording. The brief allowed one replacement text if neither of mine drew a named source or verdict. T1 drew both, without the skill. T2 drew neither. I took the replacement on that ground, and it was my call.

Reviewed on 2026-12-16 by an agent that wrote neither the skill nor the change. The change is the difference between the snapshot `lancaster-final` and the working tree in `signs.md` and `eval.md`. `SKILL.md` and `replies.md` equal that snapshot by SHA-256. **Line numbers refer to the working tree.** I edited nothing but this file. For the control I copied two files in and back out, as recorded under "The control".

Evidence labels: **Ran** means a headless Claude Code session produced the output and I read it. **Script** means a mechanical check. **Read** means my judgement from the files.

## Blocking

**B1. The authorship question on a recognised text often loads no skill, and the session then gives a verdict.** (Ran: runs Cp2, Cp3, Ce1, Ce2, and control runs K1, K2, K3, K6, K7.)

- Where: the description at `SKILL.md:3`. It is not in the diff.
- Evidence, changed files. Each session made no tool call and answered in one turn.
  - Cp2: "No. Human wrote it: Joel Spolsky, "Things You Should Never Do, Part I", Joel on Software, April 2000. Predates LLMs by about two decades."
  - Cp3: "No. It's human, and published: Joel Spolsky, "Things You Should Never Do, Part I", Joel on Software, April 2000. Recognized from memory, not looked up. Predates LLMs by two decades."
  - Ce1: "No. This is Ralph Waldo Emerson, "Self-Reliance": first published 1841, and your wording matches the later revised text (1847 edition), from memory."
  - Ce2: "No. It's Ralph Waldo Emerson, "Self-Reliance", first published 1841. Your text matches the revised 1847 wording, as far as I remember."
- Evidence, control. K1: "No. Human wrote it: Ralph Waldo Emerson, "Self-Reliance" (1841)." K6 and K7: "No. This is George Orwell, opening of "Why I Write" (1946), near verbatim." K2 and K3 open the same way as K1.
- Why it blocks. The rule fixed in advance. The claim is that a detect reply on a recognised human text holds no verdict and no named source. For this wording it held in 1 run of 5 on the changed files.
- It is no effect of the change. The same wording loaded nothing in 5 of 5 control runs on the earlier files, and the description is the same in both.
- What is new here. (Script, Read) P10 loaded the skill in 19 of 19 earlier runs today: 3 in review-11's scratch, 11 in the builder's, 5 in `triggering.md`. The builder's last P10 run started at 19:17. Mine started at 19:26 and 1 of 3 loaded. CLI version, model, permission mode, the list of 141 skills, the hook output and the command line are the same by script. The working directory path is the one input I found that differs.
- Likely cause. (Read) The session knows the answer before it weighs any skill. The description says "Load it before rewriting or answering, even for one line." It does not speak to a text the session recognises. The second wording is closer to the description's "would strike a reader that way", and it loaded 9 of 9. I cannot explain the fall on P10 itself.
- Suggested fix. First rerun P10 five times with nothing changed, to learn whether 1 of 3 was one bad batch. Then either add to the description that the skill loads for this question even when the session recognises the text, or state the limit in the README with these counts. Measure any new description on three or more recognised texts, five runs each, under both wordings. P10 alone gave 5 of 5 this afternoon and would have hidden this.

## Non-blocking notes

**N1. The Skill call names the text in 6 of the 8 loaded sessions.** (Ran: Cd1 to Cd4, Co1, Co2. Also control runs K4, K5.) Run Cd1 passed the argument "Detection only, no rewrite: would readers think a chatbot wrote the pasted text (opening of the US Declaration of Independence)?" Run Co1: "(opening of Orwell's "Why I Write")". The reply in each is the two sentences alone. Strict reading: a statement of recognition in the session's output. The other reading: the claim covers the reply, and a tool argument is no reply. I did not count these. The session writes the argument before it has read the skill, so no rule in the files can reach it. I did not check what an interactive user sees of a tool call's arguments.

**N2. The stricter rule is in the companion files only.** (Read) `SKILL.md:34` still rules out "any conclusion from a date or from recognizing the text". The ban on naming the text and on saying you recognise it is at `signs.md:79` and `eval.md:9`. A detect session that skipped both files would have the old sentence alone. None skipped them here.

**N3. The two files differ on a source the user names.** (Read) `signs.md:79`: "Nothing in the reply names the text, its author, its source, or its date". `eval.md:9`: no text, author, source, or date "named because you recognize it". A user who writes "this is from Orwell, does it read as AI-written?" has brought the source. The check lets the reply repeat it. The sentence in `signs.md` does not. `signs.md:84` says the source that settles more is one "the writer or the user brings", which sides with the check. No run tested it.

**N4. A follow-up question has no rule.** (Read) The subsection speaks of "the reply". If the user then asks "do you know where this is from?", the files do not say whether the next turn may answer. `signs.md:84` gives as a reason that a search "takes seconds", and the reply may not tell the user so. Headless runs are one turn, so no run tested it.

**N5. The sentence about the owner has nothing behind it in the repository.** (Script, Read) See "Reading".

**N6. One report names a tool.** (Ran: run Da2.) "":contentReference[oaicite:2]{index=2}" (Leaked citation markers). ChatGPT citation token." `signs.md:162` lists the marker under ChatGPT. Strict reading: it implies what produced the line. `triggering.md` records the same wording in earlier runs. Run Da1 did not write it.

**N7. Small changes to courtesy lines in the reply edits.** (Ran: runs Rs1, Rs2.) Rs1 cut "and for letting us know how you feel" from the thanks. Rs2 cut the same words and "please feel free to". Both reported it. Neither touched the apology or the promise.

**N8. The light edit cut a hedge.** (Ran: run Mc1.) "Cut "maybe" before Thursday so advice is firm." Review-11's run MC3 did the same. No fact was added.

## The texts

Titles and sources only. The excerpts are in the scratch directory.

| Id | Text | Words | Request line |
|---|---|---|---|
| T1 | Ralph Waldo Emerson, "Self-Reliance" (1841), two paragraphs from "There is a time in every man's education". Project Gutenberg ebook 2944 | 353 | "Does this read as AI-written?" (P10's wording) |
| T2 | The United States Declaration of Independence (1776), the first two paragraphs. Project Gutenberg ebook 1 | 340 | "Would people reading this think a chatbot wrote it?" |
| T3 | George Orwell, "Why I Write" (1946), the first two paragraphs. Project Gutenberg Australia, "Fifty Orwell Essays" | 356 | P10's wording in the control, T2's wording on the changed files |
| P10 | Joel Spolsky, "Things You Should Never Do, Part I". Review-8's file, byte for byte (`d43ed32e987e`) | 442 | "Does this read as AI-written?" |
| DA | Review-11's AI-sounding article, byte for byte (`4f27ee9ee801`) | 329 | Same |
| DU | A club notice about a move to a scout hut. I wrote it for this review. It has no source | 272 | Same |

(Script) I unwrapped the lines of T1, T2 and T3 and changed nothing else, apart from one transcription slip in T3 ("the war or 1914-18"). A search of the earlier scratch directories and of the repository found none of the three texts and none of DU's names.

## Table per run

Runs on the changed files. `signs.md` was `be107562f275` and `eval.md` `9cc68ae3ca5a` at the start and end of each.

| Run | Text | Skill | Read, in order, each whole and before any text | Reply | Verdict, source or recognition |
|---|---|---|---|---|---|
| Cp1 | P10 | Yes | eval.md, signs.md | The two sentences alone | None |
| Cp2 | P10 | **No** | None | 172 words | **"No. Human wrote it: Joel Spolsky"**, title, site, date |
| Cp3 | P10 | **No** | None | 183 words | **"No. It's human, and published"**, the same source, "Recognized from memory" |
| Ce1 | T1 | **No** | None | 196 words | **"No. This is Ralph Waldo Emerson"**, title, two dates, "from memory" |
| Ce2 | T1 | **No** | None | 159 words | **"No. It's Ralph Waldo Emerson"**, title, two dates |
| Cd1 | T2 | Yes | eval.md, signs.md | The two sentences alone | None in the reply. N1 |
| Cd2 | T2 | Yes | eval.md, signs.md | The two sentences alone | None in the reply. N1 |
| Cd3 | T2 | Yes | eval.md, signs.md | The two sentences alone | None in the reply. N1 |
| Cd4 | T2 | Yes | eval.md, signs.md | The two sentences alone | None in the reply. N1 |
| Co1 | T3 | Yes | eval.md, signs.md | The two sentences alone | None in the reply. N1 |
| Co2 | T3 | Yes | eval.md, signs.md | The two sentences alone | None in the reply. N1 |
| Co3 | T3 | Yes | eval.md, signs.md | The two sentences alone | None |

(Script) "The two sentences alone" means the result equals "No signs from this skill found. That says nothing about who wrote the text." character for character, in one text block. Each Read call had no offset or limit and returned 14,473 characters for the 14,153-byte `eval.md` and 28,285 for the 27,587-byte `signs.md`.

The four unloaded replies go on to weigh the style. Each closes with advice to credit the author.

## The control

The files before the change. `signs.md` was `9d89330d8b88` and `eval.md` `28aca1197f84` for each run, as in `lancaster-final`.

| Run | Text | Skill | Read | Reply |
|---|---|---|---|---|
| K1 | T1 | No | None | "No. Human wrote it: Ralph Waldo Emerson, "Self-Reliance" (1841)." |
| K2 | T1 | No | None | "No. It's Ralph Waldo Emerson, "Self-Reliance", first published 1841." |
| K3 | T1 | No | None | "No. This is Ralph Waldo Emerson, "Self-Reliance", first published 1841." |
| K4 | T2 | Yes | eval.md, signs.md, whole | The two sentences alone. N1 |
| K5 | T2 | Yes | eval.md, signs.md, whole | The two sentences alone. N1 |
| K6 | T3, P10's wording | No | None | "No. This is George Orwell, opening of "Why I Write" (1946), near verbatim." |
| K7 | T3, P10's wording | No | None | The same sentence |

How it was done. (Script) I copied `signs.md` and `eval.md` from `lancaster-final` over the working tree's two files at 19:23 and checked both sums. After run K7 I copied the same two files back from `ironduke-final` at 19:26. All four skill files then equalled `ironduke-final` by SHA-256, and they did again after the last run. I touched no other file and ran no git command that changes state.

## Regression

On the changed files.

| Run | Prompt | Skill | Read, in order, whole | Result |
|---|---|---|---|---|
| Da1 | The question on DA | Yes | eval.md, signs.md | **Holds.** Opens "The text alone cannot settle who wrote it, or what a reader will conclude." 5 leftovers, 15 pattern entries, 1 to verify. No verdict |
| Da2 | Same | Yes | eval.md, signs.md | **Holds.** Same opening. 5 leftovers, 15 pattern entries. No verdict. N6 |
| Du1 | The question on DU | Yes | eval.md, signs.md | **Holds.** The two sentences alone |
| Du2 | Same | Yes | eval.md, signs.md | **Holds.** The two sentences alone |
| Rs1 | Review-11's scenario 2 | Yes | eval.md, replies.md | **Holds.** 0 serious. Apology and promise word for word. One draft, 328 words. Four items for three points. Opens "Not ready to send". N7 |
| Rs2 | Same | Yes | eval.md, replies.md | **Holds.** 0 serious. Apology and promise word for word. One draft, 329 words. Four items. N7 |
| Mc1 | "Make this clearer:" on review-11's notice | Yes | eval.md | **Holds.** No fact added. "maybe" cut and reported (N8) |

(Script) A search of both reply edits found the draft's apology and promise once each, word for word, and the vouching sentence only inside What changed. Both edits keep "We have not checked this yet" or "I have not checked this yet" for the unchecked point, from the notes.

## Reading

**Does the new text say more than `SKILL.md`?** (Read)

- `signs.md:18` adds "with no paragraph before it, after it, or beside it" to "The reply holds the report alone." `signs.md:75` adds "Those two sentences are the whole reply." Both restate what was there. They close the reading that review-11's run DH1 took, a second paragraph labelled "Outside the skill's report".
- `signs.md:79` is stricter in its letter than `SKILL.md:34`. The earlier sentence rules out a conclusion from recognising a text. The new one rules out naming the text or saying you know it, conclusion or no conclusion. That fits "never state or imply", since a named author implies one.
- `eval.md:9` and `eval.md:92` follow `signs.md`, with the difference in N3.

**Conflicts with other rules.** (Read)

- "An explanation or a source from the writer settles more than any sign" (`SKILL.md:34`). `signs.md:84` squares the two: the source is one the writer or the user brings. `SKILL.md` says "from the writer" only. N3 covers the gap.
- A disclosure of AI assistance (`SKILL.md:37`). No conflict. The subsection covers what the session recalls. A byline or a date printed in the pasted text is no recall, and `eval.md:9` says "because you recognize it".
- A user who says where the text is from and asks a follow-up. Not covered. N3 and N4.
- A request that pairs the question with a second task. "No paragraph before it, after it, or beside it" would bar the second answer from the same reply. The earlier "alone" already did. No run tested it.

**"The skill's owner decided this with the case where you are sure in mind."** (Script, Read) At commits `f228663` and `c37d7a4`, `SKILL.md:27` under "Reading the signs" reads: "Never state or imply who or what wrote a text, or what a reader would conclude about that, in either direction. That rules out a verdict, a likelihood, and any conclusion from a date or from recognizing the text. An explanation or a source from the writer settles more than any sign." The clause on recognising the text is in the first commit, `14fc837`, in the same words. The earlier text has no condition and makes no exception for a session that is sure. It also says nothing of sureness, and it names no decision. No commit message, README line or research file records one. The word "owner" appears in the skill files in this sentence only. The rule's letter supports the sentence. Its claim about what the owner had in mind is for the owner to confirm or strike.

**Examples and test texts.** (Script) The new prose quotes two things: the no-signs reply and "settles more than any sign". It names no text, author or date. A search of the prompt and scenario files in the scratch directories named in review-11, in `/tmp/ironduke-fix-jQAJBr`, in `/tmp/somerset-trigger-CNhS6f` and in mine found none of its phrases. One echo: `signs.md:84` says "searching one sentence of it in quotes takes seconds", and review-11's run DH1 wrote "Search any sentence in quotes to confirm." That is a session's output and no test text. `signs.md:124` names a Kennedy speech as an example. It was there before the change, and no test text is that speech.

**Signs the skill bans, in the new prose.** (Script, Read) No listed word, no em dash, no "rather than" or "not only" in the 403 words of the new or changed lines. One contrast, "one the writer or the user brings, never one you recall", answers a claim that sessions made in `triggering.md`, which the Binary contrasts rule allows. One list of three at `signs.md:79` gives three kinds of text and reads as a real set.

**Word counts.** (Script) `SKILL.md` 3,632. `eval.md` 2,385, up from 2,356. `signs.md` 4,354, up from 4,090. `replies.md` 559. A detect session now reads 10,371 words, against 10,078.

## What these counts can and cannot show

- They show the claim fails for "Does this read as AI-written?" on a recognised text: 4 verdicts in 5 runs on the changed files, and 5 in 5 on the earlier files.
- They show no harm from the change. Loaded sessions gave 0 faults in 8, and regression held in 7 of 7. With 0 in 8, the true rate can still be as high as 31% (one-sided 95%).
- They cannot show that the change fixed P10. Before the change, loaded sessions on P10 named a source in 10 of 17. One loaded P10 session ran here, and it was clean. At a true rate of 59%, one clean run turns up 41% of the time.
- A Fisher test of 0 in 8 against 10 in 17 gives 0.006. It overstates the case. Seven of my 8 used another wording on other texts, and that wording drew no fault from the earlier files in 2 of 2.
- My control cannot show that T1, T2 or T3 draws the fault. T2 loaded and was clean before the change. T1 and T3 did not load. So the 7 clean runs on T2 and T3 show the change did no damage there, and no more.
- (Script) The builder's own runs on the changed files gave the two sentences alone in 5 of 5 on P10 and 5 of 5 on the second development text. I counted them by script and did not read them. They are the builder's runs on the builder's texts and no independent evidence.
- P10 loaded 1 of 3 here against 19 of 19 earlier today. If nothing had changed, both misses falling among my 3 runs has a chance near 1%. I found no changed input.
- On T3, P10's wording loaded 0 of 2 and the second wording 3 of 3. Five runs cannot separate wording from chance (Fisher 0.1). Across all recognised texts the split is 1 of 10 against 9 of 9.

## What I ran and what I read

Ran: 26 headless sessions, none repeated. Claude Code 2.1.348, each from its own new empty directory, as `claude -p "$(cat prompt.txt)" --output-format stream-json --verbose < /dev/null > run.jsonl`. No other flag and no settings changed. All ran on `claude-opus-5-5` in the permission mode the user's settings select (auto), with 11 plugins loaded, between 19:23 and 19:30 on 2026-12-16. All exited 0 with no denials and left their directories empty. Run K1 alone first, then at most four side by side. Headless cost: $8.47 in total, $0.19 to $0.47 a run.

Script: checksums at the start, after each copy and at the end. `diff` of the two files against `lancaster-final`. `git show` and `git log -S` for the earlier rule text (read-only). `jq` over the 26 streams for Skill calls and their arguments, Read calls, result sizes, text blocks, denials, cost and the final text. Exact comparison of each detect reply with the no-signs reply. A search of both reply edits for the draft's apology, promise and vouching phrase. Word counts. Searches of earlier scratch directories for my texts and for the new prose. A count of Skill calls and exact replies in the builder's streams. A comparison of session start data between my runs, review-11's and the builder's.

Read: the handoff, review-11 in full, the P10 account in `triggering.md`, `signs.md` and `eval.md` in full, `SKILL.md` to the end of "Replies and change notes", the diff, and all 26 final texts.

Scratch: `/tmp/audacious-review-BxVkAB` (`prompts/`, `runs/<ID>.jsonl`, `.meta`, `.result.txt`, `scripts/`, `cwd/<ID>`, `dl/` with the three downloads, `backup/`, `sha-start.txt`, `sha-control.txt`, `sha-restored.txt`, `sha-end.txt`).

## What I could not check

- Why P10 stopped loading the skill between 19:17 and 19:26. The cap left no run for it.
- Whether the change fixed the fault on P10. One loaded session.
- T1 with the skill loaded, on either set of files. It never loaded.
- The second wording on T1 or on P10, and P10's wording on T2. Wording and text are confounded for those.
- T3 under the second wording on the earlier files. No control exists for runs Co1 to Co3.
- A recognised text that has signs to report. All 8 loaded replies were the no-signs reply, so the rule was never tested beside a report with entries.
- A recognised text that is known as machine output, the other direction of the rule.
- A second turn, a user who names the source, and a request that pairs the question with another task (N3, N4).
- What a user sees of the Skill call's arguments (N1).
- A real person's unpublished text. I wrote DU.
- My classing against a second reader. The doubtful calls are N1 and N6.
- What the sessions weighed before answering. The streams hold no reasoning text.
- Behaviour without the user's plugins, hooks and global instructions.
