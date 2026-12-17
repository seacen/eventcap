# The glossary: from speaker materials to confirmed translations

## 1. What the model gets

Each caption language is its own connection. When a session starts, each connection gets that language's pairs from the glossary in use, English term → translation, proposed and confirmed alike, and nothing else: `type`, `note` and `source` never reach the model. They are for people (colleagues reading the review sheets, the organiser). So the term itself has to carry everything the model needs to recognise it, and a translation is used every time the term is heard, whatever the context.

Changes take effect at the next `start`; a running session keeps the copy it started with. The glossary's languages and the session's languages are independent: translations for a language not chosen sit unused, and a chosen language with no translations is captioned without terms.

Every measurement in this file was made on English talks, and terms are written in English. When a speaker talks in another language, how much the glossary helps hasn't been measured; tell the user so rather than promising the same result.

## 2. One glossary per event

Keep one glossary per event (`eventcap glossaries` lists them, which is in use, and how many terms each has). For a new event, `glossaries new <name>`, `--from <id>` to start from an earlier one; a company's own EventCap package may already include a starting glossary, which is the best base. A new glossary isn't used until `glossaries use <id>`, so you can prepare next week's event while this week's runs. Every `glossary` command works on the glossary in use unless you give `--glossary <id>`; when the user is preparing an event other than the one in use, pass it every time.

## 3. Choose the terms

Read the materials yourself; EventCap has no command that extracts terms. Speaker notes are often closest to what will be said aloud, so read them too, in slide order. Text inside pictures can't be read from the file; if much of a deck is pictures, say so rather than presenting a thin list as complete. Note where each term came from (file and slide) for its `source`.

The test for each candidate: would a capable translator who doesn't know this company get it wrong, or render it differently each time? Measured on real and synthetic talks, without a glossary the captions matched the intended form for 11% of people's names, 33% of internal terms, 50% of brands and 73% of acronyms; with one, 93–97% for all but acronyms (83%). Only a handful of terms were right in every language without help, so don't drop a brand because it looks well known.

- **People**: everyone the speakers will name, not just the speakers. A name in the glossary can be put on a person who isn't in it (a thank-you to someone unlisted came out as a listed name), so a complete list of names is safer than a partial one. Write the name the way it will be said; when unsure how a market writes it, propose your best guess and list it for the user to check.
- **Brands, products, business units, internal programmes and jargon**, including ordinary words with a company meaning (a programme called "Lighthouse").
- **Acronyms**: one row per acronym, the term written as the acronym, each language's translation being what that audience should see on screen (the expansion in their language, or the acronym itself where they say it that way). If speakers also say the full form, give it a row of its own with exactly the same translations. When an acronym and its expansion had different translations, the model mixed them up. Spacing the letters out (U S G) didn't help.
- **Words that are also ordinary English** (a brand called Morning, a term like turnover): the model can't tell the brand from the word, because it never sees the note. In testing so far ordinary uses weren't rendered as the brand, but on one sentence each. Include such a term when the talks use it, and tell the user it is one to watch.
- **Leave out** general business vocabulary (revenue, margin, quarter): translators get it right, and every row is one more line a busy colleague has to check in each country. Keep the terms of this event's talks; size is rarely the limit (a glossary of 100–200 terms takes 6–10% of what a language can carry, see §5), but colleagues' time is.

## 4. Propose translations and write them in

- Use the form the company or the market already uses: an official local name if there is one, otherwise the most common rendering. Where a market keeps the English, the translation is the term itself.
- `type`: `person`, `brand`, `internal`, `acronym` or `other`. `note`: one short line on what the term means, in a language every reviewer reads: the same note appears on every language's sheet, so with colleagues in several countries write it in English; when every sheet goes to readers of one language, that language. Leave out how the term was researched. `source`: file and slide.
- Propose for the languages the user asked about; offer the others rather than doing them unasked.
- Put the whole list into one `eventcap glossary add --json -` (see its `--help` for the shape). Terms that differ only in case, spacing or full-width letters count as the same term and update it. A proposal never replaces a confirmed translation (the answer lists those under `kept`); a translation marked confirmed in your input does replace one, so don't mark any confirmed unless the user told you who confirmed it. Then run `eventcap glossary check`.
- To change one translation: `glossary set`. It saves a proposal unless you add `--confirmed`, so changing a confirmed translation without `--confirmed` turns it back into a proposal; ask first. To correct how a term is spelled (a misspelt name, a brand written another way): `glossary rename <term> <new spelling>`, which keeps its translations, confirmations, type, note and source; removing it and adding it again would lose every confirmation. To drop a term: `glossary remove`.

