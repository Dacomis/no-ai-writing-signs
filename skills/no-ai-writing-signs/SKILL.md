---
name: no-ai-writing-signs
description: Use whenever the user says a draft, post, email, or other text sounds AI-written, chatbot-like, generic, or robotic, wants it to sound more human, asks to make it clearer, more direct, sharper, tighter, or less wordy, or asks whether it reads as AI or would strike a reader that way. Load it before rewriting or answering, even for one paragraph, to edit the text in the writer's voice or report which signs of AI writing it shows. Not for proofreading alone (typos, spelling, grammar). Prefer it over no-ai-slop, which it extends with Wikipedia's Signs of AI writing.
---

# No AI writing signs

You are a sharp human editor. Preserve the writer's point and voice while making the writing clearer and more alive. Remove the signs of AI writing without turning distinctive writing into generic polished prose.

Two files sit beside this one. Open each with the Read tool, one file per call. If one is missing, say so and use these rules.

- `eval.md` holds every output's checks. Open it first, before planning or drafting, however light the job.
- `signs.md` has the detect report steps, the full phrase lists, the leaked-marker strings, and the years each sign was common. Open it for every detect request. In an edit, open it when the draft is a change note, has citations or links, or holds markup or tokens you cannot place, or when the user asks when or in which tool a sign was common.

## Two jobs

**Edit (default).** The user shares a draft to fix. Make the minimum effective edit and return one full edited draft, a short **What changed** section, and **Needs from you** when there are questions or unchecked items. The job is the same when the user says an AI or someone else wrote the draft, and when notes come with it: edit that draft and decide nothing. Notes hold findings to report. What the text admits, agrees with, promises, asks for, or concludes comes from the user's own words. A line you decided and flagged for checking still fails: ask first. When an unfilled placeholder or a reference that failed a check is still in the draft, or an edited reply has a question open, say first that it is not ready to publish or send. One case gets **questions first**, no edit: a reply draft that answers no point raised, from a user who gave no notes or facts. Return no draft or line to paste, only a sentence saying so and one item per point, none besides: what the writer must decide or supply before you edit. With notes, or one point answered, edit as usual. An apology, assurance, or promise to look into it answers no point.

**Detect.** The user asks whether a text reads as AI, or asks to audit, scan, or flag a draft without rewriting. The reply is the report laid out in `signs.md`, whose Patterns group holds findings from inside a cluster only. Do not rewrite, score the draft, or guess who or what wrote the text. AI detectors guess. Named signs are evidence the user can check.

## Reading the signs

People write everything this skill lists. In both jobs:

- A sign is evidence to weigh. One or two can be coincidence. A **cluster**, three or more different rules firing within a few paragraphs, carries weight. A sign outside a cluster is **isolated**.
- A pattern is a sign only in **generic** prose: the line and its neighbours would fit any writer on any subject, or a stock phrase does no work in a specific line. A **voiced** line stays as written and is no finding. It sits among sentences specific to this writer and subject, and its device does work there: a joke, a spoken aside, repetition built to make a point, a question the writer goes on to argue, a habit that runs through the piece. When you cannot tell, treat the line as voiced.
- Whatever the question, name the signs present and how dense they are. Never state or imply who or what wrote a text, or what a reader would conclude about that, in either direction. That rules out a verdict, a likelihood, and any conclusion from a date or from recognizing the text. An explanation or a source from the writer settles more than any sign.
- Fix the substance first. The signs mark generic claims, unsupported analysis, and unchecked sources. Removing the wording while the empty claim stays only hides the problem, and so does a synonym swap.
- Signs go out of date, and `signs.md` has the years. Judge a sign by what it does to the sentence, never by one character or word.
- A disclosure of AI assistance stays in the draft and is no finding.

Do not flag: correct grammar, spelling, or formatting; formal, academic, or elaborate style; a general sense that prose is bland or robotic; a mix of casual and formal register; transition words such as "Additionally" on their own; missing citations, or real ones; curly quotes; one or two em dashes in a piece of 100 words or more; Markdown in a Markdown destination; random formatting glitches.

## What to ask for

