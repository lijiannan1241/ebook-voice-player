---
layout: default
title: "Five Characters, No Voice Director"
description: "Players remember voices more sharply than teams expect. Without a director, voice cards plus one cross-audition keep five characters from collapsing."
lang: en
hreflang_zh: "/articles/small-team-character-voice-consistency/"
og_title: "Voice Management for Small Teams: Five Cards and One Cross-Audition"
og_description: "Consistency is a project management problem, not a matter of taste. Write voice character as fields a colleague can check, and handover stops being a collapse."
---

<section class="page-hero">
  <div class="container">
    <p class="eyebrow"><span class="dot" aria-hidden="true"></span> Scenario · Indie games and NPC voice</p>
    <h1>Five Characters, No Voice Director: Keeping a Small Team's Cast Distinct</h1>
    <p>Large studios hold consistency through a voice director. A small team has no such role, but it can decompose the job into a handful of cards and one fixed listening routine.</p>
  </div>
</section>

<section class="page-body">
  <div class="container">
    <div class="prose">

<div class="callout">
  <p><strong>Who this is for</strong>: three-to-ten person teams where a designer handles audio alongside everything else.</p>
  <p><strong>Related searches</strong>: small team game voice, character voice consistency, NPC dialogue management, indie audio pipeline.</p>
</div>

<h2>Why "close enough" falls apart</h2>
<p>In a small team, voice decisions go to whoever is available — the designer today, a programmer tomorrow. Both judge "close enough", but the two judgements are not the same standard.</p>
<p>In a multi-character game this compounds: five characters chosen across three different sittings become five unrelated voices, sometimes with two that sound like the same person.</p>

<h2>Write a voice card per character</h2>
<p>A voice card needs no professional vocabulary. It needs <strong>fields someone else can check</strong>. Five are enough:</p>
<div class="table-scroll"><table class="facts-table">
  <caption>Character voice card (example)</caption>
  <thead><tr><th>Field</th><th>NPC_GUARD_A</th><th>NPC_MERCHANT</th></tr></thead>
  <tbody>
    <tr><td>Voice name</td><td>The actual voice name, never "deep male voice"</td><td>The actual voice name</td></tr>
    <tr><td>Rate</td><td>0.95× — slower, reads as steady</td><td>1.15× — faster, reads as sharp</td></tr>
    <tr><td>Pitch</td><td>Default</td><td>One step up</td></tr>
    <tr><td>Pause</td><td>Standard</td><td>Slightly shorter</td></tr>
    <tr><td>One-line persona</td><td>"Few words, short sentences"</td><td>"Talkative, answers with questions"</td></tr>
  </tbody>
</table></div>
<p>The last row is written for non-audio colleagues. When someone cannot decide how a line should be paced, that row settles it without going back to the original author.</p>

<h2>Characters must be distinguishable by rhythm, not just timbre</h2>
<p>Five characters on five different voices can still sound like one person, because rate, pause and sentence-final intonation are identical.</p>
<p>The most effective separation is not a new voice but a new rhythm: the taciturn character short sentences and long pauses, the talkative one long sentences and short pauses. Players register that difference far more strongly than a timbre change.</p>
<p>Which is why the rate and pause rows matter more than the voice name. Do not fill in only the first line.</p>

<h2>One fixed cross-audition</h2>
<p>After each batch export, run a cross-audition: interleave the five characters' lines into one sequence and listen from the start. It surfaces bleed between characters far better than listening to each in isolation.</p>
<p>The method is trivial — chain five short lines as A→B→C→D→E in a playlist and listen three times through. If any pass leaves you unsure who is speaking, the separation is too weak.</p>
<p>Do it once per milestone. Five minutes, and it prevents large-scale rework later.</p>

<h2>What you hand over when someone leaves</h2>
<p>Staff turnover is normal in small teams. Voice cards, the script table and one already-exported sample folder are enough for a newcomer: they do not need to share your taste, only fill in parameters from the cards and export files from the table.</p>
<p>Which is exactly why parameters must be concrete voice names rather than adjectives — "a fairly deep male voice" maps to ten different options among several hundred.</p>

<figure style="margin:28px 0">
  <video controls preload="metadata" poster="{{ site.baseurl }}/assets/video/scenes/s04-indie-game-voice.jpg" playsinline style="width:100%;max-width:340px;border-radius:14px;display:block;margin:0 auto" aria-label="50-second vertical clip: a voice per character, four modes covering different stages of production.">
    <source src="{{ site.baseurl }}/assets/video/scenes/s04-indie-game-voice.mp4" type="video/mp4">
    <track kind="subtitles" src="{{ site.baseurl }}/assets/video/scenes/s04-indie-game-voice.zh.vtt" srclang="zh" label="Chinese" default>
      <p>Your browser cannot play inline video; <a href="{{ site.baseurl }}/assets/video/scenes/s04-indie-game-voice.mp4">download the MP4</a> instead.</p>
  </video>
  <figcaption style="text-align:center;font-size:0.85rem;color:var(--ink-soft);margin-top:10px">50-second vertical clip: a voice per character, four modes covering different stages of production.</figcaption>
</figure>

<h2>The same problem in another scene</h2>
<p>A single-narrator audiobook is the other extreme: no characters to separate, just one person holding one voice across twenty chapters. The fix there is not voice cards but locking four parameters — voice, rate, pause, gain — once, then auditioning three chapters before the batch runs: <a href="{{ site.baseurl }}/articles/long-form-audiobook-voice-consistency.en/">twenty chapters, one narrator</a>. What both share is that judging by ear alone eventually fails on the one re-record where the ear has moved on.</p>

<h2>Art brief and clip notes</h2>
<div class="callout">
  <p><strong>Image one</strong>: two voice cards side by side — guard and merchant — with the rate and pause differences emphasised.</p>
  <p><strong>Image two</strong>: five lines chained into a playlist, showing how the cross-audition is assembled.</p>
  <p><strong>Footage</strong>: <code>assets/video/scenes/s04-indie-game-voice.mp4</code> (source <code>视频/中文/50秒/Z50-08_配音工坊.mp4</code>).</p>
  <p><strong>Edit note</strong>: this suits an interactive "can you tell them apart" short — play one line from each of five characters, ask viewers to guess whether it is one person, then reveal the cards. The mode panel at 7–13 s of the source works as a transition.</p>
</div>

      <p class="related-reading">Related reading: <a href="{{ site.baseurl }}/articles/indie-game-npc-voice-iteration.en/">Rewriting a line three times</a>, <a href="{{ site.baseurl }}/articles/game-dialogue-voice-casting-and-naming.en/">Casting and naming game dialogue</a>, <a href="{{ site.baseurl }}/articles/long-form-audiobook-voice-consistency.en/">Voice consistency in long audiobooks</a>.</p>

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