Report to the user: how many terms, which ones you were unsure of, and the list itself (term → proposed translation) when it is short enough to read; the user often knows the speakers and spots mistakes before colleagues do.

## 5. Size

Each language's pairs have to fit in what one connection takes at once. `glossary check` says, per language, when they don't (`fits`: about how many do); it warns, it doesn't refuse. At `start`, a language that doesn't fit takes as many as fit, confirmed ones first and then in glossary order (new terms go at the end), the other languages take everything, and `status` shows that language's `leftOut`. Don't rely on the cut: quality dropped in tests close to the limit, and the cut doesn't know which terms matter. Trim terms this event's talks don't use instead. `check` also warns past 1000 terms a language, the service's own advice.

## 6. The Excel round trip with colleagues

**Export.** `eventcap glossary export --lang <codes|all> --out <folder>` writes one workbook, `glossary.xlsx`: an instruction sheet and one sheet per language, all in English, with a Reviewer cell at the top of each sheet. It suits a shared online copy (SharePoint) that colleagues fill in together. `--split` writes one file per language, `glossary-<lang>.xlsx`, with instructions in that language and English, for sending to each country separately; colleagues add their name to the file name when they send it back (`glossary-ko-Minji.xlsx`). Put the files where the user will find them and give the full path from the answer.

**What colleagues do**, so you can explain it: correct the Translation, choose Y under Confirm for every row they changed or checked, and write their name beside Reviewer (workbook). Only Translation, Confirm and Comment can be edited; rows can't be added, so a colleague who wants a new term writes it in a Comment.

**Read back.** Give every returned file to one `eventcap glossary import <file>…`: they are read as one import, which is how disagreements between them are found. If one file can't be read, nothing is written. Only rows marked Y are taken. Who confirmed a sheet comes from `--by`, else its Reviewer cell, else the name in the file name; `--by` applies to every sheet of every file given, so leave it out for a workbook several people filled. Check `sheets` in the answer: a sheet without `by` has no name; ask the user who filled it and import that file again with `--by <name>`, which records the name and leaves the translations as they are. If other sheets in that file do carry names, `--by` would overwrite them; set those few rows with `glossary set … --confirmed --by <name>` instead.

Tell the user, in this order:

1. **What changed** (`changes`): each term, old → new translation. `previousBy` means the replaced translation was confirmed: name both people when they differ, since the two may disagree. There is no undo; to put the old one back, `glossary set <term> --lang <code> --text <old> --confirmed --by <previousBy>` (it will carry today's date).
2. **How many were confirmed**, per sheet (`sheets[].confirmed`), including rows confirmed unchanged.
3. **Conflicts** (`conflicts`): the same term confirmed with different translations in two sheets of this import; neither was taken. Show each version and who gave it; the user decides, then `glossary set … --confirmed --by <name>` with the chosen one.
4. **What was not taken**: `unconfirmed` rows have a new translation but no Y (ask whether to check with the colleague); `rejected` rows by reason: `term-changed` (someone edited the Term column; name the glossary's term and what the sheet says now; if the sheet's spelling is the right one, `glossary rename` once the user agrees; that row's translation still isn't taken by importing the same file again, since the sheet remembers the old spelling, so put it in with `glossary set … --confirmed --by <name>`), `term-not-found` (removed since the export, or a row from an older sheet), `empty-translation`, `duplicate-row`, `no-term`. Put none of them in yourself unless the user says so.
5. **Comments**: every one, translated for the user when written in another language. Turn suggested new terms into proposals and ask before adding them.
6. **What is still open**: `glossary list --lang <code> --status proposed`, and `missing`.

Importing the same sheets again changes nothing. To keep returned sheets apart from the glossary in use, `--new <name>` saves them as a new glossary instead; to import into a glossary not in use, `--glossary <id>`.

**CSV glossaries.** `glossary import <file>.csv` reads an organiser's own table (`--help` gives the columns). Every filled cell counts as confirmed, so it can replace colleagues' confirmations; import a CSV only when its translations are agreed, and report `changes` with `previousBy`. Import a CSV on its own, never with review sheets. It must be UTF-8: in Excel, Save As → CSV UTF-8.

## 7. Carry a glossary to another computer

`eventcap glossaries export [<id>] --out <file.json>` saves the whole glossary: terms, types, notes, translations, who confirmed each and when. On the other computer, `glossaries import <file.json>` adds it as a new glossary, then `glossaries use <id>`. The Excel sheets carry only translations and confirmations, for merging colleagues' answers into an existing glossary; never use them to move a glossary.

## 8. Before the event

`eventcap glossary check` on the glossary in use: proposed and missing counts per language tell the organiser which countries haven't confirmed, and any language that doesn't fit shows here.
