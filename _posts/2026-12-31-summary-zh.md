---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 32 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [NIST 发布密码算法过渡指南：RSA 与 ECC 将于 2028 年底后被弃用](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird is now available for Windows](#item-tech-news-2) ⭐️ 8.0/10
3. [CCC 演讲：终端转义序列可用于指纹识别终端模拟器](#item-tech-news-3) ⭐️ 7.0/10
4. [IBM 咨询部门将停止为多数职位提交或续签 H1B 签证申请](#item-tech-news-4) ⭐️ 7.0/10
5. [小米发布 Xiaomi-Robotics-2 具身模型，称可连续作业 20 小时](#item-tech-news-5) ⭐️ 7.0/10
6. [L2 组合驾驶辅助首个强制性国标 GB 47955—2026 发布，2027 年实施](#item-tech-news-6) ⭐️ 7.0/10
7. [SpaceX 被指用 Anthropic 模型训练 Grok，相关访问遭切断](#item-tech-news-7) ⭐️ 7.0/10
8. [显卡免费开核重现江湖：RTX 40 系成功破解锁核，4050 原地变 4060](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [市场监管总局出台外卖补贴规范十条](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NIST 发布密码算法过渡指南：RSA 与 ECC 将于 2028 年底后被弃用](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

NIST 在其密码算法过渡（crypto-transitions）项目页面上更新了向后量子密码算法迁移的指导，明确了较为激进的时间表：2028 年 12 月 31 日之后，RSA 以及 P-384 及以上曲线的椭圆曲线密码学（ECC）将被弃用（deprecated）。这是官方规划性的时间表更新，而非新的算法突破或已完成的迁移成果。页面还提供了可供定期检查状态的 JSON 数据链接，方便跟踪后续变化。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** 后量子密码（PQC）指被认为能抵御量子计算机攻击的下一代密码算法。NIST 在 2024 年 11 月发布的 IR 8547 报告中曾给出分阶段路线：2030 年后弃用 RSA、椭圆曲线等易受量子攻击的公钥算法，2035 年后在 NIST 标准与指南中全面禁用，以便为受遗留约束的低风险系统留出过渡缓冲。随后美国政府发布联合声明将 PQC 迁移列为优先事项，NIST 也于 2026 年 12 月确认正在评估并将公布更激进的新弃用时间线，本次过渡页面正是这一加速进程的产物。

**「影响」** 依赖 RSA 和 ECC 的系统（如 TLS、SSH 密钥、JWT 签名等）需要在 2028 年底前规划向后量子算法的迁移，开发者应关注 NIST 该页面的更新以获取各算法类别的具体过渡状态。对于非密码学专业人员，目前该指南尚未提供针对 SSH 密钥生成或 JWT 的直接操作建议，具体替换方案仍需等待更明确的指导。

**「社区讨论」** 社区对时间表的合理性存在分歧：有评论者认为 2028 年的期限在快速变化的安全环境下显得过长，质疑两年后的固定时间表是否还有意义；也有评论者指出这次更新比上月公告更具体，涉及特定算法类别的详细指导。另有用户推测 NIST 可能在 1 月中旬假期结束后宣布更具体的内容，并提醒普通开发者（如需生成 SSH 密钥和 JWT 的用户）目前缺乏明确的操作指引。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition">Cryptographic Algorithm Transition Timelines | CSRC</a></li>
<li><a href="https://csrc.nist.gov/pubs/ir/8547/ipd">IR 8547, Transition to Post-Quantum Cryptography Standards | CSRC Transition to Post-Quantum Cryptography Standards | NIST Transition to Post-Quantum Cryptography Standards NIST Algorithm Deprecation Timeline: RSA, ECC, SHA-1 ... NIST Evaluates Faster PQC Deprecation Timeline — CASRAI</a></li>

</ul>
</details>

**标签**: `#post-quantum-cryptography`, `#nist`, `#security`, `#rsa`, `#cryptography`

---

<a id="item-tech-news-2"></a>
### [Ladybird is now available for Windows](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

The independent Ladybird browser engine reaches alpha availability on Windows, marking a notable step toward a viable non-Chromium alternative with strong community interest.

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**标签**: `#browsers`, `#web-engines`, `#open-source`, `#windows`, `#chromium-alternatives`

---

<a id="item-tech-news-3"></a>
### [CCC 演讲：终端转义序列可用于指纹识别终端模拟器](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

在第 40 届 CCC 大会（40c3）的演讲《Fingerprinting the Terminally Online》中，演讲者演示了向终端发送数 KB 精心构造的转义序列后，如何借助终端模拟器的不同行为来识别其软件类型。据分析摘要与社区评论，识别手段包括各终端独特的 Unicode 字符宽度测量、光标位置报告（CPR）自动响应的延迟差异，以及 kitty 终端的文件系统信息泄露。这是一场会议演讲的技术披露，尚未涉及具体的真实攻击事件。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器传统上通过 TERM 环境变量（如 xterm-256color）向程序声明自身类型，但这种自我声明是自愿的，可能与实际实现不符。与此同时，模拟器在收到某些查询类转义序列时会自动回复（例如光标位置报告 CPR），并按各自的 Unicode 字符宽度表渲染文本，不同实现之间的这些行为差异构成了可被测量的识别信号。由于任何能向终端写入输出的程序——包括用户通过 SSH 登录的服务器——都可以发送这类序列并读取回复，整个识别过程对用户而言几乎不可见。

**「影响」** 使用终端模拟器（尤其是支持丰富转义序列响应的 kitty 等终端）的用户在通过 SSH 等远程通道连接时，可能被远程服务器识别所用终端软件及部分本地信息。对在意隐私的用户，可考虑限制终端对查询类转义序列的自动响应；也有评论者建议直接向用户询问终端能力，而非依赖自动探测启发式。

**「社区讨论」** 长期研究该领域的研究者 jquast 表示，Unicode 字符宽度测量和 CPR 响应延迟都是有效的终端识别手段，并开源了 ttyscan 和 blessing 等工具佐证其说法。另有评论者从实用角度指出指纹识别也有正面用途：例如 Durdraw 这类 Unicode 字符画编辑器若能得知用户所用字体，就能更精确地导出 PNG/GIF，不过评论也普遍认为 kitty 的文件系统泄露问题值得关注。

**标签**: `#security`, `#terminal-emulators`, `#privacy`, `#fingerprinting`, `#conference-talk`

---

<a id="item-tech-news-4"></a>
### [IBM 咨询部门将停止为多数职位提交或续签 H1B 签证申请](https://www.lawcommentary.com/articles/ibm-visa-green-card-sponsorship-december-31-deadline) ⭐️ 7.0/10

IBM 决定停止为其咨询业务部门 IBM Consulting 的大多数职位提交或续签 H1B 签证申请。据社区评论者 RajuChacha108 补充说明，IBM Consulting 是 IBM 最大的业务部门，雇用超过 11.5 万人，其中大多数人驻在印度，其业务模式类似印度的 TCS 和 Infosys。报道指出截至期限为 12 月 31 日，但需注意源内容缺失，部分报道细节（如确切的生效日期与覆盖范围）仍未经独立证实。

hackernews · duhast · 12月30日 17:52 · [社区讨论](https://news.ycombinator.com/item?id=51121758)

**「背景」** H1B 是美国面向专业技术岗位的主要工作签证，持签证者的居留身份与雇主绑定，因此雇主是否赞助（sponsor）签证或绿卡直接决定外国员工能否在美国就业。IBM Consulting 是 IBM 规模最大的部门，拥有约 11.5 万至 15 万名员工，其中大多数人驻印度，其业务模式与印度 IT 外包公司（如 TCS、Infosys）类似，历来是 H1B 雇主大户。评论者指出，此次停止 H1B 申请与续签只针对咨询部门，且可能转向费用更低、与雇主强绑定且不便跳槽的 L1 调派签证。

**「影响」** 受影响的主要是 IBM Consulting 中依赖 H1B 的员工及候选 Hire，他们无法再通过该部门获得新的 H1B 申请或续签，需自行寻找其他担保雇主或考虑其他签证途径。有评论者推测 IBM 可能转向 L1 签证——该签证无需申请费，但与雇主绑定更强、持有人难以跳槽；这一推测尚未得到官方证实。

**「社区讨论」** 评论者 RajuChacha108 指出部分新闻表述有误——该政策仅针对 IBM Consulting 而非全公司，并推测转向 L1 签证的意图；另有移民背景的评论者 shihab 强调，美国移民体系最大的问题在于其不可预测性，微小的规则解释变化就能打乱大量科技从业者的生活与职业计划。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.teamblind.com/post/ibm-to-end-h1b-and-gc-sponsorship-0e6nxl2k">IBM to end h 1 b and GC sponsorship | Work Visa - Blind</a></li>

</ul>
</details>

**标签**: `#H1B visas`, `#IBM`, `#tech industry`, `#immigration policy`, `#labor`

---

<a id="item-tech-news-5"></a>
### [小米发布 Xiaomi-Robotics-2 具身模型，称可连续作业 20 小时](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布具身模型 Xiaomi-Robotics-2，称其为国内首个“真实场景开箱即用”的具身模型，在 48 项开放任务评测中取得 78.1% 平均任务进度和 54.2% 成功率。在小米汽车工厂的拆料箱工位，该模型驱动两台机器人连续 20 小时自主作业，折叠了 3,294 个料箱。小米还称使用五分之一的微调数据即可达到上一代使用全量数据的表现，并计划开源模型和提供 API 服务。上述数据均来自厂商宣传，尚无独立验证。

telegram · zaihuapd · 12月30日 11:40

**「背景」** 具身模型是指让机器人直接在真实物理环境中感知并执行操作任务的 AI 模型，其难点在于从实验室演示泛化到工厂等非受控场景。小米此前已推出上一代机器人模型，本次发布的 Xiaomi-Robotics-2 据称以五分之一的微调数据即可达到上一代全量数据的水平，并计划开源和提供 API 服务。需要注意的是，上述评测数据（48 项任务、78.1% 平均进度、54.2% 成功率）和 20 小时连续作业案例均来自小米官方宣传，尚无独立验证。

**「影响」** 对具身智能与机器人领域的开发者和研究者而言，若开源和 API 服务如期落地，将提供一个可复现的工业场景模型基准；但在数据未经独立验证前，78.1% 平均进度、54.2% 成功率以及 20 小时连续作业等指标应视为厂商声明而非实测结果，采用时需自行评测验证。

**标签**: `#具身智能`, `#机器人`, `#小米`, `#开源模型`, `#工业自动化`

---

<a id="item-tech-news-6"></a>
### [L2 组合驾驶辅助首个强制性国标 GB 47955—2026 发布，2027 年实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

市场监管总局 12 月 30 日发布《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026），这是我国 L2 级组合驾驶辅助的首个强制性国家标准，将于 2027 年 1 月 1 日起实施。标准按功能将系统分为基础单车道、基础多车道、领航驾驶辅助三类，并对驾驶员状态检测、人机交互作出规定，厘清驾驶员与系统的责任边界。试验场景纳入施工区域识别与响应、环岛通行等国内典型道路场景，同时规定了数据记录要求。

telegram · zaihuapd · 12月30日 13:38

**「背景」** L2 级组合驾驶辅助指车辆可同时控制横向与纵向行驶、但要求驾驶员始终监管并随时接管的功能，此前国内缺乏针对该级别的强制性国家标准，相关要求散见于推荐性规范。此次发布的 GB 47955—2026 由市场监管总局于 12 月 30 日公布，将这类功能划分为基础单车道、基础多车道和领航驾驶辅助三类，并首次以强制形式规定驾驶员状态检测、人机交互、责任边界及施工区域、环岛等国内典型场景的试验要求。

**「影响」** 对整车厂和辅助驾驶系统供应商而言，2027 年 1 月 1 日前需按该强制标准完成三类功能分级对应的合规验证，包括驾驶员状态监测、人机交互设计和覆盖施工区域、环岛等场景的试验，否则相关 L2 车型将无法满足上市要求。

**标签**: `#自动驾驶`, `#L2辅助驾驶`, `#国家标准`, `#智能网联汽车`, `#行业监管`

---

<a id="item-tech-news-7"></a>
### [SpaceX 被指用 Anthropic 模型训练 Grok，相关访问遭切断](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

据《纽约时报》援引知情人士报道，马斯克旗下 SpaceX 的工程师曾秘密使用 Anthropic 的 AI 模型训练聊天机器人 Grok（马斯克旗下 xAI 产品），Anthropic 高管知悉后向 SpaceX 提出异议。SpaceX 随即切断员工对 Anthropic 模型的访问，并叫停了一个涉及数百名员工参与 Grok 训练的项目，特斯拉工程师的访问也在同期被切断。几天后，特斯拉已恢复访问，部分 SpaceX 工程师亦获恢复，但参与 Grok 训练的人员被永久切断访问。该报道基于匿名知情人士，目前两家公司均未官方证实，报道也未披露所涉模型或训练方式等技术细节。

telegram · zaihuapd · 12月30日 15:59

**「背景：围绕」** Grok 是马斯克旗下 xAI 开发的聊天机器人，而 Anthropic 是 Claude 系列模型的开发商，两者在 AI 产品上属竞争关系。据纽约时报报道，SpaceX 工程师此前曾通过公司账号使用 Anthropic 模型，且涉及数百名员工参与训练 Grok 的项目。马斯克本人随后否认训练依赖 Anthropic 数据，称 Grok 训练使用约 130 万亿 token，其中少量 Anthropic 编程样本无关紧要，并称是他本人因&quot;数据污染&quot;争议主动短暂切断了 SpaceX 和特斯拉对 Anthropic 的使用。

**「直接影响」** 对 SpaceX 的直接后果是：涉及数百名员工的 Grok 训练项目已被叫停，参与训练的员工被永久切断 Anthropic 模型访问，仅部分未参与的工程师在数日后恢复了访问。对在企业内部接入第三方模型的公司而言，此事说明违规使用可能招致供应商提出异议，进而迫使企业自行切断内部访问并叫停相关项目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html">How Elon Musk Copied Anthropic ’s A.I. and Got Caught - The New ...</a></li>
<li><a href="https://www.zerohedge.com/technology/spacex-accused-training-grok-claude-self-policing-report">&#x27;To Be Clear, I Cut Them Off &#x27;: Musk Slams NYT After... | ZeroHedge</a></li>

</ul>
</details>

**标签**: `#AI行业`, `#Anthropic`, `#Grok`, `#SpaceX`, `#模型训练争议`

---

<a id="item-tech-news-8"></a>
### [显卡免费开核重现江湖：RTX 40 系成功破解锁核，4050 原地变 4060](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

开源工具 nv-uefi-unlocker 在 UEFI 阶段临时解锁 RTX 40 系显卡被屏蔽的核心，使 4050 移动版性能接近 4060，且断电即恢复原状。

telegram · zaihuapd · 12月31日 00:00

**标签**: `#GPU`, `#RTX 40系列`, `#UEFI`, `#开核破解`, `#开源工具`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [市场监管总局出台外卖补贴规范十条](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，禁止平台强制或变相强制商家参加补贴活动，也不得要求商家和外卖骑手承担补贴成本；平台开展补贴须至少提前 7 日公开补贴金额、类型和起止时间等交易规则信息。总局表示，平台间的补贴与价格战损害经营者、骑手和消费者利益，并要求平台不得以长期、大额补贴排除或限制竞争。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 此前市场监管总局已就《外卖平台补贴行为规范十条》公开征求意见，指出平台加码补贴引发行业非理性竞争，表示将根据各方意见修改完善后尽快出台。

**「影响」** 该规范直接约束各外卖平台的补贴定价行为，商家和骑手有望不再被迫分摊补贴成本，商家也能提前知晓补贴规则以便安排经营。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.samr.gov.cn/xw/zj/art/2026/art_a5745c4dd7124ac697521f345418cc5d.html">市 场 监 管 总 局 就《 外 卖 平 台 补 贴 行 为 规 范 十 条 》公开征求意见</a></li>
<li><a href="https://www.creditchina.gov.cn/xydt/buwei/202606/t20260618_478461.html">【 市 场 监 管 总 局 ： 外 卖 平 台 补 贴 行 为 规 范 十 条 公开征求意见】_信用中国</a></li>

</ul>
</details>

**标签**: `#市场监管总局`, `#外卖平台`, `#补贴规范`, `#平台经济监管`, `#政策`

---