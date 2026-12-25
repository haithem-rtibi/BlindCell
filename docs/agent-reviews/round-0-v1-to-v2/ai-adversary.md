# Round 0 Review — AI Adversarial Security & Cryptanalysis Expert (`v1` → `v2`)

> **Archive Provenance:** Verbatim Round 0 adversarial AI critique delivered on **December 24, 2026** against [`docs/plans/plan-v1.md`](../../plans/plan-v1.md) *(original working codename: `Khazen`, renamed to `BlindCell` for open-source publication)*. Internal local filesystem paths have been sanitized. *(Note: Round 2 later corrected two unverified CVE aliases noted in early research — see [`STATUS.md`](../../../STATUS.md) and [`REFERENCES.md`](../../../REFERENCES.md) for citation hygiene notes.)*

---

## Executive Verdict

Plan `v1`'s cryptographic intuition (hybrid PQC + crypto-agility + air-gapped cold drop + OTP option) is well above average for a consumer notes app, **but the implementation plan is dangerously optimistic against real Dec 2026 AI adversaries**. It defends the strongest wall (AES-256 / ML-KEM-1024 math) while leaving wide-open side doors in **OS capture APIs, WebView/JS memory, compiler timing leaks, custom envelope/combiner design, metadata/blind-index ML inference, password/seed entropy, and open-source supply chain**. Worse, several specific claims in `v1` are **already broken or outdated as of Dec 2026** (most notably macOS `NSWindowSharingType::None`, Linux screen-capture exclusion, HQC pre-standard readiness, and `zeroize` across Tauri WebView IPC).

---

## 1. How Frontier AI Actually Attacks Plan `v1` in Dec 2026 (7 Concrete Attack Vectors)

### Vector 1: Automated AI Vulnerability Discovery, Custom-Crypto Bugs & Tauri WebView/IPC Exploitation
- **Dec 2026 reality:** Anthropic's Frontier Red Team (Oct 27, 2026) used an internal Claude model to discover **62 critical/high Chrome CVEs** (including 13 sandbox escapes), a Safari SOP-bypass data-only chain, an Android locked-device USB data-extraction chain, Windows kernel QUIC DoS (`CVE-2026-33096`), and a zero-click Linux kernel MPTCP root RCE (`CVE-2026-98432`); Google GTIG (Sep 30, 2026) measured monthly vulnerability disclosures doubling from **5,045 (Jan 2026) to 10,740 (Aug 2026)**.
- **Specific exposures in `v1`:**
  1. **Tauri v2 2026 security bugs:** `CVE-2026-42184` (`GHSA-7gmj-67g7-phm9`, May 2026, origin confusion in `is_local_url()`), plus `CVE-2026-95626` and `CVE-2026-95627` (Sep 24, 2026, XSS in Tauri framework and dialog plugin).
  2. **Custom `KZN1` parsing & non-standard KEM combiner:** Concatenating `X25519_ss || ML-KEM-1024_ss || [HQC-256_ss]` into `HKDF-SHA3-512` without binding every KEM ciphertext and public key violates `NIST SP 800-227`.
  3. **HQC-256 NOT production-ready:** As of Dec 10, 2026, NIST has not published even a draft of FIPS 207; HQC changed breaking specs twice (`v5.0` Aug 2025, `v5.1` Nov 2026) and suffered `CVE-2024-54137`, `CVE-2025-48946`, `CVE-2025-52473`.
  4. **OTP One-Time MAC gap:** Calling BLAKE3/HMAC there silently downgrades OTP integrity to computational security; requires an information-theoretically secure universal hash MAC (Carter-Wegman).
  5. **Decoy Vault breaks plausible deniability:** Even VeraCrypt suffered `GHSA-jjcr-75w7-58jp` (June 2026, zeroed sectors betraying hidden volumes).

