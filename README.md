# Translation skills for Claude

A set of ten Claude Code skills for translating and localizing with Claude: a director skill plus nine craft skills, one per stage of the work. The idea is to translate the effect, not the meaning, and to stop Claude from drifting to the most ordinary phrasing in the target language. The human author keeps literary judgment (voice, effect); Claude does the mechanical layers and reports its weak spots.

Directions covered: Japanese to English, Chinese to Japanese, English to Japanese (thin), plus short app strings.

## Install

Copy the skill folders into your Claude skills directory:

```
git clone <this repo> translation-skills
cp -R translation-skills/skills/* ~/.claude/skills/
```

Each skill is a folder with a `SKILL.md`. Claude picks them up by their `name` and `description`.

## The skills

The director:

- `translation` - entry point. Who does what, the order of work, which skill when, amount per round.

The craft skills:

- `translation-reading` - read the source and write out structure, devices, point of view, what is left unsaid, doubts and source slips.
- `translation-voice` - fix each speaker's voice in the target language before any line is written.
- `translation-terms` - keep the living files: glossary, refrains, banned list, form-effect list, summaries, notation.
- `translation-drafting` - produce one full draft, decide doubtful spots, report weak spots.
- `translation-prose` - make each sentence a native sentence; banned phrasing, form-effect pairs, per-direction notes.
- `translation-structured-docs` - fixed-format and marked-up documents: extract, inject, validate, registers.
- `translation-ui-strings` - short app lines with slots and length caps.
- `translation-revision` - layer-by-layer check, mechanical screen, speaker and one-read tests, whole-text pass.
- `translation-review` - answer the author's marks on a line, or review someone else's translation.

## How a round goes

1. Read the assets (policy, glossary, voice sheets, last summary).
2. Read the source and write the reading notes.
3. Fix the voices of everyone speaking.
4. Draft once, writing each sentence natively.
5. Handle special material (marked-up documents, app strings) with its own skill.
6. Check: screen, speaker test, one-read test, source comparison.
7. Hand over the text with a short list of weak spots.
8. The author edits by hand; Claude treats the edits as the new truth and answers questions about lines.
9. Feed the glossary, banned list, device pairs and chapter summary.

The skills assume the human author talks to Claude in Japanese; the translated text is in the target language. Adjust rule 1 in `skills/translation/SKILL.md` if you work in another language.

## 日本語

Claude と翻訳する時の道具です。監督役の `translation` と、工程ごとの八つの職人役からなります。効果を訳す、つまり原文を読んだ人が得た感情を訳文の読者にも感じさせる事を一つの考えにしています。読み、声、用語、下訳、文章、特殊な書式、アプリの短い文、見直し、査読の順で進めます。文学的な判断（声と効果）は書き手が持ち、機械的な層は Claude が受け持って、弱い所を報告します。`skills/` の中身を `~/.claude/skills/` に写せば使えます。ライセンスは MIT です。
