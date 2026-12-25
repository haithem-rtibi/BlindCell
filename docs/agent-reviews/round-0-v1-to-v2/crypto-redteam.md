# Round 0 Review — Cryptography Red-Team Expert (`v1` → `v2`)

> **Archive Provenance:** Verbatim Round 0 red-team critique delivered on **December 24, 2026** against [`docs/plans/plan-v1.md`](../../plans/plan-v1.md) *(original working codename: `Khazen`, renamed to `BlindCell` for open-source publication)*. Internal local filesystem paths have been sanitized. Notice that subsequent Round 1–2 reviews (`round-1-2-v2-to-v3/`) pushed this critique even further — catching issues inside `v2` itself (such as `libcrux` bugs, `Path ORAM Z=4` vs `Z=5`, `RFC 9935` vs `10024`, `X-Wing` `ML-KEM-768` vs `1024`, and `TPM 2.0 CVE-2026-6726/6727`). See [`STATUS.md`](../../../STATUS.md) and [`docs/00-evolution-v1-to-v3.md`](../../00-evolution-v1-to-v3.md).

---

## Executive Verdict

Plan `v1` has sharp product instincts (local-first, crypto-agility via `SuiteID`, no private notes on public blockchains, honest analog-hole caveat), and its December 2026 context citations are mostly real (with one inaccuracy on Chrome P-256 scope). **However, as written, Plan `v1` contains 10 High/Critical cryptographic and architectural flaws**—including dangerous API footguns, un-audited pre-release PQC dependencies with live 2026 CVEs, non-committing AEADs, a missing hybrid-KEM combiner transcript binding, broken SSD deniability, impossible Tauri WebView `zeroize` guarantees, and unusable QR air-gap bloat. Meanwhile, the user's new requirement (**"code that doesn't know its mission"**) mixes a **mathematical impossibility** with a **genuinely brilliant, MVP-buildable security paradigm** once reframed around blind pipelines, split custody, local Path-ORAM, and kernel-enforced capability compartmentalization.

---

## 0. Quick Fact-Check of Plan `v1`'s "December 2026" Claims

- **NIST Dec 3, 2026 & Anthropic/OpenAI Dec 5, 2026 statements:** REAL. Both confirm NIST PQC standards (`ML-KEM`, `ML-DSA`, `SLH-DSA`) remain unaffected while urging accelerated migration. Note the exact wording of the Dec 2026 lattice result: it assumes a quantum computer and impractical key sizes—nobody broke NIST PQC or deployed AES-256.
- **Chrome P-256 distrust (March 15, 2027):** **Imprecise in Plan `v1`.** Google's Dec 3, 2026 announcement (`https://blog.google/security/keeping-https-connections-safe-in-chrome/`) specifically targets **ECDSA P-256 *CA* keys in TLS certificate chains**—not leaf keys or hardware-bound P-256 keys universally.
- **HQC (selected March 2025), Loro 1.0 (Dec 22, 2026), Iroh 1.0 (Nov 2026), SQLCipher 5 (`5.0.0-beta.1` Oct 22, 2026; `5.0.0-rc.1` Dec 15, 2026), Apple OS 26 Secure Enclave PQC:** ALL REAL—*and* that freshness is a risk factor (Loro 1.0 is literally **2 days old**; SQLCipher 5 is **not GA yet**; HQC still has **no NIST draft standard** as of Dec 2026).

---

## 1. Fatal & High-Severity Flaws in Plan `v1` (10 Concrete Vulnerabilities)

### F1 [CRITICAL] — OTP API Footgun, Unspecified MAC, Rollback Catastrophe & Fake "Absolute Security" Claims
1. **Fail-open burn receipt (`OtpConsumptionReceipt`):** Returning a receipt for the *caller* to "burn atomically in the ledger" is a textbook TOCTOU/crash-window footgun. Power loss, panic, or I/O error *after* producing ciphertext/QR and *before* committing the burn yields a **two-time pad** on the next note—instantly breaking confidentiality (`C1 ⊕ C2 = P1 ⊕ P2`).
2. **Rollback & multi-copy reuse:** Software ledgers **cannot** enforce OTP single-use across VM snapshots, filesystem backups, Time Machine, SSD wear-leveling remaps (old pad bytes linger in flash!), or a pad copied onto two devices. Even a single offset reuse is fatal.
3. **Unspecified "64-byte One-Time MAC":** Plan `v1` gives no construction. If an implementer uses a computational hash (`SHA3-512` / `BLAKE3`) XORed with 64 pad bytes, the MAC provides **zero** information-theoretic security. A real Carter-Wegman / Wegman-Carter one-time MAC requires a mathematically specified universal hash family (e.g., polynomial evaluation over GF(2^256) with a 32-byte secret key `r` + 32-byte one-time pad mask `s`, giving forgery bound <= ceil(L/32) / 2^256); reusing `s` recovers `r` and destroys integrity completely.
4. **Overstated Shannon guarantee:** Wrapping the OTP payload inside a `KZN1` header with `BLAKE3` `PrevHash`, timestamps, `pad_id`/`start_offset` metadata, and `ML-DSA-87`/`SLH-DSA` signatures leaves integrity, chaining, ordering, and metadata **purely computational**, NOT information-theoretically secure against "infinite AI." Worse, storing `pad_id` + `start_offset` + `total_bytes` in the header leaks exact pad consumption and note linkage.

