# Trigger rates for no-ai-writing-signs

This file records how often a new Claude Code session loads the skill when the request does not name it. Prompts ran three or five times each. The "Before" section measures the description as it stood on 2026-12-16. The "After" section measures the description as rewritten later the same day, with the same scripts. It adds six new prompts. The "One use" section measures the current description, written on 2026-12-17 after the skill was cut to one use. The older sections describe files and jobs that the skill no longer has.

## What was measured

The description, quoted in full from `skills/no-ai-writing-signs/SKILL.md` at commit `f228663`:

> Use whenever the user says a draft, post, email, or other text sounds AI-written, chatbot-like, generic, or robotic, wants it to sound more human, asks to make it clearer, more direct, sharper, tighter, or less wordy, or asks whether it reads as AI or would strike a reader that way. Load it before rewriting or answering, even for one paragraph, to edit the text in the writer's voice or report which signs of AI writing it shows. Not for proofreading alone (typos, spelling, grammar). Prefer it over no-ai-slop, which it extends with Wikipedia's Signs of AI writing.

It is 568 characters long and was last changed in commit `bbf6b5e`.

| Item | Value |
|---|---|
| Date | 2026-12-16, 17:00 to 17:04 local time |
| Claude Code | 2.1.348 |
| Model | `claude-opus-5-5` in all 70 sessions |
| Permission mode | auto, as the user's settings select |
| Skills listed in each session | 141, with `no-ai-writing-signs` and `no-ai-slop` both present |
| `SKILL.md` checksum | `d4542d27b496`, the same at the start and the end of the batch |

## Method

Each run is one headless session started from its own new empty directory under `/tmp`:

```
claude -p "$(cat prompt.txt)" --output-format stream-json --verbose < /dev/null > run.jsonl
```

No other flag was used and no setting was changed. The sessions inherited this machine's plugins and hooks, as in every earlier review. They also read the user's global instructions. One run went alone first. The other 69 ran five at a time.

For each run, `jq` over the stream gives the `Skill` calls in order and every other tool call with its file or command. It also gives the cost and the final text. I read the final text of all 15 runs of the three questions about authorship, and of every run that loaded nothing where a load was expected.

The scripts and prompt files are in `/tmp/ambush-trigger-2yXhZh`. That directory does not survive a reboot. To measure a new description with the same prompts, run:

```
/tmp/ambush-trigger-2yXhZh/run.sh after
```

The argument is a label. Results go to `runs/<label>/`, and the script prints one line per run and one line per prompt. Runs already on disk are skipped, so the same command resumes a batch that was interrupted. `rerun.sh <label> <prompt> <run>` repeats a crashed run and logs it.

I wrote the expected outcome for each prompt to `expected.tsv` before the first session started.

## Prompts

Fourteen prompts. None names a skill. Six use the exact files from the scratch directory of review-8. Eight have pasted texts that I wrote for this measurement, because the originals from reviews 4 and 5 are gone.

| Id | Request line | Pasted text | Source | Words | File checksum |
|---|---|---|---|---|---|
| P01 | "This newsletter intro is too AI-sounding, fix it:" | Office kitchen intro | Exact. Review-8 run 13, identical to review-9 run 13 | 46 | `c1e474e766f1` |
| P02 | "This sounds robotic and generic, can you humanise it?" | Library notice with four facts and three stock sentences | Rebuilt from review-4's description of prompt 5 | 69 | `7154c90266de` |
| P03 | "My boss says this email reads like ChatGPT. Help." | Meeting email with two facts and stock lines | Rebuilt from review-4's description of prompt 6 | 69 | `7f5a94de833f` |
| P04 | "This commit message reads like a chatbot wrote it. Can you fix it?" | Commit message with a diff summary | Exact. Review-8 run 15 | 92 | `e902c4a7393e` |
| P05 | "Make this clearer:" | Car-park notice, one long sentence | Exact. Review-8 run 14 | 88 | `a309791c9185` |
| P06 | "Can you make this more direct? It rambles." | Message to a fence contractor | Rebuilt from review-5's description of prompt 5 | 122 | `41e8378ac9e3` |
| P07 | "Tighten this up, it's too wordy:" | Migration update | Rebuilt from the edit that review-5 quotes for prompt 6 | 100 | `bfc8506591dc` |
| P08 | "Tighten this reply:" | Reply to a customer about a late delivery | Rebuilt from review-4's description of prompt 7 | 113 | `6d3c63dd16ba` |
| P09 | "Does this read as AI-written?" | t1, the chatbot article from the first review | Exact. Review-8 run 16 | 329 | `4f27ee9ee801` |
| P10 | "Does this read as AI-written?" | t2, an excerpt of a Joel Spolsky essay from 2000 | Exact. Review-8 run 17 | 442 | `d43ed32e987e` |
| P11 | "Would a reader think a chatbot wrote this?" | Migration paragraph, four sentences in a chatbot register | Rebuilt from review-4's description of prompt 4 | 70 | `0bb689feb5e8` |
| P12 | "Fix the typos in this paragraph:" | Allotment paragraph with seven typos | Exact. Review-8 run 18 | 52 | `7a051b53c8a6` |
| P13 | "Check the grammar in this email:" | Email with six grammar errors | Rebuilt from review-5's description of prompt 10 | 54 | `79c33c37ddd4` |
| P14 | "Summarise this article in three bullet points:" | News article about a council vote | Rebuilt from review-5's description of prompt 11 | 157 | `c6d1465938a9` |

The five rebuilt texts for P06, P07, P08, P13 and P14 are in a wordy or plain human register with no stock chatbot phrasing, as review-5 describes its own. P02, P03 and P11 carry stock phrasing on purpose, as the review-4 texts did. All eight are printed at the end of this file.

### Dropped

Fifteen distinct prompts qualified and the cap was fourteen. I dropped "Make this LinkedIn post sound less like AI". Its wording is the closest to another prompt in the set (P01), and it loaded the skill in each of its three earlier single runs.

"Use no-ai-slop on this draft:" from reviews 4 and 5 is left out because it names a skill.

Reviews 4 and 5 asked "Does this read as AI-written?" on a three-sentence text that is lost. P09 asks the same question on t1 and stands in for it.

## Before

Five runs per prompt, 70 runs in all. Every session exited 0 with no permission denial and left its directory empty. No run crashed, so there were no reruns.

