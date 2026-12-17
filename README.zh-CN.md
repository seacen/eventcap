<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="EventCap 图标">
</p>

<h1 align="center">EventCap</h1>

<h3 align="center">台上一种语言，台下人人看懂。</h3>

<p align="center">
  <a href="https://eventcap.seacen.dev/zh-cn/download/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-zh-dark.svg"><img src="assets/download-zh.svg" height="54" alt="下载 EventCap"></picture></a>
</p>

<p align="center">
  <a href="https://github.com/seacen/eventcap/releases/latest"><img src="https://img.shields.io/github/v/release/seacen/eventcap?style=flat-square&label=%E7%89%88%E6%9C%AC&color=1D1D1F" alt="版本"></a>
  <img src="https://img.shields.io/badge/macOS_13%2B-Apple_%E8%8A%AF%E7%89%87-1D1D1F?style=flat-square" alt="macOS 13 或更高版本，Apple 芯片">
  <img src="https://img.shields.io/badge/Windows-%E5%8D%B3%E5%B0%86%E4%B8%8A%E6%9E%B6-8E8E93?style=flat-square" alt="Windows 版即将上架">
  <img src="https://img.shields.io/badge/%E5%85%8D%E8%B4%B9-1D1D1F?style=flat-square" alt="免费">
</p>

<p align="center">
  <a href="https://eventcap.seacen.dev/zh-cn/">官网</a> · <a href="https://eventcap.seacen.dev/zh-cn/docs/">文档</a> · <a href="mailto:mail@seacen.dev">联系我们</a> · <a href="./README.md">English</a> · <b>简体中文</b>
</p>

<p align="center"><img src="assets/hero-zh.gif" width="960" alt="讲者说英文，五种语言的字幕同时上大屏。"></p>

EventCap 用在全员大会、行业大会、年会这样的场合：讲者开口，会场大屏实时出现台下需要的语言，一块屏最多同时显示六种。讲者用 60 种语言里的哪一种讲都行，字幕能出其中 56 种。人名、品牌和内部说法照你们的术语表翻译，一整场不断；字幕用活动的配色、字体和 Logo。它装在会场的一台电脑上，现在支持 Mac，Windows 版即将上架；坐在调音台旁的一个人就能操作，也可以交给 AI 智能体。软件免费，只付阿里云的翻译费，比人工同传便宜几百倍。[^cost]

## 这些时候用得上

- **全员大会，讲者说英文，台下来自五六个国家**：几种语言一起上屏，讲者原话跟着，各国同事各看自己那一行，不用戴耳机。
- **讲者满口产品名、人名和内部缩写**：会前把讲者的 PPT 交给 AI 智能体，它整理出术语表，导出 Excel 请各国同事确认，确认回来的表再导入 EventCap。我们用 7 段英文演讲（共约 24 分钟）测过中、韩、日、越、泰五种字幕：有了术语表，术语照表写出的比例从 46% 升到 93%，人名从 11% 升到 97%。
- **大会一开就是半天**：每种语言分开翻译，一种断了，别的照常，断的那种约 2 秒自己接上。出了问题，台下的大屏也不会弹出报错，状况只显示在会务的窗口里。
- **主会场要用活动的品牌，还有几个分会场**：配色、字体、Logo 换成活动自己的，边改边看预览。有分会场或直播时，各语言在同一路视频画面里各占一条，EventCap 告诉 AV 每条的位置，AV 照着切画面，一个分会场或一路直播各给一种语言。
- **远程讲者在 Teams 里讲**：EventCap 直接收这台电脑播放的声音，会场大屏照样出字幕。
- **会后要把内容发给各国同事**：每场的文字稿按句子排好原文和各语言译文，导出成 Word、PDF 或 Markdown。

## 交给 AI 智能体

界面上能做的，AI 智能体都能做：整理术语表、打开字幕屏、换大屏版式、改品牌和字号、导出文字稿。你说开始，它才开始；你说停，它才停。API Key 它碰不到。

- **自动装好**：每次打开 EventCap，它会找这台电脑上装了哪些 AI 智能体，比如 Claude Code、Codex、Cursor、Qwen Code，把技能放进各自的技能文件夹；在「设置」页的「智能体」能看到已经装给了哪些。新开一个对话，直接说要做什么。
- **也可以装成 Claude Code 插件**：先运行 `/plugin marketplace add seacen/eventcap`，再运行 `/plugin install eventcap@eventcap`。
- **可以这样说**：“把讲者 PPT 里的人名和缩写整理进术语表，附上韩语、日语的建议译法。”“把字幕屏放到投影上。”“把这一场导出成只带韩语的 Word 文字稿。”
- **也可以用命令行**：智能体做的每件事都走 `eventcap` 命令，你自己也能直接用。Mac 上第一次打开 EventCap 后，新开的终端窗口里就能用；Windows 商店版自带这个命令。

字幕是机器翻译，人名和数字仍可能出错，重要活动请先彩排。

## 下载

**Mac**：Apple 芯片，macOS 13 或更高；要收 Mac 自己播放的声音，需 macOS 14.2 或更高。安装包已经过 Apple 公证。

**[下载 EventCap.dmg](https://github.com/seacen/eventcap/releases/latest/download/EventCap.dmg)** · 下载慢？[从官网下载](https://eventcap.seacen.dev/download/latest/EventCap.dmg)

<!-- Microsoft Store 上架后，把下面这行换成指向 https://apps.microsoft.com/detail/9PC6LW7BFBBZ 的链接，并把上面的 Windows 徽章改回「Windows 10 2004+ x64」。 -->
**Windows**：即将上架 Microsoft Store，之后由商店安装和更新。需要 64 位 Windows 10 2004 或更高。

**第一场之前**：

- 一个阿里云百炼账号：在百炼控制台复制 API Key 和业务空间地址，在 EventCap 的「设置」里填一次。会场电脑要能连上阿里云。
- 声音：调音台经 USB 声卡接进电脑，也可以用这台电脑播放的声音或麦克风。
- 一块给字幕用的屏：显示器、投影，或接到 AV 控台的一路视频输出。

怎么装、字幕屏和术语表怎么用、费用怎么算，见[文档](https://eventcap.seacen.dev/zh-cn/docs/)。

## 隐私与条款

讲者的声音从会场电脑直接发到你们自己的百炼账号，不经过我们。每场默认保存录音，开场前可以关掉；录音、文字稿和术语表都留在这台电脑上。

[隐私说明](./PRIVACY.zh-CN.md) · [使用条款](./TERMS.zh-CN.md) · [第三方声明](https://eventcap.seacen.dev/download/latest/ThirdPartyNotices.txt)。EventCap 不开源，本仓库只放发布版本和智能体用的技能。有问题请发邮件到 [mail@seacen.dev](mailto:mail@seacen.dev)。

[^cost]: 按 8 小时、5 种字幕语言、人工同传每种语言 2 人算，同样一天人工同传的费用是 EventCap 翻译费的 600 多倍到 1,100 多倍（阿里云百炼北京地域标价、实测用量；上海翻译公司公开报价，不含设备）。一场大约多少钱见[费用](https://eventcap.seacen.dev/zh-cn/docs/costs/)。

---

© 2026 Seacen Zhao · EventCap by Seacen
