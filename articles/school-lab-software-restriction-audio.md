---
layout: default
title: "机房装不了软件？在自己电脑生成，拷到 U 盘就能放"
description: "不少学校机房限制安装。与其在教室电脑上折腾，不如在自己电脑批量生成音频和字幕，拷到 U 盘带过去。把「生成」和「使用」拆开，限制就没那么死。"
lang: zh-Hans
hreflang_en: "/articles/school-lab-software-restriction-audio.en/"
hreflang_zh: "/articles/school-lab-software-restriction-audio/"
og_title: "受限机房的课件音频方案：生成在前，播放在后"
og_description: "神经合成需要联网，播放和分发不需要。导出到本地后，教室电脑只要能放 MP3 就够。"
---

<section class="page-hero">
  <div class="container">
    <p class="eyebrow"><span class="dot" aria-hidden="true"></span> 场景 · 教育与教师课件</p>
    <h1>机房装不了软件？在自己电脑生成，拷到 U 盘就能放</h1>
    <p>学校机房的管理策略通常不允许随意安装程序，而课堂又确实需要音频材料。把流程拆成"生成"和"使用"两段，这个问题就没有那么难绕。</p>
  </div>
</section>

<section class="page-body">
  <div class="container">
    <div class="prose">

<div class="callout">
  <p><strong>适合谁</strong>：机房、多媒体教室受限环境下的任课教师与教研组。</p>
  <p><strong>相关搜索</strong>：学校机房无法安装软件、课件音频 U 盘、离线播放课件、教室电脑播放 MP3。</p>
</div>

<h2>把两件事分开看</h2>
<p>"做材料"和"放材料"是两件不同的事，只是过去被绑在同一台电脑上，所以显得无解。</p>
<p>做材料需要一台能装软件、能联网的电脑——办公室的、家里的都可以。放材料只需要一个能播放 MP3 的程序——任何一台教室电脑都有。</p>
<p>把这两段拆开之后，机房的安装限制就不再是障碍。</p>

<h2>生成端：办公室或家里的电脑</h2>
<p>在自己电脑上导入课件（DOCX、PDF、TXT 都行），选定音色与语速，导出 MP3 和 SRT 字幕。导出目录自己指定，可以放在桌面，也可以直接指向 U 盘。</p>
<p>这里要说清楚联网的事：神经语音合成默认使用在线服务，生成时需要网络。所以这一步要在有网的电脑上做，而不是在断网的机房里做。</p>
<p>如果办公室网络受限，也可以先在能上网的电脑上生成，再把导出目录整体拷走——导出的是普通文件，不依赖任何账号或云端状态。</p>

<h2>分发端：U 盘或局域网共享</h2>
<p>按课或按单元建文件夹，文件名写清用途：<code>U4_课文朗读_常速.mp3</code>、<code>U4_单词听辨_慢速.mp3</code>。字幕文件同名放一起，需要时用播放器加载。</p>
<p>U 盘方案的好处是简单可靠，不依赖教室网络。缺点是版本管理麻烦——建议 U 盘根目录放一个 <code>清单.txt</code>，写明每份材料的用途与生成日期，避免三个月后分不清哪版是最新。</p>

<h2>教室端：只要能放 MP3</h2>
<p>教室电脑需要的只是一个播放器。Windows 自带播放器、Office 里的媒体插入、甚至投影仪的 USB 直读，都能放 MP3。</p>
<p>如果需要字幕，多数播放器支持加载同名 SRT；如果不支持，也可以把字幕打印成讲义发给学生，效果类似。</p>

<h2>这套方案的三个额外好处</h2>
<p><strong>一，课堂不受网络影响。</strong>材料在本地，断网也能放。这对考试听力、公开课特别重要。</p>
<p><strong>二，学生可以带走。</strong>同一批 MP3 可以发给学生课后复听，而教室电脑上的软件是带不走的。</p>
<p><strong>三，材料可复用。</strong>下一届学生用同一批材料，不需要重新生成；要改也只是改某一课。</p>

<h2>需要注意的边界</h2>
<p>导出的是音频文件，不含任何版权保护或使用限制，但这不意味着可以随意传播他人版权内容。自制材料的范围应限于自编内容、公有领域文本，或已获授权的教材片段。</p>
<p>另外，合成语音在处理多音字、专有名词时可能读错，导出后建议抽查一遍人名、地名与学科术语。</p>

<figure style="margin:28px 0">
  <video controls preload="metadata" poster="{{ site.baseurl }}/assets/video/scenes/s05-teaching-courseware.jpg" playsinline style="width:100%;max-width:340px;border-radius:14px;display:block;margin:0 auto" aria-label="50 秒竖版：课件整包导入，自动识别章节，导出后即可带走。">
    <source src="{{ site.baseurl }}/assets/video/scenes/s05-teaching-courseware.mp4" type="video/mp4">
    <track kind="subtitles" src="{{ site.baseurl }}/assets/video/scenes/s05-teaching-courseware.zh.vtt" srclang="zh" label="中文" default>
      <p>浏览器不支持内嵌视频，可<a href="{{ site.baseurl }}/assets/video/scenes/s05-teaching-courseware.mp4">直接下载这段 MP4</a>。</p>
  </video>
  <figcaption style="text-align:center;font-size:0.85rem;color:var(--ink-soft);margin-top:10px">50 秒竖版：课件整包导入，自动识别章节，导出后即可带走。</figcaption>
</figure>

<h2>另一个场景里的同一个问题</h2>
<p>材料做完只是开始：学生要的不是一段能播的音频，而是一段能反复定位、放慢、重听的材料。这两件事的差别很大——老师按"讲完一课"组织内容，学生按"这一句没听懂"使用内容。把定位、倍速、字幕锁定时间轴串成闭环的做法，见<a href="{{ site.baseurl }}/articles/intensive-listening-highlight-and-lrc/">精听的最小闭环</a>。如果班上有听障学生或阅读障碍学生，字幕那一段比音频本身更关键。</p>

<h2>配图与素材说明</h2>
<div class="callout">
  <p><strong>建议配图一</strong>：流程示意图——办公室电脑（生成）→ U 盘（分发）→ 教室电脑（播放），三段用箭头连接。</p>
  <p><strong>建议配图二</strong>：U 盘目录截图，展示按课分文件夹 + 清单.txt。</p>
  <p><strong>视频素材</strong>：<code>assets/video/scenes/s05-teaching-courseware.mp4</code>（源片 <code>视频/中文/50秒/Z50-03_格式全能.mp4</code>）。</p>
  <p><strong>剪辑建议</strong>：建议做 20 秒"两段式"短片：前半段在办公室电脑导出（录屏），后半段在教室电脑插 U 盘播放（实拍），中间一个"拔 U 盘"的动作作为转场。</p>
</div>

<h2>相关阅读</h2>
<ul>
  <li><a href="{{ site.baseurl }}/articles/teacher-listening-material-from-wordlist/">单词表转听力材料：十分钟一节课的量</a></li>
  <li><a href="{{ site.baseurl }}/articles/differentiated-listening-speed-tiers/">同一篇课文三种语速</a></li>
  <li><a href="{{ site.baseurl }}/articles/export-chapters-to-phone/">在家合成，路上听：把章节导出到手机</a></li>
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
