---
layout: default
title: "ACX Audio Requirements: What the Export Covers, What You Still Owe"
description: "ACX wants 192 kbps 44.1 kHz mono MP3, RMS between -23 and -18 dB, peaks under -3 dB, one file per chapter, credits and room tone. An export gives you the chapters; the rest is post-production."
lang: en
hreflang_zh: "/articles/acx-audio-specs/"
og_title: "ACX Audio Requirements as a Checklist, and the Four Gaps Nobody Warns You About"
og_description: "Chaptered export solves the file-structure half of ACX compliance. Loudness, peaks, head and tail room tone, and credits are still yours to fix before upload."
---

<section class="page-hero">
  <div class="container">
    <p class="eyebrow"><span class="dot" aria-hidden="true"></span> Reference · Audiobook delivery specifications</p>
    <h1>ACX Audio Requirements: What the Export Covers, and What You Still Owe</h1>
    <p>Every rejection we have heard about came from the same place: treating the export as the deliverable. Splitting a book into chapters is the part software does well. Loudness, peaks and credits are the part it does not do at all.</p>
  </div>
</section>

<section class="page-body">
  <div class="container">
    <div class="prose">

<div class="callout">
  <p><strong>Who this is for</strong>: independent authors and small studios producing an audio edition themselves, delivering to ACX/Audible or to another retail platform with similar technical requirements.</p>
  <p><strong>Related searches</strong>: ACX audio requirements, audiobook loudness RMS -23 dB -18 dB, peak level -3 dB, noise floor -60 dB, 192 kbps 44.1 kHz mono, one file per chapter, audiobook opening and closing credits.</p>
</div>

<p>A specification is only useful if you can check it mechanically. The problem with audiobook delivery specs is not that they are secret — they are published. The problem is that half of them describe properties of the <em>audio</em>, and the tools people reach for first only produce <em>files</em>.</p>
<p>So this page is split the same way: the spec sheet as a checklist, and then the honest account of which items a chaptered export hands you and which ones you still have to do.</p>

<h2>The spec sheet, as a checklist</h2>
<p>The requirements below summarise the technical guidance ACX publishes for audio submissions. Platforms revise their help pages, and the retail sample rules in particular have changed more than once, so verify each line against the current ACX help page before your first delivery rather than trusting a blog post — including this one.</p>

<table style="width:100%;border-collapse:collapse;font-size:0.92rem;margin:18px 0">
  <thead>
    <tr style="text-align:left;border-bottom:1px solid rgba(16,23,38,0.18)">
      <th style="padding:8px 10px">Item</th>
      <th style="padding:8px 10px">Requirement</th>
      <th style="padding:8px 10px">How you verify it</th>
    </tr>
  </thead>
  <tbody>
    <tr style="border-bottom:1px solid rgba(16,23,38,0.08)">
      <td style="padding:8px 10px">Container</td>
      <td style="padding:8px 10px">MP3</td>
      <td style="padding:8px 10px">Exported file extension and codec</td>
    </tr>
    <tr style="border-bottom:1px solid rgba(16,23,38,0.08)">
      <td style="padding:8px 10px">Sample rate</td>
      <td style="padding:8px 10px">44.1 kHz</td>
      <td style="padding:8px 10px">Export settings, then re-open the file and check properties</td>
    </tr>
    <tr style="border-bottom:1px solid rgba(16,23,38,0.08)">
      <td style="padding:8px 10px">Channels</td>
      <td style="padding:8px 10px">Mono</td>
      <td style="padding:8px 10px">Same place — a stereo export is a common silent failure</td>
    </tr>
    <tr style="border-bottom:1px solid rgba(16,23,38,0.08)">
      <td style="padding:8px 10px">Bitrate</td>
      <td style="padding:8px 10px">192 kbps or higher, constant</td>
      <td style="padding:8px 10px">File properties; variable bitrate gets flagged</td>
    </tr>
    <tr style="border-bottom:1px solid rgba(16,23,38,0.08)">
      <td style="padding:8px 10px">Loudness</td>
      <td style="padding:8px 10px">RMS between −23 dB and −18 dB</td>
      <td style="padding:8px 10px"><strong>Loudness meter required</strong> — not visible in file properties</td>
    </tr>
    <tr style="border-bottom:1px solid rgba(16,23,38,0.08)">
      <td style="padding:8px 10px">Peak</td>
      <td style="padding:8px 10px">Below −3 dB</td>
      <td style="padding:8px 10px">Meter, on the loudest chapter, not the average one</td>
    </tr>
    <tr style="border-bottom:1px solid rgba(16,23,38,0.08)">
      <td style="padding:8px 10px">Noise floor</td>
      <td style="padding:8px 10px">No higher than −60 dB</td>
      <td style="padding:8px 10px">Meter on a silent passage</td>
    </tr>
    <tr style="border-bottom:1px solid rgba(16,23,38,0.08)">
      <td style="padding:8px 10px">Segmentation</td>
      <td style="padding:8px 10px">One file per chapter or section</td>
      <td style="padding:8px 10px">File count against your table of contents</td>
    </tr>
    <tr style="border-bottom:1px solid rgba(16,23,38,0.08)">
      <td style="padding:8px 10px">Head and tail</td>
      <td style="padding:8px 10px">Roughly 0.5–1 s of silence at each end</td>
      <td style="padding:8px 10px">Waveform view; listen to the first and last second</td>
    </tr>
    <tr>
      <td style="padding:8px 10px">Credits</td>
      <td style="padding:8px 10px">Opening and closing credits, spoken</td>
      <td style="padding:8px 10px">Read the first and last 20 seconds of file one and the last file</td>
    </tr>
  </tbody>
