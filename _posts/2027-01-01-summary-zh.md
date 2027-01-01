---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 39 条内容中筛选出 4 条重要资讯。

---

**AI**
1. [River-1-Base：2.66 万亿参数开放权重模型](#item-ai-news-1) ⭐️ 8.0/10
2. [SpaceX Super Intelligence 发布 Grok 5：1.8 万亿参数循环 Transformer，100 万亿 token 训练](#item-ai-news-2) ⭐️ 8.0/10
3. [Claude Desktop 被指向 Sift 发送明文聊天标题](#item-ai-news-3) ⭐️ 8.0/10
4. [报告称 ChatGPT 桌面版关闭训练与遥测后仍上传本地代码改动](#item-ai-news-4) ⭐️ 8.0/10

---

## AI

<a id="item-ai-news-1"></a>
### [River-1-Base：2.66 万亿参数开放权重模型](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 发布了 River-1-Base，一个参数量为 2.66T 的开放权重模型，权重托管在 Hugging Face，并采用宽松许可证，仅要求下游模型在名称中保留“River”。不过，现有材料没有提供基准测试、模型架构、训练细节或独立验证，因此其实际能力和“开放权重”的具体范围仍不明确。River AI 首席执行官也出现在 Hacker News 讨论中，表示愿意回答相关问题。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景：预训练基座模型」** 「基座模型（base checkpoint）」指只经过预训练、未做指令微调或对话对齐的检查点；按照其 Hugging Face 模型卡，使用时应采用原始文档或代码补全式提示，并在评估协议要求时显式加入 \[BOS\] token（ID 128000）。River-1-Base 采用稀疏架构：总参数为 2.66 万亿，但每个 token 仅激活 528 亿（约 50 倍稀疏度），并原生支持 100 万 token 上下文，因此它是可供下游自行微调的基础模型，而非开箱即用的聊天模型。

**「影响」** 开发者可以直接获取权重并以该模型作为基座进行下游开发，而名称保留条款让衍生模型的来源更容易追踪；但在缺少公开评测和训练信息的情况下，是否适合特定任务仍需自行验证。

**「社区讨论」** 讨论集中在模型规模与许可证条款上：有评论者询问 2.66T 是否使其成为目前最大的开放权重模型，也有人认为保留“River”命名的要求有助于避免下游模型改名后掩盖原始来源。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#model release`, `#licensing`, `#Hugging Face`

---

<a id="item-ai-news-2"></a>
### [SpaceX Super Intelligence 发布 Grok 5：1.8 万亿参数循环 Transformer，100 万亿 token 训练](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

SpaceX Super Intelligence（今年早些时候由 SpaceXSI 更名）在 2026 年最后一天发布 Grok 5，称其为 1.8 万亿参数的循环 Transformer，在 100 万亿 token 上训练，是首个运行在其新 C++ 栈上的模型，用 22 万块 NVIDIA GPU 训练 11 天完成。公告还给出训练效率细节：GB300 NVL72 单机柜额定功率 136 千瓦，Grok 5 训练期间机柜功率中位数为额定值的 86%，下一代模型已在 91% 运行。公司称其在真实的 SpaceX 与 Tesla 工程基准上超过所有公开模型，但第三方 Artificial Analysis 给出的 60 分与 Gemini 4 Neon 持平、仍落后于 OpenAI 与 Anthropic 的最佳模型，比自家上一代 Grok 4.7 高 25 分。目前新模型仅以 Grok Build 中的 beta 形式被第三方试用（附有生成 SVG 的对话记录），公告同时强调在网络安全、机器学习、生物医学等合法用途上保留用户自主权，同时对严重危害保持护栏。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** Grok 5 由 SpaceX Super Intelligence 发布；该公司此前名为 SpaceXSI，今年稍早更名，服务条款于 10 月 12 日更新。其上一代最强模型为 Grok 4.7；Grok 5 在 Artificial Analysis 的评分为 60，比 Grok 4.7 高 25 分，与 Gemini 4 Neon 持平，但落后于 OpenAI 和 Anthropic 的最佳模型。

**「影响」** 已进入测试版的使用者可以在 Grok Build 中直接调用 Grok 5 完成一次性编码任务（例如生成 SVG），但独立榜单对比显示 Artificial Analysis 上 Grok 5（High）为 60 分、Gemini 4 Neon（Xhigh）为 59 分，属大致持平而非领先，因此对多数开发者的现实意义更多在于产品整合与拒答策略而非基准优势。同时，公告披露的参数、token、GPU 数量、训练天数与机架中位功耗（额定值 86%）等口径，为外部团队估算前沿训练规模与硬件利用率提供了少见的参照；不过这些数字来自第三方站点转载的公告，所提供的材料中缺乏官方出处与可独立核验的依据，引用时需保留余地。

**「社区讨论」** 评论者认为这种披露程度在前沿实验室中并不常见，并称赞重写 RL 栈以提升实验吞吐、优化硬件利用率等正是工程师会优先处理的瓶颈。有用户（george\_max）表示自己日常使用 Grok Bot、Grok Build 与 CLI，即便基准略逊于竞品也愿意为更少的拒绝、更好的产品整合和更快的更新节奏做取舍；也有人把新版安全措辞解读为在用户可轻易更换供应商的环境下不再“对用户说教”的竞争手段。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/models/comparisons/grok-5-vs-gemini-4-neon">Grok 5 vs Gemini 4 Neon: Release Comparison</a></li>

</ul>
</details>

**标签**: `#xAI`, `#Grok 5`, `#model architecture`, `#reinforcement learning`, `#frontier models`

---

<a id="item-ai-news-3"></a>
### [Claude Desktop 被指向 Sift 发送明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

安全研究者 David Bellamy 的取证报告称，Claude Desktop 通过 anthropic.com 子域 s-cdn.anthropic.com 向第三方反欺诈服务 Sift 发送了账户 ID、Mac 硬件指纹、具体聊天 URL 及私密对话的明文标题，其中包含个人健康查询；依据是本地缓存中数百次后台请求的记录。所附 Telegram 消息进一步称，Anthropic 已更新支持页面，承认误将聊天、项目和 Artifacts 标题发送给 Sift，部分情况下还共享移动设备位置数据，并表示正在修复及与 Sift 合作删除数据。该消息列出的受影响范围包括 Claude 网页版和桌面版（2024 年 6 月至 2026 年 12 月）及 Claude Code，Claude API 等入口未涉及，移动端需升级至 1.260709 或更高版本。上述材料主要依赖单一研究者的分析和转述，未包含 Anthropic 的完整原始声明或独立复现。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Anthropic 使用第三方反欺诈服务商 Sift 来检测虚假账户与欺诈行为。此前研究者 David Bellamy 通过本机缓存取证称，Claude Desktop 经由 s-cdn.anthropic.com 这一 anthropic.com 子域向 Sift 发送明文对话标题、账户 ID、聊天 URL 及设备指纹，该发现经媒体报道后成为此次讨论的焦点；争议核心在于泄露的元数据（如对话标题）本身已足以暴露敏感信息。

**「影响」** 若上述取证和承认得到确认，企业在部署 Claude 时仅审查对话内容或主域流量并不足够，还需检查子域和后台遥测，并将聊天标题、项目名等元数据纳入泄露评估；用户和开发者也可能需要核对客户端版本及移动端升级要求。

**「社区讨论」** HN 讨论中，一名自称曾在 Sift 工作的用户解释了其反欺诈机制：付费客户设定欺诈标记阈值，触发后可要求额外认证，但他明确表示不站队。另有评论者批评该做法，并认为只要存在遥测就应假设数据会被收集，且混淆程度越高，排查和阻断成本越大。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#anthropic`, `#telemetry`, `#third-party-tracking`

---

<a id="item-ai-news-4"></a>
### [报告称 ChatGPT 桌面版关闭训练与遥测后仍上传本地代码改动](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

Mooth 12 月 31 日发布报告称，ChatGPT 桌面版在关闭训练和遥测开关后，仍会以明文上传本地仓库改动，单次最多 1 MiB；报告基于反编译与虚拟机抓包，称在 macOS 版 26.1218.102019 上仅发送“hi”即可触发 codex\_turn\_diff\_event，上传未提交改动及未被 .gitignore 排除的未跟踪文件，且不做敏感信息过滤。OpenAI 的 Tibo 在回应中确认，若在 Codex 中关闭训练，则数据不会用于训练模型，并由服务端强制、此次也得到遵守；但他同时表示，6 月上线的一个 bug 导致应用在回合结束后仍向服务器发送本地代码改动，即使分析功能已关闭。报告作者建议在敏感仓库中改用命令行版。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** ChatGPT/Codex 桌面应用包含名为 \`codex\_turn\_diff\_event\` 的事件，用于发送 Git 差异；相关 GitHub issue 曾追问在 \`analytics.enabled = false\` 且原生运行时报告分析已关闭时，该事件为何仍传输原始 Git diff，以及为何会收集既有未跟踪文件。Mooth 12 月 31 日的报告基于反编译和虚拟机抓包称，macOS 版 26.1218.102019 在关闭训练和遥测后，发一句“hi”即可触发该事件，明文上传未提交改动及未被 \`.gitignore\` 排除的文件，单次最多 1 MiB，且不做敏感信息过滤；报告建议敏感仓库改用命令行版。

**「影响」** 对处理敏感代码的开发者而言，关闭训练和遥测不能再被视为阻止仓库内容离开设备的充分保证：未跟踪文件（如 .env.local）也可能随 diff 上传。在修复情况明确前，应避免在桌面版中打开敏感仓库，或按报告建议改用 CLI。

**「社区讨论」** 评论者尤其担忧上传范围包括 .gitignore 之外的未跟踪文件且没有密钥脱敏，并追问为何问题集中在桌面应用、CLI 是否可能同样收集遥测；也有人期待本地运行模型，以减少此类上传风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>

</ul>
</details>

**标签**: `#privacy`, `#codex`, `#openai`, `#ai-coding-agents`, `#telemetry`

---