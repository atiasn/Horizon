---
layout: default
title: "Horizon Summary: 2026-12-09 (ZH)"
date: 2026-12-09
lang: zh
---

> 从 39 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [vLLM v0.35.0 发布，扩展模型与硬件支持](#item-tech-news-1) ⭐️ 8.0/10
2. [高德纳演讲《Claude 与计算机程序设计艺术》引发讨论](#item-tech-news-2) ⭐️ 8.0/10
3. [HashiCorp 披露 CI 系统安全事件：发布密钥遭窃取](#item-tech-news-3) ⭐️ 8.0/10
4. [ChatGPT 推出 dotmail，dot 代理可拥有独立邮箱地址](#item-tech-news-4) ⭐️ 8.0/10
5. [Google 开源 Anneal：用 Lean 4 形式化验证 Rust 程序](#item-tech-news-5) ⭐️ 7.0/10
6. [Niantic Spatial 发布 Vega 城市级 3D 重建技术](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenRouter 2026 年度 AI 报告：企业 token 用量上升而支出下降](#item-tech-news-7) ⭐️ 7.0/10
8. [AI 供应商更新使用政策并部署密码分析网络防护措施](#item-tech-news-8) ⭐️ 7.0/10
9. [The EU is sneaking Chat Control through the backdoor](#item-tech-news-9) ⭐️ 7.0/10
10. [dbshare.town publishes SQLite databases via AT Protocol and Bluesky](#item-tech-news-10) ⭐️ 7.0/10
11. [字节跳动调整组织架构，CEO 梁汝波兼任大模型部门负责人](#item-tech-news-11) ⭐️ 7.0/10

**财经新闻**
1. [国内首个智驾险在北京试点落地，首批覆盖小米、理想等八家车企](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [vLLM v0.35.0 发布，扩展模型与硬件支持](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) ⭐️ 8.0/10

vLLM v0.35.0 已发布，包含来自 571 位贡献者的 1709 次提交（其中 193 位新贡献者），并提供 PyPI wheels 以及 CUDA、ROCm、CPU、XPU Docker 镜像。该版本新增 Kimi K3.1 Pro、Tencent HY4/HY4 Flash、Thinking Machines Inkling 2 系列、NVIDIA Nemotron、DeepSeek-V4.1 等模型支持，覆盖 NVIDIA Blackwell/Hopper 等多代 GPU 与 AMD MI355X。默认运行时升级为 Python 3.14、CUDA 13.2.1 和 ROCm 10.1，同时加入多项解码/预填充优化及 Rust 前端与 API 扩展。该版本也移除了 Mamba1 模型与内核、\`lm-format-enforcer\` 结构化输出后端及若干旧参数，并将部分旧接口标记为在 v0.37.0 移除。

github · khluu · 12月8日 11:07

**「背景：发布节奏与弃用窗口」** vLLM 是开源的大模型推理与服务引擎，通过 OpenAI 兼容接口对外提供推理能力，并按 CUDA、ROCm、XPU、CPU 等后端分别维护 Docker 镜像与 Python wheel 构建矩阵。项目采用固定版本节奏搭配分阶段弃用机制：功能先在较早版本中标记为弃用，再在后续版本移除，本版中标注「将在 v0.37.0 移除」的旧版 \`grpc\_server\`、\`api\_server\`、\`run\_batch\` 与 TorchAO 量化后端正属此列。也正因如此，默认 Python 运行时由 3.12 升至 3.14、CUDA 由 13.0 升至 13.2.1 这类底层变更会同时波及全部官方镜像与预编译产物。

**「影响」** 对计划升级的部署方，最直接的兼容性工作是审查被移除的 Mamba1 内核与模型、\`lm-format-enforcer\` 后端以及 \`--mamba-cache-mode\`、\`--log-config-file\`、\`--disable-cascade-attn\` 等参数，并相应调整启动配置和依赖。由于默认镜像已切换到 Python 3.14，使用自定义扩展的团队还需在升级前验证 wheel 兼容性；旧版 \`grpc\_server\`、\`api\_server\`、\`run\_batch\` 与 TorchAO 量化后端也将在 v0.37.0 面临移除。

**标签**: `#llm-inference`, `#vllm`, `#open-source`, `#model-serving`, `#hardware-support`

---

<a id="item-tech-news-2"></a>
### [高德纳演讲《Claude 与计算机程序设计艺术》引发讨论](https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end) ⭐️ 8.0/10

据 Hacker News 上的帖子，Donald Knuth 发表了题为《Claude 与计算机程序设计艺术》（Claude and The Art of Computer Programming）的演讲，LessWrong 上的一篇纪要文章探讨了这一演讲对人类编程未来的含义。该演讲将在斯坦福 Huang 工程中心的 NVIDIA 报告厅举行。这篇纪要在 Hacker News 上引发了大量讨论，获得 832 个积分和 559 条评论。

hackernews · encyclopedism · 12月8日 14:48 · [社区讨论](https://news.ycombinator.com/item?id=50809071)

**「背景」** 《计算机程序设计艺术》（TAOCP）是 Donald Knuth 的算法与程序设计经典，长期被视作系统梳理算法分析与编程技艺的参照系。此次讲座延续这一脉络，把生成式 AI 和 LLM 引入讨论，追问当机器能够参与编写代码时，人类编程的不可替代性与工作方式应如何重新界定。

**「社区讨论」** 评论区讨论多围绕该文对人类角色变化的观察展开：一位评论者（w10-1）引用文中关于人与自己的 AI 代理协作的描述，认为专家和领导者的职责在于确保各项活动与项目的约束和目标保持一致，并强调诚信领导力的重要性；另一位评论者（ilaksh）则假设人类编程接近尾声，追问何种程度的 AI 能力才是“恰到好处”的平衡。也有评论者（tejohnso）称赞这篇纪要的写作技艺，称其字字珠玑、毫无冗余。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end">Donald Knuth , Near The End — LessWrong</a></li>

</ul>
</details>

**标签**: `#donald-knuth`, `#artificial-intelligence`, `#programming`, `#llm`, `#computer-science`

---

<a id="item-tech-news-3"></a>
### [HashiCorp 披露 CI 系统安全事件：发布密钥遭窃取](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) ⭐️ 8.0/10

HashiCorp 发布安全公告（HCSEC-2026-64），披露其 CI 系统发生安全事件，攻击者窃取了发布签名密钥。据社区讨论，这是针对多家公司的更广泛攻击活动的一部分，相关失陷指标（IOC）已在社区中共享。公告本身的具体技术细节在当前来源中未完整提供，事件影响范围仍以官方后续披露为准。

hackernews · Arqu · 12月8日 12:57 · [社区讨论](https://news.ycombinator.com/item?id=50807594)

**「背景」** HashiCorp 发布安全公告（HCPSEC-2026-64），披露其 CI（持续集成）系统遭到入侵，攻击者窃取了发布签名密钥，这属于供应链攻击风险：攻击者若持有发布密钥，理论上可伪造看似合法的软件更新。社区讨论显示，这似乎是一场针对多家公司的持续攻击活动的一部分——Gigasheet 公司称在感恩节期间遭到同一攻击者入侵，并观察到与 HashiCorp 事件相同的部分 IOC（失陷指标），包括域名 euploading\[.\]com 以及 IP 地址 147\[.\]161\[.\]246\[.\]254 和 103\[.\]237\[.\]102\[.\]191，同时列出了攻击者用于创建登录账号的其他域名。这些细节来自社区评论，公告原文内容在当前来源中不可见，具体技术细节仍以 HashiCorp 官方公告为准。

**「对用户与企业的实际影响」** 被盗的发布与签名凭据理论上可让攻击者构建、签名并发布被篡改的 Terraform 和 Vault 版本，因此使用这些产品的团队应关注 HashiCorp 的后续公告，并在下载或验证新版本时核对官方签名与完整性校验信息。HashiCorp 已在凭据被盗后限制新的软件发布，同时公布了包括域名 euploading.com 及多个 IP 地址在内的失陷指标（IOC）；运营 CI/CD 系统的组织可对照这些指标排查自身环境——有受同一攻击者影响的公司报告了相同的 IOC，并建议其他企业检查攻击者创建的登录账户。

**「社区讨论」** Gigasheet 公司的 thegwg 表示其公司也在感恩节期间遭到同一攻击者入侵，并分享了与 HashiCorp 事件重合的三个 IOC（域名 euploading\[.\]com 及 IP 147\[.\]161\[.\]246\[.\]254、103\[.\]237\[.\]102\[.\]191），建议 HashiCorp 方排查攻击者注册的多个可疑域名。另有评论者指出此类重大入侵事件近期频繁出现，并询问其是否会持续；frostbyte64 则引用了第三方对 HashiCorp 发布密钥被盗事件的分析报告。

<details><summary>参考链接</summary>
<ul>
<li>Compromised HashiCorp bot accounts exposed release-signing secrets for Terraform and Vault | Mallory</li>
<li>HashiCorp hit by GitHub attack, Terraform and Vault release keys at risk</li>
<li>HashiCorp restricts new software releases after credential theft in its build systems | CyberScoop</li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#hashicorp`, `#incident-response`, `#ci-cd`

---

<a id="item-tech-news-4"></a>
### [ChatGPT 推出 dotmail，dot 代理可拥有独立邮箱地址](https://x.com/ChatGPT/status/2130424188087533570) ⭐️ 8.0/10

ChatGPT 推出名为 dotmail 的功能，使其 dot 可以拥有独立邮箱地址。用户可向该地址发送任务或转发消息，也可将 dot 抄送进邮件线程，由 dot 完成工作并从自己的邮箱回复。该功能面向 Pro 和 Business 用户推出，Enterprise 用户目前处于预览阶段。

telegram · zaihuapd · 12月9日 01:53

**「背景」** dot 是 ChatGPT 平台上的自定义 AI 代理，此前用户主要通过 ChatGPT 界面与其交互并分派任务。电子邮件是通用的异步沟通渠道，但 AI 代理通常没有自己的收件地址，难以被直接纳入邮件往来。dotmail 的推出使 dot 获得独立邮箱地址，从而可以接收任务、被抄送进邮件线程，并以自己的身份回复。

**「影响」** 对 Pro 和 Business 用户来说，dot 由此可以嵌入标准邮件工作流，异步接收任务并自动回信，不必再把任务手动搬进聊天界面；代价是需要管理代理的邮箱地址和邮件线程的访问权限。Enterprise 用户目前只能预览，还不宜将该能力用于生产部署。

**标签**: `#ChatGPT`, `#AI Agents`, `#Automation`, `#Email Integration`, `#Productivity`

---

<a id="item-tech-news-5"></a>
### [Google 开源 Anneal：用 Lean 4 形式化验证 Rust 程序](https://github.com/google/anneal) ⭐️ 7.0/10

Google 发布了 Anneal，一个处于 alpha 阶段的开源工具，让开发者可以借助 Lean 4 证明助手对 Rust 程序进行形式化验证。在当前 alpha 版本中，规约（specification）以外部 Lean 模块的形式编写，并通过一个非可信的 Rust 语法降级工具（tools/anneal-spec/）连接；一等公民式的内联 Rust 规约语法仍在路线图中。该项目在 Hacker News 上引发较多技术讨论（227 分、79 条评论），但尚处早期，关键设计问题（如内联规约语言的具体形态）尚未定稿。

hackernews · droidjj · 12月9日 03:30 · [社区讨论](https://news.ycombinator.com/item?id=50818064)

**「背景」** Rust 的所有权与借用检查机制在编译期保证了内存安全，但对 unsafe 代码块和复杂逻辑性质（如函数前后条件、循环不变式）并不提供证明，因此社区长期依赖 Aeneas 等外部验证框架，将 Rust 程序翻译到 Lean 4、Coq 等证明助手中进行形式化验证。Lean 4 是一种兼具依赖类型编程与交互式定理证明能力的语言，适合作为程序正确性证明的载体。Anneal 由 Google 开源并处于 alpha 阶段，其当前设计将规格说明放在 Lean 模块中（通过一个非可信的 Rust 语法降级工具），而内联 Rust 规格语法仍是路线图上的工作。

**「实际影响」** 对 Rust 开发者而言，Anneal 目前处于 alpha 阶段，规范（specification）需写在 Lean 模块中而非 Rust 代码内，社区评论者 Animats 指出内联规范语言尚无定义，入口/退出条件、循环不变式、结构体不变式等关键设计问题仍未解决，因此现阶段实际采用成本较高。有意尝试者需接受这一工作流限制，并可与同类工具（如同样面向 Lean 的 Aeneas）对比评估；另有评论者认为，若与 Lean 4 编写的 SQL 验证工具结合，未来有望实现完全形式化验证的有状态 Rust 应用。

**「社区讨论」** 用户 Animats 指出内联规约语言尚无定义，认为程序员实际需要写什么（前置/后置条件、循环不变式、结构体不变式等）是关键设计问题。另有用户将 Anneal 与另一个基于 Lean 的 Rust 验证框架 Aeneas 进行比较，也有评论者设想将 Anneal 与 Lean 4 编写的 SQL 验证工具结合，实现全验证的有状态 Rust 应用。

<details><summary>参考链接</summary>
<ul>
<li>GitHub - google/anneal: Formal verification for Rust programs in Lean 4 · GitHub</li>
<li>anneal/docs/README.md at main · google/anneal · GitHub</li>
<li>Google Open-Sources Anneal to Formally Verify Unsafe Rust Code in Lean 4 | MLQ.ai</li>

</ul>
</details>

**标签**: `#rust`, `#formal-verification`, `#lean4`, `#program-verification`, `#tools`

---

<a id="item-tech-news-6"></a>
### [Niantic Spatial 发布 Vega 城市级 3D 重建技术](https://www.nianticspatial.com/blog/vega) ⭐️ 7.0/10

Niantic Spatial 发布了名为 Vega 的 3D 空间重建技术，其演示把旧金山整座城市重建为一个无缝 3D 模型。该消息在 Hacker News 获得 \*\*382 分、91 条评论\*\*，讨论集中于城市级测绘与机器人应用，以及实时更新和细节层次（LoD）流式渲染是否可行。由于原始来源是公司博客且技术细节有限，重建精度、更新延迟与客户端渲染性能均未获独立验证。另有评论者担忧游戏玩家数据被用于训练 AI 模型，这属于社区说法，并非公司披露的事实。

hackernews · lnivlac · 12月8日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50813095)

**「背景」** Niantic Spatial 是一家总部位于旧金山的空间计算公司，其 Vega 的核心思路是把一个地点重建为「3D 高斯泼溅」表示：由数百万乃至数十亿个高斯点组成，每个点带有位置、不透明度和随观察角度变化的颜色。与传统网格建模相比，这类表示可以直接从照片与传感器数据拟合出物理世界的高精度 3D 地图，因而被认为是面向真实世界车队部署和城市级规模重建的可行路径。

**「对开发者和相关行业的影响」** 对于机器人与空间智能领域的开发者，Vega 这类城市级 3D 重建能力意味着可以用真实世界的度量级几何数据来训练机器人在特定室内外环境（如住宅、工厂）中行动，社区讨论中也提出了实时更新与机器人自主建图并上传共享模型等待解问题。对游戏开发者而言，社区建议可将此类重建结果作为远景 LOD（细节层次）素材，用于飞行模拟或开放世界游戏的大范围背景。同时，使用该技术的团队需注意数据来源的合规与透明问题：社区指出其训练数据可能来自游戏玩家贡献的影像，且存在被用于军事等用途的伦理争议。

**「社区讨论」** 评论者普遍认为整城级旧金山重建是最亮眼的演示，有人希望它能像 Google Earth 那样持续整合街景与高空影像，并支持实时 LoD 流式渲染，也有人期待该技术用于飞行模拟或 GTA 类游戏的远景细节。与此同时，有评论者质疑玩家在不知情的情况下为可能用于军事目的的 AI 模型贡献了数据，还有人追问：当真实空间随时间变化时，Vega 如何做增量更新，机器人能否自行建图并写入共享仓库。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Niantic_Spatial">Niantic Spatial - Wikipedia</a></li>
<li><a href="https://www.nianticspatial.com/blog/vega">Introducing Vega | Niantic Spatial , Inc.</a></li>
<li><a href="https://www.kucoin.com/ru/news/flash/niantic-spatial-launches-vega-ai-model-for-rapid-3d-world-mapping">Niantic Spatial запускает модель Vega AI для быстрого... | KuCoin</a></li>
<li><a href="https://en.wikipedia.org/wiki/Niantic_Spatial">Niantic Spatial - Wikipedia</a></li>
<li><a href="https://www.edgepedia.org/niantic-spatial">Niantic Spatial — Edgepedia</a></li>
<li><a href="https://www.nianticspatial.com/">Real-world foundation models for physical AI | Niantic Spatial , Inc.</a></li>

</ul>
</details>

**标签**: `#3D reconstruction`, `#spatial AI`, `#computer vision`, `#robotics`, `#geospatial`

---

<a id="item-tech-news-7"></a>
### [OpenRouter 2026 年度 AI 报告：企业 token 用量上升而支出下降](https://openrouter.ai/state-of-ai/2026) ⭐️ 7.0/10

OpenRouter 发布 2026 年度《State of AI》报告，基于其平台数据呈现 token 用量、企业采用与模型切换趋势。报告称 2026 年平台累计处理约 \*\*3100 万亿（3.1 quadrillion）个 token\*\*；\*\*57% 的企业 11 月的 token 用量高于 6 月，但近三分之一的企业同期支出反而下降\*\*，同时模型切换的速度越来越快。这些数据来自 OpenRouter 平台自身，并非对整个 AI 市场的独立测量。

hackernews · vinhnx · 12月8日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=50810899)

**「背景」** OpenRouter 是一个聚合多家模型提供商的 API 路由平台，其年度 State of AI 报告基于自身平台流量统计得出。报告显示，2026 年 11 月最后一个完整周平台处理了 250 万亿 token，而全年累计约 3.13 千万亿 token，较 2025 年 12 月第一周的 5.4 万亿周处理量增长约 25 倍。

**「实际影响」** 报告显示企业 token 用量增长而支出持平甚至略有下降，评论者 ddxv 指出这一趋势与追踪 Anthropic、OpenAI 闭源模型的 Ramp AI 指数一致；这意味着单位推理成本正在下降，企业可以在预算基本不变的情况下承载更多模型调用。

**「社区讨论」** keeda 提醒 OpenRouter 只是整体市场的一扇小窗：其峰值约每周 250 万亿 token，而据 tokensperday.com 整体市场约每天 490 万亿 token，且大部分流量仍经由 Anthropic 和 OpenAI，外推结论时需谨慎。armcat 认为开放模型 token 占比偏高部分源于中国模型输出冗长、工具调用往返频繁；mk89 则换算指出 3100 万亿 token 摊到全年约为每天 8.2 万亿、按每次 agent 请求约 86,200 token 计约合每秒 1000 次请求，规模并没有听起来那么夸张。

<details><summary>参考链接</summary>
<ul>
<li>State of AI 2026 | OpenRouter</li>
<li>What 3.13 quadrillion tokens processed on OpenRouter show about the AI economy in 2026</li>
<li>OpenRouter Reports 25-Fold Token Growth as Agent Use Surges – Unite.AI</li>

</ul>
</details>

**标签**: `#ai-industry`, `#market-analysis`, `#llm`, `#open-source`, `#trends`

---

<a id="item-tech-news-8"></a>
### [AI 供应商更新使用政策并部署密码分析网络防护措施](https://claude.com/changelog/cyber-safeguards-cryptanalysis) ⭐️ 7.0/10

一家 AI 供应商于 2026 年 12 月 8 日发布更新日志，宣布更新使用政策并部署针对密码分析（cryptanalysis）相关能力的网络防护措施，限制模型在密码破译方向上的用途。该公告以政策变更形式发布，属于供应商自行声明的限制措施，公告本身未提供具体技术细节或独立测试结果。社区讨论显示，部分用户测试后认为对合法密码学研究话题的实际拦截范围有限。

hackernews · meetpateltech · 12月8日 17:19 · [社区讨论](https://news.ycombinator.com/item?id=50811208)

**「背景」** Anthropic 于 2026 年 12 月 8 日更新使用政策并扩展网络安全防护措施，禁止利用 Claude 开发或改进针对现实世界密码学系统的攻击手段，且经核验的网络安全用户也不获豁免。这是继 2026 年 10 月 8 日发布新版使用政策之后的又一次政策收紧，将限制范围具体延伸到了密码分析（cryptanalysis）领域。

**「对研究者的影响」** 从事密码学研究的用户可能需要调整工作流程：有用户（fireflysentinel）报告测试了椭圆曲线秩、类群、同源图、单向函数等数论与复杂性话题，均未被 Opus 5.5 拦截，但其他用户担心此类防护会过度限制合法研究。依赖模型进行密码分析或安全研究的团队应关注政策边界，并考虑备用工具。

**「社区讨论」** 社区围绕限制是否妨碍合法密码学研究展开争论：有评论者（int32\_64）认为连开源中国模型（如 MiniMax-M4）也在削弱此类研究能力，称部分 AI 能力已因安全竞争原因被&quot;国有化&quot;；也有用户实测称多数数论话题未被拦截，另有用户表示蓝队防御用途访问顺畅，但认为 Claude 倾向于把方案复杂化。这些均为个人经验或观点，尚未得到独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://claude.com/changelog/cyber-safeguards-cryptanalysis">Updates to our Usage Policy and cyber safeguards for ...</a></li>
<li><a href="https://www.anthropic.com/news/2026-usage-policy-update">2026 Usage Policy update \ Anthropic</a></li>
<li><a href="https://polandinsight.com/anthropic-claude-cryptanalysis-usage-policy-safeguards-december-2026/">Anthropic prohibits using Claude to develop cryptographic attacks...</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#AI policy`, `#cryptography`, `#cybersecurity`, `#model restrictions`

---

<a id="item-tech-news-9"></a>
### [The EU is sneaking Chat Control through the backdoor](https://www.thomasfazi.com/p/the-eu-is-sneaking-mass-surveillance) ⭐️ 7.0/10

Analysis of the EU&\#x27;s ongoing &\#x27;Chat Control&\#x27; legislative efforts, which critics argue would mandate indiscriminate scanning of private communications, with the latest trilogue ending without agreement.

hackernews · iamnothere · 12月8日 16:59 · [社区讨论](https://news.ycombinator.com/item?id=50810882)

**标签**: `#privacy`, `#encryption`, `#eu-regulation`, `#surveillance`, `#policy`

---

<a id="item-tech-news-10"></a>
### [dbshare.town publishes SQLite databases via AT Protocol and Bluesky](https://simonwillison.net/2026/Dec/9/dbshare-town/) ⭐️ 7.0/10

dbshare.town is a new platform that leverages Bluesky&\#x27;s AT Protocol to host and share public and private SQLite databases, utilizing the new Spaces mechanism for privacy.

rss · Simon Willison · 12月9日 04:01

**标签**: `#SQLite`, `#AT Protocol`, `#Bluesky`, `#Open Source`, `#Distributed Systems`

---

<a id="item-tech-news-11"></a>
### [字节跳动调整组织架构，CEO 梁汝波兼任大模型部门负责人](https://www.ithome.com/1/038/841.htm) ⭐️ 7.0/10

ByteDance announced a reorganization in which CEO Liang Rubo will personally head its Seed large model division, consolidating product and AI teams to strengthen product and technology functions.

telegram · zaihuapd · 12月9日 02:23

**标签**: `#ByteDance`, `#organizational-restructuring`, `#large-language-models`, `#AI-industry`, `#Seed`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [国内首个智驾险在北京试点落地，首批覆盖小米、理想等八家车企](https://tech.ifeng.com/c/8yh3zWp9sHw?hl=zh-CN) ⭐️ 7.0/10

China&\#x27;s first intelligent connected vehicle insurance pilot launched in Beijing, with 15 insurers covering 372 models from eight automakers including Xiaomi, Li Auto, and NIO, extending coverage to assisted-driving, parking, charging, and OTA scenarios.

telegram · zaihuapd · 12月8日 12:22

**标签**: `#智能驾驶保险`, `#北京试点`, `#新能源汽车`, `#车险行业`, `#政策落地`

---