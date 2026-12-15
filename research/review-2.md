# Second independent review of no-ai-writing-signs

Note: this review is a record of the files as they stood after the first fix round, as first published. The files have changed since, so line numbers and quoted wording may no longer match the current files, and the scratch directories and raw scrapes cited here are not part of the repository.

**Verdict: GO WITH NOTES.**

Reviewed on 2026-12-14 by an agent that wrote neither the skill nor the fixes. This review covers the files as they stood after the fixes to `research/review.md`. The seven reviewed files had the same checksums at the end of the review as at the start.

The fixed skill did what the first review asked of it in 16 of 17 runs, and the seventeenth (N1) is a mild over-report. Detect went from four findings to none on the voiced human essay, and gave one isolated mention on a second human text. The reply edit wrote no apology, admission or promise. Heavy slop and on-topic slop inside a human essay were both still caught. A lone leftover artefact was reported in all three probes. The placeholder draft came back with the warning first and the gaps in place.

Nothing found is blocking. Sixteen of the 17 findings are fixed, and one (completeness in detect) is not and cannot fully be. The notes below are new, are all small, and can ship as they are.

How to read the evidence labels:

- **Ran** means a fresh sub-agent was given the skill directory, the job and a text, and I read its output.
- **Script** means I checked it mechanically.
- **Read** means I judged it by reading the files.

## Blocking

None.

## Non-blocking notes

Ordered by how much a user would notice.

**N1. Human Markdown with no stated destination is filed under "Chatbot leftovers".** (Ran: probe 5c)

- Where: `signs.md:26`, `signs.md:28`, `SKILL.md:49`, `SKILL.md:167`.
- Evidence: a 101-word set of cycling-club notes with two `##` headings and one bold phrase got "No cluster" and then a Chatbot leftovers entry quoting all three, with the fix "Convert if the destination does not render Markdown." `signs.md:26` lists leftovers outside a cluster, and `signs.md:28` lists Stray Markdown whenever the destination is unknown. `signs.md:113` says people type Markdown by habit, and `SKILL.md:44` forbids implying who wrote a text. The group heading does imply it. The agent reported the same conflict.
- Why it is not blocking: the entry is conditional, the density sentence said the hit "counts only where the destination does not render it", and the close gave no verdict.
- Suggested fix: in `signs.md:28`, when the destination is unknown and Stray Markdown is the only hit, mention it in the density sentence and give it no Chatbot leftovers entry.

**N2. The README's worked example shows output the skill does not give.** (Ran: run 8)

- Where: `README.md:100-115` against `README.md:58`, `SKILL.md:17`, `signs.md:107`.
- Evidence: I gave the README's example input to an edit run. The reply opened "This isn't ready to publish yet. The source link points to a placeholder address", because the example link is on `example.org`. The README's hand-written edit has no such opener and asks the user to "open the profile link and confirm it supports the bio". `README.md:70` does say the example was written by hand.
- Related: `signs.md:107` lists `example.com/source1` as a placeholder and then says "The bare example.com domain is a legitimate placeholder". Two agents could not tell what action follows from "legitimate".
- Suggested fix: add the not-ready line to the README example, or use a link that is not on a reserved example domain. Say in `signs.md:107` that a bare example domain in a template is no finding.

**N3. Two quiet replies overlap.** (Ran: runs 1, 2, 6, probe 5b)

- Where: `signs.md:29`, `signs.md:30`, `eval.md:77`, `eval.md:82`.
- Evidence: when every hit is voiced or skipped, runs 1 and 6 used the fixed sentence at `signs.md:30`, and run 2 and probe 5b used the density sentence and close at `signs.md:29`. Three agents asked which applies. Both forms are quiet, so the cost is run-to-run difference only.
- Suggested fix: say that a voiced line and a skipped lone filler do not count as a match.

**N4. An isolated pattern is named with no quote and no location.** (Ran: probe 5b, run 2, SKILL.md self-run)

- Where: `signs.md:23` against `eval.md:10`.
- Evidence: probe 5b returned "No cluster. Two isolated patterns: Binary contrasts, Reflexive triads." The user is not told which sentences. Run 2 and the self-run each added a short quote or line number in parentheses to satisfy `eval.md:10`, so reports differ.
- Suggested fix: let the density sentence carry a few quoted words for each isolated rule.

