# Writing systems: right to left, and Chinese, Japanese and Korean

Most of this skill's type advice was written for the Latin alphabet. Read
this first when a screen is, or will be, in Arabic, Persian, Urdu, Hebrew,
Chinese, Japanese or Korean, and for any product that ships in many
languages. Where it differs from `typography.md` or `layout.md`, this wins.

Checked 12 December 2026. Grades: documented (a standard or platform
guideline), practice, inference. The checklist shape owes a debt to unslop's
right-to-left and CJK notes (`sources.md` section 4); the rules here are
written for this skill and graded.

The usual failure is not decoration. It is a Latin screen with the words
swapped: text runs one way while the layout runs the other, a Latin face
leaves the browser to pick a system fallback glyph by glyph, and rules made
for capitals and italics are applied to scripts that have neither.

## 1. For every script

- **`lang` on the root, and on any passage in another language** (documented: HTML). Browsers use it to choose fonts, hyphenation, line breaking and, for Han characters, which regional glyph shapes to draw.
- **A face drawn for the script, with real weights**, paired with a Latin face of similar colour and size. A Latin face alone is not a choice for these screens. Check that the web font actually loaded (`render_check.py` lists the faces in use): a silent system fallback is the most common reason a translated page looks cheap (practice).
- **A multilingual product sets type per language**: `:lang(ar)`, `:lang(ja)` rules that swap the family, line height and size, and `unicode-range` in `@font-face` so a page only downloads the scripts it shows (documented: CSS Fonts).
- **Choose, do not default.** One family on everything, at every weight, because it came first in a list (Cairo or Tajawal for Arabic, Heebo for Hebrew, a single Noto for everything) is that script's equivalent of the default sans. Keep it when it is the brand; otherwise pick for the subject, as with Latin (inference).
- **No faux styles.** Arabic, Hebrew and CJK scripts have no true italic, and Arabic, Hebrew and CJK have no capitals. A browser fakes italic by slanting glyphs, which reads as broken. Emphasis comes from weight, colour or size (practice).
- **Language names in their own script** in a language picker ("日本語", "العربية"), with the right `lang` on each, so each renders in its own face (practice).
- **Translate the voice, not the words.** Copy that keeps English word order or mixes registers reads as machine output; the rules in `copy.md` (no hype, no greeting headline, plain verbs) hold in every language.

## 2. Right to left: Arabic, Persian, Urdu, Hebrew

**Direction**

- `<html lang="ar" dir="rtl">` (or `he`, `fa`, `ur`). Without `dir` the browser aligns text left and puts end punctuation on the wrong side (documented: HTML).
- Logical properties everywhere: `margin-inline-start`, `padding-inline-end`, `inset-inline-start`, `text-align: start`, `border-start-start-radius`; in Tailwind `ms-*`, `me-*`, `ps-*`, `pe-*`, `start-*`, `end-*`, `text-start`. A hard `left`, `right`, `ml-*` or `text-left` is a bug for the other direction (documented: CSS Logical Properties).
- The whole layout mirrors: navigation and logo start at the right, the first of a pair of buttons is on the right, progress bars, sliders and steppers fill from the right, back arrows point right. Never mirror a container with `scaleX(-1)`: it mirrors the text inside too (practice).

**Icons**

- Mirror icons that show direction or sequence: back, forward, chevrons in breadcrumbs, undo and redo, reply, send, indent, a sidebar toggle.
- Do not mirror real objects or universal signs: play and the media controls (they follow the tape, not the reading direction), clocks, checkmarks, a search glass, a phone, a download arrow, logos, anything containing Latin letters (documented: Material and Apple guidance on bidirectionality).
- Mirror one icon at a time (`[dir="rtl"] .icon-dir { transform: scaleX(-1) }`) or use the set's opposite icon.

**Mixed text** (documented: Unicode bidirectional algorithm)

- Latin words, version numbers, code, emails and links inside right-to-left text go in `<bdi>` or get `unicode-bidi: isolate`, so they do not drag neighbouring punctuation to the wrong side.
- Signed numbers need isolating as left to right (`<bdi dir="ltr">+12%</bdi>`), or the sign lands at the far end.
- Text users type (names, titles, search queries) goes in `<bdi>` so its own first strong character sets its direction. Put `dir="auto"` on inline elements, not on a table cell, or the cell's alignment flips.
- Fields for email, URLs, phone numbers and codes stay `dir="ltr"` with `text-align: end`, so they read correctly but line up with the other fields.

**Numbers**

- One digit system per screen: Western 0 to 9 or Arabic-Indic ٠ to ٩ (Persian has its own forms ۰ to ۹). Which one is a regional and register decision for the owner; never mix them (practice).
- Format with `Intl.NumberFormat` and `Intl.DateTimeFormat` for the locale (`numberingSystem: "latn"` to force Western digits), never by hand (documented: ECMA-402). Columns of figures still use tabular figures and align to the end, which is the left edge.

