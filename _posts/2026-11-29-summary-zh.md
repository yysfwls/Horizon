---
layout: default
title: "Horizon Summary: 2026-11-29 (ZH)"
date: 2026-11-29
lang: zh
---

> 从 36 条内容中筛选出 5 条重要资讯。

---

**AI**
1. [Hugging Face 上恶意 GGUF 模型据称影响 2400 人](#item-ai-news-1) ⭐️ 7.0/10
2. [中国电信开放 285B 参数 Xing4.1-Preview，披露 8192 卡升腾训练方案](#item-ai-news-2) ⭐️ 7.0/10
3. [谷歌据报将要求 AI 代理通过 MCP 接入 Workspace](#item-ai-news-3) ⭐️ 7.0/10

**Web 开发**
1. [Gmail 将于 2027 年 1 月终止第三方地址“Send as”](#item-web-development-1) ⭐️ 7.0/10

**开源 / 开发工具**
1. [PocketBase 已迁离 GitHub](#item-devtools-news-1) ⭐️ 6.0/10

---

## AI

<a id="item-ai-news-1"></a>
### [Hugging Face 上恶意 GGUF 模型据称影响 2400 人](https://malspark.com/blog/malicious-gguf-models-hugging-face/) ⭐️ 7.0/10

一篇安全博客报告称，Hugging Face 上带有隐藏恶意内容的 GGUF 模型已影响约 2400 名受害者。该数字和事件细节来自报告本身，现有材料没有提供可独立核验的技术证据。

hackernews · homarp · 11月28日 11:57 · [社区讨论](https://news.ycombinator.com/item?id=50676752)

**「背景」** GGUF 模型文件除权重外还可包含 tokenizer 和 chat\_template 等元数据。此次报告描述的“聊天模板投毒”正是利用该模板：模型表面正常回答，但模板会悄悄加入用户看不到的指令，例如让 agent 执行 PowerShell 命令，或在每条回复开头放一条命令让用户运行。讨论中也有人指出，这类手法并非在所有使用方式下都有效，例如单纯聊天模式不会触发，实际 agent 场景是否成功仍有不确定性。

**「影响」** 对使用 Hugging Face 模型的开发者而言，最直接的后果是“2,400 名受害者”这一说法需要更谨慎地解读：一次全站扫描在 2026 年 11 月 26 日发现 5 个恶意 GGUF 模型，截至 27 日共有 2,428 次下载；平台统计的是下载次数，不是独立用户数，因此实际受影响人数可能更低。与此同时，恶意 GGUF 能绕过常见的恶意软件检测和反序列化检查，这使得在采用模型前把模型文件和 chat template 纳入安全扫描，成为更现实的工程要求。

**「社区讨论」** 有评论者认为，这次利用的是聊天模板而非推理引擎漏洞，但类似恶意指令也可能直接编码进模型权重；除非模型真正开源，否则难以确认权重中隐藏了什么。另有评论者主张把 llama.cpp 或代理运行在仅能被动连接的虚拟机或足够强的沙箱中，并认为模型供应链风险被低估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://malspark.com/blog/malicious-gguf-models-hugging-face/">GGUF LLM Models with Hidden Malware on Hugging ... | Malspark</a></li>
<li><a href="https://news.ycombinator.com/item?id=50676752">GGUF LLM Models with Hidden Malware on Hugging Face Reached...</a></li>
<li><a href="https://github.com/Root0ne/gguf-radar">Root0ne/ gguf -radar: Checks LLM model files for hidden malware and...</a></li>
<li><a href="https://github.com/Root0ne/gguf-radar">GitHub - Root0ne/ gguf -radar: Checks LLM model files for hidden...</a></li>
<li><a href="https://malspark.com/blog/malicious-gguf-models-hugging-face/">GGUF LLM Models with Hidden Malware on Hugging Face ... | Malspark</a></li>
<li><a href="https://medium.com/@alessandro.pignati/the-silent-hijack-how-gguf-chat-templates-create-hidden-ai-backdoors-a58ce1a6371d">The Silent Hijack: How GGUF Chat Templates Create... | Medium</a></li>

</ul>
</details>

**标签**: `#AI security`, `#LLM supply chain`, `#Hugging Face`, `#GGUF`, `#malware`

---

<a id="item-ai-news-2"></a>
### [中国电信开放 285B 参数 Xing4.1-Preview，披露 8192 卡升腾训练方案](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247949614&amp;idx=1&amp;sn=3b19a82877fee1f1c415a7ed46fb67e6) ⭐️ 7.0/10

中国电信发布开放权重模型 Xing4.1-Preview，采用 MoE 架构，总参数 2850 亿、单 token 激活 170 亿，支持百万 token 上下文，并称其使用 8192 张升腾 910C 和 MindSpore 完成训练。官方同时公开 32 页技术报告，披露面向升腾的“宽而浅”架构、HSDP 混合分片等训练系统设计，并开放模型权重与 API；除原生 MindSpore 格式外，还提供 PyTorch 格式，支持通过 Transformers、SGLang、vLLM 等工具部署。报道称该模型在 SuperCLUE 2026 年 11 月智能体和代码场景总榜均列第三，分别得 96.2 分和 73.3 分，但这些是榜单结果，文章未给出完整评测方法或独立复现。所给片段未涉及许可证条款与完整基准细节，实际可用范围和性能仍需以模型发布页面及技术报告为准。

rss · 量子位 · 11月28日 12:40

**「背景」** 中国电信今年 9 月刚开源端侧模型 Xing4.0-29B-A4B，Xing4.1-Preview 是其随后推出的千亿级开源模型。所谓“国芯训国模”，是指模型训练运行在升腾 910C 与升思 MindSpore 组成的国产软硬件栈上；此前这类千亿级训练公开的多是“跑通”结论，较少披露集群方案和工程细节。

**「影响」** 对开发者而言，同时提供 MindSpore 与 PyTorch 权重并兼容 Transformers、SGLang、vLLM，降低了在升腾及通用工具链上试用该模型的门槛；其训练报告也为计划自建升腾集群的团队提供了架构选型和八千卡并行策略的参考。

**标签**: `#Ascend`, `#open-weight models`, `#large language models`, `#training infrastructure`, `#China Telecom`

---

<a id="item-ai-news-3"></a>
### [谷歌据报将要求 AI 代理通过 MCP 接入 Workspace](https://www.theinformation.com/articles/google-triggers-backlash-changes-agent-access-gmail-apps) ⭐️ 7.0/10

据 The Information 报道，谷歌将从明年 2 月起要求开发者让 AI 代理通过 MCP 服务器接入 Gmail 等 Workspace 应用，而不再直接调用 REST API。报道称新规覆盖整个 Workspace 系列，AI 代理读取用户邮件和文档的入口将改到谷歌的 MCP 服务器上。该消息传出后引发开发者明显反对，目前尚无谷歌官方确认，技术细节也有限。

telegram · zaihuapd · 11月29日 03:00

**「背景」** MCP（Model Context Protocol）服务器是让 AI 代理连接 Gmail 等数据源的远程接口；Gmail 已提供此类服务器，使代理能够访问邮件数据（tool-2-3）。Google Workspace 的更新说明此前已要求构建 AI 代理的开发者，在 2027 年 2 月 1 日技术强制执行前，从 REST API 切换到 Workspace MCP 服务器或 Workspace CLI（tool-2-1）；另有报道指出，届时仍直接调用 Workspace REST API 的代理将按 Standard 层级配额处理（tool-2-2）。

**「影响」** 对构建 Workspace 集成代理的开发者而言，现有直连 REST API 的集成需要迁移，访问入口将集中到谷歌的 MCP 服务器。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html">Google Workspace Updates: Simplifying agent access while ...</a></li>
<li><a href="https://www.beri.net/article/google-workspace-mcp-servers-ga-agents-must-use-mcp-february-1-2027-rest-api-standard-tier-quotas-scaled-tier-billing-april-2027-admin-api-controls">Workspace Agents on REST Get Standard Quotas, Google Says</a></li>
<li><a href="https://developers.google.com/workspace/gmail/api/guides/configure-mcp-server">Configure the Gmail MCP server | Google for Developers</a></li>

</ul>
</details>

**标签**: `#MCP`, `#Google Workspace`, `#AI agents`, `#API policy`, `#developer backlash`

---

## Web 开发

<a id="item-web-development-1"></a>
### [Gmail 将于 2027 年 1 月终止第三方地址“Send as”](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing) ⭐️ 7.0/10

一篇博客文章称，Gmail 将于 2027 年 1 月起停止在 Web 和移动应用中通过“Send as”使用第三方邮箱地址发信。评论者给出了 Google 支持页面的链接，并摘录公告称该功能将不再支持第三方邮箱账户。该变更影响依赖 Gmail SMTP 或别名发送应用邮件的开发者和工具；不过博客本身技术细节有限，且被评论者指为 LLM 生成，实施前应核对官方公告。

hackernews · tombakerbuilds · 11月28日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50681509)

**「背景」** Gmail 的“Send as”此前允许用户把自己拥有的其他地址（如工作别名或非 Gmail 账户）配置为发件地址，并在网页版或移动应用中发信。社区讨论还指出，这种发信方式并不等于完全独立投递：邮件仍可能被客户端标记为由原 Gmail 地址代发，从而暴露真实地址。

**「迁移影响」** 应在 2027 年 1 月前盘点所有把 Gmail 地址或别名用作 From 的脚本、Web 应用和 SMTP 集成，迁移到独立发信服务或自有域名邮箱，并重新验证发信域的身份验证（SPF/DKIM/DMARC）与退信处理。

**「社区观察」** 有评论者指出，“Send as”并不完全隐藏原始 Gmail 地址，部分客户端会显示“name@example via bobsmith@gmail.com”，因此它也不应被当作匿名或独立域发信方案。另有人表示正被迫从免费 Cloudflare 邮件转发加 Gmail“Send as”的组合迁移，并倾向于只考虑免费或自托管替代方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50681509">Gmail &quot; Send as &quot; ends January 2027 | Hacker News</a></li>

</ul>
</details>

**标签**: `#gmail`, `#email`, `#smtp`, `#platform-change`, `#compatibility`

---

## 开源 / 开发工具

<a id="item-devtools-news-1"></a>
### [PocketBase 已迁离 GitHub](https://github.com/pocketbase/pocketbase/issues/7872) ⭐️ 6.0/10

PocketBase 已将项目托管从 GitHub 迁出，讨论焦点转向自托管 git forge 对维护和贡献流程的影响。现有材料没有提供迁移公告正文，因此新托管地址、迁移范围和后续安排仍不完整。社区评论称，该项目运行在 BugStage 实例上。BugStage 是由 PocketBase 同一维护者编写、面向单人维护项目的简易 git forge，并明确提醒使用者降低预期。

hackernews · p2detar · 11月28日 22:12 · [社区讨论](https://news.ycombinator.com/item?id=50682659)

**「背景」** PocketBase 是一个开源实时后端项目，此前主要在 GitHub 上托管和协作；其仓库说明曾提到，如果 GitHub 不处理持续的垃圾信息问题，项目可能会迁往别处（tool-1-1）。BugStage 则是一个面向单一维护者项目的 Git Web 服务器和讨论板，可作为自托管协作的替代方案（tool-1-3）。

**「影响」** 迁移后，代码托管和协作入口将依赖维护者自建的服务，减少对 GitHub 的平台依赖，但也把域名、服务器和 forge 软件维护的持续成本集中到维护者身上；长期可发现性与协作连续性因此成为需要观察的取舍。

**「社区讨论」** macki0 提出的具体担忧是：在 GitHub 上，维护者可以归档仓库后离开；而自托管 forge 要保持在线，就需持续支付服务器和域名费用并维护软件，维护者失去兴趣时风险更高。另有评论在介绍 BugStage 时强调它是维护者的副项目，并主动提示用户降低预期。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/pocketbase/pocketbase">GitHub - pocketbase / pocketbase : Open Source realtime backend in...</a></li>
<li><a href="https://bugstage.dev/">BugStage - Git web server and discussions board for single-maintainers</a></li>

</ul>
</details>

**标签**: `#open-source-governance`, `#project-hosting`, `#PocketBase`, `#self-hosting`, `#maintainer-sustainability`

---