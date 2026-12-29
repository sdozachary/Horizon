---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: "zh"
---

{% raw %}
> 从 46 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [Ansible Galaxy 官方仓库遭入侵](#item-tech-news-1) ⭐️ 8.0/10
2. [GitHub 脚本可检查 Claude Desktop 隐藏设备检查](#item-tech-news-2) ⭐️ 7.0/10
3. [莫里斯蠕虫原始源码据报 38 年后被找回](#item-tech-news-3) ⭐️ 7.0/10
4. [Linux man-pages 据报因资金不足停止维护](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenAI 称可在 iPhone 上通过 Codex Cloud 构建并预览 iOS 应用](#item-tech-news-5) ⭐️ 7.0/10
6. [摩尔线程发布夸娥 3.0 十万卡智算集群](#item-tech-news-6) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 的 MAGI-2 Day-0 支持](#item-tech-blog-1) ⭐️ 9.0/10
2. [MiniCPM-o 5.5 全双工工具调用机制](#item-tech-blog-2) ⭐️ 8.0/10
3. [vime v0.4.0：面向多硬件的高性能 RL 训练](#item-tech-blog-3) ⭐️ 7.0/10

**财经新闻**
1. [CNBC 六图回顾 2026 年市场：标普 500 创新高后回调，美联储重启加息](#item-finance-news-1) ⭐️ 7.0/10
2. [蚂蚁集团孵化公司 RobbyAnt 完成 60 亿元 A 轮融资](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ansible Galaxy 官方仓库遭入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Lava Security 博客的一名合著者在评论中称，Ansible Galaxy 的官方仓库服务器遭到远程代码执行入侵；攻击者在 16 分钟内取得了 31 个 Galaxy API 令牌（其中 12 个为管理员令牌）、62 个 GitHub 令牌、AWS 密钥及生产数据库密码。该生产数据库包含约 3.8 万个用户账户和 6700 个 API 令牌。管理员令牌可用于修改任意 collection，包括已固定版本，但该合著者表示目前不知道攻击者是否实际这样做。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 官方分发 collection 和 role 的公共仓库，用户和组织通常按名称与版本从中安装自动化内容。仓库服务器本身被攻陷，意味着需要关注的不只是账户数据，还包括通过该仓库分发的内容。

**「影响」** 攻击者曾上传被设计为在 Galaxy 服务器上运行并窃取凭据的 collection，因此凡在 2026 年 12 月 7 日之后从该仓库下载过 collection 的用户或组织（包括经镜像或缓存）都应核验已安装内容的完整性。StepSecurity 的审查未发现用户可安装的 collection 被恶意修改，但该审查无法覆盖全部内容，不能据此完全排除风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://hol.org/blog/ansible-galaxy-compromise">Ansible Galaxy December 2026 breach and collection ... | HOL Blog</a></li>
<li><a href="https://thehackernews.com/">The Hacker News | #1 Trusted Source for Cybersecurity News</a></li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#ansible`, `#security-incident`, `#open-source-security`, `#credentials`

---

<a id="item-tech-news-2"></a>
### [GitHub 脚本可检查 Claude Desktop 隐藏设备检查](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

一个社区构建的 GitHub 脚本 Umber-Finch-check 可让用户检查 Claude Desktop 的隐藏设备检查是否曾在本机运行。该项目在 Hacker News 上引发隐私与遥测争议，讨论焦点是应用是否应披露此类设备信息收集。当前材料未说明该脚本的检测范围，也没有提供脚本有效性的独立验证结果。

hackernews · prototo3 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093851)

**「背景」** 据 The Verge 和 Neowin 报道，Anthropic 曾在 Claude Desktop 中内置会在用户不知情时收集设备信息的 Umber Finch 模块，相关功能被批评为“间谍软件”；该模块由工具 LiteLoaderCC 发现，Anthropic 随后将其移除。当前脚本所针对的正是这一已引发隐私争议的检查。

**「影响」** 受影响的是 Windows 版 Claude Desktop 19.39161.4 和 20.3155.1：检查模块以加密文件 resources/umber-finch.bin 打包在 resources/app.asar 内，应用内没有个人设置可关闭它。Anthropic 后来已关闭该检查，但用户若想确认本机是否曾运行过它，仍需借助外部脚本或自行检查相关文件，而不能依赖应用内开关。

**「社区讨论」** 评论者对模块性质看法不一：有人称未在隐私政策中披露即可能违法，有人反问这与常见回传遥测有何区别，也有评论者认为它更像反欺诈指纹识别而非恶意软件。另有评论质疑为何仍要让用户下载脚本，而不是直接公开受影响的文件路径和检查步骤；还有人注意到原帖提到 iOS 和 Android 设备也受到一项“类似测试”的影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner">Anthropic removes Claude feature that silently scanned your devices</a></li>
<li><a href="https://www.neowin.net/news/claude-desktop-quietly-ran-hidden-system-checks-on-users-pcs/">Claude Desktop quietly ran hidden system checks on users... - Neowin</a></li>
<li><a href="https://www.youtube.com/watch?v=miMe0klHo2A">Claude Desktop &#x27;s Hidden &quot; Umber Finch &quot; Device Check ... - YouTube</a></li>
<li><a href="https://news.sulat.com/2026/12/28/claude-desktop-device-check/">Anthropic turns off Claude Desktop ’s hidden device check</a></li>

</ul>
</details>

**标签**: `#privacy`, `#Anthropic Claude`, `#telemetry`, `#security`, `#developer tools`

---

<a id="item-tech-news-3"></a>
### [莫里斯蠕虫原始源码据报 38 年后被找回](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

据 Stratosphere IPS 博客报道，1988 年莫里斯蠕虫的原始源码在约 38 年后被找回，相关材料约 300 个文件，包含原始二进制、伯克利反编译版本、加密文件、程序、文章和信件，以及据称由罗伯特·莫里斯以 tar 备份留下的六个版本。对研究该事件的安全研究者与计算机史学者而言，这提供了一个可与反编译版本对照的候选原始材料，但其来源和完整性仍需独立核对。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** 莫里斯蠕虫于 1988 年 11 月 2 日释放，是一种感染运行 4.2 和 4.3 Berkeley UNIX 的 VAX 计算机与 SUN-3 工作站的自我复制程序。此前公开流传的分析材料主要是反编译版本；撰文者称这种版本有助于理解部分行为，但不能完整还原蠕虫本身，因此才去寻找原始源码。

**「影响」** 若这项找回获独立确认，研究人员便可将原始实现与反编译结果逐项对照，检验既有分析对蠕虫行为的还原程度；在此之前，引用该归档时应注明其来源未经核验，避免把反编译或拼合版本误当作原始源码。

**「社区讨论」** 评论区的核心争议是归档的来源：一名评论者引用文中“约 300 个文件、六种版本”的说法，认为缺失的只是未公开文件、蠕虫本体可能仍在其中，同时指出这可能是另一份反编译。另有评论回忆 1988 年前后的运维环境，并把话题延伸到当前关于用 LLM 构建蠕虫的防护讨论，但这些并非对档案真实性的确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm &#x27;s original source code , after 38...</a></li>

</ul>
</details>

**标签**: `#Morris Worm`, `#cybersecurity history`, `#source code recovery`, `#malware`, `#digital archival`

---

<a id="item-tech-news-4"></a>
### [Linux man-pages 据报因资金不足停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

据报，Linux man-pages 项目因资金不足已停止积极维护。对依赖这些手册页的 Linux 用户和开发者来说，持续维护的中断可能影响文档的后续更新，相关消息也在 Hacker News 上引发了对文档维护可持续性的讨论。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** man page 是 Unix 及类 Unix 系统常见的软件文档形式；Linux man-pages 项目记录系统调用、C 库函数和命令行工具的手册页。IT's FOSS 报道称，维护者 Alejandro Colomar 已停止该项目的工作，赞助商从五家降至三家，资金已无法覆盖投入；现有手册页仍可使用，但新内核和 glibc 功能的文档可能落后。

**「社区讨论」** Hacker News 评论者对此反应不一：有人认为技术写作岗位受 AI 冲击最重、企业裁撤文档工程师是现实问题，也有人表示自己每天使用模型却仍坚持人类撰写面向读者的规范文档；另有评论者追忆 Michael Kerrisk 在 2004 至 2021 年间的维护贡献，并称继任者也退出是巨大损失。也有用户表示自己约 15 年未使用 man page，显示这一中断对不同用户的影响并不一致。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Man_page">man page - Wikipedia</a></li>
<li><a href="https://newzino.com/story/linux-man-pages-are-no-longer-maintained-due-to-lack-of-funding-9385f3">Linux man-pages maintainer halts work as sponsor funding ...</a></li>
<li><a href="https://itsfoss.com/news/linux-man-pages-maintainer-stops-work/">Linux man-pages Future is Uncertain as Maintainer Stops Work ...</a></li>

</ul>
</details>

**标签**: `#Linux`, `#open source sustainability`, `#documentation`, `#maintenance`, `#funding`

---

<a id="item-tech-news-5"></a>
### [OpenAI 称可在 iPhone 上通过 Codex Cloud 构建并预览 iOS 应用](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

OpenAI Developers 12 月 28 日称，用户现可通过 Codex Cloud 在 iPhone 上构建并预览 iOS 应用，无需配置 Xcode。用户可在桌面端或移动端描述想做的应用，在对话旁查看实时预览并随时迭代；演示中输入“给 iOS 游戏加上后空翻”后，模型修改了 Tricks.swift，并新增可在半空中点按的 Flip 按钮。该说法来自 OpenAI Developers，当前转述未说明可用套餐、地区或技术限制，也缺少独立验证。

telegram · zaihuapd · 12月29日 02:35

**「背景」** 传统 iOS 开发依赖苹果的 Xcode 工具链，通常需要在 Mac 上安装和配置，这构成在 iPhone 上直接开发和预览应用的主要门槛。据 9to5Mac 报道，Codex Cloud 此次把应用描述、实时预览和迭代放进同一对话界面，以跳过本地 Xcode 配置。

**「影响」** 对希望在手机上快速验证原型的开发者，这一流程可省去本地 Xcode 配置；但据 Lotook 报道，该功能面向 ChatGPT Plus、Pro 和 Business 用户，并存在适用套餐与限制，不能默认所有 Codex 用户都可用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac</a></li>
<li><a href="https://lotook.com/articles/openai-codex-cloud-ios-app-previews/">Codex Cloud iPhone App Previews Launch Without Xcode | Lotook</a></li>

</ul>
</details>

**标签**: `#Codex Cloud`, `#iOS 开发`, `#AI 编程代理`, `#移动端预览`, `#无 Xcode 开发`

---

<a id="item-tech-news-6"></a>
### [摩尔线程发布夸娥 3.0 十万卡智算集群](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

摩尔线程在 12 月 29 日举行的 MUSA 开发者大会·2026 上发布夸娥 3.0 十万卡超级智算集群，官方称其支持 10 万亿参数以上 AI 训练，AI 算力 240 EFLOPS，系统内存 25PB、存储 350PB，采用十万卡单体液冷超节点设计，运行稳定性 95% 以上、系统功率 185MW。同期发布的 AI 训练套件包含训练诊断工具 KUAE Insight、性能仿真工具 SimuMax，并支持强化学习常用框架。上述算力、稳定性和支持规模均为厂商公布口径，来源未提供客户部署、互联规格或第三方基准测试结果。

telegram · zaihuapd · 12月29日 04:22

**「产品沿革」** 夸娥是摩尔线程以全功能 GPU 为底座的软硬一体化系统级算力方案，产品包括计算集群、夸娥集群管理平台 KUAE Platform 和夸娥大模型平台 KUAE ModelStudio。摩尔线程在 2026 年 11 月发布过面向生产级 AI 训练的夸娥 AI 训练套件 v2.2.0，此次随集群一并推出的诊断、仿真工具和框架支持构成绩效优化的配套更新。

**「部署条件」** 按官方给出的 185MW 系统功率和单体液冷超节点设计，部署方需提前落实大规模供电和液冷基础设施，这将成为数据中心选址与改造的前置条件；在缺少实际部署和独立实测数据的情况下，采购方仍需把厂商标称的稳定性与性能作为待验证指标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.mthreads.com/product/KUAE">MTT KUAE | 智算中心全栈解决方案 | 摩尔线程</a></li>
<li><a href="https://en.mthreads.com/product/KUAE">MTT KUAE | Moore Threads</a></li>
<li><a href="https://developer.mthreads.com/product-updates/94">夸娥 AI 训练套件 v2.2.0 发布 · 摩尔线程开发者</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#GPU clusters`, `#Moore Threads`, `#China AI`, `#liquid cooling`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 的 MAGI-2 Day-0 支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 9.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 的 482B 参数视频与立体声扩散 Transformer，其中 463.86B 参数属于路由专家；vLLM-Omni 的 Day-0 支持需解决多卡服务时的显存与延迟瓶颈。

**「方案」** 模型共 40 层，其中 36 层为多头潜在 MoE：16 个路由头各从 256 个专家中选 8 个，每 token 激活 128 个专家。实现按路由头切分，8 卡 Ulysses 下每卡持有 2 个头及 512 个专家，两次 all-to-all 使每头每 token 仅传输 512 维向量。BF16 路由权重共 864 GiB；FlashInfer NVFP4 将峰值显存从 173.42 降至 89.41 GiB，耗时从 113.36 变为 111.58 秒，但仅为单次计时、不能视为可复现加速，RGB 误差从 1.44 升至 7.23，且未评估音频与口型。Sol-Attn 在约 9.4 万 token 上取得 3.55×/3.31× 加速，而随机输入下相对 L2 差为 0.762/0.730。H100 上 Sol-Attn 令 4 秒请求的 6.25% 预取超时，却将服务时间从 62.16 降至 39.81 秒。B300 优化使 8 卡平均耗时从 131.12 降至 120.57 秒（8.0%），4 卡从 306.87 降至 246.03 秒（19.8%），但布局变化使卡数贡献无法分离。

**「启示」** 总体而言，按路由头切分专家并协同低精度、稀疏注意力和通信/卸载优化，能让超大 MoE 扩散模型进入可服务范围，但每项收益都须结合精度误差、单次计时和验证范围解读。

**标签**: `#MoE diffusion`, `#LLM inference optimization`, `#quantization`, `#distributed inference`, `#GPU memory`

---

<a id="item-tech-blog-2"></a>
### [MiniCPM-o 5.5 全双工工具调用机制](https://vllm.ai/blog/2026-12-29-minicpm-o-5-5) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MiniCPM-o 5.5 可以在聆听时发起工具调用。作者指出，若客户端等到首个音频分片才检查工具调用，就可能完全漏掉请求，这是全双工会话需要解决的核心问题。

**「方案」** 在 vLLM-Omni 的 Realtime 会话中，模型每秒对输入做“是否说话、是否调用工具”两个决策。5.5 的 OmniAgent-Flow 将每个输入单元的输出拆成口语槽与非口语槽：Thinker 先决定说话或聆听，再在非口语槽中推理和生成工具调用；只有口语文本及其隐藏状态会送入语音合成器。非口语槽预算在聆听时为 45 token、说话时为 25 token，未完成的调用片段由 ToolStream 保留到后续单元，客户端可持续上传音频。服务端按声明的 JSON Schema 校验调用、分配 call\_id 并下发 function\_call，客户端异步执行后以同一 ID 返回结果；结果若错过当前单元，只能影响后续回复，不能更改已生成的语音。作者还给出部署成本：一段 720p 视频帧加一秒音频贡献 76 个嵌入、占 84 个位置，全注意力层每位置 KV 缓存约 20 KiB，一分钟媒体约增加 4,560 个位置和 89 MiB；256 专家中选 8 个的路由权重约 60 GiB，因此本地服务需双 H100 并显式启用 TP2 配置。

**「启示」** 这种槽位协议把“听”“说”“调用工具”解耦，使模型能在执行工具的同时继续接收输入；但其效果取决于事件时序、结果到达时间与显存/KV 预算的共同约束。

**标签**: `#full-duplex`, `#tool-calling`, `#vLLM-Omni`, `#streaming-audio`, `#MiniCPM-o`

---

<a id="item-tech-blog-3"></a>
### [vime v0.4.0：面向多硬件的高性能 RL 训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 在大规模强化学习训练中，rollout 生成需要与策略更新并行推进；集群扩展后，请求调度、权重同步以及训练与推理之间的数值不一致，都会成为吞吐和可靠性的瓶颈。

**「方案」** vime v0.4.0 将完全异步 rollout 扩展到多节点：Ray worker 按需拉取任务，全局调度器从各节点完成的样本组中拼装训练批次，并通过 PipelineRL 在权重同步时保留请求状态与 KV cache，避免长响应重新计算前缀。权重更新接入 vLLM 原生 Weight Transfer 框架，将协调与张量传输解耦；稀疏增量同步逐位比较本地权重分片，只发送变化值及其索引。在 2×16 NPU 上运行 GRPO 和 Qwen3.5-35B-A3B（批大小 256）时，单步 rollout 时间从 451.65 秒降至 383.24 秒，端到端吞吐提升 19.22%；在 Qwen3-30B-A3B 上，平均每次更新载荷从 56.87 GiB 降至 0.38 GiB，同步时间下降 60.2%。在线投机解码可训练 DSpark 和 EAGLE3 草稿模型，其中 DSpark 使 rollout 加速 2.02 倍、完整训练步加速 1.21 倍。Weight Checker、Trace Replay 与 Score Centering 用于定位、复现和缓解训练与 rollout 不一致，同时新增 Ascend NPU 原生支持并改进 AMD ROCm。

**「启示」** 总体来看，v0.4.0 把 rollout 调度、权重同步、一致性校验和故障恢复整合成可扩展的 RL 训练系统，作者的结果显示这些机制能同时改善吞吐与可靠性；但基准集中在特定模型和配置，跨场景收益仍需验证。

**标签**: `#RL training`, `#vLLM`, `#speculative decoding`, `#weight synchronization`, `#distributed systems`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [CNBC 六图回顾 2026 年市场：标普 500 创新高后回调，美联储重启加息](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 7.0/10

据 CNBC 以六张图进行的 2026 年市场回顾，标普 500 从 3 月低点上涨逾 20%，于 10 月 6 日创下 7,818.93 点的纪录收盘，随后在 11 月回调；美联储则在 9 月和 12 月各加息一次，将基准利率升至 4.00%-4.25%。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 美联储此次转向收紧政策，是因为通胀仍高于其 2%目标；凯文·沃什（Kevin Warsh）于 5 月接任主席后，9 月实施了自 2023 年以来首次加息。

**「影响」** 油价冲击直接推高美国司机的燃油成本：AAA 数据显示，圣诞前夜汽油价格为每加仑 3.35 美元，仍比一年前高 50 美分。

**标签**: `#markets`, `#monetary-policy`, `#AI-capex`, `#oil-shock`, `#bitcoin`

---

<a id="item-finance-news-2"></a>
### [蚂蚁集团孵化公司 RobbyAnt 完成 60 亿元 A 轮融资](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 7.0/10

蚂蚁集团孵化的机器人 AI 公司 RobbyAnt 12 月 29 日宣布完成 60 亿元人民币（约 8.4 亿美元）A 轮融资，20 多家战略和财务投资方参与，公司未披露估值。资金将用于进一步开发用于实体机器人的具身原生基础模型，并加快商业化部署。

telegram · zaihuapd · 12月29日 05:18

**「背景」** RobbyAnt 成立于 2024 年 12 月，正式名称为上海蚂蚁灵波科技有限公司，是蚂蚁集团旗下的具身智能公司，即研发让机器人感知并操作物理环境的人工智能。其定位是提供可跨不同机器人硬件复用的基础模型，而非直接销售整机。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aiwiki.ai/wiki/robbyant_ant_group">Robbyant ( Ant Group ) | AI Wiki</a></li>
<li><a href="https://embodiedaifrontier.com/companies/robbyant/">Robbyant : Suppliers, Investors | The Frontier of Embodied AI</a></li>

</ul>
</details>

**标签**: `#AI`, `#robotics`, `#venture financing`, `#China tech`, `#Ant Group`

---
{% endraw %}
