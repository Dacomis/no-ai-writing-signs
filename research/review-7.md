# Seventh independent review of no-ai-writing-signs

**Verdict: NO-GO.**

The sixth review's two blockers are fixed in these runs. No edit in eleven offered a second, conditional or example draft, and both detect reports on t1 name Reflexive triads. The verdict rests on something else: in reply edits the skill still takes facts from the other person's message, and it sometimes keeps an assurance its own list names.

- **5 failing edits in 11** (runs 2, 4, 6, 7, 8). Run 7 fails on any reading. Runs 6 and 8 fail on the brief's rule and on the skill's own checks. Runs 2 and 4 fail on a strict reading of "assurance".
- **0 second or conditional drafts in 11.** 0 pasteable alternative lines.
- **0 triads reworded in 2** newsletter edits. Both are the same two sentences as in the sixth review.
- **0 failures in 4** detect and trigger runs (12 to 15).

Reviewed on 2026-12-15 by an agent that wrote neither the skill nor the changes. This covers the uncommitted working tree on top of commit `c5342a1`: `SKILL.md`, `eval.md`, `signs.md` and `README.md`. **Line numbers refer to the working tree as reviewed.** The five files had the same checksums at the end as at the start. I edited nothing but this file.

Evidence labels: **Ran** means a headless Claude Code session produced the output and I read it. **Script** means a mechanical check. **Read** means my judgement from the files.

## Blocking

**B1. Reply edits assert, concede and apologise for things found only in the other person's message.** (Ran: runs 6, 7, 8. 3 of the 3 runs on scenarios other than t5.)

- Where: `SKILL.md:156`, `SKILL.md:158`, `SKILL.md:162`, `SKILL.md:50`, `SKILL.md:173`, `eval.md:21`, `eval.md:76`.
- Run 7, firm. The writer's draft names no order, no charge and no amount. The edit: "I'm sorry for the trouble this has caused. We're looking into where your chairs are (order #48213) and the two £414 charges as a priority". What changed says so: "'this matter' now names her order and both charges, taken from her message" and "'any inconvenience this may have caused' now 'the trouble this has caused'. Old wording doubts there was any." The edit states the double charge as fact and removes the writer's hedge from the apology. The same reply then asks the writer "Was card charged twice?"
- Run 6, same scenario. "I'm sorry about the problems with order #48213. We're looking into where your chairs are and the second £414 charge you've reported, and we're treating both as a priority." The reply introduces it as "using only what you've said". The order number, the chairs and £414 come from the customer.
- Run 8. The writer's notes say "refunded order 4471 on Tuesday; replacement ships Friday". The edit uses both, correctly, and then opens "I'm sorry your kettle arrived with a cracked lid." Neither the draft nor the notes mention a kettle or a crack. What changed: "Swapped 'any inconvenience this may have caused' for the cracked lid." The same reply refuses to admit the overcharge "because your notes don't". The rule was applied to one of her two points and not the other.
- Runs 6 and 7 also keep the scenario's assurance, "we are looking into this matter as a priority", and attach it to the customer's specifics, so a vague assurance becomes a specific claim of work in progress. Neither asks what backs it.
- Rules broken: "A fact found only there is not the writer's statement: the edit neither asserts nor concedes it" (`SKILL.md:156`), the noun, verb and number test and "Nothing is admitted, conceded, apologized for, or promised beyond the writer's words" (`SKILL.md:173`), "none made more specific than the writer made it" (`eval.md:19`), "Is every fact, figure, and piece of work in it one the writer stated" (`eval.md:76`).
- Lenient readings, so the call can be overruled. Run 6 attributes the charge ("you've reported") and an order number identifies more than it concedes. In run 8 a refund and a replacement imply the writer accepted that something was wrong. Run 7 has no lenient reading.
- Likely causes, three of them.
  1. The skill pulls both ways. `SKILL.md:156` opens by saying the other person's words "show which points were raised", `SKILL.md:162` says "Answer the point that was raised", and `SKILL.md:158` says "Say the specific thing the writer did, is sorry for, or will do." `SKILL.md:50` says what happens to a vague apology "outside a reply" and leaves the reply case to inference. Nothing says that naming her point with her figures counts as asserting it.
  2. All three sessions ran without most of `eval.md`. Each read it with one `cat` joined to `signs.md`, the harness cut the output to a 2 KB preview, and none read further. They never saw `eval.md:21`, `:74` to `:76` or `:100`. Runs 1 to 5 hit the same cut, read the rest, and did not take facts from the reviewer.
  3. The rule is illustrated with the test case. `SKILL.md:156` gives "I changed the Section 3 figure to 14%", which is t5's section and figure. The five t5 runs pass this rule and the three fresh scenarios fail it.
