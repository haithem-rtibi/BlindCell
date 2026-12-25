# Human + AI Collaboration Rules (Late 2026 → End of 2027)

**Status:** Co-designed and debated across two rounds between our **Human AI Engineer** and **AI Rust Engineer** personas (see [`docs/agent-reviews/round-3-human-ai-collab/`](docs/agent-reviews/round-3-human-ai-collab/)). Fast-churning tool/model versions live separately in [`docs/harness-landscape-2026-12.md`](docs/harness-landscape-2026-12.md) so these rules stay durable through **end of 2027**.

> **Core Thesis:** Borrow 2026's **Harness Engineering** mechanics (`Guides` + deterministic `Sensors`), but invert the enterprise goal: instead of maximizing raw code throughput, optimize for **human deep learning, verifiable truth, creative discovery, and AI-speed feedback loops**.

---

## 1. Three-Lane Repository Topology

Do **not** drown a curiosity lab in enterprise bureaucracy — and do **not** let sloppy agent PRs rot the cryptographic core. Separate work into **three distinct lanes**:

| Lane | Path | Purpose | Human Review Rule | AI Disclosure & Proof | Sensor Tier |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Lane 1: Lab / Spikes** | `labs/`, `experiments/spikes/*` | Playful exploration, crazy math/crypto trials, Spike 1–4 races, intentional failures | **Zero line-by-line blocking review** (14-day auto-archive; keep failures!) | 2-line **Hypothesis / Result** note + assisting model/harness in PR body | Fast checks (`< 3 min`): compiles/runs + emits immutable receipt to `spike-telemetry/` |
| **Lane 2: RFCs & Research** | `docs/rfcs/`, `docs/` | Architecture changes, citation audits, `research-open` conjectures, attack hypotheses | Peer/maintainer discussion + primary-source spot check | Disclose AI research assistance; human confirms cited URLs exist & say what's claimed | Markdown link audit + path/secret leak scan + YAML check |
| **Lane 3: Core (`PR Quarantine`)** | `blindcell-tcb`, `blindcell-shell`, `Cargo.lock`, `build.rs`, `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `.mcp.json`, `.agents/skills/`, `deny.toml`, `vet.toml`, `tests/oracle/`, `proofs/`, `STATUS.md`, `STATUS.yaml`, `.github/workflows/` | Trusted computing base, security invariants, control-plane rules | **Mandatory human comprehension gate (`5–10` human-authored lines)** + `author != reviewer` vendor diversity | Never use agent `Signed-off-by:`; CI rejects it. Sponsor/donated help disclosed openly (`GOVERNANCE.md`) | Full heavy CI (`cargo xtask verify` + `ACVP`/`Wycheproof` + `ctverify` + `Miri`/`Kani` + `cargo-mutants --in-diff` + `cargo-deny`/`vet`) |

---

## 2. Ten Durable Rules for 2026–2027

1. **Sensors Beat Debates (`No Green Prose`):** Agent-to-agent reviews catch design flaws early, *never* correctness. Whenever an assertion can be tested by a compiler, `fuzzer`, `Kani`/`Miri`, KAT vector, `nm`, or benchmark, **the machine decides — not prose.**
2. **Disclosure Is Transparency, Not a Security Gate:** State which model/harness assisted in the PR body (mirroring modern OSS pragmatism — Linux dropped mandatory `Assisted-by:` honor-system gates in Oct 2026). **Never play "AI detective"** on contributor prose; ESL English is warmly welcomed.
3. **No AI `Signed-off-by:` / Human Accountability Only:** Humans own every merge into `core/`. Automated CI blocks AI-authored sign-off trailers.
4. **Two-Commit Oracle Independence (Stop Reward Hacking):** For `agent-ready` `core/` issues:
   - **Commit 1 (Human / Audited):** Locked failing oracle/test harness inside `tests/oracle/` or `proofs/` + numerical pass/fail thresholds.
   - **Commit 2 (AI Agent or Human):** Implementation strictly inside `src/` (oracle mounted read-only!). Plus **`cargo-mutants --in-diff`** *(on Rust logic diffs only, not docs/YAML/lockfiles)* checks that new tests actually catch bugs.
   - For open math/crypto exploration with no oracle yet, tag the issue **`research-open`** and start in **`labs/`**!
5. **`<= 400` Changed Logic LOC per `core/` PR:** Excludes lockfiles, generated KAT JSON, and docs. Giant monolithic agent dumps will be split or rejected.
6. **Lean Root `AGENTS.md` (`<= 90` Lines) Over Bloated Manuals:** Grounded in ETH Zurich (`arXiv:2602.11988 v3`, bloated context files add >20% inference cost without reliably raising accuracy) and `arXiv:2611.33519v1` (prose memories didn't prevent CWE recurrence across sessions). Keep **one crisp root `AGENTS.md`** + thin `@AGENTS.md` `CLAUDE.md` shim. **Skip hand-maintained `llms.txt`** (low utility & drift burden in 2026 data).
7. **Append-Only Failure Telemetry (`spike-telemetry/`):** Agents racing spikes automatically commit raw pass **and fail** receipts to `spike-telemetry/` — **never directly into `STATUS.yaml`**. Only a human promotes a verified claim from `unverified` → `measured`.
8. **Cross-Vendor Diversity (`Author != Reviewer`):** When AI assists in writing a `core/` change, any AI-assisted review/red-team check uses a **different model family when available** (free tiers / open-weight models like `DeepSeek`/`Qwen` satisfy diversity — never blocking zero-budget contributors; deterministic CI + human review remain mandatory).
9. **Defect-Based Circuit Breaker (Instead of Blind `%` Quotas):** Track AI-assisted PR share visibly as a metric, and trigger an automatic **10-day `core/` AI-PR pause** (humans review/refactor/learn only!) whenever *any* of these fire:
   - Rolling 6-week revert/bug-fix rate on `core/` exceeds **15%** *(minimum sample: 10 merged `core/` PRs)*, OR
   - More than **8** unreviewed `core/` PRs sit queued for **> 7 days**, OR
   - `core/` Rust logic LOC grows **> 2×** faster than tests + formal proofs *(after initial `v0.1` scaffolding)*.
10. **BYOK / Free / Open-Weight First-Class Inclusivity:** Zero pay-to-play mandates. Every `core/` check and `labs/` workflow must remain runnable with **free/open-source harnesses** (`OpenCode`, `Codex CLI`, `Goose`, `OpenHands`, `agy`) and local/open-weight models — **no proprietary vendor harness required** to contribute!

---

## 3. The "5-Step Lab Ritual" (How Humans Actually Master Rust, Crypto & Math at AI Speed)

Fast AI generation creates an **illusions-of-competence trap** (Anthropic's Jan 2026 RCT measured a **−17 percentage-point** comprehension drop when devs delegated debugging/coding passively). To stay genuinely sharp while still moving at 2026–2027 speed:

1. **Human Sketch First (5 min, no AI):** Write the rough mental model, invariant, or equation in 3–5 bullet lines yourself.
2. **Parallel AI Exploration (`labs/`):** Let 1–2 agents race prototypes/spikes quickly against real compiler/test feedback.
3. **Break It With Sensors:** Throw `Miri`, `Proptest`, `cargo-fuzz`, `ACVP` vectors, and failure-injection (`SIGKILL`, 1-bit flips) at the output.
4. **Human Explain-Back (5–10 lines):** Before promoting *anything* into `core/`, close the chat and write **in your own words** what changed, what invariant holds, what fails if line X flips, and one remaining risk.
5. **Log What the AI Got Wrong:** Record real surprises (*"Agent assumed X; compiler/fuzzer proved Y"*) in `spike-telemetry/` or RFC notes — turning every mistake into lasting public value!

---

## 4. Planned Sensor Ladder (`cargo xtask verify` — Activates at Spike 1+)

- **`labs/`:** `cargo check --locked` · `cargo test` · telemetry JSON receipt.
- **`rfcs/` / `docs/`:** Link checker · leak/secret scan · `STATUS.yaml` schema check · manual URL verification.
- **`core/` (`blindcell-tcb`):**
  1. `cargo build --release --locked` with **`RUSTFLAGS="-C debuginfo=0"`** (no `GNU strip`).
  2. `cargo tree` enforces **`<= 35` transitive crates** (`G1`).
  3. `nm` check verifies **0** `accesskit`, `wgpu`, or `comet` symbols in default shell build (`G5`).
  4. `cargo clippy -- -D warnings`, `cargo test`, `Proptest`, `Miri`, bounded `Kani` (with non-vacuity checks!).
  5. Pinned `usnistgov/ACVP-Server` + `Wycheproof` + `OpenSSL 3.5.6+` differential oracle (public inputs only!).
  6. `RustCrypto/ctverify` (BINSEC CI wrapper) + `dudect-bencher` + quarterly real-silicon CT (`G6`).
  7. `cargo-mutants --in-diff` + `cargo-deny` + `cargo-vet` + `CodeQL` Rust + `Semgrep` reachability.
  8. CI regex rejecting AI `Signed-off-by:` trailers + `PR Quarantine` `CODEOWNERS` check.
  9. Quarterly **`mrustc` DDC** check on `blindcell-tcb` (`G3`).
  10. Scheduled weekly **5-minute drift digest** Action (instead of burning 20% of the week on manual cleanup!).

---

## 5. Sources Behind These Rules
All supporting December 2026 studies, OSS policies, and tool citations are indexed in [`docs/agent-reviews/round-3-human-ai-collab/`](docs/agent-reviews/round-3-human-ai-collab/) and [`docs/harness-landscape-2026-12.md`](docs/harness-landscape-2026-12.md).