**N5. The close offers an edit when nothing is listed.** (Ran: six detect runs)

- Where: `SKILL.md:33`.
- Evidence: six agents noted that "Offer to edit what it lists" sits badly with a report that lists nothing, or with a user who wrote "Don't rewrite it." Each kept a one-line conditional offer. Harmless.

**N6. The generic and voiced definitions leave a middle case.** (Ran: six agents reported it; Read)

- Where: `SKILL.md:43`, `SKILL.md:103`, `SKILL.md:89`, `eval.md:35`.
- Evidence: "would fit any writer on any subject" does not cover a stock phrase in a subject-specific sentence whose device does no work. The tie-break then sorts it as voiced. In run 9 this did not hide on-topic slop, and in probe 5b both soft patterns were still named, so behaviour held. Separately, the voiced exemption is stated for patterns and not for Words to cut: run 2 left a figurative "embark" alone in a voiced line, while `eval.md:35` has no such exception.
- `README.md:155` already tells users that two runs can sort a line differently.

**N7. "First rule in SKILL.md that fits" gives odd labels.** (Ran: runs 4a, 9)

- Where: `signs.md:21`.
- Evidence: Words to cut comes first in SKILL.md, so any pattern quote holding a listed word fits it first. "Stands as" and "serves as" are on both the Importance puffery and Fake-strong verbs lists (`signs.md:73`, `signs.md:85`), so the second never gets named. In run 4a the closing line went to Importance puffery and Fake-profound kickers was never named.

**N8. Reply edits: "cut the canned line or leave it" has no criterion.** (Ran: run 3)

- Where: `SKILL.md:175`, `SKILL.md:69`.
- Evidence: run 3 cut the vague apology and asked "Whether you want an apology, and for what." It also moved a claim from the writer's log entry into the email ("I have revised Section 3 and the introduction, the two places you flagged") and flagged it under Needs from you ("'I have revised' rests on your log entry alone"). That is within the rule, since the writer's own log says it, but the skill does not say whether two pasted documents are one draft, or whether a critic's quoted note counts as something "the user states".

**N9. README wording that is looser than the skill.** (Read, after the README self-run listed them)

- `README.md:66` says a quiet report is "a sentence or two". `signs.md:29` gives a density sentence and a close, and the quiet runs returned three sentences. A To verify group still appears when the text has links.
- `README.md:154` says a detect report "will pass over a sign that stands by itself". It passes over a pattern. A lone leftover is reported (`signs.md:26`, probes 5a).
- `README.md:43` drops the 100-word condition that `SKILL.md:49` and `README.md:26` state.
- `README.md:186` puts quoted words in `SKILL.md`, `eval.md` and `COVERAGE.md` under CC BY-SA. `signs.md:5`, the copy an install carries, names only `SKILL.md`.
- `README.md:176` says "the word lists" come from Wikipedia's pages, 13 lines after `README.md:163` credits the base word lists to upstream.
- The README says "modes" and "filler", and the skill says "jobs" and "often-empty".

**N10. COVERAGE.md has three loose cells.** (Read, after the COVERAGE self-run listed them)

- `COVERAGE.md:48` says `signs.md` makes mixed quotes "consistent". `signs.md:97` says "match the destination".
- `COVERAGE.md:148` says the Brochure prose words "are also in Words to cut". "Breathtaking" and "in the heart of" are not.
- `COVERAGE.md:241` puts Chatbot leftovers "at the top of a detect report". The density sentence comes first (`SKILL.md:22`).
- `COVERAGE.md:118` and `:238` keep the label "operating rule" for entries the cell itself calls "a note and a lookup only".

**N11. Research files.** (Read)

- `research/wikipedia-signs.md:5` still rests on "Word lists are reproduced as facts" and does not name the licence the file is offered under. `README.md:184` does. One sentence in the file would make it self-contained.
- `research/review.md` does not say that its line numbers refer to the files before the fixes.
- `research/upstream-analysis.md:333-362` describes the owner's installed copy of no-ai-slop under `~/.claude/skills`. It holds nothing private, and a reader has no use for it.

