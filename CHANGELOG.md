# Changelog

All notable changes to the **Ebook Voice Player website and guide library** (this repository) are documented here. The Windows application itself is distributed separately on the Microsoft Store; its version is tracked by `site.app_version` in `_config.yml`.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Documentation
- Added `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `CITATION.cff` to improve repository discoverability and trust signals.
- Audited every published page against application v1.8.0 and corrected unsupported feature claims across both guide libraries: sleep-timer triggers (minutes only, 30-second fade), offline SAPI fallback, data location (`%LOCALAPPDATA%\EbookVoice`), export entry points, subtitle/chapter controls, trial wording, and format-family grouping. Canonical, hreflang, Open Graph, Twitter Card and JSON-LD mechanisms are unchanged.

## [1.8.0] - 2026-11-29

> Website and guide content aligned with the Windows application v1.8.0.

### Changed
- Updated `README.md`, `README.zh.md` and `README.en.md`: documented 13 ebook format families / 26 extensions, the six-page application structure (library, reader, resource discovery, Voice Studio, Reading Hub, settings), precise resume, cover/tag library governance, offline SAPI fallback, ID3/SRT/LRC export and the current tech stack (PySide6).
- Rewrote the English and Chinese home pages: hero, stats, feature grid, facts table, FAQ and matching FAQPage/VideoObject JSON-LD now describe the same release; preserved all canonical, hreflang, Open Graph, Twitter Card and `SoftwareApplication` structured-data mechanisms.
- Updated `_config.yml` to app version `1.8.0` and refreshed the site description; updated `_layouts/default.html` `featureList` while keeping the JSON-LD graph, offers and hreflang logic unchanged.
- Refreshed `llms.txt`, `sitemap.xml`, `SEO_GEO_CHECKLIST.md`, `support.html`, `privacy.html`, `CITATION.cff` and `ACCESSIBILITY.md` so AI-search and support copy quote the same facts.
- Updated both guide-library indexes and targeted articles (Windows comparison, EPUB→MP3, English learning, low vision, DOCX, privacy, commute) with v1.8.0 notes and corrected format lists.
- Replaced the placeholder `ACCESSIBILITY.md` from the upstream template with a project-specific statement.

### Fixed
- Corrected `README.md` language links (Chinese now points to `README.md`, English to `README.en.md`).
- Replaced stale `site.config.json` / `build.py` instructions in the SEO/GEO checklist with the current Jekyll workflow (`_config.yml`, `bundle exec jekyll build`).
- Fixed the broken `blog-link查看全部` class on the English homepage.

## [1.0.1.0] - 2026-10-25

> Website/app baseline release. Product figures reflect the live speech service.

### Added
- Bilingual guide library: 10 Chinese + 10 English hands-on articles covering EPUB/PDF/TXT/DOCX to MP3, neural voice selection, commute listening, English learning, low-vision reading, sleep timer, privacy and more.
- AI-discovery assets: `llms.txt`, AI-crawler-friendly `robots.txt`, structured data (SoftwareApplication, FAQPage, HowTo, Article/BlogPosting, VideoObject, BreadcrumbList).
- Multi-language SEO: canonical URLs, reciprocal `hreflang` (en / zh-Hans) across home, support, privacy and all guides.

### Changed
- Unified all first-party product figures to the live service values: **322 neural voices / 75 languages / 142 regional locales**.
- Standardized all Microsoft Store links to the canonical URL with `hl=zh-CN&gl=CN`.
- Rewrote `sitemap.xml` to 26 real URLs with `lastmod`/`changefreq`/`priority`; removed 404 and verification-file entries.

### Fixed
- Corrected `hreflang` pairs that previously pointed every page at the homepage and produced duplicate/self-referential tags.
- Fixed internal links broken by `permalink: pretty` (`/support.html` → `/support/`, same for privacy).
- Corrected guide front matter where `hreflang_en` pointed to the Chinese URL instead of the `.en` counterpart.

[Unreleased]: https://github.com/lijiannan1241/ebook-voice-player/compare/v1.8.0...HEAD
[1.8.0]: https://github.com/lijiannan1241/ebook-voice-player/releases/tag/v1.8.0
[1.0.1.0]: https://github.com/lijiannan1241/ebook-voice-player/releases/tag/v1.0.1.0