### F2 [CRITICAL] — Broken Hybrid KEM Combiner, Non-Committing Cascade AEAD & Access-Policy Contradiction
1. **Unbound Hybrid KEM Combiner (violates IND-CCA):** Concatenating `X25519_ss || ML-KEM-1024_ss || [HQC-256_ss] || [HardwarePRF] || [Argon2id_key]` into `HKDF-SHA3-512` with **no binding to the public keys (`ek`) or ciphertexts (`ct`)** and **no length-prefixing** for optional fields violates `draft-irtf-cfrg-hybrid-kems-12` guidance (combiners omitting the PQ ciphertext/encapsulation key are not guaranteed IND-CCA secure). Also omitted: FIPS 203 mandatory encapsulation-key modulus validation and decapsulation `dk` hash check (`FIPS 203 §7.2–7.3`).
2. **Neither `XChaCha20-Poly1305` nor `AES-256-GCM-SIV` is key-committing (CMT-1/CMT-4):** Len, Grubbs, and Ristenpart (*USENIX Security 2021*, covering `XSalsa20/Poly1305`, `ChaCha20/Poly1305`, and `AES-GCM-SIV`) and Dodis et al. (*CRYPTO 2018*, *Invisible Salamanders*) show non-committing AEADs enable multi-key ciphertext collisions and **partitioning oracle attacks**—directly relevant to password-wrapped slots, decoy vaults, and any decrypt-or-fail UI/relay oracle.
3. **Asymmetric AAD binding & unspecified nonce discipline:** `AAD=Header` was bound only to the *outer* `AES-256-GCM-SIV` layer, not the inner `XChaCha20-Poly1305` layer. Nonce generation for `nonce_1` (24 B) and `nonce_2` (12 B) was unspecified; any reuse of `K_inner` with a colliding nonce under `XChaCha20-Poly1305` leaks plaintext and recovers the Poly1305 key. (`AES-256-GCM-SIV` is nonce-misuse-resistant, *not* equality-hiding: `M1 == M2` still leaks!)
4. **Hardware-binding "AND vs OR" logic contradiction:** Plan `v1` claimed files require **both** passphrase *and* hardware chip (`AND`), yet stored separate recipient slots for hardware, password, cold, and recovery (`OR`). Any `OR` slot wrapping the same DEK **completely bypasses** hardware binding when an attacker acquires that slot. You must explicitly define `(HW AND Passphrase) OR Recovery_Quorum` and admit `Recovery_Quorum` is the true root of trust.

### F3 [CRITICAL] — Un-audited PQC Crates, Live 2026 Timing CVEs & Premature HQC-256 Deployment
1. **RustCrypto PQC crates are NOT production-audited as of Dec 2026:** `ml-kem` (`v0.3.8`, Dec 12, 2026) explicitly warns on `lib.rs`: *"The implementation contained in this crate has never been independently audited! USE AT YOUR OWN RISK!"* `ml-dsa` and `slh-dsa` are still pre-release (`0.1.0-rc.*`) and unaudited.
2. **Real 2026 CVEs:**
   - **`CVE-2026-22705` (`GHSA-hcp2-x6j4-29j7`, Jan 2026):** Timing side-channel in RustCrypto `ml-dsa` `Decompose` (hardware `UDIV`/`SDIV` on secret-derived dividend).
   - **`CVE-2026-24850` (Jan 2026) & `GHSA-h37v-hp6w-2pp8` (Feb 2026):** `ml-dsa` signature-verification bugs (repeated hint indices; `UseHint` off-by-two error).
   - **`RUSTSEC-2026-0385` (Oct 2026):** `ctutils::Choice` mask generation emitted non-constant-time branches.
   - **`CVE-2026-23519` / `CVE-2026-50185`:** `cmov` non-constant-time asm on `thumbv6m` and wrong results on `aarch64`.
   - **`RUSTSEC-2026-0426` (`GHSA-r7wm-4vf2-h44w`, Oct 30, 2026):** LLVM introduced timing-vulnerable optimizations into ML-KEM and ML-DSA (`mldsa44`/`mldsa87` on `x86_64-unknown-linux-gnu`) in the `orion` crate.