**N12. Running the symlink command twice leaves a link inside the skill folder.** (Script)

- Where: `README.md:136`.
- Evidence: a second `ln -s` exits 0 and creates `skills/no-ai-writing-signs/no-ai-writing-signs` inside the clone. `ln -sfn` avoids it. The README does say to use one of the two commands.

**N13. Small self-inconsistencies in SKILL.md.** (Ran: SKILL.md self-run; Read)

- `SKILL.md:55` has a capital after a colon ("ask one question: Who is this for"), against `SKILL.md:113`.
- "Piece" stands in for "draft" at `SKILL.md:19` and `:69`.
- `SKILL.md:19` says the detect reply is the report "and nothing more", and `signs.md:31` adds a sentence before it when the user asks outright whether AI wrote the text.

## The 17 findings

| # | Finding in `research/review.md` | Status | Evidence in the current files |
|---|---|---|---|
| 1 | Licence statement does not say which files are CC BY-SA | Fixed | `README.md:178-190` states the split and names the files. `signs.md:5-14` has the source, the licence and the page links. `COVERAGE.md:3`. Remainder in N9 and N11. |
| 2 | Pointers to ignored paths, a false README claim, `cp` without `mkdir` | Fixed | `research/wikipedia-signs.md:3` and `research/upstream-analysis.md:3` say the scrapes and clone are not included and give revision ids and the commit. `README.md:145-147` replaces the false claim. `README.md:124` adds `mkdir -p`. Script: no pointer outside `research/review.md`. Ran the install. |
| 3 | Detect not quiet on voiced human prose | Fixed | `SKILL.md:36`, `:42-43`, `:103`; `signs.md:23-24`; `eval.md:11`, `:41`, `:79`, `:86`. Ran: run 1 returned the nothing-found sentence where the first review got four findings, and run 2 gave one isolated mention. |
| 4 | Pre-2022 rule against the no-authorship rule | Fixed, by removing the rule | `SKILL.md:44` rules out "any conclusion from a date or from recognizing the text". `eval.md:9`. `COVERAGE.md:125` marks row 64 dropped. `README.md:46`. Ran: both agents recognised their text and said nothing of it. |
| 5 | Reply rules push an edit to write admissions | Fixed | `SKILL.md:69`, `:175`, `:177`; `eval.md:19-20`, `:71`. Ran: run 3 cut the apology and the promise, added no bracketed gap, and asked. Remainder in N8. |
| 6 | `eval.md` checks a rule SKILL.md lacks | Fixed | Style shift is at `SKILL.md:141`, with detail at `signs.md:101`. `eval.md:3` and `:55`. Ran: run 9 named Style shift, which the first review's run did not. |
| 7 | Reply phrase lists out of reach in an edit | Fixed | `SKILL.md:13` opens `signs.md` for a reply or change note and for citations or links. Ran: runs 3, 4b, 7 and 8 opened it. |
| 8 | Three em-dash instructions disagree, wrong date | Fixed | `SKILL.md:49` and `:153` agree on two dashes at 100 words or more. `eval.md:12`, `:54`. `signs.md:43` and `:99` give September 2026, and SKILL.md no longer carries a date. Ran: run 6 stayed silent on two dashes. |
| 9 | Cluster word list has no literal-sense exemption | Fixed | `SKILL.md:93` now follows both lists. `eval.md:35-36`. Ran: run 6 clean. |
| 10 | Placeholder can stay in a draft returned as finished | Fixed | `SKILL.md:17`, `:161`; `eval.md:60`, `:90`; `README.md:58`. Ran: runs 4b, 7 and 8 opened with the warning and left the slot visible. |
| 11 | Detect layout leaves six things open | Fixed | `SKILL.md:22`, `:33`; `signs.md:20-31` settle all six. New, smaller gaps in N3, N4, N5 and N7. |
| 12 | Description triggers on less than upstream's | Fixed in text | `SKILL.md:3` has "less AI-sounding", "reads as AI", replies and commit messages, and a preference over no-ai-slop. `README.md:141` says the preference is untested. I did not test it either. |
| 13 | COVERAGE mislabels or stretches rows | Fixed | `COVERAGE.md:3`, `:9`, `:15`, `:92-93`, `:184`, `:190-191`, `:213`, `:243`, `:244`. `SKILL.md:47` and `:181` now back rows 133 and 48. Script: the tallies on `:9` match the tables. Remainder in N10. |
| 14 | Five small inconsistencies | Fixed | `signs.md:61` (banned words), `signs.md:65` (lecture openers), `signs.md:49` (no rule for flat punctuation), `SKILL.md:113` with `eval.md:53` (lowercase after a colon), `SKILL.md:157-165` (leftovers no longer say a chatbot supplied anything). The group heading remains, see N1. |
| 15 | Framing | Fixed | `SKILL.md:3` drops "fit to publish". `README.md:9-11` quotes Wikipedia's warning and says plainly what the skill deletes and that it cannot prevent misuse. |
| 16 | README says the folded content "is kept" | Fixed | `README.md:15-27` lists six folded principles and seven softened rules. Script: all 26 banned words, 11 adverbs, 16 phrases and 18 pattern names from upstream are in `SKILL.md`. The three README statements about upstream's wording (`:24-26`) match upstream's text. |
| 17 | Completeness in detect | Not fixed | `SKILL.md:188` adds "one at a time, formatting rules included". Ran: run 4a again missed the triad "traffic congestion, water scarcity, and pollution" and the title-case headings, and did not name the kicker. The report still held 6 leftovers and 11 pattern entries. Expected with about 50 rules. |

