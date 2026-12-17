# EventCap Privacy Notice

If the language versions differ, the Chinese version prevails.

Last updated: December 16, 2026

Effective: December 16, 2026

**Summary:** EventCap sends us nothing. We run no server for it, and there is no account, no analytics and no crash reporting. EventCap captures sound only after you start it. Speakers' audio and your glossary go directly from the venue computer to your own Alibaba Cloud Model Studio account; everything else stays on the computer. Our website counts visits, without cookies (Section 6).

## 1. Who we are

EventCap is provided by Seacen Zhao, an individual developer ("we", "us"). This notice covers the EventCap app, the `eventcap` command-line tool and the accompanying agent skill (together, "EventCap") on Mac and Windows, and the website eventcap.seacen.dev.

## 2. Information kept on your computer

EventCap keeps in its data folder (`~/Library/Application Support/EventCap/data/` on a Mac, `%APPDATA%\EventCap\data\` on Windows): a recording of each session (you can turn recording off before you start); caption records (original text, translations, timings, connection status and usage); glossaries, which may include people's names and the names of colleagues who confirmed translations; brand files, logos and fonts; settings; and your workspace address.

Your API key is encrypted by the operating system (Keychain on a Mac, DPAPI on Windows), and neither the command line nor agents can read it. Recordings and records are not separately encrypted, so set a password on the computer.

## 3. Information sent to Model Studio

While captions run, EventCap sends the audio and glossary over encrypted connections, directly from the venue computer to the Model Studio workspace you entered with your API key, and receives the original text and translations. EventCap accepts only Model Studio addresses. It also connects once when you save an API key, to check it, and sends a session's recording again when you translate that session again. EventCap connects to nothing else.

Model Studio handles this information under your agreement with Alibaba Cloud and Alibaba Cloud's privacy policy, and usage is billed to your Model Studio account. We do not receive this information and cannot access it. The translation service runs in your workspace's region (for example, the Beijing region, in mainland China); if the venue computer is in another country or region, the audio and glossary cross borders.

## 4. Speakers and audiences

**Before the event, tell speakers that their talk will be recorded, translated in the cloud and shown on screens in the venue, and obtain any consent required where you are** (see Section 5 of the [Terms of Use](./TERMS.md)).

EventCap uses sound from a microphone or audio interface only, never the camera. To capture the sound a Mac plays, macOS asks for the Screen & System Audio Recording permission; EventCap uses it for sound only and does not record your screen.

## 5. Other third parties

- **Microsoft Store:** the Windows version is installed, updated and licensed through the Microsoft Store, under Microsoft's privacy statement.
- **GitHub:** when you download EventCap from GitHub or our website, GitHub may log your IP address under its privacy statement.
- **Agents:** EventCap places its skill in the skill folders of agents installed on the computer (such as Claude Code or Codex). When you use EventCap through an agent, the agent can read and change your glossaries, brand files and session records, and may send them to the model service it uses, under its provider's terms.

## 6. Information we receive

We receive information only when:

- **You email us:** we receive your email address and message and use them only to reply.
- **You visit our website:** to see how the website is used, we count visits on our own server. We record the pages you visit, the site that sent you here, the download buttons you click, and your browser, device, language and approximate location. Visit statistics don't use cookies or store your IP address, and a browser that sends Do Not Track is not counted. The website sets one cookie only when you switch languages, to remember your choice; it isn't used for statistics.

If EU or UK data protection law (the GDPR) applies to you, our legal bases are: replying to your email is necessary to deal with your request and is in our legitimate interest in answering users; using your IP address briefly while the website delivers a page, and keeping the language cookie, are in our legitimate interest in running the website and remembering the language you chose; counting visits is in our legitimate interest in understanding how the website is used.

We do not sell, rent or share your information with anyone.

## 7. Keeping and deleting

Recordings, caption records (which may include real names) and glossaries stay on your computer until you delete them; EventCap never deletes anything by itself. When you delete a session in EventCap, its recording and caption records are deleted together and cannot be recovered. Removing the EventCap app does not delete the data folder or the stored API key; to remove everything, see [Remove EventCap and its data](https://eventcap.seacen.dev/docs/uninstall/). Information already sent to Model Studio is governed by Alibaba Cloud's policies. Website visit statistics are kept on our server for 25 months.

## 8. Your rights

Your information in EventCap is on your computer, and you can view, copy, change and delete it at any time. For email you send us, you can ask for access, correction or deletion, and we will respond within 15 working days. If EU or UK data protection law applies to you, you also have the right to restrict or object to our processing of your information, to receive it in a commonly used format, and to complain to the data protection authority where you live.

## 9. Children

EventCap is made for organizations that run events and is not intended for children under 14.

## 10. Changes to this notice

We will publish updated versions on our website with their dates, and publish significant changes at least seven days before they take effect. Before EventCap sends information anywhere new, we will say so in this notice. We will not reduce your rights under this notice without your explicit consent.

## 11. Contact us

- Email: mail@seacen.dev
- Website: [eventcap.seacen.dev](https://eventcap.seacen.dev)