3. **HQC-256 is pre-standard AND broken under naive masking:** As of Dec 2026, NIST still has **not published a draft standard** for HQC (`wolfSSL` gates it behind `--enable-experimental`; `pqcrypto-hqc v0.2.2` wraps PQClean C from Aug 2025). **IACR ePrint 2026/1462** (July 17, 2026) demonstrated **100% key recovery** against HQC's fixed-weight vector sampling—including a **single-trace attack on a masked software implementation**.

### F4 [HIGH] — Tauri v2 WebView IPC & JS GC Completely Defeat `zeroize`
- Every decrypted note crosses Tauri IPC via JSON serialization into `serde_json` buffers, platform IPC pipes, Chromium/WebKit/WebView2 C++ string pools, immutable JS strings managed by V8/JSC moving garbage collectors (`tauri-apps/discussions/10852`), DOM text nodes, undo buffers, IME/spellcheck caches, accessibility trees, and GPU textures.
- Even inside pure Rust, `ZeroizeOnDrop` does NOT wipe compiler-generated stack copies, spilled registers, or intermediate NTT buffers inside `ml-kem`/`ml-dsa`.
- `CSP: connect-src 'none'` does not prevent a WebView memory/XSS bug from invoking exposed Tauri IPC commands to dump unlocked notes.

### F5 [HIGH] — Decoy Vault / Plausible Deniability Fails Catastrophically on SSDs, SQLCipher & CRDTs
- VeraCrypt's own documentation (`https://veracrypt.io/en/Wear-Leveling.html`) warns plausible deniability fails on SSDs/flash/USB drives due to FTL wear-leveling, TRIM/unmapped-block histograms, over-provisioning, and controller logs.
- Snapshot diffing (border/evil-maid), `SQLCipher -wal`/`-shm` files, `Loro` delta logs, filesystem `mtime`/`atime`, and sync traffic timestamps betray hidden vault activity.
- Shipping an open-source app advertising a built-in "Decoy Vault" guarantees coercive interrogators assume a hidden volume exists.

### F6 [HIGH] — `TripleHybrid` + `SLH-DSA-256s` Bloat Breaks Bucket Padding & Makes Animated QR Air-Gap Impractical
Exact NIST-standard / IR 8545 sizes:
- `X25519` eph pk: **32 B**
- `ML-KEM-1024` ct: **1,568 B** (`FIPS 203`; ek = 1,568 B, dk = 3,168 B)
- `HQC-256` ct: **14,485 B** (`NIST IR 8545`; ek = 7,245 B)
- `ML-DSA-87` sig: **4,627 B** (`FIPS 204`)
- `SLH-DSA-SHAKE-256s` sig: **29,792 B** (`FIPS 205`)

Single 1-line note crypto overhead before headers/DEK/padding: **50,504 B (~49.3 KiB)** for 1 slot, or **98,759 B (~96.4 KiB)** for 4 slots—busting `4 KiB` and `16 KiB` buckets immediately and taking **~25–100+ seconds** of steady alignment over practical animated `BC-UR` QR (~1–2 KiB/s reliable phone throughput; QR Version 40-L caps at 2,953 raw bytes).

### F7 [HIGH] — BIP-39 / SLIP-39 Mismatch, Weak PBKDF2 Stretching & Single Root-of-Compromise
- A 24-word BIP-39 phrase encodes **256 bits of entropy** (not 512 bits). Plan `v1` funneled every key family from that single 256-bit root.
- BIP-39 uses only **2,048 iterations of PBKDF2-HMAC-SHA512**—fast on modern GPUs/ASICs—and passphrases have **no checksum**.
- SatoshiLabs' `SLIP-0039` spec is **incompatible with BIP-39**, has **no versioning field**, and converting an existing BIP-39 mnemonic forces **59-word shares** (splitting the 512-bit PBKDF2 output rather than 256-bit entropy).

