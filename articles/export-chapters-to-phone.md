---
layout: default
title: "在家合成，路上听：把章节导出到手机"
description: "合成好的章节导出成 MP3，按章分轨、字幕同步，拷到手机或其他播放器继续听。这一步把「只能在电脑前阅读」变成「随时可以听」，阅读不再被设备绑住。"
lang: zh-Hans
hreflang_en: "/articles/export-chapters-to-phone.en/"
hreflang_zh: "/articles/export-chapters-to-phone/"
og_title: "把有声书带出电脑：按章导出 + 手机收听"
og_description: "导出的是本地文件，不依赖账号。整本一个文件或按章拆轨，字幕随音频一起走。"
---

<section class="page-hero">
  <div class="container">
    <p class="eyebrow"><span class="dot" aria-hidden="true"></span> 场景 · 无障碍与视障阅读</p>
    <h1>在家合成，路上听：把章节导出到手机</h1>
    <p>电脑适合长时间合成与整理，手机适合移动中收听。把两者接起来的动作，就是一次导出。</p>
  </div>
</section>

<section class="page-body">
  <div class="container">
    <div class="prose">

<div class="callout">
  <p><strong>适合谁</strong>：通勤时间长、需要在家准备材料后在外收听的用户，尤其是依赖听觉阅读的视障用户。</p>
  <p><strong>相关搜索</strong>：音频导出手机、MP3 按章分轨、移动收听有声书、离线听书。</p>
</div>

<h2>为什么要"分两步"而不是直接同步</h2>
<p>直接云端同步听起来更方便，但它引入两个依赖：账号和网络。对无障碍场景来说，这两个依赖都可能成为障碍——账号可能因为各种原因失效，网络在电梯、地铁、地下通道里不可靠。</p>
<p>导出成文件再拷走，看起来笨，但没有依赖。文件在哪里、能不能放、放多久，全由你决定。</p>

<h2>导出前先确认三件事</h2>
<p><strong>一，章节识别对不对。</strong>打开侧栏「目录」核一遍。章节是后面所有文件的边界，识别错了，导出的文件名和内容都会错位。</p>
<p><strong>二，音色和语速定了没有。</strong>导出之后想改，就要重新合成、重新导出。建议先试听一章再批量。</p>
<p><strong>三，要整本还是按章。</strong>整本一个文件适合"从头听到尾"，按章分轨适合"跳着听、反复听某章"。</p>

<h2>两种导出方式怎么选</h2>
<div class="table-scroll"><table class="facts-table">
  <caption>整本 vs 按章</caption>
  <thead><tr><th></th><th>整本一个文件</th><th>按章分轨</th></tr></thead>
  <tbody>
    <tr><td>优点</td><td>文件少，管理简单；连续播放不中断</td><td>可跳章、可只带某一章；单文件体积小</td></tr>
    <tr><td>缺点</td><td>体积大；定位靠进度条</td><td>文件多，需要目录结构</td></tr>
    <tr><td>适合</td><td>小说、连贯阅读</td><td>教材、工具书、需要反复听的章节</td></tr>
  </tbody>
</table></div>
<p>导出的 MP3 带 ID3v2.4 章节标记与封面，支持这些信息的播放器会显示章节名，而不是"track 03"。</p>

<h2>字幕一起带走</h2>
<p>导出时可以同时生成 SRT 或 LRC 字幕。字幕在手机上的用处有两个：一是给需要看文字的用户；二是给"听不清某个词想确认写法"的场景。</p>
<p>多数手机播放器支持加载同名 SRT，前提是文件名与音频一致——这也是为什么导出时保持同名很重要。</p>

<h2>拷到手机的三种方式</h2>
<p><strong>数据线直连</strong>：最稳定，适合首次批量传输。文件放进手机的音乐目录，播放器会自动索引。</p>
<p><strong>U 盘 / OTG</strong>：适合没有数据线或电脑不在身边的情况。</p>
<p><strong>局域网共享</strong>：电脑开一个共享目录，手机文件管理器访问。适合经常更新的场景。</p>
<p>三种方式的选择取决于更新频率：一次性搬运用数据线，每周更新用局域网更省事。</p>

<h2>一个提醒：合成需要联网，收听不需要</h2>
<p>生成音频时，神经语音合成默认使用在线语音服务，需要网络。但导出之后的 MP3 是本地文件，播放完全不依赖网络，也不依赖任何账号。</p>
<p>所以正确的做法是：在有网的时候把材料准备好，出门之后就不再需要连接。</p>

<figure style="margin:28px 0">
  <video controls preload="metadata" poster="{{ site.baseurl }}/assets/video/scenes/s07-accessibility.jpg" playsinline style="width:100%;max-width:340px;border-radius:14px;display:block;margin:0 auto" aria-label="50 秒竖版：导出后带走，路上继续听同一本书。">
    <source src="{{ site.baseurl }}/assets/video/scenes/s07-accessibility.mp4" type="video/mp4">
    <track kind="subtitles" src="{{ site.baseurl }}/assets/video/scenes/s07-accessibility.zh.vtt" srclang="zh" label="中文" default>
      <p>浏览器不支持内嵌视频，可<a href="{{ site.baseurl }}/assets/video/scenes/s07-accessibility.mp4">直接下载这段 MP4</a>。</p>
  </video>
  <figcaption style="text-align:center;font-size:0.85rem;color:var(--ink-soft);margin-top:10px">50 秒竖版：导出后带走，路上继续听同一本书。</figcaption>
</figure>

<h2>配图与素材说明</h2>
<div class="callout">
  <p><strong>建议配图一</strong>：导出设置界面截图，标出"整本 / 按章"与"字幕格式"两个选项。</p>
  <p><strong>建议配图二</strong>：手机播放器里显示章节名的截图，说明 ID3 章节标记的作用。</p>
  <p><strong>视频素材</strong>：<code>assets/video/scenes/s07-accessibility.mp4</code>（源片 <code>视频/中文/50秒/Z50-02_读屏眼涩.mp4</code>）。</p>
  <p><strong>剪辑建议</strong>：若要做"从电脑到手机"的迁移叙事，建议用 <code>视频/中文/50秒/Z50-06_带走听.mp4</code>（已分配给出版场景）作为素材源，此处仅保留本文视频的闭眼镜头 3 秒作结尾，避免两个场景用同一条片子讲同一件事。</p>
</div>

<h2>相关阅读</h2>
<ul>
  <li><a href="{{ site.baseurl }}/articles/long-document-audio-resume-reliability/">长文朗读最怕读到一半卡住</a></li>
  <li><a href="{{ site.baseurl }}/articles/keyboard-only-reading-workflow/">键盘能走完的流程</a></li>
  <li><a href="{{ site.baseurl }}/articles/commute-audiobook-windows-mobile-sync/">通勤路上听书：Windows 整理，手机收听</a></li>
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
