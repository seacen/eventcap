# When something goes wrong

Relay `error.message` first: it says what happened and what the user can do, in their language. This page is what each case means for you.

## A language that won't connect

`eventcap status` shows each language's state; the others carry on regardless. `reconnecting` needs nothing. `failed` means EventCap stopped trying for that language; its `error` carries one of the codes below. Act on the code; stopping and starting again is the user's call.

**The backup connection.** Some networks block the regular connection to the translation service. When a language gets the service's answer but still can't connect, EventCap switches to a backup connection by itself, at most once per session, and keeps it until EventCap quits. Languages not yet live move to it at once; a live language stays where it is until it drops. Nothing needs doing; don't stop or restart for it. `status` shows `connection: backup`, and `eventcap session <id>` gives `backupFromMs`, when the switch happened. When you report how the languages are doing, say EventCap is on the backup connection.

## The caption screen isn't using the brand you expect

When the brand in use can't be used (a file missing, a setting refused, a file from a newer EventCap), the caption screen keeps drawing the last brand that worked, or the built-in one. `status` shows it in `brand.from` (`previous` or `built-in`) and `warnings` names the first problem. Run `brand check`, fix it with `brand set`, and check again.

## Error codes

| Code | What to do |
|---|---|
| `APP_NOT_RUNNING` | EventCap isn't open (`status`, `stop`), or it is open but didn't answer in time. After a time-out the command may still have taken effect: run `eventcap status` before trying again |
| `NO_KEY`, `MODEL_AUTH` | The user enters or fixes the key and workspace address in the window's Settings. `MODEL_AUTH` also covers a model not enabled on the Model Studio account and an overdue balance on it |
| `MODEL_RATE_LIMIT` | The service is limiting requests. During a session EventCap retries by itself; before one, wait and let the user decide when to start |
| `NETWORK` | The translation service can't be reached from this network. The user checks the connection or moves to another network |
| `MODEL_ERROR` | The service answered with another error (a rejected setting, a server error). During a session EventCap retries server errors by itself |
| `INPUT_FAILED` | The sound source didn't open or dropped out (no microphone access, an unplugged interface, the computer's sound unavailable, a file that can't be read). At start, nothing started; mid-session, the session has ended and the caption screen keeps the last sentence. `devices --test` shows whether the source works again; starting again needs the user's word |
| `DEVICE_NOT_FOUND`, `DISPLAY_NOT_FOUND` | List again with `devices` or `displays` and use an id from the list |
| `ALREADY_RUNNING` | A session is on (don't stop it to make room; ask the user), or a sound test is still running (wait for it to finish). The message says which |
| `NOT_RUNNING` | Nothing to stop |
| `INVALID_FILE` | A glossary, brand or imported file fails the checks; the message names the line or field and what may go there. Fix it through the commands. A file saved by a newer EventCap: the user updates EventCap. If the message is about `settings.json`, commands that read it refuse until it is fixed or deleted by hand, and the window opens with factory settings meanwhile; deleting it forgets the last settings, so tell the user and ask before touching it |
| `NOT_FOUND` | A term, session, file, template, brand or glossary you named doesn't exist, or the session to translate again kept no recording |
| `IO_ERROR` | A file or the data folder couldn't be read or written (permission, a full disk), or another process held the data folder for 10 seconds; try again shortly |
| `USAGE` | A wrong command or option: read `eventcap <command> --help`. Also too many languages, a one-language template with several, deleting what is in use, or `--data` with a command EventCap carries out |
| `INTERNAL` | EventCap itself went wrong; ask the user to send the whole output to EventCap's developers |
