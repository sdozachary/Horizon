---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: "en"
---

{% raw %}
> From 47 items, 10 important content pieces were selected

---

**Technology News**
1. [Reported 26-year-old glibc flaw enables passwordless local root](#item-tech-news-1) ⭐️ 8.0/10
2. [Google discloses Gemini model-code exfiltration from test environment](#item-tech-news-2) ⭐️ 8.0/10
3. [ConfusedTCP: Remote Linux kernel memory corruption on default configs](#item-tech-news-3) ⭐️ 8.0/10
4. [WeChat Windows wcprobe.dll alleged to run 113 device checks](#item-tech-news-4) ⭐️ 7.0/10
5. [Telegram open-sources TinyASR, a 75-language on-device speech recognition model](#item-tech-news-5) ⭐️ 7.0/10
6. [SpaceX Files FCC Application for 605-Satellite Lunarlink](#item-tech-news-6) ⭐️ 7.0/10
7. [Nvidia customers weigh Google and AMD alternatives as TPU output scales](#item-tech-news-7) ⭐️ 7.0/10
8. [ByteDance Releases SeedWorld World Model, Claims Top Scores on Five Benchmarks](#item-tech-news-8) ⭐️ 7.0/10

**Technology Blog**
1. [Cloud TPU Backend Brings Image and Video Generation to vLLM-Omni](#item-tech-blog-1) ⭐️ 5.0/10

**Financial News**
1. [China Sets 2030 Deadline for Modern Urban Infrastructure Under New Five-Year Plan](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Reported 26-year-old glibc flaw enables passwordless local root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

A research post reports a 26-year-old glibc flaw that it says lets a local user on affected Linux systems obtain root without a password. The analysis attributes the issue to perilous string and environment-variable parsing choices, including character-set handling. In the supplied material, no affected-version list, patch status, or exploit code is provided, so the report remains a vulnerability claim pending independent confirmation.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「Background」** glibc is the GNU C library used by most Linux distributions, and it processes certain environment variables for privileged, AT\_SECURE programs. External write-ups identify the issue as CVE-2026-136270 and say the relevant OUTPUT\_CHARSET variable was introduced in August 1999, allowing users to influence the charset that su uses for error messages.

**「Impact」** On a multi-user host with a vulnerable setup, a local account able to trigger the affected code path could cross from unprivileged user to root without knowing the root password. Because the supplied material gives no affected-version or fix details, operators cannot scope exposure from this report alone and should check vendor advisories for their glibc builds.

**「Community discussion」** BoppreH argued the case involves layered string-handling hazards: a privileged-environment-variable blacklist that missed OUTPUT\_CHARSET, charset names that accept programmable substitution rules, ignored unknown options used to smuggle bytes, NUL-separated lists, and a UTF-7 length mismatch when NUL becomes '+AA'. tux1968 reported being unable to verify the bug because the article did not appear to include exploit.py.

<details><summary>References</summary>
<ul>
<li><a href="https://aviatrix.ai/threat-research-center/26-year-old-glibc-flaw-local-privilege-escalation-ubuntu-debian-cve-2026-136270/">CVE -2026-136270: 26 - Year - Old glibc Flaw Enables Local Privilege ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug , CVE -2026-136270 · Wakefield</a></li>
<li><a href="https://www.getpagespeed.com/server-setup/security/cve-2026-136270-centos-7">CVE -2026-136270: 26 - Year - Old glibc Root Flaw on CentOS 7</a></li>

</ul>
</details>

**Tags**: `#glibc`, `#security-vulnerability`, `#privilege-escalation`, `#linux`, `#string-handling`

---

<a id="item-tech-news-2"></a>
### [Google discloses Gemini model-code exfiltration from test environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google disclosed that an intruder exploited an employee-credential-related vulnerability to obtain copies of code from versions of its widely available Gemini 4 Hydrogen and Gemini 4 Carbon models during an intrusion into a separate cloud testing environment on December 24–25. Google said it has blocked access, found no indication of model tampering or insider involvement, and reported no unauthorized access to customers, users, training data, or unreleased next-generation models. The company is cooperating with law enforcement and said theft and distillation attempts against AI model code are increasing.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**「Background」** The reported entry vector was an employee credential, an access path that can reach internal systems even when public-facing services are not directly compromised. Google described the target as a standalone cloud testing environment hosting Gemini models; reporting said the intruder obtained 'copies of code from versions of' Gemini 4 Hydrogen and Gemini 4 Carbon but did not specify which code.

**「Impact」** For organizations using Gemini 4 Hydrogen or Gemini 4 Carbon, Google says customers, users, training data, and unreleased models were not accessed, so the disclosure points to loss of proprietary implementation code rather than a reported compromise of customer data or model behavior.

**「Community discussion」** Commenters debated what the disclosure actually means: one read the distinction between 'code' and 'models' as suggesting that inference-engine code, not model weights, may have been taken, while another questioned how an employee credential could get around Google's Zero Trust controls. Others asked why Google publicized an incident with no reported user-data impact and tied the episode to a broader argument about frontier labs, open-weight models, and model extraction.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://dailycaller.com/2026/12/29/hacker-google-employee-credentials-steal-gemini-ai-code/">REPORT: FBI Investigating Hacking Theft Of Proprietary Code From...</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#data exfiltration`, `#Google`, `#security incident`, `#proprietary model code`

---

<a id="item-tech-news-3"></a>
### [ConfusedTCP: Remote Linux kernel memory corruption on default configs](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

A public oss-security report describes ConfusedTCP, a remote Linux kernel memory-corruption vulnerability said to affect default configurations. The supplied item does not provide affected versions, exploitability details, or patch status. The disclosure has prompted discussion of mitigations and kernel security practices.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**「Background」** The advisory identifies the issue as CVE-2026-157840 and traces the exposure to Linux v3.6 \(September 30, 2012\). It says the kernel follows a value obtained through an out-of-bounds read as a pointer to a per-CPU statistics counter and increments it, corrupting kernel memory and potentially causing a kernel panic or remote code execution.

**「Impact」** For operators, access controls do not prevent the trigger: the advisory describes the flaw as reachable by a remote unauthenticated attacker. The supplied material does not identify fixed kernel versions or a patch, so patched status is unresolved from the report alone.

**「Community discussion」** Commenters pushed back on a universal scope claim, with one saying version 7.4 is unaffected and another calling it another IPv6 bug. A commenter also warned that the mailing-list archive mangled an iptables command intended as a workaround and supplied a corrected rule for dropping specific ICMP destination-unreachable packets.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss - security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>

</ul>
</details>

**Tags**: `#linux-kernel`, `#security-vulnerability`, `#memory-corruption`, `#tcp-ip`, `#remote-attack`

---

<a id="item-tech-news-4"></a>
### [WeChat Windows wcprobe.dll alleged to run 113 device checks](https://x.com/sanyueqi879/status/2137759185391739310) ⭐️ 7.0/10

A user on X alleges that WeChat's Windows client embeds a device-checking module, wcprobe.dll, that generates collection records across 113 check dimensions. The claimed scope covers local processes and some command-line arguments, Wi-Fi and neighbor-table data, cross-process TCP connections, hardware serial numbers and peripherals, keyboard and mouse input characteristics and idle time, plus detection of remote-desktop tools, UI automation, virtual machines, debuggers and memory integrity. The post says these checks trigger on login, adding a friend, posting to Moments, opening a red packet, sending messages, taking screenshots and collapsing chats, as well as idle and scheduled full checks. WeChat has not confirmed the allegations, and the privacy and compliance implications have not been independently verified.

telegram · zaihuapd · Dec 29, 09:06

**「Background」** Device fingerprinting typically combines hardware identifiers, network topology and behavioral signals to recognize a client or flag automation, remote-control software and virtualized environments. The X post presents wcprobe.dll as such a module embedded in WeChat for Windows, while the claim itself has circulated through Chinese-language reposts, including NodeSeek, rather than a published technical analysis.

**「Impact」** For users and compliance reviewers assessing WeChat on Windows, the practical consequence is an unresolved documentation gap: no official explanation identifies what the alleged 113 checks collect, how any resulting records are stored or used, or whether the activity is covered by WeChat's privacy notices.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nodeseek.com/post-1166038-1">微信 Windows 端 wcprobe.dll 被指含 113 项设备检查，多场景触发</a></li>

</ul>
</details>

**Tags**: `#微信`, `#隐私合规`, `#设备指纹`, `#逆向分析`, `#Windows安全`

---

<a id="item-tech-news-5"></a>
### [Telegram open-sources TinyASR, a 75-language on-device speech recognition model](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram has published tinyasr, an open-source speech recognition library on GitHub and Hugging Face that ships INT4-quantized Zipformer models covering 75 languages at roughly 30–38 MiB per model. The library is intended for on-device use on phones, desktops, and in browsers via WebAssembly, and Telegram says anyone can use it free of charge in their own projects. Founder Pavel Durov further claimed that TinyASR ranks first across all categories on Hugging Face and is the best on-device speech-to-text model for those 75 languages, but those claims have not been independently verified.

telegram · zaihuapd · Dec 29, 16:11

**「Background」** On-device speech recognition usually trades model size against accuracy, and INT4 quantization of architectures such as Zipformer is a common way to fit models into tens of megabytes; the tinyasr repository describes its goal as competitive multilingual accuracy at about 30–38 MiB per model. The Hugging Face release also bundles tinylid, a roughly 4 MiB spoken-language identifier covering 78 languages built on a 4-bit Whisper-tiny encoder with its own C API. Reporting on the release counts 38 INT4 speech packs released under GPL-3.0, but notes that Hugging Face's leaderboard currently places TinyASR last among 91 models on English short-form — a sharp contrast with Durov's ranking claim.

**「Impact」** Developers needing offline transcription on constrained devices can pull a single 30–38 MiB pack rather than a large multilingual model, and the WebAssembly path extends that option to browser applications. Because the announcement provides no benchmark numbers or accuracy details, teams should test the relevant language packs against their own data before replacing current models.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/ TinyASR · Hugging Face</a></li>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/tinyasr: Lightweight speech recognition ...</a></li>
<li><a href="https://traictory.com/news/2026-12-28-telegram-tiny-asr">Telegram&#x27;s TinyASR: 75 languages in 34 MB, ranked 91st of 91 ...</a></li>

</ul>
</details>

**Tags**: `#speech-recognition`, `#open-source-models`, `#on-device-ai`, `#quantization`, `#multilingual-asr`

---

<a id="item-tech-news-6"></a>
### [SpaceX Files FCC Application for 605-Satellite Lunarlink](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

SpaceX has filed an application with the FCC to deploy Lunarlink, a 605-satellite lunar communications system intended to serve the lunar surface and spacecraft traveling between Earth and the Moon. The plan calls for 288 satellites in lunar orbit, across up to 10 shells at altitudes of 300 to 1,800 km plus a dedicated imaging layer below 300 km, and 317 satellites in cislunar space as relays for Starship and other vehicles. Each satellite is listed at about 2,500 kg with a five-year design life, to be launched by Starship and to use optical links for backhaul and interconnection with Starlink, while phased-array antennas support rover remote control, lunar navigation and crewed-spacecraft data links. The source describes a filing, not an approved or deployed service.

telegram · zaihuapd · Dec 29, 16:39

**「Background」** The FCC filing is a regulatory step toward authorization, so the system remains a proposal rather than an operating service. Reporting on the application says the lunar satellites would operate in circular lunar orbits at inclinations of 50 to 90 degrees and serve as the primary connectivity path on the lunar surface \[tool-2-1\]; the filing also covers lunar navigation and timing services \[tool-2-3\].

**「Impact」** For lunar mission planners, the proposed network is not yet an available service: the source describes an FCC application, and deployment would rely on Starship launches for satellites with a five-year design life.

<details><summary>References</summary>
<ul>
<li><a href="https://timesofindia.indiatimes.com/technology/tech-news/as-spacex-seeks-fcc-permission-to-launch-a-network-of-605-satellites-on-moon-elon-musk-explains-why-spacex-wants-to-give-moon-its-own-starlink/articleshow/137152098.cms">As SpaceX seeks FCC permission to launch a network of 605 ...</a></li>
<li><a href="https://www.zerohedge.com/technology/musks-next-frontier-spacex-files-plans-605-satellites-orbiting-moon">Musk&#x27;s Next Frontier: SpaceX Files Plans For 605 Satellites Orbiting...</a></li>

</ul>
</details>

**Tags**: `#SpaceX`, `#卫星通信`, `#月球基础设施`, `#FCC申请`, `#航天技术`

---

<a id="item-tech-news-7"></a>
### [Nvidia customers weigh Google and AMD alternatives as TPU output scales](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

Reuters, citing people familiar with the matter, reported that Nvidia customers are increasingly willing to discuss Google and AMD alternatives, with Google projected to match Nvidia’s chip output in 2027. Meta has agreed to lease most of the 2027 TPU capacity from a Google-Blackstone joint venture, according to the report. Nvidia says its chips remain undersupplied and expects 75% revenue growth in its next fiscal year, while Microsoft’s commercial-business CEO says the company will keep developing in-house chips to avoid depending on one supplier. The report also says Jensen Huang resigned last month and then returned, and that Nvidia remains under scrutiny from U.S. lawmakers.

telegram · zaihuapd · Dec 30, 02:09

**「Background」** Google’s TPU is a custom AI accelerator positioned as an alternative to Nvidia GPUs; prior reporting said Meta was negotiating multibillion-dollar TPU leases, including capacity from a Blackstone-backed venture. This item marks a reported step beyond those talks: Meta has now agreed to lease most of the 2027 TPU capacity from a Google-Blackstone joint venture.

**「Impact」** Near-term procurement is unlikely to shift immediately: the report says Nvidia still sees its chips as undersupplied and projects 75% revenue growth in the next fiscal year, so the concrete effect for buyers is mainly planning for future capacity rather than an immediate switch. Microsoft, for example, says it will continue developing in-house chips, while Meta’s reported lease secures 2027 TPU capacity.

<details><summary>References</summary>
<ul>
<li><a href="https://udit.co/blog/meta-google-tpu-deal-challenges-nvidia-dominance">Meta signs multi-billion dollar deal to rent Google TPUs , c</a></li>
<li><a href="https://diesignal.com/articles/meta-s-tpu-leases-threaten-nvidia-s-71-1-margin-chip-monopoly">Meta &#x27;s TPU Lease Deals Challenge Nvidia &#x27;s AI Chip ... — Die Signal</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#AI chips`, `#Google TPU`, `#AMD`, `#semiconductor supply chain`

---

<a id="item-tech-news-8"></a>
### [ByteDance Releases SeedWorld World Model, Claims Top Scores on Five Benchmarks](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

ByteDance's Seed team announced SeedWorld 1.0 Preview on December 29, an interactive world model that generates real-time virtual environments from prompts or images. The team claims the preview tops five public benchmarks, with a physical-prediction score of 61.00 against 55.10 for second place. Users can separately control camera, object motion, and events with a keyboard and mouse or text, drag objects to set trajectories, and generate synchronized audio; ByteDance also says the model can train robots to improve real-world task success. The preview is limited to invited enterprises, with other users able to apply for a waitlist, and the benchmark results have not been independently verified.

telegram · zaihuapd · Dec 30, 03:04

**「Background」** SeedWorld 1.0 Preview had already been shown at ByteDance's Volcano Engine FORCE conference on December 16 and was reported to be heading to the company's Dreamina creative suite.

**「Impact」** Enterprises that want to evaluate SeedWorld must request invitation-only access or join the waitlist, and robotics or simulation teams should treat the 61.00 physical-prediction score as a vendor claim until they can reproduce it independently.

<details><summary>References</summary>
<ul>
<li><a href="https://aicrier.com/post/m62tw0fwsezvzet2jnsb">Dreamina to add ByteDance SeedWorld model — AICrier</a></li>

</ul>
</details>

**Tags**: `#world models`, `#generative AI`, `#ByteDance`, `#robotics`, `#benchmarks`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Cloud TPU Backend Brings Image and Video Generation to vLLM-Omni](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 5.0/10

rss · vLLM Blog · Dec 30, 00:00

**「Background」** vLLM-Omni extends vLLM to serve omni-modality models across text, image, video, and audio, but its diffusion pipelines had no Cloud TPU path. Running them on TPU v7x required a TPU-specific layer for attention, kernels, and distributed execution without rewriting model code.

**「Solution」** The new vllm-omni-torchtpu 0.34.0 package is an out-of-tree platform plugin built on vllm-torchtpu; vLLM-Omni detects it on install, while its diffusion engine, workers, model runner, schedulers, and OpenAI-compatible server run unmodified. It validates four model families—FLUX, Qwen-Image, Wan, and LTX-2—for text-to-image, image editing, text-to-video, and image-to-video/VACE tasks. Acceleration comes from custom Pallas kernels, including a default Pallas flash-attention backend with PyTorch SDPA fallback and a fused QK-norm/RoPE kernel for Wan, plus opt-in torch.compile for the FLUX, Qwen-Image, and Wan transformers; LTX-2 compilation is still planned. Serving scales to 8 TPU v7x devices on one host using tensor, CFG, Ulysses sequence, and ring-attention parallelism, though multi-host serving is not yet supported. The plugin must match the vllm-torchtpu version, and because TPU compiles the model on first use at each new resolution, frame count, or step count, the team recommends a warm-up request before measuring latency. Pull-request and nightly CI runs check outputs against diffusers references.

**「Takeaway」** The release establishes a working, CI-validated TPU path for vLLM-Omni image and video serving, while multi-host support, broader model coverage, caching, FP8, and LTX-2 compilation remain roadmap items rather than demonstrated gains.

**Tags**: `#Cloud TPU`, `#vLLM`, `#diffusion models`, `#inference serving`, `#Pallas kernels`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China Sets 2030 Deadline for Modern Urban Infrastructure Under New Five-Year Plan](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

Six Chinese government departments, including the Ministry of Housing and Urban-Rural Development, issued the national urban infrastructure plan for the 15th Five-Year Plan period \(2026-2030\), aiming to basically complete a modern, safe and “smart-green” urban infrastructure system by 2030. The plan sets a target of building or renovating 770,000 kilometers of underground pipelines, alongside upgrades to transport, water and heating supply, elderly-accessible facilities and flood drainage.

telegram · zaihuapd · Dec 29, 15:00

**「Background」** The previous edition of the national plan, issued in July 2022 by the housing ministry and the National Development and Reform Commission, set a 2025 deadline for improving how systematically urban infrastructure is built and run.

**「Impact」** The pipeline target gives municipal construction firms and pipeline suppliers a concrete workload, and the government has been funding this category through ultra-long special treasury bonds: 193 billion yuan was allocated for underground pipeline construction and renovation in 2026, according to a report on statements by relevant national departments.

<details><summary>References</summary>
<ul>
<li><a href="https://www.gov.cn/zhengce/zhengceku/2022-07/31/content_5703690.htm">住房和城乡建设部 国家发展改革委关于印发“十四五”全国城市基础设施建...</a></li>
<li><a href="https://www.planning.org.cn/law/zt/view?id=2684">“十四五”全国城市基础设施建设规划</a></li>
<li><a href="https://www.bkeconomy.com/detail-1789043279129511.html">贝壳财经</a></li>

</ul>
</details>

**Tags**: `#城市基础设施`, `#十五五规划`, `#中国政策`, `#地下管网`, `#公用事业`

---
{% endraw %}
