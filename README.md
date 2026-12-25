# BlindCell

**[English](README.md)** · **[العربية](README.ar.md)** · **[中文](README.ch.md)** *(English files are the canonical source of truth)*

> [!CAUTION]
> **STATUS: PRE-CODE RESEARCH BLUEPRINT — NOT IMPLEMENTED, NOT BENCHMARKED, NOT AUDITED.**  
> BlindCell currently contains **architecture specifications, primary-source research, and adversarial red-team transcripts only**. There is **no runnable binary yet**. **Do NOT store real secrets based on this repository.**  
> See [`STATUS.md`](STATUS.md) for the strict split between **source-backed claims** and **unverified design hypotheses**.

> [!IMPORTANT]
> **AI-Authored Blueprint Disclosure:**  
> This entire design — the concept synthesis, byte/latency estimates, primary-source research, comparison against published experiments/CVEs, and multi-round adversarial review (`v1 → v2 → v3`) — was **generated with AI agents in approximately 2 hours** and turned into an execution-ready plan. **It is NOT yet confirmed or proven in practice.** Treat every claim, citation, number, and protocol choice as a **draft hypothesis** until confirmed by real code spikes ([`GO-NO-GO-SPIKE.md`](community/GO-NO-GO-SPIKE.md)), human cryptographers, and an independent external security audit. See [`METHODOLOGY.md`](docs/agent-reviews/METHODOLOGY.md) for the limits of AI-assisted design review.

**BlindCell** *(original working codename: `Khazen`)* is an **open research sandbox, curiosity lab, and deep-learning playground** — exploring **AI engineering, post-quantum cryptography, mathematics, and deep Rust** through an ambitious blueprint for a **blind-cell, OS-agnostic notes, tasks, PDF, and knowledge vault**.

> **Not a production product.** This repository exists to brainstorm boldly, try novel ideas, make honest mistakes, test them with real sensors, and learn in public.

Instead of relying on security-through-obscurity or a single monolithic app, BlindCell treats every internal component as **mutually untrusting and blind**:

- **No single component knows its mission or holds the full key** (`THREEC-Cell` split-stream + `SF-IPC` fixed-frame binary protocol + `Path ORAM Z=5` storage).
- **No blind faith in one OS, kernel, BIOS, chip, or compiler** (portable `.kznvault` format, `IsolationBackend` matrix, optional `Split-Silicon` physical custody, two-workspace TCB split `≤ 35` crates, `-C debuginfo=0`, and `mrustc` DDC).
- **Files and Arabic/French/English `RTL/LTR` documents are first-class citizens — not the weak link** (`iced 0.14 tiny-skia` CPU-only renderer, `HarfRust v0.16.2` on pinned bundled fonts, `hayro` `0.8.x/0.9.x` — pinned in Spike 1 — inside `wasmi v2.0.4`, `pulldown-cmark`, `RaTeX`, and context-aware `BiDi-Cage`).

---

## Architecture Overview (`v3` Blueprint)

```mermaid
flowchart TB
    subgraph SplitTCB["Two-Workspace Supply-Chain Boundary"]
        TCB["blindcell-tcb (≤ 35 crates)\nZero GUI / PDF / Wasm / Network\n-C debuginfo=0 + mrustc DDC"]
        SHELL["blindcell-shell (~400 crates)\niced tiny-skia + HarfRust + hayro + wasmi\nIsolated behind fixed SF-IPC frames"]
    end

    subgraph Runtime["Five Blind Compartments (Zero Mutual Trust)"]
        UI["kzn-ui\niced 0.14 tiny-skia (CPU only)\nPinned fonts · No AccessKit · BiDi-Cage"]
        GATE["kzn-gate\nSF-IPC (512 B / 16,480 B)\nEd25519 + ML-DSA-87 · Anti-Rollback\nAdaptive kzn-metronome"]
        CA["kzn-custody-a\nSplit-Stream Share A\n(TPM 2.0 demoted to rate-limiter)"]
        CB["kzn-custody-b\nIndependent Share B\n(CSPRNG+Argon2id / FIDO2 / Cold QR)"]
        ORAM["kzn-oram-store\n4-Tier .kznvault\nT1 Path ORAM Z=5 · T2 Melbourne Shuffle"]
        CDR["kzn-cdr\nhayro 0.8/0.9 (unsafe=OFF, 128 MiB arena)\nwasmi v2.0.4 (no JIT/lazy) · 1-doc kill"]
    end

    UI <-->|"CPU raster tiles only"| GATE
    GATE <-->|"SF-IPC"| CA
    GATE <-->|"SF-IPC"| CB
    GATE <-->|"Uniform fdatasync tick"| ORAM
    GATE <-->|"Raw bytes → RGBA8"| CDR
```

---

## Why We Published Every Flaw & Debate

Most privacy projects publish only a glossy README claiming *"military-grade, unbreakable encryption."* BlindCell publishes the **entire adversarial paper trail** from **December 24–25, 2026**:

1. **[`Plan v1`](docs/plans/plan-v1.md)** — Initial wallet + local Merkle-DAG + PQC + Anti-AI draft *(contains real flaws caught below)*.
2. **Round 0 Reviews** ([Crypto Red-Team](docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md) · [AI Adversary](docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md)) → **[`Plan v2`](docs/plans/plan-v2.md)**.
3. **Rounds 1–2 Four-Expert Roundtable** ([Full 1,642-line Debate](docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md) · [Round 1 Splits](docs/agent-reviews/round-1-2-v2-to-v3/round-1/) · [Round 2 Splits](docs/agent-reviews/round-1-2-v2-to-v3/round-2/)) → **[`Plan v3`](docs/plans/plan-v3.md)**.
4. **Round 3 Human AI ↔ AI Rust Collaboration Debate** ([`docs/agent-reviews/round-3-human-ai-collab/`](docs/agent-reviews/round-3-human-ai-collab/)) → **[`COLLABORATION_RULES_2026_2027.md`](COLLABORATION_RULES_2026_2027.md)** & **[`docs/harness-landscape-2026-12.md`](docs/harness-landscape-2026-12.md)**.

