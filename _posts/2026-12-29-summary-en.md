---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 34 items, 11 important content pieces were selected

---

**Technology News**
1. [Major breach of Ansible&\#x27;s official registry](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7 ships large bug-fix batch, drops SSH-layer compression](#item-tech-news-2) ⭐️ 8.0/10
3. [CCC Talk Details Starlink User Terminal Hack; SpaceX Patched Same Day](#item-tech-news-3) ⭐️ 8.0/10
4. [China&\#x27;s First AI Law Draft Submitted for First NPC Review](#item-tech-news-4) ⭐️ 8.0/10
5. [Removing a fraud prevention test from Claude](#item-tech-news-5) ⭐️ 7.0/10
6. [The recovery of the Morris Worm&\#x27;s original source code, after 38 years](#item-tech-news-6) ⭐️ 7.0/10
7. [Linux man-pages project halts maintenance citing lack of funding](#item-tech-news-7) ⭐️ 7.0/10
8. [Trojan Targeting Windows AI Dev Environments Steals Credentials and Hijacks Compute](#item-tech-news-8) ⭐️ 7.0/10
9. [Critical Cacti Flaw Enables Unauthenticated Admin Creation Under Certain nginx Configs](#item-tech-news-9) ⭐️ 7.0/10

**Technology Blog**
1. [Day-0 MAGI-2 on vLLM-Omni: Sharding, Quantization and Sparse Attention for a 482B MoE Video Model](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0: Faster, More Reliable RL Training with vLLM](#item-tech-blog-2) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Major breach of Ansible&\#x27;s official registry](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible Galaxy&\#x27;s official registry was reportedly compromised, prompting users who downloaded collections since December 7 to verify the integrity of their installed roles and collections.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**Tags**: `#security`, `#supply-chain`, `#ansible`, `#open-source`, `#devops`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 ships large bug-fix batch, drops SSH-layer compression](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 has been released with what the project itself calls an unprecedented number of bug fixes, some with security impact: more changes were committed in the roughly 2.5 months between 10.6 and 10.7 than in all of 2025. The release begins removing compression at the SSH transport layer, which has known cryptographic risk from attacks exploiting compression before encryption. It also constitutes the project&\#x27;s initial response to growing uncertainty about classical cryptography, specifically Finite Field cryptography and Elliptic Curve cryptography in 256-bit prime fields.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** OpenSSH is the ubiquitous implementation of the SSH protocol, and its releases change the default cryptography and transport behavior used by most servers and clients. Compression at the SSH protocol layer has been a default-supported feature despite known cryptographic concerns, and the project&\#x27;s release notes for 10.7 describe the release as its initial response to growing uncertainty about classical cryptography, especially Finite Field cryptography and Elliptic Curve cryptography in 256-bit prime fields. The developers also noted receiving a large number of recent security bug reports, many found by AI models or with AI assistance, which helps explain the unusually high volume of fixes between 10.6 and 10.7.

**「Why it matters」** Administrators should plan to upgrade and verify that their SSH clients and tooling do not depend on compression at the SSH layer, as it is being removed. The release also signals OpenSSH&\#x27;s intent to move away from finite-field and 256-bit prime-field elliptic-curve cryptography, so operators relying on those algorithms in policy configurations may need to adjust allowed key types and key-exchange settings.

**「Community reaction」** Commenters welcomed the compression removal, with OneManHorde arguing compression at the SSH layer always violated separation of concerns even before its cryptographic implications were known. Others raised practical follow-ups: yayachiken asked whether a move back toward ECDSA reopens nonce-reuse risks on systems with weak entropy during boot, and rao-v asked about minimal, modern builds of OpenSSH without legacy compatibility for small stacks.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>
<li><a href="https://lwn.net/Articles/1116736/">OpenSSH 10 . 7 released [LWN.net]</a></li>
<li><a href="https://www.phoronix.com/news/OpenSSH-10.7-Released">OpenSSH 10 . 7 Released , More Frequent Releases ... - Phoronix</a></li>

</ul>
</details>

**Tags**: `#openssh`, `#security`, `#cryptography`, `#post-quantum`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [CCC Talk Details Starlink User Terminal Hack; SpaceX Patched Same Day](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

A Chaos Communication Congress \(40c3\) talk titled &quot;A SpaceX Odyssey: Hacking the Starlink User Terminal&quot; presented security research demonstrating a compromise of the Starlink user terminal, with the recording available on media.ccc.de. According to the talk and community commentary, the researchers disclosed the vulnerability to SpaceX, which fixed the affected TFTP daemon on the same calendar day the report was submitted. Commenters also report SpaceX paid a $100,000 bounty and flew two of the researchers to Redmond to collaborate on hardening the rest of the stack with PAC, MDWE, and seccomp.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Background」** The Starlink user terminal is the consumer satellite dish and router hardware that connects homes and field deployments, including military and humanitarian users, to SpaceX&\#x27;s broadband constellation. Because these terminals are embedded Linux devices exposed on customer premises, they have become a recurring target for hardware and firmware security research presented at hacker conferences such as the Chaos Communication Congress, where researchers typically disclose findings to the vendor after developing working exploits.

**「Why It Matters」** The same-day patch turnaround and follow-up hardening collaboration are an unusually fast disclosure outcome, contrasting with common IoT and router vendors&\#x27; slow responses noted by commenters. The details come from the talk recording and commentary rather than a full written technical disclosure, so specific vulnerability mechanics should be treated as not yet fully published.

**「Community Reaction」** Commenters praised SpaceX&\#x27;s response speed, with george\_max noting the same-day patch, $100k bounty, and Redmond hardening work, while walrus01 pointed to the ~34:30 timestamp showing the fix landed the same calendar day. One commenter questioned why the researchers disclosed to SpaceX rather than sharing details with Ukrainian users of the system.

**Tags**: `#security`, `#hardware-hacking`, `#starlink`, `#embedded-systems`, `#vulnerability-disclosure`

---

<a id="item-tech-news-4"></a>
### [China&\#x27;s First AI Law Draft Submitted for First NPC Review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

On December 28, the draft Artificial Intelligence Law of the People&\#x27;s Republic of China — the country&\#x27;s first dedicated AI law — was submitted to the 26th session of the 14th NPC Standing Committee for its first review. The draft contains 6 chapters and 81 articles, covering AI development, governance, and international cooperation, while leaving regulatory room for sector-specific applications. It establishes a principle of balancing development and security, requires an AI coordination mechanism, and mandates a full-lifecycle safety risk prevention system along with tiered, category-based governance and a dynamically adaptive regulatory framework. Legal liability is specified for failures to fulfill safety obligations that lead to safety risks or serious consequences. As a first review of a draft, the text remains subject to amendment before any adoption.

telegram · zaihuapd · Dec 28, 08:18

**「背景」** 此前中国对人工智能的监管主要依靠分散的部门规章和规范性文件，例如针对生成式人工智能服务和算法推荐的管理规定，尚未有一部覆盖全行业的基础性法律。此次提请审议的草案若通过，将成为中国首部人工智能专门法律，把发展促进、全生命周期安全风险治理和分级分类监管以法律形式固定下来。

**「Why it matters」** AI developers and deployers operating in China should expect a statutory, lifecycle-based compliance regime with tiered obligations and defined legal liability for safety failures once the law is enacted; the draft&\#x27;s tiered classification approach means requirements will likely vary by risk level, so organizations building or deploying AI in China should track the bill&\#x27;s revisions through the legislative process.

**Tags**: `#AI regulation`, `#China policy`, `#AI governance`, `#legislation`, `#AI safety`

---

<a id="item-tech-news-5"></a>
### [Removing a fraud prevention test from Claude](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) ⭐️ 7.0/10

Anthropic removed a hidden device-data collection test from Claude Desktop following discovery by third parties, prompting criticism over incomplete transparency and unanswered user questions.

hackernews · matthieu\_bl · Dec 29, 01:18 · [Discussion](https://news.ycombinator.com/item?id=51097445)

**Tags**: `#privacy`, `#anthropic`, `#claude-desktop`, `#data-collection`, `#trust`

---

<a id="item-tech-news-6"></a>
### [The recovery of the Morris Worm&\#x27;s original source code, after 38 years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

A researcher recounts recovering the Morris Worm&\#x27;s original 1988 source code, a landmark artifact in computing security history, with the code now publicly archived.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**Tags**: `#security-history`, `#morris-worm`, `#malware-archaeology`, `#digital-preservation`, `#cybersecurity`

---

<a id="item-tech-news-7"></a>
### [Linux man-pages project halts maintenance citing lack of funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

The Linux man-pages project, which maintains the reference documentation for Linux kernel system calls and core C library interfaces, is no longer being maintained due to lack of funding. The announcement was made in a mailing list post carried by LWN, and it means the project&\#x27;s upstream pages will no longer receive routine updates, corrections, or new documentation. The project was led for many years by Michael Kerrisk from 2004 until he handed it over in 2021, and the current successor is also stepping away. This is an announced halt rather than the work resuming elsewhere under new sponsorship.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Background」** The Linux man-pages project is the canonical documentation for Linux system calls, C library interfaces, and related kernel features, and has long been maintained by volunteers. Michael Kerrisk maintained it from 2004 to 2021, a period commenters describe as highly productive, before handing it over to a successor whose role depended on funding that evidently never materialized.

**「Why it matters」** Developers who rely on man pages as the authoritative reference for Linux system call behavior now face documentation that will steadily drift from the kernel as interfaces change, with no guaranteed maintainer to fix errors or document new features. Organizations that depend on accurate API documentation may need to follow the mailing list thread for any transition plans or consider supporting revived maintenance efforts before gaps accumulate.

**「Community reaction」** Commenters called the halt a major loss, with one recalling Kerrisk&\#x27;s rigorous, expert review of contributed patches during his 2004–2021 tenure as evidence of the quality now at risk. A parallel debate emerged over whether AI can fill the gap: some argued documentation engineering was already the role hit hardest by AI layoffs, while others reported that LLM-generated documentation still required more human guidance to organize and audience-check than it saved.

**Tags**: `#linux`, `#documentation`, `#open-source-sustainability`, `#man-pages`, `#developer-tooling`

---

<a id="item-tech-news-8"></a>
### [Trojan Targeting Windows AI Dev Environments Steals Credentials and Hijacks Compute](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

China&\#x27;s National Computer Virus Emergency Response Center \(CVERC\) and other agencies reported discovering a Windows Trojan that targets artificial intelligence development environments. The malware disguises itself as a Windows system service, evades detection through delayed sleep and anti-debugging techniques, can run seven mining programs covering more than 30 cryptocurrencies using CPU and GPU resources, and steals saved login credentials from AI coding assistants including Claude Code and Cursor IDE, from messaging apps such as Telegram and Discord, and from 18 browsers. Authorities warn it could cause sensitive data leaks and financial losses.

telegram · zaihuapd · Dec 28, 06:00

**「Background」** This Trojan combines two familiar malware techniques: cryptojacking, where a victim&\#x27;s machine covertly mines cryptocurrency using its CPU and GPU, and credential theft from locally stored login data. What makes this campaign notable is its targeting of AI coding assistants such as Claude Code and Cursor IDE, whose stored credentials can give attackers access to paid AI services and development workflows, alongside the browsers and messengers that malware families have traditionally harvested.

**「What it means for developers」** Developers who store AI assistant login credentials in browsers or tools like Claude Code and Cursor IDE face a risk of account takeover, which could expose paid AI subscriptions and any sensitive code or data accessible through those accounts. Unexplained high CPU/GPU usage on Windows machines should be investigated, and credentials for AI services should be rotated if compromise is suspected.

**Tags**: `#security`, `#malware`, `#ai-development-tools`, `#supply-chain`, `#cryptojacking`

---

<a id="item-tech-news-9"></a>
### [Critical Cacti Flaw Enables Unauthenticated Admin Creation Under Certain nginx Configs](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

A critical unauthenticated privilege-escalation vulnerability in the Cacti network monitoring tool, tracked as GHSA-qpc4-4j9q-wc9g, lets attackers create a persistent administrator account without logging in when nginx passes requests to PHP-FPM without first checking whether the file exists. Versions 1.2.0 through 1.2.31 are affected, and the flaw carries a CVSS score of 9.8. There is no patched release yet, but a proof-of-concept exploit is already public. Researchers reproduced the attack in a lab environment and identified three nginx configurations that block it; there are no confirmed attacks in the wild and no CVE number has been assigned.

telegram · zaihuapd · Dec 28, 13:57

**「背景」** Cacti 是一款广泛部署的开源网络监控工具，管理员用它通过 SNMP 等方式采集并图形化展示服务器和网络设备的数据。漏洞的触发条件与常见的 nginx + PHP-FPM 部署方式有关：当 nginx 在将用户请求交给 PHP-FPM 处理之前没有先检查请求的 PHP 文件是否真实存在时，攻击者可以诱导 PHP 解析非预期路径，从而在未登录的情况下利用该漏洞。

**「Practical Impact」** Administrators running affected Cacti versions behind the vulnerable nginx configuration should apply the recommended mitigations now rather than waiting for an official patch: restrict access to the Cacti instance, add a file-existence check to the PHP location block, or set cgi.fix\_pathinfo=0. They should also audit existing accounts and SNMP strings for signs of compromise, since a successful exploit creates a permanent admin account.

**Tags**: `#security-vulnerability`, `#cacti`, `#nginx`, `#php-fpm`, `#network-monitoring`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Day-0 MAGI-2 on vLLM-Omni: Sharding, Quantization and Sparse Attention for a 482B MoE Video Model](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** Sand.ai&\#x27;s MAGI-2 is a 482B-parameter diffusion transformer \(463.86B of them routed experts\) that jointly generates video and stereo audio, and vLLM-Omni shipped day-0 support for it. Serving a model whose expert banks alone occupy 864 GiB in BF16 across 36 MoE layers demanded new sharding, quantization, sparse-attention and offload strategies across CUDA, Intel XPU and Ascend hardware, which the authors benchmark with explicit caveats about single-run timing and non-isolated comparisons.

**「Solution」** MAGI-2 packs 226,800 video tokens plus audio, text and reference tokens into one sequence denoised over 16 Euler steps, with attention spanning both modalities so sound can condition on video motion. The middle 36 layers use multi-head latent MoE: 16 routing heads each pick 8 of 256 experts per token. vLLM-Omni shards experts by routing head—under eight-way Ulysses each worker owns two heads and their 512 experts—and sends activations through all-to-all exchanges before expert selection and after reduction, keeping payloads to one 512-element vector per head per token in each direction. Expert quantization via FlashInfer gave the headline memory result on eight B300s: switching BF16 routed experts to NVFP4 cut peak PyTorch allocation from 173.42 to 89.41 GiB \(48.4%\) with timing essentially unchanged \(113.36 to 111.58 s\), while MXFP8 landed at 114.73 GiB; RGB error versus native BF16 ranged from 1.44 \(FlashInfer BF16\) to 7.23 \(NVFP4\) on a 0–255 scale, and the authors note they timed each configuration only once. Since quantization leaves attention untouched, they also tested Sol-Attn, a block-sparse kernel that evaluates only query-adjacent and above-threshold blocks fully—keeping audio, text and reference blocks dense—yielding up to 3.55× operator-level speedups versus FlashAttention-2 on RTX hardware at long sequence lengths. Offload results were more nuanced: on eight H100s streaming 32 FP8 layers per step, Sol-Attn shortened compute so much that some prefetch copies missed their deadline \(256 of 4,096 in flight at the wait\), yet server time still fell from 62.16 to 39.81 s for a 4-second clip; on B200, raising resident layers from 8 to 22 cut per-step weight traffic 43.6% but added 608.7 ms of initial copies for only 16.9 ms per-step gain, which three profiled steps couldn&\#x27;t resolve into an end-to-end winner. Optimized builds on B300 improved mean-of-medians latency 8.0% on eight GPUs \(131.12 to 120.57 s\) and 19.8% on four \(306.87 to 246.03 s\), though the authors caution the four-GPU comparison doesn&\#x27;t isolate the speedup from doubling GPU count. On Ascend 950, MindIE-SD adds EagleQBSA mixed-precision sparse attention \(INT8 Q/K, FP8 V per block/channel\) and a fused multi-head MoE kernel. Bit-exactness checks passed across all dense BF16 comparison pairs, but the platform also supports editing features \(audio masks, region magnification\), parallel encoding/decoding, Ring attention, HSDP and merged LoRA, with several modes validated only on smaller models.

**「Takeaway」** The article argues that making a 482B MoE diffusion model servable is less about any single trick than composing expert-head sharding, low-precision experts, sparse attention and offload—with honest measurement showing where each pays off and where it doesn&\#x27;t, such as sparse attention freeing time that prefetch can&\#x27;t always use. Its day-0 release also signals that vLLM-Omni has become a multi-vendor platform where the same model runs across CUDA, XPU and Ascend NPUs.

**Tags**: `#mixture-of-experts`, `#diffusion-transformers`, `#video-generation`, `#quantization`, `#distributed-inference`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0: Faster, More Reliable RL Training with vLLM](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 6.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** As RL fine-tuning scales up, the rollout loop — generating samples with a vLLM inference engine and syncing updated policy weights to it — becomes the bottleneck: single rollout workers can&\#x27;t keep up with larger clusters, full weight syncs waste bandwidth on sparse changes, and fixed draft models drift from the evolving policy. vime v0.4.0 targets these inefficiencies while extending support to Ascend NPUs and AMD ROCm.

**「Solution」** The release&\#x27;s central mechanisms address each bottleneck directly, with author-reported benchmarks. Distributed fully async rollout spreads request scheduling, scoring, and sample filtering across Ray nodes, with a global scheduler assembling training batches so capacity scales with the cluster; PipelineRL pauses decoding during weight syncs and preserves the KV cache, avoiding recomputation for long responses. On GRPO over 2×16 NPUs with Qwen3.5-35B-A3B \(~14.6K-token responses\), rollout time per step fell 15.15% \(451.65s to 383.24s\) and end-to-end throughput rose 19.22% versus a single-worker baseline. For weight sync, vime integrates vLLM&\#x27;s native Weight Transfer framework \(HTTP coordination decoupled from tensor transport\) and adds sparse delta updates: Megatron workers snapshot shards once, then send only bit-level changes plus indices. On Qwen3-30B-A3B this cut average payload 99.33% \(56.87 GiB to 0.38 GiB\) and sync time 60.2% \(31.63s to 12.58s\), measured over three updates after the initial sync and verified to produce identical token sequences and log probabilities as a full checkpoint. Online speculative decoding trains DSpark/EAGLE3 draft models on the Actor&\#x27;s spare compute using features from the old-logprob pass, publishing updated draft weights to live engines without restarts. In 30 GRPO rounds on 8×GPUs \(Qwen3-30B-A3B\), DSpark k=3 cut mean rollout time 2.02× \(93.1s to 46.0s\) and full step time 1.21×, outperforming EAGLE3 \(1.83×/1.13×\) on acceptance metrics; a controlled frozen-vs-online comparison showed online EAGLE3 drafts kept improving while frozen drafts declined, with the gap widening to 8.3 percentage points in acceptance rate. Reliability additions include Weight Checker \(checksum verification of the initial sync against a zeroed target model\), Trace Replay \(per-token log-probability divergence under fixed prefixes\), and Score Centering, plus fault tolerance via request-level abort/resumption, engine recovery, and checkpoint rollback with sample reuse.

**「Takeaway」** vime&\#x27;s authors argue that RL training bottlenecks — rollout scheduling, weight transfer, and draft-model staleness — are best attacked with mechanisms that adapt continuously to a changing policy, rather than static configurations. Readers should note all benchmarks are author-reported with limited hardware and setup disclosure, so treat the numbers as directional rather than independently validated.

**Tags**: `#reinforcement-learning`, `#vLLM`, `#speculative-decoding`, `#distributed-training`, `#release-notes`

---