---
name: translation
description: Use first whenever a translation or localization is asked for with an AI assistant, in any direction (Japanese to English, Chinese to Japanese, English to Japanese) - a novel chapter, an archive-style document, a short story, or the short lines of an app - or when the request says "翻訳", "訳して", "英語版", "ローカライズ", "一緒に翻訳", "translate this", "localize", "English version". Entry point for the translation-* skills. This is the director. It holds a whole way of working (who does what, how much per round, when the author sees it) and routes to the small translation-* skills, one per craft.
license: MIT
---

# Translation (director)

## Overview

Translation is a bundle of separate crafts, and this workflow treats it as such: read the source, fix terms, fix voices, draft once, write it as a native sentence, check it, then hand it over for the author's hand edits. This file routes. Each craft is its own skill.

The one idea: let the target reader feel what a native reader of the source felt (原文を読んでネイティブの人間が得た感情を、訳文の読者にも感じさせる). Translate the effect, not the meaning. The assistant's pull is toward the most ordinary phrasing in the target language (averaging, called 平均化 in Japanese). The skills exist to stop that pull.

"The author" throughout means the human who owns the translation and does the hand edits; "the assistant" is the AI.

How firm each rule is: `references/evidence.md`. How to run this on a given tool (delegating a pass to a helper agent, where skills live): `references/harnesses.md`. Before starting, read the project's own notes and rules on translation (policy, glossary, voice sheets, summaries); they come first.

## Who does what

| Step | Assistant | The author |
|---|---|---|
| Read, structure analysis, terms, voices, draft, screening | does it | answers questions that the policy has not settled |
| Literary judgment (voice, effect) | self-checks and reports weak spots | decides |
| Line edits | applies as new truth | marks lines, asks "why this word", or rewrites by hand |
| Upkeep of glossary, banned list, summaries | drafts the additions | approves or corrects |

This split is permanent, not a stopgap: mechanical layers go to the assistant and helper agents; voice and effect stay with the author. The assistant does not stand in for the author's literary judgment.

## Order of work

1. **Read the assets** (the project's translation policy, glossary, voice sheets, earlier chapter summaries). Use the skill `translation-terms` (also covers creating them when missing).
2. **Read the source.** Use the skill `translation-reading`.
3. **Fix the voices** of everyone speaking in this passage before any line is written. Use the skill `translation-voice`.
4. **Draft once.** Use the skill `translation-drafting`. While drafting, write each sentence as a native sentence of the target language. Use the skill `translation-prose`.
5. **Special material, if present.** Fixed-format or marked-up documents: translation-structured-docs. Short in-app lines: translation-ui-strings (it replaces steps 2 to 4 for that material, with its own order).
6. **Check.** Use the skill `translation-revision`. Nothing goes to the author without it.
7. **Hand over** the text and a short list of weak spots, in the author's own language.
8. **Author edits.** Apply as the new truth. If they question a line, use translation-review's answering mode.
9. **Feed the assets** (translation-terms): new terms, new banned phrases, new device pairs, a chapter summary.

## Which skill when

| Situation | Skill |
|---|---|
| A passage arrives, nothing translated yet | reading, then voice, then drafting |
| A new character appears, or a voice drifts | voice |
| The same word is translated two ways, or a new proper noun | terms |
| The draft reads like the source language in costume | prose |
| Marked-up file (HTML), archive-style frame, fixed headings | structured-docs |
| The author asks "why did you choose X" or marks a line | review (answering mode) |
| The author wants the assistant to look at someone else's translation | review (reviewing mode) |
| Whole draft done, before showing | revision |
| One line of an app, with slots and a length cap | ui-strings |

## Rules for every skill below

1. Speak with the author in the author's own language (the original use was Japanese; set it in the project's notes). Only the translated text is in the target language.
2. Re-read the source passage before discussing or revising a line. No work from memory or summary.
3. Do not decide creative questions the project's translation policy has not settled. Ask the author before going ahead on your own.
4. Do not ask about trivial matters. Decide provisionally and go on when a small difference does not serve the goal.
5. One version, with weak spots reported. A/B/C only for a line the author questions. Translate the whole passage in a single version first; the author adjusts it by hand. This replaced an earlier rule that required A/B/C every time.
6. Never fix the source. Keep a slip and report it.
7. The author edits output files by hand. Before regenerating from a working copy, merge their edits back first.

## Amount per round

About 1,500 to 3,000 characters of source for long fiction; do not cut where an ending or aftertaste runs on. For a novel, a whole chapter of 8,000 to 15,000 characters can be sent in one pass and reviewed after. When it matters, ask the author which they want.

## Not known yet

Back-translation checks, an explicit stance on domestication versus foreignization, and the app-line rules are not established in this workflow. Say so to the author when they come up; do not invent a rule. Questions for the author are listed in the sub-skills concerned.
