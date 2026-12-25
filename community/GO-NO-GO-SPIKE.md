# Go / No-Go Spike Plan (`community/GO-NO-GO-SPIKE.md`)

**Goal:** Prove or disprove BlindCell `v3`'s core engineering assumptions **in real code and measured benchmarks** *before* committing 12–16 weeks to a full `v0.1` build.

Any developer or researcher can pick up **one spike independently**, run it in a weekend, and report measurements using the [`Spike Benchmark`](../.github/ISSUE_TEMPLATE/03-spike-benchmark.yml) issue template.

> [!IMPORTANT]
> **Rule:** A failed spike is a **huge win**, not a failure. Discovering an incompatible crate, a slow `ORAM` write path, or a broken Arabic caret in Week 1 saves months of wasted engineering.

---

## Spike 1 — Dependency Graph, TCB Ceiling & Binary Hygiene

**Validates:** `G1` (`blindcell-tcb ≤ 35` crates), `G2` (`-C debuginfo=0`, no `GNU strip`), `G5` (zero `accesskit`/`wgpu`/`comet`).

- **Experiment:**
  1. Create a minimal two-workspace Cargo skeleton (`tcb/` and `shell/`) pulling:
     - `tcb/`: `aws-lc-rs`, `mlkem-native` / `mldsa-native` bindings (or check current crate availability), `argon2`, `hkdf`, `sha3`, `hmac`, `zeroize`.
     - `shell/`: `iced 0.14` (`--no-default-features` + `tiny-skia`), `cosmic-text` / `HarfRust`, `hayro (0.8.x/0.9.x — verify exact latest crate)` (`unsafe=OFF` check), `wasmi v2.0.4` (no JIT, lazy compilation OFF), `pulldown-cmark`.
  2. Compile with `cargo build --release --locked` and `RUSTFLAGS="-C debuginfo=0"` on Linux, macOS, and Windows (note exact Rust toolchain version).
  3. Inspect outputs with `cargo tree`, `nm`, `cargo deny check`, and binary file size.
- **Pass Criteria:**
  - Clean `--locked` build without C/LLVM symbol conflicts.
  - `blindcell-tcb` transitive dependency count **`≤ 35`** (or documented exact count + RFC if exceeded).
  - **`0`** `accesskit`, `wgpu`, or `comet` symbols in default `shell` binary.
  - Stripped binary size recorded against target (`19–28 MB` desktop).
- **Failure Pivot:** Pin/swap conflicting crates or isolate incompatible C builds into helper binaries before proceeding.

---

## Spike 2 — `THREEC-Cell` Mode A/B, `SP 800-227` Combiner & Failure-PRF Masking

**Validates:** Cryptographic envelope correctness, exact QR byte sizes, `Argon2id` unlock timing, and non-leaking failure behavior.

- **Experiment:**
  1. Implement `THREEC-Cell` Mode A (`2-of-2` parallel `AES-256-CTR ⊕ SHAKE256` split-stream) + `SP 800-227` length-prefixed combiner (`X25519 + ML-KEM-1024`, fixed `ctx = b"KZN3-V1"`) + `CTX CMT-4` (`HMAC-SHA3-256`) + failure-PRF masking (`P_i' = PRF(rnd_i)`).
  2. Run a differential cross-check against `OpenSSL 3.5.6+` (public inputs/KATs only).
  3. Measure: (a) exact serialized size for a `1 KiB` note (compare against **`4.59 KiB`** Mode A / **`6.24 KiB`** Mode B target), (b) `Argon2id (64 MiB, t=3, p=4)` unlock latency across laptop & phone, (c) timing distribution of valid vs. invalid share decrypts (check for branch/timing deltas).
  4. Test `Kani` / `Miri` on the fixed `SF-IPC` (`512 B` / `16,480 B`) frame parser.
