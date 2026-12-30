---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

> From 35 items, 9 important content pieces were selected

---

**Technology News**
1. [A 26-year-old glibc bug that gives you root without a password](#item-tech-news-1) ⭐️ 9.0/10
2. [Google Says Attacker Used Employee Credential to Steal Code Linked to Gemini AI Models](#item-tech-news-2) ⭐️ 9.0/10
3. [ConfusedTCP: remote Linux kernel memory corruption on default configurations](#item-tech-news-3) ⭐️ 8.0/10
4. [Anonymous GitHub release claims proof of GL\_n Langlands reciprocity](#item-tech-news-4) ⭐️ 8.0/10
5. [Why is everyone making the same game?](#item-tech-news-5) ⭐️ 7.0/10
6. [Telegram open-sources TinyASR: INT4 speech recognition models for 75 languages](#item-tech-news-6) ⭐️ 7.0/10

**Technology Blog**
1. [Cloud TPU Backend for vLLM-Omni Brings Diffusion Serving to TPU v7x](#item-tech-blog-1) ⭐️ 6.0/10

**Financial News**
1. [2027年国家补贴政策公布：住宅电梯更新、清洁机器人纳入支持范围](#item-finance-news-1) ⭐️ 7.0/10
2. [Nvidia&\#x27;s customers explore alternatives as Google TPU output is expected to match Nvidia by 2027](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [A 26-year-old glibc bug that gives you root without a password](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 9.0/10

A long-dormant \(26-year-old\) glibc local privilege escalation flaw lets unprivileged users gain root without a password, sparking deep technical discussion about unsafe string handling and AI-driven vulnerability discovery.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**Tags**: `#security`, `#glibc`, `#privilege-escalation`, `#linux`, `#vulnerability`

---

<a id="item-tech-news-2"></a>
### [Google Says Attacker Used Employee Credential to Steal Code Linked to Gemini AI Models](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 9.0/10

Google disclosed that an attacker used an employee credential to exfiltrate code related to versions of two AI models, reportedly Gemini-linked, from a testing environment over the Christmas period. The company said it has seen no indication that user data or its other models were accessed. The disclosure leaves some ambiguity about exactly what was taken — Google described copies of code from versions of two widely available models rather than confirmed model weights.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**「Background」** Google disclosed that between December 24 and 25, 2026, an attacker exploited a flaw involving an employee credential to break into a standalone cloud testing environment hosting Gemini models, obtaining copies of code from versions of two models identified as Gemini 4 Hydrogen and Gemini 4 Carbon. Google says it has seen no indication that user data or its other models were accessed, though community readers note the disclosure&\#x27;s wording leaves ambiguity about exactly what was taken—for example, whether the code was an inference engine rather than model weights.

**「Why it matters」** For organizations running similar development environments, the incident underscores that a single compromised employee credential can expose proprietary AI assets even at companies with extensive security processes. Teams handling sensitive model code or weights should review credential handling and access controls in testing and staging environments.

**「Community reaction」** Commenters debated the disclosure&\#x27;s wording: gabriela\_c found the blog hard to parse, noting the tension between &\#x27;code from versions of two widely available AI models&\#x27; and the statement that no other models were accessed, suggesting it may have been an inference engine. Others, including ljoshua, observed that Google&\#x27;s security track record is unusually strong, making the credential-based intrusion notable, while giwook asked why Google chose to publicize a breach with no apparent user impact when many companies conceal such incidents.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html">Google Confirms Hackers Stole Gemini 4 AI Model Code in ...</a></li>
<li><a href="https://9to5google.com/2026/12/29/google-intrusion-gemini-copied/">Google suffers ‘cyber intrusion’: Gemini Carbon code stolen</a></li>

</ul>
</details>

**Tags**: `#security`, `#Google`, `#AI`, `#Gemini`, `#data-breach`

---

<a id="item-tech-news-3"></a>
### [ConfusedTCP: remote Linux kernel memory corruption on default configurations](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

A disclosure on the oss-security mailing list on December 29 describes ConfusedTCP, a remote kernel memory corruption vulnerability in the Linux kernel that is reachable on default configurations. The disclosure includes a community-corrected iptables mitigation command for filtering the relevant ICMP destination-unreachable packets. Exact affected-version details remain partially unclear: commenters note the mailing list&\#x27;s &\#x27;Universal&\#x27; blast-radius claim is overbroad, with kernel 7.4 stated elsewhere in the disclosure not to be affected.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**「Background」** The flaw, disclosed on the oss-security mailing list, stems from the dual-stack design of IPv6 sockets, which on Linux by default accept IPv4 connections, a convenience OpenBSD deliberately removed years ago on the grounds that such cross-family handling adds unnecessary complexity and promotes poor patterns. According to the disclosure, servers supporting both IPv4 and IPv6 are vulnerable, the bug is remotely reachable in three ways \(one on any configuration, one on default configuration, and one in a special case\), and remote kernel memory corruption became possible in kernel v3.6 released on 2012-09-30. A reporter in the discussion noted that the mailing-list archive mangled the suggested iptables mitigation command because part of it resembled an e-mail address, and posted the corrected command.

**「Operators should apply mitigation or patch」** Administrators running Linux systems with default network configurations are directly exposed to a remotely triggerable kernel memory corruption until they patch or apply the disclosed iptables rule \(note that the command as rendered in the mailing list archive is mangled and must be copied from a corrected source\). Systems should be reviewed for the patched kernel versions once distribution updates land.

**「Dual-stack design debate」** Commenters debated whether IPv6 dual-stack sockets are an unnecessary attack surface, noting that OpenBSD preemptively removed IPv4-over-IPv6-socket support for such reasons. Others questioned post-patch disclosure practices — asking whether researchers reverse-engineer fixes from kernel releases — and one argued that codebases above a certain size may be inherently impossible to keep fully secure.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>

</ul>
</details>

**Tags**: `#linux`, `#kernel-security`, `#vulnerability-disclosure`, `#ipv6`, `#networking`

---

<a id="item-tech-news-4"></a>
### [Anonymous GitHub release claims proof of GL\_n Langlands reciprocity](https://github.com/constantterm/gln) ⭐️ 8.0/10

An anonymous GitHub repository \(constantterm/gln\) claims a proof of Langlands reciprocity for GL\_n over number fields, a result that would imply major open conjectures including cases of the Grand Riemann Hypothesis, modularity of elliptic curves, Fontaine-Mazur, and weight-monodromy. The work has been published without author attribution or expert verification, so the claim is provisional pending validation by number theorists. Community engagement has been intense, with roughly 207 comments on the Hacker News discussion.

hackernews · eab- · Dec 29, 11:58 · [Discussion](https://news.ycombinator.com/item?id=51102377)

**「Background」** The Langlands program is a set of conjectures, proposed by Robert Langlands, linking number theory, automorphic forms, and geometry; a reciprocity law for GL\_n over number fields would be its most important special case, with consequences for problems like modularity, Fontaine-Mazur, weight-monodromy, and the Grand Riemann Hypothesis \(tool-2-1\). The claimed result was posted anonymously on GitHub as roughly 18 million lines of Lean formal proof code, and community commenters speculate it comes from Harvard mathematician Lionel Alpoge or his collaborators, noting that the repository matches the line formatting of a previously redacted release attributed to him \(tool-2-2, tool-2-3\). Because the work is anonymous and unverified, its significance remains provisional pending expert validation.

**「Impact」** If verified, a commenter \(QuesnayJr\) argues the result would settle multiple entries from the ProofAtlas top 100 open math problems, including Langlands reciprocity&\#x27;s most important special case, modularity of elliptic curves over number fields, Fontaine-Mazur, Generalized Ramanujan, and weight-monodromy. Until mathematicians confirm the proof&\#x27;s correctness, none of these problems can be considered resolved.

**「Community Discussion」** Commenter xcodevn speculates, based on formatting clues such as matching 100-column line breaks, that the anonymous author is Harvard mathematician Louis Alpoge or his collaborators, connecting the repository to an earlier redacted release attributed to Alpoge. Another commenter \(mfn\) argues the episode suggests AI may be collapsing the traditional asymmetry between problem discovery and solution in mathematical research, though these remain unverified interpretations.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Langlands_program">Langlands program - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=51102377">Langlands reciprocity for GL _ n over number fields... | Hacker News</a></li>
<li><a href="https://www.youtube.com/watch?v=pGTt7OQWDnM">Grand Unifying Theory of Maths Solved!! The Langlands Claim ...</a></li>

</ul>
</details>

**Tags**: `#mathematics`, `#langlands-program`, `#number-theory`, `#research`, `#open-problems`

---

<a id="item-tech-news-5"></a>
### [Why is everyone making the same game?](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/) ⭐️ 7.0/10

A widely discussed essay arguing that AI coding tools, subscription quota incentives, and platform dynamics are pushing indie game developers toward making strikingly similar games.

hackernews · chungusman · Dec 29, 22:09 · [Discussion](https://news.ycombinator.com/item?id=51110905)

**Tags**: `#game development`, `#AI-assisted development`, `#indie games`, `#creator platforms`, `#community discussion`

---

<a id="item-tech-news-6"></a>
### [Telegram open-sources TinyASR: INT4 speech recognition models for 75 languages](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram has open-sourced TinyASR, a speech recognition library published on GitHub and Hugging Face containing INT4-quantized Zipformer models covering 75 languages, with each model sized at roughly 30–38 MiB. The models are free for anyone to use and can run on phones, desktops, and browsers via WebAssembly. Founder Pavel Durov claims TinyASR is the top-ranked model across all categories on Hugging Face and the best on-device speech-to-text model for 75 languages, but this is a founder&\#x27;s assertion rather than an independently verified result.

telegram · zaihuapd · Dec 29, 16:11

**「Background」** TinyASR builds on the Zipformer2 transducer architecture and packages it as INT4-quantized models of roughly 30–38 MiB each, small enough to run entirely on-device. A key precursor is that the same engine already ships inside Telegram&\#x27;s Android 13.4.x client for offline dictation and local voice-message transcription; a third-party extraction of that engine circulated before this standalone open-source release. The models are now published on GitHub and Hugging Face, making the previously in-app capability freely reusable.

**「Useful for lightweight on-device transcription」** Developers building lightweight transcription features can now integrate a compact multilingual ASR model into mobile, desktop, or browser-based apps without server-side inference, thanks to the small model size and WebAssembly support. The claimed Hugging Face ranking should be verified against actual benchmarks before choosing it over alternatives.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/tinyasr: Lightweight speech recognition ...</a></li>
<li><a href="https://github.com/aminghaseminia/telegram-offline-asr-tinyasr">GitHub - aminghaseminia/telegram-offline-asr-tinyasr ...</a></li>

</ul>
</details>

**Tags**: `#speech recognition`, `#open source`, `#on-device AI`, `#model quantization`, `#WebAssembly`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Cloud TPU Backend for vLLM-Omni Brings Diffusion Serving to TPU v7x](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 6.0/10

rss · vLLM Blog · Dec 30, 00:00

**「Background」** vLLM-Omni extends vLLM&\#x27;s serving stack to omni-modality models across text, image, video, and audio, but until now that capability had no TPU path. The authors \(Google and Inferact teams\) shipped vllm-omni-torchtpu 0.34.0 to bring image and video diffusion serving to Cloud TPU v7x \(Ironwood\), building on the vllm-torchtpu backend they launched in October 2026.

**「Solution」** The backend is an out-of-tree platform plugin that sits on top of vllm-torchtpu-core: vLLM-Omni&\#x27;s diffusion engine, workers, model runner, schedulers, and OpenAI-compatible API server run unmodified, with the plugin supplying the TPU-specific layer underneath \(attention, Pallas kernels, distributed setup\) and being auto-detected once installed. The first release validates four diffusion model families — FLUX, Qwen-Image, Wan, and LTX-2 — covering text-to-image, image editing, text-to-video, and image-to-video/VACE tasks. Performance comes from custom Pallas kernels \(Pallas flash attention as the default diffusion attention backend with PyTorch SDPA as fallback, plus a fused QK-norm and RoPE kernel for Wan\) and opt-in torch.compile for FLUX, Qwen-Image, and Wan via VLLM\_OMNI\_COMPILE, though LTX-2 compilation is still pending. Serving scales to 8 TPU v7x devices on a single host using four parallelism dimensions: tensor parallelism, CFG \(classifier-free guidance\) parallelism splitting conditional and unconditional passes, Ulysses sequence parallelism with attention-head exchange, and ring attention passing key/value blocks around a ring. A key operational caveat: TPU compiles per new resolution, frame count, or step count, so a warm-up request is needed before measuring latency. Installation requires Python 3.12 with matching versions of vllm-torchtpu and vllm-omni-torchtpu since both patch vLLM at runtime; a Docker image is also available. Correctness is checked by PR CI on TPU v7x plus nightly single- and multichip jobs, with outputs verified against diffusers reference results. Notably, the post contains no performance measurements; multi-host serving, TPU v6e recipes, FP8, caching techniques, and speech model support are on the roadmap.

**「Takeaway」** This release establishes the foundational TPU path for vLLM-Omni&\#x27;s diffusion serving — validated model coverage, Pallas kernels, and up-to-8-device parallelism — but as an early foundation it ships without performance data, so readers should treat it as a working baseline for TPU v7x diffusion deployment rather than a proven production alternative.

**Tags**: `#TPU`, `#vLLM`, `#diffusion-models`, `#inference-serving`, `#distributed-inference`

---

## Financial News

<a id="item-finance-news-1"></a>
### [2027年国家补贴政策公布：住宅电梯更新、清洁机器人纳入支持范围](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

国家发展改革委和财政部经国务院同意，正式印发2027年设备更新和消费品以旧换新补贴政策，总体延续2026年的支持内容，并将住宅电梯更新、家庭清洁机器人购置、新能源乘用车等纳入支持范围。

telegram · zaihuapd · Dec 29, 11:22

**「Background」** This is China&\#x27;s &quot;two new&quot; \(设备更新和消费品以旧换新\) subsidy program, which the NDRC and Finance Ministry have run since 2024 to subsidize equipment upgrades and trade-ins of consumer goods like cars and appliances; the 2027 notice, issued with State Council approval, largely carries over the 2026 support scope rather than launching a new policy direction.

**「影响」** 该政策直接惠及购买新能源乘用车、更换燃气壁挂炉、进行厨房卫生间改造或加装电梯的家庭，以及电梯、清洁机器人、新能源公交等设备制造行业。

<details><summary>References</summary>
<ul>
<li><a href="https://finance.eastmoney.com/a/202612293966910779.html">两 部 委 发 布 2027 ...</a></li>
<li><a href="https://www.gov.cn/lianbo/202612/content_7089936.htm">2027年“两新”政策发布 - 中国政府网</a></li>
<li><a href="https://www.ndrc.gov.cn/xwdt/tzgg/202612/t20261229_1410919.html">关于2027年实施大规模设备更新和消费品以旧换新政策的通知</a></li>

</ul>
</details>

**Tags**: `#fiscal policy`, `#consumer subsidies`, `#equipment renewal`, `#new energy vehicles`, `#China`

---

<a id="item-finance-news-2"></a>
### [Nvidia&\#x27;s customers explore alternatives as Google TPU output is expected to match Nvidia by 2027](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

Citing unnamed sources, Reuters reported on December 29 that Nvidia&\#x27;s customers are increasingly open to switching to Google and AMD chips, and Google expects its 2027 chip output to match Nvidia&\#x27;s. Meta has agreed to lease most of Google&\#x27;s 2027 TPU \(Google&\#x27;s in-house AI chip\) capacity from a Google–Blackstone joint venture; Nvidia says its chips remain sold out and forecasts 75% revenue growth next fiscal year.

telegram · zaihuapd · Dec 30, 02:09

**「Background」** A TPU \(tensor processing unit\) is Google&\#x27;s in-house AI chip, an alternative to Nvidia&\#x27;s GPUs, which have dominated commercial AI computing. Meta&\#x27;s planned TPU rental from a Google joint venture fits a broader trend of big tech firms building or buying non-Nvidia chips to reduce dependence on a single supplier. The Nvidia scrutiny mentioned in the report follows last month&\#x27;s brief resignation and reinstatement of CEO Jensen Huang, which kept the company and its board under US lawmakers&\#x27; attention.

**「Impact」** Big tech AI buyers like Meta and Microsoft gain bargaining power by using or developing alternative chips, while investors face uncertainty over whether Nvidia&\#x27;s grip on the AI chip market will hold.

<details><summary>References</summary>
<ul>
<li><a href="https://rackshore.com/blog/meta-google-tpu-deals/">Meta Is Renting Google TPUs : What It Means | RackShore</a></li>
<li><a href="https://apnews.com/article/nvidia-board-jensen-huang-reinstated-trump-7b0af450cb10c489ae00c51ae14af58a">Nvidia board joins Jensen Huang under scrutiny after ...</a></li>

</ul>
</details>

**Tags**: `#英伟达`, `#谷歌TPU`, `#AI芯片竞争`, `#Meta`, `#半导体行业`

---