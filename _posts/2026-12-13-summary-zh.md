---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 30 条内容中筛选出 5 条重要资讯。

---

**AI**
1. [OpenAI 仓库发布 abc 猜想预印本](#item-ai-news-1) ⭐️ 8.0/10

**Web 开发**
1. [Edge 尝试简化 PWA 安装：\`&lt;install&gt;\` 元素与跨浏览器阻力](#item-web-development-1) ⭐️ 6.0/10

**开源 / 开发工具**
1. [MediaTek AP 驱动被曝 WPA2/WPA3 认证绕过与 SAE 密钥恢复漏洞](#item-devtools-news-1) ⭐️ 8.0/10
2. [Home Assistant 发布 2026.12.2 关键安全更新](#item-devtools-news-2) ⭐️ 7.0/10
3. [GitHub Copilot 推出决策模型公开预览](#item-devtools-news-3) ⭐️ 7.0/10

---

## AI

<a id="item-ai-news-1"></a>
### [OpenAI 仓库发布 abc 猜想预印本](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 8.0/10

OpenAI 的 GitHub math 仓库发布了一篇题为《The abc conjecture》的预印本；Hacker News 讨论将其描述为对 abc 猜想的证明尝试，但本条材料未提供论文正文，也未见独立验证，因此结论是否成立仍无法确认。评论者称配套 Lean 形式化约 10 万行，其中 abc 部分约 2.7 万行、Transcendence 部分约 7 万行，不含 mathlib。同一批材料还被指涉及扩展黎曼猜想、经典黎曼猜想与 Schanuel 猜想等相关结果，但这些说法来自仓库链接和社区转述，尚非独立核验。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景」** abc 猜想是数论中一个关于互质整数 a+b=c 的猜想：它把 a、b、c 的素因子之积（即根数 rad\(abc\)）与 c 的大小联系起来，粗略地说，三者素因子各不相同的组合应当很稀少。Lean 是交互式定理证明器，把证明写成 Lean 代码并成功编译，意味着每一步推理都由机器按公理逐条检查，而不依赖同行人工审读。此前已有先例：据工具结果，Anthropic 的 Levent Alpöge 与 Claude 合作声称证明了黎曼猜想，并发布了 Lean 形式化，有报道称其已成功编译并通过 Lean 与 Mathlib 社区的联合确认。

**「对研究者的直接影响」** 对研究者而言，直接的后果是审查重点会从“命题能否被形式化”转向“形式化的陈述是否忠实于原始命题”：Lean 只核对推理步骤在语法上是否合规，并不保证形式陈述与非形式表述的含义一致（tool-3-3），而已有先例表明，自然语言论证与对外展示为“形式验证”的 Lean 形式化之间曾被指存在不匹配（tool-3-2）。因此，在这份规模可观的形式化开发被独立复核、且其陈述忠实性得到确认之前，数论界更宜将其视为待检验的工件，而非已确立的定理。

**「社区讨论」** 有评论者称，若这批结果成立，将与 Levent Alpöge 此前发表的 GRH 证明构成两条不同的 RH 证明路径，使 RH 在三周内出现两次突破；另一条评论则质疑 Alpöge 为何事先宣布相关结果却未发布。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dev.to/joho_todai/anthropic-mathematician-claims-proof-of-the-riemann-hypothesis-submits-lean-formalization-built-5911">Anthropic Mathematician Claims Proof of the Riemann Hypothesis ...</a></li>
<li><a href="https://www.datacamp.com/blog/ai-solved-riemann-hypothesis">Riemann Hypothesis : Two Proofs in One Day, One... | DataCamp</a></li>
<li><a href="https://www.kucoin.com/news/flash/anthropic-mathematician-s-riemann-hypothesis-proof-verified-by-lean-and-mathlib-communities">Anthropic Mathematician&#x27;s Proof of the Riemann Hypothesis ... | KuCoin</a></li>
<li><a href="https://digg.com/ai/pgrtagtz">A claimed mismatch between OpenAI &#x27;s announced Navier-Stokes...</a></li>
<li><a href="https://eu.36kr.com/en/p/4043601956033414">Wang&#x27;s Conjecture Fully Cracked by AI Overnight: Breakthrough in...</a></li>

</ul>
</details>

**标签**: `#abc conjecture`, `#Lean formalization`, `#number theory`, `#OpenAI`, `#unverified proof`

---

## Web 开发

<a id="item-web-development-1"></a>
### [Edge 尝试简化 PWA 安装：\`&lt;install&gt;\` 元素与跨浏览器阻力](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/) ⭐️ 6.0/10

Microsoft Edge 团队发布博客，介绍让 PWA 安装更简便的机制；从社区讨论看，相关方案涉及 HTML \`&lt;install&gt;\` 元素的 origin trial，而不是只依赖浏览器菜单或站点安装提示。该能力目前被描述为 Edge 侧实验，评论还指出 WebKit 已关闭相关 standards-position issue，跨浏览器落地仍不确定。博客链接的演示站点据评论已不再实现该功能，页面还留有 origin trial 于 2026-10-05 到期的注释，因此可验证的实现细节有限。

hackernews · sandromaglione · 12月13日 00:21 · [社区讨论](https://news.ycombinator.com/item?id=50871407)

**「背景」** PWA 安装入口通常由浏览器提供，站点只能通过各浏览器自己的机制影响安装提示；Chromium 生态使用 \`BeforeInstallPromptEvent\`，允许页面在用户触发后决定何时显示安装提示。WebKit 在 Issue \#619 中反对让专用 PWA 提供标准化、由浏览器渲染的安装控件，因此这类能力在 WebKit 上仍缺乏共识（tool-2-1）。

**「影响」** 开发者应把 \`&lt;install&gt;\` 视为 Edge origin trial 中的实验能力：不要照搬已失效的演示，需自行做特性检测，并为其他浏览器保留现有安装入口或回退。若参与 trial，还要跟踪令牌和到期时间，避免把安装流程绑定到单一浏览器。

**「社区讨论」** 有评论者检查后发现，博客链接的 yap.town 演示已移除相关实现，只留下 origin trial 到期注释，质疑该公告的可复现性。另一条评论则指出 WebKit 关闭了相关标准立场议题，并将阻力归因于应用商店收入动机，这属于社区观点而非已证实结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/WebKit/standards-positions/issues/619">BeforeInstallPromptEvent · Issue #619 · WebKit/standards ...</a></li>

</ul>
</details>

**标签**: `#PWA`, `#Microsoft Edge`, `#web install`, `#browser APIs`, `#standards`

---

## 开源 / 开发工具

<a id="item-devtools-news-1"></a>
### [MediaTek AP 驱动被曝 WPA2/WPA3 认证绕过与 SAE 密钥恢复漏洞](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

Openwall oss-security 邮件列表披露了 MediaTek Wi-Fi AP 驱动中的一组漏洞，包括 WPA2/WPA3 认证绕过、SAE 密钥恢复以及无需认证即可触发的拒绝服务。该披露与路由器、AP 及 OpenWrt 系统维护者直接相关，因为 MediaTek 芯片在这些设备中广泛使用。现有材料未给出受影响版本、补丁状态或缓解措施，实际暴露范围仍需以厂商公告和后续更新为准。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**「漏洞背景」** 许多消费级路由器和 AP 采用 MediaTek 的 \`mt\_wifi\` 驱动，而该驱动把 WPA2/WPA3 认证、WPS 和密钥生成放在内核中处理，因此这些环节的缺陷会直接绕过 Wi-Fi 密码保护。此次披露中的 WPA2 认证绕过对应 CVE-2025-20674；报告者称，MediaTek 7.6.7.3 源码中的修复并未出现在其检查过的 7.6.x 固件镜像中。

**「影响与处置」** 对使用 MediaTek mt\_wifi 的路由器或 AP 维护者来说，风险不只是“密码是否够强”：报告称，在 GL-MT6000（Flint 2）的固件 4.11.4、mt\_wifi 7.6.7.1 上，攻击者无需知道 Wi-Fi 密码，就能通过无线方式加入 WPA2 网络和仅启用 WPA3 的网络，并获得 DHCP 租约，而且关闭 WPS 也无法阻止。因此，应先把受影响设备视为无线边界可能已经失效，优先核对厂商驱动和固件修复；修复前，用独立 VLAN 或防火墙规则限制无线客户端访问管理界面。

**「社区讨论」** 评论者指出，历史上也出现过在 WPS 被“禁用”后仍可被利用的认证绕过，并提到 Broadcom 家用路由器 Wi-Fi 栈存在类似缺陷；另一位评论者强调 MediaTek 在 AP/路由器市场及 OpenWrt 生态中的普遍性。也有评论给出作者更详细的技术写作链接，提醒读者关注实际设备与固件配置。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt_wifi AP driver ...</a></li>
<li><a href="https://shiftdelete.net/en/mediatek-wi-fi-driver-flaw-wpa3-password-bypass">MediaTek Wi-Fi Driver Flaw Lets Attackers Join WPA 3 Networks</a></li>
<li><a href="https://www.notebookcheck.net/Wi-Fi-password-may-not-protect-some-MediaTek-powered-Asus-TP-Link-and-Xiaomi-routers.1476091.0.html">Wi-Fi password may not protect some MediaTek -powered Asus...</a></li>
<li><a href="https://forum.gl-inet.com/t/wifi-auth-bypass-and-other-vulnerabilities-in-the-mediatek-wifi-driver/73842">Wifi auth bypass and other vulnerabilities in the Mediatek ...</a></li>
<li><a href="https://freenode.net/article/mediatek-s-closed-wi-fi-driver-can-skip-wpa2-and-wpa3-checks">MediaTek&#x27;s closed Wi-Fi driver can skip WPA2 and WPA3 checks</a></li>

</ul>
</details>

**标签**: `#Wi-Fi security`, `#MediaTek`, `#WPA2/WPA3`, `#OpenWrt`, `#vulnerability disclosure`

---

<a id="item-devtools-news-2"></a>
### [Home Assistant 发布 2026.12.2 关键安全更新](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 7.0/10

Home Assistant 2026.12.2 是该开源家庭自动化平台发布的关键安全更新，发布于 2026 年 12 月。当前给出的材料主要指向官方公告，未展开具体漏洞细节；社区讨论则提到底层 orjson 缺陷、升级迁移问题以及通过网络隔离降低暴露面的做法。对自行部署的用户而言，应先备份并核对配置迁移说明，再安排升级。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**「背景」** 此次更新针对 Home Assistant 所依赖的 orjson 库中被披露的严重漏洞。2026.12.2 以热修复形式替换受影响的 orjson 版本，相关公告建议用户更新以消除该风险。

**「升级与暴露面权衡」** 对将 Home Assistant 直接暴露在公网的用户，先收紧外部访问、改用 Tailscale 或 ZeroTier 等 VPN 再打补丁，能显著缩小攻击窗口，但代价是远程访问必须先建立 VPN 连接，移动端和自动化回调等场景需要额外配置。升级本身建议先做完整备份，尤其是跨多个版本升级时，设备命名等迁移逻辑可能与实际配置不匹配，导致升级后需要手工恢复。

**「社区讨论」** 有评论者报告，从 2026.9 升级后（Docker、外部配置目录）设备名称全部丢失，并怀疑自己的配置不匹配官方迁移说明；也有人称升级流程会先自动备份、过程一直顺利，另有用户表示仅通过 WireGuard 访问，因此风险较低。

<details><summary>参考链接</summary>
<ul>
<li>Critical security update in Home Assistant 2026.12.2</li>
<li>Update Home Assistant Core to address orjson vulnerabilities</li>
<li><a href="https://www.home-assistant.io/docs/configuration/remote/">Remote access to Home Assistant - Home Assistant</a></li>

</ul>
</details>

**标签**: `#home-assistant`, `#security-update`, `#open-source`, `#orjson`, `#upgrade-migration`

---

<a id="item-devtools-news-3"></a>
### [GitHub Copilot 推出决策模型公开预览](https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/) ⭐️ 7.0/10

GitHub Copilot 现在以公开预览的形式，在 SDK 和所有客户端中加入决策模型，可以程序化地回答是/否、多选和打分这三类结构化问题。SDK 侧通过 \`decisions.ask\` RPC，在一次请求中基于共享上下文提出最多 32 个问题，并可用 \`models.list\` 发现 \`gpt-6-luna-decisions\`、\`microsoft-decision-1-1\` 等可用模型。CLI 侧可以在 \`copilot -p\` 中加上 \`--decision\` 选项（布尔或多选），把管道输入作为共享上下文，输出简洁文本或 JSONL，供脚本、技能和工作流使用。该功能面向所有 Copilot 套餐开放，但仅用于程序化和无头调用，不会出现在交互式模型选择器中。

rss · GitHub Changelog · 12月12日 20:14

**「背景」** 在智能体与自动化工作流中，判断某个 issue 是否需要升级、选择工具或工作流、给输出打分，往往只需要一次快速分类或路由，而不值得占用完整对话轮次。GitHub 将这类结构化判断抽成决策模型，使 SDK 与 CLI 能通过单次请求返回是/否、多选或评分结果。

**「影响」** 对于需要在 agent 流程中做快速分类、路由或打分的团队来说，单次调用就能得到带概率的答案，可以省去一整轮对话的延迟和 token 开销；但该功能目前处于公开预览，而且只能通过无头或编程入口使用，因此在接入前应当预期接口和模型名可能变化，并按独立于交互式聊天的通道来设计。

**标签**: `#GitHub Copilot`, `#SDK`, `#decision models`, `#AI agents`, `#public preview`

---