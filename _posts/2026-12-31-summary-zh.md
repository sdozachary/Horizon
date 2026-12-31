---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: "zh"
---

{% raw %}
> 从 51 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [nv-uefi-unlocker：UEFI 阶段解锁 RTX 40 隐藏核心](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird 发布 Windows alpha 版本](#item-tech-news-2) ⭐️ 8.0/10
3. [美五机构呼吁加速后量子密码迁移，NIST 设定禁用期限](#item-tech-news-3) ⭐️ 8.0/10
4. [Decepticon 红队代理单日新增 2,052 星](#item-tech-news-4) ⭐️ 7.0/10
5. [NIST 密码算法过渡：2028 年底弃用 RSA 与 P-384+](#item-tech-news-5) ⭐️ 7.0/10
6. [转义序列可指纹识别终端模拟器](#item-tech-news-6) ⭐️ 7.0/10
7. [USB-C 兼容性解析：线缆、PD 电阻与排查工具](#item-tech-news-7) ⭐️ 7.0/10
8. [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](#item-tech-news-8) ⭐️ 7.0/10
9. [小米发布 Xiaomi-Robotics-2 具身模型，称可连续作业 20 小时](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [美联储纪要显示官员预计进一步加息](#item-finance-news-1) ⭐️ 9.0/10
2. [市场监管总局发布《外卖平台补贴行为规范十条》](#item-finance-news-2) ⭐️ 8.0/10
3. [工信部与市场监管总局赴比亚迪、赛力斯等企业督导供应商账期管理](#item-finance-news-3) ⭐️ 7.0/10
4. [三星据报提出移动 DRAM 涨价 30%，Q1 合约价或最高环比涨 21%](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [nv-uefi-unlocker：UEFI 阶段解锁 RTX 40 隐藏核心](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 8.0/10

开源项目 physicsdolphin/nv-uefi-unlocker 提供一套用 Rust 编写的 UEFI 预驱动解锁流程，面向 Windows、Linux、Hackintosh 及所有支持 EFI 启动的系统，目标是在显卡驱动加载前启用被软屏蔽的 NVIDIA GPU 功能，包括 ReBAR 与 GPC/TPC 等。项目说明称其链路为 SEC2 scrubber → FWSEC/WPR2 → 签名 Booter → 通用 arbitrary-PLM-attack falcgen payload，并已在大多数 RTX 20/30/40 与 GTX 16 系列上验证。来源转述的社区实测称，RTX 4050 移动版核心数从 2560 增至 3072（约 20%）、跑分提升 13%，RTX 4080 可追平 4080 Super，RTX 4090 增至 16896 个核心；这些数字应视为社区报告而非厂商确认。该工具在 UEFI 阶段修改临时寄存器，无需硬件改卡或刷写 VBIOS，断电即恢复原厂状态，但不能绕过物理熔断，显存规格不变，且需调整安全启动设置。

github · physicsdolphin · 12月31日 03:19

**「背景」** 所谓“开核”针对的是被软件屏蔽但未被物理熔断的计算单元，这种临时恢复需要在操作系统显卡驱动接管前完成，因此工具把介入点放在 UEFI 预驱动阶段。项目说明称该流程覆盖 Windows、Linux、Hackintosh 及所有支持 EFI 启动的系统，并声称已验证大多数 RTX 20/30/40 与 GTX 16 系列。

**「影响」** 对 RTX 4080 这类与更高型号共用芯片的显卡，收益可能直接体现为核心数补齐：Tom's Hardware 指出 RTX 4080 与 4080 Super 均使用 AD103，前者启用 80 个核心块中的 76 个，后者 80 个全开，而社区报告的工具结果显示 RTX 4080 可达到 10,240 个核心。需要权衡的是，解锁仅在本次启动的 UEFI 阶段生效、断电即还原，用户还需调整安全启动，且物理熔断和显存规格限制不会因此消失。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker">GitHub - physicsdolphin/nv-uefi-unlocker: UEFI pre-driver ...</a></li>
<li><a href="https://gitdiscover.org/repositories/physicsdolphin/nv-uefi-unlocker">nv - uefi - unlocker by physicsdolphin - GitHub ... | GitDiscover</a></li>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/releases">Releases · physicsdolphin/nv-uefi-unlocker · GitHub</a></li>
<li><a href="https://www.tomshardware.com/pc-components/gpus/free-tool-unlocks-disabled-cuda-cores-on-rtx-40-series-gpus-without-a-vbios-flash-rtx-4080-hits-rtx-4080-super-core-count-while-rtx-4050-laptop-gains-20-percent-more-cores">Free tool unlocks disabled CUDA cores on RTX ... | Tom &#x27; s Hardware</a></li>
<li><a href="https://innovative-production.jp/en/news/nv-uefi-unlocker-rtx40-cuda-cores-4080-super-4050-guide">nv-uefi-unlocker Re-Enables RTX 40 CUDA Cores Without Flashing</a></li>
<li><a href="https://www.ma-no.org/en/news-and-events/technology/nv-uefi-unlocker-activates-hidden-cuda-cores-in-rtx-40">nv-uefi-unlocker activates hidden CUDA cores in RTX 40</a></li>

</ul>
</details>

**标签**: `#UEFI`, `#NVIDIA GPU`, `#firmware security`, `#hardware hacking`, `#Rust`

---

<a id="item-tech-news-2"></a>
### [Ladybird 发布 Windows alpha 版本](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird 的 Windows 版现已作为 alpha 版本发布，为 Windows 用户提供一个独立于 Chromium 的开源浏览器引擎选项。该版本仍处于早期测试阶段，并非稳定版。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 由非营利组织 Ladybird Browser Initiative 开发，采用 BSD 2-Clause 许可，其引擎从零构建，并非 Chromium 分支。官网列出的 alpha 版本覆盖 Windows、macOS 和 Linux，其中 Windows alpha 从 2026.53.0 起可下载。

**「影响」** 官方 GitHub 仓库提醒，Ladybird 仍属 alpha 软件，部分网站可能无法正常工作，浏览器有时也会崩溃；遇到问题时可通过浏览器内入口报告故障网站。早期试用者应预期兼容性与稳定性限制，而不应将其视为成熟的日常浏览器。

**「社区讨论」** 有开发者认为，Ladybird 是首个适合嵌入的非 Chromium 引擎，并看好其用于 Electron、Tauri 类项目；也有 macOS 测试者报告，部分高负载 canvas 网站和 WASM 乐器比 Chrome 慢，另有用户实测空载约 112MB、播放 YouTube 视频约 570MB。上述均为个人体验，不能据此判断整体性能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_%28web_browser%29">Ladybird (web browser ) - Wikipedia</a></li>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>
<li><a href="https://github.com/LadybirdBrowser/ladybird">GitHub - LadybirdBrowser/ ladybird : Truly independent web browser</a></li>

</ul>
</details>

**标签**: `#browsers`, `#open-source`, `#web-engines`, `#windows`, `#software-engineering`

---

<a id="item-tech-news-3"></a>
### [美五机构呼吁加速后量子密码迁移，NIST 设定禁用期限](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

美国国家安全局等五家机构于 12 月 30 日发布联合声明，呼吁加速向后量子密码迁移；NIST 同日更新指南，将小于 384 位的椭圆曲线算法列为已弃用，并设定 2027 年 12 月 31 日后的禁用期限。指南将 DSA、已弃用的 Diffie-Hellman 组和配对密码列为最脆弱、需立即缓解的三类，并列出 P-256、Ed25519 等椭圆曲线算法。对于 RSA 等算法，指南提出 2028 年底后弃用、2032 年底后拟全面禁用。

telegram · zaihuapd · 12月31日 01:54

**「背景」** 椭圆曲线密码学是一种基于有限域上椭圆曲线代数结构的公钥密码方法，P-256、Ed25519 等均属此类。NSA 的发布页面将此次文件称为美政府关于后量子密码的后续联合声明，列出的参与机构包括国家情报总监办公室、国家网络总监办公室、NSA、CISA 和 NIST。

**「影响」** NIST 面向联邦机构的迁移报告也可供技术提供商和其他组织制定量子就绪路线图，因此使用受影响算法的加密库、协议与合规计划需要按这些节点重新安排替换工作。仍依赖 P-256、Ed25519 等小于 384 位椭圆曲线算法的系统面临 2027 年 12 月 31 日后的禁用节点；使用 RSA 等算法的系统则需按 2028 年底弃用和 2032 年底拟禁用的时间表迁移。

**「社区讨论」** 评论对此次文件是否只是重复上轮公告存在分歧：LawnGnome 认为这次对算法类别和个别算法给出了更具体的指引，jawns 则称其是同一公告的再度强调、只是语气更急。alhirzel 还追问新时间表将如何影响 NIST 800-171 / CMMC 2.0 中的 FIPS 加密要求，讨论中未给出结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic - curve cryptography - Wikipedia</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/">USG Follow-Up Joint Statement on Post-Quantum Cryptography</a></li>
<li><a href="https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography">NIST Report Provides Guidelines for Transition to Post ...</a></li>

</ul>
</details>

**标签**: `#后量子密码`, `#密码学迁移`, `#NIST`, `#NSA`, `#安全合规`

---

<a id="item-tech-news-4"></a>
### [Decepticon 红队代理单日新增 2,052 星](https://github.com/BitterSecurity/Decepticon) ⭐️ 7.0/10

Python 项目 BitterSecurity/Decepticon 出现在 GitHub 每日趋势榜中，项目描述为“Autonomous Hacking Agent for Red Team”（面向红队的自主黑客代理），该条目显示其共有 32,254 颗星、单日新增 2,052 颗。对关注 AI 代理与进攻性安全的开发者和安全团队而言，这主要是一个社区关注度快速上升的信号。所给元数据没有 README 或技术细节，因此其方法新颖性、可靠性和实际能力都无法据此核实，星数增速本身也不构成技术有效性的证明。

github · BitterSecurity · 12月31日 03:19

**「背景」** 该仓库的 README 将其称为“Autonomous Red Team Agent”，并以“Another AI hacker? Let us guess — it runs nmap and writes a report.”开场，随后给出安装当前开源版本的 CLI 命令。这些信息表明它至少以命令行工具的形式发布，但现有检索结果片段未展示具体技术架构或评测结果。

**「影响」** 仓库文档显示，使用者需针对自己已安装的编码代理执行相应命令，再运行 \`decepticon skill install\` 将操作指南加入两个代理，并参考外部代理指南中的 Agent Skill、工具工作流和源码安装路径；因此其上手路径至少依赖已安装的编码代理环境。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://altapis.com/github/repo/BitterSecurity/Decepticon">Autonomous Hacking Agent for Red Team | AltAPIs</a></li>
<li><a href="https://github.com/BitterSecurity/Decepticon">BitterSecurity/ Decepticon : Autonomous Hacking Agent for Red ...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#cybersecurity`, `#red teaming`, `#open source`, `#Python`

---

<a id="item-tech-news-5"></a>
### [NIST 密码算法过渡：2028 年底弃用 RSA 与 P-384+](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

NIST 的密码算法过渡项目页面将 RSA 以及 P-384 及以上曲线的椭圆曲线密码列为在 2028 年 12 月 31 日后弃用，面向需要规划公钥基础设施迁移的机构和软件开发者。社区讨论指出，页面更值得注意的变化是给出了全面转向后量子算法的较激进时间表，而不仅是迁移到更大的椭圆曲线。现有信息表明这是迁移计划和时间表，并非已经完成的后量子迁移或新的算法突破。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** NIST 的密码算法过渡项目为联邦机构和技术供应商提供从 RSA、ECC 等量子易受影响算法迁往后量子密码的路线图；其页面规定 2027 年 12 月 31 日后部分椭圆曲线不再允许使用，仅保留对已有保护信息的遗留签名验证和密钥重算。NIST 在 2026 年 10 月的报告中已列出联邦机构的时间线和迁移活动，随后一份美国政府联合声明将后量子迁移列为优先事项，NIST 同时宣布加速其时间表。

**「影响」** 仍在使用 RSA 或 P-384 及以上曲线 ECC 的组织需要在此之前盘点 SSH 密钥、JWT 签名和 PKI 中的算法使用情况，并安排迁移与兼容性测试；页面给出的是弃用时间表，本身并不保证相关软件已经支持替代的后量子算法。

**「社区讨论」** 评论者对时间表看法不一：有人认为 2028 年底的期限在快速变化的安全形势下过长，也有人推测转向后量子算法的推动因素可能是针对 256 位 EC 的经典攻击，而非量子计算进展。另有用户指出，相较仅换成更大的曲线，新变化在于设定了全面后量子化的时间表，并询问当前 SSH 密钥和 JWT 应选用哪些算法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition">Cryptographic Algorithm Transition Timelines | CSRC</a></li>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions/timelines">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography">NIST Report Provides Guidelines for Transition to Post ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST standards`, `#cryptography`, `#security migration`, `#public key infrastructure`

---

<a id="item-tech-news-6"></a>
### [转义序列可指纹识别终端模拟器](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

在 40C3 大会上，一场视频演讲探讨了终端模拟器在收到数 KB 精心构造的转义序列时会泄露多少信息，并讨论了实用的指纹识别方法及其用途。该演讲关注隐私与安全影响，面向终端开发者和安全、隐私实践者；现有条目没有演讲正文或实测数据，具体技术细节主要来自社区讨论。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器支持通过标准查询自报能力：ttyscan 项目在 TERM\_PROGRAM 未设置时会尝试用 XTVERSION（CSI &gt; q）和 ENQ（0x05）识别终端，并可生成 curses 兼容的 terminfo 条目。这类查询机制说明终端响应本身可以携带识别信息，而本次演讲讨论的是用精心构造的转义序列进一步观察这些响应。

**「影响」** 这意味着即使终端不通过 TERM\_PROGRAM 自报身份，远程程序仍可能利用 Unicode 宽度差异或光标位置报告（CPR）延迟等响应特征识别终端软件；nuc1e0n 据此认为自动探测既不可靠也侵犯隐私，主张改为向用户展示输出并询问其终端能力。

**「社区讨论」** jquast 报告自己多年研究终端指纹，指出 Unicode 宽度测量和 CPR 自动响应延迟都能暴露终端软件；nuc1e0n 则质疑自动检测思路，认为启发式探测不可靠且构成隐私侵犯，最好直接询问用户。icecheese 补充了一个正面用例：ASCII 艺术编辑器 Durdraw 若知道用户字体，可更准确地导出 PNG/GIF；Bender 则询问演讲中的指纹代码是否会公开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pypi.org/project/ttyscan/">Queries a terminal emulator for its type, size and capabilities</a></li>
<li><a href="https://github.com/jquast/ttyscan">GitHub - jquast/ttyscan: Queries a terminal emulator for its ...</a></li>

</ul>
</details>

**标签**: `#terminal emulators`, `#fingerprinting`, `#privacy`, `#security`, `#escape sequences`

---

<a id="item-tech-news-7"></a>
### [USB-C 兼容性解析：线缆、PD 电阻与排查工具](https://chuck.is/usb-c/) ⭐️ 7.0/10

这篇 USB-C 深度解析没有宣布新标准或新产品，而是向普通用户和需要排错的开发者解释：线缆、充电器和设备之间的兼容性为何会变成“插上却不工作”的静默失败，以及如何检查线缆能力。文章覆盖不合规的 Power Delivery 设备、CC 电阻设计缺陷和实用检测工具，重点在现有生态的排错而非规格升级。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「背景」** USB-C 的供电握手先从 CC 引脚上的模拟电阻开始：受电端必须在每个 CC 引脚到地之间配置 5.1 kΩ 下拉电阻，供电端据此识别设备并开启 5V；省略或错接这对电阻，合规的 USB-C 充电器就可能完全不供电。需要更高功率或高速数据的线缆还会在 VCONN 上放置约 1 kΩ 的 Ra 电阻作为 e-marker 信号，让供电端为线缆芯片供电并读取能力。这也解释了排查工具为何有价值：macOS 菜单栏应用 whatcable 通过 IOKit 读取 Mac 的 USB-C 端口状态并用通俗语言说明线缆能力，usbeehive 则是其 Linux 移植，覆盖全部 USB 设备并保留 PD 诊断。

**「影响」** 对想把线缆统一成 USB-C 的用户，最具体的兼容性动作是保留一根 USB-A 转 USB-C 短线作为兜底：社区用户报告，一些廉价 USB-C 设备只配非合规充电器测试，接合规 PD 充电器反而不充电，却能通过 USB-A 口充电。采购或部署前应确认设备是否按规范配置 CC 下拉电阻，而不是假设所有 USB-C 端口都能互操作。

**「社区讨论」** 评论区对 USB-C 的体验明显分裂：at1as 认为它只是把物理不兼容换成了更难定位的静默失败，jwr 把廉价设备不兼容归因于 CC 电阻缺失并给出 USB-A 转 USB-C 的变通方案，blfr 则认为只要做过功课，统一到 USB-C 仍是解脱。zackmorris 还提出能否建立按料号查询合规性的登记库。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/darrylmorley/whatcable">GitHub - darrylmorley / whatcable : macOS menu bar app that tells you...</a></li>
<li><a href="https://github.com/abrauchli/usbeehive">GitHub - abrauchli/ usbeehive : Tells you what each USB device on...</a></li>
<li><a href="https://opendeer.net/en/repo/darrylmorley/whatcable">whatcable · See USB - C cable speeds and specs · OpenDeer</a></li>
<li><a href="https://hackaday.com/2023/01/04/all-about-usb-c-resistors-and-emarkers/">All About USB-C: Resistors And Emarkers - Hackaday USB-C “Fixer” for Missing CC Pins - Adafruit Industries USB-C Power Delivery Explained: Voltages, CC Pins &amp; 5.1k USB-C Not Working? 5.1k CC Resistors Explained | Field Notes USB C CC Resistor Fixer Case - cdn-learn.adafruit.com</a></li>

</ul>
</details>

**标签**: `#USB-C`, `#hardware`, `#cables`, `#standards`, `#power-delivery`

---

<a id="item-tech-news-8"></a>
### [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

12 月 30 日，Qwen 发布图像生成与编辑模型 Qwen-Image-3.5，支持文生图、图生图和多轮编辑。官方称该模型经过 100 轮以上编辑仍能保持像素级一致，单次可参考最多 10 张图片，并可原生输出 RGBA 透明图像、渲染数十种语言文本；这些能力目前均为厂商说法，来源未提供独立基准或技术细节。定价按每张图片计：输入 0.008 美元，1K 与 2K 同价；输出 1K 为 0.012 美元，2K 为 0.024 美元。

telegram · zaihuapd · 12月30日 09:56

**「背景」** 图像编辑模型在多轮操作中通常会累积细节漂移，因此“经过 100 轮以上编辑仍保持像素级一致”被用来衡量编辑链路的稳定性。原生 RGBA 输出意味着模型可直接生成带透明通道的素材，区别于只能输出不透明 RGB 图像的工作流；最多 10 张参考图则让单次请求可以携带更多视觉约束。

**「影响」** 阿里云和 QwenCloud 的模型文档将 Qwen-Image-3.5 定位为统一的生成与编辑模型，写明单次请求最多可组合 10 张人物、产品、背景和风格参考图，并称其相比前代推理显著更快、视觉一致性更好。对依赖品牌素材或产品图的团队，这意味着多图参考与多轮编辑可以放进同一模型流程；不过这些性能表述仍属厂商文档，正式采用前应在自身编辑轮次和分辨率下验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5">qwen-image-3.5 - Alibaba Cloud Documentation Center</a></li>
<li><a href="https://www.qwencloud.com/models/qwen-image-3.5?region=ap-southeast-1">Qwen-Image-3.5 - QwenCloud</a></li>

</ul>
</details>

**标签**: `#image generation`, `#image editing`, `#model release`, `#multimodal AI`, `#Alibaba Qwen`

---

<a id="item-tech-news-9"></a>
### [小米发布 Xiaomi-Robotics-2 具身模型，称可连续作业 20 小时](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布具身模型 Xiaomi-Robotics-2，称其为国内首个“真实场景开箱即用”的具身模型，并计划后续开源模型、提供 API 服务。按小米公布的数据，该模型在 48 项开放任务评测中平均任务进度为 78.1%、成功率为 54.2%，并在小米汽车工厂的拆料箱工位驱动两台机器人连续自主作业 20 小时，折叠了 3,294 个料箱。小米还称，使用五分之一微调数据即可达到上一代使用全量数据时的表现；上述指标均为厂商自报，尚待独立验证。

telegram · zaihuapd · 12月30日 11:40

**「背景」** 据小米机器人官网，上一代 Xiaomi-Robotics-1 的预训练使用 10 万小时无本体（UMI）轨迹，覆盖 1,700 多个家居、商业场所、工业现场和户外场景，这为理解此次“五分之一微调数据即可达到上一代表现”的说法提供了数据规模参照。

**「影响」** 对考虑工业部署的团队而言，20 小时连续作业和 48 项评测结果目前均为厂商公布数据；小米尚未给出开源模型与 API 的时间表，因此短期内难以据此评估集成兼容性、复现条件和部署成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="http://robotics.xiaomi.com/xiaomi-robotics-1.html">Robotics @ XIAOMI</a></li>

</ul>
</details>

**标签**: `#具身智能`, `#机器人`, `#小米`, `#模型发布`, `#工业部署`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储纪要显示官员预计进一步加息](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

美联储周三公布的 12 月 8 日至 9 日会议纪要显示，官员们担心通胀持续，几乎所有与会者认为在基准情景下还需进一步加息，少数与会者认为本次会议加息 50 个基点也有道理。该次会议最终加息 25 个基点，将联邦基金利率目标区间上调至 4%-4.25%，决策者的利率预测（点阵图）显示 2027 年至少还有两次加息。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 官员们将他们对中性利率（既不刺激也不抑制经济增长的利率水平）的集体估计上调至 3.4%，比 9 月高 0.2 个百分点，并认为需要更高的政策利率才能使货币政策立场足够紧、以压低通胀。通胀已连续近六年高于美联储 2%的目标，官员将其持续归因于数据中心建设所需投入品的需求、能源价格高企和关税成本传导。

**标签**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC`

---

<a id="item-finance-news-2"></a>
### [市场监管总局发布《外卖平台补贴行为规范十条》](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

国家市场监督管理总局 12 月 30 日发布《外卖平台补贴行为规范十条》，规定平台不得强制或变相强制平台内商家参加补贴活动，也不得要求商家、外卖骑手承担补贴成本。平台开展补贴须至少提前 7 日公开补贴金额、补贴类型和起止时间等交易规则。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 市场监管总局此前于今年 6 月就《外卖平台补贴行为规范十条》公开征求意见，称外卖平台不断加补贴已导致行业非理性竞争，亟需规范平台补贴行为。征求意见稿提出平台开展补贴应坚持公平、合理、无歧视原则（据人民日报、市场监管总局网站）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cls.cn/detail/2577548">外 卖 补 贴 “ 十 条 ”落地 平 台 不得强制商家骑手承担 补 贴 成本</a></li>
<li><a href="http://paper.people.com.cn/rmrb/pc/content/202606/18/content_30163765.html">我国将 规 范 外 卖 平 台 补 贴 行 为</a></li>
<li><a href="https://www.samr.gov.cn:3030/xw/zj/art/2026/art_a5745c4dd7124ac697521f345418cc5d.html">市 场 监 管 总 局 就《 外 卖 平 台 补 贴 行 为 规 范 十 条 》公开征求意见</a></li>

</ul>
</details>

**标签**: `#China regulation`, `#platform economy`, `#food delivery`, `#competition policy`, `#gig workers`

---

<a id="item-finance-news-3"></a>
### [工信部与市场监管总局赴比亚迪、赛力斯等企业督导供应商账期管理](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

工信部会同市场监管总局近期赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航等企业现场督导，重点检查货款支付方式、管理机制和实际付款周期，并督促企业落实《保障中小企业款项支付条例》、及时支付供应商账款。工信部表示，下一步将建立监督检查机制，按“企业报送、专班核查、专家评议、公开发布”的思路常态化开展汽车、动力电池企业账款支付情况调研评估。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 《保障中小企业款项支付条例》自 2025 年 6 月 1 日起施行，要求大型企业从中小企业采购货物、工程、服务时，原则上应自交付之日起 60 日内付款；同年 6 月，17 家车企公开承诺供应商账期不超过 60 天，工信部 8 月已就一汽、广汽、赛力斯的兑现情况开展调研。

**「影响」** 按工信部的计划，企业报送的账期数据经专班核查、专家评议后将公开发布，汽车和动力电池产业链上的中小供应商回款情况将纳入这一评估；中国汽车工业协会曾指出，车企对供应商账期过长会加重中小供应商特别是中小企业的经营压力、影响产业链供应链稳定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://jingji.cctv.com/2025/08/12/ARTIEEwgXJLSaHwgDwcc5Ie6250811.shtml">新闻1+1｜车企承诺60天支付账期，兑现情况如何？_经济频道_央视网 (cc...</a></li>
<li><a href="https://www.gov.cn/zhengce/zhengceku/202503/content_7015405.htm">保障中小企业款项支付条例_国务院文件_中国政府网</a></li>
<li><a href="https://m.mydrivers.com/newsview/1149293.html">m.mydrivers.com/newsview/1149293.html</a></li>

</ul>
</details>

**标签**: `#China auto industry`, `#supply-chain finance`, `#payment terms`, `#regulatory oversight`, `#SME suppliers`

---

<a id="item-finance-news-4"></a>
### [三星据报提出移动 DRAM 涨价 30%，Q1 合约价或最高环比涨 21%](https://en.sedaily.com/article/20132686) ⭐️ 7.0/10

据《首尔经济日报》报道，2027 年第一季度移动 DRAM 合约价环比最高将上涨 21%，苹果据称已接受三星约 30%的涨价要求。

telegram · zaihuapd · 12月31日 00:47

**「背景」** 移动 DRAM 供应趋紧，与存储厂商把产能转向 HBM（高带宽内存）和服务器 DDR5 有关；三星高管称，到 2027 年 HBM 将占其 DRAM 晶圆产能近 30%，高于目前的 20%。

**「影响」** 若上述涨价落地，手机厂商的移动 DRAM 采购成本将上升，进而推高整机物料成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/samsung-exec-hbm-to-account-for-nearly-30-of-dram-wafer-capacity-by-2027">Samsung Executive: HBM to Account for Nearly 30 % of DRAM Wafer...</a></li>

</ul>
</details>

**标签**: `#移动DRAM`, `#存储芯片价格`, `#三星电子`, `#苹果`, `#SK海力士`

---
{% endraw %}
