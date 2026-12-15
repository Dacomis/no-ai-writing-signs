# No AI writing signs eval

Use this after an edit, or before returning a detect report. Answer each check with pass, fail, or not applicable. If any check fails, fix the output before returning it. Each section is named for the section of `SKILL.md` that holds its rules, so a failed check points to its rule. The Detect report checks point to Two jobs in `SKILL.md` and to "Detect report" in `signs.md`.

For detect requests, run only the Reading the signs and Detect report sections.

## Reading the signs

1. Does the output avoid stating or implying who or what wrote the text, with no score, percentage, likelihood, or verdict, and no conclusion drawn from a date or from recognizing the text?
2. Is every finding or fix tied to a named rule and a quoted line, with none resting on a general impression that the prose is bland, formal, or polished?
3. Did every voiced line stay as written, with no finding and no fix, including each line you could not sort as generic or voiced?
4. Are the do-not-flag items left alone: correct grammar, formal style, mixed register, lone transition words, missing citations, curly quotes, one or two em dashes in a piece of 100 words or more, Markdown in a Markdown destination?
5. Is any disclosure of AI assistance still in the draft, and absent from the findings?
6. Did each fix deal with the claim under the wording, with no listed word swapped for a synonym?

## Editing principles

1. Does the edit preserve the writer's point without adding claims, examples, stats, quotes, sources, or opinions?
2. Does every rewritten sentence still say what the original said, with no apology, admission, or promise made more specific than the writer made it?
3. Where a sentence needed a specific that neither the draft nor the user supplied, was it cut or left as written, and listed under Needs from you, with no bracketed gap added to the draft?
4. Does it preserve the writer's distinctive vocabulary, cadence, bluntness, humor, uncertainty, digressions, and level of polish?
5. Does it leave strong human sentences, quotations, code, names, and titles alone instead of rewriting them for consistency or making every paragraph equally tidy?
6. Is the amount of cutting proportional to the actual signs, with no aggressive compression that strips out character?
7. Does the draft lead with what the reader needs while keeping personal setup that adds context, tension, or character?
8. Are points front-loaded where that improves clarity without forcing every unit into the same structure?
9. Do sentences earn their place, with concrete facts, protected details, and direct verbs where the draft supports them?
10. Does every generic sentence pass the portability test, or was it cut or made specific to this subject?
11. Does the draft use active voice with human subjects where possible?
12. Does it use "is," "has," and plain words where a heavier verb or a stiffer synonym stood?
13. Does the edit keep useful edge and preserve structure unless the structure was hurting the piece?
14. Are genuinely tangled sentences fixed while clear spoken cadence, fragments, and changes in pace remain intact?

## Words to cut

1. Are banned words removed, except in a literal or technical sense or inside quotations, code, names, and titles?
2. Are the overused-together words thinned where three or more sat within a few paragraphs, except in a literal or technical sense, with no listed word traded for another?
3. Are filler phrases and often-empty adverbs removed where they add nothing, and kept where they carry the writer's voice?

## Patterns to cut

These checks apply to generic prose. A voiced line passes as written.

1. Are binary contrasts, negative listings, rhetorical setups, and throat-clearing openers removed, except a contrast that answers a claim made in the draft or in the message it replies to?
2. Are faux-insight setups, colon reveals, superficial analysis, fake-strong verbs, synonym cycling, dramatic fragments, and robotic rhythm fixed?
3. Are importance puffery and weasel attribution replaced with plain facts and named sources, or flagged for the user when no fact or source exists?
4. Is interpretive metadiscourse removed, including lines that tell the reader what to notice, label a point important, or restate it with "in other words"?
5. Is vague association replaced with the stated relationship, and source narration with the fact and one citation, or flagged when the draft does not give them?
6. Are hedging disclaimers and the guesses that follow them cut, leaving what is known and any limit the writer checked?
7. Are reflexive triads, brochure prose, and stock-outline sections cut down to what the draft has facts for?
8. Are fake-profound kicker lines deleted instead of rewritten into better metaphors?
9. Are summary-recap endings cut so the piece ends on a concrete point, takeaway, or next action?
10. Is formatting slop removed: emoji headings, decorative bold, bold-label bullets, bullets that should be prose, headers over tiny sections, title case where sentence case is the norm, small tables for sentence content?
11. After each colon, is the next word lowercase unless it is a proper noun, a title, a quotation, or code?
12. Are em dashes within the rule: at most two in a piece of 100 words or more, none in a shorter piece, and none added by the edit?
13. Was a passage that broke from the register of the writer's own paragraphs rewritten in that register?

## Chatbot leftovers

1. Is all chat residue gone: chatbot greetings, offers of more help, notes to the author, pasted prompts?
2. Is every placeholder either filled from what the draft or the user supplied, or left visible and listed under Needs from you, with none filled by guesswork?
3. Are leaked citation markers and tracking parameters removed, with the affected sentences and links listed for the user to confirm?
4. Is Markdown syntax converted where the destination does not render it, and left alone where it does?

## References and links

1. Is every reference that failed a check, or could not be checked, listed under Needs from you or To verify?
2. Is every reference still in place and unchanged, apart from a stripped tracking parameter?

## Replies and change notes

1. In a reply, is each customer-service phrase or canned assurance replaced by a specific the draft or the user stated, or else cut or left as written and listed under Needs from you?
2. Does the reply answer the point the other person raised, using only what the draft or the user stated?
3. Does every change note, including What changed, name what changed instead of praising the result?

## Detect report

1. Does the report follow the layout: one or two sentences on density, Chatbot leftovers, Patterns, To verify, a close of one or two sentences, with empty groups omitted?
2. Does each finding give the quoted text, one rule name, and a short fix, in text order inside its group, with repeats counted?
3. Does every Patterns entry come from inside a cluster, with isolated patterns given no entry and no fix?
4. Are all vocabulary hits in one entry named Words to cut, and does To verify hold only citations and links?
5. Is the draft left unrewritten?
6. If nothing matched, is the reply only "No signs from this skill found. That says nothing about who wrote the text."?

## Final read

1. Does the draft avoid robotic symmetry, repeated sentence shapes, and stacked punchy fragments, apart from repetition the writer built on purpose?
2. Would the writer recognize the edited draft as their own voice?
3. Would the edited draft sound natural if read to a sharp colleague?
4. Does the final output include the full edited draft, a short **What changed** section, and **Needs from you** when anything was flagged?
5. If an unfilled placeholder or a reference that failed a check is still in the draft, does the reply say first that it is not ready to publish?
