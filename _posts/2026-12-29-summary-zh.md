---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 34 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [Major breach of Ansible&\#x27;s official registry](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7 发布：大量修复并移除压缩层](#item-tech-news-2) ⭐️ 8.0/10
3. [CCC 大会展示 Starlink 用户终端破解：SpaceX 当天修补漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [中国首部人工智能法草案提请全国人大常委会初次审议](#item-tech-news-4) ⭐️ 8.0/10
5. [Removing a fraud prevention test from Claude](#item-tech-news-5) ⭐️ 7.0/10
6. [The recovery of the Morris Worm&\#x27;s original source code, after 38 years](#item-tech-news-6) ⭐️ 7.0/10
7. [因缺乏资金，Linux man-pages 项目停止维护](#item-tech-news-7) ⭐️ 7.0/10
8. [中国报告针对 Windows 上 AI 开发环境的木马病毒：通过挖矿消耗算力并窃取凭据](#item-tech-news-8) ⭐️ 7.0/10
9. [Cacti 严重漏洞：特定 nginx 配置下可未认证创建管理员账户](#item-tech-news-9) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 发布当天支持 482B 参数 MoE 扩散模型 MAGI-2](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0：跨硬件平台的高性能可靠 RL 训练](#item-tech-blog-2) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Major breach of Ansible&\#x27;s official registry](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible Galaxy&\#x27;s official registry was reportedly compromised, prompting users who downloaded collections since December 7 to verify the integrity of their installed roles and collections.

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**标签**: `#security`, `#supply-chain`, `#ansible`, `#open-source`, `#devops`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 发布：大量修复并移除压缩层](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 发布,包含数量空前的缺陷修复,其中部分涉及安全问题;官方称在 10.6 到 10.7 之间的约 2.5 个月里,提交的变更数量超过了整个 2025 年的总和。该版本还开始在 SSH 协议层移除压缩功能,这一特性此前被认为存在密码学层面的隐患。同时,版本说明将其定位为 OpenSSH 对经典密码学\(尤其是有限域密码学和 256 位素域上的椭圆曲线密码学\)日益增长的不确定性的初步回应。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 是广泛用于远程登录和安全传输的核心工具，本次 10.7 版本距离上一版 10.6 仅约两个半月，官方称其间提交的改动超过了 2025 年全年，且包含大量修复，其中部分涉及安全问题。官方明确表示该版本是对经典密码学（尤其是有限域密码学和 256 位素域椭圆曲线密码学）不确定性日益增长的初步回应。据 Phoronix 报道，OpenSSH 团队近期收到大量安全漏洞报告，其中许多来自 AI 模型或在 AI 辅助下发现。

**「影响」** 管理员在升级到 10.7 后需要检查依赖 SSH 层压缩的部署\(如低带宽链路场景\),因为该功能正被移除;同时应关注版本说明中涉及安全问题的修复项并及时更新。对于关注后量子迁移的组织,官方表示这是其对经典密码学不确定性的初步回应,后续密码套件可能继续变化。

**「社区讨论」** 评论者 OneManHorde 对移除压缩表示欢迎,认为压缩在协议层违反关注点分离原则,且后来确实带来了密码学问题。另有评论者讨论了实际运维话题:有人询问回归 ECDSA 后是否需再次担心随机数 nonce 复用及 VM 的熵源配置,还有人希望找到一个仅支持少量现代密码和认证协议、可最小化攻击面的精简 OpenSSH 替代方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>
<li><a href="https://lwn.net/Articles/1116736/">OpenSSH 10 . 7 released [LWN.net]</a></li>
<li><a href="https://www.phoronix.com/news/OpenSSH-10.7-Released">OpenSSH 10 . 7 Released , More Frequent Releases ... - Phoronix</a></li>

</ul>
</details>

**标签**: `#openssh`, `#security`, `#cryptography`, `#post-quantum`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [CCC 大会展示 Starlink 用户终端破解：SpaceX 当天修补漏洞](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

在第 40 届混沌通信大会（40C3）的演讲《A SpaceX Odyssey: Hacking the Starlink User Terminal》中，安全研究人员展示了针对 Starlink 用户终端的软硬件攻击。根据社区评论所述，SpaceX 在收到报告的同一日历日内修复了终端上的 TFTP 守护进程漏洞，并支付了据称 10 万美元的漏洞赏金。评论还称 SpaceX 邀请两名研究人员前往 Redmond，协助对系统栈进行加固，措施包括 PAC、MDWE 和 seccomp。目前详细技术信息主要来自演讲录像（media.ccc.de），尚无完整的技术披露文档。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** Starlink 用户终端（俗称

**「实际影响」** 此次事件为嵌入式设备和卫星网络厂商的漏洞响应提供了一个具体参照：厂商若在收到报告后当日修复并持续与研究者合作，可显著缩短终端用户暴露于漏洞的时间窗口。对 Starlink 用户而言，漏洞已在报告当日得到修复，无需用户自行采取额外措施。

**「社区讨论」** 评论者 george\_max 认为 SpaceX 的响应（当天修补、支付赏金、邀请合作加固）远超多数 IoT 与路由器厂商——后者往往九个月后才回复首封邮件。walrus01 指出录像约 34 分 30 秒处提到 SpaceX 在同一日历日内修复了 TFTP 守护进程；另有一条评论（solyin）质疑为何报告给 SpaceX 而非其他相关方，属于个人观点而非已证实事实。

**标签**: `#security`, `#hardware-hacking`, `#starlink`, `#embedded-systems`, `#vulnerability-disclosure`

---

<a id="item-tech-news-4"></a>
### [中国首部人工智能法草案提请全国人大常委会初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

《中华人民共和国人工智能法（草案）》于 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议，这是中国首部人工智能法进入立法程序。草案共 6 章 81 条，从人工智能发展、治理和国际合作等方面作出规定，并为各行业应用发展预留制度空间。草案确立统筹发展和安全的原则，要求建立人工智能协调机制、覆盖全生命周期的安全风险防治体系、分级分类治理机制和动态适应的监管体系，并对不履行安全义务、导致安全风险或严重后果等行为明确法律责任。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 草案此次进入的是全国人大常委会的初次审议环节，即立法程序中的第一次审查，后续通常还需经过多次审议和修改方可表决通过，因此草案内容在正式通过前仍可能调整。据通报，该法是中国首部专门针对人工智能的法律，拟通过建立协调机制、全生命周期风险防治体系和分级分类监管来统筹发展与安全。

**「对行业的影响」** 草案尚处初次审议阶段，具体条款仍可能调整，但其中确立的分级分类治理和全生命周期安全义务框架，意味着 AI 开发者和运营者未来将面临法定安全义务，不履行义务可能承担明确的法律责任；相关企业可关注立法进展并评估自身合规安排。

**标签**: `#AI regulation`, `#China policy`, `#AI governance`, `#legislation`, `#AI safety`

---

<a id="item-tech-news-5"></a>
### [Removing a fraud prevention test from Claude](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) ⭐️ 7.0/10

Anthropic removed a hidden device-data collection test from Claude Desktop following discovery by third parties, prompting criticism over incomplete transparency and unanswered user questions.

hackernews · matthieu\_bl · 12月29日 01:18 · [社区讨论](https://news.ycombinator.com/item?id=51097445)

**标签**: `#privacy`, `#anthropic`, `#claude-desktop`, `#data-collection`, `#trust`

---

<a id="item-tech-news-6"></a>
### [The recovery of the Morris Worm&\#x27;s original source code, after 38 years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

A researcher recounts recovering the Morris Worm&\#x27;s original 1988 source code, a landmark artifact in computing security history, with the code now publicly archived.

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**标签**: `#security-history`, `#morris-worm`, `#malware-archaeology`, `#digital-preservation`, `#cybersecurity`

---

<a id="item-tech-news-7"></a>
### [因缺乏资金，Linux man-pages 项目停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

Linux man-pages 项目——即 Linux 系统调用与核心 API 手册页的权威文档集——已因缺乏资金而停止维护。这一消息由维护者通过 LWN 邮件列表发布，意味着项目的现任维护者不再继续更新这些文档。man-pages 长期以来是内核接口行为、错误码与边界情况说明的主要参考来源，其停摆使 Linux 核心文档失去了一个持续校对的官方渠道。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 项目是 Linux 系统调用、C 库函数等核心 API 手册页的权威来源，长期为开发者提供系统编程的基础文档。据社区评论者回顾，该项目在 2004 年至 2021 年间由 Michael Kerrisk 维护，他贡献了大量高质量的手册内容，此后移交给了继任者；此次因缺乏资金而停止维护，正值社区对文档写作岗位被裁减、AI 生成文档质量存疑的讨论背景下。

**「实际影响」** 依赖 man 页查阅系统调用语义的开发者和系统程序员，将面对不再随内核演进而更新的文档：新接口、行为变更和勘误可能无法及时反映。短期内现有手册内容仍可使用，但长期看，与内核实际行为出现偏差的风险会逐渐累积；依赖这些文档的项目可能需要转向内核文档或其他社区维护的替代来源，或考虑直接资助该项目以恢复维护。

**「社区讨论」** 评论者 SEJeff 回顾了长期维护者 Michael Kerrisk 在 2004 至 2021 年间对项目的巨大贡献，并对其交棒后继任者又停止维护表示惋惜。多位评论者则围绕 AI 是否能填补文档维护的空缺展开争论：wqtz 指出技术写作岗位已被 AI 冲击、大量从业者被裁，质疑商业公司一边裁撤文档工程师一边假设“AI 能做”；NordSteve 分享用 Claude 编写文档的经历，认为产出混杂且需要比编写功能更多的人工指导才能达标。

**标签**: `#linux`, `#documentation`, `#open-source-sustainability`, `#man-pages`, `#developer-tooling`

---

<a id="item-tech-news-8"></a>
### [中国报告针对 Windows 上 AI 开发环境的木马病毒：通过挖矿消耗算力并窃取凭据](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心等机构报告称，境内发现一款针对 Windows 平台人工智能开发环境的木马病毒。该病毒伪装成 Windows 系统服务，通过延时休眠、反调试等手段规避检测并长期驻留后台。它可运行 7 款挖矿程序、挖掘 30 余个币种，滥用 CPU 和 GPU 算力，同时窃取 Claude Code、Cursor IDE 等人工智能编程助手、Telegram 与 Discord 等即时通信软件以及 18 款浏览器中保存的登录凭据，可能导致敏感信息泄露和经济损失。

telegram · zaihuapd · 12月28日 06:00

**「背景」** 国家计算机病毒应急处理中心（CVERC）是负责监测和处置计算机病毒疫情、发布技术分析报告的官方机构，其通报通常意味着相关样本已经过实际技术鉴定。此类木马常用的两类手法在以往安全事件中较为常见：一是“挖矿”恶意程序，即未经用户同意占用设备 CPU/GPU 算力获取加密货币收益；二是从浏览器和聊天软件的本地存储中窃取已保存的登录凭据，后者在人工智能编程助手普及后，可能泄露开发者的 API 密钥和账户权限。

**「影响与建议」** 使用 Windows 机器进行 AI 辅助开发的用户面临双重风险：算力被暗中用于挖矿，以及存储在 AI 编程工具中的账号凭据可能被窃取，攻击者或可借此冒用其 AI 服务订阅和算力额度。开发者应检查机器上是否存在伪装成系统服务的可疑驻留进程，并考虑轮换相关工具的登录凭据。

**标签**: `#security`, `#malware`, `#ai-development-tools`, `#supply-chain`, `#cryptojacking`

---

<a id="item-tech-news-9"></a>
### [Cacti 严重漏洞：特定 nginx 配置下可未认证创建管理员账户](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

网络监控工具 Cacti 被曝出一个 CVSS 9.8 的严重漏洞（跟踪编号 GHSA-qpc4-4j9q-wc9g），在 nginx 未先检查文件是否存在就将请求直接交给 PHP-FPM 的配置下，攻击者无需登录即可创建永久管理员账户。受影响版本为 1.2.0 至 1.2.31，目前尚无修复版本发布，但概念验证代码已公开。研究人员已在实验室环境中复现该攻击，并确认三种配置调整可以阻止利用。截至报道时无已确认的攻击事件，该漏洞也尚未分配 CVE 编号。

telegram · zaihuapd · 12月28日 13:57

**「背景」** Cacti 是一款广泛部署的开源网络监控工具，基于 PHP 构建，常见部署方式是 nginx 将 PHP 请求转发给 PHP-FPM 处理。此次漏洞的关键在于一类长期存在的 nginx 误配置风险：如果 nginx 未先检查请求的 PHP 文件是否存在就直接交给 PHP-FPM，攻击者可构造路径让任意请求被当作 PHP 执行，从而触发 Cacti 中免登录创建管理员账户的问题。

**「影响与建议」** 运行 Cacti 1.2.0–1.2.31 且采用易受攻击 nginx 配置的运维团队应立即采取临时缓解措施：限制对 Cacti 的访问、为 PHP 位置块添加文件存在性检查，或将 cgi.fix\_pathinfo 设为 0。由于攻击成功后攻击者可获得管理员权限，还建议审查现有账户及 SNMP 团体字符串是否已被篡改。在官方补丁发布前，这些措施是唯一的防护手段。

**标签**: `#security-vulnerability`, `#cacti`, `#nginx`, `#php-fpm`, `#network-monitoring`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 发布当天支持 482B 参数 MoE 扩散模型 MAGI-2](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** Sand.ai 开源了 MAGI-2——一个 482B 参数的扩散 Transformer,可同时生成视频和立体声——其中 463.86B 参数都在路由专家上,中间 36 层采用多头潜空间 MoE\(MHL MoE\):16 个路由头各自从独立的 256 个专家池中选 8 个,每个 token 激活 4096 个专家中的 128 个。这样的规模和结构使单卡推理不可行,需要专门的专家分片、量化与稀疏注意力方案。vLLM-Omni 团队在模型发布当天提供了完整支持。

**「方案」** 在 8 卡 B300 上用同一个十秒咖啡馆提示词\(1280×720、25fps、16 步、seed 42\)做了对比实验。专家分片按路由头切分:配合 8 路 Ulysses,每个 worker 拥有 2 个头及其全部 512 个专家;all-to-all 通信在专家选择前后各交换一次,每方向每头只传一个 512 维向量,把 payload 保持在最小。用 FlashInfer 将路由专家从 BF16 换成 NVFP4 后,单卡峰值显存从 173.42 GiB 降到 89.41 GiB\(省 84 GiB\),生成时间从 113.36 秒微降到 111.58 秒,但 RGB 误差\(以原生 BF16 为参照的 0–255 平均绝对误差\)从 1.44 升到 7.23;MXFP8 居中\(114.73 GiB、误差 2.37\)。作者明确指出每个配置只跑一次,不能把 1.78 秒当作可复现的加速。量化专家后注意力仍是大头:十秒视频有约 226,800 个视频 token,稠密注意力每头要评估 514 亿 token 对。Sol-Attn 按 64 token 分块,对超过自适应阈值的块做完整注意力,其余用均值键和值和近似,且始终把音频、文本、参考 token 所在块保持稠密以保护跨模态条件;在 93,795 token 的合成输入上,相对 FlashAttention-2 在 RTX PRO 6000 和 RTX 5090 上分别获得 3.55× 和 3.31× 加速。工程上还验证了分层卸载\(8 卡 H100 上十秒片段服务时间从 263.30 秒降到 141.90 秒\)、B200 上驻留层数从 8 增到 22 使每步传输字节减少 43.6% 但仅省 0.9% 计算时间、以及华为 Ascend 950 上 MindIE-SD 的 EagleQBSA 稀疏注意力\(Q/K 按 INT8、V 按 FP8 逐块/逐通道量化\)和 fused\_mhmoe 融合内核。作者坦承部分比较\(如 8 卡与 4 卡 B300 的 8.0% 与 19.8% 提升\)因解码布局随卡数变化而无法把加速与 GPU 数量隔离开。

**「启示」** 对 463B 专家参数主导的超大 MoE 扩散模型,按路由头分片配合极小 all-to-all payload、专家量化与保跨模态块稠密的稀疏注意力,可以同时压缩显存和延迟;而作者逐项标注单次运行、非隔离对比等测量局限的做法,本身就是这类基准报告的一个范例。

**标签**: `#mixture-of-experts`, `#diffusion-transformers`, `#video-generation`, `#quantization`, `#distributed-inference`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：跨硬件平台的高性能可靠 RL 训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 6.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** vime 是构建在 vLLM 之上的强化学习训练框架，其训练循环由 Trainer（训练）与 Rollout 引擎（采样）协作完成。随着模型规模和推理集群扩大，单点调度、全量权重同步和 rollout 耗时占比过高逐渐成为端到端训练的瓶颈，且缺乏有效的工具来排查训练与推理之间的数值不一致。

**「方案」** v0.4.0 从效率、可靠性和硬件覆盖三方面入手。在分布式全异步 rollout 中，请求调度、打分和样本过滤被分散到多个 Ray 节点，全局调度器跨节点动态拼装训练批次，快节点可承担更多任务；配合 PipelineRL 在权重同步期间暂停解码并保留 KV cache，避免长响应跨多次权重更新时的前缀重算。作者在 2×16 NPU 上用 Qwen3.5-35B-A3B 跑 GRPO（全局 batch 256、16K 响应上限）对比单 worker 基线：每步 rollout 时间从 451.65 s 降至 383.24 s（−15.15%），端到端吞吐从 5,576 升至 6,648 有效响应 token/s（+19.22%）。权重同步方面，vime 接入 vLLM 原生 Weight Transfer 框架，将更新协调（HTTP API 管理暂停/恢复与版本追踪）与张量传输解耦，并新增稀疏增量同步：首次同步后各 Megatron worker 逐位比对本地权重分片快照，只传输变化值及索引。在 Qwen3-30B-A3B 上，平均每更新 payload 从 56.87 GiB 降到 0.38 GiB（含索引，−99.33%），同步时间从 31.63 s 降至 12.58 s（−60.2%，覆盖初始同步后的三次更新）；作者用同一步的全量 checkpoint 验证，两者在相同输入下产生完全一致的 token 序列、逐 token 对数概率和结束原因，但指出当前未打包传输，打包多个稀疏更新有望进一步降低开销。推理加速方面，DSpark 和 EAGLE3 草稿模型可在线训练——复用 Actor 算力、在 old-logprob pass 收集的中间特征上用自己的优化器更新，并在发布步直接把草稿权重快照推给运行中的 vLLM 引擎，无需重启。在 8×GPU 上对 Qwen3-30B-A3B 跑 30 轮 GRPO（k=3，DAPO-Math-17k），标准解码下 rollout 占稳态每步 93.1s/178.3s；DSpark 将 rollout 降到 46.0 s（2.02×）、整步降到 147.0 s（1.21×），EAGLE3 为 51.0 s（1.83×）和 157.8 s（1.13×）。消融实验（Qwen3-4B、4×NPU、EAGLE3）显示在线更新的草稿模型随训练推进接受率持续上升，而冻结草稿反而下降，两者差距在前后五轮间从 0.11 扩大到 0.25 tokens（接受长度）、从 3.7 扩大到 8.3 个百分点（接受率）。可靠性方面，Weight Checker 通过首同步前后比对逐参数校验和来确认权重传输正确；Trace Replay 固定已录制的输入输出序列，在相同前缀下定位逐 token 对数概率首次分歧的位置；另有 Score Centering 结合截断重要性采样缓解策略梯度漂移。容错上支持请求级中止与 Partial Rollout 续采、故障引擎隔离重启、以及复用已存样本/评分的检查点回滚。硬件方面，新的 Accelerator 接口让各后端自行管理设备与通信，实现 CUDA、Ascend NPU（原生支持，覆盖稠密/MoE/多模态）和 AMD ROCm（含专用 CI 与 ROCm 7.15 构建方案）上的统一训练流程。需要说明的是，以上基准均为作者报告，硬件代际与宿主机配置披露有限。

**「启示」** 作者的核心论点是：RL 训练的效率与可靠性瓶颈可以系统性地工程化解决——通过分布式异步调度、利用 RL 更新的权重稀疏性、以及让草稿模型随策略在线进化，同时用确定性校验工具保证训练与推理的一致性，从而在多种加速器上提供统一的 RL 训练工作流。

**标签**: `#reinforcement-learning`, `#vLLM`, `#speculative-decoding`, `#distributed-training`, `#release-notes`

---