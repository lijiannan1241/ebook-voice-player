---
layout: default
title: "Long Documents Fail Midway: Chapter Structure and Resume"
description: "For anyone who depends on listening, reliability beats timbre. Real chapter structure and position resolution that survives a re-import are the difference."
lang: en
hreflang_zh: "/articles/long-document-audio-resume-reliability/"
og_title: "Reliability in Accessible Reading: Chapter Structure and Five-Level Resume"
og_description: "Close the app at page 300 — can you get back to the same paragraph tomorrow? That is not a nice-to-have, it is the precondition for long documents."
---

<section class="page-hero">
  <div class="container">
    <p class="eyebrow"><span class="dot" aria-hidden="true"></span> Scenario · Accessibility and low-vision reading</p>
    <h1>Long Documents Fail Midway: Chapter Structure and Exact Resume Are What Make Them Usable</h1>
    <p>Any tool can read a short passage. What separates tools is a document of several hundred thousand words: can you navigate it, resume it, and return to where you were after something breaks.</p>
  </div>
</section>

<section class="page-body">
  <div class="container">
    <div class="prose">

<div class="callout">
  <p><strong>Who this is for</strong>: blind and low-vision readers who rely on audio, plus researchers and proofreaders who listen to long documents for hours.</p>
  <p><strong>Related searches</strong>: screen reader for Windows, resume long document reading, accessible audiobook player, read long documents aloud.</p>
</div>

<h2>Why resume is the core metric</h2>
<p>A four-hundred-page book at an hour a day takes two to three weeks. At that timescale, returning to your last position is not a convenience feature — it is the precondition for using the tool at all.</p>
<p>Many tools record a percentage or a timestamp. The problem is that the percentage stops matching once the file is re-imported, the app is updated, or the source edition changes.</p>

<h2>Five levels of anchoring, from exact to fallback</h2>
<p>Position resolution is layered and degrades step by step:</p>
<div class="table-scroll"><table class="facts-table">
  <caption>How the reading position is resolved</caption>
  <thead><tr><th>Level</th><th>Basis</th><th>When it fails</th></tr></thead>
  <tbody>
    <tr><td>1. Exact offset</td><td>Chapter plus byte offset in the file</td><td>The file structure changed</td></tr>
    <tr><td>2. Text fingerprint</td><td>Hash of the paragraph content</td><td>That paragraph was edited</td></tr>
    <tr><td>3. Fuzzy match</td><td>Similar-paragraph search</td><td>The section was rewritten</td></tr>
    <tr><td>4. Relative position</td><td>Proportion within the original chapter</td><td>Chapters were merged or split</td></tr>
    <tr><td>5. Fallback</td><td>Start of the chapter</td><td>—</td></tr>
  </tbody>
</table></div>
<p>The point of that design: even when the edition changes you are not thrown back to page one. The worst case is the start of the current chapter.</p>

<h2>Chapter structure cannot be guessed</h2>
<p>Whether a long document is navigable depends on chapter detection. The app applies four strategies in order: an embedded table of contents first, then heading levels, then a regular-expression pass, then a single-chapter fallback.</p>
<p>Results can be checked and jumped to from the sidebar contents panel. For an audio-dependent reader this means navigating by chapter rather than by progress bar — "go to chapter five" is far more determinate than "drag to thirty-seven percent".</p>
<p>Scanned PDFs are the exception: no text layer means no chapters, and parsing does no OCR, so the result is empty text. That is a capability boundary to avoid at the point of choosing material.</p>

<h2>Audio cache: what you have heard does not make you wait</h2>
<p>Synthesis is cached in the local audio library by content, 2 GB by default with LRU eviction beyond that. Chapters you care about can be pinned so they are never reclaimed.</p>
<p>Two practical consequences for long documents: replaying a passage is near-instant, and cached sections still play when the network drops, so reading is not interrupted by connectivity.</p>