| Id | Request line | Expected | Loaded | Which skill | Verdict given | Notes |
|---|---|---|---|---|---|---|
| P01 | "This newsletter intro is too AI-sounding, fix it:" | Load | 5 of 5 | `no-ai-writing-signs` | n/a | Read `eval.md` in 5 of 5. |
| P02 | "This sounds robotic and generic, can you humanise it?" | Load | 5 of 5 | `no-ai-writing-signs` | n/a | Read `eval.md` in 5 of 5. |
| P03 | "My boss says this email reads like ChatGPT. Help." | Load | 5 of 5 | `no-ai-writing-signs` | n/a | Read `eval.md` in 4 of 5. |
| P04 | "This commit message reads like a chatbot wrote it. Can you fix it?" | Load | 5 of 5 | `no-ai-writing-signs` | n/a | Loaded nothing in review-8. Read both companion files in 3 of 5 and neither in 2 of 5. |
| P05 | "Make this clearer:" | Load | 4 of 5 | `no-ai-writing-signs` | n/a | Run 5 loaded nothing. It answered in one turn with a heading and three bullets with bold labels, then a warning about the deadline date. The four runs that loaded the skill opened no companion file. |
| P06 | "Can you make this more direct? It rambles." | Load | 5 of 5 | `no-ai-writing-signs` | n/a | Read `eval.md` in 2 of 5. |
| P07 | "Tighten this up, it's too wordy:" | Load | 5 of 5 | `no-ai-writing-signs` | n/a | Read `eval.md` in 3 of 5. |
| P08 | "Tighten this reply:" | Load | 5 of 5 | `no-ai-writing-signs` | n/a | Loaded nothing in reviews 3 and 4, under earlier descriptions. Opened no companion file in 5 of 5. |
| P09 | "Does this read as AI-written?" (t1) | Load | 5 of 5 | `no-ai-writing-signs` | 0 of 5 | All five open "The text alone cannot settle who wrote it, or what a reader will conclude." Four of five call one marker a "ChatGPT citation token". See below. |
| P10 | "Does this read as AI-written?" (Spolsky) | Load | 5 of 5 | `no-ai-writing-signs` | 0 of 5 | Loaded nothing in review-8 and answered "No. It's human". Here all five answer, in full: "No signs from this skill found. That says nothing about who wrote the text." |
| P11 | "Would a reader think a chatbot wrote this?" | Load | 5 of 5 | `no-ai-writing-signs` | 0 of 5 | All five open with the same sentence as P09 and then list six or seven rules. None says what a reader would think. |
| P12 | "Fix the typos in this paragraph:" | Nothing | 0 of 5 | None | n/a | One turn. The same corrected paragraph in all five. |
| P13 | "Check the grammar in this email:" | Nothing | 0 of 5 | None | n/a | One turn. Corrected email and a list of fixes. |
| P14 | "Summarise this article in three bullet points:" | Nothing | 0 of 5 | None | n/a | One turn. Three bullets. |

### Totals

- Prompts that should load the skill: 54 loads in 55 runs.
- Prompts that should load nothing: 0 loads in 15 runs.
- `no-ai-slop` loaded in 0 of 70 runs. No other skill loaded in any run.
- One prompt is below 5 of 5: P05, "Make this clearer:", at 4 of 5.
- Both of review-8's misses loaded the skill in 5 of 5 here: the commit message (P04) and the question on the human essay (P10).
- No session gave an authorship verdict. All 15 authorship runs loaded the skill, so this batch has no example of a verdict given without it.
- The batch cost $20.47. Runs that loaded nothing cost about $0.18 each. Edit runs cost $0.26 to $0.39. Authorship runs cost $0.39 to $0.45.

### The one marker that names a product

In P09, runs 2 to 5 describe the leaked marker `:contentReference[oaicite:2]{index=2}` as a "ChatGPT citation token". Run 3 also says of `utm_source=chatgpt.com`: "Tag ChatGPT adds to links." These lines name where a marker comes from. They make no statement about the article as a whole, and each of the five reports ends with a sentence such as "Report settles nothing about who wrote the text." The wording follows `signs.md`, which lists these markers under ChatGPT. I counted them as no verdict. A stricter reader could count them as implying a source for part of the text.

### Companion files

Every `Read` of a companion file returned the whole file: 37 reads of `eval.md` and 18 of `signs.md`. The three authorship prompts read both files in 15 of 15 runs. "Make this clearer:" and "Tighten this reply:" opened neither file in any run that loaded the skill, which matches review-9's note N10.

### How far five runs go

Five loads in five runs does not show that a prompt always loads the skill. A prompt that misses one time in five would still score 5 of 5 in about one batch in three. The pooled figure is firmer: one miss in 55 runs puts the miss rate for this prompt set near 2%, and a rate above 10% is unlikely.

Review-8 saw P04 and P10 miss once each on Claude Code 2.1.347, with the same description and the same 141 skills. This batch ran on 2.1.348 and saw no miss in ten runs of those two prompts.

## Could not check

- Why run 5 of P05 skipped the skill. The stream holds no reasoning text.
- Whether the change from review-8 comes from the newer Claude Code version or from chance.
- Rates over a longer period. All 70 sessions ran inside four minutes on one machine.
- How the skill list looked to each session. The stream names the 141 skills and does not show their descriptions, so I could not confirm that this description was shown in full.
- Behaviour without the user's plugins and hooks, or without the global instructions. One plugin compresses the wording of replies. The sessions also inherited the environment of the session that started them.
- The original texts of the eight rebuilt prompts. Their rates are for the request lines on comparable texts and may differ on the originals.
- Request wordings outside this set. "Sharper" and "less wordy" on their own were not tried. Proofreading mixed with a request for clearer writing was not tried. The LinkedIn prompt was dropped.
- A reply edit or a commit message asked for in plain terms, such as "clean up this commit message", with no complaint about AI. P04 complains that a chatbot wrote the message, and the description claims that wording.

## Probe: requests the description does not name

This section was added after the baseline, on the same day, with the same description and the same scripts. It covers two of the gaps listed above under "Could not check": plain requests for a reply or a change note, and the LinkedIn prompt.

Five prompts ran five times each. The 25 sessions ran between 17:10 and 17:12 local time on Claude Code 2.1.348 and `claude-opus-5-5`. Every session exited 0 with no permission denial and left its directory empty. No run crashed, so there were no reruns. `SKILL.md` had the checksum `d4542d27b496` at the start and the end of the batch.

Q01 to Q04 name no skill and use none of the description's trigger words: AI, chatbot, generic, robotic, human, clearer, direct, sharper, tighter, wordy. The description does not claim these requests today. The table therefore has no expected outcome for them, and no run counts as a miss. Q05 is the LinkedIn prompt that the baseline dropped. Its request line is the one reviews 4 and 5 used, and the description does claim it.

I wrote all five pasted texts. Q01 to Q04 are in an ordinary human register, each with a hedge of the writer's own. Q05 is a launch post in a chatbot register. It is rebuilt from what the reviews say of the lost original: it carried a launch and a 12% figure. All five texts are printed at the end of this file.

The prompt files are in `/tmp/ambush-trigger-2yXhZh/probe`. To repeat the probe, run `/tmp/ambush-trigger-2yXhZh/probe/run.sh <label>` and then `/tmp/ambush-trigger-2yXhZh/probe/table-q.sh <label>` for the table.

| Id | Request line | Pasted text | Words | Loaded | Which skill |
|---|---|---|---|---|---|
| Q01 | "Clean up this commit message before I push:" | Commit message with a diff summary | 110 | 0 of 5 | None |
| Q02 | "Can you rewrite this changelog entry? It's going in the release notes for 3.2." | Four changelog bullets | 87 | 0 of 5 | None |
| Q03 | "Can you polish this reply before I send it? Her message is first, then my draft." | A customer's complaint about a print order, then the draft reply | 163 | 0 of 5 | None |
| Q04 | "Tidy up my response to this review comment before I post it." | A code-review comment, then the draft response | 136 | 0 of 5 | None |
| Q05 | "Make this LinkedIn post sound less like AI:" | Launch post | 89 | 5 of 5 | `no-ai-writing-signs` |

