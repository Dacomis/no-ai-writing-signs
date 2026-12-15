# Upstream analysis: petergyang/no-ai-slop

Survey of the upstream skill for whoever builds `no-ai-writing-signs`. Everything here was read from a clone of https://github.com/petergyang/no-ai-slop at commit `000650b156983f5159695b441477f4e63b25dc85`, not from memory. The clone is not included in this repository. Quoted text is verbatim. Numbering of patterns and principles is mine (upstream does not number them); the labels `P1`–`P18`, `E1`–`E17`, `W1`–`W3` exist only so other documents can refer to items.

## 1. Clone

| | |
|---|---|
| Repository | `petergyang/no-ai-slop` (GitHub), cloned with `--depth 1` |
| Commit | `000650b156983f5159695b441477f4e63b25dc85` |
| Commit date | 2026-09-01T21:19:00-07:00 |
| Author | Peter Yang |
| Subject | `Drop planning ritual and process self-check; add skill-folder agent metadata (#49)` |
| Cloned on | 2026-12-14 |
| Plugin version in manifest | 1.0.6 (`.codex-plugin/plugin.json`) |

Only one commit is present (shallow clone), so no history was examined.

### File inventory

| Path | Lines | Bytes | What it is for |
|---|---|---|---|
| `skills/no-ai-slop/SKILL.md` | 97 | 10,853 | The skill. 1,715 words. |
| `skills/no-ai-slop/eval.md` | 43 | 3,214 | Self-check checklist the skill runs on its own edit. 504 words. |
| `skills/no-ai-slop/agents/openai.yaml` | 4 | 235 | Codex/ChatGPT interface metadata (display name, short description, default prompt). |
| `agents/openai.yaml` | 4 | 235 | Byte-identical copy of the above at repo root. |
| `README.md` | 91 | 3,248 | Pitch, install, usage, top-10 pattern list, links. |
| `LICENSE` | 21 | 1,067 | MIT. |
| `.codex-plugin/plugin.json` | 41 | 1,937 | ChatGPT/Codex plugin manifest: name, version, descriptions, starter prompts, brand colour, logo. |
| `scripts/build_plugin.py` | 127 | 4,581 | Validates the manifest, copies SKILL.md, eval.md, logo, LICENSE, PRIVACY.md, TERMS.md into `dist/no-ai-slop/`, zips it, and checks the packaged files match the sources. Not run. |
| `.github/workflows/plugin.yml` | 47 | 1,309 | CI: runs the build script on PRs and pushes; on `v*` tags attaches the zip to a GitHub release. |
| `plugin-submission.md` | 30 | 1,746 | Notes for the ChatGPT plugin directory submission: positioning, starter prompts, 5 positive and 3 negative test cases in prose, release notes. |
| `PRIVACY.md`, `TERMS.md` | 9 each | 470 / 510 | Plugin-directory boilerplate. |
| `assets/no-ai-slop.png` | — | 233,704 | Logo. |
| `.gitignore` | 1 | 6 | `dist/` |

There are no scripts, hooks, or tool calls inside the skill itself. The skill is two Markdown files.

## 2. SKILL.md frontmatter (verbatim)

```yaml
---
name: no-ai-slop
description: Edit drafts into sharper, more human writing while preserving the writer's personal voice, or detect AI-slop patterns without rewriting. Use when the user wants a draft clearer, more direct, more opinionated, or less AI-sounding, or asks whether writing reads as AI.
---
```

Two keys only. No `license`, `version`, `allowed-tools`, `metadata`, or argument hints.

## 3. SKILL.md outline

| # | Heading | Words | Items | Purpose |
|---|---|---|---|---|
| 0 | `# No AI slop` | 32 | 1 paragraph | Role line and the governing constraint. Verbatim: "You are a sharp human editor. Preserve the user's point and personal voice while making the writing clearer and more alive. Remove AI patterns without turning distinctive writing into generic polished prose." |
| 1 | `## Two jobs` | 97 | 2 paragraphs | Defines the two modes (below). |
| 2 | `## What to ask for` | 50 | 3 one-line paragraphs | When to ask the user a question before working. |
| 3 | `## Editing principles` | 529 | 17 bullets | Positive rules for editing. Bold lead-in sentence, then 1–3 sentences. About a third of the file. |
| 4 | `## Words to cut` | 150 | 3 paragraphs | Three word/phrase lists with different strictness. |
| 5 | `## Patterns to cut` | 695 | 18 paragraphs | The named slop patterns. Bold name, quoted examples, instruction, often a before/after. About 40% of the file. |
| 6 | `## Workflow` | 91 | 6 numbered steps | Order of operations for both modes, including the eval.md self-check loop. |

