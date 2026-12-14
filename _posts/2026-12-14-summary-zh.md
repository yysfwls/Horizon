---
layout: default
title: "Horizon Summary: 2026-12-14 (ZH)"
date: 2026-12-14
lang: zh
---

> 从 40 条内容中筛选出 3 条重要资讯。

---

**开源 / 开发工具**
1. [Gravity Linux 发布 M4 Mac 支持，包含 Vulkan 1.4](#item-devtools-news-1) ⭐️ 7.0/10
2. [CVE-2026-146431：Dropbear SSH 时序泄漏可提取 ECDSA 私钥](#item-devtools-news-2) ⭐️ 7.0/10
3. [OnePlus Pad 2 Pro 的原生 macOS 移植尝试](#item-devtools-news-3) ⭐️ 6.0/10

---

## 开源 / 开发工具

<a id="item-devtools-news-1"></a>
### [Gravity Linux 发布 M4 Mac 支持，包含 Vulkan 1.4](https://gravitylinux.org/blog/m4-release/) ⭐️ 7.0/10

Gravity Linux 宣布其 Linux 版本支持 M4 Mac，并带来 Vulkan 1.4 支持。发布标题还提到 M5 发布在即，但现有材料没有给出内核、驱动、镜像或安装方式等细节。此次更新把 Apple Silicon 的 M4 平台和较新的 Vulkan 图形接口纳入其兼容范围。

hackernews · ADevWithAnIdea · 12月13日 19:39 · [社区讨论](https://news.ycombinator.com/item?id=50880229)

**「背景」** Apple Silicon Mac 的 Linux 支持需要针对不同芯片代际适配图形、外设和音频保护等部分。Gravity Linux 的 M4 发布属于这类兼容性推进；社区讨论还把它与 Asahi Linux 的音频安全方案直接比较。

**「影响」** 对 M4 Mac 用户来说，这增加了 macOS 之外的 Linux 选项，并覆盖 Vulkan 1.4；但维护方式、上游化进度和实际硬件可用性尚未在现有材料中说明，采用前需要核实安装与支持范围。

**「社区讨论」** 评论者围绕音频架构展开比较：有人称 Gravity 的 beatdropd 是内联 DSP，会处理输出样本并监控传感数据，因而比 Asahi 的带外 speakersafetyd 监测更少限制、更安全。另有评论强调这类发行版应受益于并回馈 Asahi 的上游工作，同时期待任意发行版乃至 NixOS 能在最新 Mac 上完整运行。

**标签**: `#linux`, `#apple-silicon`, `#vulkan`, `#open-source`, `#compatibility`

---

<a id="item-devtools-news-2"></a>
### [CVE-2026-146431：Dropbear SSH 时序泄漏可提取 ECDSA 私钥](https://nvd.nist.gov/vuln/detail/cve-2026-146431) ⭐️ 7.0/10

CVE-2026-146431 是 Dropbear SSH 中的一个时序泄漏漏洞，可使攻击者提取 ECDSA 主机私钥，并可能导致服务器被冒充。该漏洞对广泛部署 Dropbear 的嵌入式与 IoT 设备尤为重要，因为这些设备往往无法及时获得固件更新。现有讨论还指出，部分 OpenWrt 稳定版默认未启用 ECDSA，相关软件包更新同时默认启用了 P-384，因此默认配置下的暴露范围可能较窄。

hackernews · cyphar · 12月14日 00:31 · [社区讨论](https://news.ycombinator.com/item?id=50883369)

**「背景」** Dropbear SSH 是常用于嵌入式环境的轻量级 SSH 服务器；在 2026.95 之前，其基于 libtomcrypt 的 ECDSA 签名存在时序信息泄漏，攻击者可经网络提取私钥。工具结果显示，受影响的不只是主机私钥，还可能包括用户认证密钥，因此该问题会直接影响服务器身份与认证安全。

**「实际影响」** 实际影响取决于暴露面与补丁节奏：Dropbear 2026.95 之前的版本都可能通过多次连接、观察时序差异来提取主机私钥或用户认证密钥，而且受影响的不仅是服务器，Dropbear 客户端也有同样问题 \[tool-2-1\]\[tool-2-2\]。对大量使用 Dropbear 的路由器和嵌入式系统来说，升级到 2026.95 是直接的缓解手段，但那些难以获得固件更新的设备会长期暴露在风险中 \[tool-2-3\]。

**「社区讨论」** 评论指出，ECDSA 在 OpenWrt 过去和当前稳定版中默认关闭（近期快照除外），同一软件包更新 PR 似乎还默认启用了 P-384；也有人判断该泄漏只涉及主机私钥，最坏后果是服务器冒充而非未授权访问。另有评论提醒，大量嵌入式设备不会收到固件更新，因此未修补设备仍是主要风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.strix.ai/cve/CVE-2026-146431">CVE - 2026 - 146431 : Dropbear SSH Vulnerability (CVSS 8.7)</a></li>
<li><a href="https://tsecurity.de/en/vulnerabilities/vendor/mikro-orm/epss-very-high/">EPSS 90% · mikro orm (0) — CVE Radar — tsecurity.de</a></li>
<li><a href="https://www.strix.ai/cve/CVE-2026-146431">CVE - 2026 - 146431 : Dropbear SSH Vulnerability (CVSS 8.7)</a></li>
<li><a href="https://news.ycombinator.com/item?id=50883369">CVE - 2026 - 146431 : Dropbear SSH Timing Leak Allows... | Hacker News</a></li>
<li><a href="https://www.opennet.ru/opennews/art.shtml?num=66915">В Dropbear SSH 2026 .95 устранена уязвимость, позволявшая...</a></li>

</ul>
</details>

**标签**: `#CVE`, `#SSH`, `#Dropbear`, `#cryptography`, `#embedded security`

---

<a id="item-devtools-news-3"></a>
### [OnePlus Pad 2 Pro 的原生 macOS 移植尝试](https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/README.en.md) ⭐️ 6.0/10

该项目是一份 README，记录在 OnePlus Pad 2 Pro 平板上进行原生 macOS 移植与启动的尝试。当前公开材料主要呈现硬件适配的概念验证，现有证据不足以核实具体版本、许可证、采用情况或维护状态。它的看点在于跨设备系统 bring-up，而不是可直接用于日常开发的成品方案。

hackernews · subtlemuffins · 12月13日 21:00 · [社区讨论](https://news.ycombinator.com/item?id=50881180)

**「背景」** 传统上，将 macOS 安装到非苹果硬件主要围绕 x86 平台的 Hackintosh 展开；而这一项目尝试在搭载骁龙 8 Elite 的 OnePlus Pad 2 Pro 平板（OPD2413，256 GB 或 512 GB 存储、12 GB 或 16 GB 内存版本）上直接引导原生 macOS，不经过虚拟机运行，并以初步版本的形式公开了相关文档。

**「实际影响」** 对开发者的主要价值是观察硬件 bring-up 与 AI 辅助移植流程；若要在真机上复现，仍需自行承担兼容性、驱动适配和可维护性风险，不能把它视为可日常使用的 macOS 设备方案。

**「社区讨论」** 有评论者关注在操作系统 bring-up 过程中，如何让 AI agent 自主在目标硬件上测试；也有人指出 README 中的安装片段不是 shell 命令，而是一条 agent 提示。另有评论者补充称该平板也可运行 Linux，并链接到另一个项目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/README.en.md">onepluspad - 2 pro - macos / README .en.md at main...</a></li>
<li><a href="https://dzen.ru/b/ax9J7v6SbAyyGejO">macOS запустили на планшете OnePlus Pad 2 Pro Автор... | Дзен</a></li>

</ul>
</details>

**标签**: `#macOS`, `#OnePlus Pad 2 Pro`, `#hardware porting`, `#Hackintosh`, `#AI-assisted development`

---