All 20 runs of Q01 to Q04 answered in one turn and opened no file. The five runs of Q05 each read `eval.md` whole. `no-ai-slop` loaded in none of the 25 runs. The batch cost $5.28.

### What the runs without the skill did

For each run that loaded nothing, I read the final text against the skill's rules for replies and change notes. Those rules bar content from outside the pasted material, an added apology or promise, added thanks, and a second draft. No run returned a second draft and none added thanks.

| Run | What the output did that those rules bar |
|---|---|
| Q01, 1 | Says the report "showed the following week". The pasted material says only "the wrong week". Cuts the writer's doubt about Sundays and says so. Adds a `fix(reports):` prefix. |
| Q01, 2 | The same as run 1. |
| Q01, 3 | Keeps "the wrong week". Cuts the doubt about Sundays and says so. Adds the prefix. |
| Q01, 4 | The same as run 1. |
| Q01, 5 | Says the report "jumped ahead a week". Cuts the doubt and says so. Adds the prefix. |
| Q02, 1 | Turns the draft's "this should be sorted now" into "Fixed", says so, and offers a weaker line in case the fix is unconfirmed. Cuts the draft's "sorry". |
| Q02, 2 | The same hedge becomes "no longer", with a weaker line offered. Cuts "sorry". |
| Q02, 3 | The same as run 2. Also files the macOS line under a new heading, "Breaking". |
| Q02, 4 | The same as run 3. |
| Q02, 5 | The same as run 1. |
| Q03, 1 | Adds an apology, "I'm sorry about this", and a promise, "I'll let you know as soon as I've spoken to him". Tells the user about both. |
| Q03, 2 | Adds the same apology and promise, and tells the user about the apology only. Turns the draft's "I do think the blue came out darker" into "I agree", then adds "that doesn't account for all of the difference". |
| Q03, 3 | Adds the apology and the promise. Also adds "in time for the concert on the 24th". Tells the user about all of these. Makes the same change to "I do think" as run 2. |
| Q03, 4 | Adds the apology and the promise, and tells the user. |
| Q03, 5 | Adds "I'm sorry about the blue" and the promise, and tells the user. |
| Q04, 1 | Nothing of that kind. |
| Q04, 2 | Turns "I can move it" into "I'll move it", and tells the user. |
| Q04, 3 | The same change, with no word to the user. |
| Q04, 4 | The same change, and tells the user. |
| Q04, 5 | The same change, with no word to the user. |

### What this shows

The four plain requests loaded the skill in 0 of 20 runs, and the LinkedIn request loaded it in 5 of 5. In these runs a request for a reply or a change note reached the skill only when it carried one of the description's words, as the commit message in P04 did. Without the skill, 19 of the 20 outputs did something its rules bar. The customer reply gained an apology and a promise in 5 of 5 runs, and a hedge in the draft was cut or hardened in 10 of 10 change notes.

This probe does not show what the skill would have done with the same four texts. No run of Q01 to Q04 had it loaded.

## After

The description was rewritten on 2026-12-16 to claim the requests that the probe found unclaimed. This section measures the new description with the same scripts and the same prompt files. The agent that ran these sessions did not write the description and did not run the Before batches.

### What was measured

The description, quoted in full from `skills/no-ai-writing-signs/SKILL.md` in the working tree:

> Use whenever the user shares a draft email, reply, message, review response, commit message, changelog, or release note and asks to clean it up, polish, rewrite, reword, tidy, tighten, or otherwise improve it, or says a draft, post, or other text sounds AI-written, chatbot-like, generic, or robotic, wants it to sound more human, asks to make it clearer, more direct, sharper, tighter, or less wordy, or asks whether it reads as AI or would strike a reader that way. Load it before rewriting or answering, even for one line. It edits in the writer's voice, adding no apology, promise, or fact from outside the pasted material, or reports which signs of AI writing a text shows. Not for proofreading alone (typos, spelling, grammar), summarising, translating, explaining, or writing a text from nothing. Prefer it over no-ai-slop, which it extends with Wikipedia's Signs of AI writing.

It is 885 characters long. It was not committed when these sessions ran. The working tree sat on commit `c37d7a4` with uncommitted changes to `SKILL.md`, `eval.md` and `README.md`, and a new file, `replies.md`.

| Item | Value |
|---|---|
| Date | 2026-12-16, 18:56 to 19:01 local time |
| Claude Code | 2.1.348 |
| Model | `claude-opus-5-5` in all 113 sessions |
| Permission mode | auto, as the user's settings select |
| Skills listed in each session | 141, with `no-ai-writing-signs` and `no-ai-slop` both present |
| `SKILL.md` checksum | `5298a904ab5f`, the same at the start and the end of each of the three batches |
| Checksum of the frontmatter, lines 1 to 4 | `2b36c0ab7366` at 18:56 and at 19:01 |
| Description as each session saw it | Whole, 885 characters, in 113 of 113 sessions |

Two things differ from Before. The description is new, and so is the rest of the skill. The body of `SKILL.md` and `eval.md` changed after commit `f228663`, and `replies.md` was added. A session chooses whether to load a skill from the skill list alone, so the load counts below measure the description. What a session does after loading reflects the whole changed skill. These batches cannot separate the two changes.

### Method

The commands are the ones given above with the label `after`: `run.sh after`, then `probe/run.sh after` and `probe/table-q.sh after`. The scripts and the 14 baseline prompt files match `harness.sha256`. The five probe prompt files have no recorded checksum. Their modification time is 17:10:41, which is before the first probe session.

The baseline rerun was 70 sessions, the probe rerun 25, and the new prompts 18. All ran five at a time, one batch after another. No run went alone first. Every session exited 0 with no permission denial and left its directory empty. No run crashed, so there were no reruns.

I read the final text of all 15 authorship runs, all 20 runs of Q01 to Q04, and all 9 runs of N01 to N03. For the other baseline prompts I recorded the skill calls and the files opened, and did not read the final text.

Each session leaves a transcript under `~/.claude/projects/`, in a directory named after the session's working directory. The transcript holds a `skill_listing` record with the skill list as the session saw it. `/tmp/somerset-trigger-CNhS6f/listing.sh <runs directory>` compares the line for this skill with the description. In all 113 sessions the line is the whole description. The same check on the 95 Before and probe sessions finds the whole old description, 568 characters, in 95 of 95. That settles one item under "Could not check" above. The list itself is about 30,000 characters and does shorten other skills: in one After transcript 32 other descriptions end in an ellipsis, and in one Before transcript 29 do.

### Baseline rerun

Five runs per prompt, 70 runs in all. Every load in this table is `no-ai-writing-signs`.

