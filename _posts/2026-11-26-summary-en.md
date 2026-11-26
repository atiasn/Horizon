---
layout: default
title: "Horizon Summary: 2026-11-26 (EN)"
date: 2026-11-26
lang: en
---

> From 32 items, 10 important content pieces were selected

---

**Technology News**
1. [Scott Aaronson reacts to claimed 9/4 matrix multiplication exponent result](#item-tech-news-1) ⭐️ 9.0/10
2. [1Password Security Incident](#item-tech-news-2) ⭐️ 8.0/10
3. [Much shorter version of GRH Lean verification from Anthropic](#item-tech-news-3) ⭐️ 8.0/10
4. [Ubuntu criticized over slow security patch turnaround; some teams switch to Debian](#item-tech-news-4) ⭐️ 7.0/10
5. [New York Times tells photographers to hold off on Photoshop updates over AI features](#item-tech-news-5) ⭐️ 7.0/10
6. [Google publishes Cogentic papers applying AI to integer factorization and discrete logarithms](#item-tech-news-6) ⭐️ 7.0/10
7. [Unpatched RCE hits Minecraft Java Edition 1.20.5+ via resource-pack fonts](#item-tech-news-7) ⭐️ 7.0/10
8. [Report: Samsung and SK Hynix to adopt YMTC&\#x27;s Xtacking tech via cross-licensing](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [Court filing: Commerce Department pressured Intel to hand over 10% stake](#item-finance-news-1) ⭐️ 8.0/10
2. [美国拟对中国、欧盟等 14 个贸易伙伴加征第 301 条新关税](#item-finance-news-2) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Scott Aaronson reacts to claimed 9/4 matrix multiplication exponent result](https://scottaaronson.blog/?p=10379) ⭐️ 9.0/10

Complexity theorist Scott Aaronson published a blog post described as a strong reaction to a momentous development, linked on Hacker News alongside a claimed paper asserting that the matrix multiplication exponent is 9/4. If verified, this would be a major advance over the long-standing best-known bound of roughly 2.37. The full blog post content is not included in the available source, so the exact nature of the development and the verification status of the claimed result remain uncertain.

hackernews · Kotlopou · Nov 25, 19:11 · [Discussion](https://news.ycombinator.com/item?id=50646108)

**「The matrix multiplication exponent, explained」** The matrix multiplication exponent ω is the smallest number such that multiplying two n×n matrices over a field takes roughly O\(n^ω\) operations; the best known upper bound has long stood near 2.37. The claimed result, published under the OpenAI mathematics repository on November 24, 2026, asserts ω = 9/4 \(2.25\), which would be a notable improvement. Aaronson&\#x27;s post frames the development as momentous, though commenters note that fully verifying such proofs could take years.

**「Why it matters」** A verified improvement of the matrix multiplication exponent below ~2.37 would speed up dense linear algebra that underlies scientific computing and machine learning, but the claim has not been independently confirmed, so practitioners should treat the 9/4 figure as unproven until the proof survives peer review.

**「Community reaction」** The discussion, drawing over 1,000 comments, ranged widely: commenter nickysielicki argued, against speculation in the thread, that AI labs likely have no fundamental cryptanalysis breakthroughs today, reasoning that a secret of that size would be hard to keep in large organizations. Others, such as jsLavaGoat, cautioned that AI strength at a priori mathematical work does not automatically translate into solving empirical sciences, reflecting a debate over how far AI&\#x27;s mathematical capabilities actually generalize.

<details><summary>References</summary>
<ul>
<li><a href="https://scottaaronson.blog/?p=10379">Shtetl-Optimized » Blog Archive » HOLY SHIT HOLY SHIT HOLY...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50646108">Holy shit holy shit holy shit holy shit : The magnitude... | Hacker News</a></li>
<li><a href="https://en.wikipedia.org/wiki/Computational_complexity_of_matrix_multiplication">Computational complexity of matrix multiplication - Wikipedia</a></li>
<li><a href="https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/README.md">math/preprints/The- matrix - multiplication - exponent -is...</a></li>

</ul>
</details>

**Tags**: `#theoretical-computer-science`, `#matrix-multiplication`, `#complexity-theory`, `#artificial-intelligence`, `#ai-safety`

---

<a id="item-tech-news-2"></a>
### [1Password Security Incident](https://1password.com/blog/update-on-nov-2026-security-incident) ⭐️ 8.0/10

1Password discloses a November 2026 security incident, sparking extensive discussion about SaaS breach patterns, vault architecture risks, and follow-up phishing attacks.

hackernews · lxhrstn · Nov 25, 17:18 · [Discussion](https://news.ycombinator.com/item?id=50644817)

**Tags**: `#security`, `#password-manager`, `#1password`, `#breach`, `#saas`

---

<a id="item-tech-news-3"></a>
### [Much shorter version of GRH Lean verification from Anthropic](https://github.com/lsernau/grh-lean) ⭐️ 8.0/10

A vastly shortened, human-readable Lean verification of Anthropic&\#x27;s GRH result is drawing heavy community discussion over whether AI-generated formal mathematics has become genuinely digestible.

hackernews · nb-t · Nov 25, 21:48 · [Discussion](https://news.ycombinator.com/item?id=50648050)

**Tags**: `#formal-verification`, `#lean`, `#ai-for-mathematics`, `#large-language-models`, `#anthropic`

---

<a id="item-tech-news-4"></a>
### [Ubuntu criticized over slow security patch turnaround; some teams switch to Debian](https://www.openwall.com/lists/oss-security/2026/11/25/9) ⭐️ 7.0/10

A discussion on the oss-security mailing list and Hacker News \(published November 25, 2026\) criticizes Ubuntu&\#x27;s slow security patch turnaround, with some teams reporting they have switched server images to Debian as a result. No specific CVE timelines or patch numbers are provided in the available material, so the scale of the delays cannot be independently confirmed. The discussion remains a governance and process concern for one of the most widely used Linux distributions rather than a reported technical failure.

hackernews · gslin · Nov 25, 20:38 · [Discussion](https://news.ycombinator.com/item?id=50647181)

**「Context」** Ubuntu distributes security fixes through a dedicated per-release security archive that deployed systems often pull from automatically, so the gap between a flaw&\#x27;s public disclosure and Canonical shipping the fix determines how long running servers remain exposed. Hanno Böck raised the concern on oss-security, the Openwall-hosted mailing list where researchers coordinate vulnerability disclosure and publicly press maintainers on patch handling, citing a remote memory flaw disclosed on November 16, 2026, as an example of the slow turnaround.

**「Impact」** Organizations running Ubuntu servers face delayed access to critical kernel fixes — for CVE-2026-98432, Debian shipped a patch in about a day while Ubuntu took roughly 19 days, and as of November 3 the patched kernels for 22.04, 24.04, and 26.04 LTS were still only in testing \(tool-3-1, tool-3-3\). Some teams report migrating server images to Debian in response \(commenter cjk\), and administrators using unattended-upgrades restricted to the security pocket should note that fixes have been appearing in -updates before the security repository, so relying on security-only sources may leave systems unpatched \(commenter alanfranz\). Commenters also caution that Debian has fewer QA resources, so faster patching can carry regression risk \(commenter gdgghhhhh\).

**「Users weigh speed against regression risk」** One commenter reports their workplace moved all server images from Ubuntu to Debian, calling the delays unacceptable for such a widely used distro, and another notes that fixes sometimes appear in Ubuntu&\#x27;s -updates repository before entering the dedicated security repository, leading them to enable all updates rather than security-only unattended upgrades. A dissenting view cautions that Debian has fewer QA resources and that faster turnarounds carry regression risk, citing a Debian bug report as an example.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/11/25/9">oss-security - Slow Ubuntu security response times</a></li>
<li><a href="https://www.omgubuntu.co.uk/2026/11/ubuntu-fix-tcp-bug-criticism">Ubuntu users slam Canonical over late Linux TCP bug fix</a></li>
<li><a href="https://fosswire.org/news/canonical-delays-critical-linux-kernel-tcp-bug-fix-weeks-aft">Canonical delays critical Linux kernel TCP bug fix weeks ...</a></li>
<li><a href="https://www.linkedin.com/pulse/debian-patched-critical-kernel-bug-day-ubuntu-took-19-yadav-stvrc">Debian Patched a Critical Kernel Bug in a Day. Ubuntu Took 19 ...</a></li>

</ul>
</details>

**Tags**: `#linux`, `#ubuntu`, `#security`, `#open-source`, `#distribution-maintenance`

---

<a id="item-tech-news-5"></a>
### [New York Times tells photographers to hold off on Photoshop updates over AI features](https://www.theverge.com/ai-artificial-intelligence/1041227/the-new-york-times-warns-photographers-not-to-update-photoshop-over-ai-features) ⭐️ 7.0/10

The New York Times has advised its staff photographers not to update Adobe Photoshop because the update&\#x27;s AI features blur the line between AI-generated content and genuine editorial photographs. The concern is that AI-assisted edits could make published images indistinguishable from machine-generated ones, undermining the credibility of the paper&\#x27;s photojournalism. The warning applies to new Photoshop releases with integrated generative capabilities, not to Photoshop as a whole.

hackernews · rmason · Nov 25, 21:18 · [Discussion](https://news.ycombinator.com/item?id=50647673)

**「Background」** Photoshop&\#x27;s 2027 update added generative AI functions that can operate &quot;in ways that may not be apparent to users,&quot; and the advisory email sent to the Times&\#x27; freelance photographers — reported by DPReview and confirmed by The Verge — warns this can attach &quot;metadata identifying photographs as AI-generated.&quot; News photo policies traditionally permit only minimal adjustments such as cropping and toning, because published images are presented as an accurate record of what the camera captured. An update where AI involvement is hard to detect or avoid, and may brand the file as AI-generated, therefore collides with both the Times&\#x27; editorial standards and the provenance metadata now embedded in the images themselves.

**「Practical impact for photographers and publishers」** Editorial photographers and news organizations that adopt recent Photoshop versions risk triggering AI-content labels on platforms like Facebook, Instagram, and Threads, which use C2PA Content Credentials embedded by AI tools to flag images — and such labels have already been applied to some human-made posts, per a late-October 2026 report. The practical step is to avoid updates that embed AI provenance metadata in routine edits, exactly as the Times has instructed its staff, since even minor AI-assisted color or cutout edits are indistinguishable from AI generation in the final file.

**「Community discussion」** Commenters who work in creative tools said the core problem is that final image files offer no way to distinguish fully AI-generated images from ordinary AI-assisted edits, and that an &quot;AI-generated content&quot; label from platforms like Instagram or Facebook can seriously damage a brand seen as authoritative. Another commenter shared a firsthand account of a NYT photographer refusing even minor retouching \(like fixing a shirt stain\) beyond cropping and color balancing, illustrating the paper&\#x27;s strict editorial-photo standards that the AI features would complicate.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1041227/the-new-york-times-warns-photographers-not-to-update-photoshop-over-ai-features">The New York Times warns photographers not to update ...</a></li>
<li><a href="https://www.dpreview.com/news/new-york-times-adobe-photoshop-2027-restriction-ai/">The New York Times tells photographers not to use the latest ...</a></li>
<li>Meta Joins C2PA Steering Committee</li>
<li>Why facebook falsely labels human posts as ai</li>

</ul>
</details>

**Tags**: `#AI ethics`, `#photography`, `#Adobe Photoshop`, `#content provenance`, `#journalism`

---

<a id="item-tech-news-6"></a>
### [Google publishes Cogentic papers applying AI to integer factorization and discrete logarithms](https://github.com/google-research/google-research/tree/master/cogentic_research_papers) ⭐️ 7.0/10

Google has released a set of research papers under the Cogentic name covering AI-based approaches to integer factorization, discrete logarithms, and related mathematical problems, available through its public google-research GitHub repository. These problems are cryptography-relevant mathematics, so credible progress there would be significant, but the available source material contains no verified paper details and the results have not been independently validated. The most detailed public technical assessment, offered by a Hacker News commenter, says the factorization result builds on the general number field sieve and is asymptotically slower than that classical algorithm, while circulating rumors of a larger underlying breakthrough remain unconfirmed.

hackernews · rgwohlbold · Nov 25, 13:33 · [Discussion](https://news.ycombinator.com/item?id=50642086)

**「Why integer factorization matters」** The security of widely used public-key cryptography such as RSA rests on the assumption that factoring large integers is computationally infeasible. The fastest known practical method, the general number field sieve \(GNFS\), achieves subexponential L\_N\[1/3\] running time but depends on unproven heuristics, so a claimed unconditional algorithm with comparable performance — as Google&\#x27;s papers reportedly claim — would be a notable theoretical result even if it does not immediately threaten real-world encryption.

**「What it means for cryptography」** For organizations relying on factoring- or discrete-log-based cryptography, nothing in the available evidence changes current practice: the only technical assessment offered so far describes the factorization result as asymptotically weaker than the general number field sieve, with no practical speedup or revised key-size guidance claimed. The concrete step available now is for researchers and security teams to read the papers directly in Google&\#x27;s public repository and verify the claims rather than relying on secondhand summaries.

**「How the community is reading it」** The most substantive critique, from a commenter analyzing the result&\#x27;s form, argues the factorization algorithm is surprising because it builds on the general number field sieve — which already has far better asymptotic complexity — and that rather than proving the three unproven conjectures GNFS relies on, Cogentic replaced the parts depending on them while paying what the commenter calls a &quot;big complexity tax,&quot; raising the bar for what counts as an AI proof. Another commenter reports rumors, attributed to people they consider credible, that this release is &quot;the tip of something bigger,&quot; though that claim is unverified.

<details><summary>References</summary>
<ul>
<li><a href="https://applescoop.org/story/did-ai-break-encryption-google-cogentic-factoring-openai-matrix-9-4">Did AI just break encryption? What Google&#x27;s factoring papers mean</a></li>
<li>Google&#x27;s Cogentic agent posts six math papers, led by a claimed proven L[1/3] bound for factoring integers | MLQ.ai</li>

</ul>
</details>

**Tags**: `#mathematics`, `#machine-learning`, `#cryptography`, `#integer-factorization`, `#research`

---

<a id="item-tech-news-7"></a>
### [Unpatched RCE hits Minecraft Java Edition 1.20.5+ via resource-pack fonts](https://github.com/bikini/minecraft2shell) ⭐️ 7.0/10

The minecraft2shell vulnerability, publicly disclosed on November 22, shows that a crafted TrueType font delivered through a server resource pack can trigger an out-of-bounds write in FreeType 2.14.3 and earlier native code; a public proof of concept demonstrates arbitrary code execution on the Java Edition 26.3 Windows client. Affected versions span Java Edition 1.20.5 through 1.21.10 plus snapshots 26.1 through 26.4, while 1.20.4 and earlier and Bedrock Edition are unaffected. Mojang still bundles lwjgl-freetype 3.4.3 and has shipped no official patch; the community m2sfix 1.0.0, released November 24, works as a Java agent or mod that disables font hinting. Until an official fix arrives, players should avoid adding resource packs, set the multiplayer server resource-pack setting to &\#x27;Disabled&\#x27;, or install the community mitigation.

telegram · zaihuapd · Nov 25, 12:46

**「Background」** Minecraft Java Edition servers can push resource packs to clients, and since version 1.20.5 the game has rendered TrueType fonts from these packs through the bundled lwjgl-freetype library, meaning fonts are parsed by native code outside the Java sandbox. FreeType 2.14.3 is already associated with other 2026 memory-safety vulnerabilities, such as the buffer overflow tracked as CVE-2026-50811, illustrating that recent releases of the font library still carry exploitable parsing bugs.

**「What affected players should do」** Until Mojang ships a fix, players running affected Java Edition versions \(1.20.5 through 1.21.10 and the 26.1–26.4 snapshots\) should not accept any server resource packs: set the server resource-pack prompt to disabled, and consider the community m2sfix 1.0.0 mod or Java agent, which closes the attack path by disabling FreeType font hinting. Server operators should note that a malicious server can trigger the exploit via a crafted resource pack, and the confirmed code execution demonstrated on Windows makes connecting to untrusted servers a concrete risk.

<details><summary>References</summary>
<ul>
<li>CVE-2026-50811: FreeType Buffer Overflow Vulnerability - SentinelOne</li>
<li><a href="https://threatcluster.io/cluster/minecraft2shell-unpatched-freetype-rce-in-minecraft-java-via-7b380721">Minecraft2Shell: Unpatched FreeType RCE in Minecraft Java via ...</a></li>
<li><a href="https://www.minenest.com/801287/">Minecraft2Shell RCE in Minecraft Java Still Unpatched</a></li>

</ul>
</details>

**Tags**: `#security`, `#rce`, `#minecraft`, `#freetype`, `#vulnerability`

---

<a id="item-tech-news-8"></a>
### [Report: Samsung and SK Hynix to adopt YMTC&\#x27;s Xtacking tech via cross-licensing](https://tech.ifeng.com/c/8yLRPKxQy4L) ⭐️ 7.0/10

A Chinese media report says Samsung Electronics and SK Hynix have agreed, through cross-licensing deals, to adopt parts of YMTC&\#x27;s Xtacking technology for 3D NAND flash production. All three companies declined to comment, so the claim remains unconfirmed. Xtacking fabricates memory cell arrays and CMOS control circuitry on separate wafers and bonds them together, allowing each part to be produced and optimized independently. An Omdia analyst cited in the report says the approach would let manufacturers produce the memory arrays themselves while sourcing logic circuits from foundries with more advanced process nodes.

telegram · zaihuapd · Nov 25, 14:33

**「Background」** Xtacking is YMTC&\#x27;s wafer-bonding approach for 3D NAND: memory cells and CMOS control circuitry are fabricated on separate wafers and then bonded together, allowing each part to be produced and optimized independently. According to the source, analysts note this could let memory makers keep array production in-house while outsourcing logic circuitry to foundries with more advanced process nodes. Historically, Western and Korean memory makers such as Samsung and SK Hynix have developed their own 3D NAND stacking processes, so licensing Chinese-developed stacking IP would be an unusual move for the industry.

**「Why it matters」** For memory makers, the reported arrangement points to a concrete manufacturing change: because Xtacking separates the array and logic wafers, CMOS circuitry could be built on more advanced foundry processes than the memory arrays themselves, per the Omdia analyst quoted in the report. If it represents Chinese-developed semiconductor IP entering mainstream 3D NAND production, that would be a notable shift for the memory industry, though the unconfirmed status means no adoption scope or timeline can yet be assessed.

**Tags**: `#semiconductors`, `#3D-NAND`, `#Xtacking`, `#memory-industry`, `#china-tech`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Court filing: Commerce Department pressured Intel to hand over 10% stake](https://www.wired.com/story/inside-trumps-demands-to-another-chips-ceo/) ⭐️ 8.0/10

Court documents reported by WIRED show US Commerce Department lawyers told Intel&\#x27;s board in August 2025 that refusing the government&\#x27;s demand would bring &quot;unpredictable consequences,&quot; and days later the company surrendered a 10% equity stake—now worth about $11 billion—for which the government paid nothing.

telegram · zaihuapd · Nov 25, 13:25

**「背景」** 美国政府此前已宣布持有英特尔约10%的股份，且未支付对价，此举是特朗普政府对多家企业入股的更广泛做法的一部分，相关股权组合价值数十亿美元，分属商务部、国防部及能源部 \[tool-1-1\]。

**「Impact」** The alleged coercion sets a precedent affecting major semiconductor companies and other firms receiving federal support, since government funding could now be tied to equity demands backed by pressure rather than negotiation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/07/13/business/economy/trump-equity-stakes-ai.html">Trump Administration Is Snapping Up Stakes in Private Companies.</a></li>

</ul>
</details>

**Tags**: `#Intel`, `#US government equity stake`, `#semiconductors`, `#industrial policy`, `#corporate governance`

---

<a id="item-finance-news-2"></a>
### [美国拟对中国、欧盟等 14 个贸易伙伴加征第 301 条新关税](https://www.cnbc.com/2026/11/25/us-tariffs-trump-section-301.html) ⭐️ 8.0/10

美国政府拟依据 1974 年《贸易法》第 301 条，对中国、欧盟、日本、印度等 14 个贸易伙伴加征按国别设定的新关税，理由是补贴导致的结构性产能过剩；对华关税将在 2018 年已征收的 25% 之上再加 20%，若中国不遵守 2025 年 10 月釜山贸易休战协议，可能升至 40%。目前该措施属拟议而非已实施。

telegram · zaihuapd · Nov 25, 13:59

**「背景」** 第 301 条授权美国对被认为不公平损害美国产业的外国贸易行为单边加征关税，2018 年对华 25% 关税即依据该条款征收。根据报道，除中国外，新关税不会与现有关税叠加，也不会超过各伙伴在对等贸易框架协议中公布的税率。

**Tags**: `#tariffs`, `#US trade policy`, `#Section 301`, `#US-China trade`, `#global trade`

---