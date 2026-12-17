---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 40 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [Linux 自 v4.20 起几乎所有内核曝出本地提权漏洞](#item-tech-news-1) ⭐️ 9.0/10
2. [Apple 修复 iOS 摄像头权限绕过漏洞 CVE-2026-86990：拒绝授权后应用仍可访问相机](#item-tech-news-2) ⭐️ 8.0/10
3. [谷歌宣布面向网络防御的前沿模型 Gemini Titanium](#item-tech-news-3) ⭐️ 8.0/10
4. [美国四州总检察长起诉中美 AI 公司，要求强制独立安全监管](#item-tech-news-4) ⭐️ 8.0/10
5. [Oracle 修复潜伏 24 年的免登录远程代码执行漏洞 Oracle24Shell](#item-tech-news-5) ⭐️ 8.0/10
6. [吉林大学两团队刷新超导转变温度纪录，成果同期登《自然》](#item-tech-news-6) ⭐️ 8.0/10
7. [加拿大 C-22 法案据称已通过，Windscribe 宣布退出加拿大](#item-tech-news-7) ⭐️ 7.0/10
8. [热帖称影子图书馆 Anna&\#x27;s Archive 走向终结，细节尚未证实](#item-tech-news-8) ⭐️ 7.0/10
9. [Google 发布 Gemini Live 1 与 Gemini Live Duplex 1 实时语音模型](#item-tech-news-9) ⭐️ 7.0/10
10. [Redis 确认系统遭入侵：26 个客户数据库备份共 8.4 MB 被窃取](#item-tech-news-10) ⭐️ 7.0/10
11. [AI undermines decades of research on effective problem solving](#item-tech-news-11) ⭐️ 7.0/10
12. [美光与苹果扩大合作，2028 年起在美国本土生产调制解调器用 LPDDR5X 内存](#item-tech-news-12) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Linux 自 v4.20 起几乎所有内核曝出本地提权漏洞](https://seclists.org/oss-sec/2026/q4/1214) ⭐️ 9.0/10

安全研究人员在 oss-security 邮件列表披露了一个影响自 v4.20 以来几乎所有 Linux 内核的本地提权漏洞，并附带了开箱即用的可用 PoC。披露时主线内核尚无通用修复版本，但据用户报告，Fedora 已率先发布修复：Fedora 44 用户升级到 kernel-7.3.9-200 后该利用脚本不再生效。据披露讨论中的说明，Android 不受影响，BSD 系统是否受影响尚无相关信息。

hackernews · MarcScott · 12月17日 00:04 · [社区讨论](https://news.ycombinator.com/item?id=50928210)

**「背景」** kTLS 是 Linux 内核提供的 TLS 模块，在内核态处理 TLS 加解密；页缓存（page cache）则是内核为文件内容在内存中维护的缓存，系统读取文件时通常直接来自这份缓存。Dirty Wrap 的根源正是 kTLS 能够改写自己仅有读权限的文件的页缓存内容，因此无特权本地用户即使对文件没有写权限，也能篡改只读文件在内存中的缓存副本，进而获得 root 权限。

**「影响与应对」** 任何能在受影响机器上运行代码的本地非特权用户都可能提权获得 root 权限（CVE-2026-43284），Ubuntu、RHEL、Fedora、Debian、CentOS 等主流发行版均在波及范围内。管理员应尽快通过发行版渠道更新内核包：修复由各发行版自行打包发布、进度不一，截至报道时 Debian 的 unstable 分支和 trixie 安全更新已包含修复，而 bookworm 的软件包仍被标记为受影响；另有社区用户报告在 Fedora 44 上升级到 kernel-7.3.9-200 后该漏洞的 PoC 不再有效，可作为已修复版本的参考。

**「社区讨论」** 评论中最有实质性的争论围绕内核网络栈的内存安全设计：pkoiralap 质疑为何允许 TLS 模块修改只读页缓存的写权限，并主张将网络栈从内核空间移到用户空间，neerajsi 则形容网络栈和文件系统虽然极快，却以&\#x27;抛接飞刀&\#x27;般的方式随意操作虚拟内存内部机制。另有用户指出该漏洞属于相当严重的本地提权、PoC 开箱即用且主线修复尚未发布，并推荐了 agus.red/DirtyWrap 的技术分析文章。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seclists.org/oss-sec/2026/q4/1214">oss -sec: CVE-2026-145930 &quot; Dirty Wrap &quot;: Linux privilege escalation ...</a></li>
<li><a href="https://agus.red/DirtyWrap">Dirty Wrap : any user becomes root through kTLS</a></li>
<li><a href="https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html">New Linux &#x27; Dirty Wrap &#x27; Exploit Lets Unprivileged Users Gain Root...</a></li>
<li><a href="https://www.wiz.io/blog/dirty-frag-linux-kernel-local-privilege-escalation-via-esp-and-rxrpc">Dirty Frag ( CVE -2026-43284) Linux Privilege Escalation | Wiz Blog</a></li>
<li><a href="https://www.linkedin.com/posts/tahasoltani766_linux-cybersecurity-infosec-activity-7460319861743902720-YQSO">Dirty Frag Linux Kernel Privilege Escalation Vulnerability | LinkedIn</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#privilege-escalation`, `#vulnerability`, `#exploit`, `#systems-security`

---

<a id="item-tech-news-2"></a>
### [Apple 修复 iOS 摄像头权限绕过漏洞 CVE-2026-86990：拒绝授权后应用仍可访问相机](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

一篇安全分析文章披露了 CVE-2026-86990：在 iOS 上，即使用户在系统弹窗中点击“不允许”，应用仍能绕过权限检查访问摄像头。据该文章（经 Hacker News 评论转引其原文）说明，Apple 已于 2026 年 10 月 26 日在 iOS 与 iPadOS 27.2、26.7.2 和 18.7.11，macOS 27.2 与 26.7.2，以及 visionOS 27.2 中修复该漏洞。这是一个已披露并已修补的漏洞，而非仅是厂商计划：修复前，运行旧版本系统的 iPhone、iPad、Mac 与 Vision Pro 用户面临应用在被明确拒绝授权后仍启动摄像头采集画面的风险。仍在旧版本上的用户应尽快升级到上述已修复版本。

hackernews · MrFinch · 12月16日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50924548)

**「iOS 相机权限机制」** iOS 的隐私设计要求应用在访问摄像头前必须通过系统弹窗获得用户明确授权，用户点按“不允许”后，系统应当阻止该应用读取摄像头数据，状态栏的绿点则用于提示摄像头正处于使用状态。这一“授权弹窗加状态指示灯”的机制是用户判断应用是否越权使用摄像头的主要依据，也是此次权限绕过问题所涉及的核心环节。

**「影响与应对」** 在 2026 年 10 月 26 日的修复发布之前，即使用户点击“不允许”，应用仍可绕过授权访问摄像头，拒绝授权的用户此前存在被未经同意拍摄或监视的实际风险。受影响用户应尽快将设备升级到 iOS/iPadOS 27.2、visionOS 27.2 等当日发布的系统更新以消除该绕过——Apple 在这批更新中同时修复了覆盖 iOS、macOS、watchOS 等平台的 329 个安全漏洞；仍停留在旧版本的设备将继续暴露于该权限绕过风险之下。

**「社区讨论」** 讨论中最受关注的是摄像头绿色指示灯的可靠性：一位自称曾在 Apple FaceTime 团队工作的评论者回忆称，指示灯显示权限由调用相机的应用掌控，具备该权限级别的进程可在绿灯不亮的情况下使用摄像头（属个人回忆，未经证实）；另一条高关注评论对指示灯并非由硬件强制执行表示惊讶，并引用 Apple 的 Secure Exclaves 资料称只有部分新款设备（评论中提及 iPhone 18 和 Duo）强制执行该指示。还有用户报告了类似异常——未授权定位的应用似乎仍能判断其所在国家、在 Instagram 中点击亚马逊广告后即使选择“不允许”应用仍被打开——怀疑权限系统存在范围更广的问题，但这些均属未经证实的个人经历。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.apple.com/en-us/149230">About the security content of iOS 27.2 and iPadOS 27.2</a></li>
<li><a href="https://support.apple.com/en-us/149526">About the security content of visionOS 27.2 - Apple Support</a></li>
<li><a href="https://tech.yahoo.com/cybersecurity/articles/apple-patches-329-security-flaws-170852486.html">Apple Patches 329 Security Flaws Across All Major Platforms ...</a></li>

</ul>
</details>

**标签**: `#iOS`, `#security-vulnerability`, `#CVE`, `#privacy`, `#camera-permissions`

---

<a id="item-tech-news-3"></a>
### [谷歌宣布面向网络防御的前沿模型 Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 8.0/10

谷歌通过官方博客宣布推出 Gemini Titanium,一款面向网络防御\(cyber defense\)场景的前沿 AI 模型。目前公开材料仅确认了发布这一消息,未披露模型规模、能力细节、可用时间或访问条件,因此其宣称的防御能力仍属厂商声明,而非经独立验证的已交付能力。由于访问与管控方式在现有材料中未有说明,该模型将如何向安全从业者开放尚不明确。

hackernews · acossta · 12月16日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50921547)

**「背景」** 据 CNBC 报道，Google 将把 Gemini Titanium 的访问权限限制在一小群合作伙伴手中，并通过其收购的网络安全公司向客户提供该模型的能力，这种“受限访问”模式正是社区讨论的焦点——此前多家厂商（包括 Z.ai 的 GLM 系列）也已对网络安全相关模型实施申请审核制。9to5Google 指出，这是 Google 继本月发布 Nano Banana 3 和 Lyria 4 之后又一款前沿模型，延续了其按领域细分发布专用模型的策略。

**「对安全从业者的影响：受限访问与覆盖范围争议」** Gemini Titanium 仅通过 Fairwind Beacon 这一需额外审查和最严格安全控制的专属层向经批准的伙伴和关键基础设施客户开放（tool-3-2、tool-3-1），这意味着普通开发者、初创团队和非企业用户无法直接使用。社区评论者指出，此类门槛使安全模型的实际受益者集中于大型机构，小型团队难以获得日常价值，且申请和审查机制可能连安全相关的一般用例也一并拦截；另有评论者质疑将逆向工程归为比渗透测试更危险的分类是否合理，因为快速解析恶意脚本正是防御者最需要的能力。受影响的安全团队可关注该访问政策是否会扩展，并评估用现有可公开获取的通用模型替代。

**「社区讨论」** 评论区的实质性质疑集中在风险分级与访问门槛上:有读者认为发布页把逆向工程列为比渗透测试更危险的能力很反常,因为快速解析恶意脚本正是防御者的核心需求,并猜测这可能是营销表述的偏差;另一位评论者则称,连 Z.ai 的 GLM 系列也开始对安全相关用途设置申请审核门槛。多名评论者据此担忧这类受限访问模式会把小型创业团队和非企业开发者排除在外,有人追问所谓&quot;可信客户&quot;的范围,担心模型最终只服务于情报机构等少数对象,而非需要保护自有应用普通企业。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html">Google unveils Gemini Titanium cybersecurity AI model - CNBC</a></li>
<li><a href="https://9to5google.com/2026/12/16/gemini-titanium/">Gemini Titanium is Google’s new frontier cybersecurity model</a></li>
<li><a href="https://www.unite.ai/google-restricts-gemini-titanium-access-to-vetted-cyber-defenders/">Google Restricts Gemini Titanium Access to Vetted Cyber Defenders</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>

</ul>
</details>

**标签**: `#google-gemini`, `#ai-cybersecurity`, `#dual-use-ai`, `#model-access-gating`, `#security-defense`

---

<a id="item-tech-news-4"></a>
### [美国四州总检察长起诉中美 AI 公司，要求强制独立安全监管](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 8.0/10

2026 年 12 月 16 日（周三），美国罗德岛、肯塔基、新墨西哥、新罕布什尔四州总检察长在罗德岛联邦地区法院起诉 Anthropic、OpenAI、Meta、谷歌母公司 Alphabet、SpaceX，以及阿里巴巴、DeepSeek、月之暗面、智谱等多家中美 AI 公司，指其竞相开发更先进模型却未妥善处理既有安全问题。四州寻求法院强制实施独立安全监管、认定公司须为模型造成的损害承担责任并保护举报人，同时申请初步禁令，要求在美国公司“证明其系统足够安全”之前禁止其训练或发布前沿模型——禁令针对的是美国公司，而非同案被告的中国公司。原告主张 AI 公司不应“充当自身的安全检查员”，竞争压力不能成为危害公共安全的理由。此案目前仍处于起诉阶段，上述内容均为原告诉求，法院尚未作出任何裁决；该消息经 Telegram 聚合渠道转引 CNBC 报道，诉讼走向与细节有待进一步核实。

telegram · zaihuapd · 12月16日 15:33

**「背景」** 在美国法律中，州总检察长是各州的最高法律官员，可代表本州居民就涉嫌危害公共安全的企业行为提起民事诉讼，这类诉讼过去常被用于追究科技公司的责任。四州申请的初步禁令属于案件全面审理前的临时救济，法院批准门槛很高，截至报道发布时它只是刚递交的诉讼请求，尚无任何法院作出裁定。据《卫报》与 BBC 报道，四州在诉状中将前沿 AI 与核武器相类比，称其为可能伤害人类的“超危险”（ultrahazardous）活动，并将儿童与公共安全风险列为核心依据。

**「影响」** 此案最直接的后果取决于法院是否批准原告申请的加急初步禁令：一旦获批，OpenAI、Anthropic、谷歌、Meta 和 SpaceX 将被要求暂停训练或发布其最先进模型，直至证明系统安全，并接受法院指定的安全监督员和强制性事故披露要求，依赖这些前沿模型的企业和开发者可能面临新模型获取节奏的延迟。目前禁令尚未生效，各被告需在罗德岛联邦地区法院应诉；且根据起诉内容，暂停训练的要求仅针对美国公司，被一同列为被告的阿里巴巴、DeepSeek、月之暗面和智谱不在该禁令请求范围内。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/us-news/2026/dec/16/states-lawsuit-ai-child-safety">Four states sue US and Chinese AI giants in demand for safety ...</a></li>
<li><a href="https://www.bbc.com/news/articles/c3pw4glkp202o">US states sue OpenAI , Anthropic and Google to stop &#x27;ultrahazardous...</a></li>
<li><a href="https://www.zerohedge.com/ai/states-sue-halt-frontier-ai-saying-unreleased-models-have-already-slipped-their-leashes">States Sue To Halt Frontier AI , Saying Unreleased Models Have...</a></li>
<li><a href="https://www.axios.com/2026/12/16/state-lawsuit-openai-anthropic-ai">States sue OpenAI, Anthropic, other top companies to halt frontier AI</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#AI regulation`, `#litigation`, `#frontier models`, `#tech policy`

---

<a id="item-tech-news-5"></a>
### [Oracle 修复潜伏 24 年的免登录远程代码执行漏洞 Oracle24Shell](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle 在 2026 年 12 月关键补丁更新（Critical Patch Update）中修复了 Oracle Database XML DB 组件的高危漏洞 CVE-2026-127507（代号 Oracle24Shell），据称该缺陷已存在约 24 年。漏洞由解析 HTTP 认证头时的整数下溢引发越界写入，攻击者无需任何账号即可经网络在服务器上执行系统命令，CVSS 评分为 9.8，且除 Web 接口外还能通过默认 1521 端口的数据库监听器触发，且不会留下常规的登录失败审计记录。受影响版本为 19.3 至 19.32、21.3 至 21.24 以及 23.4.0 至 23.26.3（含 Free 版），安全团队建议将 19c 与 23ai 分别升级至 19.33 和 23.26.4 及以上版本、21c 安装 12 月补丁；官方已不再为 9.2、10.2 等停止支持的版本提供常规补丁。目前尚无明确的在野利用证据，但相关技术分析与第三方利用代码已经流出，管理员应尽快更新并收紧 1521 端口的访问范围。

telegram · zaihuapd · 12月16日 16:25

**「背景」** XML DB 是内置于 Oracle 数据库、为其提供 HTTP/Web 服务能力的组件，而 1521 端口是 Oracle 数据库默认开启的监听器端口，两者在标准部署中普遍存在，因此该缺陷无需任何特殊配置即可被外部触达。该漏洞由安全团队 Xint 在数据库默认配置中发现（CVE-2026-127507），其公开技术分析将根因定位为认证头解析函数 qmhParseAuth 中的 16 位长度值下溢，最终导致一次单字节的越界写入。

**「数据库管理员需尽快升级并收紧 1521 端口访问」** 运行受影响版本（19.3–19.32、21.3–21.24、23.4.0–23.26.3，含 Free 版）Oracle Database 的组织面临无需任何凭据即可远程执行系统命令的现实风险：CVE-2026-127507 目前 EPSS 低于 1%、尚未列入 KEV，但公开渠道已收录 6 个利用代码，补丁窗口十分紧迫。管理员应将 19c 升级至 19.33 及以上、23ai 升级至 23.26.4 及以上，并为 21c 安装 12 月关键补丁，同时收紧对 1521 端口的网络访问以封堵监听器攻击路径。暂时无法升级的系统可参照 Lupovis 的测试，对 HTTP 路由部署 WAF 规则作为临时虚拟补丁；而 9.2、10.2 等已停止支持的老版本拿不到官方补丁，只能升级到受支持版本或严格限制网络访问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://xint.io/blog/oracle24shell-remote-code-execution">Oracle 24 Shell : A 24-Year-Old Pre - Authentication RCE in Oracle...</a></li>
<li><a href="https://github.com/dinosn/CVE-2026-127507">GitHub - dinosn/ CVE - 2026 - 127507 : CVE - 2026 - 127507 Oracle 24 Shell ...</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-127507">CVE-2026-127507 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://www.tenable.com/blog/oracle24shell-cve-2026-127507-frequently-asked-questions-about-remote-code-execution">Oracle24Shell (CVE-2026-127507): Oracle DB FAQ | Tenable®</a></li>
<li><a href="https://www.lupovis.io/blog/oracle24shell-cve-2026-127507-what-we-know-virtual-patch">Lupovis - Blog | Oracle24Shell (CVE-2026-127507): what we ...</a></li>

</ul>
</details>

**标签**: `#security`, `#Oracle Database`, `#remote code execution`, `#vulnerability disclosure`, `#patching`

---

<a id="item-tech-news-6"></a>
### [吉林大学两团队刷新超导转变温度纪录，成果同期登《自然》](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

吉林大学物理学院刘广韬和黄晓丽两个团队在氢基超导领域分别独立观测到 270K 及以上的超导转变，刷新此前纪录，两篇独立论文同期发表于《自然》。刘广韬团队基于马琰铭院士的设计思路与刘寒雨教授的理论预测，在高压下制备出笼型富氢化合物 LaSc₂H₂₄，并在十余组样品中重复观测到 270K 以上的超导转变。黄晓丽团队证实立方结构 La-Sc-H 体系在高压下同样实现 270K 及以上的超导转变，并通过氢氘同位素替换实验（转变温度降低约 72K）验证了氢原子振动的关键作用。报道未给出所需压强等关键实验细节，该成果属于高压凝聚态物理范畴，距离实际应用尚有距离。

telegram · zaihuapd · 12月17日 00:46

**「背景」** 氢基（富氢）超导体是近年高温超导研究的前沿方向：氢原子质量轻、振动频率高，理论上可在接近室温的温度产生超导转变，但通常需要百万大气压（兆巴）级的极端高压才能形成稳定结构，此类材料也因此长期停留在理论预测与少量实验验证阶段。LaSc₂H₂₄ 正是先由理论计算预言的候选材料——基于 CALYPSO 结构预测方法与第一性原理模拟的研究曾计算出其笼型结构（含 H₂₄ 与 H₃₀ 笼）在约 167 GPa 下超导转变温度可高达 316 K，并指出 La-Sc-H 三元体系有望催生更多高温超导体。吉林大学两个团队此次的实验成果正是对这类理论预测的独立实验验证。

**「对相关领域的影响」** 此次 270K 及以上的转变温度将此前约 250 K（约 150 GPa 高压下的镧十氢化物）的公认纪录进一步推高（tool-3-1）。不过这些转变仍在极端高压条件下实现，材料目前无法在常压环境下使用，对超导电子器件或电力应用尚无直接可操作性；其对领域的实际意义在于为室温常压超导材料的理论设计（如氢振动主导的机制）提供新验证路径。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://icfs.jlu.edu.cn/info/1172/3237.htm">Predicted Hot Superconductivity in LaSc2H24 Under Pressure...</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC11214075/">Predicted hot superconductivity in LaSc2H24 under pressure - PMC</a></li>
<li><a href="https://en.wikipedia.org/wiki/Room-temperature_superconductor">Room- temperature superconductor - Wikipedia</a></li>
<li><a href="https://arxiv.org/pdf/1812.01561">Superconductivity at 250 K in lanthanum hydride under high pressures</a></li>

</ul>
</details>

**标签**: `#超导`, `#凝聚态物理`, `#富氢化合物`, `#高压物理`, `#材料科学`

---

<a id="item-tech-news-7"></a>
### [加拿大 C-22 法案据称已通过，Windscribe 宣布退出加拿大](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

据 Hacker News 上一则“Tell HN”帖子及加拿大公民自由协会（CCLA）的说法，加拿大已通过 Bill C-22，允许政府不经司法授权、且以保密方式强制任何数字服务——包括即时通讯应用、智能家居设备、笔记本电脑和手机——在产品中内置监控能力，记录用户位置、交互对象和所用应用并保存最长 6 个月。加拿大 VPN 服务商 Windscribe 随即在其博客宣布不遵守该法并退出加拿大市场。源帖还称该法案遭到加拿大立法机构所有反对党的反对。需要注意的是，法案的具体条款与通过状态目前仅见于倡导组织和未经核实的社区帖子，尚无法依据现有证据独立确认。

hackernews · slopinthebag · 12月16日 23:44

**「背景」** C-22 全称为《2026 年合法访问法》\(Lawful Access Act, 2026\),于 2026 年 3 月 12 日在加拿大众议院完成一读,同年 6 月 18 日通过三读;据宪法自由司法中心报道,参议院已于 12 月 14 日在未经记名投票的情况下接受了联邦政府修订后的版本,该组织称关键的隐私保障条款在这一过程中被放弃。“合法访问”\(lawful access\)立法指要求服务提供商在产品中预置执法可调用的监控或数据获取能力,此类强制接入机制长期以来在隐私与安全层面引发争议。

**「影响」** 若法案条款如所述生效，在加拿大运营的数字服务可能被秘密要求内置监控能力；对普通用户而言最直接的后果是服务可用性变化——Windscribe 已宣布退出加拿大，其加拿大用户需要迁移到其他 VPN 服务。在加拿大运营或拥有加拿大用户的服务提供商也需要评估自身是否会被此类命令覆盖。

**「社区讨论」** Windscribe 创始人 Yegor 在评论区称，C-22 于 2026 年 3 月提出，并在媒体和公众几乎无关注的情况下走完众议院和参议院程序，呼吁人们更早跟踪政府立法动向。另有评论者援引《加拿大权利与自由宪章》第 8 条（免受不合理搜查或扣押）预计法案最受争议的条款将面临宪法挑战，还有人引用美国 AT&amp;T 和 Verizon 的 CALEA 窃听系统曾遭中国支持的 Salt Typhoon 入侵的报道，论证此类强制接入能力本身会构成攻击面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.parl.ca/DocumentViewer/en/45-1/bill/C-22/first-reading">Government Bill (House of Commons) C-22 (45-1) - First ...</a></li>
<li><a href="https://www.parl.ca/DocumentViewer/en/45-1/bill/C-22/third-reading">Government Bill (House of Commons) C-22 (45-1) - Third ...</a></li>
<li><a href="https://www.jccf.ca/parliament-passes-sweeping-surveillance-bill-after-federal-government-rejects-key-privacy-safeguards/">Parliament passes sweeping surveillance bill after federal ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#surveillance`, `#legislation`, `#security`, `#canada`

---

<a id="item-tech-news-8"></a>
### [热帖称影子图书馆 Anna&\#x27;s Archive 走向终结，细节尚未证实](https://annas-archive.gl/) ⭐️ 7.0/10

2026 年 12 月 16 日，Hacker News 出现一篇题为「The end of Anna&\#x27;s Archive」的热帖，指向 annas-archive.gl，传递出这一被研究人员和普通读者广泛使用的影子图书馆聚合服务已经终结的信号，帖子获得 2,518 分和 616 条评论。但该条目仅为一个裸链接，标题未经任何独立证实，也未附带技术细节，因此关停的确切原因与实际范围（主站、镜像还是数据集）目前无法确认。

hackernews · jarboot · 12月16日 18:58 · [社区讨论](https://news.ycombinator.com/item?id=50924202)

**「背景」** Anna&\#x27;s Archive 是由化名“Anna”的运营者在 2022 年执法部门查封 Z-Library 后不久上线的开源影子图书馆搜索引擎，用于聚合检索多个影子图书馆的资源，长期被研究人员和普通读者广泛使用。此次终结并非毫无前兆：2025 年底，Spotify 等音乐公司在美国纽约南区联邦地区法院对 Anna&\#x27;s Archive 提起诉讼，案件最初被封存，2026 年 1 月 16 日法官下令解封；Spotify 方面赢得法院命令，导致其 .org 主域名被停用。

**「潜在影响」** 若消息属实，依赖该站聚合获取论文与图书的研究者和读者将需要转向其他入口；评论中有人推荐 Z-Library、LibGen、open-slum.org 以及 WeLib（welib.gl）等替代站点，但这些替代服务的覆盖程度仅基于个人使用经验，未经核实。对关注数据保存的用户而言，评论显示部分数据集副本由个人服务器做种保存，其能否长期留存取决于此类志愿者的持续参与。

**「社区讨论」** 评论中最具体的经验来自用户 davem8：他约一年前花费约 11,000 欧元购置一台配备 18 块 22TB 硬盘的 Dell R740xd2 服务器，下载并做种 Sci-Hub、Z-Library、LibGen 杂志等数据，每月电费约 100 欧元，并表示如今服务消失后庆幸自己提前做了保存。robtherobber 则批评 Anna&\#x27;s Archive 的种子分类过于粗糙（其中包含他不愿托管的内容），导致自己放弃参与做种；另有用户推荐 open-slum.org，rzk 引用 Anna&\#x27;s Archive 2025 年博客称 WeLib 是新加入的同类服务，DavidPiper 还借用 David Graeber 关于非正式地下系统的论述，认为当官方体系供给不足时此类系统不可避免。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna &#x27; s Archive - Wikipedia</a></li>
<li><a href="https://arstechnica.com/tech-policy/2026/01/annas-archive-said-spotify-scrape-didnt-cause-domain-suspension-it-was-wrong/">Spotify won court order against Anna ’ s Archive , taking down .org...</a></li>

</ul>
</details>

**标签**: `#shadow libraries`, `#open access`, `#digital preservation`, `#torrents`, `#copyright`

---

<a id="item-tech-news-9"></a>
### [Google 发布 Gemini Live 1 与 Gemini Live Duplex 1 实时语音模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google 发布了 Gemini Live 1（gemini-live-1）和 Gemini Live Duplex 1（gemini-live-duplex-1）两款实时语音模型。Gemini Live 1 面向生产环境，供开发者在 Google AI Studio 和 Gemini API 中升级语音代理；Gemini Live Duplex 1 可在 Google AI Studio 中直接体验（如压力测试提案、共享屏幕获取实时反馈），也可通过 Live Interactions API 的 WebRTC 和 WebSocket 接入构建，支持异步工具调用和 Google Search 检索增强。两款模型现已可用，开发者文档、模型对比指南和定价已一并公布。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**「双工实时语音的背景」** 双工\(duplex\)实时语音模型与传统的“语音识别→文本生成→语音合成”串行流水线不同:模型在发声的同时持续监听用户音频,因此能处理自然打断、停顿和语气变化,这是构建低延迟对话式语音代理的关键前提。Google 此前已通过 Gemini Live API 提供实时语音交互能力,本次发布的 gemini-live-1 与 gemini-live-duplex-1 是对这类既有实时语音能力的迭代,而非范式转变。

**「开发者影响」** 开发者现在可以立即在实际项目中采用这两个已正式可用的模型:现有生产语音代理可升级到 gemini-live-1,而需要边听、边看、边说的全双工场景\(含屏幕共享实时反馈\)可通过 Live Interactions API 的 WebRTC/WebSocket 接口调用 gemini-live-duplex-1,并配合异步工具调用和 Google Search grounding 构建语音代理。部署时需注意兼容性与已知问题:Duplex 1 主要针对英语优化\(支持 2000+ 种语音\),基于 Gemini 3 Pro,上下文窗口最高 64K token;早期试用者报告了音频输出滞后于屏幕文字数句、以及扬声器外放时模型无法区分自己声音的情况,建议开发调试时使用耳机并测试长时间会话的延迟表现。

**「社区反馈」** 有用户试用了 AI Studio 中的 gemini-live-duplex-1，报告称几分钟后音频开始滞后，屏幕上的文字转写比听到的语音超前几句，希望这只是 AI Studio 的界面问题；另有用户试用 gemini-live-1 后评价“似乎不错”。还有用户发现一个有趣的测试现象：用外接麦克风和扬声器开最大音量时，Gemini 会与自己对话，虽能识别问题却无法隔离自己的声音。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-live-duplex-1/">Gemini Live Duplex 1 - Model Card — Google DeepMind</a></li>
<li><a href="https://aistudio.google.com/docs/models/gemini-live-duplex-1">Gemini Live Duplex 1 - Gemini API | Google AI Studio</a></li>

</ul>
</details>

**标签**: `#google-gemini`, `#voice-agents`, `#realtime-api`, `#AI-models`, `#speech`

---

<a id="item-tech-news-10"></a>
### [Redis 确认系统遭入侵：26 个客户数据库备份共 8.4 MB 被窃取](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis 通过官方博客确认其开发系统发生安全入侵事件，攻击者窃取了 26 个客户数据库的备份，总计数据量仅 8.4 MB。官方公告明确了受影响的数据库数量和泄露数据的体量，但据现有信息未说明泄露备份的具体内容或受影响客户的名单。这是 Redis 对该事件的正式披露，相关调查与后续措施尚未在源材料中详细说明。

hackernews · wondersky · 12月16日 18:45 · [社区讨论](https://news.ycombinator.com/item?id=50923985)

**「背景」** Redis 是一种被广泛部署的内存键值数据库，除开源软件外，Redis 公司还提供托管存储服务，客户的数据库备份由官方代为管理，这正是此次数据泄露涉及的部分。多家安全公司报告称，攻击者于 12 月 16 日前后劫持了两名 Redis 工程师的 GitHub 账号，并向 Redis 的九个代码仓库推送了可转储密钥的工作流，指向此次入侵是通过工程师的代码开发与 CI 系统发起的，而非直接攻击数据库本身。

**「受影响用户需关注发布完整性核查与访问令牌权限设计」** 使用 Redis 托管服务的客户应关注官方对 2026 年 12 月 14 日事件的后续通报：Redis 表示尚未确认其软件包或容器镜像被篡改，但对历史发布的核查尚未完成，因此通过官方渠道下载 Redis Software 的用户需留意更新，并在复查结束后及时评估是否需要轮换凭据或验证部署完整性。此外，该事件中攻击者利用被窃取的 GitHub 令牌访问了客户备份，社区讨论指出应将访问令牌的权限进一步细化——例如限制可读取的数据量，而非仅区分读写和有效期。

**「社区讨论」** 有评论者（koolba）提出，8.4 MB 这一极小的窃取量说明访问令牌可能需要增加新的权限维度——例如限制可读取的数据量，正如已有的读写分离和时限控制。另有评论者（Lucasoato）称赞 Redis 公告的清晰与透明，并认为 HashiCorp（即 IBM）应以此为借鉴；也有用户简单质疑为何不自行托管 Redis。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting...</a></li>
<li><a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Security Incident: Redis development systems | Redis</a></li>
<li><a href="https://vinish.dev/redis-security-incident-github-tokens-26-backups-apt-key">Redis Security Incident: Stolen GitHub Tokens, 26 Exposed ...</a></li>

</ul>
</details>

**标签**: `#security`, `#redis`, `#data-breach`, `#incident-response`, `#cloud`

---

<a id="item-tech-news-11"></a>
### [AI undermines decades of research on effective problem solving](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

A fast.ai essay arguing that AI use intersects with decades of problem-finding research sparks active debate over whether identifying the right problems remains an essential human role when working with AI.

hackernews · eigenBasis · 12月16日 16:23 · [社区讨论](https://news.ycombinator.com/item?id=50921804)

**标签**: `#artificial-intelligence`, `#problem-solving`, `#cognitive-science`, `#developer-workflow`, `#analysis-essay`

---

<a id="item-tech-news-12"></a>
### [美光与苹果扩大合作，2028 年起在美国本土生产调制解调器用 LPDDR5X 内存](https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/) ⭐️ 7.0/10

苹果与美光宣布扩大合作，美光将在美国本土采用其 1α（1-alpha）工艺，为苹果的蜂窝调制解调器制造 LPDDR5X 低功耗内存，据称这是此类先进低功耗 DRAM 首次在美国生产。根据公告，量产预计在 2028 年前后启动，并持续到 2030 年之后。这一合作覆盖的范围是调制解调器所用内存，而非苹果全部芯片。

hackernews · frizlab · 12月16日 14:29 · [社区讨论](https://news.ycombinator.com/item?id=50920167)

**「背景」** LPDDR5X 是目前用于手机等移动设备的低功耗 DRAM 内存标准，此前此类先进存储芯片的生产长期集中于亚洲，美国本土从未量产过这一代产品。Micron 计划在弗吉尼亚州马纳萨斯的工厂承担此次生产，并为此追加逾 10 亿美元投资，使其在该州的多年期总投资达到约 85 亿美元。值得注意的是，这次合作仅覆盖 Apple 蜂窝基带调制解调器所用的内存，而非 Apple 设备的全部芯片供应。

**「影响」** 对美国半导体供应链而言，这是先进低功耗 DRAM 本土制造的首个落地案例，有助于降低对海外内存产能的依赖。但需注意这是约两年后的产能规划，且范围仅限调制解调器内存，苹果大部分其他芯片的供应链并未因此改变；对供应链多样化的实际影响取决于该计划能否如期落地。

**「社区讨论」**  Hacker News 上的讨论呈现明显分歧。有评论者（sroussey）质疑时间点：2028 年才投产 LPDDR5X，届时苹果可能已转向 LPDDR6，称其为“美国首批 LPDDR5X”意义存疑；jeroenhd 则批评新闻稿措辞，认为苹果把美光的投资说成自己“端到端美国硅供应链”的成果，而实际范围只有调制解调器内存。另一些评论（cmiles8、dusanstanojevic）则持支持态度，认为在国家安全考量下本土芯片制造终将扩大，并建议欧洲也加强本地供应链。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://investors.micron.com/news/press-release/2026/Micron-and-Apple-Expand-Partnership-with-American-made-Memory/default.aspx">Micron Technology, Inc. - Micron and Apple Expand Partnership ...</a></li>
<li><a href="https://applemagazine.com/apple-micron-memory-agreement-us/">Apple Micron Memory Agreement Commits $8.5 Billion to Future ...</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#supply-chain`, `#apple`, `#micron`, `#dram-manufacturing`

---