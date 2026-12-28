---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 30 items, 12 important content pieces were selected

---

**Technology News**
1. [Nvidia AI Chips Now Consume 6–9% of Global EUV Lithography Capacity](#item-tech-news-1) ⭐️ 8.0/10
2. [Linux Idles at 2.56W vs macOS&\#x27;s 4.78W on M4 Max, Claiming up to 2.8× Battery Life](#item-tech-news-2) ⭐️ 7.0/10
3. [Essay argues AI consolidation risks &\#x27;pulling up the ladder&\#x27; for independent research](#item-tech-news-3) ⭐️ 7.0/10
4. [GPU JSON Parsing Algorithm Draws HN Debate on Benchmarks vs simdjson](#item-tech-news-4) ⭐️ 7.0/10
5. [40th Chaos Communication Congress &\#x27;Model\_Citizens&\#x27; Begins with Livestreams](#item-tech-news-5) ⭐️ 7.0/10
6. [Asahi Linux Progress Report 7.4 Details Reverse Engineering of Apple Silicon Hardware](#item-tech-news-6) ⭐️ 7.0/10
7. [AI debt insurance cost surges to record level](#item-tech-news-7) ⭐️ 7.0/10
8. [Simon Willison Endorses Armin Ronacher&\#x27;s Essay on Agentic Engineering and Open Source](#item-tech-news-8) ⭐️ 7.0/10
9. [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](#item-tech-news-9) ⭐️ 7.0/10
10. [OpenAI claims its AI proved a stronger form of the BSD conjecture](#item-tech-news-10) ⭐️ 7.0/10
11. [特朗普拒绝签署芯片出口管制法案，但也不否决，法案仍将于 1 月 1 日成法](#item-tech-news-11) ⭐️ 7.0/10

**Financial News**
1. [中国前11月工业企业利润增长14.8%，电子设备利润翻倍](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Nvidia AI Chips Now Consume 6–9% of Global EUV Lithography Capacity](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 8.0/10

Epoch AI data indicates Nvidia&\#x27;s AI chips now account for 6–9% of worldwide EUV lithography capacity, a sharp rise from roughly 1% in 2023. The figure quantifies how rapidly AI accelerator demand is claiming a share of a scarce, leading-edge fabrication resource dominated by ASML&\#x27;s EUV tools. The underlying analysis was shared via Hacker News, and the detailed source report was not included, so the methodology behind the estimate could not be reviewed here.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**「What EUV lithography is and why it matters」** EUV \(extreme ultraviolet\) lithography is the process that patterns the smallest features on leading-edge chips using light at a ~13.5nm wavelength, and it is produced exclusively by ASML, the sole Dutch supplier of EUV machines. The share attributed to Nvidia depends heavily on memory vendors: SK hynix and Samsung use EUV to make HBM 3E and HBM 4 memory, while Micron produces HBM with older DUV lithography, so Nvidia&\#x27;s total footprint includes both its processors and the AI memory built around them.

**「Why it matters」** Rising AI demand for EUV capacity could tighten wafer allocation for other leading-edge products, since EUV tool output is limited and heavily backlogged. For chip buyers and startups, this means AI-adjacent products—especially AI-specific memory like HBM—are increasingly prioritized in fab schedules, which may raise costs or extend lead times for non-AI leading-edge silicon.

**「Community reaction」** Commenters flagged that roughly 50% of EUV capacity is reportedly used for HBM production, which one user \(simpaticoder\) argued concentrates advanced manufacturing around AI data centers and leaves little commodity hardware for startup innovation. Others focused on supply-chain fragility: waynecochran noted the risk of a single Dutch company \(ASML\) being a chokepoint, while londons\_explore questioned what consumes the remaining ~91% of EUV capacity.

<details><summary>References</summary>
<ul>
<li><a href="https://cisoclub.ru/ii-chipy-nvidia-mogli-zanjat-6-9-mirovyh-moshhnostej-litografii-v-zhjostkom-ultrafiolete/">ИИ-чипы Nvidia могли занять до 9 % мировых мощностей...</a></li>
<li><a href="https://dzen.ru/b/azFEfXwwMgo1H5tI">Чипы Nvidia занимают растущую долю мировых мощностей EUV ...</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#nvidia`, `#ai-hardware`, `#euv-lithography`, `#supply-chain`

---

<a id="item-tech-news-2"></a>
### [Linux Idles at 2.56W vs macOS&\#x27;s 4.78W on M4 Max, Claiming up to 2.8× Battery Life](https://axxzywastaken.github.io/aurora-feed/) ⭐️ 7.0/10

Benchmarks shared by user cwaffles show Linux idling at 2.56W versus 4.78W on macOS on an M4 Max MacBook — 46% less power — translating to roughly 39 hours versus 21 hours of idle battery life, or up to 2.8× longer. The reporter attributes the gain to zero GPU wakeups for a static desktop and background work running on the efficiency cores. Important caveats: the tests were run at low screen brightness with 12-second samples, so real-world battery life may differ substantially.

hackernews · cwaffles · Dec 28, 00:56 · [Discussion](https://news.ycombinator.com/item?id=51080048)

**「Background」** Apple&\#x27;s M4-based MacBook Pro has been widely praised for battery endurance — reviewers testing the M4 Pro 16-inch model called it the longest-lasting laptop they had measured — so expectations for the hardware&\#x27;s power efficiency are already high. This makes the reported gap surprising: rather than comparing Linux to other laptops, the benchmark compares Linux to macOS running on Apple&\#x27;s own hardware, where macOS is normally assumed to be best tuned for the chip&\#x27;s power management.

**「Why it matters」** For developers running Linux on Apple Silicon, these numbers — if reproducible under broader conditions — suggest that Apple&\#x27;s power management trade-offs can be bypassed by an open driver stack, making a MacBook with Linux a candidate for the longest-lasting idle battery of any laptop. Anyone wanting to verify should note the low-brightness, short-sampling test conditions and ideally measure power draw on their own hardware before switching.

**「Community reaction」** Commenter kbuck argued that if the numbers hold, Linux on a MacBook becomes &\#x27;the best developer laptop, period&\#x27;, since Apple already makes the best hardware while macOS&\#x27;s design friction forces third-party fix-it utilities; jcims offered a 30-year-old anecdote of Linux running much cooler than Windows on fanless laptops, suggesting the pattern is familiar. Others were more practical: kinnth asked how to test this on a MacBook without fully switching, and purpleidea wished for a Lenovo ARM64 laptop with an Ethernet port offering similar battery life.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomsguide.com/computing/laptops/i-just-tested-the-macbook-pro-m4-pro-battery-and-its-the-longest-lasting-laptop-ever">I just tested the MacBook Pro M 4 Pro battery — and... | Tom&#x27;s Guide</a></li>

</ul>
</details>

**Tags**: `#linux`, `#apple-silicon`, `#battery-life`, `#power-management`, `#macbook`

---

<a id="item-tech-news-3"></a>
### [Essay argues AI consolidation risks &\#x27;pulling up the ladder&\#x27; for independent research](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 7.0/10

A widely discussed essay by developer Josh Strange argues that consolidating frontier AI capability under a handful of corporations risks &\#x27;pulling up the ladder&\#x27; for independent researchers and society, framing open access to AI models as a matter of both innovation and justice. The essay contends that if the most capable models remain locked behind corporate access controls, people outside those companies may lose the ability to do serious research with them. It also argues that civil disobedience and challenging unjust rules require tools that remain broadly available, a passage several commenters singled out for praise. The piece is an opinion argument, and its core claims about future consolidation are speculative rather than a report of any shipped change.

hackernews · joshstrange · Dec 27, 15:02 · [Discussion](https://news.ycombinator.com/item?id=51074546)

**「Background」** The essay enters a long-running debate over whether frontier AI models should be released openly or kept proprietary. Openly available weights let independent researchers, startups, and individuals run, inspect, and build on models without permission from the labs that trained them, while closed, API-only access concentrates that power in the small number of corporations with the capital to train frontier systems. As training costs have risen and a few labs have pulled ahead, concern that independent AI research could become effectively gated has grown — a worry the essay frames as a matter of innovation and social justice rather than mere industry preference.

**「How readers responded」** Commenter dw\_arthur said a screenshot of mathematician Terence Tao questioning an open model left them worried that future research access may depend on employment at a few American corporations, hoping 2026 does not become a high point in how useful AI is allowed to be to the average person. Pushing back, skybrian argued that independence rather than equality is the more realistic goal — reducing dependence on any one AI lab by staying ready to switch models — and the author, posting as joshstrange, joined the thread and said he cut a section arguing frontier models deserve to be in the public domain, possibly to be published separately.

**Tags**: `#AI policy`, `#open source AI`, `#tech industry consolidation`, `#frontier models`, `#societal impact of AI`

---

<a id="item-tech-news-4"></a>
### [GPU JSON Parsing Algorithm Draws HN Debate on Benchmarks vs simdjson](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

A blog post describes an algorithm for parsing JSON on GPUs, built around parallel scan and prefix sums, and is accompanied by the author&\#x27;s Rust project \`pleasant\` on GitHub. The Hacker News submission drew 483 points and roughly 90 comments. The author states that simdjson comparison benchmarks are in progress, so the claimed throughput and energy-efficiency advantages are not yet independently validated.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**「Background」** JSON parsing has traditionally been dominated by highly optimized CPU implementations, most notably simdjson, which uses SIMD instructions to parse documents at high throughput on a single core. GPUs excel at massively parallel workloads but are ill-suited to the branching, state-dependent nature of parsing, so prior GPU efforts have had to rely on parallel primitives. One such prior work is cuJSON, a GPU JSON parser presented at ASPLOS &\#x27;26 in December 2025 and released on GitHub, which some commenters noted resembles the algorithm described in this post.

**「What the community is saying」** Commenter resarytrew argued that data-transfer overhead makes GPU parsing unlikely to help for small documents and that the interesting threshold lies in large files or batches whose results stay on the GPU — a point the author, matthewmatthew, partially addressed by saying he is working on outperforming simdjson in both throughput and energy efficiency. Commenter yangrq asked whether the work duplicates cuJSON, an ASPLOS-published GPU JSON parser with public code, a question not resolved in the discussion.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/AutomataLab/cuJSON">GitHub - AutomataLab/cuJSON: cuJSON: A Highly Parallel JSON ...</a></li>
<li><a href="https://dl.acm.org/doi/10.1145/3760250.3762222">cuJSON: A Highly Parallel JSON Parser for GPUs</a></li>

</ul>
</details>

**Tags**: `#gpu`, `#json-parsing`, `#parallel-computing`, `#prefix-sum`, `#simd`

---

<a id="item-tech-news-5"></a>
### [40th Chaos Communication Congress &\#x27;Model\_Citizens&\#x27; Begins with Livestreams](https://events.ccc.de/congress/2026/infos/startpage.html) ⭐️ 7.0/10

The 40th Chaos Communication Congress \(40C3\), themed &quot;Model\_Citizens,&quot; is taking place, and the event is being discussed on Hacker News with livestream links shared for remote viewers. The official streaming page at streaming.media.ccc.de carries all talks, and commenters are pointing to specific sessions such as a Pizlo talk scheduled at 19:55. The item is primarily an announcement and viewing pointer rather than new technical results.

hackernews · sebastian\_z · Dec 27, 15:05 · [Discussion](https://news.ycombinator.com/item?id=51074580)

**「What the Chaos Communication Congress is」** The Chaos Communication Congress is an annual hacker conference organized by the Chaos Computer Club, featuring lectures and workshops on security, cryptography, privacy, and online freedom of speech. The 2026 edition, themed &quot;Model Citizens&quot; \(40C3\), continues the series with a full schedule of curated and community-made talks, streamed live via the CCC&\#x27;s media infrastructure.

**「Impact」** Attendees and interested viewers who cannot travel can follow the congress remotely via the official CCC livestreams, and the talk schedule \(e.g., sessions like &quot;Routing ohne CPU,&quot; &quot;Fuzzing is not dead,&quot; and a formal verification talk in Lean\) can be used to plan which streams to watch.

**「Community Discussion」** Commenters are mostly sharing logistics and talk picks, but some express disappointment: sva\_ says the selection of interesting talks seems to get thinner every year, while weinzierl lists specific anticipated talks despite only being able to attend via streams. A NewPipe user also requested easier discovery of CCC videos in the app, noting its event list is currently unordered.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Chaos_Communication_Congress">Chaos Communication Congress - Wikipedia</a></li>
<li><a href="https://events.ccc.de/congress/2026/infos/startpage.html">40th Chaos Communication Congress</a></li>
<li><a href="https://events.ccc.de/en/category/40c3/">40C3: Model Citizens (2026) - CCC Event Blog</a></li>

</ul>
</details>

**Tags**: `#security`, `#conferences`, `#open-source`, `#systems`, `#community`

---

<a id="item-tech-news-6"></a>
### [Asahi Linux Progress Report 7.4 Details Reverse Engineering of Apple Silicon Hardware](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

Asahi Linux, the community project porting Linux to Apple Silicon Macs, published its 7.4 progress report on December 27, 2026. The report documents ongoing reverse-engineering work on Apple Silicon hardware, including a detailed technical breakdown of the trackpad&\#x27;s Taptic Engine and quirks around audio sample rates, alongside kernel driver development. As a recurring progress report rather than a release announcement, it describes incremental engineering work rather than a shipped capability, but commenters singled out its depth as unusually detailed for hardware reverse engineering.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**「Background」** Asahi Linux is a community project that reverse-engineers Apple&\#x27;s Silicon hardware to bring full Linux support to Macs, since Apple does not publish documentation or drivers for components like trackpads, audio hardware, and the Taptic Engine. Progress reports are its regular installments documenting this driver and reverse-engineering work, and this one is an incremental update \(version 7.4\) rather than a major release.

**「Community reaction」** Commenters praised the report&\#x27;s technical depth, with one noting the Taptic Engine explanation is more thorough than anything else publicly available. Some prospective users expressed they are still holding off on installing: one cited historical battery-life and sleep concerns on an M1 Air and asked about recent improvements, while another is waiting for Touch ID support before switching.

**Tags**: `#linux`, `#apple-silicon`, `#reverse-engineering`, `#kernel-development`, `#open-source`

---

<a id="item-tech-news-7"></a>
### [AI debt insurance cost surges to record level](https://www.ft.com/content/919bc3ef-13a5-41d0-8871-afe4666240de) ⭐️ 7.0/10

Insurance costs \(CDS spreads\) on AI-linked debt have surged to record levels, prompting discussion about market hedging against AI-sector risk and parallels to the financial crisis era.

hackernews · cs702 · Dec 27, 19:28 · [Discussion](https://news.ycombinator.com/item?id=51077249)

**Tags**: `#ai-industry`, `#finance`, `#credit-risk`, `#market-analysis`, `#hackernews`

---

<a id="item-tech-news-8"></a>
### [Simon Willison Endorses Armin Ronacher&\#x27;s Essay on Agentic Engineering and Open Source](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) ⭐️ 7.0/10

In an end-of-year post, Simon Willison links to and endorses Armin Ronacher&\#x27;s essay &quot;Endings and Beginnings,&quot; a reflection on agentic engineering and its consequences for open source and free software communities. Ronacher argues that large language models are trained on openly licensed work while companies that arrived first are closing access behind them, and that communities in Python, Rust, and JavaScript will all be affected. Willison highlights Ronacher&\#x27;s concern that many experienced engineers have opted out of the conversation, even though their voices are most needed to guide the transition.

rss · Simon Willison · Dec 27, 11:54

**「Background」** Armin Ronacher is the creator of the Flask web framework and a longtime open source maintainer, which gives his concerns particular weight among Python and Rust community members. His essay argues that language ecosystems are shifting toward tooling built primarily for AI agents rather than human developers, and warns that open source communities risk losing experienced voices because many veterans are opting out of the agentic engineering conversation entirely. Simon Willison, a prominent commentator on large language models, amplified the essay by endorsing its core concern.

**「Impact」** For open source maintainers and contributors, the essay frames a concrete tension: the risk that LLM training and closed platforms undermine community sustainability, while agentic tooling simultaneously aligns with the free-software movement&\#x27;s original values of broadly available software. The piece is commentary rather than a shipped capability, so it asks readers to engage with these trade-offs rather than announcing a specific technical change.

<details><summary>References</summary>
<ul>
<li><a href="https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings/">Endings and Beginnings | Armin Ronacher &#x27;s Thoughts and Writings</a></li>

</ul>
</details>

**Tags**: `#agentic-engineering`, `#open-source`, `#AI`, `#software-engineering`, `#commentary`

---

<a id="item-tech-news-9"></a>
### [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 7.0/10

SK 海力士宣布提前量产下一代 AI 用高带宽内存 HBM4E，八层 32 GB 版本率先投产，能效较 HBM4 提升逾 20%，加剧与三星的竞争。

telegram · zaihuapd · Dec 27, 06:06

**Tags**: `#HBM4E`, `#SK海力士`, `#AI硬件`, `#存储器`, `#半导体`

---

<a id="item-tech-news-10"></a>
### [OpenAI claims its AI proved a stronger form of the BSD conjecture](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 7.0/10

OpenAI says its internal AI has proven a stronger form of the Birch and Swinnerton-Dyer \(BSD\) conjecture, one of the seven Millennium Prize Problems, with the results published on GitHub. The claim comes just six days after the model reportedly proved a weaker form of the conjecture on December 19. According to the report, the model developed two new mathematical theories in the process, one of which spans four companion long-form papers. Both proofs still require independent review and verification, and no independent confirmation has yet been reported.

telegram · zaihuapd · Dec 27, 13:53

**「What the BSD conjecture is」** The Birch and Swinnerton-Dyer conjecture concerns elliptic curves and abelian varieties, and is one of the seven Millennium Prize Problems with a $1 million reward. Its stronger form comprises two parts: an equality involving the curve&\#x27;s rank, and a precise formula for the leading coefficient.

**「What to watch」** If the proofs withstand formal mathematical review, this would be the first verified solution of this scale attributed to an AI system, but until independent mathematicians validate the GitHub-published work, it should be treated as an unverified vendor claim rather than an established result.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptobriefing.com/openai-ai-birch-swinnerton-dyer-stronger-proof/">OpenAI says its AI proved the stronger Birch and Swinnerton - Dyer ...</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#mathematics`, `#OpenAI`, `#research`, `#AI-for-math`

---

<a id="item-tech-news-11"></a>
### [特朗普拒绝签署芯片出口管制法案，但也不否决，法案仍将于 1 月 1 日成法](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 7.0/10

Trump declines to sign but doesn&\#x27;t veto the 2026 Export Control Modernization Act, which codifies AI chip export restrictions into law and will take effect January 1, 2027.

telegram · zaihuapd · Dec 28, 01:01

**Tags**: `#export controls`, `#semiconductors`, `#AI chips`, `#US-China policy`, `#Nvidia`

---

## Financial News

<a id="item-finance-news-1"></a>
### [中国前11月工业企业利润增长14.8%，电子设备利润翻倍](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

中国国家统计局12月27日公布，2026年前11个月中国工业企业利润总额达7.45万亿元人民币，同比增长14.8%；其中电子设备制造利润同比激增103.1%。统计局称人工智能相关设备的持续需求带动了利润增长。

telegram · zaihuapd · Dec 27, 04:27

**「背景」** 工业企业利润是国家统计局按月发布的官方指标，用于反映规模以上工业企业的经营状况。

**「影响」** 电子设备制造（尤其AI相关设备）利润翻倍，显示工业利润增长高度集中于少数行业，其他工业企业处境可能与整体数字存在明显分化。

**Tags**: `#中国工业利润`, `#宏观经济数据`, `#电子设备制造`, `#人工智能`, `#国家统计局`

---