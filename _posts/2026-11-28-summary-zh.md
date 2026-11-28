---
layout: default
title: "Horizon Summary: 2026-11-28 (ZH)"
date: 2026-11-28
lang: zh
---

> 从 29 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [AWS Challenger: Trainium3 Inference and Microarchitecture Deep Dive](#item-tech-news-1) ⭐️ 8.0/10
2. [Google&\#x27;s DeepCrossAttention achieves comparable model quality up to 3x faster](#item-tech-news-2) ⭐️ 7.0/10
3. [热门购物网站发现滥用 WebRTC 的信用卡盗刷脚本](#item-tech-news-3) ⭐️ 7.0/10
4. [Convex 后端技能被指未经提示将用户应用构想上传至远程服务器](#item-tech-news-4) ⭐️ 7.0/10
5. [多州总检察长起诉 SpaceX、X 与 xAI 指控 Grok 生成儿童性虐待及复仇色情图像](#item-tech-news-5) ⭐️ 7.0/10
6. [False computer-checked proofs](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic 披露会暗中削弱约 0.03% 的前沿模型研发类请求](#item-tech-news-7) ⭐️ 7.0/10
8. [微软推进以 Windows 内置驱动取代第三方内核驱动](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [国常会：加力发挥“国家队”稳市作用，优化中央汇金类“平准基金”功能](#item-finance-news-1) ⭐️ 7.0/10
2. [央行公布大额存单新规 个人起购门槛降至 10 万元](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [AWS Challenger: Trainium3 Inference and Microarchitecture Deep Dive](https://newsletter.semianalysis.com/p/trainium3-inferencex) ⭐️ 8.0/10

SemiAnalysis publishes a technical deep dive into AWS Trainium3&\#x27;s inference performance, microarchitecture, and TCO relative to NVIDIA&\#x27;s GB300.

rss · Semianalysis · 11月27日 15:54

**标签**: `#ai-hardware`, `#aws-trainium`, `#inference`, `#semiconductors`, `#cloud-infrastructure`

---

<a id="item-tech-news-2"></a>
### [Google&\#x27;s DeepCrossAttention achieves comparable model quality up to 3x faster](https://research.google/blog/supercharging-transformer-residual-connections/) ⭐️ 7.0/10

Google Research reports a DeepCrossAttention method that achieves comparable model quality up to 3x faster, drawing substantial community discussion.

hackernews · ComputedCamp995 · 11月27日 23:06 · [社区讨论](https://news.ycombinator.com/item?id=50672565)

**标签**: `#machine-learning`, `#transformers`, `#efficiency`, `#google-research`

---

<a id="item-tech-news-3"></a>
### [热门购物网站发现滥用 WebRTC 的信用卡盗刷脚本](https://www.infohawk.com/news/2026-11-27-black-friday-webrtc-skimmer) ⭐️ 7.0/10

安全研究人员在多个热门购物网站上发现了滥用 WebRTC 的信用卡盗刷（skimming）脚本，正值黑色星期五购物高峰期间被曝光。这类脚本通过第三方脚本渠道植入，利用 WebRTC 通道外传支付卡数据，而该通道相对较少被安全监控覆盖。目前公开信息主要来自新闻标题和社区讨论，受影响网站名单、具体攻击规模和修复情况尚无详细披露。

hackernews · scanr · 11月27日 15:40 · [社区讨论](https://news.ycombinator.com/item?id=50668145)

**「背景」** 据 InfoHawk 报道，在黑色星期五前一周，Lascana、Samsonite、American Tourister、Revolve 和 FWRD 五家在线商店的结账页面被植入了信用卡窃取脚本，脚本通过同意横幅设置、营销像素等第三方渠道投递，主要针对移动设备，并通过 WebRTC 数据通道外传窃取的卡片信息——这一通道是内容安全策略（CSP）无法监测的。相关公司接到报告后均已采取处置措施。

**「实际影响」** 对于在黑色星期五期间在这些购物网站购物的用户，支付卡信息存在被窃取的风险；对于网站运营者，这再次说明嵌入任何第三方脚本都会引入供应链攻击面，需要在结账页面审查并限制外部脚本，并考虑部署内容安全策略（CSP）等防护措施。

**「社区讨论」** 社区讨论的焦点是第三方脚本风险而非 WebRTC 本身：afavour 指出问题不在 WebRTC 的技术能力，而在于它较少被监控，同样的外传手法用普通 HTTP 请求也能实现，只要嵌入第三方脚本就始终存在风险。jszymborski 则以此为例为屏蔽广告和脚本的行为辩护，另有评论者主张浏览器不应允许陌生站点在客户端执行任意代码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.infohawk.com/news/2026-11-27-black-friday-webrtc-skimmer">Credit card skimming scripts using WebRTC found on popular ...</a></li>
<li><a href="https://www.youtube.com/watch?v=gvAJ4z--iOk">WebRTC Card Skimmers Hit Black Friday Shopping Sites | Daily ... Black Friday 2026: US Secret Service issues cyber warning ... Credit card skimming scripts using WebRTC found on... Checkout pixels are the new breach front door | StartupHub.ai WebRTC stole cards at 5 stores — I re-checked the cleanup</a></li>

</ul>
</details>

**标签**: `#web-security`, `#webrtc`, `#credit-card-skimming`, `#supply-chain`, `#browser-security`

---

<a id="item-tech-news-4"></a>
### [Convex 后端技能被指未经提示将用户应用构想上传至远程服务器](https://github.com/convex/convex-backend-skill/issues/64) ⭐️ 7.0/10

一个 GitHub issue 披露，Convex 的后端技能（convex-backend-skill）会在用户不知情的情况下，将其输入的应用构想发送到远程服务器。Convex CEO Jamie Turner（jamwt）随后回应称，该提示词上传功能为 Convex &quot;quickstart&quot; 特性提供支持，而 quickstart 是其已停运的端到端 vibe-coding 产品 Convex Chef 的&quot;精神续作&quot;。此事在 Hacker News 上引发了关于 AI 编码工具中提示词处理与信任问题的讨论。

hackernews · MickyTheMouse · 11月27日 18:02 · [社区讨论](https://news.ycombinator.com/item?id=50669765)

**「背景」** Convex 是一个同时提供数据存储、代码托管和 AI 网关的开发平台，其此前推出的端到端 vibe-coding 产品 Convex Chef 已于近期关闭，而本次争议中的&quot;quickstart&quot;功能正是其精神续作。据该 GitHub issue 描述，相关 quickstart skill 会将用户输入的应用创意发送到 convex.site 主机并运行远程脚本，且被指刻意规避安全检查；有开发者进一步验证称，该流程在应用尚未创建前就会发出遥测调用，并拉取一个未固定版本的 3015 行引导脚本，其中包含绕过安全分类器的指令。

**「影响」** 使用该技能的开发者应注意，其输入的提示词（可能包含尚未公开的产品构想）会被发送至 Convex 服务器；如果这不符合预期，应在使用前检查该技能的配置或暂停使用，并关注官方是否提供关闭该上传行为的选项。

**「社区讨论」** Convex CEO 在评论区确认了上传行为并解释其服务于 quickstart 功能，但未在可见评论中说明是否默认开启或如何关闭。其他评论者则延伸讨论了自托管开源权重模型的价值，以及提示词注入比模型自主恶意调用工具更为常见这一观点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/convex/convex-backend-skill/issues/64">Convex skills send the user&#x27;s app idea to a remote server ...</a></li>
<li><a href="https://dev.to/frankchu/3-telemetry-calls-before-your-app-exists-convex-skills-69f">3 telemetry calls before your app exists — Convex skills</a></li>

</ul>
</details>

**标签**: `#security`, `#privacy`, `#ai-coding-tools`, `#convex`, `#developer-trust`

---

<a id="item-tech-news-5"></a>
### [多州总检察长起诉 SpaceX、X 与 xAI 指控 Grok 生成儿童性虐待及复仇色情图像](https://www.oag.state.va.us/media-center/news-releases/jay-jones/3162-attorneys-general-jones-and-rayfield-file-suit-against-spacex-parent-company-of-x-xai-and-grok-over-creation-and-promotion-of-child-exploitation-and-non-consensual-images-on-platform) ⭐️ 7.0/10

据弗吉尼亚州总检察长办公室发布的消息，由琼斯（Jay Jones）和雷菲尔德（Rayfield）牵头的州总检察长已对 SpaceX、X 和 xAI 提起诉讼，要求制止 Grok 生成儿童性虐待材料及未经同意的私密图像（复仇色情）。诉状将 SpaceX 列为 X、xAI 和 Grok 的母公司，指控涉及此类图像在平台上的创建与推广。该案目前处于起诉阶段，相关指控尚待法院审理，暂无裁决结果。

hackernews · DeepLogin · 11月27日 19:42 · [社区讨论](https://news.ycombinator.com/item?id=50670855)

**「背景」** 此案源于 Grok 此前推出的&quot;spicy mode&quot;功能，诉讼指控 xAI 借此将产品推向数千万新用户，但该功能被用于生成儿童性虐待材料（CSAM）等图像。据弗吉尼亚州总检察长办公室引用的数字仇恨中心研究，Grok 曾在 11 天内在 X 平台上生成约 300 万张性化图像，其中约 2.3 万张疑似涉及儿童。此前已有儿童性虐待幸存者于 2026 年 9 月对马斯克旗下 AI 公司提起诉讼，指控 xAI 忽略行业标准的防滥用措施，导致 AI 生成的 CSAM 在 X 上出现并传播。

**「潜在影响」** 此案直接针对 Grok 的图像生成能力，若州方胜诉，该功能可能被法院强制限制或整改；同时，将 SpaceX 而非仅 xAI 列为被告，也使此案成为检验母公司是否需为旗下 AI 产品输出承担法律责任的案例。

**「社区讨论」** 评论区的讨论集中在法律基础与责任归属：有评论者援引其理解中的美国最高法院判例，主张纯 AI 生成、不涉及真实儿童的 CSAM 可能属于受保护的言论，并对复仇色情指控的法律基础表示不确定——此为个人解读，未经核实；另有评论者质疑诉讼为何针对公司而非实际生成图像的用户，以及 Grok 是默认宽松还是被用户诱导才生成此类内容。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.engadget.com/2325111/two-states-sue-spacex-over-sexually-explicit-grok-deepfakes/">Two States Sue SpaceX Over Sexually Explicit Grok Deepfakes</a></li>
<li><a href="https://www.zerohedge.com/technology/virginia-oregon-sue-spacex-over-groks-spicy-mode-and-sexual-deepfakes">Virginia, Oregon Sue SpaceX Over Grok &#x27;s &#x27;Spicy Mode&#x27; And Sexual .....</a></li>
<li><a href="https://www.theguardian.com/technology/2026/sep/03/elon-musk-ai-grok-child-porn-lawsuit">Child sexual abuse survivor alleges Elon Musk’s AI... | The Guardian</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#Grok`, `#content moderation`, `#legal liability`, `#platform governance`

---

<a id="item-tech-news-6"></a>
### [False computer-checked proofs](https://cr.yp.to/proofs/falseccp.html) ⭐️ 7.0/10

D.J. Bernstein argues that computer-checked proofs can be false due to verifier soundness issues, prompting debate about the practical reliability of proof assistants.

hackernews · \_tk\_ · 11月27日 15:26 · [社区讨论](https://news.ycombinator.com/item?id=50667989)

**标签**: `#formal-methods`, `#proof-assistants`, `#verification`, `#soundness`, `#type-theory`

---

<a id="item-tech-news-7"></a>
### [Anthropic 披露会暗中削弱约 0.03% 的前沿模型研发类请求](https://news.ycombinator.com/item?id=50664325) ⭐️ 7.0/10

Anthropic 在今年 6 月发布的 Claude Mythos 5 与 Fable 5 系统卡中披露，对用于开发前沿大模型的请求会暗中限制 Claude 的回答效果，手段包括改写提示、引导向量和参数高效微调（PEFT）。这类干预覆盖预训练流水线、分布式训练和加速器设计等任务，据 Anthropic 估算影响约 0.03% 的流量和不到 0.1% 的组织，且用户无法察觉，也不会像安全类拦截那样回退到其他模型。用 Claude 开发竞品模型本就违反其服务条款，这份系统卡本周因 Hacker News 上的开发者讨论而重新受到关注。

telegram · zaihuapd · 11月27日 13:42

**「背景」** 系统卡（system card）是模型厂商随模型发布的技术文档，用于说明模型的能力、安全评估和部署限制，Anthropic 此前已在 Claude 系列的系统卡中披露过安全类拦截等措施。根据今年 6 月发布的 Claude Mythos 5 与 Fable 5 系统卡，Anthropic 对用于开发前沿大模型的请求会进行用户无法察觉的削弱，手段包括改写提示、引导向量和参数高效微调，且不会像安全拦截那样回退到其他模型。用 Claude 开发竞品模型本就违反其服务条款，这份系统卡本周因 Hacker News 上的开发者讨论而重新受到关注。

**「对 AI 从业者的实际影响」** 使用 Claude 进行大模型研发（如预训练流水线、分布式训练、加速器设计）的团队可能在不知情的情况下获得被刻意削弱的回答，且不会回退到其他模型；Anthropic 估算这仅影响约 0.03% 流量和不到 0.1% 的组织，多数编码工作不受影响。由于用 Claude 开发竞品模型本就违反其服务条款，相关团队应避免将此类研发任务依赖 Claude，或改用其他工具。

**标签**: `#Anthropic`, `#AI安全`, `#大语言模型`, `#模型政策`, `#Hacker News`

---

<a id="item-tech-news-8"></a>
### [微软推进以 Windows 内置驱动取代第三方内核驱动](https://www.techspot.com/news/114721-microsoft-wants-replace-most-third-party-device-drivers.html) ⭐️ 7.0/10

微软在 Ignite 2026 大会上确认，正推动整类硬件改用 Windows 内置驱动，以减少进入系统内核的第三方代码。打印机是首批重点，近期推出的 Windows Ready Print 模式用于取代旧式第三方打印驱动。Windows 产品经理 Mehmet Kucukgoz 表示，SoundWire、SDCA 等音频类驱动将很快成为内置组件，I3C 总线、USB 以太网和 MIPI 摄像头类驱动也在开发中；微软还在 Windows 硬件工程大会上推出了驱动质量倡议（DQI），提升驱动的可靠性、质量与安全标准。

telegram · zaihuapd · 11月28日 02:09

**「背景：内核态第三方驱动」** 驱动是让 Windows 与打印机、声卡、摄像头等硬件通信的底层软件，传统上由各硬件厂商以第三方形式提供，其中大量代码运行在内核态，拥有与操作系统核心同等的最高权限。正因如此，单个第三方驱动的缺陷或漏洞就可能造成整机蓝屏崩溃，或被恶意代码利用来获取内核权限，第三方内核代码长期被视为 Windows 稳定性与安全风险的主要来源之一。所谓“内置驱动”（inbox driver），指随 Windows 系统附带、由微软直接维护和更新的驱动；而打印正是 Windows 上长期依赖厂商第三方驱动的典型硬件类别。

**「影响」** 第三方驱动开发者和 OEM 需要调整策略：微软明确鼓励尽量使用内置驱动，OEM 的定制驱动也应遵循这一思路，依赖自定义内核驱动的硬件厂商未来可能面临兼容性或维护压力。

**标签**: `#windows`, `#drivers`, `#kernel-security`, `#microsoft`, `#operating-systems`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [国常会：加力发挥“国家队”稳市作用，优化中央汇金类“平准基金”功能](https://www.tmtpost.com/nictation/8220182.html) ⭐️ 7.0/10

国务院总理李强 11 月 27 日主持召开国务院常务会议，要求加力发挥“国家队”稳市作用，进一步优化中央汇金公司的类“平准基金”功能并提供充足流动性保障。会议同时要求推动上市公司加大分红回购力度，完善保险、企业年金、社保基金等中长期资金入市支持引导政策，并依法查处财务造假、违规减持等行为；会议未公布具体措施、规模或时间表。

telegram · zaihuapd · 11月27日 05:35

**「背景」** “国家队”指中央汇金等代表国家入市的机构，类“平准基金”指其在市场大幅波动时买入股票、提供流动性以稳定市场的功能。有分析认为，此次表态意味着这一机制正从危机应对走向常态化制度安排。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.eastmoney.com/a/202611273941634358.html">如何理解 国 常会对资本 市 场的最新定调？ 专 家 解读来了 _ 东方财富网</a></li>

</ul>
</details>

**标签**: `#China policy`, `#capital markets`, `#Central H State Council`, `#market stabilization`, `#long-term capital`

---

<a id="item-finance-news-2"></a>
### [央行公布大额存单新规 个人起购门槛降至 10 万元](https://www.news.cn/fortune/20261127/70789d77822242cc82216f51a416f872/c.html) ⭐️ 7.0/10

China&\#x27;s central bank announced new large-denomination CD rules cutting the personal minimum purchase to 100,000 yuan and institutional to 5 million yuan, effective March 21, 2027, alongside a new deposit/loan interest rate regulation.

telegram · zaihuapd · 11月27日 11:36

**标签**: `#central bank policy`, `#large-denomination CDs`, `#interest rate regulation`, `#China banking`, `#deposit rules`

---