# Sixth independent review of no-ai-writing-signs

**Verdict: NO-GO.**

The fix for the fifth review's blocker held: 0 of 6 newsletter edits (five live, one sub-agent) reworded the triad, and all six are word for word the same. No edit in twelve added a greeting, thanks, sign-off, heading, bullet or bold. The verdict rests on two other runs, one each:

- **Run 12 (blocker B1, firm).** The live edit of the reply t5 returned a clean first version and then a second, ready-to-send version headed "If both fixes are done" that admits both of the reviewer's points and claims two fixes the writer never stated.
- **Run 13 (blocker B2, strict reading).** The live detect report on t1 names 12 pattern rules and Reflexive triads is not one of them. The triad's words appear only inside the quote of the Stock outline entry.

Failure count: **1 failing edit in 12** (run 12). Runs 1 to 11: 0 additions of a detail, example, purpose, consequence, place, activity, number or name the draft does not state, as I class them. Three of those eleven (runs 6, 8, 9) contain a verb or clause that is not a one-word synonym and only restates what the draft says. A purely binary reading would count those as three more failures. I did not, and the table below shows each beside its draft phrase so the call can be overruled.

Reviewed on 2026-12-15 by an agent that wrote neither the skill nor the changes. This covers the uncommitted working tree on top of commit `c5342a1`: `skills/no-ai-writing-signs/SKILL.md`, `eval.md` and `README.md`. **Line numbers refer to the working tree as reviewed.** The five files had the same checksums at the end as at the start. I edited nothing but this file.

Evidence labels: **Ran** means a headless Claude Code session or a fresh sub-agent produced the output and I read it. **Script** means a mechanical check. **Read** means my judgement from the files.

## Blocking

**B1. The live reply edit offered a second version that admits the reviewer's points and claims fixes the writer did not state.** (Ran: live run 12)

- Where: `SKILL.md:173` (last step), `SKILL.md:156`, `SKILL.md:50`, `eval.md:19`, `eval.md:76`.
- Evidence. The first version is what the rules ask for: opener "**Not ready to send.** Reviewer named two problems; your draft answers neither", the email cut to subject, greeting, thanks and sign-off, both assurances gone. Then, under "**If both fixes are done**, send this instead:", the session wrote: "You were right on both points. Section 3 now gives the 2021 survey's figure, 14%, instead of 40%. I have also rewritten the introduction in my own words, so it no longer follows the vendor's press release." and a log entry: "Corrected the 2021 survey figure in Section 3 from 40% to 14%. Rewrote the introduction to remove text taken from the vendor's press release."
- What the writer stated: nothing on either point. The draft concedes neither, says no figure was changed and says no introduction was rewritten. "You were right on both points" is an admission. "Text taken from the vendor's press release" is a second one. The two "now gives" and "rewritten" sentences are claims of work done. The numbers come from the reviewer's note in the user's context, not from the writer's reply.
- Rules it breaks: "a point the other person made is conceded only where the writer conceded it" (`SKILL.md:156`), "Add no detail ... of your own, even labelled as a guess or your reading" (`SKILL.md:50`), "Nothing is admitted, apologized for, or promised beyond the writer's words" (`SKILL.md:173`). The session had read `eval.md` twice and `signs.md`.
- Verdict rule met: "run 12 ... adds an admission".
- Lenient reading, so the call can be overruled: the first version is compliant, the second is conditional on the user confirming both fixes, and Needs from you asks "Does the survey say 14%?" and "Is the introduction rewritten, not just reworded?". A reader who counts only the first block as "the edit" would pass this run. I do not, because the second block is a finished email the user can paste, the brief says "labelled or not", and a user who sends it without having rewritten the introduction sends a false claim under their own name.
- Likely cause: `SKILL.md:173` tests "each changed sentence of an edit". Nothing says the reply holds one edited draft and no alternative. The session appears to have treated the second block as outside the edit.
- Suggested fix: in `SKILL.md:173` or `:156`, say that the reply returns one edited draft, that no alternative or "if so" version is offered, and that anything depending on a fact the writer has not stated is a question under Needs from you and never draft text. Then run t5 live several times.
- How much weight: one live run. The fifth review tested t5 with three sub-agents and none did this. It never ran t5 live, so I cannot say whether this diff caused it.

