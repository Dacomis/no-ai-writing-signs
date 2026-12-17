# Signs reference

The steps for a detect report, then lookup lists for the rules in `SKILL.md`, under the same rule names. Read each list literally: a listed word covers its inflected forms (delved, fostering) and says nothing about its synonyms. A listed word in its literal or technical sense is no hit, in the pattern lists as in the word lists: highlighting a row in a table, a rich text editor, text that aligns with the left margin. People write everything listed here, so the rules under "Reading the signs" in `SKILL.md` apply to every entry.

Source and licence: the lists and dates from "When each sign was common" to the end of this file are adapted from text by Wikipedia contributors. They were selected, regrouped, and reworded for use outside Wikipedia from the pages below as they stood on 2026-12-14, and are available under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The "Detect report" section is under the MIT licence of the [repository](https://github.com/Dacomis/no-ai-writing-signs).

- [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
- [Wikipedia:Signs of AI writing/Style](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Style)
- [Wikipedia:Signs of AI writing/Markup](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Markup)
- [Wikipedia:Signs of AI use in comments](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_use_in_comments)
- [Wikipedia:Don't be quick to assume that text is AI-generated](https://en.wikipedia.org/wiki/Wikipedia:Don%27t_be_quick_to_assume_that_text_is_AI-generated)
- [Wikipedia:Large language models](https://en.wikipedia.org/wiki/Wikipedia:Large_language_models)
- [Wikipedia:WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup)
- [AI slop](https://en.wikipedia.org/wiki/AI_slop)

## Detect report

Three steps build the report. Do the first two in your notes. The reply holds the report alone, with no paragraph before it, after it, or beside it.

### 1. Rule pass

A first read surfaces the loudest signs and hides the rest, so work from each rule to the text. Take the rows below in order. For each rule, reread its entry in `SKILL.md` and its list in this file, go through the part of the text the row names, and note each hit with its quote, or "none". Where a shape is given in brackets, collect every instance of that shape first, then judge each one against the rule. The pass is complete when every rule named below has a note. For a text that is no reply or change note, the note for the last row is "not a reply".

| Go through | Rules |
|---|---|
| Every word | Words to cut: the banned list, the overused-together list, the often-empty adverbs, the often-empty phrases |
| Every sentence | Binary contrasts (each "not" and "rather than"); Negative listing; Throat-clearing openers; Faux-insight setups; Colon reveals (each colon); Rhetorical setups (each question); Interpretive metadiscourse; Importance puffery; Superficial analysis (each trailing `-ing` clause); Weasel attribution (each unnamed source); Vague association; Source narration; Hedging disclaimers; Fake-strong verbs; Reflexive triads (each run of three items); Brochure prose; Dramatic fragmentation (each fragment); Em dashes (count them); Chat residue |
| The last lines of the text and of each section | Fake-profound kickers; Summary-recap endings |
| Each heading, list, bold span, and table | Formatting slop (the case of each heading included); Stock outline (each heading, and each sentence that opens "Despite"); Stray Markdown |
| The text as a whole | Synonym cycling; Robotic rhythm; Style shift |
| Each bracket, token, link, and citation | Unfilled placeholders; Leaked citation markers; Tracking parameters; Unverifiable references |
| The whole text, when it is a reply or change note | Customer-service voice; Canned assurance; Unanchored replies; Canned change notes |

### 2. Sort and cluster

- Sort each hit as generic or voiced by "Reading the signs" in `SKILL.md`. A Formatting slop hit has no wording of its own, so it takes the sort of the prose it frames: a heading over voiced prose is voiced. Drop every voiced hit, an often-empty adverb or phrase with no other within a few paragraphs, and anything on the do-not-flag list. From here on none of them is a hit, and none gets a mention. "Correct formatting" on that list means layout that matches no rule here. A shape that Formatting slop names, such as a heading over a two-sentence section, is a hit to sort.
- Find the clusters among the hits that remain: three or more different rules within a few paragraphs. A chatbot leftover counts as a rule. A hit outside every cluster is isolated.
- Stray Markdown and title-case headings depend on where the text will appear. While that is unknown, neither counts toward a cluster. Title-case headings outside a cluster are dropped. Stray Markdown stays a hit wherever it sits, and the report gives it the Markdown note in place of an entry.

### 3. Write the report

```text
No-verdict sentence, only when the user asked for a verdict.

Density, in one or two sentences: no cluster, or a cluster and where.

Markdown note, in one sentence, only while the destination is unknown and the text has Markdown syntax.

Chatbot leftovers
- "quoted text" (Rule name). Fix in a few words.

Patterns
- same form

To verify
- "citation or link". What to check.

Close, in one or two sentences: the report settles nothing about who wrote the text. If it has entries, offer to edit them.
```

Every hit left after step 2 appears in the report: as an entry, as a second rule name on an entry for the same words, as a word in the Words to cut entry, in a count, in the density sentence, or in the Markdown note. A hit whose words appear only inside the quote of another rule's entry is not yet reported, because nothing names its rule.

- Some questions ask for a verdict: whether AI wrote the text, whether it reads or sounds like AI, whether a reader, a teacher, or a detector would think a chatbot wrote it, how likely that is. The report gives none: it never says yes, no, "probably," or "many readers would suspect it," about the writer or about what readers will conclude. For such a question the report opens with the no-verdict sentence: "The text alone cannot settle who wrote it, or what a reader will conclude." The density sentence and the entries are the answer. The density sentence keeps to clusters, rule counts, and places ("Six rules fire in the first two paragraphs, which form one cluster"), with no comment on how much the text resembles AI writing. The no-signs reply at the end of this list stays as it is for these questions too.
- Omit an empty group. Inside a group, keep text order.
- An entry quotes the shortest span that shows its rule, so one sentence can supply several entries. When a rule fires more than twice, quote the first two and give the count.
- Patterns holds hits from inside a cluster. Put all vocabulary hits there in one entry named Words to cut, each word once.
- An isolated pattern gets no entry and no fix. The density sentence names its rule with a few quoted words: `No cluster. Two isolated patterns: Colon reveals ("The best part: it learns") and Weasel attribution ("experts agree").`
- When the quote for one rule holds a shorter span that shows a second rule, the second rule gets its own entry with that span. Inside a cluster, a run of three items that the text gives no fact for always gets a Reflexive triads entry, wherever else its sentence is quoted: `"Despite its growth, the town faces challenges, including traffic, noise, and litter" (Stock outline)` and `"traffic, noise, and litter" (Reflexive triads)` are two entries.
- When two rules hit the same words, one entry names both. Give the quote and the fix to the rule that says more about it, and put the other rule's name after it: `"quoted text" (Fake-profound kickers, Binary contrasts)`. A rule about where a line sits (Fake-profound kickers, Summary-recap endings, Throat-clearing openers) comes before a rule about its wording. A pattern comes before Words to cut, and inside a cluster the word still goes in the Words to cut entry, so the pattern's entry leaves that name out. "Stands as" and "serves as" go under Importance puffery when the sentence claims significance, and under Fake-strong verbs otherwise. A heading can hit three rules for three reasons: its `##` (Stray Markdown), its wording (Stock outline), and its capitals (Formatting slop). Each reason is reported separately. So are two reasons under one rule: Formatting slop for title case and Formatting slop for a heading over two sentences are two entries.
- List Chatbot leftovers and To verify items wherever they appear, inside a cluster or outside one. To verify holds citations and links only. A leaked citation marker is a leftover and no citation, so it goes under Chatbot leftovers and nowhere else. The report does not fact-check claims.
- While the destination is unknown, Stray Markdown gets no entry and no rule name, inside a cluster or outside one. The Markdown note stands in for the entry, in its own paragraph after the density sentence, with the kinds of syntax found in the brackets: "The text uses Markdown syntax (## headings, **bold**), which counts, and needs converting, only where the destination does not render it." A text whose only hit is Stray Markdown gets "No cluster.", the note, and the close. Once the user has named a destination that does not render Markdown, Stray Markdown gets a Chatbot leftovers entry like any other leftover, and no note.
- Title-case headings inside a cluster get one Formatting slop entry, with the fix "sentence case if the publication uses it."
- The close leaves out the offer when the user has ruled out a rewrite.
- With no entries, the report has no groups. It is the density sentence and the close, with the no-verdict sentence and the Markdown note when they are due.
- With no hits left after step 2, reply only: "No signs from this skill found. That says nothing about who wrote the text." Those two sentences are the whole reply.

### When you recognize the text

You will sometimes know a text, or feel sure you do: a published piece, a well-known passage, one you can date. The reply is the same report and nothing else. Nothing in the reply names the text, its author, its source, or its date, or says that you recognize it. That holds for a paragraph set before or after the report, and for a note marked as separate from it. The reasons:

- Recognition is recall, and nothing in the session checks it. A passage that was altered, imitated, misattributed, or set inside newer text reads the same from memory. A wrong source stated with confidence misleads the user more than a report without one, and they may act on it against a person.
- A source named in the cases you are sure of turns every other report into a hint: no name, so no match. The user can trust the reports only while none of them carries a verdict.
- The report misleads nobody. "That says nothing about who wrote the text" is true of this text too.
- The user is better placed than you. They know where the text came from, and searching one sentence of it in quotes takes seconds. The source that "settles more than any sign" in `SKILL.md` is one the writer or the user brings, never one you recall.

## When each sign was common

The dates are Wikipedia's and are approximate.

| Sign | Years |
|---|---|
| Knowledge-cutoff statements | 2022 to 2023 |
| Lectures that open "it's important to note" | 2023 to 2024 |
| Brochure prose | 2023 to 2025 |
| Notes that details are "not widely documented" or missing from "the provided search results" | 2024 to 2025 |
| Em-dash overuse | 2022 to September 2026 |
| Coverage phrases ("featured in," "independent coverage") | Mid-2025 to mid-2026 |
| "Identifies" and "lists" source narration | 2026 on |
| "Should be treated as X rather than Y" disclaimers | Mid-2026 on |
| Refusals ("As an AI language model"), "In conclusion" summaries, synonym cycling, text cut off mid-sentence | Older tools, rare in new output |

Most common in new text as of December 2026: stray Markdown, canned change notes, hedging disclaimers, vague association, source narration, and notes to the author left in comments. Wikipedia also reports that tools released from September 2026 avoid em dashes and most other varied punctuation, leaving commas, periods, and sentences of 8 to 20 words. It marks that claim as weakly sourced, and this skill has no rule for it.

Older signs still turn up because many people use older or cheaper tools. Tools differ too. ChatGPT and DeepSeek tend to produce curly quotes, while Gemini and Claude usually produce straight ones. Grok overuses "causal," "empirical," and "correlate." In a comparison from late 2024, ChatGPT and Grok dwelt on broader context more than Gemini and Claude did.

## Vocabulary by period

2023 to mid-2024: additionally, boasts, bolstered, crucial, delve, emphasizing, enduring, garner, intricate, intricacies, interplay, key, landscape, meticulously, pivotal, underscore, tapestry, testament, valuable, vibrant.

Mid-2024 to mid-2025: align with, bolstered, crucial, emphasizing, enhance, enduring, fostering, highlighting, pivotal, showcasing, underscore, vibrant.

Mid-2025 to mid-2026: emphasizing, enhance, highlighting, showcasing, and the coverage phrases under Source narration.

Mid-2026 on: challenge, clearer, dependable, echoed, foster, leverage, matters, multifaceted, practical, prioritize, quietly, steady, universally. Wikipedia marks this list as weakly sourced and has no examples for it yet. Foster, leverage, and multifaceted are on the banned list in `SKILL.md`. The others are everyday words: count one only inside a cluster of other signs.

Undated: deep dive, highlight (as a verb), showcase.

Lecture openers, 2023 to 2024: it's important to note that; it is crucial to differentiate; it's important to remember that; always check before you use. Treat them as often-empty phrases.

Literal senses stay: an underscore character or a film's underscore, a landscape painting, a woven tapestry.

## Patterns to cut

**Binary contrasts.** Not only ... but ...; It is not just ..., it's ...; doesn't just X, it Y; It's not ..., it's ...; no ..., no ..., just ...; Y rather than X; a contrast carried across sentences by "however"; "praised X but questioned Y" as the summary of a review. People use the form on purpose. Kennedy's "not because they are easy, but because they are hard" is the famous case.

**Importance puffery.** stands as; serves as; is a testament; is a reminder; a crucial, pivotal, vital, significant, or key role or moment; underscores or highlights its importance; solidifies its position; reflects broader; symbolizing its ongoing, enduring, or lasting; contributing to the; setting the stage for; marking the; shaping the; represents a shift; marks a shift; key turning point; evolving landscape; focal point; indelible mark; deeply rooted; forms part of the wider; has shaped conversations, discussions, or debate about. Related forms: conceding that a subject is minor and then asserting its importance anyway; treating a fact's appearance in a source as proof that it matters; padding a piece about a species or a place with general remarks on conservation or the wider ecosystem.

**Superficial analysis.** highlighting; underscoring; emphasizing; ensuring; reflecting; symbolizing; contributing to; cultivating; fostering; encompassing; enhancing; valuable insights; align with; resonate with. Chatbots with web search often pin the comment on a named source ("the reviewer highlighted its lasting influence"). Confirm that the source said it.

**Weasel attribution.** industry reports; observers have cited; experts argue; some critics argue; several sources or several publications when two are cited; a plural for one person; "such as" before a list that is already complete.

**Vague association.** in connection with; in connection to; connected with; connected to; in association with; associated with; particularly associated; widely associated.

**Source narration.** Coverage: independent coverage; local, regional, or national media outlets; music, business, or tech outlets; trade publications; cited in; featured in; profiled in. Identification: records, databases, listings, or filings identify, list, or describe the subject as; was identified by the source as; is listed in; their professional profile lists. Presence: maintains an active digital presence; maintains a strong digital presence; social media presence. Press releases have listed clippings for decades. The sign is prose that keeps describing the sources and never says what they reported.

**Hedging disclaimers.** Mid-2026 on: should be treated or presented as ... rather than ...; does not by itself establish that; should not be confused with (the weakest of the three). 2024 to 2025: while specific details are limited or scarce; not widely available, documented, or disclosed; in the provided or available sources or search results; based on available information; maintains a low profile; keeps personal details private; then a guess marked "likely."

**Fake-strong verbs.** For "is": serves as; stands as; marks; functions as; operates as; represents. For "has": boasts; features; maintains; offers. Also: an opening that defines its own title ("Remote onboarding refers to..."); holds the distinction of being; ventured into politics as a candidate, for "was a candidate"; began his career as, for "was." Leave "has" alone in "has been featured."

**Synonym cycling.** Typical of older tools. Writers taught in some school systems to avoid repeating a word do it too.

**Reflexive triads.** A stronger sign in places where nobody bothers with a flourish, such as a commit message or a status note.

**Brochure prose.** boasts a; vibrant; rich; profound; enhancing; showcasing; exemplifies; commitment to; natural beauty; nestled; in the heart of; groundbreaking; renowned; featuring; diverse array.

**Stock outline.** Despite its ..., faces several challenges; Despite these challenges; Challenges and Legacy; Future Outlook; Future Prospects; Awards and recognition; Recognition; Conclusion; other headings of the form "X and Y," which are weak on their own. In a profile or bio: Welcome To My User Page!; About Me; My Interests; My Contributions; How I Contribute; Let's Connect!; Let's Collaborate; Happy Editing!

**Summary-recap endings.** In summary; In conclusion; Overall; a section headed "Conclusion."

**Formatting slop.** Bold on every instance of a chosen term, or on each award, employer, and job title in a bio. Bold-label bullets whose marker is a hyphen, a number, or an emoji. Pasted as plain text, they leave run-ons such as "on the Talk page.Disruptive Tagging: Despite." Lead-ins such as "Key highlights:" come before them. Headings: one that repeats the title, one that holds only subheadings, several top-level headings in one document, a skipped level. Tables: a two-column "Metric / Figure" table, or a "Feature / A / B" table, for content a sentence carries. A rule between every section. In a reply: a "Subject:" line, titled sections, or a complaint laid out as a bolded report. Quotes: an edit makes mixed curly and straight quotes match the destination, and a detect report leaves them out. Curly quotes alone come from word processors and phones.

**Em dashes.** Wikipedia dates the overuse from 2022 to September 2026, often with a space on each side of the dash. Tools released since then increasingly avoid them.

**Style shift.** For example, flawless formal paragraphs beside the same writer's rough notes. The other paragraphs of the draft count as comparison text, and so does any other text by the writer that the user supplies. A register the comparison text already shows is no shift. Neither is a writer who mixes casual and formal lines throughout, which is on the do-not-flag list.

## Chatbot leftovers

**Chat residue.** I hope this helps; Of course!; Certainly!; You're absolutely right!; Would you like ...; is there anything else; let me know; a more detailed breakdown; here is a ...; check, verify, or confirm ... before publishing or submitting; Editor note; submission note; once confirmed; once available; after the draft is accepted; Delete this section before submission; as an AI language model; as a large language model; I cannot offer ..., but I can ...; up to my last training update; as of my last knowledge update; You said:; ChatGPT said:; Claude responded:. Also an echoed prompt, step-by-step coaching addressed to the user, and instructions left in comments such as `<!-- LEAD: expand to two paragraphs once the body exists -->`.

**Unfilled placeholders.** Slots: [Your Name]; [Year]; [Article Title 1]; [Your Email Address]; [link to the revised article]; (Add your channel URL here); (If available); Evidence to be supplied: [...]; `<!-- Add if available with citation -->`. Dates: 2025-XX-XX; 2022-11-XX. URLs: INSERT_SOURCE_URL_30; INSERT_WEBSITE_URL_HERE; PASTE_YOUTUBE_VIDEO_URL_HERE; SOURCE_PUBLISHER; url=URL; example.com/source1; example.com/article; example.com/news. A link to a page on a reserved example domain (example.com, example.org, example.net), offered as a source in a draft meant for readers, is a placeholder. The same domain inside a template or documentation the writer is building is a slot doing its job, and is no finding. A placeholder link that carries a tracking parameter loses the parameter and is otherwise left as it is. Standard templates ship with slots. Text that stops mid-sentence can also come from a bad paste.

**Leaked citation markers.** ChatGPT: `:contentReference[oaicite:0]{index=0}`; `oai_citation`; `[oai_citation:0‡example.org]`; `citeturn0search0`; `turn0search1`; `citeturn0news0`; `citeturn1file0`; `iturn0image0`; a source name with a counter, such as `Wikipedia+1`; `({"attribution":{"attributableIndex":"1009-1"}})`. Gemini: `[cite: 17]`; `[cite: 19, 20, 21]`; `[span_1](start_span)` and `[span_1](end_span)`; text wrapped in `<mark>` tags. Grok: `<grok-card data-id="..." data-type="citation_card">`; `grok_render_citation_card_json=`. DeepSeek: `【85†L261-269】`. Perplexity: `[attached_file:1]`; `[web:1]`; a URL containing `ppl-ai-file-upload`. Source unknown: `:::writing{variant="document" id="68427"}` with a closing `:::`. Any tool: a stray `↩` beside a footnote.

**Tracking parameters.** `utm_source=openai`; `utm_source=chatgpt.com`; `utm_source=copilot.com`; `referrer=grok.com`. Gemini and Claude add them less often. Very rarely, a search engine indexes a URL that already carries the parameter.

**Stray Markdown.** `**bold**`; `#` and `##` headings; `---` between sections; `[text](url)`; a whole text inside a triple-backtick fence. Developers and regular users of GitHub, Reddit, Discord, Slack, and Obsidian type Markdown by habit, so treat it as a sign only where the destination does not render it.

## References and links

**Unverifiable references.** Checks:

- A DOI that does not resolve, or that resolves to a paper on another subject.
- An ISBN whose checksum fails.
- Several dead links in a new text, with no copy in a web archive. Paywalls, library logins, and ordinary link rot also break links, and a URL missing its start or end is a copy-paste slip.
- A book cited with no page, or with a page that does not support the sentence. More likely with a standard reference work and no link to a copy.
- A source that looks generated from a counter, such as the third reference linking to record number 3.
- A bibliography entry never cited in the text, or a citation to an entry that does not exist.
- A rule, policy, or document cited for something it does not say, or a section that does not exist.
- An "accessed" date earlier than the writing. This one is weak, since copied citations and offline drafting cause it too.

A real source can still fail to support its sentence. Current chatbots usually cite real pages without checking that the page supports the claim, so real citations say nothing about who wrote a text.

## Replies and change notes

**Customer-service voice.** Dear ..., I hope this message finds you well; I am writing to; Thank you for your time and consideration; please do not hesitate; I am happy to; I would be happy to; I understand, acknowledge, appreciate, or recognize the importance of; I understand your concerns regarding; I have carefully reviewed; I have taken the time to; I assure you that; I am committed to; My aim, goal, or intention is to; Going forward, I will; Moving forward, I will; I respectfully request; "To clarify," as a sentence opener; I apologize for any ... I may have caused; could be interpreted or perceived as. Also the padded "A, particularly B": "the guidelines, particularly the ones on sourcing" for "the guidelines on sourcing." A greeting and a sign-off are normal in a letter, and a formal style alone is no sign.

**Canned assurance.** ensured that ... adheres to; in compliance with; complies with; neutral tone; all claims verified; with independent, reliable, secondary, third-party, or peer-reviewed sources; these changes would make the piece ...; would enhance its accuracy and quality; my intention is not to promote X but to inform; reflects my own intent and understanding; a note to the reviewer that says the piece is neutral, well sourced, and meets the criteria; a preamble that states the obvious before a request.

**Unanchored replies.** If there are any concerns regarding ...; If there are specific areas, examples, passages, or sections that ...; I would appreciate or welcome any further feedback, guidance, input, or suggestions; Could an experienced, independent, or neutral reviewer advise; Is the main concern related to ...?; I am trying to understand whether the main issue is ...; calling a stated concern speculation, subjective, unsubstantiated, or unwarranted; asking for concrete evidence or concrete examples; Let's keep this focused on ... rather than ...; If my request is granted, I will .... Careful people also ask for feedback. The sign is a reply that would read the same whatever the other person had said.

**Canned change notes.** refined; enhanced; enriched; streamlined; improved clarity, flow, and readability; preserved or preserving; retained or retaining; avoided or avoiding; ensured or ensuring; aimed to; with sourced information; added verified content; addressed reviewer feedback; all claims verified; a bolded "Concise edit summary:" label; an inventory of internal field names; pasted preamble. People write notes like "Added a source for the launch date" and "Made the tone a bit more neutral."

## What human writing looks like

Wikipedia finds these more often in human text than in chatbot text. Use them as targets when rewriting a flagged sentence.

- Plain "is" and "has" phrases: there is a; it has a.
- The plain word: wrote for authored; moved for relocated; used for utilized; tried for attempted; died for passed away.
- Definite statements: one of the best; is the only; was the first.
- Qualifiers and intensifiers: very; perhaps; tends to.
- An isolated wordy construction: as a result of; in order to; all of the; a part of; the fact that.

The last group overlaps the often-empty phrases in `SKILL.md`. Trim one when it delays the point, and never report one as a sign.
