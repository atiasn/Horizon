---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 30 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [英伟达 AI 芯片已占全球 EUV 光刻产能 6–9%](#item-tech-news-1) ⭐️ 8.0/10
2. [M4 Max 运行 Linux 空闲功耗更低，续航可达 macOS 的 2.8 倍](#item-tech-news-2) ⭐️ 7.0/10
3. [评论文章：AI 能力集中于少数企业可能‘抽走梯子’](#item-tech-news-3) ⭐️ 7.0/10
4. [JSON Huang：一种在 GPU 上解析 JSON 的并行算法](#item-tech-news-4) ⭐️ 7.0/10
5. [第 40 届混沌通信大会 Model\_Citizens 开幕，直播链接已公布](#item-tech-news-5) ⭐️ 7.0/10
6. [Asahi Linux 发布 7.4 进度报告：触觉引擎与音频逆向工程细节公开](#item-tech-news-6) ⭐️ 7.0/10
7. [AI debt insurance cost surges to record level](#item-tech-news-7) ⭐️ 7.0/10
8. [Armin Ronacher 发布年终长文，探讨智能体工程对开源社区的冲击](#item-tech-news-8) ⭐️ 7.0/10
9. [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](#item-tech-news-9) ⭐️ 7.0/10
10. [OpenAI 称其 AI 证明 BSD 猜想更强形式，尚待独立验证](#item-tech-news-10) ⭐️ 7.0/10
11. [特朗普拒绝签署芯片出口管制法案，但也不否决，法案仍将于 1 月 1 日成法](#item-tech-news-11) ⭐️ 7.0/10

**财经新闻**
1. [中国前 11 月工业企业利润增长 14.8%，电子设备利润翻倍](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [英伟达 AI 芯片已占全球 EUV 光刻产能 6–9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 8.0/10

Epoch AI 的数据显示，英伟达的 AI 芯片目前消耗全球 EUV 极紫外光刻产能的 6–9%，而 2023 年这一比例仅为 1%。按此数据推算，三年间 AI 芯片对这种稀缺尖端制造资源的占用增长了数倍。该数据由 Epoch AI 发布，属于分析机构的估算，并非厂商官方披露。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景：EUV 光刻与 AI 芯片的依赖关系」** EUV（极紫外）光刻是目前制造最先进芯片所需的关键技术，全球仅荷兰公司 ASML 能够供应 EUV 光刻机。AI 加速器对 EUV 产能的占用与其配套的 HBM（高带宽显存）密切相关：SK hynix 和三星在 HBM 3E 和 HBM 4 生产中使用 EUV，而美光则仍依赖 DUV（深紫外）光刻，因此 Nvidia 芯片占用的 EUV 份额随其显存供应商的构成而变化。

**「影响」** 根据评论区引用的数据，约 50%的 EUV 产能已用于 HBM（高带宽存储器）制造，而 HBM 几乎专供 AI 数据中心使用，普通消费级产品难以获得。这意味着依赖先进制程的其他芯片类别（如 CPU、GPU 和消费硬件）可能面临更激烈的产能竞争，先进制程产能的分配正日益向 AI 倾斜。

**「社区讨论」** 有评论者（simpaticoder）指出 HBM 占据约一半 EUV 产能这一现象令人担忧，认为超资本密集型的 AI 浪潮打破了初创公司依托通用硬件创新的常规路径，造成不对称竞争。另有评论者（waynecochran）对全球仅一家荷兰公司（ASML）能提供 EUV 光刻设备的单点风险表示担忧，而 londons\_explore 则质疑其余约 91%产能究竟被哪些产品消耗。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cisoclub.ru/ii-chipy-nvidia-mogli-zanjat-6-9-mirovyh-moshhnostej-litografii-v-zhjostkom-ultrafiolete/">ИИ-чипы Nvidia могли занять до 9 % мировых мощностей...</a></li>
<li><a href="https://dzen.ru/b/azFEfXwwMgo1H5tI">Чипы Nvidia занимают растущую долю мировых мощностей EUV ...</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#nvidia`, `#ai-hardware`, `#euv-lithography`, `#supply-chain`

---

<a id="item-tech-news-2"></a>
### [M4 Max 运行 Linux 空闲功耗更低，续航可达 macOS 的 2.8 倍](https://axxzywastaken.github.io/aurora-feed/) ⭐️ 7.0/10

社区测试显示，M4 Max MacBook 在 Linux 下空闲功耗为 2.56W，而 macOS 为 4.78W，低约 46%，空闲续航从约 21 小时提升至约 39 小时，最高可达 2.8 倍。测试者称 Linux 下静态桌面实现零 GPU 唤醒，后台任务运行在能效核上。作者明确指出测试条件有限：屏幕亮度调至很低，采样时长仅 12 秒，因此结果尚待更广泛的独立验证。

hackernews · cwaffles · 12月28日 00:56 · [社区讨论](https://news.ycombinator.com/item?id=51080048)

**「背景」** M4 Max 是苹果 2024 年推出的高端 Apple Silicon 芯片，搭载于 MacBook Pro 中，以强大性能著称，此前常被用于本地运行大语言模型等重负载任务（如各种基准测试视频所示）。不过该测试的作者 cwaffles 同时指出，实验是在低亮度、12 秒采样间隔的条件下进行的，而 macOS 上的 4.78W 待机功耗也与苹果官方宣称的能效水平形成对比；Apple Silicon MacBook 此前一直以极长续航为主要卖点，通常运行 macOS 时表现最佳。

**「影响」** 若该结果在不同亮度和真实负载下可复现，愿意为 M4 Max MacBook 安装 Linux 的开发者可能获得显著更长的电池续航，但需接受 Linux 对 Apple Silicon 硬件功能支持的取舍（如摄像头、音频等外设的兼容性因配置而异）。

**「社区讨论」** 评论者 kbuck 认为，如果数据可靠，Linux 加 Apple 硬件将成为最佳开发者笔记本组合，并抱怨 macOS 需要大量后台工具来修补默认体验；kinnth 则询问是否有办法在不上手 Linux 的情况下先在自己的 MacBook 上验证这一差距。这些属于个人观点与疑问，测试本身的样本量小、条件受限，尚无独立复现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=OwUm-4I22QI">M 4 MAX MacBook Pro BENCHMARKED: Deepseek v3 vs ... - YouTube</a></li>
<li><a href="https://www.tomsguide.com/computing/laptops/i-just-tested-the-macbook-pro-m4-pro-battery-and-its-the-longest-lasting-laptop-ever">I just tested the MacBook Pro M 4 Pro battery — and... | Tom&#x27;s Guide</a></li>

</ul>
</details>

**标签**: `#linux`, `#apple-silicon`, `#battery-life`, `#power-management`, `#macbook`

---

<a id="item-tech-news-3"></a>
### [评论文章：AI 能力集中于少数企业可能‘抽走梯子’](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 7.0/10

作者 joshstrange 于 2026 年 12 月 27 日发表评论文章，认为将前沿 AI 能力集中到少数几家公司手中，会剥夺独立研究者和社会使用这些工具的机会，即所谓“抽走梯子”（pulling up the ladder）。文章将开放获取 AI 模型定位为既关乎创新、也关乎公正的问题，并主张前沿模型应进入公共领域。需要说明的是，这是一篇观点性文章，其核心论断属于推测而非已发生的事实；该文在 Hacker News 上引发广泛讨论（1126 分、511 条评论），作者本人也在评论区参与讨论。

hackernews · joshstrange · 12月27日 15:02 · [社区讨论](https://news.ycombinator.com/item?id=51074546)

**「背景」** 这篇文章讨论的是 AI 行业中“开放权重模型”与“闭源模型”之争：近年来前沿模型主要由少数公司（如 Anthropic、OpenAI、Google）以闭源 API 形式提供，而 Meta 等曾开放模型权重的做法引发了关于开放生态能否持续的争论。作者的观点正是建立在这一背景下——若前沿能力日益集中在少数企业手中，独立研究者、开源社区和普通用户对最先进模型的访问可能受到限制，这是文章所称“抽走梯子”的具体含义。

**「社区讨论」** 评论者 dw\_arthur 对未来前景表示担忧，认为如果不在少数美国公司的相关部门任职，普通人和研究者可能无法再用 AI 做研究，并希望 2026 年不会成为“AI 对普通人有用程度的高点”。另有评论者如 skybrian 提出不同思路，认为文章预设“平等”为目标并不现实，个人追求对 AI 实验室的“独立性”（例如随时可以切换到其他模型）比与巨头竞争更可行；作者 joshstrange 则在评论中表示文章删减了关于前沿模型应进入公共领域的论述，可能另写一篇展开。

**标签**: `#AI policy`, `#open source AI`, `#tech industry consolidation`, `#frontier models`, `#societal impact of AI`

---

<a id="item-tech-news-4"></a>
### [JSON Huang：一种在 GPU 上解析 JSON 的并行算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

作者 matthewmatthew 发表了一篇介绍在 GPU 上解析 JSON 的算法的文章，核心思路是利用并行扫描（prefix sum/前缀和）来并行化解析过程，并附带了其开源实现 \`pleasant\`（GitHub: friendlymatthew/pleasant）。作者表示正在本地优化该解析器，目标是同时在原始吞吐量和能耗效率上超越 CPU 端的 simdjson，并使用 graph.profile\(\) 分析 GPU 耗时来指导优化，但这些性能对比尚属作者自述，缺乏独立测量验证。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** 在 CPU 上，解析 JSON 的高性能方案以 simdjson 等利用 SIMD 指令的实现为代表，而 GPU 端此前已有类似工作：ASPLOS &\#x27;26 上发表的 cuJSON 项目提出了一种面向 GPU 架构、少分支、高并行的 JSON 解析算法，并开源了代码。本文作者展示的算法利用并行扫描（前缀和）来处理 JSON 的状态机解析，这一思路与这类 GPU 解析器的工作属于同一方向。

**「影响」** 对处理大规模 JSON 数据的系统（如分析型数据库）开发者而言，GPU 解析是否划算取决于数据规模与传输开销：社区讨论指出，对小文档，主机与 GPU 之间的数据传输开销会吞掉并行化收益；只有在大文件或批量处理、且解析结果留在 GPU 上的场景才可能获益。评论者并指出该领域已有发表在 ASPLOS 的 cuJSON 项目（GitHub: AutomataLab/cuJSON），提示关注者可对比现有方案。

**「社区讨论」** HN 讨论主要围绕实际性能展开：resarytrew 认为小文档场景 GPU 收益会被开销抵消，呼吁补充计入数据传输的测量；ashvardanian 分享了 StringZilla v6 中带 NVIDIA/AMD/Apple GPU 后端的实践，用于在 Ustore 数据库中桥接 OLTP 与 OLAP。也有人称赞文章对前缀和及将状态机映射到其上的讲解质量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/AutomataLab/cuJSON">GitHub - AutomataLab/cuJSON: cuJSON: A Highly Parallel JSON ...</a></li>
<li><a href="https://dl.acm.org/doi/10.1145/3760250.3762222">cuJSON: A Highly Parallel JSON Parser for GPUs</a></li>

</ul>
</details>

**标签**: `#gpu`, `#json-parsing`, `#parallel-computing`, `#prefix-sum`, `#simd`

---

<a id="item-tech-news-5"></a>
### [第 40 届混沌通信大会 Model\_Citizens 开幕，直播链接已公布](https://events.ccc.de/congress/2026/infos/startpage.html) ⭐️ 7.0/10

第 40 届混沌通信大会（40C3）以 Model\_Citizens 为主题举行，官方大会页面已上线，直播地址为 streaming.media.ccc.de/40c3。这是黑客、安全与系统社区的重要年度活动。评论区有社区成员分享了直播链接以及各自关注的演讲，包括 Routing ohne CPU、Fuzzing is not dead 和基于 Lean 的形式化验证。

hackernews · sebastian\_z · 12月27日 15:05 · [社区讨论](https://news.ycombinator.com/item?id=51074580)

**「背景」** 混沌通信大会（Chaos Communication Congress）是由混沌计算机俱乐部（Chaos Computer Club）每年举办的黑客大会，内容涵盖安全、密码学、隐私与网络言论自由等技术与政治议题的讲座和工作坊。本届是该大会的第 40 届，主题为 &quot;Model\_Citizens&quot;，官方提供了完整的日程安排及聚合的活动与派对列表，供现场和远程参与者查阅。

**「影响」** 对于无法到场的参与者和关注者，官方直播使全部演讲可以远程观看；观众可在会议日程（HUB）中查看各演讲的时间安排并规划自己的议程。

**「社区讨论」** 评论中有用户指出，值得关注的演讲选择逐年变少，认为大会整体质量可能在下滑，这与大会仍是社区焦点的事实形成对比。另有用户建议第三方应用 NewPipie 改进 CCC 视频的发现功能，称目前事件列表排序混乱、难以浏览。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Chaos_Communication_Congress">Chaos Communication Congress - Wikipedia</a></li>
<li><a href="https://events.ccc.de/congress/2026/infos/startpage.html">40th Chaos Communication Congress</a></li>
<li><a href="https://events.ccc.de/en/category/40c3/">40C3: Model Citizens (2026) - CCC Event Blog</a></li>

</ul>
</details>

**标签**: `#security`, `#conferences`, `#open-source`, `#systems`, `#community`

---

<a id="item-tech-news-6"></a>
### [Asahi Linux 发布 7.4 进度报告：触觉引擎与音频逆向工程细节公开](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

Asahi Linux 项目发布了第 7.4 期进度报告，继续记录其对 Apple Silicon 硬件的逆向工程与驱动开发工作。报告内容包括对苹果触控板及 Taptic Engine 的深入拆解（该引擎被描述为一个由电磁感应驱动弹簧配重的微型装置，可通过精确控制振动波形实现表面任意点的构造性干涉），以及对音频采样率异常（&quot;Sample rate shenanigans&quot;）等问题的技术分析。该报告在 Hacker News 上获得约 469 点关注和 190 条评论，属于项目的常规增量进展汇报，而非重大版本发布。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 是一个旨在让 Linux 在 Apple Silicon（M1/M2 系列芯片）Mac 上运行的反向工程项目。由于苹果从未公开这些硬件的文档，团队需要逐个逆向实现触控板、音频、GPU 等组件的驱动，因此该项目以定期的进展报告形式公布驱动开发与硬件分析成果，本次 7.4 号报告即是这一系列的最新一期。

**「社区讨论」** 评论者普遍称赞报告的技术深度，kamjon 认为 Asahi 对触控板的拆解细致程度超过其见过的任何资料，cavoirom 也对采样率逆向工程所需的知识表示佩服。部分用户仍在观望：Markil3 因历史电池续航和睡眠 bug 顾虑暂未在 M1 Air 上安装并询问近期改进，justauserid 则表示要等 Touch ID 支持后再考虑安装。

**标签**: `#linux`, `#apple-silicon`, `#reverse-engineering`, `#kernel-development`, `#open-source`

---

<a id="item-tech-news-7"></a>
### [AI debt insurance cost surges to record level](https://www.ft.com/content/919bc3ef-13a5-41d0-8871-afe4666240de) ⭐️ 7.0/10

Insurance costs \(CDS spreads\) on AI-linked debt have surged to record levels, prompting discussion about market hedging against AI-sector risk and parallels to the financial crisis era.

hackernews · cs702 · 12月27日 19:28 · [社区讨论](https://news.ycombinator.com/item?id=51077249)

**标签**: `#ai-industry`, `#finance`, `#credit-risk`, `#market-analysis`, `#hackernews`

---

<a id="item-tech-news-8"></a>
### [Armin Ronacher 发布年终长文，探讨智能体工程对开源社区的冲击](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) ⭐️ 7.0/10

Simon Willison 在博客中链接并推荐了 Armin Ronacher 于 12 月 27 日发表的年终回顾文章《Endings and Beginnings》，该文讨论智能体工程（agentic engineering）的现状及其对开源与编程社区的影响。Ronacher 指出，无论 Python、Rust 还是 JavaScript 社区都将受到大语言模型的冲击，而许多资深从业者选择退出这场讨论，恰恰是现在最需要他们的声音与经验的时候。他同时提醒，开源与自由软件社区争取宽松许可下自由软件的斗争早已取得胜利，如今环境已剧变——模型基于公开信息训练，但先行企业的门正在关上；尽管社区视之为生存威胁，部分变化实际上与社区最初倡导的价值观是一致的。

rss · Simon Willison · 12月27日 11:54

**「背景」** Armin Ronacher 是知名开源工具的作者（如 Flask 等 Python 生态项目），其年末长文讨论的是&quot;代理式工程&quot;（agentic engineering）——即让大语言模型编码代理承担大量开发工作的实践方式。原文指出，语言生态可能越来越多地为代理而非人类编写文档和工具链，而这一转变正冲击 Python、Rust、JavaScript 等开源社区。

**「影响」** 对于开源维护者和贡献者而言，这篇文章提出的一个具体关切是：拒绝使用或讨论 AI 编码工具的资深开发者可能在重塑编程劳动形态的关键讨论中缺席，而他们的经验对于引导这些社区的方向尤为重要。Willison 对此表示认同，并呼吁更多选择退出的人参与到对话中来。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings/">Endings and Beginnings | Armin Ronacher &#x27;s Thoughts and Writings</a></li>

</ul>
</details>

**标签**: `#agentic-engineering`, `#open-source`, `#AI`, `#software-engineering`, `#commentary`

---

<a id="item-tech-news-9"></a>
### [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 7.0/10

SK 海力士宣布提前量产下一代 AI 用高带宽内存 HBM4E，八层 32 GB 版本率先投产，能效较 HBM4 提升逾 20%，加剧与三星的竞争。

telegram · zaihuapd · 12月27日 06:06

**标签**: `#HBM4E`, `#SK海力士`, `#AI硬件`, `#存储器`, `#半导体`

---

<a id="item-tech-news-10"></a>
### [OpenAI 称其 AI 证明 BSD 猜想更强形式，尚待独立验证](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 7.0/10

OpenAI 宣称其内部 AI 已证明伯奇和斯温纳顿-戴尔猜想（BSD 猜想）的更强形式，该猜想是七大千禧年大奖难题之一。证明结果已发布在 GitHub 上，距其 12 月 19 日宣布较弱形式的证明仅隔 6 天。据报道，该模型在证明过程中提出两个新数学理论，其中一个延伸出 4 篇配套长文；伦敦数学教授 Abhishek Saha 称这显示出类似递归自我改进的迹象。这两份证明目前均未经独立审查和验证，属于 OpenAI 的单方声明而非已获数学界认可的结果。

telegram · zaihuapd · 12月27日 13:53

**「背景」** BSD 猜想是关于椭圆曲线和阿贝尔簇的千禧年大奖难题之一，其更强形式包括两部分：涉及曲线秩（rank）的等式，以及一个关于首项系数的精确公式。此前的 12 月 19 日，OpenAI 曾宣称一个未发布的模型证明了该猜想的较弱形式（有理数域上所有椭圆曲线的秩部分），其 Lean 形式化证明通过了全部 48 项检查；本次的更强形式证明距该声明仅 6 天。

**「潜在影响」** 在独立验证完成之前，数学界不会将此视为已解决的难题，相关结论不应被当作定论引用；对关注 AI 用于数学研究的开发者而言，GitHub 上公开的证明文本是检验这一声明的直接途径，值得追踪其同行评审进展。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptobriefing.com/openai-ai-birch-swinnerton-dyer-stronger-proof/">OpenAI says its AI proved the stronger Birch and Swinnerton - Dyer ...</a></li>
<li><a href="https://www.datacamp.com/blog/openai-claims-proof-birch-and-swinnerton-dyer">Birch and Swinnerton - Dyer : OpenAI &#x27;s AI Proof Explained | DataCamp</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#mathematics`, `#OpenAI`, `#research`, `#AI-for-math`

---

<a id="item-tech-news-11"></a>
### [特朗普拒绝签署芯片出口管制法案，但也不否决，法案仍将于 1 月 1 日成法](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 7.0/10

Trump declines to sign but doesn&\#x27;t veto the 2026 Export Control Modernization Act, which codifies AI chip export restrictions into law and will take effect January 1, 2027.

telegram · zaihuapd · 12月28日 01:01

**标签**: `#export controls`, `#semiconductors`, `#AI chips`, `#US-China policy`, `#Nvidia`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国前 11 月工业企业利润增长 14.8%，电子设备利润翻倍](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

国家统计局 12 月 27 日公布，2026 年前 11 个月中国规模以上工业企业利润同比增长 14.8%，达 7.45 万亿元人民币，其中电子设备制造业利润同比增长 103.1%，官方将其归因于人工智能相关设备的持续需求。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 工业企业利润是国家统计局按月发布的宏观经济指标，反映工业企业的整体盈利状况，可与上年同期数据对比以观察经济走势。

**「影响」** 这一行业分化显示电子设备制造企业受益于 AI 设备需求，而其他工业行业的盈利表现可能明显弱于整体平均增速。

**标签**: `#中国工业利润`, `#宏观经济数据`, `#电子设备制造`, `#人工智能`, `#国家统计局`

---