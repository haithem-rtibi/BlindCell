# BlindCell — Final Architectural Implementation Plan (`v3`)
## "OS-Agnostic Blind-Cell Vault"

*(Original working codename: `Khazen`. Workspace names were unified to `blindcell-tcb` / `blindcell-shell` / `blindcell:content@0.1.0` on Dec 25, 2026; short crate/file prefixes `kzn-` and `.kznvault` remain as internal identifiers.)*

> [!WARNING]
> **PRE-CODE BLUEPRINT / UNVERIFIED.** No production implementation, benchmark suite, formal proof, or third-party audit exists yet. All performance figures, binary sizes, memory budgets, latencies, and write-amplification values in this document are **design targets and analytical estimates pending empirical validation**. See [`STATUS.md`](../../STATUS.md) for current project status, [`GO-NO-GO-SPIKE.md`](../../community/GO-NO-GO-SPIKE.md) for the falsification spike required before Week 1 production code, and [`full-roundtable-debate.md`](../agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md) for the complete review record behind these decisions.

> **Document Status:** Outcome of two full rounds of adversarial debate, stress-testing, and cross-examination among **4 senior experts** on **December 24, 2026** (full transcript: [`full-roundtable-debate.md`](../agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md) — `1,642` lines).  
> **Strict Rule:** **No claim, number, algorithm, or library enters this plan without a documented source.** *(All architectural numbers remain design targets/estimates until verified in the Go/No-Go Spike.)*

---

## 1. Unified Vision: How We Meet Every Requirement With Scientific Honesty and Zero Illusions