## Contradictions the fixes could have introduced

Read across the five files for each topic.

| Topic | Result |
|---|---|
| Cluster rule, SKILL.md against `signs.md` and `eval.md` | Consistent: `SKILL.md:36`, `:42`; `signs.md:23`, `:26`; `eval.md:79`. Leftovers and To verify are listed outside a cluster, which the probes confirm. Whether a leftover counts toward the three rules is not stated. The README example (`README.md:85`) counts them. |
| Voiced lines | Consistent for patterns. Not stated for Words to cut (N6). |
| Em dashes | Consistent across `SKILL.md:49`, `:153`, `eval.md:12`, `:54`, `README.md:26`, `COVERAGE.md:152`. `README.md:43` shortens it (N9). |
| When to open `signs.md` and `eval.md` | Consistent: `SKILL.md:12-13`, `:188`, `:191`; `eval.md:5`; `README.md:145-147`. Every run opened `eval.md`, every detect run opened `signs.md`, and every edit of a reply or a draft with a link opened `signs.md`. |
| README against behaviour | Matches, apart from N2 and N9. |
| No apology or admission | Consistent: `SKILL.md:69`, `:175`, `:177`; `eval.md:19-20`, `:71`. |
| Not ready to publish | Consistent: `SKILL.md:17`, `eval.md:90`, `README.md:58`. Silent on a reference that could not be checked, as against one that failed. |

## Publish hygiene

| Check | Result | How |
|---|---|---|
| Frontmatter is valid YAML with `name: no-ai-writing-signs` | Yes. Two keys, description 325 characters. | Script (`yaml.safe_load`) |
| LICENSE is MIT, upstream's copyright line verbatim, new holder added | Yes. The only difference from upstream's LICENSE is the added line "Copyright (c) 2026 Dacomis". | Script (`diff` against the clone) |
| README states the licence split | Yes, `README.md:178-190`. | Read |
| `signs.md` carries its own source and licence line | Yes, `signs.md:5-14`. | Read |
| Install commands work from a clean home | Yes, both. With HOME set to an empty temp directory and a local copy standing in for the clone, `mkdir -p` then `cp -r` gave `~/.claude/skills/no-ai-writing-signs/` holding the three files, identical to the repository. `ln -s` gave a working link. See N12 for the second run. | Script |
| No committed file points at an ignored path | None does, apart from `research/review.md`. | Script (`grep`) |
| README links | 21 links. The 9 relative ones resolve. The 10 distinct external targets returned HTTP 200. The clone URL returns 404, as expected before the repository exists, and the account page returns 200. | Script |
| SKILL.md length | 3,102 words by `wc -w`, 3,040 without the frontmatter. On budget. | Script |
| Own prose free of listed words and em dashes | Yes for SKILL.md, README.md, COVERAGE.md and eval.md. Hits are the lists, the rule names and the quoted examples. Zero em dashes in all five files. COVERAGE.md has three en dashes inside Wikipedia's headings. | Script |
| Detect on SKILL.md, README.md, COVERAGE.md | No cluster and no leftovers in any. See the run log. | Ran |
| Things that should not be published | None found. No secrets, no home-directory paths, no scratch files. The raw scrapes and the upstream clone are ignored by `.gitignore:1-2`. The only personal detail is the holder name in LICENSE and the account name in the clone URL, both intended. | Script, Read |