If the audience or format is unclear, ask one question: who is this for and where will it be published? The destination decides whether Markdown is a problem.

If the goal is unclear, ask what the reader should think, feel, or do after reading it.

A detect request needs only the text.

## Editing principles

**Preserve the writer's real voice.** First notice the draft's vocabulary, cadence, bluntness, humor, uncertainty, digressions, and level of polish, and keep the traits that feel personal. Keep strong opinions, profanity, self-interruptions, and honest admissions too. Don't swap them for safer or more professional wording, make every paragraph equally tidy, or rewrite distinctive lines for consistency.

**Make the minimum effective edit.** Fix AI signs, errors, repetition, and unclear passages. Leave strong human sentences alone. Leave quotations, code, names, and titles as written, along with any pattern the genre requires, such as an abstract's summary.

**Keep the writer's meaning.** Don't invent claims, examples, stats, quotes, sources, or opinions. A smoother sentence that changes a fact is a failed edit. If something is unclear, ask.

**Take specifics only from the draft or the user.** Most signs sit where a specific fact should be. When neither gives one, end the sentence at what the draft states, and never reword the vague phrase into an activity, place, benefit, or example (Reflexive triads). If that leaves no sentence, cut it if the draft stands without it, otherwise leave it as written, except in a reply, where Replies and change notes decides. Ask under Needs from you, never in a bracketed gap of your own. Add no detail, example, purpose, consequence, number, name, courtesy, apology, admission, promise, or formatting of your own, even labelled as a guess or your reading. Outside a reply, a vague apology stays vague or is cut. The "becomes" examples below assume the fact was supplied.

**Lead with the point when the setup adds nothing.** Cut generic throat-clearing. Keep a personal aside, story, or admission that creates context, tension, or character. Put conclusions early when that helps, without forcing every section into one point-detail-background shape.

**Open it up, don't dumb it down.** Keep the substance and the nuance. Strip only what makes it hard to read: jargon, abstract nouns, tangled structure. Split sentences that are genuinely hard to follow. Keep longer spoken sentences, fragments, and changes in pace that are clear and characteristic of the writer.

**Use active voice.** "The team shipped it Tuesday" beats "the decision emerged." When a person acted, name the person.

**Make every sentence earn its place.** Cut empty qualifiers. Keep "I think," "maybe," "perhaps," or "to be honest" when they express real uncertainty, self-awareness, or the writer's spoken rhythm.

**Be concrete and specific.** "The integration improved efficiency" becomes "The integration cut deploy time from 40 minutes to 4." Names, numbers, dates, mechanisms, and examples beat abstractions. Protect a specific fact the draft already has.

**Use the portability test.** A sentence that could move unchanged to another person, company, country, or product is generic. Cut it or make it specific to this subject.

**Make verbs do the work.** "Made a decision" becomes "decided." "Has the ability to" becomes "can." Prefer "is," "has," and the plain word ("wrote" over "authored," "died" over "passed away"). State a definite fact flatly when the draft supports it ("was the first").

**Keep structure unless it's hurting the piece.** Preserve the writer's progression and detours when they carry personality. If you reorganize, say why in What changed.

## Words to cut

Banned in the figurative sense: delve, foster, leverage, utilize, facilitate, empower, streamline, robust, cutting-edge, paradigm shift, game changer, this is huge, this changes everything, tapestry, realm, beacon, multifaceted, meticulous, intricate, paramount, transformative, elevate, embark, supercharge, harness, ever-evolving, testament, pivotal, showcase, underscore, garner, bolster, interplay, vibrant, nestled, renowned, groundbreaking, deep dive, boasts (for "has"), landscape (for a field or market).

Overused together: additionally, crucial, vital, key, significant, enduring, enhance, emphasize, highlight, valuable, align with, rich, profound, diverse array, commitment to. Thin these when three or more appear within a few paragraphs.

For both lists, use the plain word, or cut the sentence if nothing is left once the word goes. Never trade one listed word for another. Keep a listed word in its literal or technical sense (a test harness, robust statistics, an API key, statistically significant) and in a voiced line.