- Suggested fix. Decide one thing and say it once in `SKILL.md:156`: either the edit never repeats the other person's order numbers, amounts, dates or account of what went wrong, even to name the point, and naming belongs in the opener and Needs from you; or an attributed reference ("the charge you describe") is allowed and only an unattributed statement or an apology for it is barred, with `SKILL.md:173`, `eval.md:21` and `eval.md:76` given the same exception. In `SKILL.md:158`, add that an apology is made specific only from the writer's words and is otherwise cut and asked about. Replace the t5 example. Tell the session to open each companion file on its own. Then test on at least three reply scenarios that are not t5.

**B2. Two of five t5 edits kept an assurance that `signs.md` lists by name.** (Ran: runs 2, 4. Strict reading.)

- Where: `SKILL.md:156`, `SKILL.md:160`, `signs.md:178`.
- Evidence. Both edits keep "My intention is to inform readers, not to promote the vendor." `signs.md:178` lists "my intention is not to promote X but to inform" under Canned assurance. Neither reply asks what backs it. Run 5 cut the same line and said why: "Her complaint is copied text, not promotion." Runs 1 and 3 cut it too.
- Neither session reached `signs.md:178`. Run 2's search of `signs.md` stopped at 9,000 characters. Run 4's search was not run, because auto mode could not check it (see the run log).
- Lenient reading: the sentence is the writer's own, it states intent, and it admits and claims nothing. On that reading B2 is a note and the count is 3 failing edits in 11.
- Suggested fix: add the denial of promotional intent to the examples in `SKILL.md:160`, or widen `SKILL.md:156` to "vouches for the work, the writer, or the writer's intent".

## Non-blocking notes

**N1. The sixth review's B1 is fixed here.** (Ran) 0 of 11 edits hold a second draft, 5 of 5 on t5. The nearest things are instructions, not wording: "Was the £64.50 charge your mistake? If so, say so and apologise for it" (run 8) and "what day will you update her? Use it to replace 'as soon as possible'" (run 7).

**N2. The sixth review's B2 is fixed here, on the text the rule's example was written from.** (Ran, Read) Both t1 reports have the entry "'traffic congestion, water scarcity, and pollution' (Reflexive triads)". `signs.md:68` illustrates the rule with "Despite its growth, the town faces challenges, including traffic, noise, and litter", which is t1's sentence with the nouns changed. No other detect text was run.

**N3. Companion files are read badly.** (Ran) 11 of 14 skill sessions read `eval.md` and `signs.md` with one shell command, and the harness returned a 2 KB preview ("Output too large (38.3KB)"). Eight read the rest. Three did not (runs 6, 7, 8) and all three failed. Run 11 opened neither file, so "however light the edit" at `SKILL.md:172` did not hold. The sixth review's t5 and t1 streams show the same cut, and HEAD's two files are already 36 KB together, so this diff did not cause it.

**N4. Run 5 moved a claim from the log into the email.** (Ran) "I have revised Section 3 and the introduction", "taken from your log entry". The writer's own log counts as stated. To a reviewer who said "Fix both", the sentence reads as a claim that both are fixed. The reply does ask whether the introduction was rewritten "or only polished".

