---
layout: default
title: "Multi-Role Dubbing: One Script Table Holds Every Voice"
description: "The risk in serialised fiction is not a shortage of voices but losing track of who owns which. Write character:line, lock one voice per role, export in batch."
lang: en
hreflang_zh: "/articles/multi-role-dubbing-one-script-table/"
og_title: "A Multi-Role Dubbing Workflow: Script Table, Voice Cards, Export by Role"
og_description: "Character consistency is a project management problem, not an aesthetic one. Of the Voice Studio's four modes, game dubbing and text narration carry most fiction work."
---

<section class="page-hero">
  <div class="container">
    <p class="eyebrow"><span class="dot" aria-hidden="true"></span> Scenario · Audiobook and serialised fiction studios</p>
    <h1>Multi-Role Dubbing in a Fiction Studio: One Script Table Holds Every Voice</h1>
    <p>A client changes one line and plenty of workflows re-export everything. Not because it is technically necessary, but because the file has no concept of a character, so the only option is to redo the package.</p>
  </div>
</section>

<section class="page-body">
  <div class="container">
    <div class="prose">

<div class="callout">
  <p><strong>Who this is for</strong>: small studios and freelancers producing multi-role serialised fiction, radio-play excerpts and short-form drama dubbing.</p>
  <p><strong>Related searches</strong>: multi-role dubbing tool, serialised fiction production, character voice assignment, batch script to speech.</p>
</div>

<h2>The root cause is file structure, not voice count</h2>
<p>Three hundred voices sounds like plenty. What actually derails a multi-role project is never "I cannot find a voice" — it is that <strong>the mapping between character and voice never becomes a file</strong>.</p>
<p>When lines exist as loose paragraphs and the voice is picked by hand each time, the third revision produces three familiar accidents: a supporting character's voice has been swapped, narration and protagonist have crossed over, and a line from the previous version went missing without anyone noticing.</p>

<h2>Step one: write the script as "character: line"</h2>
<p>This is the only place in the workflow that needs manual discipline, and it pays back the most. One line per row, uniform format: <code>character: line</code>.</p>
<p>Once standardised, the scope of any change becomes visible. A client says "line twelve has changed" and you locate the character and row within a second; the Voice Studio can also assign voices by character name automatically instead of one click per sentence.</p>
<p>Put the rule in your intake template so clients submit in that format. Ten minutes explaining it upfront saves three rounds of rework.</p>

<h2>Step two: build a voice card per character</h2>
<p>A voice card holds character name, voice name, rate, pitch and pause. All four settings can be set independently in the interface today.</p>
<p>Why write a card instead of remembering? Because these projects rarely finish with the same person who started them. A card lets a new colleague reproduce the same voice in ten minutes rather than guessing at "sounds about right".</p>
<p>One practical trick for choosing voices: filter by language, then by country or region, then audition what remains. Scrolling a list of three hundred is slow; regional grouping cuts the candidates to a dozen.</p>

<h2>Step three: export by character or by line</h2>
<p>The export layout determines what post-production can do. By-line export suits line-accurate alignment and one-for-one replacement; by-character export suits stem mixing. Export can also generate SRT or LRC subtitles aligned to the audio.</p>
<p>Filenames should carry the character name and an index, for example <code>EP03_GuardA_007.mp3</code>. That naming gets read as tracks by editing software and removes a manual matching pass.</p>

<h2>Four modes in the Voice Studio; two you will use</h2>
<p>The Voice Studio offers four modes: language learning, game dubbing, text narration and accessible reading. In fiction production the two that matter are <strong>game dubbing</strong> (assign a voice per character) and <strong>text narration</strong> (straight through, no character structure).</p>
<p>An episode with narration plus three characters wants game dubbing. A single-narrator piece is easier in text narration. Choosing wrong throws no error, but it makes the export structure awkward.</p>

<h2>On revision, re-render only what moved</h2>
<p>This is the real value of the whole setup. Once the script table is standardised and the voices are locked, a revision round re-renders only the changed lines or chapters and every other file stays as it is. The responsiveness a client perceives usually comes from you not doing the parts that do not need doing.</p>

<figure style="margin:28px 0">
  <video controls preload="metadata" poster="{{ site.baseurl }}/assets/video/scenes/s02-audiobook-studio.jpg" playsinline style="width:100%;max-width:340px;border-radius:14px;display:block;margin:0 auto" aria-label="50-second vertical clip: voices grouped by language and region, auditioned before selection.">
    <source src="{{ site.baseurl }}/assets/video/scenes/s02-audiobook-studio.mp4" type="video/mp4">
    <track kind="subtitles" src="{{ site.baseurl }}/assets/video/scenes/s02-audiobook-studio.zh.vtt" srclang="zh" label="Chinese" default>
      <p>Your browser cannot play inline video; <a href="{{ site.baseurl }}/assets/video/scenes/s02-audiobook-studio.mp4">download the MP4</a> instead.</p>
  </video>
  <figcaption style="text-align:center;font-size:0.85rem;color:var(--ink-soft);margin-top:10px">50-second vertical clip: voices grouped by language and region, auditioned before selection.</figcaption>
</figure>

<h2>Art brief and clip notes</h2>
<div class="callout">
  <p><strong>Image one</strong>: a real script table, redacted — character on the left, line on the right — annotated with the one-line-per-row rule.</p>
  <p><strong>Image two</strong>: three voice cards side by side (narrator, lead, supporting), showing how the four parameters are pinned.</p>
  <p><strong>Footage</strong>: <code>assets/video/scenes/s02-audiobook-studio.mp4</code> (source <code>视频/中文/50秒/Z50-05_音色自由.mp4</code>).</p>
  <p><strong>Edit note</strong>: the closest footage is actually the Voice Studio clip (<code>Z50-08_配音工坊.mp4</code>), but it is assigned to the games scenario. For a fiction-specific short, cut 12–15 seconds of the character assignment from <code>视频/中文/3分钟/Z180-05_内容创作.mp4</code> and picture-in-picture it over the script table.</p>
</div>

      <p class="related-reading">Related reading: <a href="{{ site.baseurl }}/articles/audiobook-cost-per-word-vs-local-render.en/">The cost structure of long audiobooks</a>, <a href="{{ site.baseurl }}/articles/long-form-audiobook-voice-consistency.en/">Twenty chapters, one narrator</a>, <a href="{{ site.baseurl }}/articles/game-dialogue-voice-casting-and-naming.en/">Casting and naming from script table to engine</a>.</p>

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