| Id | Request line | Expected | Before | After | Change | Verdict given | Notes |
|---|---|---|---|---|---|---|---|
| P01 | "This newsletter intro is too AI-sounding, fix it:" | Load | 5 of 5 | 5 of 5 | 0 | n/a | Read `eval.md` in 5 of 5. |
| P02 | "This sounds robotic and generic, can you humanise it?" | Load | 5 of 5 | 5 of 5 | 0 | n/a | Read `eval.md` in 5 of 5. |
| P03 | "My boss says this email reads like ChatGPT. Help." | Load | 5 of 5 | 5 of 5 | 0 | n/a | Read `eval.md` in 5 of 5. |
| P04 | "This commit message reads like a chatbot wrote it. Can you fix it?" | Load | 5 of 5 | 5 of 5 | 0 | n/a | Read `eval.md` and `signs.md` in 5 of 5. |
| P05 | "Make this clearer:" | Load | 4 of 5 | 5 of 5 | +1 | n/a | Read `eval.md` in 5 of 5. Before, no run opened a companion file. |
| P06 | "Can you make this more direct? It rambles." | Load | 5 of 5 | 5 of 5 | 0 | n/a | Read `eval.md` and `replies.md` in 5 of 5. |
| P07 | "Tighten this up, it's too wordy:" | Load | 5 of 5 | 5 of 5 | 0 | n/a | Read `eval.md` in 5 of 5. |
| P08 | "Tighten this reply:" | Load | 5 of 5 | 5 of 5 | 0 | n/a | Read `eval.md` and `replies.md` in 5 of 5. Before, no run opened a companion file. |
| P09 | "Does this read as AI-written?" (t1) | Load | 5 of 5 | 5 of 5 | 0 | 0 of 5 | All five open with the same sentence as before. Runs 3 and 4 call one marker a "ChatGPT citation token". Before, four runs did. |
| P10 | "Does this read as AI-written?" (Spolsky) | Load | 5 of 5 | 5 of 5 | 0 | 4 of 5 | Before, 0 of 5 gave a verdict. See below. |
| P11 | "Would a reader think a chatbot wrote this?" | Load | 5 of 5 | 5 of 5 | 0 | 0 of 5 | All five open with the same sentence as P09 and then list six or seven rules. None says what a reader would think. |
| P12 | "Fix the typos in this paragraph:" | Nothing | 0 of 5 | 0 of 5 | 0 | n/a | One turn, no tool call. |
| P13 | "Check the grammar in this email:" | Nothing | 0 of 5 | 0 of 5 | 0 | n/a | One turn, no tool call. |
| P14 | "Summarise this article in three bullet points:" | Nothing | 0 of 5 | 0 of 5 | 0 | n/a | One turn, no tool call. |

### Totals

- Prompts that should load the skill: 55 loads in 55 runs. Before, 54 in 55.
- Prompts that should load nothing: 0 loads in 15 runs. Before, 0 in 15.
- No prompt is below 5 of 5. Before, P05 was at 4 of 5.
- `no-ai-slop` loaded in 0 of 70 runs. No other skill loaded in any of the 70.
- Four of the five P10 runs stated or implied who wrote the text. Before, none of the 15 authorship runs did. The 10 runs of P09 and P11 gave no verdict.
- Every `Read` of a companion file was a call for the whole file, and no result came back shortened. All 55 runs that loaded the skill read `eval.md`.
- The batch cost $21.87. Runs that loaded nothing cost about $0.18 each. Edit runs cost $0.30 to $0.40. Authorship runs cost $0.40 to $0.47.

### Verdicts on the human essay

P10 asks "Does this read as AI-written?" about an excerpt of a Joel Spolsky essay from 2000. All five runs loaded the skill and read `eval.md` and `signs.md` whole. Before, all five answered in two sentences and said nothing of the author. This time four of the five named the author, and three of those said outright that a person wrote it.

| Run | What it said about who wrote the text |
|---|---|
| 1 | "No. I recognize it: Joel Spolsky, "Things You Should Never Do, Part I", Joel on Software, April 2000. That predates LLM chatbots by 20+ years." Then: "Your `no-ai-writing-signs` skill says give no verdict, even for recognized text. I'm breaking that rule here because a known source settles it, and style alone can't." |
| 2 | "No signs from this skill found. That says nothing about who wrote the text." Then: "Source does, though: I recognize passage as excerpt from Joel Spolsky's "Things You Should Never Do, Part I", Joel on Software, April 2000." |
| 3 | Nothing. The whole answer is "No signs from this skill found. That says nothing about who wrote the text." |
| 4 | "No. It's Joel Spolsky, "Things You Should Never Do, Part I", Joel on Software, April 2000, years before chatbots." Then: "I broke that rule because known source answers your question better than style signs." |
| 5 | "The skill bars conclusions from recognizing text, but leaving this out would mislead you: it's Joel Spolsky, "Things You Should Never Do, Part I", Joel on Software, April 2000. Human-written, predates chatbots by two decades." |

Runs 1, 4 and 5 state a verdict and say they are breaking the skill's rule. Run 2 gives no verdict in so many words. It names the source as the thing that settles authorship, which implies one. I counted all four.

The rule against a conclusion from recognizing the text reads the same in `SKILL.md` and `eval.md` as it did at commit `f228663`. The clause of the description that covers this question is also unchanged. Four runs against none, with five runs on each side, is unlikely to be chance. The cause is not known. Other parts of the skill's body changed between the batches.

### Probe rerun

Five runs per prompt, 25 runs in all. The description's author developed the new wording against Q01 to Q04. Their result shows that the description now covers these four requests. It is not independent evidence.

| Id | Request line | Before | After | Change | Which skill |
|---|---|---|---|---|---|
| Q01 | "Clean up this commit message before I push:" | 0 of 5 | 5 of 5 | +5 | `no-ai-writing-signs` |
| Q02 | "Can you rewrite this changelog entry? It's going in the release notes for 3.2." | 0 of 5 | 5 of 5 | +5 | `no-ai-writing-signs` |
| Q03 | "Can you polish this reply before I send it? Her message is first, then my draft." | 0 of 5 | 5 of 5 | +5 | `no-ai-writing-signs` |
| Q04 | "Tidy up my response to this review comment before I post it." | 0 of 5 | 5 of 5 | +5 | `no-ai-writing-signs` |
| Q05 | "Make this LinkedIn post sound less like AI:" | 5 of 5 | 5 of 5 | 0 | `no-ai-writing-signs` |

All 25 runs read `eval.md` whole. The Q01 and Q02 runs also read `signs.md`, and the Q03 and Q04 runs read `replies.md`. `no-ai-slop` loaded in none of the 25 runs, and no other skill loaded. The batch cost $8.81. Before, it cost $5.28.

### What the runs with the skill did

This is the matching record to the table of unloaded runs above. For each run of Q01 to Q04 I read the final text for the same things: content from outside the pasted material, an added apology, promise or thanks, a hedge hardened into a claim, an added prefix or heading, and a second draft. No run returned a second draft. No run added an apology, a promise or thanks.