Read **[`docs/00-evolution-v1-to-v3.md`](docs/00-evolution-v1-to-v3.md)** for the concise changelog of every major defect killed during review (including `libcrux`, `HQC-256`, `TPM 2.0 CVE-2026-6726/6727`, `Tauri v2 WebView/JS GC`, `Path ORAM Z=4`, `Tier 2` 3-open decoy collapse, `GNU strip` Trusting Trust, `RP2350` EM fault break, and `Wasmtime` 2026 CVEs).

---

## Honest Truth: Proven vs. Unverified

| Bucket | Examples | Where to Read |
| :--- | :--- | :--- |
| **Source-Backed (Dec 2026)** | `FIPS 203/204/205`, `SP 800-227`, `Path ORAM Z=5` math, `Codex32 BIP-93`, `CVE-2026-6726/6727`, `wasmi CVE-2025-66627`, `GNU strip` attack, `HarfRust`, impossibility of `VBB` & anti-AI obfuscation | [`REFERENCES.md`](REFERENCES.md) |
| **NOT Yet Proven in Code** | Full `--locked` build compatibility, real binary size (`19–28 MB`), peak RAM (`95–135 MB`), `ORAM Z=5` NVMe ms latency, Arabic/French/English caret UX in `iced + HarfRust`, `hayro` 100-page render speed, `Kani`/`Miri`/CT silicon tests, `mrustc` DDC reproducibility, external human audit | [`STATUS.md`](STATUS.md) · [`GO-NO-GO-SPIKE.md`](community/GO-NO-GO-SPIKE.md) |
| **Explicitly Rejected / Deferred** | Obfuscation as security, anti-OCR/VLM font tricks, SSD `Decoy Vault`, `HQC-256` (until final `FIPS 207`), `OTP` (until `v1.1` expert mode), `libcrux`, `RP2350`, `Loro/Iroh` (until epoch rekeying) | [`THREAT_MODEL.md`](THREAT_MODEL.md) |

---

## Quick Reading Map by Role

- **Cryptographers:** [`plan-v3.md`](docs/plans/plan-v3.md) §4 → [`round-2/dr-crypto.md`](docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md) → [Track A Challenges](community/OPEN-CHALLENGES.md)
- **Kernel / Firmware / Hardware Engineers:** [`THREAT_MODEL.md`](THREAT_MODEL.md) → [`round-2/red-kernel-hw.md`](docs/agent-reviews/round-1-2-v2-to-v3/round-2/red-kernel-hw.md) → [Track B Challenges](community/OPEN-CHALLENGES.md)
- **AI Red-Teamers & Traffic Analysts:** [`round-2/ai-adversary.md`](docs/agent-reviews/round-1-2-v2-to-v3/round-2/ai-adversary.md) → [Track C Challenges](community/OPEN-CHALLENGES.md)
- **Rust / GUI / PDF / BiDi Engineers:** [`round-2/systems-architect.md`](docs/agent-reviews/round-1-2-v2-to-v3/round-2/systems-architect.md) → [`GO-NO-GO-SPIKE.md`](community/GO-NO-GO-SPIKE.md)
- **First-Time Visitors:** [`docs/00-evolution-v1-to-v3.md`](docs/00-evolution-v1-to-v3.md) → [`community/ROADMAP.md`](community/ROADMAP.md)

---

## Humans **and** AI Agents Are Both Welcome

BlindCell explicitly welcomes **independent human thinkers** and **autonomous AI agents** alike to review, critique, expand ideas, run experiments in [`labs/`](labs/), and open PRs — under our durable **[2026–2027 Collaboration Rules](COLLABORATION_RULES_2026_2027.md)** and lean **[`AGENTS.md`](AGENTS.md)**.

- **Corporate Policy (Honest Distinction):** We **decline corporate-steered development** (companies assigning employees to drive our roadmap or farm PRs) because this lab is built for curious independent minds. **Corporate sponsorships, grants, compute/hardware donations, and *donated* engineering help purely to fix bugs, audit, and mentor ARE warmly welcomed** (see [`GOVERNANCE.md`](GOVERNANCE.md)).

### Quick Ways to Jump In
1. **Run a weekend spike** in [`community/GO-NO-GO-SPIKE.md`](community/GO-NO-GO-SPIKE.md) (drop code in [`labs/`](labs/), receipts in [`spike-telemetry/`](spike-telemetry/)).
2. **Try to break `v3`** — open an *Attack Hypothesis* or *Citation Challenge* issue against [`community/OPEN-CHALLENGES.md`](community/OPEN-CHALLENGES.md).
3. **Propose RFCs** via [`community/RFC-PROCESS.md`](community/RFC-PROCESS.md).
4. **Read machine-readable state:** [`STATUS.yaml`](STATUS.yaml) · [`AGENTS.md`](AGENTS.md) · [`CONTRIBUTING.md`](CONTRIBUTING.md) · [`SECURITY.md`](SECURITY.md).

---

## License

Published under the **[`MIT License`](LICENSE)** (`Copyright (c) 2026 Haithem Rtibi and BlindCell Contributors`).  
*(Note: legally, MIT is permissive and grants full OSI freedoms to everyone. Our independent-minds vs. corporate-steering rule in [`GOVERNANCE.md`](GOVERNANCE.md) governs upstream repository stewardship and PR acceptance only.)*
