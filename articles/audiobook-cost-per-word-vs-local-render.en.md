---
layout: default
title: "Audiobook TTS Cost: Per-Word Pricing and Revisions"
description: "Cloud TTS bills by word, then again by revision. A 300,000-word book revised three times costs three times — unless you change what you pay for."
lang: en
hreflang_zh: "/articles/audiobook-cost-per-word-vs-local-render/"
og_title: "The Cost Structure of Long Audiobooks: Word Quota vs Revision Rounds"
og_description: "On a per-character platform, cost = words × versions. That formula explains why the third revision, not the recording, is where long projects lose control."
---

<section class="page-hero">
  <div class="container">
    <p class="eyebrow"><span class="dot" aria-hidden="true"></span> Scenario · Audiobook and serialised fiction studios</p>
    <h1>Per-Word Pricing Punishes Long Audiobooks: Count Revision Rounds, Not Just Words</h1>
    <p>A 300,000-word manuscript revised three times costs three times as much on a per-character platform. That is not an efficiency problem, it is a cost structure problem — and structure does not yield to working faster.</p>
  </div>
</section>

<section class="page-body">
  <div class="container">
    <div class="prose">

<div class="callout">
  <p><strong>Who this is for</strong>: studio leads producing long-form audiobooks and serialised fiction, and the people who have to quote the cost to a client.</p>
  <p><strong>Related searches</strong>: audiobook production cost, TTS per-word pricing, long-form audiobook production, audiobook revisions.</p>
</div>

<h2>Start with the formula</h2>
<p>Producing on a cloud TTS platform costs roughly <strong>total = words × unit price × versions</strong>. All three factors multiply, so doubling any one doubles the bill.</p>
<p>Word count comes from the book. Unit price comes from the platform. The only factor a studio controls is the number of versions — and that is exactly the one that runs away. A client tweaking one line, an editor rephrasing a passage, an author adding a chapter: each one is a new version.</p>

<h2>Why revision cost deserves more attention than recording cost</h2>
<p>Recording cost is predictable: words divided by unit price, calculated once. Revision cost is not. A 300,000-word novel typically goes through three to five rounds, and some projects reach eight.</p>
<p>If every round re-renders the whole book, round five costs five times round one. By that point the project is no longer optimising for profit, only for limiting the loss.</p>
<p>The real fix is not a lower unit price. It is making a revision touch only the part that changed.</p>

<h2>Replace "re-render the book" with "re-render the chapter"</h2>
<p>Ebook Voice Player splits the book into chapters on import and exports one track per chapter. Change chapter seven and only chapter seven is re-rendered; every other audio file is untouched.</p>
<p>The effect on cost is an order of magnitude. Take a twenty-chapter book where a revision touches two chapters: re-rendering everything costs 100%, re-rendering by chapter costs 10%.</p>
<p>There is a second layer. Synthesis is cached in the local audio library, content-addressed, on a 2 GB quota with LRU eviction. Unchanged passages are not requested again even on replay, so day-to-day previewing generates almost no new synthesis.</p>

<h2>On "free", stated precisely</h2>
<p>The app itself imposes no word quota and does not charge per character. Synthesis runs through the online speech channel built into the system, so there is no top-up on some platform before you can spend characters. That is a different model from cloud TTS platforms that ask you to register, buy a plan and pay per million characters.</p>
<p>It is not "fully offline synthesis" either. Neural voices still need a network request, and text is sent to that service to generate speech. If a project has requirements about that path, a compatible self-hosted endpoint can be configured in settings. Saying this precisely survives scrutiny better than saying "free".</p>

<h2>Three suggestions when quoting a client</h2>
<p>First, list synthesis and revision separately in the quote. State how many rounds are included and how extras are priced, before work starts.</p>
<p>Second, put "per-chapter re-rendering" into the delivery notes. A client who knows a change touches one chapter is far more willing to accept additions.</p>
<p>Third, record the parameters — voice, rate, pause — in the project file. When the third version lands on someone new, that line saves an entire round of rework.</p>

<figure style="margin:28px 0">
  <video controls preload="metadata" poster="{{ site.baseurl }}/assets/video/scenes/s02-audiobook-studio.jpg" playsinline style="width:100%;max-width:340px;border-radius:14px;display:block;margin:0 auto" aria-label="50-second vertical clip: audition a voice before committing, filtered by language and region.">
    <source src="{{ site.baseurl }}/assets/video/scenes/s02-audiobook-studio.mp4" type="video/mp4">
    <track kind="subtitles" src="{{ site.baseurl }}/assets/video/scenes/s02-audiobook-studio.zh.vtt" srclang="zh" label="Chinese" default>
      <p>Your browser cannot play inline video; <a href="{{ site.baseurl }}/assets/video/scenes/s02-audiobook-studio.mp4">download the MP4</a> instead.</p>
  </video>
  <figcaption style="text-align:center;font-size:0.85rem;color:var(--ink-soft);margin-top:10px">50-second vertical clip: audition a voice before committing, filtered by language and region.</figcaption>
</figure>

<h2>Art brief and clip notes</h2>
<div class="callout">
  <p><strong>Image one</strong>: a cost comparison bar chart — same twenty chapters, two revised — showing whole-book re-render at 100% against per-chapter at 10%.</p>
  <p><strong>Image two</strong>: the export folder with only the revised chapter's timestamp updated and everything else unchanged.</p>
  <p><strong>Footage</strong>: <code>assets/video/scenes/s02-audiobook-studio.mp4</code> (source <code>视频/中文/50秒/Z50-05_音色自由.mp4</code>).</p>
  <p><strong>Edit note</strong>: the source is about auditioning voices and connects only weakly to cost. For a short, take 15 seconds from the parameter-locking section of <code>视频/中文/3分钟/Z180-05_内容创作.mp4</code> and pair it with a caption card reading "change one chapter, re-render one chapter".</p>
</div>

      <p class="related-reading">Related reading: <a href="{{ site.baseurl }}/articles/multi-role-dubbing-one-script-table.en/">Multi-role dubbing from one script table</a>, <a href="{{ site.baseurl }}/articles/long-form-audiobook-voice-consistency.en/">Twenty chapters, one narrator</a>, <a href="{{ site.baseurl }}/articles/audiobook-delivery-file-structure.en/">File structure before delivery specs</a>.</p>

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
