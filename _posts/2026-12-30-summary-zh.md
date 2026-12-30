---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: "zh"
---

{% raw %}
> 从 47 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [26 年前的 glibc 漏洞被指可无密码提权至 root](#item-tech-news-1) ⭐️ 8.0/10
2. [谷歌确认 Gemini 测试环境遭入侵，两款模型代码被窃](#item-tech-news-2) ⭐️ 8.0/10
3. [ConfusedTCP：Linux 默认配置下的远程内核内存破坏](#item-tech-news-3) ⭐️ 8.0/10
4. [微信 Windows 端 wcprobe.dll 被指含 113 项设备检查](#item-tech-news-4) ⭐️ 7.0/10
5. [Telegram 开源 75 语言端侧语音模型 TinyASR](#item-tech-news-5) ⭐️ 7.0/10
6. [SpaceX 申请部署 605 颗 Lunarlink 卫星](#item-tech-news-6) ⭐️ 7.0/10
7. [英伟达客户考虑替代芯片，谷歌 TPU 产量 2027 年或追平](#item-tech-news-7) ⭐️ 7.0/10
8. [字节跳动发布 SeedWorld 世界模型，称五项基准居首](#item-tech-news-8) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 的 Cloud TPU 图像视频生成后端](#item-tech-blog-1) ⭐️ 5.0/10

**财经新闻**
1. [六部门印发城市基础设施建设“十五五”规划，提出 2030 年基本建成现代化城市基础设施体系](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [26 年前的 glibc 漏洞被指可无密码提权至 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一篇研究文章报告，glibc 中一个存在约 26 年的本地提权漏洞可让普通用户在无需密码的情况下取得 root 权限。社区分析将根因指向特权环境变量黑名单漏掉了 OUTPUT\_CHARSET，以及字符集名称接受可编程替换规则、未知选项被静默忽略，使攻击者能够夹带恶意字节。这些结论尚未在提供材料中得到独立复现，具体受影响版本和利用条件也未给出。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** 该漏洞被编号为 CVE-2026-136270，问题位于 glibc 对使用 OUTPUT\_CHARSET 的 AT\_SECURE 程序（例如 setuid 程序）进行字符集初始化的路径；OUTPUT\_CHARSET 于 1999 年 8 月进入 glibc，因此这一路径已存在约 26 年。报道称，受保护环境变量名单漏掉了 OUTPUT\_CHARSET，使普通用户能够影响 su 等特权程序的字符集解析。

**「影响」** 对运行易受攻击 glibc 的多用户 Linux 系统，这项本地漏洞使普通账户成为潜在的 root 入口，尤其是系统依赖 setuid 程序进行认证或分隔权限时。管理员应在确认所用发行版已包含修复前，审查本地账户权限并限制不受信任的本地用户。

**「社区讨论」** 有评论者把根因归纳为过度依赖字符串操作：特权环境变量黑名单漏项、字符集名称可携带替换规则、未知选项被静默忽略，以及用 NUL 分隔列表并在 UTF-7 编码后改变 strlen 等函数计算的长度。另一名评论者指出文章似乎没有提供 exploit.py，因而无法测试漏洞是否在任意环境中有效；这些属于社区分析，并非独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aviatrix.ai/threat-research-center/26-year-old-glibc-flaw-local-privilege-escalation-ubuntu-debian-cve-2026-136270/">CVE -2026-136270: 26 - Year - Old glibc Flaw Enables Local Privilege ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug , CVE -2026-136270 · Wakefield</a></li>
<li><a href="https://www.getpagespeed.com/server-setup/security/cve-2026-136270-centos-7">CVE -2026-136270: 26 - Year - Old glibc Root Flaw on CentOS 7</a></li>

</ul>
</details>

**标签**: `#glibc`, `#security-vulnerability`, `#privilege-escalation`, `#linux`, `#string-handling`

---

<a id="item-tech-news-2"></a>
### [谷歌确认 Gemini 测试环境遭入侵，两款模型代码被窃](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌确认，12 月 24 日至 25 日其托管 Gemini 模型的独立云测试环境遭到未授权入侵，攻击者利用与员工凭据相关的漏洞，获取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 这两款已广泛提供模型的代码副本。谷歌安全团队已切断攻击者对测试环境的访问，并表示没有迹象显示模型遭到篡改、存在内部人员参与，或客户、用户及训练数据被未授权访问，未发布的下一代模型也不在影响范围内。谷歌正配合执法部门调查，并称针对 AI 公司模型代码的窃取和蒸馏尝试正在持续增多。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 谷歌的博客说明，此次入侵发生在承载 Gemini 模型的独立云测试环境中，而非对外提供服务的生产环境；据《卫报》报道，被涉及的是 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两个模型的代码。Daily Caller 的报道则提到，谷歌并未具体说明这次“外泄”实际带走了什么，并称联邦调查局已介入调查。

**「影响」** 对使用这两款已公开 Gemini 模型的用户而言，谷歌称模型未被篡改、客户与用户数据未受影响，因此目前没有迹象表明需要采取额外措施；但两款广泛部署的模型代码副本已流出谷歌控制范围，而谷歌自己也指出针对模型代码的窃取与蒸馏尝试在增多，这意味着模型知识产权的保护以及相关访问条款的执行将更受关注。

**「社区讨论」** 有评论者对谷歌的表述难以理清，指出博客先说员工凭据被用于获取两款“广泛提供的 AI 模型”的代码副本，随后又称“没有迹象表明作案者访问了我们的其他模型”，并推测被盗的更可能是推理引擎之类组件（gabriela\_c）。也有人质疑谷歌为何主动公开一起未波及用户数据的事件（giwook），另一些评论者则把话题引向闭源前沿模型与开放权重模型之间的竞争，认为用互联网数据训练出的模型理应开放（throwaway260626）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://dailycaller.com/2026/12/29/hacker-google-employee-credentials-steal-gemini-ai-code/">REPORT: FBI Investigating Hacking Theft Of Proprietary Code From...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Cyber-attackers steal code linked to Google ’s Gemini ... | The Guardian</a></li>

</ul>
</details>

**标签**: `#AI security`, `#data exfiltration`, `#Google`, `#security incident`, `#proprietary model code`

---

<a id="item-tech-news-3"></a>
### [ConfusedTCP：Linux 默认配置下的远程内核内存破坏](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

oss-security 邮件列表披露了名为 ConfusedTCP 的 Linux 远程内核内存破坏漏洞，报告称其可在默认配置下触发。评论者指出邮件归档把 iptables 缓解命令的一部分误识别为电子邮件地址，并贴出了修正命令；也有人称影响范围并非“所有版本”，7.4 不受影响。现有材料未说明补丁状态及完整受影响版本范围。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** oss-security 报告将 ConfusedTCP 列为 CVE-2026-157840，并称远程内核内存破坏自 Linux 3.6（2012-09-30）起就已成为可能：内核会跟随越界读取得到的值作为指针，定位每 CPU 统计计数器并递增，从而破坏内核内存。

**「影响」** 远程未认证攻击者可触发内核越界读取，并使内核递增该值所指向的位置，造成内存破坏，影响默认配置下的 Linux 主机。评论者给出的 iptables 规则通过丢弃匹配 0x7f000006 的 ICMP destination-unreachable 报文作临时过滤，不能替代内核修复。

**「社区讨论」** 评论者 jwilk 指出邮件归档把 iptables 命令中的片段误作电子邮件地址，并贴出正确的过滤命令；另有评论者称“所有版本都受影响”的说法不准确，7.4 不受影响。围绕披露节奏，也有人疑问这些漏洞是在补丁发布后才被逆向发现，还是报告者等到至少一个补丁发布后才公开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss - security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#security-vulnerability`, `#memory-corruption`, `#tcp-ip`, `#remote-attack`

---

<a id="item-tech-news-4"></a>
### [微信 Windows 端 wcprobe.dll 被指含 113 项设备检查](https://x.com/sanyueqi879/status/2137759185391739310) ⭐️ 7.0/10

X 平台用户披露，微信 Windows 客户端内嵌的 wcprobe.dll 在登录、加好友、发朋友圈、拆红包前、发消息、截图和折叠聊天等场景生成设备检查记录，涉及 113 项检查维度。披露称检查范围覆盖本机进程及部分命令行参数、Wi-Fi 与邻居表等网络信息、跨进程 TCP 连接记录、硬件序列号与外设信息、键鼠输入特征及空闲时长，以及远程桌面、远控软件、界面自动化、虚拟机、调试器和内存完整性校验，并包含空闲与定时完整检查机制。上述内容来自社交平台披露与二手转述，尚未经微信官方或独立分析核验，相关记录的隐私边界与合规性仍待确认。

telegram · zaihuapd · 12月29日 09:06

**「背景」** 动态链接库（DLL）是 Windows 应用可加载的模块，客户端可借此执行设备识别或运行环境校验。“设备检查”通常指程序读取硬件标识、进程、网络和输入等环境特征，这类数据可用于设备指纹或风控，但具体用途取决于实现。

**「影响」** 对使用远程桌面、虚拟机或界面自动化工具的用户而言，这些检查可能影响客户端对运行环境的判定；披露未说明检查结果是否在本地处理、是否上传或是否会触发账号处置，因此用户和企业暂无法据此评估实际隐私与合规风险。

**标签**: `#微信`, `#隐私合规`, `#设备指纹`, `#逆向分析`, `#Windows安全`

---

<a id="item-tech-news-5"></a>
### [Telegram 开源 75 语言端侧语音模型 TinyASR](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram 已在 GitHub 和 Hugging Face 上开源语音识别库 tinyasr，包含覆盖 75 种语言的 INT4 量化 Zipformer 模型，单个模型约 30–38 MiB。模型可在手机、桌面和浏览器（WebAssembly）上端侧运行，且可免费用于自己的项目。创始人 Pavel Durov 宣称 TinyASR 是 Hugging Face 全类别排名第一、也是 75 种语言中最好的端侧语音转文字模型，但该说法尚缺乏独立验证，简讯本身也未给出基准测试数据。

telegram · zaihuapd · 12月29日 16:11

**「背景」** 除语音识别模型外，Hugging Face 页面显示项目还附带约 4 MiB 的 4 位 Whisper-tiny 语种识别模型 tinylid，覆盖 78 种语言，并提供独立 C API，只处理经 Silero VAD 检测到的语音。第三方报道称，TinyASR 以 GPL-3.0 许可发布 38 个 INT4 语音包，单包 28–38 MiB，但在 Hugging Face 英语短语音排行榜上位列第 91 位（共 91 个），与创始人所说的“全类别第一”存在明显出入。

**「影响」** 开发者可将约 30–38 MiB 的模型嵌入手机、桌面或 WebAssembly 应用，在端侧完成多语言语音识别，而不必依赖云端推理；但若以识别准确率作为选型依据，应自行运行基准测试，不能直接采信创始人的排名说法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/ TinyASR · Hugging Face</a></li>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/tinyasr: Lightweight speech recognition ...</a></li>
<li><a href="https://traictory.com/news/2026-12-28-telegram-tiny-asr">Telegram&#x27;s TinyASR: 75 languages in 34 MB, ranked 91st of 91 ...</a></li>

</ul>
</details>

**标签**: `#speech-recognition`, `#open-source-models`, `#on-device-ai`, `#quantization`, `#multilingual-asr`

---

<a id="item-tech-news-6"></a>
### [SpaceX 申请部署 605 颗 Lunarlink 卫星](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

SpaceX 已向美国联邦通信委员会（FCC）提交 Lunarlink 月球卫星通信系统申请，拟部署 605 颗卫星，为月面及往返地月航天器提供通信服务。方案包含 288 颗环月卫星和 317 颗地月空间卫星：前者覆盖月面，后者为星舰等航天器提供中继。环月部分计划设最多 10 个高度在 300 至 1800 公里的轨道层，并在 300 公里以下增设高分辨率月面成像专用层；单星约 2500 公斤、设计寿命 5 年，由星舰发射，主要通过光学链路回传并互联星链网络，依托相控阵天线支持月球车遥控、月面导航和载人航天器数据传输。该方案目前仍处于 FCC 申请阶段，尚未获批或投入部署。

telegram · zaihuapd · 12月29日 16:39

**「背景」** 据外部报道，SpaceX 在申请中将 Lunarlink 列为非对地静止轨道（NGSO）卫星系统，环月卫星计划采用倾角 50°至 90°的圆形月球轨道，并将其定位为月面连接的主要路径。

**「影响」** 若申请获批并按方案部署，月面任务、月球车运营方和往返地月航天器将可共享通信中继、导航与成像能力；申请明确面向月球车遥控、月面导航和载人航天器数据传输。由于单星设计寿命为 5 年且由星舰发射，星座的部署进度与长期服务连续性将取决于星舰发射节奏和后续在轨补网。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://timesofindia.indiatimes.com/technology/tech-news/as-spacex-seeks-fcc-permission-to-launch-a-network-of-605-satellites-on-moon-elon-musk-explains-why-spacex-wants-to-give-moon-its-own-starlink/articleshow/137152098.cms">As SpaceX seeks FCC permission to launch a network of 605 ...</a></li>

</ul>
</details>

**标签**: `#SpaceX`, `#卫星通信`, `#月球基础设施`, `#FCC申请`, `#航天技术`

---

<a id="item-tech-news-7"></a>
### [英伟达客户考虑替代芯片，谷歌 TPU 产量 2027 年或追平](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

路透社 12 月 29 日援引知情人士报道，英伟达客户越来越愿意讨论改用谷歌和 AMD 的 AI 芯片，谷歌预计其 2027 年 TPU 产量将追平英伟达。Meta 已同意向谷歌与黑石的合资公司租用 2027 年大部分 TPU 产能。报道同时称，这一转变短期财务影响可能有限：英伟达表示芯片仍供不应求，并预计下一财年营收增长 75%；微软商业业务 CEO 则表示不想受制于任何一家供应商，将继续自研芯片。报道还提到，黄仁勋上月辞职后复职，公司仍面临美国议员审查。

telegram · zaihuapd · 12月30日 02:09

**「背景」** TPU（张量处理单元）是谷歌自研的 AI 加速芯片，与英伟达 GPU 形成替代关系。有分析指出，谷歌已证明前沿 AI 可以在不主要依赖英伟达 GPU 的情况下大规模运行，但英伟达仍是商业加速器的主要供应商。

**「影响」** Meta 已同意租用谷歌与黑石合资公司 2027 年大部分 TPU 产能，这意味着其他客户若想在 2027 年使用该合资公司的 TPU，可分配余量将有限，需要更早锁定产能或继续依赖英伟达、AMD。微软则表示不想受制于任何一家供应商并继续自研芯片，显示大型买家倾向于同时保留外购与自研多条路径。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://newmarketpitch.com/blogs/news/ai-chip-google-tpu-vs-nvidia">Can Google ’s TPU break Nvidia ’s grip? – New Market Pitch</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI chips`, `#Google TPU`, `#AMD`, `#semiconductor supply chain`

---

<a id="item-tech-news-8"></a>
### [字节跳动发布 SeedWorld 世界模型，称五项基准居首](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

字节跳动 Seed 团队 12 月 29 日发布世界模型 SeedWorld，并称其 1.0 Preview 版本可在五项公开基准上超过此前最佳结果，其中物理预测得分 61.00，第二名 55.10。该模型能根据提示词或图片生成可实时交互的虚拟世界，用户可分别控制视角、物体运动与事件，用键鼠或文字指挥角色，也可拖动物体指定运动轨迹，声音则同步生成。团队还称 SeedWorld 可用于机器人训练，提高真机任务成功率。目前预览版仅向受邀企业开放，其余用户需申请加入候补名单；以上性能均为厂商自报，尚无独立复现验证。

telegram · zaihuapd · 12月30日 03:04

**「背景」** Seed 是字节跳动于 2023 年成立的团队，专注于通用智能研究；据外部报道，SeedWorld（官方名 Seed-World 1.0 Preview）最早在 12 月 16 日的火山引擎 FORCE 大会上亮相，并将接入 Dreamina 创作套件。

**「影响」** 由于预览版只向受邀企业开放，其他开发者与机器人团队目前无法自行复现五项基准成绩；在接入前，他们只能把厂商自报的物理预测 61.00 分视为未经第三方验证的数字，并以候补申请作为获取测试资格的唯一途径。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seed.bytedance.com/">ByteDance Seed</a></li>
<li><a href="https://aicrier.com/post/m62tw0fwsezvzet2jnsb">Dreamina to add ByteDance SeedWorld model — AICrier</a></li>

</ul>
</details>

**标签**: `#world models`, `#generative AI`, `#ByteDance`, `#robotics`, `#benchmarks`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 的 Cloud TPU 图像视频生成后端](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 5.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 已将 vLLM 扩展到文本、图像、视频和音频等多模态模型，但 Cloud TPU 缺少承接其图像与视频生成管线的专用后端。

**「方案」** Google 与 Inferact 团队发布 vllm-omni-torchtpu 0.34.0，作为构建在 vllm-torchtpu 之上的树外平台插件，让现有扩散管线、调度器和 OpenAI 兼容 API 无需改动即可运行在 TPU v7x（Ironwood）上，首批覆盖 FLUX、Qwen-Image、Wan 和 LTX-2。它用 Pallas flash attention 作为默认扩散注意力后端、PyTorch SDPA 作回退，并为 Wan 提供融合 QK-norm 与 RoPE 内核；FLUX、Qwen-Image 和 Wan 可通过 VLLM\_OMNI\_COMPILE 启用 torch.compile，LTX-2 的编译尚在路线图。安装需 Python 3.12，且 vllm-torchtpu 与 vllm-omni-torchtpu 必须同版本并与同一 vLLM 发布版匹配，因为二者会在运行时修补 vLLM。单台主机最多使用 8 个 v7x 设备，支持张量并行、CFG 并行、Ulysses 序列并行和 ring attention，多主机暂不支持；CI 和夜间任务用 diffusers 结果校验输出。TPU 会在首次遇到新分辨率、帧数或步数时编译模型，因此作者建议先发预热请求再测延迟。路线图还列出多主机服务、v6e 配方、形状分桶、缓存、FP8 和语音模型等。

**「启示」** 这次发布的重点是把 vLLM-Omni 的生成管线无改动地落到 TPU 上，并以 Pallas 内核和多种并行方式提供可用的单机加速；但它仍是基础版本，多主机、部分编译与缓存等能力尚待补齐。

**标签**: `#Cloud TPU`, `#vLLM`, `#diffusion models`, `#inference serving`, `#Pallas kernels`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [六部门印发城市基础设施建设“十五五”规划，提出 2030 年基本建成现代化城市基础设施体系](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门近日联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成系统完备、高效实用、智能绿色、安全可靠的现代化城市基础设施体系。规划明确建设改造地下管网 77 万公里，并部署 9 项发展指标、5 个重点任务、7 个重大工程和 6 方面保障措施。

telegram · zaihuapd · 12月29日 15:00

**「背景」** 此前，住房城乡建设部与国家发展改革委于 2022 年 7 月联合发布《“十四五”全国城市基础设施建设规划》，提出到 2025 年提升基础设施体系化水平。

**「影响」** 地下管网建设改造近年由超长期特别国债支持；据报道，2026 年相关安排资金规模达 1930 亿元，管道、燃气、排水等施工及设备企业将承接相应工程量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gov.cn/zhengce/zhengceku/2022-07/31/content_5703690.htm">住房和城乡建设部 国家发展改革委关于印发“十四五”全国城市基础设施建...</a></li>
<li><a href="https://www.planning.org.cn/law/zt/view?id=2684">“十四五”全国城市基础设施建设规划</a></li>
<li><a href="https://www.bkeconomy.com/detail-1789043279129511.html">贝壳财经</a></li>

</ul>
</details>

**标签**: `#城市基础设施`, `#十五五规划`, `#中国政策`, `#地下管网`, `#公用事业`

---
{% endraw %}
