# Threat Model (`THREAT_MODEL.md`)

**Status:** Draft Specification (`v3` Blueprint — Pre-Code, Pending External Review)

BlindCell prefers **uncomfortable honesty over false confidence**. Read both what `v3` is designed to stop and what **no software running on a single compromised computer can ever stop**.

---

## 1. Assets Protected

1. **Note, task, table, and PDF plaintext** (at rest, in transit, and during editing/search).
2. **Long-term identity & vault root keys** (`THREEC-Cell` Mode A/B shares, `Codex32` recovery quorum, signing keys).
3. **Metadata & behavioral patterns** (note count, logical size, read vs. write, access frequency, edit cadence, file format type).
4. **Integrity, ordering & authorship history** (Merkle-DAG roots, epoch counters, tamper & rollback resistance).

---

## 2. Threat Actors Considered

- **Cloud / Relay / Storage Thief:** Steals `.kznvault` files, backups, or sync relay streams.
- **Malicious Document Author:** Crafts weaponized PDFs, fonts, Markdown/XSS, `SVG`, `Zip` bombs, `CSV` formulas, `EchoLeak` links, or Unicode `BiDi`/invisible-tag prompt injections.
- **Hostile AI Agent / Traffic Analyst:** Runs automated reverse-engineering, fuzzing, `PassLLM` cracking, `LAMa` frequency attacks, or ML encrypted-traffic classifiers (`ETA`/`Whisper Leak`/`WFCAT`).
- **Compromised Single Component or Supply-Chain Crate:** Gains code execution inside `kzn-cdr`, `kzn-ui`, `kzn-oram-store`, or one custodian (`Custody A` *or* `Custody B`), or tampers with one compiler/build tool (`GNU strip` / `slopsquatting`).
- **Hostile OS / Kernel / BIOS / Firmware / Silicon *(Addressed ONLY via `Split-Silicon`)*:** Compromised Ring-0 kernel, hypervisor, `UEFI/SMM`, `Intel ME`/`AMD PSP`, `TPM 2.0`, DMA device, or OS-embedded AI screen agent (`Recall`/`Click to Do`/`Siri AI`/`Pixnapping`).

---

## 3. In-Scope Protections (`v3` Design Goals)

| Threat | Mechanism | Honest Caveat |
| :--- | :--- | :--- |
| Stolen disk, cloud dump, or stolen relay | `THREEC-Cell` (`X25519 + ML-KEM-1024` via `SP 800-227` + `CTX CMT-4` + `HMAC-SHA3-256`) + headerless fixed-size blocks | Assumes keys/recovery quorum are not compromised and CSPRNG/entropy isn't fully biased across all sources. |
| Single compromised software component (`kzn-cdr`, `kzn-oram-store`, `kzn-custody-a` *or* `b`) | 5-process OS isolation (`Desktop`/`Qubes`) + `SF-IPC` + `wasmi v2.0.4` + `Split-Stream` `2-of-2` custody | On mobile (`iOS`), single-process `wasmi` fault domain is weaker than desktop multi-process isolation (explicit UI notice required). |
| Weaponized PDF / Markdown / XSS / `EchoLeak` / `BiDi` / `Zip` / `CSV` | `KZN-DIODE-CDR` (`hayro 0.8.x/0.9.x (exact pin in Spike 1) unsafe=OFF`, `128 MiB` pre-alloc + `SECCOMP_SET_MODE_STRICT`, rasterized `RGBA8`, `pulldown-cmark` AST, `RaTeX`, `BiDi-Cage`, no network fetch) | Visual/low-contrast prompt injections inside rendered PDF pixels can still affect *external* VLMs if a user screenshots/exports the page. |
| Access-pattern & storage-level leakage | `T1` `Path ORAM Z=5` (`R=179` A/B stash, uniform `fdatasync`) + `T2` `256 KiB` `Melbourne Shuffle` pool | Same-epoch repeated opens on `T2` still narrow candidates unless pinned inside `T1` (`≤ 16 MiB`) or reshuffled every `R` opens. |
| Timing / burst ML classifiers | `kzn-metronome` (`High-Silence` profile: `1 s` AC / `5 s` mobile / optional `500 ms` + `T3` disabled) | `Daily Balanced` (default) trades traffic silence for battery & flash longevity. |
| Rollback / split-view equivocation | Two-phase `PREPARE → Tier 1 Atomic NV → Tier 0 A/B Flip` + `SLH-DSA-256s` epoch anchors + blinded witness `B_e` | Local-only rollback detection cannot defeat host snapshot rollback without an external witness (`Tier 1`). |
| Human-chosen weak passphrases (`PassLLM`) | Enforced CSPRNG-generated passphrases + `Argon2id` + `Codex32` (`BIP-93`) checksummed shares | User-chosen passwords outside the app's generator bypass this defense. |
| Compiler / `strip` / AI supply-chain poisoning | Two-workspace TCB split (`≤ 35` crates), `-C debuginfo=0`, `mrustc` DDC, `cargo vet`/`deny`, FIDO2-protected maintainer `CODEOWNERS` + signed commits/tags on `PR Quarantine` paths (`.cursorrules`, `AGENTS.md`, `.mcp.json`, `build.rs`, etc.) | Does not guarantee zero logic bugs — requires external human audit. |
| Accessibility-tree & GPU VRAM text leakage | `iced 0.14 tiny-skia` (CPU-only, no `wgpu`/`comet`/`AccessKit` by default) + pinned bundled fonts (`HarfRust`) | Opt-in `--features a11y` build re-enables screen-reader tree with a persistent warning banner. |

