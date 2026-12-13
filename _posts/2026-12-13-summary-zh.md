---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 23 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [OpenAI 发布 abc 猜想预印本与 Lean 形式化证明，社区热议](#item-tech-news-1) ⭐️ 9.0/10
2. [联发科 Wi-Fi AP 驱动曝多个严重漏洞：可绕过 WPA2/WPA3 认证](#item-tech-news-2) ⭐️ 8.0/10
3. [I found re-used images in Alzheimer&\#x27;s papers](#item-tech-news-3) ⭐️ 7.0/10
4. [MIT 扩展黎曼假设页面引发关于 AI 形式化数学证明的热议](#item-tech-news-4) ⭐️ 7.0/10
5. [Home Assistant 2026.12.2 修复 orjson 关键漏洞](#item-tech-news-5) ⭐️ 7.0/10

**科技博客**
1. [软件缺陷是社会建构的](#item-tech-blog-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 发布 abc 猜想预印本与 Lean 形式化证明，社区热议](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

据 Hacker News 上的一场高热度讨论（558 分、524 条评论），一份标注为 OpenAI 的预印本与配套的 Lean 形式化证明于 2026 年 12 月发布在 openai/math 的 GitHub 仓库中，据称证明了 abc 猜想。讨论中引用的仓库内容称，这套 Lean 代码总共约 10 万行（不含 mathlib），其中约 2.7 万行用于 ABC 部分、约 7 万行用于 Transcendence 部分。同一批发布据称还包括经典黎曼假设、广义黎曼假设（GRH）及 Schanuel 猜想的证明；需要强调的是，这些证明尚未获得数学界公认接受，本条消息无法独立核实其正确性。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景」** abc 猜想是数论中一个长期未解的核心问题：对于互质的正整数 a、b、c 满足 a+b=c，它断言 c 的大小受 abc 各素因子之积（根）的严格约束，其证明将联动推出大量其他数论结论。由于完整证明冗长且技术细节密集，研究者近年转而借助 Lean 证明助手及其社区数学库 mathlib 将证明逐行形式化，使计算机能够机械地核验每一步推理。此次相关讨论的对象是 OpenAI 于 2026 年 12 月 11 日发布在 GitHub openai/math 仓库中的预印本与配套 Lean 形式化（据第三方报道，该预印本声称证明 abc 猜想），这一声明本身尚未获得数学界的独立确认。

**「社区讨论」** 评论者 pelican0 指出，本批次据称包含一个扩展黎曼假设（ERH，可推出经典黎曼假设）的证明，且推测其独立于 Levent Alpöge 此前发布的 GRH 证明，即三周内出现了两个彼此独立的 RH 证明。另有评论者 bhouston 质疑 Alpöge 在 12 月 7 日预宣布使用 Claude 取得了相关结果（涉及该预印本提及的 family 383 和 384）却一直未正式发布，认为这种做法不够严谨；这些均属社区观点，而非已被证实的事实。

<details><summary>参考链接</summary>
<ul>
<li>OpenAI posts an abc conjecture proof — 12 new… | AI/TLDR</li>
<li>OpenAI abc Conjecture Proof: What the Math Repo Says | explainx.ai Blog</li>

</ul>
</details>

**标签**: `#artificial-intelligence`, `#mathematics`, `#formal-verification`, `#lean`, `#number-theory`

---

<a id="item-tech-news-2"></a>
### [联发科 Wi-Fi AP 驱动曝多个严重漏洞：可绕过 WPA2/WPA3 认证](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

安全研究人员 Mohammed al-Ramadany 于 12 月 12 日披露了联发科 mt\_wifi 无线 AP 驱动中的多个严重漏洞。据其在 GL.iNet GL-MT6000 路由器上的测试，攻击者无需密码即可接入配置了 WPA2 或 WPA3 的网络，还可能恢复 WPA3 SAE 会话密钥，或在路由器认证完成前触发其重启（拒绝服务）。研究人员称他检查过的固件均未修复这些漏洞，相关披露已发布至 oss-security 邮件列表，作者另附详细技术分析文章。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**「背景」** 此次披露针对的是联发科 mt\_wifi 接入点（AP）驱动，该驱动被广泛应用于消费级路由器，也是 OpenWRT 社区常见的芯片方案，因此受影响设备范围极广。WPA3 中的 SAE（Simultaneous Authentication of Equals）是取代 WPA2-PSK 四次握手的认证协议，而披露中提到的部分攻击甚至在 WPS（Wi-Fi 保护设置）功能被禁用时依然有效。

**「影响」** 由于联发科芯片广泛用于消费级路由器和 OpenWRT 设备，运行受影响 mt\_wifi 驱动的无线路由器面临无需口令即可被接入的风险；在厂商发布修复固件之前，用户应关注路由器和 OpenWRT 的更新通告，无法升级时应考虑临时隔离或更换接入点等缓解措施。

**「社区讨论」** 有评论者指出这不是第一次出现&quot;关闭 WPS 仍受漏洞影响&quot;的情况，约 15 年前也曾有大量家用路由器在 WPS 显示为禁用时依然可被认证绕过攻击。另有人对比提到 Broadcom 家用路由器 Wi-Fi 协议栈近期也出现过类似漏洞（可实现未认证的远程代码执行，且未获 CVE 编号），并有用户报告自己同样使用 GL-MT6000 时发现 SSH 默认绑定所有接口且防火墙默认放行，暗示该设备默认安全配置存在更广泛的问题。

<details><summary>参考链接</summary>
<ul>
<li>oss-security - MediaTek mt_wifi AP driver: WPA2/WPA3 authentication bypass, SAE key recovery, pre-auth DoS, and more - Openwall</li>
<li>blackorbird on X: &quot;Security Researcher Claims MediaTek Wi‑Fi Driver Vulnerabilities Enable ...</li>

</ul>
</details>

**标签**: `#security`, `#wireless`, `#vulnerability-disclosure`, `#mediatek`, `#wpa3`

---

<a id="item-tech-news-3"></a>
### [I found re-used images in Alzheimer&\#x27;s papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

An individual researcher used GPU image-matching \(under $100\) to detect re-used figures across Alzheimer&\#x27;s papers, sparking debate on research fraud and automated journal screening.

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**标签**: `#research-integrity`, `#image-analysis`, `#machine-learning`, `#scientific-publishing`, `#alzheimers`

---

<a id="item-tech-news-4"></a>
### [MIT 扩展黎曼假设页面引发关于 AI 形式化数学证明的热议](https://math.mit.edu/~drew/erh/) ⭐️ 7.0/10

一个由 MIT 托管、介绍扩展黎曼假设（Extended Riemann Hypothesis）的页面在 Hacker News 上引发讨论，评论数达 192 条、得分 371，讨论焦点是 AI 系统对长期未证明数学定理的形式化证明及其价值与有效性。根据现有材料，无法确认该页面所涉证明工作的具体内容、范围及验证状态：评论中提到 summary 里含有 5 个 &\#x27;sorry&\#x27; 标记——在 Lean 等证明助手中这通常表示未完成的证明步骤，另有评论提到 Anthropic 曾进行过一次黎曼相关的 Lean 验证项目。因此，这一证明是否真正完成并通过机器校验，目前仍存疑。

hackernews · pelican0 · 12月12日 22:48 · [社区讨论](https://news.ycombinator.com/item?id=50870672)

**「背景」** 扩展黎曼假设是广义黎曼假设（GRH）一类猜想的统称：黎曼假设关注黎曼ζ函数零点的分布，而许多数论与几何对象对应的整体 L 函数在形式上与ζ函数类似，因此可以提出类似的零点假设，这些统称广义（或扩展）黎曼假设（tool-2-1）。此前的相关进展包括：2026 年 11 月 20 日曾有人宣布借助 Claude 完成黎曼假设的证明，并建立了记录独立构建、代码审计与专家评估的验证日志（tool-2-2）；据报道，其陈述与证明于 11 月 21 日通过 Lean 形式化验证，且广义黎曼假设的 Dirichlet L 函数版本也在验证范围内（tool-2-3）。需要说明的是，这些外部来源无法独立确认证明的真实性与验证范围，而本次链接的 MIT 页面本身是静态数学资料，其中讨论所提到的“sorry”标记等疑点仍待核实。

**「对数学验证生态的影响」** 围绕 AI 形式化证明的实际影响取决于机器可检验的验证流程:AI 生成的证明由 Lean 检查通过后即成为经过验证的数学成果,而非仅仅是猜测,例如 MathlibLemma 项目已产出 1,506 条经 Lean 验证的证明\(tool-3-2\)。这类证明依赖 Mathlib 这一社区维护的统一形式化数学库所提供的公认定义\(tool-3-1\)。但评论者指出,此类证明的有效性标记需要仔细核查——例如摘要中出现 5 个 &\#x27;sorry&\#x27; 标记,而在 Lean 中 &\#x27;sorry&\#x27; 表示未完成的占位证明、会导致验证失效,因此评估此类成果时应检查证明是否真正通过完整的内核验证而无 &\#x27;sorry&\#x27;。

**「社区讨论」** 评论者围绕机器生成证明的认识论价值展开争论：有评论者（verandaguy）质疑对长期未证明定理的 AI 证明是否还具备传统证明带来的多层理解——即证明者学习问题本身、掌握前沿、并可能发现新方法的价值；另有评论者（nomilk）以 &quot;vibe coding&quot; 的演进为类比，推测 &quot;vibe mathing&quot; 输出的证明也会从不完善逐步变得可读和可靠。关于有效性，评论者 Incipient 指出 summary 中的 &\#x27;sorry&\#x27; 标记通常意味着证明未完成、不应被当作已验证结果，而 icyfox 则声称 Andrew 在其播客中介绍过 Anthropic 的黎曼验证流程，称跨多个内核通过验证后可信度接近 100%——这一说法属于个人转述，未经独立核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Generalized_Riemann_hypothesis">Generalized Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://riemannhypothesisclaude.org/verification-log">Riemann Hypothesis Proof Verification Log (Claude, 2026)</a></li>
<li><a href="https://xenospectrum.com/en/riemann-hypothesis-lean-clay-prize/">AI-Assisted Riemann Hypothesis Proof Passes Lean Verification ...</a></li>
<li><a href="https://aiwiki.ai/wiki/mathlib">Mathlib | AI Wiki</a></li>
<li><a href="https://icml.cc/virtual/2026/poster/66568">Folklore Lemma Generation and Benchmark for Formal Mathematics</a></li>

</ul>
</details>

**标签**: `#formal-mathematics`, `#artificial-intelligence`, `#number-theory`, `#proof-assistants`, `#community-discussion`

---

<a id="item-tech-news-5"></a>
### [Home Assistant 2026.12.2 修复 orjson 关键漏洞](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 7.0/10

Home Assistant 发布了 2026.12.2 关键安全更新，修复了与 orjson JSON 库中未修补漏洞相关的严重安全问题。该漏洞由 Trail of Bits 于 2026 年 12 月 10 日披露，官方建议用户尽快升级。Nabu Casa 也于 12 月 10 日发布了关于远程访问服务安全性的相关公告。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**「背景」** 安全研究机构 Trail of Bits 在 orjson——一个广泛使用的 Python JSON 库——中发现多个未修复的严重漏洞，可导致代码执行和令牌伪造等问题，CERT 已为此分配了 CVE-2026-120505、CVE-2026-120506 等多个 CVE 编号。由于 Home Assistant 依赖该库处理 JSON 数据，其 2026.12.2 版本正是为应对这些上游漏洞而发布的紧急安全更新。相关发现此前已通过 LWN 和 Trail of Bits 博客公开披露。

**「影响」** 使用 Home Assistant 的用户应立即升级到 2026.12.2，尤其是暴露在公网上的实例。升级过程中请注意备份；有社区用户报告从 2026.9 升级后设备名称丢失，Docker 外部配置目录等非典型部署需谨慎核对迁移说明。

**「社区讨论」** 社区讨论围绕底层 orjson 漏洞展开。有用户称 Home Assistant 的升级体验便捷（一键升级并自动备份），也有用户表示通过 WireGuard 访问、暴露面较小，实际风险可能有限；另有用户提醒升级后设备名称丢失的风险。

<details><summary>参考链接</summary>
<ul>
<li>Unpatched critical vulnerabilities in orjson - The Trail of Bits Blog</li>
<li>Unpatched critical orjson Python library flaws allow code execution</li>
<li>Unpatched orjson flaws expose Python apps to code execution and forged tokens | CSO Online</li>

</ul>
</details>

**标签**: `#security`, `#home-assistant`, `#orjson`, `#vulnerability`, `#open-source`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [软件缺陷是社会建构的](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 7.0/10

rss · Sean Goedecke · 12月13日 00:00

**「背景」** 我们习惯把 bug 当作程序的客观属性,就像运行速度和内存占用一样。但作者 Sean Goedecke 认为,这种类比是错的:速度是程序的&quot;蛮事实&quot;,而某段代码&quot;有没有 bug&quot;其实取决于与之相关的人——开发者、用户、拥有者——如何界定对程序的预期。

**「方案」** 作者用亲身经历说明&quot;功能也可能是 bug&quot;:他曾花数天把 onboarding 流程改得更&quot;智能&quot;,隐藏了用户无权限操作的设置,结果收到&quot;我看不到 Y 设置但同事能看到&quot;的怪异 bug 报告,最终只能把改动作为&quot;修复 bug&quot;回滚。反向也成立:功能缺失同样是 bug,用户并不关心你是没实现还是没实现好,所以任何软件天生就是&quot;有 bug&quot;的。他承认存在明显崩溃、500 错误、编译器无法编译合法代码这类&quot;显然的 bug&quot;,但反驳道:社会建构的概念也有公认的极端案例,就像&quot;公平&quot;是建构的却不妨碍极端不公人人皆可辨认——关键在于这些案例之所以显然,是因为人们一致认同它是 bug,而非反过来,决定权仍在人。至于&quot;谁能定义 bug&quot;,取决于项目规模:小项目中开发者说了算;中等规模则由用户定义,开发者回一句&quot;这是 feature 不是 bug&quot;几乎无法说服任何用户;在大公司里,裁决权归于拥有者\(管理层\),正如经理定义什么叫&quot;已上线&quot;,他们还决定哪些用户更重要——企业大客户的意见往往压过免费用户。由此推出核心结论:bug-free 代码在概念上不可能,因为那要求开发者、老板与用户对程序应当如何完全达成一致,而这是人际协调的固有难题,与代码本身无关;即便用防错语言和超强的 AI 编写,程序仍会收到 bug 报告\(作者也观察到 AI 代理很少犯 off-by-one 这类低级错误,可压缩&quot;显然 bug&quot;那端的光谱\)。

**「启示」** bug 本质上是程序与其相关人群之间预期落差的产物,消灭 bug 只能是程度问题而非终点。理解这一点,既能让你在写出新 bug 时少些自责,也能对 AI 时代&quot;零缺陷软件&quot;的许诺保持清醒。

**标签**: `#software-engineering-philosophy`, `#bug-triage`, `#product-thinking`, `#developer-experience`, `#technical-essays`

---