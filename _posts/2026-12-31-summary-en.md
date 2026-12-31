---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: "en"
---

{% raw %}
> From 51 items, 13 important content pieces were selected

---

**Technology News**
1. [nv-uefi-unlocker Re-enables Disabled NVIDIA GPU Cores via UEFI](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird's independent browser engine ships Windows alpha](#item-tech-news-2) ⭐️ 8.0/10
3. [Five US agencies urge faster post-quantum migration; NIST sets 2027 ECC cutoff](#item-tech-news-3) ⭐️ 8.0/10
4. [Decepticon red-team agent trends on GitHub with 2,052 daily stars](#item-tech-news-4) ⭐️ 7.0/10
5. [NIST Cryptographic Transition Page Draws Scrutiny Over Migration Timelines](#item-tech-news-5) ⭐️ 7.0/10
6. [Fingerprinting the Terminally Online: 40C3 Talk Probes Terminal Emulators](#item-tech-news-6) ⭐️ 7.0/10
7. [USB-C explainer details silent incompatibilities and inspection tools](#item-tech-news-7) ⭐️ 7.0/10
8. [Qwen releases Qwen-Image-3.5 with multi-turn editing and RGBA output](#item-tech-news-8) ⭐️ 7.0/10
9. [Xiaomi Announces Xiaomi-Robotics-2, Claims 20-Hour Factory Run](#item-tech-news-9) ⭐️ 7.0/10

**Financial News**
1. [Fed minutes point to further rate hikes, with some open to a 50-basis-point move](#item-finance-news-1) ⭐️ 9.0/10
2. [China Regulator Issues Ten Rules Restricting Food-Delivery Platform Subsidies](#item-finance-news-2) ⭐️ 8.0/10
3. [China's Industry and Market Regulators Make On-Site Visits to BYD, Seres to Check Supplier Payment Terms](#item-finance-news-3) ⭐️ 7.0/10
4. [Report: Samsung Seeks 30% Mobile DRAM Price Increase From Apple](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [nv-uefi-unlocker Re-enables Disabled NVIDIA GPU Cores via UEFI](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 8.0/10

The open-source Rust project physicsdolphin/nv-uefi-unlocker runs in UEFI before the OS graphics driver loads and re-enables NVIDIA GPU features including Resizable BAR and GPC/TPC compute blocks for Windows, Linux, Hackintosh and other EFI-bootable systems. The project says it is verified on most RTX 20-, 30- and 40-series and GTX 16-series cards, while community reports relayed by the source claim a 20% core increase to 3,072 on an RTX 4050 Laptop with a 13% graphics-test gain, an RTX 4080 unlocked to match the 4080 Super, and an RTX 4090 reaching 16,896 cores. Because it changes temporary registers at the UEFI stage, no VBIOS flash or hardware modification is required and the GPU returns to factory state when power is removed, but it cannot bypass physical fuses and requires adjusting Secure Boot settings.

github · physicsdolphin · Dec 31, 03:19

**「Background」** UEFI firmware initializes GPUs before the OS graphics driver loads, which is the window this tool uses to alter device state without a VBIOS flash. The repository's listing describes a Rust pipeline—SEC2 scrubber, FWSEC/WPR2, signed Booter and a general-purpose arbitrary-PLM-attack 'falcgen-payload'—for enabling ReBAR and masked GPC/TPC clusters, and says it is verified on most RTX 20, 30, 40 and GTX 16 series cards.

**「Impact」** For owners of cut-down cards, the reported RTX 4080 result amounts to a free step toward RTX 4080 Super compute capacity: both use the AD103 die, which has 80 core blocks, while the RTX 4080 ships with 76 enabled. The tool does not change memory specifications, however, so matching the core count does not make an unlocked card equivalent to the higher-tier board in every respect.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker">GitHub - physicsdolphin/nv-uefi-unlocker: UEFI pre-driver ...</a></li>
<li><a href="https://www.tomshardware.com/pc-components/gpus/free-tool-unlocks-disabled-cuda-cores-on-rtx-40-series-gpus-without-a-vbios-flash-rtx-4080-hits-rtx-4080-super-core-count-while-rtx-4050-laptop-gains-20-percent-more-cores">Free tool unlocks disabled CUDA cores on RTX ... | Tom &#x27; s Hardware</a></li>

</ul>
</details>

**Tags**: `#UEFI`, `#NVIDIA GPU`, `#firmware security`, `#hardware hacking`, `#Rust`

---

<a id="item-tech-news-2"></a>
### [Ladybird's independent browser engine ships Windows alpha](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird's independent, non-Chromium browser engine is now available as a Windows alpha that users can download from the project. The release is an alpha milestone rather than a finished browser, aimed at testers who want to try an open-source engine written from scratch.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Ladybird is an open-source browser licensed under BSD 2-Clause and developed by the Ladybird Browser Initiative, a nonprofit focused solely on the browser. The project already offered an alpha for macOS and Linux; the Windows download starts at version 2026.53.0.

**「What to expect」** Windows users should expect compatibility gaps: the project describes Ladybird as alpha software on which some websites won't work and crashes will sometimes occur, and it allows broken sites to be reported from inside the browser.

**「Community reaction」** Commenters argued Ladybird's appeal is as an embeddable non-Chromium engine with good APIs and a permissive license, with one reporting it as a rendering backend in a terminal graphics framework and others expecting Electron- or Tauri-style projects to follow. One tester reported memory rising from 112 MB on an empty start to about 570 MB playing a YouTube video and roughly 1.5 GB across five or six heavy sites before dropping back to 180 MB, while another reported canvas-heavy sites and a WASM audio instrument running somewhat slower than Chrome on macOS and said a Firefox-signed uBlock Origin build worked as an extension.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_%28web_browser%29">Ladybird (web browser ) - Wikipedia</a></li>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>
<li><a href="https://github.com/LadybirdBrowser/ladybird">GitHub - LadybirdBrowser/ ladybird : Truly independent web browser</a></li>

</ul>
</details>

**Tags**: `#browsers`, `#open-source`, `#web-engines`, `#windows`, `#software-engineering`

---

<a id="item-tech-news-3"></a>
### [Five US agencies urge faster post-quantum migration; NIST sets 2027 ECC cutoff](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

Five US government agencies, including NSA and NIST, issued a joint statement on Dec. 30 urging accelerated migration to post-quantum cryptography, while NIST updated its guidance the same day. NIST now treats elliptic-curve algorithms smaller than 384 bits—such as P-256 and Ed25519—as deprecated and says they are prohibited after Dec. 31, 2027. The statement identifies DSA, deprecated Diffie-Hellman groups, and pairing-based cryptography as the most vulnerable and calls for immediate mitigation. It also says RSA and other algorithms will be deprecated after the end of 2028, with a proposed full ban after the end of 2032.

telegram · zaihuapd · Dec 31, 01:54

**「Background」** The statement is explicitly a follow-up to an earlier US government joint statement on post-quantum cryptography and is issued by ODNI, ONCD, NSA, CISA, and NIST.

**「Impact」** For federal agencies and their technology suppliers, the dates turn algorithm retirement into a near-term migration and compliance deadline: NIST presents its transition guidance as a roadmap for federal agencies and a resource for technology providers developing quantum-readiness plans. The supplied text does not detail enforcement or how the cutoffs will apply to existing systems.

**「Community discussion」** HN commenters disagreed over whether the statement was merely a rehash: one argued it adds algorithm-specific guidance and a useful official source, while another saw a reiteration with greater urgency and speculated that the weaknesses are already being exploited. Another commenter asked how the changes would interact with FIPS encryption requirements under NIST 800-171 and CMMC 2.0.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/">USG Follow-Up Joint Statement on Post-Quantum Cryptography</a></li>
<li><a href="https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography">NIST Report Provides Guidelines for Transition to Post ...</a></li>

</ul>
</details>

**Tags**: `#后量子密码`, `#密码学迁移`, `#NIST`, `#NSA`, `#安全合规`

---

<a id="item-tech-news-4"></a>
### [Decepticon red-team agent trends on GitHub with 2,052 daily stars](https://github.com/BitterSecurity/Decepticon) ⭐️ 7.0/10

Decepticon, a Python repository described by its author as an "Autonomous Hacking Agent for Red Team," is listed on GitHub's daily trending list with 32,254 total stars and 2,052 stars gained in a day. The surge draws attention from developers and security practitioners interested in AI-agent tooling for offensive security. The supplied GitHub metadata contains no README, architecture details, or independent evaluation, so the project's depth, novelty, and real-world capability cannot be verified from this item alone.

github · BitterSecurity · Dec 31, 03:19

**「Background」** Autonomous red-team agents are intended to automate parts of offensive-security workflows rather than just run scans and produce reports. The project's README, as indexed by AltAPIs, directly addresses that skepticism—"Another AI hacker? Let us guess — it runs nmap and writes a report"—and lists CLI commands for installing the current open-source release.

**「Impact」** Decepticon's documented setup runs through an existing coding agent: users invoke the command for their installed agent and then run \`decepticon skill install\` to add the operator guide to both agents, with an external agent guide covering the Agent Skill, tool workflow, and source installation path.

<details><summary>References</summary>
<ul>
<li><a href="https://altapis.com/github/repo/BitterSecurity/Decepticon">Autonomous Hacking Agent for Red Team | AltAPIs</a></li>
<li><a href="https://github.com/BitterSecurity/Decepticon">BitterSecurity/ Decepticon : Autonomous Hacking Agent for Red ...</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#cybersecurity`, `#red teaming`, `#open source`, `#Python`

---

<a id="item-tech-news-5"></a>
### [NIST Cryptographic Transition Page Draws Scrutiny Over Migration Timelines](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

According to a commenter quoting NIST's cryptographic transition page, RSA and elliptic-curve cryptography on P-384 and larger curves are deprecated after December 31, 2028, while another commenter says the notable change is more aggressive timelines for full post-quantum migration. The supplied item contains no page text or announcement, so NIST's exact changes, wording, and dates are unverified. For security and architecture teams, the page is relevant to planning migration away from quantum-vulnerable public-key algorithms.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**「Background」** NIST has said a new joint U.S. government statement prioritizes post-quantum migration and that it has accelerated timelines for moving away from quantum-vulnerable algorithms. Its transition timelines state that certain elliptic curves are disallowed after December 31, 2027, except for legacy signature verification and key recomputation, and that RSA and elliptic-curve cryptography on P-384 and larger curves are deprecated after December 31, 2028. NIST describes the report as guidance for federal agencies and a resource for technology providers and organizations developing quantum-readiness road maps.

**「Community discussion」** Commenters were skeptical that the page represented a substantive update: one said it mainly adds aggressive full post-quantum timelines, and another argued that deadlines two years out are too slow for the current pace of cryptographic risk. Others speculated that a more concrete announcement would come in mid-January and that the driver might be a classical attack on 256-bit elliptic curves rather than a quantum breakthrough, while a non-specialist asked which algorithms to use now for SSH keys and JWTs.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition">Cryptographic Algorithm Transition Timelines | CSRC</a></li>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions/timelines">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography">NIST Report Provides Guidelines for Transition to Post ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST standards`, `#cryptography`, `#security migration`, `#public key infrastructure`

---

<a id="item-tech-news-6"></a>
### [Fingerprinting the Terminally Online: 40C3 Talk Probes Terminal Emulators](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

A 40C3 talk titled “Fingerprinting the Terminally Online: Lies, Damned Lies, and TERM=xterm-256color” examines how much a terminal emulator reveals when it receives several kilobytes of carefully crafted escape sequences. It covers practical fingerprinting techniques and their use cases, with privacy and security implications for terminal developers and security and privacy practitioners.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Background」** Terminal emulators typically advertise capabilities through environment variables such as TERM and COLORTERM, but software can also interrogate them directly. jquast's ttyscan, for example, uses XTVERSION and ENQ answerback queries to identify a terminal and can generate a terminfo entry from the results.

**「Impact」** For terminal developers, the practical concern is that query behavior itself can become part of a terminal's fingerprint: jquast reports that emulators which do not self-identify can still be distinguished by Unicode width measurements and Cursor Position Report latency, so privacy-focused implementations may need to account for those behaviors rather than only the advertised TERM value.

**「Community Discussion」** jquast reports that terminals can be identified even without self-identification by unique Unicode width measurements and by the latency of automatic Cursor Position Report responses. nuc1e0n disputes the desirability of automatic detection, arguing that unreliable heuristic probing is itself a privacy invasion and that asking the user what output they see is preferable.

<details><summary>References</summary>
<ul>
<li><a href="https://pypi.org/project/ttyscan/">Queries a terminal emulator for its type, size and capabilities</a></li>
<li><a href="https://github.com/jquast/ttyscan">GitHub - jquast/ttyscan: Queries a terminal emulator for its ...</a></li>

</ul>
</details>

**Tags**: `#terminal emulators`, `#fingerprinting`, `#privacy`, `#security`, `#escape sequences`

---

<a id="item-tech-news-7"></a>
### [USB-C explainer details silent incompatibilities and inspection tools](https://chuck.is/usb-c/) ⭐️ 7.0/10

A technical explainer walks through the hidden complexity of USB-C cables and chargers, including silent incompatibilities, non-compliant Power Delivery devices, and tools for inspecting what a connected cable can actually do. It is an explanatory deep-dive, not a new specification or product release.

hackernews · speckx · Dec 30, 17:21 · [Discussion](https://news.ycombinator.com/item?id=51121362)

**「Background」** Every USB-C sink is supposed to have a 5.1 kΩ pull-down resistor from each CC pin to ground; without it, a USB-C to USB-C charger does not detect the device and never turns on. Hackaday notes that ordinary cables use resistor-based negotiation for 5 V, while higher-speed or 5 A cables add e-marker chips that signal over VCONN. The inspection tools discussed include whatcable, a macOS menu-bar app that reads port state via IOKit, and usbeehive, a Linux port that covers all USB devices while preserving Power Delivery diagnostics.

**「Impact」** For users standardizing on USB-C, the practical consequence is that a non-compliant device can charge from a USB-A port but fail on a compliant USB-C PD charger; a short USB-A-to-USB-C cable is the reported workaround.

**「Community discussion」** Commenters disagreed on the trade-off: one said USB-C replaced visible physical incompatibility with silent failures, while another reported successfully standardizing on USB-C across chargers and cables. Several focused on cheap, non-compliant devices that fail with PD chargers and recommended the whatcable and usbeehive inspection tools.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/darrylmorley/whatcable">GitHub - darrylmorley / whatcable : macOS menu bar app that tells you...</a></li>
<li><a href="https://github.com/abrauchli/usbeehive">GitHub - abrauchli/ usbeehive : Tells you what each USB device on...</a></li>
<li><a href="https://opendeer.net/en/repo/darrylmorley/whatcable">whatcable · See USB - C cable speeds and specs · OpenDeer</a></li>
<li><a href="https://hackaday.com/2023/01/04/all-about-usb-c-resistors-and-emarkers/">All About USB-C: Resistors And Emarkers - Hackaday USB-C “Fixer” for Missing CC Pins - Adafruit Industries USB-C Power Delivery Explained: Voltages, CC Pins &amp; 5.1k USB-C Not Working? 5.1k CC Resistors Explained | Field Notes USB C CC Resistor Fixer Case - cdn-learn.adafruit.com</a></li>

</ul>
</details>

**Tags**: `#USB-C`, `#hardware`, `#cables`, `#standards`, `#power-delivery`

---

<a id="item-tech-news-8"></a>
### [Qwen releases Qwen-Image-3.5 with multi-turn editing and RGBA output](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

Qwen announced Qwen-Image-3.5, an image generation and editing model that supports text-to-image, image-to-image, and multi-turn editing. Qwen claims the model maintains pixel-level consistency across more than 100 editing rounds, accepts up to 10 reference images, outputs native RGBA transparent images, and renders text in dozens of languages. The listed price is $0.008 per input image, with 1K and 2K inputs priced the same; output is $0.012 per 1K image and $0.024 per 2K image. The announcement provides no independent benchmark results or technical details for the consistency and language-rendering claims.

telegram · zaihuapd · Dec 30, 09:56

**「Background」** Multi-turn image editing requires a model to preserve a consistent visual state across successive prompts, while reference-image workflows require it to combine several inputs such as people, products, or styles into one output. Qwen-Image-3.5 is presented as covering generation and editing in a single model.

**「Impact」** Qwen-Image-3.5 is documented in Alibaba Cloud Model Studio, so teams can budget by image rather than by token: input costs the same at 1K and 2K, while 2K output doubles the per-image price. However, the 100-plus-round consistency claim is vendor-reported, so teams relying on long edit chains should validate drift on their own inputs before production use.

<details><summary>References</summary>
<ul>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5">qwen-image-3.5 - Alibaba Cloud Documentation Center</a></li>

</ul>
</details>

**Tags**: `#image generation`, `#image editing`, `#model release`, `#multimodal AI`, `#Alibaba Qwen`

---

<a id="item-tech-news-9"></a>
### [Xiaomi Announces Xiaomi-Robotics-2, Claims 20-Hour Factory Run](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

Xiaomi has announced Xiaomi-Robotics-2, an embodied AI model it calls China's first "out-of-the-box" model for real-world scenarios. Xiaomi says the model reached 78.1% average task progress and a 54.2% success rate across 48 open task benchmarks. At a bin-unpacking station in Xiaomi's EV factory, it drove two robots through 20 hours of continuous autonomous work, with the robots folding 3,294 bins, according to the company. Xiaomi also claims that one-fifth of the fine-tuning data is enough to match the previous generation's full-data result, and says it plans to open-source the model and offer an API; no release date or independent verification was provided.

telegram · zaihuapd · Dec 30, 11:40

**「Background」** The release follows Xiaomi-Robotics-1, which Xiaomi describes as pretrained on 100,000 hours of embodiment-free UMI trajectories spanning more than 1,700 household, commercial, industrial, and outdoor scenarios. Xiaomi-Robotics-2 is presented as a successor in that line, with its data-efficiency comparison measured against the previous generation.

**「Impact」** For robotics developers, the planned open-source release and API would provide an option to evaluate and fine-tune an embodied model instead of training one from scratch, once Xiaomi sets availability. Because the performance and 20-hour operating figures are vendor-reported, teams considering deployment should validate the model on their own tasks first.

<details><summary>References</summary>
<ul>
<li><a href="http://robotics.xiaomi.com/xiaomi-robotics-1.html">Robotics @ XIAOMI</a></li>

</ul>
</details>

**Tags**: `#具身智能`, `#机器人`, `#小米`, `#模型发布`, `#工业部署`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed minutes point to further rate hikes, with some open to a 50-basis-point move](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

Federal Reserve officials at their Dec. 8-9 meeting judged that further interest-rate increases would likely be appropriate, and a couple saw some merit in a 50-basis-point hike if inflation failed to show convincing progress toward 2%, minutes released Wednesday showed. The unanimous increase at that meeting lifted the federal funds rate to a range of 4%-4.25%, and the updated dot plot pointed to at least two additional increases in 2027.

rss · CNBC Finance · Dec 30, 19:43

**「Background」** Inflation has run above the Fed's 2% target for nearly six years, and officials raised their collective estimate of the neutral rate—the level that neither restricts nor boosts growth—to 3.4%, 0.2 percentage point above their September forecast.

**「Impact」** Markets are pricing a high probability of another quarter-point increase at the Jan. 26-27 meeting, a move that would raise short-term borrowing costs for households and businesses.

**Tags**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC`

---

<a id="item-finance-news-2"></a>
### [China Regulator Issues Ten Rules Restricting Food-Delivery Platform Subsidies](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

China's State Administration for Market Regulation issued ten rules on December 30 governing food-delivery platform subsidies, barring platforms from forcing merchants to join subsidy campaigns or making merchants and riders bear subsidy costs. Platforms must also publish subsidy terms—including the amount, type and start and end dates—at least seven days in advance, and may not use long-term, large subsidies to exclude or restrict competition.

telegram · zaihuapd · Dec 30, 12:53

**「Background」** The regulator had released a draft of the ten rules for public comment on June 17, with feedback accepted through July 17, saying that excessive subsidies had led to irrational competition in the sector.

<details><summary>References</summary>
<ul>
<li><a href="http://paper.people.com.cn/rmrb/pc/content/202606/18/content_30163765.html">我国将 规 范 外 卖 平 台 补 贴 行 为</a></li>

</ul>
</details>

**Tags**: `#China regulation`, `#platform economy`, `#food delivery`, `#competition policy`, `#gig workers`

---

<a id="item-finance-news-3"></a>
### [China's Industry and Market Regulators Make On-Site Visits to BYD, Seres to Check Supplier Payment Terms](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

China's Industry and Information Technology Ministry and the market regulator sent expert teams to BYD, Seres, SAIC, Sunwoda and CALB to check how they pay suppliers and whether they comply with the revised regulation requiring payment to small and medium-sized suppliers. The ministry said it will next, together with other departments, set up a regular inspection mechanism that follows a “company reporting, task-force verification, expert review, public release” process to assess payment practices at automakers and power-battery firms.

telegram · zaihuapd · Dec 30, 10:01

**「Background」** The revised Regulation on Ensuring Payments to Small and Medium-sized Enterprises took effect on June 1, 2025 and requires large companies to pay SME suppliers within 60 days of delivery, and in June 2025, 17 Chinese automakers publicly pledged to keep supplier payment terms within 60 days \(tool-1-1, tool-1-3\).

**「Impact」** Small and mid-sized suppliers to automakers and battery makers, who typically wait months for payment, could see faster cash flow if the public assessments pressure their customers into compliance, an area where industry bodies say long payment terms have added to supplier operating pressure \(tool-2-3\).

<details><summary>References</summary>
<ul>
<li><a href="https://jingji.cctv.com/2025/08/12/ARTIEEwgXJLSaHwgDwcc5Ie6250811.shtml">新闻1+1｜车企承诺60天支付账期，兑现情况如何？_经济频道_央视网 (cc...</a></li>
<li><a href="https://www.gov.cn/zhengce/zhengceku/202503/content_7015405.htm">保障中小企业款项支付条例_国务院文件_中国政府网</a></li>
<li><a href="https://m.mydrivers.com/newsview/1149293.html">m.mydrivers.com/newsview/1149293.html</a></li>

</ul>
</details>

**Tags**: `#China auto industry`, `#supply-chain finance`, `#payment terms`, `#regulatory oversight`, `#SME suppliers`

---

<a id="item-finance-news-4"></a>
### [Report: Samsung Seeks 30% Mobile DRAM Price Increase From Apple](https://en.sedaily.com/article/20132686) ⭐️ 7.0/10

The Seoul Economic Daily reported that mobile DRAM contract prices are set to rise by as much as 21% quarter-on-quarter in the first quarter of 2027, with Apple reportedly accepting Samsung's roughly 30% price increase.

telegram · zaihuapd · Dec 31, 00:47

**「Background」** Chipmakers are shifting production toward HBM \(high-bandwidth memory used in AI servers\) and server DDR5; a Samsung executive said HBM is expected to make up nearly 30% of DRAM wafer capacity by 2027, up from about 20%.

**「Impact」** If implemented, the increases would raise mobile DRAM costs for smartphone makers such as Apple, while prices for NAND-based storage products such as UFS and eMMC are reported to fall.

<details><summary>References</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/samsung-exec-hbm-to-account-for-nearly-30-of-dram-wafer-capacity-by-2027">Samsung Executive: HBM to Account for Nearly 30 % of DRAM Wafer...</a></li>

</ul>
</details>

**Tags**: `#移动DRAM`, `#存储芯片价格`, `#三星电子`, `#苹果`, `#SK海力士`

---
{% endraw %}
