---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 59 条内容中筛选出 8 条重要资讯。

---

**AI**
1. [vLLM 首日支持 Qwen4-35B-A3B：单卡可承载 1M token 上下文](#item-ai-news-1) ⭐️ 8.0/10
2. [Prelude 9B 发布：Apache 2.0 下开放训练数据、代码与检查点](#item-ai-news-2) ⭐️ 7.0/10
3. [MiniMax 发布开放权重原生多模态 MoE 模型 M4](#item-ai-news-3) ⭐️ 7.0/10
4. [千问开源 Qwen4-35B-A3B：总参数 35B、每次激活 3B](#item-ai-news-4) ⭐️ 7.0/10

**Web 开发**
1. [Chrome HTTPS 证书信任调整引发 P-256 与后量子迁移讨论](#item-web-development-1) ⭐️ 9.0/10

**开源 / 开发工具**
1. [Tailscale v1.106 引入后量子密钥交换](#item-devtools-news-1) ⭐️ 8.0/10
2. [Cloudflare 计划于 2027 年实现平台全面后量子化](#item-devtools-news-2) ⭐️ 8.0/10
3. [CodeQL 2.27.5/6 提升分析精度并更新 JDK](#item-devtools-news-3) ⭐️ 7.0/10

---

## AI

<a id="item-ai-news-1"></a>
### [vLLM 首日支持 Qwen4-35B-A3B：单卡可承载 1M token 上下文](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

Qwen 发布 Qwen4 系列首个开放模型 Qwen4-35B-A3B，vLLM 同日宣布提供支持，覆盖 NVIDIA Blackwell 与 Hopper、AMD MI350X 与 MI355X，以及阿里平头哥 Zhenwu PPU。该模型为多模态 MoE，总参数 35B、激活 3B，另含 20B N-gram 嵌入表和 2B MTP 模块，原生支持 1M token 上下文。vLLM 将 N-gram 表放在主机内存，并只对 10 个 Qwen Sparse Attention 层保留 NVFP4 KV 缓存，使 1M 上下文仅需 8 GiB 缓存、模型与完整上下文可放进单张 GPU；官方对比称若 40 层全部改用 BF16 全注意力，同样上下文需 80 GiB。按 vLLM 给出的数据，单张 B300 上 FP8 检查点单请求生成 514 tokens/s、P50 TPOT 1.91 ms、TTFT 46 ms，4 并发时每请求 336 tokens/s；这些均为厂商自测结果，尚无独立验证。

rss · vLLM Blog · 12月4日 00:00

**「背景」** Qwen4-35B-A3B 沿用 Qwen3.8-Flash-Next 的架构；vLLM 自 8 月起已支持这一架构（\#53896）。因此，本次 day-0 支持是在既有架构实现基础上的适配，而不是从零新增模型家族。

**「影响」** 对部署者而言，最直接的变化是单卡 1M 上下文的显存门槛被拆开了：FP8 权重为 39.7 GB，20B 的 N-gram 表放在主机内存，1M token 的 KV 缓存仅 8 GiB；若 40 层全用 BF16 全注意力，同一上下文需要 80 GiB。因此，模型和完整 1M 上下文可以装进一张 B300，并以单请求 514 tokens/s 起步；该吞吐数字由厂商公布，尚未独立验证。

**标签**: `#Qwen4`, `#vLLM`, `#mixture-of-experts`, `#long context`, `#inference infrastructure`

---

<a id="item-ai-news-2"></a>
### [Prelude 9B 发布：Apache 2.0 下开放训练数据、代码与检查点](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

来自欧洲 OpenEuroLLM 项目的 Prelude 9B 以 Apache 2.0 许可发布，公开内容不仅包括模型权重，还包括基座模型、退火前后及中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志和评估结果。当前 instruct 版本尚未就绪，公开材料中的技术结果也有限，模型规模为 9B。摘要和社区信息称，后续计划是 32B 模型，并提供公开的训练进度页面。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** OpenEuroLLM 联盟将 Prelude 9B 定位为其首个官方模型，也是新模型系列的开端；公开模型卡显示，它是一个实验性的 9B 稠密、纯文本多语言基础模型，训练于 10T token，数据约 80% 为英语、代码和数学，20% 为多语言。该模型还附带中间检查点与训练资源，为理解此次“完全开放”发布提供了直接背景。

**「影响」** 对开发者和研究者而言，Apache 2.0 许可加上训练数据、代码、配置、日志和中间检查点，便于复现训练过程、分析退火阶段或基于基座模型继续开发；但 9B 规模且 instruct 版本尚未发布，短期内更适合研究与二次开发，而非直接作为成熟产品模型使用。

**「社区讨论」** 社区普遍肯定其完全开源和训练可观测性，并注意到 Leonardo 和 LUMI 背后有 EuroHPC JU 支持；也有人质疑这类项目的实际影响力，担心动机偏向获取欧洲资金，同时希望后续出现视觉模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/prelude">Prelude 9 B | OpenEuroLLM</a></li>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9 B : the first open model from OpenEuroLLM ... | OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/prelude">openeurollm / prelude · Hugging Face</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#model release`, `#training transparency`, `#Europe`, `#reproducibility`

---

<a id="item-ai-news-3"></a>
### [MiniMax 发布开放权重原生多模态 MoE 模型 M4](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 7.0/10

MiniMax 在 GitHub 上发布了开放权重、原生多模态的混合专家（MoE）模型 MiniMax-M4，相关讨论于 2026 年 12 月 3 日出现在 Hacker News。评论者引述 MiniMax 博客称，M4 充分利用国产芯片，包括华为 950DT 和平头哥真武 M890 SuperNode；在 100 TPS 的输出速度下，部署于华为 950DT 的 M4 吞吐量达到部署在 NVIDIA 最先进 GB300 上的 Kimi K3.1 的 3 倍，尽管 950DT 的 HBM 容量仅为 GB300 的 50%、算力仅为 13%。上述性能与硬件效率数字均来自评论转述的博客内容，未经独立验证；给定材料未提供模型参数量、许可证条款或权重发布细节。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** 混合专家（MoE）模型将参数划分为多个“专家”，推理时由路由只激活其中一部分，从而在扩大总参数规模的同时控制单次计算量；原生多模态则指模型在训练阶段就联合学习文本、图像等不同模态，而不是在单模态模型外再拼接视觉模块。对这类模型，社区通常会同时关注两点：多模态能力是否在真实任务中成立，以及 MoE 的稀疏激活能否转化为更低的推理与服务成本。

**「对推理部署的影响」** 若厂商公布的数据成立，开发者与机构可在华为 950DT 等国产算力上部署 2.74 万亿参数、100 万 token 上下文的 MoE 模型，并以约 100 tokens/s/用户的输出速度提供服务，从而在推理环节降低对 NVIDIA GB300 的依赖。MiniMax 称，M4 在 950DT 上的吞吐量是 Kimi K3.1 在 GB300 上的 3 倍；但这些数字来自其博客，尚待独立复现。

**「社区讨论」** 有评论者对华为芯片上的服务成本效率表示惊讶，认为这可能印证了英伟达方面的担忧；也有人提醒，M2 和 M3 曾严重过拟合基准测试、在实际使用中表现不佳，因此对 M4 应谨慎评估。另有评论者通过 OpenRouter 测试了不同推理档位，并指出未指定档位时默认使用 Max。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://www.securitylab.ru/news/585102.php">Китайская MiniMax создала настолько опасный ИИ, что он...</a></li>
<li><a href="https://technewsruss.ru/coding/2173/minimax-m4-274-trln-parametrov-i-kontekst-1m-tokenov-2c5532">MiniMax M 4 : 2,74 трлн параметров и контекст 1M токенов</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#multimodal LLM`, `#Mixture-of-Experts`, `#Huawei hardware`, `#model serving`

---

<a id="item-ai-news-4"></a>
### [千问开源 Qwen4-35B-A3B：总参数 35B、每次激活 3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 7.0/10

12 月 4 日，千问团队在魔搭社区和 Hugging Face 以 Apache 2.0 协议开源 Qwen4-35B-A3B 模型权重。该模型为原生多模态混合专家模型，支持百万词元上下文，每次推理激活 30 亿参数；团队称量化版本可在单张显卡上运行。第三方 Artificial Analysis 数据显示，其在 AA Intelligence Index v5.0.2 上得分为 25。社区测试称其本地图像转 HTML 表现不错，但工具调用和复杂任务中的提示遵循较弱。

hackernews · Philpax · 12月4日 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

**「背景」** 混合专家（MoE）架构将模型的总体容量与每次推理实际激活的参数区分开来：Qwen4-35B-A3B 每次推理激活 30 亿参数，从而以较低的计算量调用更大的模型。该模型支持百万词元上下文，权重以 Apache 2.0 协议开放；量化版本可在单张显卡上运行，因此本地部署和商用是它的重要使用场景。

**「影响」** Apache 2.0 许可、量化后可单卡运行，以及 Unsloth 已提供 GGUF 量化权重，使开发者更容易在本地部署、商用和微调这一规模的多模态模型。

**「社区讨论」** 社区测试对图像转 HTML 的评价较积极，认为它是少见能处理页面“S”曲线的本地模型；但多位用户指出其工具调用不佳，复杂任务中的提示遵循明显弱于 Qwen3.8-Flash-Next，AA 智能指数 25 也低于后者的 28。

**标签**: `#Qwen`, `#model release`, `#local inference`, `#benchmarks`, `#image-to-HTML`

---

## Web 开发

<a id="item-web-development-1"></a>
### [Chrome HTTPS 证书信任调整引发 P-256 与后量子迁移讨论](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 9.0/10

该条目讨论 Chrome 为保障 HTTPS 连接安全而计划调整证书信任策略；社区评论中引用的博文内容称，Chrome 打算自 2027 年 3 月 15 日起停止信任使用 ECDSA P-256（secp256r1）的 CA 密钥。由于原始博文内容未提供，具体适用范围、例外规则和最终时间表仍无法从现有材料确认。讨论还涉及后量子迁移中的混合密钥交换选择，例如浏览器倾向 X25519MLKEM768，而评论提到 NSA 推荐 P-384 与 MLKEM-1024。

hackernews · arwt · 12月4日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50756729)

**「证书链与 CA 信任」** Chrome 判断 HTTPS 证书是否可信，依赖内置根证书库，以及从站点证书、中间证书到受信根 CA 的证书链；此前，使用 ECDSA P-256（secp256r1）密钥的 CA 仍可在这条链中作为受信 CA。Google 已宣布自 2027 年 3 月 15 日起停止信任这类 CA 密钥，因此所有证书链经过 P-256 CA 的站点都需要更换证书链，才能在 Chrome 中继续默认受信。

**「影响」** CA 和站点运营者应尽快盘点签发链中是否使用 P-256 CA 密钥，并在测试环境中验证替代曲线或后量子混合方案的客户端兼容性；信任库更新会同时影响证书选择、TLS 握手和旧终端支持。

**「社区讨论」** 评论区把此次调整与 ECC P-256 可能被削弱联系起来，但相关说法来自对 Bruce Schneier 更新内容的转述，细节和适用范围并未核实。另有读者追问浏览器为何选择 X25519MLKEM768 而非 SecP384r1MLKEM1024，以及风险是否仅限 secp256r1。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome</a></li>

</ul>
</details>

**标签**: `#Chrome`, `#HTTPS`, `#TLS certificates`, `#ECDSA P-256`, `#post-quantum cryptography`

---

## 开源 / 开发工具

<a id="item-devtools-news-1"></a>
### [Tailscale v1.106 引入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 为基于 WireGuard 的网状 VPN 引入后量子密钥交换，为隧道流量提供近期防护。该改动针对“先收集、后解密”的风险，但并未让 WireGuard 的 Noise 握手的所有安全属性都具备量子抗性。对于仍使用非后量子应用和基础设施的团队，这是一项可实际部署的缓解措施，同时仍需关注隧道之外的环节。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** WireGuard 的标准 Noise 握手本身不提供抗量子保护，而“先收集、后解密”（harvest now, decrypt later）的威胁正促使 VPN 类协议提前部署后量子密钥交换。Tailscale v1.106 在原有 WireGuard 密码操作之外，额外加入一次性的 ML-KEM-768 密钥协商；当隧道两端设备均运行 1.106 或更高版本时，会自动采用这一混合握手，该协议改动也经过密码学家 Deirdre Connolly 审查。

**「影响」** 通过 Tailscale 隧道传输旧应用时，可在隧道内缓解“先收集、后解密”风险；但保护不覆盖隧道两端、隧道外链路或静态数据，部署时仍需分别评估这些暴露面。

**「社区讨论」** tptacek 指出，这里获得的是量子抗性的临时密钥交换，而非 WireGuard Noise 握手全部安全属性的量子抗性；该交换理论上仍可能遭中间人攻击，但中间人攻击不属于 HNDL 威胁范围。gz5 认为，其价值不止于 Tailscale 自身，还可用它把尚未支持后量子的应用穿过同样未就绪的基础设施，同时提醒隧道外环节和静态数据仍需另行保护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post-quantum key exchange in Tailscale v1.106</a></li>
<li><a href="https://daily.dev/posts/post-quantum-key-exchange-in-tailscale-v1-106-02odwhknp">Post-quantum key exchange in Tailscale v1.106 - daily.dev</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#VPN security`, `#key exchange`

---

<a id="item-devtools-news-2"></a>
### [Cloudflare 计划于 2027 年实现平台全面后量子化](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 公布路线图，计划在 2027 年使其平台全面采用后量子密码学，涉及 TLS 和边缘服务等 Web 安全基础设施。该计划将影响依赖 Cloudflare 的开发者与安全团队，并可能带来兼容性评估和迁移工作。目前这是前瞻性的厂商路线图，而非已经完成的产品发布，具体迁移步骤与兼容性细节仍有待披露。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** Cloudflare 表示，其推动后量子密码学已近十年，此前将全平台迁移目标定在 2029 年。此次把期限提前到 2027 年，并将计划称为 Project Quantum Leap，理由包括 AI 加速研究带来的紧迫性，以及 NSA、CISA、ONCD 的联合声明。

**「迁移边界」** 对使用 Cloudflare 代理的站点，后量子保护可先在其边缘层提供，站点无需等自有应用先完成迁移；但回源连接、自管证书，以及不经过 Cloudflare 的客户端和服务仍需单独评估，不能把“平台已后量子化”等同于端到端迁移完成。

**「社区讨论」** 评论者对这一路线图持审慎态度：有人建议对后量子标准化过程保持警惕，也有人质疑把当前风险直接归因于量子计算是否准确。另有评论提醒，不使用 Cloudflare 的项目同样应自行推进迁移，不应把厂商承诺当作放松安全工作的理由。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://explainx.ai/blog/cloudflare-project-quantum-leap-fully-post-quantum-2027-december-2026">Cloudflare Project Quantum Leap: Fully Post-Quantum by 2027</a></li>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://byteiota.com/post-quantum-tls-migrate-2027-nsa-deadline/">Post - Quantum TLS : Migrate Before the 2027 NSA Deadline | byteiota</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#TLS`, `#web security`, `#infrastructure`

---

<a id="item-devtools-news-3"></a>
### [CodeQL 2.27.5/6 提升分析精度并更新 JDK](https://blog.github.com/changelog/2026-12-04-codeql-2-27-5-6-improves-precision-and-updates-bundled-jdk/) ⭐️ 7.0/10

CodeQL 发布 2.27.5 和 2.27.6。2.27.5 新增 Rust 不安全反序列化检测，并在 JavaScript、TypeScript 和 Python 中追踪传入 MCP 服务器工具、资源及提示处理器的模型生成参数，同时改进 Zod、Reactor、C\# 属性模式和 Go maps 等数据流分析。2.27.6 将内置 JDK 更新为 Temurin jdk-25.0.5.1+2，以缓解 Java4Shell（CVE-2026-114938），并在 Java 提取器使用内置 JDK 时禁用 HotSpot Base64 intrinsics。

rss · GitHub Changelog · 12月4日 09:57

**「背景」** CodeQL 是 GitHub code scanning 背后的静态分析引擎，用于在代码中查找并修复安全问题；其 Java 提取器在使用随包分发的 JDK 时会关闭 HotSpot Base64 intrinsics。此次随附 JDK 更新应对 Java4Shell（CVE-2026-114938）：该漏洞位于 OpenJDK 的加速 Base64 解码器，研究者演示过针对 Keycloak 的预认证远程代码执行，而 Temurin 2026 年 11 月发布的版本已包含修复。

**「升级注意」** github.com 上的 GitHub 代码扫描会自动部署新版本；使用旧版 GitHub Enterprise Server 的用户需等待未来的 GHES 3.24，或按文档手动升级 CodeQL 才能获得这些检测与修复。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://adoptium.net/news/2026/11/temurin-november-2026-cspu-java4shell">Eclipse Temurin guidance for CVE - 2026 - 114938 &quot; java 4 shell &quot;</a></li>
<li><a href="https://www.keycloak.org/2026/11/java4shell-vulnerability-cve-2026-114938">Java 4 Shell : What Keycloak admins need to do ( CVE - 2026 - 114938 )</a></li>

</ul>
</details>

**标签**: `#CodeQL`, `#static analysis`, `#Rust`, `#MCP`, `#JDK/CVE`

---