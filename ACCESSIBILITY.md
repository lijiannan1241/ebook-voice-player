# Accessibility

Accessibility matters here for two reasons. Ebook Voice Player is used by people with low vision, reading fatigue or motor difficulties who need to read and listen at the same time. The product website and this guide library are also read by people using screen readers, keyboards, high-contrast modes and translation tools. This statement describes what the project currently supports, what contributors should check, and how to report a barrier. It covers the Windows application and the static site/guides in this repository.

## Priorities

- **Keyboard first in the app.** Every reading and dubbing action is reachable without a mouse: import (`Ctrl+O`), folder library (`Ctrl+Shift+O`), export (`Ctrl+E`), find (`Ctrl+F`), bookmarks (`Ctrl+B`), settings (`Ctrl+,`), resource discovery (`Ctrl+5`), Voice Studio (`Ctrl+6`) and Reading Hub (`Ctrl+7`). The reader also supports previous/next paragraph (`Ctrl+←/→`) and previous/next chapter (`Ctrl+PgUp/PgDn`).
- **Visible reading.** The four bundled themes (Paper, Ink, Sepia, Black) all keep body text at WCAG AAA contrast (≥ 7:1) based on the application's own token checks. Font size, line spacing and margins can be adjusted independently of playback, and the spoken sentence and word are highlighted as they are read. Clicking any character starts reading there.
- **Clear text on the site.** Pages use semantic headings, one `<h1>` per page, descriptive link text, `aria-hidden` on decorative icons, a skip link, visible focus styles and `prefers-reduced-motion` support. Language is declared per page (`en` / `zh-Hans`) with reciprocal `hreflang` alternates.
- **Voice choices that make sense.** Voices are grouped by country and region instead of one long opaque list, so readers can find a suitable dialect without guessing.
- **Aspirational target:** WCAG 2.2 AA for the website. This is a goal, not a verified conformance claim; no formal audit has been completed. The application's contrast claims come from automated token checks, not an independent evaluator.

## Contributor expectations

- Keep all interactive elements keyboard reachable and show a visible focus ring. Do not remove or override the skip link.
- Add text alternatives for meaningful images; keep decorative CSS/SVG icons marked `aria-hidden="true"`.
- Preserve semantic structure: headings in order, `<th scope="row">` in facts tables, `<details>/<summary>` for FAQs, and unique, descriptive link text.
- Keep language attributes and `hreflang` pairs in sync when adding a page or article.
- Check contrast for any new theme or text color and record the measured ratio in the pull request.
- Run a keyboard-only pass on new UI changes and mention the result in the PR description. For site changes, run the local audit in `SEO_GEO_CHECKLIST.md` and verify JSON-LD still parses.

## Reporting accessibility issues

Open an issue at <https://github.com/lijiannan1241/ebook-voice-player/issues>. You do not need to disclose a disability. Please include, if you can:

- what you were trying to do (for example, "start a book with only the keyboard");
- what happened and what you expected;
- the page URL or app version;
- your operating system, browser or reader version, and any assistive technology you use;
- screenshots or a short recording, if helpful — these are optional.

### Severity

- **Blocker** — a core task cannot be completed at all, for example the reader cannot be started from the keyboard or all text is invisible in a bundled theme.
- **Serious** — a core task is possible only with difficulty or a workaround, for example focus is lost after a dialog closes, or a FAQ cannot be expanded with a keyboard.
- **Moderate** — extra effort is needed, for example a low-contrast secondary label or an unlabeled decorative control.
- **Minor** — polish that does not stop a task, for example inconsistent wording in alt text.

Maintainers confirm or adjust severity during triage; reporters do not need to choose.

### How we respond

We acknowledge new accessibility issues during triage, label them `accessibility`, and try to provide a workaround in the issue when one exists. Blockers are prioritized over feature work. When a fix is ready, we ask the reporter to verify it if they are willing; if we cannot reproduce the barrier, we will explain what we tested and keep the issue open for more detail.

## Ownership and maintenance

The repository maintainer (nannan2008) owns this statement and the accessibility labels. The maintainer reviews accessibility issues at each release and updates this document when app interaction, themes or site structure change. Ownership transfers to a new maintainer when repository admin rights transfer.

## Supported environments

- **Application:** Windows 10 version 1809 (build 17763)+ and Windows 11, x64. Full keyboard navigation, visible focus and four high-contrast themes are implemented. Screen-reader announcements have not been formally tested across NVDA/JAWS/Narrator.
- **Website:** current versions of Edge, Chrome and Firefox on Windows; keyboard navigation, responsive layout, reduced-motion handling and both English and Simplified Chinese pages. VoiceOver/NVDA spot checks are welcome; formal screen-reader certification is not claimed.
- **Input:** keyboard, mouse and touch where the browser supports it. Speech input is not separately tested.

## Known limitations

- The product trailer has no captions or published transcript yet. The same four demonstration steps are listed in text next to the video on both home pages.
- Offline SAPI fallback has no word-level timestamps, so word highlighting falls back to sentence-level highlighting with interpolation.
- Kindle and KFX books are reflowed to plain text; original images and layout are not preserved, which may change meaning for heavily illustrated books.
- DRM-protected books are rejected; there is no accessible workaround because the app does not decrypt files.
- The site has no formal WCAG audit report. If you find a barrier, the reporting process above is the fastest way to get it tracked.

## Feedback and improvements

Suggestions for this statement or the project's accessibility practices are welcome in Discussions or in a regular issue with the `accessibility` label. Active barriers should use the reporting process above so they can be tracked to resolution.
