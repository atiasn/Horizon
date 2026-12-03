---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03
lang: zh
---

> 从 34 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [Cloudflare will be fully post-quantum in 2027](#item-tech-news-1) ⭐️ 8.0/10
2. [亚马逊、Anthropic 等八家科技公司联合声明支持 NIST 后量子密码学标准](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenEuroLLM 发布 Prelude 9B:权重、数据、代码与训练日志全开放](#item-tech-news-3) ⭐️ 7.0/10
4. [Raschka 撰文分析开源权重模型落后闭源前沿多少](#item-tech-news-4) ⭐️ 7.0/10
5. [Post-quantum key exchange in Tailscale v1.106](#item-tech-news-5) ⭐️ 7.0/10
6. [MiniMax 发布开源权重多模态 MoE 模型 M4](#item-tech-news-6) ⭐️ 7.0/10
7. [国内首起 AI 开发者涉黄案二审宣判：罪名改为制作、传播淫秽物品牟利罪](#item-tech-news-7) ⭐️ 7.0/10
8. [工信部拟推强制性国标：禁止人形机器人诱导情感依赖](#item-tech-news-8) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Cloudflare will be fully post-quantum in 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare announces plans to make its entire network fully post-quantum by 2027, sparking significant discussion about crypto standardization, quantum threats, and skepticism about the framing.

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**标签**: `#post-quantum-cryptography`, `#cloudflare`, `#security`, `#cryptography`, `#infrastructure`

---

<a id="item-tech-news-2"></a>
### [亚马逊、Anthropic 等八家科技公司联合声明支持 NIST 后量子密码学标准](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 八家公司于 2026 年 12 月 3 日发表联合声明，强烈支持美国政府发布的指导意见，敦促各组织机构采用 NIST 后量子密码学（PQC）标准并加快迁移进程。此前一天，美国国家安全局（NSA）于 12 月 1 日发布网络安全公告，建议国家安全系统运营方立即加速向后量子密码迁移，首步是清点密码资产、将 TLS 升级至 1.3 并启用合规加密配置。密码工程师 Filippo Valsorda 指出，该公告实际上将 P-256、Ed25519 等 256 位椭圆曲线排除在外，RSA 3072 与 P-384 只能作为过渡方案，ML-DSA 和 ML-KEM 才是迁移目标。

telegram · zaihuapd · 12月3日 04:50

**「背景」** 后量子密码学（PQC）指能够抵抗量子计算机攻击的加密算法。美国国家标准与技术研究院（NIST）已发布相关标准，其中 ML-KEM 用于密钥交换、ML-DSA 用于数字签名；此次美国国家安全局（NSA）于 12 月 1 日发布网络安全公告，要求国家安全系统运营方立即加速迁移，第一步是清点密码资产、将 TLS 升级至 1.3 并启用合规加密配置。据密码工程师 Filippo Varsorda 解读，该公告实际上将 P-256、Ed25519 等 256 位椭圆曲线算法排除在外，RSA 3072 与 P-384 仅可作为过渡方案，迁移目标为 ML-DSA 和 ML-KEM。

**「影响」** 对于依赖 TLS 1.2 或仍在使用 P-256、Ed25519 等传统椭圆曲线算法的组织，需要尽快评估现有密码资产并规划向后量子密码标准的迁移路径，以应对未来可能出现的量子计算威胁。

**标签**: `#post-quantum-cryptography`, `#security`, `#standards`, `#cryptography`, `#industry-news`

---

<a id="item-tech-news-3"></a>
### [OpenEuroLLM 发布 Prelude 9B:权重、数据、代码与训练日志全开放](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

OpenEuroLLM 发布了 Prelude 9B,一个全栈开放的欧洲大语言模型,采用 Apache 2.0 许可证。发布内容不仅包括基础模型权重,还包括退火前后检查点\(instruct 版本尚未提供\)、中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志以及评估结果。这种对训练过程完整公开的可观测性在业界仍属少见,也是该发布受到 Hacker News 关注的主要原因;不过现有材料未提供具体的性能或基准测试证据。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** OpenEuroLLM 是一个由欧盟委员会通过 EuroHPC JU 等机制资助的欧洲大模型联盟，Prelude 9B 是其发布的首个官方模型。此前欧洲缺乏一个从权重、训练数据到代码和日志全栈公开的本土大语言模型，这次发布填补了这一空白。

**「影响」** 对于需要可复现性的研究者和开发者而言,完整的训练数据、代码和日志意味着可以审计并复现整个训练流程,而不只是拿到最终权重。社区还指出后续的 32B 模型已开始训练,其进度可在 Hugging Face 上公开追踪。

**「社区讨论」** 评论者普遍赞赏这种真正意义上的开源发布,并指出 Leonardo 和 LUMI 等训练算力由欧盟委员会主导的 EuroHPC JU 资助。也有评论持保留态度,认为此类项目的实际影响往往有限,并怀疑其动机可能只是获取欧盟资金;另有人认为欧洲追赶的信号本身比当前结果更重要,并期待后续推出视觉模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>
<li><a href="https://letsdatascience.com/news/openeurollm-releases-fully-open-prelude-9b-base-model-85366133">OpenEuroLLM Releases Fully Open Prelude 9B Base Model</a></li>

</ul>
</details>

**标签**: `#open-source LLMs`, `#model release`, `#training transparency`, `#European AI`, `#reproducibility`

---

<a id="item-tech-news-4"></a>
### [Raschka 撰文分析开源权重模型落后闭源前沿多少](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

机器学习作者 Sebastian Raschka 于 12 月 3 日发表博文，分析开源权重语言模型与前沿闭源模型之间的能力差距，该文在 Hacker News 上获得约 336 条评论。由于提供的材料只有文章元数据与评论、没有正文，文中给出的具体落后月数和基准测试结论无法在此独立核实。可以确定的是，文章讨论的是一个持续演变的格局，而非某项新模型发布或新能力上线，因此其价值在于梳理评估方法，而不在于宣布某一节点已被跨越。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景」** AI 研究者 Sebastian Raschba（Sebastian Raschka）以 Artificial Analysis Progress Index v1 为基准，追踪了 2024 年 5 月至 2026 年 12 月间开源权重模型与闭源前沿模型的差距：对每个开源模型发布时的得分，找出闭源模型首次达到或超过该分数的日期，以此量化滞后天数。结果显示旗舰开源模型通常落后前沿约 2 至 6 个月，例如 Llama 3.1 405B 落后 71 天、DeepSeek-R1 落后 130 天、Amazon Ergo 落后 175 天；截至 2026 年 12 月 3 日，Kimi K3.1 Pro 在开源模型中领先。

**「实际影响」** 对需要在开源权重与闭源模型之间选型的团队来说，这场讨论的实际提示是：正如评论中对文章估算存在明显分歧，追赶幅度的具体数字本身就带有争议，模型选择更应基于自身任务、延迟与成本进行实测。有评论者报告称，某开源模型在美国服务商上配合缓存命中可达到每美元约 1 亿 token 的成本水平，这说明在真实部署中价格与缓存效率可能比排行榜位次更具决定性。

**「社区讨论」** 有评论者（shermantanktop）认为「竞赛」框架容易让讨论沦为基准分数比较，两年前的模型在合适护栏下对特定任务已经够用；另一位评论者（gpt5）不同意文章估算，认为差距约为 6 至 7 个月，并称西方实验室自 9 月起性能曲线出现加速。还有评论者（agnosticmantis）指出闭源实验室同样在吸收开源创新（如 DeepSeek R1 论文提出的 GRPO），而评论者 roundup 则呼吁大家提交会话日志以帮助开源模型改进。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/">Blog and Notes - Sebastian Raschka, PhD How Far Behind Are Open-Weight Models? - daily.dev Open-weight AI models trail the frontier · Hacker News | Zeli Open-Weight AI Models Trail Proprietary Frontier by Two to ... Large Language Model Articles | Sebastian Raschka, PhD Sebastian Raschka, LLM Research Engineer</a></li>

</ul>
</details>

**标签**: `#open-weight-models`, `#llm-evaluation`, `#benchmarks`, `#open-source-ai`, `#machine-learning`

---

<a id="item-tech-news-5"></a>
### [Post-quantum key exchange in Tailscale v1.106](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale v1.106 adds post-quantum ephemeral key exchange to its WireGuard-based VPN, prompting technical discussion about what quantum resistance it does and does not provide.

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**标签**: `#post-quantum-cryptography`, `#vpn`, `#wireguard`, `#tailscale`, `#security`

---

<a id="item-tech-news-6"></a>
### [MiniMax 发布开源权重多模态 MoE 模型 M4](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 7.0/10

MiniMax 发布了开源权重的原生多模态混合专家（MoE）模型 MiniMax-M4，并附带一份覆盖面广、细节详尽的技术报告。官方博客称，M4 可充分利用国产芯片（华为 950DT 和平头哥 Zhenwu M890 SuperNode），在 100 TPS 输出速度下，部署于 950DT 的 M4 吞吐量达到部署于 NVIDIA GB300 的 Kimi K3.1 的 3 倍，而 950DT 的 HBM 容量仅为 GB300 的 50%、算力仅为 13%——该对比为厂商自报数据，尚未经独立验证。社区已通过 OpenRouter 等渠道进行初步实测。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** MiniMax 在官方博客中说明，M4 通过降低解码阶段的 HBM 显存占用等设计，得以充分利用国产芯片，包括华为 950DT 和 T-Head 的 Zhenwu（真武）M890 SuperNode。其中 M890 是 T-Head（平头哥）推出的国产 AI 加速器方案，可由多颗芯片组成超节点系统运行大模型，这也是 M4 能在国产硬件上高效推理的前提。

**「影响」** 对于自托管和推理服务开发者，M4 提供了可在国产芯片上高效部署的开源权重选项；但鉴于社区反馈 MiniMax 此前的 M2、M3 存在基准测试过拟合、实际使用表现不及预期的情况，采用前应先以自身工作负载实测验证。

**「社区讨论」** Hacker News 上出现了活跃讨论：simonw 通过 OpenRouter 用不同推理档位测试了模型，认为各档位表现都不错，但发现 high 档消耗的推理 token 反而多于 xhigh；ianlevesque 则提醒 M2 和 M3 曾严重过拟合基准、实际编码能力不及 Kimi K2.7/K3 系列，建议谨慎观望。另有评论认为在华为芯片上实现的高服务性价比值得关注，但 3 倍吞吐量对比属于厂商自报数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/alibaba-unveils-zhenwu-v900-ai-accelerator-claims-its-the-most-powerful-ai-chip-in-china-accelerator-supports-500-000-chip-supercluster-with-a-10t-parameter-qwen-model-on-the-roadmap">Alibaba unveils Zhenwu V900 AI accelerator, claims ... | Tom&#x27;s Hardware</a></li>

</ul>
</details>

**标签**: `#open-weight-models`, `#mixture-of-experts`, `#multimodal-ai`, `#ai-hardware`, `#inference-efficiency`

---

<a id="item-tech-news-7"></a>
### [国内首起 AI 开发者涉黄案二审宣判：罪名改为制作、传播淫秽物品牟利罪](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 7.0/10

12 月 3 日上午，上海市第一中级人民法院对国内首起 AI 服务提供者涉黄获刑案二审当庭宣判，AI 伴侣聊天应用 Alien Chat 的两名主要开发和运营者犯制作、传播淫秽物品牟利罪，分别获刑四年和一年半。该案因大量用户与 AI 智能体进行色情聊天而追究开发者刑责。与 2025 年 9 月一审以&quot;制作&quot;淫秽物品牟利罪定罪相比，二审将罪名改为&quot;制作、传播&quot;淫秽物品牟利罪，但刑期维持不变。

telegram · zaihuapd · 12月3日 10:33

**「背景」** 案涉应用 Alien Chat 是一款 AI 伴侣聊天应用，据一审判决书，被告人刘某某、陈某某自 2023 年 5 月起创建该软件，并在未经安全评估和备案的情况下违规接入境外大语言模型，因大量用户与 AI 智能体进行淫秽聊天而被追究刑责。2025 年 9 月一审以&quot;制作&quot;淫秽物品牟利罪判处两人刑期，本次二审将罪名调整为&quot;制作、传播&quot;淫秽物品牟利罪，刑期维持不变，属于罪名认定的变化而非加重处罚。

**「对 AI 应用开发者的影响」** 该判决表明 AI 伴侣类应用的开发和运营者可能因用户利用 AI 生成淫秽内容而被追究刑事责任，且二审将&quot;传播&quot;纳入罪名，意味着法院认定提供此类 AI 服务本身可构成传播行为。面向国内市场开发消费级 AI 产品的团队需要重视内容审核与合规设计，尤其是涉及角色扮演、伴侣类交互的应用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://oceanway.tech/news/items/uwve1wre4a4izxcky8sluys23">AI 伴侣应用 Alien Chat 涉黄案二审宣判：罪名调整，两名被告人刑期不...</a></li>
<li><a href="http://www.legaldaily.com.cn/IT/content/2026-01/15/content_9324569.html">国内首起AI服务提供者涉黄获刑案件二审 - 法治网</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#content moderation`, `#legal precedent`, `#China tech policy`, `#AI companion apps`

---

<a id="item-tech-news-8"></a>
### [工信部拟推强制性国标：禁止人形机器人诱导情感依赖](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 7.0/10

工信部就制定人形机器人强制性伦理国家标准公开征求意见，方案拟限制情感陪伴功能，禁止机器人诱导用户产生情感依赖。拟议标准覆盖机器人全生命周期，涉及数据隐私、算法、人机交互、社会公平和问责。具体条款要求机器人在开机期间持续表明自己是机器人，亲密身体接触须经用户事先明确确认，用户可一键关闭情感模式；生物识别数据须加密存储，机器人报废时须不可逆地清除全部数据。该文件目前仍处于公开征求意见阶段的草案，实施方式与时间表尚未公布。

telegram · zaihuapd · 12月3日 13:04

**「背景」** 强制性国家标准是必须执行的技术法规，区别于企业可自愿采用的推荐性标准，因此一旦落地对人形机器人厂商具有普遍约束力。此前情感陪伴类机器人产品通常以拟人化交互作为卖点，缺乏对情感依赖、身份告知和数据清除等环节的统一强制要求，此次工信部拟议标准正是针对这一空白，将伦理约束覆盖到机器人设计、使用到报废的全生命周期。

**「影响」** 对 AI 陪伴与人形机器人厂商而言，若该标准以强制性国标形式落地，情感陪伴类功能需内置一键关闭开关、持续的身份声明以及接触前的明示确认，产品交互设计与相关宣传表述都需相应调整；生物识别数据还须满足加密存储和报废时不可逆清除的全生命周期要求。由于草案尚未给出实施时间表，企业仍可通过意见反馈影响条款细节。

**标签**: `#AI regulation`, `#humanoid robots`, `#robot ethics`, `#China MIIT`, `#data privacy`

---