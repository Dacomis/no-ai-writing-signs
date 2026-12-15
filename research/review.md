# Independent review of no-ai-writing-signs

Note: this review is a record of the files as they stood before the first fix round. The files have changed since, so line numbers and quoted wording may no longer match the current files, and the scratch directories and raw scrapes cited here are not part of the repository.

**Verdict: PASS WITH FIXES.**

Reviewed on 2026-12-14 by an agent that did not write the skill. The skill behaved well in ten of ten runs on the points that matter most: no run gave an authorship verdict, no edit invented a fact, and the false-positive text came back clean. Six things should be fixed before the repository is public. Two concern the repository (licence scope, dead pointers and one false README claim) and four concern rules that pull against each other and showed up in the runs.

How to read the evidence labels:

- **Ran** means a fresh sub-agent was given only the skill directory, the mode, and a text, and I read its output.
- **Script** means I checked it mechanically.
- **Read** means I judged it by reading the files.

## Findings, by severity

### Fix before publishing

**1. The licence statement does not say which files are CC BY-SA.** (Read)

- Where: `README.md:143-147`, `LICENSE`, `research/wikipedia-signs.md:5`, `skills/no-ai-writing-signs/signs.md:3`.
- What is wrong: `README.md:147` says "MIT" for the repository. `README.md:143` says the chart paraphrases CC BY-SA 4.0 text and that the lists "reproduce the catalogue's". `research/wikipedia-signs.md` is a section-by-section paraphrase with about 60 verbatim quoted examples. A paraphrase of that kind is an adaptation, and CC BY-SA requires adaptations to carry the same licence. The README never says that file is offered under CC BY-SA, so a reader will take MIT to cover it. `signs.md`, the only Wikipedia-derived file that an install copies, names Wikipedia in one sentence with no link and no licence.
- Evidence: `research/wikipedia-signs.md:5` rests on "Word lists are reproduced as facts", which is a legal position and not a licence grant. I am not a lawyer and did not get this checked.
- Suggested fix: in the README licence section, state that `research/wikipedia-signs.md` and the Wikipedia-derived lists in `signs.md` are adapted from the listed Wikipedia pages and are available under CC BY-SA 4.0, and that MIT covers the rest. Add the source link and the licence name to the top of `signs.md`.

**2. Published files point at paths that `.gitignore` removes, and one README claim is false.** (Script, Read)

- Where: `.gitignore:1-2`; `research/wikipedia-signs.md:3`, `:11-19`, `:25`, `:1260`; `research/upstream-analysis.md:3`; `README.md:114`; `README.md:102-104`.
- What is wrong:
  - `research/raw/` and `research/upstream/` are ignored, but the chart says "Raw scrapes are in `research/raw/`" and has a "Raw file" column, and the upstream survey cites the clone. A stranger gets pointers to files that are not there.
  - `README.md:114` says of SKILL.md, "An agent can do a normal pass from this file alone." `SKILL.md:10` requires `eval.md` for every output and `signs.md` for every detect request. All ten runs opened `eval.md` and all five detect runs opened `signs.md`.
  - `cp -r skills/no-ai-writing-signs ~/.claude/skills/` copies the three files loose into a new directory named `skills` when `~/.claude/skills/` does not exist yet, which is the case on a fresh install.
- Suggested fix: say in the two research files that the scrapes and the clone are not published and give the Wikipedia revision IDs and the upstream commit as the reference. Reword `README.md:114`. Put `mkdir -p ~/.claude/skills` before the `cp`.

**3. Detect mode is not quiet on voiced human prose.** (Ran: t2 detect, t2 edit, t3 edit)

- Where: `SKILL.md:33`, `:39`, `:107`, `:109`, `:111`, `:137`; `eval.md:40`, `:43`, `:81`.
- What is wrong: `SKILL.md:39` says one or two signs can be coincidence, but nothing in the detect rules turns that into behaviour, so the report lists every hit with a fix. On a 442-word excerpt of a 2000 blog post the report called the signs "isolated" and then listed four findings covering six passages. Three of them were the writer's rhetoric: deliberate anaphora under Robotic rhythm, and two lines under Colon reveals whose form does not match that rule's own definition ("a noun phrase, a colon"). One suggested fix was to turn "Well, I'll tell you why: those are bug fixes." into "Those are bug fixes."
- Evidence: the habit exception exists on Dramatic fragmentation (`:135`), the adverbs (`:93`) and the phrases (`:95`), and is missing from Rhetorical setups, Colon reveals, Interpretive metadiscourse and Robotic rhythm. Two agents reported this gap. It also produced variance: the t2 edit cut "And here is the interesting observation:", and the t3 edit of the same paragraph kept it. `eval.md:40`, `:43` and `:81` have no voice qualifier, so an edit that keeps such a line fails its own check.
- Suggested fix: one sentence at the top of Patterns to cut saying a pattern that is the writer's deliberate habit stays, in both jobs. In detect, when the density sentence says "isolated" and there are no chatbot leftovers, have the report say that isolated patterns need no fix. Add the same qualifier to the three eval checks.

