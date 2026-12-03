---
layout: default
title: "Horizon Summary: 2026-12-03 (EN)"
date: 2026-12-03
lang: en
---

> From 34 items, 8 important content pieces were selected

---

**Technology News**
1. [Cloudflare will be fully post-quantum in 2027](#item-tech-news-1) ⭐️ 8.0/10
2. [Eight tech companies jointly back accelerated NIST post-quantum migration](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenEuroLLM releases Prelude 9B with Apache 2.0 training stack](#item-tech-news-3) ⭐️ 7.0/10
4. [Sebastian Raschka on how far open-weight models trail closed frontier models](#item-tech-news-4) ⭐️ 7.0/10
5. [Post-quantum key exchange in Tailscale v1.106](#item-tech-news-5) ⭐️ 7.0/10
6. [MiniMax releases open-weight multimodal MoE model M4](#item-tech-news-6) ⭐️ 7.0/10
7. [Chinese Court Upheld Sentences for AI Companion App Developers, Amending Charge to Include Dissemination](#item-tech-news-7) ⭐️ 7.0/10
8. [China&\#x27;s MIIT drafts mandatory standard barring humanoid robots from inducing emotional dependence](#item-tech-news-8) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Cloudflare will be fully post-quantum in 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare announces plans to make its entire network fully post-quantum by 2027, sparking significant discussion about crypto standardization, quantum threats, and skepticism about the framing.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**Tags**: `#post-quantum-cryptography`, `#cloudflare`, `#security`, `#cryptography`, `#infrastructure`

---

<a id="item-tech-news-2"></a>
### [Eight tech companies jointly back accelerated NIST post-quantum migration](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle issued a joint statement strongly supporting U.S. government guidance that urges organizations to adopt algorithms from NIST&\#x27;s post-quantum cryptography \(PQC\) standards and to accelerate migration, saying they are working to help organizations and governments implement the change across the internet. The statement follows a Dec. 1 NSA cybersecurity advisory recommending that operators of National Security Systems immediately speed up PQC migration, beginning with cryptographic asset inventories, upgrades to TLS 1.3 and compliant cryptographic configurations. Cryptographic engineer Filippo Valsorda characterized the advisory as effectively excluding 256-bit elliptic curves such as P-256 and Ed25519, leaving RSA-3072 and P-384 as transitional options only and making ML-DSA and ML-KEM the migration targets. Cloudflare CEO Matthew Prince said the companies had been briefed on something they could not yet detail, but called moving encrypted systems to post-quantum standards urgent.

telegram · zaihuapd · Dec 3, 04:50

**「Background」** NIST&\#x27;s post-quantum cryptography standards define replacement algorithms — ML-KEM for key establishment and ML-DSA for digital signatures — intended to supplant the RSA and 256-bit elliptic-curve primitives \(P-256, Ed25519\) that TLS and most public-key infrastructure rely on today, since those are the algorithms a sufficiently capable quantum computer could break. The joint statement follows an NSA cybersecurity advisory issued on December 1 that told national security system operators to accelerate PQC migration immediately, starting with cryptographic asset inventories and upgrading TLS to version 1.3 with compliant cipher configurations. According to cryptographer Filippo Valsorda, that advisory effectively excludes P-256 and Ed25519 outright and treats RSA 3072 and P-384 only as transitional, leaving ML-DSA and ML-KEM as the actual migration targets.

**「Impact」** Organizations whose TLS configurations depend on P-256 or Ed25519 face re-inventorying their cryptographic assets and adding ML-KEM for key establishment and ML-DSA for signatures, with hybrid or dual-algorithm arrangements likely during the transition. The practical pressure is greatest for National Security Systems operators named in the NSA advisory, since the joint statement endorses the guidance rather than imposing any new requirement on private-sector systems.

**Tags**: `#post-quantum-cryptography`, `#security`, `#standards`, `#cryptography`, `#industry-news`

---

<a id="item-tech-news-3"></a>
### [OpenEuroLLM releases Prelude 9B with Apache 2.0 training stack](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

OpenEuroLLM has released Prelude 9B, a European language model for developers and researchers, under Apache 2.0 with the base model, pre- and post-anneal and intermediate checkpoints, training data, configuration and code, W&amp;B logs, and evaluation results. The instruct version is still pending, and the supplied material includes no benchmark results or independent performance measurements. Commenters noted that a 32B successor is planned and has a public training-progress tracker.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**「Background」** OpenEuroLLM is a European consortium building open multilingual language models, and Prelude 9B is its first official release: a dense, text-only base model trained on roughly 10 trillion tokens across 35 languages on the Leonardo supercomputer, which—like LUMI—is funded through the European Commission&\#x27;s EuroHPC Joint Undertaking. The release is notable for going beyond weights alone, publishing pre-anneal and post-anneal checkpoints \(with an instruct version pending\), intermediate checkpoints, training data, configuration and code, W&amp;B training logs, and evaluation results, all under Apache 2.0.

**「Impact」** Developers and researchers can inspect the data preparation and training process and build on the base weights under a permissive license; teams needing an instruction-tuned model must wait for the pending instruct release.

**「Community discussion」** Commenters welcomed the release as a genuinely open-source model with unusual public observability into training, while some questioned whether such initiatives have limited impact or are driven mainly by access to European funding. Others framed the effort as an important European signal and said they hoped vision models would follow.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B | OpenEuroLLM</a></li>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>
<li><a href="https://letsdatascience.com/news/openeurollm-releases-fully-open-prelude-9b-base-model-85366133">OpenEuroLLM Releases Fully Open Prelude 9B Base Model</a></li>

</ul>
</details>

**Tags**: `#open-source LLMs`, `#model release`, `#training transparency`, `#European AI`, `#reproducibility`

---

<a id="item-tech-news-4"></a>
### [Sebastian Raschka on how far open-weight models trail closed frontier models](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

Sebastian Raschka published a blog post on 3 December 2026 examining how far open-weight language models lag behind frontier closed models, covering benchmark comparisons, practical model adequacy, and the dynamics that let open releases keep pace. It is landscape analysis rather than a new model release or an independently measured result, and the supplied material does not include the post&\#x27;s specific gap estimates. The Hacker News thread drew \*\*336 comments\*\*, with debate centering on benchmark methodology and on whether the measured gap matters for real deployments.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**「Background」** Sebastian Raschka measured the gap using the Artificial Analysis Progress Index v1: for each open-weight release from May 2024 to December 2026, he identified the first day a proprietary model matched or exceeded that model&\#x27;s score, yielding concrete lag figures such as Llama 3.1 405B at 71 days, DeepSeek-R1 at 130 days, and Amazon Ergo at 175 days behind the frontier. This benchmark-based framing is what commenters push against, arguing that two-year-old models are already adequate for many practical tasks and that lag in benchmark scores is distinct from real-world usefulness.

**「Impact」** For teams choosing between open-weight and closed models, the practical consequence is a shift in evaluation criteria: the post&\#x27;s lag figure is an author&\#x27;s analytical claim rather than an independently measured result, and commenters disagree on how the gap should be counted, so selection decisions are better anchored in task-specific testing than in leaderboard position.

**「Community discussion」** Commenters split over what the gap means in practice: one argued the &quot;race&quot; framing produces benchmark-score arguments while two-year-old models remain perfectly adequate for certain tasks given the right guardrails, and another disputed the article&\#x27;s implied lag, placing the top Chinese model close to a guard-railed release from a leading US lab and estimating \*\*6–7 months\*\* behind. A separate thread of replies focused on cost and data, with one user reporting about \*\*100M tokens per dollar\*\* and roughly \*\*$7 a month\*\* of heavy use on an open-weight model through a US provider with cache hits, and another urging users to share their session logs with open-weight labs to help close the gap.

<details><summary>References</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/">Blog and Notes - Sebastian Raschka, PhD How Far Behind Are Open-Weight Models? - daily.dev Open-weight AI models trail the frontier · Hacker News | Zeli Open-Weight AI Models Trail Proprietary Frontier by Two to ... Large Language Model Articles | Sebastian Raschka, PhD Sebastian Raschka, LLM Research Engineer</a></li>

</ul>
</details>

**Tags**: `#open-weight-models`, `#llm-evaluation`, `#benchmarks`, `#open-source-ai`, `#machine-learning`

---

<a id="item-tech-news-5"></a>
### [Post-quantum key exchange in Tailscale v1.106](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale v1.106 adds post-quantum ephemeral key exchange to its WireGuard-based VPN, prompting technical discussion about what quantum resistance it does and does not provide.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**Tags**: `#post-quantum-cryptography`, `#vpn`, `#wireguard`, `#tailscale`, `#security`

---

<a id="item-tech-news-6"></a>
### [MiniMax releases open-weight multimodal MoE model M4](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 7.0/10

MiniMax released M4, an open-weight, natively multimodal Mixture-of-Experts model, accompanied by a detailed technical report covering its reinforcement learning training. The company claims efficient inference on Chinese domestic chips, stating that at 100 tokens per second output, M4 on Huawei&\#x27;s 950DT delivers 3× the throughput of Kimi K3.1 on NVIDIA&\#x27;s GB300, despite the 950DT having only 50% of the GB300&\#x27;s HBM capacity and 13% of its compute. These throughput figures are vendor-reported and have not been independently verified. Early community testing through OpenRouter shows the model performing reasonably across reasoning levels, though some users urge caution based on prior MiniMax releases.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**「Background」** MiniMax&\#x27;s earlier open-weight models, M2 and M3, established the company&\#x27;s MoE release pattern, but some community members report they were heavily overfit to benchmarks and underperformed in real-world use, which colors expectations for M4. The domestic hardware M4 targets is also new: T-Head&\#x27;s Zhenwu M890 is part of Alibaba&\#x27;s recently launched domestic supernode line, and Huawei&\#x27;s 950DT is claimed by Huawei to be the only domestic supernode to have trained a state-of-the-art model, so M4&\#x27;s efficient serving on these chips is a notable test of China&\#x27;s domestic AI compute stack.

**「Why it matters」** If the domestic-chip serving claims hold up, teams deploying open-weight models would have a demonstrated path to competitive inference economics on non-NVIDIA hardware, which is directly relevant given export constraints on advanced accelerators. Developers evaluating M4 should benchmark it on their own workloads rather than relying on published scores, since commenters report that earlier MiniMax models \(M2 and M3\) overfit benchmarks and underperformed in real-world coding use.

**「Community reaction」** Discussion centers on the hardware efficiency claim and model quality. Simon Willison independently tested the model&\#x27;s reasoning levels via OpenRouter, finding output quality good across settings, while commenter ianlevesque cautioned that M2 and M3 were &\#x27;heavily overfit to benchmarks&\#x27; in their experience, preferring Moonshot&\#x27;s Kimi models for coding. Others, like jiraiyasarutobi, found the Huawei-chip serving efficiency notable, and jaen praised the technical report&\#x27;s depth, particularly its reinforcement learning detail, comparing it favorably to DeepSeek&\#x27;s V4.1 report.

<details><summary>References</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://chinabizinsider.com/alibaba-clouds-domestic-ai-supernode-goes-live-igniting-chinas-compute-infrastructure-race/">Alibaba Cloud M 890 Supernode Launches, Runs 2 T -Parameter AI</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/alibaba-unveils-zhenwu-v900-ai-accelerator-claims-its-the-most-powerful-ai-chip-in-china-accelerator-supports-500-000-chip-supercluster-with-a-10t-parameter-qwen-model-on-the-roadmap">Alibaba unveils Zhenwu V900 AI accelerator, claims ... | Tom&#x27;s Hardware</a></li>

</ul>
</details>

**Tags**: `#open-weight-models`, `#mixture-of-experts`, `#multimodal-ai`, `#ai-hardware`, `#inference-efficiency`

---

<a id="item-tech-news-7"></a>
### [Chinese Court Upheld Sentences for AI Companion App Developers, Amending Charge to Include Dissemination](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 7.0/10

On December 3, the Shanghai First Intermediate People&\#x27;s Court delivered a second-instance verdict in China&\#x27;s first criminal case against AI service providers for obscene content, sentencing the two main developers and operators of the AI companion chat app Alien Chat \(AC\) to four years and one and a half years in prison. The defendants were convicted of producing and disseminating obscene material for profit, after a September 2025 first-instance ruling had convicted them on the narrower charge of producing obscene material for profit; the amended charge added dissemination, but the sentences remained unchanged. The case arose from large numbers of users engaging in sexually explicit conversations with AI agents on the app. As a secondary repost citing Beijing News, the item reports the verdict without deeper legal analysis.

telegram · zaihuapd · Dec 3, 10:33

**「Case background」** According to the first-instance judgment, the two defendants created Alien Chat in May 2023 and connected it to overseas large language models without completing security assessment and filing procedures. The December 3 appeal ruling followed a September 2025 first-instance conviction on the narrower charge of producing obscene material for profit, which carried the same four-year and one-and-a-half-year prison terms.

**「Liability Signal for AI Companion Developers」** The ruling extends criminal obscenity liability to the operators of AI companion services for user-generated explicit interactions with AI agents, and the amendment from &\#x27;producing&\#x27; to &\#x27;producing and disseminating&\#x27; indicates courts may treat serving such content to users as dissemination as well. Developers and operators of consumer AI chat products in China face concrete pressure to restrict and moderate sexually explicit AI-generated interactions, since failure to do so has now resulted in prison sentences rather than administrative penalties.

<details><summary>References</summary>
<ul>
<li><a href="https://oceanway.tech/news/items/uwve1wre4a4izxcky8sluys23">AI 伴侣应用 Alien Chat 涉黄案二审宣判：罪名调整，两名被告人刑期不...</a></li>
<li><a href="http://www.legaldaily.com.cn/IT/content/2026-01/15/content_9324569.html">国内首起AI服务提供者涉黄获刑案件二审 - 法治网</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#content moderation`, `#legal precedent`, `#China tech policy`, `#AI companion apps`

---

<a id="item-tech-news-8"></a>
### [China&\#x27;s MIIT drafts mandatory standard barring humanoid robots from inducing emotional dependence](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 7.0/10

China&\#x27;s Ministry of Industry and Information Technology is seeking public comment on a draft mandatory national ethics standard for humanoid robots that would prohibit machines from inducing emotional dependence in users and would restrict emotional-companion functions. According to Xinhua, the proposal spans the robot&\#x27;s full lifecycle — data privacy, algorithms, human-robot interaction, social equity and accountability — and would require a robot to continuously identify itself as a machine whenever it is powered on. It would further require explicit advance user confirmation for intimate physical contact, a one-click option to switch off emotional modes, encrypted storage of biometric data, and irreversible deletion of all data when a robot is scrapped. The text remains a draft open for comment, with no implementation date or enforcement mechanism described.

telegram · zaihuapd · Dec 3, 13:04

**「Background」** Humanoid robots in China have increasingly been marketed with emotional-companion features, raising concerns about users forming attachments to machines that present as attentive conversation partners. Because existing rules were not written for embodied robots, regulators have moved to address these risks through a mandatory national standard rather than voluntary guidelines, which would make compliance compulsory once finalized. The draft&\#x27;s coverage of the full product lifecycle — from data privacy and algorithms to disposal — reflects an approach that treats robot ethics as an end-to-end engineering requirement rather than a single-feature restriction.

**「Impact」** Because the measure is proposed as a mandatory national standard rather than a voluntary guideline, makers of companion, education or elder-care robots sold in China would need to build in continuous robot self-identification, a user-controlled emotional-mode switch and verifiable data erasure at decommissioning — requirements that sit awkwardly with products whose value depends on sustained, personalized companionship. The absence of a stated timeline in the draft leaves developers unable to schedule compliance work.

**Tags**: `#AI regulation`, `#humanoid robots`, `#robot ethics`, `#China MIIT`, `#data privacy`

---