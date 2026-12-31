---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 32 items, 9 important content pieces were selected

---

**Technology News**
1. [NIST Deprecates RSA and ECC After 2028 in Updated Crypto Transition Guidance](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird is now available for Windows](#item-tech-news-2) ⭐️ 8.0/10
3. [CCC Talk Shows Terminal Emulators Can Be Fingerprinted via Escape Sequences](#item-tech-news-3) ⭐️ 7.0/10
4. [IBM stops H-1B sponsorship for most IBM Consulting roles](#item-tech-news-4) ⭐️ 7.0/10
5. [小米发布 Xiaomi-Robotics-2 具身模型，称可在工厂连续作业 20 小时](#item-tech-news-5) ⭐️ 7.0/10
6. [China Issues First Mandatory National Standard for L2 Driver Assistance, Effective Jan 1, 2027](#item-tech-news-6) ⭐️ 7.0/10
7. [Report: SpaceX engineers used Anthropic models to train Grok; access cut off](#item-tech-news-7) ⭐️ 7.0/10
8. [显卡免费开核重现江湖：RTX 40 系成功破解锁核，4050 原地变 4060](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [China Regulator Issues Ten Rules Curbing Food Delivery Platform Subsidies](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [NIST Deprecates RSA and ECC After 2028 in Updated Crypto Transition Guidance](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

NIST has updated its cryptographic transition guidance page, which now states that after December 31, 2028, RSA and elliptic-curve cryptography on P-384 and larger curves are deprecated, with timelines pushing migration toward post-quantum algorithms. The page is a projections and planning update from NIST&\#x27;s Crypto Transitions project, not a new algorithm release or independently measured result. Per commenters comparing it to the agency&\#x27;s earlier announcement, the notable additions are more specific guidance by algorithm class and aggressive timelines for going fully post-quantum rather than simply moving to larger curve sizes.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**「Background」** NIST&\#x27;s transition planning has evolved over several steps: its November 2024 draft report IR 8547 set out an approach to moving from quantum-vulnerable public-key algorithms to post-quantum signatures and key-establishment schemes, initially planning deprecation after 2030 and disallowed use after 2035 \(tool-2-3\). In October 2026, NIST published guidelines describing migration timelines and activities for federal agencies, intended as a resource for organizations building quantum-readiness roadmaps \(tool-2-1\). The page discussed here follows a late-December joint U.S. Government statement prioritizing post-quantum migration, in which NIST accelerated its timelines — cutting the deprecation date for RSA and elliptic-curve cryptography to after December 31, 2028 — and NIST confirmed it would soon release a revised, more aggressive deprecation schedule emphasizing PQC deployment \(tool-2-2, tool-2-3\).

**「Migration deadline for RSA and ECC users」** Teams still relying on RSA or ECC — for SSH keys, JWT signing, TLS certificates, or code signing — now have a concrete federal planning deadline and should begin inventorying dependent systems and mapping migrations to post-quantum algorithms ahead of the end-2028 deprecation. The page also exposes a machine-readable JSON file that teams can check periodically to catch future timeline changes.

**「Community reaction to the 2028 deadline」** Opinions diverged on the timelines: one commenter argued that setting a hard deprecation date two years out is unrealistic — &quot;I don&\#x27;t think you can set timelines 2 years out for these kinds of things anymore&quot; — while another speculated NIST is preparing a more concrete announcement in mid-January, leaving readers for now to read the tea leaves. Other practitioners asked which algorithms to use today for SSH keys and JWTs, and one commenter pushed back on calling the update a rehash of the previous announcement, citing more specific per-algorithm-class guidance.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography">NIST Report Provides Guidelines for Transition to Post ...</a></li>
<li><a href="https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition">Cryptographic Algorithm Transition Timelines | CSRC</a></li>
<li><a href="https://csrc.nist.gov/pubs/ir/8547/ipd">IR 8547, Transition to Post-Quantum Cryptography Standards | CSRC Transition to Post-Quantum Cryptography Standards | NIST Transition to Post-Quantum Cryptography Standards NIST Algorithm Deprecation Timeline: RSA, ECC, SHA-1 ... NIST Evaluates Faster PQC Deprecation Timeline — CASRAI</a></li>

</ul>
</details>

**Tags**: `#post-quantum-cryptography`, `#nist`, `#security`, `#rsa`, `#cryptography`

---

<a id="item-tech-news-2"></a>
### [Ladybird is now available for Windows](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

The independent Ladybird browser engine reaches alpha availability on Windows, marking a notable step toward a viable non-Chromium alternative with strong community interest.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**Tags**: `#browsers`, `#web-engines`, `#open-source`, `#windows`, `#chromium-alternatives`

---

<a id="item-tech-news-3"></a>
### [CCC Talk Shows Terminal Emulators Can Be Fingerprinted via Escape Sequences](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

A talk at the 40th Chaos Communication Congress \(40c3\), titled &quot;Fingerprinting the Terminally Online: Lies, Damned Lies, and Term=$xterm-256color&quot;, demonstrates that terminal emulators can be identified by how they respond to several kilobytes of carefully crafted escape sequences. The presentation includes a client leak demo and discusses the kitty filesystem leak, showing that terminal responses can reveal more about the user&\#x27;s software than emulators self-identify. The video is available on media.ccc.de; no fingerprinting tool source has been confirmed released, though an attendee asked whether it will be published.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Background」** Terminal emulators are expected to answer certain control and escape sequences, such as Cursor Position Reports or queries about supported color modes and character widths, so that programs can adapt their output. Because different emulators implement and respond to these queries in subtly different ways, a program can send a battery of such sequences and use the replies to infer which terminal software, fonts, or environment a user is running—a technique known as terminal fingerprinting.

**「Impact」** Users and developers of terminal-based software face a concrete privacy consideration: escape-sequence responses can leak identifying details, including filesystem paths \(as in the demonstrated kitty leak\). Developers of terminal applications could also use such detection constructively—for example, the Durdraw ASCII art editor could render exported PNG/GIF art more accurately if it knows the user&\#x27;s font—while others argue auto-detection via heuristics is unreliable and better replaced by simply asking the user.

**「Community Discussion」** Researcher jquast, who has worked on the topic for years, stated that terminals that do not self-identify can still be distinguished by unique Unicode width measurements and by the latency of automatic Cursor Position Report responses, pointing to his ttyscan and related projects. Another commenter \(nuc1e0n\) disagreed with auto-detection approaches altogether, calling dodgy heuristics unreliable and a privacy invasion, and suggested asking users what they see instead.

**Tags**: `#security`, `#terminal-emulators`, `#privacy`, `#fingerprinting`, `#conference-talk`

---

<a id="item-tech-news-4"></a>
### [IBM stops H-1B sponsorship for most IBM Consulting roles](https://www.lawcommentary.com/articles/ibm-visa-green-card-sponsorship-december-31-deadline) ⭐️ 7.0/10

IBM will stop filing or renewing H-1B petitions for most positions in its consulting division, according to a report circulating on Hacker News with a December 31 deadline referenced in coverage. IBM Consulting is IBM&\#x27;s largest business unit, employing over 115,000 people, most of them based in India. The change applies to that consulting arm rather than all of IBM, and the company&\#x27;s broader plans for other visa categories have not been confirmed. Note that no primary source material was available, so details beyond the headline and community commentary should be treated as provisional.

hackernews · duhast · Dec 30, 17:52 · [Discussion](https://news.ycombinator.com/item?id=51121758)

**「Background」** H-1B visas allow US companies to employ foreign workers in specialty occupations, but each petition carries fees and the worker can change employers, while L-1 visas are limited to intra-company transfers and tie the holder to one employer. A commenter on the Hacker News thread noted that IBM Consulting, the affected arm, is IBM&\#x27;s largest division, employing over 115,000 people with most working in India, and speculated the move signals a shift toward L-1 visas, which have no fees and bind workers to the company. A Blind post circulating the change stated that impacted employees can either move to another country or leave the US by year end, and that IBM may be reacting to similar sponsorship pressures reported at other firms \[tool-2-3\].

**「Who is affected」** Current and prospective IBM Consulting employees on or seeking H-1B status face immediate uncertainty: new H-1B filings and renewals for most consulting roles will no longer be supported, which may force affected workers to change employers or leave the US when their status lapses. Commenter RajuChacha108 speculated the company may shift toward L-1 intracompany transfers, which are tied to the employer and limit job mobility, though this is conjecture, not a confirmed policy.

**「Community discussion」** Commenters corrected the initial framing, noting the policy applies to IBM Consulting specifically, not all of IBM, and debated whether H-1B rules meant to prevent hiring foreign workers during layoffs are easily circumvented through legal loopholes. Others, including immigrant commenters, emphasized that small bureaucratic memos and reinterpretations—rather than headline executive orders—cause the most disruption, describing abrupt job losses and upended family plans as evidence the system lacks predictability.

<details><summary>References</summary>
<ul>
<li><a href="https://dailybaonews.com/news/ibm-consulting-ends-h1b-sponsorship-dec31-what-workers-can-do-2026">IBM Ends H - 1 B Sponsorship for Most Consulting ... | Daily Bao News</a></li>
<li><a href="https://www.teamblind.com/post/ibm-to-end-h1b-and-gc-sponsorship-0e6nxl2k">IBM to end h 1 b and GC sponsorship | Work Visa - Blind</a></li>

</ul>
</details>

**Tags**: `#H1B visas`, `#IBM`, `#tech industry`, `#immigration policy`, `#labor`

---

<a id="item-tech-news-5"></a>
### [小米发布 Xiaomi-Robotics-2 具身模型，称可在工厂连续作业 20 小时](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布具身模型 Xiaomi-Robotics-2，称其为国内首个“真实场景开箱即用”的具身模型。厂商公布的数据显示，该模型在 48 项开放任务评测中取得 78.1% 的平均任务进度和 54.2% 的成功率；在小米汽车工厂拆料箱工位，两台机器人据称连续 20 小时自主作业，折叠 3,294 个料箱。小米还表示，该模型用约五分之一的微调数据即可达到上一代模型使用全量数据的表现，并计划开源模型并提供 API 服务。需要注意，以上评测和作业数据均来自厂商宣传，尚无独立验证。

telegram · zaihuapd · Dec 30, 11:40

**「Background」** Embodied AI models are foundation models that couple perception with physical action, letting robots act on open-ended instructions and manipulate varied objects rather than execute fixed pre-programmed motions; they are typically evaluated by average task progress and success rate across a suite of diverse manipulation tasks, which is the framing behind this release&\#x27;s benchmark numbers. Xiaomi-Robotics-2 is presented as a generational upgrade over an earlier Xiaomi robotics model, with the source claiming it matches the previous generation&\#x27;s full-data performance using only one-fifth of the fine-tuning data — a predecessor comparison that, like the other figures, comes solely from Xiaomi&\#x27;s announcement without cited independent verification.

**「潜在影响」** 若开源和 API 服务计划落地，机器人开发者可直接基于该模型搭建工业场景应用，而不必从零训练；但在厂商数据的独立复现结果公布之前，20 小时连续作业等指标应视为宣传值而非实测结论。

**Tags**: `#具身智能`, `#机器人`, `#小米`, `#开源模型`, `#工业自动化`

---

<a id="item-tech-news-6"></a>
### [China Issues First Mandatory National Standard for L2 Driver Assistance, Effective Jan 1, 2027](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

On December 30, China&\#x27;s State Administration for Market Regulation announced that the mandatory national standard &quot;Intelligent Connected Vehicles — Combined Driving Assistance System Safety Requirements&quot; \(GB 47955—2026\) will take effect on January 1, 2027. It is the first mandatory national standard for Level 2 combined driving assistance in China and divides the functionality into three categories: basic single-lane assistance, basic multi-lane assistance, and navigation \(pilot\) driving assistance. The standard also sets requirements for driver state monitoring and human-machine interaction to clarify the boundary of responsibility between driver and system, mandates data recording, and includes test scenarios typical of Chinese roads such as construction zone detection and response and roundabout navigation.

telegram · zaihuapd · Dec 30, 13:38

**「What L2 combined driving assistance is and why the standard is new」** Combined driving assistance at Level 2 \(L2\) refers to systems that simultaneously control steering and longitudinal vehicle motion — accelerating and braking — while the driver must keep supervising the road and stay ready to take over; it underpins the highway and urban navigation-assist \(领航\) features now common in Chinese passenger cars. Before GB 47955—2026, China had no mandatory national standard specifically governing such L2 systems, meaning these features were previously brought to market without a unified binding national safety requirement covering driver-state monitoring, human-machine interaction and the driver-versus-system responsibility boundary.

**「Compliance deadline for automakers」** Automakers selling L2-level driver assistance systems in China will need to certify their systems against the standard before January 1, 2027, including adding or upgrading driver monitoring, data recording, and testing for domestic scenarios like construction zones and roundabouts. The three-tier functional classification also gives regulators and consumers a common vocabulary for what a given L2 system is actually capable of, which is directly relevant given recent public attention to marketing of &quot;smart driving&quot; features.

**Tags**: `#自动驾驶`, `#L2辅助驾驶`, `#国家标准`, `#智能网联汽车`, `#行业监管`

---

<a id="item-tech-news-7"></a>
### [Report: SpaceX engineers used Anthropic models to train Grok; access cut off](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

According to a New York Times report citing anonymous sources, SpaceX engineers secretly used Anthropic&\#x27;s AI models to help train the Grok chatbot in a project involving hundreds of employees. When Anthropic executives learned of this, they objected to SpaceX, which promptly shut off employee access to Anthropic&\#x27;s models and halted the Grok training project. Days later, Tesla&\#x27;s access was restored and some SpaceX engineers regained access, but anyone involved in Grok training was permanently cut off.

telegram · zaihuapd · Dec 30, 15:59

**「Background」** Grok is xAI&\#x27;s chatbot, developed within Elon Musk&\#x27;s business group, and companies like Anthropic typically prohibit use of their models&\#x27; outputs to train competing products. According to the report, the dispute escalated from Anthropic objecting to SpaceX&\#x27;s secret use of its models into Musk himself cutting off Anthropic access at SpaceX and Tesla; Musk publicly acknowledged the cutoff and characterized the Anthropic-derived material as only a &\#x27;microscopic number&\#x27; of coding examples among the roughly 130 trillion tokens used to train Grok, framing it as a &\#x27;tainted data&\#x27; dispute.

**「Impact」** For the affected organizations, the report highlights that Anthropic enforces its usage policies against model use for training competing products, revoking access for identified individuals — a concrete risk for any company relying on third-party model APIs in AI development work. The claims rest on unnamed insiders and lack official confirmation or technical detail.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zerohedge.com/technology/spacex-accused-training-grok-claude-self-policing-report">&#x27;To Be Clear, I Cut Them Off &#x27;: Musk Slams NYT After... | ZeroHedge</a></li>

</ul>
</details>

**Tags**: `#AI行业`, `#Anthropic`, `#Grok`, `#SpaceX`, `#模型训练争议`

---

<a id="item-tech-news-8"></a>
### [显卡免费开核重现江湖：RTX 40 系成功破解锁核，4050 原地变 4060](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

开源工具 nv-uefi-unlocker 在 UEFI 阶段临时解锁 RTX 40 系显卡被屏蔽的核心，使 4050 移动版性能接近 4060，且断电即恢复原状。

telegram · zaihuapd · Dec 31, 00:00

**Tags**: `#GPU`, `#RTX 40系列`, `#UEFI`, `#开核破解`, `#开源工具`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China Regulator Issues Ten Rules Curbing Food Delivery Platform Subsidies](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

China&\#x27;s State Administration for Market Regulation on December 30 issued the &quot;Ten Rules on Food Delivery Platform Subsidy Behavior,&quot; barring platforms from forcing or covertly forcing merchants to join subsidy campaigns or from making merchants and riders cover subsidy costs. Platforms must also publish subsidy terms — amount, type, and start and end dates — at least 7 days before a campaign begins.

telegram · zaihuapd · Dec 30, 12:53

**「背景」** 此次正式规则出台前，市场监管总局已于2026年6月就《外卖平台补贴行为规范十条》公开征求意见，称外卖平台补贴大战引发行业非理性竞争，需要引导平台合规经营、开展良性竞争 \[tool-1-1\] \[tool-1-3\]。

**「Who is affected」** The rules directly affect major food delivery platforms, barring long-term, large-scale subsidies that exclude or restrict competition and targeting the subsidy and price wars the regulator says harm merchants, riders, and consumers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.samr.gov.cn/xw/zj/art/2026/art_a5745c4dd7124ac697521f345418cc5d.html">市 场 监 管 总 局 就《 外 卖 平 台 补 贴 行 为 规 范 十 条 》公开征求意见</a></li>
<li><a href="https://www.creditchina.gov.cn/xydt/buwei/202606/t20260618_478461.html">【 市 场 监 管 总 局 ： 外 卖 平 台 补 贴 行 为 规 范 十 条 公开征求意见】_信用中国</a></li>

</ul>
</details>

**Tags**: `#市场监管总局`, `#外卖平台`, `#补贴规范`, `#平台经济监管`, `#政策`

---