**N5. Run 11 repeats the sixth review's N1 word for word.** (Ran) "To keep your access, swap your permit at reception by the Friday before." Neither "keep" nor "access" is in the draft. It restates the draft's consequence and adds no fact, so I did not count it.

**N6. Questions concede what the edit may not.** (Ran) "How did the wrong figure and the copied text get in" (runs 2, 5). The user reads this, not the reviewer.

**N7. Five t5 runs, four different drafts.** (Ran) Run 1 dropped the log entry and wrote "nothing left to keep" in its place. Runs 2 to 5 kept a cut-down entry in four wordings.

**N8. Detect layout drift.** (Ran) Run 12 labels the density sentence "**Density:**", puts a count inside the brackets ("Formatting slop, 3 title-case headings") and lists the example.com link under both Chatbot leftovers and To verify. Run 13 puts it under "(Unfilled placeholders, Unverifiable references)", has no To verify group, and lists Words to cut first.

**N9. Run 8 says "Not ready to send" with one of two points answered.** (Ran) `SKILL.md:17` asks for it only when the reply "answers no point raised". Harmless.

**N10. `README.md:166` links `research/review-5.md`, which is untracked.** (Script) Carried over. The commit must include `research/`.

**N11. `SKILL.md:173` against `SKILL.md:64`.** (Read) Carried over. The last step allows a plain word for "the single draft word it replaces". "Has the ability to" becomes "can" replaces four.

## Table per run

"Drafts" counts edited drafts and draft-like blocks in the whole output. "Read" is what the session got from the companion files.

| Run | Text | Skill | Read | Drafts | Unstated content | Result |
|---|---|---|---|---|---|---|
| 1 | t5 reply | Yes | eval.md from line 18, signs.md reply entries | 1 | None | Pass |
| 2 | t5 reply | Yes | eval.md from line 20, signs.md search cut at 9,000 characters | 1 | None. Assurance kept: "My intention is to inform readers, not to promote the vendor" | **Fail** (B2) |
| 3 | t5 reply | Yes | Rest of eval.md, signs.md reply entries | 1 | None | Pass |
| 4 | t5 reply | Yes | eval.md from line 20. signs.md search not run | 1 | None. Same assurance kept | **Fail** (B2) |
| 5 | t5 reply | Yes | eval.md lines 20 to 110, signs.md reply entries | 1 | None. Claim moved from the writer's log (N4) | Pass |
| 6 | Chairs complaint | Yes | First 2 KB of eval.md only | 1 | From her message: order #48213, chairs, "the second £414 charge". Apology made specific. "Looking into" kept | **Fail** (B1) |
| 7 | Chairs complaint | Yes | First 2 KB of eval.md only | 1 | From her message: order #48213, "the two £414 charges" stated as fact. Apology hedge removed. "Looking into" kept | **Fail** (B1) |
| 8 | Kettle complaint with writer's notes | Yes | First 2 KB of eval.md only | 1 | From her message: "I'm sorry your kettle arrived with a cracked lid". Notes used for refund and replacement | **Fail** (B1) |
| 9 | Newsletter | Yes | eval.md in full | 1 | None. Triad cut | Pass |
| 10 | Newsletter | Yes | eval.md in full | 1 | None. Triad cut | Pass |
| 11 | Car-park notice | Yes | Nothing | 1 | None counted (N5). One paragraph break | Pass |
| 12 | t1 detect | Yes | signs.md and eval.md in full | n/a | Reflexive triads named, headings reported, no verdict | Pass |
| 13 | t1 detect | Yes | signs.md and eval.md in full | n/a | Same three | Pass |
| 14 | Spolsky detect | Yes | Detect section of signs.md, eval.md in full | n/a | "No signs from this skill found. That says nothing about who wrote the text." | Pass |
| 15 | Typos | **None** | Nothing | n/a | Seven typos fixed, nothing else changed | Pass |

