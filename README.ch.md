# BlindCell — 简体中文简介

**[English（权威原文）](README.md)** · **[العربية](README.ar.md)** · **[中文](README.ch.md)**

> [!CAUTION]
> **状态：代码前研究蓝图 —— 尚未实现、尚未基准测试、尚未经过安全审计。**  
> **切勿基于本仓库存放真实机密数据。** 整个设计（`v1 → v2 → v3`）由**多个 AI 代理在约 2 小时内**协助调研与对抗式评审生成，在通过真实代码验证实验（[`GO-NO-GO-SPIKE.md`](community/GO-NO-GO-SPIKE.md)）及独立人工审计之前，所有数字与协议选择均视为**待验证假设**。详见 [`STATUS.md`](STATUS.md) 与 [`STATUS.yaml`](STATUS.yaml)。

---

## 1. 这是什么？（What）
**`BlindCell`** *(早期研究代号：`Khazen`)* 是一个**面向好奇心与深度学习的开源研究沙盒**，聚焦 **AI 工程、后量子密码学、数学与深度 Rust** —— 其载体是一份**无操作系统绑定、基于“盲单元”隔离的本地优先（Local-First）笔记、任务、PDF 与知识库蓝图**。

本仓库**不是商业化或生产级产品**，而是用于大胆探索、公开试错与共同学习的实验空间。

---

## 2. 为什么需要它？（Why）
传统加密笔记应用往往默认信任操作系统、硬件和文件解析器，或陷入不切实际的宣传（如“防 AI 混淆”、“SSD 隐蔽诱饵卷”、“抗 OCR 字体扰动”）。`BlindCell` 力图在工程上诚实地解决四个核心问题：
- **防止 AI 采集与侧信道泄露**（云端抓取、无障碍树 `Accessibility Tree`、`GPU VRAM` 残留、流量与时间特征）。
- **不盲信单一操作系统、内核、`BIOS`、`TPM` 或编译器。**
- **用架构上的“互不信任与信息致盲”替代虚假的代码混淆**（任何单一组件都不掌握完整密钥或数据语义）。
- **将多语言混排（阿拉伯语 `RTL/LTR`、法语、英语）、`Markdown`、表格与 `PDF` 视为一等公民，同时不让解析器成为突破口。**

---

## 3. 核心工作原理（How — `v3` 蓝图）
```mermaid
flowchart TB
    TCB["blindcell-tcb (≤ 35 crates)\n无 GUI / PDF / Wasm / 网络\n-C debuginfo=0 + mrustc DDC"]
    SHELL["blindcell-shell (~400 crates)\niced tiny-skia + HarfRust + hayro + wasmi"]
    UI["kzn-ui\n纯 CPU 渲染 · 内置字体 · BiDi-Cage"]
    GATE["kzn-gate\nSF-IPC (512 B / 16,480 B)\nEd25519 + ML-DSA-87 · kzn-metronome"]
    CA["kzn-custody-a\n分片 A（TPM 仅作限速辅助）"]
    CB["kzn-custody-b\n独立分片 B（Argon2id / FIDO2 / QR）"]
    ORAM["kzn-oram-store\n4 层 .kznvault\nT1 Path ORAM Z=5 · T2 Melbourne Shuffle"]
    CDR["kzn-cdr\nhayro (0.8.x/0.9.x, unsafe=OFF)\nwasmi v2.0.4 无 JIT · 单文档销毁"]

    TCB --- SHELL
    UI <--> GATE
    GATE <--> CA
    GATE <--> CB
    GATE <--> ORAM
    GATE <--> CDR
```

