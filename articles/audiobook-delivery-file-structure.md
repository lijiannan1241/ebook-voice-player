---
layout: default
title: "发行规格之前，先把文件结构做对"
description: "平台对音频规格各有要求，工具不替你做最终合规检查。但有一件事可以提前做好：每章一个音频、一份对应字幕、文件名带序号和标题，上传前列一遍清单就能发现缺章。"
lang: zh-Hans
hreflang_en: "/articles/audiobook-delivery-file-structure.en/"
hreflang_zh: "/articles/audiobook-delivery-file-structure/"
og_title: "有声书交付前的文件结构：按章分轨 + 字幕 + 清单"
og_description: "规格会变，结构不会。先把结构做对，改规格时只重导一次，而不是重新整理一遍素材。"
---

<section class="page-hero">
  <div class="container">
    <p class="eyebrow"><span class="dot" aria-hidden="true"></span> 场景 · 自助出版与独立作者</p>
    <h1>发行规格之前，先把文件结构做对</h1>
    <p>采样率、比特率、响度这些规格随时会变，但"一章一文件、一音频一字幕、文件名带序号"这条结构十几年没变过。</p>
  </div>
</section>

<section class="page-body">
  <div class="container">
    <div class="prose">

<div class="callout">
  <p><strong>适合谁</strong>：准备把有声书交付给平台、或自己上架分发的作者与小型制作方。</p>
  <p><strong>相关搜索</strong>：有声书发行文件结构、按章分轨导出、SRT LRC 字幕导出、有声书上传清单。</p>
</div>

<h2>规格是别人的，结构是自己的</h2>
<p>不同平台对音频的技术要求不一致，而且会调整。如果每次改规格都要重新整理素材，说明问题不在规格，在结构。</p>
<p>把结构做对之后，规格变化只是一次参数重导：源文件在、章节在、命名在，改完重新导出就行。反过来，如果源文件已经混在一起，就只能手工重做。</p>
<p>这套结构不只服务于零售平台。如果交付对象是内部资料库、培训档案或课程包，技术要求会宽松很多，但命名与清单这两件事一点都不能省——换的只是编号规则，不是思路。政企场景下的三段边界划分见<a href="{{ site.baseurl }}/articles/intranet-document-to-speech-compliance/">内网文档转语音的合规评审</a>。</p>

<h2>标准结构长什么样</h2>
<pre style="overflow-x:auto;background:rgba(16,23,38,0.06);padding:14px 16px;border-radius:10px;font-size:0.86rem;line-height:1.6">书名/
├── 01_前言.mp3
├── 01_前言.srt
├── 02_第一章_起点.mp3
├── 02_第一章_起点.srt
├── 03_第二章_岔路.mp3
├── 03_第二章_岔路.srt
└── 清单.csv</pre>
<p>三条规则：序号补零（保证排序正确）、标题保留（便于人工核对）、音频与字幕同名（播放器自动匹配）。</p>
<p><code>清单.csv</code> 是很多人会漏掉的一项。它的作用是在上传前做一次机械核对：文件数、总时长、缺失章节，一眼就能看出来。</p>

<h2>按章分轨在工具里怎么落地</h2>
<p>在 Ebook Voice Player 里，导入书稿后先核对章节识别结果（侧栏「目录」），再在导出时选择"按章分轨"，同时勾选字幕格式（SRT 或 LRC）。整本导出的选项也保留——适合做试听样章或内部流转。</p>
<p>导出的 MP3 带 ID3v2.4 章节标记与封面，很多播放器和车机会识别这些信息，显示章节名而不是"track 03"。</p>

<h2>上传前必做的三个检查</h2>
<p><strong>第一，章节数与目录一致。</strong>把导出的文件数和你原稿的章节数对一遍。少一章通常意味着某一章被并进了上一章，位置在章节识别环节。</p>
<p><strong>第二，时长与字数大致匹配。</strong>同样字数下，某章时长明显偏短，通常是内容被截断（常见于 PDF 的分栏或表格）。</p>
<p><strong>第三，首尾各试听 30 秒。</strong>开头听有没有吞字，结尾听有没有被截断。这两处是合成问题最容易暴露的地方。</p>

