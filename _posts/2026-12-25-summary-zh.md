---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 30 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [anacron 上游软件包被发现植入后门，影响 2.3-46 至 2.3-53 版本](#item-tech-news-1) ⭐️ 8.0/10
2. [研究人员演示基于 TLS 漏洞的 AirDrop 完整零点击利用链](#item-tech-news-2) ⭐️ 8.0/10
3. [ARM 平台黑苹果：Thelio Astra 运行 macOS 并配自制 RDNA3 Metal 驱动](#item-tech-news-3) ⭐️ 8.0/10
4. [荷兰法院裁定 Meta 智能眼镜须立即停止在荷销售](#item-tech-news-4) ⭐️ 8.0/10
5. [黄仁勋称英伟达将转型为前沿 AI 模型公司](#item-tech-news-5) ⭐️ 8.0/10
6. [腾讯混元发布并开源 Hy4.1 flash，强化办公与电脑操作能力](#item-tech-news-6) ⭐️ 7.0/10

**财经新闻**
1. [路透调查：追觅依赖约 142 亿元地方国资扩张，资金断裂后裁员约 1 万人、搁置港股 IPO，由京东纾困](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [anacron 上游软件包被发现植入后门，影响 2.3-46 至 2.3-53 版本](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

上游 anacron 软件包被发现植入后门，受影响版本为 2.3-46 至 2.3-53。根据社区分析，Debian 稳定版（trixie 仅含 2.3-43）不受影响，但 Ubuntu 26.10、Kali Linux 以及 Debian testing/sid 已发布受影响的软件包；Ubuntu 26.10 桌面版默认安装 anacron。后门载荷从 /tmp 读取，因此攻击者至少需要能向该目录写入文件；社区成员 shmulc 报告称，由于 anacron 会向文件添加邮件头，/tmp 中受感染文件的体积约为 4300 字节而非恰好 4096 字节，并给出通过 grep 搜索特定 Message-ID 字符串的检测命令。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景知识」** anacron 是 cron 的一个变体，专为笔记本、台式机等不会持续开机的机器设计，用于在系统从休眠中恢复后补执行错过的定时任务，并因 task-desktop、task-laptop 等元包的依赖而在多数桌面发行版中默认安装。这类事件属于开源软件供应链攻击：攻击者不是直接入侵最终系统，而是将恶意代码混入上游软件包，再借助发行版的正常打包和分发渠道传播给用户。由于 anacron 版本号（如 2.3-46 至 2.3-53）由发行版打包者追加，各发行版受影响与否取决于其是否纳入了这些较新的打包版本。

**「影响与排查建议」** 运行受影响版本（anacron 2.3-46 至 2.3-53）的系统面临以 root 执行攻击者载荷的风险；Ubuntu 26.10 和 Kali Linux 曾附带该受影响包，而 Debian 稳定版（trixie 仅含 2.3-43）不受影响。社区报告指出，Ubuntu 26.10 桌面版默认安装 anacron，Debian testing live 镜像亦如此。排查时不应只寻找 /tmp 下 4096 字节的文件——测试显示载荷经 anacron 添加邮件头后会达到约 4300 字节；更可靠的检测方式是使用 sudo grep -laF &\#x27;Message-ID:1\_LbOyJPOl\_kNlU008ZLv4k\_Uym-q9aY08ZfuTlk0B0=&\#x27; /tmp/anacron-\* ，但若载荷已被删除则无法发现。

**「社区讨论」** 社区成员 mzajc 和 aphysically 对攻击目标表示困惑：anacron 主要用于具备挂起功能的台式机和笔记本电脑，载荷又需攻击者预先向 /tmp 写入文件，而后门似乎只实现了本地权限提升，这一组合显得不合常理，暗示攻击者可能已具备其他写入 /tmp 的能力。eikenberry 则质疑此次对老旧稳定软件包的大幅改动为何被合并，怀疑审核流程形同虚设。dathery 和 shmulc 提供了受影响发行版范围与实用的检测方法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss - security - backdoor in upstream anacron since Dec 2025</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#linux`, `#open-source`, `#backdoor`

---

<a id="item-tech-news-2"></a>
### [研究人员演示基于 TLS 漏洞的 AirDrop 完整零点击利用链](https://calif.io/research/airdrop) ⭐️ 8.0/10

研究人员公开演示了一条针对 AirDrop 的完整零点击（0-click）利用链，其起点是一个 TLS 漏洞，并进一步与 PDF 查看器漏洞串联，最终在用户不做任何操作的情况下完成攻击。这一发现对使用 AirDrop 功能的 Apple 用户具有直接影响。攻击链条涉及对 AirDrop 传输请求身份的伪造，据社区转述的研究内容，请求可以伪装成来自受害者自己的设备或其联系人。目前该内容以研究形式发布，文中同时引发了关于漏洞披露方式的讨论。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** AirDrop 是苹果设备间的近场文件共享功能，它依靠基于 TLS 的身份认证来判断发送方是否为用户已授权的联系人，因此针对该认证过程的缺陷会让攻击者得以冒充受信设备。此前的公开研究表明，AirDrop 的发现与认证机制可被伪造，使陌生设备能向附近目标投送文件；而在这条新的利用链中，TLS 缺陷让一台笔记本冒充目标手机的主人，使 AirDrop 自动接受并打开恶意 PDF，进而串联 PDF 查看器漏洞、沙箱逃逸与内核漏洞，最终形成从文件投送到内核代码执行的五阶段 0-click 攻击链。

**「实际影响」** 对于开启 AirDrop 的 Apple 用户，这条从 TLS 缺陷出发、串联 PDF 查看器漏洞的 0-click 利用链意味着攻击者可能在近场范围内自动向设备投递恶意文件并完成利用，而用户无需任何点击；近场 0-click 攻击的现实性此前已有先例，Project Zero 研究人员曾仅凭一个内存破坏漏洞就在 iPhone 11 Pro 上远程实现原生代码执行和内核读写（tool-3-1）。在厂商修复发布之前，参与讨论的研究者指出开启锁定模式（Lockdown Mode）可以缓解这一问题——设备不再自动接收文件而是先询问用户，尽管伪造的发件人身份仍然有效。

**「社区讨论」** 评论者 cromka 质疑 iOS 为何频繁出现针对 PDF 查看器一类的漏洞，认为该组件理应被放入沙箱；neverrroot 则回应称并非只有 iOS 存在此类 PDF 漏洞，但 AirDrop 漏洞与 PDF 漏洞的组合确实非常致命。另有评论者 neuralkoi 指出，研究方似乎还持有三个未公开的关键 iOS 漏洞（其中包括一次沙箱逃逸），并质疑其是否已向 Apple 披露，还是存在被国家级行为者获取利用的风险；他同时转述研究内容称，开启锁定模式（Lockdown Mode）后手机不再自动接收文件而会先询问用户，但伪造的身份仍然有效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>
<li><a href="https://news.ycombinator.com/item?id=51043148">A full 0 - click AirDrop chain from a TLS bug | Hacker News</a></li>
<li><a href="https://projectzero.google/2020/12/an-ios-zero-click-radio-proximity.html">An iOS zero- click radio proximity exploit odyssey - Project Zero</a></li>

</ul>
</details>

**标签**: `#security`, `#airdrop`, `#ios`, `#exploit-chain`, `#vulnerability-disclosure`

---

<a id="item-tech-news-3"></a>
### [ARM 平台黑苹果：Thelio Astra 运行 macOS 并配自制 RDNA3 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling 演示在 System76 的 ARM 工作站 Thelio Astra 上运行 macOS,即 ARM 架构的黑苹果,并为其编写了一套针对 AMD RDNA3 显卡的手工 Metal 驱动。该项目表明,即使苹果已逐步淘汰 Intel 支持,黑苹果社区仍在向 ARM 平台延续。文章作者 Geerling 以其实测演示为主,属于已实现的项目而非概念方案。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** “Hackintosh”指在苹果官方不支持的非苹果硬件上安装并运行 macOS 的做法。过去十多年里,这类项目主要依靠英特尔多核 CPU 和社区的开源引导工具实现;随着 Apple 从 Intel 处理器转向自研 Apple Silicon 芯片并逐步停止对 Intel Mac 的系统支持,普遍认为在普通 x86 PC 上继续跟进新版 macOS 会越来越难,而 ARM 架构下的 Hackintosh 此前也缺少可用的 GPU 加速方案,即苹果的 Metal 图形 API 需要专门的显卡驱动才能工作。

**「影响」** 对操作系统和硬件爱好者而言,这一项目证明 ARM 黑苹果在技术上可行,但需要自行解决 GPU 驱动等底层问题,门槛和成本都明显高于以往的 Intel 方案。对于依赖黑苹果环境进行开发或测试的用户,可关注 Geerling 公开的项目进展,评估是否值得投入。

**「社区讨论」** 曾在苹果工作的 matthewfcarlson 提到,过去排查 bug 时多次发现其实用户跑的是黑苹果,并以为 Intel 支持终止会让这些问题消失,如今看来并非如此。metal2vulkan 项目作者 steelbrain 指出 Metal 并未向 GPU 驱动开发者提供规范文档,并建议 Geerling 用其开发的 conformance 测试套件验证该驱动的兼容性。

**标签**: `#hackintosh`, `#gpu-drivers`, `#metal`, `#arm`, `#macos`

---

<a id="item-tech-news-4"></a>
### [荷兰法院裁定 Meta 智能眼镜须立即停止在荷销售](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

荷兰一家法院通过简易程序裁定,要求 Meta 立即停止在荷兰销售其智能眼镜\(与 Ray-Ban 联名的 Meta 眼镜\)。裁决的核心理由是隐私问题:由于这类眼镜外观与普通眼镜无异,旁人难以判断自己是否正在被拍摄,只能依赖一个不易察觉的 LED 指示灯来识别,法院认为这将不合理的举证和警惕负担转嫁给了公众。需要注意的是,本条消息的来源仅为转述链接与社区讨论,裁决的具体条款、适用范围及 Meta 是否已提出上诉,目前的证据尚不完整。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** 此次被禁售的是 Meta 与眼镜巨头 Luxottica 合作推出的 Ray-Ban Meta 智能眼镜——外观接近普通墨镜，内置摄像头，拍摄时仅靠一颗小型 LED 指示灯提示旁观者。该产品此前已是隐私争议的焦点：批评者认为隐蔽外观使旁人难以察觉或验证是否正在被拍摄，而荷兰近期由隐私组织提起的诉讼（被告不仅包括 Meta，还包括 Luxottica）正是针对这一“隐蔽拍摄”风险，阿姆斯特丹地区法院据此在裁决中认定此类设备可能造成“大规模且结构性的”隐私侵害，从而下达了立即停售令。

**「影响」** 对荷兰消费者和零售渠道而言,该裁决意味着 Ray-Ban Meta 眼镜的合法销售被即时叫停,已购买用户的使用合法性也存在不确定性。同时,评论者指出除 Meta 外,眼镜行业的寡头厂商 Luxottica\(该产品的联名品牌方\)也在被告之列;这一以旁人隐私为核心的说理方式,可能成为欧盟其他司法辖区审视摄像穿戴设备的参照,但其在荷兰以外是否产生实际效力仍属未知。

**「社区讨论」** Hacker News 上的讨论呈现明显分歧:支持者引用裁决理由,认为隐蔽拍摄的责任不应由旁人承担;反对者则质疑裁决的一致性,指出街头商铺摄像头和衬衫口袋里的手机同样可以隐蔽拍摄,却未受同等限制。也有评论者澄清,荷兰现行刑法\(如第 139a–b、441b 条\)本就禁止用隐蔽设备偷拍陌生人,已有针对对准公共空间摄像头的判例,因此争议更多在于对这类产品形态的法律适用,而非是否已有禁止性规范。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over personal privacy ...</a></li>
<li><a href="https://edition.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over privacy ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#regulation`, `#hardware`, `#wearables`, `#meta`

---

<a id="item-tech-news-5"></a>
### [黄仁勋称英伟达将转型为前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

据 vectorwire.ai 报道，英伟达 CEO 黄仁勋宣布公司将成为一家前沿 AI 模型公司，标志着英伟达从芯片供应商向 AI 模型开发者的战略扩张。在芯片管控问题上，他表示超出追踪范围：&quot;只要存在疑问的地方，我们将在整个供应链中保留技术所有权&quot;，并称&quot;与其销售产品，不如说我们实际上是在租用产品&quot;，即转向硬件即服务模式。需要说明的是，该说法来自一家知名度不高的媒体，且原始声明内容无法在所供材料中直接核实，具体细节仍存不确定性。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**「背景」** Nvidia 长期以来主要作为 GPU 芯片供应商向 OpenAI、Anthropic 等模型公司销售硬件，而非直接开发前沿大模型；如今宣称转向自有模型开发与&quot;硬件即服务&quot;租赁模式，意味着它可能与自身最大客户形成直接竞争。报道援引 Huang 的说法称，在芯片流向监管加强的背景下，Nvidia 将在整个供应链中保留技术所有权，而非单纯出售产品；相关言论目前仅有单一来源（vectorwire.ai），尚无一手声明可独立核实。

**「影响」** 若该转向属实，英伟达将与 OpenAI、Anthropic 等现有客户直接竞争，这些客户同时也是其 GPU 的最大买家；社区评论指出历史先例 3dfx（曾因类似转型失败被英伟达低价收购）暗示此类竞争存在风险。开发者与企业在采购英伟达硬件时，可能面临从买断设备转向按服务租用、并伴随更严格供应链追踪的商务模式变化，采购与合规策略需要相应调整。

**「社区讨论」** Hacker News 上（680 条评论，得分 1110）的讨论焦点之一是商业模式：xivzgrev 认为黄仁勋是在利用芯片追踪的监管压力，把&quot;坏牌&quot;转化为新的增长引擎。rawsyn 则担心英伟达与自家客户竞争会重蹈 3dfx 覆辙，但推测这可能是应对大客户自研 GPU/ASIC 的被迫之举。amluto 从机器人应用角度提出异议：工厂中的机器人需要本地推理硬件，以保障延迟、安全（断网不能让机器人&quot;失能&quot;）和业务连续性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda">Huang : Nvidia Will Now Be a Frontier AI Model Company</a></li>

</ul>
</details>

**标签**: `#nvidia`, `#ai-industry`, `#frontier-models`, `#hardware-as-a-service`, `#robotics`

---

<a id="item-tech-news-6"></a>
### [腾讯混元发布并开源 Hy4.1 flash，强化办公与电脑操作能力](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

12 月 24 日，腾讯 Hy 团队发布并开源 Hy4.1 flash 模型，主打高性价比，重点强化办公、前端开发和电脑操作能力。该模型采用混合专家架构，总参数 2200 亿、每个 token 仅激活 120 亿，支持图文输入和 100 万 token 上下文。在 OSWorld 2.1 电脑操作基准上任务成功率达 74.9%，较 Hy4 flash 提升 6.8 个百分点，定价与 Hy4 flash 持平。旗舰 Hy4 也同步更新，减少过度思考、更省 token，价格保持不变。

telegram · zaihuapd · 12月24日 07:34

**「背景」** Hy4.1 flash 的前代 Hy4 flash 是腾讯混元此前推出的高性价比模型，本次发布在保持同等定价的基础上，将 OSWorld 2.1（衡量模型实际操作电脑完成任务能力的基准测试）的成功率提升了 6.8 个百分点，达到 74.9%。新模型采用混合专家（MoE）架构，总参数 2200 亿但每个 token 仅激活 120 亿，这种架构让模型能在保持大容量知识的同时控制推理成本。

**「实际影响」** 对于需要电脑操作和办公自动化的开发者而言，Hy4.1 flash 以与上一代持平的价格提供更高的 OSWorld 2.1 成功率，可以直接替换原有 Hy4 flash 部署；模型已在 Hugging Face 开源，可自行下载使用。

**标签**: `#open-source-models`, `#computer-use-agents`, `#large-language-models`, `#Tencent-Hunyuan`, `#MoE`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [路透调查：追觅依赖约 142 亿元地方国资扩张，资金断裂后裁员约 1 万人、搁置港股 IPO，由京东纾困](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

路透社援引约 20 名知情人士及内部信息调查报道，扫地机器人厂商追觅因高度依赖地方国资承诺出资（旗下 Sky Factory 关联 29 只基金中 23 只获地方政府参投，累计承诺约 142 亿元）支撑激进扩张，在今年 6 月地方基金审批收紧后资金断裂，四个月内裁员约 1 万人至 1.3 万人，并搁置原定 2027 年、前轮估值约 700 亿元的港股 IPO 计划，最终由京东提供纾困。

telegram · zaihuapd · 12月24日 10:17

**「背景」** 追觅此前将地方政府参投基金作为主要资金来源，把政府资金视为&quot;替代性收入来源&quot;，用其投资 80 余家初创企业并扩张至卫星、造车和航空等业务，这些业务在资金断流后陆续关停。

**「影响」** 该事件直接波及追觅约 1 万名被裁员工及接受其投资的 80 余家初创企业的资金链，也显示地方国资基金审批收紧对依赖此类资金的高科技公司构成实际融资风险。

**标签**: `#追觅`, `#地方国资`, `#IPO搁置`, `#裁员`, `#京东纾困`

---