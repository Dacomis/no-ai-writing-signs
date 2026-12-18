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

Four outcomes appear in the tables. "New rule" means upstream no-ai-slop had nothing for the sign and the skill adds a rule. "Merged" means the sign is folded into an upstream pattern or word list, which is kept and, in most rows, extended with Wikipedia's wording or caveats. "Operating rule" means the entry is guidance on how to use the signs, and the skill carries it as an instruction. "Not covered" means the skill has no rule for it, and the last column says why or what is missing.

Rule names refer to `skills/no-ai-writing-signs/SKILL.md`, and `eval.md` is the file beside it. A rule quotes a few of Wikipedia's phrases as examples, so a row can be covered while most of its phrases are not listed.

The sign tables have 142 rows: 46 new rule, 23 merged, 19 operating rule, 54 not covered. The caveats table at the end has 13 more: 8 operating rule and 5 not covered.

## Content

| # | Wikipedia sign | Outcome | Where handled, or why not covered |
|---|---|---|---|
| 1 | Undue emphasis on significance, legacy, and broader trends | merged | Upstream pattern, kept: Importance puffery. "Reflects a broader trend" is added. Interpretive metadiscourse catches "distinction matters because" through "This distinction matters." |
| 2 | Claims that a topic has influenced discussions about related topics | merged | Importance puffery ("has shaped conversations about"). |
| 3 | Undue emphasis on notability, attribution, and media coverage | new rule | Source narration, coverage phrases. |
| 4 | Undue emphasis on identification by primary or tertiary sources | new rule | Source narration, identification phrases. |
| 5 | Undue emphasis on online presence | new rule | Source narration, presence phrases. |
| 6 | Superficial analyses | merged | Upstream pattern, kept: Superficial analysis, with upstream's four `-ing` words. The longer Wikipedia list is not carried. |
| 7 | Vague expression of connection or association | new rule | Vague association. |
| 8 | Vague attributions and overgeneralization of opinions | merged | Upstream pattern, kept: Weasel attribution. "Critics," when one reviewer said it, is added. |
| 9 | Outline-like conclusions about challenges and future prospects | new rule | Stock outline. |
| 10 | "Awards and recognition" section | new rule | Stock outline. |

## Language and grammar

| # | Wikipedia sign | Outcome | Where handled, or why not covered |
|---|---|---|---|
| 11 | High density of "AI vocabulary" words | merged | Words to cut. The banned list is extended, and a second list is thinned only when three or more of its words appear within a few paragraphs. |
| 12 | Avoidance of basic copulatives ("is"/"are" phrases) | merged | Upstream pattern, kept: Fake-strong verbs. Also the principle Make verbs do the work. |
| 13 | Negative parallelisms | merged | Upstream pattern, kept: Binary contrasts. |
| 14 | Not just X, but also Y | merged | Binary contrasts. |
| 15 | Not X, but Y | merged | Binary contrasts and Negative listing. |
| 16 | Y rather than X | merged | Binary contrasts. The "treated as X rather than Y" form is under Hedging disclaimers. |
| 17 | Leads treating Wikipedia lists or broad article titles as proper nouns | not covered | No rule for an opening that defines its own title. |
| 18 | Rule of three | new rule | Reflexive triads. |

## Style

| # | Wikipedia sign | Outcome | Where handled, or why not covered |
|---|---|---|---|
| 19 | Title case in section headings | merged | Upstream pattern, kept: Formatting slop (title-case headings where the publication uses sentence case). |
| 20 | Overuse of boldface | merged | Formatting slop. |
| 21 | Inline-header vertical lists | merged | Formatting slop (bullets that open with a bold label and a colon). |
| 22 | Incorrect heading levels | not covered | No rule on heading levels. For headings, Formatting slop covers only emoji and title case. |
| 23 | Emoji at the start of headings or list entries | merged | Formatting slop. |
| 24 | Curly quotation marks and apostrophes | operating rule | Reading the signs lists curly quotes among the things that are no sign. |

## Communication intended for the user

| # | Wikipedia sign | Outcome | Where handled, or why not covered |
|---|---|---|---|
| 25 | Collaborative communication | new rule | Chat residue. |
| 26 | Hedging disclaimers about source availability and recommended usage | new rule | Hedging disclaimers. |
| 27 | Hedging disclaimers: mid-2026–present | new rule | Hedging disclaimers ("should be treated as X rather than Y"). |
| 28 | Hedging disclaimers: 2024–2025 | new rule | Hedging disclaimers ("while specific details are limited," then a guess). |
| 29 | Hedging disclaimers: 2023–2024 | merged | Words to cut already lists "it's important to note" among the often-empty phrases. The other phrases are not carried. |
| 30 | Phrasal templates and placeholder text | new rule | Unfilled placeholders. |
| 31 | Date placeholders | new rule | Unfilled placeholders. |
| 32 | URL placeholders | new rule | Unfilled placeholders. |