<h2>一个常被忽略的问题：响度不一致</h2>
<p>按章分轨的副作用是，各章可能听起来音量不同——尤其是原文里中英混排、或某章有大量短句时。这不是合成质量问题，是素材本身的差异。</p>
<p>处理办法是在后期统一做一次响度归一化（例如按平台要求的目标响度处理）。工具负责生成与导出，这一步仍属于后期工序，别指望导出即合规。</p>

<figure style="margin:28px 0">
  <video controls preload="metadata" poster="{{ site.baseurl }}/assets/video/scenes/s03-self-publishing.jpg" playsinline style="width:100%;max-width:340px;border-radius:14px;display:block;margin:0 auto" aria-label="50 秒竖版：整本一个文件，或按章节拆成音轨，字幕同步生成。">
    <source src="{{ site.baseurl }}/assets/video/scenes/s03-self-publishing.mp4" type="video/mp4">
    <track kind="subtitles" src="{{ site.baseurl }}/assets/video/scenes/s03-self-publishing.zh.vtt" srclang="zh" label="中文" default>
      <p>浏览器不支持内嵌视频，可<a href="{{ site.baseurl }}/assets/video/scenes/s03-self-publishing.mp4">直接下载这段 MP4</a>。</p>
  </video>
  <figcaption style="text-align:center;font-size:0.85rem;color:var(--ink-soft);margin-top:10px">50 秒竖版：整本一个文件，或按章节拆成音轨，字幕同步生成。</figcaption>
</figure>

<h2>配图与素材说明</h2>
<div class="callout">
  <p><strong>建议配图一</strong>：上面那段目录树结构的截图（真实导出目录，脱敏书名）。</p>
  <p><strong>建议配图二</strong>：清单.csv 的表格视图，标出"文件数 / 总时长 / 缺失"三列。</p>
  <p><strong>视频素材</strong>：<code>assets/video/scenes/s03-self-publishing.mp4</code>（源片 <code>视频/中文/50秒/Z50-06_带走听.mp4</code>）。</p>
  <p><strong>剪辑建议</strong>：源片本身就有"整本 / 按章拆轨 / 字幕同步"三层信息，与本文高度对齐，可直接剪成 15 秒竖版；建议在 0–5 秒处加一行字幕卡"一章一文件，一音频一字幕"。</p>
</div>

<h2>相关阅读</h2>
<ul>
  <li><a href="{{ site.baseurl }}/articles/self-published-audiobook-first-sample/">独立作者的第一版有声书：先做样章</a></li>
  <li><a href="{{ site.baseurl }}/articles/docx-batch-to-audiobook-chapters/">DOCX 批量转有声归档</a></li>
  <li><a href="{{ site.baseurl }}/articles/multilingual-audiobook-voice-matrix/">多语种版本最该建的一张表</a></li>
</ul>

      <p class="related-reading">相关阅读见上方；更多场景可回到<a href="{{ site.baseurl }}/zh/articles/">全部 34 篇指南</a>。</p>

      <div class="cta-actions" style="margin-top: 2rem;">
        <a class="store-badge" href="https://apps.microsoft.com/detail/9nlhln1sjnbr?cid=DevShareMCLPCS&hl=zh-CN&gl=CN" rel="noopener" aria-label="从 Microsoft Store 获取 Ebook Voice Player">
          <svg class="store-badge-icon" aria-hidden="true"><use href="#i-store"/></svg>
          <span class="store-badge-text">
            <span class="store-badge-kicker">一次性买断</span>
            <span class="store-badge-name">Microsoft Store</span>
          </span>
        </a>
      </div>

    </div>
  </div>
</section>
