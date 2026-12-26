---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

> From 31 items, 3 important content pieces were selected

---

**Technology News**
1. [vLLM v0.36.0 adds Qwen4 MoE, FP8 KV-cache attention, and Anthropic-compatible API](#item-tech-news-1) ⭐️ 8.0/10
2. [Freenet 1.0: Ian Clarke&\#x27;s Rust Rewrite Reaches First Stable Release](#item-tech-news-2) ⭐️ 7.0/10
3. [NixOS User Finds Backdoor Disguised as Nix Update Service](#item-tech-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 adds Qwen4 MoE, FP8 KV-cache attention, and Anthropic-compatible API](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

The vLLM project released v0.36.0, a large community release with 1,055 commits from 427 contributors \(107 of them new\). The release adds support for many new models and multimodal inputs, headlined by Qwen4 MoE running across NVIDIA, AMD ROCm, and Intel XPU backends with NVFP4 and DGX Spark recipes, plus Molmo3 multimodal and Cohere Transcribe 2.0 / Sirocco-ASR-v1 audio models. Systems-level additions include native FP8 KV-cache attention on Hopper SM90 via FlashAttention 4, an optional CAKE attention backend, NVFP4 KV cache for full-attention layers paired with FP8 for sliding-window layers, and several speculative-decoding features. The Rust-based frontend also gains Anthropic-compatible \`/v1/messages\` endpoints, and packaging now uses \`cp311-abi3\` wheel tagging with wheels and Docker images for CUDA 13.2, ROCm 10.1, CPU, and XPU.

github · khluu · Dec 25, 10:21

**「Background」** vLLM is an open-source LLM inference and serving engine, and this release is identified in the source as a large community effort with 1,055 commits from 427 contributors, 107 of whom are new. Its releases typically bundle model support, hardware-backend work \(NVIDIA CUDA, AMD ROCm, Intel XPU, CPU\), and serving API changes, which is why a single version can affect both model coverage and deployment tooling at once.

**「What this means for operators」** Teams serving models on NVIDIA Hopper hardware can enable FP8 KV-cache attention to reduce KV-cache memory and improve throughput, and the release reports concrete NVIDIA performance wins such as 11.8–12.0% end-to-end throughput gains for GLM-5.3-Flash decode and 1.1–3.4x gains from the Humming WNA16 linear kernel. Users who expose OpenAI-compatible APIs should note the new \`/v1/messages\` Anthropic-compatible endpoints, and anyone upgrading should use the new \`cp311-abi3\` wheels or the CUDA 13.2 / ROCm 10.1 Docker images listed in the release notes.

**Tags**: `#vllm`, `#llm-inference`, `#gpu-hardware`, `#multimodal`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [Freenet 1.0: Ian Clarke&\#x27;s Rust Rewrite Reaches First Stable Release](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0, the first stable release of a Rust-based decentralized anonymous network platform, has been announced. The project is led by Ian Clarke, who created the original Freenet in the early 2000s, but it is a distinct codebase: the original Java implementation was renamed Hyphanet a few years ago, while a project called Locutus took up the Freenet name. The new Freenet uses WebAssembly for its application platform, but no independently measured performance or anonymity guarantees are described in the available source material.

hackernews · theanonymousone · Dec 25, 18:01 · [Discussion](https://news.ycombinator.com/item?id=51052051)

**「What this Freenet is」** The Freenet that released 1.0 is not the original early-2000s anonymity network, which was renamed Hyphanet a few years ago; instead, a newer project called Locutus took the Freenet name, and both were created by the same person, Ian Clarke, with the current release being a Rust-based implementation of the same decentralized idea \(whereas the legacy one was written in Java\).

**「Practical Impact」** Users trying the new release should note provenance confusion is real: the name now refers to the Rust rewrite, not the Java predecessor now called Hyphanet, even though both ultimately implement similar functionality. At least one user reported intrusive software behavior on macOS — the service kept running after uninstall attempts and the installer created root-owned symlinks that had to be removed manually — so users may want to monitor background processes and installed files when evaluating it.

**「Community Reaction」** Discussion focused on whether the platform actually delivers strong anonymity, with one commenter arguing that without it Freenet has essentially no unique value over the ordinary internet it runs on. Others reported usability problems, such as difficulty fully stopping the service on macOS, and criticism that WebAssembly hosts like Freenet each define their own bespoke ABI, making toolchain support harder.

**Tags**: `#decentralized-systems`, `#privacy`, `#open-source`, `#rust`, `#peer-to-peer`

---

<a id="item-tech-news-3"></a>
### [NixOS User Finds Backdoor Disguised as Nix Update Service](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 7.0/10

A user reported on the official NixOS forum discovering a backdoor on their laptop disguised as a Nix update service. Community discussion indicates the malware appears to be a statically linked Go binary likely installed via a third-party script or dubious software, rather than a compromise of official Nix channels. There is no confirmed evidence that the attack targets NixOS specifically, and the provenance of the malicious binary remains uncertain.

hackernews · aendruk · Dec 25, 14:59 · [Discussion](https://news.ycombinator.com/item?id=51050196)

**「Background」** The malicious component was not part of NixOS itself: it ran as a systemd user service named nix-update in the user&\#x27;s home directory, outside the Nix store and unmanaged by tools like home-manager, which is why it looked like an ordinary update service. Community analysis identified the payload as an obfuscated ligolo-ng reverse-tunnel implant, a statically linked Go binary that would run equally well on any Linux distribution, and suggested it was installed silently through a compromised AI proxy rather than through official Nix channels.

**「Practical takeaway」** Users installing software via &\#x27;curl \| sh&\#x27; scripts or unofficial sources face the same risk on NixOS as on any other Linux distribution. One commenter suggested a mitigation of restricting execution to binaries from the nix store, which NixOS&\#x27;s model may make feasible.

**「Community reaction」** Commenters pushed back against framing this as a NixOS weakness, arguing the statically linked Go binary could infect any Linux system and that the user likely installed the malicious software themselves. Others blamed the normalization of curl-piped install scripts, with one tracing the infection to a possibly dubious agent proxy, and several questioned whether traditional security assumptions still hold.

<details><summary>References</summary>
<ul>
<li><a href="https://dev.to/robust_true_try/a-malicious-systemd-user-unit-hid-outside-the-nix-store-23gk">A Malicious systemd User Unit Hid Outside the Nix Store</a></li>
<li><a href="https://sitem.co/public/summary/11483/nixos-backdoor-incident-ligolo-ng-implant-disguised-as-fwupd-and-nix-update">NixOS Backdoor Incident: Ligolo-ng Implant Disguised as fwupd ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#NixOS`, `#malware`, `#linux`

---