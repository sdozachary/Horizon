---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: "en"
---

{% raw %}
> From 46 items, 11 important content pieces were selected

---

**Technology News**
1. [Ansible Galaxy breach exposed admin API tokens and production database](#item-tech-news-1) ⭐️ 8.0/10
2. [Script checks whether Claude Desktop ran hidden Umber Finch device check](#item-tech-news-2) ⭐️ 7.0/10
3. [Reported recovery of the Morris Worm source code after 38 years](#item-tech-news-3) ⭐️ 7.0/10
4. [Linux man-pages project reportedly stops maintenance over funding](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenAI says Codex Cloud can build and preview iOS apps on iPhone](#item-tech-news-5) ⭐️ 7.0/10
6. [Moore Threads unveils Kuae 3.0 100,000-GPU cluster for 10T-parameter training](#item-tech-news-6) ⭐️ 7.0/10

**Technology Blog**
1. [MAGI-2 on vLLM-Omni: Serving a 482B MoE Diffusion Model](#item-tech-blog-1) ⭐️ 9.0/10
2. [Full-Duplex Tool Calling in MiniCPM-o 5.5](#item-tech-blog-2) ⭐️ 8.0/10
3. [vime v0.4.0: Faster, More Reliable RL Training](#item-tech-blog-3) ⭐️ 7.0/10

**Financial News**
1. [CNBC's 2026 market review: S&amp;P 500 record, Fed hikes and an oil shock](#item-finance-news-1) ⭐️ 7.0/10
2. [Ant Group-incubated AI firm RobbyAnt raises 6 billion yuan in Series A](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Ansible Galaxy breach exposed admin API tokens and production database](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

A co-author of Lava's report says an attacker gained remote code execution on Ansible Galaxy's own servers and, within 16 minutes, obtained 31 Galaxy API tokens \(12 of them administrative\), 62 GitHub tokens, AWS keys and the production database password. The database held about 38,000 user accounts and 6,700 API tokens, and the administrative tokens could have been used to modify any collection, including pinned versions; the co-author says it is unknown whether that actually happened. Organizations that downloaded collections from Ansible Galaxy since December 7, when the attack took place, directly or through a mirror or cache, should verify the integrity of those collections.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Background」** Ansible Galaxy is the public registry where teams download shared Ansible automation code, collections and roles. Its API tokens govern publishing and version updates, so administrative tokens are a supply-chain control point that can alter any collection, including pinned versions users rely on for reproducibility.

**「Impact」** Organizations that installed or updated Ansible collections from Galaxy, a mirror or a cache since December 7 should verify the integrity of what is installed, including pinned versions, because the report says the stolen administrative tokens could modify any collection. StepSecurity said attackers uploaded collections designed to run on Galaxy's servers and steal credentials, but found no malicious changes to collections that a user would install, while cautioning that its review could not cover everything; Lava says the zero-day compromise raises the risk of malicious updates through trusted collections.

**「Community discussion」** A co-author answered questions in the thread and emphasized that whether the administrative tokens were used to modify collections is unknown; another commenter urged readers to determine which collections and roles they installed, from what source and when, because the report recommends verifying downloads made since December 7.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://hol.org/blog/ansible-galaxy-compromise">Ansible Galaxy December 2026 breach and collection ... | HOL Blog</a></li>
<li><a href="https://thehackernews.com/">The Hacker News | #1 Trusted Source for Cybersecurity News</a></li>

</ul>
</details>

**Tags**: `#supply-chain-security`, `#ansible`, `#security-incident`, `#open-source-security`, `#credentials`

---

<a id="item-tech-news-2"></a>
### [Script checks whether Claude Desktop ran hidden Umber Finch device check](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

A GitHub project called Umber-Finch-check is presented as a script that lets Claude Desktop users check whether a hidden device check ran on their computers. The supplied item contains no source code or technical documentation, so the check's full scope, the data it collected, and the legal implications are not established here. The project has prompted debate over privacy and telemetry.

hackernews · prototo3 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093851)

**「Background」** The script targets an Umber Finch module that reports say was embedded in Claude Desktop and silently gathered information about users' devices. Anthropic subsequently removed or switched off the module after backlash and described it as a test, while critics and researchers compared the hidden scanning to spyware.

**「Impact」** Because Anthropic says the module is now switched off and reports say there was no personal setting to disable it, the checker's practical use is retrospective: users can look for evidence that the check ran rather than prevent it.

**「Community discussion」** Commenters divided over whether the check is illegal or malware-like versus ordinary call-home telemetry, with one arguing it was fingerprinting for anti-fraud purposes. Another noted that the discussion referred to a separate "similar test" on iOS and Android without providing details.

<details><summary>References</summary>
<ul>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Anthropic shuts down Claude device -scanning test... | Cybernews</a></li>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner">Anthropic removes Claude feature that silently scanned your devices</a></li>
<li><a href="https://www.neowin.net/news/claude-desktop-quietly-ran-hidden-system-checks-on-users-pcs/">Claude Desktop quietly ran hidden system checks on users... - Neowin</a></li>
<li><a href="https://www.youtube.com/watch?v=miMe0klHo2A">Claude Desktop &#x27;s Hidden &quot; Umber Finch &quot; Device Check ... - YouTube</a></li>
<li><a href="https://news.sulat.com/2026/12/28/claude-desktop-device-check/">Anthropic turns off Claude Desktop ’s hidden device check</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#Anthropic Claude`, `#telemetry`, `#security`, `#developer tools`

---

<a id="item-tech-news-3"></a>
### [Reported recovery of the Morris Worm source code after 38 years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

A Stratosphere IPS post reports the recovery of the Morris Worm's original source code after 38 years, an archive of interest to malware analysts and computing historians. The package is described as roughly 300 files, including original worm binaries, the Berkeley decompilation, encrypted files, programs, articles and letters, and six tar-backup versions of the worm. Whether the material is the original source or another decompilation remains contested.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**「Background」** The Morris Worm was a self-replicating program released on November 2, 1988, affecting VAX computers and SUN-3 workstations running 4.2 and 4.3 Berkeley UNIX. Earlier analysis relied on a Berkeley decompilation that, according to the Stratosphere IPS post, is a useful guide to some worm behavior but is not the worm itself, motivating the hunt for the original source.

**「Impact」** If authenticated, the recovered source would give malware analysts and computing historians a primary reference for checking the long-circulated decompilation and studying the worm's implementation, rather than relying on reconstructed code. Until its provenance is established, researchers should treat the archive as an unverified historical package.

**「Community Discussion」** Commenter firesteelrain argued that the 300-file package does not by itself settle originality: it includes binaries, the Berkeley decompilation, encrypted files, articles, letters and six tar backups, and some “missing” files may simply not have been published, suggesting the material could be another decompilation. No supplied commenter reported independently authenticating the archive.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm &#x27;s original source code , after 38...</a></li>

</ul>
</details>

**Tags**: `#Morris Worm`, `#cybersecurity history`, `#source code recovery`, `#malware`, `#digital archival`

---

<a id="item-tech-news-4"></a>
### [Linux man-pages project reportedly stops maintenance over funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

The Linux man-pages project has reportedly stopped active maintenance because of insufficient funding, according to the report. The change affects developers and users who rely on Linux manual pages for reference documentation. The report supplied no details about when maintenance stopped, which maintainers are affected, or whether the pages will receive future updates.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Background」** Man pages are the long-standing documentation format on Unix and Unix-like systems, covering system calls, C library functions, and command-line tools. Reports say paid maintainer Alejandro Colomar halted work on Linux man-pages after its sponsors fell from five to three, leaving existing pages functional but documentation for new kernel and glibc features at risk of falling behind. Commenter SEJeff added that Michael Kerrisk maintained the project from 2004 to 2021 before handing it over.

**「Community discussion」** Commenters debated whether AI can replace the lost documentation work: one argued that technical-writing roles have been hit hardest by AI and that companies may assume AI can do the job, while another insisted models should not write material meant for people to read or treat as design declarations. Others cited man pages as an important learning resource—including one who used an epoll page for a school assignment—while another said they had not used a man page in about 15 years.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Man_page">man page - Wikipedia</a></li>
<li><a href="https://itsfoss.com/news/linux-man-pages-maintainer-stops-work/">Linux man-pages Future is Uncertain as Maintainer Stops Work ...</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#open source sustainability`, `#documentation`, `#maintenance`, `#funding`

---

<a id="item-tech-news-5"></a>
### [OpenAI says Codex Cloud can build and preview iOS apps on iPhone](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

OpenAI Developers said on December 28 that users can build, preview, and iterate on iOS apps directly from an iPhone using Codex Cloud without configuring Xcode. A user describes the desired app on desktop or mobile and gets a live preview beside the chat; in the demo, a request to add a backflip to an iOS game caused the model to edit Tricks.swift and add a Flip button that can be tapped midair. The supplied item is a secondary Telegram report and gives no details on the build pipeline or limitations.

telegram · zaihuapd · Dec 29, 02:35

**「Background」** Codex Cloud is OpenAI's chat-based coding environment in which a user describes a desired app in plain English and the agent edits the project and shows a working preview alongside the conversation. Building and previewing an iOS app conventionally required setting up Xcode; this feature places that loop inside Codex Cloud.

**「Impact」** This makes it possible to test small iOS changes from an iPhone without first setting up a Mac and Xcode environment, which is most useful for rapid prototyping rather than final distribution. Reported availability is limited to ChatGPT Plus, Pro, and Business users, and coverage notes a Mac is still needed for installation, so the preview workflow does not eliminate the release toolchain.

<details><summary>References</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac</a></li>
<li><a href="https://www.macobserver.com/news/openai-codex-lets-you-build-iphone-apps-without-setting-up-xcode/">OpenAI Codex Lets You Build iPhone Apps Without Setting Up Xcode</a></li>
<li><a href="https://explainx.ai/blog/openai-codex-cloud-iphone-ipad-app-preview-no-xcode-december-2026">Codex Cloud iPhone App Preview: No Xcode, Mac Still Installs ...</a></li>
<li><a href="https://lotook.com/articles/openai-codex-cloud-ios-app-previews/">Codex Cloud iPhone App Previews Launch Without Xcode | Lotook</a></li>

</ul>
</details>

**Tags**: `#Codex Cloud`, `#iOS 开发`, `#AI 编程代理`, `#移动端预览`, `#无 Xcode 开发`

---

<a id="item-tech-news-6"></a>
### [Moore Threads unveils Kuae 3.0 100,000-GPU cluster for 10T-parameter training](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

At its MUSA Developer Conference 2026 on December 29, Moore Threads announced Kuae 3.0, a 100,000-card supercomputing cluster that it says supports AI training on models exceeding 10 trillion parameters. The company claims 240 EFLOPS of AI compute, 25PB of system memory, 350PB of storage, a 100,000-card monolithic liquid-cooled supernode design, over 95% operating stability, and 185MW of system power. It also released an AI training suite that includes the KUAE Insight diagnostics tool and the SimuMax performance simulator, and supports common reinforcement-learning frameworks. The announcement is a vendor report without independent benchmarks, deployment details, or verification.

telegram · zaihuapd · Dec 29, 04:22

**「Background」** Kuae is Moore Threads' full-stack data-center computing solution, built around its GPUs and an integrated delivery model that combines cluster infrastructure with management and model platforms \(tool-2-1, tool-2-2\). Moore Threads' developer site lists an earlier Kuae AI Training Suite v2.2.0, released on November 23, 2026, so the newly announced training tools accompany the 3.0 cluster generation \(tool-2-3\).

**「Supply constraint」** For organizations planning a 100,000-card deployment, manufacturing capacity is a practical constraint: Moore Threads has been on the U.S. Entity List since October 17, 2023, restricting access to U.S.-origin technology and cutting off TSMC fabrication, and the company is now fabricated by SMIC \(tool-3-1, tool-3-3\).

<details><summary>References</summary>
<ul>
<li><a href="https://www.mthreads.com/product/KUAE">MTT KUAE | 智算中心全栈解决方案 | 摩尔线程</a></li>
<li><a href="https://en.mthreads.com/product/KUAE">MTT KUAE | Moore Threads</a></li>
<li><a href="https://developer.mthreads.com/product-updates/94">夸娥 AI 训练套件 v2.2.0 发布 · 摩尔线程开发者</a></li>
<li><a href="https://www.aichipmap.com/en/trace/moore-threads/">Moore Threads Supply Chain &amp; Export Controls — AIChipMap</a></li>
<li><a href="https://www.aichipmap.com/en/company/moore-threads/">Moore Threads — AI Chip Supply Chain &amp; Export Controls ...</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#GPU clusters`, `#Moore Threads`, `#China AI`, `#liquid cooling`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [MAGI-2 on vLLM-Omni: Serving a 482B MoE Diffusion Model](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 9.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** Sand.ai’s 482B-parameter MAGI-2 diffusion transformer denoises video and stereo audio jointly; its middle 36 layers use a multi-head latent MoE in which 16 routing heads each select eight of 256 experts, making expert memory and long-context attention the serving bottlenecks.

**「Solution」** vLLM-Omni’s day-zero support shards experts by routing head: with eight-way Ulysses each GPU owns two heads and their 512 experts, while all-to-all exchanges before selection and after reduction keep each payload to one 512-element vector per head per token. FlashInfer groups token rows by expert and batches matrix multiplies; on eight B300s, switching routed experts from BF16 to NVFP4 cut peak GPU memory from 173.42 to 89.41 GiB, while one café-clip run moved only from 113.36 to 111.58 seconds, with RGB error rising from 1.44 to 7.23 and audio unscored. Sol-Attn approximates video-only blocks while keeping audio, text, and reference blocks dense, reaching about 3.5× operator speedup at 93,795 tokens on RTX GPUs, though B300 video runs stayed dense; on B200, keeping 22 rather than 8 layers resident cut weight traffic 43.6% but saved only 16.9 ms per 40-layer pass while adding 608.7 ms of initial copying.

**「Takeaway」** The report shows that serving a frontier MoE diffusion model requires aligning head-sharded routing, precision, sparse attention, and offload with the bottleneck, while measuring their memory, latency, and quality tradeoffs. Its single-run timings and limited validation make the gains preliminary.

**Tags**: `#MoE diffusion`, `#LLM inference optimization`, `#quantization`, `#distributed inference`, `#GPU memory`

---

<a id="item-tech-blog-2"></a>
### [Full-Duplex Tool Calling in MiniCPM-o 5.5](https://vllm.ai/blog/2026-12-29-minicpm-o-5-5) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** In vLLM-Omni’s realtime sessions, MiniCPM-o 5.5 decides for each second of input whether to speak, call a tool, both, or neither, so a client that waits for the first audio chunk before checking for tool calls can miss a request entirely.

**「Solution」** MiniCPM-o 5.5’s OmniAgent-Flow splits each unit’s output into two slots: the Thinker fills a spoken slot with text to synthesize or a Listen decision, then a non-spoken slot with reasoning and tool calls, and only spoken text and hidden states reach the Talker. Tool calls can span input units: fragments are retained server-side, completed calls are schema-validated and assigned a call\_id, and the client executes them asynchronously while continuing to stream audio; results return with the same call\_id and can affect later replies but not speech already generated. Media accounting explains the cost: one 720p frame plus one second of 16 kHz audio becomes 76 embeddings and 84 positions including slot markers, and only ten full-attention layers grow a KV cache, at 20 KiB per position or about 89 MiB per minute of media, while 40 layers of 256 routed experts occupy 60 GiB. OpenBMB reports 42.8% Action Pass@1 and 37.0% Task Pass@1 over 100 tasks and three runs; at the time of writing the checkpoint was forthcoming, and local serving required two 80 GB H100s with TP2, splitting the Thinker and placing the Talker and vocoder separately.

**「Takeaway」** Full-duplex tool calling works only when tool execution overlaps with listening and speech, and the slot protocol makes that possible while keeping generated audio and non-spoken actions separate. The concrete resource numbers show that serving it is a multi-GPU systems problem, not just a model feature.

**Tags**: `#full-duplex`, `#tool-calling`, `#vLLM-Omni`, `#streaming-audio`, `#MiniCPM-o`

---

<a id="item-tech-blog-3"></a>
### [vime v0.4.0: Faster, More Reliable RL Training](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** In asynchronous reinforcement learning \(RL\), rollout generation and policy updates must stay coordinated as clusters grow: a single worker can bottleneck scheduling, while synchronizing full weights after every update can dominate step time.

**「Solution」** vime v0.4.0 tackles these bottlenecks with distributed fully asynchronous rollout, spreading scheduling, scoring, and filtering across Ray nodes while a global scheduler assembles batches; PipelineRL pauses decoding during weight updates and retains request state and KV cache. In a GRPO run on 2×16 NPUs with Qwen3.5-35B-A3B, rollout time per step fell from 451.65 s to 383.24 s \(−15.15%\) and end-to-end throughput rose by 19.22%, to 6,648 tokens/s. For weight updates, vime integrates vLLM’s Weight Transfer framework and sparse delta synchronization: Megatron workers compare local shards bit for bit against a snapshot and send only changed values and indices. On Qwen3-30B-A3B, average payload per update dropped from 56.87 GiB to 0.38 GiB \(−99.33%\) and synchronization time from 31.63 s to 12.58 s \(−60.2%\) across the three updates after the initial sync, though transfers remain unpacked. Online training of DSpark and EAGLE3 draft models also improves speculative decoding; across 30 GRPO rounds on Qwen3-30B-A3B over 8 GPUs, DSpark cut mean rollout time 2.02× and full step time 1.21×. The release adds train-rollout consistency tools \(Weight Checker, Trace Replay, Score Centering\), recovery features, and native Ascend NPU support with ROCm improvements.

**「Takeaway」** vime’s results suggest that scaling RL training depends on optimizing the whole loop—scheduling, weight transport, draft-model freshness, and train-rollout consistency—not generation alone; the gains are substantial but measured on specific model and benchmark configurations.

**Tags**: `#RL training`, `#vLLM`, `#speculative decoding`, `#weight synchronization`, `#distributed systems`

---

## Financial News

<a id="item-finance-news-1"></a>
### [CNBC's 2026 market review: S&amp;P 500 record, Fed hikes and an oil shock](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 7.0/10

CNBC's year-end review of 2026 markets said the S&amp;P 500 rose more than 20% from its March low to a record closing high of 7,818.93 on Oct. 6 before entering a correction in November. The review said the Federal Reserve raised rates twice, ending the year with a benchmark range of 4.00%-4.25%, as inflation remained above its 2% target.

rss · CNBC Finance · Dec 28, 17:31

**「Background」** The September increase was the Fed's first rate hike since 2023, and it came after Kevin Warsh took over as chair in May 2026.

**「Impact」** U.S. drivers still paid more at the pump: gasoline averaged $3.35 a gallon on Christmas Eve, 50 cents above a year earlier, according to AAA, after the Iran war disrupted Strait of Hormuz shipping.

**Tags**: `#markets`, `#monetary-policy`, `#AI-capex`, `#oil-shock`, `#bitcoin`

---

<a id="item-finance-news-2"></a>
### [Ant Group-incubated AI firm RobbyAnt raises 6 billion yuan in Series A](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 7.0/10

RobbyAnt, an AI company incubated by Ant Group, said it raised 6 billion yuan \(about $840 million\) in a Series A round from more than 20 strategic and financial investors; it did not disclose a valuation. The company said the proceeds will mainly fund further development of embodied-native foundation models and accelerate commercial deployment.

telegram · zaihuapd · Dec 29, 05:18

**「Background」** Formally Shanghai Ant Lingbo Technology, RobbyAnt is an Ant Group subsidiary that builds foundation models for robots, a field known as embodied AI.

<details><summary>References</summary>
<ul>
<li><a href="https://aiwiki.ai/wiki/robbyant_ant_group">Robbyant ( Ant Group ) | AI Wiki</a></li>
<li><a href="https://embodiedaifrontier.com/companies/robbyant/">Robbyant : Suppliers, Investors | The Frontier of Embodied AI</a></li>

</ul>
</details>

**Tags**: `#AI`, `#robotics`, `#venture financing`, `#China tech`, `#Ant Group`

---
{% endraw %}