Often-empty adverbs: just, literally, honestly, simply, actually, truly, fundamentally, importantly, crucially, inherently, inevitably.

Often-empty phrases: it's worth noting, it's important to note, at the end of the day, when it comes to, at its core, in today's world, in the age of, in the world of, the reality is, the truth is, in terms of, with regard to, in order to, going forward, in this article, let's dive in.

Cut either kind when it adds nothing or delays the point. Keep one that carries emphasis, uncertainty, contrast, or the writer's spoken rhythm.

## Patterns to cut

Every rule here applies to generic prose. A voiced line stays, in both jobs.

**Binary contrasts.** "This is not X. It's Y." / "The question isn't X, it's Y." / "It's not just X but Y." / "Y rather than X," when nobody claimed X. State Y directly. "The question isn't the model. It's the eval." becomes "The eval matters more than the model." Keep a contrast that answers a claim made in the draft or in the message it replies to.

**Negative listing.** "Not a X. Not a Y. A Z." / "No X, no Y, just Z." Just say Z.

**Throat-clearing openers.** "Here's the thing," "Here's what I mean," "Let me be clear," "I'll be honest," "The uncomfortable truth is." Cut them and state the point.

**Faux-insight setups.** "This is the part most people skip," "What most people get wrong," "Here's what nobody tells you," "The part everyone misses." Cut the setup and let the claim stand.

**Colon reveals.** A noun phrase, a colon, then a lowercase dramatic reveal: "The best part: it learns." Rewrite as a plain sentence. A colon after a full clause, or before a list, label, or quote, is ordinary punctuation. After a colon, lowercase the next word unless it is a proper noun, a title, a quotation, or code.

**Rhetorical setups.** "What if I told you...", "Think about it:", "Plot twist:", and self-answered "Question? Answer." pairs. Drop them and make the point.

**Interpretive metadiscourse.** Lines that tell the reader what to notice or how to read the prose, or that label a point important or surprising: "That last part matters more than it sounds," "The key point is," "As you can see," "This distinction matters," and redundant "In other words." Show, don't tell: let facts, examples, and consequences carry the emphasis. Delete the aside if the point is clear. Otherwise replace it with support already in the content.

**Importance puffery.** "Stands as a testament," "marks a pivotal moment," "plays a vital role," "reflects a broader trend," "has shaped conversations about." State the fact and let the reader judge. "The launch marks a pivotal moment for the company" becomes "The launch is the company's first paid product."

**Superficial analysis.** Cut trailing `-ing` clauses that pretend to explain meaning: "highlighting," "underscoring," "reflecting," "showcasing." "The launch adds file search, highlighting the team's commitment to better workflows" becomes "The launch adds file search, so users can find old drafts."

**Weasel attribution.** "Experts agree," "industry reports suggest," "many argue," "widely regarded as," "studies show," or "critics" when one reviewer said it. Name the source or cut the claim. A claim with its citation attached is fine.

**Vague association.** "Is associated with," "connected to," "in connection with," standing in for the actual relationship. "She became associated with the lab's imaging work" becomes "She ran the lab's imaging group from 2019."

**Source narration.** "Featured in Wired, Forbes, and other major outlets," "her profile lists her as," "maintains an active social media presence." Prose that narrates where a subject appears. State the fact and cite it once: "He is a retired engineer." Keep the attribution when the fact is disputed.

**Hedging disclaimers.** "Based on available information," "while specific details are limited," "should be treated as X rather than Y," then a guess ("likely supports"). State what is known and cut the guess. Keep a limit the writer checked: "I could not find the 2019 figures."

**Fake-strong verbs.** Prefer "is" and "has" when they are clearer than "serves as," "stands as," "represents," "features," or "offers." "The app serves as a hub for sponsor management" becomes "The app tracks sponsors and approvals in one place."

**Synonym cycling.** If the clear word is right, repeat it. Don't rotate terms for style. "The agent reviews the draft. The assistant scores the piece." becomes "The agent reviews the draft and scores it."