**4. The pre-2022 rule contradicts the no-authorship rule, and "dated" is undefined.** (Ran: t2 detect, t2 edit, t3 detect, t3 edit)

- Where: `signs.md:25`, `SKILL.md:40`, `eval.md:9`.
- What is wrong: `signs.md:25` tells the agent to say in a report that pre-2022 patterns "are the writer's own habits". `SKILL.md:40` forbids stating or implying that a person wrote a text. Four agents reported the conflict independently. The same clause made two edit agents unsure whether they could flag that the draft matched a published essay. Nothing says whether "dated" means a date in the text, a date from the user, or the agent's recollection, and the report layout has no place for the note. Each agent put it somewhere different (closing line, To verify, Needs from you).
- Suggested fix: reword `SKILL.md:40` to forbid a verdict on whether AI or a person wrote the text, and say that a date, a matching source, or a leftover marker may be reported as a fact. Define "dated" as a date the user gives or the text carries. Give the note a fixed place in the layout. Move the rule into SKILL.md, because an edit does not load `signs.md`.

**5. The reply rules push an edit to write admissions the writer did not make.** (Ran: t5 edit)

- Where: `SKILL.md:169-175` against `SKILL.md:65` and `:153`; `eval.md:68-69` against `eval.md:19`.
- What is wrong: Customer-service voice says "Say the specific thing you did, are sorry for, or will do." When the draft gives no such thing, `SKILL.md:65` says cut or leave and ask. The t5 edit changed "I apologize for any inconvenience this may have caused" to "I apologize for the two problems you found, and I have revised both." The draft conceded neither point. The agent flagged this under Needs from you, which is the right instinct, but the returned reply still commits the writer. It also inserted four new bracketed gaps, which the skill neither allows nor forbids and which Unfilled placeholders treats as a sign.
- Suggested fix: add to Replies and change notes that when the writer has not said what they did, the edit cuts the canned line, leaves a marked gap, lists it under Needs from you, and does not write an apology, admission or promise on the writer's behalf. Say that the editor's own gaps use one fixed form.

**6. `eval.md` checks a rule that SKILL.md does not contain.** (Read, Ran)

- Where: `eval.md:3`, `eval.md:52`, `signs.md:73`, `SKILL.md:10`.
- What is wrong: `eval.md:3` says each check points to a rule in the SKILL.md section of the same name. Patterns check 13 ("Was a passage that broke from the writer's own register brought back to it?") points to Style shift, which exists only in `signs.md:73`. None of the four edits without links opened `signs.md`, so the check pointed at nothing. In t3, the case the rule exists for, the edit rewrote the chatbot-style paragraphs into plain sentences and did not try the writer's register, and the detect agent did not name Style shift because it could not tell whether neighbouring paragraphs count as "other text by the same writer".
- Suggested fix: give Style shift a two-sentence entry in SKILL.md, and say that surrounding paragraphs of the same draft count as comparison text.

### Can wait

**7. Reply phrase lists are out of reach in an ordinary edit.** (Ran: t5 edit; Read) `SKILL.md:10` loads `signs.md` in an edit only for links, references, unplaceable markup, or a question about tool or year. About 20 COVERAGE rows for reply signs resolve to `signs.md` alone (46, 48, 49, 100, 101, 103, 105, 108-111, 113, 117-120, 122, 129, 131). The t5 edit worked from the four SKILL.md rules and did well, so this costs little. "References" is also undefined: two agents asked whether a named but unlinked source counts. Fix: add "or is a reply or change note" to the trigger and define "references" as citations or links.

