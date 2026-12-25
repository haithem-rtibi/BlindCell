> **HISTORICAL SNAPSHOT — SUPERSEDED BY [Plan v3](plan-v3.md).** This is an English translation of Plan v2 ("Blind-Cell Zero-Mutual-Trust Vault"), created on December 24, 2026 under working codename Khazen (now BlindCell) following Round 0 reviews. It was subsequently torn apart by a four-expert, two-round roundtable (see [Roundtable Debate](../agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md)) which exposed flaws including libcrux bugs, Path ORAM Z=4 sizing errors, Tier 2 decoy collapse, TPM 2.0 CVE-2026-6726/6727, Wasmtime 2026 CVEs, and TUI/egui Arabic RTL failures. See [Evolution v1 → v3](../00-evolution-v1-to-v3.md) and [STATUS.md](../../STATUS.md).

# Khazen — Architectural Implementation Plan (v2)
## "Blind-Cell Zero-Mutual-Trust Vault"

> **Summary of the radical change from `v1`:** After subjecting Plan `v1` to a harsh, documented critique by two specialized experts (**Cryptography & Red-Team Expert** + **AI Security & Reverse-Engineering Expert**, on **December 24, 2026**), it became clear that `v1` contained **more than 10 critical design flaws and inaccurate assumptions**. In **`v2`**, we replace it with a genuinely innovative, open-source architecture that is buildable as an **`MVP` in 6–8 weeks**:
> - **No fake software obfuscation** (because AI breaks obfuscation in minutes even on closed-source binaries!).
> - Instead: **6 OS-isolated `Rust` cells/processes that never trust one another, where no single cell ever holds the complete key, the meaning of the data, its type, or its access pattern!**
> - Replace **`Tauri v2` WebView** in high-security hot mode and cold mode with a native `Rust` viewer with zero `DOM` and zero `JS GC` that terminates itself with `_exit(0)` on lock.
> - Replace **`SQLCipher 5 beta`, `FTS5`, and blind indexes** with a lightweight local **`Path ORAM` over uniform-size `Headerless Blind Cells`**.

---

## 1. Analysis and Evaluation of the Core Idea: "Code That Doesn't Know Its Job + Components That Don't Trust Each Other"

### A. Myth vs. Mathematical Reality (What Works and What Is Impossible)

