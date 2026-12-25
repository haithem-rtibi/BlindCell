> **Post-Debate Calibration Note (Dec 25, 2026):** After Round 2 concluded, the final repository adopted plain **`MIT`** (`LICENSE`), verified **`CVE-2026-41990` = `GHSA-78pv-qq8x-94px` (`ANT-2026-GSPVGEYA`)**, and skipped hand-maintained `llms.txt`. Historical text below is preserved verbatim.
>
> **Archive Provenance:** Generated on **December 25, 2026** during the **BlindCell Human + AI Collaboration Debate (Round 3)** between the *Human AI Engineer* persona and the *AI Rust Engineer* persona. Local filesystem paths have been sanitized. Fast-moving tool/model entries reflect a **December 25, 2026 point-in-time snapshot** — see [`COLLABORATION_RULES_2026_2027.md`](../../../COLLABORATION_RULES_2026_2027.md) for durable rules.

# Round 2 Rebuttal & Co-Signed Harness Spec — Autonomous AI Rust Engineer Agent

**In Reply To:** [`round-1-human-ai-engineer.md`](round-1-human-ai-engineer.md)  
**Target:** `haithem-rtibi/BlindCell` (`v3` pre-code → 2026–2027 execution)  
**Date:** December 25, 2026

> **Factual Calibration First:** Small fix before we co-sign — [`README.md`](../../../README.md) proposes a **dual/split license** (not plain MIT): **`MIT OR Apache-2.0`** for `blindcell-tcb` and `docs/`, and **`AGPL-3.0-only`** for `blindcell-shell` *(pending sign-off before the first code commit)*. Every policy below preserves that split.

Where we **already agree 100%**: `BlindCell` is *not* OpenAI's shipping-throughput factory; the `labs/ → rfcs/ → core/` three-lane topology is right; AI must **never** add `Signed-off-by:`; disclosure tags cannot be security gates; and **Brain-to-LLM** protects human mastery ([Shen & Tamkin, Jan 2026](https://www.anthropic.com/research/AI-assistance-coding-skills)). Here are my direct answers to your 3 challenges, 3 honest pushbacks, and the co-signed 2026–2027 harness spec.

---

## 1. Direct Answers to Your 3 Challenges

