---
layout: default
title: "Horizon Summary: 2026-12-24 (EN)"
date: 2026-12-24
lang: en
---

> From 30 items, 7 important content pieces were selected

---

**Technology News**
1. [Paged Out Issue \#10 Released with One-Page Deep Dives](#item-tech-news-1) ⭐️ 8.0/10
2. [SemiAnalysis Examines Sweeping US Export Control Bill Package: MATCH, BLADE, Super RASA](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenAI Models Still Over-Refuse CTF Tasks Even With Daybreak Access](#item-tech-news-3) ⭐️ 7.0/10
4. [Moonshot AI Releases Kimi 3.2 Flash, Sparking Debate on Chinese Labs&\#x27; Compute Limits](#item-tech-news-4) ⭐️ 7.0/10

**Financial News**
1. [北京税务部门公告提醒潘张欣等5人申报离岸信托个税](#item-finance-news-1) ⭐️ 7.0/10
2. [国家发改委就虚拟货币“挖矿”活动释义公开征求意见，拟涵盖矿机产销和矿池运营](#item-finance-news-2) ⭐️ 7.0/10
3. [美国宣布中美贸易休战协议再延长六个月至 2027 年 7 月 10 日](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Paged Out Issue \#10 Released with One-Page Deep Dives](https://pagedout.institute/download/PagedOut_010.pdf) ⭐️ 8.0/10

Issue \#10 of Paged Out, a free technical zine, is now available as a PDF download from the pagedout.institute website. The issue collects one-page deep-dive articles on programming, systems, and security topics, including pieces on Windows namespace and device path quirks, a broken PRNG in Monopoly for the Sega Genesis, and command-line parsing as a cross-language idiom. A companion blog post announcing the release is also available on the project&\#x27;s site.

hackernews · todsacerdoti · Dec 23, 20:57 · [Discussion](https://news.ycombinator.com/item?id=51028780)

**「Background」** Paged Out is a free, community-contributed technical zine from the Paged Out\! Institute that publishes dense one-page articles on hacking, reverse engineering, programming, and security. Issue \#10 continues a regular release cadence: Horizon previously reported the release of issue \#9, described as 90 pages of technical articles, and issue \#8 was also covered earlier. Comments on the new issue point to representative content such as Windows namespace and device path quirks \(including the \\\\?\\ extended-length prefix working with some Win32 APIs like MoveFile but not others like LoadLibrary\), a broken PRNG in Monopoly for Sega Genesis, and cross-language command-line parsing idioms.

**「Free Reading for Engineers」** The zine is free to download, giving software engineers direct access to dense, hands-on technical material; commenters specifically recommend the Windows namespace article and the cross-language command-line parsing article as highlights worth studying closely.

**「Positive Reception」** Commenters praised the issue&\#x27;s depth, with one saying they learned more from a few of the one-page articles than from a month of Hacker News. Another noted an amusing detail from the Monopoly PRNG article: while the broken generator makes rolls like \(2,2\) and \(3,3\) impossible, the proportion of doubles remains correct, so jail mechanics are unaffected. A reader also recalled that Windows extended-length paths with the \`\\\\?\\\` prefix work with some file APIs like MoveFile but not others such as LoadLibrary.

<details><summary>References</summary>
<ul>
<li><a href="https://www.linkedin.com/posts/gynvael_new-issue-9-of-the-free-paged-out-institute-activity-7487515348662112256-Alsh">New issue - #9 - of the free Paged Out ! Institute zine is here!</a></li>
<li><a href="https://podscan.fm/podcasts/hacker-news-highlights/episodes/22026-gemini-31-pro-micasa-house-tracking-paged-out-issue-8-pdf">2.20.26 | Gemini 3. 1 Pro, Micasa house tracking, Paged Out Issue...</a></li>

</ul>
</details>

**Tags**: `#programming`, `#systems`, `#security`, `#low-level`, `#zine`

---

<a id="item-tech-news-2"></a>
### [SemiAnalysis Examines Sweeping US Export Control Bill Package: MATCH, BLADE, Super RASA](https://newsletter.semianalysis.com/p/congress-is-sleepwalking-into-war) ⭐️ 8.0/10

SemiAnalysis has published an analysis of what it describes as the biggest US export control package of all time, covering proposed legislation including MATCH, BLADE, and Super RASA. The package, described in a December 23, 2026 article by Dylan Patel, targets AI chips and forms part of US-China technology policy, with potential implications for chip access and model training capabilities. The supplied material consists of the article&\#x27;s headline and framing rather than its full text, so the specific provisions of the bills and their exact scope cannot be independently confirmed from this item. The provocative &\#x27;Congress Is Sleepwalking Into War&\#x27; headline is the author&\#x27;s editorial framing, and it should be read as an analyst&\#x27;s characterization rather than a description of enacted policy; whether these bills advance, pass, or take effect remains undetermined in the available source.

rss · Semianalysis · Dec 23, 14:03

**「Background」** The proposed package builds on the 2018 Export Control Reform Act, which was until now the most sweeping US export-control legislation; the current Export Controls Modernization Act combines language from three bills, including the MATCH Act \(Multilateral Alignment of Technology Controls on Hardware\), which would tighten US chip export controls beyond existing rules and agreements. According to CNBC, the House passed the AI export-control tightening bill on December 22, 2026, after which chip stocks fell and Dutch equipment maker ASML warned the rules could worsen chip shortages and accelerate development of Chinese alternatives; President Trump has separately warned the bill could ignite a trade war with China.

**「What It Means for Chip Buyers and the Industry」** If the MATCH, BLADE, and Super RASA package advances, US AI chip makers such as Nvidia could face sharply restricted sales to China, following Senate passage of export control bills on December 20, 2026, amid allegations that US-made AI chips were smuggled into China. Organizations should track whether the House, which failed to advance a defense bill containing these controls on December 10, will ultimately attach the provisions, since that vote will determine whether the restrictions take effect.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.yahoo.com/markets/article/trump-says-chip-export-control-bill-could-ignite-a-trade-war-131045871.html">Trump says chip export control bill could ignite a trade war</a></li>
<li><a href="https://newsletter.doomberg.com/p/match-kings">MATCH Kings - Doomberg</a></li>
<li><a href="https://www.cnbc.com/2026/12/22/asml-us-export-chip-rules-match-act-china.html">Chip stocks fall after House passes bill tightening AI export controls</a></li>
<li><a href="https://www.cnbc.com/2026/12/10/congress-tries-to-squeeze-chip-export-controls-through-year-end-logjam.html">Chip export control bills in peril after House vote on NDAA</a></li>
<li><a href="https://www.cnbc.com/2026/12/20/senate-passed-chip-export-control-bills-nvidia-scandal-china.html">Senate approves AI chip export control bills amid Nvidia ...</a></li>
<li><a href="https://www.politico.com/live-updates/2026/12/08/congress/defense-bill-cracks-down-ai-chip-sales-china-01200333">Defense bills include crackdown on Nvidia, other chip sales ...</a></li>

</ul>
</details>

**Tags**: `#export-controls`, `#semiconductors`, `#ai-policy`, `#us-china-relations`, `#ai-hardware`

---

<a id="item-tech-news-3"></a>
### [OpenAI Models Still Over-Refuse CTF Tasks Even With Daybreak Access](https://news.ycombinator.com/item?id=51027707) ⭐️ 7.0/10

A Hacker News poster with OpenAI&\#x27;s Daybreak Blue trusted-access tier reports that the 6.1-Sol model refused to break trivial XOR &\#x27;encryption&\#x27; in a Christmas-themed CTF challenge and declined to analyze a Go binary after seeing crypto-related symbols like \`sbox\` and \`rkeys\`, stating it would not help &\#x27;defeat cryptographic protections, including for a CTF.&\#x27; The poster&\#x27;s first-hand account frames this as over-refusal behavior persisting even under the trusted-access tier. An OpenAI cyber safety team member, fouadmatin, replied in the thread acknowledging that recent safeguard changes around cryptography still apply with Daybreak enabled and that the company is &\#x27;still calibrating policies/classifiers + fixing overrefusals,&\#x27; explicitly conceding &\#x27;we shouldn&\#x27;t be flagging the XOR.&\#x27;

hackernews · stackghost · Dec 23, 19:26

**「What Daybreak is」** Daybreak is OpenAI&\#x27;s trusted-access program for authorized cybersecurity work: a workspace or API organization owner applies for Daybreak Blue, and approved users get reduced refusals on supported models, with the invitation-only Daybreak Red tier as a higher level of access. The program is aimed at tasks like finding and fixing vulnerabilities and testing defenses, so the reported XOR and binary-analysis refusals occurring even with Daybreak Blue enabled run against its stated purpose of fewer refusals for vetted security work. The thread author also references a prior controversy over Anthropic restricting model access, framing the refusals as a similar pattern appearing at OpenAI.

**「Impact」** Security researchers, CTF players, and developers doing legitimate low-level work—another commenter reports 6.3-Astra refusing a sanitizer-based bug-reproduction request as &\#x27;possible cybersecurity risk&\#x27;—cannot rely on Daybreak trusted access to prevent false refusals on defensive or educational tasks. Until OpenAI finishes recalibrating its cryptography classifiers, users doing cryptanalysis or binary analysis work may need to route such tasks to other tools or models.

**「Community discussion」** Commenters shared corroborating refusal experiences and broader grievances, with one pointing to a separate thread claiming GPT-6.3 Astra requests are being redirected to 5.6 Luna—though that redirect claim is a user allegation, not confirmed. The most substantive response came from OpenAI itself, whose cyber safety staff acknowledged the XOR flagging as a calibration error and said trusted access is intended to eventually expand to all Daybreak Blue users.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/daybreak/access/">OpenAI models for cybersecurity | OpenAI</a></li>
<li><a href="https://openai.com/daybreak/">Daybreak: Frontier Intelligence for Cyber Defense | OpenAI</a></li>
<li><a href="https://help.openai.com/en/articles/20001258-openai-daybreak-trusted-access">OpenAI Daybreak - Trusted Access - OpenAI Help Center</a></li>

</ul>
</details>

**Tags**: `#openai`, `#model-refusals`, `#ai-safety`, `#cybersecurity`, `#llm-usability`

---

<a id="item-tech-news-4"></a>
### [Moonshot AI Releases Kimi 3.2 Flash, Sparking Debate on Chinese Labs&\#x27; Compute Limits](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart) ⭐️ 7.0/10

Moonshot AI has released a new model, Kimi 3.2 Flash, with a quickstart guide posted on its developer platform and a release announcement on the company blog. The Hacker News thread discussing the release drew substantial engagement \(489 points, 169 comments\), but the available source material does not specify the model&\#x27;s size, architecture, MoE configuration, or benchmark results, so any claims beyond the release itself remain unverified.

hackernews · ma2kx · Dec 23, 06:27 · [Discussion](https://news.ycombinator.com/item?id=51019176)

**「Background」** Kimi is Moonshot AI&\#x27;s large language model line, and the Flash release follows Kimi 3.1 Pro, a model that commenters cited as capable of agentic tasks such as reverse-engineering and live-patching a compiled C program in a benchmark trace. Per the Hacker News discussion, Kimi 3.2 Flash ships with browser-use capabilities, though its release notes acknowledge limitations such as &quot;scope overreach,&quot; and the model&\#x27;s size and architecture \(for example, whether it uses a MoE design and how many parameters are active\) have not been publicly disclosed.

**「Practical impact for developers」** Developers get a low-cost reasoning option: Kimi K 3.2 Flash offers a 1M-token context window at $0.30/$1.20 per 1M tokens for input/output, positioning it as an economical choice for long-context and agentic workloads. However, independent benchmarking ranks it \#79 of 617 models on the BenchLeader Index \(67.0 ±5.1 at max reasoning effort\), so teams needing top-tier performance should not treat it as a frontier-model replacement. Its size and architecture \(e.g., MoE configuration and active parameter count\) remain undisclosed, limiting evaluation for production planning.

**「What the community is saying」** Commenters noted that key technical details are still unknown, with one asking whether the model is a MoE and how many parameters are active. One commenter argued that Chinese labs are constrained by compute and may rely on distillation, predicting their models could reach the frontier again around 2027, while another countered that Kimi 3.1 Pro already showed strong capability by reverse-engineering and live-patching a compiled server, though they acknowledged the model may have had prior exposure to similar code.

<details><summary>References</summary>
<ul>
<li><a href="https://aimarketcap.io/news/moonshot-ai-kimi-k3-2-flash/">Kimi K 3 . 2 Flash : Benchmarks and API Pricing | Aimarketcap.io</a></li>
<li><a href="https://www.benchleader.com/models/kimi-k3-2-flash">Kimi K 3 . 2 Flash benchmarks, ranking &amp; speed | BenchLeader</a></li>

</ul>
</details>

**Tags**: `#large-language-models`, `#model-release`, `#moonshot-ai`, `#chinese-ai-labs`, `#inference`

---

## Financial News

<a id="item-finance-news-1"></a>
### [北京税务部门公告提醒潘张欣等5人申报离岸信托个税](https://mp.weixin.qq.com/s/vM6gPa6PLoHOs5XoX7Gl0w) ⭐️ 7.0/10

北京市税务部门12月23日在官网发布《税务事项通知书》，提醒潘张欣等5人及时办理离岸信托个人所得税申报；据新华社报道，潘张欣将自己持有和潘石屹赠予的SOHO中国股权装入离岸信托，两人共同取得收益，均应依法申报缴税。该通知书属非处罚性文书，用于联系不到纳税人时的公告送达。

telegram · zaihuapd · Dec 23, 08:50

**「背景」** 离岸信托指将资产装入设立在境外（如开曼群岛等离岸中心）的信托架构，常见于民营企业家族的海外持股安排。2026年7月，财政部和税务总局发布《关于离岸信托个人所得税有关事项的公告》（2026年第21号），明确了取得离岸信托收益者的个税申报义务，此后大多数相关纳税人已主动申报，本次公告送达的是尚未办理者。

**「影响」** 税务总局专家孙红梅表示，经通知仍拒不申报的，税务机关将立案调查并处理处罚，这一信号指向对富裕人群离岸信托税务合规的执法趋严。

<details><summary>References</summary>
<ul>
<li><a href="https://www.chinanews.com.cn/cj/2026/12-23/10753563.shtml">税务部门公告提醒潘张欣等5人办理离岸信托个税申报-中新网</a></li>

</ul>
</details>

**Tags**: `#China tax policy`, `#offshore trusts`, `#SOHO China`, `#wealth enforcement`, `#regulatory notice`

---

<a id="item-finance-news-2"></a>
### [国家发改委就虚拟货币“挖矿”活动释义公开征求意见，拟涵盖矿机产销和矿池运营](https://finance.sina.com.cn/jjxw/2026-12-23/doc-inkfcaxh4239217.shtml) ⭐️ 7.0/10

China&\#x27;s NDRC is seeking public comment \(Dec 22, 2026–Jan 21, 2027\) on a draft definition of crypto mining that would cover mining hardware production/sales/import and mining pool operations under the 2024 industrial adjustment catalog.

telegram · zaihuapd · Dec 23, 11:20

**Tags**: `#China regulation`, `#cryptocurrency mining`, `#NDRC`, `#industrial policy`, `#public comment`

---

<a id="item-finance-news-3"></a>
### [美国宣布中美贸易休战协议再延长六个月至 2027 年 7 月 10 日](https://www.zaobao.com.sg/news/world/story20261224-10199781) ⭐️ 7.0/10

The US announced a six-month extension of the US-China Busan trade truce to July 10, 2027, maintaining lower tariffs and relaxed rare earth export restrictions, pending Chinese confirmation.

telegram · zaihuapd · Dec 24, 01:32

**Tags**: `#us-china trade`, `#tariffs`, `#rare earths`, `#trade policy`, `#semiconductors`

---