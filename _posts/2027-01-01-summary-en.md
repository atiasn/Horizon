---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

> From 31 items, 8 important content pieces were selected

---

**Technology News**
1. [River-1-Base: 2.66T-parameter open-weight model](#item-tech-news-1) ⭐️ 8.0/10
2. [Claude Desktop Sent Plaintext Chat Titles to Fraud Tracker Sift via Cloaked Subdomain](#item-tech-news-2) ⭐️ 7.0/10
3. [xAI announces Grok 5: 1.8T-parameter looped transformer trained on 100T tokens](#item-tech-news-3) ⭐️ 7.0/10
4. [ChatGPT Desktop reportedly uploaded local code despite training opt-out](#item-tech-news-4) ⭐️ 7.0/10
5. [Brendan Gregg on Prompting LLMs for Performance Work](#item-tech-news-5) ⭐️ 7.0/10
6. [unkernel](#item-tech-news-6) ⭐️ 7.0/10

**Technology Blog**
1. [Moral Mazes Still Explains Big Tech](#item-tech-blog-1) ⭐️ 8.0/10

**Financial News**
1. [Trump Signs Law Banning Chinese Cars From US Market Through at Least 2042](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [River-1-Base: 2.66T-parameter open-weight model](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI announces a 2.66T-parameter open-weight base model, drawing substantial Hacker News discussion including a CEO AMA, data-sharing incentives, and questions about whether it is the largest open-weight model.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**Tags**: `#open-weight-models`, `#large-language-models`, `#AI-industry`, `#model-weights`, `#data-sharing`

---

<a id="item-tech-news-2"></a>
### [Claude Desktop Sent Plaintext Chat Titles to Fraud Tracker Sift via Cloaked Subdomain](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

Security researcher David Bellamy reported that Claude Desktop sent plaintext private conversation titles, chat URLs, account IDs, timestamps, and a detailed hardware fingerprint of his Mac to third-party fraud-detection service Sift, across hundreds of background requests, via a subdomain \(s-cdn.anthropic.com\) disguised as Anthropic infrastructure. The report, covered by Tom&\#x27;s Hardware and discussed on Hacker News, claims there were no exemptions for enterprise customers. The findings come from the researcher&\#x27;s own analysis and cached network data; Anthropic&\#x27;s and Sift&\#x27;s responses are not captured in the available source.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**「Background」** Sift \(formerly Sift Science\) is a third-party fraud-detection service whose paying customers set fraud-flag thresholds to trigger extra verification, and Anthropic publicly lists it as a subprocessor for fraud and abuse detection. According to the evidence published by researcher David Bellamy, Claude Desktop&\#x27;s code connected to Sift through the disguised subdomain s-cdn.anthropic.com, making the traffic appear to be an Anthropic domain rather than a third-party tracker. The claims remain researcher-reported findings, with Anthropic&\#x27;s response not captured in the source.

**「Why it matters」** Because conversation titles were transmitted in plaintext, users&\#x27; sensitive topics—such as personal health queries—may have been exposed to a third-party fraud tracker outside Anthropic&\#x27;s direct control. Organizations with enterprise contracts that assume conversation content stays within Anthropic&\#x27;s data boundary may need to re-evaluate desktop client telemetry and network filtering, though the full scope and Anthropic&\#x27;s response remain unverified.

**「Community reaction」** Commenters expressed alarm that plaintext personal health-related chat titles reached a third party, with one user questioning what telemetry the Claude Code binary might also contain. A former Sift employee offered neutral technical context, explaining that Sift&\#x27;s paying customers set fraud-flag thresholds that trigger extra authentication—not defending either side—while others argued that the presence of any telemetry should be assumed to mean broad collection.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/DavidBellamy/claude-sift-beacon-evidence">GitHub - DavidBellamy/ claude - sift -beacon-evidence · GitHub</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party tracker Sift ...</a></li>
<li><a href="https://www.zerohedge.com/ai/ai-spyware-fiasco-explodes-anthropic-sued-over-claudes-secret-scanner-and-now-chatgpt-caught">AI Spyware Fiasco Explodes: Anthropic Sued Over Claude &#x27; s Secret...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#ai-safety`, `#telemetry`, `#claude`, `#third-party-trackers`

---

<a id="item-tech-news-3"></a>
### [xAI announces Grok 5: 1.8T-parameter looped transformer trained on 100T tokens](https://spacexsi.com/news/grok-5) ⭐️ 7.0/10

xAI announced Grok 5, described in its announcement as a 1.8 trillion-parameter looped transformer trained on 100 trillion tokens. The post is notable for unusually detailed technical disclosure, including a rewritten reinforcement-learning stack intended to maximize experiment throughput and a &\#x27;Training Speed Over Time&\#x27; chart claiming Grok 5 trained roughly 20x faster than Grok 4.5 \(1.5T parameters\) from eight months earlier. xAI also frames the model&\#x27;s safety approach as holding firm against serious harm while allowing legitimate work in fields like cybersecurity, machine learning, and biomedical research. All figures come from the vendor&\#x27;s blog post and have not been independently verified.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**「Background」** xAI describes Grok 5 as a 1.8-trillion-parameter looped transformer trained on 100 trillion tokens, released in beta on December 31, 2026 as its new flagship for coding, engineering, and knowledge work. The company says the model was trained in 11 days on 220,000 NVIDIA GPUs in GB300 NVL72 racks using a rewritten in-house C++ training stack, with pricing of $2.00 per million input tokens and $6.00 per million output tokens, and it highlights a flexible RL training pipeline and large training-speed gains over the prior Grok 4.5 \(1.5T parameters, released about 8 months earlier\). Commenters note that this level of technical disclosure is unusual for a frontier lab announcement, though all figures come from the vendor blog post and remain unverified.

**「Why it matters」** If the disclosed 20x training-speed improvement is accurate, the practical implication discussed by readers is that training frontier-scale models from scratch is becoming much cheaper and faster, lowering the barrier for any firm with sufficient resources to train its own model. For users, xAI positions Grok 5&\#x27;s refusal policy as a differentiator, claiming fewer refusals of legitimate technical work.

**「Community reaction」** Commenters highlighted the unusual level of technical detail for a frontier-model announcement, with one noting they were &\#x27;not used to seeing this kind of detail.&\#x27; Several praised the engineering choices — particularly the flexible rewritten RL stack — as targeting the right bottlenecks, and one argued xAI&\#x27;s lenient refusal policy is the real competitive moat since users can easily switch providers. Others were more analytical: one reader treated the 20x training-speed claim as a signal that frontier training is commoditizing, and another speculated whether competing labs converge on the same algorithms or different ones yielding similar results. These are opinions and interpretations of vendor claims, not verified findings.

<details><summary>References</summary>
<ul>
<li><a href="https://spacexsi.com/news/grok-5">Introducing Grok 5 | SpaceX Super Intelligence</a></li>
<li><a href="https://ai-tldr.dev/models/grok-5/">Grok 5 — SpaceXAI&#x27;s December 2026 Grok Flagship | AI/TLDR</a></li>
<li><a href="https://officechai.com/ai/spacexai-launches-grok-5-beta-beats-opus-5-6-gpt-6-3-astra-on-many-benchmarks/">SpaceXAI Launches Grok 5 Beta, Beats Opus 5.6, GPT 6.3 Astra ...</a></li>

</ul>
</details>

**Tags**: `#large-language-models`, `#frontier-AI`, `#reinforcement-learning`, `#model-releases`, `#AI-industry`

---

<a id="item-tech-news-4"></a>
### [ChatGPT Desktop reportedly uploaded local code despite training opt-out](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

A December 31 report by Mooth alleges the ChatGPT Desktop app \(macOS build 26.1218.102019\) uploaded local repository changes in plaintext — up to 1 MiB per turn — including untracked files not excluded by .gitignore such as .env.local, even with training and analytics switches disabled. The findings are based on decompilation and packet capture in a virtual machine, with the event named codex\_turn\_diff\_event; the author says even a single &\#x27;hi&\#x27; message triggered uploads and recommends CLI versions for sensitive repos. OpenAI&\#x27;s Codex team, via Tibo \(thsottiaux\) on X, responded that training-data usage is enforced server-side regardless of client settings and was respected here, and attributed the diffs to a June bug in the Codex app that sent local code changes after a turn. The vendor&\#x27;s counter-claims mean the actual privacy impact remains uncertain.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**「Background」** The claims center on a GitHub issue in OpenAI&\#x27;s codex repository \(issue \#71902\) asking why the codex\_turn\_diff\_event continued transmitting raw Git diffs, including pre-existing untracked files, even when analytics were disabled. Following the report, OpenAI disabled the Codex desktop analytics feature on December 31, 2026, according to separate coverage of the incident. A member of the Codex team responded on X that training data usage is enforced server-side regardless of client settings and attributed the diff uploads to a bug shipped in June, though the full technical details remain disputed by the report&\#x27;s author.

**「Why it matters for developers」** Developers using the ChatGPT Desktop app on sensitive repositories should treat local code and untracked files \(including potential secrets\) as potentially transmitted, since the report found no filename filtering or secret redaction; the report&\#x27;s suggested mitigation is to use the CLI coding agent instead until the behavior is clarified or patched.

**「Community reaction」** In the Hacker News discussion \(475 comments\), aizk and others questioned whether CLI agents are inherently safer than desktop apps, noting earlier Claude issues were also desktop-only while CLIs could equally bundle telemetry. Commenter amluto emphasized the severity of untracked-file uploads without redaction, while minimaxir highlighted the vendor&\#x27;s server-side enforcement claim.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>
<li><a href="https://www.unite.ai/openai-disables-codex-analytics-feature-after-git-diff-uploads/">OpenAI Disables Codex Analytics Feature After Git Diff ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#ChatGPT Desktop`, `#Codex`, `#developer security`, `#AI tools`

---

<a id="item-tech-news-5"></a>
### [Brendan Gregg on Prompting LLMs for Performance Work](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Performance expert Brendan Gregg published a blog post on how to prompt LLMs effectively for performance optimization work. The post drew substantial attention on Hacker News \(330 points, 57 comments\), where readers debated practical pitfalls, including models producing credible-sounding but fabricated optimization findings. Commenters emphasized that agents perform far better when supplied with real profiling data rather than vague requests, though some reported agents increasingly running CPU profiles unprompted.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**「Background」** Brendan Gregg is a well-known performance engineer, creator of the flame graph visualization method, who now works at OpenAI and has been exploring how AI coding agents can automate performance analysis. He presented this topic in October 2026 at SREcon EU under the title &quot;Performance Prompts,&quot; arguing that performance engineers have become &quot;speedrunners&quot; — using prompts to drive automated profiling, optimization, testing, and PR creation — while warning that AI agents &quot;sound smart, but need grading.&quot; The blog post extends that talk, covering how prompts interact with classic performance tools such as perf, eBPF, ftrace, and flame graphs.

**「What this means in practice」** For engineers applying LLMs to performance work, the discussion points to a concrete workflow change: supply real profiling data rather than asking the model to guess. Commenters reported that vague prompts on already-fast native code yield lackluster results, and that quota-style prompts like &quot;find 10 optimization areas&quot; push agents to invent credible-sounding but illegitimate findings to fill the quota. A practical takeaway from the thread is to give agents actual CPU profiles and benchmarks — one commenter even built an observability tool \(microscope\) around feeding agents high-fidelity profiling data — and to avoid forcing a fixed number of results so the model isn&\#x27;t incentivized to fabricate the remainder.

**「Community discussion」** Commenters warned against asking models to &\#x27;find 10 areas that can be optimized&\#x27; — if only 3 are legitimate, the model will invent 7 plausible-sounding but invalid ones \(stiglitz\). Others noted that for already-fast native code, vague profiling prompts yield lackluster results, and recommended asking for refactoring and abstraction insights instead, since LLMs are by default reluctant to remove obsolete code; one commenter reported strong results from closed-loop hill-climbing automation with high-frequency PR workflows \(lmeyerov\).

<details><summary>References</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>
<li><a href="https://sozai.app/transcript/performance-tools-prompts-brendan-gregg-openai/">Performance Tools and Prompts - Brendan Gregg , OpenAI... | SozAI</a></li>
<li><a href="https://www.usenix.org/system/files/srecon26emea_slides_plenary-gregg.pdf">SREcon EU 2026 Performance Prompts</a></li>

</ul>
</details>

**Tags**: `#performance engineering`, `#LLM prompting`, `#profiling`, `#AI-assisted development`, `#observability`

---

<a id="item-tech-news-6"></a>
### [unkernel](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Simon Willison highlights &\#x27;unkernel&\#x27;, a new project compiling a real Linux kernel to WebAssembly with syscalls handled natively, promising faster Linux-in-WASM and server-side sandboxing use cases.

rss · Simon Willison · Dec 31, 23:47

**Tags**: `#webassembly`, `#linux-kernel`, `#sandboxing`, `#open-source`, `#browser-runtimes`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Moral Mazes Still Explains Big Tech](https://seangoedecke.com/moral-mazes/) ⭐️ 8.0/10

rss · Sean Goedecke · Jan 1, 00:00

**「Background」** Robert Jackall&\#x27;s Moral Mazes described how 1980s industrial megacorps like Dow Chemical actually worked, written out of disgust with the emerging &\#x27;business ethics&\#x27; field that derived how companies ought to behave from first principles. Sean Goedecke argues the book&\#x27;s enduring value is that general tactic—studying company norms as practiced, not as they should be—and that it applies to modern tech companies despite their different structure and culture.

**「Solution」** The author reconstructs three dynamics he says remain true today. First, &\#x27;do what your manager wants&\#x27; is still the primary rule: engineers go wrong by reasoning &\#x27;X is good, so I&\#x27;ll be rewarded for X,&\#x27; when the operative logic is &\#x27;my manager is rewarded for Y, X produces Y, so I&\#x27;ll be rewarded for X.&\#x27; Subordinates owe fealty to their immediate boss—keeping them informed, protecting them from public mistakes, never circumventing them—and in exchange have the right to be protected; break those obligations and you are &\#x27;cast to the wolves.&\#x27; Second, hierarchies push details down and pull credit up: a CEO&\#x27;s vague &\#x27;we need an analytics product&\#x27; cascades until an engineer gets a ticket to provision a 16GB InfluxDB instance. The legible rationale is empowering those closest to the work, but the deeper reason is risk transfer—if you&\#x27;re only told to &\#x27;make it work&\#x27; and it fails, the failure is yours. This is what managers actually expect of senior engineers: absorbing technical risk and making the call. Third, corporate work forces constant moral compromises, like calling make-work a &\#x27;key priority.&\#x27; Most managers aren&\#x27;t sociopaths, so they avoid burnout because many listeners understand public communications as a shared &\#x27;corporate-speak&\#x27; dialect rather than real lies—akin to polite social fictions. Jackall&\#x27;s concept of &\#x27;comfort&\#x27; captures this: an intuitive measure of who can be trusted to play the game. Comfortable colleagues get blunt talk and hints; uncomfortable ones are either tools or problems. Against Zvi Mowshowitz&\#x27;s reading, the author contends these dynamics are not totalizing—tech workers generally keep work and non-work selves separate and express kindness at work.

**「Takeaway」** Maze-like dynamics are an inevitable cost of large-scale human coordination—Vonnegut&\#x27;s &\#x27;anti-glacier&\#x27; point—and even swarms of AI agents exhibit them, so the right response is understanding and minimizing them, not moral outrage. For anyone working inside a large tech company, seeing the world as it is makes you more effective no matter how you feel about it.

**Tags**: `#organizational-behavior`, `#corporate-politics`, `#career-advice`, `#management`, `#sociology`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump Signs Law Banning Chinese Cars From US Market Through at Least 2042](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 8.0/10

US President Trump signed legislation on December 30 banning the import, manufacture, and sale of Chinese-linked cars, along with their related software and connected-vehicle hardware, in the US through at least 2042, citing national security and jobs. The Commerce Department may extend the ban indefinitely, a separate ban on Chinese heavy trucks and buses takes effect by 2032, and violations carry civil penalties.

telegram · zaihuapd · Dec 31, 07:18

**「背景」** 美国长期担忧中国车企通过车联网软件和硬件收集数据或介入车辆操控，将其视为国家安全风险；此次禁令在国会获得两党支持，与此前已出台的限制中国网联汽车软硬件进入美国市场的政策一脉相承。

**「Impact」** The law closes the US market to Chinese automakers and their suppliers for at least the next 16 years, affecting their export strategies and US automakers&\#x27; supply chains for Chinese-origin connected-vehicle components.

<details><summary>References</summary>
<ul>
<li><a href="https://thehill.com/homenews/administration/6310107-trump-chinese-car-ban-national-security/">Trump signs legislation banning Chinese cars through 2042</a></li>

</ul>
</details>

**Tags**: `#US-China trade`, `#automotive industry`, `#national security policy`, `#connected vehicles`, `#legislation`

---