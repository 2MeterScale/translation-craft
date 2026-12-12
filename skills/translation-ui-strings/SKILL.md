---
name: translation-ui-strings
description: Use when extending an app's short Japanese lines into English (or another language) with the author - one-line speech of a fixed character with show-conditions, strength levels, slots like {きみ} {回数} {日数} and a length cap on screen. Covers deciding the character's voice in the target language first, translating each row by what the character would say, keeping slots intact through word-order, number, article and name changes, and fitting length. アプリの短い文言（スロット、文字数の上限つき）の翻訳とローカライズ。
license: MIT
---

# Translation: short app lines

## Overview

This applies the method of the other translation skills (read, fix the voice, draft, check) to a different shape of text. It is derived, not recorded: no app-line translation project backs it, so what follows takes the principles and says where they must be adapted. Parts marked "ask the author" are real open questions.

How these lines differ from fiction:

- Each row is an independent short line. There is no passage to carry rhythm.
- One fixed character speaks, with a personality.
- Each row has data: time of day it may appear, what it needs, strength, and slot marks.
- The line must fit a label on a screen.

Slots are placeholders the app fills at run time: {きみ} = "you" or the player's name, {回数} = a count of times, {日数} = a count of days.

The principle still applies: the target reader should feel what the source reader felt. Not a literal rendering: what would this character say in English?

## Order

1. **Check that the Japanese is final.** If the project marks lines as provisional placeholders, ask before translating; the author writes the real lines.
2. **Fix the character's English voice first** (translation-voice). Two lines on who the character is; first and second person (how the player is addressed); register (contractions, directness); signature words; banned words; how warmth or teasing shows in English; how strength levels show (a gentle nudge versus a firm one). Write 3 to 5 sample lines and show the author before translating rows.
3. **Read each row's data.** Time window, requirements, strength, slots, length cap. A line for morning and one for night cannot share a word like "tonight".
4. **Translate by the feeling and the job of the line** (a nudge, a question about the player's state, praise that names the effort). Do not translate the surface sentence. Use the translation-prose rules on plain words and short sentences. Keep the reasoning in one note per row when you break from the source.
5. **Slots.** Never alter the token ({きみ}, {回数}, {日数} stay as they are in the data format). Build the sentence so that it works for every value:
   - Word order may change; the token moves with the sentence, but does not split.
   - Numbers: avoid "{日数} day(s)". Reword so a count is a noun phrase that agrees ("{日数}-day streak"), or provide singular and plural rows if the data format allows. Say which you chose.
   - Articles: "a/an" before a slot is wrong half the time. Reword to avoid placing a slot after an article.
   - Names: a slot for the player's name may be empty, long or in another script. Test with a short name, a long name and an empty value.
   - Case and punctuation: a slot at the start of a sentence needs a sentence-case-safe value.
6. **Length.** Count characters (or measure in the app's font if known). If too long, rebuild the line rather than cutting words: drop a clause, change the verb. Keep a table of row id, Japanese length, English length, cap.
7. **Run the screen** (translation-revision) over the whole set for repeated openers and repeated words, and read all lines aloud as the one character.
8. **Hand over** a table in the data's own format, plus the weak-spot list.

## Questions to put to the author (not decidable from the method alone)

1. How is the player addressed in English: "you", a nickname, or by name? What does {きみ} map to?
2. Should the character be warmer, drier or more playful in English than in Japanese, and is the Japanese tone to be matched or re-made for English readers?
3. What is the length cap, how is it measured, and are singular and plural rows allowed?

## Failures and fixes

| Failure | Fix |
|---|---|
| Literal translation of the sentence | Ask what the character would say |
| Slot broken by word order, plural or article | Reword so the token works in every value |
| Cutting words to fit | Rebuild the line |
| Different voices from row to row | Voice sheet, sample lines, read-aloud test |
| Translating provisional lines | Ask whether the Japanese is final |

## Done when

Every row has its English, slots verified against short, long and empty values, length within the cap, the voice sheet and sample lines approved by the author, and open questions listed.