---

## 4. Irreducible Single-Host Limits (OUT OF SCOPE on One Device)

> [!CAUTION]
> **Mathematical/Physical Reality:** No software running on a single computer that displays plaintext on screen can guarantee confidentiality if that *same* computer has a compromised:
> - **OS Kernel (`Ring-0`) or Hypervisor** (reads process DRAM, keystrokes, framebuffer, defeats `Landlock`/`seccomp`/`mlock`/`memfd_secret`).
> - **`UEFI / SMM` Bootkit or `Intel ME / AMD PSP / Pluton` Firmware** (operates below Ring-0 invisibly).
> - **Physical `DMA` / `PCIe` / `Thunderbolt` or Cold-Boot DRAM Attack** (reads physical RAM directly).
> - **OS-Embedded Privileged AI Agent** (`Windows Recall`/`Click to Do`, `macOS/iOS Siri AI`, `Android 17` Content Capture / `Pixnapping`, `Wayland` compositor portals).
> - **Physical Analog Hole** (camera pointed at screen, shoulder-surfing, acoustic/EM side-channels).
> - **Coercion / Rubber-Hose Attack** (BlindCell intentionally removes SSD `Decoy Vault` claims so it does not create lethal false confidence).
> - **Physical Single-Vendor Silicon Backdoor** (CPU microcode / RNG hardware bias across all custody shares on one chip).

### Mitigation: **`Split-Silicon` Physical Separation**
To reduce the blast radius of a compromised OS, BIOS, firmware, or chip vendor toward zero, BlindCell defines an opt-in multi-device topology:
- **Tier 0:** Daily online computer (untrusted display/staging).
- **Tier 1:** Offline spare phone / `FIDO2` token holding `Custody B` + external monotonic `seq_max`.
- **Tier 2 *(optional)*:** Radio-absent open-RTL **`Precursor` / `Baochip` running `Xous`** as a one-way optical "Cold Glass" viewer fed by `BC-UR` QR codes.

---

## 5. Non-Goals

- **Public blockchain note storage** (permanently exposes ciphertext to *Harvest Now, Decrypt Later* scraping).
- **Security-through-obscurity / anti-AI obfuscation** (provably ineffective; harms auditability).
- **Anti-OCR / adversarial font perturbations** (defeated by modern VLMs and `LightShed`).
- **Cloud-account plaintext sync or built-in LLM features** (zero telemetry, zero LLM SDKs invariant).