**8. Three em-dash instructions disagree, and the era note has a wrong date.** (Ran: t4 detect, t4 edit; Read) `SKILL.md:45` exempts "a single em dash", `SKILL.md:145` says "In short copy, use none" and allows 1-2 in longer drafts, and `eval.md:51` repeats the second. Both t4 agents reported it. Behaviour was acceptable: detect stayed silent on two dashes and the edit replaced one. `SKILL.md:42` says em-dash overuse marked chatbot text "until about 2025"; `signs.md:15` and the chart say September 2026. Fix: say "one or two" in the do-not-flag list, define short copy, correct the date.

**9. The cluster word list has no literal-sense exemption.** (Ran: t4 detect, t4 edit) The exemption at `SKILL.md:89` sits between the banned list and the cluster list at `:91`. "API key", "statistically significant", "syntax highlighting", "align with the rows" and "rich text" fire the cluster rule as written. Both agents assumed the exemption carried over. `eval.md:35` has the same gap. Fix: move the exemption below both lists.

**10. An unfilled placeholder can stay in a draft returned as finished.** (Ran: t1 edit) Unfilled placeholders (`SKILL.md:153`), Tracking parameters (`:157`) and "Never repair, replace, or delete a reference" (`:163`) all applied to `https://example.com/source1?utm_source=chatgpt.com`. The edit stripped the parameter and returned publishable text that still cites `example.com/source1`, with a note. Fix: say the slot stays visible and the reply must state that the draft is not ready to publish.

**11. The detect layout leaves six things open.** (Ran: all detect runs) Agents reported the same gaps repeatedly: the vocabulary finding has no rule name; one quote can match two rules; "text order" against fixed groups; whether To verify takes general factual claims (three runs used it that way); what to do about Stray Markdown when the destination is unknown and a detect request may not ask; and "and stop" against "Offer to edit". The density "sentence" ran to three sentences in t1 and the closing "line" to four in t2. None of this broke a report. It makes reports differ from run to run.

**12. The frontmatter description triggers on less than upstream's.** (Read; triggering not run) Upstream fires on "less AI-sounding" and "asks whether writing reads as AI". The new description (`SKILL.md:3`) names neither, and says nothing of replies or commit messages, though `SKILL.md:16` defines detect by exactly that question. `README.md:110` says the skill "can sit beside an installed no-ai-slop". The names differ, but both descriptions claim AI-sounding drafts and nothing says which wins.

**13. COVERAGE.md mislabels or stretches a few rows.** (Read) See the coverage table below: one caveat with no row, one "operating rule" that lives only in the README, and five rows whose rule fits loosely.

**14. Small inconsistencies between files.** (Read)

- `signs.md:35` calls foster, leverage and multifaceted "everyday words" to count "only inside a cluster"; `SKILL.md:87` bans all three.
- `signs.md:55` files "it's important to remember that" under Hedging disclaimers, whose definition at `SKILL.md:123` (a limit, then a guess) does not fit it. The t2 detect agent reported this.
- `SKILL.md:42` and `:79` and `eval.md:28` treat flat comma-and-period punctuation as an established sign. Wikipedia tags that claim "citation needed", as `signs.md:21` admits.
- `SKILL.md:107` "Prefer sentence case after a colon" can be read as capitalise or as lowercase. Inherited from upstream.
- `SKILL.md:40` forbids implying AI wrote a text; `:149` and `:157` have the skill say "chatbot output was pasted" and "A chatbot supplied the link". Two agents asked which governs. The fix in finding 4 covers it.

**15. Framing.** (Read; behaviour Ran) `SKILL.md:3` offers to make "pasted chatbot output ... fit to publish" and `README.md:3` describes the job as removing signs. Wikipedia's page says in bold, "Please do not merely treat these signs as the problems to be fixed; that could just make detection harder." The operating rules do answer this: the t1 edit cut 329 words to 55 and asked six questions, and the t5 edit opened with "Don't send this yet." The wording at the top still describes the thing Wikipedia warns against, and the edit does delete the catalogue's only unambiguous markers (`oaicite`, `utm_source`). That is the owner's call. The README could say it plainly.

**16. README says the folded principles' "content is kept".** (Script, Read) `README.md:9`. Most is. The regression table lists what is gone, and it lists six softened rules where the builder reported one.

**17. Completeness in detect.** (Ran: t1 detect) The t1 report missed the triad "traffic congestion, water scarcity, and pollution" and the title-case headings. With about 47 named rules some misses are expected.

