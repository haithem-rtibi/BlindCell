# Khazen — Implementation Plan for a Post-Quantum, AI-Resistant Encrypted Notes and Tasks App

> **HISTORICAL SNAPSHOT — SUPERSEDED BY [Plan v3](plan-v3.md).** This is an English translation of the initial v1 draft created on December 24, 2026 under the original working codename Khazen (renamed to BlindCell for publication). Multiple designs below (including Tauri v2 WebView, HQC-256 in production archives, SSD Decoy Vaults, SQLCipher 5 beta, unaudited RustCrypto PQC crates, and incomplete OTP/combiner specs) were intentionally replaced after Round 0 and Rounds 1–2 adversarial reviews. See [Evolution v1 → v3](../00-evolution-v1-to-v3.md) and [STATUS.md](../../STATUS.md).

> **Quick Executive Summary:** **Khazen** combines four technical pillars in a single **Open Source** product with **Zero Telemetry**:
> 1. **Wallet Architecture:** A master recovery phrase, an online **Hot** vault, a fully air-gapped **Cold** vault, and split backups (**SLIP-39 Shamir**).
> 2. **Blockchain-Like Verification Ledger (Local Merkle-DAG):** A signed hash chain (*Proof-of-Thought*) proving ownership and timestamps of ideas without placing any private data on a public blockchain.
> 3. **AI-Era & Post-Quantum Cryptography (December 2026 Standards):** Multi-math-family hybrid encryption (`X25519 + ML-KEM-1024 + HQC-256`) + cascaded dual symmetric encryption (`256-bit AEAD Cascade`) + post-quantum signatures (`ML-DSA-87 + SLH-DSA`) + a **`One-Time Pad` mode** that is mathematically unbreakable even against infinite AI.
> 4. **App/Hardware Binding & Anti-AI Shields:** Keys bound to security chips (`TPM / StrongBox / Secure Enclave`) + blocking of screen capture (`Windows Recall` / `FLAG_SECURE`), indexing, and clipboard leakage.

---

## Goal Description

The goal is to build **Khazen**, a **Local-First** application for notes, tasks, knowledge graphs, and sensitive files, aimed at thinkers, researchers, inventors, and journalists who fear their ideas and documents leaking or being accessed by AI systems today or in the future.

Rather than settling for "ordinary file encryption" or "offline notes," Khazen unifies four integrated systems into a single coherent architecture:

1. **Wallet & Storage Tiers:** A single root key derives independent keys for the **Hot / Online** vault, the **Cold / Air-Gapped** vault, the **One-Way Cold Drop** box, the **Decoy Vault**, and **split recovery shares (SLIP-39)**.
2. **Blockchain-Like Proof-of-Thought Ledger (Without Exposing Data):** Every modification to a note, task, or file is recorded as a signed node inside a local **Merkle-DAG** chain resistant to silent tampering. No note is ever published to any public blockchain; instead, a blind `32-byte` digest can optionally be anchored solely to prove prior possession and creation time of an idea.
3. **AI- and Quantum-Resistant Cryptography (Per December 2026 Warnings):** A **crypto-agile (`Crypto-Agile`)** architecture mixing distinct mathematical families, with an optional **One-Time Pad (`OTP`)** mode for ultra-sensitive notes requiring unconditional information-theoretic security.
4. **Fortress Against External Reading and AI:** Outside the app, files appear solely as padded random data (`Padded Ciphertext`), with keys bound to dedicated hardware, instant memory zeroization on lock, and OS-level shields preventing AI from capturing the screen or reading content.

---

## Summary of Latest Research and Technologies (December 24, 2026)

This plan is grounded in developments documented through **December 24, 2026**:

