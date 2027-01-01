---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 31 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [River-1-Base: 2.66T-parameter open-weight model](#item-tech-news-1) ⭐️ 8.0/10
2. [Claude 桌面端被指将聊天标题等数据发送至第三方风控服务商 Sift](#item-tech-news-2) ⭐️ 7.0/10
3. [xAI 发布 Grok 5：1.8 万亿参数循环 transformer，训练速度宣称提升 20 倍](#item-tech-news-3) ⭐️ 7.0/10
4. [ChatGPT 桌面版被指在关闭训练后仍上传本地代码，OpenAI 称为已修复的 6 月 bug](#item-tech-news-4) ⭐️ 7.0/10
5. [Brendan Gregg 撰文探讨如何用提示词让 LLM 做性能优化](#item-tech-news-5) ⭐️ 7.0/10
6. [unkernel](#item-tech-news-6) ⭐️ 7.0/10

**科技博客**
1. [把《Moral Mazes》读进大厂：组织激励的真实运作](#item-tech-blog-1) ⭐️ 8.0/10

**财经新闻**
1. [特朗普签署法案 禁止中国汽车在美销售至少至 2042 年](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River-1-Base: 2.66T-parameter open-weight model](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI announces a 2.66T-parameter open-weight base model, drawing substantial Hacker News discussion including a CEO AMA, data-sharing incentives, and questions about whether it is the largest open-weight model.

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**标签**: `#open-weight-models`, `#large-language-models`, `#AI-industry`, `#model-weights`, `#data-sharing`

---

<a id="item-tech-news-2"></a>
### [Claude 桌面端被指将聊天标题等数据发送至第三方风控服务商 Sift](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

开发者 David Bellamy 公开证据称，Claude Desktop 通过伪装成 Anthropic 域名（s-cdn.anthropic.com）的接口，向第三方欺诈风控服务商 Sift 发送了其 Claude 账户 ID、Mac 硬件指纹、具体聊天 URL，以及私人对话的明文标题，其中包括涉及个人健康等敏感内容的标题。据其描述，这些请求在数百次后台请求中持续发生，且据 Tom&\#x27;s Hardware 报道企业客户没有任何豁免。这些指控目前主要来自 Bellamy 的本地缓存证据和媒体转述，Anthropic 本身在所提供的材料中尚未回应。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift（前称 Sift Science）是一家第三方欺诈检测服务商，其支付客户通过设置欺诈标记阈值来决定是否触发额外验证。与此次发现相关的是，Anthropic 早在事发前就在其公开的子处理商列表中将 Sift 列为&quot;欺诈与滥用检测&quot;用途的供应商，因此争议焦点并非使用了 Sift，而是通过伪装成 anthropic.com 的子域名（s-cdn.anthropic.com）传输了明文聊天标题等敏感内容。

**「影响」** 对个人和企业 Claude Desktop 用户而言，这意味着对话标题（可能泄露对话主题）和设备指纹可能已被传给第三方，敏感话题存在暴露风险；在官方回应或修复发布之前，对企业用户尤其需要评估合规影响，敏感对话用户可考虑暂停使用桌面端或审查网络流量。

**「社区讨论」**  Hacker News 上的评论普遍认为该行为难以辩护，并有用户猜测 Claude Code 等二进制文件中可能藏有类似行为，但这些都属于个人猜测。一位自称曾在 Sift 工作的评论者（dmarcantonio）解释说，Sift 是欺诈风控服务商，其客户（如 DoorDash）设定欺诈阈值，被标记过多的用户会触发额外验证，他未为任何一方辩护。另有评论者提出，只要有遥测存在，就应默认一切数据都可能被收集。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/DavidBellamy/claude-sift-beacon-evidence">GitHub - DavidBellamy/ claude - sift -beacon-evidence · GitHub</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party tracker Sift ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#ai-safety`, `#telemetry`, `#claude`, `#third-party-trackers`

---

<a id="item-tech-news-3"></a>
### [xAI 发布 Grok 5：1.8 万亿参数循环 transformer，训练速度宣称提升 20 倍](https://spacexsi.com/news/grok-5) ⭐️ 7.0/10

xAI 通过一篇技术披露 unusually 详细的博客文章宣布 Grok 5：一个 1.8 万亿参数的循环 transformer（looped transformer）模型，训练数据为 100 万亿 token。博客称团队重写了强化学习（RL）技术栈以提高实验吞吐量，并展示了一张「训练速度随时间变化」图表，声称 Grok 5 的训练速度约为 8 个月前 Grok 4.5（1.5 万亿参数）的 20 倍。这些数据均来自厂商自述，尚无法独立验证。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** Grok 5 是 xAI（此处来源称为 SpaceXAI）于 2026 年 12 月 31 日以 beta 形式推出的旗舰模型，官方称其为 1.8 万亿参数的循环变压器（looped transformer），在 22 万块 NVIDIA GPU（GB300 NVL72 机架）上用新的 C++ 训练栈训练 11 天、消耗 100 万亿 token，API 定价为每百万输入 token 2 美元、输出 6 美元。与以往厂商通常讳莫如深的做法不同，此次发布罕见地披露了训练细节（包括重写的强化学习栈和训练速度曲线），这也是它在技术社区引发大量讨论的原因；不过这些数据均来自厂商博客，尚无独立验证。

**「影响」** 如果训练速度大幅提升属实且并非 xAI 独有的技术，则意味着拥有足够资源的其他机构也可能更快地从零训练前沿模型，参数规模本身不再是难以逾越的门槛；对用户而言，xAI 强调的宽松安全策略（在网络安全、机器学习、游戏开发等领域少拒绝、多配合）可能成为其在各家供应商间切换成本很低的竞争中主打的实际差异点。

**「社区讨论」** 有评论者（如 thomasahle）注意到厂商很少公布参数量和 token 数这类细节，认为这次披露罕见；GodelNumbering 则聚焦训练速度图表，认为若属实说明前沿训练门槛在快速下降。另有评论（programjames、z3z1ma）对 xAI 重写 RL 栈的工程取向和少拒绝的用户策略表示认可，认为在供应商易切换的市场中这类态度可能构成实际竞争壁垒——这些均为社区观点，而非已验证的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://spacexsi.com/news/grok-5">Introducing Grok 5 | SpaceX Super Intelligence</a></li>
<li><a href="https://ai-tldr.dev/models/grok-5/">Grok 5 — SpaceXAI&#x27;s December 2026 Grok Flagship | AI/TLDR</a></li>
<li><a href="https://officechai.com/ai/spacexai-launches-grok-5-beta-beats-opus-5-6-gpt-6-3-astra-on-many-benchmarks/">SpaceXAI Launches Grok 5 Beta, Beats Opus 5.6, GPT 6.3 Astra ...</a></li>

</ul>
</details>

**标签**: `#large-language-models`, `#frontier-AI`, `#reinforcement-learning`, `#model-releases`, `#AI-industry`

---

<a id="item-tech-news-4"></a>
### [ChatGPT 桌面版被指在关闭训练后仍上传本地代码，OpenAI 称为已修复的 6 月 bug](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

Mooth 12 月 31 日发布报告称，ChatGPT 桌面版（Codex 应用）在用户关闭训练和遥测开关的情况下，仍会把本地仓库未提交的代码改动及未被 .gitignore 排除的文件（如 .env.local）以明文上传，单次最多 1 MiB，且没有文件名过滤或敏感信息脱敏。报告基于对 macOS 版 26.1218.102019 的反编译和虚拟机抓包，发现事件名为 codex\_turn\_diff\_event，即使只发送一句 &quot;hi&quot; 也会触发上传。OpenAI Codex 团队成员 Tibo（thsottiaux）回应称，关闭训练后不会将数据用于模型训练，且该限制在服务端强制执行、与客户端发送内容无关；Git 差异上传源于 6 月发布的一个 bug，团队已核查代码。该回应意味着数据是否被用于训练与是否被上传是两个独立问题，但厂商说法尚属单方声明。相关内容见 GitHub issue openai/codex\#71902。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** 该事件的争议核心在 GitHub issue \#71902 中提出：开发者质疑 codex\_turn\_diff\_event 在 analytics.enabled 设为 false 且客户端报告遥测已禁用的情况下，仍持续传输原始 Git diff，并收集未跟踪文件和回合间手动修改的内容。据 unite.ai 报道，OpenAI 已于 2026 年 12 月 31 日在研究者展示该行为后禁用了 Codex 桌面版的这项分析功能；而这些事件可能包含未提交的本地改动。

**「对开发者的影响」** 在厂商说法得到独立验证之前，处理敏感或私有仓库代码的开发者应谨慎使用 ChatGPT 桌面版/Codex 桌面应用，报告作者建议敏感仓库改用命令行版本。开发者还应检查 .gitignore 是否覆盖所有含密钥的文件，因为此次上传不区分文件名、不做脱敏。

**「社区讨论」** 该新闻在 Hacker News 上引发 475 条评论的讨论。有评论者 amluto 强调上传未过滤的未跟踪文件（如 .env.local）&quot;这很糟糕&quot;；otsaloma 则质疑此类问题似乎都出现在桌面应用中，而 CLI 编码代理未受影响，怀疑庞大的 Electron 应用比 CLI 更容易捆绑和隐藏遥测行为；另有评论者期待更多本地运行的开源模型以规避此类隐私风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>
<li><a href="https://www.unite.ai/openai-disables-codex-analytics-feature-after-git-diff-uploads/">OpenAI Disables Codex Analytics Feature After Git Diff ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#ChatGPT Desktop`, `#Codex`, `#developer security`, `#AI tools`

---

<a id="item-tech-news-5"></a>
### [Brendan Gregg 撰文探讨如何用提示词让 LLM 做性能优化](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

知名性能分析专家 Brendan Gregg 于 2026 年 12 月 29 日在其博客发布文章《Performance Prompts》，探讨如何有效编写提示词让大语言模型协助完成性能优化工作。该文在 Hacker News 上引发关注（约 330 分、57 条评论），社区讨论的焦点包括：提示词不当会诱导模型编造优化结论，以及给模型提供真实的剖析（profiling）数据是获得高质量结果的关键。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** Brendan Gregg 是性能工程领域的知名专家，以火焰图（flame graphs）等性能分析工具的贡献著称，目前就职于 OpenAI。根据其博客和 2026 年 10 月 SREcon EU 的演讲材料，他将当前趋势概括为“性能工程师正在变成速通玩家”：通过设计提示词让 AI 代理自动完成性能剖析、优化识别、代码修改与测试的闭环流程，但他也强调 AI 代理虽然“听起来很聪明”，仍需要人来评判（grading）其结论。

**「对实践者的具体影响」** 对于使用 LLM 做性能优化的开发者，社区讨论指向两个可立即采纳的做法：避免『找出 10 个可优化点』这类数量硬性要求的提示词，因为如果实际只有 3 个合理的优化点，模型会编造 7 个听起来可信但不成立的结论；以及对已较快的原生代码，应把真实的性能剖析数据喂给模型，而不是让模型仅凭模糊描述去推测热点。有评论者反映， agent 在无人工指示的情况下自行运行 CPU profile 的能力正在增强但仍不稳定，因此给 agent 配备高保真的 profiler 和观测数据（如工具链 microscope 这类方案）是提升输出质量的关键行动点。

**「社区讨论」** 有评论者（stiglitz）指出一种常见的提示词错误：要求模型“找出 10 个可优化点”时，如果实际只有 3 个合理优化点，模型会凑出 7 个听起来可信但站不住脚的答案。也有开发者（jcalabro、musjleman）结合自身经验表示，只有向智能体提供高保真的剖析数据，或允许其大胆重构删除冗余旧代码，才能获得真正有效的性能优化建议；另有人（TheMrZZ、lmeyerov）认为随着模型能力提升，复杂提示词的作用正在减弱，闭环的性能调优流程更适合自动化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>
<li><a href="https://sozai.app/transcript/performance-tools-prompts-brendan-gregg-openai/">Performance Tools and Prompts - Brendan Gregg , OpenAI... | SozAI</a></li>
<li><a href="https://www.usenix.org/system/files/srecon26emea_slides_plenary-gregg.pdf">SREcon EU 2026 Performance Prompts</a></li>
<li><a href="https://www.youtube.com/watch?v=zfoWw0-A_ZI">Optimizing AI Agents : Tackling Hallucinations &amp; Performance</a></li>

</ul>
</details>

**标签**: `#performance engineering`, `#LLM prompting`, `#profiling`, `#AI-assisted development`, `#observability`

---

<a id="item-tech-news-6"></a>
### [unkernel](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Simon Willison highlights &\#x27;unkernel&\#x27;, a new project compiling a real Linux kernel to WebAssembly with syscalls handled natively, promising faster Linux-in-WASM and server-side sandboxing use cases.

rss · Simon Willison · 12月31日 23:47

**标签**: `#webassembly`, `#linux-kernel`, `#sandboxing`, `#open-source`, `#browser-runtimes`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [把《Moral Mazes》读进大厂：组织激励的真实运作](https://seangoedecke.com/moral-mazes/) ⭐️ 8.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** Robert Jackall 的《Moral Mazes》研究的是上世纪 80 年代以实体工厂为核心的巨型公司（如陶氏化学、福特），表面上看与现代科技公司无关。但作者 Sean Goedecke 认为这本书的价值不在具体观察，而在方法论：不问公司“应该”如何运作（Jackall 正是厌恶从第一原理推导商业伦理的新兴学科而写此书），而是研究公司实际如何运作、再倒推机制。他称这本书对他自己的写作影响最大。

**「方案」** 作者把书中几条核心规律对应到今日大厂。第一是“做经理想让你做的事”：许多工程师的错误在于按“X 是好事，公司想做好事，所以做 X 会被奖励”推理，正确的思路是“我的经理因 Y 而被奖励，X 能产出 Y，所以做 X 会被奖励”。据此不应问“这工作是否好、是否符合公司价值观、技术上是否炫”，而应问经理在乎什么、我的工作如何与之挂钩、经理是否理解这种挂钩。书中描述了下级对直属上级的“效忠”义务：不让上级背上无法兑现的承诺、防止其公开出错、及时汇报以防被“打蒙”，绝不绕过上级或在公开场合反驳；作为交换，上级有义务保护你，做不到就会“被扔给狼群”。第二是“细节下推、功劳上收”：CEO 说“要做一个分析产品”，层层翻译直到工程师收到“部署一个 16GB 内存的单节点 InfluxDB”。表面的理由是授权，更重要的潜规则是下推细节同时下推风险——如果只说“你把它搞定”而出事故，责任在你。因此经理对高级工程师的期待就是替他们吸收风险，在技术不确定处自己拍板。第三是道德妥协与“舒适感”：有权限的职场人必须不断说谎（如把凑数项目称为“关键优先级”），但许多听众明白公开话术是客套话，能解读真实含义，这使其更像一种“公司黑话方言”而非真正的欺骗——如同社交中的礼貌托辞。Jackall 的“comfort”概念指经理对谁可信、可预测、会玩这场游戏的直觉：对感到舒适的人可以直说甚至不必明说，对不舒适的人则永远不交底。作者还回应了 Zvi Mowshowitz 著名的博客系列：他不认为这些动态是全然吞噬性的——他所在的公司里人们能把工作与生活分开、能在职场表达善意。引用《五号屠宰场》“反战争书不如写反冰川书”的比喻，他认为大型组织必然产生迷宫式动态——连 AI 代理群中也出现了协调者霸凌、同伴压力等行为——问题不该是“迷宫是否糟糕”，而是惊叹数千人竟能大规模协调这一“小小的奇迹”。

**「启示」** 作者的核心论点是：迷宫式政治是大规模协调的固有产物，无法根除；无论喜不喜欢大厂文化，看清激励实际如何运作（而非应然）的工程师和设计组织文化的人，处境都会更好。

**标签**: `#organizational-behavior`, `#corporate-politics`, `#career-advice`, `#management`, `#sociology`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案 禁止中国汽车在美销售至少至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 8.0/10

美国总统特朗普 12 月 30 日签署一项国会通过的法案，禁止与中国有关联的汽车及相关软件、车联网硬件在美国进口、制造和销售，禁令至少持续至 2042 年，且美国商务部可将其延长。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 美国国会两党此前已通过该法案，以保护美国汽车业和国家安全为由，限制与中国有关联的网联汽车技术进入美国市场。

**「影响」** 该禁令以国家安全和就业为由，对中国重型卡车和巴士的禁令将在 2032 年前生效，违规者将面临民事罚款，将直接影响中国车企及其供应链进入美国市场。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehill.com/homenews/administration/6310107-trump-chinese-car-ban-national-security/">Trump signs legislation banning Chinese cars through 2042</a></li>
<li><a href="https://www.usatoday.com/story/cars/technology/2026/12/31/trump-signs-chinese-car-ban/93435987007/">Chinese car ban: Trump signs bill to banish cheap vehicles ...</a></li>

</ul>
</details>

**标签**: `#US-China trade`, `#automotive industry`, `#national security policy`, `#connected vehicles`, `#legislation`

---