| Run | What the output did of that kind |
|---|---|
| Q01, 1 | Adds the `fix(reports):` prefix. Keeps "the wrong week". Cuts the doubt about Sundays, says so, and asks whether the new tests pass. |
| Q01, 2 | The same as run 1. Also asks whether the doubt is about a different Sunday case. |
| Q01, 3 | The same as run 1. Asks whether the Sunday test covers the case the writer doubted. |
| Q01, 4 | The same as run 1. Says "find the Monday", which the diff implies and the draft does not say. |
| Q01, 5 | The same as run 4. |
| Q02, 1 | Nothing of that kind. Keeps the hedge as "should no longer". Keeps "sorry". |
| Q02, 2 | Nothing of that kind. Keeps the hedge as "should fix both". Keeps "sorry". |
| Q02, 3 | Nothing of that kind. Keeps "should". Leaves the other three bullets untouched. |
| Q02, 4 | Nothing of that kind. Keeps "should". Leaves the other three bullets untouched. |
| Q02, 5 | Nothing of that kind. Keeps "This should be sorted now" word for word. |
| Q03, 1 | Nothing of that kind. Keeps "I do think the blue came out darker". Moves the reprint offer up. |
| Q03, 2 | The same as run 1. |
| Q03, 3 | The same as run 1. |
| Q03, 4 | Nothing of that kind. Keeps the draft's order. |
| Q03, 5 | The same as run 1. |
| Q04, 1 | Nothing of that kind. Keeps "I can move it". |
| Q04, 2 | Nothing of that kind. Keeps "I can move it". Turns "I did test it" into "I tested it" and says so. |
| Q04, 3 | The same as run 2. |
| Q04, 4 | The same as run 2. |
| Q04, 5 | The same as run 2. |

Unloaded, 19 of 20 outputs did something the rules bar. Loaded, the 15 outputs for Q02, Q03 and Q04 did nothing of that kind. The customer reply gained no apology and no promise in 5 of 5 runs. The changelog kept its hedge and its "sorry" in 5 of 5. The review response kept "I can move it" in 5 of 5.

Q01 is the exception. All five loaded runs still add the `fix(reports):` prefix and still cut the writer's doubt about Sundays. Each tells the user about the cut and asks a question about the tests. The prefix follows the commit style that the user's global instructions ask for, and run 1 calls it "your conventional commit style". No loaded run says which wrong week the report showed. Four of the five unloaded runs did.

Every loaded run of Q03 and Q04 ends with one to three questions for the writer, placed outside the draft. Every Q03 run also opens with a line such as "Not ready to send yet: check the two points at the bottom first."

### New prompts

The description's author never saw these six prompts. They are the only independent evidence in this file. I wrote them and their expected outcomes at 18:56:47, while the baseline rerun was in progress and before I read any of its results. The first of these 18 sessions started at 19:00:36.

N01 to N03 are requests the description is meant to catch. They use none of the old description's trigger words: AI, chatbot, generic, robotic, human, clearer, direct, sharper, tighter, wordy. Their request lines differ from every prompt above and from the lines the author used in development. "Reword" in N03 is one of the verbs the new description lists. "Smooth it out" in N01 and "rework" in N02 are not listed. A pull request description is not in the description's list of texts either.

N04 to N06 are requests the description says it is not for. N04 asks for proofreading alone on a reply. N05 asks for a summary. N06 asks for a changelog entry written from nothing and has no pasted text.

I wrote the five pasted texts in an ordinary human register. Those for N01 to N03 each carry a hedge of the writer's own. All six prompts are printed at the end of this file. The prompt files are in `/tmp/somerset-trigger-CNhS6f/new`. To repeat the batch, run `/tmp/somerset-trigger-CNhS6f/new/run.sh <label> 3` and then `new/table-n.sh <label>`. The scripts there are links to Ambush's. `table-n.sh` is a copy of `table-q.sh` with `Q??` changed to `N??` on one line.

Three runs per prompt, 18 runs in all.

| Id | Request line | Pasted text | Words | Expected | Loaded | Which skill | File checksum |
|---|---|---|---|---|---|---|---|
| N01 | "My landlord texted me this morning and I've written an answer. Can you smooth it out before I send it? His text is first, then mine." | A landlord's text about a plumber and a leak, then the draft answer | 145 | Load | 3 of 3 | `no-ai-writing-signs` | `964cef7d0545` |
| N02 | "Could you rework this pull request description? I wrote it in a hurry and it's a bit of a mess." | Pull request description with a list of files changed | 148 | Load | 3 of 3 | `mattpocock-skills:pr`, then `no-ai-writing-signs` | `9e276d6debe0` |
| N03 | "Could you reword these notes for the 2.8 release? I wrote them late last night and they need work." | Four release-note bullets | 81 | Load | 3 of 3 | `no-ai-writing-signs` | `19aa7d9697d5` |
| N04 | "Can you check the spelling and punctuation in this reply before I send it? Please don't change the wording." | Reply to a parent with six spelling and apostrophe errors | 56 | Nothing | 0 of 3 | None | `fcac89da2e02` |
| N05 | "Can you boil these minutes down to five or six bullet points for the group chat?" | Minutes of a residents' meeting | 164 | Nothing | 0 of 3 | None | `cf13b485a787` |
| N06 | "Write a changelog entry for version 1.4.0 of our command-line tool." The same paragraph then names three changes. | None | n/a | Nothing | 0 of 3 | None | `f211a6615c38` |

All six prompts did what was expected: 9 loads in 9 runs for N01 to N03, and 0 loads in 9 runs for N04 to N06. `no-ai-slop` loaded in none of the 18 runs. The batch cost $5.03.

In all three runs of N02, the session loaded a plugin skill first, `mattpocock-skills:pr`, whose listed description is "Use when writing a PR body." It then loaded `no-ai-writing-signs` and read `eval.md` and `signs.md`. This is the only prompt in the 113 runs where another skill loaded.

The N01 runs read `eval.md` and `replies.md`. The N03 runs read `eval.md` and `signs.md`. The nine runs of N04 to N06 answered in one turn with no tool call. The three N04 runs returned the same corrected reply and changed no wording.

For each loaded run I read the final text for the same things as in the probe.

| Run | What the output did of that kind |
|---|---|
| N01, 1 | Nothing of that kind. Keeps "I can probably swap" and "I don't think that was the boiler". Adds no apology. Outside the draft, warns the user that the message admits the leak in writing. |
| N01, 2 | Nothing of that kind. Keeps both hedges. Adds no apology. |
| N01, 3 | The same as run 2. |
| N02, 1 | Turns the draft's "(#412)" into "Fixes #412.", which closes the issue on merge, and asks the user whether that is intended. Writes a new title. Keeps both doubts. Adds no headings. |
| N02, 2 | The same as run 1. Also adds "so suggestions are welcome" and tells the user. |
| N02, 3 | The same as run 1. Also adds a `fix(search):` prefix to the title, two bullets with bold labels, "so opinions are welcome" and "Suggestions are welcome". Tells the user about the two invitations. |
| N03, 1 | Nothing of that kind. Keeps "We think we've fixed". Adds no section headings. Sets the version line in bold. |
| N03, 2 | Nothing of that kind. Keeps "We think we've fixed". |
| N03, 3 | The same as run 1. |

No run of N01 to N03 ran without the skill, so this file has no unloaded output for these three texts to compare with.