## Markup irregularities

| # | Wikipedia sign | Outcome | Where handled, or why not covered |
|---|---|---|---|
| 33 | Use of Markdown | new rule | Stray Markdown, generalised to Markdown syntax in any destination that does not render it. A pasted answer with no destination named keeps its Markdown. |
| 34 | Exposed internal data structure or citation markup | new rule | Leaked citation markers, which lists the strings. |
| 35 | Nonexistent categories and templates | not covered | Depends on Wikipedia's category and template system. Wikipedia gives no plain-prose counterpart. |

## Citations

| # | Wikipedia sign | Outcome | Where handled, or why not covered |
|---|---|---|---|
| 36 | Broken external links | not covered | The skill does not check references. Each one stays in place and unchanged. |
| 37 | Invalid DOI and ISBNs | not covered | The skill does not check references. Each one stays in place and unchanged. |
| 38 | DOIs that lead to unrelated articles | not covered | The skill does not check references. Each one stays in place and unchanged. |
| 39 | Book citations without page numbers or URLs | not covered | The skill does not check references. Each one stays in place and unchanged. |
| 40 | Incorrect or unconventional use of references | new rule | Leaked citation markers, for the stray return arrow alone. The rest of the sign is not covered, because the skill does not check references. |
| 41 | utm_source= | new rule | Tracking parameters. |
| 42 | Named references declared in references section but unused in article body | not covered | The skill does not check references. Each one stays in place and unchanged. |

## Comment-specific indicators

| # | Wikipedia sign | Outcome | Where handled, or why not covered |
|---|---|---|---|
| 43 | Misquoting policy and citing made-up shortcuts | not covered | The skill does not check whether a quoted rule or document says what the text claims. |
| 44 | Transcluding maintenance banners when mentioning them | not covered | Wiki template mechanics. |
| 45 | Long comments divided into titled sections | not covered | No rule for titled sections in a reply. Formatting slop keeps each heading that holds a fact, unless the user asks for prose or a message. |
| 46 | Downplaying their LLM use | new rule | Canned assurance: the vouch test strikes words of effort and intent. No phrase from this sign is listed. |
| 47 | Requesting input to learn exactly what needs improving | not covered | No rule for a reply that would fit any message. |
| 48 | Dismissing concerns about origin as speculation | not covered | No rule for a reply that sets a point aside. |
| 49 | Urging critics to focus on content instead | not covered | No rule for a reply that sets a point aside. |
| 50 | Clerk or customer-service tone | new rule | Customer-service voice. |

## Edit summaries

The skill has no rule for commit messages or changelogs. These signs shaped Canned assurance and the standard for the skill's own What changed section.

| # | Wikipedia sign | Outcome | Where handled, or why not covered |
|---|---|---|---|
| 51 | General examples | new rule | The job, for the skill's own What changed section alone: it names what changed. |
| 52 | Canned assurance of adherence to Wikipedia policies and guidelines | new rule | Canned assurance ("Ensuring compliance with the style guide"). |
| 53 | Specific mentions of "preserved" or "retained" information, "avoided" mistakes, and other procedural statements | not covered | No rule. In the skill's own What changed section, `eval.md` fails praise of the result. |
| 54 | Overemphasis on presence/reliability of citations | new rule | Canned assurance ("all claims are verified"). |
| 55 | Overemphasis on parameter/template names and markup idiosyncracies | not covered | No rule for an inventory of internal field names. |
| 56 | Reference to AfC review | not covered | No rule for a note that says reviewer feedback was addressed. |

## Miscellaneous

| # | Wikipedia sign | Outcome | Where handled, or why not covered |
|---|---|---|---|
| 57 | Pronounced shift in writing style | new rule | Style shift. The surrounding paragraphs, and other text by the writer that the user supplies, are the comparison. |
| 58 | "Submission statements" in AfC drafts | new rule | Canned assurance: a cover note telling the reviewer the piece qualifies. |
| 59 | Pre-placed maintenance templates | not covered | An artefact of Wikipedia's draft review templates. Wikipedia gives no prose counterpart. |
| 60 | Canned user pages | new rule | Stock outline (a profile built from "About Me" and "Let's Connect!"). |
| 61 | Permissions gaming | not covered | Account behaviour across many edits. Nothing in a single text shows it. |
| 62 | Differences between LLMs | operating rule | Reading the signs says to judge a sign by what it does to the sentence, never by one character or word. No rule changes by tool, and the leaked strings are listed without the tool's name. |
| 63 | Biases in content | not covered | Wikipedia gives no textual trigger, and bias cannot be checked from one draft. |