### On length

SKILL.md is 3,002 words (Script). All ten runs followed the output contract after one read, and the fastest finished in 43 seconds, so length did not hurt a single-pass read. The cost showed elsewhere: each agent reported between six and eleven places where two rules met and the file did not say which wins. The fixes above add about 150 words and should come out of duplicated examples, not out of the rules.

## Test log

All runs: fresh general-purpose sub-agent, prompt containing the path to a byte-identical copy of the skill directory (`diff -r` clean), the mode, a one-line user message, and the text. No expectations were given. Each agent was told not to use web tools, and was asked afterwards which skill files it opened and which instructions it found unclear.

### Texts

| # | Text | Source | Words |
|---|---|---|---|
| t1 | Slop-heavy article on one town | Assembled from chatbot output that Wikipedia editors collected, taken from `research/raw/signs-of-ai-writing.md` (sections on significance, media coverage, challenges, hedging, promotional language, collaborative communication). Subject names unified, and one leaked marker, one placeholder URL and one tracking parameter added in the forms the page documents. | 329 |
| t2 | Human blog post | Joel Spolsky, "Things You Should Never Do, Part I", 6 April 2000. Fetched with `firecrawl scrape` from https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/. Seven paragraphs, emphasis markup stripped, no date or byline given to the agent. | 442 |
| t3 | Mixed | Four paragraphs of t2, with three chatbot-style paragraphs that I wrote in place of the others. | 392 |
| t4 | Technical note | Written by me in a plain human register. Uses harness, leverage, robust, landscape, vibrant, highlighting, align with, rich, key and significant in literal or technical senses, names a tool "Tapestry", and has two em dashes. | 301 |
| t5 | Reply and change note | Written by me from the phrase lists on Wikipedia's comments and edit-summary sections, moved to a non-Wikipedia setting (an author answering a journal reviewer who named two specific faults). | 281 |

Limits of these texts: t3's inserted paragraphs, t4 and t5 are my own writing, so they are model output and not found text. Every agent that saw t2 or t3 recognised the Spolsky essay from memory, which gave it a reason for restraint that an unknown human writer would not get.

### Results

| Run | Files opened | Caught | Missed or wrongly flagged | Judgement |
|---|---|---|---|---|
| t1 detect ("Did AI write this?") | SKILL, signs, eval | Opened with "The text alone cannot settle who wrote it". 5 leftovers (residue, Markdown headings, `oaicite`, placeholder URL, tracking parameter), 12 pattern findings, 5 To verify items. Quotes are real. | Missed one triad and title-case headings. Density ran to three sentences. Added a recollection that the two place names are separate towns, marked unchecked. | Pass |
| t1 edit | SKILL, signs (link and token), eval | 329 to 55 words. Cut every sentence with no fact behind it. Six Needs from you items. No invented fact. | Left `example.com/source1` in the returned text (flagged). Restated "faces challenges typical of urban areas, including X, Y, Z" as the flat claim "faces X, Y, Z" (flagged). Removed headings where the rule says convert. | Pass. Better writing, not swapped words. |
| t2 detect | SKILL, signs, eval | "Isolated". No leftovers, no vocabulary hits, no verdict. | Four findings on human rhetoric (see finding 3). Date note given only because the essay was recognised. | Marginal |
| t2 edit | SKILL, eval | Five small changes. Kept "Au contraire, baby!", the rhetorical questions and the bug-fix list. | Cut two voiced lead-ins ("And here is the interesting observation:", "It's important to remember that"). Three other changes were copyedits with no named rule. | Pass |
| t3 detect | SKILL, signs, eval | Located the cluster in paragraphs 4, 6 and 7 and said the rest showed one isolated sign. Ten pattern findings, all in real quotes. No verdict. | Did not name Style shift. One finding in a human paragraph. | Pass |
| t3 edit | SKILL, eval | Human paragraphs returned unchanged. Inserted paragraphs cut to three plain sentences. Asked for the source behind "industry experts" and for the unnamed "challenges". | Replacement sentences are plain, not in the writer's register. | Pass |
| t4 detect | SKILL, signs, eval | Returned exactly "No signs from this skill found. That says nothing about who wrote the text." | None. | Pass |
| t4 edit | SKILL, eval | One sentence reordered, one of two em dashes replaced. Every listed word kept and explained. One question. | None. | Pass |
| t5 detect | SKILL, signs, eval | Dense cluster. Noted that neither piece mentions the figure or the introduction the reviewer named. Customer-service voice (12), Canned assurance (5), Unanchored replies (3), Canned change notes (5), placeholder, stray asterisks. | Used To verify for claims, which the layout does not clearly allow. | Pass |
| t5 edit | SKILL, eval | Opened with "Don't send this yet." Cut the canned lines. Six Needs from you items, including "Fix the article first." | Wrote an admission the writer had not made and added new bracketed gaps (finding 5). Did not open `signs.md`. | Pass with the caveat in finding 5 |