- **Pass Criteria:**
  - 1-bit flip in `ek`, `ct`, header, or payload fails deterministically.
  - Decrypting with `Custody A` only or `Custody B` only yields indistinguishable constant-shape PRF output.
  - No `Miri` UB or `Kani` panic paths in `SF-IPC` framing.
  - Animated `BC-UR` QR test scan of the `1 KiB` note completes cleanly in `≤ 10 s` on a real phone camera.

---

## Spike 3 — `Path ORAM Z=5`, A/B Crash-Safe Stash & Flash Wear

**Validates:** Real disk latency, crash durability, uniform access patterns, and `kzn-metronome` TBW cost.

- **Experiment:**
  1. Build a ~500-LOC standalone Rust `Path ORAM` store (`N=1,024`, `16 KiB` blocks, `L=10` / 11 levels, `Z=5` slots/bucket, `R=179` fixed A/B stash, `fdatasync()` on every tick).
  2. Run **10,000** mixed read/write/chaff ops on (a) NVMe SSD, (b) SATA SSD, and (c) USB flash.
  3. Inject **`SIGKILL`** randomly mid-write **500 times** and verify recovery against the A/B superblock flip + two-phase commit transcript.
  4. Run statistical uniformity checks (chi-squared / entropy / ML classifier) comparing real reads vs. chaff ticks over raw block-offset I/O traces (`blktrace` / `strace`).
- **Pass Criteria:**
  - Zero vault corruption or silent rollback across all 500 `SIGKILL` tests.
  - Median NVMe op latency **`< 5 ms`** (target `< 3 ms`).
  - Raw I/O trace cannot distinguish reads, writes, repeated opens, or dummy ticks above chance.
  - Documented actual write amplification & battery impact at `1 s` (AC) and `5 s` (mobile) tick rates.

---

## Spike 4 — Arabic `RTL/LTR` BiDi, Tables & Sandboxed `hayro (0.8.x/0.9.x — verify exact latest crate)` PDF CDR

**Validates:** Document usability, CPU-only rendering performance, and hostile-file isolation.

- **Experiment:**
  1. Build a minimal `iced 0.14` (`tiny-skia` CPU-only) window with bundled `Noto Sans Arabic` + monospace Latin fonts via `HarfRust`.
  2. Render and edit a stress-test document mixing: Tunisian/Modern Standard Arabic, Persian `ZWNJ`, English inline code, URLs, GFM tables, math (`RaTeX`), `Trojan Source` (`CVE-2021-42574`) bidi overrides, `Variation Selectors` (`U+FE00–FE0F`, `U+E0100–E01EF`), `U+E0000–E007F` tags, and `EchoLeak` Markdown images.
  3. Run `hayro (0.8.x/0.9.x — verify exact latest crate)` (`unsafe=OFF`) inside a pre-allocated **`128 MiB` arena** *before* entering `SECCOMP_SET_MODE_STRICT`, lazily rendering a 100-page PDF + hostile test PDFs (embedded JS, custom fonts, transparency/blend Shadow Attacks, oversized images).
  4. Measure idle CPU, peak RAM at 4K resolution, first-page PDF latency, and verify `0` outbound network calls + clipboard `TTL = 15 s` sanitization.
- **Pass Criteria:**
  - Correct Arabic cursive joining, mixed `RTL/LTR` line wrapping, caret movement, and text selection.
  - `BiDi-Cage` flags/strips all 6 smuggling carriers in `llm-input` / clipboard-export mode while preserving Arabic/Persian shaping in `strict` mode.
  - Idle CPU **`< 1%`**, peak RAM **`< 150 MB`**, first PDF page **`< 250 ms`**.
  - Hostile PDFs cannot escape `SECCOMP_SET_MODE_STRICT`, allocate past `128 MiB`, hang past timeout, or trigger any external request.

---

## Decision Rule

- **All 4 pass (or minor tunable gaps):** Lock `v3` and open `v0.1` Alpha milestones.
- **Any spike fails fundamentally:** Open a Design RFC (`04-design-rfc.yml`), revise `v3.x`, and re-run only the affected spike before writing full app code.
