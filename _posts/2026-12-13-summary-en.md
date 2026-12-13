---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 23 items, 6 important content pieces were selected

---

**Technology News**
1. [OpenAI releases Lean-checked preprint reportedly proving abc conjecture](#item-tech-news-1) ⭐️ 9.0/10
2. [MediaTek AP driver flaws enable WPA2/WPA3 bypass, key recovery, pre-auth DoS](#item-tech-news-2) ⭐️ 8.0/10
3. [I found re-used images in Alzheimer&\#x27;s papers](#item-tech-news-3) ⭐️ 7.0/10
4. [HN debate over AI formal proof of extended Riemann hypothesis claims](#item-tech-news-4) ⭐️ 7.0/10
5. [Home Assistant ships critical security update 2026.12.2 for orjson flaws](#item-tech-news-5) ⭐️ 7.0/10

**Technology Blog**
1. [Software Bugs Are Socially Constructed](#item-tech-blog-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI releases Lean-checked preprint reportedly proving abc conjecture](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

An OpenAI preprint, released December 11, 2026 and discussed on Hacker News, reportedly proves the abc conjecture via a Lean-checked formalization, with the full Lean proof totaling roughly 100,000 lines of code excluding mathlib — about 27k lines for the ABC result and 70k lines in a Transcendence component. Commenters state the same release also covers the Extended, classical, and Generalized Riemann Hypotheses and Schanuel&\#x27;s conjecture. These claims come from the preprint repository and Hacker News discussion and have not been independently verified here; acceptance by the mathematical community is not established in the supplied material.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**「Background」** The abc conjecture, formulated by David Masser and Kenneth Oesterlé in 1985, is a central open problem in number theory concerning the relationship between addition and multiplication of coprime integers; its most famous prior attempted proof, Shinichi Mochizuki&\#x27;s 2012 inter-universal Teichmüller theory, remained disputed for over a decade. Lean is a proof assistant in which mathematical arguments are checked line-by-line by software, with mathlib serving as its community-maintained standard library, so a result &\#x27;formalized in Lean&\#x27; means a machine-verified derivation rather than a conventionally peer-reviewed paper. The cited preprint appears in OpenAI&\#x27;s public math repository on GitHub as a December 11, 2026 manuscript with accompanying Lean formalizations, and the report that the full proof spans roughly 100,000 lines of Lean code excluding mathlib comes from the Hacker News discussion of that repository.

**「Community Discussion」** Commenter pelican0 highlighted that the release includes a proof of the Extended Riemann Hypothesis apparently independent of an earlier GRH proof by Levent Alpöge, yielding two distinct claimed RH proofs within roughly three weeks. bhouston questioned why Alpöge pre-announced results on December 7, 2026 \(reportedly obtained with Claude, per a note in the OpenAI repository\) but had not released them, speculating the delay invited competing labs to publish first.

<details><summary>References</summary>
<ul>
<li>OpenAI posts an abc conjecture proof — 12 new… | AI/TLDR</li>
<li>math/preprints/The-abc-conjecture-December-11-2026/paper.pdf at main · openai/math · GitHub</li>

</ul>
</details>

**Tags**: `#artificial-intelligence`, `#mathematics`, `#formal-verification`, `#lean`, `#number-theory`

---

<a id="item-tech-news-2"></a>
### [MediaTek AP driver flaws enable WPA2/WPA3 bypass, key recovery, pre-auth DoS](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

Security researcher Mohammed al-Ramadany disclosed on December 12, 2026 multiple vulnerabilities in MediaTek&\#x27;s mt\_wifi wireless AP driver, disclosed via the oss-security mailing list. Testing on a GL.iNet GL-MT6000 router showed the flaws allow an attacker to join WPA2 or WPA3 networks without knowing the password, recover WPA3 session keys \(SAE key recovery\), and trigger a router restart before authentication via a denial-of-service condition. According to the disclosure, none of the firmware versions the researcher examined contained fixes for these issues. Notably, the WPS-related authentication bypass reportedly works even when WPS is disabled in the router&\#x27;s configuration.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**「Background」** WPA2 and WPA3 are the Wi-Fi Alliance&\#x27;s security certifications that protect wireless networks from unauthorized access, with WPA3 replacing the older PSK handshake with SAE \(Simultaneous Authentication of Equals\), a key-exchange protocol designed to resist offline password guessing. The disclosed flaws target MediaTek&\#x27;s mt\_wifi access-point driver—the software in routers and access points using MediaTek chipsets that implements these handshakes—so a bug in the driver&\#x27;s handling of authentication can undermine the protections WPA2/WPA3 are supposed to provide. According to the disclosure posted to the oss-security mailing list and the researcher&\#x27;s write-up, the vulnerabilities were tested on a GL.iNet GL-MT6000 router, and MediaTek chipsets are widely used in consumer routers, including devices running OpenWRT \[tool-2-1\]\[tool-2-3\].

**「Who is affected」** MediaTek chipsets are widely deployed in consumer routers and access points, including devices supported by OpenWRT such as the GL.iNet GL-MT6000, so operators of affected hardware should treat Wi-Fi network access controls as unreliable until patched firmware is available. Users should check for vendor firmware updates and, in the meantime, consider isolating these access points from sensitive network segments, since the pre-authentication flaws mean simply disabling WPS or requiring a strong passphrase does not prevent exploitation.

**「Community reaction」** Commenters emphasized the breadth of exposure, with one noting MediaTek is effectively the standard supplier for access points and routers worldwide and is popular in the OpenWRT ecosystem. Others drew comparisons to a similar 2026 Broadcom Wi-Fi stack flaw that permitted unauthenticated remote code execution, and to a WPS authentication bypass from roughly 15 years ago that also worked on routers where WPS was disabled, with one commenter reporting they separately found SSH exposed to the internet by default on their own GL.inet MT-6000.

<details><summary>References</summary>
<ul>
<li>oss-security - MediaTek mt_wifi AP driver: WPA2/WPA3 authentication bypass, SAE key recovery, pre-auth DoS, and more - Openwall</li>
<li>blackorbird on X: &quot;Security Researcher Claims MediaTek Wi‑Fi Driver Vulnerabilities Enable ...</li>

</ul>
</details>

**Tags**: `#security`, `#wireless`, `#vulnerability-disclosure`, `#mediatek`, `#wpa3`

---

<a id="item-tech-news-3"></a>
### [I found re-used images in Alzheimer&\#x27;s papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

An individual researcher used GPU image-matching \(under $100\) to detect re-used figures across Alzheimer&\#x27;s papers, sparking debate on research fraud and automated journal screening.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**Tags**: `#research-integrity`, `#image-analysis`, `#machine-learning`, `#scientific-publishing`, `#alzheimers`

---

<a id="item-tech-news-4"></a>
### [HN debate over AI formal proof of extended Riemann hypothesis claims](https://math.mit.edu/~drew/erh/) ⭐️ 7.0/10

A Hacker News discussion \(371 points, 192 comments\) around an MIT-hosted page on the extended Riemann hypothesis turned into a debate about AI systems formally proving long-unproven mathematical theorems. Commenters discussed the value and readability of machine-generated proofs, the role of shared formal-verification libraries such as mathlib, and how verification procedures affect confidence in the results. The supplied evidence does not confirm the scope or verification status of any claimed proof work; one commenter also flagged what appeared to be five &\#x27;sorry&\#x27; markers in a proof summary, which in Lean typically indicate unproven steps rather than a complete proof.

hackernews · pelican0 · Dec 12, 22:48 · [Discussion](https://news.ycombinator.com/item?id=50870672)

**「Background」** The extended Riemann hypothesis generalizes the classical Riemann hypothesis—concerning the zeros of the Riemann zeta function—to the broader class of global L-functions, which are formally similar to the zeta function. As reported context, a claimed proof of the Riemann hypothesis was announced on November 20, 2026, with a verification log tracking independent builds and expert assessments, and third-party coverage states that the statement and proof were certified in Lean on November 21, with the Dirichlet L-function version of the generalized hypothesis also within verification scope.

**「Practical consequence」** For mathematicians and AI researchers, the practical consequence is that machine-generated proofs only carry weight if they pass Lean&\#x27;s kernel checks without &\#x27;sorry&\#x27; admission markers and build on Mathlib, the community-maintained Lean 4 library of formalized mathematics that defines the shared assumptions a proof can rely on. Readers encountering claims of AI-proved long-unproven theorems should verify that the formal artifact compiles cleanly and, ideally, has been checked across multiple verification kernels, since unverified or incomplete formalizations offer no guarantees even if the source is hosted on a reputable domain.

**「Community discussion」** Commenters disagreed about whether AI proofs carry the epistemic value of human ones: verandaguy argued that traditional proofs produced layered human understanding, while nomilk suggested machine-generated mathematics may follow the same path as &\#x27;vibe coding&\#x27; toward polished, readable output. On validity, Incipient questioned whether &\#x27;sorry&\#x27; markers in the summary undermine the proof, and icyfox reported that Anthropic&\#x27;s Riemann verification work followed a methodical Lean-based procedure whose confidence rises when proofs pass verification across multiple kernels.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Generalized_Riemann_hypothesis">Generalized Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://riemannhypothesisclaude.org/verification-log">Riemann Hypothesis Proof Verification Log (Claude, 2026)</a></li>
<li><a href="https://xenospectrum.com/en/riemann-hypothesis-lean-clay-prize/">AI-Assisted Riemann Hypothesis Proof Passes Lean Verification ...</a></li>
<li><a href="https://aiwiki.ai/wiki/mathlib">Mathlib | AI Wiki</a></li>
<li><a href="https://aitoolanalysis.com/why-lean-matters-ai-math/">Can You Trust An AI Math Proof ? Why Lean Matters ( 2026 )</a></li>

</ul>
</details>

**Tags**: `#formal-mathematics`, `#artificial-intelligence`, `#number-theory`, `#proof-assistants`, `#community-discussion`

---

<a id="item-tech-news-5"></a>
### [Home Assistant ships critical security update 2026.12.2 for orjson flaws](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 7.0/10

Home Assistant has issued version 2026.12.2 as a critical security update, responding to what Trail of Bits described in a December 10, 2026 blog post as unpatched critical vulnerabilities in the orjson JSON library. The release announcement links to the Trail of Bits research and to LWN&\#x27;s coverage \(article 1113166\) of the underlying bug. The update is available now, and the vendor is framing it as critical, so affected installations should upgrade to 2026.12.2 rather than waiting for a routine release.

hackernews · coryalthoff · Dec 12, 17:04 · [Discussion](https://news.ycombinator.com/item?id=50867211)

**「Background」** The update responds to critical, unpatched vulnerabilities in orjson, a widely used Python JSON library. Security firm Trail of Bits published its findings on December 10, 2026, and CVE identifiers including CVE-2026-120505 and CVE-2026-120506 were assigned for the flaws, which reportedly allow code execution in affected applications.

**「What users should do」** Users running Home Assistant should update to 2026.12.2 promptly, since the vulnerable orjson library is a dependency of the platform and the flaws remain unpatched upstream in orjson itself per the Trail of Bits report. Because the mitigation is a Home Assistant-side fix rather than an orjson release, installations that stay on older versions remain exposed until they upgrade.

**「Upgrade experiences vary」** One commenter \(wumms\) reported losing all device names after upgrading from 2026.9 in a Docker setup with an external config directory, suggesting readers verify their setup matches the documented name-migration scenarios before updating. Others were more positive: calpaterson praised Home Assistant&\#x27;s one-click upgrade process with automatic backups, and acidburnNSA upgraded while noting their instance was already reachable only over WireGuard.

<details><summary>References</summary>
<ul>
<li>Unpatched critical vulnerabilities in orjson - The Trail of Bits Blog</li>
<li>Unpatched critical orjson Python library flaws allow code execution</li>
<li>Unpatched orjson flaws expose Python apps to code execution and forged tokens | CSO Online</li>

</ul>
</details>

**Tags**: `#security`, `#home-assistant`, `#orjson`, `#vulnerability`, `#open-source`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Software Bugs Are Socially Constructed](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 7.0/10

rss · Sean Goedecke · Dec 13, 00:00

**「Background」** Engineers often treat bugs as brute facts about code, like speed or memory usage. Sean Goedecke argues the opposite in this essay: whether software &quot;has a bug&quot; is not a property of the program itself, but of its relationship with the humans who use and maintain it — a distinction that matters for triage and for setting realistic expectations.

**「Solution」** Goedecke builds the case through examples. He once spent days making an onboarding flow &quot;smarter&quot; by hiding settings users couldn&\#x27;t interact with; users filed bug reports about the &quot;missing&quot; settings, and the team reverted the change — they &quot;fixed&quot; a &quot;bug&quot; that was actually a carefully built feature. Similarly, a missing feature is a bug from the user&\#x27;s perspective, so all software starts out buggy. Even &quot;obvious&quot; bugs like crashes don&\#x27;t defeat the thesis: socially constructed ideas have obvious ends of the spectrum, and such cases are obvious because everyone agrees they&\#x27;re bugs — it&\#x27;s still humans deciding. Which humans get to define bugs depends on project scale, and getting this wrong makes software &quot;buggier forever&quot;: in small projects, the developer decides \(the gap between intent and behavior is the bug\); in bigger projects, users decide, so &quot;it&\#x27;s not a bug, it&\#x27;s a feature&quot; leaves users thinking the dev just won&\#x27;t fix it; in large companies, owners decide — a Giant Enterprise Contract&\#x27;s complaint outranks free users&\#x27; preferences, sometimes for good reasons like legal requirements. From this he concludes that bug-free code is a conceptual error, akin to drawing a circle with four corners: it would require developers, bosses, and users to perfectly align on what the program ought to be, which is a fact about human agreement, not the program. He notes AI agents already avoid whole error classes \(he&\#x27;s never seen one make an off-by-one error\), but concedes his evidence here rests on assertion, and the argument overall is conceptual rather than backed by measured studies.

**「Takeaway」** Bugs can be minimized — especially the obvious end of the spectrum — but never eliminated, no matter how skilled the engineers or how capable the AI. Accepting that bugs are a social judgment is, per the author, the way to stop beating yourself up over them and keep expectations reasonable about AI-generated software.

**Tags**: `#software-engineering-philosophy`, `#bug-triage`, `#product-thinking`, `#developer-experience`, `#technical-essays`

---