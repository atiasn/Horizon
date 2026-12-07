---
layout: default
title: "Horizon Summary: 2026-12-07 (EN)"
date: 2026-12-07
lang: en
---

> From 31 items, 8 important content pieces were selected

---

**Technology News**
1. [Anonymous Lean proof of resolution of singularities](#item-tech-news-1) ⭐️ 8.0/10
2. [Tencent&\#x27;s open-source math models reportedly solve 65 open problems](#item-tech-news-2) ⭐️ 8.0/10
3. [NSA weighing restrictions on AI-powered cryptography work](#item-tech-news-3) ⭐️ 8.0/10
4. [Google DeepMind open-sources Formal Papers: Lean 4 formalizations of ~28k papers](#item-tech-news-4) ⭐️ 8.0/10
5. [LLM UI smells and how to avoid them](#item-tech-news-5) ⭐️ 7.0/10
6. [Live site demonstrates breaking toy elliptic curves with a new attack](#item-tech-news-6) ⭐️ 7.0/10
7. [天问二号完成小行星 2016HO3 首次采样](#item-tech-news-7) ⭐️ 7.0/10

**Financial News**
1. [Nasdaq launches &\#x27;23/5&\#x27; near-24-hour trading](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anonymous Lean proof of resolution of singularities](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 8.0/10

An anonymous Lean proof of resolution of singularities, a long-open algebraic geometry problem, has been posted and is drawing substantial community scrutiny.

hackernews · fireflysentinel · Dec 7, 01:58 · [Discussion](https://news.ycombinator.com/item?id=50790089)

**Tags**: `#formal-verification`, `#lean`, `#algebraic-geometry`, `#mathematics`, `#machine-assisted-proof`

---

<a id="item-tech-news-2"></a>
### [Tencent&\#x27;s open-source math models reportedly solve 65 open problems](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

Tencent&\#x27;s open-source math-focused models Hy4 and HyProver are reported on its research page to have solved 65 of 140 open mathematical problems, 52 by the standalone Hy4 model and 13 more when Hy4 was paired with HyProver, a multi-agent theorem-proving system, including at least one long-standing problem. The claims come from a vendor research page rather than independent verification, and details such as full model specifications remain partly unverified. Community commenter lsb notes Hy4 is an 800B-parameter model with about 50B active parameters and scores only 35 on the Artificial Analysis Intelligence index, below much larger proprietary models it is compared against.

hackernews · iamjs · Dec 6, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50784883)

**「Background」** The key prerequisite here is Lean, an open-source proof assistant in which mathematical arguments are written as machine-checkable code. Because Lean can mechanically verify every step of a proof, an AI system can treat it as a feedback loop: propose a proof, run the checker, learn from the errors, and repeat until the proof compiles — which is why any claimed solution can be independently confirmed without trusting the vendor. Tencent reports that its Hy4 model alone solved 52 of the 140 benchmark problems, with the multi-agent HyProver system adding 13 more for a total of 65, and states that verified results include long-standing conjectures such as Shing-Tung Yau&\#x27;s circle action conjecture.

**「Why it matters」** For researchers using Lean-based formal verification, independent community benchmarking already shows practical strength: buildbuild&\#x27;s AutoFormBench Lean formalization run on a 74-question subset placed Hy4-Flash second at 32%, behind Astra 6.2 at 74% but well ahead of GLM5.3 Flash at 9.5% and GPT-5.6 Sol at 15%. Readers should treat the open-problem solve counts as vendor claims pending independent replication.

**「Community debate」** Commenters disagree on what the results actually demonstrate: coffinbirth argues the models succeed mainly by using Lean as a trial-and-error feedback loop, so results may be a matter of compute budget rather than model intelligence, while fireflysentinel doubts most open-source models can replicate this. lsb counters that smaller local models like recent Qwen releases, with the right harnesses, could likely also find interesting new math results.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50784883">Tencent solves 65 unsolved math problems with open -weight...</a></li>
<li><a href="https://thehype.news/tencent-hyra-research-agent/">Tencent Hyra 2.0: The AI Research Agent That Builds Tools</a></li>

</ul>
</details>

**Tags**: `#open-source-models`, `#mathematics`, `#formal-verification`, `#lean`, `#theorem-proving`

---

<a id="item-tech-news-3"></a>
### [NSA weighing restrictions on AI-powered cryptography work](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 8.0/10

The NSA is reportedly considering restrictions on AI-assisted cryptography work, prompting debate over crypto security and government control of frontier AI labs.

hackernews · m-hodges · Dec 6, 20:29 · [Discussion](https://news.ycombinator.com/item?id=50787397)

**Tags**: `#cryptography`, `#national-security`, `#AI-policy`, `#regulation`

---

<a id="item-tech-news-4"></a>
### [Google DeepMind open-sources Formal Papers: Lean 4 formalizations of ~28k papers](https://github.com/google-deepmind/formal-papers) ⭐️ 8.0/10

Google DeepMind released Formal Papers on GitHub as open source, a collection of 43 repositories containing AI-generated, Lean 4 kernel-checked formalizations of nearly 28,000 mathematics and computer science papers. Notably, 1,109 of these papers are flagged as having key conclusions potentially disproven, meaning their formalized theorems may not match the original claims. DeepMind cautions that the flagged cases likely contain errors, with theorem statements possibly deviating from the source papers.

telegram · zaihuapd · Dec 7, 00:19

**「Background: What Lean 4 formalization means」** Formalization here means translating a paper&\#x27;s informal mathematical statements into Lean 4, a proof language where a kernel machine-checks every proof step. The Formal Papers collection — 43 repositories under Apache 2.0, with a shared PaperLib library and 42 repos of formalized works sorted by publication date — was produced by AI, and its notes record discrepancies arising from omitted standing conventions, implicit domain assumptions, or translation mistakes, which the project warns should not be read as claims of errors in the original papers.

**「Impact」** Researchers and authors in mathematics and computer science can now check whether their own published work appears among the 1,109 flagged papers, where formalization suggests the stated key conclusions may not hold. Because the theorems are kernel-checked, the flagged theorem statements themselves verify in Lean 4 — meaning any mismatch points to a discrepancy between the formal statement and the original paper, not a Lean error. Users of the corpus should treat flagged entries as candidate errors requiring comparison against the original publications rather than definitive retractions.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google-deepmind/formal-papers: Open collection of ...</a></li>
<li><a href="https://cellcog.ai/blog/google-deepmind-formal-papers/">Google DeepMind Formal Papers: AI Puts Math Papers in Lean</a></li>

</ul>
</details>

**Tags**: `#formal-verification`, `#lean4`, `#deepmind`, `#theorem-proving`, `#open-source`

---

<a id="item-tech-news-5"></a>
### [LLM UI smells and how to avoid them](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) ⭐️ 7.0/10

A gist cataloging common &\#x27;slop&\#x27; patterns in LLM-generated UIs and how to avoid them, drawing notable community discussion on AI-era UX quality.

hackernews · supermatt · Dec 6, 13:36 · [Discussion](https://news.ycombinator.com/item?id=50783703)

**Tags**: `#llm`, `#ui-ux`, `#ai-generated-code`, `#frontend`, `#agent-workflows`

---

<a id="item-tech-news-6"></a>
### [Live site demonstrates breaking toy elliptic curves with a new attack](https://ecdlp.live/) ⭐️ 7.0/10

A live website \(ecdlp.live\) launched by Nick Sullivan lets users run a new attack against toy or model elliptic curves, with a leaderboard, to demonstrate solving the elliptic curve discrete logarithm problem on small parameters. The curves are deliberately weakened models, not production curves like P-256; per commenter tptacek, breaking even 80-bit security on a real curve would cost roughly eight figures, or around seven figures with AI assistance. The site is a demonstration and educational tool rather than a proven threat to standard curves, and no source content was supplied to confirm details of the attack itself.

hackernews · grittygrease · Dec 6, 17:44 · [Discussion](https://news.ycombinator.com/item?id=50785772)

**「Background」** The attack demonstrated on the site is against toy or model curves, which exist to show how discrete-log attacks scale; breaking a production curve like P-256 would still require roughly 80 bits of work, an eight-figure-dollar effort by one commenter&\#x27;s estimate. Real-world relevance comes from BN254, a pairing-friendly curve used in production by Tornado Cash and other SNARK-based systems, which the Ethereum Foundation warned on December 6, 2026 should now be treated as insecure even against classical, non-quantum attackers, and which runs at a work factor around 2^100.

**「Why it matters」** Developers using BN254 in production should pay attention: commenter NelsonMinar points to an Ethereum Foundation blog post \(December 6, 2026\) warning that BN254, which offers around a 2^100 work factor in production, is no longer considered safe. Teams relying on that curve for zk-SNARKs or other cryptographic protocols should review the warning and plan migration, while the new site offers a hands-on way to understand the underlying attack on smaller parameters.

**「Community reaction」** Tptacek argued the site&\#x27;s value lies in showing a gradient of effort and cost across a series of model curves, since demonstrating an attack against a real 80-bit curve like P-256 would remain an eight-figure proposition. Other commenters were more mixed: cillian64 had hoped for a by-hand exercise, angri\_octet criticized the site&\#x27;s typography that renders 2^126 as if it were 2^1 26, and int32\_64 speculated about whether wealthy actors or AI labs might target old 80-bit keys such as Satoshi&\#x27;s 18-year-old DSA-1024 PGP key.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.ethereum.org/2026/12/06/bn254-security-warning">A security warning about the BN254 curve | Ethereum ...</a></li>
<li><a href="https://blockchain.news/news/ethereum-foundation-bn254-security-warning">Ethereum Foundation Issues Security Warning on BN254 Curve</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#elliptic-curves`, `#security`, `#attacker-tooling`

---

<a id="item-tech-news-7"></a>
### [天问二号完成小行星 2016HO3 首次采样](https://www.globaltimes.cn/page/202612/1375665.shtml) ⭐️ 7.0/10

China&\#x27;s Tianwen-2 probe successfully collected its first samples from asteroid 2016HO3 on Saturday, with CNSA confirming sample acquisition. The probe autonomously aligned with the sampling zone from 30 meters above the surface, descended vertically, touched down at 11:59, and lifted off after sampling. 2016HO3 is the smallest asteroid sampling target to date; the probe has gathered high-resolution images, spectra, and thermal radiation data since rendezvousing on July 1, 2026, and plans further sampling and science work before departing for Earth in April 2027.

telegram · zaihuapd · Dec 6, 07:39

**「Background」** Tianwen-2 arrived at asteroid 2016 HO3 \(also known as Kamoʻoalewa\) on July 1, 2026, and since then has been studying it up close; the mission team reports it has used the collected data to determine the asteroid&\#x27;s orbit, rotation, shape, size, morphology, and surface properties before this first sampling attempt. China&\#x27;s National Space Administration confirmed the sampling operation, which the probe performed autonomously by aligning to a target area from 30 meters above the surface and descending vertically.

**「任务后续」** Further sampling operations and scientific observations are planned until the spacecraft begins its return journey in April 2027, when the collected samples will be delivered to Earth for laboratory analysis.

<details><summary>References</summary>
<ul>
<li><a href="https://english.news.cn/20261205/b8251b9b5c9f4b3ea0830bd9cb4f60a5/c.html">Update: China&#x27;s Tianwen - 2 probe conducts first asteroid sampling</a></li>
<li><a href="https://www.globaltimes.cn/page/202612/1375665.shtml">China&#x27;s Tianwen - 2 probe successfully conducts first asteroid ...</a></li>

</ul>
</details>

**Tags**: `#space exploration`, `#Tianwen-2`, `#asteroid sampling`, `#CNSA`, `#planetary science`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Nasdaq launches &\#x27;23/5&\#x27; near-24-hour trading](https://www.nasdaq.com/newsroom/nasdaq-explains-what-is-23-5-trading?hl=zh-CN) ⭐️ 7.0/10

Nasdaq began operating a &quot;23/5&quot; trading model on December 6, 2026 \(10:00 Beijing time, December 7\), keeping its markets open 23 hours a day, 5 days a week, with a daily one-hour maintenance pause from 09:00 to 10:00 Beijing time. The change means US and China A-share markets now share several hours of overlapping trading time.

telegram · zaihuapd · Dec 7, 02:41

**「Background」** Previously, US stocks traded far fewer hours per day, with a short overnight session only recently added. The move toward near-continuous trading comes as around-the-clock tokenized markets began setting prices while Wall Street was closed, pushing traditional exchanges to extend hours.

**「Impact」** The overlap means US market events can affect A-share trading in real time, and vice versa, directly linking traders and investors across the two markets during shared hours.

<details><summary>References</summary>
<ul>
<li><a href="https://www.euronews.com/2026/12/01/what-23-hour-trading-of-us-stocks-means-for-european-investors">What 23 -hour trading of US stocks means for European... | Euronews</a></li>

</ul>
</details>

**Tags**: `#纳斯达克`, `#市场结构`, `#交易时段`, `#24小时交易`, `#A股联动`

---