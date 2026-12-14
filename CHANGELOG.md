# Changelog

All notable changes to this project. The version is `VERSION` in
`skills/frameflow/assets/template/frameflow/model.js`.

## [0.5.2] - 2026-12-14

### Fixed

- The template placeholder test now accepts LF and CRLF line endings, so it also passes in a Windows
  checkout. Only the version number changed in the skill.

## [0.5.1] - 2026-11-29

### Changed

- New README picture: four framed storyboard pages on a shelf, one each for a website, a desktop app, a
  tablet app and a phone app, in their own colours. Only the version number changed in the skill.

## [0.5.0] - 2026-11-20

### Added

- A flow map and path check after the cover so clients can see the routes through a story and spot
  unreachable screens, duplicate decision destinations or missing recovery paths before they approve it.
  Longer flows use full-size map pages and a separate check page.
- Optional `goal`, `starts` and `ends` settings, plus `?` lines for decisions with two answers, in the
  same text copy. The food delivery examples show a decision in English and Arabic.

## [0.4.0] - 2026-11-15

The first page, after the owner ran 0.3.0 on a tablet app whose first screen is a splash: the cover showed
a nearly empty, tilted screen cut by the page's edge, with a coloured glow under it. He picked "whole
tablet" from three covers.

### Changed

- **The cover's screen is straight and whole on the page**, sideways or upright, with no shadow. The tilt
  and the run off the page's right edge are gone (the tilt made words inside the screen look rough).
- **In the PDF no frame has a soft glow any more**, on the cover or inside: Preview on a Mac drew each
  blurred shadow as a flat grey or coloured block behind the screen. On screen the inside pages keep it.

### Added

- **`- cover: 1.2`** picks which screen the cover shows (story 1, screen 2), for an app that opens on a
  splash or a login. Without it, the very first screen, as before.

## [0.3.0] - 2026-11-11

A new look, after the owner ran 0.2.0 on a real tablet app and found the screens a third of the page and
unreadable, no tap point, half the page empty and a bare cover. He picked the "Cinema" look from three and
set the rule that a storyboard follows its app (ADR 0003).

### Changed

- **One screen a page, shown big.** The page is A4 lying on its side. Beside the screen: its number, its
  name, and what the user **Sees** and **Does**. Under a tablet, desktop or website screen: the story's
  other screens as a small strip, the current one lit. A phone shows the screen before and the screen after
  beside the big one. The old look (rows of small frames, arrows, "part 2" pages) is removed.
- **"If it goes wrong" gets its own page**, in red, right after its screen, with the way back.
- **The cover shows the app**: its first screen, tilted, beside the name and the stories.
- **The frame takes the picture's own shape**, so a tablet held sideways or upright both show whole.
- Captions may be longer: 160 characters (a `!` caption: 140). The `[sketch]` is optional.
- The printed PDF is A4 landscape; the Print settings in `pdf.md` say so.

### Added

- **The app's own colours**: `- stage:` (its background) and `- accent:` (its main button colour). The
  other page colours are worked out from the two (`theme.js`); an accent that cannot be seen on its stage is
  refused. Without them, frameflow's own light grey and blue.
- **`tap:`** marks where the user taps on a screen's picture (`tap: 92%, 56% Taps Checkout`), and **`look:`**
  where to look. Both need the screen's `shot:`.
- **`- crop:`** cuts the device's own status or navigation bar off every picture.
- **Sees / Does**: a caption that starts with "Sees" is split at its first sentence. Older captions print
  whole under "Does".
- The skill replaces the template files of a storyboard made with an older frameflow, and keeps its text copy.

### Fixed

- Safari's print engine added a blank sheet after every page at 793 px tall; the page is 792.
- Merged with 0.2.1: its input checks, its safer Mac render tool and its tests are all kept.
- In an Arabic footer or cover line, "v1" and the date keep their place.

### Tests

