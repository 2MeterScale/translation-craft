# translation-craft

Ten agent skills (SKILL.md format) for translating and localizing with an AI assistant: a director skill plus nine craft skills, one per stage of the work. The idea is to translate the effect, not the meaning, and to stop the assistant from drifting to the most ordinary phrasing in the target language. The human author keeps literary judgment (voice, effect); the assistant does the mechanical layers and reports its weak spots.

Directions covered: Japanese to English, Chinese to Japanese, English to Japanese (thin), plus short app strings.

## Install

Each skill is a folder with a `SKILL.md` (Agent Skills format: `name`, `description`, `license`). Copy or symlink the folders into the skills directory of your harness. Keep the real files in one place and link to them. Install all ten together: the skills refer to each other by name.

Tested in Claude Code. The other tools in this table read the same format; their paths were checked against each tool's docs, not run.

| Harness | Project | User |
|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex CLI | `.agents/skills/` | `~/.agents/skills/` |
| Gemini CLI | `.gemini/skills/` or `.agents/skills/` | `~/.gemini/skills/` or `~/.agents/skills/` |
| OpenCode, Goose | `.agents/skills/` (also `.claude/skills/`) | `~/.agents/skills/` |
| VS Code / Copilot | `.github/skills/` | `~/.copilot/skills/` |

Example: `git clone <this repo> translation-craft && ln -s "$PWD"/translation-craft/skills/* ~/.claude/skills/`. If your harness has no skills, add one line to its always-on file (AGENTS.md or equivalent): "for translation work, read `skills/translation/SKILL.md` first". Tool-by-tool differences: `skills/translation/references/harnesses.md`.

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
8. The author edits by hand; the assistant treats the edits as the new truth and answers questions about lines.
9. Feed the glossary, banned list, device pairs and chapter summary.

The skills assume the human author talks to the assistant in their own language (the original use was Japanese); the translated text is in the target language. Project facts (policy, glossary, voice sheets, tool paths) belong in the project, not in these skills.

## Questions and answers

**Who is it for?**
An author, or a translator, who owns a translation (a novel chapter, a short story, an archive-style document, or short app lines) and works on it with an AI assistant. The author keeps the literary judgment (voice, effect); the assistant does the mechanical layers and reports its weak spots.

**What do I need first, and what does it cost?**
A tool that reads SKILL.md. Tested in Claude Code; other tools in the table are format-supported (paths checked against their docs). The repository has no scripts or packages. No paid service besides the agent tool you already use. MIT-licensed. Directions covered: Japanese to English, Chinese to Japanese, English to Japanese (thin), plus short app strings. Project facts (policy, glossary, voice sheets) belong in your project; the skills can create them when missing.

**How is it different from nearby tools?**
deusyu/translate-book translates whole books (PDF, DOCX, EPUB) with parallel sub-agents and needs Calibre, Pandoc and Python 3.9+. translation-craft works in rounds on a passage with the author: it fixes each speaker's voice before drafting, keeps a glossary and a banned-phrase list, and applies the author's line edits as the new truth (an instruction to the assistant for that work; nothing is trained or learned). It does not convert book files.

**What does a session look like?**
You say "translate this chapter into English". The assistant reads the assets (policy, glossary, voice sheets), writes reading notes on structure and devices, fixes each speaker's voice, drafts once, runs a screen and a speaker test, and hands over the text with a short list of weak spots in your own language.

## License

MIT, see `LICENSE`.

## 日本語

AI と翻訳する時の道具です。監督役の `translation` と、工程ごとの八つの職人役からなります。効果を訳す、つまり原文を読んだ人が得た感情を訳文の読者にも感じさせる事を一つの考えにしています。読み、声、用語、下訳、文章、特殊な書式、アプリの短い文、見直し、査読の順で進めます。文学的な判断（声と効果）は書き手が持ち、機械的な層は AI が受け持って、弱い所を報告します。`skills/` の中身を、使う道具のスキルの置き場（上の表）に写すか、symlink で張れば使えます。ライセンスは MIT です。

### よくある質問

- **誰のため?** 小説の章、短編、記録文書の形式の文書、アプリの短い文などの翻訳を持つ書き手や訳者で、AI と一緒に訳す人。文学的な判断（声と効果）は書き手が持ち、AI は機械的な層を受け持って弱い所を報告します。
- **要る物、お金は?** スキルを読む道具。Claude Code で試しています。Install の表の他の道具は、形式は対応で、置き場は各道具の文書で確かめました（動かしてはいません）。スクリプトもパッケージもありません。使っているエージェント自体の料金のほかに、有料のサービスは出てきません。MIT ライセンス。日本語→英語、中国語→日本語、英語→日本語（薄い）、アプリの短い文を扱います。
- **似た物との違い:** deusyu/translate-book は本一冊（PDF、DOCX、EPUB）を並列のサブエージェントで訳し、Calibre と Pandoc が要ります。translation-craft は、書き手と一章ずつ進め、声を先に決め、用語集と禁止表を育て、手直しを新しい正として適用します（学習や訓練はしません）。本のファイル変換はしません。
- **例:** 「この章を英語に訳して」と頼むと、方針と用語集と声の表を読み、読みのメモを書き、声を決め、下訳を一通り作り、点検をして、弱い所の一覧と一緒に渡します。
