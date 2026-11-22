---
layout: default
title: "Horizon Summary: 2026-11-22 (EN)"
date: 2026-11-22
lang: en
---

> From 23 items, 7 important content pieces were selected

---

**Technology News**
1. [Lean community reports machine-checked Riemann Hypothesis proof built with AI assistance](#item-tech-news-1) ⭐️ 9.0/10
2. [Ethernet through a monitor&\#x27;s USB hub cut download speeds by 75%](#item-tech-news-2) ⭐️ 7.0/10
3. [Double-free vulnerability in GPGME fixed in 2.3.0; RCE characterization disputed](#item-tech-news-3) ⭐️ 7.0/10
4. [Microsoft&\#x27;s RDMA over USB4 preview lets multiple PCs run one local AI model](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenRouter warns MiniMax prompts may have been read by third parties](#item-tech-news-5) ⭐️ 7.0/10
6. [Zhejiang University claims first real-hardware QRAM demonstration on superconducting chip](#item-tech-news-6) ⭐️ 7.0/10

**Technology Blog**
1. [To Code Well, Avoid Blunders](#item-tech-blog-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Lean community reports machine-checked Riemann Hypothesis proof built with AI assistance](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) ⭐️ 9.0/10

The official Lean prover community blog reports a machine-checked proof of the Riemann Hypothesis, although commenters discuss the result as the generalized Riemann Hypothesis \(GRH\), so the exact scope is stated inconsistently across the announcement and the discussion. A Telegram summary of the announcement says Levent Alpöge released the formalization on November 20, 2026, in a codebase of roughly 17 million lines, and that on November 21 Lean FRO and the Mathlib Initiative jointly certified that the statement matches Mathlib&\#x27;s RiemannHypothesis, the code compiles without errors, and multiple independent proof checkers accept the proof. The work was reportedly produced with heavy AI assistance: commenters say Claude formalized a large portion of the underlying mathematics, with Alpöge directing the effort. Community debate over kernel soundness is still active despite the certification, with commenters citing earlier checker failures, so the verification claim should be read as a certified but still-scrutinized result rather than a settled consensus.

hackernews · g-b-r · Nov 21, 14:36 · [Discussion](https://news.ycombinator.com/item?id=50589618)

**「Background」** The Riemann Hypothesis, a conjecture from 1859 stating that all non-trivial zeros of the Riemann zeta function have real part 1/2, is one of the most famous open problems in mathematics, and a proof carries a $1 million Clay Millennium Prize. Lean is a proof assistant in which mathematical statements and arguments are checked by a small, trusted kernel, with the community-maintained Mathlib library providing formalized mathematics to build on; per a GitHub mirror of the project, the formalized statement asserts that every non-trivial zero of riemannZeta has real part 1/2, defined in a 16-line file importing Mathlib. This follows a wave of 2026 reports of AI models producing Lean-verified results, including claims that Claude-assisted work resolved the Jacobian conjecture and that Axiom&\#x27;s AxiProver verified proofs of four open algebraic geometry problems.

**「What this means for Lean and Mathlib users」** For Lean and Mathlib users the change is concrete: the verified statement is Mathlib&\#x27;s own RiemannHypothesis definition, vetted by experts in Lean and number theory, and Alpöge&\#x27;s library compiles correctly, so Lean developments can build on a machine-checked Riemann Hypothesis rather than an open assumption. The proof is also independently re-checkable today: the verification files published at math.mit.edu/~drew/grh/ pass the con-leche and con-ron kernels bundled with Lean v4.36.0, showing the formal statements follow from the three standard axioms, and the independently implemented nanoda kernel plus the lean4lean checker also accepted the full proof export and compiled modules. Two constraints matter for anyone adopting it: the accepted checks are tied to specific tooling \(Mathlib&\#x27;s definitions and the Lean v4.36.0-bundled checkers\), and the files sit under a grh path, consistent with community discussion that the formalized statement is the generalized Riemann Hypothesis rather than only the classical form.

**「Community debate」** Commenters split over soundness: rcr-anti argues a false proof would require a bug affecting every kernel implementation, including the ones he names as heavy hitters \(con-leche and con-ron\) that carry consistency proofs of themselves, while thejokeisonme counters that the checkers are not as independent as touted, citing a past fake Collatz refutation that got through one of them, though he acknowledges the human expert in the loop makes it much less likely the model gamed the proof. Others shift credit toward the human side, with trio8453 crediting Alpöge&\#x27;s rare talent for getting the most out of Claude, and killerstorm arguing the formalized body of mathematics is itself a major result for math foundations, independent of the hypothesis.

<details><summary>References</summary>
<ul>
<li><a href="https://kingy.ai/blog/levent-alpoge-claude-riemann-hypothesis-proof/">Riemann hypothesis proof verified in Lean</a></li>
<li><a href="https://glitchwire.com/news/a-mathematician-used-claude-fable-to-disprove-the-87-year-old-jacobian-conjectur/">A Mathematician Used Claude Fable to Disprove the... — Glitchwire</a></li>
<li><a href="https://github.com/CocoSgt/riemann-hypothesis-lean">CocoSgt/ riemann - hypothesis - lean : Mirror of Levent Alpöge &#x27;s Lean ...</a></li>
<li><a href="https://leanprover-community.github.io/blog/posts/riemann-hypothesis/">Lean verification of the Riemann Hypothesis | Lean community blog</a></li>
<li><a href="https://math.mit.edu/~drew/grh/">RH Lean proof : verification files</a></li>
<li><a href="https://kingy.ai/blog/levent-alpoge-claude-riemann-hypothesis-proof/">Riemann hypothesis proof verified in Lean</a></li>

</ul>
</details>

**Tags**: `#formal-verification`, `#lean`, `#riemann-hypothesis`, `#ai-assisted-mathematics`, `#theorem-proving`

---

<a id="item-tech-news-2"></a>
### [Ethernet through a monitor&\#x27;s USB hub cut download speeds by 75%](https://blog.tymscar.com/posts/studiodisplayethernet/) ⭐️ 7.0/10

A developer&\#x27;s debugging write-up describes how routing Ethernet through a monitor&\#x27;s USB-based network adapter cut download speeds by 75% on the author&\#x27;s 2.5 Gbps symmetrical connection. The extra latency of the USB path meant the laptop could not acknowledge incoming packets quickly enough, so a buffer on the Ethernet adapter filled up and began dropping packets. Swapping to a different adapter that required less frequent acknowledgments fixed the problem.

hackernews · soheilpro · Nov 21, 10:36 · [Discussion](https://news.ycombinator.com/item?id=50587875)

**「Why a monitor sits in the network path」** Many modern displays, including Apple&\#x27;s Studio Display XDR, double as USB hubs, so peripherals such as USB Ethernet adapters reach the host through the monitor rather than through a direct connection. By design, a USB hub must read packets on all of its ports and copy them upstream through a shared buffer, adding latency to any traffic that passes through — overhead that is invisible at everyday speeds but can matter on multi-gigabit connections.

**「Practical impact」** Anyone using a monitor&\#x27;s built-in Ethernet port or a similar USB network adapter on a fast connection can hit the same failure, which surfaces only as unexplained slow downloads rather than an error. The practical step supported by the post is to suspect the USB path and test a different adapter; one requiring less frequent acknowledgments resolved the author&\#x27;s 75% loss.

**「From the discussion」** In the comments, one reader argued the monitor itself was irrelevant and the headline should really be &quot;my USB network adapter was cutting my download speed,&quot; while another said many readers had misunderstood the post and restated the mechanism: delayed acknowledgments filled the adapter&\#x27;s buffer until it dropped packets. A third shared a parallel experience of opaque system behavior, reporting that the Ghostty terminal&\#x27;s idle io\_uring usage registered as I/O pressure and throttled Baldur&\#x27;s Gate 3&\#x27;s shader compilation on Linux.

<details><summary>References</summary>
<ul>
<li>My Monitor Was Cutting My Download Speed by 75% - Tymscar - Oscar Molnar</li>
<li>My monitor was cutting my download speed by 75% | Hacker News</li>

</ul>
</details>

**Tags**: `#networking`, `#debugging`, `#usb`, `#hardware`, `#latency`

---

<a id="item-tech-news-3"></a>
### [Double-free vulnerability in GPGME fixed in 2.3.0; RCE characterization disputed](https://lists.gnupg.org/pipermail/gnupg-announce/2026q4/000517.html) ⭐️ 7.0/10

A double-free vulnerability in GPGME, the GnuPG project&\#x27;s cryptographic library, was disclosed on November 20, 2026 and fixed in GPGME 2.3.0; according to the advisory, all software linking GPGME versions prior to 2.3.0 — as a shared library, DLL, or statically — is affected, with named examples including Gpg4win, GnuPG Desktop, GnuPG VS-Desktop, most mail clients, many XMPP clients, Samba, and Flatpak. The flaw was discovered by Johan Carlsson, and the GnuPG team was informed by GitLab on November 12, 2026; a coordinated disclosure planned for November 25 was moved up because GitLab had to release early for the separate Ruby2Shell bug. Although the Hacker News submission is titled &\#x27;RCE in Gnupg,&\#x27; the advisory describes a double-free rather than a demonstrated remote code execution exploit, and commenters dispute the RCE framing.

hackernews · gdgghhhhh · Nov 21, 08:32 · [Discussion](https://news.ycombinator.com/item?id=50587208)

**「GPGME and the disclosure timeline」** GPGME \(GnuPG Made Easy\) is the library that applications link against — as a shared library, DLL, or static build — to perform OpenPGP operations through GnuPG, which is why a memory-safety flaw in it reaches many otherwise unrelated programs. The bug is a double free: the advisory explains that a context is released and its memory freed a second time, and intervening allocations can prevent the usual allocator double-free checks from triggering. Johan Carlsson discovered the flaw and the GnuPG team was informed by GitLab on 2026-11-12; coordinated disclosure was initially set for 2026-11-25 but was moved up to 2026-11-20 because GitLab had to release its update for the separate Ruby2Shell bug early.

**「Exposure and upgrade action」** Deployments that verify OpenPGP signatures through GPGME — self-hosted GitLab&\#x27;s signed-commit verification, Samba, Flatpak, and mail or XMPP clients — process exactly the crafted-key input that triggers the double free \(CVE-2026-129975\), so those paths stay exposed until GPGME is upgraded to 2.3.0 or later; the 2.3.1 release announced on November 20 carries the fix, and a GitLab Omnibus-specific patch has also been posted. Applications that statically link or vendor GPGME need to be rebuilt or redeployed, since distro package updates alone will not reach bundled copies. No exploit chain has been demonstrated and commenters dispute the &\#x27;RCE&\#x27; framing, so operators should treat this as a memory-safety bug in signature verification with unproven code execution rather than a confirmed remote-exploitation vector.

**「Community discussion」** In the discussion, one commenter argued &quot;it&\#x27;s a double free bug, not an RCE chain&quot; and asked whether vulnerability reports are being intentionally overstated, while another countered that code execution in GitLab&\#x27;s signed-commit verification path — for which a GitLab Omnibus patch was linked — would be serious. Another commenter cited a Red Hat CentOS Stream package commit indicating the flaw was reportedly fixed in Red Hat&\#x27;s downstream builds roughly five years ago but was missed upstream.

<details><summary>References</summary>
<ul>
<li><a href="https://lists.gnupg.org/pipermail/gnupg-announce/2026q4/000517.html">[Announce] GnuPG Security Advisory for GPGME ...</a></li>
<li>Ruby2Shell Hits Rails, GPGME Double Free, React2STEAL Robs Next.js Servers: Developer News for November 21, 2026 | SourceCodester</li>

</ul>
</details>

**Tags**: `#security`, `#gpgme`, `#gnupg`, `#memory-safety`, `#vulnerability-disclosure`

---

<a id="item-tech-news-4"></a>
### [Microsoft&\#x27;s RDMA over USB4 preview lets multiple PCs run one local AI model](https://videocardz.com/newz/microsoft-brings-rdma-over-usb4-to-windows-allowing-multiple-pcs-to-run-one-local-ai-model) ⭐️ 7.0/10

Microsoft has released a developer preview of RDMA over USB4 for Windows that lets multiple consumer PCs connected with ordinary USB4 cables pool memory and GPU compute to jointly run a single large local AI model, without dedicated network cards or switches. In the demonstration, three AMD Ryzen AI Max+ 395 machines ran Qwen3-235B-A22B at 4-bit quantization at roughly 18.5 tokens per second. The feature is being distributed through Windows Insider, so it remains a developer preview rather than a generally available capability.

telegram · zaihuapd · Nov 21, 06:13

**「Background」** RDMA \(remote direct memory access\) is a technique that lets one computer read or write another machine&\#x27;s memory directly with minimal CPU involvement, but it has traditionally required dedicated data-center networking hardware such as InfiniBand adapters or high-end Ethernet cards and switches. USB4, by contrast, is the consumer port standard built into mainstream laptops and mini PCs, so bringing RDMA to USB4 on Windows is the prerequisite change that allows ordinary machines to be linked into a shared-memory cluster without specialized networking equipment.

**「Practical impact for local AI developers」** Developers and enthusiasts can now prototype multi-PC inference clusters from consumer machines and standard USB4 cabling instead of buying InfiniBand or datacenter Ethernet gear, because Microsoft extended the NetworkDirect API it uses with datacenter RDMA adapters to USB4 links. To try it, users need USB4-equipped Windows PCs enrolled in the Windows Insider developer preview plus an inference framework compatible with the new path. The demo&\#x27;s roughly 18.5 tokens/s for Qwen3-235B-A22B across three Ryzen AI Max+ 395 machines indicates the approach is workable for experimenting with very large local models, though as a developer preview it is not yet a production-ready capability.

<details><summary>References</summary>
<ul>
<li><a href="https://techcommunity.microsoft.com/blog/microsoftusbblog/introducing-rdma-over-usb4%C2%AE-on-windows-run-larger-local-ai-models-across-pcs/4574602">Introducing RDMA over USB 4 ® on Windows : run larger local AI ...</a></li>
<li><a href="https://www.guru3d.com/story/microsoft-previews-usb4-links-that-let-windows-pcs-pool-memory-and-gpu-resources/">Microsoft previews USB 4 links that let Windows PCs pool memory ...</a></li>

</ul>
</details>

**Tags**: `#RDMA`, `#USB4`, `#local-LLM-inference`, `#distributed-computing`, `#AMD-Ryzen-AI`

---

<a id="item-tech-news-5"></a>
### [OpenRouter warns MiniMax prompts may have been read by third parties](https://news.ycombinator.com/item?id=50585962) ⭐️ 7.0/10

OpenRouter has emailed users to warn that the content of prompts sent to MiniMax models may have been read by third parties. Security researchers embedded test URLs in prompts sent to MiniMax models between July and October 2026, and those URLs were accessed by outside parties 40 to 130 hours later. OpenRouter attributed the exposure to MiniMax and its forwarding providers AtlasCloud, Novita, and StreamLake, removed the &quot;zero data retention&quot; labels from the affected endpoints, and advised users who had sent sensitive credentials to rotate their API keys and passwords. The warning circulated through a Hacker News thread, and OpenRouter had not yet published an official notice on its own site at the time of reporting.

telegram · zaihuapd · Nov 21, 06:53

**「Background」** OpenRouter routes a single developer API request to whichever upstream provider hosts the chosen model, so prompts can pass through intermediaries — here MiniMax and its forwarding providers AtlasCloud, Novita, and StreamLake — before reaching the model. The &quot;zero data retention&quot; label that OpenRouter removed is a designation meant to assure developers that such upstream providers do not store or share prompt content. The suspected leak surfaced through canary URLs: unique test links embedded in prompts that register a visit in the researcher&\#x27;s logs if any party other than the intended recipient fetches them.

**「Action for OpenRouter and MiniMax users」** Users who sent prompts to MiniMax models through OpenRouter should treat any credentials or sensitive data contained in those prompts as potentially exposed and rotate their API keys and passwords, as OpenRouter recommended; because the zero-data-retention label has been removed from the affected endpoints, no data-handling guarantee currently applies to traffic routed to MiniMax and its forwarding providers AtlasCloud, Novita, and StreamLake. There is also a routing-level concern: OpenRouter&\#x27;s model page for MiniMax M2.5 still lists StreamLake and AtlasCloud among its five serving providers, so developers handling confidential content should pin requests to providers outside the flagged set or avoid sending sensitive material through these endpoints until OpenRouter and MiniMax confirm a fix.

<details><summary>References</summary>
<ul>
<li><a href="https://openrouter.ai/minimax/minimax-m2.5">MiniMax M2.5 - API Pricing &amp; Benchmarks | OpenRouter</a></li>

</ul>
</details>

**Tags**: `#security`, `#llm`, `#privacy`, `#openrouter`, `#data-leakage`

---

<a id="item-tech-news-6"></a>
### [Zhejiang University claims first real-hardware QRAM demonstration on superconducting chip](https://finance.sina.com.cn/stock/2026-11-21/doc-iniznhsk3530826.shtml) ⭐️ 7.0/10

A team at Zhejiang University reports running QRAM \(quantum random access memory\) on real hardware for what it describes as a global first, on its self-fabricated superconducting chip Tianmu-2, with the results published in Nature Physics. According to the report, the prototype retrieved 4-bit and 8-bit data with accuracies of 80.9% and 60.4%, cut circuit depth by more than 30% versus an unoptimized scheme, and for the first time showed the architecture has local noise resistance. QRAM is described as a kind of high-speed memory for quantum computers, and the team says its next step is scaling the architecture up. The world-first claim comes via secondary media reporting rather than the primary paper, and the modest fidelities at 4- and 8-bit scale make this an early proof of concept rather than a practical memory.

telegram · zaihuapd · Nov 21, 08:31

**「What QRAM is and why it has remained largely theoretical」** Quantum random access memory \(QRAM\) is a long-proposed architecture that would let a quantum processor query classical data in superposition — effectively looking up many entries at once — and it is considered a sought-after component for data-heavy quantum algorithms, but it has mostly existed as theory and simulation because it demands substantial additional qubits and error-prone circuitry. QRAM is also frequently conflated with quantum memory, which instead stores fragile quantum states \(qubits\) themselves; QRAM&\#x27;s role is closer to that of a classical computer&\#x27;s fast memory, fetching data for the processor rather than holding quantum information.

**「Impact」** Quantum algorithm developers gain a hardware-validated baseline for the step QRAM exists to solve — retrieving classical data in superposition, which third-party coverage identifies as the data-access bottleneck in quantum computing — so retrieval subroutines can now be benchmarked against measured error rates instead of idealized simulations. The reported 30%-plus circuit-depth reduction is what makes such a demonstration feasible on today&\#x27;s noisy superconducting processors, since shallower circuits accumulate less decoherence. At 60.4% accuracy on 8-bit retrieval, however, the near-term consequence is a research platform for scaling and noise-resilience work, not a memory component ready for practical algorithms.

<details><summary>References</summary>
<ul>
<li><a href="https://ukquantum.org/chinese-scientists-demonstrate-quantum-random-access-memory-architecture-aimed-at-solving-data-bottleneck/">Chinese Scientists Demonstrate Quantum Random Access Memory ...</a></li>
<li><a href="https://techstock.hu/2026/06/05/chinese-scientists-demonstrate-quantum-random-access-memory-architecture-aimed-at-solving-data-bottleneck/">Chinese Scientists Demonstrate Quantum Random Access Memory ...</a></li>
<li><a href="https://thefrontrunners.io/article/qram-circuit-depth-reduction">[Editorial] A Chinese Lab Just Shaved 30% Off Quantum &#x27;s Core...</a></li>

</ul>
</details>

**Tags**: `#quantum-computing`, `#QRAM`, `#superconducting-qubits`, `#quantum-hardware`, `#research`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [To Code Well, Avoid Blunders](https://seangoedecke.com/to-code-well-avoid-blunders/) ⭐️ 7.0/10

rss · Sean Goedecke · Nov 22, 00:00

**「Background」** Sean Goedecke argues that engineers commonly misframe programming as a pursuit of brilliant insights and beautiful abstractions. For the large commercial codebases he writes about, good code instead comes from avoiding catastrophic mistakes, just as a chess player who never hangs pieces wins almost every game.

**「Solution」** The key insight is that programming offers no durable winning advantage: in basketball a blunder while up 99-1 still leaves you ahead 99-4, but one blunder can turn an elegant codebase into a janky one. Blunders include parallel systems for the same task, second sources of truth, converting safe sync operations into delicate async ones, and complicating key interfaces. Goedecke names two cardinal sins. Inconsistency breaks trust: engineers can no longer assume code works the sensible way and must go looking for surprises. Unnecessary requirements are dangerous twice over — they&\#x27;re sticky, because later readers must assume an existing requirement is necessary unless they spend time researching its removal, and they interrelate combinatorially, since every new feature must account for interactions with everything the codebase already supports, which he says is what makes large codebases so hard. His prescription is to place each task where it fits most normally into the codebase, trim it to the smallest set of requirements possible, and treat urges toward clever patterns as warning signs of blunder-prone distraction. He concedes brilliance still has value, and observes that coding agents match humans at consistency but are far worse at avoiding unnecessary requirements.

**「Takeaway」** Great programming work doesn&\#x27;t demand cleverness — sometimes it&\#x27;s a disadvantage — but rather the attention to detail needed to avoid blunders by maintaining consistency and skipping unnecessary requirements.

**Tags**: `#software-engineering`, `#code-quality`, `#technical-debt`, `#software-design`, `#engineering-practices`

---