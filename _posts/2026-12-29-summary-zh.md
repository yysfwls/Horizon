---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 36 条内容中筛选出 8 条重要资讯。

---

**AI**
1. [中国《人工智能法（草案）》提请全国人大常委会初次审议](#item-ai-news-1) ⭐️ 9.0/10
2. [vLLM-Omni 为 482B 参数的 MAGI-2 提供 Day-0 支持](#item-ai-news-2) ⭐️ 7.0/10
3. [vime v0.4.0 发布：扩展多节点异步 RL 训练与硬件支持](#item-ai-news-3) ⭐️ 7.0/10
4. [国办印发全民科学素质行动规划纲要实施方案：2030 年公民科学素质比例达 22%，中小学加强 AI 教育](#item-ai-news-4) ⭐️ 7.0/10

**Web 开发**
1. [Claymation：基于 Three.js 的浏览器黏土定格动画项目](#item-web-development-1) ⭐️ 6.0/10

**开源 / 开发工具**
1. [OpenSSH 10.7：密集的安全修复与对后量子密码的初步回应](#item-devtools-news-1) ⭐️ 9.0/10
2. [Ansible 官方 Galaxy 仓库遭重大入侵](#item-devtools-news-2) ⭐️ 9.0/10
3. [Linux man-pages 项目因资金短缺停止维护](#item-devtools-news-3) ⭐️ 9.0/10

---

## AI

<a id="item-ai-news-1"></a>
### [中国《人工智能法（草案）》提请全国人大常委会初次审议](https://aihot.news/daily/2026-12-29) ⭐️ 9.0/10

据 AIHOT 日报援引新华网报道，《中华人民共和国人工智能法（草案）》于 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议。草案共 6 章 81 条，定位为我国人工智能领域的基础性、综合性立法，内容涵盖发展、治理与国际合作。草案要求建立人工智能协调机制、分级分类治理机制和动态适应的监管体系，构建覆盖全生命周期的安全风险防治体系，并对未履行安全义务导致安全风险或严重后果的行为设定法律责任，同时为各行业应用预留制度空间。目前法案仍处于初次审议阶段，条文与后续修改尚待公开。

rss · AIHOT 日报 · 12月29日 00:00

**「背景」** 这部草案被称为中国人工智能领域的基础性、综合性立法。据新华社报道，该法立足人工智能发展形势、国内治理需求和全球治理能力建设，阐释自主创新、应用牵引、生态协同、开放共赢的思路。在此之前，浙江大学于 2026 年 9 月 24 日发布《人工智能法专家建议稿》，共八章九十九条，由初稿 174 条经多轮修订凝练而成，并提出对高影响人工智能系统配套损害（责任）等制度设想。

**「影响」** 若草案按现有框架推进，开发者与企业提供人工智能模型或服务时，需依据自身所处的分级分类类别承担全生命周期安全义务，并在未履行义务引发风险时承担责任；不过，具体分类标准、配套规则和生效时间，仍需等待正式文本及后续审议结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261228A07VOY00">我国人工智能法草案提请初次审议：共6章81条_腾讯新闻</a></li>
<li><a href="http://www3.xinhuanet.com/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html">人大常委会丨人工智能法草案提请全国人大常委会会议初次审议-新华网</a></li>

</ul>
</details>

**标签**: `#China AI policy`, `#AI regulation`, `#AI governance`, `#AI safety`, `#legislation`

---

<a id="item-ai-news-2"></a>
### [vLLM-Omni 为 482B 参数的 MAGI-2 提供 Day-0 支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 7.0/10

vLLM-Omni 团队宣布为 Sand.ai 的 MAGI-2 提供 Day-0 支持；该模型是 482B 参数的扩散 Transformer，可联合生成视频和立体声音频。团队在 8 张 B300 上以相同十秒咖啡馆提示词比较路由专家配置：将 FlashInfer 路由专家从 BF16 改为 NVFP4 后，最高单卡 PyTorch 峰值分配从 173.42 GiB 降至 89.41 GiB，减少 84.01 GiB（48.4%），生成时间则从 113.36 秒变为 111.58 秒。该测试每种配置仅计时一次，且使用早期 FlashInfer 集成，团队明确表示不能依赖这 1.78 秒的加速；MXFP8 的峰值为 114.73 GiB、生成时间 114.15 秒，NVFP4 相对原生 BF16 的 RGB 平均绝对误差为 7.23，且未评估音频质量或口型同步。

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 于 2026 年 11 月发布的前沿视频生成模型，总参数约 480B、每次前向约 28B 激活，可原生生成最长 30 秒、1080p/25fps 的音视频内容，并支持图像、视频、音频的 omni-reference（单请求最多 20 个媒体项）及精确时间线控制。

**「影响」** NVFP4 路由专家路径在保持注意力、共享专家及其他分支原始精度的同时，释放约 84 GiB 的最高单卡峰值显存，为在八卡 B300 上运行 482B 扩散模型留出更多显存余量；但 RGB 误差上升且音频与口型质量尚未测量，是否采用仍需按具体画质要求验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sand.ai/blog/magi-2/">MAGI-2: A 480B Frontier Video Generation Model - sand.ai</a></li>

</ul>
</details>

**标签**: `#vLLM-Omni`, `#MAGI-2`, `#MoE diffusion`, `#NVFP4`, `#inference infrastructure`

---

<a id="item-ai-news-3"></a>
### [vime v0.4.0 发布：扩展多节点异步 RL 训练与硬件支持](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

vime Contributors 与 vLLM 团队发布 vime v0.4.0，进一步强化与 vLLM 的集成，目标是让强化学习训练更快、更可靠。该版本将全异步 rollout 扩展到多节点，支持 EAGLE3 和 DSpark 草稿模型的在线投机解码，并通过 vLLM 原生 Weight Transfer 框架实现稀疏增量权重同步，同时改进故障容错与恢复；在硬件方面新增原生 Ascend NPU 支持，并继续改进 AMD ROCm。发布方给出的基准结果显示：在 Qwen3.5-35B-A3B 的多节点 GRPO 测试中，分布式全异步 rollout 使每步 rollout 时间下降 15.15%、端到端吞吐提升 19.22%；在 Qwen3-30B-A3B 上，使用 DSpark 使 rollout 提速 2.02 倍、完整训练步骤提速 1.21 倍；稀疏 NCCL 将每次更新的平均传输载荷从 56.87 GiB 降至 0.38 GiB，并将同步时间从 31.63 秒降至 12.58 秒。发布内容同时指出，稀疏同步目前使用未打包传输，将多次稀疏更新打包可能进一步降低通信开销和同步时间。

rss · vLLM Blog · 12月29日 00:00

**「背景」** vime 是 vLLM 团队参与开发的 RL 训练框架，v0.4.0 是在其首次发布后的新一轮版本。在异步 RL 训练中，生成（rollout）与训练并行重叠，推理引擎需要持续追上最新的策略权重，同时单 worker 在大规模推理集群下容易成为请求调度与结果处理的瓶颈。此前 vime 已支持基于 vLLM 的完全异步 rollout，本版本在此基础上将调度扩展到多节点，并引入在线投机解码与稀疏权重同步。

**「影响」** 对于采用 disaggregated 部署的强化学习训练团队，稀疏增量同步只向 rollout 引擎发送发生变化的权重及其索引，并且无需重启引擎即可应用新策略权重，因而有望显著降低策略更新后的权重同步瓶颈。

**标签**: `#RL training`, `#vLLM`, `#speculative decoding`, `#software release`, `#hardware acceleration`

---

<a id="item-ai-news-4"></a>
### [国办印发全民科学素质行动规划纲要实施方案：2030 年公民科学素质比例达 22%，中小学加强 AI 教育](https://www.gov.cn/zhengce/content/202612/content_7089830.htm) ⭐️ 7.0/10

12 月 28 日，国务院办公厅印发《全民科学素质行动规划纲要实施方案》，当天在中国政府网公开。方案提出，到 2030 年我国公民具备科学素质的比例达到 22%，各地区、各人群科学素质发展不均衡的状况进一步改善。方案部署 6 项提升行动，其中包括加强中小学人工智能教育、开好信息科技课程，以及在高等教育阶段开好人工智能等前沿科技通识课程；同时配套 5 项重点工程，包括科普数智化建设等。方案未公布具体的实施步骤与配套措施。

telegram · zaihuapd · 12月28日 11:23

**「背景」** “公民具备科学素质的比例”通常指科学素质抽样调查中达到科学素质标准的公民占比，是衡量公众科学素养水平的常用指标。国务院办公厅此前通过全民科学素质行动相关规划设定阶段性目标，本次《实施方案》则进一步把目标落实到重点人群提升行动和重点工程中。

**「影响」** 这意味着人工智能相关内容将进入中小学信息科技课程和高校通识课程体系，随着各地推进落实，相关课程资源、教师培训与教学工具的需求将随之增加。

**标签**: `#AI education`, `#China policy`, `#K-12 curriculum`, `#science literacy`, `#edtech`

---

## Web 开发

<a id="item-web-development-1"></a>
### [Claymation：基于 Three.js 的浏览器黏土定格动画项目](https://github.com/fournarin/claymation) ⭐️ 6.0/10

Claymation 是一个开源项目，使用 Three.js 在浏览器中制作黏土定格动画风格的动画。项目以易上手的界面和渲染实现为特色，属于 WebGL 创意编程方向。由于未提供仓库正文，具体实现细节、API 用法和版本兼容性无法从现有材料中确认。

hackernews · \_doctor\_love · 12月28日 16:52 · [社区讨论](https://news.ycombinator.com/item?id=51090336)

**「背景」** 定格黏土动画通常需要逐帧拍摄实体黏土模型，再按固定帧率回放以形成运动错觉。fournarin/claymation 将这一创作方式搬到浏览器端，以 three.js 为基础提供黏土风格的定格动画工具包，并提供面向编码代理的 skill，让代理生成相关场景、循环动画、网页和游戏。

**「影响」** 对于要在浏览器中实现定格动画的开发者，该项目可作为 Three.js/WebGL 渲染流程与交互界面的参考；但现有信息未展示大型平台变更或深度可复用架构，实际采用前需评估 WebGL 兼容性与集成成本。

**「社区讨论」** 有评论称绘图交互体验“非常令人愉悦”，并提到儿童用户在使用后转而玩起真实黏土；也有用户认为成品更像具有黏土风格的定格动画，画面过于完美，缺少人工逐帧制作时材质变化带来的不完美感。另有开发者指出 recipe.js 中表面标记调用 pair\(p\[2\], 0\)，在以 24 位成对坐标存储的格式中每个样本浪费 12 位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/fournarin/claymation">GitHub - fournarin/claymation: Draw something and it comes ...</a></li>
<li><a href="https://github.com/fournarin/claymation/tree/main">GitHub - fournarin/claymation: An agent skill that makes stop ...</a></li>

</ul>
</details>

**标签**: `#three.js`, `#webgl`, `#3d-graphics`, `#animation`, `#creative-coding`

---

## 开源 / 开发工具

<a id="item-devtools-news-1"></a>
### [OpenSSH 10.7：密集的安全修复与对后量子密码的初步回应](https://www.openssh.org/releasenotes.html) ⭐️ 9.0/10

OpenSSH 10.7 是一个以安全与密码学为重点的版本。根据社区评论引用的发布说明，该版本包含“空前数量”的缺陷修复，其中部分具有安全影响；在 10.6 与 10.7 之间的 2.5 个月里，提交的变更数量超过了整个 2025 年。发布说明还称，这是 OpenSSH 项目对古典密码学不确定性上升的初步回应，尤其涉及有限域密码学和 256 位素数域上的椭圆曲线密码学。由于所给来源没有提供发布说明全文，具体修复条目与密码学变更范围无法在此核实。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 10.7 是项目针对经典密码学——尤其是有限域密码和 256 位素数域椭圆曲线密码——安全性不确定性日益上升所作出的初步回应。该版本承接 OpenSSH 10.6，并在约两个半月内引入了超过 2025 年全年提交量的改动，其中部分修复具有安全影响。

**「升级影响」** 升级方需要在部署前核对兼容性：外部报道称，10.7 新增了后量子复合签名算法 ssh-mldsa87-p384，并在相关协商中偏好后量子混合算法 \[tool-2-3\]；如果对端仍在运行不支持这些算法的旧版本，就需要提前验证互操作性。压缩方面也有迁移安排：据外部报道，项目计划从服务端默认禁用开始，在未来版本中移除压缩支持 \[tool-2-1\]；另有报道提到，与压缩集成方式相关的若干密码学缺陷无法可靠修复 \[tool-2-2\]。因此，依赖压缩的现有配置应提前评估影响。

**「社区讨论」** 有评论者注意到该版本开始在这一层摆脱压缩，认为这更符合关注点分离，且避免密码学上的隐患；同时也有人追问回归 ECDSA 后的随机数重复使用风险，以及虚拟机启动时 urandom 初始化、是否应使用 virtio-rng 等并不直观的运维要求。另有评论给出 Ubuntu 24.04 LTS 的后量子密码学 PPA（其中 openssh-pq 包当前为 10.6p2）作为相关预览，并有人希望存在一个剥离向后兼容、只保留现代密码与认证协议的精简 OpenSSH 实现。

<details><summary>参考链接</summary>
<ul>
<li>OpenSSH 10.7 ships unprecedented bug fixes and post-quantum defaults | LavX News</li>
<li>OpenSSH 10.7 released</li>
<li>OpenSSH 10.7: What to Check Before You Upgrade</li>

</ul>
</details>

**标签**: `#OpenSSH`, `#security`, `#cryptography`, `#post-quantum`, `#release`

---

<a id="item-devtools-news-2"></a>
### [Ansible 官方 Galaxy 仓库遭重大入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 9.0/10

据 Lava Security 博客（经 Hacker News 收录），Ansible 官方 Galaxy 仓库发生重大安全入侵，可能影响集合完整性、镜像同步和依赖校验。当前条目未提供文章正文，因此入侵范围、受影响集合或修复状态都无法从现有材料确认。讨论主要聚焦组织应如何核查已下载的集合与角色，以及包仓库为何成为高价值的供应链攻击目标。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 集合与角色分发、安装的重要入口，其仓库完整性直接关系到下游依赖和镜像的安全。Ansible 社区团队于 12 月 28 日公开确认 Galaxy 遭受安全事件，并称调查期间站点将保持离线；另有讨论指出，攻击发生于 12 月 7 日，此后下载的集合都应进行完整性检查。

**「实际影响」** 根据 Lava 的通报，自 12 月 7 日攻击发生以来通过直连、镜像或缓存下载过 Ansible Galaxy collection 的组织，都需要对已获取的包逐一做完整性校验，而不是只关注后续新安装。这意味着使用镜像和 CI 缓存的团队也会被卷入排查范围，并需要据此重新评估依赖校验流程。

**「社区讨论」** 有评论者引用公告提醒，自 12 月 7 日攻击发生以来通过 Galaxy、镜像或缓存下载集合的组织应核验完整性，并给出了检查已安装集合、角色、版本、路径和来源的方法，同时在 Ansible 论坛交叉发布说明。另有评论认为包管理器仓库当前风险最高，并建议尽量缩减自托管服务的暴露面、改用 VPN 访问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://news.ycombinator.com/item?id=51079983">Ansible Galaxy down over 24 hours, no ETA for recovery | Hacker News</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>

</ul>
</details>

**标签**: `#ansible`, `#supply-chain-security`, `#package-registry`, `#security-incident`, `#devops`

---

<a id="item-devtools-news-3"></a>
### [Linux man-pages 项目因资金短缺停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 9.0/10

根据公告，Linux man-pages 项目因资金短缺已停止维护，Linux 开发者和系统管理员常用的手册页将失去上游持续更新。该项目提供系统调用、库函数和配置文件等基础参考文档，长期是命令行与开发工作流的重要组成部分。此次变化是维护终止而非新版本发布，对依赖这些手册页的文档连续性构成直接风险。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 项目此前长期由 Michael Kerrisk 在 2004 至 2021 年间维护，之后由 Alejandro Colomar 接手。据 LWN 报道，Colomar 在资助资金枯竭后宣布暂时且无限期停止 Linux man-pages 项目的维护工作。

**「工作流影响」** 对仍把 man 手册作为本地首选参考的开发者和运维人员来说，项目停止维护意味着新接口和行为变更可能无法及时反映到手册中，文档与实现漂移的风险上升。发行版和下游维护者若继续沿用这些页面，需要自行承担更新或补丁工作，或更多转向其他上游文档来源；man7.org 虽提供 HTML 渲染页，但并不能替代持续维护。

**「社区讨论」** 评论中有人回顾，Michael Kerrisk 在 2004 至 2021 年维护该项目，并认为其交接以及继任者退出是“巨大损失”。另一部分讨论集中在文档工程岗位受 AI 冲击，以及用 LLM 生成文档仍需大量人工指导，否则容易出现组织混乱或把缺陷写成特性等问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lwn.net/Articles/1116771/">A pause for man-pages maintenance - lwn.net</a></li>
<li><a href="https://www.startuphub.ai/ai-news/technology/2026/man-pages-dies-of-a-funding-model-not-neglect">Man-pages dies of a funding model, not neglect | StartupHub.ai</a></li>
<li><a href="https://man7.org/linux/man-pages/">Linux man pages online</a></li>

</ul>
</details>

**标签**: `#linux`, `#man-pages`, `#documentation`, `#open-source-maintenance`, `#funding`

---