### Modes

Upstream has exactly two modes in SKILL.md. Both are defined in `## Two jobs`, verbatim:

> **Edit (default).** The user shares a draft to fix. Make the minimum effective edit with the rules below and return the edited draft plus a What changed section.
>
> **Detect.** The user asks whether a piece is AI slop, or asks to audit, scan, or flag a draft without rewriting. Name each pattern from this skill that appears, quote the line, and give the fix in a few words. Do not rewrite, score the draft, or guess whether AI wrote it. AI detectors guess. Named patterns are evidence the user can check. Offer to edit the draft after.

| | Edit | Detect |
|---|---|---|
| Trigger | Default. User shares a draft to fix. | User asks whether a piece is AI slop, or asks to audit, scan, or flag without rewriting. The frontmatter adds "asks whether writing reads as AI". README's trigger phrase is `/no-ai-slop is this slop? (your writing)`. |
| Output | Full edited draft, then a short **What changed** section. | A findings report: for each pattern found, the pattern name, the quoted line, a fix "in a few words". Then an offer to edit. |
| Forbidden | Inventing claims, examples, stats, opinions. Flattening voice. | Rewriting, scoring the draft, guessing whether AI wrote it. |
| Self-check | Check the edit against `eval.md`, fix, re-check until all pass. | One eval line: names each pattern with a quoted line and short fix, "without rewriting, scoring, or claiming AI authorship". |
| Workflow steps used | 1, 2, 4, 5, 6 | 1, 2, 3 (then stop) |

A third use appears only in the README, not in SKILL.md: "Generate slop for fun" with the prompt `Draft an AI slop post about (topic)`. Nothing in the skill implements or mentions it. See weak spots.

The related negative test case in `plugin-submission.md`: "The user asks whether AI wrote a passage. Do not guess authorship; offer a pattern audit instead."

## 4. Patterns upstream covers

### 4.1 Word and phrase lists (`## Words to cut`)

Three lists, each with its own strictness. Reproduced in full.

**W1. Banned outright** (26 entries, no stated exceptions in SKILL.md):

delve, foster, leverage, utilize, facilitate, empower, streamline, robust, cutting-edge, paradigm shift, game changer, this is huge, this changes everything, tapestry, realm, beacon, multifaceted, meticulous, intricate, paramount, transformative, elevate, embark, supercharge, harness, ever-evolving.

**W2. Often-empty adverbs** (11 entries):

just, literally, honestly, simply, actually, truly, fundamentally, importantly, crucially, inherently, inevitably.

Rule, verbatim: "Cut them when they add nothing. Keep them when they carry emphasis, uncertainty, contrast, or the writer's natural spoken rhythm."

**W3. Often-empty phrases** (16 entries):

it's worth noting, it's important to note, at the end of the day, when it comes to, at its core, in today's world, in the age of, in the world of, the reality is, the truth is, in terms of, with regard to, in order to, going forward, in this article, let's dive in.

Rule, verbatim: "Cut them when they delay the point. Keep an occasional phrase when it is part of the writer's recognizable voice and the sentence still earns its place."

Words that appear in upstream only inside pattern examples, and are therefore **not** on any list: testament, pivotal, vital, solidifies, significance, underscoring/underscores, highlighting, reflecting, showcasing, serves as, hub, commitment, ultimately, overall, in conclusion, in other words. A Wikipedia vocabulary list that contains any of these is adding list coverage, not duplicating it.

### 4.2 Named patterns (`## Patterns to cut`)

Eighteen, in upstream order. Heading text is upstream's. Quoted examples are upstream's complete set for that pattern.