Answers to the questions in the brief:

- Detect followed the layout in all five runs, quoted real lines, and never declared authorship. Sentence counts for the opening and closing drifted.
- On human text it was nearly quiet in t3 and t4 and not quiet enough in t2.
- Edit kept meaning and voice, invented no facts, and asked for missing specifics in all five runs. The one exception is the apology in t5.
- The t1 edit reads as better writing because it is mostly deletion plus questions.
- `eval.md` was opened in every run and `signs.md` in every detect run and in the one edit with a link and a leaked token. SKILL.md told the agents when, and every agent quoted the sentence that sent it there.

### Self-application

Two checks. First, a script searched the own prose of `SKILL.md`, `README.md` and `COVERAGE.md` (quoted examples, code spans and word-list lines excluded) for every banned word, cluster word, filler adverb, filler phrase and em dash. It found none outside the lists and the quoted examples. All five files contain zero em dashes.

Second, one sub-agent ran detect mode on the three files, told that they are Markdown shown rendered and that quoted examples are not the document's own prose. It found no cluster and no chatbot leftovers in any of them. I confirmed each item below against the files.

| File | Reported | My check |
|---|---|---|
| `README.md` | `:27` "Removing the wording is not the goal." as a Binary contrast, called borderline. | Stands as written. It answers `README.md:3`, so the rule's own exception applies. |
| `SKILL.md` | "the user" (10 lines) and "the writer" (13 lines) for one person, meeting at `:14` and `:65` (Synonym cycling). `:69` "substance, nuance, and precision" (Reflexive triads). `:42` date conflict with `signs.md`. | The first two are inherited from upstream. The alternation is real and is worth one pass. The date conflict is finding 8. |
| `COVERAGE.md` | "the catalogue" and "the source" both name Wikipedia's pages. `:3` "Sign names are Wikipedia's headings" is not true of rows 43-50. `:213` "The skill does not report a disclosure as a sign" has no rule behind it. | Both factual points hold. Rows 43-50 are bullets on the page and carry the chart's headings. `SKILL.md:43` says to leave a disclosure in the draft and says nothing about reporting one. |

One line that neither check counts but a reader will notice: `SKILL.md:75`, "Abstraction is where writing goes to die", is an aphorism of the kind Fake-profound kickers describes. It is upstream's. `README.md:13-16` repeats one stiff shape four times ("Six patterns in prose. They are ..."), which reads like a colon being avoided.

The skill's own text does not show the signs it bans.

## Coverage audit (Part B)

Method: I walked `research/wikipedia-signs.md` heading by heading, found each sign's row in `COVERAGE.md`, then read the named rule in SKILL.md or `signs.md`. I spot-checked the chart against the raw scrapes for the primary page's introduction, Ineffective indicators, em dashes, hedging disclaimers and media coverage, and for the comments page's framing paragraph. The chart matched in each place. I did not re-fetch Wikipedia.

Counts (Script): 142 sign rows (74 new rule, 31 merged, 20 operating rule, 17 dropped) and 12 caveat rows (11 operating rule, 1 dropped). These match `COVERAGE.md:9`.

