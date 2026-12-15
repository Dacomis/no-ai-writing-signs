# Wikipedia's catalogue of AI-writing signs: research chart

Retrieved: 2026-12-14, with the firecrawl CLI (markdown, main content only). The raw scrapes are not included in this repository. The URL and revision id of each page, in the table below, identify the text that was read.

Source and licence: this file is adapted from text by Wikipedia contributors, on the pages in the table below at the revisions listed. It paraphrases the pages, and it reproduces their word lists and short quoted snippets, which are examples that Wikipedia editors collected from real edits. The whole file is available under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Anything built from it should credit Wikipedia contributors, link the source pages, and carry the same licence.

## Sources

| # | Page | URL | Revision (oldid) |
|---|------|-----|------------------|
| 1 | Wikipedia:Signs of AI writing (primary) | https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing | 1391451920 |
| 2 | Wikipedia:WikiProject AI Cleanup | https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup | 1391300731 |
| 3 | Wikipedia:WikiProject AI Cleanup/AI catchphrases | https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup/AI_catchphrases | redirects to page 1 |
| 4 | Wikipedia:Large language models | https://en.wikipedia.org/wiki/Wikipedia:Large_language_models | 1391265684 |
| 5 | AI slop (article) | https://en.wikipedia.org/wiki/AI_slop | 1390670198 |
| 6 | Wikipedia:Signs of AI writing/Style | https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Style | 1385890225 |
| 7 | Wikipedia:Signs of AI writing/Markup | https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Markup | 1390674660 |
| 8 | Wikipedia:Signs of AI use in comments | https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_use_in_comments | 1391143426 |
| 9 | Wikipedia:Don't be quick to assume that text is AI-generated | https://en.wikipedia.org/wiki/Wikipedia:Don%27t_be_quick_to_assume_that_text_is_AI-generated | 1391123628 |

Notes on retrieval:

- Page 3 is a redirect. The scrape is the primary page with a "Redirected from" line and nothing else different (checked with `diff`).
- Pages 6 to 9 are the four further pages. Pages 6 and 7 were chosen because the primary page's "Style" and "Markup irregularities" sections are now short summaries that point to these subpages for the detail.
- The primary page was read in full (all 1,598 lines of the scrape). Pages 6 and 9 were read in full. Pages 2, 4, 5, 7 and 8 were read with link URLs stripped; on pages 7 and 8 the long example blocks were skimmed, the descriptions and word lists were read in full. On page 5 only the lead, definitions, books, science, technology and business sections were read; the rest is about images, video, music and politics.
- The primary page describes itself as current "as of December 2026". Dates and model names below are the page's own.

How to read the "Scope" tag on each sign:

- **Prose anywhere**: applies to any text.
- **Wikipedia-specific**: depends on wiki markup, Wikipedia policy vocabulary or Wikipedia workflows. Some of these have an obvious general counterpart, which is noted.
- **Mixed**: the pattern is general but the listed trigger words are Wikipedia-flavoured.

---

## Caveats and how to use the signs

Everything in this section comes from the primary page (intro, "Caveats", "Signs of human writing", "Ineffective indicators", and notes inside individual signs).

### What the list is

- It is a field guide for spotting undisclosed AI text on Wikipedia. Some signs are broadly applicable; some do not apply outside Wikipedia. The page says it is less useful for text that is not informational writing, and it leaves out tells specific to fiction (stock names like "Elara Voss", "whispering woods").
- It is an advice page from WikiProject AI Cleanup. It is not a policy and has not been reviewed by the wider community.
- It is descriptive, not prescriptive. It records observations. It is not a style guide and does not tell people how to write.

### Signs are evidence, not proof

- Not all text with these signs is AI-generated. LLMs are trained on human writing, including Wikipedia, so many of the patterns also occur in editorials, blogs, fan fiction, press releases and marketing copy.
- One or two matches can be coincidence. Strength comes from density and co-occurrence: many signs, many times, in the same text.
- The signs point at a problem; they are not the problem. The real concerns are deeper: generic claims standing in for specific facts, unsupported analysis, invented or unverified sources. **The page explicitly warns against treating the signs as the thing to fix. Scrubbing the surface tells without fixing the substance only makes the text harder to detect.**
- Wikipedia's speedy-deletion criterion G15 ("unambiguously LLM-generated pages") lists some signs but is limited to the most objective ones. The rest of the signs are not sufficient on their own. The only signs the pages themselves call "unambiguous" are leaked chatbot citation and formatting tokens and wikitext wrapped in a Markdown code block.

### The underlying mechanism

LLMs predict the statistically likely continuation, so their output regresses to the mean: specific, unusual facts get replaced by generic, positive, important-sounding statements that could apply to many subjects. The page's illustration: "inventor of the first train-coupling device" becomes "a revolutionary titan of industry". The subject becomes less specific and more exaggerated at the same time. Post-training tuning toward broadly palatable prose reinforces this. Most content signs below are instances of this one effect.

### Detection tools and your own judgment

- Do not rely solely on AI-detection tools (GPTZero, Pangram and similar). They beat chance but have non-trivial error rates, and are thrown off by paraphrasing, markup and spacing changes, and by models they were not trained on. A high detector score is not valid grounds for deletion.
- Do not over-trust your own judgment either. Cited studies: one 2025 study found people no better than chance; a study of German theses found recognition rates of 57% for AI text and 64% for human text; a 2025 preprint found that "expert" annotators who use LLMs heavily identified 90% of AI text while mislabelling 3.3% of human text, and people who rarely use LLMs did only slightly better than chance.
- Human speech and writing are drifting toward LLM style (measurable by 2024). The reverse is not happening: LLM output is not becoming more like human writing.
- Before accusing anyone, consider whether Dunning-Kruger or confirmation bias is at work.

### What is NOT a reliable sign ("Ineffective indicators")

False accusations drive away newcomers and breed suspicion. These commonly used indicators do not work and may point the other way:

- **Perfect grammar.** Many people write well or write professionally.
- **Mixed casual and formal register, or prose that sounds both clinical and emotional.** Typical of people in technical fields, young writers, playful writers, neurodivergent writers, or several authors editing one page.
- **"Bland" or "robotic" prose.** LLM output has specific traits and skews positive and verbose by default. That does not read as "robotic" to people unfamiliar with it.
- **"Fancy", "academic" or "formal" prose.** LLMs favour specific words. The correlation does not extend to formal or elaborate prose in general.
- **Transition words in isolation.** Older AI text overused a few (`Additionally,` `Consequently,` `Notably,`), usually sentence-initially. Only a handful are known to be overused, humans writing essays do the same, and style guides accept them.
- **Unsourced content.** Most unsourced text predates LLMs, and modern chatbots routinely add citations (accurate or not).
- **Bizarre wikitext.** Random-looking markup errors usually come from browser extensions, the translation tool or the visual editor, not from LLMs.
- **Correct wikitext.** Getting formatting right is normal.

### Signs of human writing

