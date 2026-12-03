---
layout: default
title: "ACX 音频规格清单：导出的部分，和你仍然欠的部分"
description: "ACX 要求 192 kbps 以上、44.1 kHz、单声道 MP3，RMS 在 −23 至 −18 dB，峰值低于 −3 dB，按章一个文件，外加片头片尾版权声明与首尾静音。导出能给你章节，剩下的都是后期。"
lang: zh-Hans
hreflang_en: "/articles/acx-audio-specs.en/"
hreflang_zh: "/articles/acx-audio-specs/"
og_title: "把 ACX 音频规格做成清单，外加四个没人提醒你的缺口"
og_description: "按章导出解决了规格里「文件结构」那一半。响度、峰值、首尾静音和版权声明，仍然要你在上传前补上。"
---

<section class="page-hero">
  <div class="container">
    <p class="eyebrow"><span class="dot" aria-hidden="true"></span> 参考 · 有声书交付规格</p>
    <h1>ACX 音频规格清单：导出的部分，和你仍然欠的部分</h1>
    <p>我们见过的退回，原因几乎都出在同一处：把导出的文件当成了成品。把一本书拆成分章，是软件擅长的部分；响度、峰值和版权声明，是它完全不碰的部分。</p>
  </div>
</section>

<section class="page-body">
  <div class="container">
    <div class="prose">

<div class="callout">
  <p><strong>写给谁</strong>：自己做有声版、交付给 ACX / Audible 或其他零售平台的独立作者与小工作室。</p>
  <p><strong>相关搜索</strong>：ACX 音频要求、有声书响度 RMS −23 dB −18 dB、峰值 −3 dB、底噪 −60 dB、192 kbps 44.1 kHz 单声道、按章一个文件、有声书片头片尾版权声明。</p>
</div>

<p>规格只有能被机械核对才有用。有声书交付规格的问题从来不是「保密」——它是公开的。问题是这十条里有一半描述的是<strong>音频本身的物理属性</strong>，而多数人最先想到的工具只生产<strong>文件</strong>。</p>
<p>所以这一页也按这个裂缝分成两段：先把规格做成能逐条打勾的清单，再说清楚哪些项目一次按章导出就能拿到，哪些必须你自己补。</p>

<h2>规格清单</h2>
<p>下表汇总的是 ACX 公布的音频提交技术要求。平台会修订帮助页，零售样章规则尤其改过不止一次，所以首次交付前请逐条对照 ACX 当前帮助页核实，不要相信任何二手文章——包括这一篇。</p>

