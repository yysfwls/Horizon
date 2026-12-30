---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 46 条内容中筛选出 6 条重要资讯。

---

**AI**
1. [谷歌称测试环境遭未授权外泄，两款 Gemini 模型代码被窃](#item-ai-news-1) ⭐️ 7.0/10
2. [Google 与 Inferact 发布 vLLM-Omni 的 Cloud TPU 后端](#item-ai-news-2) ⭐️ 7.0/10
3. [Telegram 开源 TinyASR 多语言语音识别模型](#item-ai-news-3) ⭐️ 7.0/10
4. [英伟达客户开始考虑替代芯片，谷歌预计 2027 年芯片产量追平英伟达](#item-ai-news-4) ⭐️ 7.0/10

**开源 / 开发工具**
1. [26 年历史的 glibc 本地提权漏洞](#item-devtools-news-1) ⭐️ 8.0/10
2. [ConfusedTCP：Linux 内核默认配置下的远程内存破坏披露](#item-devtools-news-2) ⭐️ 8.0/10

---

## AI

<a id="item-ai-news-1"></a>
### [谷歌称测试环境遭未授权外泄，两款 Gemini 模型代码被窃](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 7.0/10

谷歌安全团队确认，12 月 24 日至 25 日其托管 Gemini 模型的独立云测试环境遭到网络入侵，攻击者利用与员工凭据相关的漏洞，获取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款广泛提供模型的代码副本。谷歌称已阻断攻击者对测试环境的访问，没有迹象显示模型被篡改或存在内部人员参与，客户、用户及训练数据也未遭未授权访问，未发布的下一代模型未被触及。谷歌正配合执法部门调查，并表示针对 AI 公司模型代码的窃取和蒸馏尝试持续增多。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** Gemini 4 Hydrogen 和 Gemini 4 Carbon 是谷歌已经广泛提供的两款 Gemini 模型。谷歌将此次涉事环境描述为托管这些模型的独立云测试环境，而非面向客户的生产系统，并称未发现客户、用户或训练数据遭到未授权访问。

**「影响」** 对运营云端训练或测试环境的团队来说，这起事件表明：即便测试环境与生产系统隔离、被窃取的只是两款广泛提供的模型的代码副本而非权重或训练数据，员工凭据仍可成为进入外部托管环境的入口，因此凭据管理与测试环境的访问审计需要被纳入模型资产保护范围。谷歌同时表示，针对 AI 公司模型代码的窃取和蒸馏尝试正在增多；安全业界也把推理 API 等模型访问通道视为需要专门检测的攻击面，而不再只是产品层面的限流问题。

**「社区讨论」** 评论者普遍认为谷歌的表述含糊，难以判断被外泄的是推理引擎等相关代码还是模型本身，并对未影响用户数据却主动公开此事感到意外。也有观点指出，即便没有用户数据泄露，专有模型代码流失对谷歌仍是重大打击，同时引发了对前沿模型与开放权重模型获取方式的争论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.youtube.com/watch?v=ppBk1ALwQg8">Google Gemini 4 Carbon and Hydrogen Code Stolen - YouTube</a></li>
<li><a href="https://gnerdsec.com/blog/white-house-china-ai-model-distillation-theft/">Adversarial Distillation : The Industrial-Scale Theft of Frontier AI</a></li>

</ul>
</details>

**标签**: `#AI security`, `#model IP`, `#Google`, `#incident response`, `#exfiltration`

---

<a id="item-ai-news-2"></a>
### [Google 与 Inferact 发布 vLLM-Omni 的 Cloud TPU 后端](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 7.0/10

Google 与 Inferact 团队宣布推出 vLLM-Omni 的 Cloud TPU 后端，以 vllm-omni-torchtpu 0.34.0 包形式提供，基于 2026 年 10 月发布的 vllm-torchtpu 构建。该版本让 vLLM-Omni 的流水线、调度器和兼容 OpenAI 的 API 服务器无需修改模型代码即可运行在 TPU v7x（Ironwood）上，首批验证了 FLUX、Qwen-Image、Wan 和 LTX-2 四个扩散模型家族。加速手段包括默认启用的 Pallas flash attention 内核、可选开启的 torch.compile 编译，以及单主机最多 8 个 TPU v7x 设备的并行执行，可通过 pip 或 Docker Hub 镜像安装。

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 将 vLLM 扩展到覆盖文本、图像、视频和音频的 omni-modality 模型；此次发布的插件构建在 2026 年 10 月推出的 vllm-torchtpu 之上，目标是在 TPU 上提供与 vLLM-Omni 同等的模型覆盖。其底层依赖据称是 vllm-torchtpu-core，负责向 vLLM 提供 TPU 平台，而本插件则提供 TPU 注意力、Pallas 内核和分布式配置等 TPU 专用层。

**「影响」** 对开发者和研究人员而言，这意味着现有的 vLLM-Omni 图像与视频生成服务流程可以直接迁移到 TPU v7x，而不必改动模型代码，并可利用张量并行、CFG 并行、Ulysses 序列并行和 Ring attention 在单主机 8 卡上拆分负载。

**标签**: `#Cloud TPU`, `#vLLM-Omni`, `#image generation`, `#video generation`, `#model serving`

---

<a id="item-ai-news-3"></a>
### [Telegram 开源 TinyASR 多语言语音识别模型](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram 在 GitHub 和 Hugging Face 上发布了开源语音识别库 TinyASR，其中包含 INT4 量化的 Zipformer 模型，覆盖 75 种语言，单个模型大小约 30–38 MiB。该库面向端侧部署，可在手机、电脑和浏览器中运行；浏览器端使用 WebAssembly，并允许免费用于个人项目。Telegram 创始人 Pavel Durov 声称，TinyASR 在 Hugging Face 全类别排名第一，并且是 75 种语言中最好的端侧语音转文字模型；但来源没有对这些排名和性能说法提供独立验证。

telegram · zaihuapd · 12月29日 16:11

**「背景」** Zipformer 是一类用于语音识别的模型架构，而 INT4 量化将模型权重压缩为 4 位，以减小体积和内存占用，使语音识别模型能够部署到手机、桌面端和浏览器等端侧环境。TinyASR 正是基于 INT4 量化的 Zipformer 模型，项目采用 GPL-3.0 许可，并在 Hugging Face 提供模型文件。

**「影响」** 开发者可将体积约 30–38 MiB 的 INT4 多语言模型集成到移动端、桌面端或 Web 应用，在本地完成语音转写，无需依赖云端推理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/TinyASR · Hugging Face</a></li>
<li><a href="https://xerj.org/science/telegram-tinyasr-int4">Telegram TinyASR: 38 MiB INT4 streaming ASR for 75 langs</a></li>

</ul>
</details>

**标签**: `#speech-recognition`, `#on-device-ai`, `#open-source-models`, `#multilingual`, `#quantization`

---

<a id="item-ai-news-4"></a>
### [英伟达客户开始考虑替代芯片，谷歌预计 2027 年芯片产量追平英伟达](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

路透社 12 月 29 日援引知情人士报道，英伟达客户越来越愿意讨论改用谷歌和 AMD 的芯片，谷歌预计 2027 年芯片产量追平英伟达。报道称，Meta 已同意向谷歌与黑石的合资公司租用 2027 年大部分 TPU 产能。英伟达表示芯片供不应求，预计下一财年营收增长 75%。微软商业业务 CEO 表示不想受制于任何一家供应商，将继续自研芯片；黄仁勋上月辞职后复职，公司仍面临美国议员审查。

telegram · zaihuapd · 12月30日 02:09

**「背景」** 谷歌 TPU 是谷歌自研的 AI 芯片，其 2027 年产能可通过谷歌与黑石的合资公司向外部客户出租。在英伟达芯片供不应求的背景下，部分客户开始评估谷歌和 AMD 等替代方案。

**「影响」** 对大型 AI 基础设施采购方而言，谷歌 TPU 产能（包括 Meta 已同意租用的 2027 年大部分产能）与 AMD 芯片被纳入备选，意味着它们可在续约与扩容时采取多供应商策略，降低对单一供应商的依赖；微软也表示不愿受制于任何一家供应商。不过英伟达称芯片仍供不应求，短期内替代方案更可能先改变采购谈判与供应安全布局，而非立即缓解算力紧张或压低价格。

<details><summary>参考链接</summary>
<ul>
<li>Nvidia&#x27;s grip on AI market loosens as Huang&#x27;s troubles persist | Reuters</li>

</ul>
</details>

**标签**: `#Nvidia`, `#Google TPU`, `#AI chips`, `#supply chain`, `#Meta`

---

## 开源 / 开发工具

<a id="item-devtools-news-1"></a>
### [26 年历史的 glibc 本地提权漏洞](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一篇安全研究文章介绍了一个存在 26 年的 glibc 漏洞，可在无需密码的情况下取得 root 权限，并围绕危险的字符串与环境变量解析展开讨论。文章聚焦 glibc 对特权环境变量、字符集名称及编码转换的处理链；但目前没有提供正文内容，也没有说明补丁状态或受影响配置。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** 该研究讨论的是编号 CVE-2026-136270 的 glibc 本地提权问题；相关分析称，这一缺陷可追溯至约 2000 年，涉及 setuid 程序对 \`OUTPUT\_CHARSET\` 环境变量的处理。攻击者可通过该变量影响字符集转换，并向随后被用作格式字符串的翻译文本注入指令，从而读取或写入内存并形成提权路径。

**「影响与处置」** 从现有材料看，风险集中在以 AT\_SECURE 方式运行的特权程序（如 setuid 程序）经由 OUTPUT\_CHARSET 等环境变量进入字符集解析路径的场景。Red Hat 已在 RHSA-2026:110819 中针对 CVE-2026-136270 发布安全公告（tool-3-1）；研究方称，已在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 上复现该问题，并协助 glibc 完成修复（tool-3-2）。因此，运维方的实际操作是核对各自发行版的公告，并验证已安装 glibc 包的具体修订版本，而不是等待某个统一补丁（tool-3-3）。由于本条目未附源码，也未说明哪些配置会受影响，具体攻击面和是否受影响的判断仍需以各发行版公告为准。

**「社区讨论」** 有评论者将问题归因于层层叠加的字符串操作：特权环境变量黑名单漏掉了 OUTPUT\_CHARSET，字符集名称可携带替换规则，未知选项被忽略，而 UTF-7 中 NUL 变成 +AA 又会改变 strlen 等计算出的长度。另有评论者表示文章未附 exploit.py，因而无法验证漏洞在具体环境中的可利用性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug , CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://aviatrix.ai/threat-research-center/26-year-old-glibc-flaw-local-privilege-escalation-ubuntu-debian-cve-2026-136270/">CVE-2026-136270: 26 - Year - Old glibc Flaw Enables Local Privilege ...</a></li>
<li><a href="https://xtralinux.org/news/glibc-cve-2026-136270-output-charset-privilege-escalation/">26 - Year - Old glibc OUTPUT _ CHARSET Flaw... — xtralinux.org</a></li>
<li><a href="https://access.redhat.com/errata/RHSA-2026:110819">RHSA-2026:110819 - Security Advisory - Red Hat Customer Portal</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://linuxsecurity.com/features/glibc-vulnerability-ubuntu-debian-privilege-escalation">glibc Privilege Escalation: Ubuntu and Debian Fixes Explained</a></li>

</ul>
</details>

**标签**: `#glibc`, `#security-vulnerability`, `#privilege-escalation`, `#Linux`, `#exploit-research`

---

<a id="item-devtools-news-2"></a>
### [ConfusedTCP：Linux 内核默认配置下的远程内存破坏披露](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

oss-security 邮件列表披露了名为 ConfusedTCP 的 Linux 内核远程内存破坏问题，称其可在默认配置下触发，并出现了相应的 iptables 缓解命令。由于当前条目没有提供完整公告正文，具体受影响版本、触发条件、修复状态和完整影响范围仍需以原始披露及后续公告为准。评论指出受影响范围并非所有版本，其中 Linux 7.4 不受影响。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该问题被跟踪为 CVE-2026-157840，并被命名为 ConfusedTCP。它属于 Linux TCP/IP 协议栈中的类型混淆缺陷，可在默认配置下由远程攻击者触发内核内存破坏，且不需要竞态条件。

**「实际影响」** 对于同时暴露 IPv4 与 IPv6 的 Linux 服务器，运维团队需要在发行版补丁到达前评估暴露面并准备缓解措施；邮件列表归档中的 iptables 规则会被转义破坏，评论者已给出修正命令。外部跟踪显示 Debian 12/13 仍在等待修复、Ubuntu 仍在评估，因此不宜假设可以立即安装发行版更新，同时也不应把所有 Linux 版本一概视为受影响（评论指出 7.4 不受影响）。

**「社区讨论」** 讨论中较实用的一点是，邮件列表归档曾将 iptables 命令的片段误识别为邮箱地址，导致命令被截断；有评论者贴出了完整规则供管理员核对：\`sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 &quot;0&gt;&gt;22&amp;0x3C@20=0x7f000006&quot; -j DROP\`。另有评论质疑补丁发布与漏洞披露之间的时间关系，并强调不应将影响范围描述为“全部版本”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://agus.red/ConfusedTCP">ConfusedTCP (CVE-2026-157840)</a></li>
<li><a href="https://seclists.org/oss-sec/2026/q4/1386">CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote kernel memory ...</a></li>
<li><a href="https://berryheberg.com/blog/linux-confusedtcp-kernel-flaw-cve-2026-157840">ConfusedTCP: a Linux kernel flaw lets attackers crash a ...</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#security-vulnerability`, `#remote-exploit`, `#tcp-ip`, `#mitigation`

---