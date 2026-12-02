---
layout: default
title: "Casting and Naming Game Voice Lines"
description: "The fragile part of voice delivery is not audio quality, it is filenames. Fix character identity first, then batch export — or importing becomes listening."
lang: en
hreflang_zh: "/articles/game-dialogue-voice-casting-and-naming/"
og_title: "Naming Conventions for Game Voice: One Regex Saves a Whole Pass of Manual Matching"
og_description: "Character identity, index and chapter kept consistent is what lets a script consume the exports. The tool generates and exports; engine conventions stay with the project."
---

<section class="page-hero">
  <div class="container">
    <p class="eyebrow"><span class="dot" aria-hidden="true"></span> Scenario · Indie games and NPC voice</p>
    <h1>Casting and Naming Game Voice Lines: From Script Table to Engine-Ready Audio</h1>
    <p>The delivery stage rarely fails on audio quality. It fails on filenames. With no naming rule, importing means listening to every clip and guessing.</p>
  </div>
</section>

<section class="page-body">
  <div class="container">
    <div class="prose">

<div class="callout">
  <p><strong>Who this is for</strong>: programmers and technical designers wiring voice assets into Unity, Godot, Wwise or FMOD.</p>
  <p><strong>Related searches</strong>: game voice naming convention, character voice assignment, WAV export with subtitles, batch dialogue export.</p>
</div>

<h2>Define the naming before you talk about batching</h2>
<p>Batch export only works if a program can identify every file. A name like <code>guardA_final_v3_REAL.mp3</code> forces any import script to give up on matching and fall back to a human.</p>
<p>The rule does not need to be clever, only mechanical, unique and checkable. One workable scheme:</p>
<pre style="overflow-x:auto;background:rgba(16,23,38,0.06);padding:14px 16px;border-radius:10px;font-size:0.86rem;line-height:1.6">CH03_NPC_GUARD_A_007.mp3</pre>
<p>The fields are chapter, category, character, index. All caps, underscore separators, zero-padded index — those three conventions eliminate most sorting and matching faults.</p>

<h2>Character names must agree in both directions</h2>
<p>The character name in the script table and the one in the filename have to be the same string. The classic accident: the table says "Guard A" with a space, the file says <code>GUARD_A</code>, and nothing matches.</p>
<p>The fix is to fix an ASCII identity at the script stage. Add a character ID column holding <code>NPC_GUARD_A</code> and let export follow that column; the localised display name is for humans only.</p>
<p>That rule can be handed to a script as a regex, for example <code>^CH\d{2}_[A-Z]+_[A-Z0-9_]+_\d{3}\.(mp3|wav|srt)$</code>. A file that fails validation goes back for re-export and never enters the engine's asset folder.</p>

<h2>Voice assignment follows the character ID</h2>
<p>Voice Studio's game dubbing mode assigns voices per character. Assign by character ID, not display name, so renaming "Guard A" to "Gate Sentry" does not break the mapping.</p>
<p>Give each character a card: character ID, voice name, rate, pitch, pause. Once those five are settled, every later line inherits them and the character stops drifting.</p>

<h2>Subtitles: keep a fallback for alignment</h2>
<p>Generate SRT or LRC on export. Subtitles have limited direct use inside a game, but two indirect ones: text proofreading without listening through a whole segment, and an alignment baseline when localisation starts.</p>
<p>If the project will ship in several languages, subtitle files are easier to deliver first — translators work against them, and audio is generated in batches afterwards.</p>

<h2>On format: do you need WAV?</h2>
<p>Engines generally prefer WAV: lossless, no decode cost, but large. Ebook Voice Player exports primarily to MP3 (frame concatenation, ID3 chapters), so a project that requires WAV needs a conversion pass in post.</p>
<p>Say this plainly so nobody expects WAV straight out of export. The conversion is trivial, but it belongs in the production plan, not in a discovery made the week before integration.</p>

<h2>Suggested folder structure</h2>
<pre style="overflow-x:auto;background:rgba(16,23,38,0.06);padding:14px 16px;border-radius:10px;font-size:0.86rem;line-height:1.6">voice/
├── CH01/
│   ├── NPC_GUARD_A_001.mp3
│   ├── NPC_GUARD_A_001.srt
│   └── ...
├── CH02/
└── system/</pre>
<p>One folder per chapter makes updates incremental: revise a chapter's dialogue and only that folder changes, which keeps the diff readable in version control.</p>

<figure style="margin:28px 0">
  <video controls preload="metadata" poster="{{ site.baseurl }}/assets/video/scenes/s04-indie-game-voice.jpg" playsinline style="width:100%;max-width:340px;border-radius:14px;display:block;margin:0 auto" aria-label="50-second vertical clip: game dubbing mode assigns a voice per character and keeps naming consistent on export.">
    <source src="{{ site.baseurl }}/assets/video/scenes/s04-indie-game-voice.mp4" type="video/mp4">
    <track kind="subtitles" src="{{ site.baseurl }}/assets/video/scenes/s04-indie-game-voice.zh.vtt" srclang="zh" label="Chinese" default>
      <p>Your browser cannot play inline video; <a href="{{ site.baseurl }}/assets/video/scenes/s04-indie-game-voice.mp4">download the MP4</a> instead.</p>
  </video>
  <figcaption style="text-align:center;font-size:0.85rem;color:var(--ink-soft);margin-top:10px">50-second vertical clip: game dubbing mode assigns a voice per character and keeps naming consistent on export.</figcaption>
</figure>

<h2>Art brief and clip notes</h2>
<div class="callout">
  <p><strong>Image one</strong>: the naming rule broken into four annotated fields around <code>CH03_NPC_GUARD_A_007</code>.</p>
  <p><strong>Image two</strong>: a failed regex validation with the filename highlighted in red, captioned "no pass, no asset folder".</p>
  <p><strong>Footage</strong>: <code>assets/video/scenes/s04-indie-game-voice.mp4</code> (source <code>视频/中文/50秒/Z50-08_配音工坊.mp4</code>).</p>
  <p><strong>Edit note</strong>: this is technical material and does not suit an entertainment-style short. Cut a 20-second developer segment instead — six seconds of the naming diagram, six of the per-character voice panel, six of a successful import log — for developer communities and technical channels.</p>
</div>

      <p class="related-reading">Related reading: <a href="{{ site.baseurl }}/articles/indie-game-npc-voice-iteration.en/">Rewriting a line three times</a>, <a href="{{ site.baseurl }}/articles/small-team-character-voice-consistency.en/">Five characters, no voice director</a>, <a href="{{ site.baseurl }}/articles/audiobook-delivery-file-structure.en/">File structure before delivery specs</a>.</p>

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