| Domain | Latest Findings (Through December 2026) | How Khazen Uses It |
| :--- | :--- | :--- |
| **AI & Cryptography Warnings** | Between **December 2 and 5, 2026**, `NSA`, `NIST`, `OpenAI`, and `Anthropic` announced discoveries by AI models of classical weaknesses in currently deployed public-key algorithms (in addition to theoretical papers on `Lattices` published November 30). `NIST` reaffirmed confidence in post-quantum standards (`ML-KEM`, `ML-DSA`, and `SLH-DSA`), promised a stricter timeline than `IR 8547` (October 2026), and advised using the **highest security levels**, **hybridization across multiple math families**, and **crypto-agility**. `Chrome` also announced distrust of `ECDSA P-256` certificates starting March 15, 2027. ([NIST Statement](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security), [Skopx Timeline](https://skopx.com/post-quantum/why-post-quantum-is-urgent-now), [USCC Report](https://www.uscc.gov/research/threats-americas-encrypted-data-china-ai-and-quantum-computing)) | Do not rely on a single algorithm and avoid `P-256` for primary encryption; use **crypto-agile** containers combining `X25519 + ML-KEM-1024 + HQC-256` with cascaded dual `256-bit` symmetric encryption, dual `ML-DSA-87 + SLH-DSA` signatures, and an `OTP` option. |
| **Backup Post-Quantum Algorithms** | `NIST` selected **`HQC`** (`Code-Based`, not `Lattices`) as a backup alternative to `ML-KEM`, targeting a `2026–2027` standard. ([NIST HQC Announcement](https://www.nist.gov/news-events/news/2025/03/nist-selects-hqc-fifth-algorithm-post-quantum-encryption)) | Incorporate `HQC-256` as an additive option inside key encapsulation so that the cold vault remains unbroken even if a future breakthrough hits `Lattices`. |
| **Local-First Sync (`CRDT`)** | **`Loro 1.0`** launched on **December 22, 2026** with a stable encoding schema, `10–100x` faster import speed, `Git`-like versioning, rich text, and movable trees (`Rust + WASM`). ([Loro 1.0](https://loro.dev/blog/v1.0)) | Adopt `Loro 1.0` as the conflict-free state engine for notes, tasks, and folders in the hot vault, encrypting updates before they leave memory. |
| **Serverless Peer-to-Peer (`P2P`)** | **`Iroh 1.0`** stabilized its transport protocol and `Rust` API in November 2026: `QUIC` dialing by a `32-byte` public key instead of an `IP` address, with `NAT` traversal and `Stateless Relays`. ([Iroh](https://www.iroh.computer/)) | Sync the hot vault directly between the user's devices with no accounts or content-reading servers, plus optional blind backup on `S3 / WebDAV`. |
| **Hardware-Backed Keys** | **`Apple Secure Enclave`** (26+ releases) supports post-quantum `ML-DSA` and `ML-KEM` keys in hardware alongside **`Android StrongBox`**, **`TPM 2.0`**, and **`WebAuthn PRF`**. ([Hardware-Backed Keys Guide](https://ecdsa.com/learn/hardware-backed-keys)) | Bind vault unlock keys to the local security chip in addition to the passphrase/Seed, rendering a stolen disk copy worthless on any other device. |
| **Encrypted Databases** | **`SQLCipher 4.x`** is stable, and **`SQLCipher 5.0.0-beta.1`** (October 2026) returned to a `Codec` architecture for encrypting pages, `WAL` files, and journals. ([Zetetic Blog](https://www.zetetic.net/blog/page2)) | Dual defense in depth: encrypt the entire database via `SQLCipher` **in addition to** encrypting every record and attachment inside its own `KZN1` envelope. |
| **Blocking AI Screen Capture** | Features such as **`Windows 11 Recall`** and `Android` screen-analysis tools read text **after** decryption unless explicitly blocked in software. ([Citrix App Protection Docs](https://docs.citrix.com/us/en/citrix-workspace-app/app-protection/app-protection-blocking-unauthorized-ai.html)) | Enable `WDA_EXCLUDEFROMCAPTURE` (Windows), `FLAG_SECURE` plus disabling `ContentCapture` and `Autofill` (Android), `NSWindowSharingType.none` plus disabling `Spotlight` (macOS/iOS), and `mlock` plus disabling `coredumps` (Linux). |
| **The Open Gap in 2026** | `Notesnook` and `Standard Notes` excel at cloud encryption; `Anytype` is strong for P2P; and `Logseq` excels at knowledge links (though its files are plaintext by default). **No single app combines:** a `QR` air-gapped cold vault + hybrid `PQC` + `OTP` + a `Proof-of-Thought` chain + `Anti-AI` shields. | This exact gap is the unique identity of the open-source **Khazen** project. |

---

## Key Points for User Review (Candid Technical Facts)

> [!IMPORTANT]
> **Cryptographic Fact 1 — "Permanently Preventing AI from Decrypting Even If It Captures the Ciphertext":**
> - **For hot/warm notes:** There is no known AI or quantum attack against cascaded dual `256-bit` symmetric encryption (`AES-256-GCM-SIV` + `XChaCha20-Poly1305`), `SHA3-512 / BLAKE3`, `Argon2id`, or the hybrid combination `X25519 + ML-KEM-1024 + HQC-256`. However, any computational cipher remains grounded in mathematical assumptions and finite computing power.
> - **For mathematically absolute security forever (even against superintelligent AI or an infinite quantum computer):** The only mathematically proven solution is **information-theoretic security via a One-Time Pad (`OTP`)** per Shannon's theorem (1949): truly random bytes equal in length to the message are generated, stored **physically in a separate location**, and used **exactly once**. We will provide this mode optionally for extreme-risk cold notes with strict programmatic prevention of pad reuse.

> [!IMPORTANT]
> **Cryptographic Fact 2 — "Readable Only Inside the App":**
> - Outside the app, your files are padded, encrypted random blobs bound to two keys simultaneously: (a) your passphrase/Seed via `Argon2id`, and (b) a **non-extractable hardware key** inside the device's security chip (`TPM / Secure Enclave / StrongBox / YubiKey PRF`). Therefore, no other program, OS indexer, external cloud, or even a second copy of Khazen on an unregistered device can read your files.
> - Because the app is **Open Source**, the legitimate owner holding the recovery phrase / `SLIP-39` shares can always recover their ideas on a new trusted device (`No Lock-in`). We will never rely on "secret keys hidden inside the code," since reverse engineering exposes them immediately.

> [!WARNING]
> **Limits of Anti-AI Protection — The "Analog Hole" and Compromised OS:**
> - Encryption protects data at rest and in transit. Once a note is opened and displayed to a human on screen, malware with root privileges (`Root/Kernel`), a camera pointed at the display, or a screen-reading tool may attempt to capture it. Khazen's `Anti-AI` shields will close every feasible software vector (blocking screenshots and `Recall`, locking memory via `mlock`, zeroizing `RAM` and the clipboard, and blocking network access in cold mode), while documenting physical limits honestly in `THREAT_MODEL.md`.

> [!CAUTION]
> **Never Place Your Private Notes on a Public Blockchain:**
> - Storing encrypted notes on networks like `Ethereum` or `IPFS` turns them into a **permanent, free target for `Harvest Now, Decrypt Later`** and leaks timing and file sizes. Therefore, Khazen uses a local **`Merkle-DAG`** chain and optionally anchors only a blind `32-byte` digest (via `OpenTimestamps` or `RFC 3161 TSA`) to prove timestamps without exposing a single character.

---

## Open Questions Requiring Your Decision Before Coding

> [!IMPORTANT]
> Please confirm your preferences on the following points before we initialize the project and write code:

1. **Application UI Stack & Attack Surface (`UI Stack`):**
   - *Option (a):* **`Tauri v2`** for speed and a modern UX (all crypto, keys, and sync stay in `Rust`, with a `WebView` locked down by strict `CSP` and wiped immediately on lock).
   - *Option (b):* **Fully native `Rust` UI** (`iced` / `egui` / `Slint`) — smaller attack surface, but slower for building an advanced editor.
   - *Option (c) (Recommended):* **`Tauri v2`** for the hot vault on desktop and mobile + a **minimal, isolated `Rust CLI/TUI` app** dedicated exclusively to the cold vault (`Cold Air-Gap`)!
2. **Initial Target Platforms:**
   - Start with **desktop (`Linux / Windows / macOS`) + `CLI`** in Phases 1–2, followed by **mobile (`Android & iOS`)** in Phase 4? Or start with mobile from day one?
3. **Open-Source License:**
   - `AGPL-3.0-only` for the apps and relay (to prevent companies from closing the source and exploiting it commercially) + `MIT OR Apache-2.0` for the `khazen-crypto` and `khazen-format` cores (to facilitate academic review and auditing)?
4. **Project Name:**
   - Adopt the name **Khazen** (original Arabic working codename), or do you prefer another name?
5. **Cold Vault Hardware for v1.0:**
   - Rely in `v1.0` on an air-gapped PC/phone/`USB` drive communicating via animated `QR` codes, and defer custom hardware (such as `ESP32` or `RP2350`) until after `v1.0`?

---

## Overall System Architecture

### 1. Three-Tier Wallet Model with Cold Drop Box

```mermaid
flowchart LR
    subgraph Seed["Root Identity (Generated Offline)"]
        M["24-word BIP-39 phrase / SLIP-39 shares (k-of-n)"]
        HK["Post-quantum key derivation tree HKDF-SHA3-512"]
        M --> HK
    end

    subgraph Cold["COLD Vault (Fully Air-Gapped Device)"]
        CK["Cold private keys (ML-KEM-1024 / HQC-256 / OTP pads)"]
        CS["Cold SQLCipher DB + OTP Black-Box vault"]
        CL["Proof-of-Thought Merkle-DAG chain"]
        CK --> CS --> CL
    end

    subgraph Hot["HOT Vault (Daily Device)"]
        HW["Hardware chip (TPM / StrongBox / Secure Enclave)"]
        HS["Encrypted Loro 1.0 CRDT notes & tasks"]
        DROP["Cold Drop Box (Cold public key only)"]
        HW --> HS
        DROP
    end

    subgraph Sync["Zero-Knowledge Sync & Backup"]
        IROH["Iroh 1.0 P2P QUIC network (dial by public key)"]
        REL["Blind relay / S3 / WebDAV (padded ciphertext)"]
        OTS["Optional 32B blind digest anchoring (OpenTimestamps)"]
    end

    HK -->|"Offline import"| CK
    HK -->|"Hot subkeys"| HW
    HK -.->|"Cold public key only"| DROP
    DROP ==>|"One-way transfer via animated QR or read-only USB"| CS
    HS <-->|"End-to-end encrypted P2P sync"| IROH
    HS <-->|"Encrypted chunks"| REL
    CL -.->|"32-byte blind digest only"| OTS
```

### 2. Agile Encryption Envelope Design (`KZN1`)

Every note, attachment, task, and backup is stored inside an agile binary envelope padded to fixed size buckets to conceal the original content size:

```text
+-----------------------------------------------------------------------+
| Magic: "KZN1" (4B) | SuiteID (2B) | Flags (2B) | BucketSizeLog2 (1B)  |
+-----------------------------------------------------------------------+
| Key-Wrapping Slots (Hardware / Passphrase / Cold Key / Recovery):     |
|   RecipientID (16B) | X25519_eph (32B) | ML-KEM-1024_ct (1568B)       |
|   [Optional: HQC-256_ct] | WrappedDEK_Inner + WrappedDEK_Outer (AEAD) |
+-----------------------------------------------------------------------+
| Inner Layer: XChaCha20-Poly1305(K_inner, nonce_1, PaddedPlaintext)    |
| Outer Layer: AES-256-GCM-SIV(K_outer, nonce_2, InnerCT, AAD=Header)   |
+-----------------------------------------------------------------------+
| Verification Tag & Post-Quantum Chain Signature:                      |
|   PrevHash_BLAKE3 (32B) | Timestamp | ML-DSA-87 Sig [opt: SLH-DSA]    |
+-----------------------------------------------------------------------+
```

- **Why two cascaded symmetric encryption layers?** `K_inner` and `K_outer` are derived completely independently via `HKDF-SHA3-512` from the concatenation `X25519_ss || ML-KEM-1024_ss || [HQC-256_ss] || [HardwarePRF] || [Argon2id_key]`. Even if one algorithm weakens in the future, the data remains protected by the others.
- **Why `SuiteID`?** It achieves the **crypto-agility (`Crypto-Agility`)** recommended by `NIST` and `NSA` in December 2026, allowing algorithm upgrades without losing the archive.
- **Why `Bucket Padding`?** Every note is padded to fixed size classes (`4 KiB`, `16 KiB`, `64 KiB`, `256 KiB`, `1 MiB`...) before encryption so that no analyst or AI model can distinguish a one-line idea from a multi-page study.
- **Black-Box Mode (`OTP`, `SuiteID = 0x00FF`):** For ultra-secret files (up to `64 KiB` by default, configurable upward), computational encryption is replaced by `XOR` with truly random bytes from a physically separate pad, plus `64` separate bytes for authentication (`One-Time MAC`), burning the consumed slice in the ledger to prevent reuse completely.

### 3. "Proof-of-Thought" Chain (`Merkle-DAG`)

- Each folder or project maintains a linked, signed chain of updates:
  - `node_id = BLAKE3(parent_ids || enc_blob_hash || seq || sealed_timestamp || author_vk)`
  - Signed with **`ML-DSA-87`** (and optionally hash-based **`SLH-DSA-SHAKE-256s`** for long-term archival).
- **Immediate Tamper Detection:** Any modification, deletion, or timestamp forgery of a prior note breaks the chain immediately.
- **Selective Proof of Prior Possession (`.kznproof`):** Lets a thinker prove ownership of a specific idea at a given date (via a `Merkle` inclusion proof and optional `OpenTimestamps` anchor) without disclosing the rest of their vault or titles.

### 4. Additional Features That Make Khazen Exceptional for Thinkers

| Unique Feature | Direct Benefit for Thinkers, Researchers, and Journalists |
| :--- | :--- |
| **One-Way Cold Drop Box (`Idea Diode`)** | Write a high-risk idea on your online phone and encrypt it immediately under the *cold public key*. Even if the phone is stolen or compromised 5 minutes later, **even you cannot read it** on the phone until you transfer it to the air-gapped cold device. |
| **Decoy Vault (`Decoy Vault`)** | Passphrase (A) opens ordinary daily notes; passphrase (B) opens a hidden volume embedded inside the container's random space (coercion resistance / `Plausible Deniability`). |
| **Anti-AI Fortress Mode (`Lockdown Mode`)** | One click hides the window from screenshots and `Windows Recall`, stops clipboard copying (or clears it after 15 seconds), cuts all network sockets, and locks memory (`mlock`). |
| **Encrypted Knowledge Graph & Tasks (`Zettelkasten + Tasks`)** | Bidirectional `[[wiki-links]]`, `Kanban` boards, recurring tasks, and encrypted `PDF`/image attachments without ever writing an unencrypted temporary file to disk. |
| **`RAM`-Only Instant Search** | A temporary `FTS5` index is built solely in volatile `RAM` upon unlock and completely destroyed on lock, with optional blind indexes (`BLAKE3 HMAC`) for tags and titles. |
| **Emergency Wipe Key (`Duress Wipe`)** | An emergency passphrase/shortcut wipes local device keys immediately while keeping `SLIP-39` recovery intact for the legitimate vault owner. |
| **"Zero-AI" Charter & Reproducible Builds** | Strict `CI` enforcement rule: zero `LLM` libraries, zero analytics, and zero network requests in cold/offline mode, with deterministic builds (`Reproducible Builds`) any researcher can verify. |

---

## Proposed Changes (New Project Structure)

Since the target workspace directory starts empty, we propose a clean `Monorepo` layout using **`Rust Workspace + Tauri v2`**:

```text
khazen/
├── Cargo.toml                       # Workspace root (pinned versions + deny.toml checks)
├── THREAT_MODEL.md                  # Honest threat model, limits, and Dec 2026 rationale
├── crates/
│   ├── khazen-crypto/               # Pure crypto core (MIT OR Apache-2.0)
│   ├── khazen-format/               # KZN1 envelope, padding, OTP pad ledger, BIP-39/SLIP-39
│   ├── khazen-ledger/               # Merkle-DAG chain, prior-possession proofs, OpenTimestamps
│   ├── khazen-vault/                # SQLCipher + row-level encryption, HW binding, Decoy Vault
│   ├── khazen-sync/                 # Loro 1.0 CRDT engine + Iroh 1.0 P2P + blind folder sync
│   ├── khazen-airgap/               # Animated QR codes (Fountain UR) & air-gap transfer capsules
│   └── khazen-cli/                  # CLI and terminal UI for the cold vault
├── apps/
│   ├── desktop/                     # Tauri v2 desktop app + Anti-AI shields
│   └── mobile/                      # Tauri v2 mobile app (Phase 4: StrongBox / Enclave)
└── security/
    ├── deny.toml                    # Block legacy algorithms and any telemetry libraries
    └── test-vectors/                # NIST ACVP test vectors and KZN1 conformance vectors
```

---

### Component 1: Cryptography Core (`crates/khazen-crypto`)

Provides a crypto-agile interface with zero network or disk access, enforcing `zeroize` on all secrets.

#### [NEW] `khazen/crates/khazen-crypto/Cargo.toml`
Crates: `x25519-dalek`, `ml-kem` (`FIPS 203`), `ml-dsa` (`FIPS 204`), `slh-dsa` (`FIPS 205`), `aes-gcm-siv`, `chacha20poly1305`, `argon2`, `hkdf`, `sha3`, `blake3`, `zeroize`, `secrecy`, `getrandom`, `rand_chacha`, plus an optional feature `pqc-hqc` for `HQC-256`.

#### [NEW] `khazen/crates/khazen-crypto/src/suite.rs`
Defines the crypto-agility registry:
```rust
#[repr(u16)]
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum CipherSuite {
    /// Default hot/warm: X25519 + ML-KEM-1024 -> HKDF-SHA3-512 -> XChaCha20-Poly1305 -> AES-256-GCM-SIV
    HybridPqcV1 = 0x0001,
    /// Ultra-high-security cold archival: adds HQC-256 (non-lattice code-based) + SLH-DSA signature
    TripleHybridArchivalV1 = 0x0002,
    /// Information-theoretic black box: One-Time Pad (OTP) + one-time authentication tag
    OneTimePadV1 = 0x00FF,
}

#[repr(u16)]
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum SigSuite {
    MlDsa87 = 0x0001,
    MlDsa87PlusSlhDsa256s = 0x0002, // Dual signature: lattice + hash-based
}
```

#### [NEW] `khazen/crates/khazen-crypto/src/kem.rs`
Hybrid key encapsulation with domain separation (`"KZN1-KEM-COMBINE-v1"`) so that the final shared secret depends on **all** algorithms simultaneously:
- `encapsulate_hybrid(suite, recipient_pk, csprng) -> (HybridCiphertext, Zeroizing<[u8; 64]>)`
- `decapsulate_hybrid(suite, recipient_sk, ct) -> Result<Zeroizing<[u8; 64]>>`

#### [NEW] `khazen/crates/khazen-crypto/src/cascade.rs`
Derives two independent keys `k_inner` and `k_outer` via `HKDF-SHA3-512`; encrypts the inner layer with `XChaCha20-Poly1305` and the outer layer with `AES-256-GCM-SIV`, binding the entire `KZN1` header into `AAD`, and immediately zeroizing all intermediate buffers via `Zeroizing<T>`.

#### [NEW] `khazen/crates/khazen-crypto/src/otp.rs`
Generates truly random pads (with optional user/dice entropy mixing), performs `XOR` encryption of length `L` + `64` bytes for a one-time authentication tag, and returns an `OtpConsumptionReceipt { pad_id, start_offset, total_bytes }` that must be burned atomically in the ledger to prevent reuse permanently.

---

### Component 2: Envelope, Padding, and Recovery (`crates/khazen-format`)

#### [NEW] `khazen/crates/khazen-format/src/envelope.rs`
Serialization and parsing of the `KZN1` envelope with fixed-bucket padding (`pad_to_bucket` / `unpad_checked`), strict length bounds, and multiple recipient slots (hardware, passphrase, cold key, recovery).

#### [NEW] `khazen/crates/khazen-format/src/wallet.rs`
Generates a **24-word `BIP-39`** mnemonic (256-bit) and splits it via **`SLIP-39 Shamir`** (`M-of-N`, e.g., `3-of-5`), deriving independent subkeys along these paths:
- `m/khazen/0/identity` (`ML-DSA-87 + SLH-DSA` signing keys)
- `m/khazen/1/hot-vault` (hot vault & `CRDT` keys)
- `m/khazen/2/cold-vault` (cold vault keys)
- `m/khazen/3/blind-index` (blind search index key)
- `m/khazen/4/backup` (backup capsule keys)
- A completely separate path for the `Decoy Vault`.

---

### Component 3: Proof-of-Thought Ledger (`crates/khazen-ledger`)

#### [NEW] `khazen/crates/khazen-ledger/src/dag.rs`
Append-only `Merkle-DAG` linking every edit to the hashes of previous operations and an `ML-DSA-87` signature (optionally `SLH-DSA`), with a `verify_chain` function to detect tampering, deletion, or reordering.

#### [NEW] `khazen/crates/khazen-ledger/src/proof.rs`
Exports a `.kznproof` certificate proving possession of a content digest at a specific timestamp using a `Merkle` inclusion proof and optional `OpenTimestamps` anchoring without leaking any text.

---

### Component 4: Encrypted Storage & Hardware Binding (`crates/khazen-vault`)

#### [NEW] `khazen/crates/khazen-vault/src/storage.rs`
Opens **`SQLCipher`** with strict settings (`cipher_memory_security = ON`, `secure_delete = ON`, `journal_mode = WAL`, `temp_store = MEMORY`), storing only encrypted `KZN1` blobs, with an in-`RAM` `FTS5` search index wiped immediately on lock.

#### [NEW] `khazen/crates/khazen-vault/src/hw_bind.rs`
`HardwareKeyProvider` trait with implementations for `LinuxTpmProvider`, `WindowsTpmProvider`, `MacOsEnclaveProvider` (with hardware `ML-KEM/ML-DSA` support on Apple 26+ systems), `AndroidStrongBoxProvider` (Phase 4), `Fido2PrfProvider` (`YubiKey`), and `SoftwareOnlyProvider` with an explicit security warning on air-gapped systems lacking a `TPM`.

#### [NEW] `khazen/crates/khazen-vault/src/decoy.rs`
Allocates a fixed-size container so that the hidden vault occupies space indistinguishable from random padding and opens only with a different passphrase.

---

### Component 5: Sync & Air-Gapped Transfer (`crates/khazen-sync`, `crates/khazen-airgap`)

#### [NEW] `khazen/crates/khazen-sync/src/crdt.rs`
Wraps **`Loro 1.0`** documents for notes, tasks, and folders, encrypting every sync delta (`Delta`) inside `KZN1` before transmission.

#### [NEW] `khazen/crates/khazen-sync/src/iroh_transport.rs`
**`Iroh 1.0` `QUIC P2P`** transport engine with an **`Air-Gap Guard`** preventing any network socket creation in cold mode, plus `BlindFolderSync` adapters (`USB / Nextcloud / S3 / WebDAV`).

#### [NEW] `khazen/crates/khazen-airgap/src/qr_airgap.rs`
Encodes and decodes animated **`Fountain Codes` (`UR`) `QR` codes** for transferring `Cold Drop` deposits, exchanging the cold public key, and exporting `Proof-of-Thought` roots without `USB` cables.

---

### Component 6: Anti-AI-Shielded Applications (`crates/khazen-cli`, `apps/desktop`)

#### [NEW] `khazen/crates/khazen-cli/src/main.rs`
Command-line and terminal interface (`CLI/TUI`) for the cold vault (`init`, `recover`, `split-shamir`, `note new/read/drop-cold`, `otp generate-pad/seal/open`, `verify-chain`, `export-proof`, `rekey-suite`, `backup`).

#### [NEW] `khazen/apps/desktop/src-tauri/src/anti_ai_shield.rs`
Applies OS-level shields when launching the window:
- **Windows:** `SetWindowDisplayAffinity(hwnd, WDA_EXCLUDEFROMCAPTURE)` (blocks `Windows 11 Recall`).
- **macOS:** `NSWindowSharingType::None` and disables `Spotlight` and `Time Machine` indexing.
- **Linux:** `prctl(PR_SET_DUMPABLE, 0)`, locks memory pages with `mlock`, and excludes from `Tracker / Baloo` indexers.
- **Android (Phase 4):** `FLAG_SECURE`, `allowBackup="false"`, blocks `Autofill` and `ContentCapture`.
- **App Policies:** `CSP: connect-src 'none'`, auto-lock on idle, clipboard clear after 15 seconds, and disabled plaintext logging.

#### [NEW] Editor and Vault UI (`khazen/apps/desktop/src/App.tsx`)
Layer switcher (🔥 Hot | 🧊 Cold Drop Box | 🔐 Cold Air-Gapped Mode | 🛡️ Recovery & Proofs), `Markdown` editor with `[[wiki-links]]` and graph view, `Kanban` task board, live indicator for active cipher suite and hardware binding state, **Instant Cold Drop** button, and a `Proof-of-Thought` chain timeline.

---

## Phased Implementation Roadmap

```mermaid
flowchart LR
    P1["Phase 1: Core & CLI\n(Weeks 1–4)\nKZN1 & Hybrid Crypto\nOTP, SLIP-39 & Merkle-DAG"] --> P2["Phase 2: Desktop App\n(Weeks 5–8)\nTauri v2 & SQLCipher\nAnti-AI Shields & Tasks"]
    P2 --> P3["Phase 3: Air-Gap & Sync\n(Weeks 9–12)\nAnimated QR & Cold Drop\nLoro 1.0, Iroh 1.0 & OTS Proofs"]
    P3 --> P4["Phase 4: Mobile & Audit\n(Weeks 13–18)\nAndroid StrongBox & iOS Enclave\nYubiKey, Decoy & Security Audit"]
```

---

## Verification and Test Plan

### Automated Tests
- **Unit and Full Cryptographic Round-Trip Tests:**
  `cargo test --workspace --all-features`
  - Verify `HybridPqcV1`, `TripleHybridArchivalV1` (`pqc-hqc`), `OneTimePadV1`, `ML-DSA-87`, `SLH-DSA`, and `SLIP-39` recovery (threshold `k` succeeds; `k-1` strictly fails).
  - Verify **`OTP` pad-reuse prevention** (strict rejection of any duplicate `(pad_id, offset)`).
  - Verify that flipping any single bit in the header, `AAD`, or ciphertext fails decryption immediately.
  - Verify **identical padded sizes** for messages within the same size bucket.
- **Property & Fuzz Testing (`Property & Fuzz Testing`):**
  `cargo test -p khazen-format -- proptest` and `cargo fuzz run fuzz_envelope_decode`.
- **Supply-Chain & Policy Check:**
  `cargo deny check` to block any legacy crypto crates or telemetry dependencies.
- **Full Network-Isolation Test for Cold Mode:**
  Run `khazen-cli --cold` inside an isolated network namespace (`unshare -n`) and complete generation, `OTP` encryption, chain verification, and `QR` code generation successfully with zero network interfaces.
- **Forensic Inspection of `SQLCipher`:**
  Write a secret canary string, lock the vault, and scan the raw bytes of `.db`, `-wal`, `-shm`, and backup files to confirm **zero** occurrences of the plaintext.

### Manual Verification
1. **Cross-Device Hardware-Binding Test:** Copy the vault file to another device without keys/Seed and confirm opening is rejected and `strings` / `sqlite3` show only random bytes.
2. **Full Recovery Drill:** Delete the local vault and restore it solely from `3-of-5` `SLIP-39` shares, confirming 100% match of notes and chain.
3. **One-Way Cold Drop Test:** Write a note on the online device → click *Send to Cold* → confirm it cannot be read on the online device → scan the animated `QR` on the air-gapped device and confirm it opens successfully.
4. **Screen-Capture & AI-Blocking Test:** Open a note in Fortress mode and attempt screenshot / screen-share / `Recall`, confirming the window renders black/blank.
5. **Chain Tamper-Detection Test:** Flip a single byte in an old ledger record and confirm a **`CHAIN BROKEN`** alert appears immediately in the timeline.
6. **Decoy Vault Test:** Unlock with the decoy passphrase and confirm zero trace or size difference exposes the hidden vault.