<table style="width:100%;border-collapse:collapse;font-size:0.92rem;margin:18px 0">
  <thead>
    <tr style="text-align:left;border-bottom:1px solid rgba(16,23,38,0.18)">
      <th style="padding:8px 10px">项目</th>
      <th style="padding:8px 10px">要求</th>
      <th style="padding:8px 10px">怎么核对</th>
    </tr>
  </thead>
  <tbody>
    <tr style="border-bottom:1px solid rgba(16,23,38,0.08)">
      <td style="padding:8px 10px">容器格式</td>
      <td style="padding:8px 10px">MP3</td>
      <td style="padding:8px 10px">看扩展名与编码</td>
    </tr>
    <tr style="border-bottom:1px solid rgba(16,23,38,0.08)">
      <td style="padding:8px 10px">采样率</td>
      <td style="padding:8px 10px">44.1 kHz</td>
      <td style="padding:8px 10px">导出设置里选对，再重新打开文件看属性</td>
    </tr>
    <tr style="border-bottom:1px solid rgba(16,23,38,0.08)">
      <td style="padding:8px 10px">声道</td>
      <td style="padding:8px 10px">单声道（mono）</td>
      <td style="padding:8px 10px">同一个地方看——导出成双声道是最常见的静默失败</td>
    </tr>
    <tr style="border-bottom:1px solid rgba(16,23,38,0.08)">
      <td style="padding:8px 10px">比特率</td>
      <td style="padding:8px 10px">192 kbps 或更高，恒定</td>
      <td style="padding:8px 10px">文件属性；可变比特率会被判不合规</td>
    </tr>
    <tr style="border-bottom:1px solid rgba(16,23,38,0.08)">
      <td style="padding:8px 10px">响度</td>
      <td style="padding:8px 10px">RMS 在 −23 dB 至 −18 dB 之间</td>
      <td style="padding:8px 10px"><strong>必须用响度表</strong>，文件属性里看不到</td>
    </tr>
    <tr style="border-bottom:1px solid rgba(16,23,38,0.08)">
      <td style="padding:8px 10px">峰值</td>
      <td style="padding:8px 10px">低于 −3 dB</td>
      <td style="padding:8px 10px">测最响的那一章，不是测平均</td>
    </tr>
    <tr style="border-bottom:1px solid rgba(16,23,38,0.08)">
      <td style="padding:8px 10px">底噪</td>
      <td style="padding:8px 10px">不高于 −60 dB</td>
      <td style="padding:8px 10px">在静音段落上测</td>
    </tr>
    <tr style="border-bottom:1px solid rgba(16,23,38,0.08)">
      <td style="padding:8px 10px">分段</td>
      <td style="padding:8px 10px">每章 / 每节一个文件</td>
      <td style="padding:8px 10px">文件数对照目录</td>
    </tr>
    <tr style="border-bottom:1px solid rgba(16,23,38,0.08)">
      <td style="padding:8px 10px">首尾</td>
      <td style="padding:8px 10px">两端各留约 0.5–1 秒静音</td>
      <td style="padding:8px 10px">看波形；用耳朵听第一个和最后一个 1 秒</td>
    </tr>
    <tr>
      <td style="padding:8px 10px">版权声明</td>
      <td style="padding:8px 10px">片头片尾口播</td>
      <td style="padding:8px 10px">听第一个文件的头 20 秒和最后一个文件的尾 20 秒</td>
    </tr>
  </tbody>
</table>

<h2>为什么「按章一个文件」是规格，不是偏好</h2>
<p>一个九小时的 MP3 在技术上算音频，在实用上不可用：听众跳不到第四章，商店建不出章节列表，文件中任何一处瑕疵都意味着整包重传。</p>
<p>对你更重要的，是按章分文件让<strong>改稿变便宜</strong>。改一段，重导一章，重传一章。整包一个大文件时，任何改动都是一次全量；而平台规格一变，你要重建整个交付包，而不是换个设置重跑一次导出。这和<a href="{{ site.baseurl }}/articles/audiobook-delivery-file-structure/">先把文件结构做对、再去追发行规格</a>是同一个道理，覆盖面也不止 ACX——内部资料库、培训归档同样适用。</p>

<h2>一次按章导出，实际能给你什么</h2>
<p>在 Ebook Voice Player 里导入书稿、导出时选「按章分轨」，能得到三样正好对上上面清单的东西：与识别出的章节列表一致的文件数、带 ID3v2.4 章节标记和封面的 MP3、以及同一次导出附带的 SRT 或 LRC 字幕。</p>
<p>这覆盖了「分段」这一行、「容器格式」这一行，并且如果文件名序号补零，它同时给你一个排序正确的命名方案。这是一个实实在在的起跑优势——它是清单里「繁琐但不难」的那一半。</p>

<h2>它不做的四件事</h2>
<p>这部分值得读两遍，因为交付就失败在这里。</p>

<p><strong>一、响度与峰值。</strong>导出不等于母带处理。RMS 落在 −23 至 −18 dB、峰值低于 −3 dB，是成品音频被测量出来的属性，需要响度表加一次归一化。一章里混了英文和一大段短句，测出来就是比前一章响——那是素材特征，不是瑕疵。把归一化永远当作后期环节。</p>