### Vector 2: AI-Assisted Timing, Cache, Power & Compiler-Induced Side-Channel Extraction
- **`RUSTSEC-2026-0426` (Oct 30, 2026):** LLVM introduced secret-dependent conditional jumps into `conditional_sub_u32()` inside Rust's `orion` crate ML-KEM/ML-DSA math (`ML-DSA-87` on `x86_64-unknown-linux-gnu`).
- **`CVE-2025-66442` (Mbed TLS, Mar 31, 2026)** and **`CVE-2025-52473` (HQC, Jul 10, 2025):** Compiler optimizations silently broke constant-time guarantees.
- **Lund University (2026)** optimized HQC cache-timing full decryption oracle; **deep-learning profiling side-channel attacks on AES** (2026 *CMC* survey).

### Vector 3: OS-Level AI Capture Bypasses, WebView Accessibility Trees & Input/Memory Leaks
1. **macOS `NSWindowSharingType::None` is DEAD:** Apple marks it *"A legacy constant that macOS no longer uses."* On macOS 15+, `ScreenCaptureKit` ignores it (`tauri-apps/tauri#14200`).
2. **Windows `WDA_EXCLUDEFROMCAPTURE` & Recall bypassed in userland:** DLL injection (`Londopy/capture-bypass`, IOActive Aug 2026 Signal Desktop bypass) strips the flag; **TotalRecall Reloaded (Apr 9, 2026)** extracted Recall snapshots as an unprivileged user via COM.
3. **Linux has NO screen-capture exclusion:** Wayland intentionally omits window-level capture exclusion; X11 exposes the framebuffer.
4. **DOM & Accessibility Tree (`UIAutomation` / `AXUIElement` / Android `AccessibilityService`):** Computer-use AI agents read structured accessibility nodes directly—bypassing screenshot blockers completely.
5. **IME, spellcheck, voice dictation & clipboard history:** Capture text *before* encryption; 15-second clipboard wipe fails against immediate clipboard history daemons.
6. **Rust `zeroize` is theater across WebView IPC + `FTS5` / swap / cold-boot:** JS strings are immutable and garbage-collected (`nodejs/node#59965`, `tauri-apps/discussions#10852`); SQLite `FTS5` suffered `CVE-2026-156330` (Dec 19, 2026); firmware cold-boot (`UEberForensIcs`, May 2025).
7. **Android `FLAG_SECURE`:** Bypassed on rooted/hooked devices and does not stop compromised Accessibility services or lockscreen USB chains.

### Vector 4: Encrypted Traffic, Metadata & Blind-Index ML Fingerprinting
- **Bucket padding fails against temporal & graph ML:** ETA classifiers (`CNNRes-DIndRNN`, `NetTiSA`) reach **92–99% accuracy** from packet timing, burst rhythm, directionality, and size transitions (CRDT delta cadence, bucket crossings, `Iroh 1.0` peer graph, `S3/WebDAV` co-access).
- **Plaintext `KZN1` header** leaks app identity and `SuiteID` (isolating `OTP` / archival blobs).
- **Blind indexes (`BLAKE3 HMAC`) cracked by leakage-abuse:** `LAMa` (Aug 2025, `arXiv:2508.11563`) and 2026 SSE attacks recover plaintexts from access patterns + query frequencies.
- **`OpenTimestamps`** public calendar servers observe submitter IP + exact submission time + batching frequency.

### Vector 5: AI-Assisted Password & Passphrase Entropy Collapse
- **`PassLLM` (Zou et al., USENIX Security 2025)** achieves up to **31.6% targeted password recovery within 100 guesses** from OSINT/PII semantics—making `Argon2id` insufficient against human-chosen passphrases.
- **Irregular (Feb 2026)** showed LLM-generated passwords are predictable by design.

### Vector 6: Open-Source Supply-Chain Poisoning, "Slopsquatting" & AI-Assisted Malicious PRs
- **Slopsquatting** (USENIX Security 2025 / CSA Apr 19, 2026): **19.7%** of 2.23M AI code samples hallucinated package names (43% recurring identically); `react-codeshift` spread autonomously across 237 repos via AI coding agents.
- Subtle malicious PRs can inject nonce bias, weaken HKDF domain separation, or widen capability globs.
- Dependency bloat across Tauri + WebView + Loro + Iroh + SQLCipher defeats manual auditing.