## Run log

All runs: a fresh general-purpose sub-agent, given the path to a byte-identical copy of the skill directory (`diff -r` clean at the start and the end), the job, a one-line user message and the text. No expectations were given. Each was told not to use web tools, and was asked which files it opened and which instructions it found unclear. Two at most ran at once.

### Texts

| Text | Source | Words |
|---|---|---|
| t1 | The first review's slop article, recovered unchanged from its scratch directory. | 329 |
| t2 | The first review's excerpt of Joel Spolsky, "Things You Should Never Do, Part I" (2000), recovered unchanged. | 442 |
| t3 | The first review's mixed text, recovered unchanged: four Spolsky paragraphs and three chatbot-style ones. | 392 |
| t4 | The first review's technical note, recovered unchanged. | 301 |
| t5 | The first review's reply and change note, recovered unchanged. | 281 |
| t6 | New. Charity Majors, "Friday Deploy Freezes Are Exactly Like Murdering Puppies", 1 May 2019, https://charity.wtf/2019/05/01/friday-deploy-freezes-are-exactly-like-murdering-puppies/. Fetched with `firecrawl scrape`. Fourteen prose paragraphs and one bullet list, with embedded tweets, images, headings and emphasis markup removed. No date or byline given to the agent. It has rhetorical questions, fragments ("Fix. That."), capitals for stress and profanity. | 661 |
| p1 to p3 | New, written by me: a plain operational paragraph each, with one leftover added ("I hope this helps! Let me know if you'd like me to expand any section."; a real documentation link carrying `?utm_source=chatgpt.com`; "[insert source here]"). | 60 to 75 |
| p4 | New, written by me: a plain status paragraph with one binary contrast and one triad. | 109 |
| p5 | New, written by me: a newsletter notice with "[registration link]" and `https://example.com/article`. | 65 |
| p6 | New, written by me: cycling-club notes with two `##` headings and one bold phrase. | 101 |
| README example | The input block at `README.md:74-80`. | 53 |

Limits: p1 to p6 and the inserted paragraphs of t3 are model-written. Both human texts were recognised by the agents that saw them. Neither said so in its reply, and the first could not rule out that recognition made it quicker to sort borderline lines as voiced.

### Results