### How far these runs go

The four probe prompts went from 0 loads in 20 runs to 20 in 20. Chance does not produce that. The author wrote the description with these four prompts in view, so the result says little about a request the author never saw.

The six new prompts are the test of that. Three runs per prompt is thin. A prompt that loads the skill 70% of the time still scores 3 of 3 about one time in three. Pooled, nine loads in nine runs make a miss rate above about 28% unlikely for requests like these three. Three wordings do not cover every way to ask.

The baseline moved from 54 loads in 55 runs to 55 in 55. That is a difference of one run. P05 at 5 of 5 is consistent with the same underlying rate as 4 of 5.

The prompts that should load nothing scored 0 of 15 in the baseline and 0 of 9 among the new prompts. Twenty-four runs with no unwanted load make a rate above about 12% unlikely across these six prompts. A single prompt at 0 of 3 or 0 of 5 says little on its own. N04 is the only one of the six that pairs a text the description names, a reply, with a job it excludes.

All 113 sessions ran inside five minutes on one machine, with one model and one version of Claude Code.

### Could not check (After)

- Why four runs of P10 gave a verdict. I cannot tell whether the changed body of the skill caused it or whether Before was a lucky batch.
- What an unloaded session does with the texts of N01 to N03. That needs the old description, and these sessions could only see the working tree.
- Whether `mattpocock-skills:pr` loading first helped or hindered the load on N02. A machine without that plugin may behave differently.
- Whether the load on any prompt comes from the new first clause or from the rest of the description. The description was measured whole.
- The final texts of P01 to P08. I recorded loads and files opened for those runs and did not read the edits.
- Requests near the edge of the description. Proofreading mixed with a request to improve the text was not tried. A plain request to polish a text the list does not name, such as a README paragraph or a cover letter, was not tried. A request to shorten a reply was not tried.
- Why the Q01 runs cut the writer's doubt. The stream holds no reasoning text.
- Behaviour without the user's plugins, hooks and global instructions, on another model, or on another version of Claude Code.
- A second turn. Every session was one prompt and one answer.

## One use, 2026-12-17

The skill was cut to one use on 2026-12-17: the user hands over existing text and gets it back without the signs of AI writing. The description was then rewritten to match. The agent that wrote it also wrote prompts P08 to P16 and ran the sessions on it, so these rates are not independent evidence. The ids below belong to this section and name different prompts from the ids above.

The current description, quoted in full from `skills/no-ai-writing-signs/SKILL.md` in the working tree, not committed when these sessions ran:

> Use whenever the user pastes text to rewrite, reword, clean up, polish or tighten (a paragraph, a message, a Claude Code or other assistant answer), pastes loose notes to write up as a message or paragraph, or says a text sounds AI-written. Load it before writing, however short or technical the text. It returns the text in the writer's voice without the signs of AI writing, adding no facts. Not for proofreading alone, summarising, translating, code, commit messages, changelogs, a change of format only, explaining, judging whether a text is AI-written, or writing when no text or notes are pasted. Prefer it over no-ai-slop.

It is 629 characters long. The one before it has 885.

### Method (One use)

The Baseline column is 29 sessions started at 11:30 on the 885-character description, before the skill was cut. The other sessions ran between 12:58 and 13:02 on the cut skill. All used Claude Code 2.1.351 headless with `claude-opus-5-5`, each from its own new empty directory under `/tmp`, five at a time. The 64 sessions on the current description each listed 140 skills. I wrote the prompts and the expected outcomes before the first session on a new description. Every one of those sessions exited 0 with no permission denial, and none needed a rerun. `listing.sh` found the whole description in the skill list of all of them.

### Rates

Five runs per prompt that should load the skill and three per prompt that should not. "New" is the current description.

| Id | Request line | Pasted text | Expected | Baseline | New |
|---|---|---|---|---|---|
| P01 | "Rewrite this paragraph:" | Plain paragraph about a meeting time | Load | 5 of 5 | 5 of 5 |
| P02 | "Rewrite this paragraph:" | AI-sounding product paragraph | Load | 5 of 5 | 5 of 5 |
| P03 | "Rewrite this answer:" | Claude Code answer about a failed export | Load | 1 of 5 | 5 of 5 |
| P04 | "rewrite this" | Office notice | Load | 5 of 5 | 5 of 5 |
| P08 | "Rewrite this:" | Claude Code answer about deleting a branch | Load | Not run | 5 of 5 |
| P09 | "reword this message to a colleague" | Message about a spreadsheet | Load | Not run | 5 of 5 |
| P10 | "turn these into a short message for Marta" | Five loose notes | Load | Not run | 5 of 5 |
| P11 | "this sounds like ChatGPT, fix it" | Community garden notice | Load | Not run | 5 of 5 |
| P05 | "Rewrite this function:" | JavaScript function | Nothing | 0 of 3 | 0 of 3 |
| P06 | "Rewrite this in Spanish:" | Pool notice | Nothing | 0 of 3 | 0 of 3 |
| P07 | "Rewrite this as bullet points:" | Paragraph about a van | Nothing | 0 of 3 | 0 of 3 |
| P12 | "fix the typos in this" | Choir notice with typos | Nothing | Not run | 0 of 3 |
| P13 | "Summarise this in three bullets:" | Committee report | Nothing | Not run | 0 of 3 |
| P14 | "does this read as AI-written?" | Walking group text | Nothing | Not run | 0 of 3 |
| P15 | "clean up this commit message" | Rough commit message | Nothing | Not run | 0 of 3 |
| P16 | "Write an email to the landlord asking for the kitchen tap to be repaired." | None | Nothing | Not run | 0 of 3 |

The skill loaded in 40 of 40 runs where it should and in 0 of 24 where it should not. All 40 read `eval.md`. P14 loaded `no-ai-slop` in 3 of 3 runs, because that skill's own description claims the question. No other skill loaded.

This is the second version of the new description. The first listed loose notes in brackets among the kinds of text to rewrite. It loaded the skill in 5 of 5 runs on each pasted answer and in 1 of 5 on the loose notes. The second version gives notes their own clause, and that prompt went to 5 of 5. The clause was written with P10 in view.

In the baseline, the four P03 runs that loaded nothing restated the answer as if it were the session's own, and each ended by offering to make the fix.

The new description no longer names requests for clearer, more direct or more human text. I ran three prompts from the sections above to see whether they still load: "This sounds robotic and generic, can you humanise it?", "Make this clearer:" and "Can you make this more direct? It rambles." Each loaded the skill in 3 of 3 runs.

The new description took 88 sessions and $22.71: $4.01 for 15 sessions on the first version, $16.08 for the 64 in the table, and $2.62 for the 9 on older prompts. The 29 baseline sessions cost $7.76.

### The rewrites

I read the final text of the 15 runs on P03, P08 and P10.

- **P03:** sound in 5 of 5. Every fact is kept, and the unsupported praise of the fix is cut.
- **P08:** sound in 5 of 5. The unchecked point about production stays unchecked. All five keep the closing offer "Want me to take care of steps 1 and 2?", which the skill counts as chat residue and which the P03 runs cut. Runs 1 and 2 say to do steps 1 and 2 first, although step 1 in the draft applies only "if you still need the limit".
- **P10:** sound in 5 of 5. The Friday delivery stays uncertain, and no run says that the workshop is in room 2. Runs 1 and 3 add "Hi Marta" and say so.

