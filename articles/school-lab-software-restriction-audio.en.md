---
layout: default
title: "Locked-Down Computer Labs: Audio on a USB Stick"
description: "Many school labs forbid installing software, yet the lesson needs audio. Split generating from playing and the restriction stops being a wall."
lang: en
hreflang_zh: "/articles/school-lab-software-restriction-audio/"
og_title: "Audio for Restricted Classrooms: Generate First, Play Later"
og_description: "Neural synthesis needs a network; playback and distribution do not. Once exported, the classroom machine only has to play an MP3."
---

<section class="page-hero">
  <div class="container">
    <p class="eyebrow"><span class="dot" aria-hidden="true"></span> Scenario · Teaching and classroom material</p>
    <h1>Locked-Down Computer Labs: Generate at Home, Carry the Audio on a USB Stick</h1>
    <p>School lab policies rarely allow arbitrary installs, and the lesson genuinely needs audio. Split the workflow into producing and playing, and the problem stops looking unsolvable.</p>
  </div>
</section>

<section class="page-body">
  <div class="container">
    <div class="prose">

<div class="callout">
  <p><strong>Who this is for</strong>: teachers and department teams working in restricted labs or fixed multimedia rooms.</p>
  <p><strong>Related searches</strong>: cannot install software on school computers, courseware audio on USB, offline lesson audio, play MP3 on classroom PC.</p>
</div>

<h2>Two jobs, not one</h2>
<p>Making material and playing material are different tasks. They only seemed insoluble because both used to be tied to the same machine.</p>
<p>Making material needs a computer that can install software and reach the network — an office desktop or a home laptop. Playing material needs a program that reads MP3 — every classroom PC has one.</p>
<p>Separate the two and the install restriction stops being an obstacle.</p>

<h2>Production side: office or home machine</h2>
<p>Import the courseware on your own computer — DOCX, PDF and TXT all work — choose voice and rate, export MP3 and SRT. Pick the output folder yourself; the desktop is fine, or point it straight at the USB stick.</p>
<p>Be clear about the network: neural synthesis uses an online service by default, so generation needs a connection. Do that step on a connected machine, not inside the offline lab.</p>
<p>If the office network is restricted too, generate somewhere with access and copy the whole export folder afterwards. What you exported are ordinary files with no dependency on an account or cloud state.</p>

<h2>Distribution side: USB stick or shared drive</h2>
<p>Build one folder per lesson or unit and name files by purpose: <code>U4_text_reading_natural.mp3</code>, <code>U4_vocab_recognition_slow.mp3</code>. Keep subtitles beside them under the same name, to be loaded by the player when needed.</p>
<p>The USB approach is simple and reliable and does not depend on classroom networking. Its weakness is version control — put a <code>manifest.txt</code> at the root listing each file's purpose and generation date, so three months later you can still tell which version is current.</p>

<h2>Classroom side: it only has to play an MP3</h2>
<p>All the classroom machine needs is a player. The built-in Windows player, a media object embedded in Office, even a projector reading straight from USB will handle MP3.</p>
<p>For subtitles, most players load a same-named SRT. Where they do not, printing the subtitles as a handout achieves much the same thing.</p>

<h2>Three side benefits</h2>
<p><strong>One: the lesson does not depend on the network.</strong> Material is local, so it plays when the connection drops — which matters for exam listening and observed lessons.</p>
<p><strong>Two: students can take it with them.</strong> The same MP3s can go home for re-listening; software installed on a classroom PC cannot.</p>
<p><strong>Three: material is reusable.</strong> Next year's class uses the same files with no regeneration, and revisions touch one lesson only.</p>

<h2>Boundaries worth naming</h2>
<p>What you export are audio files without DRM or usage limits, which does not mean third-party copyrighted content may be redistributed. Keep home-made material to your own writing, public-domain texts, or licensed textbook excerpts.</p>
<p>Also, synthesis can mispronounce polyphonic characters and proper nouns. Spot-check names, places and subject terminology after export.</p>

<figure style="margin:28px 0">
  <video controls preload="metadata" poster="{{ site.baseurl }}/assets/video/scenes/s05-teaching-courseware.jpg" playsinline style="width:100%;max-width:340px;border-radius:14px;display:block;margin:0 auto" aria-label="50-second vertical clip: import a whole courseware package, chapters detected, exported and ready to carry away.">
    <source src="{{ site.baseurl }}/assets/video/scenes/s05-teaching-courseware.mp4" type="video/mp4">
    <track kind="subtitles" src="{{ site.baseurl }}/assets/video/scenes/s05-teaching-courseware.zh.vtt" srclang="zh" label="Chinese" default>
      <p>Your browser cannot play inline video; <a href="{{ site.baseurl }}/assets/video/scenes/s05-teaching-courseware.mp4">download the MP4</a> instead.</p>
  </video>
  <figcaption style="text-align:center;font-size:0.85rem;color:var(--ink-soft);margin-top:10px">50-second vertical clip: import a whole courseware package, chapters detected, exported and ready to carry away.</figcaption>
</figure>

<h2>The same problem in another scene</h2>
<p>Producing the material is only half of it: a student does not want ten minutes of audio, they want the one sentence they missed, repeated and slowed down. Teachers organise by lesson; learners navigate by confusion. Chaining locate, slow down and replay into a loop — with subtitles pinning the timeline — is set out in <a href="{{ site.baseurl }}/articles/intensive-listening-highlight-and-lrc.en/">the smallest closed loop for intensive listening</a>. Where a class includes a hard-of-hearing or dyslexic student, the subtitle track matters more than the audio.</p>

<h2>Art brief and clip notes</h2>
<div class="callout">
  <p><strong>Image one</strong>: the two-stage flow — office PC (generate) → USB (distribute) → classroom PC (play) — three boxes with arrows.</p>
  <p><strong>Image two</strong>: the USB folder tree with per-lesson folders and the <code>manifest.txt</code>.</p>
  <p><strong>Footage</strong>: <code>assets/video/scenes/s05-teaching-courseware.mp4</code> (source <code>视频/中文/50秒/Z50-03_格式全能.mp4</code>).</p>
  <p><strong>Edit note</strong>: a 20-second two-part short works well — screen capture of exporting at the office desk, then live footage of the stick going into a classroom PC and playing. Use the act of pulling the stick out as the transition.</p>
</div>

      <p class="related-reading">Related reading: <a href="{{ site.baseurl }}/articles/teacher-listening-material-from-wordlist.en/">Word lists to listening material in ten minutes</a>, <a href="{{ site.baseurl }}/articles/differentiated-listening-speed-tiers.en/">One text at three speeds</a>, <a href="{{ site.baseurl }}/articles/export-chapters-to-phone.en/">Export chapters to your phone</a>.</p>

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