## Signs of human writing

| # | Wikipedia sign | Outcome | Where handled, or why not covered |
|---|---|---|---|
| 64 | Age of text relative to ChatGPT launch | not covered | The skill gives no verdict on who wrote a text, so a date changes nothing. A voiced line stays whatever the date. |
| 65 | Ability to explain one's own editorial choices | not covered | The skill gives no verdict on who wrote a text, so it has no use for the writer's explanation as evidence. |
| 66 | Syntax | operating rule | Rewrite targets, in two principles: Make verbs do the work ("wrote," "died," "was the first") and Make every sentence earn its place ("perhaps"). |

## Ineffective indicators

Wikipedia lists these without separate headings. All are carried in the list under Reading the signs that opens "None of these is a sign." "No sign" below points to that list.

| # | Wikipedia sign | Outcome | Where handled, or why not covered |
|---|---|---|---|
| 67 | Perfect grammar | operating rule | No sign: correct grammar, spelling, or formatting. |
| 68 | Mixed casual and formal registers | operating rule | No sign: a mix of casual and formal register. |
| 69 | "Bland" or "robotic" prose | operating rule | No sign: a general sense that prose is bland or robotic. |
| 70 | "Fancy," "academic," or "formal" prose | operating rule | No sign: formal, academic, or elaborate style. |
| 71 | Transition words in isolation | operating rule | No sign: transition words on their own. "Additionally" is on the list that counts only when three or more of its words appear together. |
| 72 | Unsourced content | operating rule | No sign: missing citations. |
| 73 | Bizarre wikitext | operating rule | No sign: random formatting glitches. |
| 74 | Correct wikitext | operating rule | No sign: correct formatting. |

## Historical indicators

| # | Wikipedia sign | Outcome | Where handled, or why not covered |
|---|---|---|---|
| 75 | Promotional and advertisement-like language | new rule | Brochure prose. "Vibrant," "nestled," "renowned," and "groundbreaking" are also in Words to cut. "Natural beauty," "exemplifies," and "featuring" are not listed. |
| 76 | Statements about knowledge cutoffs | new rule | Chat residue, as a line addressed to whoever wrote the prompt. No phrase about a cutoff or a last update is listed. |
| 77 | Section summaries | merged | Upstream pattern, kept: Summary-recap endings. "In summary" and section-closing restatements added. |
| 78 | Prompt refusal | new rule | Chat residue ("As an AI language model"). |
| 79 | Overuse of em dashes | merged | Upstream pattern, kept: Em dashes. One or two dashes in a piece of 100 words or more are among the things that are no sign. |
| 80 | Abrupt cut offs | new rule | Unfilled placeholders (text that stops mid-sentence). |
| 81 | Outdated access-date parameters | not covered | The skill does not check references. Each one stays in place and unchanged. |
| 82 | Lexical diversity/elegant variation | merged | Upstream pattern, kept: Synonym cycling. |

## Additions from related pages

Every sign listed on the related pages, including the ones that repeat a row above.