- **Age.** Text written before 30 November 2022 (ChatGPT's public launch) can be treated as not AI-generated, even if it shows some of the signs.
- **Ability to explain choices.** A person who can explain an edit, supply the right link, or quote the real source passage has probably made an ordinary human error.
- **Syntax that LLMs avoid.** In aiming for a "formal, neutral, encyclopedic tone", LLMs avoid constructions that are common and acceptable in human writing. Observed to be more common in human-written text than AI text:
  - Simple is/has phrases: `there is a`, `it has a`.
  - Plain words where a stiff or euphemistic synonym exists: `wrote` (not `authored`), `moved` (not `relocated`), `used` (not `utilized`), `tried` (not `attempted`), `died` (not `passed away`).
  - Superlative or definitive statements: `one of the best`, `is the only`, `was the first`.
  - Qualifiers and intensifiers: `very`, `perhaps`, `tends to`.
  - Isolated wordy constructions: `as a result of`, `in order to`, `all of the`, `a part of`, `the fact that`.

### How signs shift between model generations

- Every sign is tied to an era. The page dates its examples and marks several signs as "outdated" where no recent examples exist.
- The "Historical indicators" section lists signs that are now rare in new output: blatant promotional language, knowledge-cutoff statements, "In conclusion" summaries, prompt refusals, em-dash overuse, abrupt cut-offs, stale access dates, and elegant variation. They still matter for older text and for people on older or cheaper models.
- Overused vocabulary rotates. `delve` peaked in 2023 to early 2024 and fell off sharply in 2025. The page gives an era-by-era word breakdown (see "High density of AI vocabulary words").
- According to the page, the most common signs of newly generated text as of December 2026 are: Markdown, AI-style edit summaries, hedging disclaimers about sources and how to use them, vague "associated with / in connection with" phrasing, emphasis on how sources "identify" or "list" the subject, and chatbot notes left in HTML comments.
- Each model has its own idiolect. What is typical of one model or version is not typical of another.

### What not to do with a suspicion

- Do not treat any single sign as proof.
- Do not delete or condemn on a detector score.
- Do not merely remove the tells. Address the underlying problem (generic content, unsupported claims, bad sources) or flag it.
- Do not jump to accusation. Ask the writer how the text or the mistake came about.
- Use signs in the stated direction only. Example from the page: a known rule-gamer's rapid edits may be AI, but rapid AI-looking edits do not show someone is gaming the rules.
- A word being overused by AI does not mean its synonyms are. Read the word lists literally and keep context in mind (`underscore` can be a literal underline or film music).

---

## Content

Primary-page section "Content". The intro is the regression-to-the-mean explanation given above.

### Undue emphasis on significance, legacy, and broader trends

LLM text inflates the importance of its subject by adding statements about how some arbitrary aspect represents, reflects or contributes to a broader topic. It does this even for mundane facts such as etymology or population figures, and sometimes concedes the subject is minor before asserting its importance anyway. It is the clearest case of generic importance replacing specific fact.

Words to watch:

- stands as / serves as
- is a testament / is a reminder
- a crucial / pivotal / vital / significant / key role or moment
- underscores / highlights its importance / significance
- reflects broader
- symbolizing its ongoing / enduring / lasting
- contributing to the
- setting the stage for
- marking the / shaping the
- represents a shift / marks a shift
- key turning point
- evolving landscape
- focal point
- indelible mark
- deeply rooted
- forms part of the wider
- distinction [matters / is important] because

Examples:

> "...was officially established in 1989, marking a pivotal moment in the evolution of regional statistics in Spain."

> "This etymology highlights the enduring legacy of the community's resistance and the transformative power of unity in shaping its identity."

Variants the page calls out:

- In writing about a species, over-stressing links to the wider ecosystem and dwelling on conservation status and preservation efforts even when the status is unknown and no efforts exist ("there is no specific conservation assessment... However, the general health of the ecosystem is crucial...").
- As of mid-2026, combined with hedging disclaimers or with "source identifies" phrasing, editorialising that a fact's mere appearance in a source shows importance ("The continued appearance of Libyssa in Late Antique itineraries reflects the importance of the location").

Scope: prose anywhere.

#### Claims that a topic has influenced discussions about related topics

A common form of the same sign: placing the subject amid broader "debates", or noting that it figures "in public discussions" of other topics. Often paired with a rule-of-three list.

Words to watch: `has/have shaped conversations/discussions/debate about`

Examples:

> "The phenomenon has generated debate about authenticity, consent, and the psychological effects of digitally extending personhood."

> "Her campaign against polygamy also contributed to wider discussions about marriage and women's legal protection."

Scope: prose anywhere.

### Undue emphasis on notability, attribution, and media coverage

The text tries to prove the subject matters by listing where it has been covered and what kind of outlets those are, and often credits the model's own shallow analysis to a source. Asked to write for Wikipedia, the model echoes the wording of Wikipedia's notability guidelines inside the article, as if it had merged the text with the justification for the text. Most common in output from tools released mid-2025 to mid-2026.

Words to watch:

- independent coverage
- local / regional / national / [country name] media outlets
- music / business / tech outlets
- trade publications
- cited in / featured in / profiled in

Examples:

> "Her insights have also been featured in Wired, Refinery29, and other prominent media outlets."

> "His pioneering journey and ongoing policy discussions have been extensively documented across major national and regional media networks, including..."

Caveat: this is a narrow sign. Human press releases have cited clippings for decades. What marks the AI version is the idiosyncratic phrasing and the focus on properties of the sources themselves: their content, whether they can be found by searching, and how they are classified in the media landscape.

Scope: mixed. The "independent coverage" vocabulary is Wikipedia-specific; listing outlets as proof of importance occurs in bios and company profiles anywhere.

#### Undue emphasis on identification by primary or tertiary sources

From 2026 on. When the subject appears in an official website, database or historical record, the text dwells on the existence and contents of that source and on how it "identifies" the subject or a fact, in a stilted formula repeated sentence after sentence.

Words to watch:

- Databases / records / listings / filings / materials identify / list / describe [subject] as...
- was identified by [source] as [fact]...
- is listed in
- their professional profile lists

Examples:

> "His personal website identifies him as a retired Indian Administrative Service (IAS) officer..."

> "The article identified Hirn as the union's attorney and reported that he expected to file suit..."

Scope: prose anywhere (most visible in biographies and profiles).

#### Undue emphasis on online presence

For people or organisations that use social media, the text notes that they maintain a presence there. The wording is particular to AI text and was rare on Wikipedia before about 2024.

Words to watch: `maintains an active digital presence`, `maintains a strong digital presence`, `social media presence`

Example:

> "The mall maintains a strong digital presence, particularly on Instagram, where it actively shares the latest updates and events."

Scope: prose anywhere.

### Superficial analyses

The text bolts shallow commentary onto facts, usually about significance, recognition or impact. The usual vehicle is a present-participle ("-ing") phrase tacked onto the end of a sentence, sometimes credited to a vague third party. Chatbots with web search may attach the commentary to a named source ("Roger Ebert highlighted the lasting influence") whether or not the source says anything like it.

Words to watch:

- highlighting / underscoring / emphasizing ...
- ensuring ...
- reflecting / symbolizing ...
- contributing to ...
- cultivating / fostering ...
- encompassing ...
- enhancing ...
- valuable insights
- align with / resonate with

Examples:

> "...Douera enjoys close proximity to the capital city, Algiers, further enhancing its significance as a dynamic hub of activity and culture."

> "...featured the popular Tunisian Jewish singer Louisa Tounsia, reflecting the public image that the record company sought to project."

Caveat: none stated beyond the general ones. On Wikipedia such comments count as unsourced synthesis or opinion.

Scope: prose anywhere.

### Vague expression of connection or association

Instead of stating a relationship directly ("X was the CEO of Y", "X taught science at Y"), the text says the two are "connected with" or "associated with" each other ("X was connected with science education at Y"). Often combined with buzzwords (`particularly associated`, `widely associated`) and sometimes repeated many times in one text. Listed by the page among the most common current signs.

Words to watch:

- in connection with / in connection to
- connected with / connected to
- in association with
- associated with

Examples:

> "He is associated with the Rajhans Orchestra, a multicultural ensemble..."

> "He later became associated with musical education in Knokke-Heist, where he taught violin..."

Scope: prose anywhere.

### Vague attributions and overgeneralization of opinions

Opinions or claims are credited to an unnamed authority (weasel wording), and the number of sources is exaggerated: one or two sources presented as a widely held view, "reviewers" or "scholars" in the plural when one person is cited, or a list of examples presented as partial ("such as") when the sources give no sign that others exist.

Words to watch:

- Industry reports
- Observers have cited
- Experts argue
- Some critics argue
- several sources / several publications (when only a few are cited)
- such as (before an exhaustive list)

Examples:

> "Due to its unique characteristics, the Haolai River is of interest to researchers and conservationists."

> "...modern researchers treat Kwararafa as a fluid political and cultural formation rather than a fixed state."

Caveat: the page flags this section's examples as outdated; it may not reflect current models and may be moved to "Historical indicators".

Scope: prose anywhere.

### Outline-like conclusions about challenges and future prospects

Many generated articles end with a "Challenges" section built on a fixed formula: open with "Despite its [positive words], [subject] faces challenges...", then close with a vaguely upbeat assessment or speculation that current or possible initiatives will help. It sits at the end of a rigidly outlined text, often with a separate "Future Prospects" section.

Words to watch:

- Despite its... faces several challenges...
- Despite these challenges
- Challenges and Legacy
- Future Outlook

Examples:

> "Despite its industrial and residential prosperity, Korattur faces challenges typical of urban areas, including [...] With its strategic location and ongoing initiatives, Korattur continues to thrive..."

> "Despite these challenges, the versatility of pyroelectric materials positions them as critical components for sustainable energy solutions..."

Caveat: the sign is the rigid formula, not any mention of challenges.

Scope: prose anywhere.

### "Awards and recognition" section

Section headings of the form "X and Y" are common in AI-generated articles, though not exclusive to them. "Awards and recognition" (or just "Recognition") is nearly universal in them, and much more frequent than in human writing, even compared with articles tagged as promotional. The page treats it as a symptom of the focus on legacy and on vague "coverage" or "recognition".

Words to watch: the heading `Awards and recognition`; the heading `Recognition`; headings shaped `X and Y`.

Caveat: human editors also write legacy and impact sections. It is this exact wording that is distinctive.

Scope: prose anywhere that has headings (bios, profiles, company pages).

---

## Language and grammar

The page's framing: AI text shows consistent patterns of syntax, word choice and sentence construction regardless of subject, which gives it a recognisable "voice". Models differ in how far they deviate from human writing. GPT-4o (ChatGPT's model from May 2024 to August 2025) deviated more than its contemporaries.

### High density of "AI vocabulary" words

Studies show LLMs overuse particular words, whose frequency jumped in text written after 2022. They co-occur: where there is one there are usually others. One or two in a text may be coincidence. A post-2022 text introducing many of them many times is, per the page, one of the strongest tells.

Words to watch (complete list as given):

- Additionally (especially at the start of a sentence)
- align with
- boasts (meaning "has")
- bolstered
- crucial
- deep dive
- delve
- emphasizing
- enduring
- enhance
- fostering
- garner
- highlight (as a verb)
- interplay
- intricate / intricacies
- landscape (as an abstract noun)
- meticulous / meticulously
- pivotal
- robust
- showcase
- tapestry (as an abstract noun)
- testament
- underscore (as a verb)
- valuable
- vibrant

Era breakdown (rough, not hard cut-offs):