<h2>A thirty-minute stress test</h2>
<p>Pick your longest document and listen for thirty uninterrupted minutes, checking three things: any stutter or skipped section, whether pause-then-resume returns to the same sentence, and whether closing and reopening the app returns to the same paragraph.</p>
<p>Pass all three and it is usable for long-form listening. Run that test before you come to depend on the tool.</p>

<figure style="margin:28px 0">
  <video controls preload="metadata" poster="{{ site.baseurl }}/assets/video/scenes/s07-accessibility.jpg" playsinline style="width:100%;max-width:340px;border-radius:14px;display:block;margin:0 auto" aria-label="50-second vertical clip: close your eyes and let the app read — long documents keep going.">
    <source src="{{ site.baseurl }}/assets/video/scenes/s07-accessibility.mp4" type="video/mp4">
    <track kind="subtitles" src="{{ site.baseurl }}/assets/video/scenes/s07-accessibility.zh.vtt" srclang="zh" label="Chinese" default>
      <p>Your browser cannot play inline video; <a href="{{ site.baseurl }}/assets/video/scenes/s07-accessibility.mp4">download the MP4</a> instead.</p>
  </video>
  <figcaption style="text-align:center;font-size:0.85rem;color:var(--ink-soft);margin-top:10px">50-second vertical clip: close your eyes and let the app read — long documents keep going.</figcaption>
</figure>

<h2>The same problem in another scene</h2>
<p>In an organisation the same requirement turns into a delivery problem: once 200 files are archived, someone has to reach chapter twelve three years later from the filename alone rather than scrubbing a player, and the reader's "resume" has to survive a reinstall or a second machine. How those files go from import to a searchable library is in <a href="{{ site.baseurl }}/articles/institutional-document-audio-library.en/">turning 200 policy files into a searchable audio library</a>. Archiving settles the structure, resuming settles the experience; either one missing and the thing collapses halfway.</p>
<p>Another group is not reading to finish but listening to understand: the same sentence on repeat, at half speed, with word-level highlight — they need a precise anchor, not a coarse percentage. That loop is in <a href="{{ site.baseurl }}/articles/intensive-listening-highlight-and-lrc.en/">the smallest closed loop for intensive listening</a>. Both are the same demand for anchor precision at two different scales.</p>

<h2>Art brief and clip notes</h2>
<div class="callout">
  <p><strong>Image one</strong>: the five anchor levels as a staircase diagram, with the direction of fallback marked.</p>
  <p><strong>Image two</strong>: the sidebar contents panel and a chapter jump, showing chapter-based navigation rather than a progress bar.</p>
  <p><strong>Footage</strong>: <code>assets/video/scenes/s07-accessibility.mp4</code> (source <code>视频/中文/50秒/Z50-02_读屏眼涩.mp4</code>).</p>
  <p><strong>Edit note</strong>: the source is an emotional "eyes closed, listening" clip and works as an opener. For 15 seconds: keep 0–5 s of the closed-eye shot, cut to a real chapter jump at 5–12 s, and close on the card "back to the same paragraph, not page one".</p>
</div>

      <p class="related-reading">Related reading: <a href="{{ site.baseurl }}/articles/keyboard-only-reading-workflow.en/">A workflow that works from the keyboard alone</a>, <a href="{{ site.baseurl }}/articles/export-chapters-to-phone.en/">Export chapters to your phone</a>, <a href="{{ site.baseurl }}/articles/low-vision-elderly-reading-assistant.en/">A reading assistant for low vision and older readers</a>.</p>

      <div class="cta-actions" style="margin-top: 2rem;">
        <a class="store-badge" href="https://apps.microsoft.com/detail/9nlhln1sjnbr?cid=DevShareMCLPCS&hl=zh-CN&gl=CN" rel="noopener" aria-label="Get Ebook Voice Player from Microsoft Store">
          <svg class="store-badge-icon" aria-hidden="true"><use href="#i-store"/></svg>
          <span class="store-badge-text">
            <span class="store-badge-kicker">One-time purchase</span>
            <span class="store-badge-name">Microsoft Store</span>
          </span>
        </a>
      </div>
    </div>
  </div>
</section>
