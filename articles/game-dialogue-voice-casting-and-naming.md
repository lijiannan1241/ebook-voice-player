---
layout: default
title: "角色音色分配与文件命名：从台词表到能导入引擎的音频"
description: "交付给引擎的音频最怕命名混乱：台词表里叫「守卫 A」，文件里变成 guard_final_3。先把角色名规范下来，再谈批量导出与字幕，导入脚本才能稳定工作。"
lang: zh-Hans
hreflang_en: "/articles/game-dialogue-voice-casting-and-naming.en/"
hreflang_zh: "/articles/game-dialogue-voice-casting-and-naming/"
og_title: "游戏配音的命名规范：一条正则省掉一整轮人工对表"
og_description: "角色名、序号、章节信息保持一致，是批量导出能被程序消费的前提。工具负责生成与导出，引擎接入规范仍由项目定义。"
---

<section class="page-hero">
  <div class="container">
    <p class="eyebrow"><span class="dot" aria-hidden="true"></span> 场景 · 独立游戏与 NPC 配音</p>
    <h1>角色音色分配与文件命名：从台词表到能导入引擎的音频</h1>
    <p>音频交付环节最容易出问题的不是音质，是文件名。命名规则没定好，导入时就得靠人一条条对着听。</p>
  </div>
</section>

<section class="page-body">
  <div class="container">
    <div class="prose">

<div class="callout">
  <p><strong>适合谁</strong>：负责把配音素材接进 Unity / Godot / Wwise / FMOD 的程序或技术策划。</p>
  <p><strong>相关搜索</strong>：游戏配音命名规范、角色音色分配、WAV 导出字幕、台词批量导出。</p>
</div>

<h2>先定命名，再谈批量</h2>
<p>批量导出的前提是"每一份文件都能被程序识别"。如果文件名是 <code>守卫A_最终版_再改.mp3</code>，任何导入脚本都只能放弃自动匹配，退回人工。</p>
<p>命名规则不需要复杂，只需要机械、唯一、可校验。一个可用的方案是：</p>
<pre style="overflow-x:auto;background:rgba(16,23,38,0.06);padding:14px 16px;border-radius:10px;font-size:0.86rem;line-height:1.6">CH03_NPC_GUARD_A_007.mp3</pre>
<p>字段含义：章节 / 类型 / 角色 / 序号。全大写、下划线分隔、序号补零——这三条能规避绝大部分排序与匹配问题。</p>

<h2>角色名要双向一致</h2>
<p>台词表里的角色名和导出文件名里的角色名必须是同一套字符串。常见事故是台词表写"守卫 A"（含空格），文件里写"GUARD_A"，导入时匹配不上。</p>
<p>解决办法是在台词表阶段就固定英文标识：台词表加一列"角色 ID"，写 <code>NPC_GUARD_A</code>，导出时以这一列为准。中文名只用于人读。</p>
<p>这条规则可以写成一条正则交给脚本校验，例如 <code>^CH\d{2}_[A-Z]+_[A-Z0-9_]+_\d{3}\.(mp3|wav|srt)$</code>。校验不通过的文件直接退回重导，不进入引擎资源目录。</p>

<h2>音色分配要跟着角色 ID 走</h2>
<p>配音工坊的游戏配音模式按角色分配音色。分配时用角色 ID 而不是显示名，这样改显示名（"守卫 A"改成"城门卫兵"）不会影响音色映射。</p>
<p>每个角色一张音色卡：角色 ID、音色名称、语速、音调、停顿。这五项一旦确定，后续所有台词都走同一套参数，角色声音才不会漂。</p>

<h2>字幕：给对轴留一条后路</h2>
<p>导出时同时生成 SRT 或 LRC。字幕在游戏里的直接用途有限，但它有两个间接价值：一是文本校对（不用听完整段就能核对），二是后期做本地化时的对轴基准。</p>
<p>如果项目要做多语言版本，字幕文件比音频更容易先交付——翻译可以先对着字幕做，音频随后批量生成。</p>

<h2>关于格式：要不要 WAV</h2>
<p>引擎通常推荐 WAV（无损、无解码开销），但体积大。Ebook Voice Player 的导出以 MP3 为主（帧拼接、带 ID3 章节），如果项目必须用 WAV，需要在后期转一道。</p>
<p>这条要说清楚，避免"导出即 WAV"的预期落差。转换本身很简单，但要纳入制作流程，别等到集成前才发现。</p>

<h2>目录结构建议</h2>
<pre style="overflow-x:auto;background:rgba(16,23,38,0.06);padding:14px 16px;border-radius:10px;font-size:0.86rem;line-height:1.6">voice/
├── CH01/
│   ├── NPC_GUARD_A_001.mp3
│   ├── NPC_GUARD_A_001.srt
│   └── ...
├── CH02/
└── system/</pre>
<p>按章分目录的好处是增量更新：某一章改了台词，只替换那个目录，版本管理里能看清 diff。</p>

<figure style="margin:28px 0">
  <video controls preload="metadata" poster="{{ site.baseurl }}/assets/video/scenes/s04-indie-game-voice.jpg" playsinline style="width:100%;max-width:340px;border-radius:14px;display:block;margin:0 auto" aria-label="50 秒竖版：游戏配音模式按角色分配音色，导出时保持命名一致。">
    <source src="{{ site.baseurl }}/assets/video/scenes/s04-indie-game-voice.mp4" type="video/mp4">
    <track kind="subtitles" src="{{ site.baseurl }}/assets/video/scenes/s04-indie-game-voice.zh.vtt" srclang="zh" label="中文" default>
      <p>浏览器不支持内嵌视频，可<a href="{{ site.baseurl }}/assets/video/scenes/s04-indie-game-voice.mp4">直接下载这段 MP4</a>。</p>
  </video>
  <figcaption style="text-align:center;font-size:0.85rem;color:var(--ink-soft);margin-top:10px">50 秒竖版：游戏配音模式按角色分配音色，导出时保持命名一致。</figcaption>
</figure>

<h2>配图与素材说明</h2>
<div class="callout">
  <p><strong>建议配图一</strong>：命名规则拆解图——把 <code>CH03_NPC_GUARD_A_007</code> 四个字段分别标注含义。</p>
  <p><strong>建议配图二</strong>：正则校验失败的截图（文件名标红），说明"不通过就不进资源目录"。</p>
  <p><strong>视频素材</strong>：<code>assets/video/scenes/s04-indie-game-voice.mp4</code>（源片 <code>视频/中文/50秒/Z50-08_配音工坊.mp4</code>）。</p>
  <p><strong>剪辑建议</strong>：本文技术性强，不适合做娱乐化短片。建议剪成 20 秒"开发者向"片段：命名规则图 6 秒 + 角色音色分配界面 6 秒 + 导入成功日志 6 秒，投放到 B 站技术区或开发者社群。</p>
</div>

<h2>相关阅读</h2>
<ul>
  <li><a href="{{ site.baseurl }}/articles/indie-game-npc-voice-iteration/">一句台词改三次，最贵的不是录音</a></li>
  <li><a href="{{ site.baseurl }}/articles/small-team-character-voice-consistency/">小团队怎么让 5 个角色不串味</a></li>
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