1. **"The code does not know its mission, and no component trusts another — even when open source":**  
   Instead of software obfuscation that is easily defeated by LLM-assisted reverse-engineering agents ([SentinelLABS BLA](https://www.sentinelone.com/labs/blinding-llm-agents-open-source-tool-aims-to-defeat-ai-assisted-reverse-engineering/) · [Barak et al. VBB](https://www.boazbarak.org/Papers/obfuscate.pdf)), **BlindCell `v3`** is partitioned into isolated cells that exchange fixed-size, semantically opaque binary frames (**`SF-IPC`**). **No** single component ever holds the full key, the file type, or the access pattern (`Path ORAM Z=5` + `THREEC-Cell` without reassembling the key inside a single party).
2. **"Independence from any single OS, kernel, `BIOS`, or hardware vendor":**  
   We state a mathematical and engineering reality upfront: **no single device that renders plaintext to a user can survive a compromised kernel (`Ring-0`), `BIOS/SMM`, `ME/PSP`, or CPU at display time.** Accordingly, independence is achieved across **3 progressive layers**:
   - **A single portable container format (`.kznvault`)** that does not depend on the Windows Registry, hidden OS keychains, or `SQLCipher`, and operates byte-for-byte identically across `Linux / Windows / macOS / BSD / Android / iOS / Live USB`.
   - **Distributed key custody and attestation (`Split-Silicon` + `HedgeGuard-CRF`)**: splitting trust across two distinct platforms and CPUs in fortress mode so that compromising a single OS, `TPM`, or silicon vendor is insufficient to open secrets.
   - **Reproducible builds (`DDC` + `Two-Workspace TCB`)** so that a single compromised compiler (`rustc` or `GNU strip`, per the July 2026 attack) cannot poison the cryptographic core.
3. **"Lightweight, stable, and extensible (`PDF`, `Markdown`, `Arabic RTL/LTR`, `Tables`, `Attachments`) without files or `XSS` becoming attack vectors":**  
   A fully native **CPU-only `Rust` renderer (`iced 0.14` + `tiny-skia`)** — zero `WebView`, zero `DOM`, zero `JS GC`, zero `AccessKit` by default, and zero glyph/font storage in GPU `VRAM` — backed by the **`HarfRust`** Arabic shaping engine and pinned bundled fonts, plus a strict content-disarm-and-reconstruction pipeline (**`KZN-DIODE-CDR`**) that parses `PDF` via **`hayro (0.8.x/0.9.x, pinned in Spike 1)`** inside a **`wasmi v2.0.4`** sandbox without `JIT` or inside an isolated `fork-and-kill` process.

---

## 2. Core Changes From `v2` → `v3` (Every Correction Sourced)

| `v2` Decision | Issue Exposed by the Four-Expert Roundtable | Final `v3` Decision | Source |
| :--- | :--- | :--- | :--- |
| **`libcrux` as a trusted frontend** | Researchers uncovered 11–16 defects in `libcrux` (2025–2026), including silent `SHA-3` corruption on `AArch64` and `hax` semantic-gap vulnerabilities (April 2026). | **Ban `libcrux` for now**; use **`aws-lc-rs`** (listed under `CMVP #5298/#5314` for `ML-KEM` only) + **`mlkem-native v2.1.0` / `mldsa-native v2.0.0`**, and isolate **`OpenSSL 3.5.6+`** in a separate audit/differential-testing process fed public inputs only. | [Symbolic Software `hax`](https://symbolic.software/blog/2026-04-07-cryspen-hax/) · [mlkem-native](https://github.com/pq-code-package/mlkem-native/releases) · [mldsa-native](https://github.com/pq-code-package/mldsa-native/releases) · [OpenSSL 3.5](https://openssl-library.org/post/2026-04-07-release-announcement/) · [CVE-2026-42770](https://nvd.nist.gov/vuln/detail/CVE-2026-42770) |
| **`TPM 2.0` parameter encryption** | **`CVE-2026-6726/6727`** leak `EK` session salts (`TCG` describes the patch as only a partial mitigation!), alongside **`AMD-SB-7079`** (`RPMC`). | **Strip `TPM 2.0` of any sole secret-trust role**; demote it to a local accelerator or rate limiter only (`Slot 1+`). | [AMD-SB-7064](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7064.html) · [AMD-SB-7079](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7079.html) · [Lenovo PS500906](https://support.lenovo.com/us/en/product_security/ps500906) |
| **`Path ORAM` with `Z=4` + `640 KiB` + `16 KiB` chunking for `PDF`** | `Z=4` lacks a closed-form proof (the proof holds for **`Z=5`**)! Correct sizing for `N=1,024` (`11` levels) is **`159.92 MiB`** and **`1,760 KiB` (`R+W`)**, while storing a `500 MB PDF` in `16 KiB` blocks amplifies reads to **`2.76 GiB` per single `PDF`**! | **4 distinct `.kznvault` tiers (`T0–T3`)**: `T1` uses mathematically proven **`Z=5`** (`R=179` stash = `2.80 MiB` at `2^-128`); `T2` stores `PDF`s in **`256 KiB`** chunks with `Melbourne Shuffle` rotation and key re-encryption. | [Path ORAM JACM](https://people.csail.mit.edu/devadas/pubs/PathORAMJACM.pdf) · [Path ORAM arXiv](https://arxiv.org/html/1202.5150v3) |
| **`2×` random chaff in `Tier 2`** | `Dr. Crypto` and `AI Adversary` proved mathematically that the disguise collapses in **just 3 opens** (leaving `~0.82` decoy cover after 2 opens and `0.017` after 3 opens!). | For ultra-sensitive `PDF`s (`≤16 MiB`): option to pin inside **`T1 ORAM`**. For large files in `T2`: **`Melbourne Shuffle` permutation + `K_pool_epoch` rotation** on lock or every `R` opens, explicitly documenting the intra-session exposure limit. | [Ohrimenko / Melbourne Shuffle](https://arxiv.org/html/1202.5150v3) · [BULKOR S&P '24](https://people.iiis.tsinghua.edu.cn/~gaomy/pubs/bulkor.s&p24.pdf) |
| **Claiming `X-Wing` = `ML-KEM-1024` and `RFC 9935` as combiner** | **`RFC 9935`** defines `X.509` identifiers (the `TLS 1.3` hybrid is `RFC 10024`), and **`X-Wing`** combines `ML-KEM-768`, not `1024`. Separately, unchecked `ML-DSA` context strings `> 255 B` caused **`GHSA-78pv-qq8x-94px` / `CVE-2026-41990`** (`ANT-2026-GSPVGEYA`), a stack buffer overflow in `gpg/libgcrypt` (`cipher/dilithium.c:189`). | Official combiner per **`NIST SP 800-227`** combining **`X25519 + ML-KEM-1024`** with length-prefixed binding over `(ek, ct, ss, suite)` — AND separately cap/fix **`ML-DSA` `ctx = b"KZN3-V1"` (`<= 255 B`)** per `FIPS 204`! | [NIST SP 800-227](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-227.pdf) · [FIPS 203](https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.203.pdf) · [FIPS 204](https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.204.pdf) · [ANT-2026-GSPVGEYA](https://red.anthropic.com/2026/cvd/findings/ANT-2026-GSPVGEYA) |
| **`CMT-4` via separate tag + `ok_1/ok_2`** | Appending a tag alongside non-committing encryption is not `CMT-4` (it requires `CTX`/`HtE`/`EtM` with a collision-resistant hash!), and returning `ok_1/ok_2` creates a **partitioning oracle**! | Adopt **`THREEC-Cell`** built with **`CTX` `CMT-4` + `HMAC-SHA3-256`** + **failure blinding via `P_i' = PRF(rnd_i)`** (identical shape and timing on failure and success!). | [Bellare & Hoang (2022)](https://dblp.uni-trier.de/rec/journals/iacr/BellareH22.html) · [USENIX Sec '21 Len et al.](https://www.usenix.org/system/files/sec21-len.pdf) |
| **Custom `Shamir GF(256)` recovery** | Bare `Shamir` without verification enables cheating (`Tompa-Woll 1988`), and `Feldman VSS` is quantum-broken. | **`Codex32` (`BIP-93`)** with salted hash commitments (`SHA3-256`). | [BIP-93 Codex32](https://bitcoin.org/bip/93/) |
| **6 `OS` processes + `ratatui` TUI + `egui/wgpu` + `Wasmtime`** | `iOS` prohibits spawning child processes; `Android 17` restricts processes and caps `Binder` at **`1 MiB`**; `ratatui`, `egui`, and `GPUI` fail at `Arabic RTL/LTR` shaping; `wgpu` leaks plaintext into `VRAM` (`GPUHammer`/`LeftoverLocals`); and `Wasmtime` suffered 5 vulnerabilities in 2026 (`CVE-2026-147386`). | **`IsolationBackend`** (5 processes on desktop, `isolatedProcess + ASharedMemory` on Android, `wasmi v2.0.4` fault domain on `iOS`) + **`iced 0.14` (`tiny-skia` CPU-only; ban `iced_wgpu`, `comet`, and `AccessKit`)** + **`HarfRust`** + **`wasmi v2.0.4`** (audited twice, no `JIT`, disable `lazy compilation`, and fix `CVE-2025-66627`). | [iced](https://github.com/iced-rs/iced) · [HarfRust](https://github.com/harfbuzz/harfrust/blob/main/README.md) · [cosmic-text](https://github.com/pop-os/cosmic-text/releases) · [wasmi CVE-2025-66627](https://www.ox.security/ox-radar/cve/CVE-2025-66627/) · [wasmi#1880](https://github.com/wasmi-labs/wasmi/issues/1880) · [denise-winit](https://lib.rs/crates/denise-winit) |
| **`_exit(0)` alone + `500 ms` + `GNU strip` + `RP2350`** | `_exit(0)` does not zero physical `DRAM`; `500 ms` writes `2.15–21.5 TiB/yr` to flash drives; `GNU strip` was proven vulnerable to a `Trusting Trust` attack (July 2026); and `RP2350` was broken via `EM glitch` (`WOOT '25`). | **Full memory zeroization → `munlock` → `_exit(0)`**; **adaptive `kzn-metronome`** (`1 s` desktop / `5 s` mobile); **`-C debuginfo=0`** instead of `strip`; and **`Precursor/Baochip + Xous`** as the cold hardware device replacing `RP2350`! | [GNU strip Trusting Trust (2026)](https://arxiv.org/html/2607.24888v1) · [RP2350 WOOT '25](https://www.usenix.org/system/files/woot25-muench.pdf) · [Xous / Precursor](https://github.com/betrusted-io/xous-core) · [mlock(2)](https://man7.org/linux/man-pages/man2/mlock.2.html) |

*(Verification note, updated Dec 25, 2026: independent review confirmed that **`GHSA-78pv-qq8x-94px` IS `CVE-2026-41990` (`ANT-2026-GSPVGEYA`)** — a stack buffer overflow in `gpg/libgcrypt` `ML-DSA` signing (`cipher/dilithium.c:189`, `ctxlen > 255`). `CVE-2026-5479` remains excluded pending direct verification. The March 2027 `Google Chrome` restriction applies specifically to `ECDSA P-256 CA` keys in `TLS` chains.)*

---

## 3. Final `v3` Architecture: **Two-Workspace `TCB` Split + 5 Blind Cells (`SF-IPC`)**

```mermaid
flowchart TB
    subgraph SplitTCB["Workspace Split (Supply-Chain Gate Against Slopsquatting and Trusting Trust)"]
        direction LR
        TCB["blindcell-tcb (<= 35 crates only)\nZero GUI / PDF / Wasm / Network\nIsolated build + -C debuginfo=0 + mrustc DDC"]
        SHELL["blindcell-shell (~400 crates)\niced tiny-skia + HarfRust + hayro + wasmi\nCommunicates exclusively via fixed SF-IPC frames"]
    end

    subgraph Runtime["Isolated Runtime Flow (Eliminating the VIEW Bottleneck)"]
        UI["kzn-ui\niced 0.14 tiny-skia CPU-only\nPinned bundled fonts only + zero AccessKit\n(BiDi-Cage + Anti-IME)"]
        GATE["kzn-gate\nSF-IPC Gate (512B / 16,480B)\nEd25519 + ML-DSA-87 verification\nTwo-Phase Anti-Rollback commit\nand adaptive kzn-metronome"]
        CA["kzn-custody-a\nFirst Split-Stream share\n(or local lock + de-trusted TPM)"]
        CB["kzn-custody-b\nIndependent second share:\nCSPRNG+Argon2id / FIDO2 PRF\nor external QR device (Split-Silicon)"]
        ORAM["kzn-oram-store\nPath ORAM Z=5 (N=1,024 / 159.92 MiB)\n+ Fixed A/B stash (R=179 / 2.80 MiB)\n+ T2 pool permuted via Melbourne Shuffle"]
        CDR["kzn-cdr (File Sanitization Sandbox)\nhayro (0.8.x/0.9.x, pinned in Spike 1) (unsafe=OFF / fixed 128 MiB)\n+ wasmi v2.0.4 (no JIT/lazy)\nTerminates itself after every document"]
    end

    UI <-->|"SF-IPC (CPU-only display tiles)"| GATE
    GATE <-->|"SF-IPC"| CA
    GATE <-->|"SF-IPC"| CB
    GATE <-->|"SF-IPC + fdatasync per tick"| ORAM
    GATE <-->|"Raw bytes -> sanitized RGBA8"| CDR
```

### How `v3` Solves Multi-OS Isolation (`OS-Agnostic IsolationBackend`)

| Environment | Actual Isolation Mode (`IsolationBackend`) | Internal Data Transport | Security Posture (Full Honesty) |
| :--- | :--- | :--- | :--- |
| **Desktop (`Linux / BSD / macOS / Windows`) & `Live USB`** | 5 independent OS processes (`Landlock + seccomp-bpf + PR_SCHED_CORE + memfd_secret` on Linux; `pledge/unveil` on OpenBSD; `Capsicum` on FreeBSD; `Seatbelt`/`AppContainer`) + `kzn-cdr` killed after every file. | Fixed-size `SF-IPC` pipes (`512 B` control / `16,480 B` cell, `1 byte` status). | Isolates application, parser, and memory faults across cells; **cannot stop a compromised `Ring-0` kernel or `BIOS` on the same machine**. |
| **`Qubes OS`** | Each cell runs in its own `VM`, with `kzn-cdr` networkless. | `qrexec` carrying `SF-IPC` frames. | Strong `Xen`-based isolation against compromise of any single OS domain. |
| **`Android 10–17`** | `isolatedProcess="true"` service (`UID 99000–99999`, zero permissions) isolating parser and storage from the main process; *zero reliance on `setContentCaptureEnabled(false)`*, which was removed in `Android 17`! | Bounded `ASharedMemory` / `FD` shared memory for display tiles (bypasses the **`1 MiB`** `Binder` limit). | Contains `PDF` and file-parser bugs; does not prevent `Pixnapping` or a compromised Android OS. |
| **`iOS`** | Single process partitioned by a **`wasmi v2.0.4`** fault domain (pure interpreter, no `JIT` — compliant with `W^X` and `App Store 2.5.2`) with an explicit warning shown in the UI. | In-process `SF-IPC` calls bounded by fuel and memory caps. | Constrains parser vulnerabilities; relies on `iOS` kernel security (recommended paired with a cold vault). |
| **Hardware Fortress Mode (`Split-Silicon`)** | **Tier 0 (daily computer)** + **Tier 1 (offline phone / `FIDO2`)** + optionally **Tier 2 (`Precursor` / `Baochip + Xous` open-`RTL` hardware with zero `Wi-Fi`!)** as "cold glass" for viewing. | Animated `BC-UR` `QR` (**rate-limited bidirectional** for `T1` commits, **unidirectional optical** for `T2` reading). | **The only mode genuinely capable of surviving compromise of a single OS, `BIOS`, `ME/PSP`, or CPU!** |

---

## 4. Signed Cryptographic Specification for `v3` (`THREEC-Cell` + `HedgeGuard-CRF`)

| Component | Unified `v3` Specification | Exact Cost / Efficiency *(Design Estimate)* | Source |
| :--- | :--- | :--- | :--- |
| **Primary Library & Differential Oracle** | **`aws-lc-rs`** (primary, `CMVP #5298/#5314` for `ML-KEM` only) + **`mlkem-native v2.1.0` / `mldsa-native v2.0.0`**; **`OpenSSL 3.5.6+`** *externally only* in a differential test process on public inputs. **`libcrux` is banned.** | Zero legacy `C` (`OpenSSL`) linked inside the secret-handling space. | [CMVP / PQCA mlkem-native](https://github.com/pq-code-package/mlkem-native/releases) · [mldsa-native](https://github.com/pq-code-package/mldsa-native/releases) |
| **Hybrid KEM Combiner** | **`X25519 + ML-KEM-1024`** per **`NIST SP 800-227`** with length-prefixed binding over `(SuiteID, ek_x, ct_x, ek_m, ct_m, ss_x, ss_m, ctx)` and fixed `7-byte` **`ctx = b"KZN3-V1"`** (enforces `FIPS 204` `<= 255 B` discipline; note `GHSA-78pv-qq8x-94px`/`CVE-2026-41990` itself is a `libgcrypt` `ML-DSA` stack overflow on `ctxlen > 255`, NOT a KEM-combiner bug). | Explicit verification of `FIPS 203` parameters and key integrity. | [NIST SP 800-227](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-227.pdf) · [FIPS 203](https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.203.pdf) · [ANT-2026-GSPVGEYA](https://red.anthropic.com/2026/cvd/findings/ANT-2026-GSPVGEYA) |
| **`THREEC-Cell` (Threshold Envelope)** | **Mode A (`2-of-2`):** parallel keystream `AES-256-CTR ⊕ SHAKE256` — **the full key is never assembled in either `CA` or `CB`!** Includes blinded `h_1, h_2` inside a shared `CMT-4` commitment. **Mode B (`2-of-3`):** `Shamir-GF(2^256)` with a third independent input. Applied to **`T0 EpochEnvelope`** and **`QR` notes**. | `Mode A`: **`3,672 B`** (`22.41%`) — `1 KiB` `QR` message = **`4.59 KiB`**! `Mode B`: **`5,368 B`** (`6.24 KiB` over `QR`). | [Bellare & Hoang 2022](https://dblp.uni-trier.de/rec/journals/iacr/BellareH22.html) · [FIPS 204](https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.204.pdf) |
| **Inner `T1` Layer (High Efficiency)** | Symmetric encryption under an ephemeral **`K_oram`** key separate from `THREEC-Cell` + **`CTX` `CMT-4` + `HMAC-SHA3-256`** + `32 B` random seed + **authenticated `Merkle` tree inside `Path ORAM`**. *(Ban `BLAKE3` as a `MAC` due to lacking a `NIST/IETF` standard.)* | **`128 B` overhead only** = **`99.22%` net capacity (`16,256 B` of `16,384 B`)**! | [NIST SP 800-38D r1 / CMT](https://csrc.nist.gov/pubs/sp/800/38/d/r1/2prd) · [BLAKE3 Spec](https://raw.githubusercontent.com/BLAKE3-team/BLAKE3-specs/master/blake3.pdf) |
| **Failure Blinding (`Anti-Oracle`)** | When any share fails in `Custody A/B`: return `P_i' = PRF(rnd_i)` with identical length and timing (removing all `ok_1/ok_2` flags). | Closes `Partitioning Oracles` and verification oracles. | [USENIX Sec '21 Len et al.](https://www.usenix.org/system/files/sec21-len.pdf) |
| **Dual Signatures & Epochs** | Per note: **`Ed25519 + ML-DSA-87`** (with strict canonical-encoding checks against `CVE-2026-115838 / 125335 / ePrint 2020/1244`). For daily/periodic root checkpoints: **`SLH-DSA-SHAKE-256s`** (runs asynchronously in `~880 ms` across **4 uniform `16 KiB` cells** flushed gradually on `metronome` ticks!). | Avoids leaking `SLH-DSA` operations and `6.88 MiB` timing bursts! | [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final) · [CVE-2026-115838](https://ismalicious.com/cve/CVE-2026-115838) · [CVE-2026-125335](https://radar.offseq.com/threat/forge-ed25519-signature-verification-accepts-small-order-public-keys-cve-2026-125335-dbc2491817f26db8) |
| **Subverted Randomness & Sabotage** | **`HedgeGuard-CRF`**: joint coin-flipping (`Commit-then-Open`, `SP 800-90C`) + `Reverse Firewall` using deterministic `ML-KEM.Encaps_internal` for cross-library comparison + pinned blind witness `B_e` against equivocation. | `192 B` for `k=3` parties. | [NIST SP 800-90C](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90C.pdf) · [Reverse Firewalls (2014)](https://www.jar2.com/Cryptome_Archive/CryptFiles/cryptome.org/2014/09/crypto-reverse-firewalls.pdf) |
| **Crash-Safe `Anti-Rollback`** | Two-phase protocol: `PREPARE → Tier 1 Atomic NV (PENDING/COMMITTED) → Tier 0 A/B Flip` binding `(tx_id, vault_id, cell_id, prev_root, expected_seq, epoch_id, s_new, new_root, cmt4)` with a fresh `s_new` nonce on every attempt. | Survives power loss; either replays the same receipt or aborts with `FORK_DETECTED`. | [AMD-SB-7079](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7079.html) |
| **Emergency Recovery** | **`Codex32` (`BIP-93`)** + salted `SHA3-256` commitments + adaptive **`Argon2id`** tuned for mobile (`64 MiB, t=3, p=4`, `~339 ms` est.) and higher on desktop — **mandating `CSPRNG` generation** (against **`PassLLM`**!). | Human- and computer-compatible with built-in typo detection. | [BIP-93 Codex32](https://bitcoin.org/bip/93/) · [PassLLM USENIX '25](https://www.usenix.org/conference/usenixsecurity25/presentation/zou-yunkai) |
| **Explicitly Deferred & Excluded** | `HQC-256` (awaiting final `FIPS 207`), `OTP` (for `v1.1` Expert Mode with `Wegman-Carter` and `Burn-Before-Emit`), `Decoy Vault` on `SSD`, `Loro 1.0`/`Iroh 1.0` (for `v0.2` with epoch rotation), `Anti-OCR/VLM` (rejected: `LightShed` strips 99.98%!), `rORAM`/`BULKOR` (for `v0.3+`). | No immature feature enters the critical security path. | [HQC ePrint 2026/1462](https://eprint.iacr.org/2026/1462) · [VeraCrypt SSD](https://veracrypt.io/en/Wear-Leveling.html) |

**Explicit Boolean Vault Ownership Policy:**  
`(Custody_A AND Custody_B) OR Codex32_Recovery_Quorum`  
*(Explicitly stated in `THREAT_MODEL.md`: `Codex32_Recovery_Quorum` is the effective emergency root of trust, so its shares must be stored physically distributed off-device!)*

---

## 5. Sanitization Pipeline, File Formats, Arabic `RTL/LTR`, and `XSS` Mitigation (`KZN-DIODE-CDR` + `kzn-airlock`)

> **Goal:** Full support for **`PDF`, `Markdown`, `Tables`, `Math`, attachments, and mixed Arabic/French/English text (`RTL/LTR`)** — while ensuring any malicious file is **incapable of reaching keys, the OS, or AI agents**.

### A. File Sanitization Pipeline (`KZN-DIODE-CDR`)

1. **Stage 0 — Streaming Gate (before any parser):** maximum size cap, rejection of non-recursive zip bombs (`Fifield Zip Bombs` per [bamsoftware](https://www.bamsoftware.com/hacks/zipbomb/)), blocking `XXE` and external `SVG`, and bounded streaming memory.
2. **`PDF` Handling (history's #1 threat vector):**
   - Parse and rasterize using **`hayro (0.8.x/0.9.x, pinned in Spike 1)`** (pure `Rust`, **`unsafe=OFF`**!) inside **`kzn-cdr`** after **pre-allocating a fixed `128 MiB` arena *before* enabling `SECCOMP_SET_MODE_STRICT`** (since `brk/mmap` triggers `SIGKILL`!).
   - **Fast `Worker A2` (`<20 ms` target)** structurally validates page count and object-tree integrity on import (avoiding slow double-rendering of 100-page documents!).
   - **On-demand rendering (`Lazy ±1 page`)** into raw **`RGBA8`** bitmaps only — JavaScript and embedded fonts are stripped (closing the **`FORCEDENTRY` / `FreeType CVE-2025-27363` / `lcms2` / `Evince /GoToR`** class!) with an **explicit visual warning** whenever blend/transparency operations are skipped (`PDF Shadow Attacks` such as `CVE-2025-55311`!).
   - On export only: optional re-wrapping via **`krilla`** into a flattened `PDF/A-2` constructed from raw images.
   - *(Operational note on `hayro`: runs inside `wasmi v2.0.4` or a `fork-and-kill` worker process completely destroyed after every document.)*
3. **`Markdown`, `Tables`, `Math`, and `EchoLeak`:**
   - **`pulldown-cmark`** parser emitting a strict `AST` directly into an internal **`DisplayList`** (zero raw `HTML`, zero `Mermaid JS` — closing `CVE-2026-32308`, zero `DOMPurify` — closing `CVE-2026-49978`, and zero automatic fetching of remote images or reference links — closing **`EchoLeak` `CVE-2025-32711`** and **`RAG-Pull`**!).
   - Pure math rendering via **`RaTeX`** (avoiding `KaTeX` vulnerabilities).
   - `CSV` and table export: formula-injection prefixing (**`CSV Injection`** per [OWASP CSV](https://community.owasp.org/attacks/CSV_Injection)) + clipboard isolation with `TTL = 15 s`.
4. **Arabic `RTL/LTR BiDi` + `BiDi-Cage` and Hidden-Character Radar:**
   - Text shaping via **`HarfRust v0.16.2`** (`unsafe`-free inside the crate; `cosmic-text` migrated to it in January 2026!) **exclusively on pinned bundled fonts (`Noto Sans Arabic` + `Mono Latin`)** — **no font coming from an external `PDF` is ever shaped inside `kzn-ui`!** ([HarfRust](https://github.com/harfbuzz/harfrust/blob/main/README.md) · [cosmic-text](https://github.com/pop-os/cosmic-text/releases)).
   - **Two smart filtering profiles instead of blind stripping:**
     - **`strict` profile (display & storage):** preserves `ZWNJ`/`ZWJ` required for Arabic/Persian joining and balanced `LRI/PDI` (`U+2066..U+2069`) isolates for embedded code/numbers inside Arabic prose (**UAX #9**, [TR9-51](https://www.unicode.org/reports/tr9/tr9-51.html)) with combining-mark limits (`≤ 2` diacritics per base character), while **stripping/exposing all six smuggling vectors**, including `ASCII Smuggling` (`U+E0000–U+E007F`), **`Variation Selectors` (`U+FE00–U+FE0F`, `U+E0100–U+E01EF`)**, and **`Trojan Source` (`CVE-2021-42574`)** spoofing!
     - **`llm-input` / `clipboard-export` profile:** strips all invisible formatting marks and removes unbalanced `LRI/PDI` before any text leaves for the external clipboard ([GlyphGuard](https://socket.dev/actions/package/nicpwns/glyphguard) · [dawid.dev](https://dawid.dev/sec/unicode/)).
5. **Safe Extensibility (`WIT` Content Plugins):**
   - The `blindcell:content@0.1.0` interface runs inside **`wasmi v2.0.4`** (pure interpreter, no `JIT`, `lazy compilation` disabled per [`wasmi#1880`](https://github.com/wasmi-labs/wasmi/issues/1880), pinned `≥ 1.0.1 / 2.0.4` to fix [`CVE-2025-66627`](https://www.ox.security/ox-radar/cve/CVE-2025-66627/)) under strict fuel and memory caps: supports notes, tasks/`Kanban`, tables, `PDF`, knowledge graphs, and future formats (`World`/maps/diagrams) **with zero capability for keys, network, or filesystem access**.

---

## 6. Three Stealth Modes (`kzn-metronome`) + Clean Shutdown Sequence

| Mode | `kzn-metronome` Cadence | Estimated Write Wear (`N=1,024, Z=5`)* | `T3` Search Index | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **`Daily Balanced` (default)** | On-demand + batched commits (unified `fdatasync`). | Very low (`< 0.1 TiB/yr` typically). | Titles and tags only (`~1–2 MiB`) + optional full-text cleared after **`60 s`** idle. | Fast everyday use on desktop and mobile. |
| **`High-Silence Metronome`** | Fixed & adaptive: **`Δt = 1 s`** (AC-powered desktop) / **`Δt = 5 s`** (mobile/battery) / optional `500 ms`. | `1 s`: **`~1.08 TiB/yr`** logical (1 hr/day) • `5 s`: **`~0.22 TiB/yr`** • `500 ms`: **`~2.15 TiB/yr`**. | **Completely disabled!** | Resisting `ML` classifiers (`Whisper Leak`, `WFCAT`) and on-device timing analysis. |
| **`Physical Air-Gap` (`Split-Silicon`)** | Network-isolated + rate-limited bidirectional `QR` (`T1`) / unidirectional optical (`T2 Cold Glass`). | Zero network sync (`0` sockets). | Ephemeral in-`RAM` search only, zeroized afterward. | Sensitive ideas and documents against `OS / BIOS / AI` compromise. |

*\*All write-wear figures above are analytical estimates pending Go/No-Go Spike measurements on real flash media.*

**Unified Secure Shutdown Sequence (`Hardened Exit`):** `volatile` zeroization of secret arenas + `K_oram` + `ORAM` stash + `T3` + `DisplayList` + `Tile Cache` + stack scrub → `munlock` → **`_exit(0)`** *(paired on Android with `ANativeService_onTrimMemoryCallback`).*

---

## 7. Project Layout (`11` Lean Crates) and Realistic `MVP` Performance Budget

```text
blindcell/
├── tcb/  (blindcell-tcb — <= 35 crates, zero GUI/PDF/Wasm/Net, DDC with mrustc!)
│   ├── kzn-crypto/          # SP 800-227 + THREEC-Cell + CTX CMT-4 + Dual-Gate + HedgeGuard-CRF
│   ├── kzn-ipc/             # Fixed SF-IPC frames (512B / 16,480B) verified with Kani & Miri
│   ├── kzn-recovery/        # Codex32 (BIP-93) + salted SHA3-256 commitments + adaptive Argon2id
│   ├── kzn-vault/           # 4-tier .kznvault container (16 MiB segments) + Path ORAM Z=5
│   ├── kzn-metronome/       # Adaptive fixed-rate scheduler (~250 lines of Rust) + DP tail
│   ├── kzn-gate/            # Two-phase Anti-Rollback gate + SLH-DSA checkpointing
│   ├── kzn-custody-a/       # Custody worker A
│   └── kzn-custody-b/       # Custody worker B (supports FIDO2 / external QR)
├── shell/ (blindcell-shell — completely isolated behind SF-IPC!)
│   ├── kzn-cdr/             # hayro (0.8.x/0.9.x, pinned in Spike 1) + krilla + wasmi v2.0.4 + BiDi-Cage sanitization pipeline
│   ├── kzn-doc-core/        # pulldown-cmark + RaTeX + Tables + WIT content@0.1.0 + Tasks
│   └── kzn-ui/              # iced 0.14 (tiny-skia CPU-only) + HarfRust + pinned bundled fonts
└── security/
    ├── deny.toml · vet.toml · CODEOWNERS (FIDO2-protected maintainer account + signed commits on PR Quarantine!)
    └── ci-gates/            # Gates G1–G6 below
```

### Target Performance Budget (`10,000` notes + `500 MB` PDFs + `4K` display)

> [!NOTE]
> Every figure in the table below is a **pre-code design target / analytical estimate**, not a measured benchmark. Actual numbers must be confirmed during the [`GO-NO-GO-SPIKE.md`](../../community/GO-NO-GO-SPIKE.md) before Week 1 commits.

| Metric | `v3` Design Target / Estimate *(Unverified)* | Comparison vs. Naive `v2` Estimate |
| :--- | :--- | :--- |
| Binary size (stripped via `-C debuginfo=0`) | **`19–28 MB`** desktop / **`15–24 MB`** mobile | Much lighter than `Electron`/`Wasmtime` |
| Peak `RAM` (`4K` + `10k` notes + `32 MiB` PDF LRU) | **`95–135 MB`** desktop / **`55–95 MB`** mobile | No `WebView` and no GPU `VRAM` font caches! |
| Idle `CPU` | **`< 1%`** (`Motion::None` + damaged-region repaint only) | vs. `48.8%` in the naive loop (`denise-winit`) |
| Cold unlock latency | **`450–650 ms`** (adaptive `Argon2id 64 MiB`) | Within `iOS Jetsam` limits |
| Note read/save in `T1 ORAM (Z=5)` | **`< 3 ms`** on `NVMe` (`1.76 MiB R+W`) | Proven stronger security margin than `Z=4` |
| First page open of a `100`-page `PDF` | **`80–220 ms`** (lazy `±1` page rasterization) | Instead of **`2.76 GiB` I/O** in `v2`! |
| On-disk footprint (`10k` notes + `500 MB` PDFs) | **`~1.6–2.6 GiB`** | Instead of **`5.1–18.0 GiB`** in `v2`! |
| `QR` (`BC-UR`) payload for a `1 KiB` note | **`4.59 KiB`** (`Mode A`) / **`6.24 KiB`** (`Mode B`) | `~3–6 s` instead of `30–100 s`! |

---

## 8. Six Automated CI Gates (`CI Gates G1–G6`) Against Modern & AI-Era Threats

1. **`G1` — `blindcell-tcb` Isolation (`≤ 35` crates):** CI fails if any `GUI`, `PDF`, `Wasm`, network, or unreviewed crate enters the `tcb/` workspace.
2. **`G2` — Networkless Isolated Build Without `GNU strip`:** enforce **`-C debuginfo=0`** (`--disable-strip`) inside `bubblewrap`/`Nix` (closing [`arXiv:2607.24888v1`](https://arxiv.org/html/2607.24888v1), which affected `3,790/3,791` binaries!).
3. **`G3` — Diverse Double-Compiling (`mrustc DDC`):** run on every major `blindcell-tcb` release (quarterly) to detect potential `rustc/LLVM` backdoors ([`mrustc`](https://github.com/thepowersgang/mrustc/blob/master/README.md)).
4. **`G4` — Agent-Instruction File Quarantine (`PR Quarantine`):** FIDO2-protected maintainer `CODEOWNERS` + signed commits/tags on `.cursorrules`, `AGENTS.md`, `CLAUDE.md`, `.mcp.json`, `build.rs`, and `Cargo.lock`, plus `cargo vet` and `cargo deny` (blocking **`AML.CS0041`**, **`Slopsquatting`**, and [`cargo#5720`](https://github.com/rust-lang/cargo/issues/5720)).
5. **`G5` — Formal Verification & Differential Fuzzing:** `Kani` (with `FFI` stubbing) + `Miri` on `kzn-ipc` and `kzn-cell`, differential fuzzing against **`OpenSSL 3.5.6+`**, and an **`nm` symbol gate forbidding any `accesskit`, `wgpu`, or `comet` symbol** in the default build!
6. **`G6` — Anytime-Valid Constant-Time Testing (`Anytime-Valid CT`):** reject reliance on naive `dudect` alone ([`arXiv:2609.33597v1`](https://arxiv.org/html/2609.33597v1)); combine `Assembly` inspection with `e-value` measurements on real hardware (to catch `DVFS` regressions such as `4-cycle` deltas on Zen 5/M2!).

---

## 9. Realistic Roadmap (Signed Off by All Four Experts)

- **Milestone Phase A *(Est. ~12 effort-weeks)* — `v0.1` Desktop & `Live USB` Alpha:** complete `blindcell-tcb` (`SP 800-227` + `THREEC-Cell` + `CTX CMT-4` + `Z=5 Path ORAM` + `A/B Stash` + `Codex32` + `kzn-metronome`) + **`KZN-DIODE-CDR` (`hayro (0.8.x/0.9.x, pinned in Spike 1)` + `wasmi v2.0.4` + `BiDi-Cage`)** + **`iced 0.14 tiny-skia` + `HarfRust` (`Arabic RTL/LTR`, `Markdown`, `Tables`, `PDF`, `Tasks`)** + `G1–G6`.
- **Milestone Phase B *(Est. +4–8 effort-weeks)* — `v0.2` Mobile, `Split-Silicon`, and Blind Sync:** `Android 10–17` (`isolatedProcess + ASharedMemory`), `iOS` (`wasmi` fault domain), `QR` bridge with a cold phone / `Precursor/Baochip + Xous`, fixed-rate `kzn-sync-blind` sync (`CRDT` with epoch rotation once `Loro` matures), and blinded `OTS` anchoring over `Tor`.
- **Milestone Phase C *(Effort-based, audit-gated)* — `v1.0` External Audit:** independent cryptographic audit, `OTP Expert Mode` (`Wegman-Carter` + `Burn-Before-Emit`), and publicly published deterministic builds.
- **Post-`v1.0`:** integrate `FIPS 207 (HQC)` once finalized, threshold `ML-DSA` once mature, and `rORAM / BULKOR` for `T2`.

---

## 10. Explicit Boundaries Every User Must Know (`THREAT_MODEL.md`)

- **What `v3` strongly protects against:** disk or cloud theft, server/relay compromise, malicious `PDF/Markdown/XSS/SVG/Zip/CSV` payloads, single-process compromise (`ORAM`/`CDR`/`Net`/`CA`/`CB` individually), default `OS` scanning/indexing, `A11y` scrapers, and timing analysis (under `High-Silence`).
- **What no software alone can protect against on a single device:** a compromised `Ring-0` kernel / `Hypervisor` / `UEFI SMM` / `Intel ME / AMD PSP`, malicious `DMA`, OS-privileged `Click to Do` / `Siri AI` / `Pixnapping`, or a physical camera aimed at the screen. **That is precisely why isolated cold `Split-Silicon` mode exists!**

---

## 11. Four Decisions Required to Start Week 1

> [!IMPORTANT]
> Following unanimous four-expert sign-off on `v3`, confirm only these four items (after clearing [`GO-NO-GO-SPIKE.md`](../../community/GO-NO-GO-SPIKE.md)):
> 1. **`v3` architecture & crypto stack:** approve `aws-lc-rs` + `mlkem-native/mldsa-native`, keeping `libcrux` banned and `HQC-256` deferred until final `FIPS 207`?
> 2. **UI & document stack:** approve **`iced 0.14 tiny-skia` (CPU-only) + `HarfRust` (`Arabic RTL/LTR`) + `hayro (0.8.x/0.9.x, pinned in Spike 1)` + `wasmi v2.0.4`** (with zero `WebView`/`wgpu`/`TUI`)?
> 3. **Default user modes:** start with **`Single-Host Hardened`** as default (with optional `Split-Silicon` for high-risk workflows and power users), and **`Daily Balanced`** as the battery-friendly default (with one-click `High-Silence Metronome`)?
> 4. **Name & licensing *(resolved Dec 25, 2026)*:** **BlindCell** *(original working codename: `Khazen`)* is now published under the **[`MIT License`](../../LICENSE)** (with independent-minds / sponsorship-firewall governance in [`GOVERNANCE.md`](../../GOVERNANCE.md)).