### F8 [HIGH] — Loro 1.0 CRDT Security Gaps: No Forward Secrecy, Metadata Leakage & Rollback/Omission
- `Loro 1.0` shipped Dec 22, 2026—literally 2 days old and unproven under adversarial crypto review.
- Ink & Switch's **Keyhive** (`keyhive_core v0.10.0`, Nov 2026) explicitly sacrifices Forward Secrecy (FS) because CRDT causal predecessors embed historical keys: compromising a device today decrypts every historical edit, including deleted paragraphs.
- **Merkle-DAG detects tampering, NOT rollback/omission:** a malicious relay can serve an older valid signed state unless paired with an out-of-band/monotonic head witness.

### F9 [HIGH] — SQLCipher 5 Pre-GA, `FTS5` / RAM / Swap Leaks & Deterministic Blind Indexes
- `SQLCipher 5` is not GA (`RC1` Dec 15, 2026); `5.0.0-beta.1` just fixed a journal-spill plaintext write bug, and Zetetic's forum (Dec 2, 2026) reports an active FTS5 multi-second regression with SQLCipher's new 8 KiB default page size.
- `PRAGMA cipher_memory_security = ON` is off by default and only sanitizes SQLite's internal allocator—not Rust strings, IPC buffers, or OS swap/hibernation. Unprivileged `mlock()` hits tight `RLIMIT_MEMLOCK` limits.
- `FTS5` has a separate `secure-delete` setting; omitting it leaves deleted token remnants.
- Deterministic `BLAKE3 HMAC` blind indexes leak equality, frequency, and co-occurrence.

### F10 [MEDIUM–HIGH] — Hardware-Bound Key Attacks (TPM Bus Sniffing, PCR Fragility & Closed Silicon)
- Passive TPM 2.0 SPI/LPC bus sniffing extracts unsealed keys in minutes with a cheap logic analyzer/FPGA (BSI Germany, Pulse Security) unless TPM 2.0 salted parameter encryption is explicitly enabled.
- Sealing against OS/bootloader PCRs breaks on BIOS/kernel updates.
- Secure Enclave, StrongBox, and TPM firmware are closed-source black boxes; treat them as defense-in-depth, never as sole trust roots.

---

## 2. Brutal Evaluation of "Code Doesn't Know Its Mission / Zero Mutual Trust"

### Myth / Mathematically Impossible
- **Open-source safety** comes from **Kerckhoffs's Principle (1883)** / Shannon's Maxim, not hiding logic.
- **Virtual Black-Box (VBB) Obfuscation is provably impossible** (Barak et al., *CRYPTO 2001*, `https://www.boazbarak.org/Papers/obfuscate.pdf`).
- **Indistinguishability Obfuscation (iO)** exists theoretically (Jain, Lin, Sahai, *STOC 2021*, `https://arxiv.org/abs/2008.09317`), but remains wholly impractical in Dec 2026 with exponential security-reduction loss in input length (*FOCS 2022*).
- **White-box cryptography** fails under DFA/DCA and collapses when open source.

### Real, Sound, Breakthrough-Grade Reframing
- **Threshold Crypto / MPC** (`FROST` RFC 9591 for classical; `Quorus`/NIST `IR 8214C` for PQ; note black-box threshold SLH-DSA impossibility per `arXiv:2609.03547`).
- **Oblivious RAM (`Path ORAM`, Stefanov et al., *CCS 2013*, `ePrint 2013/280`)** with caveats from `BULKOR` (*IEEE S&P 2024*) and `OTRO` (2026).
- **Blind-Pipeline / Capability Compartmentalization** (`Landlock` LSM, `Capsicum`, `Wasmtime` for untrusted parsers—not CT PQC).

---

## 3. Initial Round 0 Recommendations (Basis for Plan `v2`)

Recommended a 6-process **"Blind-Cell Vault"**: `kzn-custody-a`, `kzn-custody-b`, `kzn-oram-store` (Path ORAM), `kzn-parser-wasm` (`wasmtime`), `kzn-policy-gate` (dual-gate `Ed25519 + ML-DSA-87`, epoch-batched `SLH-DSA-256s`, anti-rollback witness), and `kzn-ephemeral-view` (native Rust TUI/viewer exiting via `_exit(0)`), while deferring `HQC-256`, `OTP`, `SQLCipher 5`, `Loro 1.0`, and removing SSD `Decoy Vault`.

---

## 4. Verified Sources Cited in Round 0