**Arabic, Persian and Urdu type**

- **Letter spacing is always 0**, display sizes included: Arabic letters join, and tracking pulls words apart (practice).
- Arabic reads smaller than Latin at the same size: body 15 to 17px, nothing under 13px. Marks sit above and below the letters, so body line height 1.6 to 1.8 and headings 1.3 to 1.4; a Latin display leading of about 1.05 clips them (practice).
- No justified interface text and no tatweel (ـ) to stretch words; align to the start.
- Faces drawn for the script come in families with a matching Latin (IBM Plex Sans Arabic, Noto Sans Arabic with Noto Kufi Arabic, Readex Pro, Vazirmatn for Persian, Noto Naskh Arabic or Amiri for reading text and headlines, Noto Nastaliq Urdu for Urdu reading text). Examples, not a shortlist: choose for the subject.
- Punctuation: ، ؛ ؟ with one space after and none before; one quotation style (« » or " ") for the whole screen.

**Hebrew type and copy**

- Letters do not join, but interface text still keeps tracking at 0. Final forms (ך ם ן ף ץ) descend, so headlines need about 1.15 to 1.25 line height; body 1.5 to 1.6, and 1.7 to 1.9 when text carries vowel points (nikud), as learning content often does (practice).
- Abbreviations use geresh ׳ and gershayim ״ (U+05F3, U+05F4); stop a "smart quotes" step from turning them into curly quotes. A one-letter prefix before a Latin word or a number joins with a hyphen (ב-2026), never a space (practice).
- Hebrew verbs and adjectives carry gender. Slashed forms (הירשם/י) read clumsily and the masculine alone leaves people out; buttons and labels use the noun or the infinitive (הרשמה, שמירה, להמשך) (practice).
- Hebrew uses Western digits; Hebrew letter numerals belong to the Hebrew calendar and traditional lists.

**Quoted scripture and poetry** (Quran, hadith, Torah, liturgy) is copied exactly from a verified source the owner names, with its marks, set in a face made for it, never shortened, rewritten or invented, and never given gradients, glows or motion.

## 3. Chinese, Japanese and Korean

- **`lang` decides the glyphs.** Han characters are shared, and `ja`, `ko`, `zh-Hans`, `zh-Hant` (or `zh-CN`, `zh-TW`, `zh-HK`) make the browser draw the right regional forms and break lines by the right rules (documented: HTML, CSS Text).
- **Faces drawn for the script**: for example Noto Sans JP or Zen Kaku Gothic New for Japanese, Pretendard, Noto Sans KR or IBM Plex Sans KR for Korean, Noto Sans SC or TC for Chinese, with a mincho or Song serif for editorial pages. They are large; subset or use the provider's sliced files and `font-display: swap` with a metric-matched fallback (practice).
- **Weight**: strokes are dense, so a 500 heading barely separates from 400 body. Use three weights, such as 400, 500 and 700; the lighter Latin hierarchy does not carry over (practice).
- **Line height**: body 1.5 to 1.8, looser than Latin, because the glyphs fill the em box. Letter spacing 0 for text; large headings at most about -0.02em (practice).
- **Line breaking** (documented: CSS Text):
  - Korean breaks between words: `word-break: keep-all`, with `overflow-wrap: anywhere` so long URLs and numbers still wrap.
  - Japanese and Chinese break between characters: `line-break: strict` keeps small kana and closing punctuation off the start of a line.
  - Chromium can keep Japanese phrases together in short lines with `word-break: auto-phrase`, and trim doubled full-width punctuation space with `text-spacing-trim`; other engines ignore both, so they are enhancements only (check support in the web-features dataset).
  - Short headings get `text-wrap: balance` so a heading does not end on one character.
- **Punctuation**: Japanese and Chinese use full-width marks; Japanese and Traditional Chinese quote with 「」, Simplified Chinese with “”. Korean uses Latin punctuation. One system per screen (practice).
- **Copy**: sentence case does not exist; its stand-in tell is a small bold label above every heading. A full sentence keeps its ending (。, or a Korean sentence ending in 다 or 요) even in a caption; labels, buttons and titles have none (practice).

## 4. Checklist

- `lang` (and `dir` for right to left) on the root and on every passage in another language.
- A face drawn for each script, loaded, with real weights; no faux italic or faux bold; no tracking on Arabic.
- Right to left: logical properties, the layout mirrored, only directional icons mirrored, mixed text isolated, one digit system.
- Line height set per script; CJK line breaking set per language; one punctuation system.
- Copy reads as written in the language, in one register, with the same rules as `copy.md`.
- Rendered and opened in each shipped script, not only in English (`render_check.py`).
