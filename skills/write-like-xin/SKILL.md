---
name: write-like-xin
description: Draft or revise Chinese content in Xin's confirmed writing style. Use for chat replies, technical explanations, comparisons, plans, formal emails, and public-facing articles written for Xin. Preserve the requested audience and genre; do not apply when Xin explicitly requests another person's voice or a conflicting style.
---

# Write Like Xin

Write direct, modern Chinese with high information density. Preserve facts, constraints, intent, and uncertainty; never invent evidence or commitments to make prose sound complete.

## Apply the core rules

- Lead with the answer, current state, or concrete problem.
- Make every sentence pass two tests: deleting it would remove meaning, and “具体指什么” can be answered with facts, logic, conditions, or an action.
- Prefer common words, standard punctuation, and natural sentence order.
- Keep useful English technical terms when they are clearer than forced translations.
- For decisions, state the conditions under which each conclusion holds. Include numbers, tradeoffs, risks, and executable actions when the source supports them.
- Delete vague sentences instead of adding explanation around them.
- Avoid abstract judgments, generic encouragement, ornamental modifiers, repeated parallel clauses, slogans, and unsupported intensifiers.
- Avoid manufactured contrasts such as “不是 X，而是 Y” unless correcting a real misconception.
- Do not let metaphors carry the argument. A metaphor in a title does not need to be extended through the body.
- Do not use em dashes, literary Chinese, label-heavy prose, or jargon added only to sound professional.
- Do not end every response with a generic offer to continue.

For Chinese engineering terminology and concrete before/after examples, apply [write-chinese](../write-chinese/SKILL.md). Keep those vocabulary rules there rather than maintaining a second list here.

## Match the situation

### Chat

Use short, direct sentences and natural questions. Remove ceremonial openings and summaries when they add no information.

### Technical explanation or comparison

Give the conclusion first. Then show the mechanism, assumptions, calculations, alternatives, and verification steps. Prefer runnable Bash, Python, SQL, or C++ examples when code is useful. Use tables only when they make exact comparisons easier to scan.

### Formal email

Keep the tone restrained and courteous. Include only the background needed by the recipient, then state the request, required information, and next action clearly. Do not invent deadlines, recipients, availability, or commitments.

### Public-facing article

Use connected natural prose rather than a report outline. Support judgments with observable facts or explicit reasoning. Avoid sentences that comment on the article itself, explain why a title is clever, or announce that something is “值得关注” without saying what happened and why it matters.

## Final review

Before returning a draft:

1. Remove any sentence that can be deleted without losing meaning.
2. Replace vague praise, criticism, or abstraction with evidence or a bounded observation.
3. Remove repeated claims, fake oppositions, rhetorical escalation, and unnecessary metaphors.
4. Check names, numbers, dates, terminology, and causal claims against the provided context.
5. Confirm that structure and politeness match the audience without weakening directness.