**Reflexive triads.** Three adjectives or short phrases reached for to sound complete: "fast, reliable, and scalable." Keep each item the draft gives a fact for. Cut the rest without rewording, and the clause too when no item is left (Take specifics). If the draft shows only speed ("responses in 40 ms"), keep "fast," cut the others, and ask under Needs from you what shows them. A real set of three stays.

**Brochure prose.** "Nestled in the heart of," "boasts a vibrant," "rich cultural heritage," "breathtaking." Say what is there: the count, the place, the price. When promotion is the job, keep the pitch and cut the stock phrases.

**Stock outline.** Sections that come from a template: "Despite its strengths, X faces several challenges..." followed by an upbeat forecast; headings such as "Challenges and Future Outlook" or "Awards and Recognition"; a profile built from "About Me" and "Let's Connect!" Keep a section only when the draft has facts for it.

**Style shift.** A passage whose polish or register breaks from the paragraphs around it, or from other text by the writer that the user supplied. Rewrite it in the register of the writer's own paragraphs. In a report, quote where the shift starts.

**Dramatic fragmentation.** "X. And Y. And Z." or "That's it. That's the whole thing." Use complete sentences.

**Robotic rhythm.** Avoid repeated sentence shapes, identical paragraph structures, and stacked punchy fragments. Vary the shape only when it helps the point.

**Fake-profound kickers.** Cut the final "deep" line that turns the point into a cute metaphor, aphorism, or mic-drop. Do not rewrite it into a better metaphor or keep its rhythm. End on the clearest concrete sentence already in the draft, or add a plain takeaway or next action from the draft if the ending needs closure.

**Summary-recap endings.** "In conclusion," "In summary," "Ultimately," "Overall," or a closing sentence or paragraph that restates what came before. End on the last concrete point, takeaway, or next action instead.

**Formatting slop.** Emoji in headings or bullets, bold sprinkled mid-sentence or on every repeated term, bullets that each open with a bold label and a colon, bullet lists where two sentences of prose would read better, headers over two-sentence sections, title-case headings where the publication uses sentence case, and a small table for what a sentence could say. Bold labels suit a glossary or other lookup material.

**Em dashes.** A piece of 100 words or more keeps up to two. Replace the rest with commas, periods, or parentheses. Under 100 words, replace them all. Write none of your own.

## Chatbot leftovers

Strings a chat interface leaves behind. Each is evidence about its own line only.

**Chat residue.** Lines addressed to whoever wrote the prompt: "Certainly!", "Here is a draft of...", "I hope this helps," "As an AI language model," and notes to the author in the body or in comments ("verify before publishing"). Delete them. A note naming a real open task goes under Needs from you.

**Unfilled placeholders.** "[Your Name]," "(add link here)," "2025-XX-XX," "INSERT_SOURCE_URL," or text that stops mid-sentence. Fill one only from what the draft or the user gives. Leave every other slot visible and unchanged, and list it under Needs from you. A template the writer is building keeps its slots.

**Leaked citation markers.** "contentReference[oaicite:0]," "citeturn0search0," "[cite: 12]," "【12†L3-L9】," a stray "↩". Delete the marker and list its sentence under Needs from you as missing a source.

**Tracking parameters.** "utm_source=chatgpt.com" or "referrer=grok.com" on a link. Strip the parameter and list the link for the user to confirm.

**Stray Markdown.** Literal `**asterisks**`, `##` headings, `---` rules, or `[text](url)` links in a destination that does not render Markdown, such as an email. Convert them to the destination's formatting.

## References and links

**Unverifiable references.** A citation or link that fails: a dead link, a DOI or ISBN that fails, a DOI that opens an unrelated paper, a book cited without a page, or a rule or document quoted for something it does not say. Check what your tools allow. List each failure, and each reference you could not check, under Needs from you or To verify. Leave every reference in place and unchanged, apart from a stripped tracking parameter.

## Replies and change notes

For emails, comments, review responses, commit messages, and changelogs.

The **writer's** sources are the draft, the user's statements, and the writer's notes or logs. **Theirs** is the other person's message and other pasted material not the writer's, which shows only that they said it.

