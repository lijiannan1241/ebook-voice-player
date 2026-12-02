---
layout: default
title: "Get the File Structure Right Before Delivery Specs"
description: "Sample rate, bitrate and loudness targets keep moving. One thing you can settle first: one audio file per chapter, one subtitle beside it, a manifest."
lang: en
hreflang_zh: "/articles/audiobook-delivery-file-structure/"
og_title: "Audiobook Delivery Structure: Chapter Tracks, Subtitles, Manifest"
og_description: "Specs change, structure does not. Build the structure once and a spec change means a re-export, not a re-organisation of every asset."
---

<section class="page-hero">
  <div class="container">
    <p class="eyebrow"><span class="dot" aria-hidden="true"></span> Scenario · Self-publishing and independent authors</p>
    <h1>Get the File Structure Right Before You Chase Delivery Specs</h1>
    <p>Sample rate, bitrate and loudness targets move every few years. "One file per chapter, one subtitle per audio, numbered filenames" has not moved in a decade.</p>
  </div>
</section>

<section class="page-body">
  <div class="container">
    <div class="prose">

<div class="callout">
  <p><strong>Who this is for</strong>: authors and small producers delivering to a platform, or distributing directly.</p>
  <p><strong>Related searches</strong>: audiobook delivery file structure, export by chapter, SRT LRC subtitle export, audiobook upload checklist.</p>
</div>

<h2>Specs belong to someone else; structure belongs to you</h2>
<p>Technical requirements differ between platforms and get revised. If every spec change forces you to reorganise your assets, the problem is not the spec — it is the structure.</p>
<p>With the structure right, a spec change is a re-export with different settings: sources are intact, chapters are intact, naming is intact. With everything already flattened together, the only option is manual rebuilding.</p>
<p>This structure is not only for retail platforms. When the recipient is an internal library, a training archive or a course pack, the technical requirements get looser — but naming and the manifest cost nothing to keep and save everything later. Only the numbering scheme changes, not the thinking. For where the boundaries sit in a public-sector deployment, see <a href="{{ site.baseurl }}/articles/intranet-document-to-speech-compliance.en/">the compliance review walkthrough</a>.</p>

<h2>What the structure looks like</h2>
<pre style="overflow-x:auto;background:rgba(16,23,38,0.06);padding:14px 16px;border-radius:10px;font-size:0.86rem;line-height:1.6">book-title/
├── 01_foreword.mp3
├── 01_foreword.srt
├── 02_ch01_the-start.mp3
├── 02_ch01_the-start.srt
├── 03_ch02_the-fork.mp3
├── 03_ch02_the-fork.srt
└── manifest.csv</pre>
<p>Three rules: zero-padded numbers so sorting is correct, titles retained so humans can verify, audio and subtitle sharing a name so players pair them automatically.</p>
<p><code>manifest.csv</code> is the piece most people leave out. Its job is a mechanical pre-upload check: file count, total duration, missing chapters — all visible at a glance.</p>

<h2>How per-chapter export works in practice</h2>
<p>In Ebook Voice Player, import the manuscript, verify the detected chapters in the sidebar contents panel, then choose per-chapter tracks at export and tick the subtitle format (SRT or LRC). Whole-book export stays available for sample chapters and internal review.</p>
<p>Exported MP3s carry ID3v2.4 chapter marks and cover art. Many players and car head units read that metadata and show the chapter title instead of "track 03".</p>

<h2>Three checks before you upload</h2>
<p><strong>One: chapter count matches the contents list.</strong> Compare exported files against your manuscript's chapter count. A missing chapter usually means one chapter was merged into the previous one during chapter detection.</p>
<p><strong>Two: duration roughly matches word count.</strong> A chapter that runs far short for its length is usually truncated content — common with PDF columns and tables.</p>
<p><strong>Three: audition thirty seconds at each end.</strong> The opening reveals swallowed words; the ending reveals truncation. Both faults surface at the boundaries first.</p>

<h2>The overlooked problem: inconsistent loudness</h2>
<p>A side effect of chapter tracks is that chapters can sound different in volume, especially where the manuscript mixes languages or one chapter is full of short sentences. That is a property of the material, not a synthesis defect.</p>
<p>Handle it with a single loudness normalisation pass in post, against the target the platform specifies. The tool generates and exports; normalisation is still post-production. Do not expect the export to be compliant on its own.</p>

<figure style="margin:28px 0">
  <video controls preload="metadata" poster="{{ site.baseurl }}/assets/video/scenes/s03-self-publishing.jpg" playsinline style="width:100%;max-width:340px;border-radius:14px;display:block;margin:0 auto" aria-label="50-second vertical clip: one file for the book, or chapter tracks, with subtitles generated at the same time.">
    <source src="{{ site.baseurl }}/assets/video/scenes/s03-self-publishing.mp4" type="video/mp4">
    <track kind="subtitles" src="{{ site.baseurl }}/assets/video/scenes/s03-self-publishing.zh.vtt" srclang="zh" label="Chinese" default>
      <p>Your browser cannot play inline video; <a href="{{ site.baseurl }}/assets/video/scenes/s03-self-publishing.mp4">download the MP4</a> instead.</p>
  </video>
  <figcaption style="text-align:center;font-size:0.85rem;color:var(--ink-soft);margin-top:10px">50-second vertical clip: one file for the book, or chapter tracks, with subtitles generated at the same time.</figcaption>
</figure>

<h2>Art brief and clip notes</h2>
<div class="callout">
  <p><strong>Image one</strong>: the directory tree above as a real export folder, with the book title redacted.</p>
  <p><strong>Image two</strong>: <code>manifest.csv</code> in a spreadsheet view, highlighting the file count, total duration and missing-chapter columns.</p>
  <p><strong>Footage</strong>: <code>assets/video/scenes/s03-self-publishing.mp4</code> (source <code>视频/中文/50秒/Z50-06_带走听.mp4</code>).</p>
  <p><strong>Edit note</strong>: this clip already carries three aligned messages — whole book, chapter tracks, subtitles together — so it cuts straight to a 15-second vertical. Add a caption card at 0–5 s reading "one file per chapter, one subtitle per audio".</p>
</div>

      <p class="related-reading">Related reading: <a href="{{ site.baseurl }}/articles/self-published-audiobook-first-sample.en/">A first audiobook sample for indie authors</a>, <a href="{{ site.baseurl }}/articles/docx-batch-to-audiobook-chapters.en/">Batch DOCX to chapter tracks</a>, <a href="{{ site.baseurl }}/articles/multilingual-audiobook-voice-matrix.en/">The voice matrix for multilingual editions</a>.</p>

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
