---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 43 条内容中筛选出 8 条重要资讯。

---

**AI**
1. [中国发布首个 L2 组合驾驶辅助强制性国标，2027 年 1 月 1 日实施](#item-ai-news-1) ⭐️ 8.0/10
2. [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](#item-ai-news-2) ⭐️ 7.0/10
3. [小米发布 Xiaomi-Robotics-2 具身模型，称可连续作业 20 小时](#item-ai-news-3) ⭐️ 7.0/10
4. [报道称 SpaceX 曾用 Anthropic 模型训练 Grok，遭异议后访问被切断](#item-ai-news-4) ⭐️ 7.0/10

**Web 开发**
1. [Ladybird 引擎推出 Windows 版本（alpha）](#item-web-development-1) ⭐️ 9.0/10

**开源 / 开发工具**
1. [NIST 加密算法迁移项目页](#item-devtools-news-1) ⭐️ 8.0/10
2. [美国政府发布后量子密码后续联合声明](#item-devtools-news-2) ⭐️ 7.0/10
3. [用转义序列给终端模拟器做指纹识别](#item-devtools-news-3) ⭐️ 7.0/10

---

## AI

<a id="item-ai-news-1"></a>
### [中国发布首个 L2 组合驾驶辅助强制性国标，2027 年 1 月 1 日实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 8.0/10

市场监管总局于 12 月 30 日宣布，《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）强制性国家标准将从 2027 年 1 月 1 日起实施，这是中国 L2 级组合驾驶辅助的首个强制性国家标准。标准按功能将组合驾驶辅助划分为基础单车道、基础多车道和领航驾驶辅助三类，并对驾驶员状态检测与人机交互提出明确要求，以厘清驾驶员与系统的责任边界。试验场景纳入施工区域识别与响应、环岛通行等国内典型道路场景，同时规定了数据记录要求。报道仅概述了标准的框架性内容，具体技术条款与限值仍需查阅标准全文。

telegram · zaihuapd · 12月30日 13:38

**「标准背景与实施过渡」** GB 47955—2026《智能网联汽车 组合驾驶辅助系统安全要求》由工业和信息化部组织制定并归口，于 2026 年 6 月 27 日由国家市场监督管理总局、国家标准化管理委员会批准发布，是我国首部针对组合驾驶辅助系统的强制性国家标准。按照发布时的安排，新申请型式批准的车型自 2027 年 1 月 1 日起执行，已获得型式批准的在产车型自 2028 年 1 月 1 日起执行，事故数据记录相关要求延期一年实施。

**「影响」** 2027 年 1 月 1 日起，新车的组合驾驶辅助系统须符合该强制性国标。鉴于截至 2026 年，我国搭载组合驾驶辅助功能的乘用车新车渗透率已达 70%，车企与 ADAS 供应商需在此期限前调整功能分类，并落实驾驶员状态检测、典型道路场景测试和数据记录等要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.miit.gov.cn/jgsj/zbys/qcgy/art/2026/art_7bcb480b0db5432f8542157a9fc12841.html">《智能网联汽车 组合驾驶辅助系统安全要求》强制性国家标准正式发布</a></li>
<li><a href="https://news.qq.com/rain/a/20260701A07LSK00">GB 47955-2026正式发布！我国首部L2组合驾驶辅助系统强制性国家标准来...</a></li>
<li><a href="https://auto.ifeng.com/c/8uR8qEv4aLe">【网通社快报】 L 2 级 辅 助 驾 驶 强 制 性 国 标 出台， 2027 年起新 车 须达 标</a></li>
<li><a href="https://chejiahao.autohome.com.cn/info/25871838">我 国 发布 组 合 驾 驶 辅 助 系统 强 制 性 国 家 标 准 将于 2027 ... | 汽 车 之家</a></li>

</ul>
</details>

**标签**: `#L2 autonomous driving`, `#China regulation`, `#safety standard`, `#ADAS`, `#policy`

---

<a id="item-ai-news-2"></a>
### [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

12 月 30 日，Qwen 发布图像生成与编辑模型 Qwen-Image-3.5，支持文生图、图生图和多轮编辑。官方称，该模型经过 100 轮以上编辑仍能保持像素级一致，单次可参考最多 10 张图片，原生输出 RGBA 透明图像，并支持数十种语言文本渲染。API 定价为输入每张 0.008 美元、1K 与 2K 同价，输出 1K 每张 0.012 美元、2K 每张 0.024 美元；目前来源仅为简短帖文摘要，未给出技术细节或独立基准结果。

telegram · zaihuapd · 12月30日 09:56

**「背景」** Qwen 此前已通过 OpenAI 兼容接口和 DashScope API 提供 Qwen-Image 系列的图像生成与编辑能力。官方文档将 Qwen-Image-3.5 定位为统一生成与编辑模型，称其相比前代推理显著加快、视觉一致性提升，并可在单次请求中组合最多 10 张参考图，用于人物、商品、背景和风格等参考。

**「影响」** 开发者可按张估算 API 成本，并在同一模型流程中使用透明通道输出和连续多轮编辑，不必为抠图或反复修图额外拼接其他工具。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5">qwen-image-3.5 - Alibaba Cloud Documentation Center</a></li>
<li><a href="https://help.aliyun.com/en/model-studio/qwen-image-generation-and-editing-api-reference">Qwen Image Generation and Editing API Reference</a></li>
<li><a href="https://www.qwencloud.com/models/qwen-image-3.5?region=ap-southeast-1">Qwen-Image-3.5 - QwenCloud</a></li>

</ul>
</details>

**标签**: `#image generation`, `#image editing`, `#Qwen`, `#model release`, `#API pricing`

---

<a id="item-ai-news-3"></a>
### [小米发布 Xiaomi-Robotics-2 具身模型，称可连续作业 20 小时](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布具身模型 Xiaomi-Robotics-2，称其为国内首个“真实场景开箱即用”的具身模型，并在 48 项开放任务评测中取得 78.1% 的平均任务进度和 54.2% 的成功率。小米称，在小米汽车工厂拆料箱工位，该模型驱动两台机器人连续 20 小时自主作业，折叠 3,294 个料箱。公司还表示，用五分之一微调数据即可达到上一代使用全量数据的表现，并计划开源模型、提供 API 服务；上述数据均为小米自行披露，尚无独立验证。

telegram · zaihuapd · 12月30日 11:40

**「背景」** 通用机器人基座模型通常指用一套模型权重支撑多种机器人操作任务，并能在部署后适应新场景。小米将 Xiaomi-Robotics-2 定位为新一代通用机器人基座模型，此次发布的重点在于开放场景下的“开箱即用”与复杂新任务的低成本适配。按其说法，上一代模型在适配新场景时依赖全量微调数据。

**「影响」** 计划中的模型开源和 API 服务将为开发者和机器人团队提供新的具身模型选择，而工厂拆料箱作业则展示了该模型在连续自主操作场景中的潜在部署方式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ithome.com/1/049/685.htm">国内首个“真实场景开箱即用”的具身模型：小米发布 Xiaomi-Robotics-2...</a></li>
<li><a href="https://cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g">小米发布Xiaomi-Robotics-2：具身模型走向开放场景“开箱即用”</a></li>

</ul>
</details>

**标签**: `#embodied AI`, `#robotics`, `#Xiaomi`, `#model release`, `#manufacturing deployment`

---

<a id="item-ai-news-4"></a>
### [报道称 SpaceX 曾用 Anthropic 模型训练 Grok，遭异议后访问被切断](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

据《纽约时报》援引知情人士报道，SpaceX 工程师曾秘密使用 Anthropic 的 AI 模型训练 Grok 聊天机器人。Anthropic 高管得知后向 SpaceX 提出异议，SpaceX 随即切断员工对 Anthropic 模型的访问，并叫停涉及数百名员工的 Grok 训练项目；特斯拉工程师的访问也在同期被切断。数日后，特斯拉及部分 SpaceX 工程师的访问恢复，但参与 Grok 训练的人员被永久切断。该报道目前依赖匿名消息源，尚无当事方公开确认。

telegram · zaihuapd · 12月30日 15:59

**「背景」** Grok 是 xAI 的聊天机器人。据《纽约时报》报道，SpaceX 和特斯拉工程师此前可使用 Anthropic 的 Claude 模型，而相关访问权限在上月已“立即生效”停用；这为本次有关 SpaceX 使用 Anthropic 模型训练 Grok 的争议提供了前情。

**「影响」** 若报道属实，这一争议可能促使企业在使用第三方模型进行竞争性训练时更严格地审查服务条款、访问权限与使用记录，模型提供商也可能加强对类似用途的监控和限制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.yahoo.com/technology/ai/articles/spacex-reportedly-cut-off-anthropic-172042752.html?fr=sycsrp_catchall">SpaceX Reportedly Cut Off From Anthropic AI Models After ...</a></li>
<li><a href="https://www.forbes.com/sites/maryroeloffs/2026/12/30/spacex-engineers-caught-secretly-training-grok-on-anthropics-claude-report-says/">SpaceX Engineers Caught Secretly Training Grok On Anthropic’s ...</a></li>

</ul>
</details>

**标签**: `#AI industry`, `#Anthropic`, `#xAI/Grok`, `#model access`, `#AI policy`

---

## Web 开发

<a id="item-web-development-1"></a>
### [Ladybird 引擎推出 Windows 版本（alpha）](https://ladybird.org/posts/windows-alpha/) ⭐️ 9.0/10

独立于 Chromium 的浏览器引擎 Ladybird 宣布可在 Windows 上使用，帖子路径标明这是 alpha 阶段版本。Ladybird 是从零编写的非 Chromium 渲染引擎，此前主要在 macOS 等平台被试用；本次扩展把覆盖面推向 Windows 桌面和潜在嵌入场景。由于原文没有给出具体版本号、构建方式或兼容性说明，细节仍以下游实测为准。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是由非营利组织 Ladybird Browser Initiative 开发的开源浏览器，采用 BSD 2-Clause 许可证，定位为独立于 Chromium 的浏览器实现。此次发布的 Windows alpha 面向 Windows 平台，下载版本从 2026.53.0 开始。

**「影响」** 对嵌入场景的开发者来说，Ladybird 现在值得纳入 Windows 下的评估：社区已有人把它作为渲染后端，通过共享内存缓冲区把画面合并进终端图形框架，并看重其较小的运行时、嵌入 API 与许可证。但 alpha 阶段的信息和稳定性尚不完整，建议先用于非关键路径，并与现有引擎对比重画布站点和 WASM 应用的延迟。

**「社区讨论」** 有开发者称 Ladybird 是首个“适合嵌入”的非 Chromium 引擎，并预期会出现基于它的 Electron、Tauri 类方案；另有实测反馈：macOS 上密集 canvas 站点略慢于 Chrome，重型 WASM 乐器延迟多约 50–100ms，内存从空载 112MB 到播放 YouTube 视频 570MB、五六个重站点约 1.5GB，关闭后回落至 180MB。也有人提到首次启动未产生对外请求，并确认可使用 uBlock Origin 的 XPI 扩展。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_%28web_browser%29">Ladybird (web browser ) - Wikipedia</a></li>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>

</ul>
</details>

**标签**: `#browser-engine`, `#ladybird`, `#windows`, `#embedding`, `#web-compatibility`

---

## 开源 / 开发工具

<a id="item-devtools-news-1"></a>
### [NIST 加密算法迁移项目页](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

NIST 的 Cryptographic Algorithm Transitions 项目页是一份面向加密算法迁移的参考资源，Hacker News 上的讨论主要聚焦后量子迁移和长期弃用时间表。当前条目没有提供页面正文，也没有表明这是新发布的规范或工具，因此具体时间节点和算法适用范围仍需核对 NIST 原页。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** 该页面是 NIST 的加密算法迁移项目参考，用于说明现有标准中易受量子计算攻击的算法如何分阶段弃用，并衔接 2024 年发布的后量子算法标准 \[tool-2-3\]。NIST 列出的时间线包括：2028 年 12 月 31 日后弃用 RSA 及 P-384 以上曲线的椭圆曲线密码，2032 年 12 月 31 日后计划普遍禁止易受量子攻击的公钥算法 \[tool-2-1\]\[tool-2-2\]。

**「影响」** 安全团队可把它作为盘点 RSA/ECC 依赖、安排后量子迁移与弃用计划的入口；但在缺少页面正文的情况下，不宜把评论中转述的 2028 年弃用节点或时间表直接当作正式要求写入合规与升级计划。

**「社区讨论」** 有评论质疑将 RSA 及 P-384 以上曲线的弃用节点放在 2028 年底是否过于宽松，并认为当前信息仍不具体、可能在 1 月中旬有更明确公布；也有用户追问现阶段 SSH 密钥和 JWT 应使用哪些算法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions/timelines">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography">NIST Report Provides Guidelines for Transition to Post ...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#post-quantum`, `#NIST`, `#security`, `#migration`

---

<a id="item-devtools-news-2"></a>
### [美国政府发布后量子密码后续联合声明](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 7.0/10

美国政府发布关于后量子密码（PQC）的后续联合声明，并在 Hacker News 上引发讨论；该声明被视为与密码迁移规划和合规相关。由于提供的材料不含声明正文，具体算法清单、时间表或强制要求仍无法从本稿核实。评论中有人认为，这次内容相比此前公告在算法类别甚至具体算法层面更明确，也有人仍将其视为既有公告的重申，但语气更强调紧迫性。

hackernews · ledoge · 12月30日 22:10 · [社区讨论](https://news.ycombinator.com/item?id=51125217)

**「背景」** 后量子密码（PQC）指目前被认为可抵御量子计算攻击的公钥算法，而现有加密体系向这类算法迁移需要长期规划。这份声明是美国政府继 2026 年 12 月 2 日联合声明之后的后续文件，为私营部门提供更具体的算法优先级指引，以推进 PQC 迁移。

**「实际影响」** 安全与合规团队因此可以按官方点名的具体算法类别来排序迁移和清点工作，而不只是依据笼统的 PQC 时间表；但要把这些优先级映射到 FIPS/NIST 800-171 等既有要求，仍需等待 NIST 评估后发布更激进的弃用时间表，迁移计划应预留这一合规口径变化。

**「社区讨论」** 部分评论者认为，新声明针对特定算法类别、甚至个别算法给出了更具体的指导；另一些人则认为它只是延续此前的公告，并追问这是否会影响 FIPS 加密要求以及 NIST 800-171/CMMC 2.0 的合规工作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/">USG Follow - Up Joint Statement on Post - Quantum Cryptography</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/">USG Follow-Up Joint Statement on Post-Quantum Cryptography</a></li>
<li><a href="https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security">NIST Statement on Implications of Recent Research on ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#cryptographic standards`, `#security policy`, `#compliance`, `#developer impact`

---

<a id="item-devtools-news-3"></a>
### [用转义序列给终端模拟器做指纹识别](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

这场会议演讲演示了如何用精心构造的转义序列对终端模拟器进行指纹识别，并讨论其对隐私与兼容性的影响。内容面向 TUI 开发者、终端模拟器作者以及隐私和安全研究人员。现有材料未包含演讲正文，因此具体技术手法、涉及的终端和演示结果尚无法核实。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器安全议题此前多集中于代码执行：据演讲摘要，上世纪 90 年代已有针对键盘重映射攻击的 ANSI 防护，HD Moore 在 2003 年的《Terminal Emulator Security Issues》中则重点讨论了通过窗口标题应答实施命令注入。本次演讲把焦点从代码执行转向信息泄露，考察终端在收到精心构造的转义序列时可能暴露哪些信息。

**「实际影响」** 对 TUI 开发者和终端作者而言，终端能力探测存在取舍：探测宽度、颜色或字体有助于正确渲染，但同类转义序列及其响应时序也会暴露模拟器、字体等可识别信息。若应用不需要自适应渲染，可让用户显式选择能力，并避免把不可信文本直接拼接进应用发出的转义序列，以同时降低指纹面与注入风险。

**「社区讨论」** 有长期从事该主题的开发者补充，终端还可通过独特的 Unicode 宽度测量以及光标位置报告（CPR）的响应延迟来识别；另一位参与者给出实际用途：ASCII 艺术编辑器 Durdraw 若知道用户字体，就能更准确地导出 PNG/GIF。也有评论认为，用不可靠的启发式自动检测 256 色或 24 位转义序列本身可能侵犯隐私，更合适的做法是让用户明确选择显示方式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color">Fingerprinting the Terminally Online: Lies, Damned Lies, and ...</a></li>
<li><a href="https://fahrplan.events.ccc.de/congress/2026/fahrplan/event/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color/">[40c3] Fingerprinting the Terminally Online: Lies, Damned ...</a></li>
<li><a href="https://github.com/katzenpost/Tessera/blob/main/docs/TUI_SECURITY_GUIDELINES.md">Tessera/docs/TUI_SECURITY_GUIDELINES.md at main - GitHub</a></li>

</ul>
</details>

**标签**: `#terminal-emulators`, `#fingerprinting`, `#privacy`, `#security`, `#ansi-escape-sequences`

---