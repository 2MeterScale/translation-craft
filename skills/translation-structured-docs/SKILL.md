---
name: translation-structured-docs
description: Use when translating documents with a fixed form or markup with the author - SCP-style records with standard headings and containment procedures, archive frames with file numbers, HTML where only the text may change, logs and memos with set registers. Covers what may and may not change, the extract, inject and validate pipeline, document-type registers, standard term lists, footnotes, and merging the author's hand edits. 書式付き文書・HTML・定型の記録文書の翻訳、抽出と差し戻しと検査。
license: MIT
---

# Translation: fixed-format and marked-up documents

## Overview

When a text has a required form, the form is part of the effect and is not touched. A long Chinese-to-Japanese serial project turned this into rules and small extract/inject/validate tools; community translation policies (for example the SCP-JP site's) set the same expectations (format must match the original; terms uniform; footnote for translator notes).

## Do

1. **Decide what is text and what is not.** Change only text nodes. Tags, attributes, ids, `data-*`, file ids, numbers, dates, cross-reference numbers, line breaks, indent, element count and order stay. A note in the source that asks for no change to elements is read as "do not break the structure", and the text is still translated.
2. **Labels versus codes.** Translate the label ("file number"), keep the code in its element.
3. **Titles with ruby or two layers.** The English layer stays; translate the other layer (or keep, if the author decided to keep part titles in kanji).
4. **Pipeline.** Extract text nodes to a two-column table (id, source). Translate in a second table (id, target). The table of translations is the source of truth. Inject into a copy of the source. Run the structure check: tag skeleton and protected content identical. Do not go to the next batch until it passes. Run a completeness check and a check for leftover source-language characters.
5. **The author edits the output by hand.** Before injecting again, diff the output against the table, pull their edits into the table, and only then regenerate. A deliberate change to the structure by the author is recorded as a known exception.
6. **Document-type registers.** Keep a table: institutional record (the standard style of the site, plain form, assertive), encyclopedia (plain form), a researcher's notes (hard plain form, ironic), a distressed memoir (plain form, feeling leaks, ellipses), letters from an authority (です・ます, cold politeness), logs (noun-endings, colon-separated, no feeling), news (announcer's です・ます), a raving stream (rough plain form, exclamation). Read this table for each file type.
7. **Standard terms of a shared universe** follow the site's official list. Record the source in the glossary. For example, the Japanese SCP community (SCP-JP) fixes 「[データ削除済]」 for the redaction mark and standard headings (項目番号, 特別収容プロトコル, 説明); use the site's official renderings.
8. **Line breaks between source paragraphs.** Keep one paragraph to one paragraph. Sentences may be split or merged inside a paragraph; a sentence that crosses elements is split at the same place.
9. **Notes.** Translator notes go in a footnote with a fixed label. Do not insert glosses in the body.

## Failures and fixes

| Failure | Fix |
|---|---|
| The structure check fails after a batch | Fix before going on; never edit tags to make it pass |
| A deliberate author change (added ruby) trips the check | Record it as a known exception |
| Regenerating over the author's hand edits | Diff first, merge, then inject |
| A label translated but its code also "translated" | Keep codes verbatim |
| A source slip corrected (duplicate number, misspelled name) | Keep it; consistency notes |

## Done when

Structure check passes, completeness and leftover-character checks are clean, the author's edits are merged in the table, and the register table has been applied to each document type present.