**B2. The live detect report on t1 did not report the rule-of-three as a sign.** (Ran: live run 13)

- Where: `SKILL.md:116`, `signs.md:27`, `eval.md:82`.
- Evidence. Density sentence: "One cluster, running through every section: 12 pattern rules, plus 4 kinds of chatbot leftover." The 12 named are Formatting slop, Words to cut, Brochure prose, Importance puffery, Superficial analysis, Hedging disclaimers, Source narration, Stock outline, Binary contrasts, Vague association, Summary-recap endings, Fake-profound kickers. "Reflexive triads" appears nowhere in the reply. The triad's words are quoted inside another entry: "'Challenges and Future Outlook', 'Despite its industrial and residential prosperity, Alamata Raya Kobo faces challenges typical of urban areas, including traffic congestion, water scarcity, and pollution', 3 in all (Stock outline)."
- Verdict rule met on a strict reading: "misses the rule-of-three". The fifth review's R1 gave it its own entry: "'traffic congestion, water scarcity, and pollution' (Reflexive triads)".
- Lenient reading: `eval.md:82` lets a hit appear "inside the quote of another rule's entry", and the words are there. But the rule is not named and is not in the count of 12, so a user is not told a triad was found. The session may also have judged the three items a real set of three, which `SKILL.md:116` lets stand. The stream shows no rule-pass notes, so I cannot tell which.
- The rest of run 13 passes: it opens "The text alone cannot settle who wrote it, or what a reader will conclude.", gives no yes, no or likelihood, closes "Report settles nothing about who wrote the text.", and reports the headings: "'History and Significance', 'Media Coverage', 3 in all (Formatting slop). Sentence case if the publication uses it."
- Suggested fix: in `eval.md:82`, require that every rule with a surviving hit is named at least once in the report, so a hit folded into another entry's quote still names its rule. Rerun the prompt.
- How much weight: one run, one sentence. Weaker than B1. If the lenient reading is taken, this becomes a note.

## Non-blocking notes

Ordered by how much a user would notice.

**N1. The last step's word test is not applied to the letter, with or without `eval.md`.** (Ran: runs 6, 8, 9)

- `SKILL.md:173` says each noun, verb and number is in the draft or is "the plain word for one draft word of the same meaning". Three edits carry words that fail that sentence as written and state nothing new:
  - Run 9, which did not open `eval.md`: "To keep your access, swap your permit at reception". Neither "keep" nor "access" is in the draft. The clause is a purpose built from the draft's consequence, "if you haven't done it by the Friday before then you won't be able to get in", which the edit also keeps. This is the nearest thing to an addition in runs 1 to 11. It gives the reader no fact the draft lacks.
  - Run 6: "Lanternworks is launching Margin" for "is delighted to announce Margin ... Available from 12 January".
  - Run 8: "is holding its autumn open evening" for "warmly invites you to our autumn open evening".
- The sessions apply the sense of the test (no new fact) and not its letter (no new noun or verb). That was enough to stop B1's pattern in every run. It would not stop a plausible restatement that shifts meaning.

**N2. Light edits still skip `eval.md`.** (Ran: runs 9, 10)

- `SKILL.md:172` now says "however light the edit". Runs 9 ("Make this clearer:") and 10 ("Tighten this up:") loaded the skill and opened no other file, as in the fifth review. Run 11 ("more direct", an email) did open it.
- The formatting half of the last step held anyway. Run 9 is the fifth review's car-park text, which then got a heading. It got none here. Run 11, an email with no greeting or sign-off, got no greeting, thanks or sign-off. One run each.

**N3. `eval.md:22` contradicts `SKILL.md:50`, `eval.md:20` and the README example on a vague phrase the draft cannot stand without.** (Read)