- 75 tests (was 84, three of them optional native Mac checks): the layout tests were rewritten for the new pages (one page per screen in order, no
  overlap, nothing off the page, the strip always shows the current screen, the frame keeps the picture's
  shape), and the reader gained tests for `tap:`, `look:`, the colours, `crop` and Sees / Does.

### Not done

- No second-AI review of this version yet. Not tried on Windows, in Firefox or in Safari's own Print dialog.
- The README's picture still shows the old look.
## [0.2.1] - 2026-10-19

### Fixed

- Refuse explicit empty screenshot paths and duplicate declarations even when the first path was empty.
- Check the master text for closing-script delimiters and HTML comment openings before embedding it;
  the Mac preparation tool refuses unsafe input before writing or opening a page.
- Give each Mac render a private workspace and freshly compiled helper, preventing stale screenshots,
  page images or a preexisting shared executable from carrying into another project.
- Report PNG write failures and provisional-navigation errors; bound an initial load that never finishes.
- Correct phone continuation-page counts and approved-design documentation. Preserve historical test
  evidence, and make manual installation and archive creation refuse existing destinations.

The approved fonts, colours, frame dimensions and page geometry are unchanged.

## [0.2.0] - 2026-10-15

Three fixes the owner asked for after the Planvy app flow, where the design was approved but the storyboard
came out as grey sketches with screens too small to read.

### Changed

- **An approved design comes first.** If the screens are already designed and approved, every frame shows
  that design from version 1 (`shot:` lines with demo data). Sketches are only for projects with no
  approved design yet. The skill now asks about it (`questions.md`).
- **Phone frames are big enough to read.** A phone frame is now a modern phone's tall shape, two a row
  (230 × 479 px, was three at 128 × 212), the owner's pick after comparing both sizes on his phone. A page
  holds one row of two phones; "if it goes wrong" frames are 64 × 134.
- **The screen fills the phone.** A phone frame holding a screenshot drops its sketch top bar, so the
  picture fills the frame with no grey bands.
- **Curly quotes.** In English, `"Pay"` in the text copy prints as “Pay” and `don't` as don’t.

### Tests

- 67 tests (was 64): a phone page holds two screens, a row with two error frames still fits a page, the
  phone shape is tall, and the curly quotes (never in Arabic).

## [0.1.1] - 2026-10-09

### Added

- `TESTING.md`: how frameflow was tested. It lists the 64 automated tests, the 8 planted bugs the tests
  caught, the four review rounds by a second AI with all 11 findings and their fixes, and what has not been
  tried yet. The README links to it and gives a short summary. No change to the skill itself.

## [0.1.0] - 2026-10-06

The first release, built from the owner's decisions of 2026-10-06. Reviewed by Codex over four rounds and
approved on 2026-10-06; the fixes from those reviews are listed below and stay in 0.1.0. Not yet tried by a
fresh user or on Windows.

### Added

- The repository: scope, two decision records (an HTML template draws the storyboard; the text copy is the
  master), the fonts, and the picture.
- The text copy's shape (`references/storyboard-format.md`) and its reader, `model.js`, which refuses each
  problem by line number, in plain words.
- The storyboard page: a cover (name, about line, Draft or Approved with the date, the stories with their
  pages, who it is for), then each story on its own pages: numbered frames left to right, a caption under
  each, blue arrows (turning down to the next row), red dashed "if it goes wrong" frames with "Back to 3" or
  "Ends here", "Goes to 1" for a jump, and "Part 2 of 3" when a story is long. The small credit line sits at
  the bottom of the last page only.
- Four frame kinds: phone and tablet (six screens a page), desktop window and browser (six a page), and a
  small phone over each browser frame when a website has `phone-version: yes`.
- Clean or refused: after the fonts load the page measures every caption and refuses, by line, anything that
  does not fit. It reports `data-frameflow="ready"` or `"refused"` for an agent to check.
- Builder's checks: an independent geometry test (no overlaps, nothing off the page, no line through a box)
  for every example, and `tools/render-mac.sh` to draw page pictures and the PDF on a Mac.