- NIST Dec 2026 Statement: https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security
- Anthropic/OpenAI Dec 5 Statement: https://www.anthropic.com/news/joint-statement-cryptography
- Chrome P-256 CA Distrust: https://blog.google/security/keeping-https-connections-safe-in-chrome/
- NIST IR 8547 (Final): https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf
- NIST FIPS 203 / 204 / 205: https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.203.pdf · https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.204.pdf · https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.205.pdf
- RFC 9935 *(Note: corrected in Round 1 to X.509 ML-KEM OIDs!)*: https://www.rfc-editor.org/info/rfc9935/
- PQ Signature Sizes: https://passkeybridge.io/blog/ml-dsa-87-vs-slh-dsa-256-long-lived-pq-signatures
- NIST IR 8545 & HQC Sizes: https://nvlpubs.nist.gov/nistpubs/ir/2025/NIST.IR.8545.pdf · https://postquantsystems.com/en/blog/hqc-fn-dsa/
- HQC Side-Channel (July 2026): https://eprint.iacr.org/2026/1462
- wolfSSL HQC Status: https://github.com/wolfSSL/wolfssl/blob/master/ChangeLog.md
- RustCrypto Audit Warnings: https://lib.rs/crates/ml-kem · https://crates.io/crates/paraxiom-pqc · https://crates.io/crates/pqcrypto-hqc
- RustCrypto & LLVM 2026 CVEs: https://nvd.nist.gov/vuln/detail/CVE-2026-22705 · https://github.com/advisories/GHSA-hcp2-x6j4-29j7 · https://www.ox.security/ox-radar/cargo/ml-dsa/ · https://rustsec.org/advisories/RUSTSEC-2026-0385.html · https://psirt.com/advisory/RUSTSEC-2026-0426 · https://app.opencve.io/cve/?vendor=rustcrypto
- Hybrid KEM Combiners: https://datatracker.ietf.org/doc/html/draft-irtf-cfrg-hybrid-kems-12 · https://datatracker.ietf.org/doc/draft-connolly-cfrg-xwing-kem/
- Non-Committing AEAD Attacks: https://www.usenix.org/system/files/sec21-len.pdf · https://www.ietf.org/archive/id/draft-sullivan-cfrg-raae-04.html · https://github.com/samuel-lucas6/draft-lucas-generalised-committing-aead/blob/main/draft-lucas-generalised-committing-aead.md
- Carter-Wegman MACs: https://who.rocq.inria.fr/Gaetan.Leurent/files/MAC_CA19.pdf · https://blog.jyotiprakash.org/hashes-macs-and-lightweight-aead/
- SLIP-39 Specification: https://github.com/satoshilabs/slips/blob/master/slip-0039.md
- SQLCipher 5 & Memory Security: https://www.zetetic.net/sqlcipher/sqlcipher-api/ · https://github.com/sqlcipher/sqlcipher/releases · https://discuss.zetetic.net/c/sqlcipher/5
- Loro 1.0 & Keyhive FS Gap: https://loro.dev/blog/v1.0 · https://www.inkandswitch.com/keyhive/notebook/01/ · https://automerge.org/blog/2026-november/
- QR Capacity & Animated UR: https://developer.blockchaincommons.com/animated-qrs/ · https://ariaqr.com/learn/qr-code-version
- VeraCrypt SSD Deniability: https://veracrypt.io/en/Wear-Leveling.html · https://veracrypt.io/en/Plausible%20Deniability.html
- TPM 2.0 Bus Sniffing: https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/Studies/Attacks_TPM2/Study_Attacks_TPM2.pdf?__blob=publicationFile&v=9 · https://pulsesecurity.co.nz/articles/TPM-sniffing
- Tauri JS GC Memory Retention: https://github.com/orgs/tauri-apps/discussions/10852
- Kerckhoffs's Principle: https://ciphermuseum.com/ciphers/kerckhoffs.html
- VBB Impossibility & iO Status: https://www.boazbarak.org/Papers/obfuscate.pdf · https://arxiv.org/abs/2008.09317 · https://ieee-focs.org/FOCS-2022-Papers/pdfs/FOCS2022-4Bu7jGV9xIcveUWYj3oWoi/551900b023/551900b023.pdf
- Threshold PQC & NIST IR 8214C: https://csrc.nist.gov/pubs/ir/8214/c/final · https://arxiv.org/html/2609.03547v1 · https://dfns.co/labs
- Path ORAM & Obliviousness: https://github.com/Cosmian/oram · https://people.iiis.tsinghua.edu.cn/~gaomy/pubs/bulkor.s&p24.pdf · https://arxiv.org/html/2606.17358v3
- Capability Compartmentalization: https://docs.kernel.org/security/landlock.html · https://www.usenix.org/legacy/event/sec10/tech/full_papers/Watson.pdf
- Apple OS 26 PQC: https://support.apple.com/en-is/guide/security/secc7c82e533/web