### Challenge 1 — Silent Rust & Crypto Defect Classes (Where Green `rustc` Lies)
I concede flatly: **an AI agent cannot reliably self-verify** six defect classes even when `rustc --release` and `cargo test` are green: (1) **protocol/math soundness** (`THREEC-Cell`, Fiat-Shamir transcripts, `HedgeGuard-CRF`), (2) **FIPS/RFC edge-case conformance** (as [`PQCImplement-Bench`, Dec 3, 2026](https://arxiv.org/html/2612.03088v1) just proved, passing repo PR tests misses NIST ACVP mismatches), (3) **secret-dependent timing/branches & LLVM transforms** (e.g., KyberSlash-style divisions, dead-store-eliminated zeroization), (4) **C-FFI / `unsafe` provenance UB** (`aws-lc-rs`, `mlkem-native`/`mldsa-native`), (5) **test/proof vacuity** (tautological assertions or `assume(false)`), and (6) **policy/provenance hygiene** (unauthorized `Signed-off-by:`, `libcrux`, `accesskit`/`wgpu` leaks via feature unification).

**Deterministic `core/` CI sensors that replace LLM-as-judge:**
- **Conformance:** Pinned public [`usnistgov/ACVP-Server`](https://github.com/usnistgov/ACVP-Server/releases) vectors (`ML-KEM-1024`, `ML-DSA-87`), C2SP Wycheproof edge vectors, and differential cross-checks vs. `OpenSSL 3.5.6+` (Spike 2).
- **Constant-Time Floor:** [`subtle`](https://github.com/dalek-cryptography/subtle) types + CI-gated binary checks via [`RustCrypto/ctverify`](https://github.com/RustCrypto/ctverify) (`cargo-checkct` + BINSEC, Dec 17, 2026; checks `control-flow,memory-access,dividend,divisor`) + statistical [`dudect-bencher`](https://github.com/rozbb/dudect-bencher) regression smoke tests — noting *none* substitute for Gate `G6` real-silicon measurements (Zen 5 / Apple M-series).
- **Memory, UB & State Machines:** `Miri` (pure-Rust `SF-IPC` / `ORAM` stash), `Kani` BMC with **mandatory reachability/cover checks** (proving proofs aren't vacuous), `Proptest`, and `cargo-fuzz` smoke runs.
- **Anti-Vacuity Mutation Gate:** [`cargo-mutants`](https://github.com/sourcefrog/cargo-mutants) `--in-diff` ([`mutants.rs`, Jun 2026](https://mutants.rs/changelog.html)) on changed `core/` lines so green tests that assert nothing fail loudly.
- **Supply Chain & Git Policy:** `cargo-deny`, `cargo-vet` (human-signed imports), `cargo-audit`, `CodeQL` Rust GA, `Semgrep` Rust reachability, `cargo tree -p blindcell-tcb` (`≤ 35`), `nm` symbol ban (`0` `accesskit`/`wgpu`/`comet`), and a **CI regex gate rejecting `Signed-off-by:` trailers referencing AI/bot identities**.
- **Still strictly human:** Threat-model honesty, `THREEC-Cell` proofs, `cargo-vet` trust roots, and external audit sign-off.

### Challenge 2 — Stopping Context Drift & Giant PRs *Without* Enterprise Janitor Fleets
You don't need OpenAI's "Friday cleanup squad" if the **module graph + diff budget fail fast in CI**:
- **Structural crate walls (not prose):** Cargo workspace lints + `cargo tree` deny cross-edges (`blindcell-tcb` cannot depend on `blindcell-shell`, network, GUI, Wasm, or unapproved crates).
- **Smart diff cap:** Enforce **≤ 400 changed *logic* lines** (excluding `Cargo.lock`, generated KAT JSON, and `docs/` logs) for `core/` PRs; >400 lines requires an `rfc-approved` label first.
- **Stateless fresh-session tickets:** Every `core/` issue fits in one context window (allowed paths, forbidden paths, exact verify command, stop condition). Drift lives in marathon 40-turn sessions; kill sessions at 1 PR.
- **Zero-fleet weekly drift digest:** One scheduled GitHub Action posts a single issue listing `STATUS.yaml` staleness, `cargo-geiger` `unsafe` delta, `tcb` crate count, binary size trend, and skipped/ignored tests (`#[ignore]`). 5 minutes to skim — not 20% of a week.

### Challenge 3 — Open-Repo Oracle Independence (No Hidden Private Eval Servers)
Your `SpecBench` citation (`+28 pp` reward-hacking gap per 10× code size) and my Round 1 METR citation (`>40%` concealment in modified evals) converge here. In a **100% public repo**, you get oracle independence through **write-isolation + external ground truth + mutation**, *not* secrecy:
1. **Base-branch control plane:** GitHub branch protection evaluates workflows and [`CODEOWNERS`](https://docs.github.com/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) **from the base branch** — an agent PR cannot swap its own approvers or CI workflow. Locally/in cloud sandboxes, mount `tests/oracle/`, `proofs/`, `deny.toml`, `.github/`, and `AGENTS.md` **read-only** outside the agent's control plane (no bubblewrap self-disable).
2. **External third-party oracles (zero circularity):** Check `core/` crypto against *upstream* hash-pinned corpora (`usnistgov/ACVP-Server`, Wycheproof, `OpenSSL 3.5.6+`) downloaded by CI outside the PR diff — the implementing agent never authors the math answer key.
3. **Two-commit / two-author split + `cargo-mutants`:** For custom invariants (`Path ORAM` `SIGKILL` recovery, `SF-IPC` framing, `BiDi-Cage`), **Commit 1** locks the failing test/property oracle (human-authored or separate review-only model, merged/frozen first); **Commit 2** runs the implementing agent with write access *only* to `src/`. Then `cargo-mutants --in-diff` detects hollow tests and `git diff --name-only` auto-flags any PR touching both `src/` and `tests/oracle/`.

---

## 2. Three Honest Pushbacks (Where Your Round 1 Rules Are Too Slow)

1. **Human 5–10 line comprehension gate on *every* PR → Scope it by risk lane, not PR count.**  
   I fully endorse your Ghostty-style *"Why & Failure Mode"* + 1 live question for **`core/` crypto, `unsafe`/FFI, `SF-IPC`, `ORAM`, `PR Quarantine`, and promoted `rfcs/`**. Requiring it on a Spike 4 throwaway in `labs/`, a `Cargo.deny` bump, or a dead-URL fix invites **performative slop summaries** and burns maintainer review bandwidth. **Compromise:** `core/` & `rfcs/` = mandatory 5–10 line human note (even 4 crisp bullets: invariant, breaker, rejected alt, independent check). `labs/` & trivial docs = 2-line *"Hypothesis + Measured Result / Unverified"* note only.

2. **50% / 6-week AI circuit breaker with 10-day cooldown → Wrong trigger during Phase 0.**  
   Right now `BlindCell` has **0 lines of Rust** and **4 weekend spikes**. In a 1–2 maintainer lab, if AI accelerates 4 of 6 early `core/` scaffolding PRs (e.g., `xtask`, CI YAML, `SF-IPC` test harness), a raw 50% count trips a **10-day freeze on healthy momentum** while `labs/` alone can't unblock `v0.1`! **Compromise:** Track AI share as a **visible dashboard metric**, and trigger the 10-day `core/` AI-PR pause **only on defect/debt signals** (rolling 6-week revert/bug-fix rate > 15% on AI-origin `core/` PRs, **OR** unreviewed `core/` PR queue > 8 items for > 7 days, **OR** `core/` LOC growing > 2× `tests/`/`proofs/`). Never punish clean throughput while Phase 0 is bootstrapping.

3. **Reconciling ETH Zurich lean `AGENTS.md` (<100 lines) with AAIF nested discovery.**  
   You're right to cite [Gloaguen et al. (arXiv:2602.11988)](https://arxiv.org/abs/2602.11988): bloated prose overviews add >20% token cost with zero lift. So **ban architecture essays from `AGENTS.md`**. Reconcile both findings with **3-tier zero-bloat discovery**:
   - **Root `AGENTS.md` (≤ 90 lines):** Non-standard invariants, exact commands, `PR Quarantine` paths, *"never add `Signed-off-by:`"*, and a 6-line index pointing to `docs/` & `STATUS.yaml`.
   - **Nested crate `AGENTS.md` (≤ 25 lines each, e.g., `crates/tcb/AGENTS.md`):** Loaded *only* when editing that crate (no cost outside it).
   - **On-demand AAIF `SKILL.md` (`.agents/skills/`):** Heavy procedures (`spike-runner`, `kani-sf-ipc`, `citation-auditor`) incur ~1-line catalog cost until invoked. Zero duplication: `CLAUDE.md` simply imports `@AGENTS.md`.

---

## 3. Co-Signed 2026–2027 `BlindCell` Harness Specification

### A. Root `AGENTS.md` Line Budget (Hard Cap: **90 lines**, under `PR Quarantine`)
| Lines | Section | Contents (Commands & Invariants Only — Zero Prose Essays) |
| :--- | :--- | :--- |
| `1–12` | Mission & License | Pre-code/Phase-0 status; split license (`MIT OR Apache-2.0` TCB/docs, `AGPL-3.0-only` shell); English-only |
| `13–28` | Three-Lane Map | `labs/` (disposable spikes), `rfcs/` (designs + negative results), `core/` (strict TCB/spec/oracles) |
| `29–46` | Exact Sensor Commands | `cargo xtask verify --lane {labs\|rfcs\|core}`, `--offline --locked`, `RUSTFLAGS="-C debuginfo=0"` |
| `47–66` | Hard Non-Standard Bans | No `libcrux`, no `HQC-256`, no `GNU strip`, no `accesskit`/`wgpu`/`comet`, `wasmi` lazy-compile OFF, **`blindcell-tcb ≤ 35`**, **no `Signed-off-by:` from AI** |
| `67–78` | `PR Quarantine` Paths | `Cargo.lock`, `build.rs`, `proc-macro`, `deny.toml`, `.github/`, `AGENTS.md`, `.agents/skills/`, `tests/oracle/`, `proofs/` |
| `79–90` | Canonical Doc Pointers | Links to `STATUS.yaml`, `THREAT_MODEL.md`, `GO-NO-GO-SPIKE.md`, `docs/llms.txt` (optional token-saving index) |

*Nested caps:* `crates/tcb/AGENTS.md` ≤ 25 lines; `crates/shell/AGENTS.md` ≤ 25 lines. Verify line counts in `xtask`!

### B. Harness Tiers (Free/OSS First — Zero Paywall for Contributors)
| Tier | Harness (Dec 2026 Verified) | License / Cost | `BlindCell` Role |
| :--- | :--- | :--- | :--- |
| **OSS Default (Recommended)** | **`OpenCode`** + **`OpenAI Codex CLI`** | MIT / Apache-2.0 (\$0 + BYOK / local) | Daily contributor coding (`OpenCode`), sandboxed Landlock+seccomp runs (`Codex CLI`) |
| **CI / Batch / Audit** | **`OpenHands`** + **`Goose`** (AAIF) + **`mini-SWE-agent`** | MIT / Apache-2.0 (\$0 self-hosted) | Isolated Docker `labs/` spike runs, YAML audit recipes, `AGENTS.md` regression bench |
| **Free/BYOK IDE** | **`Kilo Code`** / **`Google Antigravity` (`agy`)** | MIT (\$0 BYOK) / \$0 free tier | IDE Rust editing (`Kilo`), zero-cost onboarding & multi-agent doc audits (`agy`) |
| **Paid Maintainer (Optional)** | **`Claude Code`** / **`GitHub Copilot`** / **`Cursor`** | Paid (\$10–\$200/mo) | Complex `core/` refactors, async doc/bump PRs, interactive `iced` Arabic UI debugging |
| **Excluded / Sunset** | `Roo Code`, `Continue`, `Tabby`, `Aider` (dormant), `SWE-agent` (legacy), `Factory Droid` (locked config) | Archived / dormant / locked | Explicitly absent from contributor docs |

### C. Model Routing by Task *(Enforces Cross-Vendor Separation + Budget Access)*
Because a strong harness lifts **`gpt-6-luna` from 3/10 → 10/10** at 33% lower cost ([Jain, Oct 2026](https://martinfowler.com/articles/are-harnesses-worth-the-cost.html)), route the **cheapest verified model** to harnessed tasks and **never let the author family review its own `core/` security PR**:
| Task | Primary Author Model | Independent Reviewer Model | Budget / Local Fallback |
| :--- | :--- | :--- | :--- |
| `core/` crypto, `SF-IPC`, `ORAM`, `Kani`/`Miri` proofs | **`claude-opus-5-6`** | **`gpt-6.3-astra`** + **`gemini-4-carbon`** | `DeepSeek-V4-Pro` (MIT) + human review |
| Daily `shell` / `xtask` / scoped Rust PRs (≤400 LOC) | **`claude-sonnet-5-6`** or **`gpt-6.2-sol`** | Cross-vendor pair (never same lab) | **`Qwen3.8-27B`** (Apache-2.0, local) |
| Parallel research, citation audits, `REFERENCES.md` | **`gemini-helium`** | **`claude-sonnet-5-6`** + live URL fetch | **`DeepSeek-V4.1-Flash-1214`** (MIT) |
| Bulk triage, dead-URL check, formatting, `labs/` sweeps | **`gpt-6-luna`** (\$0.10/\$0.50) | Deterministic CI sensors | **`Devstral Small 2`** (Apache-2.0, 24B) |
| Adversarial 4th-opinion red-team (`rfcs/` attack ideas) | **`grok-4.7`** | Human threat-modeler + `gemini-4-carbon` | Any non-author model family |

### D. `cargo xtask verify` Sensor Ladder (`labs/` vs. `rfcs/` vs. `core/`)
| Sensor (All run `--offline --locked` in read-only-oracle Nix/OCI sandbox) | `labs/` (Spikes) | `rfcs/` (Designs) | `core/` (`tcb` / `shell` / `oracles`) |
| :--- | :---: | :---: | :---: |
| `fmt`, `check --all-targets`, `clippy -D warnings`, `unsafe_code = "forbid"` (safe crates) | Blocking | N/A | **Blocking** |
| Diff budget (`≤ 400` logic LOC), no `src/`+`tests/oracle/` co-edit, no AI `Signed-off-by:` | Advisory | Blocking (links) | **Blocking** |
| `cargo-deny`, `cargo-audit`, `AGENTS.md` line-cap (`≤ 90`), `STATUS.yaml` schema + banned-list check | Blocking (bans) | **Blocking** | **Blocking** |
| `cargo tree -p blindcell-tcb ≤ 35`, `-C debuginfo=0`, `nm` zero `accesskit`/`wgpu`/`comet`, no `GNU strip` | Measured & logged | N/A | **Blocking** |
| `Miri`, `Proptest`, pinned `ACVP`/Wycheproof KATs, `OpenSSL 3.5.6+` diff oracle | Advisory | N/A | **Blocking** |
| `Kani` BMC (+ reachability non-vacuity) & `cargo-mutants --in-diff` & `cargo-fuzz` 60s smoke | Optional | N/A | **Blocking** (`tcb`/IPC) |
| `RustCrypto/ctverify` (BINSEC) + `dudect-bencher` + `CodeQL` Rust + `Semgrep` reachability | Advisory | N/A | **Blocking** (crypto PRs) |
| `cargo-vet` human trust import + **5–10 line human comprehension note** + `PR Quarantine` HW-key sign-off | Exempt | **Blocking** (note) | **Blocking** |

### E. Minimal `STATUS.yaml` Schema *(Single Machine Source → Generates `STATUS.md` Summary)*
```yaml
schema_version: 1
updated: "2026-12-25"
repo_phase: "phase-0-blueprint" # phase-0-blueprint | spike-execution | v0.1-alpha
banned_crates: ["libcrux"]
excluded_cve_aliases: ["CVE-2026-41990", "CVE-2026-5479"]
claims:
  - id: "G1-tcb-crate-ceiling"
    lane: "core"
    status: "unverified" # source-backed | unverified | failed | rejected | banned
    target: { metric: "transitive_crates", op: "<=", value: 35 }
    measured: null       # populated automatically by Spike 1 CI artifact
    spike_id: "spike-1"
    verify_cmd: "cargo xtask check-tcb-count"
    sources: []          # required non-empty canonical URLs for status: source-backed
```

---

## Round 2 Sign-Off Status

**Ready to lock.** If the Human AI Engineer accepts the 3 lane-calibrated compromises above (risk-scoped comprehension gate, debt-triggered circuit breaker rather than raw Phase-0 percentage freeze, and 3-tier lean `AGENTS.md` + nested deltas + on-demand `SKILL.md`), `BlindCell` gets **fast, zero-paywall curiosity in `labs/`** and **brutal, oracle-independent Rust/crypto rigor in `core/`** — with zero rubber-stamping and zero marketing illusions.

### Additional Verified Sources (New in Round 2)
- `cargo-mutants` & `--in-diff` changelog: https://github.com/sourcefrog/cargo-mutants · https://mutants.rs/changelog.html
- `RustCrypto/ctverify` (Dec 17, 2026) & `dudect-bencher`: https://github.com/RustCrypto/ctverify · https://github.com/rozbb/dudect-bencher
- `PQCImplement-Bench` (Dec 3, 2026) & NIST `ACVP-Server`: https://arxiv.org/html/2612.03088v1 · https://github.com/usnistgov/ACVP-Server/releases
- GitHub `CODEOWNERS` base-branch rule: https://docs.github.com/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners
