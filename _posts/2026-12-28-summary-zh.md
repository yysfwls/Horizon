---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 35 条内容中筛选出 7 条重要资讯。

---

**AI**
1. [特朗普拒签芯片出口管制法案，法案将自动生效](#item-ai-news-1) ⭐️ 8.0/10
2. [Antigravity 开放云端部署：所有用户可直接发布应用](#item-ai-news-2) ⭐️ 7.0/10
3. [SK 海力士提前启动 HBM4E 量产，先推八层 32 GB 版本](#item-ai-news-3) ⭐️ 7.0/10
4. [日本放宽无驾驶座自动驾驶车安全标准](#item-ai-news-4) ⭐️ 7.0/10

**开源 / 开发工具**
1. [Asahi Linux 7.4 进展报告](#item-devtools-news-1) ⭐️ 8.0/10
2. [第 40 届 Chaos Communication Congress：Model\_Citizens](#item-devtools-news-2) ⭐️ 6.0/10
3. [缩减轮数 SHA-512 碰撞攻击推进至 38 步](#item-devtools-news-3) ⭐️ 6.0/10

---

## AI

<a id="item-ai-news-1"></a>
### [特朗普拒签芯片出口管制法案，法案将自动生效](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

据美联社报道，美国总统特朗普表示拒绝签署《2026 年出口管制现代化法案》，称其“没有必要”且损害美中关系，但明确不会行使否决权；报道指出，该法案将于 2027 年 1 月 1 日自动生效。法案将先进 AI 芯片出口限制由行政规则上升为法律，写入总处理性能、DRAM 带宽等门槛，并禁止英伟达 Blackwell 级别芯片对华出口，同时要求受控芯片配备位置验证等安全机制。法案还拟对远程访问美制受控 AI 芯片实施许可证管理，禁止晶圆代工厂将服务美国客户的产能挪用于对华出口，并将同型号受控芯片对华及澳门的累计出货量限制为美国境内交付量的 50%。此外，法案要求盟友限期对齐出口管制，首次纳入针对“AI 模型蒸馏”的条款，并将单次违规民事罚款上限从 30 万美元提高至 120 万美元或交易金额的 4 倍。

telegram · zaihuapd · 12月28日 01:01

**「立法背景」** 《2026 年出口管制现代化法案》此前已在国会通过：参议院一致通过后，众议院以 331 票赞成、0 票反对通过，其目的在于限制特朗普政府批准先进 AI 芯片对华出口的权限。此前美国对华芯片限制主要依赖商务部行政规则，行政部门在具体门槛和许可审批上拥有较大裁量空间，而该法案将相关限制写入法律。

**「影响」** 对企业的直接后果是，自 2027 年 1 月 1 日起，向中国出口受控 AI 芯片、通过境外云算力远程提供相关芯片访问，以及使用受控设备为相关客户代工，将面临逐笔许可和更严格的流向核查；由于性能门槛被写入法律，企业难以再指望行政部门单方面放宽，只能等待国会修法。盟友还被要求 150 天内对齐管制，否则美国可能扩大域外管辖，这使 ASML 等设备供应商及其维护服务客户面临更高的合规不确定性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/22/trump-ai-chip-export-controls-bill-china-nvidia.html">Trump noncommittal on AI chip export bill</a></li>
<li><a href="https://www.nbcnews.com/business/markets/export-controls-nvidia-asml-trump-stocks-rcna615947">New export controls put global AI chip industry on edge</a></li>
<li><a href="https://www.trendforce.com/news/2026/12/24/news-u-s-china-extend-trade-truce-to-july-2027-but-chip-export-bill-could-reignite-trade-tensions/">[News] U.S., China Extend Trade Truce to July 2027, but Chip Export ...</a></li>

</ul>
</details>

**标签**: `#AI chip export controls`, `#US policy`, `#Nvidia`, `#semiconductor supply chain`, `#cloud compute`

---

<a id="item-ai-news-2"></a>
### [Antigravity 开放云端部署：所有用户可直接发布应用](https://x.com/_mohansolo/status/2136898716070227969) ⭐️ 7.0/10

Google DeepMind 的 Varun Mohan 宣布，所有 Antigravity 用户都可以直接通过 Google Cloud 上的远程代理部署应用，不需要在本地配置云工具。符合条件的 Google AI Pro 或 Ultra 个人账号不用绑定信用卡，最多可以免费部署 10 个线上应用。用户只需在对话中描述应用，系统就会自动配置 Cloud Run、Firestore 和 Google 登录，并生成一个可分享的 HTTPS 链接。该消息来自二手社交平台帖文，细节尚未得到进一步验证。

telegram · zaihuapd · 12月27日 03:00

**「背景」** Antigravity 的 Remote Agents 是运行在 Google 托管的隔离云环境中的云端代理，不依赖本地机器，任务可在合上笔记本后继续运行（tool-2-1）。Google 文档说明，Antigravity Apps 可通过 Remote Agents 直接发布 Web 应用、站点和 API，并面向符合条件的个人 Google AI Pro 或 Ultra 账号提供最多 10 个免费线上应用且无需信用卡（tool-2-2）；相关报道也指出，文档仍保留这一账号门槛（tool-2-3）。

**「影响」** 对于个人开发者，这种流程将应用从“对话中描述”推进到“可分享上线”，省去了手动配置托管、数据库和身份验证的步骤；符合条件的账号还可以在不绑定信用卡的情况下完成最多 10 次免费部署。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://antigravity.google/docs/remote-agents/">Remote Agents | Google Antigravity Docs</a></li>
<li><a href="https://antigravity.google/docs/apps/">Deploy and host apps | Google Antigravity Docs</a></li>
<li><a href="https://dev.to/paullovelace/google-antigravity-remote-agents-can-now-deploy-live-apps-to-cloud-run-10-no-cost-apps-but-docs-3e64">Google Antigravity Remote Agents Can Now Deploy Live Apps to ...</a></li>

</ul>
</details>

**标签**: `#Google Antigravity`, `#AI coding`, `#Cloud deployment`, `#Google Cloud`, `#Developer tools`

---

<a id="item-ai-news-3"></a>
### [SK 海力士提前启动 HBM4E 量产，先推八层 32 GB 版本](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 7.0/10

SK 海力士 12 月 27 日宣布已完成面向 AI 的下一代 DRAM「HBM4E」开发，并较原计划提前启动量产，先投产八层 32 GB 版本，由 8 颗 32 Gb 裸片垂直堆叠。该产品采用第六代 10 纳米级工艺 DRAM、12 纳米基底芯片与 Advanced MR-MUF 封装，每引脚速率超过 16 Gbps，能效较上一代 HBM4 提升逾 20%。SK 海力士已于 6 月开始为 12 层 48 GB 版本送样，彭博报道指此举正值其与三星电子的竞争加剧。上述指标来自 SK 海力士一方的说法，目前公开摘要未提供客户、量产规模或独立测试数据。

telegram · zaihuapd · 12月27日 06:06

**「背景」** 高带宽内存（HBM）通过垂直堆叠 DRAM 裸片，为 AI 加速器提供高带宽；HBM4E 是 SK 海力士在 HBM4 之后的下一代产品。SK 海力士今年 6 月已开始送样 12 层 48 GB HBM4E，此次先行量产的是 8 层 32 GB 版本。

**「影响」** 对 AI 加速器厂商和云运营商而言，HBM4E 提前量产意味着下一代高带宽内存的供应起点前移：先行投产的八层 32 GB 版本已进入量产，而容量更高的 12 层 48 GB 版本仍处于送样阶段。考虑到 SK 海力士此前在 HBM4 上约占英伟达供应量的 54%，其量产节奏将影响头部 AI 芯片可用的内存容量与能效，并加大三星的竞争压力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.skhynix.com/en/mass-production-hbm4e/">SK hynix Completes Development and Begins Mass Production of...</a></li>
<li><a href="https://www.vlsi.kr/en/hbm-demand-beyond-nvidia-7-facts-en/">HBM Demand Moves Beyond Nvidia : Samsung &#x27;s 65% Mix</a></li>

</ul>
</details>

**标签**: `#HBM4E`, `#SK Hynix`, `#AI memory`, `#semiconductors`, `#AI infrastructure`

---

<a id="item-ai-news-4"></a>
### [日本放宽无驾驶座自动驾驶车安全标准](https://claypier.com/mlit-driverless-vehicle-safety-standards) ⭐️ 7.0/10

日本国土交通省于 12 月 25 日宣布修订车辆安全标准，自 12 月 27 日起，对不设驾驶座的自动驾驶车免除方向盘、踏板和后视镜要求，但豁免仅限手动驾驶速度不超过每小时 6 公里的车辆。碰撞乘员保护标准的豁免只适用于无驾驶座货车，乘用车和巴士仍须达标。修订还引入联合国 3 级、4 级自动驾驶国际标准，要求安全性不低于具备能力且谨慎的人类驾驶员；新型车自 2027 年 1 月 30 日起适用，继续生产车型自 2028 年 9 月 1 日起适用。

telegram · zaihuapd · 12月28日 02:34

**「背景」** 联合国世界车辆法规协调论坛（WP.29）已于 6 月就无手动控制装置的车辆安全规则达成一致，日本此次修订即在此基础上展开。日本国土交通省此前也向车辆安全研究会表示，将于 12 月修订国内标准以引入联合国第 185 号法规，新车型自 2027 年 1 月起适用。

**「影响」** 无驾驶座自动驾驶货车可在满足手动驾驶低速限制的前提下采用无方向盘、无踏板设计，而乘用车和巴士仍需符合碰撞乘员保护标准；相关企业规划车型认证时还需按 2027 年和 2028 年两个时间点适配联合国 3 级、4 级标准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.driverless.news/article/japan-mlit-steering-wheel-free-certification">Japan Moves to Certify Driverless Cars Without Steering Wheels or...</a></li>
<li><a href="https://sdvsector.com/news/2026-11-05-mlit-un-r185-ads-domestic-standards-january-2027">Japan plans to apply the UN automated driving regulation to new...</a></li>

</ul>
</details>

**标签**: `#autonomous vehicles`, `#regulation`, `#Japan`, `#safety standards`, `#UNECE`

---

## 开源 / 开发工具

<a id="item-devtools-news-1"></a>
### [Asahi Linux 7.4 进展报告](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 项目发布了 7.4 进展报告，内容集中在 Apple 硬件的逆向工程与 Linux 驱动支持工作。讨论中被点名的章节包括对触控板 Taptic Engine 工作原理的拆解，以及对采样率问题的分析。由于报告原文未能获取，具体版本变更与支持范围尚不清楚，以下判断主要依据已提供的分析摘要和社区讨论。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Apple Silicon Mac 的硬件文档大多未公开，要在其上运行 Linux 就必须逐项逆向触控板、音频、虚拟化等组件，Asahi Linux 的报告正是记录这些逐项进展。本期 7.4 报告涉及 M5 系列的初始 DeviceTree、M3 CPU 的 KVM 虚拟化支持，以及 M1 MacBook Air/Pro 的 96 kHz 音频播放修复（tool-2-1、tool-2-2、tool-2-3）。社区讨论也聚焦于这类逆向细节，例如报告中对 Apple 触控板 Taptic Engine 振动干涉原理的拆解，以及 Touch ID 尚未支持仍是部分用户暂缓安装的原因。

**「影响」** 对 Apple Silicon Mac 上的 Linux 使用者来说，这类报告的价值在于公开底层硬件的实测与逆向细节，便于开发者和用户判断自己的机型是否已被覆盖；不过报告本身只是进展播报，而评论显示 Touch ID 支持仍未到位，部分用户因此仍把安装计划往后推。

**「社区讨论」** 有评论者认为该系列更新“信息量极大”，并称报告对触控板的剖析比其以往见过的资料更深入，采样率一节也获得类似评价。另一位用户表示自己在 M1 Pro 上使用 NixOS 运行 Asahi Linux，体验优于其他方案；也有人提到 Touch ID 尚未支持，因此暂缓安装；评论区还出现了将 Asahi 与其他“ARM Mac 上运行 Linux”项目进行对比的提问。

<details><summary>参考链接</summary>
<ul>
<li>Asahi Linux&#x27;s Linux 7.4 report spans M3 VMs, MSR video offload, and trackpad fixes | LavX News</li>
<li>Asahi Linux Progress Linux 7.4 (asahilinux.org) | Tech Bytes</li>
<li>Asahi Linux 7.4 boots Apple M5 and adds M3 KVM virtualization | MLQ.ai</li>

</ul>
</details>

**标签**: `#Asahi Linux`, `#Linux on Apple Silicon`, `#reverse engineering`, `#hardware drivers`, `#open-source`

---

<a id="item-devtools-news-2"></a>
### [第 40 届 Chaos Communication Congress：Model\_Citizens](https://events.ccc.de/congress/2026/infos/startpage.html) ⭐️ 6.0/10

这是第 40 届 Chaos Communication Congress（40C3）的活动页面，主题标为“Model\_Citizens”。该条目是会议信息入口，而非软件发布；社区评论补充了直播地址 https://streaming.media.ccc.de/40c3/，并讨论了如何从议程中发现值得观看的演讲。

hackernews · sebastian\_z · 12月27日 15:05 · [社区讨论](https://news.ycombinator.com/item?id=51074580)

**「背景」** Chaos Communication Congress 是由混沌计算机俱乐部（CCC）与志愿者组织的年度四天会议，议题覆盖技术、社会与乌托邦。根据 media.ccc.de 的介绍，第 40 届大会（40C3）于 2026 年 12 月 27 日至 30 日在汉堡举行。该条目指向大会信息入口，而不是软件项目或工具发布。

**「观看与兼容性」** 对远程参会者而言，直接打开 40c3 直播链接可避开部分客户端中节目发现体验不佳的问题；但依赖第三方客户端观看存在兼容性风险，NewPipe 曾发布 0.29.1 热修复以恢复 media.ccc.de 直播流，因此应确认客户端版本，并保留网页直播作为回退。

**「社区讨论」** 有评论者给出直播直链，并指出通过 NewPipie 浏览 CCC 视频时仍不便发现内容，因为活动列表没有清晰排序；另有人感叹值得关注的演讲逐年变少，同时列出了自己期待的议题，如“Routing ohne CPU”“Fuzzing is not dead”和“Formal verification in Lean”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://media.ccc.de/b/congress/2026">40C3: Model Citizens - media.ccc.de</a></li>
<li>NewPipe | F-Droid - Free and Open Source Android App Repository</li>

</ul>
</details>

**标签**: `#hacker-conference`, `#security`, `#livestream`, `#open-source-community`, `#technical-talks`

---

<a id="item-devtools-news-3"></a>
### [缩减轮数 SHA-512 碰撞攻击推进至 38 步](https://eprint.iacr.org/2026/3595) ⭐️ 6.0/10

一篇新论文报告了对缩减轮数 SHA-512 变体的改进碰撞攻击，使实用化碰撞攻击推进到 80 步中的 38 步。作者同时指出其方法可应用于 38–39 步的 SHA-256，但完整 80 步 SHA-512 尚未被攻破，这属于密码分析进展而非算法失效。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** 哈希碰撞攻击旨在寻找两条不同消息，使其产生相同的摘要值。SHA-512 完整算法包含 80 步；当前研究针对的是削弱后的减轮变体，用于评估其安全余量并追踪密码分析进展，而非已经攻破完整 SHA-512。

**「影响」** 对绝大多数开发者而言，现有 SHA-512 的使用场景和迁移计划无需改变；现实价值在于给密码学研究者与安全规划者提供安全裕度随时间收窄的量化参考。

**「社区讨论」** 评论者强调 38/80 步仍是很弱的缩减版本，有人指出学界已有针对 57 轮 SHA-512 的攻击，MD5 与 SHA-1 在发布后十年内即被攻破，而 SHA-256/SHA-512 已存在约 25 年仍未破。也有人关注到 38 步之后的陡峭断层：从 38 步到 39 步工作量从 2^53.58 升到 2^93.01，并据此主张在参数选择上留出更大安全裕度。

**标签**: `#cryptography`, `#SHA-512`, `#collision-attacks`, `#security-research`, `#reduced-round-cryptanalysis`

---