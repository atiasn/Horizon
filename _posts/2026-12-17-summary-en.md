---
layout: default
title: "Horizon Summary: 2026-12-17 (EN)"
date: 2026-12-17
lang: en
---

> From 40 items, 12 important content pieces were selected

---

**Technology News**
1. [New local privilege escalation affects Linux kernels since v4.20](#item-tech-news-1) ⭐️ 9.0/10
2. [iOS Camera Permission Bypass CVE-2026-86990 Patched Across Apple Platforms](#item-tech-news-2) ⭐️ 8.0/10
3. [Google Announces Gemini Titanium, a Frontier AI Model for Cyber Defense](#item-tech-news-3) ⭐️ 8.0/10
4. [Four states sue Anthropic, OpenAI, Meta, and Chinese AI firms over safety oversight](#item-tech-news-4) ⭐️ 8.0/10
5. [Oracle fixes 24-year-old unauthenticated RCE bug Oracle24Shell \(CVE-2026-127507\)](#item-tech-news-5) ⭐️ 8.0/10
6. [Two Jilin University teams report record 270 K superconducting transitions in Nature](#item-tech-news-6) ⭐️ 8.0/10
7. [Canada&\#x27;s Bill C-22 Sparks Privacy Concerns and Windscribe Exit](#item-tech-news-7) ⭐️ 7.0/10
8. [Hacker News post signals the apparent end of Anna&\#x27;s Archive](#item-tech-news-8) ⭐️ 7.0/10
9. [Google releases Gemini Live 1 and Duplex 1 realtime voice models](#item-tech-news-9) ⭐️ 7.0/10
10. [Redis confirms breach: 8.4 MB of backups taken from 26 customer databases](#item-tech-news-10) ⭐️ 7.0/10
11. [AI undermines decades of research on effective problem solving](#item-tech-news-11) ⭐️ 7.0/10
12. [Micron to make LPDDR5X modem memory for Apple in the US from 2028](#item-tech-news-12) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [New local privilege escalation affects Linux kernels since v4.20](https://seclists.org/oss-sec/2026/q4/1214) ⭐️ 9.0/10

A new local privilege escalation exploit affecting virtually every Linux kernel since v4.20 was disclosed on the oss-security mailing list with a working proof-of-concept that runs out of the box. At disclosure time there was no general kernel release fixing the bug, though Fedora had already shipped a patch: on Fedora 44, upgrading to kernel-7.3.9-200 makes the exploit script stop working. Android is reportedly not affected, and there is no information yet about BSD systems.

hackernews · MarcScott · Dec 17, 00:04 · [Discussion](https://news.ycombinator.com/item?id=50928210)

**「Background」** The vulnerability, tracked as CVE-2026-145930 and dubbed &quot;Dirty Wrap,&quot; resides in kTLS, the Linux kernel module that offloads TLS encryption into the kernel; the researcher&\#x27;s writeup explains that the bug allows any local user to rewrite the cached contents of files they can only read, which is what makes the jump to root possible. The flaw was disclosed on the oss-security mailing list with a working proof-of-concept, and at disclosure time no general kernel release was available yet, though Fedora 44 users were already able to neutralize the exploit by upgrading to kernel-7.3.9-200.

**「What administrators should do now」** Any local user on an affected, unpatched system can gain root, so administrators should check whether their distribution has shipped a fixed kernel and prioritize upgrading multi-user machines. Fedora users on Fedora 44 can upgrade to kernel-7.3.9-200, which reportedly stops the proof-of-concent exploit, while Debian&\#x27;s tracker shows the fix in unstable and in a trixie security update but bookworm packages were still marked vulnerable as of publication — so patch availability varies by distribution and branch.

**「Debate over network stack memory safety」** Commenters argued the exploit highlights risky design in the Linux network stack, with one asking why modules like TLS can change write permissions on read-only page cache at all, and another describing the stack&\#x27;s use of virtual memory internals as &quot;juggling knives&quot; despite its speed. Others noted the credit timeline in the disclosure seemed odd but agreed it is a serious local privilege escalation, and pointed to a technical writeup at agus.red/DirtyWrap.

<details><summary>References</summary>
<ul>
<li><a href="https://seclists.org/oss-sec/2026/q4/1214">oss -sec: CVE-2026-145930 &quot; Dirty Wrap &quot;: Linux privilege escalation ...</a></li>
<li><a href="https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html">New Linux &#x27; Dirty Wrap &#x27; Exploit Lets Unprivileged Users Gain Root ...</a></li>
<li><a href="https://agus.red/DirtyWrap">Dirty Wrap : any user becomes root through kTLS</a></li>
<li><a href="https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html">New Linux &#x27; Dirty Wrap &#x27; Exploit Lets Unprivileged Users Gain Root...</a></li>

</ul>
</details>

**Tags**: `#linux-kernel`, `#privilege-escalation`, `#vulnerability`, `#exploit`, `#systems-security`

---

<a id="item-tech-news-2"></a>
### [iOS Camera Permission Bypass CVE-2026-86990 Patched Across Apple Platforms](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

A published writeup of CVE-2026-86990 describes a bypass of iOS camera permissions in which an app could continue accessing the camera even after the user tapped &quot;Don&\#x27;t Allow&quot; on the permission prompt. According to the writeup, Apple fixed the flaw on 26 October 2026 in iOS and iPadOS 27.2, 26.7.2, and 18.7.11, macOS 27.2 and 26.7.2, and visionOS 27.2, with patches covering both current and older system branches. The available material describes the bypass and the fix but does not detail the underlying mechanism, and users on unpatched versions remain exposed until they install one of these updates.

hackernews · MrFinch · Dec 16, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50924548)

**「Background」** On iOS, apps must request user permission before accessing the camera, and the system shows a green dot indicator in the status bar whenever the camera is in use, so users expect that tapping &quot;Don&\#x27;t Allow&quot; fully blocks access. CVE-2026-86990 broke that expectation: apps could invoke the camera despite a denied permission, meaning the permission prompt and the indicator were not reliably enforced. Apple fixed the issue on 26 October 2026 in iOS and iPadOS 27.2, 26.7.2 and 18.7.11, macOS 27.2 and 26.7.2, and visionOS 27.2.

**「What users should do」** Users on affected devices should update promptly: Apple fixed CVE-2026-86990 on October 26, 2026 in iOS and iPadOS 27.2, 26.7.2 and 18.7.11, macOS 27.2 and 26.7.2, and visionOS 27.2, so devices on older versions remain exposed to apps capturing camera data despite a denied permission. Until updating, users should treat camera permission prompts on unpatched devices as not fully reliable and avoid granting camera access to untrusted apps.

**「Community discussion」** Commenters focused on how the camera indicator works: one self-identified former Apple FaceTime team member claimed the green-dot privilege was effectively controlled by whichever app was using the camera, while another, citing Apple&\#x27;s Secure Exclaves documentation, expressed surprise that the indicator is apparently not hardware-enforced outside the newest devices such as the iPhone 18 and &quot;Duo&quot; — both are individual accounts rather than verified facts. Others reported unrelated-seeming permission anomalies, including apps that appeared to infer location without access and an Amazon app opening despite a &quot;Don&\#x27;t Allow&quot; tap, but these remain unverified anecdotes.

<details><summary>References</summary>
<ul>
<li><a href="https://support.apple.com/en-us/149230">About the security content of iOS 27.2 and iPadOS 27.2</a></li>
<li><a href="https://support.apple.com/en-us/149526">About the security content of visionOS 27.2 - Apple Support</a></li>
<li><a href="https://tech.yahoo.com/cybersecurity/articles/apple-patches-329-security-flaws-170852486.html">Apple Patches 329 Security Flaws Across All Major Platforms ...</a></li>

</ul>
</details>

**Tags**: `#iOS`, `#security-vulnerability`, `#CVE`, `#privacy`, `#camera-permissions`

---

<a id="item-tech-news-3"></a>
### [Google Announces Gemini Titanium, a Frontier AI Model for Cyber Defense](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 8.0/10

Google has announced Gemini Titanium, a frontier AI model aimed at cyber defense, described on the company&\#x27;s blog as part of its frontier cyber defense efforts. The announcement is a marketing page without published technical details such as benchmarks, architecture, or capability claims, so the model&\#x27;s real-world strength cannot be independently verified from the available source. Community reaction on Hacker News \(654 points, 307 comments\) focused less on the announcement itself and more on the policy choices implied: restricted, vetted access, the treatment of reverse engineering as dangerous, and whether smaller organizations benefit at all.

hackernews · acossta · Dec 16, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50921547)

**「Background」** Gemini Titanium is the newest entry in Google&\#x27;s Gemini model family, arriving shortly after other recent Gemini-line announcements such as Nano Banana 3 and Lyria 4, but it is the first positioned specifically as a frontier cybersecurity model for vulnerability discovery, patching, and red teaming. Unlike broadly available models, CNBC reports that Google will restrict access to a small group of partners and deliver Titanium&\#x27;s capabilities to customers through the cybersecurity firm it acquired, which explains why commenters are discussing vetted, gated access rather than general availability.

**「Access restricted to vetted organizations, leaving smaller teams outside」** Gemini Titanium is not generally available: Google distributes it only through the Fairwind Beacon tier, which requires additional vetting and the strongest security controls, and so far it serves approved cybersecurity partners and critical-infrastructure customers. Smaller organizations and independent developers that cannot pass this vetting therefore have no path to the model and may need to rely on more widely accessible general-purpose models for their security work instead — a gap commenters flagged as an open question for startups deciding how seriously to invest in these tools.

**「Commenters question dual-use restrictions and gated access」** Commenter r1ch argued it is &\#x27;very odd&\#x27; that the model reportedly treats reverse engineering as more dangerous than penetration testing, since rapidly decoding malicious scripts is a core defender task where models excel, and hoped the wording means something narrower like &\#x27;adaptive exploit development&\#x27;. Others, including quibono and hn\_submit, worried that vetted-access gating and blocks on security-adjacent use cases will leave non-enterprise developers and smaller startups without practical access, though fabitosh noted that he has not seen actual day-to-day usage of such models from smaller teams in the first place.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html">Google unveils Gemini Titanium cybersecurity AI model - CNBC</a></li>
<li><a href="https://9to5google.com/2026/12/16/gemini-titanium/">Gemini Titanium is Google’s new frontier cybersecurity model</a></li>
<li><a href="https://www.unite.ai/google-restricts-gemini-titanium-access-to-vetted-cyber-defenders/">Google Restricts Gemini Titanium Access to Vetted Cyber Defenders</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>

</ul>
</details>

**Tags**: `#google-gemini`, `#ai-cybersecurity`, `#dual-use-ai`, `#model-access-gating`, `#security-defense`

---

<a id="item-tech-news-4"></a>
### [Four states sue Anthropic, OpenAI, Meta, and Chinese AI firms over safety oversight](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 8.0/10

Attorneys general from Rhode Island, Kentucky, New Mexico, and New Hampshire sued Anthropic, OpenAI, Meta, Alphabet, SpaceX, and the Chinese AI companies Alibaba, DeepSeek, Moonshot AI, and Zhipu on Wednesday in the US District Court for the District of Rhode Island, alleging the companies are racing to develop more advanced models without adequately addressing existing safety problems. The suit asks the court to mandate independent safety oversight, establish that the companies are liable for harms caused by their models, and protect whistleblowers, and it seeks a preliminary injunction barring US companies from training or releasing frontier models until they demonstrate their systems are sufficiently safe. The attorneys general argue that AI companies should not act as their own safety inspectors and that competitive pressure cannot justify endangering public safety. The report describes only the initial filing, with no court ruling or defendant response included, so the requested oversight, injunction, and liability findings remain pending claims rather than outcomes.

telegram · zaihuapd · Dec 16, 15:33

**「Background」** State attorneys general have historically used litigation to regulate technology companies when federal AI legislation is absent, and this suit extends that approach from issues like child safety and privacy to frontier model development itself. The complaint, filed in Rhode Island federal court by the attorneys general of Kentucky, New Hampshire, New Mexico, and Rhode Island, frames advanced AI as potentially &quot;ultrahazardous&quot;—with some of the states comparing its risks to nuclear weapons—and targets both US firms \(OpenAI, Anthropic, Alphabet&\#x27;s Google, Meta, SpaceX\) and Chinese rivals including Alibaba and DeepSeek. Because the plaintiffs are seeking a preliminary injunction on frontier model training rather than damages after harm, the case tests whether courts can impose pre-release safety obligations on AI companies in the absence of dedicated federal law.

**「Potential training halt and court-appointed oversight」** If the court grants the requested preliminary injunction, OpenAI, Anthropic, Meta, Alphabet, and SpaceX could be barred from training or releasing new frontier models until they demonstrate their systems are safe, and the defendants could face court-appointed safety monitors along with mandatory incident disclosures. Companies named as defendants should treat the litigation as a direct compatibility and compliance risk for planned frontier model releases, since the suit also seeks to establish liability for model harms and whistleblower protections.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html">Anthropic , OpenAI , Meta , SpaceX sued over safety concerns</a></li>
<li><a href="https://www.theguardian.com/us-news/2026/dec/16/states-lawsuit-ai-child-safety">Four states sue US and Chinese AI giants in demand for safety ...</a></li>
<li><a href="https://www.bbc.com/news/articles/c3pw4glkp202o">US states sue OpenAI , Anthropic and Google to stop &#x27;ultrahazardous...</a></li>
<li><a href="https://www.zerohedge.com/ai/states-sue-halt-frontier-ai-saying-unreleased-models-have-already-slipped-their-leashes">States Sue To Halt Frontier AI , Saying Unreleased Models Have...</a></li>
<li><a href="https://www.axios.com/2026/12/16/state-lawsuit-openai-anthropic-ai">States sue OpenAI, Anthropic, other top companies to halt frontier AI</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#AI regulation`, `#litigation`, `#frontier models`, `#tech policy`

---

<a id="item-tech-news-5"></a>
### [Oracle fixes 24-year-old unauthenticated RCE bug Oracle24Shell \(CVE-2026-127507\)](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle&\#x27;s December Critical Patch Update fixes CVE-2026-127507, a pre-authentication remote code execution flaw in the XML DB component of Oracle Database that is reportedly present for about 24 years and has been dubbed Oracle24Shell, with a CVSS score of 9.8. The bug is an integer underflow that causes an out-of-bounds write when parsing HTTP authentication headers, and it can be triggered over the network through the default 1521 database listener without leaving normal failed-login audit records. Affected releases span 19.3–19.32, 21.3–21.24, and 23.4.0–23.26.3, including the Free edition; the report advises moving 19c to 19.33 or later, 23ai to 23.26.4 or later, applying the December patch on 21c, and tightening access to port 1521. No confirmed in-the-wild exploitation has been reported so far, but technical analysis and third-party exploit code have already surfaced, and unsupported legacy versions such as 9.2 and 10.2 share the same underlying defect with no fix available.

telegram · zaihuapd · Dec 16, 16:25

**「Background」** Oracle Database&\#x27;s XML DB component provides HTTP/HTTPS access to database services and is part of the default configuration, which is what lets an unauthenticated attacker with network access reach the vulnerable code path, as Tenable&\#x27;s CVE entry and Xint&\#x27;s research note both describe. Oracle ships database fixes through its quarterly Critical Patch Update \(CPU\) program, and the December 2026 CPU is the release that carried the patch for CVE-2026-127507. Independent researcher Xint published the technical analysis of the flaw, and a public proof-of-concept targeting Oracle Database Free 23.26.3, tied to a 16-bit length underflow in the Authorization parser \(qmhParseAuth\) that produces a single-byte out-of-bounds write, has appeared on GitHub.

**「Impact」** Any unauthenticated attacker with network reachability to an unpatched Oracle Database 19c, 21c, or 23ai instance can execute system commands through the TCP 1521 listener or the XML DB HTTP interface without generating the login-failure audit records that would normally flag intrusion attempts, so existing audit logs cannot be relied on to detect compromise. Database administrators should apply the December 2026 Critical Patch Update immediately \(upgrade to 19.33 or later, 23.26.4 or later, or the December patch on 21c\), tighten access controls on port 1521, and note that unsupported releases such as 9.2 and 10.2 share the same underlying defect but will receive no fix, leaving upgrade or strict network restriction as the only options. Although EPSS is currently below 1% and the CVE is not yet listed in CISA&\#x27;s KEV catalog, six exploits are already catalogued, and for environments that cannot patch right away, WAF rules covering the HTTP route have been tested and documented as an interim virtual-patching measure.

<details><summary>References</summary>
<ul>
<li><a href="https://xint.io/blog/oracle24shell-remote-code-execution">Oracle 24 Shell : A 24-Year-Old Pre - Authentication RCE in Oracle...</a></li>
<li><a href="https://github.com/dinosn/CVE-2026-127507">GitHub - dinosn/ CVE - 2026 - 127507 : CVE - 2026 - 127507 Oracle 24 Shell ...</a></li>
<li><a href="https://www.tenable.com/cve/CVE-2026-127507">CVE - 2026 - 127507 | Tenable</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-127507">CVE-2026-127507 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://www.tenable.com/blog/oracle24shell-cve-2026-127507-frequently-asked-questions-about-remote-code-execution">Oracle24Shell (CVE-2026-127507): Oracle DB FAQ | Tenable®</a></li>
<li><a href="https://www.lupovis.io/blog/oracle24shell-cve-2026-127507-what-we-know-virtual-patch">Lupovis - Blog | Oracle24Shell (CVE-2026-127507): what we ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#Oracle Database`, `#remote code execution`, `#vulnerability disclosure`, `#patching`

---

<a id="item-tech-news-6"></a>
### [Two Jilin University teams report record 270 K superconducting transitions in Nature](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

Two independent teams at Jilin University&\#x27;s School of Physics, led by Liu Guangtao and Huang Xiaoli, each observed superconducting transitions at 270 K or above in hydrogen-rich compounds under high pressure, surpassing the previous record, with both papers published in Nature simultaneously. Building on academician Ma Yanming&\#x27;s design concept and Liu Hanyu&\#x27;s theoretical predictions, Liu&\#x27;s team synthesized the clathrate hydride LaSc₂H₂₄ under high pressure and repeatedly observed transitions above 270 K across more than ten samples. Huang&\#x27;s team confirmed that a cubic La-Sc-H system also superconducts at 270 K or above under high pressure, and showed that substituting hydrogen with deuterium lowered the transition temperature by about 72 K, supporting the key role of hydrogen atomic vibrations. The transitions occur only under high-pressure laboratory conditions, and the report does not specify the required pressures, so the results remain far from practical application.

telegram · zaihuapd · Dec 17, 00:46

**「The theory behind the 270 K hydrides」** Hydrogen-rich superconductors of the La–Sc–H type work only at megabar-scale pressures, so any transition-temperature record set with them is a laboratory measurement rather than a practical material. The LaSc₂H₂₄ compound at the center of the new reports originated in theory: a study using the swarm-intelligence-based CALYPSO structure-prediction method combined with first-principles simulations identified a thermodynamically stable clathrate LaSc₂H₂₄ phase with unusual H₂₄ and H₃₀ cages, and calculated a transition temperature up to 316 K at about 167 GPa even after accounting for anharmonic effects. The source article states the experimental work was built on Ma Yanming&\#x27;s design concept and Liu Hanyu&\#x27;s theoretical prediction, meaning the newly observed 270 K-and-above transitions amount to an experimental confirmation of the predicted material rather than the discovery of an unexpected one.

**「Impact」** For researchers in high-pressure hydride superconductivity, the reported 270 K-and-above transitions in LaSc₂H₂₄ and cubic La-Sc-H raise the benchmark beyond pressurized lanthanum decahydride \(LaH₁₀\), the previously accepted record holder at roughly 250 K and 150 GPa. Huang Xiaoli&\#x27;s team&\#x27;s hydrogen-deuterium isotope substitution, which lowered the transition temperature by about 72 K, offers other laboratories a concrete replication test linking superconductivity to hydrogen vibrations, complementing the repeat observations across more than ten samples reported for LaSc₂H₂₄. The report does not state the pressures required for the new compounds, so any route to lower-pressure or ambient-pressure use remains unverified.

<details><summary>References</summary>
<ul>
<li><a href="https://icfs.jlu.edu.cn/info/1172/3237.htm">Predicted Hot Superconductivity in LaSc2H24 Under Pressure...</a></li>
<li><a href="https://www.researchgate.net/publication/381581860_Predicted_hot_superconductivity_in_LaSc2H24_under_pressure">(PDF) Predicted hot superconductivity in LaSc2H24 under pressure</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC11214075/">Predicted hot superconductivity in LaSc2H24 under pressure - PMC</a></li>
<li><a href="https://en.wikipedia.org/wiki/Room-temperature_superconductor">Room- temperature superconductor - Wikipedia</a></li>
<li><a href="https://www.researchgate.net/publication/339292992_A_perspective_on_conventional_high-temperature_superconductors_at_high_pressure_Methods_and_materials">(PDF) A perspective on conventional high - temperature ...</a></li>

</ul>
</details>

**Tags**: `#超导`, `#凝聚态物理`, `#富氢化合物`, `#高压物理`, `#材料科学`

---

<a id="item-tech-news-7"></a>
### [Canada&\#x27;s Bill C-22 Sparks Privacy Concerns and Windscribe Exit](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

According to a &\#x27;Tell HN&\#x27; post and the Canadian Civil Liberties Association, Canada&\#x27;s Bill C-22 would let the government order digital services — including messaging apps, smart home devices, and personal devices — to build surveillance capabilities without judicial authorization, potentially requiring retention of users&\#x27; locations, contacts, and app usage for up to six months, with obligations that can be imposed in secret. The post claims the bill has passed, though its exact provisions and passage status cannot be confirmed from the supplied evidence. In response, Canadian VPN provider Windscribe publicly announced it will not comply and is pulling out of Canada. The bill was reportedly opposed by all opposition parties in Canada&\#x27;s legislature.

hackernews · slopinthebag · Dec 16, 23:44

**「Background」** Bill C-22, titled the Lawful Access Act, 2026, was introduced as a government bill in Canada&\#x27;s House of Commons with first reading on March 12, 2026, and reached third reading in the House on June 18, 2026, with provisions covering warrants for tracking and transmission data. According to the Justice Centre for Constitutional Freedoms, the Senate accepted the government&\#x27;s revised version of the bill without a recorded vote on December 14, 2026, after the federal government rejected proposed privacy safeguards. The bill&\#x27;s critics, including the Canadian Civil Liberties Association, argue it allows surveillance obligations to be imposed on digital services without judicial authorization, a framing the government&\#x27;s own warrant-based text does not fully match, so the exact scope of the passed law remains unclear from the available evidence.

**「Impact」** If the bill&\#x27;s provisions are as described, service providers operating in Canada could face secret, judge-free mandates to build surveillance access into their products — a requirement commenters note creates security attack surfaces, citing the Salt Typhoon intrusions into US carriers via CALEA wiretap systems. Providers that refuse, like Windscribe, may withdraw from the Canadian market, and Charter of Rights challenges under Section 8 are anticipated by legal observers in the discussion.

**「Community Discussion」** Windscribe founder Yegor said in the thread that C-22 was tabled in March 2026 and moved through the House and Senate with little media or public attention, urging people to track legislation earlier. Other commenters raised constitutional concerns under Section 8 of the Charter and debated the technical risks of mandated access, while one user questioned how individuals&\#x27; own encrypted data would be affected.

<details><summary>References</summary>
<ul>
<li><a href="https://www.parl.ca/DocumentViewer/en/45-1/bill/C-22/first-reading">Government Bill (House of Commons) C-22 (45-1) - First ...</a></li>
<li><a href="https://www.parl.ca/DocumentViewer/en/45-1/bill/C-22/third-reading">Government Bill (House of Commons) C-22 (45-1) - Third ...</a></li>
<li><a href="https://www.jccf.ca/parliament-passes-sweeping-surveillance-bill-after-federal-government-rejects-key-privacy-safeguards/">Parliament passes sweeping surveillance bill after federal ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#surveillance`, `#legislation`, `#security`, `#canada`

---

<a id="item-tech-news-8"></a>
### [Hacker News post signals the apparent end of Anna&\#x27;s Archive](https://annas-archive.gl/) ⭐️ 7.0/10

A Hacker News post titled &\#x27;The end of Anna&\#x27;s Archive&\#x27; \(2,518 points, 616 comments\) points to the shadow-library aggregator&\#x27;s site and suggests the widely used service has ceased operating. The item is a bare link with an unverified headline, and no source content explains what happened, when, or why, so the exact circumstances remain unclear. Anna&\#x27;s Archive aggregated large book and paper collections including Sci-Hub, Z-Library, and Libgen content, and had encouraged users to preserve its data via torrents.

hackernews · jarboot · Dec 16, 18:58 · [Discussion](https://news.ycombinator.com/item?id=50924202)

**「Background」** Anna&\#x27;s Archive is an open-source search engine for shadow libraries launched by a pseudonymous operator shortly after law enforcement shut down Z-Library in 2022, aggregating sources such as Sci-Hub, Z-Library, and Libgen. In late December 2025, music companies including Spotify sued the site in US federal court, obtaining a court order that took down its .org domain, with the case unsealed in January 2026. The current report of the site&\#x27;s end follows that legal pressure; one report describes the shutdown as suspected enforcement action, though the exact circumstances remain unconfirmed.

**「Impact」** Researchers and general readers who relied on the aggregator lose a major access point, and preservation now depends on independently seeded copies of its torrented data. Commenters report that seeding participation was limited — one user who spent roughly 11,000 euro on a server with 18 22TB drives to mirror Sci-Hub, Z-Library, and Libgen collections notes copies still exist but that few others hosted the torrents — so anyone concerned with preservation may want to verify which mirrors and alternative sites remain reachable rather than assume the data is gone.

**「Community reaction」** Commenters framed the loss as significant for open access, with one citing David Graeber&\#x27;s argument that informal systems arise when official ones under-serve people. Others pointed to alternatives such as open-slum.org and WeLib — the latter described in a 2025 Anna&\#x27;s Archive blog post as a new entrant — while one critic said poor torrent categorization had discouraged him from seeding, and the server-hosting commenter confirmed his mirror remains intact.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna &#x27; s Archive - Wikipedia</a></li>
<li><a href="https://arstechnica.com/tech-policy/2026/01/annas-archive-said-spotify-scrape-didnt-cause-domain-suspension-it-was-wrong/">Spotify won court order against Anna ’ s Archive , taking down .org...</a></li>
<li><a href="https://cyberinsider.com/annas-archive-shuts-down-following-suspected-enforcement-action/">Anna ’ s Archive shuts down following suspected... | CyberInsider</a></li>

</ul>
</details>

**Tags**: `#shadow libraries`, `#open access`, `#digital preservation`, `#torrents`, `#copyright`

---

<a id="item-tech-news-9"></a>
### [Google releases Gemini Live 1 and Duplex 1 realtime voice models](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google released Gemini Live 1 \(gemini-live-1\) and Gemini Live Duplex 1 \(gemini-live-duplex-1\), two realtime duplex voice models now available in Google AI Studio and the Gemini API. Gemini Live 1 is positioned for upgrading production voice agents for global shipping, while Duplex 1 targets interactive use such as pressure-testing a pitch, debating an idea aloud, or sharing a screen for live feedback, with developer access over WebRTC and WebSocket through the Live Interactions API. Both models support async tool calling and Google Search grounding, and Google published developer docs, a model comparison guide, and pricing alongside the launch.

hackernews · acossta · Dec 16, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50925298)

**「Background」** Duplex realtime voice models handle spoken conversation in real time, responding while a user is still talking rather than waiting for a finished turn, which is the capability behind interactive voice agents. Google had previously offered live voice interaction through its Gemini models and AI Studio, but this release introduces dedicated, generally available models — gemini-live-1 for production voice agents and gemini-live-duplex-1 for interactive tasks like debating ideas or screen sharing — accessible over WebRTC and WebSocket via the Live Interactions API with async tool calling and Google Search grounding.

**「What this means for developers」** Developers building production voice agents can now ship on generally available models in AI Studio and the Gemini API, accessing gemini-live-duplex-1 over WebRTC and WebSocket via the Live Interactions API with async tool calling and Google Search grounding. One hands-on report of growing audio lag in AI Studio \(the transcript stayed ahead of the audio after a few minutes\) suggests builders should test latency in their own setups before relying on the duplex model for long sessions.

**「Community reaction」** Hands-on reports on Hacker News were mixed: one user found that in AI Studio the gemini-live-duplex-1 audio lagged a couple of sentences behind the on-screen transcript after a few minutes, which they hoped was a UI problem rather than a model issue, while another user tried gemini-live-1 and said it seems good. A separate user demonstrated that with a USB microphone and speakers at maximum volume, the model picked up its own audio output and got stuck talking to itself, recognizing the problem but unable to isolate its own voice.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1</a></li>
<li><a href="https://aistudio.google.com/docs/models/gemini-live-duplex-1">Gemini Live Duplex 1 - Gemini API | Google AI Studio</a></li>

</ul>
</details>

**Tags**: `#google-gemini`, `#voice-agents`, `#realtime-api`, `#AI-models`, `#speech`

---

<a id="item-tech-news-10"></a>
### [Redis confirms breach: 8.4 MB of backups taken from 26 customer databases](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis has confirmed a breach of its systems in which 8.4 MB of backups from 26 customer databases were exfiltrated, according to a disclosure the company posted to its official blog on December 16, 2026; the blog post&\#x27;s URL references Redis development systems as the locus of the incident. Redis itself confirmed the intrusion and its scope, but the available material does not describe how the intruder gained access, what the stolen backups contained, or what steps affected customers should take. Because Redis operates widely used managed database infrastructure, the disclosure most directly concerns platform teams and developers running customer data on the company&\#x27;s service.

hackernews · wondersky · Dec 16, 18:45 · [Discussion](https://news.ycombinator.com/item?id=50923985)

**「Background」** Redis is a widely used in-memory key-value store, and the affected databases were entry-level instances hosted in its Redis-managed storage, some of them purchased by customers through third-party services. The disclosure comes amid a related attack reported the same day: according to two security firms, attackers hijacked two Redis engineers&\#x27; GitHub accounts and used them to push secret-dumping workflows to nine of Redis&\#x27;s code repositories, indicating the intrusion reached the company&\#x27;s development systems as well as customer data.

**「Unresolved release-integrity check for Redis customers」** Teams that installed Redis Software or pulled Redis container images around the December 13–14, 2026 intrusion window face an unresolved supply-chain question: the attackers reportedly held stolen GitHub tokens and injected harmful workflows into Redis repositories, and while Redis reports no confirmed tampering with its packages or container images, its review of past releases is not yet finished. Operators should follow the customer guidance in Redis&\#x27;s incident blog and verify their installed versions before treating prior releases as fully vetted. The 26 customers whose database backups were copied should assume the roughly 8.4 MB of backup data is now in the attackers&\#x27; possession.

**「Community reaction」** Discussion focused on what the small theft implies for access-control design: one commenter argued that access tokens may need a new &quot;quantity&quot; dimension, capping how much data a key can pull alongside existing read/write and time-based scoping, since many workloads already know roughly how much data they will read, though he conceded this would be more complicated to implement. On the disclosure itself, one commenter held up Redis&\#x27;s clarity as the transparency standard other vendors — naming HashiCorp and its owner IBM — should meet, while others questioned the case for managed hosting after such an incident and one admitted he initially assumed the 8.4 MB figure was a typo.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50923985">Redis confirms breach : 8 . 4 MB of backups from 26 customer ...</a></li>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting...</a></li>
<li><a href="https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-redis-on-ubuntu">How To Install and Secure Redis on Ubuntu | DigitalOcean</a></li>
<li><a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Security Incident: Redis development systems | Redis</a></li>
<li><a href="https://vinish.dev/redis-security-incident-github-tokens-26-backups-apt-key">Redis Security Incident: Stolen GitHub Tokens, 26 Exposed ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#redis`, `#data-breach`, `#incident-response`, `#cloud`

---

<a id="item-tech-news-11"></a>
### [AI undermines decades of research on effective problem solving](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

A fast.ai essay arguing that AI use intersects with decades of problem-finding research sparks active debate over whether identifying the right problems remains an essential human role when working with AI.

hackernews · eigenBasis · Dec 16, 16:23 · [Discussion](https://news.ycombinator.com/item?id=50921804)

**Tags**: `#artificial-intelligence`, `#problem-solving`, `#cognitive-science`, `#developer-workflow`, `#analysis-essay`

---

<a id="item-tech-news-12"></a>
### [Micron to make LPDDR5X modem memory for Apple in the US from 2028](https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/) ⭐️ 7.0/10

Apple and Micron announced an expanded partnership under which Micron will manufacture LPDDR5X memory for Apple&\#x27;s cellular modems in the US on its 1α \(1-alpha\) DRAM process, with production expected to begin in 2028 and continue beyond 2030. The companies describe this as the first production of LPDDR5X in the United States and the most advanced low-power DRAM ever manufactured domestically. It is an announced plan rather than a shipped capability, and its scope is narrow: it covers memory for cellular modems only, not Apple&\#x27;s main processors or other chips.

hackernews · frizlab · Dec 16, 14:29 · [Discussion](https://news.ycombinator.com/item?id=50920167)

**「Background」** LPDDR5X is a low-power DRAM standard used in mobile devices, and Micron&\#x27;s 1α \(1-alpha\) is the DRAM process technology the companies name for the new output. The memory will be produced at Micron&\#x27;s fab in Manassas, Virginia, where Micron plans to invest more than $1 billion in additional capacity; Apple Magazine&\#x27;s coverage characterizes the overall agreement as committing $8.5 billion across the multiyear effort.

**「Impact」** If the 2028 timeline holds, Apple&\#x27;s cellular modems will gain a US-made source for their LPDDR5X memory, reducing reliance on overseas DRAM production for that specific component. Until production starts there is no change to shipping products, and the agreement leaves the rest of Apple&\#x27;s silicon supply, including its processors, manufactured outside the US.

**「Community discussion」** Commenters split between strategic support and skepticism about the framing: some argued that domestic chip and memory capacity is a national-security necessity that should have accelerated after COVID, while critics questioned Apple&\#x27;s PR, noting that the &\#x27;end-to-end silicon supply chain in America&\#x27; claim covers only modem chips, and asking why &\#x27;first US production of LPDDR5X&\#x27; would arrive only in 2028, by which point Apple may have moved on to LPDDR6.

<details><summary>References</summary>
<ul>
<li><a href="https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/">Micron and Apple expand partnership with American‑made memory</a></li>
<li><a href="https://investors.micron.com/news/press-release/2026/Micron-and-Apple-Expand-Partnership-with-American-made-Memory/default.aspx">Micron Technology, Inc. - Micron and Apple Expand Partnership ...</a></li>
<li><a href="https://applemagazine.com/apple-micron-memory-agreement-us/">Apple Micron Memory Agreement Commits $8.5 Billion to Future ...</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#supply-chain`, `#apple`, `#micron`, `#dram-manufacturing`

---