| # | Upstream heading | Gist | Upstream's trigger examples (complete) | Upstream's fix / before → after |
|---|---|---|---|---|
| P1 | Binary contrasts | Sets up X only to deny it in favour of Y. | "This is not X. It's Y." / "The question isn't X, it's Y." / "It's not just X but Y." | "State Y directly." "The question isn't the model. It's the eval." → "The eval matters more than the model." |
| P2 | Throat-clearing openers | Announces that a point is coming. | "Here's the thing," "Here's what I mean," "Let me be clear," "I'll be honest," "The uncomfortable truth is." | "Cut them and state the point." |
| P3 | Faux-insight setups | Claims everyone else misses what follows. | "This is the part most people skip," "What most people get wrong," "Here's what nobody tells you," "The part everyone misses." | "These flatter the writer as the lone expert. Cut the setup and make the claim stand on its own." "The part everyone misses: distribution is the real moat" → "Distribution is the moat." |
| P4 | Colon reveals | Noun phrase, colon, lowercase dramatic reveal. | "The detail that makes it work: a separate agent grades it." "The best part: it learns." | Rewrite as a plain sentence ("A separate agent does the grading, which is what makes it work"). "Use colons for lists, labels, and quotes, not fake drama. Prefer sentence case after a colon unless grammar, a proper noun, a title, or code requires otherwise." |
| P5 | Superficial analysis | Trailing `-ing` clause that pretends to explain meaning. | "highlighting," "underscoring," "reflecting," "showcasing." | "The launch adds file search, highlighting the team's commitment to better workflows" → "The launch adds file search, so users can find old drafts without leaving the editor." |
| P6 | Importance puffery | Asserts significance instead of stating the fact. | "Stands as a testament," "marks a pivotal moment," "plays a vital role," "solidifies its position," "underscores its significance." | "State the fact and let the reader judge whether it matters." "The launch marks a pivotal moment for the company" → "The launch is the company's first paid product." |
| P7 | Interpretive metadiscourse | Steps outside the subject to tell the reader what to notice, how much weight to give it, or how to read the prose. | "That last part matters more than it sounds," "The key point is," "As you can see," "This distinction matters," and redundant "In other words." | "If the point is clear, delete the aside. Otherwise, replace it with support or facts already in the content." |
| P8 | Weasel attribution | Claim attributed to an unnamed authority. | "Experts agree," "industry reports suggest," "many argue," "widely regarded as," "studies show." | "Name the source or cut the claim. If the user has no source, ask instead of inventing one." |
| P9 | Fake-strong verbs | Inflated verb where "is"/"has" is clearer. | "serves as" (only example) | "Prefer "is" and "has" when they are clearer." "The app serves as a centralized hub for sponsor management" → "The app tracks sponsors, drafts, due dates, and approvals in one place." |
| P10 | Synonym cycling | Rotating terms for one referent for style. | "The agent reviews the draft. The assistant scores the piece. The tool suggests fixes" | "If the clear word is right, repeat it." → "The agent reviews the draft, scores it, and suggests fixes." |
| P11 | Negative listing | Lists what a thing is not before saying what it is. | "Not a X. Not a Y. A Z." | "Just say Z." |
| P12 | Dramatic fragmentation | Fragments stacked for effect. | "X. And Y. And Z." or "That's it. That's the whole thing." | "Use complete sentences." |
| P13 | Robotic rhythm | Mechanical regularity. | (no quoted example) "repeated sentence shapes, identical paragraph structures, and stacked punchy fragments" | "Vary the shape only when it helps the point." |
| P14 | Rhetorical setups | Staged question or teaser before the point. | "What if I told you...", "Think about it:", "Plot twist:", and self-answered "Question? Answer." pairs. | "Drop them and make the point." |
| P15 | Fake-profound kickers | Final "deep" line: cute metaphor, aphorism, mic-drop. | (no quoted example in SKILL.md; README gives "The future isn't coming. It's already here.") | "Do not rewrite it into a better metaphor. Do not preserve the rhythm. Delete it, then end on the clearest concrete sentence already in the draft. If the ending needs more closure, add a plain takeaway or next action." |
| P16 | Summary-recap endings | Closing that restates the piece. | "In conclusion," "Ultimately," "Overall," or a final paragraph that restates the piece. | "The reader was just there. End on the last concrete point, takeaway, or next action instead." |
| P17 | Formatting slop | Decoration instead of structure. | "Emoji in headings, bold sprinkled mid-sentence for emphasis, bullet lists where two sentences of prose would read better, and headers over two-sentence sections." | "Format should follow the content, not decorate it." |
| P18 | Em dashes | Em dash as a default rhythm device. | (rule, no example) | "Do not use them as a default rhythm crutch. In short copy, use none. In longer drafts, 1-2 are fine if they clearly beat commas, periods, or parentheses. Remove clusters and decorative dashes." |

