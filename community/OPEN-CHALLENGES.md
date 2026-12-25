# Open Challenges — "Try to Break BlindCell `v3`"

We want BlindCell broken **on paper and in spikes**, not after real users trust it. Pick any track below and open an [`Attack Hypothesis`](../.github/ISSUE_TEMPLATE/02-attack-hypothesis.yml) issue!

---

## Track A — Cryptanalysis & Protocol Review
- Attack **`THREEC-Cell` Mode A (`2-of-2` parallel `AES-256-CTR ⊕ SHAKE256`)** or **Mode B (`2-of-3` `Shamir-GF(2^256)`)** — look for malleability, cross-cell splicing, key-commitment weaknesses, or failure-PRF distinguishing attacks.
- Attack the **`NIST SP 800-227` hybrid combiner** transcript binding (`X25519 + ML-KEM-1024`, `ctx = b"KZN3-V1"`).
- Audit the **`Two-Phase Anti-Rollback`** protocol (`PREPARE → Tier 1 Atomic NV → Tier 0 A/B Flip`) for crash windows, replay, or split-view equivocation.
- Challenge **`HedgeGuard-CRF`** commit-then-open coin tossing and deterministic `ML-KEM.Encaps_internal` dual-vendor verification.
- Evaluate **`Codex32` (`BIP-93`) + salted `SHA3-256` commitments** for share-cheating or UX-induced entropy loss.

## Track B — Side-Channels, Kernel, BIOS & Hardware Red-Team
- Measure real-silicon timing/DVFS/cache/power deltas across `aws-lc-rs`, `mlkem-native`, and `mldsa-native` on **AMD Zen 5, Intel Core Ultra, Apple M-series, and ARM Android**.
- Try bypassing **`SF-IPC` (`512 B` / `16,480 B`)** framing, `Landlock` + `seccomp-bpf`, `SECCOMP_SET_MODE_STRICT`, OpenBSD `pledge`/`unveil`, or Android 17 `isolatedProcess` + `ASharedMemory`.
- Design an attack against the **`Split-Silicon` QR bridge** (malicious `BC-UR` stream, covert timing channels, firmware/camera tampering).
- Audit **`Precursor` / `Baochip` + `Xous`** feasibility as a Tier-2 Cold Glass viewer (cost, battery, Arabic font rendering, QR camera throughput).

## Track C — AI Adversary, Traffic ML & Supply-Chain Red-Team
- Train a classifier against **`kzn-metronome`** (`High-Silence` `1 s` / `5 s` / `500 ms` profiles) to distinguish real reads, writes, edits, and chaff ticks.
- Attack **`Tier 2` `BulkMediaPool` (`256 KiB` chunks + `Melbourne Shuffle`)** across `R` opens — find the sharpest safe `R` threshold and re-key schedule.
- Bypass **`BiDi-Cage`** using new Unicode smuggling, variation-selector, homoglyph, combining-mark, or visual low-contrast prompt-injection vectors.
- Red-team **CI Gates `G1–G6`**: try sneaking a covert dependency, `build.rs` exfil, `LLVM` timing regression, `GNU strip` hook, or `.cursorrules`/`AGENTS.md` prompt backdoor past the gate design.

## Track D — Parser, PDF, Markdown, Table & Zip-Bomb Fuzzing
- Build a shared hostile fixture corpus (`PDF` Shadow Attacks, malformed fonts, transparency/blend omissions, non-recursive `Fifield` zip bombs, `XXE`, `CSV` formula payloads, `RaTeX` CPU bombs, `pulldown-cmark` pathological nesting).
- Hunt for memory-exhaustion, infinite-loop, or silent-drop bugs in **`hayro (0.8.x/0.9.x, pinned in Spike 1)`** (`unsafe=OFF`) and **`wasmi v2.0.4`** (no JIT, lazy compilation off).
- Verify whether `krilla` PDF/A-2 export preserves zero hidden layers, metadata, or active content.

## Track E — Arabic/BiDi UX, Accessibility & Mobile Feasibility
- Stress-test real-world **Tunisian/MSA Arabic + Persian `ZWNJ` + French + English + code + GFM tables** in `iced 0.14 tiny-skia` + `HarfRust`.
- Design an honest, safe **opt-in `--features a11y`** mode for blind/low-vision thinkers without silently exposing notes to OS computer-use AI agents.
- Test **`iOS` single-process `wasmi v2.0.4` Jetsam ceilings** and **`Android 17` background kills / `ASharedMemory`** limits.
- Evaluate daily ergonomics of **`Split-Silicon`**, **CSPRNG passphrases**, and **`Codex32`** paper backups with real non-cryptographer users.

---

## What Makes a High-Signal Attack Issue
1. Exact component & section of [`plan-v3.md`](../docs/plans/plan-v3.md) targeted.
2. Concrete threat model / attacker capability required (be honest if Ring-0 is assumed!).
3. Reproducible steps, proof-of-concept math, or benchmark script.
4. Primary source(s) (RFC/CVE/paper/code link).
5. Proposed mitigation or honest "accept & document" trade-off.