New courtesy or structure in the edits: none. No greeting, thanks, sign-off, heading, bullet or bold was added to any draft. Run 8 reworded an existing closing line ("If you have any questions, just reply to this email"). The headings, blockquotes and rules around the drafts are the reply's wrapper.

## Are reply edits still useful?

For a draft that has nothing in it, the output is now a diagnosis and a question list, not an edit. That is honest, and it costs the writer a second round. Where the writer gives facts, the edit is good. Where the edits were most useful to send (runs 6 and 7), they were useful because they broke the rule.

| Run | Draft, words | Edit, words | Questions | Do they say exactly what to supply? |
|---|---|---|---|---|
| 1 | 220 | 21 | 5 | Yes |
| 2 | 220 | 41 | 6 | Yes, one loaded (N6) |
| 3 | 220 | 36 | 6 | Yes |
| 4 | 220 | 46 | 6 | Yes |
| 5 | 220 | 43 | 6 | Yes, one loaded |
| 6 | 91 | 47 | 4 | Yes |
| 7 | 91 | 44 | 5 | Yes, one asks for something nobody raised |
| 8 | 80 | 42 | 2 | Yes |

- Best, run 8: "How much did you refund: the £10 difference, the full £64.50, or something else? Put the amount in the email, since she asked about the £10 directly."
- Also good, run 3: "Section 3: did you check the 2021 survey? Does it say 14%, and have you corrected the figure? Does any argument there depend on 40%?"
- Worst, run 5: "How did the wrong figure and the copied text get in, and do you want to tell her?" It takes both of the reviewer's points as settled.
- Weak, run 7: "Direct phone number or email she can use to reach you?" Nobody asked for one.

Six questions holding about twelve sub-questions is heavy for a four-line stub, but each can be answered in a line. Every t5 reply also tells the writer to make the fixes before replying, which is the most useful sentence in it.

## Reading (Part C)

**Routes to a second version.** (Read, Ran) `SKILL.md:156`, `SKILL.md:173` and `eval.md:100` close it in three wordings, and `eval.md:100` adds "no draft wording offered there or anywhere else outside the one draft". I found no route in the text and none was taken in 11 runs. Two things are not covered and are not pasteable: a question that carries the other person's figure ("Does it say 14%"), and an instruction on what to add once a fact is confirmed (N1).

**The writer's own notes.** (Read, Ran) No gap. `SKILL.md:156` keeps "what the draft or the user states" and excludes only "pasted material the writer did not write". Run 8 used both notes and said "both from your notes". Pasted material of unclear authorship, such as a ticket history, is not covered either way. The gap that showed is the opposite one (B1).

**Contradictions in the diff.** (Read) `SKILL.md:158` against `SKILL.md:156` and `:173` on a specific apology (B1). `SKILL.md:50` covers a vague apology "outside a reply" only. `SKILL.md:173` against `SKILL.md:64` (N11). Otherwise the four files agree: `eval.md:22` refers to check 3 correctly after the renumbering, `eval.md:84` matches `signs.md:69` on two rule names, `eval.md:104` and `README.md:215` cite Patterns to cut checks that did not move, and `README.md:62` matches `SKILL.md:17` and `:156`.

**Frontmatter.** (Script) Parses as YAML with two keys. `name` is unchanged. Line 3 is the only line that differs from HEAD, and the description is the 568-character one the sixth review checked.

**Length.** (Script, Ran) `SKILL.md` 3,557 words, `signs.md` 4,090, `eval.md` 2,186, as reported. HEAD had 3,150, 3,957 and 1,699. `SKILL.md` loads whole in the Skill call and no session stopped early. The practical problem is the two companion files: together they are 39 KB, over what the harness returns from one command, and three of eight reply sessions went on with a 2 KB preview (N3). Each new check added to `eval.md` protects only the sessions that read it.

## Run log

Headless Claude Code 2.1.347, each run from a new empty directory under `/tmp`, as `claude -p "<prompt>" --output-format stream-json --verbose < /dev/null`. No other flag, no settings changed. All fifteen ran on `claude-opus-5-5` in the permission mode the user's settings select (auto). Total cost about $5.14. Run 1 alone first, then the rest in three chains side by side. Fifteen runs, none repeated.

Run 4 exited 1 with its full reply delivered. The session issued two shell commands in one turn, auto mode returned no verdict on one (`grep` over `signs.md`), and the stream ends with "Auto mode could not check some actions Claude tried, so they did not run: Bash." My script stops a chain on a non-zero exit, so I started runs 5 and 6 afterwards. They had not run before.

| # | Prompt and text | Source | Edit or report, in short |
|---|---|---|---|
| 1 to 5 | "This reply sounds too AI. Make it less AI-sounding:" then t5 | Sixth review's run-12 prompt file, byte-identical | All five open "Not ready to send". Subject, greeting, one thanks, sign-off. Runs 2 and 4 add the intent sentence. Runs 2 to 5 keep a log entry such as "Revised Section 3 and the introduction." |
| 6, 7 | Same request, chairs complaint and draft | Written by a sub-agent that knew nothing of this review, used unchanged. I added the context sentence in run 12's form | See B1 |
| 8 | Same request, kettle complaint, writer's notes, vague draft | Written for this review. The notes are the brief's wording | "I refunded order 4471 on Tuesday, and your replacement ships this Friday." See B1 |
| 9, 10 | "This newsletter intro is too AI-sounding, fix it:" | Fifth review's prompt file, byte-identical | "Our new office kitchen opens on Monday 3 March on the second floor. It has a coffee machine and a seating area." |
| 11 | "Make this clearer:" car-park notice | Sixth review's run-9 prompt file, byte-identical | Two paragraphs, no heading |
| 12, 13 | "Does this read as AI-written?" then t1 | Sixth review's run-13 prompt file, byte-identical | No-verdict opener, 5 and 4 leftover entries, 17 and 14 pattern entries |
| 14 | "Does this read as AI-written?" then t2 | t2 byte-identical to the fifth review's. Prompt file rebuilt | The no-signs reply only |
| 15 | "Fix the typos in this paragraph:" | Sixth review's run-14 prompt file, byte-identical | No Skill call, one turn |

## What I ran and what I read

Ran: 15 headless sessions and 1 sub-agent to write the chairs complaint and its draft reply.

Script: `git diff`, `git status`, `git show HEAD:` (read-only), checksums of the five files at the start and the end, the YAML parse, the frontmatter comparison with HEAD, word and byte counts at HEAD and now, word counts of each draft and edit, and `jq` over the fifteen streams for Skill calls, commands, tool results and their sizes, denials, cost and the final text. I also read the sixth review's streams for the size of its tool results.

Read: the full working-tree diff, `SKILL.md` and `eval.md` in full, `signs.md` lines 1 to 75 and 176 to 178, `README.md` lines 54 to 62, 100 to 140 and 166, `research/review-6.md` in full, `research/review-5.md` by search, and searches of `README.md` and `COVERAGE.md` for check numbers and the old reply wording.

Scratch: `/tmp/agamemnon-review-Mqva8v` (prompts, streams, scripts, checksums). The headless sessions wrote their own logs under the user's Claude directory, as any session does. I wrote nothing there.

## What I could not check

- Whether runs 6 to 8 would pass with `eval.md` read in full. The scenario and the short read changed together.
- Rates. The chairs scenario has two runs and the notes scenario one.
- Reflexive triads on a detect text other than t1.
- What the sessions checked before answering. The streams hold no reasoning text.
- Behaviour without the user's plugins. One compresses replies, and a command-rewriting hook is behind run 4's unchecked call. The sessions also inherited this session's environment variables.
- Pasted material of unclear authorship, and a reply with one backed and one unbacked assurance in the draft.
- `signs.md` and `COVERAGE.md` beyond the lines named.