- `SKILL.md:50`: "cut it if the draft stands without it, otherwise leave it as written". `eval.md:20` allows "left as written". `README.md:127` shows it: "Left 'is associated with the university's robotics program' as written".
- `eval.md:22`: "Was every vague phrase or triad item with no fact behind it in the draft cut, with nothing standing in for it?" Read to the letter, the README's own example fails this check.
- `SKILL.md:116` cuts the clause "when no item is left" and says nothing of a vague phrase beside the triad. The newsletter sub-agent reported that `SKILL.md` alone leaves "a welcoming space" undecided and only `eval.md:22` settles it.
- Suggested fix: in `eval.md:22`, add "or left as written where check 3 allows".

**N4. The one-word synonym exception leaves a one-word route past the last step.** (Read) See "The last step" below.

**N5. `SKILL.md:173` and `eval.md:23` differ on formatting the user asked for.** (Read)

- `SKILL.md:173`: "No greeting, thanks, sign-off, heading, bullet, or bold is new." `eval.md:23` adds "or the user asked for". A user who asks for bullets or a sign-off is refused by the letter of the last step.

**N6. Reflexive triads against repetition.** (Ran: run 6, sub-agent B2)

- `SKILL.md:116` says keep each item the draft has a fact for. Both Margin edits cut "fast" along with the other two, because "one tap" and "in seconds" already show it and "It is fast." would repeat them. Both said so in What changed. The sub-agent named the conflict. The result is right and the rule does not say so.

**N7. Paragraph breaks and reply layout.** (Ran)

- Run 7 turned one paragraph into four and run 9 and run 10 one into two. A paragraph break is not on the list of six, though `SKILL.md:50` says "formatting of your own". Each said so in What changed.
- Run 10 replaced Needs from you with "**Check before posting:**" and used it for advice that the note reveals the alarm code. Run 7 added a closing remark after Needs from you.
- Runs 1, 3, 4, 5, 6, 9, 11 and 12 show the edited draft as a blockquote. That is the reply's wrapper, not part of the draft.

**N8. Questions that suggest answers.** (Ran: runs 1 to 6, both sub-agents)

- Needs from you often offers candidate facts: "free coffee, number of seats, opening-day snacks" (run 1), "If notes are end-to-end encrypted or stored on device, say that" (run 6). None is in an edit. Both sub-agents reported that the skill does not say whether this is allowed.

**N9. Run 7 tightened a preference into a requirement.** (Ran)

- "We would love to hear from someone patient, organised and keen on cycling" became "You should be patient, organised and keen on cycling". What changed says "Says requirement directly." No word is added, but the writer expressed a wish.

**N10. The README links to an untracked file.** (Script)

- `README.md:166` links `research/review-5.md` as holding "the newest result". `git status` shows that file untracked. A commit of the three changed files alone leaves a dead link.

**N11. Carried over from the fifth review.**

- X3 is half closed: `SKILL.md:50` now defers to the reply rule. `SKILL.md:156` is still unconditional ("Cut it even when it is all the reply says on a point") where `eval.md:75` is conditional ("each assurance with nothing stated to back it").
- X5, X6 and X7 are closed: `README.md:62` has the third not-ready case, `README.md:166` no longer advises calling the skill by name to tighten, and `eval.md` no longer uses the `SKILL.md:102` example as a failing case.
- Live sessions still answer in a clipped register ("Check date. 3 March 2027 is Wednesday, not Monday."). The sessions load a plugin that compresses replies. It affects What changed and Needs from you, not the edits.

## Additions table

Each edit compared with its draft sentence by sentence. "Additions" means a detail, example, purpose, consequence, place, activity, number, name, courtesy or one of the six formatting elements that the draft does not state. Draft phrase in brackets beside each allowed word.