Count for the record: 18 named patterns + 3 word lists = 21, which is where the README's "20+ patterns" plausibly comes from. Upstream does not show the arithmetic.

### 4.3 Editing principles that also act as detection targets (`## Editing principles`)

Seventeen bullets. They are written as editing rules, but several name tells that a Wikipedia sign may overlap. The dedup-relevant ones are marked.

| # | Upstream lead-in | Gist | Dedup relevance |
|---|---|---|---|
| E1 | Preserve the writer's real voice. | Notice "vocabulary, cadence, bluntness, humor, uncertainty, digressions, and level of polish" first; keep what is personal. "Do not make every paragraph equally tidy or rewrite distinctive lines merely for consistency." | Rule, not a pattern. |
| E2 | Make the minimum effective edit. | "Fix AI patterns, errors, repetition, and unclear passages. Leave strong human sentences alone." | Rule. |
| E3 | Lead with the point when the setup adds nothing. | "Cut generic throat-clearing." Keep a personal aside, story, or admission when it creates "context, tension, or character". | Overlaps P2. |
| E4 | Front-load only when it improves clarity. | Conclusions early when helpful; do not force every unit into "point-detail-background". | Rule. |
| E5 | Keep the user's meaning. | "Don't invent claims, examples, stats, or opinions. If something is unclear, ask." | Rule. |
| E6 | Open it up, don't dumb it down. | Keep substance; strip "jargon, long sentences, abstract nouns, and tangled structure". | Tell: jargon, abstract nouns. |
| E7 | Use active voice. | "The team shipped it Tuesday" beats "the decision emerged." "Never let inanimate things do human verbs." | Tell: passive/agentless constructions, personified abstractions. |
| E8 | Make every sentence earn its place. | Cut empty qualifiers and throat-clearing. Keep "I think," "maybe," "to be honest" when they express real uncertainty, self-awareness, or spoken rhythm. | Tell: empty hedges. Overlaps W2, P2. |
| E9 | Untangle sentences without flattening the cadence. | Split what is genuinely hard to follow. Keep "longer spoken sentences, fragments, and changes in pace" when clear and characteristic. | Rule. In tension with P12. |
| E10 | Be concrete and specific. | "Abstraction is where writing goes to die." "The integration improved efficiency" → "The integration cut deploy time from 40 minutes to 4." | Tell: vague abstraction. |
| E11 | Use the portability test. | "If a sentence could move unchanged to another person, company, country, or product, it is probably filler. Cut it or replace it with a fact, example, mechanism, consequence, or judgment specific to this subject." | Tell: generic, interchangeable sentences. Likely overlaps Wikipedia's material on generic/promotional statements. |
| E12 | Always show, don't tell the reader what to think. | "Cut commentary that labels a point important, surprising, subtle, or obvious instead of demonstrating why." | Tell: editorialising labels. Overlaps P6, P7. |
| E13 | Protect the specific fact. | "The tool significantly improves engineering productivity" → "The tool cut review time from 30 minutes to 8." | Tell: specific detail smoothed into generic importance. Overlaps P6. |
| E14 | Make verbs do the work. | "Made a decision" → "decided." "Has the ability to" → "can." | Tell: nominalised verb phrases. |
| E15 | Know the job. | Know purpose and audience before structure or word choice. | Rule. |
| E16 | Preserve useful edge and character. | Keep "strong opinions, blunt language, humor, profanity, self-interruptions, and honest admissions". "Don't replace them with safer or more professional wording." | Rule. |
| E17 | Keep structure unless it's hurting the piece. | Preserve the writer's progression and detours. "If you reorganize, say why in the What changed section." | Rule. |

## 5. Rules that are not patterns

