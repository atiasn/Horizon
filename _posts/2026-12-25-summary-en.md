---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 30 items, 7 important content pieces were selected

---

**Technology News**
1. [Backdoor found in upstream anacron versions 2.3-46 through 2.3-53](#item-tech-news-1) ⭐️ 8.0/10
2. [Researchers demo 0-click AirDrop exploit chain from a TLS bug](#item-tech-news-2) ⭐️ 8.0/10
3. [ARM Hackintosh on Thelio Astra runs macOS with custom Metal driver for AMD RDNA3](#item-tech-news-3) ⭐️ 8.0/10
4. [Dutch court orders Meta to halt smart glasses sales over privacy concerns](#item-tech-news-4) ⭐️ 8.0/10
5. [Jensen Huang says Nvidia will now be a frontier AI model company](#item-tech-news-5) ⭐️ 8.0/10
6. [Tencent Hunyuan releases and open-sources Hy4.1 flash with stronger office and computer-use skills](#item-tech-news-6) ⭐️ 7.0/10

**Financial News**
1. [Reuters: Dreame&\#x27;s expansion built on $2 billion in local state pledges collapses, ending in JD.com bailout](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Backdoor found in upstream anacron versions 2.3-46 through 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

A backdoor was discovered in upstream anacron packages, affecting versions 2.3-46 through 2.3-53. The malicious code acts as a local privilege escalation whose payload is read from /tmp, meaning an attacker must already be able to write files on the machine to trigger it. Exposure is limited to distributions shipping the affected versions: Ubuntu 26.10 and Kali Linux shipped the compromised package, while Debian stable is unaffected because trixie carries only version 2.3-43. Community testing indicates a reliable detection method is searching /tmp/anacron-\* files for a specific mail header, since the backdoor adds mail headers that grow the payload file beyond a naive 4096-byte size check.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「What anacron is and why exposure varies by distribution」** Anacron is a long-stable variant of the cron job scheduler adapted for desktop and laptop machines that are regularly suspended or powered off, meaning it is most often pulled in via desktop and laptop package tasks rather than on servers. The compromised versions 2.3-46 through 2.3-53 are recent packaging revisions that shipped in Ubuntu 26.10, Kali Linux, Debian testing/sid, and 27.04 dailies, while Debian stable \(trixie\) still carries the older 2.3-43 and is therefore not affected. Commenters also noted that Ubuntu 26.10 desktop installs anacron by default, which widens the population of exposed end-user machines.

**「Action needed for affected systems」** Anyone running Ubuntu 26.10, Kali Linux, Debian testing/sid, or other distributions shipping anacron versions 2.3-46 through 2.3-53 should check for signs of exploitation, since these versions are newer than Debian stable&\#x27;s \(trixie ships 2.3-43, so stable users are unaffected\). Detection is nontrivial: searching /tmp for 4096-byte payload files can miss an already-executed payload because anacron adds mail headers that grow the file to roughly 4300 bytes; a commenter reports that grepping for a specific Message-ID header with \`sudo grep -laF &\#x27;Message-ID:1\_LbOyJPOl\_kNlU008ZLv4k\_Uym-q9aY08ZfuTlk0B0=&\#x27; /tmp/anacron-\*\` is more reliable, unless the file was deleted. Ubuntu 26.10 desktop installs anacron by default, as do the 27.04 dailies and Debian testing live images, widening the exposed population.

**「Community Discussion」** Commenters questioned the unusual attack design: the backdoor is limited to local privilege escalation and depends on the attacker already being able to write files to /tmp, leading aphysically and mzajc to speculate about what target and prior access the attackers assumed — notably, anacron is installed by default on Ubuntu 26.10 desktop and Debian testing live images via desktop/laptop task packages. eikenberry argued the compromise was possible because a large, low-value change to an old, stable package apparently got merged without scrutiny. For detection, shmulc reported from VM testing that the payload file ends up roughly 4300 bytes after anacron adds mail headers, so grepping for the &\#x27;Message-ID:1\_LbOyJPOl\_kNlU008ZLv4k\_Uym-q9aY08ZfuTlk0B0=&\#x27; header in /tmp/anacron-\* is more reliable than a size check — though it won&\#x27;t help if the file was already deleted.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss - security - backdoor in upstream anacron since Dec 2025</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#linux`, `#open-source`, `#backdoor`

---

<a id="item-tech-news-2"></a>
### [Researchers demo 0-click AirDrop exploit chain from a TLS bug](https://calif.io/research/airdrop) ⭐️ 8.0/10

Researchers at Calif describe a full 0-click exploit chain against Apple&\#x27;s AirDrop that begins with a TLS bug and is chained with a PDF viewer exploit, allowing an attacker to compromise a device without any user interaction. The forged identity at the heart of the attack works even when the victim&\#x27;s phone asks before accepting a file, because the request can appear to come from the user&\#x27;s own device or a known contact. With Lockdown Mode enabled, iOS does not accept a file automatically and prompts first, which the researchers note as a mitigating factor, though the forged identity itself still succeeds.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**「Why AirDrop trust depends on TLS」** AirDrop is Apple&\#x27;s built-in file-sharing feature that lets nearby Apple devices accept files from contacts or the owner&\#x27;s own devices without any manual pairing, which is why a forged identity can lead to a file being accepted and opened automatically. The attack hinges on the fact that AirDrop relies on TLS to authenticate the sender&\#x27;s identity: as the researcher&\#x27;s writeup describes, the TLS bug lets an attacker&\#x27;s laptop pass as the phone&\#x27;s owner, so AirDrop accepts the delivered PDF and opens it — starting a five-stage chain that continues through a PDF viewer vulnerability, a sandbox escape, and a kernel exploit.

**「Impact for Apple users」** Apple users exposed to AirDrop face a concrete mitigation option: per the researchers, enabling Lockdown Mode stops files from being accepted automatically by requiring confirmation first, though the forged-sender identity still works, so the request can appear to come from the user&\#x27;s own device. The chain is credible in severity because zero-click proximity exploits have previously achieved full compromise of flagship iPhones from a single memory-corruption bug \[tool-3-1\], and commenters report the researchers are additionally holding three critical iOS exploits, including a sandbox escape, with unclear disclosure status to Apple.

**「Community discussion」** Commenters questioned why iOS appears repeatedly susceptible to PDF viewer exploits, asking why that component is not sandboxed; another replied that PDF exploits affect other platforms too, but called the combination of the AirDrop and PDF exploits &quot;absolutely fatal.&quot; Commenter neuralkoi also raised a disclosure concern: the researchers appear to be holding three additional critical iOS exploits, including a sandbox escape, and it is unclear whether these were disclosed to Apple.

<details><summary>References</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>
<li><a href="https://news.ycombinator.com/item?id=51043148">A full 0 - click AirDrop chain from a TLS bug | Hacker News</a></li>
<li><a href="https://projectzero.google/2020/12/an-ios-zero-click-radio-proximity.html">An iOS zero- click radio proximity exploit odyssey - Project Zero</a></li>

</ul>
</details>

**Tags**: `#security`, `#airdrop`, `#ios`, `#exploit-chain`, `#vulnerability-disclosure`

---

<a id="item-tech-news-3"></a>
### [ARM Hackintosh on Thelio Astra runs macOS with custom Metal driver for AMD RDNA3](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling demonstrated macOS running on System76&\#x27;s Thelio Astra, an ARM-based machine, as a Hackintosh — showing the practice can survive Apple&\#x27;s move away from Intel. The key technical piece is a hand-built Metal driver for AMD RDNA3 GPUs, since Apple provides no GPU driver support for non-Apple silicon. The project is a working demonstration rather than a shipped product, and it targets enthusiasts rather than mainstream users.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**「Background」** Hackintoshing traditionally meant running macOS on non-Apple Intel PCs using bootloaders like OpenCore, a practice widely expected to die out once Apple finished its transition from Intel processors to its own ARM-based Apple silicon — Apple has been phasing out Intel Mac support since announcing the switch in 2020. Because Apple&\#x27;s ARM-era Macs no longer boot generic PC hardware, hobbyists assumed the trick could not survive the transition, and Apple provides no public specifications for its Metal graphics API to help outsiders write GPU drivers. This project challenges both assumptions: the macOS system itself runs on a third-party ARM machine, and graphics support comes from a hand-built Metal driver for AMD RDNA3 GPUs rather than Apple&\#x27;s own silicon.

**「What it means for Hackintosh builders」** For builders, the demonstration suggests Hackintoshing continues on ARM hardware, but likely at higher cost and complexity than the Intel era, since custom GPU drivers like this RDNA3 Metal driver are required for graphics to work at all.

**「Community reaction」** Driver developers engaged directly: steelbrain, author of the metal2vulkan conformance suite, noted that Metal ships without specifications for GPU driver authors and offered his test suite for validating the new driver. Commenters including orthogonal\_cube observed that the end of Intel support had been expected to kill Hackintoshing, though they noted the ARM route appears more expensive than before, while georgeburdell argued the effort is backwards since Apple&\#x27;s hardware is strong and the OS is the limitation.

**Tags**: `#hackintosh`, `#gpu-drivers`, `#metal`, `#arm`, `#macos`

---

<a id="item-tech-news-4"></a>
### [Dutch court orders Meta to halt smart glasses sales over privacy concerns](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

A Dutch court has ordered Meta to immediately stop selling its smart glasses in the Netherlands, following legal action brought by the privacy organization The Firewall \(per the source link in the item\). The ruling, reported by Reuters on December 24, 2026, centers on concerns that camera-equipped, normal-looking glasses leave bystanders unable to tell whether they are being filmed, relying on a small LED indicator. The court&\#x27;s reasoning, as quoted in community discussion, emphasizes that people in public would have to constantly check whether ordinary-looking glasses are Meta devices in order to determine if they are being recorded.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Background」** The ruling by the Amsterdam District Court targets the Ray-Ban Meta line of smart glasses, which Meta integrated with eyewear maker Luxottica&\#x27;s Ray-Ban brand — a design that resembles ordinary sunglasses and relies on a small LED indicator to signal recording, making covert filming of bystanders difficult to detect. The court justified the ban on the grounds that use of these camera-equipped glasses can lead to &quot;large-scale and structural&quot; privacy breaches, as people recorded by wearables that look like normal glasses cannot readily tell whether they are being filmed.

**「Impact」** Meta \(and, per community commentary, its partner Luxottica, maker of the Ray-Ban-branded glasses\) must suspend Netherlands sales while the litigation proceeds, and the ruling could influence how EU jurisdictions treat camera-equipped wearables. Buyers and resellers of Ray-Ban Meta glasses in the Netherlands should watch for follow-up rulings, since the scope of the injunction—whether it covers only sales or also usage—will determine compliance obligations.

**「Community Discussion」** The Hacker News discussion \(1000+ comments\) featured disagreement over the ruling&\#x27;s logic: one commenter argued existing Dutch criminal law \(Arts. 139a–b, 441b\) already prohibits covert filming of strangers, so the glasses use cases at issue were already illegal, while another questioned why storefront security cameras and pocketed phones would not face similar restrictions, suggesting an inconsistency in how filming purposes are treated. Other commenters praised the court&\#x27;s framing of the bystander&\#x27;s impossible burden of checking every pair of glasses for an LED, and noted that litigation also targeted Luxottica, not just Meta.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over personal privacy ...</a></li>
<li><a href="https://edition.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over privacy ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#regulation`, `#hardware`, `#wearables`, `#meta`

---

<a id="item-tech-news-5"></a>
### [Jensen Huang says Nvidia will now be a frontier AI model company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

According to a report from vectorwire.ai, Nvidia CEO Jensen Huang announced that Nvidia will become a frontier AI model company, extending the chipmaker from hardware into building frontier models itself. The report also quotes Huang on chip control going beyond tracking: &quot;Wherever there are questions, we will retain ownership of our technology through the entire supply chain,&quot; with Huang saying Nvidia will &quot;essentially be renting the product&quot; rather than selling it — a shift toward hardware-as-a-service. The announcement drew heavy discussion on Hacker News \(around 1,110 points and 680 comments\), but the claim comes from an unfamiliar outlet with no primary statement available to verify, so the scale and specifics of the pivot remain uncertain.

hackernews · theanonymousone · Dec 24, 11:33 · [Discussion](https://news.ycombinator.com/item?id=51036170)

**「Background」** Nvidia has historically been a hardware supplier rather than a model developer, selling the GPUs that frontier labs like OpenAI and Anthropic train on — labs that have, in turn, been pursuing their own custom AI chips to reduce what one commenter called their dependence on Nvidia&\#x27;s pricing power, raising the question of whether Nvidia should simply let its customers erode its business. The shift toward hardware-as-a-service that Huang described is tied to regulatory pressure: as governments move to track where AI chips end up, including the ongoing battle over Nvidia&\#x27;s chips in China, Huang has argued Nvidia should retain ownership of its technology through the entire supply chain, effectively renting rather than selling hardware wherever end-use questions exist.

**「Who is affected」** If Nvidia builds its own frontier models while selling GPUs and accelerators to OpenAI, Anthropic, Google, and others, it would directly compete with its own best customers — a dynamic commenters compare to 3dfx, which collapsed after competing with partners and was ultimately acquired by Nvidia. Customers already weighing custom ASICs or in-house silicon may see this as added reason to diversify away from Nvidia. The quoted hardware-as-a-service model would also change purchasing terms, moving buyers from owning chips to licensing capacity, with Huang framing this as retaining ownership through the supply chain amid chip-tracking regulation.

**「Community reaction」** Commenters debated both the business and technical implications. xivzgrev credited Huang with turning chip-tracking regulation into a subscription growth engine, while rawsyn warned the 3dfx precedent shows competing with your customers can end badly, though Nvidia may be forced into models as customers plan their own chips. Others were skeptical of feasibility: blueblisters argued the biggest roadblock is that frontier-model talent is concentrated at Anthropic and OpenAI, and amluto argued robotics use cases demand on-premises inference for latency, safety, and continuity rather than cloud delegation.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51036170">Jensen Huang says Nvidia will now be a frontier AI model company</a></li>
<li><a href="https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda">Huang : Nvidia Will Now Be a Frontier AI Model Company</a></li>
<li><a href="https://www.nytimes.com/interactive/2026/12/23/technology/jensen-huang-nvidia-ai-chips-china.html">How Jensen Huang ’s Affair Magnified the Battle for Nvidia ’s A.I. Chips</a></li>

</ul>
</details>

**Tags**: `#nvidia`, `#ai-industry`, `#frontier-models`, `#hardware-as-a-service`, `#robotics`

---

<a id="item-tech-news-6"></a>
### [Tencent Hunyuan releases and open-sources Hy4.1 flash with stronger office and computer-use skills](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

On December 24, Tencent&\#x27;s Hunyuan team released and open-sourced Hy4.1 flash, positioned as its most cost-efficient model to date, with improvements targeting office tasks, front-end development, and computer operation. The model is a mixture-of-experts architecture with 220 billion total parameters and 12 billion activated per token, accepts image-and-text input, and supports a 1 million-token context window. Tencent reports an OSWorld 2.1 task success rate of 74.9%, a 6.8 percentage-point gain over Hy4 flash, with pricing unchanged from Hy4 flash. The flagship Hy4 model was also updated in tandem to reduce overthinking and token consumption at the same price; these are vendor-reported figures, not independently benchmarked results.

telegram · zaihuapd · Dec 24, 07:34

**「背景」** Hy4.1 flash 是腾讯混元开源模型系列的最新版本，其前身 Hy4 flash 是此前的主打高性价比模型，也是本次对比的基准：官方称新版在 OSWorld 2.1 计算机操作基准上的成功率达到 74.9%，比 Hy4 flash 提升 6.8 个百分点。该模型采用 MoE（混合专家）架构，总参数 2200 亿但每个 token 仅激活 120 亿，这是开源大模型在不线性增加推理成本的情况下扩大容量的常用做法；OSWorld 则是一个在真实操作系统环境中评估智能体执行任务能力的基准，因此该分数直接对应日常办公与电脑操作场景。

**「Practical effect」** For developers building computer-use or office-automation agents, the open weights on Hugging Face plus the claimed OSWorld 2.1 score of 74.9% make Hy4.1 flash a candidate for self-hosted agent deployments at Hy4 flash-level pricing; the source did not specify license terms, so teams should verify licensing before commercial use.

**Tags**: `#open-source-models`, `#computer-use-agents`, `#large-language-models`, `#Tencent-Hunyuan`, `#MoE`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Reuters: Dreame&\#x27;s expansion built on $2 billion in local state pledges collapses, ending in JD.com bailout](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

A Reuters investigation, based on about 20 insiders and internal records, reports that Chinese vacuum-maker Dreame shelved its planned 2027 Hong Kong IPO \(after a funding round valuing it at roughly 70 billion yuan\) after local state fund approvals tightened in June, leaving it to cut about 10,000 staff in four months and turn to JD.com for rescue.

telegram · zaihuapd · Dec 24, 10:17

**「Background」** Reuters reports Dreame&\#x27;s aggressive diversification into satellites, cars, and aviation was financed largely by local government money: 23 of 29 funds linked to its Sky Factory unit had local state participation with 14.2 billion yuan in total pledges, money that was channeled into more than 80 startups.

**「Why it matters」** The collapse affects the roughly 80 startups backed by those funds, local governments whose pledged capital is now at risk, and highlights the dependence of some fast-expanding Chinese companies on local state financing.

**Tags**: `#追觅`, `#地方国资`, `#IPO搁置`, `#裁员`, `#京东纾困`

---