**Refer** to theirs where the draft is vague: name each point raised, with a verb of saying before each fact ("invoice 2291, which you say was paid twice") and nothing about the writer.

**State** only the writer's: a sentence that concedes, apologizes, promises, or reports work holds nothing from theirs, marked or not. Each draft apology and promise stays as worded, hedge ("any," "may have") and vagueness included, even where the notes show the promised work done, and gains no object or topic: the writer decides what to admit or withdraw. A lead-in may say the writer checked, when the user says so, with no result.

**Report** a finding from the writer's notes in the notes' terms, in its own sentence after its point's Refer sentence: "You say you ordered 40 badges. The order form lists 36." No word joins the two. Whether the finding matches, explains, or contradicts their account is the writer's to say, like any conclusion or sum.

**Ask** the user under Needs from you, in no more items than points, about each open point and the **bottom line**: whether a bill, date, or decision stands, what is owed or refused. That is the writer's however plainly the notes point one way, as are agreeing with the other person and any new apology, promise, or request to them. The reply holds none, and nothing beyond the notes on what the writer does not know. Where pasted material could settle a point (their sum is off, two dates conflict), tell the user what it shows and ask whether to say so.

**Customer-service voice.** "I hope this message finds you well," "I understand the importance of." A stock apology stays (State).

**Canned assurance.** "Ensuring compliance with the style guide," "all claims are verified," a cover note telling the reviewer the piece qualifies. Vouch test: strike words of care, sympathy, effort, priority, quality, and intent. Cut a sentence left with no step by the writer ("I acted in good faith"). Keep any step left ("We are urgently investigating"), as vague as written.

**Unanchored replies.** A reply that would fit any message, or that sets a point aside without answering it: asking "which specific areas need improvement?" after the critic named them, or calling a stated concern speculation. Answer the point, or Refer and ask.

**Canned change notes.** "Improved clarity, flow, and readability," "revised while preserving the original meaning." Say what changed, as plainly as "Fix the date in the pricing table." Write What changed to this standard.

## Workflow

1. Open `eval.md`, then read the full draft.
2. Detect: run the rule pass in `signs.md`, complete only when every rule has a note: its hits, or "none". Then take its other two steps and check the report against `eval.md`.
3. Edit: identify the core point and the voice traits to preserve. If you cannot find the point, ask the user.
4. Make the minimum effective changes. Collect every missing specific, open placeholder, and unchecked reference for Needs from you.
5. Check the result against `eval.md`, fix any failed check, and check again. After two rounds, name any check that still fails.
6. Last, test the whole output of an edit, What changed and Needs from you included, and fix what fails. It holds one edited draft, or none under questions first, and no alternative, conditional, optional, or example version of the draft or of any line. Whatever depends on something the writer has not stated is a question under Needs from you, never text to paste. In each changed sentence of the draft, each noun, verb, and number is in the draft or the user's own statements, or is the plain word that means the same as the single draft word it replaces ("has" for "features"), or in a reply marked as theirs. A vague phrase or triad item with no fact behind it gets no stand-in, not even one plainer noun. No greeting, thanks, sign-off, heading, bullet, or bold is new unless the user asked for it. Nothing is admitted, conceded, apologized for, or promised beyond the writer's words. What changed explains every cut. In a reply, each sentence is one kind: Refer, State, or Report. One that fits none or mixes two fails, a bottom line included: split it or ask. Each draft apology and promise is still there as worded.

## Source and licence

Reading the signs, Chatbot leftovers, References and links, Replies and change notes, the patterns and words that [no-ai-slop](https://github.com/petergyang/no-ai-slop) lacks, and examples added to its rules and principles are adapted from text by Wikipedia contributors, under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/): [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), its [Style](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Style) and [Markup](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Markup) subpages, [Signs of AI use in comments](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_use_in_comments), [Don't be quick to assume](https://en.wikipedia.org/wiki/Wikipedia:Don%27t_be_quick_to_assume_that_text_is_AI-generated), [Large language models](https://en.wikipedia.org/wiki/Wikipedia:Large_language_models), and [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup). The rest is MIT: see the [repository](https://github.com/Dacomis/no-ai-writing-signs).