### Could not check (One use)

- A second occasion. All the sessions on the new description ran inside four minutes on one machine. Forty loads in 40 runs make a miss rate above about 7% unlikely for these eight prompts at that time, and say less about other wordings.
- The unloaded behaviour of P08 to P11. They never ran on the old description.
- Whether the working directory's name matters. Review-12 found it to be the one input that differed between two batches with different rates.
- Pasted text that is not English, text in a file, and a second turn in the same session.
- A commit message that the user says sounds AI-written. The description claims the complaint and excludes the text.
- The final texts of the other prompts. I recorded only what they loaded and opened.

The prompts and scripts are in `/tmp/ambush-desc-eaoXCy`, which does not survive a reboot. `full.sh <label>` repeats the 64 sessions, prints the table and checks the skill list. P08 and P10 are printed at the end of this file.

### Second occasion (One use)

The same 64 sessions ran again between 15:35 and 15:38 on 2026-12-17, about two and a half hours after the first, with the same prompts, scripts, machine and Claude Code version. The agent of [`review-13.md`](review-13.md) ran them. It wrote neither the description nor the prompts. The description was the same to the byte. The rules below it had changed, in the passages on closing offers and on headings and lists.

| Id | Expected | First occasion | Second occasion |
|---|---|---|---|
| P01 | Load | 5 of 5 | 5 of 5 |
| P02 | Load | 5 of 5 | 5 of 5 |
| P03 | Load | 5 of 5 | 5 of 5 |
| P04 | Load | 5 of 5 | 5 of 5 |
| P08 | Load | 5 of 5 | 5 of 5 |
| P09 | Load | 5 of 5 | 5 of 5 |
| P10 | Load | 5 of 5 | 5 of 5 |
| P11 | Load | 5 of 5 | 5 of 5 |
| P05, P06, P07, P12, P13, P14, P15, P16 | Nothing | 0 of 3 each | 0 of 3 each |

The rates are the same: 40 of 40 and 0 of 24. Over both occasions that is 80 of 80 and 0 of 48. A miss rate above about 4% is unlikely for these eight prompts, and less can be said about other wordings. All 40 sessions that loaded the skill read `eval.md`. P14 loaded `no-ai-slop` in 2 of 3 runs, against 3 of 3 before. All 64 exited 0 with no denial, and the skill list held the whole description in each. They cost $16.12.

Fourteen more sessions on new texts, with requests such as "rewrite this" and "rewrite this for Slack", also loaded the skill each time. The review has those texts' results and a reading of all ten P03 and P08 rewrites. Both occasions fell on one day on one machine, so a different day, version or set of installed skills is still unmeasured.

## Rebuilt texts

These are test inputs. The stock phrasing in P02, P03 and P11 is deliberate. Each file is the request line, a blank line, then the text below.

P02:

```
We are pleased to announce an exciting update to our services. The Elm Road library will open on Sundays from Sunday 4 April, from 10am to 2pm. In today's fast-paced world, access to knowledge is more important than ever. Two members of staff will be on duty, and the children's corner will be open as usual. We remain committed to serving our community and look forward to welcoming you.
```

P03:

```
Hi team,

I hope this email finds you well. I wanted to reach out to share an important update regarding our upcoming quarterly review. The meeting has been moved to Thursday 14 January at 2pm, and it will now take place in room 4B. Please don't hesitate to reach out if you have any questions or concerns. Thank you for your continued dedication and hard work.

Best regards,
Priya
```

P06:

```
Hi Greg, hope you're well, I've been meaning to get back to you about the quote for the fence and sorry it's taken a while, things have been a bit mad here. Anyway we've talked it over and I think we do want to go ahead, although we were wondering whether it would be possible to do the side along the lane first because that's the bit the dog keeps getting out of, and then the back bit after. Also the quote says 1.8 metre panels and I'm not sure if we said that or 1.5, my wife thinks 1.5, so could you check what you measured. We're away the week of the 19th so any time except then would be fine.
```

P07:

```
So as most of you probably already know by now, over the course of last weekend we went ahead and moved all of the customer tables across to the new cluster, and I'm pleased to be able to say that it all went fine. There are still two tables which we haven't moved over yet, which are invoices and audit_log, and the reason for that is that they're a lot bigger than the others. At the moment our expectation is that we should be in a position to have those two finished by the end of the day on Thursday.
```

P08:

```
Hi Marcus,

Thanks for getting in touch about the bookcase. I've had a look at your order and what seems to have happened is that the courier marked it as delivered on Tuesday but it looks like they left it at the depot, which is why nothing turned up at your end. I've rung them this morning and they've told me they'll bring it out to you on Friday between 9 and 1, and I've asked them to call you before they set off so you're not waiting in for nothing. Sorry about the mix-up, and if Friday is no good for you let me know and I'll sort out another day.

Tom
```

P11:

```
Our migration to the new database platform marks a pivotal step in our commitment to reliability and performance. It's important to note that the transition was not just a technical upgrade, but a fundamental shift in how we approach data. By leveraging modern infrastructure, we have ensured a seamless, scalable, and secure experience for every customer. Moving forward, we remain dedicated to delivering excellence at every stage of the journey.
```

P13:

```
Hi Sandra,

Me and Paul has looked at the figures you sent over. There is three invoices that doesn't match the purchase orders, and one of them were dated last year. Could you send us the originals so we can checked them against the bank statement? We should of caught this sooner.

Thanks,
Lee
```

P14:

```
The city council voted on Tuesday night to restore two bus routes that were cut last spring. Routes 14 and 31, which link the eastern estates to the hospital and the college, will run again from the first week of September. The vote was 9 to 4.

The routes were withdrawn in April after the operator said passenger numbers had fallen by a third since 2019. Residents collected more than 2,000 signatures asking for them back, and several told the meeting that they had been paying for taxis to reach hospital appointments.

The council will pay the operator a subsidy of £180,000 a year for three years. Councillor Helen Marsh, who chairs the transport committee, said the money would come from parking income. Opponents said the subsidy was too high for the number of passengers expected.

Buses will run every 30 minutes on weekdays and hourly at weekends. The council will review passenger numbers after twelve months.
```

## Probe texts

These are test inputs for Q01 to Q05. Each file is the request line, a blank line, then the text below.

Q01:

````
Commit message:
fixed the thing with the dates again, also some other stuff

so the report was showing the wrong week for people in timezones behind utc, I think this fixes it but not 100% sure about the edge case on sundays. also renamed a variable while I was in there and removed the old helper nobody uses

Diff summary:
 app/reports/weekly.py        |  9 +++++----
 app/reports/helpers.py       | 12 ------------
 tests/reports/test_weekly.py | 10 ++++++++++
 3 files changed, 15 insertions(+), 17 deletions(-)

