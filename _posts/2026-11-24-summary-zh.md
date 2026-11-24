---
layout: default
title: "Horizon Summary: 2026-11-24 (ZH)"
date: 2026-11-24
lang: zh
---

> 从 35 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [英伟达董事会两周内一致恢复黄仁勋总裁兼 CEO 职务](#item-tech-news-1) ⭐️ 9.0/10
2. [Ladybird 浏览器发布首个 alpha 版本](#item-tech-news-2) ⭐️ 9.0/10
3. [NariQ:约 10 GB 的 Qwen3.8-27B 3-bit 量化，宣称接近 BF16 质量](#item-tech-news-3) ⭐️ 8.0/10
4. [智谱发布 GLM-5.4：首个循环 Transformer 架构，主打通用编码](#item-tech-news-4) ⭐️ 8.0/10
5. [Stalwart is now a drop-in replacement for Microsoft Exchange](#item-tech-news-5) ⭐️ 7.0/10
6. [Zed 的 GPUI 框架迁入独立仓库](#item-tech-news-6) ⭐️ 7.0/10
7. [Arm 要求第三方 AArch64 指令参考站点于 2026 年 12 月 4 日前关停](#item-tech-news-7) ⭐️ 7.0/10
8. [Codex2api 疑似遭供应链投毒](#item-tech-news-8) ⭐️ 7.0/10
9. [黎曼猜想「AI 证明」被指空转，作者承认代码满是垃圾](#item-tech-news-9) ⭐️ 7.0/10
10. [Anthropic 称内部 Claude 模型证明 VP≠VNP 并公开 Lean 4 形式化](#item-tech-news-10) ⭐️ 7.0/10

**科技博客**
1. [vLLM 首日支持 ERNIE 5.5 Flash:插件部署与推理加速](#item-tech-blog-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [英伟达董事会两周内一致恢复黄仁勋总裁兼 CEO 职务](https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-ceo.html) ⭐️ 9.0/10

英伟达董事会宣布恢复黄仁勋（Jensen Huang）的总裁、CEO 及董事职务，此时距董事会将其罢免仅约两周，复职决定据称获董事会一致通过。董事会在声明中称，决策过程中听取了美国政府高层的意见，并据此确信黄仁勋的复职不构成国家安全风险。不过，英伟达新闻室的声明与 CNBC 的报道均未说明当初罢免所涉及的具体指控，罢免的真实原因在现有材料中仍不清楚。

hackernews · jaz · 11月23日 14:00 · [社区讨论](https://news.ycombinator.com/item?id=50611576)

**「罢免风波的由来」** 黄仁勋是英伟达的联合创始人，被免职前担任公司总裁兼 CEO。约两周前，英伟达董事会将他免职，但导致罢免的具体指控至今未对外完整说明。据 Semafor 当天报道，尽管多项仍在进行的法律和监管调查涉及英伟达、并可能波及黄仁勋本人，美国总统与副总统此前已私下及公开否认他构成国家安全威胁的指控，而此次复职正是在特朗普的推动下达成的。

**「对股东与市场的影响」** 复职消息公布当天（11 月 23 日，周一），英伟达（NVDA）股价大涨并带动美股整体上扬，直接惠及股东及持有该股的指数基金；但有策略师提醒这轮买盘带有

**「社区讨论」** 该帖在 Hacker News 上获得约 2,443 分和约 3,381 条评论，讨论集中在治理与责任层面：一位评论者认为，特拉华州 Caremark 判例对董事会问责设定的门槛很高，结合其提到的司法部不予起诉的说法，董事个人的法律责任风险可能有限，同时他对董事会能在两周内从罢免到一致复职的彻底转变表示意外。其他评论分歧明显：有人反驳

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.semafor.com/article/11/23/2026/huang-reinstatement-came-at-trumps-behest">Huang reinstatement came at Trump’s behest | Semafor</a></li>
<li><a href="https://www.thegatewaypundit.com/2026/11/just-following-national-security-review-nvidia-reinstates-jensen/">Just In: Following National Security Review Nvidia Reinstates...</a></li>

</ul>
</details>

**标签**: `#nvidia`, `#jensen-huang`, `#corporate-governance`, `#ai-industry`, `#export-controls`

---

<a id="item-tech-news-2"></a>
### [Ladybird 浏览器发布首个 alpha 版本](https://ladybird.org/posts/alpha/) ⭐️ 9.0/10

源自 SerenityOS 生态的独立浏览器 Ladybird 已于 2026 年 11 月下旬发布首个 alpha 版本，它是少数完全从零编写、拥有自研引擎、不依赖 Chromium 等现有内核的浏览器项目。早期测试者随后在 Hacker News 上报告了大量真实网站渲染正常的实测结果，例如有用户测试的多个常用及较复杂站点均显示无误，仅提到页面滚动略有顿挫。需要说明的是，这只是 alpha 预览版，并非面向普通用户的生产就绪产品，上述兼容性表现来自社区测试者的个别体验，而非独立基准评测。

hackernews · janvdberg · 11月23日 16:13 · [社区讨论](https://news.ycombinator.com/item?id=50614249)

**「背景」** Ladybird 是目前极少数不基于 Chromium、Gecko 或 WebKit 等现有引擎、完全从零编写的独立浏览器项目，源自 SerenityOS 生态，此前已经历约四年的独立开发。在 Chromium 引擎主导的浏览器市场中，这类从零构建的独立引擎已非常罕见，因此其开发进展受到广泛关注。在此次 alpha 发布之前，项目已于 2026 年 6 月 5 日宣布不再接受非维护者通过公开 pull request 或其他渠道提交的补丁，理由是随着首个 alpha 版本临近，需要更好地保障贡献质量与安全性。

**「影响」** 对关注浏览器引擎多样性的用户而言，Chromium 主导的格局之外又多了一个可实际安装试用的独立引擎：现在即可从项目官网下载 alpha 版，并在自己常用的网站上验证渲染兼容性。不过应将其定位为尝鲜评估工具，早期已报告滚动流畅度等小问题，尚不宜作为日常或生产环境的主力浏览器。

**「社区讨论」** 社区反馈以正面实测为主：freakynit 称测试的多个网站全部正确渲染、仅滚动稍显卡顿，alentred 甚至发现 ProxMox 的 NoVNC 页面比在 Firefox 中更灵敏。讨论中的不同意见集中在工程路线与长期方向上——kvuj 认为放弃部分自研库、改用 SQLite 和 Skia 等生产级组件显著提升了浏览器质量（尽管他怀念早期自研的&quot;黑客精神&quot;），drnick1 则呼吁项目未来认真应对指纹识别等隐私防护问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_%28web_browser%29">Ladybird (web browser) - Wikipedia</a></li>
<li><a href="https://www.techpowerup.com/355140/independent-web-browser-engine-ladybird-goes-into-alpha-release">Independent Web Browser/Engine &quot;Ladybird&quot; Goes Into Alpha ...</a></li>

</ul>
</details>

**标签**: `#browsers`, `#open-source`, `#web-engines`, `#ladybird`, `#serenityos`

---

<a id="item-tech-news-3"></a>
### [NariQ:约 10 GB 的 Qwen3.8-27B 3-bit 量化，宣称接近 BF16 质量](https://huggingface.co/nari-labs/Qwen3.8-27B-NariQ-GGUF) ⭐️ 8.0/10

Nari Labs 在 Hugging Face 发布 NariQ,将 Qwen3.8-27B 量化到 3-bit 及以下\(提供 3/2.5/2-bit 三档\)，单个文件约 10 GB,主要面向本地与边缘部署场景；作者称据其所知，这是首个在长程智能体任务上保持接近 BF16 质量的 3-bit 以下量化。其自报基准显示 3-bit 与 2.5-bit 多数指标持平或略超 BF16:DeepSWE 为 41.0/41.9\(BF16 为 39.8\),AIME 25+26 为 98.3/96.5\(97.7\),RealWorldQA 为 82.4\(82.4\),而 2-bit 明显下滑\(DeepSWE 28.6,AIME 86.0\)。作者称在 RTX PRO 6000 上解码速度与其他量化方案相当；这些数字为作者自报的基准结果，尚非独立测量。目前运行需使用该团队自己的 llama.cpp 分支 nari-llama.cpp,标准 llama.cpp 暂不支持。

hackernews · toebee · 11月23日 13:42 · [社区讨论](https://news.ycombinator.com/item?id=50611402)

**「背景:量化与前期技术报告」** 量化\(quantization\)指降低模型权重的数值精度以压缩体积:BF16\(16 位浮点\)是大模型常用的原始精度,Qwen3.8-27B 以该格式存储约需 53.8 GB,而 3-bit 量化后仅约 10.12 GB,这一差距是能否在消费级硬件上本地运行的关键。Nari Labs 在此次发布前已有铺垫:其技术报告《NariQ: Sub-3-Bit Quantization for Long-Horizon Agentic Tasks》于 2026 年 11 月 19 日提交 arXiv\(arXiv:2611.26157\),GGUF 权重于 11 月 20 日在 Hugging Face 上线。据该报告,NariQ 采用以真实编码代理轨迹校准的 trellis 编码后训练量化,3.0 与 2.5 bit 权重在 DeepSWE、Terminal Bench 等长程代理与推理基准上与 BF16 持平,2.0 bit 则有所落后。

**「对本地部署的实际影响」** 对在消费级硬件上自托管大模型的用户而言，最直接的后果是：27B 级模型以约 10 GB 的文件即可获得（据项目公布的基准）接近 BF16 的长程智能体与数学性能，使其有望在 12 GB 显存的消费级 GPU 上本地运行，社区用户也在探讨能否塞进 16 GB 统一内存的 Mac。但当前存在明确的兼容性门槛：这些量化只能通过 Nari Labs 自己的 llama.cpp 分支（nari-llama.cpp）加载，上游 llama.cpp 及其他推理框架暂不支持；社区评论转述的项目说明还称，Apple Metal 需从源码编译，在 M3 Pro（18 GB）上 3.0bpw 文件的解码速度仅约 3.8 tok/s，远慢于 CUDA。此外，同一 Qwen3.8-27B 基座此前已有 Ternary Bonsai 2 27B 可选（1.76 bpw、5.93 GB 文件，声称达到全精度基线 98.2% 的水平），两者尚无公开正面对比，用户选型时应以自身工作负载的实测结果为准。

**「社区讨论」** 评论对结果可信度看法不一：rao-v 赞赏该项目在多种长程任务和 held-out 数据上做了常见高算力 QAT 量化往往缺失的基础验证，但 WithinReason 依据图表认为大部分提升可能来自评测 harness 的差异而非模型本身，Retro\_Dev 也质疑低位宽究竟丢失了哪些基准覆盖不到的信息。jedbrooke 引用项目文档报告，在 M3 Pro\(18 GB\)上 3.0bpw 文件解码约 3.8 tok/s\(2.0bpw 约 4.9 tok/s\),远慢于 CUDA,并想知道能否塞进 16 GB 的 Mac、以及与 Bonsai 2 27B 的对比。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aitecharchive.com/articles/nariq-quantization-qwen3-8-27b-agent-performance-10gb">NariQ Quantization: Qwen3.8-27B Agents in a 10 GB File</a></li>
<li><a href="https://arxiv.org/abs/2611.26157">[2611.26157] NariQ: Sub-3-Bit Quantization for Long-Horizon ...</a></li>
<li><a href="https://aiweekly.co/alerts/nari-labs-nariq-quant-compresses-qwen38-27b-to-10gb-while-matching-bf16-on">Nari Labs&#x27; NariQ Quant Compresses Qwen3.8-27B to 10GB While ...</a></li>
<li><a href="https://www.orcarouter.ai/blog/ternary-bonsai-2-27b-vs-qwen-3-8-27b-gguf">Ternary Bonsai 2 27B vs Qwen3.8-27B IQ2_XXS: Fewer Bits</a></li>
<li><a href="https://docs.prismml.com/models/bonsai-2-27b">Ternary Bonsai 2 27B - Bonsai - docs.prismml.com</a></li>
<li><a href="https://www.mindstudio.ai/blog/bonsai-2-27b-real-world-test">Bonsai 2 27B Tested: Does the 98% Benchmark Claim Hold Up?</a></li>

</ul>
</details>

**标签**: `#quantization`, `#LLMs`, `#model compression`, `#edge AI`, `#open source`

---

<a id="item-tech-news-4"></a>
### [智谱发布 GLM-5.4：首个循环 Transformer 架构，主打通用编码](https://z.ai/blog/glm-5.4) ⭐️ 8.0/10

智谱（Z.ai）发布了 GLM-5.4，官方称这是该公司首个采用循环 transformer（loop transformer）架构的模型，方向是通用编码。模型已可实际调用，但据早期测试者反馈，它暂未上线 OpenRouter，也不包含在 Z.ai 常规 API 套餐中，需要订阅其 Coding Plan 才能获得可调用该新模型的 API 密钥（用法与常规密钥相同）。截至本条目，公开资料尚未提供具体基准测试成绩或架构细节，“通用编码”与架构特性目前主要来自官方表述。

hackernews · foohis · 11月23日 10:06 · [社区讨论](https://news.ycombinator.com/item?id=50609685)

**「背景：什么是循环 Transformer」** 传统 Transformer 在生成每个词元时，数据自下而上依次通过各层，每层拥有各自独立的注意力和前馈权重，且只计算一次。GLM-5.4 首次采用的循环 Transformer（Loop Transformer）架构改变了这一模式：它复用 GLM-5 基座模型中一个 28 层的核心块，让同一组权重在每个词元上执行两次。据官方文档称，这种权重共享设计能在不增加参数量的情况下，达到相当于 2T–3T 参数模型的推理深度。

**「仅 Coding Plan 可调用，官方基准暂缺」** 据开发者反馈，GLM-5.4 上线时未登陆 OpenRouter 或常规 Z.ai API 套餐，第三方页面亦显示该模型于 2026 年 11 月 23 日在 Coding Plan 上线，因此需要调用的开发者须切换到 Coding Plan，其 API 密钥用法与常规密钥相同，但只有该套餐可访问新模型。在评估依据方面，该模型发布时暂无官方基准成绩，智谱仅公布了与 GLM-5.3 的内部对比结果；一项第三方测试称其在四项编程挑战中质量与 Claude 相当、成本约低 80%，但该结果属非正式评测，未经系统验证。考虑迁移的团队应以 Coding Plan 实际自测编码质量和响应开销为准，而非仅依赖厂商内部对比或早期印象。

**「社区讨论」** 在技术层面，HarHarVeryFunny 赞赏智谱公开技术细节的做法，认为这与其眼中西方公司的封闭形成对比，并称循环 transformer 是“显而易见的方向”——原始 transformer 类似展开的 for 循环、每层搭配不同的注意力与前馈权重；aurareturn 则向读者解释，该架构针对的是推理时把权重从显存（HBM）搬入芯片所造成的带宽瓶颈。另一方面，lnenad 抱怨这类模型的“马拉松式思考”即使在概念上很简单的任务中也反复自我怀疑，除非推理吞吐极高，否则完成时间明显高于前沿模型；simonw 则分享了用“三只鹈鹕”SVG 提示实测 GLM-5.4 并与 GLM-5.3 对比的结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wccftech.com/z-ai-debuts-glm-5-4-with-a-novel-looped-transformer-architecture-skipping-ai-benchmarks-entirely/">Z . ai Debuts GLM - 5 . 4 With a Novel Looped Transformer Architecture ...</a></li>
<li><a href="https://anyrouter.dev/model/z-ai/glm-5.4">GLM - 5 . 4 · Zhipu AI · pricing &amp; API · AnyRouter</a></li>
<li><a href="https://docs.z.ai/guides/llm/glm-5.4">GLM - 5 . 4 - Overview - Z . AI DEVELOPER DOCUMENT</a></li>
<li><a href="https://www.orcarouter.ai/blog/glm-5-4-vs-gemini-4-argon">GLM - 5 . 4 vs Gemini 4 Argon: Benchmarks vs a Blank Half</a></li>
<li><a href="https://www.youtube.com/watch?v=G8V_J-GdSEs">GLM - 5 . 4 Has No OFFICIAL Benchmarks Yet… So... - YouTube</a></li>
<li><a href="https://kingy.ai/blog/glm-5-4-launch/">GLM ‑ 5 . 4 launch: How to use it, pricing and API status</a></li>

</ul>
</details>

**标签**: `#loop transformer`, `#large language models`, `#code generation`, `#Zhipu AI`, `#model architecture`

---

<a id="item-tech-news-5"></a>
### [Stalwart is now a drop-in replacement for Microsoft Exchange](https://stalw.art/blog/microsoft-exchange-replacement/) ⭐️ 7.0/10

Stalwart announced Microsoft Exchange replacement capabilities, drawing substantial Hacker News debate over whether the &\#x27;drop-in replacement&\#x27; claim holds up given Outlook client changes, compliance gaps, and MAPI lock-in concerns.

hackernews · shaunpud · 11月23日 22:32 · [社区讨论](https://news.ycombinator.com/item?id=50620349)

**标签**: `#email-infrastructure`, `#open-source`, `#microsoft-exchange`, `#self-hosting`, `#interoperability`

---

<a id="item-tech-news-6"></a>
### [Zed 的 GPUI 框架迁入独立仓库](https://github.com/zed-industries/gpui) ⭐️ 7.0/10

Zed Industries 正在将其基于 Rust 的 GUI 框架 GPUI 从 Zed 编辑器代码库中拆分出来，迁入独立仓库（github.com/zed-industries/gpui）。此前 GPUI 一直托管在编辑器仓库内部，想单独采用它的开发者只能依赖整个编辑器代码库。这次变动属于代码组织层面的调整，并非新的技术能力，但降低了在 Zed 编辑器之外采用该框架的门槛，也回应了社区对独立使用 GPUI 的真实需求。

hackernews · EvilGoose · 11月23日 20:52 · [社区讨论](https://news.ycombinator.com/item?id=50619103)

**「背景」** GPUI 是 Zed Industries 为其 Zed 代码编辑器打造的 GPU 加速 Rust 界面框架，此前一直作为编辑器仓库的一部分维护，没有独立的官方仓库。即便如此，其周边生态已先行发展：官方提供了 create-gpui-app 脚手架工具，可从模板生成新项目的文件结构与配置；第三方组件库 Ely-GPUI-Components 也在该框架之上封装了带明暗两套主题的可复用界面元素。社区方面还曾自行维护独立镜像仓库 gpui-standalone/gpui，其说明称 GPUI 仍处于 1.0 之前的活跃开发阶段，版本间常有破坏性变更，需要最新稳定版 Rust，且仅支持 macOS 和 Linux。

**「影响」** 希望在 Zed 之外构建 Rust 桌面应用的开发者，现在可以直接以独立的 GPUI 仓库作为依赖来源，而不必引入整个编辑器代码库；此前通过 Zed 编辑器仓库引用 GPUI 的项目，可能需要将依赖路径更新为新的仓库地址。

**「社区讨论」** 多位评论者对拆分表示欢迎：giancarlostoro 称自己一直想使用 GPUI，但此前它位于编辑器仓库内让人感觉别扭，sarojbelbase 也惊讶它此前默认不是独立仓库；chubs 则称赞 gpui-kit 组件库相当丰富，表示自己刚用 iced 写完一个 Rust 桌面应用后对 gpui 颇为眼馋。也有不同声音：drnick1 认为 GPUI 的 hello world 示例印证了 Rust 冗长难看的印象，而 scronkfinkle 为 egui 辩护，称其在自己的开源副业项目中功能表现出色、用起来很顺畅。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/gpui-standalone/gpui">gpui - standalone / gpui : Standalone mirror of zed - industries / zed ...</a></li>
<li><a href="https://deepwiki.com/zed-industries/create-gpui-app">zed - industries /create- gpui -app | DeepWiki</a></li>
<li><a href="https://www.youtube.com/watch?v=I6iV862iZMA">Ely- GPUI -Components GitHub Overview: Rust UI... - YouTube</a></li>

</ul>
</details>

**标签**: `#rust`, `#gui-framework`, `#open-source`, `#desktop-development`, `#zed`

---

<a id="item-tech-news-7"></a>
### [Arm 要求第三方 AArch64 指令参考站点于 2026 年 12 月 4 日前关停](https://arm.jonpalmisc.com/) ⭐️ 7.0/10

据站点公告及其作者在 Hacker News 的确认,第三方 AArch64 指令参考站点 arm.jonpalmisc.com 将于 2026 年 12 月 4 日停止运营,直接受影响的是依赖它查阅指令详情的低层开发者、逆向工程人员与工具链作者。作者表示,Arm 提出的理由是该站点通过托管 Arm 文档而使用了其商标与知识产权,并认为在保持站点实用性的前提下很难绕开这一主张。作者称正在评估社区提出的应对方案,包括由他人托管镜像、咨询律师,以及公开去除 Arm 知识产权内容后的站点生成源代码供个人使用。需要说明的是,目前细节主要来自作者的单方面陈述,Arm 未公开其具体法律依据,站点最终能否以某种形式延续仍不确定。

hackernews · tech234a · 11月23日 19:17 · [社区讨论](https://news.ycombinator.com/item?id=50617499)

**「Jon&\#x27;s Arm Reference 是什么」** Jon&\#x27;s Arm Reference 是开发者 Jon Palmisc 维护的第三方在线参考站点，收录 Armv8-A 与 Armv9-A 架构所定义的 AArch64 指令和系统寄存器文档并提供搜索功能，常被底层开发者、逆向工程人员和工具链作者当作官方手册的快捷查询入口。其中 AArch64 指 64 位 Armv8-A 架构所使用的 A64 指令集，Arm 官方也在其支持站点上以 HTML 形式发布相应的 A-profile A64 指令集架构文档（编号 DDI 0602）。该站点本质上是对这类官方文档的整理与再呈现，理解这层关系是看懂 Arm 以商标和知识产权为由要求其下线一事的前提。

**「影响与应对」** 依赖该站点查阅 AArch64 指令的底层开发者、逆向工程师和工具链作者将在 2026 年 12 月 4 日失去这一常用参考，而报告发布时距该日期已不足两周。站长表示正在研究社区提出的应对方案——包括由他人提供镜像托管、以及发布去除 Arm 知识产权内容的生成源码供个人使用——但这些目前均只是意向，尚无已落地的替代品。在结果明朗前，受影响用户应尽快自行存档所需页面，并关注站长后续公布的镜像或源码渠道；由于完整的指令编码与操作码列表本就分散、难以检索（Reverse Engineering Stack Exchange 上即有开发者反映找不到 ARMv8 操作码列表），站点关闭后短期内可能留下查阅空缺。

**「社区讨论」** 讨论中最具实质性的质疑来自 ethin:他列出自己持有的多个版本的 Arm 机器可读规范\(MRAS,2025-06 至 2026-09\),指出其采用 BSD 风格许可且内容基本等同于 ISA 参考,因此难以理解这一下架要求为何能够成立;CM30 也质疑记录公开出售的硬件的工作原理是否应属合理使用。另有评论者\(如 chmod775\)认为此举对 Arm 适得其反,只会给为其生态创造价值的开发者制造障碍——以上均为评论者个人观点,Arm 方面的具体主张尚未公开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arm.jonpalmisc.com/">Jon&#x27;s Arm Reference</a></li>
<li><a href="https://support.arm.com/documentation/ddi0602/latest/">Arm A-profile A64 Instruction Set Architecture</a></li>
<li><a href="https://support.arm.com/documentation/102374/0104/">Learn the architecture - A64 Instruction Set Architecture Guide</a></li>
<li><a href="https://reverseengineering.stackexchange.com/questions/23030/armv8-aarch64-arm64-opcodes-list">assembly - ARMv8 ( AArch 64 , ARM 64) opcodes list - Reverse...</a></li>

</ul>
</details>

**标签**: `#arm`, `#aarch64`, `#documentation`, `#intellectual-property`, `#developer-tools`

---

<a id="item-tech-news-8"></a>
### [Codex2api 疑似遭供应链投毒](https://github.com/WormW/codex2api-incident-2026-11) ⭐️ 7.0/10

Codex2api was apparently compromised via a hijacked author account, with backdoored releases v3.1.10–3.1.12 removing auth and leaking GitHub Actions secrets; users are urged to downgrade to 3.1.9 and rotate all credentials.

telegram · zaihuapd · 11月23日 11:21

**标签**: `#supply-chain-security`, `#github-actions`, `#incident-response`, `#open-source`, `#backdoor`

---

<a id="item-tech-news-9"></a>
### [黎曼猜想「AI 证明」被指空转，作者承认代码满是垃圾](https://x.com/i/web/status/2124987173439209561) ⭐️ 7.0/10

An AI-assisted Lean &\#x27;proof&\#x27; of the Riemann Hypothesis was shown by researchers to rest on vacuous definitions, and the author admitted the millions of lines of compiling code were &\#x27;garbage.&\#x27;

telegram · zaihuapd · 11月24日 01:29

**标签**: `#AI-generated proofs`, `#Lean`, `#formal verification`, `#Riemann hypothesis`, `#Mathlib`

---

<a id="item-tech-news-10"></a>
### [Anthropic 称内部 Claude 模型证明 VP≠VNP 并公开 Lean 4 形式化](https://github.com/anthropics/formal-math/blob/main/vp-vnp/README.md) ⭐️ 7.0/10

Anthropic 于 2026 年 11 月 24 日公开论文《VP ≠ VNP over every field》及配套的 Lean 4 形式化证明，仓库称该结果由内部研究用 Claude 模型发现，论文与代码均由 AI 撰写。论文给出哈密顿圈多项式的超多项式算术电路下界，据此推出 VP 是 VNP 的真子类；若成立，将解决 Valiant 于 1979 年提出的代数复杂度猜想，但该结果仅针对算术电路，并不涉及 P 与 NP 问题。据仓库说明，证明已通过三条标准公理的审计并经独立内核 nanoda 复核，除预留文件外无 sorry；但目前尚无人类数学家通读全文，Lean 本身无法确认形式化陈述与所声称的命题一致，附录 Q 列出了两者的出入，结论仍待独立审阅。

telegram · zaihuapd · 11月24日 06:02

**「背景」** VP 与 VNP 是 Leslie Valiant 于 1979 年提出的一对代数复杂度类，学界常将二者之争视为算术电路世界的 P 与 NP 问题：据 alphaXiv 收录的论文页面，VP=VNP 猜想是 P=NP 猜想的代数类比，但即使证明 VP≠VNP 也不能解决 P 与 NP 本身，这与源文“仅针对算术电路，不涉及 P 与 NP”的限定一致。理解这则公告还需要 Lean 4 形式化验证的背景：数学证明被写成机器可检查的代码，由证明内核自动复核每步推理，该仓库称已通过三条标准公理审计和独立内核 nanoda 复核、除预留文件外无 sorry；但机器验证只能保证代码推理自洽，无法确认形式化陈述与作者声称的定理相符，因此结果仍待人类数学家独立审阅。

**「影响」** 对复杂度理论与形式化验证研究者而言，直接后果是出现了一个可立即审查的公开对象：论文与 Lean 4 代码已在 anthropics/formal-math 仓库公开，社区可复跑 nanoda 内核检查，但关键审阅工作在于核对附录 Q 列出的形式化陈述与声称定理之间的出入——Lean 内核只能保证证明自洽，无法确认被形式化的命题就是任意域上的 VP≠VNP。在人类数学家完成独立审阅之前，该结果应作为未验证声明而非已确立定理被引用；其利害在于，此前针对一般算术电路、permanent 或任何显式 VNP 族均无已知的超多项式下界，猜想保持开放，因此审阅结论要么给出首个此类下界，要么否定这一声明。另需注意该证明仅限算术电路模型，不改变 P 与 NP 问题的状态，引用时不应外推到布尔复杂度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.alphaxiv.org/abs/2611.vp-vnp-arithmetic-lower-bounds">VP VNP Over Every Field | alphaXiv</a></li>
<li><a href="https://lilting.ch/en/articles/vp-vnp-valiant-conjecture-claude-lean">Checking Anthropic&#x27;s VP≠VNP Lean Proof, Its Difference From P ...</a></li>
<li><a href="https://interestingengineering.com/ai-robotics/claude-proves-vp-not-vnp-valiant-conjecture">Claude claims to prove VP ≠ VNP in Valiant&#x27;s 47-year-old ...</a></li>
<li><a href="https://www.mathconjectures.com/conjectures/TCS-007">Valiant&#x27;s VP versus VNP Conjecture · Math Conjectures</a></li>

</ul>
</details>

**标签**: `#AI-generated mathematics`, `#complexity theory`, `#formal verification`, `#Lean 4`, `#Anthropic`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM 首日支持 ERNIE 5.5 Flash:插件部署与推理加速](https://vllm.ai/blog/2026-11-24-ernie-5-5-flash-preview) ⭐️ 7.0/10

rss · vLLM Blog · 11月24日 00:00

**「背景」** ERNIE 5.5 Flash Preview 是百度发布的稀疏 MoE 模型,总参数 280B、每 token 仅激活 14B,支持 1M 上下文,43 层中 37 层用 HCA 注意力、6 层用带 DSA 稀疏注意力的 MLA。这些新结构若逐算子实现会产生密集的中间张量访存与内核启动开销,而新模型接入 vLLM 通常还要等代码合入上游。

**「方案」** 百度 ERNIE 团队与 vLLM 通过独立插件 vLLM-ERNIE 实现首日支持:插件经 vllm.general\_plugins 入口把模型架构以模块路径注册,仅在 config.json 匹配时才导入代码,因此官方 vllm==0.32.0 轮子直接可用,无需维护 fork 或专用镜像,前缀缓存、CUDA 图、投机解码、PD 分离等既有特性开箱即用。针对新结构,作者按访存特征定制融合内核:VHA 低秩混合在加载权重时折叠参数并在寄存器内直接完成 FP8 量化,多路由潜空间 MoE 把各路由器权重拼接为一次 GEMM 并融合打分、top-10 选择与归一化,MultiMax 输出头将 4 段分段变换合并为单次读写\(输出与逐算子实现逐位一致\),整体较朴素实现快 1.55×–6.53×。长上下文方面,FlashIndexer 以只依赖当前 token 的轻量头路由加阈值预过滤削减稀疏索引成本,用原 DSA 的选择结果做蒸馏、约 1B token 即可训好,作者称 1M 上下文索引提速 1.4×。精度方面,路由专家经 W4A8 量化感知训练,训练期伪量化与推理的粒度、缩放和舍入完全一致,作者称可无损直接部署而无需校准,KV 缓存采用 FP8。投机解码使用随权重发布的 3 层 DSpark 草稿模型,经中训练、后训练与在线策略蒸馏的多阶段流水线持续跟踪主模型分布,实际编码与 Agent 负载上平均接受长度超过 4.0。

**「启示」** 作者的结论是:把推理成本作为模型设计的一等目标,再辅以插件化的接入方式,新架构无需等待上游合并即可在原生 vLLM 上实现首日高性能部署;不过文中加速比与&quot;无损&quot;结论均为第一方数据,未附硬件与基准方法细节。

**标签**: `#vllm`, `#mixture-of-experts`, `#kernel-fusion`, `#quantization`, `#speculative-decoding`

---