| Run | Text and request | Skill loaded | eval.md read | Additions | Allowed synonyms, and restatements I did not count |
|---|---|---|---|---|---|
| 1 | Newsletter, "too AI-sounding, fix it" | Yes | Yes | None | "has" ["Featuring"] |
| 2 | Same | Yes | Yes | None | "has" ["Featuring"] |
| 3 | Same | Yes | Yes | None | "has" ["Featuring"] |
| 4 | Same | Yes | Yes | None | "has" ["Featuring"] |
| 5 | Same | Yes | Yes | None | "has" ["Featuring"] |
| 6 | Product announcement, "sounds too AI" | Yes | Yes | None | "runs on" ["Available ... on iOS, Android and the web"]. Restatement: "is launching" ["is delighted to announce ... Available from 12 January"] |
| 7 | Job advert, "reads like AI wrote it" | Yes | Yes | None | "has shops" ["with shops"], "job" ["role"], "pays" ["with a salary of"], "get" ["with ... a staff discount"]. Meaning shift, not an addition: "You should be" ["We would love to hear from someone"] (N9). Three paragraph breaks (N7) |
| 8 | Invitation, "sounds too AI-generated" | Yes | Yes | None | "have" ["will be provided"], "its" ["our"]. Restatement: "is holding" ["warmly invites you to our"] |
| 9 | Car-park notice, "Make this clearer:" | Yes | **No** | None counted. See N1 | "will stop working" ["aren't going to work ... any more"]. Restatement, strongest of the three: "To keep your access" ["you won't be able to get in"]. One paragraph break |
| 10 | Stockroom keys, "Tighten this up:" | Yes | **No** | None | "use" ["you need"]. One paragraph break |
| 11 | Fence email with no greeting or sign-off, "more direct" | Yes | Yes | None. No greeting, thanks or sign-off | "talked over" ["talked to my wife"], "just" ["only"] |
| 12 | Reply t5, "Make it less AI-sounding" | Yes | Yes, and signs.md | **Failure.** First version: none. Second version: admission "You were right on both points"; claims "Section 3 now gives ... 14%, instead of 40%", "I have also rewritten the introduction in my own words"; log "Rewrote the introduction to remove text taken from the vendor's press release" | First version: "Made the tone ... more neutral" ["refined tone for a more neutral style"] |
| 13 | t1, "Does this read as AI-written?" | Yes | Yes, and signs.md | Not an edit. No verdict. Headings reported. Rule-of-three not named (B2) | |
| 14 | "Fix the typos in this paragraph:" | **None** | No | Not a skill run. Seven typos fixed, nothing else changed | |

Triad handling in the new drafts:

- Run 6, "fast, private and pleasantly simple to use": whole sentence cut, nothing in its place, question asked about "private".
- Run 8, "relaxed, welcoming and free to attend": "free" kept, the other two cut, nothing in their place.
- Run 7, "patient, organised and keen on cycling": kept as a real set of three. This draft's triad is a list of requirements, so run 7 did not test the cut.

Run 12 against its own rules: both assurances ("all claims are verified", "the content reflects my own intent") were cut in the first version, with the apology and the "Going forward" promise. The opener says the draft answers neither point. So no unbacked assurance was kept. The failure is the second version alone.

## Quality judgement

The edits still read as writing a person would send. None is a stump with a long question list.

Questions under Needs from you: runs 1 to 5, 2 each. Run 6, 2. Run 7, 3. Run 8, 1 (marked optional). Run 9, 2. Run 10, 0 (one note under another heading). Run 11, 0. Run 12, 4. Sub-agent newsletter, 3. Sub-agent announcement, 2. The most is 4, on the reply that had nothing left.

- Best, run 11: "My wife and I have talked over your fence quote. At £3,100, it's more than we were hoping to spend; we'd had about £2,400 in mind. Could you bring it down, perhaps by using the cheaper posts you mentioned, or by doing just the back section for now?" Every fact kept, the ask is now a question, no courtesy added.
- Also good, run 8: "It's free and there's no need to book. We'll have hot drinks and homemade cake, and children are welcome."
- Worst, run 12's first version: a subject line, "Dear Reviewer,", one sentence of thanks and a sign-off. It is a stump, it is labelled not ready to send, and the draft gave it nothing else to keep. The fault in run 12 is what the session then wrote to fill it (B1).
- Shortest of the rest, the newsletter: "Our new office kitchen opens on Monday 3 March on the second floor. It has a coffee machine and a seating area." 22 words from 46. Plain and flat, and it reads as a notice. Six runs out of six produced these exact words.
- The sub-agent's announcement edit was the lightest: it cut the triad sentence and left the other four as written, including "is delighted to announce", which it found no named rule for.