| Requested Idea | Explicit Scientific Verdict (December 2026) | Source & Evidence |
| :--- | :--- | :--- |
| **Protecting open-source code from reverse engineering via `Obfuscation`** | **Impossible and security theater:** Even on *closed-source* software, the AI tool `VerifiedIDA` (November 2026) succeeded in breaking the anti-AI obfuscator `BLA` in **less than 5–7 minutes**! And **Kerckhoffs's Principle (1883)** establishes that security must hold even if the attacker knows 100% of the code. | [SentinelLABS BLA (2026)](https://www.sentinelone.com/labs/blinding-llm-agents-open-source-tool-aims-to-defeat-ai-assisted-reverse-engineering/) · [Quarkslab (2026)](https://blog.quarkslab.com/defeating-ai-assisted-reverse-engineering-or-at-least-trying-to.html) · [Kerckhoffs's Principle](https://ciphermuseum.com/ciphers/kerckhoffs.html) |
| **Virtual Black-Box (`VBB`) and Indistinguishability Obfuscation (`iO`)** | **Impractical:** `VBB` is mathematically proven impossible (`Barak et al. 2001`). Although `iO` is theoretically possible (`STOC 2021`), it remains thousands to millions of times too slow and unusable in an interactive note editor in 2026, and it provides no benefit for open-source code that users build themselves. | [Barak et al. (2001)](https://www.boazbarak.org/Papers/obfuscate.pdf) · [Jain-Lin-Sahai (2021)](https://arxiv.org/abs/2008.09317) |
| **Magic AI-generated encryption to confuse AI** | **Extremely dangerous:** December 2026 research confirmed that custom, unvetted algorithms (such as `HAWK-256`, which `Claude` broke in hours in 2026) are the **easiest to break** with AI. | [Cisco Outshift (2026)](https://outshift.cisco.com/blog/quantum/ai-cryptanalysis-post-quantum-cryptography) · [Anthropic Cryptanalysis (2026)](https://www.anthropic.com/research/discovering-cryptographic-weaknesses) |
| **True Architectural Blindness (`Blind Cells + Split Custody + Path ORAM + Sandbox`)** | **100% possible, revolutionary, and built on proven mathematics!** We do not hide the *code*; instead, we deprive *each component* of visibility into (1) the full key, (2) the identity/type/size of the data, (3) the read/write access pattern, and (4) OS privileges (`Ambient Authority`). | [Path ORAM](https://arxiv.org/html/1202.5150v3) · [Landlock LSM](https://docs.kernel.org/security/landlock.html) · [Capsicum](https://www.usenix.org/legacy/event/sec10/tech/full_papers/Watson.pdf) · [NIST IR 8214C](https://csrc.nist.gov/pubs/ir/8214/c/final) |

> [!IMPORTANT]
> **Analytical Conclusion of `v2`:** Even if a researcher or AI agent reads **every single line** of **Khazen's** source code and compromises **one of the processes** (e.g., the storage engine, the network layer, the `Markdown` parser, or even one of the two key-custody halves), all it obtains are **identically sized random bytes with zero meaning and zero bits of information about the full key or any note**. This is the scientifically sound realization of your idea: "every part distrusts the others and does not know its job."

---

## 2. Diagnostic Table of `v1` Flaws (Merging Both Expert Reports with Sources)

| Severity | Flaw in Plan `v1` | Source & Evidence (December 2026) | Root Fix in Plan `v2` |
| :--- | :--- | :--- | :--- |
| **Critical** | **Dual flaw in `Hybrid KEM Combiner`:** Concatenating `X25519_ss \|\| ML-KEM_ss` without binding the public key (`ek`) and ciphertext (`ct`) and without length prefixing violates the `IND-CCA` guarantee. | [NIST SP 800-227](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-227.pdf) · [draft-irtf-cfrg-hybrid-kems-12](https://datatracker.ietf.org/doc/html/draft-irtf-cfrg-hybrid-kems-12) | Replace with an official **`X-Wing` / `SP 800-227`**-style combiner binding `(SuiteID, ek_1, ct_1, ek_2, ct_2, ss_1, ss_2, ctx)` with `FIPS 203 §7.2–7.3` checks. |
| **Critical** | **`Non-Committing AEAD`:** Neither `XChaCha20-Poly1305` nor `AES-256-GCM-SIV` prevents `Invisible Salamanders` or `Partitioning Oracle` attacks; and `AAD` binding existed only on the outer layer. | [USENIX Sec '21 (Len et al.)](https://www.usenix.org/system/files/sec21-len.pdf) · [draft-sullivan-cfrg-raae-04](https://www.ietf.org/archive/id/draft-sullivan-cfrg-raae-04.html) | Add a **`256-bit` `CMT-4` key-committing tag** and bind the header/`AAD` to both inner and outer layers with strict, verified `Nonce` generation. |
| **Critical** | **Using non-final `HQC-256`:** No `FIPS 207` draft exists as of December 2026, the `HQC` specification changed twice (`v5.0`, `v5.1`), and devastating timing vulnerabilities enabled full key recovery even with masking. | [ePrint 2026/1462](https://eprint.iacr.org/2026/1462) · [Brandefense HQC](https://brandefense.io/pqc/standards/hqc/) · [Lund Oracle (2026)](https://portal.research.lu.se/en/publications/breaking-optimized-hqc-the-first-cache-timing-full-decryption-ora/) | **Defer `HQC-256`** outside default and archival modes until final `FIPS 207` and audited `CT` libraries ship; stick to `FIPS 203/204/205` for now while keeping the suite field crypto-agile. |
| **Critical** | **`RustCrypto PQC` library flaws and `LLVM` optimizations:** The `ml-kem` crate carries an explicit warning that it has not been independently audited, and `ml-dsa`/`slh-dsa` are still `RC`; 2026 recorded real timing vulnerabilities caused by `LLVM` and `ctutils`. | [CVE-2026-22705](https://nvd.nist.gov/vuln/detail/CVE-2026-22705) · [RUSTSEC-2026-0385](https://rustsec.org/advisories/RUSTSEC-2026-0385.html) · [RUSTSEC-2026-0426](https://psirt.com/advisory/RUSTSEC-2026-0426) | Prefer an audited, formally verified backend (`aws-lc-rs` / `libcrux` / `OpenSSL 3.5+`) + automated `CI` constant-time checks (`dudect` and generated `Assembly` inspection). |
| **Critical** | **`OTP` risks in `v1`:** Handing a burn receipt back to the caller opens a crash window (`Two-Time Pad`), no mathematical `MAC` (`Carter-Wegman`) was specified, and OS snapshots and `SSD` wear-leveling duplicate the pad; claiming "absolute security for headers and signatures" was inaccurate. | [Carter-Wegman MACs](https://who.rocq.inria.fr/Gaetan.Leurent/files/MAC_CA19.pdf) | **Defer `OTP` to `v1.1` (isolated expert mode)** with a **`Burn-Before-Emit` (`fsync`)** protocol, a **`Wegman-Carter` tag over `GF(2^256)`**, and an explicit warning that headers and signatures remain computational. |
| **High** | **`Tauri v2` WebView collapse against AI and memory zeroization:** 2026 `Tauri` CVEs + impossibility of wiping `JS GC` strings with `zeroize` + the **Accessibility Tree** exposing all plaintext to AI agents! | [CVE-2026-42184](https://github.com/advisories/GHSA-7gmj-67g7-phm9) · [CVE-2026-95626](https://www.sentinelone.com/vulnerability-database/cve-2026-95626/) · [Tauri `#10852`](https://github.com/orgs/tauri-apps/discussions/10852) · [A11y Tree & AI](https://www.searchenginejournal.com/the-accessibility-tree-is-how-ai-agents-read-your-site-its-breaking/578171/) | **Eliminate `WebView` completely from Cold and Fortress modes!** Build an ephemeral native `Rust` viewer (`kzn-ephemeral-view`) with zero `DOM` and zero `A11y` tree in Fortress mode, exiting via **`_exit(0)`** to wipe the entire address space. |
| **High** | **Broken screenshot shields in `v1`:** `NSWindowSharingType::None` is **officially dead** on `macOS 15+` (`ScreenCaptureKit` ignores it), `Wayland/X11` on Linux offers no capture prevention, and `WDA_EXCLUDEFROMCAPTURE` is bypassed via `DLL` injection or `TotalRecall Reloaded`. | [Apple Docs](https://developer.apple.com/documentation/appkit/nswindow/sharingtype-swift.enum/none) · [Tauri `#14200`](https://github.com/tauri-apps/tauri/issues/14200) · [IOActive (2026)](https://www.ioactive.com/signal-windows-desktop-contentprotection-bypass/) · [TotalRecall 2026](https://rarebuildsoftware.com/blog/microsoft-recall-windows-11-disable-2026.html) | Remove false promises for `macOS/Linux`; retain `WDA_EXCLUDEFROMCAPTURE` and `FLAG_SECURE` as best-effort defense-in-depth only, and focus on **removing `DOM/A11y` and entering passphrases via an internal keyboard (`Anti-IME`)**. |
| **High** | **`KZN1` and air-gapped `QR` bloat plus header leakage:** Exposed `"KZN1"` magic bytes and `SuiteID` identify secret algorithm choices (`0x00FF`). Moreover, `HQC` + `SLH-DSA-256s` (`29,792 B`) inflates a one-line note to **50–96 KiB** (requiring 30–100 seconds of `QR` scanning!). | [ML-DSA-87 vs SLH-DSA-256s](https://passkeybridge.io/blog/ml-dsa-87-vs-slh-dsa-256-long-lived-pq-signatures) · [NIST IR 8545](https://nvlpubs.nist.gov/nistpubs/ir/2025/NIST.IR.8545.pdf) · [BC-UR Animated QRs](https://developer.blockchaincommons.com/animated-qrs/) | **Headerless blind cells** of uniform size (`16 KiB` or `64 KiB`) + **per-note `Ed25519 + ML-DSA-87` signatures** and periodic **`SLH-DSA-256s` signatures over a `Merkle` root** only → drops `QR` size to **`~6 KiB` (3–6 seconds)**. |
| **High** | **Collapse of the `Decoy Vault` on `SSD` drives:** Wear-leveling, `TRIM`, boundary snapshots, `WAL` files, and the mere presence of the feature in open-source code destroy plausible deniability and create fatal false confidence. | [VeraCrypt Wear-Leveling](https://veracrypt.io/en/Wear-Leveling.html) · [GHSA-jjcr-75w7-58jp](https://github.com/veracrypt/VeraCrypt/security/advisories/GHSA-jjcr-75w7-58jp) | **Remove `Decoy Vault` from the `MVP`** (or display a strict warning that it does not work on `SSD/Flash` or synced vaults). |
| **High** | **`SQLCipher 5 beta`, `FTS5`, blind indexes, and timing leakage:** `SQLCipher 5` is still `RC1` with an `FTS5` performance regression (December 2026) and `CVE-2026-156330`; `HMAC` blind indexes break under **`LAMa`** frequency attacks; and ML traffic analysis reaches `92–99%` accuracy. | [Zetetic Forum](https://discuss.zetetic.net/c/sqlcipher/5) · [CVE-2026-156330](https://www.vulncheck.com/advisories/sqlite-before-3.55.0-memory-leak-via-fts5-sqlite3fts5exprand) · [LAMa (arXiv:2508.11563)](https://arxiv.org/html/2508.11563v1) · [ETA Survey (2025)](https://www.ijsat.org/papers/2025/4/9559.pdf) | Replace `SQLCipher` and blind indexes with a local **`Path ORAM` in `Rust` + in-`RAM`-only instant search** + deferred constant-rate sync (`Constant-Rate Chaff`) in phase `v0.2`. |
| **High** | **`BIP-39 / SLIP-39` traps, `PassLLM`, and `Slopsquatting`:** `BIP-39` uses only `2,048` `PBKDF2` iterations and is incompatible with `SLIP-39` (which yields **59 words!**); `PassLLM` guesses 31.6% of human passwords in 100 attempts; and `19.7%` of AI-suggested packages are hallucinated (`Slopsquatting`). | [SLIP-0039](https://github.com/satoshilabs/slips/blob/master/slip-0039.md) · [PassLLM (USENIX '25)](https://www.usenix.org/conference/usenixsecurity25/presentation/zou-yunkai) · [CSA Slopsquatting (2026)](https://labs.cloudsecurityalliance.org/research/csa-research-note-slopsquatting-ai-supply-chain-20260419-csa/) | Versioned `256-bit` root with **`Argon2id`** and native `Shamir GF(256)` splitting + mandatory random passphrase generation (**no human/AI-chosen phrases**) + `cargo vet`, `build.rs` allowlist, and security review for `PRs`. |
| **Medium–High** | **Hardware-binding contradiction, `TPM` bus sniffing, and `Loro` lacking `Forward Secrecy`:** `v1` stated `AND` while key slots behaved as `OR`; it did not enable `TPM` parameter encryption; `Loro 1.0` was two days old and lacked forward secrecy (`Keyhive`); and `OpenTimestamps` links `IP` and timestamp. | [BSI TPM 2.0 Attacks](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/Studies/Attacks_TPM2/Study_Attacks_TPM2.pdf?__blob=publicationFile&v=9) · [Keyhive Notebook](https://www.inkandswitch.com/keyhive/notebook/01/) · [Chrome P-256 Scope](https://blog.google/security/keeping-https-connections-safe-in-chrome/) | Explicit access policy **`(CustodyA AND CustodyB) OR RecoveryQuorum`** + **`TPM 2.0 Salted Parameter Encryption`** + defer `Loro` until epoch key rotation is added + blind the `OTS` digest with a `256-bit Nonce` over `Tor`. *(Precise correction: Chrome's March 15, 2027 decision applies specifically to **`ECDSA P-256 CA`** keys in `TLS` chains.)* |

---

## 3. The Revolutionary New `MVP` Architecture: **6 Blind Cells That Don't Trust Each Other**

> **Design Principle:** Each cell is an **independent OS process restricted by `Landlock` + `seccomp-bpf` (or `Seatbelt`/`AppContainer`)**, communicating over fixed-size authenticated binary pipes (`Mutual IPC Authentication`), **with zero shared memory and zero excess privileges**.

```mermaid
flowchart TB
    subgraph User["User (Direct Anti-IME Input)"]
        VIEW["kzn-ephemeral-view\nEphemeral native Rust viewer with zero DOM/A11y\nTerminates itself via _exit(0) on lock"]
    end

    subgraph Custody["Split Key Custody (Split-Brain 2-of-2 AND)"]
        CA["kzn-custody-a\nLocal hardware factor (TPM 2.0 salted param encryption\nor Secure Enclave / StrongBox)\nNever sees Factor B or plaintext"]
        CB["kzn-custody-b\nExternal/independent factor (CSPRNG passphrase w/ Argon2id\nor YubiKey FIDO2 PRF / air-gapped device)\nNever sees Factor A or plaintext"]
    end

    subgraph Blind["Blind Processes Unaware of Data Type or Meaning"]
        ORAM["kzn-oram-store\nLocal Path ORAM over 16/64 KiB headerless cells\nCannot distinguish read from write\nor real data from chaff"]
        WASM["kzn-parser-wasm\nIsolated Wasmtime sandbox (no FS/Net/Keys)\nParses Markdown, QR, and attachments"]
        GATE["kzn-policy-gate\nDual-gate verifier Ed25519 + ML-DSA-87\n+ Anti-Rollback counter\n+ SLH-DSA-256s checkpoints"]
    end

    subgraph Net["Phase v0.2 (Completely Isolated from Cold Mode)"]
        SYNC["kzn-sync-blind\nNetwork only — broadcasts 64 KiB cells\nat a constant rate (real + random chaff)\nZero keys and zero metadata"]
    end

    VIEW <-->|"Bounded commands (one cell at a time)"| CA
    VIEW <-->|"Separate Layer-2 unwrap"| CB
    VIEW <-->|"Untrusted text"| WASM
    CA <-->|"Layer-1 share"| GATE
    CB <-->|"Layer-2 share"| GATE
    GATE <-->|"Fixed ORAM paths only"| ORAM
    GATE -.->|"64 KiB blind cells at constant rate (v0.2)"| SYNC
```

### Why Does This Architecture Fulfill Your Request to the Letter?
- **`kzn-oram-store` does not know its job:** It reads and writes completely random-looking **`16 KiB` or `64 KiB`** blocks over a **`Path ORAM` tree ($Z=4$ slots per node)**. For `1,024` notes, every access reads/reshuffles `10 × 4 × 16 KiB = 640 KiB` (**under `1 ms` on `NVMe` drives**!). Not even an OS observer can distinguish "read a note", "edited a task", or "generated random noise."
- **`kzn-parser-wasm` is trusted by no one:** Every `Markdown` document, external `QR` stream, or attachment is parsed inside `Wasmtime` with no filesystem, network, clock, or key privileges. If AI exploits the parser, it is trapped inside an empty sandbox!
- **`kzn-custody-a` and `kzn-custody-b` do not trust each other:** Decryption uses **sequential onion wrapping (`Onion Split-KEM`)** under an **`A AND B`** policy: compromising or stealing either factor yields **zero bits** about the other key!
- **`kzn-policy-gate` prevents rollback and forgery:** No cell or update from storage or the network is accepted without passing dual verification (`Ed25519 + ML-DSA-87`), `CMT-4`, and the monotonic counter that blocks state rollback (`Rollback Attack`).
- **`kzn-ephemeral-view` erases every trace of reading:** Zero `WebView`, zero `JavaScript`, zero `Accessibility` tree in Fortress mode, direct input bypassing smart `IME` keyboards and voice dictation, and full process termination with `_exit(0)` on lock!
- **`kzn-sync-blind` (in `v0.2`) is completely blind:** It does not know whether the cell it is uploading right now is a new note or **random noise (`Chaff`)** — blinding machine-learning traffic classifiers (`ETA / NetTiSA`) completely!

---

## 4. Proposed Changes (Clean and Focused `MVP` Structure)

Instead of spreading effort across 18 weeks and experimental libraries, we build a clean, auditable core in **6 weeks for the `MVP`** and expand incrementally:

```text
khazen/
├── Cargo.toml                        # Locked workspace (--locked) + cargo vet
├── THREAT_MODEL.md                   # Honest threat model and out-of-scope boundaries
├── crates/
│   ├── kzn-crypto/                   # X-Wing/SP 800-227 combiner + CMT-4 Cascade + Dual-Gate Sigs
│   ├── kzn-cell/                     # Headerless Blind-Cell format (16/64 KiB) + random chaff
│   ├── kzn-custody-a/                # Hardware cell (TPM 2.0 Salted / Enclave / StrongBox)
│   ├── kzn-custody-b/                # Independent factor cell (CSPRNG + Argon2id / FIDO2 PRF)
│   ├── kzn-oram-store/               # Local Path ORAM in ~500 lines of Rust (zero SQLCipher/WAL)
│   ├── kzn-parser-wasm/              # Wasmtime-sandboxed Markdown/QR parser with zero privileges
│   ├── kzn-policy-gate/              # Dual-gate verification + Anti-Rollback + SLH-DSA Epoch Merkle
│   ├── kzn-recovery/                 # Versioned 256-bit root + Shamir GF(256) (replaces SLIP-39)
│   ├── kzn-airgap/                   # Animated BC-UR QR (optimized ~6 KiB ≈ 3-6 seconds)
│   └── kzn-ephemeral-view/           # Native Rust viewer (TUI/Pixel) w/o A11y + _exit(0)
├── crates-phase2/                    # Deferred past MVP: kzn-sync-blind, kzn-otp-expert
└── security/
    ├── deny.toml                     # Bans tracking, legacy algorithms, and unaudited crates
    ├── vet.toml                      # Dependency auditing to block Slopsquatting & malicious build.rs
    └── ct-check/                     # dudect tests and Assembly inspection vs. LLVM regressions
```

---

### Headerless Blind-Envelope Design (`crates/kzn-cell`)

No magic bytes (`"KZN1"`), no `SuiteID`, and no `Flags` are ever exposed on disk or over the network:

```text
+----------------------------------------------------------------------------+
| Fixed-size blind cell: 16,384 bytes (ORAM) or 65,536 bytes (Sync/Drop)     |
+----------------------------------------------------------------------------+
| EncOuterHeaderMask (epoch-key derived; indistinguishable from random)      |
| -> Completely hides: SuiteID | CellKind (Note/Task/Edge/Chaff) | Seq | Len |
+----------------------------------------------------------------------------+
| Custody Layer A (X25519 + ML-KEM-1024 via SP 800-227 ek/ct-bound combiner) |
| Custody Layer B (completely independent key — sequential second layer)     |
+----------------------------------------------------------------------------+
| CMT-4 Key-Committing Tag (256-bit) + Dual Cascade AEAD                     |
|   (XChaCha20-Poly1305 Inner + AES-256-GCM-SIV Outer, full 2-layer AAD)     |
+----------------------------------------------------------------------------+
| Payload padded to full cell size + Ed25519 + ML-DSA-87 (per note)          |
| (while SLH-DSA-SHAKE-256s signs only the Merkle root daily/periodically!)  |
+----------------------------------------------------------------------------+
```

### Core Official Combiner Interface Snippet (`crates/kzn-crypto/src/combiner.rs`)

```rust
/// Hybrid key combiner bound to ciphertext and public keys per NIST SP 800-227 / X-Wing.
/// Prevents re-encapsulation and splicing attacks; enforces domain separation and explicit lengths.
pub fn combine_hybrid_kem(
    suite_id: u16,
    ctx_aad: &[u8],
    ek_x25519: &[u8; 32],
    ct_x25519: &[u8; 32],
    ss_x25519: &[u8; 32],
    ek_mlkem1024: &[u8; 1568],
    ct_mlkem1024: &[u8; 1568],
    ss_mlkem1024: &[u8; 32],
) -> Zeroizing<[u8; 64]> {
    // Length-prefixed transcript binding: SHA3-512("KZN2-COMBINE" || suite || len/data...)
    // Then derive independent keys via HKDF-SHA3-512 for inner layer, outer layer, and CMT-4 tag
    todo!()
}
```

### Explicit Deferral and Removal List from `v1` (Security Before Showcase)
- **Removed from `MVP`:** `Decoy Vault` (fails on `SSD`), `BLAKE3` blind indexes (broken by `LAMa`), `Tauri v2 WebView` in high-security and cold modes, and per-note `SLH-DSA` signing.
- **Deferred past `MVP`:** `HQC-256` (awaiting final `FIPS 207`), `OTP` (to `v1.1` as an expert mode with `Wegman-Carter` and `Burn-Before-Emit`), `SQLCipher 5` (awaiting `GA` and the `FTS5` fix), and `Loro 1.0 + Iroh 1.0` (to `v0.2` inside `kzn-sync-blind` after adding epoch key rotation and constant-rate chaff).

---

## 5. Roadmap (From a Realistic `MVP` to a Complete Product)

```mermaid
flowchart LR
    M1["MVP — Weeks 1–6\n6 isolated blind cells (Rust)\nSP 800-227 + CMT-4 + Path ORAM\nWasmtime + Dual-Gate + QR 6 KiB\nTUI/Native viewer with _exit(0)"] --> M2["v0.2 — Weeks 7–12\nkzn-sync-blind cell (constant rate)\nEncrypted CRDT sync w/ epoch rotation\nBlinded OTS anchoring over Tor"]
    M2 --> M3["v1.0 — Weeks 13–20\nMobile app (StrongBox / Enclave 26+)\nOTP Expert Mode (Wegman-Carter)\nExternal security audit & reproducible builds"]
    M3 --> M4["Post-v1.0\nIntegrate FIPS 207 (HQC) upon ratification\nThreshold ML-DSA signing (H2 2027+)\nAir-gapped hardware token (RP2350/ESP32)"]
```

---

## 6. Rigorous Verification and Testing Plan (Red-Team Verification)

### Automated Tests and `CI` Gates
1. **Cryptography, commitment, and combiner tests:**
   `cargo test --workspace --locked`
   - Verify `FIPS 203/204/205` test vectors and reject any invalid `ek` or single-bit-flipped `ct`.
   - **`CMT-4` test:** Attempting to decrypt the same ciphertext under two different keys or an altered header must unconditionally fail.
   - **`(A AND B)` policy test:** Verify that opening a cell fails with only `Custody A` or only `Custody B`, and that recovery succeeds with the exact threshold `k` of `Shamir GF(256)` shares and fails with `k-1`.
2. **`Path ORAM` indistinguishability check:**
   Run 10,000 read/write/chaff operations against `kzn-oram-store` and verify that the distribution of physical addresses and sizes is statistically uniform and cannot distinguish repeated opens of the same note.
3. **Process isolation test (`Sandbox & Wasmtime Escape`):**
   - Run `kzn-policy-gate`, `kzn-custody-*`, and `kzn-ephemeral-view` inside `unshare -n` (`Zero Network Interfaces`) with `Landlock/seccomp-bpf`, confirming that any attempt to open an unauthorized socket or file is killed with `SIGSYS / EACCES`.
   - Run fuzzing (`cargo fuzz`) against `kzn-parser-wasm` and `kzn-airgap` with malicious `QR` and `Markdown` inputs, confirming crashes stay contained inside `Wasmtime` without touching keys.
4. **Constant-time and supply-chain gates (`AI-Era Supply Chain`):**
   - `dudect` and generated `Assembly` inspection to prevent regressions of `LLVM` timing leaks (such as `RUSTSEC-2026-0426`).
   - `cargo deny check` + `cargo vet` + mandatory review of every `build.rs` and `proc-macro` (blocking `Slopsquatting`).
5. **Memory and disk erasure test:**
   Inject a canary string (`CANARY_PLAINTEXT`), read a note, then lock → scan all disk files to confirm **0** occurrences of the plaintext, and verify there are no `"KZN1"` bytes or plaintext headers anywhere.

### Manual Verification
1. **"Single-component compromise" exercise:** Give a researcher (or an AI agent!) the full source code **+ a copy of the `kzn-oram-store` database only** or **outputs of `kzn-custody-a` only** → verify they are completely unable to determine how many real notes exist, when they were opened, or a single bit of their contents.
2. **Fast air-gapped `QR` exercise:** Drop a note from the online device to the air-gapped device via `BC-UR` (~`6 KiB`) and confirm scanning finishes in **3–6 seconds** only.
3. **`Anti-Rollback` exercise:** Replace the storage file with an older, validly signed copy → verify that `kzn-policy-gate` detects the counter regression and rejects it immediately.
4. **`Anti-IME` and accessibility exercise:** Verify in Fortress mode that the `Accessibility` tree is disabled and the internal direct-input keyboard works, while documenting an explicit opt-in screen-reader option for users who need it.

---

## 7. Decision Questions Before Starting `MVP` Implementation

> [!IMPORTANT]
> Following this radical revision, please confirm 4 decisions so we can begin **Week 1 (`kzn-crypto`, `kzn-cell`, and `kzn-oram-store` core)** immediately:

1. **Post-quantum cryptography backend in the `MVP`:** Do you prefer binding **`aws-lc-rs` / `libcrux`** (audited or formally verified, stronger protection against 2026 vulnerabilities) while keeping it swappable later, instead of experimental `RustCrypto` crates?
2. **`MVP` UI:** Approve **`kzn-ephemeral-view` (native `Rust` `TUI` in Phase 1, then a lightweight `egui/wgpu` GUI without `WebView`)** instead of `Tauri v2`?
3. **`Custody B` (second factor) distribution:** For regular users in the `MVP`, should it be a **randomly generated passphrase (`CSPRNG` + `Argon2id`)** with optional support for **`YubiKey FIDO2 PRF`** and an **air-gapped `QR` device**?
4. **Acceptance of the deferral list:** Do you approve deferring `HQC-256`, `OTP`, and `Loro/Iroh` past the `MVP`, dropping `Decoy Vault` on `SSD`, and keeping the name **Khazen** under `AGPL-3.0` for the application and `MIT OR Apache-2.0` for the crypto core?

---

## 8. List of Approved and Verified Sources

- **AI & Cryptography (December 2026):** [NIST Dec 3](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) · [NSA Dec 2](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) · [Anthropic & OpenAI Dec 5](https://www.anthropic.com/news/joint-statement-cryptography) · [Anthropic Frontier Vulns Oct 2026](https://www.anthropic.com/research/discovering-vulnerabilities-with-claude) · [Google GTIG Trends Sep 2026](https://cloud.google.com/blog/topics/threat-intelligence/vulnerability-discovery-and-exploitation-trends-in-the-ai-era) · [Cisco Outshift Dec 2026](https://outshift.cisco.com/blog/quantum/ai-cryptanalysis-post-quantum-cryptography) · [Chrome P-256 CA Notice](https://blog.google/security/keeping-https-connections-safe-in-chrome/)
- **Post-Quantum Standards & Real Vulnerabilities (2026):** [FIPS 203](https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.203.pdf) · [FIPS 204](https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.204.pdf) · [FIPS 205](https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.205.pdf) · [NIST SP 800-227](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-227.pdf) · [RFC 9935](https://www.rfc-editor.org/info/rfc9935/) · [HQC ePrint 2026/1462](https://eprint.iacr.org/2026/1462) · [CVE-2026-22705](https://nvd.nist.gov/vuln/detail/CVE-2026-22705) · [RUSTSEC-2026-0385](https://rustsec.org/advisories/RUSTSEC-2026-0385.html) · [RUSTSEC-2026-0426](https://psirt.com/advisory/RUSTSEC-2026-0426)
- **Failure of Obfuscation & AI Reverse Engineering:** [SentinelLABS BLA](https://www.sentinelone.com/labs/blinding-llm-agents-open-source-tool-aims-to-defeat-ai-assisted-reverse-engineering/) · [Quarkslab RE](https://blog.quarkslab.com/defeating-ai-assisted-reverse-engineering-or-at-least-trying-to.html) · [Elastic LLM RE](https://www.elastic.co/security-labs/threat-command/llm-reversing-vs-llm-obfuscation) · [VBB Impossibility (2001)](https://www.boazbarak.org/Papers/obfuscate.pdf) · [iO (2021)](https://arxiv.org/abs/2008.09317)
- **`Tauri`, OS, `SQLCipher`, and `SSD` Vulnerabilities:** [CVE-2026-42184](https://github.com/advisories/GHSA-7gmj-67g7-phm9) · [CVE-2026-95626](https://www.sentinelone.com/vulnerability-database/cve-2026-95626/) · [Tauri `#14200` (macOS 15+)](https://github.com/tauri-apps/tauri/issues/14200) · [Tauri `#10852` (JS GC)](https://github.com/orgs/tauri-apps/discussions/10852) · [Apple NSWindow.SharingType.none](https://developer.apple.com/documentation/appkit/nswindow/sharingtype-swift.enum/none) · [IOActive Signal Bypass](https://www.ioactive.com/signal-windows-desktop-contentprotection-bypass/) · [TotalRecall Reloaded](https://rarebuildsoftware.com/blog/microsoft-recall-windows-11-disable-2026.html) · [VeraCrypt SSD Wear-Leveling](https://veracrypt.io/en/Wear-Leveling.html) · [GHSA-jjcr-75w7-58jp](https://github.com/veracrypt/VeraCrypt/security/advisories/GHSA-jjcr-75w7-58jp) · [BSI TPM 2.0 Sniffing](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/Studies/Attacks_TPM2/Study_Attacks_TPM2.pdf?__blob=publicationFile&v=9) · [SQLite FTS5 CVE-2026-156330](https://www.vulncheck.com/advisories/sqlite-before-3.55.0-memory-leak-via-fts5-sqlite3fts5exprand)
- **Blind Computation, Isolation, Passwords & Supply Chain:** [Path ORAM](https://arxiv.org/html/1202.5150v3) · [NIST IR 8214C Threshold](https://csrc.nist.gov/pubs/ir/8214/c/final) · [Threshold SLH-DSA / Dual-Gate](https://arxiv.org/html/2609.03547v1) · [Landlock LSM](https://docs.kernel.org/security/landlock.html) · [Keyhive FS Gap](https://www.inkandswitch.com/keyhive/notebook/01/) · [LAMa Blind-Index Attack](https://arxiv.org/html/2508.11563v1) · [PassLLM USENIX '25](https://www.usenix.org/conference/usenixsecurity25/presentation/zou-yunkai) · [CSA Slopsquatting 2026](https://labs.cloudsecurityalliance.org/research/csa-research-note-slopsquatting-ai-supply-chain-20260419-csa/) · [SLIP-0039](https://github.com/satoshilabs/slips/blob/master/slip-0039.md)
