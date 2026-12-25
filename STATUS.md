# Verification & Readiness Status (`STATUS.md`)

**Last Updated:** December 25, 2026  
**Repository Phase:** **Phase 0 — Pre-Code Research Sandbox** (MIT Licensed · Machine-readable twin: [`STATUS.yaml`](STATUS.yaml))

> [!IMPORTANT]
> **Read this before citing any BlindCell claim.**  
> BlindCell is currently a **design specification** produced through primary-source research and multi-agent adversarial review ([`METHODOLOGY.md`](docs/agent-reviews/METHODOLOGY.md)). **Nothing in `v3` has been compiled, benchmarked, fuzzed, formally verified, or independently audited by humans yet.**

---

## 1. Source-Backed Claims (Published Standards, CVEs & Research)

These statements are anchored to external documents verified as of **December 24–25, 2026** (see [`REFERENCES.md`](REFERENCES.md) for every URL):

| Area | Status | Summary |
| :--- | :--- | :--- |
| NIST PQC standards (`FIPS 203/204/205`) & `SP 800-227` combiner guidance | **SOURCE-BACKED** | Finalized specs; Dec 3, 2026 NIST statement reaffirms confidence while urging faster migration. |
| Chrome March 15, 2027 P-256 distrust scope | **SOURCE-BACKED** | Targets **ECDSA P-256 CA keys** in TLS certificate chains specifically. |
| Pre-standard `HQC-256` & side-channel breaks | **SOURCE-BACKED** | No FIPS 207 draft as of Dec 2026; `ePrint 2026/1462` demonstrates key recovery on masked sampling. |
| `libcrux` 2025–2026 verification gaps & `RustCrypto` / `LLVM` timing CVEs | **SOURCE-BACKED** | `GHSA-2cgv-28vr-rv6j`, Apr 2026 `hax` semantic gaps, `CVE-2026-22705`, `RUSTSEC-2026-0385`, `RUSTSEC-2026-0426`. |
| `TPM 2.0` flaws (`CVE-2026-6726/6727`, `AMD-SB-7079`) | **SOURCE-BACKED** | Compromises sole-root secrecy/EK salt assumptions; TPM demoted to rate-limiter. |
| Impossibility of `VBB` obfuscation & failure of anti-AI obfuscation (`BLA`) | **SOURCE-BACKED** | `Barak et al. 2001`; `SentinelLABS` Nov 2026 broke `BLA` in `< 5–7 min`. |
| Failure of anti-OCR/VLM text perturbations | **SOURCE-BACKED** | `LightShed` (`USENIX Security '25`, 99.98% detection/removal) & EMNLP 2026 VLM findings. |
| `Path ORAM Z=5` closed-form parameters & `Tier 2` 2× decoy collapse | **SOURCE-BACKED (MATH)** | Exact tree geometry (`N=1,024, L=10, Z=5 → 159.92 MiB, 1,760 KiB R+W`); `2×` random decoys collapse in `~3` repeated opens. |
| OS capture limits (`macOS 15+`, `Wayland/X11`, `Recall`, `Android 17`) | **SOURCE-BACKED** | `NSWindowSharingType::None` deprecated/ignored; `Android 17` deprecates `setContentCaptureEnabled(false)`. |
| `Tauri v2` 2026 CVEs, JS GC limits & `Wasmtime` 2026 escapes | **SOURCE-BACKED** | `CVE-2026-42184`, `95626`, `95627`; `tauri#10852`; `Wasmtime` `CVE-2026-34971`/`147386`. |
| `wasmi CVE-2025-66627` & `wasmi#1880` lazy-compile warning | **SOURCE-BACKED** | Fixed in `wasmi ≥ 1.0.1` / `2.0.4`; lazy compilation must stay disabled. |
| `GNU strip` Trusting Trust attack (July 2026) | **SOURCE-BACKED** | `arXiv:2607.24888v1` (3,790/3,791 binaries infected in NixOS PoC). |
| `RP2350` EM fault break vs. `Precursor/Baochip + Xous` open RTL | **SOURCE-BACKED** | `WOOT '25`; `betrusted-io/xous-core`. |
| Arabic shaping failure in terminals / `egui` / `GPUI` vs. `HarfRust` | **SOURCE-BACKED** | `cosmic-text` switched to `HarfRust` Jan 2026; `egui#1016`. |

---

## 2. UNVERIFIED Hypotheses (NOT Confirmed Until Tested in Code!)

> [!WARNING]
> **Do NOT treat any number or compatibility claim below as proven.** Every item requires execution in [`community/GO-NO-GO-SPIKE.md`](community/GO-NO-GO-SPIKE.md) or later external audit.

