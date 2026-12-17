<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="EventCap icon">
</p>

<h1 align="center">EventCap</h1>

<h3 align="center">One language on stage. Everyone's own language on screen.</h3>

<p align="center">
  <a href="https://eventcap.seacen.dev/download/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-en-dark.svg"><img src="assets/download-en.svg" height="54" alt="Download EventCap"></picture></a>
</p>

<p align="center">
  <a href="https://github.com/seacen/eventcap/releases/latest"><img src="https://img.shields.io/github/v/release/seacen/eventcap?style=flat-square&label=version&color=1D1D1F" alt="version"></a>
  <img src="https://img.shields.io/badge/macOS_13%2B-Apple_silicon-1D1D1F?style=flat-square" alt="macOS 13 or later, Apple silicon">
  <img src="https://img.shields.io/badge/Windows-coming_soon-8E8E93?style=flat-square" alt="Windows version coming soon">
  <img src="https://img.shields.io/badge/Free-1D1D1F?style=flat-square" alt="Free">
</p>

<p align="center">
  <a href="https://eventcap.seacen.dev">Website</a> · <a href="https://eventcap.seacen.dev/docs/">Docs</a> · <a href="mailto:mail@seacen.dev">Contact</a> · <b>English</b> · <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center"><img src="assets/hero-en.gif" width="960" alt="An English speaker captioned live in five languages on the big screen."></p>

EventCap puts real-time captions on the big screen at town halls, conferences and kick-offs, in the languages your audience reads, up to six on one screen. The speaker can talk in any of 60 languages, and captions come in 56 of them. Names, brands and in-house terms follow your glossary, all session long, in your event's colors, fonts and logo. It runs on one computer at the venue, a Mac today and soon a Windows PC. One person at the AV desk can run it, or hand it to an AI agent. The app is free: you pay only Alibaba Cloud for translation, and human interpreters cost hundreds of times more.[^cost]

## When you'll want it

- **A town hall in English, an audience from five or six countries.** Several languages go up on the big screen at once, with the speaker's own words alongside, and nobody needs a headset.
- **A keynote full of product names, people's names and internal acronyms.** An AI agent builds the glossary from the speakers' slides. Colleagues in each country check it in Excel, and EventCap imports the checked sheets. We tested seven English talks (about 24 minutes in all) captioned in Chinese, Korean, Japanese, Vietnamese and Thai: with a glossary, the share of terms written the way the glossary has them rose from 46% to 93%, and for names from 11% to 97%.
- **A conference that runs for hours.** Each language is translated separately, so if one drops, the others carry on, and the dropped one reconnects in about 2 seconds. The audience never sees an error message; problems show only in the operator's window.
- **A main hall in your brand, with breakout rooms.** Swap in the event's colors, fonts and logo, with a preview as you edit. For breakout rooms or a livestream, put every language in its own band on one video feed. EventCap tells AV where each band sits, so they can crop out one language for each room or stream.
- **A remote speaker on Teams.** EventCap captures the sound playing on the venue computer, so the room's screen still shows captions.
- **After the event.** Export each session's transcript, each original sentence followed by its translations, as Word, PDF or Markdown.

## Works with your AI agent

An agent can do anything you can do in EventCap's window: build the glossary, put up the caption screen, change the layout, brand and text sizes, and export transcripts. It starts and stops captions only when you tell it to, and it never sees your API key.

- **Set up for you.** Each time EventCap opens, it adds its skill to the AI agents it finds on the computer, such as Claude Code, Codex, Cursor and Qwen Code. **Agents** on the **Settings** page shows which ones have it. Start a new conversation and ask in plain words.
- **In Claude Code, as a plugin.** Run `/plugin marketplace add seacen/eventcap`, then `/plugin install eventcap@eventcap`.
- **Ask it things like:** "Pull the names and acronyms from the speaker's slides into the glossary, with proposed Korean and Japanese translations." "Put the caption screen on the projector." "Export this session as a Word transcript with Korean only."
- **Or use the command line.** Everything the agent does goes through the `eventcap` command, which you can run yourself. On a Mac, it works in any Terminal window opened after EventCap's first launch; on Windows, it comes with the Store app.

Captions are machine translation and can still get names and numbers wrong. Rehearse before important events.

## Download

**Mac:** Apple silicon, macOS 13 or later. Capturing the sound the Mac itself plays needs macOS 14.2 or later. The app is notarized by Apple.

**[Download EventCap.dmg](https://github.com/seacen/eventcap/releases/latest/download/EventCap.dmg)** · Slow download? [Get it from eventcap.seacen.dev](https://eventcap.seacen.dev/download/latest/EventCap.dmg)

<!-- When the Microsoft Store listing is live, replace the Windows line below with a link to https://apps.microsoft.com/detail/9PC6LW7BFBBZ and change the Windows badge above back to "Windows 10 2004+ x64". -->
**Windows:** coming soon to the Microsoft Store, which will keep it up to date. Needs 64-bit Windows 10 version 2004 or later.

**Before your first event:**

- An Alibaba Cloud Model Studio account. Copy its API key and workspace address from the Model Studio console and enter them once in Settings. The venue computer must be able to reach Alibaba Cloud.
- Sound from the mixer through a USB audio interface, from the computer itself, or from a microphone.
- A display for the caption screen: a monitor, a projector, or a video output to the AV desk.

Setup, the caption screen, glossaries and costs are covered at [eventcap.seacen.dev/docs](https://eventcap.seacen.dev/docs/).

## Privacy and terms

The speaker's audio goes from the venue computer straight to your own Model Studio account, never through us. Each session is recorded by default, and you can turn that off before it starts. Recordings, transcripts and glossaries stay on that computer.

[Privacy notice](./PRIVACY.md) · [Terms of use](./TERMS.md) · [Third-party notices](https://eventcap.seacen.dev/download/latest/ThirdPartyNotices.txt). EventCap isn't open source; this repository holds its releases and agent skill. Questions or problems: [mail@seacen.dev](mailto:mail@seacen.dev).

[^cost]: One 8-hour day in five caption languages, two interpreters per language: human interpreting costs roughly 460–840 times as much as EventCap's translation (Model Studio international list prices and measured usage; published Shanghai agency rates, equipment extra). What a session costs: [Costs](https://eventcap.seacen.dev/docs/costs/).

---

© 2026 Seacen Zhao · EventCap by Seacen