| # | Wikipedia sign | Source page | Outcome | Where handled, or why not covered |
|---|---|---|---|---|
| 83 | Title case | Signs of AI writing/Style | merged | Formatting slop. Same sign as row 19. |
| 84 | Overuse of boldface | Signs of AI writing/Style | merged | Formatting slop. Same sign as row 20. Bold on every repeated term is added. Bold on awards, employers, and job titles is not named. |
| 85 | Inline-header vertical lists | Signs of AI writing/Style | merged | Formatting slop. Same sign as row 21. The run-on form left by a plain-text paste is not covered. |
| 86 | Heading errors: title heading, skipping heading levels, overuse of level 1 headings | Signs of AI writing/Style | not covered | Same as row 22. |
| 87 | Heading errors: headings only containing other headings | Signs of AI writing/Style | not covered | Same as row 22. |
| 88 | Emoji as formatting | Signs of AI writing/Style | merged | Formatting slop. Same sign as row 23. |
| 89 | Unusual use of tables | Signs of AI writing/Style | not covered | No rule against a small table. Formatting slop keeps each table that holds a fact. |
| 90 | Curly quotation marks and apostrophes | Signs of AI writing/Style | operating rule | Same as row 24. |
| 91 | Misuse of asterisks | Signs of AI writing/Markup | new rule | Stray Markdown. Part of row 33. |
| 92 | Misuse of number signs | Signs of AI writing/Markup | new rule | Stray Markdown. Part of row 33. |
| 93 | Unusual link formatting | Signs of AI writing/Markup | new rule | Stray Markdown. |
| 94 | Thematic breaks between sections | Signs of AI writing/Markup | new rule | Stray Markdown (`---` rules). |
| 95 | Broken wikitext | Signs of AI writing/Markup | not covered | Wiki markup errors with no counterpart outside wikitext. |
| 96 | Leaked internal citation and formatting tokens, by tool | Signs of AI writing/Markup | new rule | Leaked citation markers, which lists the strings without the tool names. Detail for row 34. |
| 97 | Non-existent or out-of-place categories | Signs of AI writing/Markup | not covered | Same as row 35. |
| 98 | Non-existent templates | Signs of AI writing/Markup | not covered | Same as row 35. |
| 99 | Emphasis on quality, good faith and adherence to policy | Signs of AI use in comments | new rule | Customer-service voice and Canned assurance. |
| 100 | Formulaic declarations of intent | Signs of AI use in comments | new rule | Canned assurance: the vouch test strikes words of intent. A line that reads as a promise stays as worded. |
| 101 | Overjustification of suggestions | Signs of AI use in comments | new rule | Canned assurance: the vouch test strikes words of quality. No phrase from this sign is listed. |
| 102 | Heavy emphasis on neutrality, sourcing and verifiability | Signs of AI use in comments | new rule | Canned assurance ("all claims are verified"). |
| 103 | Denial of promotional intent | Signs of AI use in comments | new rule | Canned assurance: the vouch test strikes words of intent. The form is also a Binary contrast. |
| 104 | Frequent reminders of principles | Signs of AI use in comments | not covered | Restating the rules to the other party has no rule of its own. Its usual opener, "I understand the importance of," is caught under row 123. Citing Wikipedia shortcuts is not covered either (row 114). |
| 105 | Questionable assurance of human curation | Signs of AI use in comments | new rule | Canned assurance. Same sign as row 46. |
| 106 | Assertions of notability | Signs of AI use in comments | new rule | Canned assurance: a claim that the piece meets the bar. |
| 107 | Uncertainty about content issues, and requests for input | Signs of AI use in comments | not covered | Same as row 47. |
| 108 | Requests for third-party review | Signs of AI use in comments | not covered | No rule for a request for an outside reviewer. |
| 109 | Confusion over a stated reason | Signs of AI use in comments | not covered | No rule for a question that asks for a reason already given. |
| 110 | Dismissal of AI accusations as unfounded | Signs of AI use in comments | not covered | Same as row 48. |
| 111 | Requests to focus on content quality instead | Signs of AI use in comments | not covered | Same as row 49. |
| 112 | Misrepresentation of policy | Signs of AI use in comments | not covered | Same as row 43. |
| 113 | Edit request preambles | Signs of AI use in comments | not covered | No rule for a preamble that states the obvious. |
| 114 | Excessive use of shortcuts | Signs of AI use in comments | not covered | Wikipedia policy shortcuts. |
| 115 | "Spelling out" of core content policies | Signs of AI use in comments | not covered | Wikipedia policy names. |
| 116 | Letterlike salutations and valedictions | Signs of AI use in comments | new rule | Customer-service voice, for "I hope this message finds you well" alone. Other greetings and sign-offs have no rule. |
| 117 | "To clarify," | Signs of AI use in comments | not covered | The phrase is not listed. |
| 118 | Concrete as an adjective | Signs of AI use in comments | not covered | The phrase is not listed. |
| 119 | "I am happy to ..." | Signs of AI use in comments | not covered | The phrase is not listed. Chat residue covers an assistant's closing offer to do more, and an offer to the reader in the writer's own message stays. |
| 120 | A, particularly B | Signs of AI use in comments | not covered | No rule for the padded form. |
| 121 | "proposed biography" | Signs of AI use in comments | not covered | Wikipedia draft vocabulary. |
| 122 | "I respectfully request ..." | Signs of AI use in comments | not covered | The phrase is not listed. |
| 123 | "I understand the importance of ..." | Signs of AI use in comments | new rule | Customer-service voice. |
| 124 | Failed attempts to cite project pages | Signs of AI use in comments | not covered | A wikitext conversion bug. |
| 125 | Subject lines | Signs of AI use in comments | not covered | No rule for a "Subject:" line in a reply. |
| 126 | Division of text into titled sections | Signs of AI use in comments | not covered | Same as row 45. |
| 127 | Transclusion of maintenance banners | Signs of AI use in comments | not covered | Same as row 44. |
| 128 | Chat log disclosures | Signs of AI use in comments | new rule | Chat residue. `eval.md` names pasted prompts. The labels "You said:" and "ChatGPT said:" are not listed. |
| 129 | Canned unblock requests: generic language | Signs of AI use in comments | not covered | No rule for a request that could have come from anyone. |
| 130 | Canned unblock requests: half-hearted apologies | Signs of AI use in comments | operating rule | Customer-service voice and Take specifics only from the draft or the user: a stock apology stays as worded, and a vague one stays vague. |
| 131 | Canned reports | Signs of AI use in comments | merged | Formatting slop, for the bold and the title-case headings. The report layout has no rule of its own. |
| 132 | Sealioning and wikilawyering | Signs of AI use in comments | not covered | Conduct in a dispute, which an edit to one text cannot show. The page calls it a poor indicator alone. |
| 133 | "Claude (Anthropic)" disclosures | Signs of AI use in comments | operating rule | Reading the signs: a disclosure of AI assistance stays in the draft. |
| 134 | Rewrites that change meaning | Large language models | operating rule | Keep the writer's meaning: a smoother sentence that changes a fact is a failed edit. |
| 135 | A neutral tone is not neutral substance | Large language models | operating rule | Reading the signs: fix the substance first. |
| 136 | Real sources do not show human authorship, and may not support the claim | WikiProject AI Cleanup | operating rule | Missing citations and real ones are both among the things that are no sign. The skill does not check whether a source supports its sentence. |
| 137 | Markdown and emoji are not consistent indicators | WikiProject AI Cleanup | operating rule | Markdown in a Markdown destination is among the things that are no sign. Emoji in headings or bullets fall under Formatting slop. |
| 138 | One or more cliches do not show that text was pasted from a chatbot | Don't be quick to assume | operating rule | Reading the signs. |
| 139 | Volume: much text added to many pages in a short time | Don't be quick to assume | not covered | Needs an account's history. |
| 140 | Sudden typos after an accusation | Don't be quick to assume | not covered | Behaviour over time. |
| 141 | Blatant giveaways (`oaicite`, `utm_source=`) | Don't be quick to assume | new rule | Leaked citation markers and Tracking parameters. |
| 142 | Fiction tells such as stock character names | AI slop | not covered | The catalogue leaves fiction out and gives no list. |

