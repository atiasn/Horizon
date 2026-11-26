---
layout: default
title: "Horizon Summary: 2026-11-26 (ZH)"
date: 2026-11-26
lang: zh
---

> 从 32 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [斯科特·Aaronson 发文回应矩阵乘法指数 9/4 声称，引发热议](#item-tech-news-1) ⭐️ 9.0/10
2. [1Password Security Incident](#item-tech-news-2) ⭐️ 8.0/10
3. [Much shorter version of GRH Lean verification from Anthropic](#item-tech-news-3) ⭐️ 8.0/10
4. [Ubuntu 安全更新响应缓慢引发批评，部分团队转向 Debian](#item-tech-news-4) ⭐️ 7.0/10
5. [《纽约时报》提醒摄影师暂勿更新 Photoshop,避免 AI 功能混入新闻照片](#item-tech-news-5) ⭐️ 7.0/10
6. [Google 发布 Cogentic 论文：AI 方法应用于整数分解与离散对数](#item-tech-news-6) ⭐️ 7.0/10
7. [Minecraft Java 版曝高危 RCE：恶意资源包字体可执行任意代码，官方暂无补丁](#item-tech-news-7) ⭐️ 7.0/10
8. [据报道三星与 SK 海力士将交叉许可采用长江存储 Xtacking 堆叠技术](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [法庭文件披露美商务部施压英特尔交出 10%股份](#item-finance-news-1) ⭐️ 8.0/10
2. [美国拟对中国、欧盟等 14 个贸易伙伴加征新关税](#item-finance-news-2) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [斯科特·Aaronson 发文回应矩阵乘法指数 9/4 声称，引发热议](https://scottaaronson.blog/?p=10379) ⭐️ 9.0/10

复杂性理论学者斯科特·Aaronson 发布了一篇题为&quot;The magnitude of what&\#x27;s now happening&quot;的博文，对一项重大进展作出反应，该博文与一项声称矩阵乘法指数为 9/4 的结果关联讨论。9/4（即 2.25）将显著优于长期保持的约 2.37 的上界，若经同行验证将是该领域数十年来的一次重要突破。目前博文完整内容和该结果的验证状态均未公开确认，具体主张是否成立仍不确定。该帖在 Hacker News 上引发了大规模讨论，评论数超过 1000 条。

hackernews · Kotlopou · 11月25日 19:11 · [社区讨论](https://news.ycombinator.com/item?id=50646108)

**「背景」** 矩阵乘法指数 ω 是理论计算机科学中的核心常数，刻画两个 n×n 矩阵相乘所需复杂度 O\(n^ω\) 的指数下限；此前长期已知的最优上界约为 2.37（Strassen 型算法一脉）。根据随帖公开的预印本《The matrix multiplication exponent is nine fourths》（标注 OpenAI，2026 年 11 月 24 日版本，LaTeX 源码托管于 openai/math 仓库），声称结果为 ω=9/4，即 2.25；Aaronson 本人的博文也指出，这些结果仍为指数低于 9/4 的矩阵乘法留有可能，且证明需要时间才能被充分理解。

**「影响」** 对理论和算法研究者而言，矩阵乘法指数若真降至 9/4，将影响依赖于矩阵乘法复杂度的算法设计与理论界对多项式乘法类问题的认知，但这一影响的前提是该声称经得起独立审视；在验证完成之前，相关工作应保持谨慎。

**「社区讨论」** 评论中出现了多种观点的交锋：用户 nickysielicki 承认这只是个人猜测，但认为目前没有证据表明 AI 实验室已攻破密码系统，并指出如此大的机构很难长期保密此类突破；用户 jsLavaGoat 则质疑从 AI 擅长先验数学推出它将&quot;解决&quot;其他科学领域的说法，认为数学在其他科学中的地位并不足以支撑这种推论。另有评论者（如 Nevermark）主张人类系统性低估了当前变化的规模，这更多是一种观点而非可验证的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://scottaaronson.blog/?p=10379">Shtetl-Optimized » Blog Archive » HOLY SHIT HOLY SHIT HOLY...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Computational_complexity_of_matrix_multiplication">Computational complexity of matrix multiplication - Wikipedia</a></li>
<li><a href="https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/README.md">math/preprints/The- matrix - multiplication - exponent -is...</a></li>

</ul>
</details>

**标签**: `#theoretical-computer-science`, `#matrix-multiplication`, `#complexity-theory`, `#artificial-intelligence`, `#ai-safety`

---

<a id="item-tech-news-2"></a>
### [1Password Security Incident](https://1password.com/blog/update-on-nov-2026-security-incident) ⭐️ 8.0/10

1Password discloses a November 2026 security incident, sparking extensive discussion about SaaS breach patterns, vault architecture risks, and follow-up phishing attacks.

hackernews · lxhrstn · 11月25日 17:18 · [社区讨论](https://news.ycombinator.com/item?id=50644817)

**标签**: `#security`, `#password-manager`, `#1password`, `#breach`, `#saas`

---

<a id="item-tech-news-3"></a>
### [Much shorter version of GRH Lean verification from Anthropic](https://github.com/lsernau/grh-lean) ⭐️ 8.0/10

A vastly shortened, human-readable Lean verification of Anthropic&\#x27;s GRH result is drawing heavy community discussion over whether AI-generated formal mathematics has become genuinely digestible.

hackernews · nb-t · 11月25日 21:48 · [社区讨论](https://news.ycombinator.com/item?id=50648050)

**标签**: `#formal-verification`, `#lean`, `#ai-for-mathematics`, `#large-language-models`, `#anthropic`

---

<a id="item-tech-news-4"></a>
### [Ubuntu 安全更新响应缓慢引发批评，部分团队转向 Debian](https://www.openwall.com/lists/oss-security/2026/11/25/9) ⭐️ 7.0/10

2026 年 11 月下旬，oss-security 邮件列表和 Hacker News（约 99 条评论）上出现了对 Ubuntu 安全补丁响应缓慢的集中批评。批评者指出 Ubuntu 未能及时发布安全更新，一些团队已因此将服务器镜像迁移到 Debian 等发行版。讨论还涉及 Ubuntu 的安全仓库更新有时滞后于 -updates 仓库的问题，这使仅订阅安全仓库的用户可能延迟获得修复。需要说明的是，此次报道基于社区讨论，尚无 Canonical 的官方回应或对延迟时长的具体量化数据。

hackernews · gslin · 11月25日 20:38 · [社区讨论](https://news.ycombinator.com/item?id=50647181)

**「背景」** 此次批评源于 Hanno Böck 于 11 月 25 日在 oss-security 邮件列表发帖，称 Ubuntu 对严重安全漏洞的响应速度近来令人担忧，例如 11 月 16 日披露的一个远程内存相关漏洞未能及时得到修复。讨论发生在安全社区邮件列表而非厂商公告中，因此帖中的观察属于社区反馈，尚非 Canonical 的官方回应或独立审计结果。

**「对 Ubuntu 服务器运维的影响」** 对依赖 Ubuntu 的组织而言，最直接的后果是关键内核漏洞的暴露窗口被拉长：高危 TCP 内核漏洞 CVE-2026-98432 由 Debian 在约一天内修复，而 Canonical 直到 11 月 3 日才作出响应，补丁当时仅位于测试通道、需要手动步骤安装，尚未进入 Ubuntu 22.04、24.04 和 26.04 LTS 的稳定更新源。这动摇了 Ubuntu Pro 和 ESM 付费订阅以“及时安全更新”为核心的承诺，讨论中已有管理员报告因此将服务器镜像从 Ubuntu 整体迁移到 Debian。运维上需注意：有用户报告部分安全修复会先进入 -updates 源而非 security 源，仅跟踪 security 源的 unattended-upgrades 可能漏掉修复，管理员应核实补丁实际所在仓库，并权衡是否手动应用测试版补丁及引入回归的风险。

**「社区讨论」** 有评论者称其团队因安全响应问题已将全部服务器镜像从 Ubuntu 迁移到 Debian，另一位用户也表示首次在选择通用 Linux 虚拟机时改用 Debian。不过有反驳意见指出，Ubuntu 等大型发行版投入大量时间做回归测试，而 Debian QA 资源有限，可能出现回归问题（并援引了一个 Debian bug 报告）；另有用户提到安全修复常先出现在 -updates 仓库而非安全仓库，因此已从仅自动更新安全仓库改为安装全部更新并承担风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/11/25/9">oss-security - Slow Ubuntu security response times</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/">oss-security mailing list - Openwall</a></li>
<li><a href="https://www.omgubuntu.co.uk/2026/11/ubuntu-fix-tcp-bug-criticism">Ubuntu users slam Canonical over late Linux TCP bug fix</a></li>
<li><a href="https://fosswire.org/news/canonical-delays-critical-linux-kernel-tcp-bug-fix-weeks-aft">Canonical delays critical Linux kernel TCP bug fix weeks ...</a></li>
<li><a href="https://www.linkedin.com/pulse/debian-patched-critical-kernel-bug-day-ubuntu-took-19-yadav-stvrc">Debian Patched a Critical Kernel Bug in a Day. Ubuntu Took 19 ...</a></li>

</ul>
</details>

**标签**: `#linux`, `#ubuntu`, `#security`, `#open-source`, `#distribution-maintenance`

---

<a id="item-tech-news-5"></a>
### [《纽约时报》提醒摄影师暂勿更新 Photoshop,避免 AI 功能混入新闻照片](https://www.theverge.com/ai-artificial-intelligence/1041227/the-new-york-times-warns-photographers-not-to-update-photoshop-over-ai-features) ⭐️ 7.0/10

据 The Verge 报道,《纽约时报》已提醒其摄影师暂勿更新 Adobe Photoshop,原因是新版中的 AI 功能会让 AI 生成内容与真实拍摄的新闻照片难以区分。该报的顾虑在于,Photoshop 的 AI 功能使

hackernews · rmason · 11月25日 21:18 · [社区讨论](https://news.ycombinator.com/item?id=50647673)

**「背景」** 《纽约时报》长期对新闻图片实行严格的编辑规范：照片仅允许裁剪和基本影调平衡，不得对画面内容做任何改动。据多家媒体报道，该报近日向自由摄影师发信，要求不要使用 Photoshop 2027 版本，原因是其中某些功能会&quot;以用户不易察觉的方式&quot;调用生成式 AI，从而可能在元数据中将照片标记为 AI 生成。这一限制是针对最新版更新做出的，并非 Adobe 所有版本。

**「影响」** 对新闻机构和职业摄影师而言，升级新版 Photoshop 的直接风险在于：即使只是用 AI 功能做了轻微修饰，图像文件也可能携带可被平台识别的 AI 编辑记录。Meta 已加入 C2PA 指导委员会，并借助 C2PA Content Credentials 在 Facebook、Instagram 和 Threads 上对 AI 图像进行标注；该标准得到 OpenAI、Google、Meta、Amazon 等公司支持，部分 AI 工具会用它记录图像的创建与编辑方式，而 Facebook 此前已出现将人工发布内容误标为 AI 的情况。因此，编辑类摄影团队在升级前应核实新版 AI 功能是否会写入此类凭据，或暂时停留在旧版本，以免真实新闻照片被平台贴上&quot;AI 生成&quot;标签而损害公信力。

**「社区讨论」** 在 Hacker News 讨论中,一位自称从事创意工具行业的评论者\(jjcm\)认为,从最终图像上几乎无法区分

<details><summary>参考链接</summary>
<ul>
<li><a href="https://petapixel.com/2026/11/24/new-york-times-prohibits-photographers-from-using-photoshop-2027/">New York Times Prohibits Photographers From Using Photoshop ...</a></li>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1041227/the-new-york-times-warns-photographers-not-to-update-photoshop-over-ai-features">The New York Times warns photographers not to update ...</a></li>
<li><a href="https://www.dpreview.com/news/new-york-times-adobe-photoshop-2027-restriction-ai/">The New York Times tells photographers not to use the latest ...</a></li>
<li>Meta Joins C2PA Steering Committee</li>
<li>Content Credentials | Verify Media Authenticity</li>
<li>Why facebook falsely labels human posts as ai</li>

</ul>
</details>

**标签**: `#AI ethics`, `#photography`, `#Adobe Photoshop`, `#content provenance`, `#journalism`

---

<a id="item-tech-news-6"></a>
### [Google 发布 Cogentic 论文：AI 方法应用于整数分解与离散对数](https://github.com/google-research/google-research/tree/master/cogentic_research_papers) ⭐️ 7.0/10

据报道，Google 于 2026 年 11 月 25 日通过其 google-research 仓库发布了 Cogentic 研究论文，内容涉及用 AI 方法处理整数分解、离散对数及相关数学问题。需要强调的是，目前没有可验证的论文细节或独立测量的结果，此报道主要来自 Hacker News 的讨论。其中整数分解结果是在通用数域筛（GNFS）基础上构建的，并未证明 GNFS 所依赖的启发式猜想，而是替换了依赖这些猜想的部分，付出了较大的复杂度代价。

hackernews · rgwohlbold · 11月25日 13:33 · [社区讨论](https://news.ycombinator.com/item?id=50642086)

**「整数分解与通用数域筛」** 整数分解是 RSA 公钥加密安全性的数学基础，目前最快的通用分解算法是通用数域筛（GNFS），其 L\_N\[1/3, \(64/9\)^\(1/3\)\] 的运行时间建立在若干未证明的启发式猜想之上。Google 声称的新算法以 L\_N\[1/3, 105\] 的期望时间“无条件”完成任意整数的完整素分解，即在不依赖未证明假设的前提下达到与 GNFS 相同的渐近指数，但常数项明显更大。据外部报道，该论文声称填补了整数分解领域一个存在 34 年的理论空白。

**「影响」** 整数分解和离散对数是 RSA 与离散对数类密码体制的数学基础，但就该论文目前的形态而言，其分解算法的渐进复杂度弱于已有的通用数域筛，因此暂不构成对现有密码体制的实际威胁；密码学从业者仍应关注后续是否出现能超越经典算法的经过验证的结果。

**「社区讨论」** 评论者 gukoff 指出该分解结果的形式令人意外：它没有证明 GNFS 依赖的三个未证启发式猜想，而是绕开并付出了复杂度代价，认为对 AI 数学证明的门槛已经很高。另有评论者 fidotron 转述来自其认为可信的人的传闻，称这只是更大突破的冰山一角，但这一说法未经证实；其他讨论还包括将其与 AlphaGo 的搜索空间突破相类比等观点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.rdworldonline.com/google-cogentic-ai-integer-factoring-bounds-lean-proofs/">Google’s Gemini 4 agent claims six math proofs in a day ...</a></li>
<li><a href="https://applescoop.org/story/did-ai-break-encryption-google-cogentic-factoring-openai-matrix-9-4">Did AI just break encryption? What Google&#x27;s factoring papers mean</a></li>
<li>Google&#x27;s Cogentic agent posts six math papers, led by a claimed proven L[1/3] bound for factoring integers | MLQ.ai</li>
<li>Google&#x27;s Cogentic: Six AI-Written Math Papers - CellCog</li>

</ul>
</details>

**标签**: `#mathematics`, `#machine-learning`, `#cryptography`, `#integer-factorization`, `#research`

---

<a id="item-tech-news-7"></a>
### [Minecraft Java 版曝高危 RCE：恶意资源包字体可执行任意代码，官方暂无补丁](https://github.com/bikini/minecraft2shell) ⭐️ 7.0/10

11 月 22 日公开的 minecraft2shell 漏洞显示，服务器资源包中特制的 TrueType 字体可触发 FreeType 2.14.3 及更早版本的原生越界写，已在 Java 版 26.3 Windows 客户端实现任意代码执行。受影响范围为 Java 版 1.20.5 至 1.21.10 以及 26.1 至 26.4 快照；1.20.4 及更早版本与基岩版不受影响。Mojang 目前仍在使用 lwjgl-freetype 3.4.3，尚未发布官方补丁；社区于 11 月 24 日发布了 m2sfix 1.0.0，可通过 Java agent 或 mod 的方式关闭字体 hinting 作为临时缓解。该漏洞附有 PoC 和社区临时修复 mod。

telegram · zaihuapd · 11月25日 12:46

**「背景」** Minecraft Java 版从 1.20.5 起改用 lwjgl-freetype（当前版本 3.4.3）以原生方式渲染字体，服务器可通过资源包向客户端下发 TrueType 字体文件，这使客户端直接暴露于 FreeType 库的字体解析漏洞。FreeType 2.14.3 近期已被披露存在多个内存越界问题（如 CVE-2026-50811 的越界读），而本次 minecraft2shell 利用的是其中危害更高的越界写。

**「影响与应对」** 在 Mojang 发布官方补丁之前，使用受影响版本（1.20.5 至 1.21.10、26.1 至 26.4 快照）的 Windows 玩家只要加入推送恶意资源包的服务器，就可能被在本机执行任意代码。投稿人与多方安全监测均建议立即采取行动：将客户端的&quot;服务器资源包&quot;选项设为禁用，或安装社区 11 月 24 日发布的 m2sfix 1.0.0（以 Java agent 或 mod 形式关闭字体 hinting）；服务器管理员也应暂停资源包推送。1.20.4 及更早版本与基岩版不受影响，无需处理。

**「社区提醒」** 投稿人提醒玩家在官方修复之前不要添加任何资源包，将多人游戏服务器的资源包权限设置为“禁用”，或安装社区临时修复 mod m2sfix。

<details><summary>参考链接</summary>
<ul>
<li>CVE-2026-50811: freetype - OX.Radar</li>
<li>CVE-2026-50811: FreeType Buffer Overflow Vulnerability - SentinelOne</li>
<li><a href="https://threatcluster.io/cluster/minecraft2shell-unpatched-freetype-rce-in-minecraft-java-via-7b380721">Minecraft2Shell: Unpatched FreeType RCE in Minecraft Java via ...</a></li>
<li><a href="https://www.minenest.com/801287/">Minecraft2Shell RCE in Minecraft Java Still Unpatched</a></li>
<li><a href="https://minecraft.pl/en/news/minecraft2shell-unpatched-rce-vulnerability-in-minecraft-java">Minecraft2Shell: Unpatched RCE Vulnerability in Minecraft Java</a></li>

</ul>
</details>

**标签**: `#security`, `#rce`, `#minecraft`, `#freetype`, `#vulnerability`

---

<a id="item-tech-news-8"></a>
### [据报道三星与 SK 海力士将交叉许可采用长江存储 Xtacking 堆叠技术](https://tech.ifeng.com/c/8yLRPKxQy4L) ⭐️ 7.0/10

据凤凰网报道，三星电子和 SK 海力士已通过交叉许可协议，同意在 3D NAND 闪存中采用长江存储 Xtacking 堆叠技术的部分内容，但三方均对此拒绝置评，报道本身也标注为未经证实的说法。Xtacking 的做法是把存储单元和 CMOS 控制电路分别制作在两片晶圆上，再通过键合工艺合二为一，两部分可各自独立生产与优化。Omdia 分析师认为，这一方式允许厂商自行生产存储阵列、把逻辑电路交给晶圆代工厂，从而采用更先进的制程。

telegram · zaihuapd · 11月25日 14:33

**「背景：什么是 Xtacking 堆叠技术」** Xtacking 是长江存储开发的 3D NAND 堆叠工艺：将存储单元阵列与 CMOS 控制电路分别制作在两片晶圆上，再通过键合工艺合二为一，使两部分可以独立生产和优化。Omdia 分析师指出，这种架构还允许厂商自行生产存储阵列、把逻辑电路交给晶圆代工厂以采用更先进制程，相比传统 NAND 制造工艺被认为有明显优势。

**「影响」** 若协议属实，这将意味着中国厂商的半导体专利技术首次进入全球两大 NAND 巨头的量产流程，但截至目前没有任何一方官方确认，读者应将其视为未经证实的行业传闻而非已落地的合作。

**标签**: `#semiconductors`, `#3D-NAND`, `#Xtacking`, `#memory-industry`, `#china-tech`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [法庭文件披露美商务部施压英特尔交出 10%股份](https://www.wired.com/story/inside-trumps-demands-to-another-chips-ceo/) ⭐️ 8.0/10

据 WIRED 援引法庭文件报道，2025 年 8 月美国商务部律师在电话中警告英特尔董事会，若拒绝交出 10%股份将面临&quot;无法预测的后果&quot;；数日后英特尔交出股份，美国政府未付款即获得这批现值约 110 亿美元的股权。

telegram · zaihuapd · 11月25日 13:25

**「背景」** 2025 年 8 月，美国政府宣布取得英特尔 10% 的股份且未支付对价，此举当时已公开，属特例：政府通常不直接持股大型上市公司。据《纽约时报》报道，这届政府已通过商务部、国防部等机构在多家企业持有类似股权，合计价值数十亿美元，此次曝光的施压细节来自法庭文件。

**「影响」** 这一施压细节凸显美国政府对大型芯片企业前所未有的直接干预，可能引发市场对半导体行业公司治理和政府-企业关系的新担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/07/13/business/economy/trump-equity-stakes-ai.html">Trump Administration Is Snapping Up Stakes in Private Companies.</a></li>

</ul>
</details>

**标签**: `#Intel`, `#US government equity stake`, `#semiconductors`, `#industrial policy`, `#corporate governance`

---

<a id="item-finance-news-2"></a>
### [美国拟对中国、欧盟等 14 个贸易伙伴加征新关税](https://www.cnbc.com/2026/11/25/us-tariffs-trump-section-301.html) ⭐️ 8.0/10

据 CNBC 报道，美国政府拟依据 1974 年《贸易法》第 301 条，对中国、欧盟、日本、印度等 14 个贸易伙伴加征新关税，税率按国别设定，相关伙伴已收到通知。其中中国商品将在 2018 年已加征的 25%基础上再加征 20%，若中方未遵守 2025 年 10 月在韩国釜山达成的贸易休战协议，税率还可能升至 40%。

telegram · zaihuapd · 11月25日 13:59

**「背景」** 第 301 条是美国《1974 年贸易法》中允许政府针对“不公平贸易行为”单边加征关税的条款，美方称此次针对的是依靠补贴形成产能过剩、以低价冲击美国生产商的制造业产品；除中国外，新关税不与现有关税叠加，也不会超过对等贸易框架协议中公布的税率。

**「影响」** 若措施落地，这 14 个伙伴的输美出口企业将面临更高关税成本，其中中国出口商的额外税负最重。

**标签**: `#tariffs`, `#US trade policy`, `#Section 301`, `#US-China trade`, `#global trade`

---