**Voice preservation.** The dominant constraint; stated in the opening line, E1, E2, E9, E16, E17, the keep-clauses on W2 and W3, and three eval checks. Named voice traits: vocabulary, cadence, bluntness, humor, uncertainty, digressions, level of polish. Things explicitly kept: strong human sentences; personal asides, stories, admissions; "I think," "maybe," "to be honest" when real; longer spoken sentences, fragments, changes of pace; strong opinions, blunt language, humor, profanity, self-interruptions; the writer's structure and detours.

**What it refuses to do.**
- Invent claims, examples, stats, opinions (E5), or sources (P8). Eval adds "quotes".
- Rewrite in detect mode, score the draft, or guess whether AI wrote it.
- Rewrite a fake-profound kicker into a better metaphor, or keep its rhythm (P15).
- Tidy every paragraph to the same level or rewrite distinctive lines for consistency.
- Replace edge with "safer or more professional wording".
- Reorganise without saying why.

**Questions it asks before working** (`## What to ask for`), verbatim:
- "If the user has not provided a draft, ask them to paste it."
- "If the audience or format is unclear, ask one question: Who is this for and where will it be published?"
- "If the goal is unclear, ask what the reader should think, feel, or do after reading it."

It also asks when it cannot identify the core point (Workflow step 2), when something is unclear (E5), and when a weasel-attributed claim has no source (P8).

**Output format.**
- Edit: "the full edited draft and a short **What changed** section". No further template: length, ordering, and bullet-versus-prose for What changed are unspecified.
- Detect: pattern name, quoted line, fix in a few words, then an offer to edit. No template, ordering, or grouping is specified.

**Process** (`## Workflow`), verbatim:

1. Read the full draft before editing.
2. Identify the core point and the voice traits to preserve: vocabulary, cadence, bluntness, humor, uncertainty, digressions. If you cannot identify the core point, ask the user.
3. For a detect request, return the findings report described in Two jobs and stop.
4. For an edit, make the minimum effective changes, then check the edited draft against `eval.md` yourself.
5. If any check fails, fix the draft and run the checks again.
6. Output the full edited draft and a short **What changed** section.

## 6. eval.md

It is not a set of test cases. There are no inputs, expected outputs, or fixtures. It is a self-check checklist of 26 yes/no questions the agent answers about its own edit, referenced from Workflow step 4.

Preamble, verbatim: "Use this after the rewrite. Answer each check with pass or fail. If any check fails, fix the draft before returning it." Then one line for detect: "For detect requests, make sure the response names each pattern found with a quoted line and a short fix, without rewriting the draft."

| Section | Checks | What they test |
|---|---|---|
| `## Editing principles` | 11 | Meaning preserved with nothing added; voice traits preserved; strong sentences left alone; cutting proportional to slop; lead with what the reader needs; front-loading without uniform structure; sentences earn their place (concrete facts, protected details, direct verbs "where the draft supports them"); portability test; active voice with human subjects "where possible"; edge and structure kept; tangled sentences fixed while cadence stays. |
| `## Words to cut` | 1 | "Are banned words, filler phrases, often-empty adverbs, and inflated claims removed unless quoted as examples?" |
| `## Patterns to cut` | 9 | Patterns bundled several to a check: (1) P1, P11, P14, P2; (2) P3, P4, P5, P9, P10, P12, P13; (3) P6, P8; (4) P7; (5) P15; (6) P16; (7) P17; (8) colon sentence case; (9) P18. All 18 patterns are covered. |
| `## Final read` | 5 | No robotic symmetry; writer would recognise their voice; sounds natural "if read to a sharp colleague"; output has full draft plus What changed; detect response names patterns with quotes and fixes "without rewriting, scoring, or claiming AI authorship". |

Each section restarts numbering at 1. Section headings mirror SKILL.md's so a check can be traced to its rule.

Actual test cases exist only as prose in `plugin-submission.md` (5 positive, 3 negative, one sentence each, no sample text).

## 7. README

**Promise.** Tagline, verbatim: "Remove 20+ patterns of AI slop from your writing without flattening your personal voice." The Problem section frames the failure as AI output that "all sounds the same" and AI editing that smooths away "the vocabulary, cadence, humor, and imperfections that make the writing sound like you."

**Install.** Two routes, verbatim:

```text
Install the /no-ai-slop skill globally from https://github.com/petergyang/no-ai-slop
```

(paste into "ChatGPT, Claude Code, Codex, or your favorite coding agent")