</table>

<h2>Why "one file per chapter" is a specification, not a preference</h2>
<p>A single nine-hour MP3 is technically audio and practically unusable: the listener cannot jump to chapter four, the store cannot build a chapter list, and a single defect anywhere in the file means re-uploading the whole thing.</p>
<p>More importantly for you, per-chapter files are what make <em>revisions</em> cheap. Change one paragraph, re-export one chapter, re-upload one chapter. With a monolithic file, every change is a full pass — and if a platform's spec changes, you rebuild the entire package instead of re-running one export with different settings. This is the same argument as <a href="{{ site.baseurl }}/articles/audiobook-delivery-file-structure.en/">getting the file structure right before chasing delivery specs</a>, and it applies whether the destination is ACX or an internal archive.</p>

<h2>What a chaptered export actually hands you</h2>
<p>In Ebook Voice Player, importing the manuscript and choosing per-chapter export produces three things that map onto the spec sheet above: a file count that matches the detected chapter list, MP3s carrying ID3v2.4 chapter marks and cover art, and — from the same pass — SRT or LRC subtitles if you want a companion text track.</p>
<p>That covers the segmentation row, the container row, and gives you a filename scheme that sorts correctly if you zero-pad the numbers. It is a real head start, and it is the half of the checklist that is tedious rather than difficult.</p>

<h2>The four things it does not do</h2>
<p>This is the part worth reading twice, because it is where deliveries fail.</p>

<p><strong>One: loudness and peaks.</strong> An export is not a mastered file. RMS between −23 and −18 dB and peaks under −3 dB are measured properties of the resulting audio, and they need a loudness meter plus a normalisation pass. A chapter that mixes English and a long list of short sentences can sit measurably louder than the one before it — that is the material, not a defect. Treat normalisation as post-production, always.</p>

<p><strong>Two: head and tail silence.</strong> Recorded narration starts with the narrator's room tone; a synthesised file simply starts. If the spec asks for half a second to a second of silence at each end, that is an edit you add, not something the synthesiser emits. It is a five-second fix per file with any audio editor — and it is the single most commonly skipped item on the list.</p>

<p><strong>Three: credits.</strong> Opening credits are spoken text, not metadata. No export can know your author name, your narrator name, or the copyright line you want. You write them into the manuscript as the first and last sections, then they export like any other chapter. Doing it this way also gets you the closing credit in the right place instead of appended to the final chapter's audio.</p>

<p><strong>Four: the retail sample.</strong> Platforms take a short sample from your audio. If your opening credit runs long, the sample may be mostly credit. Decide which passage should be heard first and check what the sample actually contains.</p>

<h2>A credits block you can paste into the manuscript</h2>
<pre style="overflow-x:auto;background:rgba(16,23,38,0.06);padding:14px 16px;border-radius:10px;font-size:0.86rem;line-height:1.6">Opening:
[Book title]
[Subtitle, if any]
Written by [Author]
Narrated by [Narrator]

Closing:
End of [Book title], written by [Author].
[Copyright line, if you use one]</pre>
<p>Two practical notes. Keep the narrator name consistent with whatever name you use on the store page, because it is what listeners search for. And if you produce several books, put this block in a template before import — retyping it per book is how the wrong author name ends up in a finished file.</p>

<h2>Five checks before you upload</h2>
<p><strong>One.</strong> File count equals chapter count. A missing chapter is nearly always one chapter absorbed into the previous one during detection.</p>
<p><strong>Two.</strong> Loudness measured on at least three chapters, chosen as the quietest, the loudest, and one in the middle.</p>
<p><strong>Three.</strong> Peak checked on the loudest chapter. A chapter that passes at average level can still clip on a single emphatic sentence.</p>
<p><strong>Four.</strong> First and last second of file one and of the last file, listened to. Truncation and swallowed words surface at boundaries first.</p>
<p><strong>Five.</strong> Filename sort order in a plain file browser, not in your editor. If chapter ten lands next to chapter one, the numbering is not zero-padded and the upload may be assembled in the wrong order.</p>

<div class="callout">
  <p><strong>Stated plainly</strong>: Ebook Voice Player produces chaptered MP3s with embedded chapter markers and optional subtitles. It does not master audio to a delivery specification. Loudness, peaks, boundary silence and credits are yours to fix, and this page exists because that gap is where first deliveries get rejected.</p>
</div>

      <p class="related-reading">Related reading: <a href="{{ site.baseurl }}/articles/audiobook-delivery-file-structure.en/">Get the file structure right before delivery specs</a>, <a href="{{ site.baseurl }}/articles/self-published-audiobook-first-sample.en/">A first audiobook sample for indie authors</a>, <a href="{{ site.baseurl }}/articles/audiobook-cost-per-word-vs-local-render.en/">Per-word pricing punishes long audiobooks</a>, <a href="{{ site.baseurl }}/articles/long-form-audiobook-voice-consistency.en/">Twenty chapters, one narrator</a>.</p>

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