- **2023 to mid-2024 (GPT-4):** Additionally, boasts, bolstered, crucial, delve, emphasizing, enduring, garner, intricate/intricacies, interplay, key, landscape, meticulously, pivotal, underscore, tapestry, testament, valuable, vibrant
- **Mid-2024 to mid-2025 (GPT-4o):** align with, bolstered, crucial, emphasizing, enhance, enduring, fostering, highlighting, pivotal, showcasing, underscore, vibrant
- **Mid-2025 to mid-2026 (GPT-5):** emphasizing, enhance, highlighting, showcasing, plus the words under "Undue emphasis on notability, attribution, and media coverage"
- **Mid-2026 on (GPT-6):** challenge, clearer, dependable, echoed, foster, leverage, matters, multifaceted, practical, prioritize, quietly, steady, universally. Accompanied by much heavier use of periods and commas and shorter sentences held to roughly 8 to 20 words. The page tags the source for this last era as possibly unreliable and says it has no examples yet for 2026 vocabulary.

Per-model note: Grok overuses pseudo-scientific words (`causal`, `empirical`, `correlate`) and still overuses `underscore` in 2026.

Examples:

> "...showcasing the strong ties and strategic partnerships between the two countries."

> "An enduring testament to the influence of Italian colonial rule in Somalia is the widespread adoption of pasta and lasagne in the local culinary landscape..."

Caveats: read the list as literally as possible. Overuse of a word does not imply overuse of its synonyms. Keep context in mind (literal senses of `underscore`, `landscape`, `tapestry`).

Scope: prose anywhere.

### Avoidance of basic copulatives ("is"/"are" phrases)

LLM text swaps plain `is`/`are` for heavier constructions, and plain `has` for marketing verbs. Observed in GPT and Gemini. One study found use of `is` and `are` in academic writing fell by more than 10% in 2023 after years of stability, and that asking GPT-3.5 to "revise" sentences removed them. It is especially visible when AI is used to copyedit existing text. Newer output uses more elaborate versions tied to the vague-association pattern.

Words to watch:

- serves as / stands as / marks / functions as / operates as / represents [a]
- boasts / features / maintains / offers [a]
- refers to (in an opening definition, as if the text were about the term and not the thing)
- newer, more elaborate forms named by the page: `ventured into politics as a candidate` (for "was a candidate"), `began his career as` (for "was")
- seen in the page's examples: `holds the distinction of being`

Examples (before and after an AI copyedit):

> Before: "Gallery 825... is LAAA's exhibition arm for contemporary art. There are four individual gallery spaces"
> After: "Gallery 825... serves as LAAA's exhibition space for contemporary art. The gallery features four separate spaces"

> "Harian Metro holds the distinction of being the first and oldest Malay-language tabloid"

Caveats: do not confuse with `has` in the present perfect ("has been featured"). The page flags the examples as outdated.

Scope: prose anywhere.

### Negative parallelisms

The text reads as if it is correcting a misconception nobody raised: it denies or downgrades one characterisation in order to assert another. Humans do this too, especially in "myths busted" listicles, but it is a stereotypical AI sign. Three forms follow.

Scope for all three: prose anywhere.

#### Not just X, but also Y

Parallel constructions built on "not", "but" or "however". Forms the page names: `Not only... but...`, `It is not just..., it's...`. Also seen in its examples: `doesn't just X; it Y`, `not just X—they're Y`. Can run across sentences with `however`.

Examples:

> "This choice of language is not only dismissive but also unnecessarily harsh and confrontational."

> "The issue here isn't just sourcing—it's framing."

> Across sentences: "He hailed from the esteemed Duse family, renowned for their theatrical legacy. Eugenio's life, however, took a path that intertwined both personal ambition and familial complexities."

The page also lists, under this heading, review summaries of the form "praised X but questioned Y".

#### Not X, but Y

The first characteristic is denied outright. Forms: `It's not..., it's...`, `no..., no..., just...`.

Examples:

> "Kusama's self-portrait is not a mirror but a portal: not a representation of self, but a mechanism for its constant reinvention."

> "Not a career, not a body of work, not sustained relevance — just an algorithmic moment."

#### Y rather than X

The reversed form. The page says it is particularly common in recent output, and it is the backbone of the mid-2026 hedging disclaimers below.

Examples:

> "...prioritizing empirical consolidation of power amid fragmented loyalties rather than ideological purity."

> "...described the software as a bridge between AI coding agents and existing reverse-engineering tools rather than a replacement for conventional disassemblers."

### Leads treating Wikipedia lists or broad article titles as proper nouns

When the title is not a proper name (a list, a descriptive topic), the opening sentence defines the title itself as though it were a standalone real-world entity, usually with `refers to` or `is a`.

Examples:

> "The 'List of songs about Mexico' is a curated compilation of musical works that reference Mexico..."

> "Historic churches of Lamont County refers to the historic churches, chapels, monasteries and other religious institutions located in Lamont County..."

Caveat: Wikipedia's style manual allows a descriptive title to appear at the start of the opening "in a natural way". The AI versions are not natural.

Scope: Wikipedia-specific in its stated form. General counterpart: an opening sentence that defines the document's own title ("X refers to...").

### Rule of three

LLMs overuse triads: "adjective, adjective, adjective" or "short phrase, short phrase, and short phrase". They use them to make shallow analysis look comprehensive.

Examples:

> "...while reshaping them through contemporary values, modern aesthetics, and digital animation technology."

> "...raising philosophical questions about identity, authenticity, and what it means to 'live on' through algorithms."

Caveat: the sign is stronger where people would not normally bother with a flourish, such as an edit summary (general counterpart: commit messages, short status notes).

Scope: prose anywhere.

---

## Style

The primary page gives only a summary list here and points to the subpage "Wikipedia:Signs of AI writing/Style" (see "From related pages" for descriptions, examples and caveats). The six listed features, which the page says are less expected in human-made articles:

### Title case in section headings

Headings capitalise every main word where sentence case is expected. Scope: prose anywhere that has headings (the expectation of sentence case is a Wikipedia convention, but many house styles share it).

### Overuse of boldface

Phrases are bolded mechanically for emphasis, sometimes with literal asterisks left in the text where Markdown bold failed to render. Scope: prose anywhere.

### Inline-header vertical lists

Information is presented as bullets or numbered items that each begin with a bold label and a colon. Scope: prose anywhere.

### Incorrect heading levels

The text opens with a top-level heading that repeats the title, or uses several top-level headings throughout. Scope: Wikipedia-specific (comes from converting Markdown to wikitext); general counterpart is a redundant title heading.

### Emoji at the start of headings or list entries

Scope: prose anywhere.

### Curly quotation marks and apostrophes

Curly quotes (“ ”) and apostrophes (’) where straight ones are expected. Scope: mixed. Straight quotes are a Wikipedia convention; see the strong caveat in "From related pages".

---

## Communication intended for the user

### Collaborative communication

Text meant as chat correspondence, prewriting or advice to the user gets pasted in as if it were content. It appears in the body or inside HTML comments. Notes in HTML comments are especially common in current AI drafts, inline or as long blocks ahead of the text, often verbose with their own subsections and dividers. Listed among the most common current signs.

Words to watch:

- a Wikipedia-style article
- I hope this helps
- Of course!
- Certainly!
- You're absolutely right!
- Would you like...
- is there anything else
- let me know
- more detailed breakdown
- here is a ...
- [Check / Verify / Confirm]... before [publishing / publication / submitting]
- Editor note / submission note
- ...after the draft is accepted
- ...once confirmed / once available

Examples:

> "I hope you find this essay on Cybertron informative and engaging! If you have any more questions or need further details, feel free to ask."

> "Delete this section before submission. After pasting the article, convert as many items as possible in the citation list into inline references..."

> `<!-- LEAD: expand to two short paragraphs once the body exists. No honorifics anywhere in this article. -->`

Other shapes in the examples: an echoed user prompt followed by "Absolutely! Here's an in-depth essay on..."; step-by-step coaching with emoji ("Step 1 — Click the link that says..."); advice on what to add ("Including photos... would enrich the article's section on..."); checklists of what the user should have before publishing.

Scope: prose anywhere.

### Hedging disclaimers about source availability and recommended usage

The text draws attention to gaps in what is known, or adds cautions about how a claim or source should be read. The form varies by model and year. Listed among the most common current signs.

Words to watch:

- [claim] should be [treated / presented] as... rather than...
- based on available information
- ...does not [by itself] establish that...
- While specific details are limited / scarce...
- not widely available / documented / disclosed
- ...in the provided / available sources / search results...

Scope for all three eras: prose anywhere.

#### Mid-2026–present

"Corrective framings" about how sources or claims should be used. Three known patterns:

1. A `rather than` construction warning that a claim or source should be treated as something speculative, subjective, symbolic or partial rather than definitive, verified or complete.
2. A caution that the available information does not establish some firm conclusion.
3. Disambiguation: the topic "should not be confused with" another. The page rates this third pattern as less reliable than the first two.

Examples:

> "...claims concerning its miraculous suspension should be treated as religious tradition rather than as an archaeological explanation."

> "It does not establish that Benjakitti has a particular contamination problem or groundwater configuration."

Caveat: almost unheard of in AI output before mid-2026 (the page ties it to the July 2026 release of GPT-5.6). Text with these disclaimers that predates July 2026 is far less likely to be AI.

#### 2024–2025

Formulaic statements that some expected information is not publicly available, or was not found in search results or the supplied text, usually followed by a guess at what it "likely" is and sometimes why it matters. All of it is speculation, including the claim that the information is undocumented. For personal details the stock forms are `maintains a low profile` and `keeps personal details private`.