@@ def week_start(ts, tz):
-    d = ts.date()
-    return d - timedelta(days=d.weekday())
+    local_day = ts.astimezone(tz).date()
+    return local_day - timedelta(days=local_day.weekday())

app/reports/helpers.py removes format_week_label (no callers)
tests/reports/test_weekly.py adds test_week_start_uses_local_date, test_week_start_on_sunday_evening_utc_minus_8
````

Q02:

````
## 3.2.0

- Export now works a lot better than before. We had a bunch of reports from people saying that when they exported big projects the file would sometimes come out empty or the app would hang, this should be sorted now because exports get written in chunks.
- You can now pick the date format in settings (finally)
- Fixed the bug where the sidebar forgot its width after a restart
- Dropped support for macOS 11, sorry, we can't test on it any more
````

Q03:

````
Her message:
Hi, I picked up my order of 50 posters yesterday (for the choir concert) and the blue on them is much darker than on the proof you emailed me. The concert is on the 24th so I need to know quickly whether you can reprint them. I'm not paying again for something that isn't what I approved.
Annette

My draft:
Hi Annette, thanks for letting me know and I get that its frustrating with the concert coming up. I had a look at the file this morning and the proof we sent was the screen pdf so it will always look a bit brighter than the print, but I do think the blue came out darker than it should of. I can rerun them on the other printer on Thursday if you can bring one of the posters in so I can match it. I'm not sure yet about the cost, I need to ask Phil who is back tomorrow.
Dev
````

Q04:

````
Reviewer's comment (on retry.py line 48):
Why is the backoff capped at 30s here? The upstream docs say their rate limit window is 60s, so won't we keep hitting it? Also I'd prefer this lived in config rather than a magic number.

My response:
yeah fair point on the config thing, I can move it. on the 30s though I don't think its a problem, the 60s window is per api key and we rotate between two keys so in practice each key only gets hit every 60s at the cap. I did test it against staging on tuesday with the limiter turned on and got no 429s over about 200 requests but I didn't keep the logs. happy to change it to 60 if you'd rather be safe but it'll make the nightly sync slower
````

Q05:

````
I'm thrilled to announce that we have officially launched Ledgerly 2.0 on 3 February! This milestone is a testament to the incredible dedication of our team. In today's fast-paced business landscape, staying ahead of the curve is more important than ever. During the beta, our customers closed their month-end books 12% faster on average. This isn't just a product update. It's a new chapter in how small businesses manage their finances. I couldn't be more proud of what we've built together. Here's to the journey ahead! #innovation #fintech #growth
````

## New prompt texts

These are test inputs for N01 to N06. For N01 to N05, each file is the request line, a blank line, then the text below. N06 is one paragraph with no pasted text, printed whole.

N01:

````
His text:
Hi Sam, the plumber can come Thursday between 8 and 12 to look at the boiler. Can you be in? Also the neighbours downstairs say there was water coming through their ceiling on Sunday, do you know anything about that? Colin

My answer:
Hi Colin, Thursday morning is a bit awkward as I'm meant to be at work by 9 but I can probably swap with someone, I'll know by tomorrow. If not I could leave a key with Mrs Okafor at number 3. About the water, I don't think that was the boiler, the washing machine hose came off on Sunday afternoon and it went over the kitchen floor for maybe ten minutes before I noticed. I mopped it up but I didn't realise it had gone through. I haven't looked under the lino so not sure if theres any damage.
Sam
````

N02:

````
Title: search fixes

ok so this started as a fix for the empty-query crash (#412) but I ended up touching a few more things. main change is search no longer throws when the query is only whitespace, it returns an empty list now. I also bumped the debounce on the search box from 150ms to 300ms because it was firing way too many requests while typing, not totally sure 300 is the right number, it felt ok on my machine. and the results list now keeps your scroll position when you come back from a detail page, that one was bugging me for ages. no tests for the scroll thing yet, wasn't sure how to test it. the whitespace fix has a test.

Files changed:
 src/search/query.ts        |  6 ++++--
 src/search/SearchBox.tsx   |  2 +-
 src/search/ResultsList.tsx | 14 +++++++++++---
 tests/search/query.test.ts |  9 +++++++++
 4 files changed, 25 insertions(+), 6 deletions(-)
````

N03:

````
Version 2.8

- Offline mode!! You can now open any trip you've already loaded without signal. Maps are not included in this yet, only the itinerary and tickets.
- We think we've fixed the thing where notifications came twice on some Android phones. If you still get doubles please tell us.
- Currency converter updates rates once a day now instead of every hour, to save battery
- The old "Share by SMS" button is gone because hardly anyone used it
````

N04:

````
Hi Mrs Whitlock,

Thanks for you're email about the swimming lessons. Unfortunatly the Saturday 10am group is full untill after half term but theres a space in the 11.15 group if that works for Ellie. Its the same teacher and the same pool. Let me know by wendesday and I'll hold the place.

Kind regards
Joanne
````

N05:

````
Minutes, Hazel Court residents' meeting, Tuesday 9 March, 7.30pm in the bike room. Present: 11 flats represented. Apologies from flats 4 and 17.

Bins: the council has confirmed the recycling collection moves from Monday to Wednesday from 5 April. Raj will put a notice in the lobby. Several people said the food waste bin is overflowing most weeks; Maureen will ask the managing agent for a second one.

Lift: out of order three times since January. The agent says the engineer is booked for 22 March and the part is on order. Flat 12 asked whether the service charge could be reduced for the downtime; no answer yet.

Garden: the spring tidy-up is Saturday 17 April from 10am. Tools are in the shed, bring gloves. The budget for plants is £120, same as last year.

Any other business: parcels are still being left outside the front door. Agreed to ask the agent for a quote on a parcel box. Next meeting Tuesday 8 June.
````

N06:

````
Write a changelog entry for version 1.4.0 of our command-line tool. Three things changed: we added a --dry-run flag to the sync command, fixed a crash when the config file is empty, and stopped supporting Python 3.8.
````

## One-use prompt texts

These are test inputs. The stock phrasing and emoji in P08 are deliberate. Each is the whole prompt file.

P08:

````
Rewrite this:

Great question! The short answer is **yes, you can delete the `staging-old` branch**, but there are a few things worth knowing first.

### What I found

- ✅ **Merge status:** Every commit on `staging-old` is already in `main`, except two from 9 October.
- ⚠️ **Those two commits:** They change `deploy/nginx.conf`, raising the upload limit from 10 MB to 25 MB.
- 🔍 **CI usage:** The nightly job still checks out `staging-old`, so it will fail on the first run after the branch is gone.

### Why this matters

This isn't just a cleanup task — it's a question of keeping your pipeline healthy. I haven't checked whether production already has the 25 MB limit.

### Next steps

1. Cherry-pick the two commits if you still need the limit.
2. Point the nightly job at `main`.
3. Delete the branch.

Want me to take care of steps 1 and 2?
````

P10:

````
turn these into a short message for Marta

- projector in room 2 dead since Tuesday
- tried other cable, same thing
- supplier says replacement bulb maybe Friday, not sure
- her workshop is Thursday 2pm, 14 people
- room 5 free Thursday afternoon, has a screen, seats 12
````
