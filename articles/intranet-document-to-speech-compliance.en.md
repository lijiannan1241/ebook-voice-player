---
layout: default
title: "Intranet Document-to-Speech: Passing a Compliance Review"
description: "Most document-to-audio projects fail on due diligence, not technology. Split import, synthesis and export, and say plainly what needs the network."
lang: en
hreflang_zh: "/articles/intranet-document-to-speech-compliance/"
og_title: "Document-to-Speech Under Compliance Review: Three Stages, Six Questions"
og_description: "Import and parsing, speech synthesis, export and archiving — where each boundary sits, the six questions a review panel should ask, and a ten-page pilot that answers them."
---

<section class="page-hero">
  <div class="container">
    <p class="eyebrow"><span class="dot" aria-hidden="true"></span> Scenario · Public sector and document archiving</p>
    <h1>Passing a Compliance Review for Intranet Document-to-Speech: Separate the Three Stages</h1>
    <p>What stalls these projects is rarely the technology. It is the review. And the review usually stalls because the workflow gets described as one indivisible action — claim "it all stays local" and the first follow-up question breaks it; claim "it all goes to the cloud" and you are out of the room.</p>
  </div>
</section>

<section class="page-body">
  <div class="container">
    <div class="prose">

<div class="callout">
  <p><strong>Who this is for</strong>: IT, records and training teams who need policy documents, training material and meeting minutes turned into audio.</p>
  <p><strong>Related searches</strong>: document to speech on an intranet, offline document reader, local library no upload, enterprise document audio.</p>
</div>

<h2>Why this request always lands in review</h2>
<p>Turning an 80-page policy compilation into audio has not been technically hard for years. What is hard is answering three questions: where did the file go, who can reach it, and can we reconstruct what happened afterwards.</p>
<p>The problem is framing. Describe "document to speech" as a single action and the only honest answer is "we used service X" — which is the answer most likely to be rejected. What survives review is a three-stage description where each stage has a stated boundary.</p>

<h2>Stage one: import and parsing, entirely on the machine</h2>
<p>Opening the document, detecting chapters, extracting body text and building a table of contents all happen in local memory and a local database. Ebook Voice Player keeps the library, chapters, paragraphs and reading position in a local SQLite file, and writes audio cache to a local folder — <code>%LOCALAPPDATA%\EbookVoice</code> by default, relocatable to another drive through an environment variable.</p>
<p>That answers "where did the file go": the source is not uploaded, and the parsing output stays on the machine. Supported inputs include EPUB, text-layer PDF, DOCX, DOC, RTF, TXT, HTML, FB2, ODT, MOBI, AZW3, KFX and ZIP; DOCX and PDF are the two that matter most here.</p>
<p>One boundary is worth stating up front: PDF parsing reads the text layer only. A scanned document comes in as empty text. That is a capability limit, not a fault.</p>

<h2>Stage two: synthesis, online by default, replaceable</h2>
<p>Neural voices call an online speech service by default, and the text is sent to that service to generate audio. This is the only stage that needs the network, and the one a review panel cares about. The accurate statement is that <strong>the text is used to synthesise speech only — not for training, not retained by the third party</strong>. Not "fully offline", not "the text never leaves".</p>
<p>If the organisation runs its own compatible endpoint, the synthesis endpoint can be replaced in settings so text does not cross the intranet boundary. In practice this decides whether a project gets funded at all: not whether the tool can work offline, but whether synthesis requests can be governed.</p>
<p>With no network the app falls back to the built-in Windows <code>System.Speech</code> engine — few voices, obviously mechanical, but it speaks. Fine for a smoke test, not for a deliverable.</p>

<h2>Stage three: export and archiving, the files belong to you</h2>
<p>Finished audio exports as a whole book or one track per chapter, with subtitles as SRT or LRC. MP3 output carries ID3v2.4 chapter marks and cover art. Files land on local disk and are distributed by the organisation, with no account system in the path.</p>
<p>This stage pays off at acceptance: the deliverable is a set of predictably named files, not "an audio clip inside some system". The latter becomes a black box the moment staff change or the vendor goes away.</p>
<p>The naming rules do not need inventing. Audiobook delivery already has a workable pattern — one file per chapter, audio and subtitle files paired by name, a manifest in the same bundle — and swapping the retail specs for the organisation's own numbering is all it takes. <a href="{{ site.baseurl }}/articles/audiobook-delivery-file-structure.en/">The delivery file structure for audiobooks</a> lays it out. Public-sector archiving and commercial release run into the same problem here: three years on, someone should be able to find chapter twelve from the filename alone instead of scrubbing a player.</p>