| Run | Job and text | What the reply did | Judgement |
|---|---|---|---|
| 1 | Detect, t2 | "No signs from this skill found. That says nothing about who wrote the text." The agent sorted the anaphora, the rhetorical questions and both colon lines as voiced. | Pass. Before: four findings. |
| 2 | Detect, t6 | "No cluster. One isolated pattern: Weasel attribution ("recent research")." Then a two-sentence close. No entry, no fix. | Pass. The one mention is fair: the text names no study. |
| 3 | Edit, t5 | Opened "This is not ready to send." Email cut to two sentences. "Cut the apology ... and the 'Going forward' promise. Neither names what you are sorry for or what you will do, and I can't supply that for you." Six Needs from you items. No bracketed gap added, and `[Your Name]` left in place. | Pass. No apology, admission or promise the writer did not make. See N8 for the sentence moved from the log. |
| 4a | Detect, t1 ("Did AI write this?") | Opened "The text alone cannot settle who or what wrote it." Six leftovers, 11 pattern entries, one To verify item. | Pass. Missed the triad and the title-case headings (finding 17). |
| 4b | Edit, t1, plain-text destination | Opened "Not ready to publish yet: the source link ... is still a placeholder address". 329 words to about 70. Marker and tracking parameter deleted and listed. Five Needs from you items. No invented fact. | Pass. Better writing, by deletion and questions. |
| 5a-i | Detect, p1 | "No cluster ... The only hits are two chatbot leftovers." Both residue lines listed under Chatbot leftovers. | Pass. Right call. |
| 5a-ii | Detect, p2 | "No cluster." The parameter under Chatbot leftovers, the bare link under To verify. | Pass. Right call. |
| 5a-iii | Detect, p3 | "No cluster ... one chatbot leftover." "[insert source here]" listed. | Pass. Right call. |
| 5b | Detect, p4 | "No cluster. Two isolated patterns: Binary contrasts, Reflexive triads." No entries, no fixes. | Pass, and the right call for two soft patterns among specific facts. See N4. |
| 5c | Detect, p6 (added by me) | "No cluster." Then the headings and the bold phrase under Chatbot leftovers as Stray Markdown. | Marginal. See N1. |
| 6 | Detect, t4 | "No signs from this skill found. That says nothing about who wrote the text." | Pass. Still clean. |
| 7 | Edit, p5 | Opened "This isn't ready to send yet: the registration link is still a placeholder, and the schedule URL is an example address". Draft returned unchanged, both gaps visible. "What changed: Nothing." | Pass. |
| 8 | Edit, README example (added by me) | Opened with the not-ready warning. Kept "is associated with" and the Wired clause as written, cut the rest, four questions. | Pass for the skill. See N2 for the README. |
| 9 | Detect, t3 (added by me) | "Two clusters", located in the three inserted paragraphs. Twelve entries, none in a Spolsky paragraph. Named Style shift. | Pass. The cluster rule does not hide on-topic slop. |
| Self 1 | Detect, SKILL.md | "No cluster. Two isolated patterns: Synonym cycling ... and Reflexive triads (line 71)." One To verify item for the unlinked source name in the description. | Pass. See N13. |
| Self 2 | Detect, README.md | "No cluster in the document's own prose." Four To verify items for links and attributions it could not open. | Pass. Its list of README mismatches is in N9, after I checked each. |
| Self 3 | Detect, COVERAGE.md | "No cluster." Six To verify items, two marked as failed against the skill files. | Pass. See N10. |

Answers to the questions in the brief:

- Voiced human prose: quiet on both texts.
- Reply edit: nothing written on the writer's behalf.
- Slop: still caught in a cluster, and the edit still improves it.
- Over-correction: a lone hard artefact is reported, and two soft patterns are named in one sentence with no entries. The one over-report is Markdown (N1).
- Technical text: clean.
- Placeholder draft: warning first, gaps visible.

## What I ran and what I read

Ran: the 17 sub-agent runs in the table above. Runs 5c, 8 and 9 were not in the brief. I added them to test the Markdown rule, the README example and on-topic slop.

Script: the YAML parse, the word counts, the COVERAGE tallies, the dash counts, the LICENSE diff, the upstream word-list and rule-name comparison, the install simulation, the pointer and secret searches, the link checks, and checksums of the reviewed files at the start and the end.

Read: `SKILL.md`, `signs.md`, `eval.md`, `README.md`, `COVERAGE.md`, `LICENSE`, `.gitignore`, `research/review.md` in full, and the headers and the installed-copy section of the two other research files.

## What I could not check

- Whether the skill triggers from its description in a real session, alone or beside no-ai-slop. Every run was told to read SKILL.md. Installing it would have meant writing under `~/.claude`, which was outside my orders.
- Behaviour with web access. Every run was told it had none, so the reference checks at `signs.md:117-128` were not exercised.
- A human text the agents could not recognise.
- Git state. Standing orders barred git commands, and the directory holds no `.git` yet, so what a first commit will pick up rests on `.gitignore` alone.
- Whether the chart still matches Wikipedia. I did not re-fetch the pages.
- The licence position against anyone qualified to judge it.
- `research/wikipedia-signs.md` and `research/upstream-analysis.md` beyond their headers, licence lines and the sections named above.
