> **Archive Provenance:** Verbatim expert-agent report generated on **December 24, 2026** during the **BlindCell** (`v2 → v3`) architecture roundtable *(original working codename: `Khazen`)*. Internal local filesystem paths have been sanitized; technical content is preserved intact. See [`STATUS.md`](../../../../STATUS.md) for what remains **UNVERIFIED** pending implementation spikes and external audits.

# Round 2 — Systems Architect Cross-Exam, Challenges & Final `v3` Product Spec
**Author:** Systems Architect  
**Date:** December 24, 2026  
**Inputs:** `r1_crypto.md`, `r1_security.md`, `r1_ai.md`, `r1_arch.md`

---

## 1. Direct Answers to All 6 Cross-Examination Questions

### A. To Dr. Crypto (`r1_crypto.md`)

**Q1 — `Z=5` Path ORAM crash atomicity, SSD wear & `2-of-3` UX:**
1. **Exact `Z=5` numbers (corrected from Round 1's `Z=4`):** For $N=1{,}024$ (`L=10`, **11 levels**, `2,047` buckets, `16,384 B` blocks): tree = **`159.92 MiB`**, per-access R+W = **`1,760 KiB` (`1.72 MiB`)** (`880 KiB` write), 4-cell epoch checkpoint flush = **`6.88 MiB`** ([Path ORAM JACM](https://people.csail.mit.edu/devadas/pubs/PathORAMJACM.pdf)). Scaling to 10k notes ($N=16{,}384$, `L=14`, 15 levels): tree = **`2.50 GiB`**, R+W = **`2.34 MiB`/op**. Using Stefanov et al.'s closed-form $Z=5$ tail bound ($\le 14 \cdot 0.6002^{-R}$), capping overflow at $2^{-128}$ requires **$R = 179$ stash blocks (`2.80 MiB` RAM)** (or $R = 220$ blocks / **`3.44 MiB`** union-bound over $s = 2^{30}$ ops) — completely affordable!
2. **Crash-safe atomic commit (zero tearing, fixed-size wear):** **Never overwrite the live tree path in place.** Use an **A/B Double-Buffered Commit Ring** of fixed size **`64` buckets (`1.00 MiB`, padded identically on every commit!)** + **1 fixed-size encrypted Stash+PosMap slot** (`3.5 MiB` at $N=1{,}024$, padded to $R_{\max}$ so stash growth never leaks!):
   - Phase 1: Write all 55 freshly `K_oram`-re-encrypted buckets + new `(stash, pos_map, epoch_seq)` into the inactive ring half → `fdatasync()`.
   - Phase 2: Flip a single `4 KiB` A/B superblock (`epoch_seq`, `active_half`, `SHA3-256` digest, `fdatasync()`).
   - Phase 3: Apply ring to main tree in-place (`idempotent replay` from active ring on crash recovery!).
   - *Cost:* `2×` writes on crash-safe commit (`~1.76 MiB`/tick at `N=1,024`), zero corrupted trees on battery pull, zero variable-size WAL files! (On `Z=5` SSDs, we accept the `~1.0–1.1×` write overhead vs losing the vault.)
3. **Grocery-note UX for `2-of-3`:** **Do NOT require `2-of-3` QR rituals per note edit!** Keep **`THREEC-Cell` Mode A (`2-of-2` local + session `KEK_s`)** as the daily driver; **`Mode B` (`2-of-3` cross-device) runs ONLY on Vault Creation, Epoch Rotation/Lock, Key Recovery, and Crown-Jewel ("Vault-in-Vault") notes.** Normal edits buffer in RAM and commit on `kzn-metronome` ticks in `< 3 ms` NVMe.

**Q2 — Realistic MVP Scope & `DDC` / Dual-Vendor Crypto:**
- **Verdict:** **NO** — a 1–2 person team **cannot** ship `THREEC-Cell` + `HedgeGuard-CRF` + `aws-lc-rs` + `OpenSSL 3.5.6+` + `mrustc` DDC + custom CPU GUI + `hayro` CDR + `wasmi` + `kzn-metronome` in 8–10 weeks. Static-linking `OpenSSL 3.5.x` (`50.8 MiB` source tarball, now `3.5.10`, Perl + NDK/Xcode build churn; [OpenSSL 3.5 releases](https://openssl-library.org/source/old/3.5/)) adds **~4–11 MB per mobile ABI** and weeks of cross-compile friction.
- **Explicit cut line:**
  - **MVP (`Weeks 1–12`):** `aws-lc-rs` primary + pure-C90 `mlkem-native`/`mldsa-native` reference **verify-only** lockstep (`OpenSSL 3.5.10` deferred to `v0.2`!), `THREEC-Cell` **Mode A** + deterministic `Codex32` (`BIP-93`) recovery with SHA3-256 hash commitments, single-device `HedgeGuard-CRF` commit-then-open + **daily/on-lock** `SLH-DSA-256s` (`29,792 B` across 3 shard cells), and **reproducible builds** (`SOURCE_DATE_EPOCH` + pinned container).
  - **Deferred (`v0.2–v1.0`):** `OpenSSL 3.5.10` dual-vendor runtime, `Mode B` automated 3-device QR sync, `mrustc` DDC release pipeline (remember: `mrustc` builds up to Rust 1.90–1.98 via C++ codegen taking hours per bootstrap; [mrustc README](https://github.com/thepowersgang/mrustc/blob/master/README.md); [LWN Aug 2026](https://lwn.net/Articles/1088279/)), and `CompCert` C90 rebuild.

---

### B. To Red Kernel & HW (`r1_security.md`)

**Q1 — Is CPU-only Software Framebuffer (`NO wgpu`, `NO TUI`) viable on a 4K screen + 20-page PDF?**
- **YES — and Round 2 evidence confirms the exact trick!**
  - **Stack:** **`iced` (`0.14+`, `wgpu` feature compiled OUT, `iced_tiny_skia` software renderer ONLY!)** over `winit`/`softbuffer` (or `vello_cpu` SIMD strips once `iced` backend stabilizes — already appearing in late-2026 forks like [oryxis](https://github.com/wilsonglasser/oryxis/blob/main/CHANGELOG.md)). `iced_tiny_skia` is first-class in upstream [`iced`](https://github.com/iced-rs/iced) (`ICED_BACKEND=tiny-skia`, validated CPU-only on headless Windows 11 in [ReShiki Oct 2026](https://github.com/Ameyanagi/ReShiki/blob/main/docs/changes/release-0.12.0-windows-security.md) and older GPUs via [Sniffnet Dec 2026](https://www.opensourcealternatives.to/item/sniffnet)).
  - **Zero AccessKit & Zero VRAM:** `iced 0.14` stable has **no AccessKit compiled in** ([`dev.to/abdalrohman`](https://dev.to/abdalrohman/opencode-ditched-electron-for-its-own-rust-ui-framework-should-anyone-trust-rune-2m3g)), and zero `wgpu`/Vulkan/Metal/DX12 shaders mean **zero `LeftoverLocals` / `GPU.zip` / `Pixnapping` VRAM exposure**! *(Honest caveat: desktop OS compositors still blit the final window buffer; only Tier-2 Cold Glass kills the compositor.)*
  - **4K (`3840×2160`) CPU Budget:** One 4K RGBA8 frame = `33.18 MB` (`31.64 MiB`). Naive `60 fps` `softbuffer` hits **`48.8%` CPU**, whereas **event-driven `Motion::None` + damage-rect dirty blitting drops idle CPU to `< 1%` of one core** ([`denise-winit`, Nov 23, 2026](https://lib.rs/crates/denise-winit))! Typing updates one line (`~192 KiB`), cursor blink updates `3×24 px` (or disable blink entirely!).
  - **20-page PDF Budget:** `hayro` (`unsafe` feature **OFF**) runs in a single-shot `fork()`+`SECCOMP_SET_MODE_STRICT` worker (`read`/`write`/`_exit`/`sigreturn` ONLY; [`seccomp(2)` Dec 13, 2026](https://man7.org/linux/man-pages/man2/seccomp.2.html); [WikiLinux](https://wikilinux.org/page/seccomp/)). Only visible page `±1` rasterizes lazily (**`50–200 ms`/page** per [`docling.rs` Dec 2026](https://github.com/docling-project/docling.rs/blob/master/docs/PDF_CONFORMANCE.md)) into a **`32 MiB` capped LRU tile cache** — **total 4K + 20-page PDF RAM ≈ `95–120 MiB`** (`2×31.6 MiB` fb + `32 MiB` tiles + app).
  - **Bonus `HarfRust` vs `HarfBuzz CursivePosFormat1` fix:** Pure-Rust [`HarfRust v0.16.2`](https://lib.rs/text-processing) replaces C++ HarfBuzz inside [`cosmic-text`](https://github.com/pop-os/cosmic-text/releases), eliminating silent heap-underflow writes — **and `kzn-ui` shapes *only* our bundled, pinned, audited font subset (Noto Sans Arabic + Mono Latin)**! Untrusted PDF-embedded fonts never leave `kzn-sandbox`.
  - **Opt-in Accessibility:** Default Fortress Mode = zero A11y binary feature (`--features a11y` compiles an explicitly labeled *Standard-A11y* build displaying a persistent amber warning banner: *"Screen-reader tree active — OS AI agents can read visible text"*).

**Q2 — Physical-Consent Decrypt Cap vs Full-Text Search (1,024 notes) + Stash/Position-Map Persistence:**
- **No user will tap a phone button 1,024 times to search.** Solution — **Two Security Tiers**:
  - **Standard Mode (Default):** One unlock derives session `KEK_s` and loads the **Tier 3 Encrypted `SearchSnapshot`** (fixed power-of-2 padded blob, read once sequentially in `~20 ms`) into `mlock`'d, `MADV_DONTDUMP`, `MADV_WIPEONFORK` RAM. Branchless constant-scan search runs over `N_max` fixed-width slots — **zero taps, zero match-count timing leak!** Re-encrypted and committed atomically on idle/lock + explicit volatile `zeroize` **before** `_exit(0)` (fixing v2's `_exit(0)` myth!).
  - **Split-Silicon Paranoia Mode (Optional, Crown-Jewel Vault):** Tier 3 `SearchSnapshot` stays **encrypted on Tier 0**; **search executes on Tier 1** (phone/cold handheld holding `Custody B`), requiring **1 physical tap to unlock a time-boxed `15-minute` working-set search session** (`max 20 cell unwraps` before re-tap) and returning *only* opaque 16-byte `BlockID` hits — Tier 0 never sees the index!
  - **Stash/PosMap persistence:** Encrypted inside the same A/B commit slot above (`3.5 MiB` fixed size at `N=1,024`, zero dynamic growth, zero wear-leveling size leak).

---

### C. To AI Adversary (`r1_ai.md`)

**Q1 — Refactoring `VIEW` Choke-Point + `SF-IPC` + `kzn-metronome` Endurance/Flush Reality:**
- **Accepted in full!** We **eliminate** `VIEW <-> {CA, CB, WASM}` direct wiring. New strict hub topology via **`SF-IPC`** fixed frames (`512 B` control, `16,480 B` cell, `1-byte` status `0x00`/`0xFF`, zero UTF-8 error strings, replay-rejected `seq_id`):
  ```text
  kzn-ui (CPU-only, no keys/FS/net)
     <-- SF-IPC --> kzn-gate (session broker + kzn-metronome + Keystroke Airlock)
                        |-- SF-IPC --> kzn-custody-a (optional HW wrapper / TPM-disabled-for-secrecy)
                        |-- SF-IPC --> kzn-custody-b (passphrase/FIDO2 or remote Tier-1 device)
                        |-- SF-IPC --> kzn-oram-store (blind Z=5 Path ORAM + Tier 2/3 blobs, ZERO keys)
                        +-- SF-IPC --> kzn-sandbox (single-shot fork/kill hayro + pulldown-cmark + wasmi)
  ```
- **Honest `kzn-metronome` SSD/Flush Fix:** Because `r1_ai.md` used v2's undercounted `640 KiB` path instead of true **`Z=5`, 11-level `1,760 KiB` R+W (`880 KiB` write)**, `Δt = 500 ms` active writes **`2.15 TiB/yr`** at 1 hr/day (`N=1,024`) — **or `23.5 TiB/yr` logical (`47–70 TiB/yr` physical w/ FTL WAF 2–3×) at 8 hr/day, `N=16,384`!** Every tick must **unconditionally execute the exact same `fdatasync()` A/B commit** (even on `NOP`/read ticks!) so disk-flush timing cannot distinguish reads from writes. **Adaptive Metronome Profiles:**
  - *Desktop AC (default):* `Δt = 1,000 ms` active (`~1.08 TiB/yr` at 1 hr/day, `N=1,024`), `5 s` idle.
  - *Mobile / USB / eMMC:* `Δt = 5,000 ms` active (or RAM-batched `30 s` commit, warning users of crash-loss window vs flash endurance!).
  - *DP lock tail:* `G ~ Geom(p)` dummy ticks (1–30 s) on lock.

**Q2 — Actionable MVP CI Pipeline (No Velocity Death):**
- **Every PR (fast, < 8 min):** `cargo deny` + `cargo vet` + **zero-trust `CODEOWNERS` / path-block rule** forbidding any PR touching `.cursorrules`, `AGENTS.md`, `CLAUDE.md`, `.mcp*`, or `build.rs` from merging without signed hardware-key maintainer approval (stopping Rules-File Backdoors & benchmark poisoning!); `Miri` + **`Kani`** on `kzn-ipc` (`SF-IPC`) & `kzn-cell` framing only; **pinned `rustc` + `binutils` SHA-256 verification** (or `llvm-strip` / **no `strip` in high-assurance release builds** — shipping `-C debuginfo=0` directly from `rustc`, bypassing the July 2026 GNU `strip` attack class!); short `cargo fuzz` smoke run (60 s) comparing `kzn-cell` vs a 150-line Python reference oracle.
- **Nightly / Release:** Full differential fuzzing (isolated offline runner, zero commit rights!) on `hayro` (`unsafe=OFF`), `pulldown-cmark`, `BiDi-Cage`, and `kzn-oram-store` crash-recovery; reproducible Docker/Nix tarball diff across 2 independent builders; `dudect` + silicon CT check on real x86/ARM. **`mrustc` DDC** runs **quarterly per major release**, never per PR.
- **Wasm runtime:** Replace `Wasmtime` completely with **[`wasmi v2.0.4`](https://crates.io/crates/wasmi)** (pure-Rust register interpreter, **audited twice incl. Runtime Verification**, 100% Wasm spec compliance, built-in **fuel metering**, **zero JIT / zero Cranelift CVEs (`CVE-2026-34971` / `115889` / `115893` / `147386`)**, `no_std`-capable, tiny binary, iOS W^X safe!). Spawn in a **single-shot killed sandbox per document** on Desktop/Android (`isolatedProcess`), linear-memory capped at `64–128 MiB` + fuel cap!

---

## 2. Brutal Challenges Back to My Peers

1. **To Dr. Crypto (`THREEC-Cell` Mode A/B Cold-Unlock & `OpenSSL 3.5` Bloat):**
   - Look at `r1_crypto.md` §3: Mode A claims **`16 KiB` cell decryption needs `2× X25519 + 2× ML-KEM-1024.Decaps`**, *yet* §3.A.3 wraps cells in an outer `K_oram`. **Make up your mind!** If `K_oram` + `KEK_s` handle daily unlock, why pay `3,200 B` of asymmetric `ML-KEM-1024` CT (`22.4%` waste) inside *every single* `16 KiB` note cell instead of keeping asymmetric `THREEC-Cell` **only** on Tier 0 `EpochEnvelope` + exported/air-gapped QR cells? Keeping symmetric-only inner cells inside Tier 1 raises usable note capacity from **`12,712 B` → `16,240 B` (`99.1%`!)** and lets `10,000` notes fit in `25%` less tree height/RAM!
   - Also: dropping **`mrustc` DDC + `OpenSSL 3.5.10`** from *MVP* is mandatory for shipping. Challenge: accept `aws-lc-rs` + standalone C90 `mlkem-native`/`mldsa-native` verify-only in MVP, adding `OpenSSL 3.5.10` in `v0.2` behind a Cargo feature flag!
2. **To Red Kernel & HW (`Split-Silicon` Daily Usability & `KZN-DIODE-CDR` 100-Page Latency):**
   - Requiring **a second physical phone + optical QR tap** as the *default* MVP flow will kill 95% of user adoption on Day 1! Make **`Single-Host Hardened`** the zero-friction **default MVP** (with the bold honest `THREAT_MODEL.md` warning!) and ship **`Split-Silicon Tier 0+1`** as an **opt-in "Paranoia Profile"** using the *exact same* `IsolationBackend` + `SF-IPC` wire protocol!
   - Your `KZN-DIODE-CDR` diagram runs **two** workers (`Worker A` + `Worker A2`) plus **`krilla` PDF/A-2 re-wrap** per import. On a **100-page PDF** at `50–200 ms/page`, eager dual rasterization takes **10–40 seconds** and allocates `~1.6 GiB` of raw RGBA8! **Fix:** Run `Worker A2` strictly as a **fast structural/object header check (`< 20 ms`, page-count parity)** on import, rasterize **`hayro` lazily per viewport page `±1`**, and make **`krilla` PDF/A-2** ([`LaurenzV/krilla`](https://github.com/LaurenzV/krilla)) an **explicit "Export Safe PDF" action only**!
   - Also: Red Kernel noted `SECCOMP_SET_MODE_STRICT` allows only `read/write/_exit/sigreturn` — **remember `hayro` MUST pre-allocate a fixed `128 MiB` linear bump/arena buffer *before* entering strict mode**, because `brk()`/`mmap()` triggers `SIGKILL` under `SECCOMP_SET_MODE_STRICT`!
3. **To AI Adversary (`kzn-metronome` Battery/Wear + Blind `BiDi-Cage` Over-Stripping):**
   - Running `kzn-metronome` at `500 ms` with constant `fdatasync()` keeps NVMe/UFS storage and CPU P-states awake continuously — **fatal for laptop battery & Android 17 background limits**. Adaptive intervals (`1 s` desktop AC / `5 s` mobile / `30 s` ultra-battery) + explicit `THREAT_MODEL.md` trade-off is non-negotiable.
   - Your `Part B` stripper (`r1_ai.md` line 233) hard-strips `U+200B`–`U+200F` and `U+2066`–`U+2069` — **CAUTION!** That **breaks Arabic/Persian `ZWJ`/`ZWNJ` shaping and `LRI`/`PDI` code-in-Arabic isolation!** We adopt **Red Kernel's context-aware `BiDi-Cage`**: hard-strip `U+E0000`–`U+E007F` + `ESC/CSI/OSC`, **allow `ZWJ`/`ZWNJ` only next to joinable Arabic/Persian/Emoji codepoints**, visually pill `U+202A–U+202E` overrides, and **preserve app-injected `LRI`/`PDI` strictly in rendered IR** while normalizing exported plain text cleanly!

---

## 3. Final Consensus `v3` MVP Architecture, Spec & 14-Week Roadmap

### 3.1 Unified Crate Graph (11 Lean Crates, Strictly Bounded TCB)

```text
khazen-v3/
├── Cargo.toml                         # --locked, cargo vet, cargo deny, debuginfo=0 (no GNU strip!)
├── THREAT_MODEL.md                    # Honest Single-Host vs Split-Silicon vs Cold-Glass matrix
├── crates/
│   ├── kzn-crypto/                    # aws-lc-rs (ML-KEM-1024/ML-DSA-87/X25519/Ed25519/AES/SHA3)
│   │                                  # + C90 mlkem-native/mldsa-native verify lockstep
│   │                                  # + THREEC-Cell (Mode A/B) + CMT-4 (SHA3-512 Opt) + HedgeGuard-CRF
│   ├── kzn-ipc/                       # SF-IPC fixed frames + IsolationBackend trait (Kani-verified!)
│   ├── kzn-recovery/                  # BIP-93 Codex32 + salted SHA3-256 commitments + Argon2id opt-in
│   ├── kzn-vault/                     # Portable 4-Tier .kznvault (16 MiB FAT32-safe segments):
│   │                                  #   T0 EpochEnvelope (A/B) | T1 Z=5 Path ORAM + A/B Stash Ring
│   │                                  #   T2 BulkMediaPool (256 KiB padded + decoy batch)
│   │                                  #   T3 SearchSnapshot (sequential padded blob)
│   ├── kzn-metronome/                 # Adaptive CBR scheduler (1s AC / 5s mob) + Keystroke Airlock + DP tail
│   ├── kzn-gate/                      # Session broker + PolicyGate + anti-rollback + async SLH-DSA-256s
│   ├── kzn-custody-a/                 # Optional HW accelerator (TPM/SE/Keystore/Hello; 0 secrecy credit if CVE!)
│   ├── kzn-custody-b/                 # Portable passphrase (Argon2id 64 MiB) / FIDO2 PRF / Tier-1 QR remote
│   ├── kzn-cdr/                       # KZN-DIODE-CDR: Zip-overlap bomb gate + BiDi-Cage + Unicode Radar
│   │                                  # + hayro v0.8/0.9 (unsafe=OFF) + pulldown-cmark + wasmi v2.0.4
│   │                                  # + optional krilla PDF/A-2 export-only re-wrap
│   ├── kzn-doc-core/                  # Headless DisplayList IR, BlockEnvelope schema, WIT ABI (khazen:content@0.1),
│   │                                  # cosmic-text (HarfRust v0.16.2) + UAX #9 LRI/PDI isolates + bundled Noto Arabic
│   └── kzn-ui/                        # CPU-ONLY iced_tiny_skia (NO wgpu, NO AccessKit default, NO TUI/PTY!)
│                                      # mlock + MADV_DONTDUMP + MADV_WIPEONFORK + volatile zeroize -> _exit(0)
└── crates-phase2/                     # v0.2+: kzn-sync-blind, kzn-openssl-verifier, kzn-slint-mobile, kzn-otp-expert
```

### 3.2 Final Reconciled `v3` MVP Performance & Resource Budget

| Metric | Consensus `v3` MVP (Desktop Linux/Win/macOS) | Mobile Target (`v0.2/v1.0` Android/iOS) |
| :--- | :---: | :---: |
| **OS Isolation Topology** | **5 procs** (`kzn-ui`, `kzn-gate`, `kzn-custody-a`, `kzn-custody-b`/`oram`, `kzn-cdr` single-shot killable w/ `SECCOMP_SET_MODE_STRICT` + pre-alloc arena!) | **Android:** Main + 1 `isolatedProcess` (`UID 99xxx`, ashmem/FD). **iOS:** 1 proc + `wasmi` fault domains + SE. **Any OS + Cold Phone:** `MultiDeviceSplitBackend` QR! |
| **Binary Size (stripped w/ `-C debuginfo=0`)** | **19–28 MB** total (`iced_tiny_skia` + `cosmic-text`/`HarfRust` + `hayro` + `wasmi v2.0.4` + `aws-lc-rs` + `Noto Arabic` subset ~2 MB + `krilla` optional) | **15–24 MB** (`Slint`/native + `wasmi` + `hayro` + `aws-lc-rs`) |
| **Idle RAM (4K, Unlocked, 10k Notes)** | **`95–135 MB` peak** (`2×31.6 MiB` 4K CPU fb + `32 MiB` PDF tile LRU + `~3.4 MiB` `Z=5` stash + `~25 MiB` T3 search + app) | **`55–95 MB`** (`1080p` mobile fb + capped `24 MiB` PDF cache; safe under Android 17 LMK & iOS Jetsam!) |
| **CPU Usage (Idle / Typing)** | **`< 1%` core idle** (`Motion::None` + damage rects!) | **`< 1%` core idle** |
| **Cold Unlock (10k notes)** | **`~450–650 ms`** (`Argon2id 64 MiB, t=3, p=4` ~340 ms + T0 hybrid decaps ~2 ms + T3 seq read ~25–50 ms + paint) | **`~700–1,200 ms`** (biometric T0 unwrap + mobile ARM `Argon2id`) |
| **Tier 1 `Z=5` ORAM (`16 KiB` blocks)** | `N=1,024`: **`159.9 MiB`** disk, **`1.72 MiB` R+W/op**; `N=16,384`: **`2.50 GiB`** disk, **`2.34 MiB` R+W/op** (`~99%` net if outer-wrapped symmetric + T0/QR `THREEC-Cell`!) | Same `.kznvault` `16 MiB` segments! `Δt=5s` active (`~0.2–0.4 TiB/yr` logical) |
| **500 MB PDFs Storage & 10 MB Open I/O** | Tier 2 **`~540–640 MiB` disk**, **`~20 MiB` I/O** (`2×` decoy batch — **60×–138× less** than naive ORAM!) | Same portable `.kznvault`! |
| **100-Page PDF Open Latency** | **Page 1: `80–220 ms`** (lazy `hayro` CPU raster in killed sandbox); **scroll: 60 fps** from `32 MiB` LRU; **zero full-doc RAM blowup** | **Page 1: `180–450 ms`**; hard `2 s` / `128 MiB` kill! |
| **Air-Gap QR (`1 KiB` note, Merkle-batched)** | Mode A **`4.59 KiB`** (3–5 s scan!) / Mode B **`6.24 KiB`** (4–7 s scan) | Same `BC-UR` animated QR! |
| **SSD Wear (`kzn-metronome`, `N=1,024`, 1 hr/day)** | **`~1.08 TiB/yr`** logical at `Δt=1 s` (`<0.2%` of `600 TBW` NVMe) | **`~0.22 TiB/yr`** at `Δt=5 s` (or RAM-batched `30 s`) |

### 3.3 Final Document, BiDi, PDF, Attachment & Plugin Contract ("ye9bel tawasa3")

| Capability | Exact `v3` MVP Contract |
| :--- | :--- |
| **Markdown & Tables** | `pulldown-cmark` (`no unsafe`): CommonMark + **GFM tables, task lists, callouts, footnotes, wiki-links**. Raw HTML, inline SVG, remote `![](https://...)` auto-fetch, Mermaid JS, and TeX macros **banned**. |
| **Arabic RTL/LTR BiDi** | Logical UTF-8 only; `cosmic-text` + **`HarfRust v0.16.2`** using **bundled Noto Sans Arabic + Mono Latin** (zero untrusted fonts!). Auto `First-Strong` base dir + `LRI`/`PDI` (`U+2066..2069`) isolates around code/URLs/math/table cells ([UAX #9](https://www.unicode.org/reports/tr9/tr9-51.html)). `BiDi-Cage` strips `U+E0000..E007F`/ANSI, gates `ZWJ`/`ZWNJ` to joinable scripts, pills overrides, freezes filenames. 20-case Tunisian Arabic + Franco-Arab + French + Rust code golden CI test. |
| **CSV / Table Export** | Prefix `'` on any cell matching `^[\s]*[=+\-@\t\r]` + warning banner (kills formula injection). Default export = **UTF-8 NFC plain text** + Quarantine Diff Badge. |
| **PDF Viewing & Export** | Tier 2 encrypted chunks → single-shot `hayro` (`unsafe=OFF`, pre-alloc `128 MiB` arena, `SECCOMP_SET_MODE_STRICT`, `2 s` kill) → **pure `RGBA8` tiles** (zero `/JS`, `/GoToR`, JBIG2 RCE, embedded fonts, or ICC profiles survive!). Optional `krilla` PDF/A-2 re-wrap on **explicit Export only**. Encrypted PDFs show clear unsupported banner (defer to optional DispVM/Dangerzone helper). |
| **Attachments** | Streaming **Zip-overlap bomb gate** (max `64 MiB` compressed, `256 MiB` expanded, `10:1` overlap check); raster images decoded inside `kzn-cdr` to capped `RGBA8`. |
| **Plugins / Future Types** | Versioned `BlockEnvelope` + **`khazen:content@0.1.0` `WIT` ABI** (`decode`/`index` pure funcs — zero FS/Net/Clock/Keys!) executed inside **`wasmi v2.0.4`** (fuel + `64–128 MiB` cap, audited, zero JIT). MVP built-ins: `note.md`, `task.board`, `table.grid`, `pdf.ref`, `graph.edge`. Post-MVP `wasmi` modules: `RaTeX` math, 2D canvas, EPUB/ODF importers. *(iOS App Store builds bundle plugins statically for Guideline 2.5.2.)* |

### 3.4 Honest 12–16 Week MVP → `v1.0` Roadmap

- **Weeks 1–3 (Core Crypto & IPC):** `kzn-crypto` (`aws-lc-rs` + C90 verify lockstep, `THREEC-Cell`, `HedgeGuard-CRF`), `kzn-recovery` (`Codex32` + SHA3 commitments), `kzn-ipc` (`SF-IPC` + `Kani` proofs), `kzn-vault` (`T0–T3` + `Z=5` A/B crash-safe ring).
- **Weeks 4–6 (Sandbox, CDR & Metronome):** `kzn-metronome` (adaptive CBR + Keystroke Airlock + DP lock tail), `kzn-cdr` (`hayro` pre-alloc `SECCOMP_SET_MODE_STRICT`, `pulldown-cmark`, `BiDi-Cage`, Zip-overlap gate, `wasmi v2.0.4` ABI), `kzn-gate` + `kzn-custody-a/b`.
- **Weeks 7–10 (Zero-VRAM Arabic-First UI):** `kzn-doc-core` (`cosmic-text`/`HarfRust` + UAX #9 isolates + GFM tables/Kanban/PDF tile cache) + `kzn-ui` (`iced_tiny_skia`, `Motion::None`, damage rects, Anti-IME input, `mlock`/zeroize/`_exit(0)`), 20-case Arabic/BiDi pixel CI suite.
- **Weeks 11–12 (MVP Alpha Hardening):** Reproducible build harness (2 builders, no `strip`), `CODEOWNERS` AI-config lock, offline diff-fuzzing (`hayro`/`kzn-cell`/`kzn-oram-store`), `BC-UR` QR `4.59 KiB` test, **`v0.1` Desktop + Live-USB Alpha Release!**
- **Weeks 13–16 (`v0.2`–`v1.0` Extensions):** `OpenSSL 3.5.10` dual-vendor verify + quarterly `mrustc` DDC release, `Split-Silicon` opt-in Tier 0+1 phone custody app (`Slint` + Android `isolatedProcess` + iOS `wasmi`), `kzn-sync-blind` constant-rate sync, `RaTeX` math module, optional `krilla` PDF/A-2 export, and independent audit prep.

---

## 4. New Round 2 Verified Canonical Sources
*(All Round 1 sources carry forward from `r1_arch.md`, `r1_crypto.md`, `r1_security.md`, `r1_ai.md`.)*

- [`iced-rs/iced` (`iced_tiny_skia`)](https://github.com/iced-rs/iced) · [Sniffnet `ICED_BACKEND=tiny-skia` (Dec 2026)](https://www.opensourcealternatives.to/item/sniffnet) · [ReShiki CPU-Only Windows Tiny-Skia Test (Oct 2026)](https://github.com/Ameyanagi/ReShiki/blob/main/docs/changes/release-0.12.0-windows-security.md) · [`oryxis` `vello_cpu` Software Backend](https://github.com/wilsonglasser/oryxis/blob/main/CHANGELOG.md) · [`denise-winit` (`softbuffer` 48.8% vs `<1%` idle damage-rect, Nov 2026)](https://lib.rs/crates/denise-winit) · [`HarfRust v0.16.2` on Lib.rs (Dec 2026)](https://lib.rs/text-processing) · [`wasmi` v2.0.4 (Audited, Fuel, `no_std`, Dec 2026)](https://crates.io/crates/wasmi) · [`seccomp(2)` (`SECCOMP_SET_MODE_STRICT`, Dec 13, 2026)](https://man7.org/linux/man-pages/man2/seccomp.2.html) · [WikiLinux `seccomp` Guide](https://wikilinux.org/page/seccomp/) · [`LaurenzV/krilla` PDF Writer](https://github.com/LaurenzV/krilla) · [`thepowersgang/mrustc`](https://github.com/thepowersgang/mrustc/blob/master/README.md) · [OpenSSL 3.5 LTS Releases](https://openssl-library.org/source/old/3.5/)
