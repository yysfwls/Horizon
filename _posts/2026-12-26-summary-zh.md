---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 37 条内容中筛选出 4 条重要资讯。

---

**AI**
1. [vLLM 发布 v0.36.0：扩展模型与多硬件推理支持](#item-ai-news-1) ⭐️ 7.0/10
2. [六所高校发现 PyTorch KL 散度数值与梯度错误，开源修复并提交 Issue](#item-ai-news-2) ⭐️ 7.0/10

**Web 开发**
1. [《The Grug Brained Developer》：以简单与显式对抗复杂度](#item-web-development-1) ⭐️ 7.0/10

**开源 / 开发工具**
1. [Freenet 1.0](#item-devtools-news-1) ⭐️ 7.0/10

---

## AI

<a id="item-ai-news-1"></a>
### [vLLM 发布 v0.36.0：扩展模型与多硬件推理支持](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 7.0/10

vLLM 发布 v0.36.0，包含来自 427 名贡献者（其中 107 名为新贡献者）的 1,055 次提交。该版本新增 Qwen4 MoE、Amazon-FMR Ergo、Molmo3 多模态、Cohere Transcribe 2.0、SigLIP2 NaFlex 等模型与多模态支持，覆盖 NVIDIA、AMD ROCm 和 Intel XPU 平台。推理引擎方面加入 Hopper SM90 上基于 FlashAttention 4 的原生 FP8-KV attention、全注意力层 NVFP4 KV cache 与滑动窗口层 FP8 的组合、\`--attention-backend CAKE\`，以及 Intel XPU 的 \`XPU\_ATTN\` 后端和可扩展 KV Cache。发布说明列出了多项性能改进及 wheel、Docker 镜像等安装产物，但未提供独立基准测试结果。

github · khluu · 12月25日 10:21

**「背景」** vLLM 是开源的大语言模型推理与 Serving 引擎，KV Cache 用于缓存注意力机制中的 Key 和 Value，其占用的显存会随上下文长度增长，成为长上下文与高并发部署的主要瓶颈之一。把 KV Cache 量化到 FP8、NVFP4 等低精度格式，并配合针对不同硬件优化的注意力后端，是降低显存占用、提升吞吐和扩大可服务上下文长度的常见手段。

**「影响」** 部署在 NVIDIA Hopper SM90 上的团队可直接启用原生 FP8-KV 注意力，并按层混合使用 NVFP4 与 FP8 KV cache；AMD ROCm 与 Intel XPU 用户则获得新的注意力后端及对应 wheel 和 Docker 镜像。

**标签**: `#vLLM`, `#inference-serving`, `#KV-cache`, `#multimodal`, `#release-notes`

---

<a id="item-ai-news-2"></a>
### [六所高校发现 PyTorch KL 散度数值与梯度错误，开源修复并提交 Issue](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247973285&amp;idx=3&amp;sn=91498290e5223ceee0130e0f6478dcb2) ⭐️ 7.0/10

来自耶鲁、牛津、剑桥、复旦、维克森林大学和香港城市大学（东莞校区）的研究团队报告，PyTorch 的 KL 散度在两个分布非常接近时不仅可能算出负值，其数值、梯度乃至梯度符号都可能大面积出错。团队使用可证明正确的高精度参考值，在 850 万组输入上系统测量了 PyTorch 的两个 KL 接口，并称已修复其中的全部实现；报道还指出，同一行代码在 CPU 上可算出负数，在 GPU 上的结果则约为真实值的 11 倍。修复代码已开源，并已向 PyTorch 官方提交 issue，但报道未说明该修复是否已被上游合并。

rss · 量子位 · 12月25日 03:06

**「背景」** KL 散度在数学上衡量两个概率分布的差异，其值不应为负。过去几年，PyTorch 用户多次报告计算出负的 KL 散度，论坛中常见回应是将其归因于浮点误差，并建议把结果截断到 0。

**「影响」** 在知识蒸馏、RLHF 和模型量化等经常比较接近分布的场景中，错误的 KL 数值或梯度可能直接影响损失计算与训练信号，而简单把负值截断到 0 并不能解决这些问题。由于目前的修复以开源代码和 issue 形式提供，使用方需要确认 PyTorch 上游是否采纳，并避免把截断当作完整修复。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news-factory.app/news/study-finds-pytorch-gets-kl-divergence-wrong-sign">News Factory: Study Finds PyTorch Gets KL Divergence Wrong, Not...</a></li>

</ul>
</details>

**标签**: `#PyTorch`, `#KL divergence`, `#numerical stability`, `#fuzzing`, `#open-source`

---

## Web 开发

<a id="item-web-development-1"></a>
### [《The Grug Brained Developer》：以简单与显式对抗复杂度](https://grugbrain.dev/) ⭐️ 7.0/10

《The Grug Brained Developer》是一篇 2022 年的经验型编程随笔，总结在软件规模增长时保持简单、显式和可维护的实用启发式。它面向日常开发实践，而非特定 Web 技术或深入的技术实现，观点带有较强的主观经验色彩。

hackernews · tosh · 12月25日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=51049398)

**「背景」** 《The Grug Brained Developer》是一篇以“grug”原始人视角写成的经验式随笔，其核心设定是把复杂度称为会渗入代码库的“complexity spirit demon”，并认为它常由不惧甚至不了解复杂度的开发者与项目经理带入（tool-1-1）。围绕这一前提，文章把“复杂度是软件的主要敌人、最简单的代码最易维护”作为讨论抽象、架构与工程取舍的出发点（tool-1-2）。

**「实践影响」** 在代码评审与重构中，可用“五年后接手者能否顺利调试和修改”作为检查标准；该文所倡导的简单显式往往需要在毫秒级性能不敏感的路径上，以牺牲部分执行效率换取可维护性。

**「社区讨论」** 有评论者将“复杂度非常非常糟糕”和表达式复杂度原则视为日常准则，建议以五年后他人接手调试的视角要求初级开发者写得简单、显式；也有人提醒，复杂度并不只来自抽象过多，许多意大利面式代码恰恰源于抽象和架构不足。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grugbrain.dev/">The Grug Brained Developer</a></li>
<li><a href="https://bytesprint.io/blog/grug-brained-developer">Grug Brained Developer Explained: Why Simple Code Wins</a></li>

</ul>
</details>

**标签**: `#software-complexity`, `#maintainability`, `#programming-practices`, `#software-architecture`

---

## 开源 / 开发工具

<a id="item-devtools-news-1"></a>
### [Freenet 1.0](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 是去中心化 P2P 平台的一次重大重启与重写，提供基于 WebAssembly 的开发环境。社区评论称，该项目与 Ian Clarke 相关，早期 Java 版本已更名为 Hyphanet，而新版采用 Rust 重写。由于缺少官方发布说明，其匿名性保证和实际可用性仍待核实。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** Freenet 定位为万维网的去中心化替代方案：开发者无需服务器即可构建实时应用，且包括应用创建者在内的任何人都不会对用户拥有固有控制权\[2-1\]；应用会被编译成 WebAssembly，运行在点对点网络上\[2-2\]。在命名上，经过一年多的讨论后，原 Freenet 被拆分更名为 Hyphanet，而原本名为 Locutus 的新架构项目在 2023 年改用了 Freenet 这一名称\[2-3\]。

**「影响」** 对开发者而言，WebAssembly 开发环境是试用 Freenet 的主要吸引力；但有用户报告，执行 \`freenet service uninstall\` 并退出 macOS 应用后服务仍在运行，且需手动清理 root 属主的符号链接，说明部署、停止和清理流程仍存在权限与状态管理问题。

**「社区讨论」** 有评论认为，Freenet 若不能提供强匿名性，就相对现有互联网缺少核心差异化价值；另有评论澄清同名项目的谱系，称早期 Java 版已更名为 Hyphanet，新版为 Rust 重写。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1.0 | Freenet</a></li>
<li><a href="https://freenet.org/build/manual/tutorial/">Building Decentralized Apps on Freenet | Freenet</a></li>
<li><a href="https://freenet.org/about/history/">Freenet&#x27;s History | Freenet</a></li>

</ul>
</details>

**标签**: `#decentralized-web`, `#peer-to-peer`, `#rust`, `#webassembly`, `#privacy`

---