Examples:

> "While specific information about the fauna of Studniční hora is limited in the provided search results, the mountain likely supports..."

> "Though the details of these resistance efforts aren't widely documented, they highlight her bravery..."

#### 2023–2024

Older models (about 2023) added didactic disclaimers telling an imagined reader that something is "important to note": safety advice, caveats on controversial topics, or notes that something varies by place.

Trigger phrases in the examples: `it's important to note that`, `It is crucial to differentiate`, `It's important to remember that`, `always check before you use`.

Example:

> "However, it's important to note that these caucuses operate outside the formal ANC structure and their influence on policy decisions may vary."

### Phrasal templates and placeholder text

The chatbot produces a fill-in-the-blank template and the user forgets to fill it in.

Trigger forms (from the examples):

- Square-bracket slots: `[Describe the specific section or content that needs editing...]`, `[Your Name]`, `[Entertainer's Name]`, `[Article Title 1]`, `[Your Email Address]`, `[Year]`, `[Founder Names]`, `[link to the revised article]`
- Parenthetical prompts: `(Add your channel URL here)`, `(If available)`
- `Evidence to be supplied: [...]`
- Comments in data fields saying to add content when a source turns up: `<!-- Add if available with citation -->`
- Letter openers around the slots: `I hope this message finds you well. I am writing to...`

Example:

> "Specifically, I am referring to the article about [Entertainer's Name], which I believe contains inaccurate and harmful information."

Caveat: human-made templates and preloads also contain placeholders, and some Wikipedia infobox templates ship with boilerplate comments ("Add spouse if reliably sourced"). Check whether the placeholder comes from a standard template before citing it.

Scope: prose anywhere.

#### Date placeholders

Placeholder dates in citation fields, mostly the access date, occasionally the publication date.

Trigger forms: `2025-XX-XX`, `2026-xx-xx`, `2022-11-XX`

Scope: Wikipedia-specific as described (citation templates); the general counterpart is any unfilled date.

#### URL placeholders

Placeholder strings in a citation's URL field.

Trigger forms: `INSERT_SOURCE_URL_30`, `INSERT_WEBSITE_URL_HERE`, `PASTE_SPOTIFY_TRACK_URL_HERE`, `PASTE_YOUTUBE_VIDEO_URL_HERE`, `SOURCE_PUBLISHER`, `url=URL`, and links to subpages of example.com such as `https://example.com/source1`, `https://example.com/article`, `https://example.com/news`.

Caveat: the bare example.com domain is used as a placeholder by many legitimate templates. It is links to subpages of it that suggest LLM use.

Scope: prose anywhere that has links or references.

---

## Markup irregularities

The primary page gives a three-item summary and points to the subpage "Wikipedia:Signs of AI writing/Markup" (detail in "From related pages"). Chatbots asked to write for Wikipedia make errors that are rare in human text:

### Use of Markdown

Asterisks for bold, number signs for headings, `---` or `----` as section dividers, Markdown-style links `[text](url)` where wiki links are expected, and, least ambiguous of all, text wrapped in triple-backtick code blocks, often labelled "wikitext". Markdown is listed among the most common current signs.

Scope: Wikipedia-specific as a sign, since Markdown is wrong there. General counterpart: literal Markdown syntax showing in a medium that does not render it (email, a word processor, a CMS field).

### Exposed internal data structure or citation markup

The chatbot fails to turn its citations into text and leaks internal tokens. Each chatbot has its own pattern; ChatGPT's includes `contentReference[oaicite:1]`. The page calls this an unambiguous indicator.

Scope: prose anywhere.

### Nonexistent categories and templates

Pages placed in categories that do not exist, or calling templates that do not exist.

Scope: Wikipedia-specific.

---

## Citations

Section framing: these concern fabricated or mishandled references. All are about references and links, so they apply to any sourced writing unless noted.

### Broken external links

A new text with several citations whose links are dead (nonexistent sites, 404s) is a strong sign, especially when the links are also absent from web archives. Links rot over time, but these factors make it unlikely the link ever existed.

Caveats: links that fail for you but work for others (paywalled journals via a library); links mangled by bots or scripts; links missing their start or end, which indicates a human copy-paste slip.

Scope: prose anywhere with links.

### Invalid DOI and ISBNs

ISBNs carry a checksum, so an invalid one is very likely wrong. DOIs resist link rot. Unresolvable DOIs and invalid ISBNs can indicate hallucinated references.

Scope: prose anywhere with references.

### DOIs that lead to unrelated articles

A reference to a nonexistent paper carries a DOI that looks valid but belongs to an unrelated paper. In the page's ChatGPT example the cited journal articles are invented, one named author had been dead for over thirty years at the supposed date, and the issue cited contains nothing similar.

Caveat: from 2018 to 2023 a bug in Wikipedia's visual editor caused people to insert citations to low-numbered PubMed IDs by accident. Those look like hallucinations but generally are not.

Scope: prose anywhere with references (the caveat is Wikipedia-specific).

### Book citations without page numbers or URLs

LLMs often cite a real, plausible book with no page number, which makes the citation useless for checking the claim. A second form: the book exists and a page number is given, but that page does not support the text. Warning signs: the book is general or a standard reference in its field, and there is no link to an online copy.

Example: a claim about Edmund Burke cited to p. 12 of a book in which a search for "Burke" finds nothing.

Scope: prose anywhere with references.

### Incorrect or unconventional use of references

The tool tries to cite in the expected way but gets implementation details wrong or stands out against convention: wrong syntax for reusing a reference, repeated mechanically after every sentence; an irrelevant "source" that looks like it was generated from a counter (a PubMed link ending in `/3` for the third source); the return arrow `↩` beside footnotes, a leftover from chat interfaces.

Example:

> "KLAS Research. (2024). Top Performing RCM Vendors 2024. https://klasresearch.com ↩ ↩2"

Scope: mixed. The reuse syntax is Wikipedia-specific; stray `↩` and counter-generated sources apply anywhere.

### utm_source=

Chatbots append tracking parameters to URLs they give as sources.

Trigger strings:

- `utm_source=openai`
- `utm_source=chatgpt.com`
- `utm_source=copilot.com` (Microsoft Copilot)
- `referrer=grok.com` (Grok)

Gemini and Claude use such parameters less often.

Caveat: this nearly proves the chatbot was involved, but not that it wrote the text. Some people use AI only to find sources for text they wrote. Very rarely a search engine indexes a URL that already carries the parameter.

Scope: prose anywhere with links.

### Named references declared in references section but unused in article body

A list of sources is defined in the references block and never cited inline, which produces a visible error for each. LLMs also produce the reverse, names cited but never defined, though that can come from copying text from another article.

Caveat: the page flags the examples as outdated.

Scope: Wikipedia-specific. General counterpart: a bibliography whose entries are never cited in the text.

---

## Comment-specific indicators

The primary page gives a short list and points to "Wikipedia:Signs of AI use in comments" (detail in "From related pages"). Beyond the signs elsewhere on the page, people who use LLMs to write discussion comments tend to do the following.

### Misquoting policy and citing made-up shortcuts

They misstate policies and guidelines and cite shortcuts that lead nowhere; occasionally they just cite "WP". Scope: Wikipedia-specific. General counterpart: confidently citing rules, documents or sections that do not say that or do not exist.

### Transcluding maintenance banners when mentioning them

Scope: Wikipedia-specific.

### Long comments divided into titled sections

Written in Markdown, plain text, or as subheadings. Scope: prose anywhere (a reply formatted like a report).

### Downplaying their LLM use

Claiming to have put human effort in, or that the comment reflects their own thoughts. Scope: prose anywhere.

### Requesting input to learn exactly what needs improving

Asking critics or other editors to identify precisely what is wrong. Scope: prose anywhere.

### Dismissing concerns about origin as speculation

Calling the concern unsubstantiated and demanding "concrete" facts or evidence. Scope: prose anywhere.

### Urging critics to focus on content instead

Redirecting from how the text was made to improving it. Scope: prose anywhere.

### Clerk or customer-service tone

Many such comments sound like a clerk or a customer-service representative: claiming to have "carefully reviewed" the work, apologising for any inconvenience they "may have" caused, and offering "If there are specific issues that need to be resolved, please point them out to me, and I will try to resolve them." The page suggests this follows from AI writing tools being marketed for workplace use. Scope: prose anywhere.

---

## Edit summaries

An edit summary is the one-line note a Wikipedia editor leaves describing a change. The nearest general counterparts are commit messages, changelog lines and "what I changed" notes. AI summaries follow templates that were rare or absent before 2023. Their presence strongly suggests the edit itself was AI-generated, since nobody uses AI for the summary and then writes the hard part by hand. Listed among the most common current signs.

Caveats for the whole section: these are rigid formulae; the more a summary departs from the pattern, the less likely it is AI. Summaries using common abbreviations ("ce" for copy edit) are unlikely to be wholly AI. Older AI summaries are first-person and carry the older tells (AI vocabulary, emoji, attempted lists, Markdown). Newer ones are exhaustively procedural about the editing process and about compliance with rules.

Scope for the whole section: Wikipedia-specific in vocabulary; the patterns transfer to any change description.

### General examples

Representative summaries by year:

> 2023: "I revised the content to provide a neutral and informative description of... The tone was adjusted to be more encyclopedic and less promotional."

