---
layout: default
title: "Horizon Summary: 2026-12-09 (EN)"
date: 2026-12-09
lang: en
---

> From 39 items, 12 important content pieces were selected

---

**Technology News**
1. [vLLM v0.35.0 Adds New Model Support and Performance Gains Across NVIDIA and AMD](#item-tech-news-1) ⭐️ 8.0/10
2. [Donald Knuth&\#x27;s Lecture &\#x27;Claude and The Art of Computer Programming&\#x27; Draws Discussion](#item-tech-news-2) ⭐️ 8.0/10
3. [HashiCorp Discloses CI Systems Breach with Stolen Release Keys](#item-tech-news-3) ⭐️ 8.0/10
4. [ChatGPT&\#x27;s &\#x27;dots&\#x27; get their own email addresses with dotmail](#item-tech-news-4) ⭐️ 8.0/10
5. [Google&\#x27;s Anneal brings Lean 4 formal verification to Rust programs \(alpha\)](#item-tech-news-5) ⭐️ 7.0/10
6. [Niantic Spatial announces Vega for city-scale 3D reconstruction](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenRouter&\#x27;s 2026 State of AI Report Draws Traffic and Coverage Caveats](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic Adds Usage Policy Updates and Cryptanalysis Safeguards](#item-tech-news-8) ⭐️ 7.0/10
9. [The EU is sneaking Chat Control through the backdoor](#item-tech-news-9) ⭐️ 7.0/10
10. [dbshare.town publishes SQLite databases via AT Protocol and Bluesky](#item-tech-news-10) ⭐️ 7.0/10
11. [字节跳动调整组织架构，CEO 梁汝波兼任大模型部门负责人](#item-tech-news-11) ⭐️ 7.0/10

**Financial News**
1. [国内首个智驾险在北京试点落地，首批覆盖小米、理想等八家车企](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [vLLM v0.35.0 Adds New Model Support and Performance Gains Across NVIDIA and AMD](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) ⭐️ 8.0/10

vLLM v0.35.0 is a large community release with 1,709 commits from 571 contributors \(193 of them new\), adding support for many new models including Kimi K3.1 Pro, Tencent HY4/HY4 Flash, Thinking Machines Inkling 2 \(594B-A17B with 1M context\), NVIDIA Nemotron variants, and DeepSeek-V4.1 on A100 and H100. The release moves all Docker images to Python 3.14, bumps the default CUDA build to 13.2.1, and upgrades ROCm images to ROCm 10.1. It also ships measured performance improvements, such as a 27.0% end-to-end throughput gain for GLM-5.3-Flash on GB300 via the latency\_specialized path and a 2.16x faster decode step for DeepSeek-V4.1-Flash on 8x MI300X with the monokernel flag. Breaking changes include removal of Mamba1 models, the lm-format-enforcer backend, and several model families, with legacy gRPC server, api\_server, run\_batch, and the TorchAO quantization backend deprecated for removal in v0.37.0.

github · khluu · Dec 8, 11:07

**「Background」** vLLM is an open-source LLM inference and serving engine widely used to deploy large models behind OpenAI-compatible APIs, with releases that bundle support for newly released models alongside hardware-specific kernel optimizations for NVIDIA CUDA and AMD ROCm GPUs. Because model authors frequently ship architectures that need custom attention, quantization, or speculative-decoding code before they can be served efficiently, each vLLM release typically determines how quickly new models like Kimi K3.1 Pro or DeepSeek-V4.1 become practically deployable on specific GPU generations. This v0.35.0 release also continues the project&\#x27;s periodic platform refreshes, moving its default Docker images from Python 3.12 to Python 3.14 and from CUDA 13.0 to CUDA 13.2.1, which affects which base environments deployments inherit.

**「Impact」** Operators upgrading to v0.35.0 should review the removals before deploying: Mamba1 models, DBRX, TeleChat2/3, TeleFLM, OpenPangu-VL, and JinaEmbeddingsV5Model no longer work, embedding/lm\_head LoRA is now opt-in, and flags such as --disable-cascade-attn and --mamba-cache-mode have been removed. Deployments relying on the deprecated legacy grpc\_server, api\_server, run\_batch entry points, or the TorchAO quantization backend should plan migration before v0.37.0. Install paths are unchanged for CUDA users \(pip install vllm\), while ROCm users need the dedicated ROCm 10.1 wheel index or the vllm-openai-rocm Docker image.

**Tags**: `#llm-inference`, `#vllm`, `#open-source`, `#model-serving`, `#hardware-support`

---

<a id="item-tech-news-2"></a>
### [Donald Knuth&\#x27;s Lecture &\#x27;Claude and The Art of Computer Programming&\#x27; Draws Discussion](https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end) ⭐️ 8.0/10

A LessWrong write-up published December 8, 2026 covers Donald Knuth&\#x27;s lecture &\#x27;Claude and The Art of Computer Programming,&\#x27; which examines what AI means for the future of human programming and his long-running work on The Art of Computer Programming. The item, shared on Hacker News, drew substantial engagement \(832 points and 559 comments\), though the full lecture text was not available for verification here. According to details quoted in the discussion, the lecture was held in Stanford&\#x27;s Huang Engineering Center&\#x27;s NVIDIA Auditorium rather than the computer science building. The write-up reportedly frames human programmers as acting &\#x27;as the corresponding secretaries for their bots,&\#x27; suggesting a supervisory rather than hands-on role for people in an AI-assisted future.

hackernews · encyclopedism · Dec 8, 14:48 · [Discussion](https://news.ycombinator.com/item?id=50809071)

**「Background」** Donald Knuth, the Stanford computer scientist best known for his decades-long work on The Art of Computer Programming, delivers an annual Christmas Lecture, and this year&\#x27;s installment was titled &quot;Claude and The Art of Computer Programming.&quot; The lecture&\#x27;s framing matters because the ongoing maintenance of TAOCP has long depended on readers sending Knuth corrections, a process he has reportedly paused as the volume of error reports has grown. Understanding the lecture therefore requires knowing both Knuth&\#x27;s role as a singular craftsman-author and the AI systems, such as Anthropic&\#x27;s Claude, that his title invokes.

**「Readers weigh the end of human programming」** Commenters engaged more with the piece&\#x27;s framing than with settled conclusions: tejohnso praised the writing itself as extraordinarily skillful, while ilaksh took up the hypothetical that human programming — and human intellectual effort generally — may be nearing irrelevance, asking what level of AI assistance could be safe. squeedles offered an analogy comparing Knuth and The Art of Computer Programming to an old master watching the arrival of new art movements, hoping the best of them could see &\#x27;something interesting&\#x27; in the new techniques, and w10-1 argued that leadership and alignment with project invariants become more essential, not less, as AI takes on more of the doing.

<details><summary>References</summary>
<ul>
<li><a href="https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end">Donald Knuth , Near The End — LessWrong</a></li>
<li><a href="https://dzen.ru/a/axgwG-5jagClXuvp">Дональд Кнут поставил приём поправок к книгам на паузу | Дзен</a></li>

</ul>
</details>

**Tags**: `#donald-knuth`, `#artificial-intelligence`, `#programming`, `#llm`, `#computer-science`

---

<a id="item-tech-news-3"></a>
### [HashiCorp Discloses CI Systems Breach with Stolen Release Keys](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) ⭐️ 8.0/10

HashiCorp disclosed a security incident \(HCSEC-2026-64\) in which attackers compromised its CI systems and stole release keys, as part of a broader campaign that also targeted other companies. The disclosure was published on HashiCorp&\#x27;s Discuss forum on December 8, 2026, and shared indicators of compromise were circulated in the accompanying community discussion. The source content itself was not available, so details such as which products&\#x27; release keys were affected and what remediation HashiCorp has taken could not be confirmed from the primary source.

hackernews · Arqu · Dec 8, 12:57 · [Discussion](https://news.ycombinator.com/item?id=50807594)

**「Background」** HashiCorp builds widely used infrastructure software such as Terraform and Vault, and its continuous integration \(CI\) systems are the pipelines that compile, sign, and publish official releases. When attackers steal release signing keys from such systems, they gain the ability to produce malicious builds that appear authentic, which is why CI/CD compromises are treated as serious supply-chain risks. Commenters noted this incident appears connected to a broader campaign: a user reporting a similar attack on their own company, Gigasheet, over Thanksgiving shared overlapping indicators of compromise \(IOCs\) such as attacker-created accounts on lookalike domains and specific source IP addresses, suggesting the same actor targeted multiple organizations.

**「Impact」** HashiCorp has restricted new software releases after attackers used two compromised bot accounts on December 5 to steal release-signing credentials for Terraform and Vault, creating a supply-chain risk where tampered artifacts could be built, signed, and published under trusted names. Organizations using HashiCorp products should verify artifact signatures and monitor for the shared indicators of compromise, including the domain euploading\[.\]com and IP addresses 147\[.\]161\[.\]246\[.\]254 and 103\[.\]237\[.\]102\[.\]191, as the same attacker has hit other companies such as Gigasheet.

**「Community Discussion」** A commenter from Gigasheet reported that their company was hit by the same attacker over Thanksgiving, observing three matching indicators of compromise — the domain euploading\[.\]com and traffic from IPs 147\[.\]161\[.\]246\[.\]254 and 103\[.\]237\[.\]102\[.\]191 — and shared additional attacker-created login domains for HashiCorp to check. Other commenters debated whether such breaches are becoming a near-weekly trend and asked for practical auditing playbooks to secure small-company web apps on Kubernetes, though these are opinions and questions rather than established facts.

<details><summary>References</summary>
<ul>
<li>Compromised HashiCorp bot accounts exposed release-signing secrets for Terraform and Vault | Mallory</li>
<li>HashiCorp hit by GitHub attack, Terraform and Vault release keys at risk</li>
<li>HashiCorp restricts new software releases after credential theft in its build systems | CyberScoop</li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#hashicorp`, `#incident-response`, `#ci-cd`

---

<a id="item-tech-news-4"></a>
### [ChatGPT&\#x27;s &\#x27;dots&\#x27; get their own email addresses with dotmail](https://x.com/ChatGPT/status/2130424188087533570) ⭐️ 8.0/10

ChatGPT announced dotmail, a feature that gives its custom AI agents, called &\#x27;dots,&\#x27; their own independent email addresses. Users can send tasks to that address, forward messages to it, or CC the dot into an email thread, and the agent will complete the work and reply from its own mailbox. The feature is rolling out to Pro and Business users, while Enterprise users have access in a preview stage. The announcement, shared via a ChatGPT post on X, describes a shipped rollout for paid tiers but does not specify availability timing beyond the tier eligibility.

telegram · zaihuapd · Dec 9, 01:53

**「What are &\#x27;dots&\#x27;?」** Dots are ChatGPT&\#x27;s custom AI agents, which users configure to carry out tasks on their behalf. Until now, such agents were typically triggered inside the ChatGPT app itself; giving each dot its own email address means it can receive assignments, forwarded messages, or CC&\#x27;d threads through email — a channel nearly every business already uses — and reply from that address as if it were a colleague.

**Tags**: `#ChatGPT`, `#AI Agents`, `#Automation`, `#Email Integration`, `#Productivity`

---

<a id="item-tech-news-5"></a>
### [Google&\#x27;s Anneal brings Lean 4 formal verification to Rust programs \(alpha\)](https://github.com/google/anneal) ⭐️ 7.0/10

Google has released Anneal, an alpha-stage tool for formally verifying Rust programs using proofs written in Lean 4. In the current alpha, specifications live out-of-line in Lean modules, with an untrusted Rust-syntax lowering tool in tools/anneal-spec; first-class inline Rust specification syntax is listed as roadmap work. The project is available on GitHub at google/anneal, but it is early-stage and its specification workflow is still being designed.

hackernews · droidjj · Dec 9, 03:30 · [Discussion](https://news.ycombinator.com/item?id=50818064)

**「Background」** Rust already prevents memory-safety bugs at compile time, but its borrow checker does not prove deeper correctness properties, which is where formal verification—writing mathematical proofs that code meets a specification—comes in. Lean 4 is an interactive theorem prover and programming language well suited to expressing such proofs, and it is not new to Rust verification: the Aeneas project already translates Rust code into Lean and other proof assistants for this purpose. Anneal follows this line, aiming to extend verification to Rust code, including unsafe blocks where the compiler&\#x27;s built-in guarantees do not apply.

**「Specification Workflow Constraint」** Rust teams evaluating Anneal must currently keep specifications in separate Lean modules and rely on an untrusted Rust-syntax lowering tool; first-class inline Rust specification syntax remains roadmap work. Pilot projects should therefore budget for this split workflow and avoid assuming a stable in-source annotation interface in the alpha release.

**「Discussion: specification design and comparisons」** Commenters focused on the open design questions: Animats noted they could not find a definition of the inline specification language and asked what programmers will actually have to write, such as entry and exit conditions, loop invariants, or struct invariants. gr\_norm asked how Anneal compares to Aeneas, another Rust verification framework for Lean and other proof assistants, while Retro\_Dev questioned whether the same approach could verify less-safe languages like C, and neprotivo suggested combining it with Lean-based SQL verification work to build fully verified stateful Rust applications.

<details><summary>References</summary>
<ul>
<li>Google Open-Sources Anneal to Formally Verify Unsafe Rust Code in Lean 4 | MLQ.ai</li>

</ul>
</details>

**Tags**: `#rust`, `#formal-verification`, `#lean4`, `#program-verification`, `#tools`

---

<a id="item-tech-news-6"></a>
### [Niantic Spatial announces Vega for city-scale 3D reconstruction](https://www.nianticspatial.com/blog/vega) ⭐️ 7.0/10

Niantic Spatial announced Vega, a 3D spatial reconstruction technology relevant to developers working on city-scale mapping, robotics, and spatial AI. Community discussion cited a full-city San Francisco reconstruction, but no release timing, pricing, platform support, or independent performance results were available in the supplied material. The Hacker News post drew 382 points and 91 comments.

hackernews · lnivlac · Dec 8, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50813095)

**「Background」** Niantic Spatial is a San Francisco-based spatial computing and physical AI company that grew out of Niantic, the maker of Pokémon Go, which spent years collecting real-world scan data through its games. Vega, the technology announced here, reconstructs a place as a 3D Gaussian splat — a scene representation made of millions or billions of Gaussians, each with a position, opacity, and color that can shift with the viewing angle — which is why commenters connect it to robotics training, city-scale mapping, and the player data Niantic&\#x27;s games gathered.

**「Vega remains announcement-level for integrators」** Developers and robotics teams cannot yet make integration or compatibility decisions about Vega: the available announcement material specifies no API, release date, hardware requirements, or supported data formats, and the supplied reference material describes only Niantic Spatial&\#x27;s broader 3D spatial model work. The practical action is to treat Vega as a directional claim about city-scale 3D reconstruction and verify capabilities before committing engineering resources, since no shipped, independently measured result is in evidence.

**「Community discussion」** A substantive thread asked whether Vega can support real-time updates when a physical space changes, how quickly robots could remap and share updates, and whether streaming level-of-detail would make city-scale reconstructions renderable on client devices. Other commenters raised concerns that game-player data could train AI models used for military purposes, while some hoped the technique would improve large-scale game-world simulation.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Niantic_Spatial">Niantic Spatial - Wikipedia</a></li>
<li><a href="https://www.nianticspatial.com/blog/vega">Introducing Vega | Niantic Spatial , Inc.</a></li>
<li><a href="https://en.wikipedia.org/wiki/Niantic_Spatial">Niantic Spatial - Wikipedia</a></li>
<li><a href="https://www.edgepedia.org/niantic-spatial">Niantic Spatial — Edgepedia</a></li>
<li><a href="https://www.nianticspatial.com/">Real-world foundation models for physical AI | Niantic Spatial , Inc.</a></li>

</ul>
</details>

**Tags**: `#3D reconstruction`, `#spatial AI`, `#computer vision`, `#robotics`, `#geospatial`

---

<a id="item-tech-news-7"></a>
### [OpenRouter&\#x27;s 2026 State of AI Report Draws Traffic and Coverage Caveats](https://openrouter.ai/state-of-ai/2026) ⭐️ 7.0/10

OpenRouter has published its 2026 State of AI report, an annual market analysis covering token volumes, enterprise adoption, and model-switching trends. The report cites figures such as roughly 250 trillion tokens per week at peak on OpenRouter, and notes that 57% of enterprises used more tokens in November than in June while nearly a third saw spending fall. The discussion on Hacker News drew substantial engagement, with commenters treating the data as useful but emphasizing that it reflects only OpenRouter&\#x27;s slice of the overall AI market.

hackernews · vinhnx · Dec 8, 17:00 · [Discussion](https://news.ycombinator.com/item?id=50810899)

**「Background」** OpenRouter is an API routing service that lets developers access many AI models through one interface, so its annual State of AI report reflects traffic on its platform rather than the whole AI market. The 2026 edition reports that token volume grew roughly 25-fold year over year, from 5.4 trillion tokens in the first week of December 2025 to 250 trillion tokens in the last full week of November 2026, totaling about 3.13 quadrillion tokens for the year. Commenters caution that this is only a partial view: a majority of global traffic still flows directly through Anthropic and OpenAI, so extrapolating market-wide conclusions from OpenRouter data can be misleading.

**「Reading the numbers with care」** Organizations using the report for market sizing should treat its figures as a partial view: one commenter contrasted OpenRouter&\#x27;s roughly 250 trillion tokens per week with an estimated 490 trillion tokens per day across the whole market, noting that most traffic still flows directly through Anthropic and OpenAI. The reported divergence between rising token volume and flat or falling spend — which the commenter says is corroborated by other trackers such as the Ramp AI index — suggests cost-per-output is falling even as usage grows.

**「Community caveats」** Commenters broadly found the data useful but flagged its limited coverage, with one arguing the overall market operates at a higher order of magnitude than OpenRouter&\#x27;s view. Others offered explanations for the large token counts attributed to open models, including the verbosity of Chinese models&\#x27; repeated tool calls, and one commenter computed that 3.1 quadrillion tokens per year amounts to only about 95 million tokens per second globally — roughly 1,000 agentic requests per second.

<details><summary>References</summary>
<ul>
<li>State of AI 2026 | OpenRouter</li>
<li>What 3.13 quadrillion tokens processed on OpenRouter show about the AI economy in 2026</li>
<li>OpenRouter Reports 25-Fold Token Growth as Agent Use Surges – Unite.AI</li>

</ul>
</details>

**Tags**: `#ai-industry`, `#market-analysis`, `#llm`, `#open-source`, `#trends`

---

<a id="item-tech-news-8"></a>
### [Anthropic Adds Usage Policy Updates and Cryptanalysis Safeguards](https://claude.com/changelog/cyber-safeguards-cryptanalysis) ⭐️ 7.0/10

Anthropic announced updates to its usage policy and new cyber safeguards that restrict model capabilities related to cryptanalysis, per its official changelog. The change applies to users of Claude models attempting cryptanalysis-related work, though the changelog&\#x27;s specific technical thresholds are not detailed in the available source. The announcement prompted active debate on Hacker News about whether such restrictions impede legitimate cryptography and number theory research.

hackernews · meetpateltech · Dec 8, 17:19 · [Discussion](https://news.ycombinator.com/item?id=50811208)

**「Background」** Anthropic had already published a revised Usage Policy on October 8, 2026, which summarized the company&\#x27;s broader policy changes at that time. The December 8 changelog extends that policy work with safeguards aimed specifically at cryptanalysis, and third-party reporting notes that even verified cybersecurity users are not exempt from the new restrictions.

**「Impact on researchers」** Cryptography and security researchers using Claude may encounter refusals on cryptanalysis-adjacent tasks, and some commenters report that other providers&\#x27; models are similarly constrained. One commenter who tested number theory topics \(elliptic curves, class groups, isogeny graphs\) on Opus 5.5 reported none were blocked, suggesting the safeguards may be narrower than feared, though this is anecdotal. Researchers concerned about access may need to verify which specific tasks trigger restrictions or use alternative tools.

**「Community reaction」** Discussion on Hacker News centered on whether the restrictions overreach into legitimate research. One commenter argued the trend extends beyond Anthropic, citing MiniMax-M4 as evidence that even open Chinese models are limiting such capabilities, framing it as a broader nationalization of AI capabilities for security reasons; another commenter&\#x27;s hands-on testing suggested common number-theory research tasks remain unblocked on Opus 5.5.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/2026-usage-policy-update">2026 Usage Policy update \ Anthropic</a></li>
<li><a href="https://polandinsight.com/anthropic-claude-cryptanalysis-usage-policy-safeguards-december-2026/">Anthropic prohibits using Claude to develop cryptographic attacks...</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#AI policy`, `#cryptography`, `#cybersecurity`, `#model restrictions`

---

<a id="item-tech-news-9"></a>
### [The EU is sneaking Chat Control through the backdoor](https://www.thomasfazi.com/p/the-eu-is-sneaking-mass-surveillance) ⭐️ 7.0/10

Analysis of the EU&\#x27;s ongoing &\#x27;Chat Control&\#x27; legislative efforts, which critics argue would mandate indiscriminate scanning of private communications, with the latest trilogue ending without agreement.

hackernews · iamnothere · Dec 8, 16:59 · [Discussion](https://news.ycombinator.com/item?id=50810882)

**Tags**: `#privacy`, `#encryption`, `#eu-regulation`, `#surveillance`, `#policy`

---

<a id="item-tech-news-10"></a>
### [dbshare.town publishes SQLite databases via AT Protocol and Bluesky](https://simonwillison.net/2026/Dec/9/dbshare-town/) ⭐️ 7.0/10

dbshare.town is a new platform that leverages Bluesky&\#x27;s AT Protocol to host and share public and private SQLite databases, utilizing the new Spaces mechanism for privacy.

rss · Simon Willison · Dec 9, 04:01

**Tags**: `#SQLite`, `#AT Protocol`, `#Bluesky`, `#Open Source`, `#Distributed Systems`

---

<a id="item-tech-news-11"></a>
### [字节跳动调整组织架构，CEO 梁汝波兼任大模型部门负责人](https://www.ithome.com/1/038/841.htm) ⭐️ 7.0/10

ByteDance announced a reorganization in which CEO Liang Rubo will personally head its Seed large model division, consolidating product and AI teams to strengthen product and technology functions.

telegram · zaihuapd · Dec 9, 02:23

**Tags**: `#ByteDance`, `#organizational-restructuring`, `#large-language-models`, `#AI-industry`, `#Seed`

---

## Financial News

<a id="item-finance-news-1"></a>
### [国内首个智驾险在北京试点落地，首批覆盖小米、理想等八家车企](https://tech.ifeng.com/c/8yh3zWp9sHw?hl=zh-CN) ⭐️ 7.0/10

China&\#x27;s first intelligent connected vehicle insurance pilot launched in Beijing, with 15 insurers covering 372 models from eight automakers including Xiaomi, Li Auto, and NIO, extending coverage to assisted-driving, parking, charging, and OTA scenarios.

telegram · zaihuapd · Dec 8, 12:22

**Tags**: `#智能驾驶保险`, `#北京试点`, `#新能源汽车`, `#车险行业`, `#政策落地`

---