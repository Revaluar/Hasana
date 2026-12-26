# Changelog

Versions follow [semantic versioning](https://semver.org): the major number
moves when the way you use the app changes, the minor number when something is
added. Dates are the dates of the work, not of the tag - versions up to 2.6.0
were applied retroactively on 2026-10-16, when the project was first tagged
properly.

## 4.2.0 - 2026-12-26

The text follows the reciter.

**Added**
- **The text follows the recitation.** Play a whole surah with its text open and
  the verse being recited is lit, and the page moves along with it. Scroll away
  and it stays where you put it; a button in the player takes you back to the
  verse. On hasana.ca it covers most surahs, in the rewayah being recited, with
  verse timings from mp3quran.net. A surah without reliable timings plays as
  before: that includes Al-Fatihah for 3 of the 46 recitations, and most of the
  longer surahs for Mustapha Gharbi, Rachid Belalia and Ahmad Al-Trabulsi. In 43
  surahs, among them Al-Fatihah for 10 reciters, it starts from verse 2.

**Fixed**
- Going back from a surah to the PDF did not stop verse-by-verse playback.
- Highlighting a verse removed a space from the Arabic text and could re-wrap it.
- Returning to your saved place jumps there instead of scrolling through the text.

## 4.1.0 - 2026-12-25

Listen in the rewayah you read, memorise from the text, and keep your place safe.

**Added**
- **Recitation in all eight rewayat.** 34 complete recitations join the twelve
  Hafs reciters: Qaloon, Warsh, Ad-Doori, Shouba, As-Soosi, Al-Bazzi and Qunbul.
  "Read along" opens the text of the rewayah being recited.
- **Memorise.** Hide a surah in any rewayah, recite it from memory and uncover it
  verse by verse. Say how it went and it joins a revision list with a day to come
  back to it. The list stays on your device.
- **Backup and restore.** Save your bookmarks, khatma, revision list, place and settings
  as a file and bring them back on any device. There are still no accounts.
- **A date for your khatma.** Choose when you would like to finish and see the
  pace that gets you there.
- **Keep screen on** while reading, on browsers that support it.

**Fixed**
- With the site open in two tabs, an older tab could overwrite bookmarks and
  khatma progress saved in the newer one.

## 4.0.0 - 2026-12-23

Listening and reading stop being two separate places: the recitation follows you
through the app, and Arabic and English can be read together.

**Added**
- **Arabic and English together.** A "Both" view shows each verse in Arabic with
  its translation under it. The Arabic / Both / English switch keeps your verse,
  and works in either interface language, so the Arabic text and the eight
  rewayat no longer require switching the interface to Arabic.
- **A player that stays with you.** Start a recitation and its controls follow
  you into reading and search. "Read along" opens the text being recited.
- **Go to verse**, with your verse, your progress and the text switch always in
  view while reading, and previous and next at the end of every surah and juz.
- **Search understands references.** `2:255`, `baqarah 255` and `yasin` go
  straight there, and results continue past the first 30.
- Juz reading and khatma progress in the English interface.

**Changed**
- The app opens ready to play. The two empty pickers are gone: tap play, or tap
  any surah in the list. The lists show verse counts and where each surah was
  revealed.
- "Audible" and "Readable" are now "Listen" and "Read".
- Verse-by-verse controls stay at the bottom of the screen instead of scrolling
  away with the text.
- Changing reciter while listening starts the surah again in the new voice
  instead of stopping.
- The app's interface fonts are served from hasana.ca instead of Google, and no
  audio server is contacted until you press play.

**Fixed**
- Back from an English surah opened the PDF viewer instead of the surah list.
- A surah title such as "يس" with an English verse count was scrambled.
- Space during verse-by-verse recitation started the whole surah as well.
- "Skip to content" closed the surah being read.
- Finding a surah by name no longer depends on hyphens and apostrophes.
- One dropped request while the app loads no longer leaves it without surahs.

## 3.1.0 - 2026-10-16

**Changed**
- Switching between Arabic and English keeps your place. A surah reopens in the
  other language's edition at the same verse instead of dropping back to the
  selection grid, and an open Juz stays open.

## 3.0.0 - 2026-10-16

The release that made English a first-class reading experience, and the first
one published as open source.

**Added**
- **English as text.** The translation (ClearQuran, Allah Edition, by Talal
  Itani) now reads through the same view as the Arabic: font size, verse deep
  links, bookmarks, copy and offline caching. It replaces the PDF as what
  "Readable" opens; the PDF edition is still one tap away.
- **Verse-by-verse recitation** with the verse highlighted as it is recited, a
  per-verse repeat count and a one-button A-B loop, for memorisation. Offered
  for the editions whose verse numbering matches the per-ayah audio: Hafs,
  Shouba and the English translation.
- **Verse bookmarks and copy.** Tap any verse while reading. Copying carries the
  verse, its reference and a link back to it.
- **Khatma progress** across the 30 ajzaa, with the next unread one a tap away.
- **Sleep timer** - 10, 20, 30 or 60 minutes, or at the end of the current surah.
- **Lock-screen controls** with surah, reciter and artwork, a live scrub
  position, and next and previous surah from the phone's own controls.
- **114 static, crawlable surah pages** plus an index, each self-contained and
  carrying both the Arabic and the English.

**Changed**
- English search runs against a shipped index instead of calling a third-party
  API, so both languages now work offline and nothing leaves the device.
- CSS and JS filenames carry a content hash instead of a `?v=` query, because a
  Cloudflare Pages deploy is not atomic and a query cannot be trusted to
  invalidate anything.
- The 404 page no longer depends on the app's stylesheet.
- Interface numbers render in Arabic-Indic digits when the interface is Arabic.

**Fixed**
- A recitation no longer outlives the text it belongs to when you move to
  another surah.
- Chained verse highlights no longer ate the whitespace around verse markers.
- Reading the English translation no longer left the Arabic rewayah picker
  pointing at it.

## 2.6.0 - 2026-10-03

Deploys copy an allow-list into `dist/`, so internal files never reach the site,
and unknown paths get a real 404 instead of the app answering 200 for everything.

## 2.5.0 - 2026-09-23

The next surah plays automatically when one finishes, keeping the reciter and
speed, and the selection follows along.

## 2.4.0 - 2026-08-30

Nine KFGQPC fonts (2.2MB) replaced by one Scheherazade New WOFF2 (123KB). Three
Quranic marks were tagged as base glyphs in those fonts, so shapers laid them
out inline instead of stacking them, visibly pushing words apart.

## 2.3.0 - 2026-08-25

Moved to hasana.ca on Cloudflare Pages, with the oversized PDFs served from R2
and cache policy set per path.

## 2.2.0 - 2026-08-25

Full-text search inside the verses themselves, across all eight rewayat,
diacritic-insensitive, with per-result verse jumps and shareable links.

## 2.1.0 - 2026-08-24

Offline support and session continuity: a service worker, and a full restore of
the view, PDF page, audio position and scroll offset, with back and forward
working and preferences syncing across tabs.

## 2.0.0 - 2026-08-23

A rebuild. New mushaf-inspired interface with light and dark themes, twelve
reciters, playback speed, loop, surah search, font scaling and resume reading,
plus the first SEO and accessibility passes, persisted preferences and a PWA
manifest.

## 1.1.0 - 2025-05-24

The 30-juz continuous reading view.

## 1.0.0 - 2025-04-30

First release: pick a reciter and a surah, listen, and read the text in eight
Arabic rewayat or in English.