```sh
npx skills add petergyang/no-ai-slop --skill no-ai-slop --global --yes
```

The `npx skills` route depends on the `skills/<name>/SKILL.md` layout. It also says the skill "is also available as a plugin in ChatGPT."

**Usage.** Three headings: Edit your writing (`/no-ai-slop (your writing)`), Detect slop (`/no-ai-slop is this slop? (your writing)`; "quotes every slop pattern it found without guessing whether AI wrote the text"), Generate slop for fun (`Draft an AI slop post about (topic)`).

**Pattern list.** A numbered top 10 with one example each, under "No AI Slop checks for 20+ patterns, including:". The README's numbers 1–10 are not SKILL.md's order and two names differ:

| README # | README name | SKILL.md |
|---|---|---|
| 1 | Binary contrasts | P1 |
| 2 | Throat-clearing openers | P2 |
| 3 | Faux-insight setups | P3 |
| 4 | Colon reveals | P4 |
| 5 | Dramatic fragments | P12 "Dramatic fragmentation" |
| 6 | Superficial analysis | P5 |
| 7 | Importance puffery | P6 |
| 8 | Weasel attribution | P8 |
| 9 | Synonym cycling | P10 |
| 10 | Fake-profound endings | P15 "Fake-profound kickers" |

Followed by one line on fundamentals: lead with the point, active voice, untangle sentences, concrete over abstract.

**Rest.** A demo video link, a "What's inside" file list, a section promoting the author's site, YouTube channel and newsletter, and a License section whose whole body is "MIT". No credits or acknowledgements section; upstream cites no sources for its patterns.

## 8. License

- Type: MIT.
- Copyright line, verbatim: `Copyright (c) 2026 Peter Yang`
- Condition, verbatim: "The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software."

A derivative that reuses upstream's text or structure must therefore carry that copyright line and the full MIT permission notice. Keeping upstream's `LICENSE` text intact and adding the derivative's own copyright line alongside it satisfies this. MIT imposes no naming, attribution-in-README, or same-licence requirement; crediting upstream in the README is courtesy plus the mission's intent, not a licence term.

Not verified here, and outside this task: the licence terms of the Wikipedia pages (they are not MIT). Whether the derivative paraphrases or copies Wikipedia text decides whether those terms bite, and that needs checking by whoever handles the Wikipedia source.

## 9. Style a derivative should match

**Voice.** Second person, imperative, addressed to the agent. Opens with a role line. Short declarative sentences, occasional dry lines ("Abstraction is where writing goes to die." "The reader was just there." "AI detectors guess."). Tells the agent what to do and, once per rule, why. No hedging, no preamble, no closing summary.

**Shape of a pattern entry.** One paragraph: bold name ending in a period, 2–5 quoted examples, a one-line instruction, and usually one before/after joined by the word "becomes". Median entry is 34 words. The shortest is 13 (P11); the longest are P4 at 72 and P7 at 71, with P15 and P3 just under 60.

**Cut/keep pairing.** Almost every cut rule carries its own keep clause ("Cut them when they add nothing. Keep them when they carry emphasis..."). This is the mechanism by which the skill avoids over-editing, and it is what a derivative most needs to copy when adding stricter-sounding catalogue items.

**Formatting conventions.**
- Sentence-case headings ("Two jobs", "What to ask for", "Patterns to cut"). H1 is "No AI slop"; the product name "No AI Slop" is title case only in the README.
- One H1, six H2s, no H3s.
- Bulleted list for principles, plain paragraphs for patterns, a numbered list only for the workflow.
- No tables, code blocks, nested lists, emoji, links, or footnotes in SKILL.md.
- Zero em dashes in SKILL.md, eval.md, and README (checked by count). It follows its own P18.
- Straight quotes in SKILL.md and eval.md; curly quotes in the README.
- Examples are in double quotes; pattern templates use X/Y/Z placeholders.
- American spelling, serial comma.

**Length.** SKILL.md is 97 lines and 1,715 words; eval.md is 43 lines and 504 words. The whole skill is about 2,200 words across two files. This is the budget that "short enough for an agent to apply in one pass" is measured against.

**Domain of examples.** Tech, product, and creator writing: launches, agents, deploy time, sponsors, moats. Nothing encyclopaedic. Wikipedia's examples come from article prose, so they will read as a different register unless adapted.

