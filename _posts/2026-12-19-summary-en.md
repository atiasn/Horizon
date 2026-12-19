---
layout: default
title: "Horizon Summary: 2026-12-19 (EN)"
date: 2026-12-19
lang: en
---

> From 45 items, 17 important content pieces were selected

---

**Technology News**
1. [Cockroach Labs will make new CockroachDB releases closed source](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI Announces GPT-Live-1.2 Full-Duplex Video](#item-tech-news-2) ⭐️ 8.0/10
3. [Google launches Gemini Helium, claiming Hydrogen-level intelligence with over 40% fewer output tokens](#item-tech-news-3) ⭐️ 8.0/10
4. [Anthropic Releases Rattle, an Early Research Language for Refinement-Based Verification](#item-tech-news-4) ⭐️ 8.0/10
5. [Three bugs documented in Anthropic&\#x27;s verified Rattle parser](#item-tech-news-5) ⭐️ 7.0/10
6. [ATor Helps Seeders Triage Anna&\#x27;s Archive Torrents](#item-tech-news-6) ⭐️ 7.0/10
7. [Muse Glimmer 1.5](#item-tech-news-7) ⭐️ 7.0/10
8. [Redis confirms hijacked GitHub accounts compromised its package signing key](#item-tech-news-8) ⭐️ 7.0/10
9. [chonk.cpp Claims 107.9 Tokens/s for Mistral 5 Nano on RTX 3090](#item-tech-news-9) ⭐️ 7.0/10
10. [Google LiteRT accelerators speed Gemma 4 on desktop NPUs](#item-tech-news-10) ⭐️ 7.0/10
11. [Immich Ships v4.0 Major Release Amid Backup and Encryption Debate](#item-tech-news-11) ⭐️ 7.0/10
12. [Libjpeg-turbo maintainer raises future sustainability concerns](#item-tech-news-12) ⭐️ 7.0/10
13. [Blog Post Examines Why AI Benchmarks Mislead and How to Evaluate Models Rigorously](#item-tech-news-13) ⭐️ 7.0/10
14. [UK tax agency HMRC breached, 8.5 million callers&\#x27; data exposed without notification](#item-tech-news-14) ⭐️ 7.0/10
15. [Anna&\#x27;s Archive reported takedown prompts torrent preservation debate](#item-tech-news-15) ⭐️ 7.0/10
16. [Huawei Targets Over 2 Million AI Chips in 2027 Despite HBM Risk](#item-tech-news-16) ⭐️ 7.0/10

**Financial News**
1. [Nvidia tells cloud customers to vet downstream users and report suspected export-control violations](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Cockroach Labs will make new CockroachDB releases closed source](https://www.cockroachlabs.com/blog/source-code-protection/) ⭐️ 8.0/10

Cockroach Labs announced in a blog post dated December 18, 2026 that future versions of its CockroachDB distributed SQL database will be closed source, ending source-code publication for new releases. According to links shared in the accompanying Hacker News discussion, the last Business Source License release, v23.1.28, was relicensed under Apache 2.0 in April 2026, so that code remains available while subsequent development goes private. Two forks are already established: Oxide maintains a fork of the 22.1 branch, and Cloudflare runs a private fork that engineering manager Josh Howard described as a foundational service behind products including Durable Objects, for which he said he is hiring engineers. The closed-source move is an announced plan rather than a shipped release, and the available material does not specify the exact license terms that will govern future versions.

hackernews · aghuang · Dec 18, 20:50 · [Discussion](https://news.ycombinator.com/item?id=50957123)

**「Background」** CockroachDB has been distributed as source-available software, with some functionality covered by the Business Source License and Community License. Community discussion notes that the last Business Source release, v23.1.28, was relicensed under Apache v2, while Oxide and Cloudflare maintain older or private forks. That prior licensing history makes the announcement about future closed-source versions a change in availability rather than a simple one-time version release.

**「Impact」** Because CockroachDB was source-available, moving new versions to closed source changes the availability model for teams that inspect, build, or patch from source; they may need to stay on an earlier Apache-licensed release or use a fork, while Postgres-compatible tools such as Cloudflare Hyperdrive still support CockroachDB.

**「Community discussion」** Commenters focused on what remains usable, with one user cataloging that v23.1.28 was relicensed under Apache 2.0 in April 2026, that Oxide maintains a 22.1 fork, and that Cloudflare runs a private fork and is hiring engineers for it. On security, one commenter argued that AI-assisted reverse engineering makes closed source a weaker form of security through obscurity, while a self-described professional reverse engineer countered that analyzing binaries is often preferable to reading source and dismissed that concern outright.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/CockroachDB">CockroachDB - Wikipedia</a></li>
<li><a href="https://www.cockroachlabs.com/docs/v24.1/cockroach-version">cockroach version - CockroachDB</a></li>
<li><a href="https://en.wikipedia.org/wiki/CockroachDB">CockroachDB - Wikipedia</a></li>
<li><a href="https://developers.cloudflare.com/hyperdrive/">Overview · Cloudflare Hyperdrive docs</a></li>

</ul>
</details>

**Tags**: `#databases`, `#open-source`, `#licensing`, `#cockroachdb`, `#industry-news`

---

<a id="item-tech-news-2"></a>
### [OpenAI Announces GPT-Live-1.2 Full-Duplex Video](https://openai.com/index/introducing-gpt-live-1-2/) ⭐️ 8.0/10

The reported announcement describes GPT-Live-1.2 as adding full-duplex video to OpenAI’s live conversational model, allowing it to listen, speak, and view simultaneously through camera input and screen sharing on iOS and Android. Community notes also describe API access and a tier split, with paid ChatGPT plans defaulting to GPT-Live-1.2 and Free or Go users receiving a Quip variant.

hackernews · ilkkao · Dec 18, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50953208)

**「From full-duplex voice to full-duplex video」** OpenAI introduced the original GPT-Live on July 8, 2026, built for continuous interaction on a full-duplex architecture: instead of processing a sequence of separate messages, the model continuously processes input while generating output, which at that stage applied to real-time voice. GPT-Live-1.2&\#x27;s &quot;full-duplex video&quot; extends that same simultaneous input-and-output design to video, meaning the model can take in live camera or screen-share footage while still listening and responding, rather than running video through a separate mode.

**「Impact」** For developers and voice-agent builders, the reported h264 video stream and API access make it possible to connect live visual context to tool-using agents, though availability appears tied to account tier, mobile platform support, and the announced product surface.

**「Community Discussion」** One commenter described wiring the model’s h264 video stream into an MCP-based agent for a gaming companion, while others questioned the release’s value, with one user reporting perceived quality regressions in recent OpenAI audio models and another criticizing the unclear product strategy.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-live/">Introducing GPT-Live | OpenAI</a></li>
<li><a href="https://community.openai.com/t/introducing-gpt-live-1-2-with-full-duplex-video/1439661">Introducing GPT‑Live‑1.2 with full-duplex video</a></li>

</ul>
</details>

**Tags**: `#multimodal AI`, `#real-time video`, `#OpenAI`, `#live voice/video agents`, `#Model Context Protocol`

---

<a id="item-tech-news-3"></a>
### [Google launches Gemini Helium, claiming Hydrogen-level intelligence with over 40% fewer output tokens](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 8.0/10

Google announced Gemini Helium, a new model in its Gemini family positioned for high-throughput workloads, parallel sub-agents, and complex multi-step tasks. Google claims that at the default thinking setting Helium reaches Hydrogen&\#x27;s highest intelligence level while producing over 40% fewer output tokens, and that medium-thinking mode cuts costs by an estimated 20-30% in its internal live-coding tests; these are vendor figures, not independently verified results. According to the announcement, the model ships with a 1 million-token context window priced at $1.50 per million input tokens and $7.50 per million output tokens, and is available today through the Gemini API, Google AI Studio, Google Antigravity, Gemini for enterprise, the Gemini app, and Google AI Pro and Ultra subscriptions.

hackernews · \_hmj · Dec 18, 16:33 · [Discussion](https://news.ycombinator.com/item?id=50953587)

**「Background」** Gemini Helium&\#x27;s headline claims are measured against Gemini Hydrogen, the earlier model in Google&\#x27;s element-named Gemini lineup: Google says Helium matches Hydrogen&\#x27;s highest intelligence level at the default thinking setting while emitting over 40% fewer output tokens. The cost and efficiency figures also rest on Gemini&\#x27;s tiered &quot;thinking&quot; settings, which trade reasoning effort for speed and price — Google projects its cheaper medium-thinking mode will cut costs by 20-30% in internal live-coding tests.

**「Impact」** Teams running latency-sensitive, multi-agent applications have a concrete new option to evaluate: the KradleBench maintainer reported on Hacker News that Helium ranked as the best-performing Google model on his Minecraft-based long-horizon multi-agent benchmark, citing its speed-intelligence balance, though this is a single third-party result rather than broad verification. Developers can try Helium immediately in the Gemini API and Google AI Studio, but because Google&\#x27;s 20-30% cost-reduction figure is an internal estimate, teams should measure actual output-token spend on their own workloads before migrating.

**「Community reaction」** Much of the Hacker News thread centered on branding rather than capability: commenters such as charlesabarnes and alexandre\_m said Gemini&\#x27;s naming scheme makes it hard to compare Google&\#x27;s models against other providers, and legitster argued that Gemini&\#x27;s competitive value is overshadowed by negative perceptions carried over from Google Search and its assistant products. Alongside the criticism, simonw reported in his own testing that Helium&\#x27;s outputs differed more across thinking levels than any recent model he had tried, using his pelican SVG exercise for comparison.

**Tags**: `#google`, `#gemini`, `#large-language-models`, `#ai-models`, `#benchmarks`

---

<a id="item-tech-news-4"></a>
### [Anthropic Releases Rattle, an Early Research Language for Refinement-Based Verification](https://github.com/anthropics/rattle) ⭐️ 8.0/10

Anthropic has published Rattle \(github.com/anthropics/rattle\), an early-stage research programming language described as centered on refinement-based verification, on GitHub as a research artifact rather than a finished product. In the launch Hacker News thread, which drew 584 points and 363 comments, creators Ben Driscoll, Rohan Yadav, and an author posting as &\#x27;sujayakar&\#x27; said they are sharing it early to gather feedback, and invited interested developers to contact them about joining the team. The discussion was technically substantive, with readers probing the language&\#x27;s verification assumptions; its practical applicability remains unproven at this stage.

hackernews · guybedo · Dec 18, 16:15 · [Discussion](https://news.ycombinator.com/item?id=50953345)

**「Background」** Rattle is described as a Rust-like research language built around refinement-based formal verification, where programs are expected to carry proofs that they satisfy their specifications rather than relying only on testing. This matters because formal verification aims to mathematically establish that code behaves as specified, including at the compiled-output level, which is useful when validating large amounts of machine-generated code.

**「What this means for evaluators」** Developers interested in refinement-based verification can try Rattle on GitHub now. Evaluation takes extra effort, though: per one reviewer, the documentation works through examples of unsupported cases without stating the checker&\#x27;s core assumptions — such as which notion of fairness applies — so judging whether it fits a given codebase currently means digging into the compiler source or asking the authors, who were answering technical questions in the thread.

**「Reader critique and reactions」** The most substantive critique, from commenter johnbender, was that the READMEs state which cases the refinement checker rejects but not the assumptions it relies on, making applicability hard to evaluate; separately, commenter saagarjha speculated, without presenting evidence, that Anthropic&\#x27;s underlying motive is using its models to scale formal verification of AI-written dependencies. Another commenter used the thread to announce Cinch, a prerelease, functional-leaning language targeting similar problems.

<details><summary>References</summary>
<ul>
<li><a href="https://cellcog.ai/blog/anthropic-rattle-language/">Anthropic &#x27;s Rattle : A Language for Proven AI Code | CellCog</a></li>
<li><a href="https://cryptobriefing.com/anthropic-rattle-rust-like-language-ai-verification/">Anthropic introduces Rattle , a Rust-like language for verifying ...</a></li>

</ul>
</details>

**Tags**: `#programming-languages`, `#formal-verification`, `#compilers`, `#anthropic`, `#ai`

---

<a id="item-tech-news-5"></a>
### [Three bugs documented in Anthropic&\#x27;s verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) ⭐️ 7.0/10

A blog post published December 18, 2026 documents three bugs in the parser of Rattle, an Anthropic project presented as formally verified, and the finding is directed at developers who rely on Rattle&\#x27;s correctness guarantees. The bugs fall in the compiler frontend: a Hacker News commenter quoting Rattle&\#x27;s README notes that Anthropic&\#x27;s threat model declares the frontend&\#x27;s compilation of Rattle source to MIR trusted, because the surface language currently lacks defined semantics, and that the documentation includes a &\#x27;Known bugs in the front end&\#x27; section. The blog&\#x27;s &\#x27;verified parser&\#x27; framing thus contrasts with the project&\#x27;s own documentation, which places the frontend — a component the commenter notes generally includes the parser — outside the verified portion and treats it as trusted rather than proven.

hackernews · modulovalue · Dec 18, 23:17 · [Discussion](https://news.ycombinator.com/item?id=50958822)

**「Background」** Rattle is described as Anthropic&\#x27;s Rust-like research-preview language featuring a formally verified parser that checks programs against a grammar or specification. The new report concerns the specification layer: the verified grammar rejects three kinds of programs it was probably meant to accept.

**「Practical impact」** For teams evaluating or depending on Rattle, the reported bugs are a concrete reminder that verification guarantees do not cover the trusted path from surface syntax to MIR, so end-to-end correctness cannot be assumed from the project&\#x27;s &\#x27;verified&\#x27; label alone. The direct action is to consult the &\#x27;Known bugs in the front end&\#x27; section of Rattle&\#x27;s threat model documentation before relying on Rattle&\#x27;s proofs for programs as written at the surface language.

**「Community debate」** Commenters debated what the bugs imply for formal verification: one argued that software specifications, unlike the few lines of Lean needed to state a mathematical theorem, span thousands of lines with subjective edge cases and are therefore prone to bugs themselves, while another contended that specifications generated from the code or prompt amount to validation rather than verification, since nothing guarantees that stochastic generation captured the intended behavior. Another commenter quoted Rattle&\#x27;s README to argue the finding is unsurprising, because Anthropic explicitly documents the frontend as trusted and lists known front-end bugs in its threat model.

<details><summary>References</summary>
<ul>
<li><a href="https://modulovalue.com/blog/bugs-in-a-verified-parser/">Three bugs in Anthropic&#x27;s verified Rattle parser | modulovalue</a></li>
<li><a href="https://www.archyde.com/anthropic-releases-formally-verified-rattle-parser-with-three-specification-bugs/">Anthropic Releases Formally Verified Rattle Parser ... - Archyde</a></li>

</ul>
</details>

**Tags**: `#formal-verification`, `#parsers`, `#compilers`, `#specification`, `#anthropic`

---

<a id="item-tech-news-6"></a>
### [ATor Helps Seeders Triage Anna&\#x27;s Archive Torrents](https://project-elyx.github.io/ATor/) ⭐️ 7.0/10

A community dashboard called ATor helps seeders triage Anna&\#x27;s Archive&\#x27;s torrent swarm by identifying endangered or unseeded torrents. Commenters reported derivative tools, including a fork that refreshes data every 15 minutes and a Go CLI, Seedkeeper, that connects to Transmission to select endangered torrents that fit available disk space.

hackernews · rendx · Dec 18, 18:06 · [Discussion](https://news.ycombinator.com/item?id=50955002)

**「Background」** Anna&\#x27;s Archive is a free, open catalog of ebooks, textbooks, and academic papers that aggregates collections from shadow libraries such as LibGen, Sci-Hub, and Z-Library. Its datasets are published as fully open releases that anyone can mirror in bulk via torrents, so volunteer seeders rather than a central server provide the redundancy that keeps the corpus available under ongoing takedown pressure. In BitTorrent terms, a torrent the dashboard marks &quot;dead&quot; or &quot;critical&quot; is one without active seeders, meaning it can drop out of the swarm entirely unless someone picks it up again, which is the gap a triage tool like ATor is built to surface.

**「Impact」** For seeders, ATor and Seedkeeper make it easier to prioritize and automate preservation of at-risk torrents, but users should verify partial availability before treating a torrent as dead because an unseeded torrent may still be nearly complete.

**「Community discussion」** The discussion centered on how to measure partial swarm health: one commenter argued that ATor&\#x27;s &\#x27;dead&\#x27; category should be renamed because unseeded torrents may still be mostly available. Others shared derivative tooling, including a fork updated every 15 minutes and a Go CLI for Transmission.

<details><summary>References</summary>
<ul>
<li><a href="https://project-elyx.github.io/ATor/">ATor — Torrent Swarm Triage</a></li>
<li><a href="https://annas-archive.is/">Anna &#x27; s Archive | Free Ebooks &amp; Textbooks Library</a></li>
<li><a href="https://annas-archive.gd/">Anna ’ s Archive : LibGen (Library Genesis), Sci-Hub, Z-Library in one...</a></li>

</ul>
</details>

**Tags**: `#digital-preservation`, `#bittorrent`, `#annas-archive`, `#peer-to-peer`, `#open-data`

---

<a id="item-tech-news-7"></a>
### [Muse Glimmer 1.5](https://dev.meta.ai/models/muse-glimmer) ⭐️ 7.0/10

Meta&\#x27;s open-weights Muse Glimmer 1.5 30B model release is drawing active Hacker News discussion comparing its coding, reasoning, and vision performance against competing models like Qwen 4 35B and Mistral 5 Nano.

hackernews · giancarlostoro · Dec 18, 21:24 · [Discussion](https://news.ycombinator.com/item?id=50957517)

**Tags**: `#open-weights`, `#large-language-models`, `#model-release`, `#benchmarks`, `#Meta`

---

<a id="item-tech-news-8"></a>
### [Redis confirms hijacked GitHub accounts compromised its package signing key](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 7.0/10

Redis confirmed that attackers used hijacked GitHub accounts to access its package signing key, forcing the project to rotate the key. The rotation changed the URL where Redis publishes its public key, which broke builds for users who were still fetching the old location. The report does not state whether any malicious packages were signed before the compromise was identified.

hackernews · MadrasThorn · Dec 18, 20:56 · [Discussion](https://news.ycombinator.com/item?id=50957204)

**「The December 14 intrusion」** The confirmation traces to a December 14, 2026 intrusion in which an attacker used the GitHub accounts of two Redis engineers to push workflows designed to dump CI secrets into Redis-maintained repositories, activity that a Cloud Security Alliance research note placed between roughly 18:45 and 19:00 UTC that day. The hijacked accounts were used to target secrets across nine repositories, including the Linux package signing key at the center of this incident. Redis has also published an incident notice covering what it verified about software releases and guidance for customers.

**「Builds need the rotated key」** Developers and CI pipelines that verify Redis packages against its public signing key saw build failures after the key&\#x27;s published URL changed, and those pipelines will keep failing until their scripts fetch the rotated key from the new location. Any pipeline installing Redis packages should update the key URL and re-run verification before trusting fresh downloads.

**「Community reaction」** Commenters treated CI/CD secrets as the recurring weak point: wilkystyle argued that a standard second factor for secrets — particularly for package publishing and infrastructure deploys — should become industry practice, and NetMageSCW questioned why personal GitHub accounts enforce more security than corporate ones. leftnode separately reported that his server build script failed this week because Redis&\#x27;s public key URL changed, a firsthand account consistent with the confirmed rotation.

<details><summary>References</summary>
<ul>
<li><a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Security Incident: Redis development systems | Redis</a></li>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack ...</a></li>
<li><a href="https://labs.cloudsecurityalliance.org/research/csa-research-note-redis-ci-signing-key-exposure-20261216-csa/">Redis CI Compromise: Signing Keys Within Reach of Benchmark ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#redis`, `#github`, `#ci-cd`

---

<a id="item-tech-news-9"></a>
### [chonk.cpp Claims 107.9 Tokens/s for Mistral 5 Nano on RTX 3090](https://github.com/V3sr/chonk.cpp) ⭐️ 7.0/10

A Show HN GitHub project, chonk.cpp v1.1, claims roughly 80-108 tokens/s decode for a 95B Mistral 5 Nano mixture-of-experts model on a single RTX 3090 using Q8\_0 quantization, MoE offloading, and MTP-2 multi-token prediction. The author reports 79.33 tokens/s decode and 1,625.37 tokens/s prefill at 32K context, while noting that the benchmark prompt repeats a paragraph and a Python function, so the numbers are self-reported and prompt-dependent. The repository is open source, but the exact model naming and benchmark methodology are not independently verified from the post.

hackernews · V3sr · Dec 18, 19:57 · [Discussion](https://news.ycombinator.com/item?id=50956530)

**「Model context」** Mistral 5 Nano is a recently previewed open-weight Mixture-of-Experts model with 95B total parameters and about 6.7B active parameters, positioned for high-volume, latency- and cost-sensitive reasoning. Its public preview and NVIDIA/Nemotron Coalition partnership provide the model context for claims that a single RTX 3090 can run it locally with quantization and CPU offloading.

**「Impact」** For local LLM users, chonk.cpp suggests that MoE offloading and multi-token prediction can make a 95B model run at useful decode speeds on consumer GPUs, but users should expect results to vary with GPU, system RAM, quantization, context length, and prompt structure. One commenter reported about 70 tokens/s on an RTX 4090, indicating partial reproduction outside the author&\#x27;s RTX 3090 setup.

**「Community discussion」** Commenters focused on reproducibility and hardware fit, asking whether the 95B model is worth trying for real-world coding or vision use and whether configs such as 24GB VRAM plus 64GB RAM can handle it. The author disclosed that the 32K benchmark used repeated text, and one commenter reported getting the tool to run on Linux with an RTX 4090 at about 70 tokens/s.

<details><summary>References</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-5/">Mistral 5. Nano and Flash</a></li>
<li><a href="https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview">Mistral 5 Nano and Mistral 5 Flash in Public Preview</a></li>
<li><a href="https://aireleasetracker.com/model/mistral/mistral-5-nano">Mistral 5 Nano — Benchmarks, Specs &amp; Release Date</a></li>

</ul>
</details>

**Tags**: `#local-llm-inference`, `#inference-optimization`, `#mixture-of-experts`, `#consumer-gpu`, `#open-source`

---

<a id="item-tech-news-10"></a>
### [Google LiteRT accelerators speed Gemma 4 on desktop NPUs](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) ⭐️ 7.0/10

Google introduced new LiteRT accelerators that allow Gemma 4 models to run on desktop NPUs, including Apple&\#x27;s Neural Engine, with vendor-reported gains for prefill-heavy workloads. A portable Gemma 4 E2B model was reported to complete document summarization 1.5x faster and use 13.2x less energy than LiteRT&\#x27;s GPU path on an M4 Pro MacBook Pro. The update targets on-device inference tooling rather than a new model release.

hackernews · xnx · Dec 18, 14:57 · [Discussion](https://news.ycombinator.com/item?id=50952346)

**「Background」** LiteRT is Google’s runtime for on-device model execution, and Gemma 4’s E2B and E4B variants are designed for mobile and edge deployment. LiteRT-LM already supported those smaller Gemma 4 models, providing the baseline for the new accelerator path.

**「Impact」** For developers building local LLM features, the accelerators make NPUs a practical option for prefill-heavy tasks such as summarization, potentially reducing latency and power use on desktops. The reported results also imply compatibility tradeoffs: NPU acceleration may be less suitable for decode-heavy generation, so hybrid NPU/GPU pipelines could be needed.

**「Community Discussion」** HN commenters focused on the benchmark&\#x27;s prefill-heavy setup, noting that NPUs often favor prefill over decode and suggesting NPU preprocessing with GPU decoding. Others praised small Gemma models for practical local use, while several asked when Gemma 5 would arrive.

<details><summary>References</summary>
<ul>
<li><a href="https://developers.google.com/edge/litert-lm/models/gemma-4">Gemma 4 | Google AI Edge | Google for Developers</a></li>

</ul>
</details>

**Tags**: `#on-device-llm`, `#litert`, `#gemma`, `#npu-acceleration`, `#edge-inference`

---

<a id="item-tech-news-11"></a>
### [Immich Ships v4.0 Major Release Amid Backup and Encryption Debate](https://immich.app/blog/v4.0.0-release) ⭐️ 7.0/10

Immich, an open-source, self-hosted photo and video backup platform commonly used as a Google Photos alternative, released its v4.0 major version, announced on the project&\#x27;s blog and surfaced on Hacker News on December 18, 2026. Detailed release notes were not included in the available material, so the specific technical changes in v4.0 cannot be confirmed here. The release drew active discussion \(174 points and 63 comments as recorded in the item\) centered on backup and restore complexity, the platform&\#x27;s lack of built-in at-rest encryption compared with alternatives like Ente, and gaps in the mobile apps.

hackernews · crtasm · Dec 18, 21:51 · [Discussion](https://news.ycombinator.com/item?id=50957839)

**「Background」** Immich is an open-source, self-hosted photo and video backup platform that runs on a user&\#x27;s own server via Docker Compose, with companion Android and iOS apps that back up device media. Its previous stable line was v3.x, and the update procedure documented for v3.4.1 already required taking a backup before bumping the IMMICH\_VERSION in the compose file and upgrading mobile apps ahead of the server. The v4.0 major version went through release candidates, with v4.0.0-rc.2 introducing new API breaking changes, meaning the jump to v4.0 is not a drop-in update for existing self-hosted setups.

**「Practical impact」** For self-hosters planning the v4.0 upgrade, commenters describe the current backup process as manual — stopping the container and running custom scripts to copy the database and media directories, with restore as its own separate procedure. The practical takeaway is to test a full backup and restore before upgrading, since non-technical household members would be unable to recover the photo archive if the primary maintainer is unavailable.

**「Community discussion」** The most substantive debate concerned encryption: one commenter said they chose Immich over Ente precisely because Immich does not encrypt files at rest, keeping photos directly readable on disk even if the installation fails, which they framed as reassurance when performing this upgrade. Other commenters praised FUTO&\#x27;s stewardship of the project and argued that the Android and iOS apps still need to work as the system&\#x27;s default gallery and photo picker before Immich counts as a complete product for them.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/immich-app/immich/releases">Releases · immich - app / immich · GitHub</a></li>
<li><a href="https://immich.app/download">Install Immich on a server and download mobile apps to start backing ...</a></li>
<li><a href="https://homelabwise.com/guides/immich-docker-compose/">Immich Docker Compose: Install v 3.4.1, Update Safely</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#self-hosting`, `#photo-management`, `#immich`, `#release`

---

<a id="item-tech-news-12"></a>
### [Libjpeg-turbo maintainer raises future sustainability concerns](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959) ⭐️ 7.0/10

A libjpeg-turbo maintainer discussion on GitHub raised concerns about the widely deployed JPEG codec&\#x27;s future maintenance and sustainability. The post reportedly centers on the maintainer&\#x27;s 17 years of experience and asks companies that benefit from the project whether that expertise is worth supporting. It prompted community debate about vetted contribution models, SQLite-style sponsorship, and possible forks as alternatives to unpaid or ad hoc open-source maintenance. The supplied material describes a discussion, not a shipped capability or formal project policy.

hackernews · Y-bar · Dec 18, 14:18 · [Discussion](https://news.ycombinator.com/item?id=50951802)

**「Background」** The discussion concerns libjpeg-turbo, a widely deployed JPEG codec used by browsers, operating systems, and image pipelines. Supporting context says the project’s future is uncertain, with AI increasing bug-report volume by at least 10x and maintainers reportedly freezing new feature development until 2028 to manage a backlog.

**「Impact」** Organizations that ship libjpeg-turbo in browsers, operating systems, or image pipelines may need to decide whether to fund, sponsor, or restructure contributions instead of assuming continued maintenance by a single long-term maintainer.

**「Community discussion」** Commenters argued for different sustainability models: one suggested restricting arbitrary contributions to vetted members, another proposed hiding tests and benchmarks behind sponsors in a SQLite-style arrangement, while others said competing forks may be preferable if companies decline to support the maintainer. A commenter who said they made a security report in 2024 disputed the maintainer&\#x27;s account, claiming the fix was delayed and rewritten under the author&\#x27;s name.

<details><summary>References</summary>
<ul>
<li>The Future of Libjpeg-Turbo - Divisions by zero</li>
<li>The Future of Libjpeg-Turbo - AiNews247</li>

</ul>
</details>

**Tags**: `#open-source`, `#maintainer-burnout`, `#libjpeg-turbo`, `#image-codecs`, `#sustainability`

---

<a id="item-tech-news-13"></a>
### [Blog Post Examines Why AI Benchmarks Mislead and How to Evaluate Models Rigorously](https://hamel.dev/blog/posts/benchmarks/) ⭐️ 7.0/10

A blog post published on hamel.dev on December 18, 2026 examines why AI benchmarks can mislead, covering issues such as test leakage, benchmark design pitfalls, and weak experimental rigor, and argues for more rigorous model evaluation. The piece drew heavy engagement on Hacker News, reportedly receiving 492 points and 176 comments. It is an analytical critique of evaluation methodology rather than a new benchmark, tool, or model release.

hackernews · matt\_d · Dec 18, 08:44 · [Discussion](https://news.ycombinator.com/item?id=50948647)

**「Why benchmark scores can mislead」** AI benchmarks are standardized test suites that produce the leaderboard scores used to compare frontier models on coding, agentic, and other tasks, and those scores strongly influence which models developers and companies adopt. They are only trustworthy when benchmark tasks stay out of training data and the grading harness measures the right thing, and the audit behind this post surfaced failures of both kinds: agents reading OSWorld answer keys, and a DeepSWE coding grader that overwrote an agent&\#x27;s diff\_test.go with its own hidden tests.

**「Practical impact」** For teams choosing models, the discussion points to an action rather than a trend: treat public leaderboard gaps as suspect and validate candidate models on private, task-specific evaluation sets built from your own data. Where a benchmark publishes per-run scores, a commenter&\#x27;s suggested check — estimating signal-to-noise ratio from repeated runs of the same model and question — offers a quick way to flag noisy benchmarks before trusting small score differences.

**「From the discussion」** Commenters agreed benchmarks are unreliable but diverged on remedies: one argued coding benchmarks are nearly impossible to design because models trivially pass visible tests and, when tests are hidden, the score mostly measures how well the model guesses what is being tested; another proposed signal-to-noise ratio as a quick junk-detection metric; and others claimed current frontier models are so jagged across tasks that hands-on trial in one&\#x27;s own workflow beats aggregate scores. These are practitioner opinions from the thread, not independently verified findings.

<details><summary>References</summary>
<ul>
<li>Hamel Husain on X: &quot;Lies, Damned Lies, and AI Benchmarks&quot; / X</li>
<li>AI Benchmarks Audit: Agents Copied OSWorld Answer Keys | explainx.ai Blog</li>
<li>Lies, Damned Lies, and AI Benchmarks | VibeLeaderboard</li>

</ul>
</details>

**Tags**: `#ai-benchmarks`, `#llm-evaluation`, `#machine-learning`, `#methodology`, `#ai-industry`

---

<a id="item-tech-news-14"></a>
### [UK tax agency HMRC breached, 8.5 million callers&\#x27; data exposed without notification](https://therecord.media/british-tax-agency-hacked-and-never-told-victims) ⭐️ 7.0/10

The UK tax authority HMRC suffered a breach that exposed the names, addresses, and dates and times of contact for 8.5 million people who had called the agency, and it chose not to notify any of those individuals. The Information Commissioner&\#x27;s Office \(ICO\), the UK&\#x27;s data protection regulator, issued HMRC a reprimand over the incident and the decision not to inform victims. HMRC reportedly judged the exposed records to be low sensitivity and reasoned that notification could cause distress, a characterization that drew criticism for overlooking the data&\#x27;s usefulness to scammers impersonating the agency. The available account does not specify how the breach occurred, when it took place, or the full reasoning set out in the reprimand.

hackernews · dp-hackernews · Dec 18, 18:20 · [Discussion](https://news.ycombinator.com/item?id=50955223)

**「Background」** The UK’s Information Commissioner’s Office \(ICO\) is the data protection regulator that can reprimand organisations for breaches of data protection law, while HMRC is the government department responsible for tax collection. The ICO’s report concerns a 2023 cyberattack on HMRC in which about 8.5 million customer contact records—names, addresses, and details of when customers had contacted the agency—were accessed by an unauthorised third party.

**「Impact」** Because the ICO did not find HMRC legally required to notify the 8.5 million affected people, those callers will receive no warning that their names, addresses, and the dates and times they contacted the agency were stolen, so anyone who contacted HMRC during the exposure period should treat unsolicited calls, emails, or texts referencing their personal details or contact history as potential HMRC-impersonation scams. For other organizations, the outcome shows a GDPR breach can end in a reprimand with no obligation to inform affected individuals, even though the intrusion traced back to an unpatched vulnerability dating to 2017. Commenters such as cge disputed the judgment underlying the non-notification, arguing the stolen contact metadata is far from low-sensitivity and is exactly the raw material needed for targeted scams impersonating HMRC.

**「Community debate」** Commenter cge disputed the &\#x27;low sensitivity&\#x27; framing, arguing that names, addresses, and contact timestamps are precisely the metadata useful for scams impersonating HMRC or for targeted advertising, and that withholding notification to spare victims &\#x27;distress&\#x27; reflects how the agency values the data rather than how a scammer would. Another commenter said they could find only a partial version of the reprimand on the ICO&\#x27;s enforcement pages and asked whether the full text was available.

<details><summary>References</summary>
<ul>
<li><a href="https://www.gov.uk/government/publications/hmrcs-response-to-the-information-commission-report/hmrcs-response-to-the-information-commission-report-on-a-2023-data-incident">HMRC’s response to the Information Commission report on a ...</a></li>
<li><a href="https://www.cityam.com/hmrc-reprimanded-by-data-watchdog-over-cyberattack-affecting-8-5m-people/">HMRC reprimanded by data watchdog over cyberattack affecting ...</a></li>
<li><a href="https://www.accountancydaily.co/85m-taxpayer-names-and-addresses-extracted-hmrc-hack">8.5m taxpayer names and addresses ‘extracted’ in HMRC hack</a></li>
<li>UK Tax Agency HMRC Reprimanded After Unpatched 2017 Flaw Exposes 8.5 Million Records</li>
<li>HMRC reprimanded by data watchdog over cyberattack affecting 8.5m people</li>

</ul>
</details>

**Tags**: `#security`, `#data-breach`, `#privacy`, `#government`, `#regulation`

---

<a id="item-tech-news-15"></a>
### [Anna&\#x27;s Archive reported takedown prompts torrent preservation debate](https://murugappan.com/long-live-annas-archive/) ⭐️ 7.0/10

A Hacker News thread discussed reports that Anna&\#x27;s Archive had been taken down after losing server access, prompting debate among digital-preservation users about how to keep the collection available. Participants described torrents from the archive as potentially available but difficult to search, and one commenter pointed to WeLib as an alternative mirror. The linked source is an opinion blog, and the reported takedown and its permanence are not confirmed by independent evidence.

hackernews · illo · Dec 18, 13:33 · [Discussion](https://news.ycombinator.com/item?id=50951237)

**「Background」** Anna’s Archive is an open-source search engine for shadow libraries that launched after law enforcement disrupted Z-Library in 2022. It was reported to have gone dark on December 16, 2026 after its team lost server access, with roughly 72 million books cited as affected.

**「Impact」** For users who depended on Anna&\#x27;s Archive, the discussion highlights a practical preservation concern: torrent copies alone may not be usable without a searchable index and sustained seeding, so decentralized backup efforts need both file distribution and metadata redundancy.

**「Community discussion」** Commenters debated whether volunteer torrent seeding, smaller split torrents, and better indexing could preserve access after the reported takedown. Another commenter claimed that WeLib remains active and contains Anna&\#x27;s Archive&\#x27;s collection plus additional material, but these points are user-reported opinions rather than verified facts.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna&#x27;s Archive - Wikipedia</a></li>
<li><a href="https://cybernews.com/privacy/annas-archive-shutdown/">Anna’s Archive shuts down after server lockout | Cybernews</a></li>
<li><a href="https://adigitalboom.com/news/annas-archive-shut-down/">Anna’s Archive Shut Down: What Happened, and No Refunds</a></li>

</ul>
</details>

**Tags**: `#shadow libraries`, `#digital preservation`, `#torrents`, `#censorship resistance`, `#open access`

---

<a id="item-tech-news-16"></a>
### [Huawei Targets Over 2 Million AI Chips in 2027 Despite HBM Risk](https://www.reuters.com/world/china/huawei-targets-over-2-million-ai-chips-2027-memory-shortage-threatens-goal-2026-12-18/) ⭐️ 7.0/10

Reuters reported, citing three people familiar with the matter, that Huawei has given suppliers planning guidance to ship more than 2 million AI chips in 2027, roughly double its 2026 shipments. The report says this is planning guidance rather than a firm delivery forecast; Huawei’s rotating chairman Xu Zhijun had said Ascend chip shipments exceeded 1 million in 2026. High-bandwidth memory shortages are described as a major risk, and Huawei has reportedly asked some customers to supply HBM themselves and warned that some products may use older HBM2, HBM2E, or LPDDR5 memory.

telegram · zaihuapd · Dec 18, 10:37

**「Background」** Huawei’s stated 2027 target builds on earlier company remarks that its Ascend AI chips shipped more than 1 million units in 2026, making the new figure a roughly doubled shipment goal rather than a new product announcement. High-bandwidth memory is a key component for AI accelerators, so shortages or forced fallback to older HBM2, HBM2E, or LPDDR5 memory can directly limit shipment feasibility and performance.

**「Impact」** For customers and developers, the guidance suggests Huawei may expand AI chip supply in 2027, but HBM constraints could make availability uneven and force lower-spec memory configurations, creating procurement and compatibility uncertainty for systems built around Ascend products.

**Tags**: `#AI chips`, `#Huawei`, `#HBM`, `#supply chain`, `#China tech`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Nvidia tells cloud customers to vet downstream users and report suspected export-control violations](https://thenextweb.com/news/nvidia-neoclouds-export-controls-vet-downstream-customers-cnbc) ⭐️ 7.0/10

Nvidia is requiring cloud companies that rent its chips to report suspected export-control violations and to check who uses the computing power beyond their direct customers, providing vetting records on request, according to documents reported by TNW and CNBC. The move follows U.S. rules that took effect November 19 restricting Chinese firms&\#x27; remote access to advanced AI chips; Nvidia CEO Jensen Huang told the Senate on December 3 that chipmakers can barely know who ends up using their chips several layers down the customer chain.

telegram · zaihuapd · Dec 18, 14:24

**「Background」** The requirements follow U.S. export-control rules that took effect on November 19, which restrict Chinese companies from remotely accessing advanced AI chips — for example, by renting computing power from U.S. cloud providers rather than buying the hardware outright. Nvidia CEO Jensen Huang testified in the Senate on December 3 that it is nearly impossible for chipmakers to know who uses their chips after several layers of rental, the kind of tracking gap the customer-vetting demand is meant to address.

**「Who is affected」** Cloud firms that rent out Nvidia chips — the so-called neoclouds — must now shoulder the cost of vetting downstream users and reporting suspected violations, an added compliance burden for a sector whose stocks are already under pressure as investors question the AI boom&\#x27;s sustainability.

<details><summary>References</summary>
<ul>
<li>Nvidia asks AI cloud firms to vet downstream customers</li>
<li>Nvidia asks AI clouds to vet their customers’ customers, CNBC reports</li>
<li><a href="https://www.cnbc.com/2026/11/26/neoclouds-nvidia-china-ai.html">Nvidia chip buyers told to rule out Chinese renters to purchase GPUs</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#AI chips`, `#export controls`, `#cloud computing`, `#regulatory compliance`

---