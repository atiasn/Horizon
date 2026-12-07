---
layout: default
title: "Horizon Summary: 2026-12-07 (ZH)"
date: 2026-12-07
lang: zh
---

> 从 31 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [Anonymous Lean proof of resolution of singularities](#item-tech-news-1) ⭐️ 8.0/10
2. [腾讯开源数学模型据称解决 140 道开放难题中的 65 道](#item-tech-news-2) ⭐️ 8.0/10
3. [NSA weighing restrictions on AI-powered cryptography work](#item-tech-news-3) ⭐️ 8.0/10
4. [谷歌 DeepMind 开源 Formal Papers：近 2.8 万篇论文的 Lean 4 形式化验证](#item-tech-news-4) ⭐️ 8.0/10
5. [LLM UI smells and how to avoid them](#item-tech-news-5) ⭐️ 7.0/10
6. [互动网站演示用新攻击破解玩具椭圆曲线](#item-tech-news-6) ⭐️ 7.0/10
7. [天问二号完成小行星 2016HO3 首次采样，计划 2027 年送样本回地球](#item-tech-news-7) ⭐️ 7.0/10

**财经新闻**
1. [纳斯达克正式开启每周 5 天、每天 23 小时交易模式](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anonymous Lean proof of resolution of singularities](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 8.0/10

An anonymous Lean proof of resolution of singularities, a long-open algebraic geometry problem, has been posted and is drawing substantial community scrutiny.

hackernews · fireflysentinel · 12月7日 01:58 · [社区讨论](https://news.ycombinator.com/item?id=50790089)

**标签**: `#formal-verification`, `#lean`, `#algebraic-geometry`, `#mathematics`, `#machine-assisted-proof`

---

<a id="item-tech-news-2"></a>
### [腾讯开源数学模型据称解决 140 道开放难题中的 65 道](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

据腾讯研究页面介绍,其开源的数学专用模型 Hy4\(8000 亿参数、500 亿激活参数\)与多智能体定理证明系统 HyProver 据称在 140 道基准开放数学问题中解决了 65 道,其中包括一道长期悬而未决的难题。其中 52 道由独立的 Hy4 模型直接解决,另外 13 道由 Hy4 与 HyProver 配合解决。这些结果目前来自厂商研究页面,尚未得到独立验证,模型规模等部分细节仍未确认。

hackernews · iamjs · 12月6日 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50784883)

**「背景：数字争议与破解方式」** 围绕“65 道问题”的表述此前曾引发混淆——有读者误以为这是被解决的一道悬而未决问题的题龄（即一个存在 65 年的难题），而非 solved 问题总数。根据该讨论帖中被引述的说明，实际含义是：腾讯的系统在 140 道 benchmark 开放数学问题中解决了 65 道，其中 52 道由独立运行的 Hy4 模型直接解决，另外 13 道则是在 Hy4 与其多智能体定理证明系统 HyProver 配合时取得的；另一篇报道提到的对应数字（52 道独立解决、配合 HyProver 再解决约 12 道）略有出入，说明各家转述的具体统计尚未完全一致。

**「影响」** 对使用 Lean 进行形式化验证的研究者而言,社区独立基准显示 Hy4-Flash 在 AutoFormBench 的同一 74 题子集上得分 32%,仅次于 Astra 6.2\(74%\)和 6.0\(63%\),明显高于 GLM5.3 Flash\(9.5%\)等模型;这意味着开源模型在 Lean 形式化任务上已具备一定实用价值,使用者可根据本地部署条件评估采用。

**「社区讨论」** 社区对结果的真实性和解读存在分歧:有人指出 Hy4 在 Artificial Analysis 智能指数上仅 35 分、性能不及更大规模模型,因此对开源模型解决开放数学难题的能力表示怀疑;也有人\(如 coffinbirth\)认为真正起作用的是 Lean 的试错反馈回路,本质上是投入足够算力和 token 的问题;另有评论\(lsb\)认为其参数效率值得注意,并推测本地 Qwen 模型配合合适的框架也能找到有趣的新结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50784883">Tencent solves 65 unsolved math problems with open -weight...</a></li>
<li><a href="https://candoru.ru/tencent-hy4-hyprover-math-problems/">ИИ-модель Tencent Hy 4 и система HyProver решили 64... - Candoru</a></li>

</ul>
</details>

**标签**: `#open-source-models`, `#mathematics`, `#formal-verification`, `#lean`, `#theorem-proving`

---

<a id="item-tech-news-3"></a>
### [NSA weighing restrictions on AI-powered cryptography work](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 8.0/10

The NSA is reportedly considering restrictions on AI-assisted cryptography work, prompting debate over crypto security and government control of frontier AI labs.

hackernews · m-hodges · 12月6日 20:29 · [社区讨论](https://news.ycombinator.com/item?id=50787397)

**标签**: `#cryptography`, `#national-security`, `#AI-policy`, `#regulation`

---

<a id="item-tech-news-4"></a>
### [谷歌 DeepMind 开源 Formal Papers：近 2.8 万篇论文的 Lean 4 形式化验证](https://github.com/google-deepmind/formal-papers) ⭐️ 8.0/10

谷歌 DeepMind 在 GitHub 开源了 Formal Papers 项目，包含 43 个仓库，收录由 AI 自主生成、经 Lean 4 内核检查的数学与计算机科学论文形式化版本，初始版本覆盖近 2.8 万篇论文。其中 1,109 篇论文被标注为“关键结论被证伪”，但 DeepMind 同时预计这部分内容存在错误，定理表述可能偏离原论文，因此这些标注不能直接等同于原论文确有错误。形式化代码本身已通过 Lean 4 内核检查，这一点是已发布的能力，而非厂商规划。

telegram · zaihuapd · 12月7日 00:19

**「背景：什么是论文的形式化验证」** 形式化验证是指把论文中的数学表述和证明翻译成 Lean 4 这类证明助手可读的代码，由计算机内核逐步检查每一步推理，从而发现人工审稿可能遗漏的逻辑漏洞。Formal Papers 项目采用 Apache 2.0 许可证，包含一个共享的 PaperLib 库和 42 个按论文发表时间分类的形式化仓库；官方 README 特别说明，每篇论文的 README.md 会记录将非形式化陈述翻译为 Lean 4 时遇到的偏差，这些偏差常源于原文省略的惯例、隐含的域假设或 AI 翻译错误，不应被解读为原论文本身有错的结论。

**「影响」** 使用或引用相关论文的研究者可将其作为额外的核查线索，但面对被标注为“关键结论被证伪”的论文时，应自行核对原始论文与形式化表述的差异，避免将 AI 形式化过程中的偏差误判为原论文的真实错误。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google-deepmind/formal-papers: Open collection of ...</a></li>
<li><a href="https://cellcog.ai/blog/google-deepmind-formal-papers/">Google DeepMind Formal Papers: AI Puts Math Papers in Lean</a></li>
<li><a href="https://vibemathlab.com/news/deepmind-formal-papers-lean-library-2026-12">DeepMind formal-papers: AI Lean formalizations of 28,000 papers</a></li>

</ul>
</details>

**标签**: `#formal-verification`, `#lean4`, `#deepmind`, `#theorem-proving`, `#open-source`

---

<a id="item-tech-news-5"></a>
### [LLM UI smells and how to avoid them](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) ⭐️ 7.0/10

A gist cataloging common &\#x27;slop&\#x27; patterns in LLM-generated UIs and how to avoid them, drawing notable community discussion on AI-era UX quality.

hackernews · supermatt · 12月6日 13:36 · [社区讨论](https://news.ycombinator.com/item?id=50783703)

**标签**: `#llm`, `#ui-ux`, `#ai-generated-code`, `#frontend`, `#agent-workflows`

---

<a id="item-tech-news-6"></a>
### [互动网站演示用新攻击破解玩具椭圆曲线](https://ecdlp.live/) ⭐️ 7.0/10

一个名为 ecdlp.live 的在线站点发布，允许用户在浏览器中探索用一种新攻击破解玩具/模型椭圆曲线，并配有排行榜。该项目由 Nick Sullivan 创建，基于 Hacker News 上的讨论，其目的是通过一系列模型曲线展示攻击在不同安全强度下所需的工作量与成本差异。这并非对 P-256 等标准曲线的实际突破——以约 80 位安全性为例，可演示的破解仍是数千万美元级别的投入。

hackernews · grittygrease · 12月6日 17:44 · [社区讨论](https://news.ycombinator.com/item?id=50785772)

**「背景」** 椭圆曲线（如 P-256）是现代公钥密码（TLS、比特币签名等）的基础，其安全性以“破解所需的计算工作量”来衡量，例如 80 位安全意味着约 2^80 次运算。该演示站点与近期现实相关：据以太坊基金会 2026 年 12 月 6 日发布的安全警告，被 Tornado Cash 等 SNARK 系统广泛使用的 BN254 曲线即使对经典（非量子）攻击者也应视为不安全，基金会敦促相关用户在未来数周内撤出资金，普通以太坊钱包资产不受影响。

**「影响」** 对安全从业者而言，该站点提供了一种直观量化离散对数攻击成本随曲线参数增长的方式。评论中提到的现实警示是：BN254 曲线仍在大约 2^100 工作因子的生产环境中使用，而以太坊基金会已于 2026 年 12 月 6 日发布安全警告，称其不再安全，相关项目应考虑迁移。

**「社区讨论」** Hacker News 用户 tptacek 猜测，站点的价值在于用 Python 代码和排行榜演示攻击在模型曲线上的成本梯度，因为对 P-256 这类真实曲线做同样演示在财务上不可行。另有用户 NelsonMinar 指出 BN254 在生产中以约 2^100 工作因子运行且以太坊基金会已发布不再安全的警告，int32\_64 则感叹 Satoshi 拥有 80 位安全强度的 18 年历史 DSA-1024 PGP 密钥至今未被破解。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.ethereum.org/2026/12/06/bn254-security-warning">A security warning about the BN254 curve | Ethereum ...</a></li>
<li><a href="https://blockchain.news/news/ethereum-foundation-bn254-security-warning">Ethereum Foundation Issues Security Warning on BN254 Curve</a></li>
<li><a href="https://crypto.news/ethereum-foundation-bn254-security-warning-tornado/">Ethereum Foundation declares BN254 insecure, urges Tornado ...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#elliptic-curves`, `#security`, `#attacker-tooling`

---

<a id="item-tech-news-7"></a>
### [天问二号完成小行星 2016HO3 首次采样，计划 2027 年送样本回地球](https://www.globaltimes.cn/page/202612/1375665.shtml) ⭐️ 7.0/10

据国家航天局确认，天问二号探测器于周六首次对小行星 2016HO3 完成采样并成功获取样本。探测器从距小行星表面约 30 米处自主对准采样区后垂直下降，于 11 时 59 分触地，采样完成后顺利升空。2016HO3 是迄今人类采样任务中体积最小的目标天体。自 2026 年 7 月 1 日与该小行星交会以来，探测器已获取高分辨率图像、光谱和热辐射数据，并计划在 2027 年 4 月启程返回地球前继续开展采样和科学探测。

telegram · zaihuapd · 12月6日 07:39

**「背景」** 天问二号是中国的近地小行星采样返回任务，目标天体 2016HO3（Kamoʻoalewa）是迄今最小的采样目标。探测器于 2026 年 7 月 1 日与该小行星交会，随后获取了高分辨率图像、光谱和热辐射数据，任务团队据此确定了小行星的轨道、自转特性、形状、大小、形态特征与表面性质，为本次自主采样提供了依据。

**「对深空探测的意义」** 若 2027 年 4 月的返回计划如期执行，这将是我国首次从地球轨道以外天体送回样本，同时 2016HO3 作为迄今最小的采样目标，其成功采样为后续小天体表面的自主接近与接触操作积累了工程经验。在返回之前，任务团队仍有机会通过后续采样进一步增加样本量，但具体返回着陆安排尚待官方公布。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.globaltimes.cn/page/202612/1375665.shtml">China&#x27;s Tianwen - 2 probe successfully conducts first asteroid ...</a></li>

</ul>
</details>

**标签**: `#space exploration`, `#Tianwen-2`, `#asteroid sampling`, `#CNSA`, `#planetary science`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [纳斯达克正式开启每周 5 天、每天 23 小时交易模式](https://www.nasdaq.com/newsroom/nasdaq-explains-what-is-23-5-trading?hl=zh-CN) ⭐️ 7.0/10

纳斯达克于 2026 年 12 月 6 日（北京时间 12 月 7 日）正式启动“23/5”交易模式，即每周 5 天、每天 23 小时连续交易，仅保留每天 1 小时（北京时间 09:00—10:00）维护暂停。

telegram · zaihuapd · 12月7日 02:41

**「背景」** 此前美股交易集中在常规时段加盘前盘后，夜间流动性有限；此次延长是应全天候定价需求的调整，纳斯达克、NYSE Arca 等美国交易所于 2026 年 12 月 6 日\(周日\)同步开设隔夜交易时段 \[tool-1-1\]。调整后，A 股交易时段与美股隔夜时段出现数小时重叠。

**「影响」** 新时段使 A 股与纳斯达克出现数小时重叠交易时间，两地市场事件可能互相影响，跨境交易的投资者需适应隔夜时段的价格波动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.euronews.com/2026/12/01/what-23-hour-trading-of-us-stocks-means-for-european-investors">What 23 -hour trading of US stocks means for European... | Euronews</a></li>

</ul>
</details>

**标签**: `#纳斯达克`, `#市场结构`, `#交易时段`, `#24小时交易`, `#A股联动`

---