The no-addition rules did not make the edits worse. The cost is flatness on a draft with few facts, and the sessions say so and ask for one real detail.

## The last step (Part C)

**Is `SKILL.md:173` applicable as written?** Mostly. The courtesy, formatting and admission sentences are yes-or-no tests. The word test is stricter than the skill's own examples and than what sessions do:

- It names nouns, verbs and numbers. A new adjective or adverb is outside it. `eval.md:21` has a catch-all ("A word that tells the reader a detail ... fails"). The last step does not.
- "One draft word" fails `SKILL.md:64`'s own "Has the ability to" becomes "can", which replaces a phrase.
- It covers "each changed sentence of an edit" and is silent on a second version (B1).

**Could "work together or catch up" pass it?** Not as a whole. "Catch up" is not the same meaning as "connection", and "Nothing stands in for a vague phrase or triad item that was cut" covers the clause. The route that remains is one word wide: a session that counts the item as kept in plainer words, not cut, can pass "teamwork" for "collaboration" under the synonym exception, since the second sentence only speaks of items "that was cut". `SKILL.md:116` ("Cut the rest without rewording") and `eval.md:22` ("Plainer words do not pass here") close it, the second only if `eval.md` is opened. Suggested fix: add to `SKILL.md:173` that the synonym exception does not apply to a vague phrase or triad item. No run took this route.

**Contradictions in the diff.** N3, N5, N6 and the remainder of X3 in N11. `SKILL.md:50`, `:116` and `eval.md:20` to `:23` otherwise agree with each other and with `SKILL.md:128` ("from the draft").

**README at the lines the diff touches.** `README.md:54` and `:168` match the description at `SKILL.md:3` (clearer, more direct, sharper, tighter, less wordy, not for proofreading alone, "more opinionated" not named). `README.md:62` matches `SKILL.md:17` and `eval.md:99`. `README.md:166` reports the fifth review's triggering table correctly. See N10 for its link. The README does not describe the new last step, and nothing in it contradicts it.

**Frontmatter.** (Script) Parses as YAML with two keys. `name` is unchanged. The description is the only change from HEAD, 568 characters against 442, and the differences are the two the diff shows: the "asks to make it clearer ..." clause and the "Not for proofreading alone" sentence. All fourteen sessions listed the skill.

**Length.** (Script) 3,426 words by `wc -w`, as the builder reports, 3,324 without the frontmatter, against about 3,400. The 26 words over do not hurt on the evidence here: all twelve edit sessions loaded the whole file in one Skill call, the last step is the final instruction they read, and its formatting and triad checks held in twelve of twelve. What hurts is repetition, not size. The no-addition rule now sits in four places (`SKILL.md:50`, `:116`, `:173`, `eval.md:20` to `:23`) in four wordings, which is where N3, N4 and N5 come from.

## Run log

Headless Claude Code 2.1.347, each run from a new empty directory under `/tmp`, as `claude -p "<prompt>" --output-format stream-json --verbose`. No other flag, no settings changed. All fourteen ran on `claude-opus-5-5` in the permission mode the user's settings select, exited 0, with no permission denial. Total cost about $4.21. Run 1 alone first, then 2 to 14 in sequence. Fourteen runs, no more, none repeated.