- Arabic: the whole page right to left with Noto Naskh Arabic, fixed Arabic month names and counting words.
- Real screenshots in the frames after building; a missing one keeps its sketch with "Screenshot missing".
- `references/pdf.md`: check the drawn page, print with an installed Chrome or Edge, or the exact Print
  settings for the person. The tick is drawn, so the PDF needs no system font.
- `SKILL.md` and `references/questions.md`: the two first questions, the screens in rounds, the read-back,
  the client's approval loop and the after-building update. The template ships a five-line placeholder.
- The README for readers, five examples (phone, phone in Arabic, website with its phone version, desktop,
  tablet), and the zip for the Claude app.

### Fixed after the first Codex review (round 2)

- F01: a screenshot must be a plain file in the storyboard's folder or below it. Web links in any spelling
  (`https:host/a.png`, `https:/host`, `https:\\host`, `//host`), `data:`, a drive or `/` at the start, `\`,
  `%` and `..` are refused by line, for `shot:`, `phone-shot:` and a `!` line's `shot:`. The page also checks
  each path again before loading it and shows "Screenshot missing" instead.
- F02: screenshots are shown whole, never cropped or stretched (the owner's pick: light grey room around a
  picture shaped differently from its frame).
- F03: `SKILL.md`: a new version is a draft until the client agrees to it; the old `approved:` line is
  deleted on every change and after building, and only the client's yes stamps the new version.
- F04: the last arrow on a line must be followed by a screen number or `end`; `→ banana` and a bare `→` are
  refused, Arabic digits (`→ ٢`, `٢.`) read as numbers, and an arrow inside a caption still works.
- F05: problems name the real line: the project's name after blank lines, and every cover fit problem.
- F06 and F07: the cover holds all 12 stories and all five details in English and Arabic (the owner's pick:
  short covers stay exactly as approved; a long list or long details grow upward and push the name block
  up, with tighter rows above nine stories). Every cover box is at least as tall as what is in it, so
  nothing is clipped at any edge; the page refuses only when the name block runs out of room.
- F08: the test command is `node --test` (the old `node --test tests/` fails on Node 22).
- F09: in an Arabic storyboard the print help, the problem page's heading and instructions, its line labels
  and every fit problem are in Arabic, right to left. The reading rules' own messages stay in English.
- F10: `SKILL.md`: an existing storyboard is read and updated, never written over; "no text file" is
  respected, and the page's own copy then becomes the master.
- Tests: arrows are now checked against the format's own rules (every step to the next screen has its
  arrow, no other arrow is drawn), the badge and frame border are read from `frameflow.css` and compared
  with `layout.js`, and the turning arrows are part of the layout plan.

### Fixed after the second Codex review (round 3)

- F01: a screenshot's file name may use any character a Mac and Windows both allow (`1-2+home.png`,
  `Bob's-home.png`, `home & away.png`, `home,done.png`, `home~2.png`). Still refused: web links, a drive or
  `/` at the start, `..`, the characters `< > : " \ | ? * % #`, and now also a folder or file name ending in a
  space or a dot, which Windows drops. The page sends each name to the browser encoded, as a name.
- F04: the target is the last arrow on the line even without spaces (`Swipes left→right→2`); earlier arrows
  stay in the caption, on screen lines and `!` lines alike.
- F11: `SKILL.md` step 5 copies every template file that is missing (for example when only `app-flow.md` is
  there) and never replaces one that is already there.

### Fixed after the third Codex review (round 4)

- F04: the last arrow on a line is now always the target's arrow, whatever follows it, and everything after it
  must be a screen number or `end`. `→ banana word`, `→ 2 3` and `→ end extra` (and the same with `->`) are
  refused by line, on screen lines and `!` lines, instead of being drawn as an arrow to the next screen. A
  single arrow in the middle of a caption therefore needs a target after it (`Sees A → B → 3`).