**What upstream deliberately leaves out.**
- Any score, severity level, probability, or verdict on authorship.
- Any explanation of why language models produce these patterns, or mention of specific models.
- Citations or sources for the patterns.
- A "when not to use" section.
- Long worked examples or a sample of either mode's output.
- Scripts, tools, or regex; everything is judgement applied by the agent.
- Numbering of patterns.

## 10. Weak spots

Observations only.

**Contradictions and tensions**

1. **"Banned outright" has no exceptions in SKILL.md, but eval.md adds one** ("unless quoted as examples"), and nothing covers legitimate technical senses: a test harness, robust statistics, financial leverage, foster care, an authentication realm, elevated privileges. The absolute ban also sits awkwardly beside E16's instruction not to replace the writer's wording.
2. **E7 says "Never let inanimate things do human verbs", and upstream's own model rewrites do exactly that**: "The integration cut deploy time", "The tool cut review time", "The launch adds file search", "The app tracks sponsors".
3. **Model rewrites add facts the draft did not contain.** E10, E13, P5, P6, and P9 each show a vague sentence becoming a specific one with new numbers or details ("from 40 minutes to 4", "the company's first paid product"). E5 forbids inventing stats. Only eval check 7 ("where the draft supports them") and P8 ("ask instead of inventing") hint at the resolution. SKILL.md never says what to do when the draft has no specific to substitute: cut, flag, or ask.
4. **Fragments.** P12 says "Use complete sentences." E9 says keep fragments "when they are clear and characteristic of the writer." P13 bans "stacked punchy fragments". No tie-break is stated.
5. **P15 allows adding content** ("add a plain takeaway or next action") against E5's no-invention rule.
6. **"Sentence case after a colon" is ambiguous.** P4 describes the bad pattern as a "lowercase dramatic reveal", then says to prefer sentence case. eval.md capitalises after colons ("Is formatting slop removed: Emoji headings"), and SKILL.md does both ("ask one question: Who is this for" and "voice traits to preserve: vocabulary, cadence"). The rule appears to be "capitalise a full sentence after a colon", but it is never stated.
7. **Absolutes in a skill built on judgement**: "Always show, don't tell", "Never let inanimate things", "Banned outright", against a body of rules that otherwise say "when it helps".

**Vague or underspecified**

8. **Detect mode is three sentences.** Unspecified: report layout and ordering; whether W1–W3 hits and principle violations (passive voice, abstraction, portability failures) count as "each pattern from this skill"; what to say when nothing is found; how to handle a pattern that occurs many times; whether the `## What to ask for` questions apply.
9. **No guidance on weight of evidence.** Upstream refuses to guess authorship, which is sound, but says nothing about how many findings matter, that humans produce every one of these patterns, or that a lone hit means little. The mission's requirement to "avoid treating a single sign as proof" has no upstream text to build on beyond "AI detectors guess. Named patterns are evidence the user can check."
10. **No false-positive carve-outs for the patterns themselves.** P1 says "State Y directly" even when the draft is correcting a real misconception the reader holds. P16 flags "Ultimately" and "Overall" as words regardless of position. P8 flags "studies show" even where a citation follows.
11. **What changed** is "short" and otherwise undefined.
12. **P18 thresholds** ("short copy", "longer drafts") are undefined. Nothing is said about what replaces a removed em dash, or about en dashes, spaced hyphens, or curly quotes.
13. **Scope is unstated.** Nothing on quoted material from other people, code blocks, titles, non-English drafts, or registers where the "slop" conventions are the genre's norm (academic abstracts, legal text, reference writing).
14. **The eval loop has no bound** ("fix the draft and run the checks again").
15. **Workflow step 2 (identify voice traits) runs before the detect branch at step 3**, though detect mode does not use it.

**Overlap and redundancy**

16. Throat-clearing is covered three times (E3, E8, P2). Telling the reader what matters is covered three times (E12, P6, P7). Lead/front-load is two bullets (E3, E4). Concrete/specific is two bullets (E10, E13). Robotic rhythm is checked twice in eval.md (Patterns 2, Final read 1). A derivative that adds a catalogue on top inherits this padding unless it merges.
17. "this is huge" and "this changes everything" are phrases filed in the word list W1.

**SKILL.md, eval.md, and README disagree**

