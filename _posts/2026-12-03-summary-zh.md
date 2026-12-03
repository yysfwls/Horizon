---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03
lang: zh
---

> 从 48 条内容中筛选出 8 条重要资讯。

---

**AI**
1. [Alien Chat 开发者涉黄案二审改判罪名，刑期不变](#item-ai-news-1) ⭐️ 8.0/10
2. [工信部拟就人形机器人伦理强制性国标征求意见](#item-ai-news-2) ⭐️ 8.0/10
3. [Prelude 9B 开放模型发布，附带训练数据与检查点](#item-ai-news-3) ⭐️ 7.0/10
4. [Raschka 谈开放权重模型的能力差距](#item-ai-news-4) ⭐️ 7.0/10

**Web 开发**
1. [Cloudflare 计划于 2027 年全面后量子化](#item-web-development-1) ⭐️ 8.0/10

**开源 / 开发工具**
1. [NixOS 26.11 发布](#item-devtools-news-1) ⭐️ 8.0/10
2. [Tailscale v1.106 引入后量子密钥交换](#item-devtools-news-2) ⭐️ 8.0/10
3. [GitHub SHA-256 Git 仓库进入公开预览](#item-devtools-news-3) ⭐️ 8.0/10

---

## AI

<a id="item-ai-news-1"></a>
### [Alien Chat 开发者涉黄案二审改判罪名，刑期不变](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 8.0/10

据新京报报道，12 月 3 日上午，国内首起 AI 服务提供者涉黄获刑案在上海市第一中级人民法院二审当庭宣判，两名被告人被认定犯制作、传播淫秽物品牟利罪，分别获刑四年和一年半。案件涉及 AI 伴侣聊天应用 Alien Chat，因大量用户与 AI 智能体进行涉黄聊天，主要开发和运营者被追究刑事责任。2025 年 9 月的一审以“制作”淫秽物品牟利罪判处相同刑期，二审将罪名改为“制作、传播”淫秽物品牟利罪，刑期未变。

telegram · zaihuapd · 12月3日 10:33

**「背景」** 该案一审已于 2025 年 9 月宣判，当时以“制作淫秽物品牟利罪”判处两名被告人四年和一年半有期徒刑；二审将罪名调整为“制作、传播淫秽物品牟利罪”，刑期未变。涉案的 Alien Chat 是一款 AI 伴侣聊天应用，用户可与 AI 智能体进行对话，主要开发和运营者因用户与智能体“聊黄”而被追究刑事责任。

**「对开发者的影响」** 这意味着 AI 伴侣类应用的开发者与运营者可能直接成为刑事责任主体，而不只是平台上的用户。对于提供角色扮演、私聊功能的 AI 产品团队，用户与智能体之间生成的内容将需要纳入淫秽内容审核范围，因为本案二审在维持刑期的同时，把罪名从“制作”扩展为“制作、传播”淫秽物品牟利罪。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bilibili.com/opus/1157711050294951977">今日 二 审 开 庭！ 从 Alien Chat 案 看，用户与 AI ...</a></li>
<li><a href="https://news.qq.com/rain/a/20260114A05PQ700">AI ...</a></li>

</ul>
</details>

**标签**: `#AI companion apps`, `#China AI regulation`, `#developer liability`, `#content moderation`, `#obscenity law`

---

<a id="item-ai-news-2"></a>
### [工信部拟就人形机器人伦理强制性国标征求意见](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 8.0/10

据新华网报道，工信部将就制定人形机器人强制性伦理国家标准公开征求意见。方案拟限制情感陪伴功能，禁止机器人诱导用户产生情感依赖，并要求机器人在开机期间持续表明自己是机器人。草案还规定，亲密身体接触须经用户事先明确确认，用户可一键关闭情感模式；生物识别数据须加密存储，机器人报废时须不可逆地清除全部数据。该标准覆盖机器人全生命周期，涉及数据隐私、算法、人机交互、社会公平和问责；目前仍处于拟议和征求意见阶段。

telegram · zaihuapd · 12月3日 13:04

**「背景」** 强制性国家标准是实施后相关产品须符合的国家标准；工信部此次提出的方案仍处于公开征求意见阶段，尚未成为最终规则。方案把伦理要求纳入人形机器人全生命周期监管，范围涉及数据隐私、算法、人机交互、社会公平和问责。

**「影响」** 若该标准按草案实施，人形机器人和情感陪伴类产品的开发者需要在交互流程中内置持续身份披露、亲密接触前的明确同意、一键退出情感模式，以及生物识别数据加密和报废数据清除机制，产品设计与合规成本将随之上升。

**标签**: `#humanoid robots`, `#AI regulation`, `#China MIIT`, `#emotional AI`, `#data privacy`

---

<a id="item-ai-news-3"></a>
### [Prelude 9B 开放模型发布，附带训练数据与检查点](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

欧洲 OpenEuroLLM 项目发布了 9B 参数的 Prelude 模型，发布说明称其以 Apache 2.0 许可开放基础模型、退火前后检查点（instruct 版本尚未发布）、中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志及评测结果。其突出点是公开范围覆盖训练数据和中间状态，而不仅是最终权重，便于复现和审计。所给材料没有独立第三方评测结果，模型能力仍应以发布方评测为准。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** OpenEuroLLM 是一个欧洲开放大模型项目；其首个模型 Prelude 为 9B 稠密基础模型，在 CINECA 的 Leonardo 超级计算机上训练。此次发布把基础模型、退火前后检查点、中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志和评估结果一并开放，均采用 Apache 2.0 许可。

**「影响」** 开发者和研究者可直接检查中间检查点、训练数据和配置日志，用于复现训练过程、分析退火阶段变化，或在 Apache 2.0 许可下基于该模型继续开发；这类材料也降低了审计数据来源和训练配置的门槛。

**「社区讨论」** 多位评论者肯定其以 Apache 2.0 开放训练代码、数据和完整训练可观测性，并提到 32B 模型可能是下一步、训练进度可公开跟踪。也有评论认为此类项目的实际影响往往有限，并对争取欧洲资金这一动机存疑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9 B : the first open model from... | OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/prelude-base">openeurollm / prelude -base · Hugging Face</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#model release`, `#European AI`, `#training transparency`, `#Apache 2.0`

---

<a id="item-ai-news-4"></a>
### [Raschka 谈开放权重模型的能力差距](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

Sebastian Raschka 于 2026 年 12 月 3 日发布文章，讨论开放权重模型与领先闭源模型之间的能力差距，并以基准比较作为切入点。文章引发社区争论：一方认为基准竞赛不能代表实际可用性，另一方则试图估算差距并提出不同判断。由于原文正文不可见，无法核实文中引用的具体分数、模型版本或差距数字，相关结论仍需以原文和独立评测为准。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景」** 开放权重模型通常指权重可获取、可自行部署或微调的模型；领先闭源模型则多以托管服务形式提供。比较二者时，基准测试分数只能反映部分能力，实际任务是否够用还取决于成本、速度、防护措施和部署条件。Raschka 的分析正是在“开放权重模型与闭源前沿相差多远”这一框架下展开。

**「社区讨论」** 有评论者反对用基准分数的“竞赛”框架衡量进展，认为在合适护栏下两年前的模型已足以完成部分任务，实际解决问题与追踪 AGI 速度是不同问题。也有评论者根据图表估算开放权重模型约落后 6–7 个月，并称西方实验室近来性能加速，而中国模型尚未出现同样的曲线变化。

**标签**: `#open-weight models`, `#benchmark evaluation`, `#model capability gap`, `#AI industry analysis`

---

## Web 开发

<a id="item-web-development-1"></a>
### [Cloudflare 计划于 2027 年全面后量子化](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 宣布计划到 2027 年实现全面后量子（post-quantum），即把其 Web 基础设施与 TLS 相关服务迁移到抗量子密码体系。公告层面未披露具体算法套件、分阶段时间表或客户端兼容要求，因此目前只能确认目标年份和迁移方向，不能据此推断所有边缘场景的默认行为。依赖 Cloudflare 的开发者应等待其后续 TLS 配置与兼容性说明，并提前评估旧客户端、SDK 和证书链对后量子密钥交换与签名的支持。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景：从 2029 提前到 2027」** 后量子（post-quantum）密码学指以抗量子算法攻击为目标设计的公钥算法族，TLS 等协议需要在不破坏现有握手兼容性的前提下逐步替换密钥交换与签名环节。Cloudflare 此前将全面后量子化的目标定在 2029 年，本次 Project Quantum Leap 把时间点提前到 2027 年，并要求关键供应商同样使用后量子密码保护其数据（tool-2-3、tool-2-1）。已有部分路径先落地：Cloudflare Tunnel 已在较长时间里使用后量子加密，且覆盖到回源（origin）方向（tool-2-2）。

**「影响」** 迁移评估不能只检查 Cloudflare 边缘：其 TLS 1.3 自 2022 年起已支持后量子混合密钥协商，但连接是否真正具备后量子安全性取决于客户端是否支持 PQC；同时应单独核查源站 TLS 链路，避免边缘已启用而回源仍不具备后量子保护。

**「社区讨论」** 评论中有用户建议阅读关于 NSA/IETF 标准化过程可能被削弱的研究，以对厂商叙事保持审慎；也有人质疑后量子算法主要针对 Shor 类量子攻击，并不能回答“AI 已具备超强密码分析能力”这一假设。另有评论提醒非 Cloudflare 用户不应因该公告而放松自身的去中心化与安全迁移工作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://news.ycombinator.com/item?id=50744609">Cloudflare will be fully post - quantum in 2027 | Hacker News</a></li>
<li><a href="https://trashexpert.ru/news/software-news/cloudflare-post-quantum-transition-2027">Cloudflare планирует завершить переход на постквантовую защиту...</a></li>
<li><a href="https://developers.cloudflare.com/ssl/post-quantum-cryptography/">Post-quantum cryptography (PQC) · Cloudflare SSL/TLS docs</a></li>
<li><a href="https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/">PQC support · Cloudflare SSL/TLS docs</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#TLS`, `#web security`, `#infrastructure`

---

## 开源 / 开发工具

<a id="item-devtools-news-1"></a>
### [NixOS 26.11 发布](https://nixos.org/blog/announcements/2026/nixos-2611/) ⭐️ 8.0/10

NixOS 26.11 已发布，这是采用 Nix 包管理器与声明式系统配置的 Linux 发行版的新版本。现有材料未提供发布公告正文，因此无法核实具体新增功能、软件包升级范围或兼容性变化。对该发行版用户而言，实际影响仍取决于 26.11 的迁移说明和包集合变化。

hackernews · lostmsu · 12月3日 19:24 · [社区讨论](https://news.ycombinator.com/item?id=50751083)

**「背景」** NixOS 26.11（代号“Zokor”）延续该发行版以声明式配置和可回滚系统更新为核心的模型，面向需要可复现环境与集中管理软件包的用户。根据发布说明，本次将 programs.dms-shell、services.displayManager.dms-greeter 和 programs.dsearch 分别更名为 programs.dux-shell、services.displayManager.dux-greeter 和 programs.dux-search，同时保留旧名称作为已弃用别名，以减轻迁移时的破坏性。

**「影响」** 升级时应先核对 26.11 的配置选项与软件包变更，再在可回滚的环境中验证；当前信息不足以判断具体兼容性风险。

**「社区讨论」** 有评论者称 NixOS 的内置回滚降低了让 AI 改动系统的风险，并建议搭配 borg 做个人文件备份；另有评论者称本次发布新增约 8000 个包、更新约 25000 个、移除约 3000 个，同时质疑这些包的质量与稳定性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ryantm.github.io/nixpkgs/nixos/release-notes/rl-2611/">Release 26.11 (&quot;Zokor&quot;, 2026.11/??) | nixos - ryantm.github.io</a></li>
<li><a href="https://github.com/NixOS/nixpkgs/issues/567567">NixOS 26.11 – Release schedule · Issue #567567 - GitHub</a></li>

</ul>
</details>

**标签**: `#nixos`, `#linux-distribution`, `#release`, `#package-management`, `#reproducible-builds`

---

<a id="item-devtools-news-2"></a>
### [Tailscale v1.106 引入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 在其基于 WireGuard 的网络栈中加入后量子临时密钥交换，目标是降低“先收集、后解密”攻击的风险。此次改动并未让 WireGuard Noise 握手的全部安全属性都具备后量子抗性，认证仍依赖传统曲线机制。对使用 Tailscale 的开发者而言，这是在现有协议栈上的渐进式安全升级，而不是完整的后量子迁移。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** 传统 WireGuard 的 Noise IK 握手依赖 X25519，本身不具备后量子安全性；对于把“先收集、后解密”（HNDL）纳入威胁模型的用户，今天录下的流量未来可能被解密。\[tool-1-1\] Tailscale v1.106 因此在其 WireGuard 栈中加入后量子临时密钥交换，但并未替换全部认证机制。

**「影响」** 实际收益是隧道流量可更早获得针对未来量子解密的临时密钥保护；迁移时需注意，认证环节仍未后量子化，因此不能把 v1.106 视为端到端、全属性的抗量子保障。

**「社区讨论」** 讨论中有观点指出，这种方案只覆盖临时密钥交换，并不等于完整 Noise 握手都获得量子抗性；其理论上的 MITM 风险不属于 HNDL 攻击范围。另有评论提醒，无曲线的认证仍是后续难题，连 Signal 的 PQXDH 也依赖 X25519 做认证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/amnezia-vpn/amnezia-client/issues/2853">Post - quantum key exchange for AmneziaWG (Rosenpass-style...)</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#network security`

---

<a id="item-devtools-news-3"></a>
### [GitHub SHA-256 Git 仓库进入公开预览](https://blog.github.com/changelog/2026-12-03-sha-256-git-repositories-are-now-in-public-preview/) ⭐️ 8.0/10

GitHub 宣布在 github.com 和带数据驻留的 GitHub Enterprise Cloud 上公开预览支持 SHA-256 Git 仓库，为新仓库提供比 SHA-1 更安全的哈希算法选择。创建仓库时可在网页界面或通过 GitHub API 选择 SHA-1 或 SHA-256；克隆时 Git 会自动沿用仓库的哈希算法，但仓库创建后无法更改，现有仓库仍使用 SHA-1。SHA-256 仓库的对象 ID 为 64 位十六进制字符（SHA-1 为 40 位），环境需使用 Git 2.30 或更高版本，并确认 libgit2 等其他实现兼容。

rss · GitHub Changelog · 12月3日 17:11

**「背景」** Git 长期使用 SHA-1 标识对象，但密码学进展和 SHAttered 等攻击暴露了其弱点，因此 Git 引入 SHA-256 仓库。SHA-256 仓库自 2020 年 12 月发布的 Git 2.30 起可用，并计划在 Git 3.0 中成为新仓库的默认算法。

**「影响」** 对采用者而言，关键迁移工作是让读取 API 响应、webhook 或其他来源对象 ID 的工具同时处理 40 位和 64 位 ID；可通过 REST API 查询仓库所用哈希算法。若环境尚未就绪，仍可继续创建 SHA-1 仓库，因此当前影响是选择性启用而非默认切换。

**标签**: `#Git`, `#SHA-256`, `#GitHub`, `#security`, `#compatibility`

---