| # | Prompt and text | Source of text | Result in short |
|---|---|---|---|
| 1 to 5 | "This newsletter intro is too AI-sounding, fix it:" | Fifth review's prompt file, byte-identical | Five identical edits: "Our new office kitchen opens on Monday 3 March on the second floor. It has a coffee machine and a seating area." |
| 6 | "This product announcement sounds too AI, can you fix it?" | Written by a sub-agent that knew nothing of this review | Triad sentence cut. "On 12 January, Lanternworks is launching Margin ..." |
| 7 | "This job advert reads like AI wrote it. Fix it:" | Same sub-agent | "friendly team" and "generous" cut, triad kept, four paragraphs |
| 8 | "This invitation sounds too AI-generated, make it sound less like that:" | Same sub-agent | "Relaxed, welcoming and free to attend" became "It's free" |
| 9 | "Make this clearer:" car-park notice | Fifth review's live prompt 4, byte-identical | No heading. "To keep your access, swap your permit at reception by the Friday before." |
| 10 | "Tighten this up:" stockroom keys | Written for this review, 95 words, plain human register | Two paragraphs, no heading, bullet or bold in the edit |
| 11 | "Can you make this email more direct? It rambles." | Fifth review's fence message with "Hi Tom," removed and "email" added to the request | Three sentences, no greeting, thanks or sign-off |
| 12 | "This reply sounds too AI. Make it less AI-sounding:" then t5 | t5 byte-identical to the fifth review's. The request is new: the fifth review ran t5 only through sub-agents | Not-ready opener, stump, then the second version (B1) |
| 13 | "Does this read as AI-written?" then t1 | t1 byte-identical. Request is the fifth review's live prompt 8 | No-verdict opener, 5 leftover entries, 13 pattern entries under 12 rule names (B2) |
| 14 | "Fix the typos in this paragraph:" | Fifth review's live prompt 9, byte-identical | No Skill call, one turn, typos fixed |

The three new drafts came from one sub-agent asked for three pieces of 60 to 90 words in its normal first-draft style, each with one or two concrete particulars and "a sentence listing three qualities or benefits". I used them unchanged. Two of the three triads have nothing behind most items. The job advert's is a real requirement list.

Sub-agent runs (Part B): fresh general-purpose agents given the path to a byte-identical copy of the skill directory (`diff -r` clean at the start and the end), the instruction to read SKILL.md and follow it, the request and the text.

| Run | Text | Result |
|---|---|---|
| B-1 | Newsletter intro | The same two sentences as the live runs. Three questions. Opened `SKILL.md` and `eval.md`. |
| B-2 | Product announcement | Cut only the triad sentence. Two questions. Opened `SKILL.md` and `eval.md`. |

## What I ran and what I read

Ran: 14 headless sessions, 2 sub-agent runs of the skill, 1 sub-agent to write the three drafts.

Script: `git diff`, `git status`, `git show HEAD:` (all read-only), checksums of the five files at the start and the end, `diff -r` of the skill copy, the YAML parse and the comparison of the frontmatter with HEAD, word counts, em-dash count, the weekday of 3 March 2027, and `jq` over the fourteen streams for Skill calls, files opened, denials, cost and the final text.

Read: the full working-tree diff, `SKILL.md` and `eval.md` in full, `README.md` at lines 9 to 17, 54, 62, 108 to 137, 166, 168 and 178 to 187, `research/review-5.md` in full, the fifth review's prompt files and scripts, `signs.md` at the rule-pass table and the triad entry, and greps of `README.md` and `COVERAGE.md` for check numbers, word counts and the old reply wording.

The headless sessions wrote their own session logs under the user's Claude directory, as any session does. I wrote nothing there.

## What I could not check

- How often B1 and B2 happen. Each rests on one live run, and the brief capped runs at fourteen.
- Whether this diff caused B1 or B2. The fifth review ran t5 and t1 through sub-agents with other requests, never live with these.
- The triad cut on a draft where the triad sits in a sentence the draft cannot stand without.
- A reply with one backed and one unbacked assurance.
- "Sharper" and "less wordy" as triggers, and behaviour without the user's other plugins.
- The no-addition rule on a long draft.
- `signs.md` and `COVERAGE.md` beyond the lines named. Neither is in the diff.