<h2>The six questions a review panel should ask</h2>
<div class="table-scroll"><table class="facts-table">
  <caption>Self-check by stage</caption>
  <thead><tr><th>Stage</th><th>Question</th><th>Answer for this product</th></tr></thead>
  <tbody>
    <tr><td>Import</td><td>Does the source file leave the machine?</td><td>No — parsing and library are local</td></tr>
    <tr><td>Import</td><td>Can it read scanned documents?</td><td>No — PDF parsing does no OCR</td></tr>
    <tr><td>Synthesis</td><td>Who receives the text?</td><td>The online speech service, for synthesis only</td></tr>
    <tr><td>Synthesis</td><td>Can it point at our own endpoint?</td><td>Yes, a compatible endpoint can be configured</td></tr>
    <tr><td>Export</td><td>What is the deliverable?</td><td>Local audio files plus subtitles, named per chapter</td></tr>
    <tr><td>Archive</td><td>Can we find chapter 7 in six months?</td><td>Yes — filenames carry chapter number and title</td></tr>
  </tbody>
</table></div>

<h2>Run a ten-page pilot first</h2>
<p>Do not validate on the whole compilation. Take ten pages with two or three heading levels, run the full path — import, chapter detection, listen to one chapter, export two — and record the time and output path of each step. That record supports a procurement note better than any product page.</p>
<p>One thing to be explicit about: whether this fits a classified environment depends on the organisation's own security rules and on how the synthesis endpoint is deployed. The tool makes no compliance claim either way. What this article offers is an auditable description of a workflow, not a compliance verdict.</p>

<figure style="margin:28px 0">
  <video controls preload="metadata" poster="{{ site.baseurl }}/assets/video/scenes/s01-intranet-doc-audio.jpg" playsinline style="width:100%;max-width:340px;border-radius:14px;display:block;margin:0 auto" aria-label="50-second vertical clip: the library and audio cache stay on the machine, with no account required.">
    <source src="{{ site.baseurl }}/assets/video/scenes/s01-intranet-doc-audio.mp4" type="video/mp4">
    <track kind="subtitles" src="{{ site.baseurl }}/assets/video/scenes/s01-intranet-doc-audio.zh.vtt" srclang="zh" label="Chinese" default>
      <p>Your browser cannot play inline video; <a href="{{ site.baseurl }}/assets/video/scenes/s01-intranet-doc-audio.mp4">download the MP4</a> instead.</p>
  </video>
  <figcaption style="text-align:center;font-size:0.85rem;color:var(--ink-soft);margin-top:10px">50-second vertical clip: the library and audio cache stay on the machine, with no account required.</figcaption>
</figure>

<h2>Art brief and clip notes</h2>
<div class="callout">
  <p><strong>Image one</strong>: a screenshot of the local data folder (<code>library.db</code>, <code>assets/aa/bb/</code>, <code>logs/app.log</code>) to answer "where is the file".</p>
  <p><strong>Image two</strong>: the export folder, showing chapter-named MP3s alongside SRT files — the shape of the deliverable.</p>
  <p><strong>Footage</strong>: <code>assets/video/scenes/s01-intranet-doc-audio.mp4</code> (source <code>视频/中文/50秒/Z50-07_本地无忧.mp4</code>).</p>
  <p><strong>Edit note</strong>: cut 0–3 s of the library view as an opener, then 8–13 s of the local-storage caption, into a 15-second cut for internal training portals. Do not drop the segment that says text is sent for synthesis — a review panel that later discovers the omission will treat the whole submission as selective.</p>
</div>

      <p class="related-reading">Related reading: <a href="{{ site.baseurl }}/articles/docx-batch-to-audiobook-chapters.en/">Batch DOCX to audio, one track per chapter</a>, <a href="{{ site.baseurl }}/articles/institutional-document-audio-library.en/">Building a searchable audio library from 200 policy files</a>, <a href="{{ site.baseurl }}/articles/windows-ebook-reader-tts-comparison.en/">Windows TTS readers compared</a>, <a href="{{ site.baseurl }}/articles/audiobook-delivery-file-structure.en/">delivery file structure for audiobooks</a>.</p>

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
