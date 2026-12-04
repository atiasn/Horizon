---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 42 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [Chrome 将于 2027 年 3 月起停止信任 ECDSA P-256 CA 密钥](#item-tech-news-1) ⭐️ 8.0/10
2. [开源权重模型落后闭源前沿多少？一篇分析引发方法论争论](#item-tech-news-2) ⭐️ 8.0/10
3. [Cloudflare 计划 2027 年前实现全网后量子加密](#item-tech-news-3) ⭐️ 8.0/10
4. [Qwen4-35B-A3B](#item-tech-news-4) ⭐️ 8.0/10
5. [Tailscale v1.106 为 WireGuard 隧道引入后量子密钥交换](#item-tech-news-5) ⭐️ 8.0/10
6. [MiniMax 发布开源权重多模态 MoE 模型 M4](#item-tech-news-6) ⭐️ 8.0/10
7. [AWS re:Invent 2026：Amazon 以 Trainium3SR 进军低延迟 AI 芯片](#item-tech-news-7) ⭐️ 8.0/10
8. [I quit big tech to build with AI](#item-tech-news-8) ⭐️ 7.0/10
9. [Noema 文章：生成式 AI 时代的“智识债务”](#item-tech-news-9) ⭐️ 7.0/10
10. [Prelude 9B 以 Apache 2.0 开放训练数据、代码与日志](#item-tech-news-10) ⭐️ 7.0/10
11. [以太坊研究者提出量子紧急状态下的硬分叉救币方案](#item-tech-news-11) ⭐️ 7.0/10

**科技博客**
1. [vLLM 首日支持 Qwen4-35B-A3B：架构解析与零偏差 RL](#item-tech-blog-1) ⭐️ 8.0/10
2. [AI 数学并非靠暴力枚举](#item-tech-blog-2) ⭐️ 6.0/10

**财经新闻**
1. [美国放宽电力设施建设监管，特朗普称将赶上中国](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Chrome 将于 2027 年 3 月起停止信任 ECDSA P-256 CA 密钥](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Chrome 安全团队宣布，自 2027 年 3 月 15 日起将不再信任使用 ECDSA P-256（secp256r1）密钥的证书颁发机构（CA）。这意味着证书链挂在这类 CA 下的网站需要在截止日期前更换证书，否则访问时会出现全屏警告页。该计划目前是浏览器厂商公布的政策安排，尚非已生效的变更；同日 Mozilla 也表示，因美国国安局建议尽快迁移后量子密码，Firefox 将调整密钥共享配置，在无法使用混合后量子方案时优先采用 P-384 而非 P-256。

hackernews · arwt · 12月4日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50756729)

**「背景」** ECDSA P-256（secp256r1）是目前网络上最常见的椭圆曲线签名密钥类型之一，广泛用于 HTTPS 证书链中的 CA 密钥。Chrome 此举与其推进后量子密码迁移的长期工作相衔接——Google 表示已在 Web 上推进 PQC 超过十年，并因紧迫性上升而加快节奏。Mozilla 同期也发布了类似的后量子迁移计划，Firefox 将在无法使用混合后量子方案时优先采用 P-384 而非 P-256，显示浏览器厂商正在协调这一转变。

**「影响」** 仍依赖 ECDSA P-256 CA 的站点需在 \*\*2027 年 3 月 15 日\*\*前更换证书链，否则 Chrome 访问者会看到全屏警告页；运维方应逐层检查证书链中各级 CA 的密钥类型，而不能只更新叶证书。

**「社区讨论」** Hacker News 上有评论者引用 Bruce Schneier 博客中未经证实的说法，称 ECC P-256 可能已被&quot;破解&quot;，另有评论认为这指向 ECC 的实质性弱化，但这些均属传闻和猜测，并非已确认的事实。也有读者从技术角度讨论为何各浏览器收敛于混合方案 X25519MLKEM768，而不是 NSA 建议的 P-384 加 MLKEM-1024 组合，猜测可能与 MTU 等实际限制有关。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html">Google Chrome to Distrust P-256 CA Keys in March 2027 Amid ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#TLS/HTTPS`, `#browser security`, `#certificate authorities`, `#elliptic curve cryptography`

---

<a id="item-tech-news-2"></a>
### [开源权重模型落后闭源前沿多少？一篇分析引发方法论争论](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka 发表博文，评估开源权重模型与闭源前沿模型之间还差多远，文章在 Hacker News 上引来约 547 条评论。讨论主要围绕基准分数的可信度、蒸馏在缩小差距中的作用，以及较旧模型在实际任务中是否已经够用。由于原始博文内容未被提供，文章中给出的具体落后月数与基准对比数据无法在此核实。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景」** 开放权重模型指参数可公开下载、可自行部署或微调的模型，与仅通过 API 提供服务的闭源前沿模型相对。评估二者差距时，基准测试分数常被用作参照，但这类分数能否代表实际任务表现，以及蒸馏等技术在缩小差距中起了多大作用，正是相关讨论的核心背景。

**「社区讨论」** 评论者对用基准分数衡量差距的做法提出质疑：有人认为“竞赛”心态催生了对分数的无意义比较，并称两年前的模型在合适防护措施下对特定任务已经足够；也有人直言基准“基本无用”，因为不同模型针对基准优化的程度并不相同。另有从业者表示，用 DeepSeek Flash 1017 搭配缓存命中可把成本压得极低，已超过六个月没有为前沿模型付费；也有评论者依据具体模型对比反驳文章结论，认为差距应估为 6 至 7 个月。

**标签**: `#open-weight-models`, `#llm`, `#ai-industry`, `#benchmarks`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [Cloudflare 计划 2027 年前实现全网后量子加密](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 宣布计划在 2027 年前使其整个网络全面实现后量子加密，即以抗量子算法取代目前广泛使用的 RSA 与椭圆曲线密码体系。需要明确的是，这是一项厂商公布的部署时间表，而非已经完成的能力；现有材料没有给出具体的算法选型、覆盖范围或分阶段迁移细节。该公告在 Hacker News 上获得约 867 分和 430 条评论，讨论集中在标准化与迁移可行性上。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** 后量子密码（PQC）指能抵抗量子计算机攻击（如 Shor 算法）的加密算法，目前主流的 RSA 和椭圆曲线加密在足够强大的量子计算机面前会被破解，而&quot;先窃取、后解密&quot;的攻击方式意味着现在截获的加密数据可能在将来被解密。此次公告的另一个背景是：据此前报道，Anthropic 的 Claude Mythos 在约 60 小时内发现了后量子算法 HAWK 和缩减轮数 AES 中的密码学弱点，但生产环境使用的加密并未受到影响，Anthropic 也强调这一点；该事件引发了关于 NIST 后量子标准化流程是否应纳入 AI 辅助审查的讨论。

**「影响」** 对不依赖 Cloudflare 的站点运营者和自建服务而言，这项公告不构成现成的迁移路径，他们仍需自行评估并推进后量子密码迁移。有评论者提醒，把该承诺当作可以放松的理由存在风险，去中心化部署与安全性的兼容应继续作为优先事项。

**「社区讨论」** 部分评论者对公告的框架提出质疑：edstarch 指出目前没有实用的量子计算机，且已有研究显示某些后量子算法弱于此前预期，因此不理解为何以“后量子”作为核心限定词；beala 则追问，如果威胁来自 AI 的密码分析能力，那么针对 Shor 算法设计的 PQC 为何能提供帮助。frostbyte64 建议阅读 Bernstein 关于 NSA 与 IETF 标准化可能被削弱的相关文章，以保持审慎态度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.remio.ai/post/anthropic-google-ai-race-meets-claudes-misreported-post-quantum-security-test">Anthropic Google AI Race Meets Claude’s Misreported...</a></li>
<li><a href="https://ahoracrypto.com/en/resources/claude-mythos-cryptographic-weaknesses-explained">Claude Mythos and cryptographic weaknesses - AhoraCrypto</a></li>
<li><a href="https://faq.com.tw/en/ai-ml/2026-08-01-anthropic-claude-mythos-hawk-post-quantum-cryptanalysis-en/">Anthropic &#x27;s Claude Mythos Cracks Post - Quantum Cipher in 60 Hours...</a></li>

</ul>
</details>

**标签**: `#post-quantum-cryptography`, `#cloudflare`, `#security`, `#cryptography`, `#infrastructure`

---

<a id="item-tech-news-4"></a>
### [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

A new Qwen4-35B-A3B open-weights model is generating substantial community interest, with early benchmarks suggesting strong local-model performance and finetuning potential.

hackernews · Philpax · 12月4日 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

**标签**: `#open-source-models`, `#llm-benchmarks`, `#qwen`, `#local-inference`, `#machine-learning`

---

<a id="item-tech-news-5"></a>
### [Tailscale v1.106 为 WireGuard 隧道引入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 为其基于 WireGuard 的隧道加入了后量子密钥交换，目标是抵御“先收集、后解密”（harvest-now-decrypt-later）攻击。该改动针对的是隧道握手中的临时密钥交换环节，而非重写整个 WireGuard 协议。项目博客将这一能力定位为对当前存储的加密流量在未来被量子计算机解密的现实风险的缓解。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** WireGuard 的密钥交换基于 Noise 协议框架，其默认设计使用椭圆曲线密码学（如 Curve25519），这类算法在足够强大的量子计算机出现后可能被破解。所谓&quot;先窃取、后解密&quot;（harvest-now-decrypt-later）攻击，是指攻击者现在截获并存储加密流量，等未来量子计算成熟后再解密，因此长期敏感流量的密钥交换需要提前换成抗量子的算法（如基于格的后量子密钥封装机制）。Tailscale 在 v1.106 中为其基于 WireGuard 的隧道加入后量子密钥交换，正是针对这一威胁的应对。

**「影响」** 对于通过 Tailscale 隧道传输尚未具备后量子能力的应用和基础设施的用户，隧道内的流量可获得针对 HNDL 的缓解。但隧道两端的链路以及静态存储的数据仍不在保护范围内，需要另行采取后量子措施。

**「社区讨论」** 评论者 tptacek 指出，该实现提供的是抗量子的临时密钥交换，并未覆盖 WireGuard Noise 握手的全部安全属性；这一交换理论上仍可被中间人攻击，但中间人攻击不属于 HNDL 威胁的范畴。评论者 gz5 补充，把未具备 PQC 能力的应用穿过同类基础设施时，隧道内仍能获得 HNDL 缓解，而隧道之外的链路和静态数据需单独处理，并提到 OpenZiti、NetBird 等可自托管或完全开源的替代方案。

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#network security`

---

<a id="item-tech-news-6"></a>
### [MiniMax 发布开源权重多模态 MoE 模型 M4](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 发布了 M4，一个开放权重、原生多模态的混合专家（MoE）模型，代码托管在 GitHub 上。官方博客称 M4 充分利用国产芯片，包括华为 950DT 和平头哥 Zhenwu M890 SuperNode，并声称在 100 TPS 输出速度下，部署于华为 950DT 的 M4 吞吐量是部署在 NVIDIA GB300 上的 Kimi K3.1 的 3 倍，而 950DT 的 HBM 容量仅为 GB300 的 50%、算力仅为 13%——这些效率数据为厂商自报，尚未经独立验证。社区已有早期独立测试，例如 Simon Willison 通过 OpenRouter 在多个推理档位下进行了评估。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** MiniMax 此前已发布 M2 和 M3 等开源权重模型，但据部分用户反馈，这些早期版本存在针对基准测试过拟合、实际使用表现不及预期的问题。M4 延续了 MiniMax 的开源权重路线，并采用混合专家（Mixture-of-Experts）架构——即每次推理只激活部分参数以降低计算成本——同时首次原生支持多模态输入。值得注意的是，MiniMax 宣称 M4 在华为 950DT 等国产芯片上部署时实现了较高的服务效率，这一数据来自厂商博客，尚未经独立验证。

**「实际影响」** 对于部署开源权重的团队，M4 提供了在华为升腾 950DT 等国产芯片上运行前沿规模模型的新选择：MiniMax 声称在 100 TPS 输出速度下，M4 在 950DT 上的吞吐量达到 Kimi K3.1 在 NVIDIA GB300 上的 3 倍，而 950DT 的 HBM 容量仅为 GB300 的 50%、算力仅为 13%。该效率数据为厂商自报、尚待独立验证，但若属实，其 $0.80/$3.10 的 API 定价将直接对其他中国开源权重 API 供应商形成成本压力。使用者还应注意社区反馈：有用户报告前代 M2、M3 存在基准测试过拟合、实际编码能力不及 Kimi 系列的问题，建议在实际工作负载中先行验证 M4 的表现。

**「社区讨论」** 部分评论者对厂商公布的华为芯片服务效率数据印象深刻，认为其成本效率甚至超过 GB300。但用户 ianlevesque 提醒，此前的 M2 和 M3 在其真实使用中表现不佳、疑似对基准测试过拟合，编码能力不及 Kimi K2.7 和 K3/3.1，建议对 M4 先观望验证；Simon Willison 的独立测试则显示各推理档位表现均不错，但 OpenRouter 默认使用 Max 档位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4/">GitHub - MiniMax-AI/MiniMax-M4 · GitHub</a></li>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M4: The Intelligence Frontier Under Compute ...</a></li>
<li><a href="https://aiweekly.co/alerts/minimax-unveils-274t-m4-model-built-for-huawei-ascend-chips">MiniMax unveils 2.74T M4 model built for Huawei Ascend chips</a></li>

</ul>
</details>

**标签**: `#open-weight-models`, `#mixture-of-experts`, `#multimodal`, `#llm-inference`, `#ai-hardware`

---

<a id="item-tech-news-7"></a>
### [AWS re:Invent 2026：Amazon 以 Trainium3SR 进军低延迟 AI 芯片](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10

SemiAnalysis 对 AWS re:Invent 2026 的综述指出，Amazon 正以 Trainium3SR 和 Trainium4 进入低延迟 AI 加速器领域，同时发布 Graviton5，文章标题还提到名为 Ergo 的内容。需要说明的是，这篇报道属于对厂商路线图与发布内容的技术分析，而非独立实测；所给材料未披露这些芯片的具体规格、性能数字、定价或上市时间。因此目前可以确认的是产品命名与发布场合，实际的低延迟能力与量产状态仍有待后续信息验证。

rss · Semianalysis · 12月4日 04:01

**「背景」** Trainium 是亚马逊自研的 AI 训练/推理加速芯片系列，Graviton 则是其自研的服务器 CPU 系列，两者构成长期以来 AWS 数据中心自研芯片路线的核心。在本次 Re:Invent 2026 之前，亚马逊已在会上正式推出 Trainium 3 并宣布了 Trainium 4，而 Trainium3SR 是在 Trainium 3 基础上面向低延迟推理场景的演进版本，Graviton5 则是 Graviton 系列 CPU 的下一代产品。

**「对用户与行业的影响」** Trainium3SR 面向低延迟推理，意味着在 AWS 上部署推理服务的客户可以在 NVIDIA GPU 之外获得新的算力选项，而 Trainium 仅通过 AWS 云服务提供，采用即绑定其生态。此前 Trainium 2 已是 Anthropic 最大的训练加速器，随着 Trainium3SR 与 Trainium4 的推出，依赖 AWS 的大模型厂商和云客户需要评估在性能、软件栈与供应商锁定之间如何取舍。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.linkedin.com/posts/yoonsuk_aws-trainium3-deep-dive-a-potential-challenger-activity-7404303423690407936-_4jA">Amazon Launches Trainium 3 , Announces Trainium 4 at AWS re : Invent</a></li>
<li><a href="https://aws.amazon.com/">Cloud Computing Services - Amazon Web Services ( AWS )</a></li>
<li><a href="https://aiautomationglobal.com/blog/amazon-trainium-chip-lab-nvidia-monopoly-2026">Amazon Trainium Chips Win Over OpenAI and... | AI Automation Global</a></li>
<li><a href="https://andrew.ooo/answers/openai-custom-silicon-vs-google-tpu-vs-amazon-trainium-june-2026/">OpenAI Jalapeño vs Google TPU vs Amazon Trainium (June 2026 )</a></li>

</ul>
</details>

**标签**: `#aws`, `#ai-accelerators`, `#custom-silicon`, `#trainium`, `#graviton`

---

<a id="item-tech-news-8"></a>
### [I quit big tech to build with AI](https://drawsolve.com/blog/building-with-ai) ⭐️ 7.0/10

A career mechanical engineer describes rebuilding a solo physics-engine project with LLM coding agents, collapsing an 89-step pipeline to 15 steps and sharing lessons on managing architectural drift across 1,000+ agent sessions.

hackernews · James\_Stryker\_D · 12月4日 00:55 · [社区讨论](https://news.ycombinator.com/item?id=50754860)

**标签**: `#ai-agents`, `#llm-coding`, `#software-engineering`, `#physics-engine`, `#developer-experience`

---

<a id="item-tech-news-9"></a>
### [Noema 文章：生成式 AI 时代的“智识债务”](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

Noema 杂志发表了一篇题为《生成式 AI 之后的智识债务》的文章，提出将思考外包给生成式 AI 会积累一种“智识债务”——即依赖者逐渐失去对自身工作所依赖知识的理解。文章引用 Joan Didion 1976 年《我为何写作》中的名句“我写作完全是为了弄清自己在想什么”，论证写作与思考过程本身不可替代。该文在 Hacker News 上引发广泛讨论（194 分、168 条评论），但属于观点性分析，不含基准测试或实验数据。

hackernews · theanonymousone · 12月4日 07:24 · [社区讨论](https://news.ycombinator.com/item?id=50757517)

**「“智能债”概念从何而来」** 这篇 Noema 文章沿用软件工程中“技术债”的隐喻，把“智能债”定义为人们实际依赖的结论与自己能够独立论证的内容之间的落差：即便 AI 给出的答案本身正确，只要使用者无法自行推导和检验，这笔债就已经形成。它描述的并非模型出错，而是理解悄然转移到模型一侧，答案随手可用，支撑答案的推理却不在使用者手中。

**「影响」** 对软件工程团队而言，这篇文章提示需要区分“委托编码”与“委托技术决策”：评论者 pif 报告自己首次拒绝了 AI 撰写的 PR，理由是无论用什么工具写代码，作者必须理解并能概括代码内容，因为团队要长期维护它。团队可考虑在代码评审中明确要求作者对提交内容具备可解释性。

**「社区讨论」** 评论者 Overdrivr 认为委托编码可以接受，但不应委托技术决策，并称在 LLM 出现之前，花数周厘清需求后实现只需数天；vanelsas 则警告“不要外包你的大脑”，认为长期如此会让人变笨。这些是个人观点而非已证实的结论，但反映出从业者对 AI 依赖边界的真实分歧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://vk.ru/wall-240944168_9991">О’Салливан объясняет, как верные ответы ИИ скрывают пробелы...</a></li>

</ul>
</details>

**标签**: `#generative AI`, `#AI-assisted coding`, `#intellectual debt`, `#software engineering culture`, `#AI reliance`

---

<a id="item-tech-news-10"></a>
### [Prelude 9B 以 Apache 2.0 开放训练数据、代码与日志](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

Prelude 9B 已发布，这是一个采用 Apache 2.0 许可的欧洲开放大模型，公开基础模型、退火前后及中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志和评估结果；指令微调版本仍待发布。该模型在 EuroHPC 超级计算机上训练，属于欧洲推动 AI 主权与开放模型努力的一部分。社区评论还提到，32B 模型是下一步，并有公开页面可跟踪其训练进度。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** Prelude 9B 是 OpenEuroLLM 发布的首个开放模型，定位为实验性的 9B 多语言稠密基础模型，公开了中间检查点与训练资源。据发布信息，它在 Leonardo 超算上用约 10 万亿 token 训练，属于未做指令微调、对齐或安全处理的基础模型，因此发布说明中标注 instruct 版本仍待推出。理解“基础模型”与可直接对话的助手之间的这一区别，是判断该发布实际能力边界的前提。

**「影响」** 开发者可依据 Apache 2.0 许可获取训练数据和代码，审查数据准备与训练流程，并利用公开检查点进行复现或二次训练；但可直接使用的指令微调版本尚未就绪，需等待发布或自行微调。

**「社区讨论」** 多位评论者肯定其训练代码、数据准备和训练过程完全公开，认为这才是真正的开源模型。也有评论者质疑此类计划的整体影响有限、动机可能是争取欧洲资金，并有人认为欧洲追赶的信号意义可能大于 9B 模型本身的结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B - OpenEuroLLM</a></li>
<li><a href="https://explainx.ai/blog/openeurollm-prelude-9b-training-data-code-apache-december-2026">Prelude 9B: OpenEuroLLM Publishes Data, Code, 10T Tokens ...</a></li>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>

</ul>
</details>

**标签**: `#open-source`, `#large-language-models`, `#europe`, `#ai-sovereignty`, `#model-release`

---

<a id="item-tech-news-11"></a>
### [以太坊研究者提出量子紧急状态下的硬分叉救币方案](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901) ⭐️ 7.0/10

ethresear.ch 上的一篇研究文章提出，若量子计算突然突破导致以太坊私钥可被推导，社区可通过硬分叉回滚大规模盗窃发生后的区块，并将账户余额迁移到抗量子签名方案，以挽救大多数用户资金。文章强调这是一种应急预案而非已实现的能力，其可行性取决于能否及时发现攻击、以及社区能否就分叉达成协调。该提案在 Hacker News 上引发关于实际可操作性和先例的讨论。

hackernews · olaird25 · 12月3日 20:15 · [社区讨论](https://news.ycombinator.com/item?id=50751763)

**「背景」** 以太坊账户依赖 ECDSA（secp256k1）签名，而一个地址只要发出过交易，其公钥就会完整留在链上；一旦量子计算机能够运行 Shor 算法，从公钥反推私钥便构成直接威胁。ethresear.ch 上这份 2024 年的研究帖正是据此勾勒一次硬分叉的路径——把资金迁往抗量子签名的账户，并给出相应 EIP 的结构。该帖的回应文章则强调，这种保护能否落地取决于用户是否愿意下载并使用新版钱包软件。

**「潜在影响」** 对以太坊用户和依赖以太坊链上结算的其他加密资产而言，这类紧急分叉意味着资金安全最终依赖社会协调而非纯密码学保障；回滚区块会波及所有基于以太坊的资产和协议，可能引发法律纠纷。持有大量链上资产的用户可关注账户的暴露模式（例如公钥是否已公开）并留意抗量子迁移方案的进展。

**「社区讨论」** 评论者 Animats 指出，回滚交易有 DAO 分叉的先例，但如今资金被盗后可迅速转移出链外，且大量依赖以太坊链的其他加密资产也会被一并回滚，可能招致诉讼。另一位评论者 AnotherGoodName 提出疑问：交易一旦发出，公钥就以明文公开，若量子攻击成为现实，攻击者可从公钥直接推导私钥，这意味着风险不仅限于长期未动的冷钱包。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901">How to hard - fork to save most users &#x27; funds in a quantum ...</a></li>
<li><a href="https://www.pqabelian.io/blog/a-response-to-how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency-by-vitalk-buterin">A response to How to hard - fork to save most users ’ funds in ...</a></li>

</ul>
</details>

**标签**: `#ethereum`, `#post-quantum-cryptography`, `#blockchain-security`, `#hard-fork`, `#cryptocurrency`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM 首日支持 Qwen4-35B-A3B：架构解析与零偏差 RL](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

rss · vLLM Blog · 12月4日 00:00

**「背景」** Qwen 发布 Qwen4 系列首个开源模型 Qwen4-35B-A3B：一个总参数 35B、激活仅 3B 的多模态 MoE 模型，附带 20B 参数的 N-gram 嵌入表和 2B 的 MTP 模块，原生支持 1M token 上下文。vLLM 团队与 Inferact 合作实现了首日支持，覆盖 NVIDIA Blackwell/Hopper、AMD MI350X/MI355X 及阿里平头哥 Zhenwu PPU。

**「方案」** 模型架构沿用 Qwen3.8-Flash-Next：40 层组成 10 个块，每块为三层 Gated DeltaNet 加一层 Qwen Sparse Attention（QSA），后接 256 选 8 路由专家加 1 个共享专家的 MoE。Gated DeltaNet 将上下文压缩为固定大小状态，因此只有 10 个 QSA 层需要 KV 缓存；QSA 由 4 查询头/1 键头的索引器按 4 token 一块打分，每个查询只关注 top 512 块，且模型原生按 NVFP4 KV 缓存训练。两者结合使 1M 上下文的 KV 缓存仅 8 GiB，而 40 层 BF16 全注意力需 80 GiB。20.5 GB 的 N-gram 表被放入主机端 pinned 内存，每个 token 只读几行，NVIDIA 上通过侧流在上一层计算时并行 gather。由于激活参数只有 3B，单次解码步约 4 ms，CPU 开销、kernel 启动间隙和采样占比显著：vLLM 将 MTP 第 2、3 步的索引器元数据改为 GPU 上原地更新，使其合并为一次 CUDA graph 重放；重写 top-k/top-p 掩码 kernel，把词表切分到多个程序以占满 SM（旧实现 4 token 验证最多用 4/148 个 SM）且保持结果精确；并用 PDL（programmatic dependent launch）让门控残差和 Gated DeltaNet 链中的多个 kernel 同时驻留、重叠执行。实测 B300 FP8 检查点单请求输出 514 tokens/s（P50 TPOT 1.91 ms），SPEED-Bench 提示下平均每步接受 2.25 个 MTP 草稿 token。RL 方面，关闭批不变性时 vLLM rollout 与训练器之间 97.8% 的 token logprob 出现偏差；开启 VLLM\_BATCH\_INVARIANT=1 后，在 GB200 上 10 步 DAPO 训练实现 0/682,536 位级不匹配，同时保留 NVFP4 KV、FP8 索引器、MTP-3、前缀缓存和 CUDA graphs，代价是 rollout 吞吐降至标准模式的 92.7%（c=32）或 89.2%（c=64）。

**「启示」** 作者展示了稀疏注意力加固定状态混合架构如何把超长上下文压进单卡显存，并证明通过系统级开销优化和批不变性工程，小激活 MoE 模型可以在首日就同时获得高吞吐推理与位级一致的 RL 训练——代价是可量化的约 7-11% 吞吐损失。

**标签**: `#vllm`, `#inference-optimization`, `#mixture-of-experts`, `#sparse-attention`, `#reinforcement-learning`

---

<a id="item-tech-blog-2"></a>
### [AI 数学并非靠暴力枚举](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月4日 00:00

**「背景」** 面对 AI 在数学上接连取得的重磅成果（如黎曼猜想相关证明），一种流行的解释是“暴力枚举”：模型生成海量候选证明，再用 Lean 这类形式化证明检查器碰运气式地筛选。若果真如此，AI 的成果就谈不上任何“创造性洞见”。作者 Sean Goedecke 认为这一解释是错的。

**「方案」** 作者的核心论点是：AI 数学的主流工作方式是先用人类式的自然语言推理“发现”证明，之后才用 Lean 形式化验证——顺序与暴力枚举假说恰好相反。他承认证据有限且多为二手（大部分工作发生在实验室内部），但列举了多条一致指向：OpenAI 八月的证明发布称证明先被发现、整理成手稿，之后才形式化进 Lean；十月发布明确称 ETH 否证在自然语言中发现次日才完成形式化，局部光滑猜想亦然；数学家 Kevin Buzzard 转述 OpenAI 称单位距离猜想的否证当时并未用 Lean 形式化，一周后才由另一团队完成；其同事 Akhil Mathew 用 Sol 生成重要反例后，还需另找工具产出 Lean 形式化；Anthropic 的黎曼猜想下界工作据称也是先以非正式方式产出、再形式化，且其公开的子代理转录中满是自然语言推理，却不含任何 Lean 代码。作者也承认存在反例与反方观点：DeepMind 的 AlphaProof 走形式化路线并有一定成功，Harmonic 的 Aristotle 则双轨并行，但这些都非头条成果背后的主导方式。他还指出一种更微妙的“暴力”解读——LLM 只是以超人的速度尝试大量人类式推理路径，且迄今未产生全新数学思想，这在某种意义上支持该解读；但他认为这无法解释 LLM 为何能突然做数学，因为 LLM 组合既有数学思想的方式更像人类数学家而非暴力求解器。至于人们为何偏爱暴力枚举解释，作者诊断称这有助于维护“AI 原则上不可能有创造性洞见”的既有信念。

**「启示」** 作者认为，现有证据一致表明 AI 数学成果来自人类式的自然语言推理而非暴力枚举，因此“AI 只是碰运气”的说法更多是心理防御，而非对事实的准确描述——尽管这一判断建立在有限且二手的证据之上。

**标签**: `#ai-mathematics`, `#formal-verification`, `#lean`, `#llm-reasoning`, `#proof-discovery`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国放宽电力设施建设监管，特朗普称将赶上中国](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 7.0/10

Trump signed a bipartisan law easing regulation and permitting for power generation, transmission and pipeline infrastructure, requiring data center operators to cover all transmission costs, a change with significant implications for the US energy sector.

telegram · zaihuapd · 12月4日 01:20

**标签**: `#US energy policy`, `#permitting reform`, `#electricity transmission`, `#data centers`, `#regulation`

---