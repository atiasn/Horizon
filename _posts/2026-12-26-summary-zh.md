---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 31 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [vLLM 发布 v0.36.0：新增多模型与多模态支持及 Hopper FP8 KV cache 注意力](#item-tech-news-1) ⭐️ 8.0/10
2. [Freenet 1.0 发布：Rust 重写版点对点匿名网络平台迎来首个稳定版](#item-tech-news-2) ⭐️ 7.0/10
3. [NixOS 用户发现伪装成 Nix 更新服务的后门](#item-tech-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [vLLM 发布 v0.36.0：新增多模型与多模态支持及 Hopper FP8 KV cache 注意力](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM 已发布 v0.36.0 版本，包含来自 427 位贡献者（其中 107 位为新贡献者）的 1,055 次提交。本版本增加了对 Qwen4 MoE（支持 NVIDIA、AMD ROCm 和 Intel XPU）、Amazon-FMR Ergo、Molmo3 多模态模型以及 Cohere Transcribe 2.0 和 Sirocco-ASR-v1 等 ASR 模型的支持。系统级改进包括通过 FlashAttention 4 在 Hopper SM90 上原生支持 FP8-KV 注意力，新增了 CAKE 注意力后端，并采用了 NVFP4 KV cache。吞吐量提升包括在 Hopper 上针对 GLM-5.3-Flash 的专门解码，端到端吞吐量提升 11.8–12.0%，以及基于 Humming WNA16 的线性变换，端到端吞吐量提升 1.1–3.4 倍。安装可通过 PyPI（CUDA 13.2 wheel 包）、ROCm 10.1 和 XPU 索引进行，并提供了相应的 Docker 镜像。

github · khluu · 12月25日 10:21

**「背景」** vLLM 是目前应用最广泛的开源大语言模型推理引擎之一，通过 PyPI 和 Docker 镜像定期发布版本，并支持 NVIDIA CUDA、AMD ROCm、Intel XPU 和 CPU 等多种后端。其此前版本已建立了多硬件注意力后端、投机解码和量化 KV cache（如 FP8）等系统级能力，本次 v0.36.0 正是在这些既有架构上的持续迭代，例如在 Hopper 架构上通过 FlashAttention 4 实现原生 FP8 KV cache 注意力，是对此前 FP8 相关工作的进一步推进。

**「影响」** 对于运营 LLM 推理服务的团队而言，最直接的收益在于 Hopper 上对 FP8-KV 注意力的原生支持以及 Humming WNA16 线性变换（取代了逐次前向传播的去量化），这可以显著提升部署在 NVIDIA Hopper 硬件上的端到端吞吐量；不过，发布说明中的性能数据均为项目声明的基准测试结果，尚未经过独立验证。运行旧版配置的用户需注意 wheel 包已更新至 cp311-abi3 标签，并锁定了 CUDA 13.2 运行时依赖，且 gpt-oss Harmony 渲染器已被原生解析器取代，移除了 oss-harmony 组件。

**标签**: `#vllm`, `#llm-inference`, `#gpu-hardware`, `#multimodal`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [Freenet 1.0 发布：Rust 重写版点对点匿名网络平台迎来首个稳定版](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

去中心化匿名网络项目 Freenet 发布了 1.0 稳定版本。这一版本由原作者 Ian Clarke 主导，是基于 Rust 的重写实现，而非 2000 年代初的原始 Java 版 Freenet——后者几年前已更名为 Hyphanet，而 &quot;Freenet&quot; 这个名称如今由 Clarke 的另一个项目（原 Locutus）沿用。该平台以 WebAssembly 为应用基础，在 Hacker News 上引发了关于其匿名性保障和卸载侵入性的活跃讨论。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** 如今的 Freenet 并非早年那个 Java 编写的同名匿名网络：据社区讨论，原项目数年前已更名为 Hyphanet，而由原作者 Ian Clarke 用 Rust 重写的新项目（此前名为 Locutus）接手了 Freenet 这一名称。两者在功能上大致实现了类似的目标——去中心化的对等网络平台，但新的 Rust 实现采用了基于 WebAssembly 的组件模型。

**「影响」** 关注该项目的用户需要注意名称混淆：今 &quot;Freenet&quot;（Rust 版）与旧版 Hyphanet 是不同实现，选择前应确认目标项目。已有用户报告其后台服务在 macOS 上难以停止和清理，例如执行卸载命令和关闭应用后进程仍在运行，且残留 root 权限的符号链接，因此部署前需评估其系统侵入程度。

**「社区讨论」** 有评论者（hn\_submit）认为，如果 Freenet 不能提供强匿名性，它在现有互联网之上就没有独特价值，并指出匿名性既会滋生有害内容也是真正的言论自由的基础，两者不可分割。另有开发者（spankalee）赞赏其基于 WebAssembly 的设计，但抱怨各平台各自定义专用 ABI，导致工具链难以通用支持；用户 nperez 则分享了卸载和清理服务异常困难的亲身经历。

**标签**: `#decentralized-systems`, `#privacy`, `#open-source`, `#rust`, `#peer-to-peer`

---

<a id="item-tech-news-3"></a>
### [NixOS 用户发现伪装成 Nix 更新服务的后门](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 7.0/10

一位用户在 NixOS 笔记本上发现了一个伪装成 Nix 更新服务的后门，并在 NixOS 官方论坛发帖引发大量讨论。该后门是一个静态链接的 Go 二进制文件；社区讨论认为它很可能来自用户通过第三方安装脚本或可疑软件安装的恶意程序，而非官方 Nix 渠道被攻破。目前没有证据表明存在 NixOS 特有的漏洞，来源细节也尚未完全确认。

hackernews · aendruk · 12月25日 14:59 · [社区讨论](https://news.ycombinator.com/item?id=51050196)

**「背景」** NixOS 的安全模型建立在 Nix 存储库（/nix/store）之上：系统的软件和配置由声明式配置管理，正常情况下服务单元和二进制文件都应经由 Nix 机制安装并可追溯。此前的报道显示，被发现的恶意程序正是规避了这一模型的典型：它伪装成名为 nix-update 的 systemd 用户服务，实际的 Go 二进制文件放在用户主目录下，未由 Nix 或 home-manager 管理（Horizon 此前报道，tool-2-1、tool-2-2）。后续分析进一步指出，该植入体疑似为经过混淆的 ligolo-ng 反向隧道工具，并可能通过一个遭入侵的 AI 代理被静默安装（tool-2-3）。这意味着事件的关键不在于 NixOS 官方渠道被攻破，而在于绕过发行版包管理的第三方安装路径——例如社区评论所指的“curl 脚本直接管道给 shell”式安装——任何 Linux 发行版都可能中招。

**「影响」** 该事件表明主要风险来自

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freenode.net/article/nixos-user-reports-backdoor-posing-as-a-nix-update-service">NixOS user reports backdoor posing as a nix-update service</a></li>
<li><a href="https://dev.to/robust_true_try/a-malicious-systemd-user-unit-hid-outside-the-nix-store-23gk">A Malicious systemd User Unit Hid Outside the Nix Store</a></li>
<li><a href="https://sitem.co/public/summary/11483/nixos-backdoor-incident-ligolo-ng-implant-disguised-as-fwupd-and-nix-update">NixOS Backdoor Incident: Ligolo-ng Implant Disguised as fwupd ...</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#NixOS`, `#malware`, `#linux`

---