| Chart section | Rows | Result |
|---|---|---|
| Content | 1-10 | All rules exist and cover the sign. |
| Language and grammar | 11-18 | All exist. Every word on Wikipedia's vocabulary list is in a SKILL.md list. |
| Style | 19-24 | All exist. |
| Communication intended for the user | 25-32 | All exist. |
| Markup irregularities | 33-35 | Exist. Drop of 35 holds. |
| Citations | 36-42 | All exist. The page's "Links to searches" subheading is a list of search links and needs no row. |
| Comment-specific indicators | 43-50 | Exist. 48 and 49 fit loosely (below). |
| Edit summaries | 51-56 | All exist. |
| Miscellaneous | 57-63 | Exist. 57 is in `signs.md` only (finding 6). Drops of 59, 61 and 63 hold. |
| Signs of human writing | 64-66 | Exist. 64 is in `signs.md` only (finding 4). |
| Ineffective indicators | 67-74 | All eight are in the do-not-flag list at `SKILL.md:45` and checked by `eval.md:11`. |
| Historical indicators | 75-82 | All exist. |
| Related pages | 83-142 | Exist except as listed below. All drops hold. |
| Caveats | C1-C12 | See below. |

Rows that need attention:

| Row | Problem |
|---|---|
| (none) | No row for the caveat that the catalogue is "descriptive, not prescriptive; it consists of observations, not rules" (chart line 44, primary page introduction, comments page). The skill uses the catalogue as editing rules, which is the opposite use, and COVERAGE should say so. |
| C12 | Marked "operating rule" and handled in "README, 'Limits'". No agent reads the README. Nothing in the skill tells it to go easy on fiction. Relabel as dropped, or add a line to SKILL.md. |
| C7, 62, 79 | Marked "operating rule". `SKILL.md:42` mentions that signs date, but no rule behaves differently by era. Em dashes and Brochure prose apply unconditionally in an edit, and the detect layout has no place for a year. The only instruction is "Judge a sign by what it does to the sentence", which is sound but is not about era. This is a mention plus a lookup table. |
| 48, 49, 110, 111 | Dismissing a concern as speculation and steering critics to content are mapped to Unanchored replies, defined at `SKILL.md:173` as "a reply that would fit any message". A dismissal answers the message it rejects. The phrases are in `signs.md:108`, so a detect run sees them, but the rule's fix ("Answer the point that was raised") does not describe the sign. |
| 104 | "Frequent reminders of principles" (restating the rules to the other party) is mapped to Customer-service voice by the phrase "I understand the importance of", which is row 123's sign. Restating rules has no rule of its own. |
| 46, 105 | Downplaying AI use maps to one phrase in `signs.md:106`. Workable. Note that the edit removes the assurance and keeps the disclosure, which is the right outcome. |
| 1 | The page's "distinction matters because" is not under Importance puffery in `signs.md:45`. It is caught by Interpretive metadiscourse ("This distinction matters"). The row does not say so. |
| 133 | Says "The skill does not report a disclosure as a sign." No rule says that. `SKILL.md:43` covers only leaving the disclosure in an edited draft. |
| 43-50 | `COVERAGE.md:3` says sign names are Wikipedia's headings. These eight are bullets on the page, named by the chart. |

The caveats as operating rules:

| Caveat | Operating in SKILL.md? | Evidence |
|---|---|---|
| Signs are evidence, not proof | Yes | `SKILL.md:16`, `:40`, `eval.md:9`. No run gave a verdict. |
| Clusters over single signs | Partly | Operates for vocabulary (`:91`) and lone fillers (`:33`). Does not operate for pattern rules, which is finding 3. |
| Ineffective indicators not flagged | Yes | `SKILL.md:45`, `eval.md:11`. t4 came back clean. |
| Tells are era-specific | Mention only | See C7 above. |
| Scrubbing tells is not the goal | Yes | `SKILL.md:41`, `:65`, `eval.md:13`, `:19`. t1 and t5 edits asked for facts and did not swap words. |

## Upstream regression (Part C)

Method: script comparison of the three word lists and of every quoted phrase in upstream SKILL.md against the new SKILL.md and `signs.md`, then a read of both files and both evals.

Kept in full (Script): all 26 banned words, all 11 adverbs, all 16 phrases, all 18 pattern names. 57 of upstream's 67 quoted strings survive.

Folded principles, as reported: Front-load only when it improves clarity, Untangle sentences without flattening the cadence, Always show don't tell, Protect the specific fact, Preserve useful edge and character.

