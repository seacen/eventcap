# The caption screen: brands, templates, displays and bands

## 1. What decides the screen

Four layers, each set in its own place:

1. **The brand** (one in use; the window's Screen look page): brand colours (`/colors`: background and caption colour), one logo, a font per language, and a set of templates. One brand is usually one event's look.
2. **The template** (each caption screen shows one): where the caption area and the logo sit, `fontScale`, `lineHeight`, `rows`, the column of language names (`labels`), and optionally its own colours. Three come with every brand: Multilingual (`multi`, 现场多语), For AV cropping (`av`, 供 AV 裁剪: the whole canvas, always black with white text, no logo or names, two lines a band) and Single language (`single`, 现场单语: one translation large, the original small above it). Single language takes a session of one language only.
3. **The session**: which languages, in what order from the top, and whether the speaker's original shows (it takes a band of its own at the top). A screen holds at most six bands, so at most six languages, or five with the original.
4. **The bands**: the caption area split evenly among them; the font size is worked out from the number of bands and then multiplied by the template's `fontScale`, and nobody sets a size in pixels. A template with `rows` (N) instead gives each band exactly N lines, stacked from the top of the caption area, the rest left empty; fewer rows never make the text larger than the default size (5% of the canvas height), so for a crop that covers less of the picture lower `rows`, then `lineHeight` or `fontScale`.

## 2. Which brand you are changing

`eventcap brand list` shows the saved brands and which is in use. The EventCap brand (id `eventcap`) always exists, can't be deleted, and `brand reset` restores it to factory settings. A company's own EventCap package may add its brand to the list; start from that when it exists.

`brand get`, `brand set` and `brand check` work on the brand in use unless you give `--brand <id>`. So for a new event, don't edit the brand in use: `eventcap brand new "<event name>" --from <id>` makes a copy, work on it with `--brand <new id>`, and switch with `brand use <id>` when the user is ready. `brand use` changes every open caption screen at once (rule 2 in SKILL.md); each keeps its template if the new brand has it, otherwise Multilingual.

## 3. Make a brand

1. **Copy it**: `brand new` as above.
2. **Colours**: `brand set /colors '{"background":"#0B2545","color":"#FFFFFF"}' --brand <id>`. Templates without colours of their own follow them.
3. **Logo**: copy the image (PNG, JPEG or SVG) into that brand's folder, `<data folder>/brands/<id>/assets/`, then `brand set /logo '{"file":"assets/<file>"}' --brand <id>`. A path anywhere else counts as missing. EventCap then sizes and places the logo in each template that shows one and moves the top of the caption area below it; `derived` in the answer lists every value it changed. `/logo` set to `null` removes the logo from every template; a template's own `logo` set to `null` removes it there.
4. **Fonts**: `/fonts/<lang>` is either a font that comes with EventCap or a font file copied into the same `assets/` folder (WOFF2, WOFF, TTF or OTF), written `assets/<file>`. A font file is used for the languages it fully covers, and line heights are raised where its tallest letters need it (both in `derived`). If a name is wrong, the error lists the names that work.
5. **Templates**: adjust a preset with `brand set /layouts/<id>/<setting>`, or make a variant: `brand get /layouts/multi`, change the JSON, `brand set /layouts/new '<json>'` (the answer gives the new template's id; a repeated name gets " (2)" added). `brand set /layouts/<id> null` deletes a variant or restores a preset; a template a caption screen shows can't be deleted.
   - Text too small or too large: `fontScale` (1.1 is 10% larger, at least 0.5). A scale at which the template on a screen no longer fits the session's languages is refused: without `rows`, every band must hold two lines, since captions scroll up and a one-line band pushes a sentence away before anyone reads it; with `rows`, the N-line bands must fit in the caption area. For a template no screen shows it's a warning until someone chooses it. More room: a taller caption area or fewer languages.
   - Lines per band: `rows` is a whole number from 1, or `null` to fill the caption area; `lineHeight` is 1.0 to 2.5. With one row each new line replaces the last at once, so readers get less time; say so when the user asks for it (it suits an AV crop that must cover little of the picture).
   - Keep `align` at `left`: centred text shifts the whole line sideways as each word arrives, which reads as jumping.
   - Language names: `labels` (`null` for none); `labels.names` renames one, such as `{"en":"English"}`. With a single band no names are drawn.
6. **Check and look**: `brand check --brand <id>`. Refusals and warnings say exactly what to change; pass warnings on (low contrast, a right margin too small for end punctuation). Then preview (§5) and read the values back with `brand get`.

## 4. Put the screens up

`eventcap displays`, then `eventcap screen --display <id>` on each display that goes to a projector, an LED wall or the AV desk; name each display to the user by its `label`. `start` doesn't open a caption screen; `screen` does, before or after starting. There can be one caption screen on each display: for example the LED wall with every language on Multilingual, and an AV feed on For AV cropping with one row. A screen on the display the window is on opens as an ordinary window so it doesn't cover the window; on any other display it goes full screen.

`screen --display <id>` opens that display's screen or changes it. Without `--display`: with one screen open it's that one; with none it opens on a display the window isn't on (the window's own display only when there is no other); with several open it's refused, so name the display. Each screen has its own template (`--layout <id>`). The languages, their order and the original are the same on every screen: `--source on|off` and `--order ko,zh,ja` (every language, only the order changes; works while listening and is kept for next time) change all of them. Every screen shows the session's languages while listening, otherwise the ones set last; `screen` doesn't choose languages. `screen off --display <id>` closes one; `screen off` closes them all. `status` lists the open screens in `screens`, with `langs` and `source` beside them. `start --layout` is refused while several screens are open: set each with `screen --display <id> --layout <id>` instead.

## 5. Bands belong to the venue

When AV crops the screen into bands and sends each to a room, it crops by the coordinates in `bands`, which `screen` and `brand preview` return and `status` gives for each screen in `screens`; `logo` beside it is where the logo is drawn (`null` when the template shows none), for AV placing anything around it. They move when any of these change: the number of languages, their order, the original on or off, the template or its caption area, `fontScale`, `rows`, `lineHeight`, a new font file (new line heights) or a logo change (the top of the caption area). Colours don't move them. So before changing any of those after AV has set up, agree it with the user, and give the new `bands` afterwards. Rehearse with the same languages, order, original setting and template as the event.

`eventcap brand preview --out <file.png> [--layout <id>]` draws the brand in use with sample captions in the screen's languages and returns that template's `bands`, without touching any caption screen, so AV coordinates can be had without switching the venue's screens; with several screens open, give `--layout`. It previews only the brand in use; previewing another means `brand use` first, which changes every open caption screen, so not during a session unless the user agrees. Look at the image yourself before telling the user it is done, and give them the path. To see real captions, `eventcap replay <session id>` plays a past session on every open caption screen.

## 6. Carry a brand to another computer

`eventcap brand export [--brand <id>] --out <file.zip>` packs the brand file, logo and font files. The fonts are inside, so a package with a company's fonts shouldn't leave the company. On the other computer: `brand import <file.zip>` adds it as a new brand, then `brand use <id>`, `brand check`, and a preview. Which brand was in use, settings and sessions don't travel.