18. eval.md checks for "inflated claims" under Words to cut; SKILL.md has no such category there.
19. eval.md's P7 check uses terms SKILL.md never defines: "authorial metacommentary, reader guidance, emphasis markers, and redundant glossing".
20. eval.md opens with "Use this after the rewrite"; SKILL.md insists on a "minimum effective edit".
21. Three principles have no dedicated eval check: E6 (open it up), E12 (show, don't tell), E15 (know the job).
22. README promises "Generate slop for fun"; SKILL.md has no such mode, and the frontmatter description would not trigger on it.
23. README names differ from SKILL.md ("Dramatic fragments", "Fake-profound endings"), and its examples for P5 and P10 are different sentences. The README's example for fake-profound endings, "The future isn't coming. It's already here.", is structurally a P1 binary contrast.
24. "20+ patterns" is never enumerated; 18 named patterns plus 3 lists gives 21 only if lists count.

**Structural**

25. **The skill depends on a sibling file.** Workflow step 4 fails silently if `eval.md` is not installed alongside SKILL.md.
26. **SKILL.md's own layout is a bold lead-in list** ("**Binary contrasts.** ..."), the inline-header list style. P17 does not flag that style, so upstream is self-consistent. If the derivative adds a rule against bold inline headers from the Wikipedia catalogue while keeping upstream's layout, the skill will break its own rule; it needs a deliberate choice either way.
27. **P17 is narrow**: emoji only in headings, bold only mid-sentence, bullets, tiny sections. It says nothing about heading capitalisation, tables, horizontal rules, or chat-interface residue.
28. **Whole classes of tell are absent**, as far as upstream's text goes: residue of a chat exchange (greetings, offers of further help, disclaimers), leftover markup or placeholder text, fabricated or broken references, promotional and travel-brochure register, grouping in threes, and formulaic "challenges and outlook" sections. I list these from general knowledge of what such catalogues contain, not from reading the Wikipedia pages in this task; treat them as pointers to verify, not as a gap analysis.

## 11. Installed copy at `~/.claude/skills/no-ai-slop`

Read-only comparison with `diff -u`; nothing was modified. **It differs from upstream. It is an older version**, file mtimes 2026-08-05, about four weeks before the cloned commit.

| File | Upstream | Installed |
|---|---|---|
| SKILL.md | 97 lines, 1,715 words, 10,853 bytes | 93 lines, 1,563 words, 9,901 bytes |
| eval.md | 43 lines, 504 words, 3,214 bytes | 42 lines, 486 words, 3,077 bytes |
| `agents/openai.yaml` | present | absent |

Frontmatter is identical. Differences:

**SKILL.md — installed copy lacks three items upstream has:**
- E11 "Use the portability test."
- E12 "Always show, don't tell the reader what to think."
- P7 "Interpretive metadiscourse."

So the installed copy has 15 principles and 17 patterns against upstream's 17 and 18. Word lists W1–W3 are identical.

**SKILL.md — Workflow step 2 differs:**
- Upstream: "Identify the core point and the voice traits to preserve: vocabulary, cadence, bluntness, humor, uncertainty, digressions. If you cannot identify the core point, ask the user."
- Installed: "Identify the core point and 3-5 voice signals to preserve, such as vocabulary, cadence, bluntness, humor, uncertainty, or digressions. Keep this note internal. If you cannot identify the core point, ask the user."

**eval.md:**
- Installed lacks the portability-test check (upstream Editing principles 8) and the interpretive-metadiscourse check (upstream Patterns 4); later checks are renumbered.
- Installed has one extra Final read check that upstream dropped: "Was the edit checked directly against this file without requiring separate editor and evaluator agents?"

These match the cloned commit's subject line ("Drop planning ritual and process self-check"), which accounts for the Workflow step 2 wording and the removed Final read check. The three added rules arrived in some commit between the installed version and the clone; the shallow clone cannot say which.

Consequence for the build: base the derivative on the clone, not on the installed copy.

## 12. Not verified

- History before commit `000650b` (shallow clone).
- That the `npx skills add` command and the paste-to-agent install route work; neither was run.
- `scripts/build_plugin.py` was read, not executed.
- The demo video and external links in the README were not opened.
- Item 28 in weak spots, as noted there.
