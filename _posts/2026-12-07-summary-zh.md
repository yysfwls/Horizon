---
layout: default
title: "Horizon Summary: 2026-12-07 (ZH)"
date: 2026-12-07
lang: zh
---

> 从 38 条内容中筛选出 4 条重要资讯。

---

**AI**
1. [路透：NSA 考虑限制 AI 密码学研究，三家 AI 公司已暂停相关工作](#item-ai-news-1) ⭐️ 8.0/10
2. [腾讯称开源 Hy4 与 HyProver 解出 65/140 道数学基准题](#item-ai-news-2) ⭐️ 7.0/10
3. [EvoRepair：跨漏洞复用修复经验，在 430 个漏洞上修复率达 90.46%](#item-ai-news-3) ⭐️ 7.0/10
4. [中国电信发布 285B 星辰 Xing4.1-Preview](#item-ai-news-4) ⭐️ 7.0/10

---

## AI

<a id="item-ai-news-1"></a>
### [路透：NSA 考虑限制 AI 密码学研究，三家 AI 公司已暂停相关工作](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 8.0/10

路透社援引两名知情人士报道，美国国家安全局（NSA）正在考虑限制 AI 公司的密码学研究，措施包括要求研究人员获得安全许可，并让 NSA 优先查看 AI 破解密码的重大发现。报道称，谷歌、OpenAI 和 Anthropic 已应 NSA 要求暂停此类研究；若安全许可要求落地，这将是自 1990 年代以来美国最严格的密码技术限制。OpenAI 和 Anthropic 周六表示，放缓正当研究无法阻止对手取得类似发现。上述限制仍处于考虑阶段，报道未说明是否已有正式政策或时间表。

telegram · zaihuapd · 12月7日 01:24

**「背景」** 背景是，AI 在数学和密码分析方面的进展可能削弱现有的加密体系。据 Axios 报道，Anthropic、OpenAI 和谷歌曾向 NSA 表示，相关数学进展快于预期，特朗普政府随后要求它们暂停这项工作。

**「影响」** 若限制实施，AI 公司的密码学研究人员可能须持安全许可，重大发现须优先供 NSA 查看，研究发布与跨机构合作将面临额外审查；谷歌、OpenAI 和 Anthropic 已暂停相关工作，相关研究进度可能因此延后。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.zerohedge.com/markets/its-about-keeping-it-you-massie-warns-ai-will-expose-nsas-secret-encryption-backdoors-labs">Amid Encryption Panic, Trump&#x27;s NSA Mulls Lockdown For AI Labs...</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#cryptography`, `#national security`, `#research restrictions`

---

<a id="item-ai-news-2"></a>
### [腾讯称开源 Hy4 与 HyProver 解出 65/140 道数学基准题](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 7.0/10

腾讯研究页面称，其开源 Hy4 模型与 HyProver 多智能体系统在 140 道数学基准题中解决了 65 道；评论中引用的说明进一步称，52 道由 Hy4 单独完成，13 道由 Hy4 搭配 HyProver 完成。该结果目前属于厂商报告，所给材料没有给出基准题目构成、评测协议或独立复现，因此 65/140 及分工数字仍需谨慎看待。

hackernews · iamjs · 12月6日 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50784883)

**「背景：Lean 与定理证明」** Lean 是交互式定理证明器，模型生成的证明可由它机械检查，因此常被用作数学推理中的验证与试错反馈环境；有讨论指出，能否有效利用这一反馈回路会因模型而异。腾讯的 HyProver 则是与 Hy4 配合的多智能体定理证明系统，用于在 Lean 中推进证明。

**「影响」** 对数学与形式化验证研究者而言，值得复现和拆解的是 Hy4 单独解题与 HyProver 多智能体/Lean 反馈流程各自贡献了多少，而不是只看总分；开发者若要采用，需要用相同题目和证明检查器验证，并评估 token 与时间成本。

**「社区讨论」** 社区讨论出现明显分歧：有人强调 Hy4 以 800B 总参数、50B 激活的配置取得这一成绩，并称 Hy4-Flash 在 74 题 Lean 形式化子集 AutoFormBench 上约 32%，认为参数效率值得注意；也有人认为关键在 Lean 提供的试错反馈循环和可投入的算力/token，且开源模型整体仍落后，建议先用更便宜模型做对照。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50784883">Tencent solves 65 unsolved math problems with... | Hacker News</a></li>

</ul>
</details>

**标签**: `#math reasoning`, `#theorem proving`, `#Lean`, `#open-source models`, `#benchmarks`

---

<a id="item-ai-news-3"></a>
### [EvoRepair：跨漏洞复用修复经验，在 430 个漏洞上修复率达 90.46%](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247967801&amp;idx=3&amp;sn=61bcc5e83d1f1a4ba1b14dce043518f5) ⭐️ 7.0/10

南京理工大学、南京大学和慕尼黑工业大学团队提出漏洞修复 Agent EvoRepair：它把每次修复的成功与失败都记入一本会自行更新的“错题本”，在不更换模型、不微调权重的情况下，跨漏洞复用补丁经验。团队报告，在 430 个漏洞、基于 GPT-5-mini 的测试中，EvoRepair 修复了 389 个，修复率为 90.46%。该工作已被 ICSE 2027 录用（第一轮接收率 5%，119/2375），代码已开源；但现有材料未给出基准设置、对比基线等细节，90.46% 为团队报告结果。

rss · 量子位 · 12月6日 09:51

**「背景」** 漏洞修复 Agent 的常见思路，是让模型在单个漏洞上使用更多工具、更长上下文或多次尝试，而不是把上一次修复的经验带到下一次。EvoRepair 则把多轮修复流程与经验检索、索引结合起来，形成可复用的修复记忆；论文在 PATCHEVAL 和 SEC-bench 两个基准上使用 GPT-5-mini 进行评测，并与 12 个代表性修复基线比较。

**「影响」** 对漏洞修复 Agent 的开发者而言，这项工作给出了一条不更换模型、不微调权重的改进路径，并已开源代码，便于复现和在此基础上扩展跨漏洞经验复用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2605.30105">[2605.30105] EvoRepair: Enhancing Vulnerability Repair Agents ...</a></li>
<li><a href="https://github.com/iSEngLab/Learn-from-Repair-Experience">GitHub - iSEngLab/Learn-from-Repair-Experience: [ICSE 2027 ...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#vulnerability repair`, `#software engineering`, `#experience reuse`, `#ICSE 2027`

---

<a id="item-ai-news-4"></a>
### [中国电信发布 285B 星辰 Xing4.1-Preview](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247967801&amp;idx=1&amp;sn=323e982da0e784a950bfd4824a4b9b59) ⭐️ 7.0/10

中国电信在生态大会上正式发布星辰 Xing4.1-Preview。该模型总参数 2850 亿、激活参数 170 亿，支持百万 Token 上下文，主打 Coding 和长程 Agent 任务；文章称其由 8192 张升腾训练，并援引 SuperCLUE 结果称其在代码和智能体场景进入前三。量子位通过内测 API 在 ZCode 中测试了 2D 游戏、3D 场景、模拟网络故障诊断、企业经营数据分析和大型代码仓库 Bug 修复等任务，部分案例完成度较高，但这些是媒体在预设环境中的体验，SuperCLUE 排名也未被独立验证。

rss · 量子位 · 12月6日 09:51

**「背景」** 在正式发布前，Xing4.1-Preview 已因使用 8192 张升腾 910C 训练而受到关注。第三方评测信息显示，该模型在 SuperCLUE 11 月智能体场景得分 96.2、排名第三，代码场景得分 73.3 分。

**「影响」** 对开发者和企业技术团队来说，这次发布提供了一个以国产升腾算力训练、面向代码智能体和长程工具调用的千亿级模型选项，可用于评估大型代码库维护、网络运维诊断和跨表数据分析等场景；但模型仍为 Preview，文中未给出公开 API、定价或生产可用性信息，实测结果也不等同于生产环境可靠性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://post.smzdm.com/p/a03v7q3r/">装宽带的开始送AI了？ 10亿token，12月15日前领_IT互联网_什么值得买</a></li>

</ul>
</details>

**标签**: `#Xing4.1-Preview`, `#中国电信`, `#285B大模型`, `#升腾训练`, `#代码智能体`

---