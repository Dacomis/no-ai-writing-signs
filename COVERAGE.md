# Coverage of Wikipedia's catalogue

This table maps every sign in `research/wikipedia-signs.md` to the place where the skill handles it. The chart was taken from Wikipedia on 2026-12-14. Sign names are Wikipedia's headings, except rows 43 to 50, which are bullets on the page and carry the chart's names.

Source and licence: the "Wikipedia sign" and "Caveat" columns, and the words the last column quotes from the pages, are adapted from text by Wikipedia contributors. They are available under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The rest of this file is under the MIT licence of the [repository](https://github.com/Dacomis/no-ai-writing-signs). The pages:

- [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
- [Wikipedia:Signs of AI writing/Style](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Style)
- [Wikipedia:Signs of AI writing/Markup](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Markup)
- [Wikipedia:Signs of AI use in comments](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_use_in_comments)
- [Wikipedia:Don't be quick to assume that text is AI-generated](https://en.wikipedia.org/wiki/Wikipedia:Don%27t_be_quick_to_assume_that_text_is_AI-generated)
- [Wikipedia:Large language models](https://en.wikipedia.org/wiki/Wikipedia:Large_language_models)
- [Wikipedia:WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup)
- [AI slop](https://en.wikipedia.org/wiki/AI_slop)

Four outcomes appear in the tables. "New rule" means upstream no-ai-slop had nothing for the sign and the skill adds a rule. "Merged" means the sign is folded into an upstream pattern, which is kept and extended with Wikipedia's wording or caveats. "Operating rule" means the entry is guidance on how to use the signs, and the skill carries it as an instruction. "Dropped" means the skill leaves it out, and the last column gives the reason.

Rule names refer to `skills/no-ai-writing-signs/SKILL.md`. A rule marked "signs.md" has its detail, or all of its text, in `skills/no-ai-writing-signs/signs.md`.

The sign tables have 142 rows: 73 new rule, 31 merged, 19 operating rule, 19 dropped. The caveats table at the end has 13 more: 10 operating rule and 3 dropped.

## Content

| # | Wikipedia sign | Outcome | Where handled, or why dropped |
|---|---|---|---|
| 1 | Undue emphasis on significance, legacy, and broader trends | merged | Upstream pattern, kept: Importance puffery. Wikipedia's phrases are in signs.md, except "distinction matters because," which Interpretive metadiscourse catches ("This distinction matters"). |
| 2 | Claims that a topic has influenced discussions about related topics | merged | Importance puffery ("has shaped conversations about"). |
| 3 | Undue emphasis on notability, attribution, and media coverage | new rule | Source narration, coverage phrases. |
| 4 | Undue emphasis on identification by primary or tertiary sources | new rule | Source narration, identification phrases. |
| 5 | Undue emphasis on online presence | new rule | Source narration, presence phrases. |
| 6 | Superficial analyses | merged | Upstream pattern, kept: Superficial analysis. More `-ing` words added. |
| 7 | Vague expression of connection or association | new rule | Vague association. |
| 8 | Vague attributions and overgeneralization of opinions | merged | Upstream pattern, kept: Weasel attribution. Inflated source counts added. |
| 9 | Outline-like conclusions about challenges and future prospects | new rule | Stock outline. |
| 10 | "Awards and recognition" section | new rule | Stock outline. |

## Language and grammar

| # | Wikipedia sign | Outcome | Where handled, or why dropped |
|---|---|---|---|
| 11 | High density of "AI vocabulary" words | merged | Words to cut. The banned list is extended, a second list is thinned only when three or more of its words appear within a few paragraphs, and signs.md lists the words by period. |
| 12 | Avoidance of basic copulatives ("is"/"are" phrases) | merged | Upstream pattern, kept: Fake-strong verbs. Also the principle Make verbs do the work. |
| 13 | Negative parallelisms | merged | Upstream pattern, kept: Binary contrasts. |
| 14 | Not just X, but also Y | merged | Binary contrasts. |
| 15 | Not X, but Y | merged | Binary contrasts and Negative listing. |
| 16 | Y rather than X | merged | Binary contrasts. The "treated as X rather than Y" form is under Hedging disclaimers. |
| 17 | Leads treating Wikipedia lists or broad article titles as proper nouns | merged | Fake-strong verbs, signs.md, generalised to an opening that defines its own title. |
| 18 | Rule of three | new rule | Reflexive triads. |

## Style

| # | Wikipedia sign | Outcome | Where handled, or why dropped |
|---|---|---|---|
| 19 | Title case in section headings | merged | Upstream pattern, kept: Formatting slop. When the publication's style is unknown, signs.md has a detect report list title case only inside a cluster. |
| 20 | Overuse of boldface | merged | Formatting slop. |
| 21 | Inline-header vertical lists | merged | Formatting slop (bullets that open with a bold label and a colon). |
| 22 | Incorrect heading levels | merged | Formatting slop, signs.md: a heading that repeats the title, several top-level headings, a skipped level. |
| 23 | Emoji at the start of headings or list entries | merged | Formatting slop. |
| 24 | Curly quotation marks and apostrophes | operating rule | Reading the signs lists curly quotes under "Do not flag." signs.md has an edit make mixed curly and straight quotes match the destination, and keeps them out of a detect report. |

## Communication intended for the user

| # | Wikipedia sign | Outcome | Where handled, or why dropped |
|---|---|---|---|
| 25 | Collaborative communication | new rule | Chat residue. |
| 26 | Hedging disclaimers about source availability and recommended usage | new rule | Hedging disclaimers. |
| 27 | Hedging disclaimers: mid-2026–present | new rule | Hedging disclaimers ("should be treated as X rather than Y"). |
| 28 | Hedging disclaimers: 2024–2025 | new rule | Hedging disclaimers ("while specific details are limited," then a guess). |
| 29 | Hedging disclaimers: 2023–2024 | merged | Words to cut already lists "it's important to note." The other phrases are in signs.md under "Vocabulary by period," as lecture openers. |
| 30 | Phrasal templates and placeholder text | new rule | Unfilled placeholders. |
| 31 | Date placeholders | new rule | Unfilled placeholders. |
| 32 | URL placeholders | new rule | Unfilled placeholders. |

## Markup irregularities

| # | Wikipedia sign | Outcome | Where handled, or why dropped |
|---|---|---|---|
| 33 | Use of Markdown | new rule | Stray Markdown, generalised to Markdown syntax in any destination that does not render it. When the destination is unknown, signs.md has a detect report name the syntax in one sentence and give it no entry. |
| 34 | Exposed internal data structure or citation markup | new rule | Leaked citation markers. |
| 35 | Nonexistent categories and templates | dropped | Depends on Wikipedia's category and template system. Wikipedia gives no plain-prose counterpart. |

## Citations

| # | Wikipedia sign | Outcome | Where handled, or why dropped |
|---|---|---|---|
| 36 | Broken external links | new rule | Unverifiable references. |
| 37 | Invalid DOI and ISBNs | new rule | Unverifiable references. |
| 38 | DOIs that lead to unrelated articles | new rule | Unverifiable references. |
| 39 | Book citations without page numbers or URLs | new rule | Unverifiable references. |
| 40 | Incorrect or unconventional use of references | new rule | Leaked citation markers (the stray return arrow) and Unverifiable references, signs.md (sources generated from a counter). The wiki syntax for reusing a reference is dropped. |
| 41 | utm_source= | new rule | Tracking parameters. |
| 42 | Named references declared in references section but unused in article body | new rule | Unverifiable references, signs.md: a bibliography entry never cited in the text. |

## Comment-specific indicators

| # | Wikipedia sign | Outcome | Where handled, or why dropped |
|---|---|---|---|
| 43 | Misquoting policy and citing made-up shortcuts | new rule | Unverifiable references: a rule or document quoted for something it does not say. |
| 44 | Transcluding maintenance banners when mentioning them | dropped | Wiki template mechanics. |
| 45 | Long comments divided into titled sections | merged | Formatting slop, signs.md: titled sections in a reply. |
| 46 | Downplaying their LLM use | new rule | Canned assurance, signs.md ("reflects my own intent and understanding"). |
| 47 | Requesting input to learn exactly what needs improving | new rule | Unanchored replies. |
| 48 | Dismissing concerns about origin as speculation | new rule | Unanchored replies: a reply that sets a point aside without answering it. Phrases in signs.md. |
| 49 | Urging critics to focus on content instead | new rule | Unanchored replies: a reply that sets a point aside without answering it. Phrases in signs.md. |
| 50 | Clerk or customer-service tone | new rule | Customer-service voice. |

## Edit summaries

Generalised to commit messages, changelogs, and the skill's own What changed section.

| # | Wikipedia sign | Outcome | Where handled, or why dropped |
|---|---|---|---|
| 51 | General examples | new rule | Canned change notes. |
| 52 | Canned assurance of adherence to Wikipedia policies and guidelines | new rule | Canned assurance and Canned change notes. |
| 53 | Specific mentions of "preserved" or "retained" information, "avoided" mistakes, and other procedural statements | new rule | Canned change notes ("revised while preserving the original meaning"). |
| 54 | Overemphasis on presence/reliability of citations | new rule | Canned change notes and Canned assurance, signs.md. |
| 55 | Overemphasis on parameter/template names and markup idiosyncracies | new rule | Canned change notes, signs.md: an inventory of internal field names. |
| 56 | Reference to AfC review | new rule | Canned change notes, signs.md ("addressed reviewer feedback"). |

## Miscellaneous

| # | Wikipedia sign | Outcome | Where handled, or why dropped |
|---|---|---|---|
| 57 | Pronounced shift in writing style | new rule | Style shift. The other paragraphs of the draft count as comparison text. signs.md adds an example. |
| 58 | "Submission statements" in AfC drafts | new rule | Canned assurance: a cover note telling the reviewer the piece qualifies. |
| 59 | Pre-placed maintenance templates | dropped | An artefact of Wikipedia's draft review templates. Wikipedia gives no prose counterpart. |
| 60 | Canned user pages | new rule | Stock outline (a profile built from "About Me" and "Let's Connect!"). |
| 61 | Permissions gaming | dropped | Account behaviour across many edits. Nothing in a single text shows it. |
| 62 | Differences between LLMs | operating rule | Two instructions carry it. Reading the signs says to judge a sign by what it does to the sentence, never by one character or word. SKILL.md sends the agent to the per-tool notes in signs.md when the user asks in which tool a sign was common. No rule changes by tool. |
| 63 | Biases in content | dropped | Wikipedia gives no textual trigger, and bias cannot be checked from one draft. |

## Signs of human writing

| # | Wikipedia sign | Outcome | Where handled, or why dropped |
|---|---|---|---|
| 64 | Age of text relative to ChatGPT launch | dropped | Clearing a text by its date is a verdict on who wrote it, and the skill gives none in either direction. A voiced line stays whatever the date. |
| 65 | Ability to explain one's own editorial choices | operating rule | Reading the signs: an explanation or a source from the writer settles more than any sign. Open questions go under Needs from you. |
| 66 | Syntax | operating rule | Rewrite targets. Principles Make verbs do the work and Make every sentence earn its place, and signs.md, "What human writing looks like." |

## Ineffective indicators

Wikipedia lists these without separate headings. All are carried in the "Do not flag" list under Reading the signs.

| # | Wikipedia sign | Outcome | Where handled, or why dropped |
|---|---|---|---|
| 67 | Perfect grammar | operating rule | Do not flag: correct grammar, spelling, or formatting. |
| 68 | Mixed casual and formal registers | operating rule | Do not flag: a mix of casual and formal register. |
| 69 | "Bland" or "robotic" prose | operating rule | Do not flag: a general sense that prose is bland or robotic. |
| 70 | "Fancy," "academic," or "formal" prose | operating rule | Do not flag: formal, academic, or elaborate style. |
| 71 | Transition words in isolation | operating rule | Do not flag: transition words on their own. "Additionally" is on the list that counts only when three or more of its words appear together. |
| 72 | Unsourced content | operating rule | Do not flag: missing citations. |
| 73 | Bizarre wikitext | operating rule | Do not flag: random formatting glitches. |
| 74 | Correct wikitext | operating rule | Do not flag: correct formatting. |

## Historical indicators

| # | Wikipedia sign | Outcome | Where handled, or why dropped |
|---|---|---|---|
| 75 | Promotional and advertisement-like language | new rule | Brochure prose. Most of its words are also in Words to cut. "Breathtaking," "in the heart of," "natural beauty," "exemplifies," and "featuring" are under Brochure prose alone. |
| 76 | Statements about knowledge cutoffs | new rule | Chat residue, signs.md. |
| 77 | Section summaries | merged | Upstream pattern, kept: Summary-recap endings. "In summary" and section-closing restatements added. |
| 78 | Prompt refusal | new rule | Chat residue ("As an AI language model"). |
| 79 | Overuse of em dashes | merged | Upstream pattern, kept: Em dashes. One or two dashes in a piece of 100 words or more are on the "Do not flag" list. signs.md has the years. |
| 80 | Abrupt cut offs | new rule | Unfilled placeholders (text that stops mid-sentence). |
| 81 | Outdated access-date parameters | new rule | Unverifiable references, signs.md, marked weak. |
| 82 | Lexical diversity/elegant variation | merged | Upstream pattern, kept: Synonym cycling. |

## Additions from related pages

Every sign listed on the related pages, including the ones that repeat a row above.

| # | Wikipedia sign | Source page | Outcome | Where handled, or why dropped |
|---|---|---|---|---|
| 83 | Title case | Signs of AI writing/Style | merged | Formatting slop. Same sign as row 19. |
| 84 | Overuse of boldface | Signs of AI writing/Style | merged | Formatting slop. Same sign as row 20. signs.md adds bold on every instance of a term and on awards, employers, and job titles. |
| 85 | Inline-header vertical lists | Signs of AI writing/Style | merged | Formatting slop. Same sign as row 21. signs.md adds the run-on form left by a plain-text paste. |
| 86 | Heading errors: title heading, skipping heading levels, overuse of level 1 headings | Signs of AI writing/Style | merged | Formatting slop, signs.md. Same sign as row 22. |
| 87 | Heading errors: headings only containing other headings | Signs of AI writing/Style | merged | Formatting slop, signs.md. |
| 88 | Emoji as formatting | Signs of AI writing/Style | merged | Formatting slop. Same sign as row 23. |
| 89 | Unusual use of tables | Signs of AI writing/Style | merged | Formatting slop (a small table for what a sentence could say). |
| 90 | Curly quotation marks and apostrophes | Signs of AI writing/Style | operating rule | Same as row 24. |
| 91 | Misuse of asterisks | Signs of AI writing/Markup | new rule | Stray Markdown. Part of row 33. |
| 92 | Misuse of number signs | Signs of AI writing/Markup | new rule | Stray Markdown. Part of row 33. |
| 93 | Unusual link formatting | Signs of AI writing/Markup | new rule | Stray Markdown. |
| 94 | Thematic breaks between sections | Signs of AI writing/Markup | new rule | Stray Markdown. Also Formatting slop, signs.md (a rule between every section). |
| 95 | Broken wikitext | Signs of AI writing/Markup | dropped | Wiki markup errors with no counterpart outside wikitext. |
| 96 | Leaked internal citation and formatting tokens, by tool | Signs of AI writing/Markup | new rule | Leaked citation markers. The per-tool strings are in signs.md. Detail for row 34. |
| 97 | Non-existent or out-of-place categories | Signs of AI writing/Markup | dropped | Same as row 35. |
| 98 | Non-existent templates | Signs of AI writing/Markup | dropped | Same as row 35. |
| 99 | Emphasis on quality, good faith and adherence to policy | Signs of AI use in comments | new rule | Customer-service voice and Canned assurance. |
| 100 | Formulaic declarations of intent | Signs of AI use in comments | new rule | Customer-service voice, signs.md. |
| 101 | Overjustification of suggestions | Signs of AI use in comments | new rule | Canned assurance, signs.md. |
| 102 | Heavy emphasis on neutrality, sourcing and verifiability | Signs of AI use in comments | new rule | Canned assurance ("all claims are verified"). |
| 103 | Denial of promotional intent | Signs of AI use in comments | new rule | Canned assurance, signs.md. The form is also a Binary contrast. |
| 104 | Frequent reminders of principles | Signs of AI use in comments | dropped | Restating the rules to the other party has no rule of its own. Its usual opener, "I understand the importance of," is caught under row 123. Citing Wikipedia shortcuts is dropped with row 114. |
| 105 | Questionable assurance of human curation | Signs of AI use in comments | new rule | Canned assurance, signs.md. |
| 106 | Assertions of notability | Signs of AI use in comments | new rule | Canned assurance: a claim that the piece meets the bar. |
| 107 | Uncertainty about content issues, and requests for input | Signs of AI use in comments | new rule | Unanchored replies. Same sign as row 47. |
| 108 | Requests for third-party review | Signs of AI use in comments | new rule | Unanchored replies, signs.md. |
| 109 | Confusion over a stated reason | Signs of AI use in comments | new rule | Unanchored replies, signs.md. |
| 110 | Dismissal of AI accusations as unfounded | Signs of AI use in comments | new rule | Unanchored replies: a reply that sets a point aside. Same sign as row 48. |
| 111 | Requests to focus on content quality instead | Signs of AI use in comments | new rule | Unanchored replies: a reply that sets a point aside. Same sign as row 49. |
| 112 | Misrepresentation of policy | Signs of AI use in comments | new rule | Unverifiable references. Same sign as row 43. |
| 113 | Edit request preambles | Signs of AI use in comments | new rule | Canned assurance, signs.md: a preamble that states the obvious. |
| 114 | Excessive use of shortcuts | Signs of AI use in comments | dropped | Wikipedia policy shortcuts. |
| 115 | "Spelling out" of core content policies | Signs of AI use in comments | dropped | Wikipedia policy names. |
| 116 | Letterlike salutations and valedictions | Signs of AI use in comments | new rule | Customer-service voice. signs.md keeps the caveat that a greeting and a sign-off are normal in a letter. |
| 117 | "To clarify," | Signs of AI use in comments | new rule | Customer-service voice, signs.md. |
| 118 | Concrete as an adjective | Signs of AI use in comments | new rule | Unanchored replies, signs.md. |
| 119 | "I am happy to ..." | Signs of AI use in comments | new rule | Customer-service voice, signs.md. |
| 120 | A, particularly B | Signs of AI use in comments | new rule | Customer-service voice, signs.md. |
| 121 | "proposed biography" | Signs of AI use in comments | dropped | Wikipedia draft vocabulary. |
| 122 | "I respectfully request ..." | Signs of AI use in comments | new rule | Customer-service voice, signs.md. |
| 123 | "I understand the importance of ..." | Signs of AI use in comments | new rule | Customer-service voice. |
| 124 | Failed attempts to cite project pages | Signs of AI use in comments | dropped | A wikitext conversion bug. |
| 125 | Subject lines | Signs of AI use in comments | merged | Formatting slop, signs.md: a "Subject:" line in a reply. |
| 126 | Division of text into titled sections | Signs of AI use in comments | merged | Formatting slop, signs.md. Same sign as row 45. |
| 127 | Transclusion of maintenance banners | Signs of AI use in comments | dropped | Same as row 44. |
| 128 | Chat log disclosures | Signs of AI use in comments | new rule | Chat residue, signs.md ("You said:"). |
| 129 | Canned unblock requests: generic language | Signs of AI use in comments | new rule | Unanchored replies and Customer-service voice, signs.md. |
| 130 | Canned unblock requests: half-hearted apologies | Signs of AI use in comments | new rule | Customer-service voice, signs.md ("I apologize for any ... I may have caused"). In an edit of a reply, an apology in the draft stays as worded (State, in `replies.md`). |
| 131 | Canned reports | Signs of AI use in comments | merged | Formatting slop, signs.md. |
| 132 | Sealioning and wikilawyering | Signs of AI use in comments | dropped | Conduct in a dispute, which an edit to one text cannot show. The page calls it a poor indicator alone. |
| 133 | "Claude (Anthropic)" disclosures | Signs of AI use in comments | operating rule | Reading the signs: a disclosure of AI assistance stays in the draft and is no finding. |
| 134 | Rewrites that change meaning | Large language models | operating rule | Keep the writer's meaning: a smoother sentence that changes a fact is a failed edit. |
| 135 | A neutral tone is not neutral substance | Large language models | operating rule | Reading the signs: fix the substance first. |
| 136 | Real sources do not show human authorship, and may not support the claim | WikiProject AI Cleanup | operating rule | "Do not flag" lists missing citations and real ones. Unverifiable references, signs.md. |
| 137 | Markdown and emoji are not consistent indicators | WikiProject AI Cleanup | operating rule | "Do not flag" lists Markdown in a Markdown destination. signs.md carries the caveat under Stray Markdown. |
| 138 | One or more cliches do not show that text was pasted from a chatbot | Don't be quick to assume | operating rule | Reading the signs. |
| 139 | Volume: much text added to many pages in a short time | Don't be quick to assume | dropped | Needs an account's history. |
| 140 | Sudden typos after an accusation | Don't be quick to assume | dropped | Behaviour over time. |
| 141 | Blatant giveaways (`oaicite`, `utm_source=`) | Don't be quick to assume | new rule | Chatbot leftovers, the first group in a detect report. |
| 142 | Fiction tells such as stock character names | AI slop | dropped | The catalogue leaves fiction out and gives no list. |

The "AI catchphrases" page redirects to the primary page. The AI slop article defines terms and adds no writing signs beyond row 142.

## Caveats

Wikipedia's notes on using the catalogue, from the chart's "Caveats and how to use the signs" section.

| # | Caveat | Outcome | Where handled, or why dropped |
|---|---|---|---|
| C1 | Text with these signs is not always AI-generated, and people write the same patterns | operating rule | Reading the signs: the opening lines, the rule that a sign is evidence to weigh, and the rule that a voiced line is no finding. |
| C2 | Strength comes from density and co-occurrence | operating rule | Reading the signs defines a cluster as three or more different rules firing within a few paragraphs. A detect report states density before any entry and lists patterns only from inside a cluster. |
| C3 | The signs point at the problem, and removing them alone only hides it | operating rule | Reading the signs: fix the substance first. Principle Take specifics only from the draft or the user. |
| C4 | Do not rely on AI-detection tools | operating rule | Two jobs: no score, and "AI detectors guess." |
| C5 | Do not over-trust your own judgment | operating rule | Reading the signs: never state or imply who or what wrote a text. |
| C6 | Regression to the mean: specific facts become generic praise | operating rule | Upstream principles, kept: Be concrete and specific, Use the portability test. |
| C7 | Signs shift between model generations | operating rule | Two instructions carry it. Reading the signs says signs go out of date and tells the agent to judge a sign by what it does to the sentence. SKILL.md sends the agent to the years in signs.md, "When each sign was common," when the user asks when a sign was common. No rule changes by era. |
| C8 | Ask the writer before accusing | operating rule | Reading the signs. Needs from you. |
| C9 | Read word lists literally and keep literal senses | operating rule | Words to cut: the literal and technical carve-out, and "never trade one listed word for another." |
| C10 | The only unambiguous signs are leaked tokens | operating rule | Chatbot leftovers form their own group in a detect report, the first of the three groups, and are listed inside a cluster or outside one. Stray Markdown with the destination unknown is the exception (row 33). |
| C11 | Use a sign in its stated direction only | dropped | Wikipedia's example concerns account behaviour (row 61). |
| C12 | The catalogue fits informational writing and leaves out fiction | dropped | The README states it under "Limits." No rule tells the agent to treat fiction differently. |
| C13 | The catalogue is descriptive: it records observations and is no guide to how to write | dropped | The skill does the opposite on purpose and turns the observations into editing rules. Fixing the substance first, under Reading the signs, is its answer to the risk the caveat names. |