<p><strong>二、首尾静音。</strong>真人录制的开头是录音室的底噪，合成文件则是直接开口。规格要求两端各留半秒到一秒静音时，这是你要加的剪辑，不是合成器会吐出来的东西。任何音频编辑器里每个文件五秒钟的事——也是整张清单上最常被跳过的一项。</p>

<p><strong>三、版权声明。</strong>片头片尾是口播文字，不是元数据。任何导出都不知道你的作者名、播音名和版权行怎么写。做法是把它写进书稿，作为第一节和最后一节，然后它就跟其他章节一样导出。这样做还有个好处：片尾声明会落在正确的位置，而不是被追加到最后一章的音频末尾。</p>

<p><strong>四、零售样章。</strong>平台会从音频里截一段做试听。如果片头声明太长，样章可能大半都是声明。先决定应该被先听到的是哪一段，再回头核对平台实际截到的是什么。</p>

<h2>可以直接粘进书稿的声明块</h2>
<pre style="overflow-x:auto;background:rgba(16,23,38,0.06);padding:14px 16px;border-radius:10px;font-size:0.86rem;line-height:1.6">片头：
《书名》
副标题（如有）
作者：XXX
播讲：XXX

片尾：
《书名》全文完，作者 XXX。
版权声明行（如使用）</pre>
<p>两个实操提醒。播讲名要和商店页面上用的一致，因为听众是拿这个名字去搜的。另外，如果你不止做一本，把这一块做成模板再导入——每本重新敲一遍，是作者名写错的唯一成因。</p>

<h2>上传前的五项核对</h2>
<p><strong>一、</strong>文件数等于章节数。少一章，几乎总是章节识别时被并进了上一章。</p>
<p><strong>二、</strong>至少测三章的响度，挑最轻的一章、最响的一章、和中间一章。</p>
<p><strong>三、</strong>峰值测最响的那一章。平均电平合格的章节，仍可能被某一句话顶到削波。</p>
<p><strong>四、</strong>听第一个文件和最后一个文件的头尾各 1 秒。截断和吞字总是先在边界暴露。</p>
<p><strong>五、</strong>在系统文件浏览器里看排序，不要在你自己的编辑器里看。如果第十章排在第一章旁边，说明序号没补零，上传后可能按错误顺序拼装。</p>

<div class="callout">
  <p><strong>说明白</strong>：Ebook Voice Player 产出的是带章节标记、可选字幕的分章 MP3，它<strong>不做母带级的交付规格达标处理</strong>。响度、峰值、首尾静音和版权声明都要你自己补——这一页存在的原因，正是这个缺口让首次交付被退回。</p>
</div>

      <p class="related-reading">相关阅读：<a href="{{ site.baseurl }}/articles/audiobook-delivery-file-structure/">发行规格之前，先把文件结构做对</a>、<a href="{{ site.baseurl }}/articles/self-published-audiobook-first-sample/">独立作者的第一份有声书样章</a>、<a href="{{ site.baseurl }}/articles/audiobook-cost-per-word-vs-local-render/">按字计费惩罚长书</a>、<a href="{{ site.baseurl }}/articles/long-form-audiobook-voice-consistency/">二十章，一个播讲人</a>。</p>

      <div class="cta-actions" style="margin-top: 2rem;">
        <a class="store-badge" href="https://apps.microsoft.com/detail/9nlhln1sjnbr?cid=DevShareMCLPCS&hl=zh-CN&gl=CN" rel="noopener" aria-label="在 Microsoft Store 获取 Ebook Voice Player">
          <svg class="store-badge-icon" aria-hidden="true"><use href="#i-store"/></svg>
          <span class="store-badge-text">
            <span class="store-badge-kicker">一次买断</span>
            <span class="store-badge-name">Microsoft Store</span>
          </span>
        </a>
      </div>
    </div>
  </div>
</section>
