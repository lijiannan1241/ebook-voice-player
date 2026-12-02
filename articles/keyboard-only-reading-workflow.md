---
layout: default
title: "键盘能走完的流程，才算真的顺手"
description: "鼠标不是唯一入口。播放暂停、章节切换、打开书目、设置、查找、添加书签，这些动作都有快捷键，完整流程可以不用鼠标走完。四套主题对比度均达 WCAG AAA。"
lang: zh-Hans
hreflang_en: "/articles/keyboard-only-reading-workflow.en/"
hreflang_zh: "/articles/keyboard-only-reading-workflow/"
og_title: "全键盘操作与高对比主题：无障碍不是单独做一个模式"
og_description: "空格播放、Ctrl+B 书签、Ctrl+F 查找、Ctrl+1–4 切侧栏——把主流程本身做成可被不同方式使用的。"
---

<section class="page-hero">
  <div class="container">
    <p class="eyebrow"><span class="dot" aria-hidden="true"></span> 场景 · 无障碍与视障阅读</p>
    <h1>键盘能走完的流程，才算真的顺手</h1>
    <p>无障碍常被理解成"额外做一个模式"。真正有用的做法是：让主流程本身就可以用不同方式使用，而不是把用户赶到一个角落里。</p>
  </div>
</section>

<section class="page-body">
  <div class="container">
    <div class="prose">

<div class="callout">
  <p><strong>适合谁</strong>：视障与低视力用户、行动不便无法精细操作鼠标的用户，以及长期用键盘工作的重度阅读者。</p>
  <p><strong>相关搜索</strong>：键盘操作阅读软件、高对比度主题、无障碍快捷键、视障阅读工具。</p>
</div>

<h2>先看一条完整的键盘路径</h2>
<p>打开程序后，不碰鼠标完成一次完整阅读：</p>
<div class="table-scroll"><table class="facts-table">
  <caption>核心快捷键</caption>
  <thead><tr><th>键</th><th>作用</th><th>键</th><th>作用</th></tr></thead>
  <tbody>
    <tr><td>空格</td><td>播放 / 暂停</td><td><code>Ctrl+B</code></td><td>添加书签</td></tr>
    <tr><td><code>Ctrl+O</code></td><td>导入文件</td><td><code>Ctrl+E</code></td><td>导出有声书</td></tr>
    <tr><td><code>Ctrl+Shift+O</code></td><td>导入文件夹</td><td><code>Ctrl+,</code></td><td>设置</td></tr>
    <tr><td><code>Ctrl+← / →</code></td><td>上一段 / 下一段</td><td><code>Ctrl+F</code></td><td>查找</td></tr>
    <tr><td><code>Ctrl+1…4</code></td><td>切换侧栏标签</td><td><code>F11</code></td><td>全屏</td></tr>
    <tr><td><code>Ctrl+0</code></td><td>重置字号</td><td><code>Esc</code></td><td>退出全屏 / 关闭弹层</td></tr>
  </tbody>
</table></div>
<p>这条路径覆盖了导入、定位、播放、标记、导出的全部动作。没有一步必须用鼠标。</p>

<h2>焦点可见，才谈得上"能操作"</h2>
<p>键盘操作的隐性障碍是"不知道焦点在哪"。程序提供可见的焦点环，Tab 顺序按阅读逻辑排列，不会出现焦点跳到屏幕另一角的情况。</p>
<p>这一点比快捷键数量更重要。有快捷键但焦点不可见，用户仍然只能靠记忆盲操作。</p>

<h2>四套主题，不是四套配色</h2>
<p>浅色、深色、纯黑与另一套高对比方案，正文对比度均达到 WCAG AAA（≥ 7:1）。纯黑主题对光敏感用户特别有用，深色主题适合夜间，浅色主题适合强光环境。</p>
<p>字号、行距、页边距都可单独调整。行距这一项常被忽略——对视障用户，行间距过密比字号过小更影响阅读。</p>

<h2>段间停顿：听觉层面的"排版"</h2>
<p>视觉排版解决眼睛的问题，段落停顿解决耳朵的问题。段落之间的停顿可以单独设置，长一点能让内容有分界感，短一点则更连贯。</p>
<p>这个设置在有声书里叫"呼吸感"，在长文档里叫"可分辨"。同一份材料，不同的停顿长度会带来完全不同的理解负担。</p>

<h2>导出：把无障碍延伸到设备之外</h2>
<p>在家合成好的章节可以导出为 MP3，按章分轨，字幕同步导出为 SRT 或 LRC。拷到手机或其他播放器上，路上继续听。</p>
<p>这一步把"只能在电脑前阅读"变成"随时可以听"，而且不依赖任何账号或云端状态——导出的是本地文件。</p>

<figure style="margin:28px 0">
  <video controls preload="metadata" poster="{{ site.baseurl }}/assets/video/scenes/s07-accessibility.jpg" playsinline style="width:100%;max-width:340px;border-radius:14px;display:block;margin:0 auto" aria-label="50 秒竖版：闭上眼听，也可以让文字跟着声音亮起来。">
    <source src="{{ site.baseurl }}/assets/video/scenes/s07-accessibility.mp4" type="video/mp4">
    <track kind="subtitles" src="{{ site.baseurl }}/assets/video/scenes/s07-accessibility.zh.vtt" srclang="zh" label="中文" default>
      <p>浏览器不支持内嵌视频，可<a href="{{ site.baseurl }}/assets/video/scenes/s07-accessibility.mp4">直接下载这段 MP4</a>。</p>
  </video>
  <figcaption style="text-align:center;font-size:0.85rem;color:var(--ink-soft);margin-top:10px">50 秒竖版：闭上眼听，也可以让文字跟着声音亮起来。</figcaption>
</figure>

<h2>配图与素材说明</h2>
<div class="callout">
  <p><strong>建议配图一</strong>：四套主题并排截图（同一页面），标注各自适用场景与对比度数值。</p>
  <p><strong>建议配图二</strong>：焦点环特写，用箭头指出当前焦点位置。</p>
  <p><strong>视频素材</strong>：<code>assets/video/scenes/s07-accessibility.mp4</code>（源片 <code>视频/中文/50秒/Z50-02_读屏眼涩.mp4</code>）。</p>
  <p><strong>剪辑建议</strong>：最适合"纯键盘操作"录屏短片——15 秒内只显示键盘按键提示与界面响应，不出现鼠标指针。这种"看不见手"的呈现方式本身就传达了无障碍意图。</p>
</div>

<h2>相关阅读</h2>
<ul>
  <li><a href="{{ site.baseurl }}/articles/long-document-audio-resume-reliability/">长文朗读最怕读到一半卡住</a></li>
  <li><a href="{{ site.baseurl }}/articles/export-chapters-to-phone/">在家合成，路上听</a></li>
  <li><a href="{{ site.baseurl }}/articles/low-vision-elderly-reading-assistant/">大字体语音同步阅读辅助</a></li>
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