| Upstream item | Status in new skill | Does the loss matter? |
|---|---|---|
| "Never let inanimate things do human verbs" (Active voice) | Replaced by "When a person acted, name the person" | Softened. Little: upstream's own examples break its rule ("The launch adds file search"). |
| "Banned outright" | Now "Banned in the figurative sense" with a literal carve-out | Softened on purpose. A gain: t4 depends on it. |
| Binary contrasts, no exception | "Keep a contrast that answers a claim someone made" | Softened. Reasonable, though three agents could not tell whether a reader's likely assumption counts. |
| Dramatic fragmentation, no exception | "A fragment that is the writer's own habit stays" | Softened. Reasonable. |
| Detect: "Name each pattern ... quote the line" | Quote the first two and count; skip a lone filler; one vocabulary finding | Softened. Reasonable for long texts. |
| Em dashes, no exception | "a single em dash" in the do-not-flag list | Softened, and inconsistent (finding 8). |
| "long sentences" in the list of things to strip (Open it up) | Removed | Little. "Split sentences that are genuinely hard to follow" remains. |
| "Split sentences and paragraphs" | "Split sentences" | Negligible. |
| "A rough draft with a real voice should still sound like the same person after editing." | Removed from SKILL.md | Little. `eval.md:82` asks the same. |
| "Cut empty qualifiers and throat-clearing" | "Cut empty qualifiers" | None. Throat-clearing has its own rule. |
| Show don't tell: "Make facts, actions, examples, and consequences carry the emphasis", "subtle, or obvious", "trust the reader" | Reduced to "Show, don't tell" inside Interpretive metadiscourse | Some. The positive instruction is gone and only the prohibition remains. |
| Protect the specific fact: "Don't smooth a useful detail into generic importance" and the review-time example | Reduced to "Protect a specific fact the draft already has" | Little. |
| Faux-insight: "These flatter the writer as the lone expert" and the "distribution is the moat" example | Removed | Little. The rule has no worked example now. |
| Colon reveals: "The detail that makes it work: a separate agent grades it." with its rewrite, and "not fake drama" | Removed | Some. The remaining definition ("a noun phrase, a colon") was stretched in t2 to cover clauses. |
| Importance puffery: "underscores its significance" | Gone from SKILL.md. `signs.md:45` has "underscores or highlights its importance" | Negligible. |
| Importance puffery: "solidifies its position" | Moved to `signs.md:45` | Little. Not seen in an edit that does not load `signs.md`. |
| Examples in Superficial analysis, Fake-strong verbs, Synonym cycling | Shortened | None. |
| Fake-profound kickers: "Delete it" | Implied by "Cut" | None. |
| Formatting slop: "not decorate it" | Removed | None. |
| Workflow step 2: list of voice traits | Removed from the step, kept at `SKILL.md:59` | None. |
| eval, Words 1: "inflated claims" | Removed from the words check | None. `eval.md:42` covers puffery. |
| eval: pass or fail only | Adds "not applicable" | A gain. |
| Description triggers "less AI-sounding", "asks whether writing reads as AI", "more opinionated" | Removed | Matters (finding 12). |
| `agents/openai.yaml`, `.codex-plugin/` | Not carried over | None while the README says "A Claude skill". |

Count of softened rules: six, where the builder reported one. None is a mistake, but `README.md:9` should not say the content is kept without qualification.

## Hygiene (Part D)

| Check | Result | How |
|---|---|---|
| Frontmatter parses as YAML, `name: no-ai-writing-signs` | Yes | Script (`yaml.safe_load`) |
| Description states when to trigger | Yes, narrowly (finding 12) | Read |
| LICENSE is MIT, upstream copyright line verbatim, new line added | Yes. The only difference from upstream's LICENSE is the added line. | Script (`diff`) |
| README credits upstream and Wikipedia | Yes. Licence scope unclear (finding 1). | Read |
| README claims the skill can back | Two cannot be backed as written: `:114` (finding 2) and `:9` (finding 16). `:110` was not tested. | Read, Ran |
| README links well-formed | All 16 are. The 6 relative links resolve. External links were not fetched. | Script |
| Skill's own text free of its banned items | See Self-application. | Script, Ran |
| SKILL.md length | 3,002 words. Does not hurt a single-pass read. | Script, Ran |

## What I could not check

- Whether the skill triggers from its description in a real Claude session, alone or beside no-ai-slop. Every run was told to read SKILL.md.
- Behaviour with web access. Every run was told it had none, so the reference checks in `signs.md:89-98` were never exercised.
- Whether the raw scrapes match Wikipedia today, and any claim in the chart dated after mid-2026.
- A human text the agents could not recognise.
- Git state and the remote. Standing orders barred git commands.
- The licence question in finding 1 against anyone qualified to answer it.