The "AI catchphrases" page redirects to the primary page. The AI slop article defines terms and adds no writing signs beyond row 142.

## Caveats

Wikipedia's notes on using the catalogue, from the chart's "Caveats and how to use the signs" section.

| # | Caveat | Outcome | Where handled, or why not covered |
|---|---|---|---|
| C1 | Text with these signs is not always AI-generated, and people write the same patterns | operating rule | Reading the signs: the opening line, the rule that a sign is evidence to weigh, and the rule that a voiced line stays as written. |
| C2 | Strength comes from density and co-occurrence | operating rule | Reading the signs: one or two signs can be coincidence. The "Overused together" words are thinned only when three or more appear within a few paragraphs. No rule defines a cluster. |
| C3 | The signs point at the problem, and removing them alone only hides it | operating rule | Reading the signs: fix the substance first. Principle Take specifics only from the draft or the user. |
| C4 | Do not rely on AI-detection tools | not covered | The skill gives no score and runs no detector, and no rule mentions them. |
| C5 | Do not over-trust your own judgment | operating rule | Reading the signs: treat a line as voiced when you cannot tell. `eval.md` fails a fix that rests on a general impression. |
| C6 | Regression to the mean: specific facts become generic praise | operating rule | Upstream principles, kept: Be concrete and specific, Use the portability test. |
| C7 | Signs shift between model generations | operating rule | Reading the signs: judge a sign by what it does to the sentence. No rule changes by era, and the skill gives no dates. |
| C8 | Ask the writer before accusing | not covered | The skill accuses nobody and gives no verdict on who wrote a text. |
| C9 | Read word lists literally and keep literal senses | operating rule | Words to cut: the literal and technical carve-out, and "never trade one listed word for another." |
| C10 | The only unambiguous signs are leaked tokens | operating rule | Chatbot leftovers: each leaked string is evidence about its own line only, and the skill removes it. |
| C11 | Use a sign in its stated direction only | not covered | Wikipedia's example concerns account behaviour (row 61). |
| C12 | The catalogue fits informational writing and leaves out fiction | not covered | The README states it under "Limits." No rule tells the agent to treat fiction differently. |
| C13 | The catalogue is descriptive: it records observations and is no guide to how to write | not covered | The skill does the opposite on purpose and turns the observations into editing rules. Fixing the substance first, under Reading the signs, is its answer to the risk the caveat names. |
