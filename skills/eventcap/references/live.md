# Running an event: getting ready, live, rehearsals, afterwards

Listening starts and stops only on the user's word (SKILL.md rule 1). Everything in "Get ready" you may do yourself.

## 1. Get ready

- **Key**: `eventcap key status`. No key: the user enters it in the window's Settings. `verified` false means the service couldn't be reached when it was saved, so it hasn't been tried; it turns true once a language connects.
- **Sound**: `eventcap devices` lists the sound sources: at an event, usually the USB audio interface from the mixing desk; `system` is the sound playing on this computer (a remote speaker on a call, a video); a microphone works too. If the source the user named isn't listed, say so and show what is; don't pick another for them. `eventcap devices --test <id>` opens the source for a few seconds and reports how loud it was, without sending or saving anything, so try it before anyone talks about starting. `silent` true means no signal at all: access not allowed, the source muted, or nothing plugged in. It can't run while listening.
- **Caption screens**: brand, and each screen's display and template, see screen.md. `eventcap status` shows which brand and glossary are in use; name both to the user.
- **Glossary**: `eventcap glossary check` (glossary.md §8).
- **Next time**: what EventCap uses next is what was set last: the brand and glossary in use, the template last used on each display, the original on or off and the order (`screen`), and the sound source and languages of the last start or chosen in the window. There is no command that sets languages without starting, so for "tomorrow morning", give the user the exact `start` command with `--input` and `--langs`.
- Whether the translation itself works can only be seen by starting. Offer that, saying what it costs (every language is billed for as long as it runs), rather than doing it.

## 2. Start, watch, stop

- `eventcap start` (options in its `--help`): it returns once listening begins, with the session id. Each language then connects on its own: `eventcap status` shows each going from `waiting` or `connecting` to `live`. Tell the user when all are live, or which are not.
- `--record off` keeps no audio: the captions are still saved, but the session can't be translated again later. Recording stays on this computer.
- During the session, `reconnecting` is EventCap reconnecting by itself; the other languages carry on and the audience sees nothing. A long silence, such as a break, can make the service close a language; EventCap reconnects quietly and it doesn't count as a disconnection. `failed` means it stopped trying: read that language's `error.message` to the user (troubleshooting.md). A language with `leftOut` started without part of its glossary (glossary.md §5).
- If the user asks you to keep an eye on a session, check `status` now and then and speak up only when something changes that matters to them: a language failed, the backup connection, the sound source dropping out. During the event they have no time for routine updates.
- The audience's screen never shows errors or states; they appear only in the window and in `status`. Quitting EventCap while listening asks the user to stop first.
- `eventcap stop` when the user says so. It waits for the last sentence in each language; the caption screen keeps showing it.

## 3. Rehearsals

| The user wants… | Do | Costs |
|---|---|---|
| to see a past session's captions again, to judge the layout | `eventcap replay <id>` | nothing |
| to translate a past session's audio again, e.g. with today's glossary or other languages | `eventcap start --input session:<id> --langs …` | about what a live session of that length costs, per language |
| to run an audio or video file through as if it were live | `eventcap start --input file:<path> --langs …` | the same |

- "The last session" is the last in `eventcap sessions` (oldest first); check its time and languages and name it to the user. Translating again needs that session's recording; one recorded with `--record off` can't be.
- Translating again or playing a file makes a new session and stops by itself at the end; tell the user roughly how long it will run (the original's `durationMs`) and offer to report delay and cost when it ends. It doesn't change the remembered sound source, so the event's next plain `start` doesn't replay the rehearsal file.
- `replay` shows captions as they were: later glossary changes don't appear; to see their effect, translate again. A replay plays on every open screen; starting to listen or closing the last screen ends it.

## 4. Afterwards

- `eventcap session <id>`: length, each language's delay (`firstTextMs`: median, p90, max), disconnections, cost, and `problems`, the same list the window shows for the session. Cost is estimated at Model Studio's Beijing list prices; for a workspace in another region the Model Studio account's bill is the real figure, and `null` means there is no price. The glossary is sent as text once per connection; the price list doesn't say whether that text is billed, so don't tell the user the glossary is free. Before an event, the closest cost estimate is a past session's cost per language (`lanes.<lang>.cost`) scaled to the planned length and number of languages; say it is an estimate.
- `eventcap transcript <id> --out <folder>` writes the session as a transcript (Word by default; Markdown and PDF too), each source sentence followed by its translations. It contains what people said, names included (SKILL.md rule 4).
- `eventcap session remove <id>` deletes the session's recording and captions for good; do it only when the user asks, and say which session it is first.