### Vector 7: Physical / Cold-Gap & Hardware-Binding Contradictions
- `SLIP-39` recovery slots wrapping DEKs independently bypass TPM hardware binding (must be stated honestly); QR fountain parsers and USB BadUSB create attack surfaces on air-gapped machines; `unshare -n` doesn't stop RF/EM/acoustic emanations.

---

## 2. Critique of "Code Doesn't Know Its Mission / Zero Mutual Trust" Against AI

**Can AI reverse-engineer obfuscated open-source code? YES — trivially.**
- **SentinelLABS (Nov 30, 2026):** `VerifiedIDA` recovered the core logic of **BLA (Blind LLM Agents)**-protected malware and benchmarks in **under 5–7 minutes**, and BLA traps doubled as YARA signatures.
- **Quarkslab (Aug 20, 2026) & Elastic Security Labs (Apr 20, 2026):** Obfuscation only raises token/compute cost—never confidentiality.
- **D-Central / SRE-Bench (Sep 2, 2026):** ~32% full RE on realistic closed-source binaries (hits ~100% with full source code).
- **Avoid custom AI-generated ciphers:** Proprietary/long-tail math (like `HAWK-256`) is the fastest target for AI cryptanalysis.

**What *actually* defeats AI inspecting or compromising 1 component:**
1. Threshold / MPC Secret Splitting (`2-of-2` / `t-of-n` across separate trust domains)
2. Data-oblivious execution & uniform fixed-size headerless cells ("Blind Pipe")
3. Zero-trust OS-kernel capability sandboxes
4. Active chaff + constant-rate oblivious access patterns
5. Removing rich semantic UI surfaces (`DOM`/Accessibility trees) in Lockdown/Cold modes
6. Separate physical execution domains (hardware token / air-gapped Cold device)

---

## 3. Initial Round 0 Anti-AI Recommendations (Basis for Plan `v2`)

Proposed 6 MVP-buildable mechanisms: (1) headerless uniform **Blind-Cell** format replacing plaintext `KZN1`, (2) 3-process mutual-distrust split (`khazen-net`/`khazen-store`/`khazen-core`), (3) 2-share split-brain unlock, (4) constant-rate chaff + simplified oblivious slot ring + dropping `BLAKE3 HMAC` blind indexes, (5) removing WebView in Cold/Lockdown mode for a native Rust raster surface with anti-IME input, and (6) formal `SP 800-227` combiner + deferring `HQC-256` + Carter-Wegman OTP MAC + blinded `OTS` over Tor + CSPRNG passphrases + `cargo vet`/CT CI gates.

---

## 4. Verified Sources Cited in Round 0