> 2025: "**Concise edit summary:** Improved clarity, flow, and readability of the plot section; reduced redundancy and refined tone for better encyclopedic style."

A 2026 example includes leaked chatbot preamble: "Claude responded: That last sentence is the killer..."

### Canned assurance of adherence to Wikipedia policies and guidelines

The summary reassures the reader, almost self-consciously, that the change complies with rules on neutrality and sourcing, often naming policy shortcuts and stating outright that these are Wikipedia's guidelines. The more assurances stacked in one summary, the stronger the sign.

Words to watch: ensured that... adheres to, refined, enhanced, enriched, streamlined, improved, in compliance with / complies with, Wikipedia [guidelines / style / standards], revised, verifiability, neutrality, neutral tone, encyclopedic tone, clarity, flow

Example:

> "Revised the Capabilities section for clarity and compliance with the Manual of Style; removed unnecessary language parameters, consolidated overlapping fine-tuning sections, corrected promotional wording..."

Caveat: humans over-cite rules too, but rarely in summaries. When they do, it is either a remark aimed at another editor or something terse and vague ("Made the tone a bit more neutral"). Humans also do not spell out that an edit to Wikipedia is for Wikipedia.

### Specific mentions of "preserved" or "retained" information, "avoided" mistakes, and other procedural statements

The summary mentions what was not changed or not done. Humans rarely do this. It is what you would expect from a model told to do X and Y while keeping Z. Typical shape: "Revised [section] to [improve/ensure] [neutrality/verifiability] while preserving [something]", or the inverse.

Words to watch: preserved / preserving, retained / retaining, avoided / avoiding, ensured / ensuring, aimed to / aiming to

Example:

> "Removed promotional language and revised the passage to use a more neutral, balanced tone while preserving the original meaning and technical details."

### Overemphasis on presence/reliability of citations

The summary announces at length that content was "expanded with sourced information" or that "independent reliable sources" were added, often listing them and classifying them (secondary, peer-reviewed, third-party).

Words to watch: with sourced [information / content / infobox / details], added verified [information / content / etc.], with [independent / reliable / secondary / third-party / peer-reviewed] sources

Example:

> "Expanded the article with new sections, added sourced information, references, and internal/external links."

Caveat: humans who mention citations note them briefly and move on ("Added a source for Kismet").

### Overemphasis on parameter/template names and markup idiosyncracies

The summary itemises the exact names of fields, parameters and templates touched, often with their raw markup. A newcomer would not know these details.

Example:

> "Comprehensive formatting update: Corrected infobox parameters (image_size), integrated the market actors diagram into the regulation section for context..."

Caveat: semi-automated editing tools produce detailed summaries too, but those are recognisable boilerplate.

### Reference to AfC review

After a draft is declined at review, the summary states that the edit addresses the reviewer's feedback, which is too obvious for a human to say.

Examples:

> "Addressed reviewer feedback by improving sourcing, formatting, and neutrality."

> "Rewrote from scratch per reviewer feedback. All claims verified."

---

## Miscellaneous

### Pronounced shift in writing style

A sudden change in someone's writing, such as flawless grammar in added text next to rough informal comments, may indicate AI use, especially if the rough writing predates November 2022. A subtler version: a long-term AI user's style tracks the tools of each year.

Caveat (the reverse applies): if someone's style, including heavy bold or list formatting, is consistent from before LLM chatbots to now, their newer writing is less likely to be AI.

Scope: prose anywhere, given a history to compare against.

### "Submission statements" in AfC drafts

At least one model inserts a note addressed to reviewers explaining why the subject is notable and why the draft meets the guidelines. Its only effect is to reveal that the draft is LLM-generated.

Example:

> "Reviewer note (for AfC): This draft is a neutral and well-sourced biography of... All references are from independent, reliable sources... It meets WP:RS and WP:BLP standards..."

Scope: Wikipedia-specific. General counterpart: a cover note to the reviewer asserting that the piece meets the criteria, left inside the document.

### Pre-placed maintenance templates

A new draft arrives already carrying a "declined" review template with no reviewer and no reasoning, because the chatbot supplied the template code with the decline flag set. The author then asks why the draft was declined without feedback. A content-free "submission declined" header is a strong indicator. LLMs also create pages with other maintenance or protection templates that could not plausibly belong there, sometimes with implausible dates.

Scope: Wikipedia-specific.

### Canned user pages

Some AI-generated personal profile pages follow a rigid format: inline-header lists, emoji, bold (or failed Markdown bold), and stock headings.

Stock headings: `Welcome To My User Page!`, `About Me`, `My Interests`, `My Contributions`, `How I Contribute`, `Let's Connect!`, `Let's Collaborate`; sign-off `Happy Editing!`

Example:

> "💬 Let's Connect! Feel free to leave a message on my **Talk Page** if you have any suggestions, questions, or would like to collaborate."

Scope: mixed. General counterpart: a canned bio, README or "about me" page.

### Permissions gaming

Making many harmless-looking but pointless edits to raise an account's access level. Since 2023 this is often done with throwaway AI rewrites across dozens of unrelated articles, leaving a large body of unreviewed AI text.

Caveat: one direction only. Rapid AI additions do not show someone is gaming permissions. If someone is found to be gaming permissions through rapid text changes, those edits may be AI.

Scope: Wikipedia-specific (behavioural, not textual).

### Differences between LLMs

Each model and version has its own idiolect. Per the page's cited comparison (ChatGPT on GPT-4o and Grok in late 2024 to early 2025, against Gemini 1.5 Pro and Claude 3.5 Sonnet):

- Focusing on broader context is more typical of ChatGPT and Grok than of Gemini and Claude.
- Gemini and Claude responses tend to be more concise than ChatGPT's and Grok's.
- ChatGPT is historically the chatbot most used for Wikipedia edits.

Scope: prose anywhere (context for the other signs, not a sign itself).

### Biases in content

LLM output is biased by training data (for example a tilt toward Western sources), by model design and by prioritisation choices. Hallucination is more likely for less widely used languages. No trigger words are given.

Scope: prose anywhere (context, not a textual sign).

---

## Signs of human writing

Covered in full under "Caveats and how to use the signs". The three headings in the article:

### Age of text relative to ChatGPT launch

Text from before 30 November 2022 can be ruled out as AI. Scope: any text with a known date.

### Ability to explain one's own editorial choices

The writer can explain the choice or the error and produce the real source. Scope: anywhere.

### Syntax

The five families of constructions that are more common in human text than in AI text: simple is/has phrases; plain words over stiff or euphemistic synonyms (`wrote`/`authored`, `moved`/`relocated`, `used`/`utilized`, `tried`/`attempted`, `died`/`passed away`); superlative or definitive statements; qualifiers and intensifiers; isolated wordy constructions. Scope: prose anywhere.

---

## Ineffective indicators

Covered in full under "Caveats and how to use the signs". The eight items the article lists: perfect grammar; a mix of casual and formal registers, or language that sounds both "clinical" and "emotional"; "bland" or "robotic" prose; "fancy", "academic" or "formal" prose; transition words in isolation; unsourced content; bizarre wikitext; correct wikitext. The last two are Wikipedia-specific; the rest apply to prose anywhere.

---

## Historical indicators

Common in output from older models and much rarer in newer ones. Still useful for older text. The page says its dates are approximate.

### Promotional and advertisement-like language (2023–2025)

Older models could not hold a neutral tone. Even when asked for an encyclopedic style they drifted toward press-release or travel-guide prose.

Words to watch: boasts a, vibrant, rich, profound, enhancing, showcasing, exemplifies, commitment to, natural beauty, nestled, in the heart of, groundbreaking, renowned, featuring, diverse array

Examples:

> "Nestled within the breathtaking region of Gonder in Ethiopia, Alamata Raya Kobo stands as a vibrant town with a rich cultural heritage..."

> "It offers dependable, value-driven experiences that showcase the state's rich history, spiritual heritage, and natural beauty."

Caveats: even then, AI text tended to avoid outright superlatives like "the best". The blatant tone became less common from about 2024 and is no longer typical unless the user asks for it. Current AI articles are often still promotional in what they choose to include (awards, for instance), but the prose itself is less likely to be.

Scope: prose anywhere.

### Statements about knowledge cutoffs (2022–2023)

Older models with fixed cut-offs (GPT-3.5, GPT-4) warned that their information might be out of date.

Words to watch: `Up to my last training update`, `as of my last knowledge update`

Example:

> "As of my last knowledge update in January 2022, I don't have specific information about the current status..."

Scope: prose anywhere.

### Section summaries

When writing longer pieces, older models added a section titled "Conclusion" or similar, and ended paragraphs or sections by restating the core idea.

Words to watch: `In summary`, `In conclusion`, `Overall`; a heading `Conclusion`

Example:

> "In summary, the educational and training trajectory for nurse scientists typically involves a progression from... This structured pathway ensures that nurse scientists acquire the necessary knowledge and skills..."

Caveat: older models remain in use because they are cheap or free, so this is still seen after 2024, just much less.

Scope: prose anywhere.

### Prompt refusal

Chatbots used to decline requests with an apology and a reminder that they are AI language models, then offer an alternative. Outright refusals are now rare.

Words to watch: `as an AI language model`, `as a large language model`, `I cannot offer medical advice, but I can...`, `I'm sorry`

Example:

