---
layout: default
title: "If the Keyboard Cannot Finish the Job, It Is Not Actually Comfortable"
description: "A mouse is not the only way in. Play, chapter changes, library, settings, search and bookmarks all have shortcuts, so the loop runs without a pointer."
lang: en
hreflang_zh: "/articles/keyboard-only-reading-workflow/"
og_title: "Full Keyboard Operation and High-Contrast Themes: Accessibility Is Not a Separate Mode"
og_description: "Space to play, Ctrl+B for a bookmark, Ctrl+F to search, Ctrl+1–4 for the sidebars — build the main workflow so it can be used in more than one way."
---

<section class="page-hero">
  <div class="container">
    <p class="eyebrow"><span class="dot" aria-hidden="true"></span> Scenario · Accessibility and low-vision reading</p>
    <h1>If the Keyboard Cannot Finish the Job, It Is Not Actually Comfortable</h1>
    <p>Accessibility is often treated as an extra mode bolted on. The useful approach is to make the main workflow usable in more than one way, instead of routing users into a corner.</p>
  </div>
</section>

<section class="page-body">
  <div class="container">
    <div class="prose">

<div class="callout">
  <p><strong>Who this is for</strong>: blind and low-vision users, people who cannot operate a mouse precisely, and heavy readers who live on the keyboard.</p>
  <p><strong>Related searches</strong>: keyboard-only reading app, high-contrast theme, accessible shortcuts, screen reader tools for Windows.</p>
</div>

<h2>Start with one complete keyboard path</h2>
<p>From launch to finished session, without touching the mouse:</p>
<div class="table-scroll"><table class="facts-table">
  <caption>Core shortcuts</caption>
  <thead><tr><th>Key</th><th>Action</th><th>Key</th><th>Action</th></tr></thead>
  <tbody>
    <tr><td><code>Space</code></td><td>Play / pause</td><td><code>Ctrl+B</code></td><td>Add bookmark</td></tr>
    <tr><td><code>Ctrl+O</code></td><td>Import a file</td><td><code>Ctrl+E</code></td><td>Export audiobook</td></tr>
    <tr><td><code>Ctrl+Shift+O</code></td><td>Import a folder</td><td><code>Ctrl+,</code></td><td>Settings</td></tr>
    <tr><td><code>Ctrl+← / →</code></td><td>Previous / next paragraph</td><td><code>Ctrl+F</code></td><td>Find</td></tr>
    <tr><td><code>Ctrl+1…4</code></td><td>Switch sidebar tab</td><td><code>F11</code></td><td>Full screen</td></tr>
    <tr><td><code>Ctrl+0</code></td><td>Reset font size</td><td><code>Esc</code></td><td>Leave full screen / close overlay</td></tr>
  </tbody>
</table></div>
<p>That path covers importing, navigating, playing, marking and exporting. None of it requires a pointer.</p>

<h2>Visible focus is what makes "operable" true</h2>
<p>The hidden obstacle in keyboard operation is not knowing where focus sits. The app draws a visible focus ring and orders Tab stops to follow reading logic, so focus does not jump to the far corner of the screen.</p>
<p>This matters more than the number of shortcuts. Shortcuts with an invisible focus state still leave the user operating blind from memory.</p>

<h2>Four themes, not four colour schemes</h2>
<p>Light, dark, pure black and a high-contrast variant all clear WCAG AAA for body text (≥ 7:1). Pure black helps light-sensitive users, dark suits night reading, light suits bright rooms.</p>
<p>Font size, line height and page margins are each adjustable. Line height is the neglected one — for low-vision readers, cramped leading hurts more than a small font.</p>

<h2>Paragraph pause: typography for the ear</h2>
<p>Visual layout solves the eye's problem; paragraph pause solves the ear's. The gap between paragraphs is set independently — longer gives content a sense of division, shorter reads as more continuous.</p>
<p>Audiobook people call it breathing room; in long documents it is distinguishability. The same material at different pause lengths creates a completely different cognitive load.</p>

<h2>Export: extend accessibility beyond the desk</h2>
<p>Chapters generated at home export as MP3, one track per chapter, with subtitles as SRT or LRC in the same pass. Copy them to a phone or another player and keep listening on the move.</p>
<p>That turns "reading only at the computer" into "listening whenever", with no dependency on an account or cloud state — the exports are local files.</p>

<figure style="margin:28px 0">
  <video controls preload="metadata" poster="{{ site.baseurl }}/assets/video/scenes/s07-accessibility.jpg" playsinline style="width:100%;max-width:340px;border-radius:14px;display:block;margin:0 auto" aria-label="50-second vertical clip: listen with eyes closed, or let the text light up in step with the voice.">
    <source src="{{ site.baseurl }}/assets/video/scenes/s07-accessibility.mp4" type="video/mp4">
    <track kind="subtitles" src="{{ site.baseurl }}/assets/video/scenes/s07-accessibility.zh.vtt" srclang="zh" label="Chinese" default>
      <p>Your browser cannot play inline video; <a href="{{ site.baseurl }}/assets/video/scenes/s07-accessibility.mp4">download the MP4</a> instead.</p>
  </video>
  <figcaption style="text-align:center;font-size:0.85rem;color:var(--ink-soft);margin-top:10px">50-second vertical clip: listen with eyes closed, or let the text light up in step with the voice.</figcaption>
</figure>

<h2>Art brief and clip notes</h2>
<div class="callout">
  <p><strong>Image one</strong>: the four themes side by side on the same page, each annotated with its use case and contrast ratio.</p>
  <p><strong>Image two</strong>: a close crop of the focus ring with an arrow marking where focus currently is.</p>
  <p><strong>Footage</strong>: <code>assets/video/scenes/s07-accessibility.mp4</code> (source <code>视频/中文/50秒/Z50-02_读屏眼涩.mp4</code>).</p>
  <p><strong>Edit note</strong>: best as a keyboard-only screen recording — 15 seconds showing key prompts and interface response with no cursor anywhere on screen. The absence of a pointer is itself the accessibility message.</p>
</div>

      <p class="related-reading">Related reading: <a href="{{ site.baseurl }}/articles/long-document-audio-resume-reliability.en/">Long documents that fail midway</a>, <a href="{{ site.baseurl }}/articles/export-chapters-to-phone.en/">Export chapters to your phone</a>, <a href="{{ site.baseurl }}/articles/low-vision-elderly-reading-assistant.en/">Large-type reading with synced voice</a>.</p>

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
