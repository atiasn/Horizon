---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 42 items, 14 important content pieces were selected

---

**Technology News**
1. [Chrome to Stop Trusting ECDSA P-256 CA Keys by March 2027](#item-tech-news-1) ⭐️ 8.0/10
2. [Analysis: How Far Behind Are Open-Weight LLMs?](#item-tech-news-2) ⭐️ 8.0/10
3. [Cloudflare targets fully post-quantum network by 2027](#item-tech-news-3) ⭐️ 8.0/10
4. [Qwen4-35B-A3B](#item-tech-news-4) ⭐️ 8.0/10
5. [Tailscale v1.106 adds post-quantum key exchange for WireGuard tunnels](#item-tech-news-5) ⭐️ 8.0/10
6. [MiniMax releases M4 open-weight multimodal MoE model](#item-tech-news-6) ⭐️ 8.0/10
7. [AWS Re:Invent 2026: Trainium3SR, Trainium4, and Graviton5 Announced](#item-tech-news-7) ⭐️ 8.0/10
8. [I quit big tech to build with AI](#item-tech-news-8) ⭐️ 7.0/10
9. [Noema Essay Warns of &\#x27;Intellectual Debt&\#x27; From Offloading Thinking to Generative AI](#item-tech-news-9) ⭐️ 7.0/10
10. [Prelude 9B: fully open European LLM released under Apache 2.0](#item-tech-news-10) ⭐️ 7.0/10
11. [Ethereum researchers outline emergency hard fork to save funds from quantum theft](#item-tech-news-11) ⭐️ 7.0/10

**Technology Blog**
1. [vLLM Day-0 Support for Qwen4-35B-A3B](#item-tech-blog-1) ⭐️ 8.0/10
2. [AI Mathematics Doesn&\#x27;t Rely on Brute Force](#item-tech-blog-2) ⭐️ 6.0/10

**Financial News**
1. [美国放宽电力设施建设监管，特朗普称将赶上中国](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Chrome to Stop Trusting ECDSA P-256 CA Keys by March 2027](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Google&\#x27;s Chrome security team has announced that Chrome intends to stop trusting Certification Authority keys that use ECDSA P-256 \(secp256r1\) as of March 15, 2027 — a stated plan with a future enforcement date, not a change already shipped in current Chrome builds. The rule targets CA keys rather than leaf certificates, so site operators whose certificate chains anchor to an affected CA must move to a different CA or a key on another curve before that date or face a full-screen browser warning. The post is framed around the wider post-quantum transition, and discussion participants cite a same-day Mozilla post describing a comparable plan for Firefox.

hackernews · arwt · Dec 4, 05:16 · [Discussion](https://news.ycombinator.com/item?id=50756729)

**「Background」** ECDSA P-256 \(secp256r1\) is one of the most common elliptic-curve key types used by certificate authorities to sign TLS certificates, so a browser&\#x27;s decision to distrust it affects the root of the HTTPS trust chain rather than just individual site keys. Chrome has been pushing post-quantum cryptography \(PQC\) adoption across the web for over a decade, and this move reflects what Google describes as increased urgency in accelerating that ecosystem-wide transition. The announcement parallels Mozilla&\#x27;s own post-quantum transition plans, in which Firefox said it would prefer P-384 over P-256 when hybrid post-quantum key exchange is unavailable.

**「What this means for operators」** Organizations running TLS endpoints or CA-adjacent pipelines should plan to move certificate chains off ECDSA P-256 CA keys before Chrome&\#x27;s March 15, 2027 deadline, or sites under such CAs will face full-screen trust warnings. The shift fits the broader post-quantum migration already underway: Chrome, Firefox, and Safari now negotiate the hybrid X25519MLKEM768 key exchange by default, and server-side support is widely available in BoringSSL, rustls 0.23+, and nginx 1.27 with OpenSSL 3.5, so most operators can adopt the new defaults with minimal configuration. Claims circulating in discussion that P-256 has been &\#x27;broken&\#x27; remain unverified rumor and should not be treated as the stated reason for the change.

**「Community Discussion」** Commenters connected the trust change to the broader post-quantum migration, with one linking Mozilla&\#x27;s comparable Firefox transition post and another asking why browsers are converging on the hybrid X25519MLKEM768 key share instead of a P-384/MLKEM-1024 combination. Speculation that the move reflects a material weakening of elliptic-curve cryptography — including a secondhand, unconfirmed claim that P-256 has been &quot;broken&quot; — was raised by readers but is not supported by the announcement itself.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html">Google Chrome to Distrust P-256 CA Keys in March 2027 Amid ...</a></li>
<li><a href="https://dev.to/scorpionxdev/your-browser-speaks-post-quantum-the-server-behind-it-probably-doesnt-hhd">Your browser speaks post - quantum . The server... - DEV Community</a></li>
<li><a href="https://coderlegion.com/15981/post-quantum-tls-migration-what-engineers-actually-need-to-do-before-2030">Post - Quantum TLS Migration: What Engineers... - Coder Legion</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#TLS/HTTPS`, `#browser security`, `#certificate authorities`, `#elliptic curve cryptography`

---

<a id="item-tech-news-2"></a>
### [Analysis: How Far Behind Are Open-Weight LLMs?](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka published an analysis examining how far open-weight LLMs lag behind frontier closed models, based on benchmark score comparisons. The piece drew heavy engagement on Hacker News \(547 comments\), where readers debated both the methodology and the practical relevance of the gap. Commenters challenged the benchmark-based framing, with some arguing that older open-weight models are already adequate for many real tasks, while others read the charts as showing a gap of roughly six to seven months rather than a longer lag.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**「Open weights vs. frontier APIs」** Open-weight models are distributed with downloadable trained parameters, so teams can self-host, inspect, or fine-tune them; closed frontier models are typically available only through a vendor&\#x27;s API. Because the two tiers are often compared using standardized benchmark scores, the reported gap is a benchmark-based estimate rather than a direct measurement of every production workload.

**「Practical Takeaway for Builders」** For developers choosing models, the discussion suggests the headline gap may matter less than task fit and cost: one commenter reported running DeepSeek Flash 1017 through a US provider with cache hits at roughly 100 million tokens per dollar, spending about $7 a month and not paying for frontier models in over six months. Teams evaluating open-weight options should weigh benchmark scores against their specific workloads, since commenters noted benchmarks are susceptible to &\#x27;benchmaxing&\#x27; and may not reflect practical performance.

**「Community Debate」** Commenters split on what the gap means: shermantanktop argued the &\#x27;race&\#x27; framing produces pointless benchmark comparisons and that two-year-old models are adequate for many tasks with the right guardrails, while DCKing dismissed the analysis outright because it relies on benchmarks that models game. agnosticmantis countered that open models keep pace despite asymmetric information dynamics, noting closed labs have benefited from open innovations such as GRPO from the DeepSeek R1 paper, and gpt5 argued the true lag is closer to 6-7 months given that a top Chinese model nearly matches a recent guard-railed frontier release.

**Tags**: `#open-weight-models`, `#llm`, `#ai-industry`, `#benchmarks`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [Cloudflare targets fully post-quantum network by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare says it plans to make its entire network fully post-quantum by 2027, announcing the goal under its Project Quantum Leap initiative. The target covers Cloudflare-operated infrastructure used by websites and services, but it is a forward-looking vendor commitment rather than a shipped capability or independently measured result. The supplied material does not specify which post-quantum algorithms, migration phases, or client-compatibility requirements Cloudflare will use.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**「Background」** Most of today&\#x27;s web traffic is protected by RSA and elliptic-curve cryptography, which a sufficiently large quantum computer could break; post-quantum cryptography \(PQC\) refers to replacement algorithms designed to resist such attacks, and &\#x27;harvest-now-decrypt-later&\#x27; is the concern that encrypted traffic recorded today could be decrypted once such machines exist. Cloudflare&\#x27;s announcement follows recent public attention on AI-assisted cryptanalysis: Anthropic reported that its Claude Mythos model found weaknesses in the post-quantum scheme HAWK and in reduced-round AES, though the company stressed that no encryption used in production today was broken and the HAWK result reportedly took about 60 hours of compute. This context explains why community commenters questioned whether PQC algorithms, designed against quantum attacks like Shor&\#x27;s algorithm, would also hold up against AI-driven analysis.

**「Impact」** For organizations that rely on Cloudflare for public-facing services, the 2027 target makes post-quantum migration partly a vendor dependency; because the supplied announcement lacks algorithm and compatibility details, those customers cannot yet validate their own clients or schedule a cutover.

**「Community discussion」** Commenters raised several caveats: one urged &quot;healthy skepticism&quot; and linked a critique of NSA and IETF influence on standardization, while another argued post-quantum schemes were designed to resist Shor&\#x27;s algorithm, not AI-assisted cryptanalysis. Others warned that Cloudflare&\#x27;s move should not make operators outside its network complacent and that it should not become a marketing point.

<details><summary>References</summary>
<ul>
<li><a href="https://www.remio.ai/post/anthropic-google-ai-race-meets-claudes-misreported-post-quantum-security-test">Anthropic Google AI Race Meets Claude’s Misreported...</a></li>
<li><a href="https://ahoracrypto.com/en/resources/claude-mythos-cryptographic-weaknesses-explained">Claude Mythos and cryptographic weaknesses - AhoraCrypto</a></li>
<li><a href="https://faq.com.tw/en/ai-ml/2026-08-01-anthropic-claude-mythos-hawk-post-quantum-cryptanalysis-en/">Anthropic &#x27;s Claude Mythos Cracks Post - Quantum Cipher in 60 Hours...</a></li>

</ul>
</details>

**Tags**: `#post-quantum-cryptography`, `#cloudflare`, `#security`, `#cryptography`, `#infrastructure`

---

<a id="item-tech-news-4"></a>
### [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

A new Qwen4-35B-A3B open-weights model is generating substantial community interest, with early benchmarks suggesting strong local-model performance and finetuning potential.

hackernews · Philpax · Dec 4, 02:12 · [Discussion](https://news.ycombinator.com/item?id=50755448)

**Tags**: `#open-source-models`, `#llm-benchmarks`, `#qwen`, `#local-inference`, `#machine-learning`

---

<a id="item-tech-news-5"></a>
### [Tailscale v1.106 adds post-quantum key exchange for WireGuard tunnels](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 introduces post-quantum key exchange for its WireGuard-based tunnels, aimed at protecting traffic against harvest-now-decrypt-later attacks. The release is a key-exchange change rather than a complete protocol overhaul. No source text was supplied, so the specific algorithm, hybrid construction, and rollout conditions could not be verified.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**「Why swap the handshake first」** WireGuard&\#x27;s Noise-based handshake derives session keys from an X25519 elliptic-curve Diffie-Hellman exchange, meaning traffic recorded today could be decrypted by an adversary who later gains a cryptographically relevant quantum computer — the harvest-now-decrypt-later threat. Deployments addressing that threat typically pair a quantum-resistant key encapsulation mechanism with the existing classical exchange in a hybrid handshake, so that compromising either component alone does not expose the session.

**「Scope of protection」** The mitigation covers traffic inside Tailscale tunnels; data at rest and network segments outside the tunnel still require separate encryption and key-management controls.

**「Technical caveats」** Commenters welcomed the change while drawing a boundary around it: tptacek noted that it provides a quantum-resistant ephemeral key exchange rather than quantum resistance for every security property in WireGuard&\#x27;s Noise handshake, and that the exchange remains theoretically MITM-vulnerable even though MITM falls outside harvest-now-decrypt-later attacks. Another commenter described the practical benefit as protecting non-PQC-ready applications while they traverse non-PQC infrastructure, leaving data at rest and traffic outside the tunnel to separate controls.

**Tags**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#network security`

---

<a id="item-tech-news-6"></a>
### [MiniMax releases M4 open-weight multimodal MoE model](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax published M4 on GitHub as an open-weight, natively multimodal Mixture-of-Experts model, and the release drew 174 comments on Hacker News. The company&\#x27;s blog claims that at an output speed of 100 tokens per second, M4 served on Huawei&\#x27;s 950DT delivers 3× the throughput of Kimi K3.1 running on NVIDIA&\#x27;s GB300, even though the 950DT has only 50% of the GB300&\#x27;s HBM capacity and 13% of its compute — a vendor-reported figure that has not been independently verified. That post also states M4 makes full use of domestic chips, including the Huawei 950DT and T-Head&\#x27;s Zhenwu M890 SuperNode. Third-party evaluation so far is qualitative: Simon Willison ran the model through OpenRouter at low, medium, high, xhigh, and max reasoning levels, called the outputs &quot;all pretty good,&quot; and noted that OpenRouter defaults to Max when no reasoning level is specified.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**「Background」** MiniMax&\#x27;s M-series is a line of open-weight Mixture-of-Experts language models, with prior releases M2 and M3 that some users found overfit to benchmarks and weaker in real-world use. M4 continues this line as a natively multimodal release, and the vendor claims it was designed to serve efficiently on domestic Chinese accelerators such as Huawei&\#x27;s 950DT and T-Head&\#x27;s Zhenwu M890 SuperNode rather than only on NVIDIA hardware.

**「Practical impact」** Teams serving open-weight models can now consider M4 as a cost-efficient option, with MiniMax listing $0.80/$3.10 API pricing and claiming 3× the throughput of Kimi K3.1 on GB300 when served on Huawei&\#x27;s Ascend 950DT — though these serving figures are vendor-reported and not yet independently confirmed. Developers evaluating M4 should test it in their own workflows before adopting it: one commenter reported that MiniMax&\#x27;s earlier M2 and M3 models were overfit to benchmarks and underperformed in real-world coding use, even as early independent tests such as Simon Willison&\#x27;s reasoning-level evaluations looked promising.

**「Community discussion」** Commenters split between enthusiasm for the per-chip decoding charts against GB200 and GB300 setups and caution drawn from MiniMax&\#x27;s earlier models; one user described M2 and M3 as &quot;heavily overfit to benchmarks&quot; that did not hold up in real-world use, presenting this as anecdotal experience and advising caution on M4. Another framed the Huawei serving figures as evidence that domestic-chip cost efficiency may now rival NVIDIA hardware.

<details><summary>References</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M4: The Intelligence Frontier Under Compute ...</a></li>
<li><a href="https://aiweekly.co/alerts/minimax-unveils-274t-m4-model-built-for-huawei-ascend-chips">MiniMax unveils 2.74T M4 model built for Huawei Ascend chips</a></li>

</ul>
</details>

**Tags**: `#open-weight-models`, `#mixture-of-experts`, `#multimodal`, `#llm-inference`, `#ai-hardware`

---

<a id="item-tech-news-7"></a>
### [AWS Re:Invent 2026: Trainium3SR, Trainium4, and Graviton5 Announced](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10

At AWS Re:Invent 2026, Amazon announced new custom silicon including Trainium3SR and Trainium4 AI accelerators and the Graviton5 CPU, with SemiAnalysis characterizing Trainium3SR as Amazon&\#x27;s entry into low-latency AI inference. The announcements were covered in a SemiAnalysis wrap-up of the event, which also referenced a project called Ergo. These are vendor announcements from the conference rather than independently benchmarked results, and the available source material provides only the product names and framing without detailed specifications or availability dates.

rss · Semianalysis · Dec 4, 04:01

**「Background」** AWS has long pursued custom datacenter silicon, with its Annapurna Labs line producing the Trainium AI accelerators and Graviton Arm server CPUs that underpin many of its instances. At AWS re:Invent 2026, the company announced general availability of Trainium 3 and previewed Trainium 4, alongside Graviton 5-based instances and the new Trainium3SR variant aimed at low-latency workloads. This continues Amazon&\#x27;s strategy of competing with Nvidia and other accelerator vendors through in-house chips rather than relying solely on third-party GPUs.

**「What this means for AI infrastructure buyers」** AWS customers evaluating AI compute now have a low-latency inference option in Trainium3SR alongside Trainium4 and Graviton5, giving them an alternative to NVIDIA GPUs that is available exclusively through AWS rather than as standalone hardware. Organizations already running Trainium for training—such as Anthropic, whose largest training accelerator was reported as Trainium—should weigh whether consolidating inference on the same silicon family reduces cost and complexity, while noting that Trainium&\#x27;s cloud-only availability ties any adoption to an AWS commitment.

<details><summary>References</summary>
<ul>
<li><a href="https://www.linkedin.com/posts/yoonsuk_aws-trainium3-deep-dive-a-potential-challenger-activity-7404303423690407936-_4jA">Amazon Launches Trainium 3 , Announces Trainium 4 at AWS re : Invent</a></li>
<li><a href="https://aws.amazon.com/">Cloud Computing Services - Amazon Web Services ( AWS )</a></li>
<li><a href="https://aiautomationglobal.com/blog/amazon-trainium-chip-lab-nvidia-monopoly-2026">Amazon Trainium Chips Win Over OpenAI and... | AI Automation Global</a></li>
<li><a href="https://andrew.ooo/answers/openai-custom-silicon-vs-google-tpu-vs-amazon-trainium-june-2026/">OpenAI Jalapeño vs Google TPU vs Amazon Trainium (June 2026 )</a></li>

</ul>
</details>

**Tags**: `#aws`, `#ai-accelerators`, `#custom-silicon`, `#trainium`, `#graviton`

---

<a id="item-tech-news-8"></a>
### [I quit big tech to build with AI](https://drawsolve.com/blog/building-with-ai) ⭐️ 7.0/10

A career mechanical engineer describes rebuilding a solo physics-engine project with LLM coding agents, collapsing an 89-step pipeline to 15 steps and sharing lessons on managing architectural drift across 1,000+ agent sessions.

hackernews · James\_Stryker\_D · Dec 4, 00:55 · [Discussion](https://news.ycombinator.com/item?id=50754860)

**Tags**: `#ai-agents`, `#llm-coding`, `#software-engineering`, `#physics-engine`, `#developer-experience`

---

<a id="item-tech-news-9"></a>
### [Noema Essay Warns of &\#x27;Intellectual Debt&\#x27; From Offloading Thinking to Generative AI](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

A Noema Magazine essay argues that delegating reasoning to generative AI creates &\#x27;intellectual debt&\#x27; — understanding that is skipped now but must be paid back later when systems need to be maintained, debugged, or extended. The piece, which draws on Joan Didion&\#x27;s observation that writing is how we find out what we think, contends that offloading the act of writing and thinking to models erodes the very process by which people discover an idea&\#x27;s limits and consequences. The argument resonated with practitioners on Hacker News, where the thread drew 194 points and 168 comments debating where the line sits between delegating code production and delegating technical judgment. The essay is analytical and opinion-driven rather than a technical report, with no benchmarks or experiments.

hackernews · theanonymousone · Dec 4, 07:24 · [Discussion](https://news.ycombinator.com/item?id=50757517)

**「What &\#x27;intellectual debt&\#x27; means here」** In the Noema essay, James O&\#x27;Sullivan uses &quot;intellectual debt&quot; to name the gap between the conclusions people lean on and what they can justify for themselves, adapting the familiar software-engineering notion of technical debt to cognition. The framing matters for AI-assisted work because a tool can return a correct answer while leaving the user&\#x27;s own understanding of the problem — and their ability to explain, defend, or maintain the resulting code — unchanged.

**「Community Discussion」** Commenters largely agreed that the risk lies in delegating judgment rather than typing: Overdrivr argued it is fine to delegate coding but not technical decision-making, noting that crisp upfront thinking has long made implementation fast, while pif described rejecting a first AI-written pull request on the grounds that the author must understand and be able to summarize any code the team must maintain. Vanelsas put it more bluntly, warning that current models make it easy to &\#x27;outsource your brain&\#x27; and that resisting that ease is worthwhile, though he considered the models useful in many other ways.

<details><summary>References</summary>
<ul>
<li><a href="https://vk.ru/wall-240944168_9991">О’Салливан объясняет, как верные ответы ИИ скрывают пробелы...</a></li>

</ul>
</details>

**Tags**: `#generative AI`, `#AI-assisted coding`, `#intellectual debt`, `#software engineering culture`, `#AI reliance`

---

<a id="item-tech-news-10"></a>
### [Prelude 9B: fully open European LLM released under Apache 2.0](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

The OpenEuroLLM project has released Prelude 9B, a European large language model shipped with its base model, pre-anneal and post-anneal checkpoints \(instruct pending\), intermediate checkpoints, training data, training configuration and code, W&amp;B training logs, and evaluation results — all under Apache 2.0. The model was trained on EuroHPC supercomputers, including Leonardo and LUMI, as part of Europe&\#x27;s AI sovereignty effort. A 32B model is reportedly next, with its training progress publicly trackable on Hugging Face.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**「Background」** Prelude 9B is the first experimental release from OpenEuroLLM, a European initiative to build open multilingual foundation models. The project describes it as a multilingual dense base model — not an instruction-tuned assistant — trained on roughly 10 trillion tokens on the Leonardo supercomputer, one of the systems funded by the European High-Performance Computing Joint Undertaking \(EuroHPC JU\), a European Commission-backed initiative that also backs the LUMI supercomputer.

**「Impact」** Because the training data, code, and logs are all openly available under Apache 2.0, developers and researchers can reproduce, audit, and build on the full training pipeline rather than only the model weights — a level of openness most open-weight releases do not offer. The instruct variant is not yet available, so users wanting a tuned model will need to wait or fine-tune the base checkpoints themselves.

**「Community discussion」** Commenters largely welcomed the release, with armcat emphasizing that the training and data-prep code are genuinely open source with full observability into training runs, and prideout noting the upcoming 32B model&\#x27;s public progress tracker. Some skepticism was voiced: smayokart suspected such EU-funded projects may be motivated mainly by funding access and questioned their real-world impact, while TobiasJacob argued the signal of Europe attempting to catch up may matter more than the 9B model&\#x27;s results.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B - OpenEuroLLM</a></li>
<li><a href="https://explainx.ai/blog/openeurollm-prelude-9b-training-data-code-apache-december-2026">Prelude 9B: OpenEuroLLM Publishes Data, Code, 10T Tokens ...</a></li>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#large-language-models`, `#europe`, `#ai-sovereignty`, `#model-release`

---

<a id="item-tech-news-11"></a>
### [Ethereum researchers outline emergency hard fork to save funds from quantum theft](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901) ⭐️ 7.0/10

A post on ethresear.ch \(dated 2024, resurfaced on Hacker News\) proposes a plan for how Ethereum could hard-fork to preserve most user funds if a quantum computer suddenly became capable of breaking its cryptography. The proposal includes reverting all blocks after the first block where large-scale theft is clearly occurring, then recovering funds through a fork that no longer relies on exposed key material. It is a research proposal and contingency plan, not a shipped capability or an official Ethereum roadmap commitment.

hackernews · olaird25 · Dec 3, 20:15 · [Discussion](https://news.ycombinator.com/item?id=50751763)

**「Background」** Ethereum accounts are secured by elliptic-curve signatures, which a sufficiently powerful quantum computer could break by deriving private keys from public keys; funds sitting in accounts that have never transacted are protected only by a hash of the key, while any address that has sent a transaction has exposed its public key as-is. The proposal, attributed to Vitalik Buterin, describes an emergency hard fork that would revert theft transactions and require users to prove ownership and migrate to new wallet software, an approach that echoes the controversial 2016 DAO fork, when Ethereum reversed a major exploit early in its history.

**「Why it matters」** If such an emergency ever materialized, executing the plan would require broad consensus on a retroactive transaction rollback, something Ethereum has only done once \(the 2016 DAO fork\) and which commenters argue would be far harder today because stolen funds could move to systems beyond the fork&\#x27;s reach, including tokens and other cryptocurrencies that depend on the Ethereum blockchain. The proposal is a starting point for protocol planning, not a guarantee that funds could actually be saved.

**「Community reaction」** Commenter Animats argued that a retroactive transaction cancellation &\#x27;probably wouldn&\#x27;t fly now&\#x27; given the DAO fork precedent and the risk of litigation from affected token holders. AnotherGoodName raised a technical objection: since public keys are revealed whenever a transaction is made, keys for actively used accounts may already be exposed, which the fork plan would need to account for.

<details><summary>References</summary>
<ul>
<li><a href="https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901">How to hard - fork to save most users &#x27; funds in a quantum ...</a></li>
<li><a href="https://www.pqabelian.io/blog/a-response-to-how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency-by-vitalk-buterin">A response to How to hard - fork to save most users ’ funds in ...</a></li>

</ul>
</details>

**Tags**: `#ethereum`, `#post-quantum-cryptography`, `#blockchain-security`, `#hard-fork`, `#cryptocurrency`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [vLLM Day-0 Support for Qwen4-35B-A3B](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

rss · vLLM Blog · Dec 4, 00:00

**「Background」** Qwen4-35B-A3B pairs a native 1M-token context with just 3B active parameters, a combination that pressures serving from both sides: long contexts normally demand huge KV caches, while small per-step work exposes CPU, launch, and sampling overhead that larger models hide.

**「Solution」** The vLLM team&\#x27;s day-0 support, covering NVIDIA Blackwell and Hopper, AMD MI350X/MI355X, and Alibaba T-Head Zhenwu PPUs, exploits the model&\#x27;s hybrid design: 30 Gated DeltaNet layers hold a fixed-size state, so only the 10 Qwen Sparse Attention layers keep a KV cache, in the NVFP4 format the model was trained for, bringing a 1M-token context to 8 GiB instead of the 80 GiB BF16 full attention would need. The 20B N-gram table stays in pinned host memory, gathered over a side stream while the preceding layer runs. For roughly 4 ms decode steps, vLLM updates MTP indexer metadata in place on the GPU so draft steps 2 and 3 replay as one CUDA graph, splits top-k/top-p masking across SMs \(the old kernel used at most 4 of a B300&\#x27;s 148\), and overlaps dependent kernels with PDL. On one B300 with the FP8 checkpoint, the authors report 514 tokens/s for a single request at 1.91 ms P50 TPOT and 46 ms TTFT. In RL, VLLM\_BATCH\_INVARIANT=1 gave 0 / 682,536 bit mismatches between rollout and Megatron-LM training across 10 DAPO steps with all serving features enabled, at 92.7% of standard rollout throughput.

**「Takeaway」** The authors&\#x27; larger point is that architecture-aware serving — hybrid linear attention, quantized sparse KV, host-resident embeddings — can make a 1M-token context fit on a single GPU. Batch-invariant kernels then make bitwise-identical RL practical on day 0, at a measured cost of roughly 7-11% rollout throughput.

**Tags**: `#vllm`, `#inference-optimization`, `#mixture-of-experts`, `#sparse-attention`, `#reinforcement-learning`

---

<a id="item-tech-blog-2"></a>
### [AI Mathematics Doesn&\#x27;t Rely on Brute Force](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force/) ⭐️ 6.0/10

rss · Sean Goedecke · Dec 4, 00:00

**「Background」** A common explanation for recent AI-driven mathematical results is brute force: models generate millions of candidate proofs that are then checked by Lean, a programming language that can conclusively verify formalized proofs. On this view, Claude proving the Riemann Hypothesis would be no more creative than a GPU producing a valid Bitcoin hash. Sean Goedecke argues this explanation is wrong.

**「Solution」** Goedecke&\#x27;s central claim is that AI proofs are discovered through human-like natural-language reasoning and only formalized in Lean afterward. Since most of this work happens behind closed lab doors, the evidence is limited and partly secondhand, but he finds it decisive: OpenAI&\#x27;s August proofs drop describes proofs being found and prepared into manuscripts before Lean formalization; its October drop claims the ETH disproof was discovered in natural language a day before formalization, with the local smoothing conjecture following the same pattern. Mathematician Kevin Buzzard reports being told OpenAI&\#x27;s May disproof of the Unit Distance conjecture was not formalized in Lean at all, and relays colleague Akhil Mathew generating a counterexample with Sol and needing a separate tool, Fable, for formalization. Anthropic&\#x27;s Riemann Hypothesis lower-bound work was reportedly written up informally first, and its released subagent transcript contains extensive natural-language reasoning but no Lean code. Formal-search systems do exist—DeepMind&\#x27;s AlphaProof, and Harmonic&\#x27;s Aristotle which mixes both approaches—but Goedecke argues they are not behind the headline results. He concedes a sense in which natural-language reasoning is itself brute force, trying many human-like reasoning strategies, and notes AI proofs have not yet produced genuinely new mathematical ideas. Still, he maintains LLMs combine existing ideas the way human mathematicians do, not like brute-force solvers.

**「Takeaway」** Goedecke suggests the brute-force explanation persists because it lets people preserve the belief that AI cannot have creative insight, when the evidence points to LLMs reasoning about mathematics in a recognizably human way. Readers should weigh that the argument rests on limited, largely secondhand evidence from the labs themselves.

**Tags**: `#ai-mathematics`, `#formal-verification`, `#lean`, `#llm-reasoning`, `#proof-discovery`

---

## Financial News

<a id="item-finance-news-1"></a>
### [美国放宽电力设施建设监管，特朗普称将赶上中国](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 7.0/10

Trump signed a bipartisan law easing regulation and permitting for power generation, transmission and pipeline infrastructure, requiring data center operators to cover all transmission costs, a change with significant implications for the US energy sector.

telegram · zaihuapd · Dec 4, 01:20

**Tags**: `#US energy policy`, `#permitting reform`, `#electricity transmission`, `#data centers`, `#regulation`

---