- **混合后量子与分片托管：** 基于 **`NIST SP 800-227`** 的 `X25519 + ML-KEM-1024` 组合器 + **`THREEC-Cell`** 双/三方分片（`CTX CMT-4` 承诺与 `PRF` 失败掩码，任一方都不重组完整密钥）+ **`Codex32`（`BIP-93`）** 恢复方案。
- **四层盲存储（`.kznvault`）：** `T1` 使用经闭式证明的 **`Path ORAM Z=5`**（`R=179` 双缓冲 A/B stash）；`T2` 为大体积 `PDF` 使用 `256 KiB` 填充块与 `Melbourne Shuffle`；高静默模式下启用自适应 **`kzn-metronome`**。
- **安全渲染与文件净化：** **`iced 0.14`（纯 CPU `tiny-skia`，默认禁用 `wgpu`、`comet`、`AccessKit`）** + **`HarfRust`** + 在 **`wasmi v2.0.4`**（无 JIT/延迟编译）与 `SECCOMP_SET_MODE_STRICT` 中运行的 **`hayro`** 光栅化净化，配合 **`BiDi-Cage`** 防御 `Trojan Source` 与隐形字符注入。
- **跨平台与抗单一硬件/OS 失陷：** 统一便携容器格式 + 可选 **`Split-Silicon`** 物理拆分（日常主机 + 离线手机/硬件令牌 + 可选开源 RTL 设备 `Precursor/Baochip + Xous`）。

*(单一受感染主机无法被纯软件完全防御的边界，详见 [`THREAT_MODEL.md`](THREAT_MODEL.md)。)*

---

## 4. 仓库结构（Structure）
*为避免人类与 AI 代理上下文混乱或翻译漂移，所有核心规范与评审档案统一保持英文。*

| 路径 | 说明 |
| :--- | :--- |
| [`README.md`](README.md) | 英文主页与总览 |
| [`STATUS.md`](STATUS.md) · [`STATUS.yaml`](STATUS.yaml) | 有来源支撑的事实 vs. 待代码验证的假设 |
| [`THREAT_MODEL.md`](THREAT_MODEL.md) | 诚实威胁模型与单机不可逾越边界 |
| [`AGENTS.md`](AGENTS.md) · [`COLLABORATION_RULES_2026_2027.md`](COLLABORATION_RULES_2026_2027.md) | 精简 AI 代理指南与 2026–2027 人机协作规则 |
| [`GOVERNANCE.md`](GOVERNANCE.md) · [`CONTRIBUTING.md`](CONTRIBUTING.md) | 研究沙盒定位、企业赞助/控制隔离政策与贡献指南 |
| [`REFERENCES.md`](REFERENCES.md) | 去重后的引用索引（截至 2026-12-25，共 `481` 个来源） |
| [`docs/plans/`](docs/plans/) · [`docs/00-evolution-v1-to-v3.md`](docs/00-evolution-v1-to-v3.md) | `v1 → v2 → v3` 完整演进记录 |
| [`docs/agent-reviews/`](docs/agent-reviews/) | 第 `0`、`1`、`2`、`3` 轮多代理红队评审与辩论存档 |
| [`docs/harness-landscape-2026-12.md`](docs/harness-landscape-2026-12.md) | 2026 年 12 月付费/开源 AI 编码 Harness 与前沿模型快照 |
| [`community/`](community/) · [`labs/`](labs/) · [`spike-telemetry/`](spike-telemetry/) | [`GO-NO-GO-SPIKE.md`](community/GO-NO-GO-SPIKE.md) 四项周末实验、开放挑战与实验遥测 |

---

## 5. 参与方式与许可证
- **同时欢迎独立人类开发者与 AI 代理**通过三条通道参与：**`labs/`**（快速实验，鼓励记录失败）、**`docs/rfcs/`**（提案与讨论）、**`core/`**（严格确定性传感器 + 人工理解门禁）。
- **企业政策：** 拒绝由企业雇员路线图主导上游开发；**真诚欢迎企业赞助、资助及纯公益性质的工程师协助（修 Bug、安全审计、导师指导）**，详见 [`GOVERNANCE.md`](GOVERNANCE.md)。
- **开源协议：** **[`MIT License`](LICENSE)** *（法律上对所有人一视同仁；非企业主导规则仅约束本上游仓库治理）。*
