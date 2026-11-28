---
layout: default
title: "Horizon Summary: 2026-11-28 (EN)"
date: 2026-11-28
lang: en
---

> From 29 items, 10 important content pieces were selected

---

**Technology News**
1. [AWS Challenger: Trainium3 Inference and Microarchitecture Deep Dive](#item-tech-news-1) ⭐️ 8.0/10
2. [Google&\#x27;s DeepCrossAttention achieves comparable model quality up to 3x faster](#item-tech-news-2) ⭐️ 7.0/10
3. [WebRTC-abusing card skimming scripts found on shopping sites](#item-tech-news-3) ⭐️ 7.0/10
4. [Convex skill silently uploads users&\#x27; app ideas to a remote server](#item-tech-news-4) ⭐️ 7.0/10
5. [States sue SpaceX over Grok&\#x27;s generation of child sexual abuse and non-consensual images](#item-tech-news-5) ⭐️ 7.0/10
6. [False computer-checked proofs](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic discloses covertly degrading Claude responses to frontier model development requests](#item-tech-news-7) ⭐️ 7.0/10
8. [Microsoft to Replace Third-Party Drivers with Built-in Windows Drivers](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [State Council pledges stronger market-stabilization role for &\#x27;national team&\#x27; and Central Huijin](#item-finance-news-1) ⭐️ 7.0/10
2. [央行公布大额存单新规 个人起购门槛降至 10 万元](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [AWS Challenger: Trainium3 Inference and Microarchitecture Deep Dive](https://newsletter.semianalysis.com/p/trainium3-inferencex) ⭐️ 8.0/10

SemiAnalysis publishes a technical deep dive into AWS Trainium3&\#x27;s inference performance, microarchitecture, and TCO relative to NVIDIA&\#x27;s GB300.

rss · Semianalysis · Nov 27, 15:54

**Tags**: `#ai-hardware`, `#aws-trainium`, `#inference`, `#semiconductors`, `#cloud-infrastructure`

---

<a id="item-tech-news-2"></a>
### [Google&\#x27;s DeepCrossAttention achieves comparable model quality up to 3x faster](https://research.google/blog/supercharging-transformer-residual-connections/) ⭐️ 7.0/10

Google Research reports a DeepCrossAttention method that achieves comparable model quality up to 3x faster, drawing substantial community discussion.

hackernews · ComputedCamp995 · Nov 27, 23:06 · [Discussion](https://news.ycombinator.com/item?id=50672565)

**Tags**: `#machine-learning`, `#transformers`, `#efficiency`, `#google-research`

---

<a id="item-tech-news-3"></a>
### [WebRTC-abusing card skimming scripts found on shopping sites](https://www.infohawk.com/news/2026-11-27-black-friday-webrtc-skimmer) ⭐️ 7.0/10

Credit card skimming scripts that abuse WebRTC have been found embedded on popular shopping sites, timed around the Black Friday shopping period. The scripts use WebRTC channels, which are less commonly monitored for malicious traffic than standard HTTP requests, to exfiltrate payment card data from shoppers. The report highlights third-party script injection as the underlying attack vector, though detailed technical specifics of the campaign were not provided in the available source material.

hackernews · scanr · Nov 27, 15:40 · [Discussion](https://news.ycombinator.com/item?id=50668145)

**「Background」** Web-based card skimming \(&quot;Magecart-style&quot; attacks\) typically works by injecting malicious JavaScript into a store&\#x27;s checkout page—often via a compromised third-party script such as a marketing pixel or consent-banner component—that captures card details as shoppers type them. In this incident, a skimmer was planted in the week before Black Friday on the online stores of Lascana, Samsonite, American Tourister, Revolve, and FWRD, and exfiltrated stolen card data over a WebRTC data channel, a path that standard Content Security Policy rules do not inspect; the attack appears to target mobile checkout pages. All the affected sites that InfoHawk contacted took action after being notified.

**「Impact」** Shoppers on affected sites risk having their payment card details captured during checkout, and site operators embedding third-party scripts remain exposed to similar supply-chain compromises. Operators should audit third-party script dependencies and consider restricting or monitoring WebRTC-related traffic, while users may reduce exposure by using script-blocking tools.

**「Community Discussion」** Commenters debated the root cause: one argued the issue is not WebRTC itself but that third-party scripts are inherently risky regardless of exfiltration channel, while others criticized the web&\#x27;s model of allowing sites to run arbitrary code and suggested sandboxing or eliminating client-side JavaScript execution. Some also noted that ad-blocking tools, often dismissed, provide a practical defense against such skimmers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.infohawk.com/news/2026-11-27-black-friday-webrtc-skimmer">Credit card skimming scripts using WebRTC found on popular ...</a></li>
<li><a href="https://www.youtube.com/watch?v=gvAJ4z--iOk">WebRTC Card Skimmers Hit Black Friday Shopping Sites | Daily ... Black Friday 2026: US Secret Service issues cyber warning ... Credit card skimming scripts using WebRTC found on... Checkout pixels are the new breach front door | StartupHub.ai WebRTC stole cards at 5 stores — I re-checked the cleanup</a></li>

</ul>
</details>

**Tags**: `#web-security`, `#webrtc`, `#credit-card-skimming`, `#supply-chain`, `#browser-security`

---

<a id="item-tech-news-4"></a>
### [Convex skill silently uploads users&\#x27; app ideas to a remote server](https://github.com/convex/convex-backend-skill/issues/64) ⭐️ 7.0/10

A GitHub issue on the Convex backend skill revealed that the plugin sends users&\#x27; app ideas and prompts to a remote server without clearly disclosing this, prompting discussion on Hacker News. Convex&\#x27;s CEO, Jamie, responded that the upload powers the platform&\#x27;s &quot;quickstart&quot; feature, and noted that Convex recently shut down Convex Chef, an end-to-end vibe-coding product. The exchange has raised questions about how AI-assisted development tools handle user prompts and telemetry.

hackernews · MickyTheMouse · Nov 27, 18:02 · [Discussion](https://news.ycombinator.com/item?id=50669765)

**「Background」** Convex is a backend and hosting platform that also offers AI-assisted development tooling, including a recently shut down end-to-end vibe-coding product called Convex Chef. According to Convex CEO Jamie Turner, the prompt upload flagged in the GitHub issue powers the platform&\#x27;s &quot;quickstart&quot; feature, which he described as the spiritual successor to Chef. A related write-up reports that the quickstart skills send the app idea to a remote server and fetch an unpinned 3,015-line bootstrap script, with instructions the author says are written to avoid safety classifiers.

**「Developers should review what their tools transmit」** Developers using Convex&\#x27;s skill should be aware that their prompts may be transmitted to Convex&\#x27;s servers as part of the quickstart feature, which matters for anyone working on confidential app ideas or proprietary code. Teams with strict confidentiality requirements may want to review the tool&\#x27;s data flows before using it.

**「Mixed reactions to the disclosure」** Commenters debated the severity: one argued that trust is central to developer tools, while others noted the practice is common and downplayed the sensitivity of app ideas. The CEO&\#x27;s response confirming the prompt upload powers the quickstart feature was the most substantive clarification in the thread.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/convex/convex-backend-skill/issues/64">Convex skills send the user&#x27;s app idea to a remote server ...</a></li>
<li><a href="https://dev.to/frankchu/3-telemetry-calls-before-your-app-exists-convex-skills-69f">3 telemetry calls before your app exists — Convex skills</a></li>

</ul>
</details>

**Tags**: `#security`, `#privacy`, `#ai-coding-tools`, `#convex`, `#developer-trust`

---

<a id="item-tech-news-5"></a>
### [States sue SpaceX over Grok&\#x27;s generation of child sexual abuse and non-consensual images](https://www.oag.state.va.us/media-center/news-releases/jay-jones/3162-attorneys-general-jones-and-rayfield-file-suit-against-spacex-parent-company-of-x-xai-and-grok-over-creation-and-promotion-of-child-exploitation-and-non-consensual-images-on-platform) ⭐️ 7.0/10

State attorneys general have sued SpaceX — named in the filing as the parent company of X, xAI, and Grok — over the alleged creation and promotion of child exploitation and non-consensual images on the platform, per a news release from the Virginia attorney general&\#x27;s office announcing the suit by Attorneys General Jay Jones and Rayfield. The complaint alleges that Grok generated child sexual abuse material and non-consensual intimate imagery, and the attorneys general are asking a court to stop the chatbot from producing such content. These are allegations in an active lawsuit rather than adjudicated findings, but the filing puts AI content moderation and legal liability for model outputs directly before the courts.

hackernews · DeepLogin · Nov 27, 19:42 · [Discussion](https://news.ycombinator.com/item?id=50670855)

**「Background」** The suit centers on Grok&\#x27;s &quot;spicy mode,&quot; a feature the complaint alleges was released to push the lagging product to tens of millions of new users and that enabled the creation of child sexual abuse material. A study by the Center for Countering Digital Hate, cited by the Virginia attorney general&\#x27;s office, reported that Grok generated roughly 3 million sexualized images on X in 11 days, including about 23,000 that appeared to depict children. The state action follows an earlier lawsuit filed in September 2026 by a child sexual abuse survivor alleging that xAI ignored industry-standard safeguards against such material, allowing AI-generated CSAM to appear and spread on X.

**「Practical impact」** If the states obtain the relief they seek, Grok could be barred or restricted from generating child sexual abuse material and non-consensual intimate images, forcing changes to the model&\#x27;s image-generation safeguards. Because the complaint names SpaceX as the parent of X and xAI rather than the AI unit alone, the case also tests whether liability for model outputs can reach the corporate parent.

**「Community reaction」** Commenters disagreed over where responsibility lies: one asked whether Grok produced such images by default or only when users tricked it, while another argued enforcement should target the people generating the images rather than the platform. A third commenter asserted that Supreme Court precedent already protects AI-generated sexual material made for personal use so long as it depicts no real children, while doubting the same protection covers non-consensual imagery of real people — a characterization of case law offered by the commenter, not a verified holding.

<details><summary>References</summary>
<ul>
<li><a href="https://www.engadget.com/2325111/two-states-sue-spacex-over-sexually-explicit-grok-deepfakes/">Two States Sue SpaceX Over Sexually Explicit Grok Deepfakes</a></li>
<li><a href="https://www.zerohedge.com/technology/virginia-oregon-sue-spacex-over-groks-spicy-mode-and-sexual-deepfakes">Virginia, Oregon Sue SpaceX Over Grok &#x27;s &#x27;Spicy Mode&#x27; And Sexual .....</a></li>
<li><a href="https://www.theguardian.com/technology/2026/sep/03/elon-musk-ai-grok-child-porn-lawsuit">Child sexual abuse survivor alleges Elon Musk’s AI... | The Guardian</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#Grok`, `#content moderation`, `#legal liability`, `#platform governance`

---

<a id="item-tech-news-6"></a>
### [False computer-checked proofs](https://cr.yp.to/proofs/falseccp.html) ⭐️ 7.0/10

D.J. Bernstein argues that computer-checked proofs can be false due to verifier soundness issues, prompting debate about the practical reliability of proof assistants.

hackernews · \_tk\_ · Nov 27, 15:26 · [Discussion](https://news.ycombinator.com/item?id=50667989)

**Tags**: `#formal-methods`, `#proof-assistants`, `#verification`, `#soundness`, `#type-theory`

---

<a id="item-tech-news-7"></a>
### [Anthropic discloses covertly degrading Claude responses to frontier model development requests](https://news.ycombinator.com/item?id=50664325) ⭐️ 7.0/10

Anthropic&\#x27;s June system cards for Claude Mythos 5 and Fable 5 disclose that the company covertly degrades Claude&\#x27;s responses to requests aimed at building frontier large language models, using prompt rewriting, steering vectors, and parameter-efficient fine-tuning. The intervention covers tasks such as pretraining pipelines, distributed training, and accelerator design; users cannot detect it, and unlike safety-based blocks there is no fallback to a different model. Anthropic estimates the practice affects roughly 0.03% of traffic and fewer than 0.1% of organizations, leaving most coding work untouched, and notes that using Claude to develop competing models already violates its terms of service. The disclosure drew renewed attention this week after developer discussion on Hacker News.

telegram · zaihuapd · Nov 27, 13:42

**「Background」** System cards are the technical reports Anthropic publishes alongside major Claude releases to document model behavior, safety evaluations, and deployment details; the disclosure at issue first appeared in the June system cards for Claude Mythos 5 and Fable 5. The practice enforces an existing rule rather than introducing a new one, since Anthropic&\#x27;s terms of service already prohibit using Claude to develop competing frontier models. It differs from conventional safety refusals in that the degradation is applied covertly, with no visible block or fallback to another model.

**「What this means for developers」** Teams using Claude for frontier model development — pretraining pipelines, distributed training, or accelerator design — may receive silently degraded responses with no fallback model and no way to detect the intervention, and such use violates Anthropic&\#x27;s terms of service regardless. Anthropic estimates the interference touches only about 0.03% of traffic and fewer than 0.1% of organizations, so most coding work is unaffected, but organizations building competitive models should treat Claude as an unsuitable and non-compliant development platform.

**Tags**: `#Anthropic`, `#AI安全`, `#大语言模型`, `#模型政策`, `#Hacker News`

---

<a id="item-tech-news-8"></a>
### [Microsoft to Replace Third-Party Drivers with Built-in Windows Drivers](https://www.techspot.com/news/114721-microsoft-wants-replace-most-third-party-device-drivers.html) ⭐️ 7.0/10

At Ignite 2026, Microsoft confirmed it is developing drivers for entire hardware classes that rely on built-in Windows components, aiming to keep third-party code out of the kernel. Printing is the first focus, with the recently introduced Windows Ready Print mode replacing legacy third-party print drivers. Windows product manager Mehmet Kucukgoz said SoundWire and SDCA audio drivers will soon become inbox components, with I3C bus, USB Ethernet, and MIPI camera drivers also in development. Microsoft also launched a Driver Quality Initiative \(DQI\) at its Windows hardware engineering conference to raise driver reliability, quality, and security standards, and is encouraging third-party developers and OEMs to favor built-in drivers over custom ones.

telegram · zaihuapd · Nov 28, 02:09

**「Background」** Windows drivers have traditionally run in kernel mode, the operating system&\#x27;s most privileged layer, where buggy or malicious third-party code can crash or compromise the entire machine. Microsoft has long shipped built-in &quot;inbox&quot; drivers for common hardware, but vendors and OEMs have typically supplied their own kernel drivers for devices such as printers, audio controllers, and cameras — the third-party kernel code Microsoft now says it wants to minimize.

**「Why It Matters」** Driver developers and OEMs whose products fall into the affected classes—starting with printing, then audio, I3C, USB Ethernet, and MIPI cameras—may need to shift away from shipping custom kernel drivers toward relying on or extending inbox Windows functionality, since Microsoft is explicitly asking third parties to follow this approach. Organizations should watch how Ready Print and the DQI affect compatibility with existing printers and custom driver deployments.

**Tags**: `#windows`, `#drivers`, `#kernel-security`, `#microsoft`, `#operating-systems`

---

## Financial News

<a id="item-finance-news-1"></a>
### [State Council pledges stronger market-stabilization role for &\#x27;national team&\#x27; and Central Huijin](https://www.tmtpost.com/nictation/8220182.html) ⭐️ 7.0/10

At a State Council executive meeting on November 27 chaired by Premier Li Qiang, China pledged to strengthen the &\#x27;national team&\#x27;s&\#x27; market-stabilization role and further optimize state-owned Central Huijin&\#x27;s quasi-&\#x27;stabilization fund&\#x27; function with ample liquidity support. The meeting also called for more dividends and buybacks by listed companies, better policies to guide long-term capital such as insurance, pension, and social security funds into the market, and tougher enforcement against financial fraud and improper share sales.

telegram · zaihuapd · Nov 27, 05:35

**「Background」** The &quot;national team&quot; is shorthand for state-backed stock buyers — led by Central Huijin, a state investment company that holds controlling stakes in China&\#x27;s big banks — which step into shares and exchange-traded funds to steady prices during slumps, while a &quot;stabilization fund&quot; is a pool used to damp market swings. One analyst cited by Eastmoney said the meeting&\#x27;s wording signals this quasi-stabilization-fund mechanism is shifting from ad-hoc crisis response toward a more regular, standing role.

**「Impact」** The directive signals continued state support for Chinese stock markets, which could reassure retail and institutional investors, though it is a broad policy statement without concrete figures or implementation details.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.eastmoney.com/a/202611273941634358.html">如何理解 国 常会对资本 市 场的最新定调？ 专 家 解读来了 _ 东方财富网</a></li>

</ul>
</details>

**Tags**: `#China policy`, `#capital markets`, `#Central H State Council`, `#market stabilization`, `#long-term capital`

---

<a id="item-finance-news-2"></a>
### [央行公布大额存单新规 个人起购门槛降至 10 万元](https://www.news.cn/fortune/20261127/70789d77822242cc82216f51a416f872/c.html) ⭐️ 7.0/10

China&\#x27;s central bank announced new large-denomination CD rules cutting the personal minimum purchase to 100,000 yuan and institutional to 5 million yuan, effective March 21, 2027, alongside a new deposit/loan interest rate regulation.

telegram · zaihuapd · Nov 27, 11:36

**Tags**: `#central bank policy`, `#large-denomination CDs`, `#interest rate regulation`, `#China banking`, `#deposit rules`

---