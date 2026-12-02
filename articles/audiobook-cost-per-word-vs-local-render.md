---
layout: default
title: "有声书按字数计费，长篇越做越亏？先算清改稿成本"
description: "云端 TTS 平台的成本随字数线性增长，还随改稿次数叠加。30 万字的书改三遍就是三倍。把成本结构拆开看，才知道长篇项目真正该省的是哪一段。"
lang: zh-Hans
hreflang_en: "/articles/audiobook-cost-per-word-vs-local-render.en/"
hreflang_zh: "/articles/audiobook-cost-per-word-vs-local-render/"
og_title: "长篇有声书的成本结构：字数额度 vs 改稿次数"
og_description: "按字符计费的平台，成本 = 字数 × 版本数。这条公式决定了长篇项目最容易失控的地方不是录制，而是第三遍改稿。"
---

<section class="page-hero">
  <div class="container">
    <p class="eyebrow"><span class="dot" aria-hidden="true"></span> 场景 · 有声书与推文工作室</p>
    <h1>有声书按字数计费，长篇越做越亏？先算清改稿成本</h1>
    <p>一条 30 万字的稿子改三遍，在按字符计费的平台上就要付三遍钱。这不是效率问题，是成本结构问题——而结构问题不会靠"做得快一点"解决。</p>
  </div>
</section>

<section class="page-body">
  <div class="container">
    <div class="prose">

<div class="callout">
  <p><strong>适合谁</strong>：做长篇有声书、推文连载的工作室负责人，以及要把成本算给客户看的项目报价岗。</p>
  <p><strong>相关搜索</strong>：有声书制作成本、TTS 按字数收费、长篇有声书制作、有声书改稿。</p>
</div>

<h2>先看清成本公式</h2>
<p>用云端 TTS 平台做有声书，成本大致是：<strong>总成本 = 字数 × 单价 × 版本数</strong>。三个因子都是线性相乘，意味着任何一项翻倍，成本就翻倍。</p>
<p>字数由书决定，单价由平台决定，工作室唯一能控的是"版本数"。而版本数恰恰是最容易失控的——客户改一句台词、编辑调整一段表述、作者补写一章，都算新版本。</p>

<h2>为什么改稿成本比录制成本更值得盯</h2>
<p>录制的成本是可预测的：字数除以单价，算一次就够。改稿的成本不可预测：一个 30 万字的长篇，实际改稿轮次通常在 3–5 轮，个别项目到 8 轮。</p>
<p>如果每轮都要整本重新合成，第 5 轮的实际支出是首轮的 5 倍。到了这个阶段，项目往往已经不以"赚多少"为目标，而是"少亏多少"。</p>
<p>真正的解法不是压低单价，而是让改稿只影响被改动的那一段。</p>

<h2>把"整本重跑"换成"按章重跑"</h2>
<p>Ebook Voice Player 的做法是：导入后按章节切分，导出时按章分轨。第 7 章改了，只重跑第 7 章，其余章节的音频文件不动。</p>
<p>这个机制对成本的影响是数量级的。假设一本 20 章的书，改稿涉及 2 章，整本重跑的成本是 100%，按章重跑是 10%。</p>
<p>还有一层：合成结果会缓存在本地音频库（内容寻址，2 GB 配额，LRU 回收）。没改动的段落即使重新播放也不重复请求，日常预览基本不产生新合成。</p>

<h2>关于"免费"这件事，说准确一点</h2>
<p>这款工具本身不设字数额度、不按字符收费，语音合成走系统内置的在线语音通道，不需要先在某个平台充值再消耗字符数。这一点和"注册账号、买套餐、按百万字符计费"的云端 TTS 平台是两种模式。</p>
<p>但它不是"完全离线合成"——神经语音仍然需要联网请求在线服务，文本会发送到该服务用于生成语音。如果项目对这条链路有要求，可以在设置里换成自建的兼容接口。表述清楚这一点，比笼统地说"免费"更经得起追问。</p>

<h2>给客户报价时的三个建议</h2>
<p>第一，报价单里把"合成"和"改稿"分开列。改稿包含几轮、超出怎么算，提前写清楚。</p>
<p>第二，把"按章重跑"写进交付说明。客户知道改一章只动一章，对追加需求的接受度会高很多。</p>
<p>第三，把参数（音色、语速、停顿）写进项目档案。第三个版本换人接手时，这一条能省掉整轮返工。</p>

<figure style="margin:28px 0">
  <video controls preload="metadata" poster="{{ site.baseurl }}/assets/video/scenes/s02-audiobook-studio.jpg" playsinline style="width:100%;max-width:340px;border-radius:14px;display:block;margin:0 auto" aria-label="50 秒竖版：音色先试听再决定，按语言与地区分组筛选。">
    <source src="{{ site.baseurl }}/assets/video/scenes/s02-audiobook-studio.mp4" type="video/mp4">
    <track kind="subtitles" src="{{ site.baseurl }}/assets/video/scenes/s02-audiobook-studio.zh.vtt" srclang="zh" label="中文" default>
      <p>浏览器不支持内嵌视频，可<a href="{{ site.baseurl }}/assets/video/scenes/s02-audiobook-studio.mp4">直接下载这段 MP4</a>。</p>
  </video>
  <figcaption style="text-align:center;font-size:0.85rem;color:var(--ink-soft);margin-top:10px">50 秒竖版：音色先试听再决定，按语言与地区分组筛选。</figcaption>
</figure>

<h2>配图与素材说明</h2>
<div class="callout">
  <p><strong>建议配图一</strong>：成本对比条形图——同样 20 章、改 2 章，整本重跑 vs 按章重跑的相对成本（100% vs 10%）。</p>
  <p><strong>建议配图二</strong>：导出目录截图，展示只有被改动的章节文件时间戳更新，其余保持不变。</p>
  <p><strong>视频素材</strong>：<code>assets/video/scenes/s02-audiobook-studio.mp4</code>（源片 <code>视频/中文/50秒/Z50-05_音色自由.mp4</code>）。</p>
  <p><strong>剪辑建议</strong>：源片主题是"音色试听"，与成本话题只有弱关联。若要发短视频，建议改用 3 分钟片的"参数锁定"段落（<code>视频/中文/3分钟/Z180-05_内容创作.mp4</code>）截取 15 秒，配一条"改一章只重跑一章"的字幕卡。</p>
</div>

<h2>相关阅读</h2>
<ul>
  <li><a href="{{ site.baseurl }}/articles/multi-role-dubbing-one-script-table/">推文工作室的多角色配音：一张台词表锁住 N 个音色</a></li>
  <li><a href="{{ site.baseurl }}/articles/long-form-audiobook-voice-consistency/">同一本书 20 章，怎么听起来像同一个人</a></li>
  <li><a href="{{ site.baseurl }}/articles/audiobook-delivery-file-structure/">发行规格之前，先把文件结构做对</a></li>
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