> "As an AI language model, I can't directly add content to Wikipedia for you, but I can help you draft your bibliography."

Scope: prose anywhere.

### Overuse of em dashes (2022–September 2026)

LLM output used em dashes far more than non-professional human writing of the same genre, and in places where people would use commas, parentheses, colons, or misused hyphens and en dashes. The use was formulaic, imitating punched-up sales copy by over-stressing clauses or parallelisms. AI em dashes were usually set with a space on each side, against common typographic practice.

Examples:

> "If there were any errors in interpretation, they were my own — not mistakes caused by the AI."

> "And consensus doesn't grow from silence — it grows from critique, correction, and clarity."

Caveats and the current state, all from the page:

- Most useful in combination with other signs, not alone.
- Much more common in discussion comments than in article text.
- Vendors have suppressed it. OpenAI's GPT-5.1 is named. A July 2026 study found that among then-current models only Claude used em dashes more than professional writers, and ChatGPT used them less.
- Models from September 2026 onward are increasingly found to avoid em dashes entirely. The side effect is that they avoid other varied punctuation too. Punctuation variety drops, and commas and periods become more frequent than in human text. The page says that flatness has itself become a sign of AI writing. This last claim carries a "citation needed" tag on the page.
- Em dashes still turn up because many people do not use the latest models.

Scope: prose anywhere.

### Abrupt cut offs

Tools used to stop generating mid-text when a response ran too long, requiring "continue generating".

Caveat: not foolproof. A botched copy-paste does the same, and it can also indicate text copied from a copyrighted source.

Scope: prose anywhere.

### Outdated access-date parameters

Citations carry a "date accessed" that is implausibly old relative to when the text was written, for example a December 2025 article citing sources as accessed in December 2024.

Caveat: newer chatbots seldom do this, and old access dates have legitimate causes (copied citations, offline drafting, merges).

Scope: Wikipedia-specific as described. General counterpart: "accessed on" dates that predate the document.

### Lexical diversity/elegant variation

Older models carried a repetition penalty that pushed them to avoid reusing a word, producing chains of synonyms for one thing. In the page's example one group of people becomes "non-conformist artists", then "like-minded artists", then "the Russian avant-garde artists"; and one set of restrictions becomes "the constraints of socialist realism", "Soviet artistic constraints", "state-imposed artistic norms".

Caveats: does not apply when someone adds AI text in several separate pieces, since each was generated in isolation. Non-native English writers may avoid repetition by training; Italian schooling is cited as teaching it.

Scope: prose anywhere.

---

## From related pages

### Wikipedia:WikiProject AI Cleanup

Mostly project administration (goals, participant list, task counts, a timeline of community discussions). What adds to the catalogue:

- **Policy stance.** Since March 2026 Wikipedia has prohibited using LLMs to generate or rewrite article content, with limited exceptions for translation and basic copyediting. The discussion timeline records that this was promoted to full policy in November 2026.
- **Detection advice.** Identifying AI-assisted text is difficult in most cases because it is often indistinguishable from human text. Text present before 30 November 2022 is very unlikely to be AI.
- **Sources are not a clean signal.** Most AI content is not "unsourced". It may cite real sources unrelated to the topic, invent sources, or use legitimate ones. As of 2026 models usually cite real sources but do not verify that the source supports the claim. The existence of real sources is not evidence of human authorship. When removing bad text, check the sources and keep the legitimate ones for reuse.
- **Hoaxes.** Entirely invented topics have passed review because fake citations looked legitimate; one fictional article survived for eleven months in 2023.
- **Limits of the strong signs.** The timeline records that the community declined to add Markdown to the speedy-deletion criterion because it is not consistently an indicator of LLM text, and reached no consensus on adding emoji.

No new signs or phrase lists.

### Wikipedia:WikiProject AI Cleanup/AI catchphrases

Nothing new. The title is a redirect to the primary page; the scrape is identical apart from the "Redirected from" line.

### Wikipedia:Large language models

An information page explaining the risks and the rules. No list of textual signs. What adds:

- **Policy stance.** Generating or rewriting article content with an LLM is prohibited, except translation and basic copyediting of one's own work. Using LLMs to write comments or edit summaries without saying so is strongly discouraged, and obviously generated comments may be hidden. LLM use should be disclosed in the edit summary. Raw LLM output should not be put into drafts either. LLM-written works are not reliable sources.
- **What "basic copyediting" means.** Fixing typography, spelling, punctuation, capitalisation and contractions, simple formatting fixes, and the most minimal uncontentious style corrections (removing redundant wording, splitting an overlong sentence) on a local, incidental basis. Anything requiring fundamental rephrasing, a change of meaning, or new prose is outside the exception. Even simple corrections need human review, because a sentence may be worded as it is for a good reason.
- **Rewrites change meaning.** Worked example: the original says a player "won the evening frame on the Friday", implying one frame that evening. The Copilot rewrite says "by winning the final evening frame on Friday", implying several. A smoother sentence, a different fact. (Chart author's observation, not stated on the page: the rewrite also swaps plain verbs for `took place at`, `spanned from`, `secured an 8–3 victory` and `claimed`, which matches the copula-avoidance sign.)
- **Why the output misleads.** LLMs complete patterns. They draw conclusions that come from no single source, go along with absurd premises, and fabricate. Because the output is usually plausible and confident, a spot check tends to pass it. Results worsen on obscure subjects and on tasks needing real knowledge or analysis. Example: asked about a made-up species, the model confidently confirmed where it can be seen.
- **Neutral in tone is not neutral in substance.** LLMs can also confuse different subjects with similar names.
- **Permitted adjacent uses.** Spotting structural problems, generating ideas, asking for an outline or a critique. The advice is unreliable and the writer must evaluate it.
- **Comments.** LLMs should not write comments generatively. Using one to refine the expression of one's own ideas (grammar check, translating an unfamiliar word) is allowed, with the warning that it may change the meaning. A word processor, grammar checker or plain machine translation is recommended over a chatbot.
- **Burden of proof.** Where LLM origin is certain or nearly so, the person adding the text must show it is acceptable; others need not itemise its faults.

### AI slop

An article about the phenomenon across images, video, music, books, science and business. It has no list of textual writing signs. What adds:

- **Definition.** Digital content made with generative AI that is perceived as lacking effort, quality or meaning, usually produced in volume for advantage, money or deception. Pejorative in the way "spam" is. Also described as "filler content prioritizing speed and quantity over substance and quality".
- **Three prototypical properties** (Kommers et al., January 2026): superficial competence, asymmetric effort, and mass producibility. The same paper says slop has so far resisted formal definition.
- **Related terms for prose.** "Workslop" (Harvard Business Review with Stanford and BetterUp): "AI-generated content that looks good, but lacks substance", which creates work for the recipient; 40% of surveyed employees had received some, at about two hours each to resolve. "Trendslop": AI's tendency to choose buzzy ideas over reasoned solutions. "Scholarslop": AI-generated administrative or quasi-academic text.
- **Fiction tell.** Models trained on similar data produce similar stories; a lighthouse keeper named Elias Thorne recurs across models.
- **Dissent.** One curator calls the term misleading, arguing that most human culture has always been derivative or boring too.

Nothing new for the catalogue of signs.

### Wikipedia:Signs of AI writing/Style

The detail behind the primary page's "Style" list. Adds descriptions, examples, caveats and three signs the primary summary does not list separately.

- **Title case.** In section headings chatbots strongly tend to capitalise every main word. Example headings: "Impact of Technology and Digitalization", "Sustainable Development and Environmental Law". Scope: prose anywhere with headings.
- **Overuse of boldface.** Phrases are bolded mechanically and to excess. One habit, inherited from readmes, fan wikis, how-tos, sales pitches, slide decks and listicles, is to bold every instance of a chosen term in a "key takeaways" manner. Bolding names of awards, employers and job titles in a biography is typical. Example: "A **leveraged buyout (LBO)** is characterized by the extensive use of **debt financing** to acquire a company." Caveat: some newer models and apps are instructed to avoid it. Scope: prose anywhere.
- **Inline-header vertical lists.** A list whose marker is followed by a bold inline label, a colon, then the description. The marker may be a bullet character, hyphen, en dash, hash, emoji or an explicit number. When pasted as bare text the formatting and line breaks can be lost, leaving run-on text such as "...on the Talk page.Disruptive Tagging: Despite...". Sometimes no punctuation separates label from text ("Durability Unlike roasted meats..."). Example: "- **Timeline and Impact**: Phase 3 construction is 40% complete...". Lead-ins such as "Key highlights:" and "consists of three key layers:" appear in the examples. Caveat: not to be confused with bolded "Keep" or "Delete" votes in Wikipedia discussions. Scope: prose anywhere.
- **Heading errors** (four kinds):
  - *Title heading*: a heading repeating the document title before the content, because the model does not assume the title is already displayed.
  - *Skipping heading levels*: starting sections at the third level. It breaks Wikipedia's accessibility conventions, so a hand-formatted page is very unlikely to do it.
  - *Overuse of level 1 headings*: top-level headings throughout, probably from converting Markdown.
  - *Headings only containing other headings*: a heading with no text of its own, only subheadings. This one is not in the primary summary.
  Scope: mostly Wikipedia-specific; the empty parent heading and the redundant title heading apply anywhere.
- **Emoji as formatting.** Emoji placed in front of headings or bullets. They appeared mostly in discussion comments and edit summaries. Rarer now but still seen. Example: "🧠 Cognitive Dissonance Pattern:", "🎯 What I'm Working On". Scope: prose anywhere.
- **Unusual use of tables.** Not in the primary summary. Small, minimally formatted tables for content better given as prose: two-column "Metric / Figure" or "Name / Designation" tables, and "Feature / A / B" comparison tables with captions like "Comparison of X and Y". Markdown table syntax pasted into wiki tables renders as garbage. Scope: prose anywhere.
- **Curly quotation marks and apostrophes.** ChatGPT and DeepSeek typically produce curly quotes and apostrophes, sometimes mixed inconsistently with straight ones in one response. Gemini and Claude typically do not. Strong caveat: curly quotes alone do not prove LLM use. They are standard in professionally typeset work and in Chicago-style editing, and are inserted automatically by Microsoft Word's smart quotes, by macOS and iOS defaults, by grammar tools, and by citation tools copying a page title. Scope: mixed; only meaningful where straight quotes are the house style, and weak even there.

### Wikipedia:Signs of AI writing/Markup

The detail behind "Markup irregularities". Mostly Wikipedia-specific. The leaked-token strings apply to pasted chatbot text anywhere and are the least ambiguous signs in the whole catalogue.

- **Why Markdown shows up.** Markdown is the default output format of most chatbots, often required by their system prompts. Wikitext is a niche format. A chatbot asked to convert produces rudimentary or wrong wikitext, sometimes wrapped in a fenced code block, and may leave an offer such as "Would you like me to ... turn this into actual Wikipedia markup format (`wikitext`)?".
- **Caveat on Markdown.** Faulty wikitext mixed with Markdown is a strong indicator, especially inside a fenced code block. Markdown alone is not. Developers, researchers, technical writers and regular users of Obsidian, GitHub, Reddit, Discord and Slack type it by habit, and some note-taking apps produce it.
- **Misuse of asterisks.** Literal `**text**` around words meant to be bold.
- **Misuse of number signs.** `##` or `###` for headings, which Wikipedia renders as a numbered list where every item is "1.".
- **Unusual link formatting.** `[text](url)` where wiki link syntax is expected; bracketed link labels with no working link.
- **Thematic breaks between sections.** `---` or `----` between every section. Exception: Wikipedia's default draft-submission layout uses one `---` under the top template.
- **Broken wikitext.** Garbled template code, notably around the draft-submission template; missing colon-and-word strings so that a category link reads `[[Category people]]`, a sort key reads `{{DEFAULTSORT, Firstname}}`, a draft title loses its first word, and a policy shortcut collapses to bare "WP"; entire articles wrapped in `<nowiki>` tags (text pasted wholesale, most likely from ChatGPT).
- **Leaked internal citation and formatting tokens** (unambiguous; vary by tool):
  - ChatGPT: `:contentReference[oaicite:0]{index=0}`, `oai_citation`, `[oai_citation:0‡example.org]`, source names with a counter such as `Wikipedia+1` or `IT Governance+3ISO+3ISO+3`, `citeturn0search0` and `turn0search1` (first seen February 2025), image runs like `iturn0image0turn0image1`, `citeturn0news0`, `citeturn1file0`, `citegenerated-reference-identifier`, a ref name like `0search12`, and `({"attribution":{"attributableIndex":"1009-1"}})`.
  - Gemini: `[cite: 17]`, `[cite: 19, 20, 21]`, bare `[1, 2]` markers, `[span_1](start_span)` and `[span_1](end_span)`, and text wrapped in HTML `<mark>` tags (a leftover of its "Double-check response" highlighting).
  - Grok: `<grok-card data-id="..." data-type="citation_card">`, `grok_render_citation_card_json={"cardIds":[...]}`.
  - DeepSeek and derivatives: lenticular brackets with a dagger, `【85†L261-269】`.
  - Perplexity: `[attached_file:1]`, `[web:1]`, and URLs containing `ppl-ai-file-upload`.
  - Unattributed (seen from June 2026): `:::writing{variant="document" id="68427"}` with a closing `:::`; variants `"standard"` and `"chat_message"`; also seen translated into other languages.
- **Non-existent or out-of-place categories.** Plausible-sounding categories that do not exist, or obsolete and renamed ones. Caveat: humans make category mistakes regularly, so this is corroboration only. The "Category people" breakage, which drops actual words, is a strong tell because people do not make that error.
- **Non-existent templates.** Hallucinated templates, especially plausible infobox types, invented parameters, and templates deleted after the model's knowledge cut-off.

### Wikipedia:Signs of AI use in comments

A companion field guide for discussion comments, with the same descriptive-not-prescriptive framing and the same warning that the signs are not the problem. It lists only tells that do not normally appear in article text. Its stated key idea: many of these tells are about the purpose a passage serves. Newer comments are reworded to look human, but the function of each part stays recognisable ("I am happy to address any specific concerns you have regarding the proposed article" becomes "I will gladly resolve any particular issues you have with the hypothetical entry").

Much of the vocabulary is Wikipedia-specific. The patterns transfer to any reply, email or review response. New signs and phrase lists:

- **Emphasis on quality, good faith and adherence to policy.** Rules invoked as a broad, formal, abstract whole, in a legalistic register, using AI vocabulary. Words to watch: `aligns with Wikipedia's goals/mission`, `I assure you that ...`, `I have taken the time to ...`, `Going forward / Moving forward, I will ...`
  - *Formulaic declarations of intent*: `I am committed to...`, `My aim / goal / intent / intention is to...`
  - *Overjustification of suggestions*: closing a proposal by saying how it would improve the result. `These edits/changes would make the article ...`, `[Doing this] would enhance the article's ...`. Example: "I believe that this edit will enhance the accuracy and quality of the Wikipedia entry, providing valuable information to readers."
  - *Heavy emphasis on neutrality, sourcing and verifiability*: asserting the work is in a "neutral, encyclopedic tone" and every claim is verified by reliable sources. Claude in particular stresses that each individual claim has a source.
  - *Denial of promotional intent*: `My intention is not to promote [X] but to [provide information about it]`, typically as a "not X but Y" construction.
  - *Frequent reminders of principles*: restating the rules back to the other party and citing many shortcuts.
  - *Questionable assurance of human curation*: admitting AI help, then insisting everything was checked or "reflects my own intent and understanding".
  - *Assertions of notability*: overstating how well the topic meets the bar.
- **Uncertainty about content issues, and requests for input.** Acting as though there is no way to know what is wrong, and asking which exact passages cause concern. Words to watch: `If [there are / you have] any concerns regarding...`, `If there are specific [areas / examples / passages / sections] that...`, `I [would appreciate / welcome] (any) [additional / further] feedback / guidance / input / suggestions`. Caveat: conscientious humans say similar things. The difference shows once criticism is actually supplied and the person still does not act on it.
  - *Requests for third-party review*: `[Can / Could / Would] an [experienced / independent / uninvolved / neutral] [editor / administrator] (please) [advise / review] ...`
  - *Confusion over a stated reason*: the chatbot cannot see the feedback, so the question asks which of several possible reasons applies even when the reason was stated plainly. `Is the (main/primary) concern/issue (related to)...?`, `I am trying to understand whether the (main/primary) concern/issue/problem [relates to / is]...`
- **Dismissal of AI accusations as unfounded.** Words to watch: `accusing / accusations / accusatory`, `impression(s)`, `interpretation`, `speculation / speculative / speculating`, `subjective`, `unsubstantiated / unsupported / unwarranted`.
  - *Requests to focus on content quality instead*: `dismissing / dismissals / dismissive`, `instead of / rather than...`, `let's [focus / keep this (discussion) focused] on...`. Often a negative parallelism: "Let's keep this focused on X rather than Y". Persistence is characterised as hostile, uncivil or unprofessional. A vague answer that sidesteps a direct question about AI use, or treats it as a personal attack, may itself be a sign.
- **Misrepresentation of policy.** Rules stated incorrectly, out of date or inapplicably; a statement credited to the wrong document; shortcuts that do not exist; downplaying or denying the prohibition on AI use.
- **Edit request preambles.** A paragraph stating the obvious: that the writer has a conflict of interest, will not edit directly, requests independent review and welcomes feedback, followed by more justification of the change and of what it does not affect.
- **Excessive use of shortcuts** and **"spelling out" of core content policies** (naming several policies together with their abbreviations in bold). Wikipedia-specific.
- **Frequent words and phrases:**
  - Catch-all: `I [appreciate / look forward to / welcome] (any) contributions / feedback to ensure the article meets Wikipedia's guidelines`
  - *Letterlike salutations and valedictions*: `Dear [user], I hope this message finds you well`, `I am writing to ...`, `Thank you for your time and consideration`, `please do not hesitate`, then a typed name under an already signed comment.
  - `To clarify,` at the start of a sentence.
  - *Concrete as an adjective*: `concrete evidence`, `concrete examples`. Caveat: humans use "concrete" this way when contrasting it with "abstract".
  - `I am happy to ...`, `I'm happy to ...`, `I will / would be happy to ...`
  - *A, particularly B*: "I understand the importance of following Wikipedia's guidelines, particularly the ones on notability and verifiability" where a person would write "...guidelines on notability and verifiability".
  - `proposed biography` (describing a draft about oneself). Wikipedia-specific.
  - `I respectfully request ...`, `I respectfully contest ...`
  - `I understand the importance of ...`, `I understand that Wikipedia has strict policies / guidelines / rules regarding ...`, `I understand your concern(s) regarding ...`; also with `acknowledge`, `appreciate` or `recognize` in place of `understand`. Caveat: the sign is the rigid formula; saying one understands something is not suspicious in isolation.
- **Failed attempts to cite project pages.** "per WP, WP and WP", from the dropped colon-and-word bug. Wikipedia-specific.
- **Style.**
  - *Subject lines*: a comment that opens with an email-style "Subject:" line (not all begin with that word).
  - *Division of text into titled sections*, and misuse of section subheadings inside a comment or reply.
  - *Transclusion of maintenance banners* when merely mentioning them. Wikipedia-specific.
  - Caveat for this group: letters and emails had salutations, sign-offs and subject lines long before LLMs. Newcomers, students writing for an assignment, and people who mistake a talk page for email write this way. A formal style without other signs is not a reliable indicator. Conversely, "I just write in a formal style" does not excuse an abundance of signs.
- **Chat log disclosures.** Pasted transcripts including the prompts. Words to watch: `You said:`, `ChatGPT said:`. The pasted prompt also exposes the person's unassisted writing style for comparison.
- **Canned unblock requests.**
  - *Generic language*: the request could have come from anyone, because the chatbot knows nothing of the situation. `I have (carefully) reviewed ...`, `I have taken the time to ...`, `If unblocked, I will ...`
  - *Half-hearted apologies*: apologising for "any" problem one "may have" caused instead of for the specific thing done. `I apologize for any ...`, `may have ...`, `could be interpreted / perceived as ...`
- **Canned reports** to administrators: issues laid out as list entries or titled sections in title case, with bold.
- **Sealioning** (feigning ignorance while politely and relentlessly demanding evidence) and **wikilawyering** (selectively citing rules to justify conduct). Chatbots tend to affirm what the user wants others to believe. *Accusatory policy shopping*: citing every rule that names the behaviour being alleged. Caveat: not a good indicator in isolation, since people do this unaided.
- **"Claude (Anthropic)".** Disclosures written by Claude tend to explain what Claude is: "I used Claude (Anthropic's AI assistant) to...".

### Wikipedia:Don't be quick to assume that text is AI-generated

An essay on false positives. No new signs. What adds:

- **Nutshell.** One or more writing clichés in a passage does not mean it was pasted from an LLM.
- **Headline example.** Kennedy's 1962 Rice University speech contains one of the most famous negative parallelisms in history: "not because they are easy – but because they are hard."
- **Why humans match the signs.** LLMs learned from human writing, including press releases and marketing copy, and now influence human writing in turn. Some people's cultural, occupational or educational background has trained them into the same habits: em dashes, curly quotes, elegant variation, words like `additionally` or `garner`, even wrapping words in asterisks. In isolation each of these is deniable.
- **Style arguments are only fair for a specific style.** A generally formal or grammatical style proves nothing. A particular recognisable pattern may. One exception on grammar: if someone accused of AI use suddenly starts making typos, that can reinforce the suspicion, since they now show lower proficiency than before.
- **Volume.** A single large contribution is normal; people draft offline and paste. What distinguishes LLM use is a lot of text added to many pages in a short time, with the same cluster of quirks appearing together (Markdown, unusual citation style, title case, inline-header lists).
- **This is not a licence to ignore suspicious text.** Flag it, check the writer's other work for the same set of signs, and raise it in the proper place.
- **Advice to the accused.** If you used AI, say so, let the text be removed and rewritten from the sources, and stop. If you did not, you should be able to explain the patterns in your writing. Do not rely on a chatbot to make work comply with the guidelines; chatbots misunderstand them. First drafts need not be perfect.
- **Blatant giveaways.** `oaicite`, `?utm_source=` and "Category people" links could not have been common beginner mistakes before November 2022. If they appear and the writer flatly denies using a tool, the simplest explanation (pasted from a chatbot and not noticed) needs fewer assumptions than any alternative.

---

## Pages considered and not scraped

The limit was four further pages. Candidates found in the primary page's links and see-also list and left out:

- Signs of AI writing (the mainspace encyclopedia article about this topic)
- Wikipedia:WikiProject AI Cleanup/Guide and its "Guide and resources" page
- Wikipedia:Signs of AI writing/Wikitext wrapped in Markdown code blocks from chatbots
- Wikipedia:Identifying LLM unblock requests; Wikipedia:The LLM-written ANI report; Wikipedia:Canned user pages
- Wikipedia:Arguments to avoid when accused of using AI; Wikipedia:Do not lie about AI
- Wikipedia:Writing articles with large language models (the policy text itself)
- Wikipedia:Artificial intelligence; Wikipedia:Artificial intelligence resources; Wikipedia:Pangram
- Negative parallelism; Artificial intelligence content detection (mainspace articles)
- User:Guy Macon/AI Slop Detection; User:Athanelar/Chatbot transcript analyses
- External links on the primary page: tropes.fyi "AI Writing Pattern Directory", CanYouPasstheTuringTest.com

No URL returned a 404. No page was tried and dropped.

---

## Section checklist

Full heading outline of the primary page as scraped (oldid 1391451920). A tick means the heading is covered in this file.

- [x] Wikipedia:Signs of AI writing (intro) — in "Caveats and how to use the signs"
- [x] Caveats
  - [x] AI detection tools
  - [x] Your detection ability
- [x] Content (intro: regression to the mean)
  - [x] Undue emphasis on significance, legacy, and broader trends
    - [x] Claims that a topic has influenced discussions about related topics
  - [x] Undue emphasis on notability, attribution, and media coverage
    - [x] Undue emphasis on identification by primary or tertiary sources
    - [x] Undue emphasis on online presence
  - [x] Superficial analyses
  - [x] Vague expression of connection or association
  - [x] Vague attributions and overgeneralization of opinions
  - [x] Outline-like conclusions about challenges and future prospects
  - [x] "Awards and recognition" section
- [x] Language and grammar
  - [x] High density of "AI vocabulary" words
  - [x] Avoidance of basic copulatives ("is"/"are" phrases)
  - [x] Negative parallelisms
    - [x] Not just X, but also Y
    - [x] Not X, but Y
    - [x] Y rather than X
  - [x] Leads treating Wikipedia lists or broad article titles as proper nouns
  - [x] Rule of three
- [x] Style (six-item summary; detail from the Style subpage)
- [x] Communication intended for the user
  - [x] Collaborative communication
  - [x] Hedging disclaimers about source availability and recommended usage
    - [x] Mid-2026–present
    - [x] 2024–2025
    - [x] 2023–2024
  - [x] Phrasal templates and placeholder text
    - [x] Date placeholders
    - [x] URL placeholders
- [x] Markup irregularities (three-item summary; detail from the Markup subpage)
- [x] Citations
  - [x] Broken external links
  - [x] Invalid DOI and ISBNs
  - [x] DOIs that lead to unrelated articles
  - [x] Book citations without page numbers or URLs
  - [x] Incorrect or unconventional use of references
  - [x] utm_source=
    - [x] Links to searches (search links only; the trigger strings are listed under utm_source=)
  - [x] Named references declared in references section but unused in article body
- [x] Comment-specific indicators (seven-item list plus the customer-service paragraph; detail from the comments page)
- [x] Edit summaries
  - [x] General examples
  - [x] Canned assurance of adherence to Wikipedia policies and guidelines
  - [x] Specific mentions of "preserved" or "retained" information, "avoided" mistakes, and other procedural statements
  - [x] Overemphasis on presence/reliability of citations
  - [x] Overemphasis on parameter/template names and markup idiosyncracies
  - [x] Reference to AfC review
- [x] Miscellaneous
  - [x] Pronounced shift in writing style
  - [x] "Submission statements" in AfC drafts
  - [x] Pre-placed maintenance templates
  - [x] Canned user pages
  - [x] Permissions gaming
  - [x] Differences between LLMs
  - [x] Biases in content
- [x] Signs of human writing
  - [x] Age of text relative to ChatGPT launch
  - [x] Ability to explain one's own editorial choices
  - [x] Syntax
- [x] Ineffective indicators (all eight items)
- [x] Historical indicators
  - [x] Promotional and advertisement-like language (2023–2025)
  - [x] Statements about knowledge cutoffs (2022–2023)
  - [x] Section summaries
  - [x] Prompt refusal
  - [x] Overuse of em dashes (2022–September 2026)
  - [x] Abrupt cut offs
  - [x] Outdated access-date parameters
  - [x] Lexical diversity/elegant variation
- [x] See also — candidates listed under "Pages considered and not scraped"
- [x] Notes — seven footnotes. Folded in: (a) fiction tells are excluded from the guide; (e) the search-engine exception for `utm_source`. Not used elsewhere, recorded here: (b) the blurring effect is compared to AI images whose details are malformed on close inspection; (c) the echoing of guideline wording is compared to Claude's reasoning leaking into its replies; (d) a bug-tracker link; (f) a dataset of older GPT-3.5 edit summaries; (g) Grokipedia articles are extremely long
- [ ] References — not reproduced. The page cites 39 sources (academic studies and press); see the "References" section of the page at the revision above.
- [x] Further reading — one item: Sam Kriss, "Why Does A.I. Write Like … That?", The New York Times Magazine, 3 December 2025
- [x] External links — listed under "Pages considered and not scraped"
