# Multi-Agent Adversarial Review Methodology

This document records **how** BlindCell's architecture evolved across three design versions (`v1 → v2 → v3`) using structured, multi-round adversarial AI review — **and candidly states what this methodology cannot prove**.

---

## Process Overview

All reviews ran between **December 24 and December 25, 2026** under the project's original working codename **`Khazen`** (renamed to **`BlindCell`** prior to public publication).

| Stage | Input | Agents / Roles | Format & Rules | Output |
| :--- | :--- | :--- | :--- | :--- |
| **Draft `v1`** | User vision + Dec 2026 web research | Lead architect | Wallet + local Merkle-DAG + PQC + Anti-AI notes blueprint | [`plan-v1.md`](../plans/plan-v1.md) |
| **Round 0 (`v1 → v2`)** | `plan-v1.md` + *"code doesn't know its mission"* requirement | 2 specialists: **Cryptography Red-Team** & **AI Adversarial Security** | Independent brutal critique; source-backed claims | [`crypto-redteam.md`](round-0-v1-to-v2/crypto-redteam.md), [`ai-adversary.md`](round-0-v1-to-v2/ai-adversary.md) → [`plan-v2.md`](../plans/plan-v2.md) |
| **Round 1 (`v2 → v3`)** | `plan-v2.md` + *"OS/kernel/BIOS/HW-agnostic + PDF/Markdown/RTL/Tables/XSS"* | 4 veterans: **Dr. Crypto**, **Red Kernel & HW**, **AI Adversary**, **Systems Architect** | Independent deep critique, novel MVP inventions, **zero unsourced claims**, 2 cross-exam questions per peer | [`round-1/*.md`](round-1-2-v2-to-v3/round-1/) |
| **Round 2 (`v2 → v3`)** | All 4 Round 1 reports | Same 4 veterans | Direct cross-examination answers, peer counter-attacks, byte-level/latency reconciliation, consensus sign-off | [`round-2/*.md`](round-1-2-v2-to-v3/round-2/), [`full-roundtable-debate.md`](round-1-2-v2-to-v3/full-roundtable-debate.md) → [`plan-v3.md`](../plans/plan-v3.md) |
| **Round 3 (2026–2027 Collab)** | Updated open-lab identity + live Dec 25 harness/model search | **Human AI Engineer** & **AI Rust Engineer** | Two-round debate balancing speed, Sensors, curiosity, and anti-slop rules | [`round-3-human-ai-collab/`](round-3-human-ai-collab/) → [`COLLABORATION_RULES_2026_2027.md`](../../COLLABORATION_RULES_2026_2027.md) |

---

## Core Rules Enforced During Review

1. **Zero Unsourced Claims:** Every CVE, algorithm size, impossibility theorem, benchmark, and standard had to carry a canonical URL retrieved during the December 2026 session.
2. **Self-Correction Over Sunk Cost:** Peers were explicitly instructed to kill flawed ideas even if introduced in a previous round (for example, Round 1–2 killed `libcrux`, `Path ORAM Z=4`, `RP2350`, `egui/wgpu`, `Wasmtime`, and naive `2×` Tier 2 decoys introduced or endorsed in `v2` / Round 0).
3. **Citation Hygiene Checks (and One Caught Error!):** During Round 2, unverified aliases (`CVE-2026-41990`, `CVE-2026-5479`) were excluded. A subsequent **blind external review (Dec 25, 2026)** caught that **`GHSA-78pv-qq8x-94px` IS `CVE-2026-41990` (`ANT-2026-GSPVGEYA`)** in `gpg/libgcrypt` (`ML-DSA` context string stack overflow, NOT a KEM-combiner bug) — proving firsthand why external review + executable Sensors beat AI-only consensus!
4. **Honest Impossibility Boundaries:** Reviewers rejected marketing myths (*anti-AI obfuscation*, *anti-OCR/VLM font perturbations*, *single-host kernel/BIOS immunity*, *SSD plausible deniability*).

---

## Honest Limits of AI-Generated Red-Teaming

> [!WARNING]
> **AI-agent roundtable reviews are a design-stress-test accelerator — NOT a substitute for human review, executable code, or formal cryptographic audits.**

Specifically, LLMs operating in research loops can still:
- Misread or over-generalize a primary paper, patch scope, or CVE status.
- Produce plausible-sounding byte/latency estimates that diverge from real compilers, filesystems, or silicon.
- Share correlated blind spots because they derive from the same underlying model family.
- Fail to verify live runtime interactions (`Cargo.toml` feature unification, C FFI UB, real Arabic shaping glitches, actual DVFS timing).

That is why BlindCell pairs this archive with:
1. [`STATUS.md`](../../STATUS.md) — separating **source-backed claims** from **unverified hypotheses**.
2. [`community/GO-NO-GO-SPIKE.md`](../../community/GO-NO-GO-SPIKE.md) — executable weekend experiments.
3. [`community/OPEN-CHALLENGES.md`](../../community/OPEN-CHALLENGES.md) — open invitation for **human** cryptographers, kernel engineers, and red-teamers to break `v3` before `v1.0`.