- Anthropic Frontier Red Team (Oct 27, 2026): https://www.anthropic.com/research/discovering-vulnerabilities-with-claude
- Google GTIG Trends (Sep 30, 2026): https://cloud.google.com/blog/topics/threat-intelligence/vulnerability-discovery-and-exploitation-trends-in-the-ai-era
- OpenAI Vulnerability Response (Dec 8, 2026): https://openai.com/index/vulnerability-response-with-ai/
- NSA PQC Advisory (Dec 2, 2026): https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/
- NIST Statement (Dec 3, 2026): https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security
- Anthropic & OpenAI Joint Statement (Dec 5, 2026): https://www.anthropic.com/news/joint-statement-cryptography
- Anthropic Cryptanalysis (Jul 28, 2026): https://www.anthropic.com/research/discovering-cryptographic-weaknesses
- Cisco Outshift (Dec 11, 2026): https://outshift.cisco.com/blog/quantum/ai-cryptanalysis-post-quantum-cryptography
- `RUSTSEC-2026-0426`: https://psirt.com/advisory/RUSTSEC-2026-0426
- Mbed TLS `CVE-2025-66442`: https://mbed-tls.readthedocs.io/en/latest/security-advisories/mbedtls-security-advisory-2026-03-compiler-induced-constant-time-violations/
- Brandefense HQC Status (Dec 12, 2026): https://brandefense.io/pqc/standards/hqc/
- Lund University HQC Cache-Timing Oracle (2026): https://portal.research.lu.se/en/publications/breaking-optimized-hqc-the-first-cache-timing-full-decryption-ora/
- Deep-Learning SCA on AES Survey (2026): https://www.techscience.com/cmc/v87n1/66095/html
- NIST SP 800-227: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-227.pdf
- NIST IR 8214C: https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8214C.pdf
- SentinelLABS BLA (Nov 30, 2026): https://www.sentinelone.com/labs/blinding-llm-agents-open-source-tool-aims-to-defeat-ai-assisted-reverse-engineering/
- Quarkslab Anti-AI RE (Aug 20, 2026): https://blog.quarkslab.com/defeating-ai-assisted-reverse-engineering-or-at-least-trying-to.html
- Elastic Security Labs LLM RE (Apr 20, 2026): https://www.elastic.co/security-labs/threat-command/llm-reversing-vs-llm-obfuscation
- D-Central 32% Binary Barrier (Sep 2, 2026): https://d-central.tech/llm-binary-reverse-engineering-32-percent/
- IOActive Signal `contentProtection` Bypass: https://www.ioactive.com/signal-windows-desktop-contentprotection-bypass/
- `capture-bypass`: https://github.com/Londopy/capture-bypass
- TotalRecall Reloaded / Recall Status: https://rarebuildsoftware.com/blog/microsoft-recall-windows-11-disable-2026.html
- Tauri `#14200` (macOS 15+): https://github.com/tauri-apps/tauri/issues/14200
- Apple `NSWindow.SharingType.none`: https://developer.apple.com/documentation/appkit/nswindow/sharingtype-swift.enum/none
- Linux Screen-Capture Exclusion Discussions: https://discuss.kde.org/t/exclude-application-from-capture/34171 · https://raoufabedini.dev/write-ups/invisible-window-research
- Tauri CVEs: https://github.com/advisories/GHSA-7gmj-67g7-phm9 · https://www.sentinelone.com/vulnerability-database/cve-2026-95626/ · https://www.sentinelone.com/vulnerability-database/cve-2026-95627/
- JS Immutable Strings & Tauri Zeroization: https://github.com/nodejs/node/issues/59965 · https://github.com/orgs/tauri-apps/discussions/10852
- Voice Dictation Privacy (2026): https://aiche.app/comparisons/voice-typing-privacy-comparison-2026
- Accessibility Tree & AI Agents: https://www.searchenginejournal.com/the-accessibility-tree-is-how-ai-agents-read-your-site-its-breaking/578171/
- SQLite FTS5 `CVE-2026-156330`: https://www.vulncheck.com/advisories/sqlite-before-3.55.0-memory-leak-via-fts5-sqlite3fts5exprand
- UEberForensIcs Cold-Boot (May 2025): https://arxiv.org/html/2505.05697v1
- VeraCrypt `GHSA-jjcr-75w7-58jp`: https://github.com/veracrypt/VeraCrypt/security/advisories/GHSA-jjcr-75w7-58jp
- Encrypted Traffic ML: https://www.mdpi.com/1999-5903/18/1/8 · https://www.ijsat.org/papers/2025/4/9559.pdf
- `LAMa` & SSE Leakage-Abuse: https://arxiv.org/html/2508.11563v1 · https://arxiv.org/html/2603.07030v1
- OpenTimestamps: https://opentimestamps.org/
- Path ORAM & Concurrent ORAM: https://arxiv.org/html/1202.5150v3 · https://arxiv.org/html/2512.12006v2
- `PassLLM` (USENIX Security 2025): https://www.usenix.org/conference/usenixsecurity25/presentation/zou-yunkai
- Irregular Vibe Passwords (Feb 2026): https://www.irregular.com/research/vibe-password-generation
- CSA Slopsquatting (Apr 19, 2026): https://labs.cloudsecurityalliance.org/research/csa-research-note-slopsquatting-ai-supply-chain-20260419-csa/