| Hypothesis / Estimate | Target in `plan-v3.md` | Current Status | How We Will Prove / Disprove It |
| :--- | :--- | :--- | :--- |
| Full Rust dependency graph builds cleanly `--locked` | `aws-lc-rs` + `mlkem-native/mldsa-native` + `iced 0.14` + `HarfRust` + `hayro` (`0.8.x/0.9.x`, exact pin TBD) + `wasmi v2.0.4` | **UNVERIFIED** | Spike 1 (Build across Linux, Windows, macOS) |
| `blindcell-tcb` transitive crate count `≤ 35` | Gate `G1` | **UNVERIFIED** | Spike 1 (`cargo tree -p ...`) |
| Zero `accesskit` / `wgpu` / `comet` symbols in default binary | Gate `G5` | **UNVERIFIED** | Spike 1 (`nm` inspection) |
| Stripped binary size (`-C debuginfo=0`) | `19–28 MB` desktop / `15–24 MB` mobile | **UNVERIFIED** | Spike 1 measurement |
| Peak RAM at 4K + 10k notes + `32 MiB` PDF LRU | `95–135 MB` desktop / `55–95 MB` mobile | **UNVERIFIED** | Spike 4 profiling |
| Idle CPU with `Motion::None` & dirty-rect blitting | `< 1%` | **UNVERIFIED** | Spike 4 profiling |
| Cold unlock latency (`Argon2id 64 MiB, t=3, p=4`) | `450–650 ms` | **UNVERIFIED** | Spike 2 benchmark |
| `THREEC-Cell` Mode A/B exact QR sizes & fail-PRF timing uniformity | `4.59 KiB` / `6.24 KiB` (`1 KiB` note) | **UNVERIFIED** | Spike 2 + anytime-valid CT tests |
| `Path ORAM Z=5` NVMe read/write + `fdatasync` latency & flash wear | `< 3 ms` NVMe; `~1.08 TiB/yr` (`1 s` tick, 1 hr/day) | **UNVERIFIED** | Spike 3 benchmark across NVMe/SATA/USB |
| Crash consistency across `SIGKILL` / power-cut | `0` data loss via A/B stash + 2-phase commit | **UNVERIFIED** | Spike 3 fault-injection harness |
| Arabic/French/English `RTL/LTR` shaping, caret, selection & GFM tables | Smooth cursive joining + `LRI/PDI` isolates | **UNVERIFIED** | Spike 4 interactive visual test matrix |
| `hayro` (`0.8.x/0.9.x`, `unsafe=OFF`) inside `SECCOMP_SET_MODE_STRICT` `128 MiB` arena | `80–220 ms` first PDF page; zero hangs | **UNVERIFIED** | Spike 4 on 100-page + hostile PDFs |
| `mrustc` DDC reproducibility over `blindcell-tcb` | Identical outputs across `rustc` & `mrustc` | **UNVERIFIED** | Gate `G3` prototype after `v0.1` |
| Daily UX friction of `Split-Silicon`, `BiDi-Cage`, and `High-Silence` | Usable for thinkers/journalists | **UNVERIFIED** | Community dogfooding (`v0.1`–`v0.2`) |
| Real-silicon constant-time behavior (Zen 5 / Apple M-series DVFS) | No exploitable timing/branch leaks | **UNVERIFIED** | Gate `G6` + external audit |
| Formal soundness of `THREEC-Cell` & `HedgeGuard-CRF` compositions | Zero protocol/oracle breaks | **UNVERIFIED** | **Human cryptographer review + external audit** |

---

## 3. Explicitly Excluded or Deferred Items

- **`libcrux`** — **BANNED** pending resolution of 2025–2026 verification/semantic-gap bugs.
- **`HQC-256`** — **DEFERRED** until final `FIPS 207` and audited constant-time implementations.
- **`One-Time Pad (OTP)` mode** — **DEFERRED** to `v1.1` expert air-gap mode (with `Wegman-Carter` GF(2^256) MAC + `Burn-Before-Emit`).
- **`Decoy Vault` on SSD/Flash** — **REMOVED** (FTL wear-leveling, TRIM, and snapshot diffing break plausible deniability).
- **`Anti-OCR / Anti-VLM` visual noise** — **REJECTED** (broken against modern VLMs and `LightShed`).
- **`Tauri v2 WebView` & `egui/wgpu` & `comet` & `AccessKit` default** — **REJECTED** for Fortress/Cold/MVP rendering.
- **`RP2350` Cold Hardware** — **REJECTED** (broken in `WOOT '25` EM fault injection).
- **`SQLCipher 5 beta`, `FTS5`, `BLAKE3` blind indexes, `Loro 1.0`/`Iroh 1.0` (raw)** — **REMOVED/DEFERRED** (`Loro`/`Iroh` deferred to `v0.2` behind epoch rekeying + constant-rate chaff).
- **Corrected Advisory Mapping (`GHSA-78pv-qq8x-94px` = `CVE-2026-41990` = `ANT-2026-GSPVGEYA`)** — An earlier draft mistakenly treated `CVE-2026-41990` as an unverified alias and mischaracterized it as a KEM-combiner bug. Verified against [Anthropic CVD `ANT-2026-GSPVGEYA`](https://red.anthropic.com/2026/cvd/findings/ANT-2026-GSPVGEYA): it is a **stack buffer overflow in `gpg/libgcrypt` (`cipher/dilithium.c:189`)** when copying an ML-DSA context string `> 255` bytes into `uint8_t pre[257]`. Meanwhile, `CVE-2026-5479` and unverified `Dark Skippy` references remain excluded pending direct primary-source confirmation.
