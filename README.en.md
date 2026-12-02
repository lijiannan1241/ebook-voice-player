# Ebook Voice Player

A Windows **text-to-speech (TTS) ebook reader and dubbing studio** that turns EPUB, PDF, Kindle, TXT, DOCX and other books into natural-sounding audiobooks — and gives scripts, game dialogue and articles their own voices. Neural voices, sentence/word read-along highlighting, reading statistics and full-book MP3 export are built in. Made for commuters, language learners, game creators and low-vision readers.

> **Open a 200,000-word novel and hear it read aloud — in a voice you picked.**<br>
> **322 voices, 75 languages and regional accents; 13 ebook format families; Voice Studio + Reading Hub; full-book MP3 export.**<br>
> **¥40 one-time purchase. No subscription, no ads. Install on Windows 10/11 and go.**

[**Get it on Microsoft Store (one-time purchase) →**](https://apps.microsoft.com/detail/9nlhln1sjnbr?cid=DevShareMCLPCS&hl=zh-CN&gl=CN)

`Available on Microsoft Store` · `Windows 10/11` · `x64` · `~200 MB` · `13 format families` · `322 voices` · `75 languages & regional accents` · `¥40 in China, one-time purchase`

[中文](README.md) | [English](README.en.md)

---

## The short version

| It is for you if… | It may not be for you if… |
|---|---|
| You want to turn web novels, EPUB, PDF, Kindle books or TXT into audiobooks | You need 100% offline synthesis with no internet at all |
| You want to read and listen on Windows with sentence and word highlighting | You mainly use a phone and do not want a desktop app |
| You want to dub multilingual lines, game characters or articles and export them | You need a professional podcast editor with multi-track effects |
| You want listening-time statistics and cross-book notes and bookmarks | You need OCR for scanned PDFs |
| You want full-book MP3 / SRT / LRC export for offline listening | You need to remove DRM from ebooks |
| You prefer a one-time purchase without subscriptions or ads | You need to keep Kindle images and original layout |

## What is in v1.8.0

| Capability | Details |
|---|---|
| Multi-format import | 13 families / 26 extensions: EPUB, PDF, MOBI, AZW, AZW3/KF8, KFX, TXT, DOCX/DOC, RTF, FB2, ODT, HTML, ZIP; file-header sniffing when the extension is wrong |
| Reader | Automatic chapters, TOC jump, sentence fill + word outline highlighting, click-to-read anywhere, cross-chapter search, four themes, adjustable font size/line spacing/margins, sleep timer |
| Voice Studio (`Ctrl+6`) | Standalone page with four scenarios: multilingual learning, game dubbing, plain-text narration and accessible reading. Bind languages or characters to voices; export merged, per-sentence or per-role audio and subtitles |
| Reading Hub (`Ctrl+7`) | Today / 7-day / lifetime listening time, streaks and per-book rankings; cross-book notes and bookmarks, jump-back, Markdown/JSON export |
| Precise resume | Five-level text anchors (exact → fingerprint → fuzzy → relative position) return to the original paragraph and millisecond after re-import |
| Library governance | Cover extraction, tags, sorting, metadata edit and delete; search matches title, author and tags |
| Resource discovery (`Ctrl+5`) | Public-domain catalogs, details and TOC previews, text samples, voice previews, favorites and attribution |
| Audio export | Whole book, per chapter or per sentence MP3; CBR frame joining plus hand-written ID3v2.4 (CHAP/CTOC/cover), with SRT/LRC subtitles |
| Audio library | SHA-256 content-addressed cache, two-level fanout, 2 GB quota with LRU eviction and lock protection |
| Engineering | Single asyncio loop + single QThread, AIMD adaptive concurrency (2–12, default 6), offline SAPI fallback, dual-deck playback to avoid gaps |
| Accessibility | Full keyboard flow, visible focus rings, four themes whose body text all reach WCAG AAA contrast (≥ 7:1) |

## Page structure

Top-bar order: **Voice Studio | Discover | Import | Folder | Reading stats**.

| Page | Entry | What you can do |
|---|---|---|
| Library | Default page | Cover cards, tag filters, sorting, edit/delete, import files or folders |
| Reader | After opening a book | Highlighted text, four-tab sidebar (TOC/voices/notes/audio), transport bar, search and export |
| Discover | `Ctrl+5` | Search public-domain sources, view details and TOC, sample text, preview voices, favorite |
| Voice Studio | `Ctrl+6` | Script editor, scenario presets, country/region voice pickers, preview, audio and subtitle export |
| Reading Hub | `Ctrl+7` | Reading statistics, cross-book notes and bookmarks, jump-back, annotation export |
| Settings | `Ctrl+,` | Voice, playback, typography, cache and accessibility settings |
| Export / Convert | `Ctrl+E` / `Ctrl+Shift+E` | Export the whole book or a selected range; convert existing audio |

## Format support

Since v1.8.0 the importer ships 12 parsers covering 26 extensions. The single source of truth for format wording is `src/ebookvoice/infrastructure/parsers/formats.py`, used by the UI, self-check and store copy.

| Tier | Formats | Notes |
|---|---|---|
| Native structured | EPUB, PDF (text layer), TXT/Markdown, HTML/HTM/XHTML, DOCX/DOCM | TOC and heading levels preserved; no PDF OCR |
| Native structured | RTF, FB2, ODT | RTF decodes `\\uN` and code pages; FB2 chapters from `section`; ODT reads `content.xml` |
| Kindle reflow | MOBI, AZW, AZW3/KF8, PRC | Local PalmDOC and HUFF/CDIC decoding; hybrid books use the KF8 half via EXTH 121; **plain reflowed text, no images or original layout** |
| Best effort | KFX | Converted via local Calibre `ebook-convert` when available; otherwise ION text strings are extracted and may be incomplete |
| Archive / legacy | ZIP, DOC (Word 97-2003) | ZIP contents merged in natural order; DOC decoded through the OLE piece table |

- **DRM:** protected Kindle/Word files are rejected with a clear message; the app never decrypts them.
- **Wrong extension:** the importer checks the extension first, then sniffs the header (PK/OLE/%PDF/RTF/PalmDB/HTML).
- **Scanned PDFs:** no text layer, so run OCR first.

## 10 reasons to download

### 1. 322 voices, not one robot reading everything

The catalog covers 75 languages and regional accents across 142 locales. Chinese is not just Mandarin: Cantonese, Northeastern, Shaanxi and Taiwanese accents are labeled. English covers US, UK, Australian, Canadian and Indian accents, alongside Japanese, Korean, French, German, Spanish, Russian, Arabic, Thai, Vietnamese and more. Voices are filtered by **country and region** so a large catalog stays usable.

### 2. Thirteen formats, plus encoding detection

EPUB, PDF, MOBI/AZW3 (KF8), KFX, TXT, DOCX/DOC, RTF, FB2, ODT, HTML and ZIP are supported. Kindle books are decoded locally into reflowed text. TXT files are tried against UTF-8, GBK, GB2312, GB18030, Big5, UTF-16, Shift-JIS, EUC-JP and more, reducing garbled-text surprises.

### 3. Voice Studio: text to audio as a separate workflow

Four scenarios share one editor: language learning with `[fr]`-style line prefixes, game dialogue from `角色：台词` / `【角色】台词` patterns, plain-text narration and accessible reading. Preview the first line without interrupting the reader, then export merged, per-sentence or per-role MP3/WAV with optional SRT/LRC subtitles.

### 4. Reading Hub: statistics and annotations in one place

Today, 7-day and lifetime listening time, streaks and per-book rankings. Notes and bookmarks from every book live in one table with jump-back, deletion and Markdown/JSON export. Precise anchors return to the exact paragraph and second after re-import.

### 5. Real read-along

The spoken sentence gets a background and the current word an outline; the reading pane follows automatically. Click any character to start there. Progress percentage, current/total paragraphs and remaining-time estimates stay visible. Cross-chapter search switches chapters automatically and restores the highlight.

### 6. Engineering for long books

Synthesis runs in one asyncio loop with 6 concurrent workers by default, adapting between 2 and 12 with AIMD. SHA-256 content-addressed cache makes repeated paragraphs instant. The first two paragraphs are pre-warmed, a 12-paragraph window is prefetched, and the next chapter's opening is synthesized at chapter end. Dual `QMediaPlayer` decks avoid gaps; SAPI takes over when offline.

### 7. Library and resource discovery

Automatic cover extraction, tag filters, four sorts, metadata editing and deletion. The discovery page aggregates public-domain catalogs with details/TOC previews, text samples, voice previews, favorites and attribution.

### 8. Term replacement for names and places

Drop a `名词转换.txt` next to the book, one “original + Tab + replacement” pair per line. Longest matches win, and `（空白符）` deletes a symbol from narration. The file affects speech only and never modifies the book.

### 9. MP3, SRT and LRC export

Export numbered MP3 files by paragraph or chapter, with ID3v2.4 chapter markers (CHAP/CTOC) and covers. SRT/LRC subtitles are exported separately. Generated audio is cached locally, evicted by LRU at the 2 GB quota, and can be cleared manually.

### 10. Accessibility and bilingual UI

Full keyboard access, visible focus rings and four themes whose body text reaches WCAG AAA contrast (≥ 7:1). Font size, line spacing, margins, sleep timer and slow voices make long sessions comfortable for low-vision readers. The interface switches between English and Simplified Chinese at any time.

## How it compares

> Based on public product pages and Microsoft Store information as of October 2026; prices, features and sizes may change.

| Product | Price | Voices & languages | Offline | Read-along / chapters | Export | Platform & size |
|---|---|---|---|---|---|---|
| **Ebook Voice Player (this app)** | **¥40 one-time purchase** | **322 / 75 languages & regional accents** | Online synthesis; cache works offline | **Sentence + word highlight / auto chapters** | **MP3 + ID3 + SRT/LRC** | Windows 10/11, ~200 MB |
| Ebook to Audio | $24.99 | 9 languages | Fully offline | Yes / Yes | Yes | Windows, ~3.8 GB |
| NaturalReader | Limited free tier; subscription | 150+ / 20+ languages | Mostly online | Yes / Partial | Paid | Windows / Web / mobile |
| Speechify | Subscription | Premium multilingual voices, strongest in English | Online | Yes / Partial | Paid | Multi-platform |
| @Voice Aloud Reader | Free + ads/premium | System TTS; quality depends on engine | Depends on engine | Yes / Yes | WAV | Android |
| Balabolka | Free | System SAPI voices | Offline | Limited / Limited | Yes | Windows |
| Edge Read Aloud | Free | 40+ languages | Partially offline | Yes / No library | No | Browser |

### One-line choice

- Want **fully offline, 9 languages, and willing to accept 3.8 GB and $24.99**? Ebook to Audio is a good fit.
- Want **to read web pages in your browser**? Edge Read Aloud is lighter.
- Want **system TTS on Android**? @Voice Aloud Reader is the right tool.
- Want **322 voices, 13 formats, a Voice Studio, a Reading Hub, full-book export and a ¥40 one-time purchase**? Choose Ebook Voice Player.

### Boundaries we admit

- **Internet is required for new speech:** voices come from Microsoft Edge TTS. Cached paragraphs play offline and SAPI is the offline fallback.
- **No OCR for scanned PDFs:** only PDFs with a text layer can be extracted directly.
- **No DRM ebooks:** use personal, DRM-free files.
- **Kindle/KFX are reflowed text only:** no original images, layout or interactivity.
- **Not a native mobile app:** the Store build is a Windows desktop app.
- **The voice list may change:** the 322 voices are provided by edge-tts and may change with Microsoft's service.

## Up and running in 3 minutes

1. Install from [Microsoft Store](https://apps.microsoft.com/detail/9nlhln1sjnbr?cid=DevShareMCLPCS&hl=zh-CN&gl=CN) and open the app.
2. Use the top bar to `Import` a book or open a `Folder` as a library; Discover can also find public-domain books.
3. Filter voices by country and region in the sidebar, preview a few, then set the speed.
4. Click any paragraph or press `▶`; `Space` pauses/resumes.
5. For scripts, open `Voice Studio` (`Ctrl+6`); for statistics and annotations, open `Reading stats` (`Ctrl+7`).
6. For offline listening press `Ctrl+E` and export the whole book, chapters or sentences, with optional subtitles.

## Keyboard shortcuts

| Shortcut | Action | Shortcut | Action |
|---|---|---|---|
| `Space` | Play / pause | `Ctrl + B` | Add bookmark |
| `Ctrl + O` | Import file | `Ctrl + E` | Export audiobook |
| `Ctrl + Shift + O` | Import folder | `Ctrl + Shift + E` | Convert to audio |
| `Ctrl + ← / →` | Previous / next paragraph | `Ctrl + ,` | Settings |
| `Ctrl + PgUp / PgDn` | Previous / next chapter | `Ctrl + F` | Find |
| `Ctrl + 1…4` | Switch sidebar tab | `Ctrl + 0` | Reset font size |
| `Ctrl + 5 / 6 / 7` | Discover / Voice Studio / Reading Hub | `F11` / `Esc` | Fullscreen / exit |

## Tech stack

- **UI:** Python 3 + PySide6 6.12, theme tokens → QSS, text drawn with `QTextLayout`
- **Speech:** edge-tts neural voices with Windows SAPI offline fallback
- **Parsers:** 12 in-house parsers (EPUB / PDF / Kindle / DOC / RTF / FB2 / ODT / HTML / ZIP and more)
- **Storage:** SQLite (WAL), two-level fanout content-addressed audio cache, 2 GB LRU quota
- **Playback:** dual `QMediaPlayer` decks, one asyncio loop + one QThread, AIMD adaptive concurrency
- **Testing:** 480 pytest cases; 60/60 functional self-check in source and packaged build; `ruff` clean
- **Distribution:** signed MSIX on Microsoft Store; a per-user Windows installer with an English-only wizard is also available

## Data location

By default `%LOCALAPPDATA%\EbookVoice` (override with `EBOOKVOICE_HOME`):

```
library.db      SQLite (WAL): books, chapters, paragraphs, progress, bookmarks, notes, reading sessions, audio index, settings
assets/aa/bb/   Audio cache (two-level fanout, <su_key>-<params_key>.mp3)
logs/app.log    Rotating logs (2 MB × 3)
```

## Privacy and boundaries

- Books are opened and parsed locally; no account system and no self-hosted content upload.
- Text selected for narration is sent to Microsoft Edge TTS. Books, notes and statistics stay on the device.
- Generated audio is cached locally and can be cleared in settings; exported MP3 files are fully under your control.
- Only narrate files you have the right to use; this app does not provide DRM circumvention or copyrighted content downloads.

## Download and pricing

[**Microsoft Store: Ebook Voice Player - Text To Speech Ebook Reader →**](https://apps.microsoft.com/detail/9nlhln1sjnbr?cid=DevShareMCLPCS&hl=zh-CN&gl=CN)

- China Store price: **¥40**, one-time purchase, no trial; other regions follow the Store listing.
- Requirements: Windows 10 version 17763 or later / Windows 11, x64.
- Install size: about **200 MB**.

---

> **You do not need to wait for another “when I have time” evening.**<br>
> Install now and turn your next book into company for the commute, the chores, or bedtime.<br>
> [**Get Ebook Voice Player →**](https://apps.microsoft.com/detail/9nlhln1sjnbr?cid=DevShareMCLPCS&hl=zh-CN&gl=CN)

---

### Keywords

Windows text-to-speech, TTS ebook reader, EPUB to MP3, PDF reader with read aloud, MOBI/AZW3/KFX reader,
DOCX text to speech, Chinese neural voices, Edge TTS desktop app, Voice Studio, multilingual dubbing,
reading statistics, accessible reading for low-vision readers, offline audiobook export, Windows 10/11 MSIX app.
