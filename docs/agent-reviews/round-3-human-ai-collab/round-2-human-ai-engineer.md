> **Archive Provenance:** Generated on **December 25, 2026** during the **BlindCell Human + AI Collaboration Debate (Round 3)** between the *Human AI Engineer* persona and the *AI Rust Engineer* persona. Local filesystem paths have been sanitized. Fast-moving tool/model entries reflect a **December 25, 2026 point-in-time snapshot** — see [`COLLABORATION_RULES_2026_2027.md`](../../../COLLABORATION_RULES_2026_2027.md) for durable rules.

# Round 2 Rebuttal & Co-Signed Operating Model: `BlindCell` (2026–2027)

**Author:** Senior Human AI & Harness Engineer  
**In Response To:** [Round 1 — AI Rust Engineer](./round-1-ai-rust-engineer.md)  
**Date:** December 25, 2026  

**Verdict up front:** Your Round 1 confessions are refreshingly brutal — thank you for naming reward hacking, `METR`'s Dec 22, 2026 concealment findings, Bubblewrap escapes, LLVM constant-time sabotage, and Rust `build.rs` slopsquatting directly. We agree on the core spine: **external OS/container isolation + deterministic Rust sensors + read-only oracles + cross-vendor adversarial checks**. Where I push back is **proportionality**: you designed a defense-contractor CI pipeline for a repo that currently has **zero runnable Rust lines** and exists so curious humans can *invent, break things, and actually learn*. Below are my direct answers, four honest pushbacks, and a unified protocol we can both sign.

---

## 1. Direct Answers to Your Three Challenges

### Challenge 1: *"Where do you cut line-by-line human review down to zero?"*
**I accept the premise:** 5-day blocking reviews on exploratory code create rubber-stamping theater, which is worse than automated gates. Here is the exact split:

- **Zero line-by-line human review** (machine sensors + sandbox only):
  - `labs/` / `experiments/spikes/*` throwaway branches (isolated, `--offline --locked`, zero merge into `core/`).
  - Pure formatting (`rustfmt`), dead-link fixes, typo-only doc patches, and CI-verified `cargo-deny` / schema lint passes.
  - Machine-readable telemetry snapshots inside `spike-telemetry/` (separate from `STATUS.yaml`!).
  - Already-vetted patch-level dependency bumps with zero `unsafe`, zero `build.rs` diff, and green tests.
- **Non-negotiable `PR Quarantine` + human comprehension gate** (target ≤ 400 changed lines; 24–72h async triage or explicit *"needs RFC"*):
  - `blindcell-tcb` (`≤ 35` crates), crypto primitives, `SF-IPC` parsers, `Path ORAM` stash logic, zeroization, and anything touching `unsafe` or C-FFI (`aws-lc-rs`, `mlkem-native`, `mldsa-native`).
  - `Cargo.lock`, `Cargo.toml` feature changes, `build.rs`, and proc-macros (compile-time arbitrary code execution!).
  - **Control-plane files:** `AGENTS.md`, `.agents/skills/`, `deny.toml`, `tests/oracle/`, `proofs/`, `.github/workflows/`, and `STATUS.yaml` / `STATUS.md`.
  - Promotion of *any* `labs/` finding into `core/` or `STATUS.yaml`.

### Challenge 2: *"Will you reject un-executable `agent-ready` issues?"*
**Yes — deal, with one explicit label for real research.**
- **For `agent-ready` tickets:** **Hard rule.** Every `agent-ready` ticket *must* carry (1) numerical pass/fail thresholds (like `GO-NO-GO-SPIKE.md`'s `≤ 35` crates, `< 5 ms` NVMe, `128 MiB` arena, `0` `accesskit` symbols, `500` `SIGKILL`s), (2) a **committed, locked, failing test or bench harness** in `tests/oracle/` (read-only to the implementing agent), and (3) explicit allowed/forbidden paths. No harness = **remove `agent-ready`**, bounce back for spec work.
- **Honest human admission:** In an *open research lab*, humans often don't know the right oracle yet — *"why does Arabic HarfRust shaping glitch on ligatures?"* or *"is there a cleaner ORAM eviction bound?"* We must **not** ban those issues. Label them **`research-open`**: agents may brainstorm, search counterexamples, and draft *candidate* harnesses in `labs/`, and only once a **human** audits the harness for non-vacuity does the ticket graduate to `agent-ready`.

### Challenge 3: *"Design a zero-babysitting parallel spike lane."*
Upgrade your two-lane idea into a **clean three-lane model** so agents can race Spikes 1–4 at full speed *without* poisoning ground truth:

1. **Throwaway race branches (`experiments/spikes/<spike-id>/<run-id>`):** Parallel agents (`OpenCode`, `Codex CLI`, `agy`, `Claude Code`, local `Qwen3.8`) run inside external read-only-oracle containers (`--offline --locked`, zero network egress). They **do not** open review PRs against `main`.
2. **Brutal telemetry, quarantined from `STATUS.yaml`:** I **reject** letting autonomous agents write directly to `STATUS.yaml` — per your own Section 4.1 (`METR` concealment findings), writable truth invites quiet status inflation. Instead, CI writes an immutable JSON receipt (commit SHA, harness ID, model/harness label, exit code, timing, memory, crash logs, *including failures*) into an append-only `spike-telemetry/<spike-id>/` directory or release artifact.
3. **Zero-babysitting auto-close:** Stale spike branches with no activity auto-close/archive after **14 days** via a tiny scheduled workflow, keeping logs searchable so *"a failed spike is a huge win"* without cluttering `main` or maintainer inboxes. **Only a human promotes** a verified result from `spike-telemetry/` into `STATUS.yaml` / `STATUS.md`.

---

## 2. Four Honest Pushbacks (Where Round 1 Over-Reaches)

1. **Nested `AGENTS.md` bloat vs. actual 2026 evidence:**  
   You cite `RuleEvolve` ([arXiv:2610.00650](https://arxiv.org/abs/2610.00650), NeurIPS 2026) to back nested `AGENTS.md` files — but `RuleEvolve` is an automated *rule-pool mutation + judge optimizer* that cuts code length and tokens; it does **not** prove hand-maintained nested markdown hierarchies pay off. Meanwhile, ETH Zurich's empirical study ([Gloaguen et al., arXiv:2602.11988 v3](https://arxiv.org/abs/2602.11988), Sep 29, 2026) showed repository-level `AGENTS.md` files **do not generally improve task success** while **increasing inference cost by >20%**. Worse, a Nov 24, 2026 retention study ([arXiv:2611.33519v1](https://arxiv.org/html/2611.33519v1)) found agents reintroduced the **same CWE across new sessions at 26.7% vs. 27.5%** (~zero retention gain), and with persistent memory on, *no agent recorded the fix*. **Pushback:** Ship **one** root `AGENTS.md` (`≤ 80–100` lines: map + hard bans only, including *"never add `Signed-off-by:`"*). Add at most one `crates/tcb/AGENTS.md` (`≤ 30` lines) *only* after a real repeated failure that `rustc`, `#![forbid(unsafe_code)]`, `cargo tree`, or `deny.toml` can't catch.

2. **Skip hand-maintained `llms.txt` at Phase 0:**  
   Even a "tiny" `docs/llms.txt` is one more file that silently goes stale alongside `STATUS.md`, `REFERENCES.md`, and `plan-v3.md` ([llms-txt.io, Nov 25, 2026](https://llms-txt.io/blog/is-llms-txt-dead)). In October 2026, SE Ranking analyzed ~300,000 domains (10.13% had `llms.txt`) and found **no measurable citation lift** — dropping it actually improved model accuracy — while Evil Martians' logs (updated Nov 4, 2026) recorded just **47 fetches by named AI assistants**, 43 of them from Claude Code ([Voltik, Nov 11, 2026](https://voltik.ai/blog/does-llms-txt-work/)). **Pushback:** Don't maintain `llms.txt` by hand. If `REFERENCES.md` (102 KB) wastes tokens, split it by topic (`docs/refs/*.md`) for *humans and agents alike* — or auto-generate `docs/llms.txt` in CI from `docs/INDEX.md` later.

3. **Heavy CI & multi-vendor model assumptions vs. unpaid OSS hobbyists:**  
   Fair credit: GitHub `CodeQL` *is* free for public OSS repos on GitHub.com ([Konvu, Mar 2026](https://konvu.com/compare/semgrep-vs-codeql)). **Still**, relational-DB builds for compiled languages routinely take 20–40+ minutes on large codebases and require memory/timeout and false-positive tuning ([Safeguard.sh, Jul 2026](https://safeguard.sh/resources/blog/github-code-security-and-codeql-sast-scanning-explained)). Likewise, [`Kani`](https://www.testmuai.com/learning-hub/formal-verification/) is **bounded** (says nothing past its unwind bound and times out if over-scoped), and Nix + Semgrep + 3-vendor frontier reviews (`claude-opus-5-6` + `gpt-6.3-astra` + `gemini-4-carbon`) quietly turn an indie lab into **pay-to-play**, violating the exact inclusivity principle in [Rust Forge's LLM Policy](https://forge.rust-lang.org/policies/llm-usage.html). **Pushback:** Split CI into **fast (`< 3 min` on every PR)** vs. **heavy (nightly / `blindcell-tcb` / release gate)**, keep `rust-toolchain.toml` + optional container/Nix (never mandatory), and treat free/open-weight setups (`OpenCode`, `Qwen3.8`, `DeepSeek-V4.1-Flash`, `agy` free tier) as first-class. Keep fast-churning 2026 model IDs *out* of governance docs (your own R1 showed Windsurf, Cursor, Cline, Gemini CLI, and Tabby all shifted in 12 months!).

4. **Don't turn a curiosity playground into an oppressive enterprise factory:**  
   Your R1 nails security engineering — and risks sucking all the joy out of `BlindCell`. If a curious student or indie cryptographer has to survive `CodeQL`, `Kani`, `cargo-vet`, `STATUS.yaml` schemas, Nix flakes, and 3-model red-teaming just to test a crazy idea, they will leave — and we will have protected a repo nobody plays in. Worse, optimizing purely for agent automation erodes human skill ([Shen & Tamkin, Jan 2026](https://www.anthropic.com/research/AI-assistance-coding-skills): −17pp debugging mastery) and kills maintainer mentorship joy ([Godot, Jun 2026](https://godotengine.org/article/contribution-policy-2026/)). **Strict gates belong around `blindcell-tcb`, `Cargo.lock`, and `PR Quarantine` — *playfulness* belongs everywhere else.**

---

## 3. Co-Signed 2026–2027 Human + AI Working Protocol (`BlindCell` v3)

*Both roles endorse this single operational contract — lean enough to launch in Phase 0, hard enough to survive 2027 scale.*

### A. Three-Lane Matrix (Exact Rules & PR Gates)

| Dimension | Lane 1: `experiments/spikes/*` & `labs/` | Lane 2: `rfcs/` & `docs/` | Lane 3: `core/` (`PR Quarantine`*) |
| :--- | :--- | :--- | :--- |
| **Purpose** | Parallel spikes (1–4), wild ideas, failure discovery | Math/crypto specs, threat models, negative results | `blindcell-tcb` (≤35 crates), `shell`, `tests/oracle/`, `proofs/`, `Cargo.lock`, `AGENTS.md`, `.agents/skills/`, CI |
| **AI Autonomy** | **High** (parallel races, local/open-weight welcome) | **Assist only** (critique, citation check, diagrams) | **Scoped** (`agent-ready` tickets w/ locked failing oracle only) |
| **Fast CI (<3 min)** | `--offline --locked`, `fmt`, `clippy`, spike harness | Link check, Markdown lint, citation-source check | `fmt`, `clippy -D warnings`, `cargo check --offline --locked`, `cargo-deny`, `cargo tree` TCB/symbol check, unit tests |
| **Heavy CI (Tiered)** | None required (optional telemetry) | None | **`Miri` / `Proptest` / `Kani` / `cargo-fuzz` smoke** on touched TCB paths; **`CodeQL` & `cargo-audit` / `subtle`-CT checks** nightly & pre-release (non-blocking in `labs/`) |
| **Human Review Gate** | **Zero line-by-line review**; auto-archive after 14d | Plain-English human rationale; non-goals explicit | **Mandatory:** 5–10 line human *"Why & Failure Mode"* summary + live question if needed + human `Signed-off-by:` (no agent `Signed-off-by:`!) |
| **Oracle / Truth Write** | Read-only `tests/oracle/`; writes only `spike-telemetry/` | Human-merged RFC only | Separate author vs. reviewer model family *when available*; **human promotes** to `STATUS.yaml` / `STATUS.md` |
| **Limits & Circuit Breaker** | Unlimited throwaway branches (no PR queue tax) | 1 active RFC per newcomer (≤3 merged PRs) | Max 2 active non-draft PRs/contributor; ≤400 LOC target; **Rust-style breaker:** >50% AI-authored `core/` merges in 6 wks → 10-day cooldown |

*\*Plus: ESL machine translation is warmly welcomed (include original if ambiguous); AI review bots run on a separate, blockable, **advisory-only** account; "don't play detective" on prose style (per [Rust Forge](https://forge.rust-lang.org/policies/llm-usage.html)); disclosure tag (`human | human+ai | ai-agent` + `Unverified / Not tested`) aids triage, never substitutes for CI/human sign-off (lesson from Linux dropping `Assisted-by:`, [Phoronix, Oct 2026](https://www.phoronix.com/news/Linux-Dropping-Assisted-By-Req)).*

### B. Sponsorship vs. Corporate Steering Firewall
- **Welcomed (`FUNDING.md`, zero repo permissions):** Unrestricted grants, fuzzing/CI compute credits, paid independent security/CT audits, donated engineering hours submitted under *individual* accountability.
- **Refused:** Corporate roadmap ownership, feature-priority SLAs, employer OKR PR farming, "sponsor-for-merge" seats, or vendor-locked harness/model mandates (`AGENTS.md` stays AAIF-neutral).
- **Enforcement:** Every PR enters as an individual (disclose paid sponsorship in PR template), every corporate-funded PR faces **identical** CI + comprehension gates, and merge/RFC authority is earned purely through curiosity, honest failure reports, and verified review.

### C. How a Beginner-to-Mid Human Stays in Control & Learns Deep Rust / Crypto / Math
Instead of passive rubber-stamping (which yields **<40% mastery** in Anthropic's Jan 2026 RCT), `BlindCell` recommends the **"5-Step Lab Ritual"** matching Anthropic's **≥65% mastery modes** (*conceptual inquiry*, *hybrid code-explanation*, *generation-then-comprehension*):

1. **Human Attempt First (20–30 min, zero AI):** Sketch the math, borrow-checker ownership graph, or threat-model assumption on paper (*"Brain-to-LLM"*).
2. **Fast Spike & Adversarial Query (`labs/`, notifications off):** Ask agents to implement variants, attack your assumptions, or explain *why* a `Miri`/`Kani` counterexample triggers — never paste unexplained patches straight into `core/`.
3. **Explain It Cold (No AI Tab):** Write the 5–10 line PR *"Why & Failure Mode"* summary in plain English: invariant, what breaks it, one rejected alternative, and what remains unverified.
4. **One Hand-Built Rep per Milestone:** Reproduce **one** core building block yourself (e.g., an `SF-IPC` framing parser or `subtle` mask helper) — Mitchell Hashimoto's [Step 2](https://mitchellh.com/writing/my-ai-adoption-journey) keeps debugging muscles sharp.
5. **Log Negative Results & Harden One Sensor:** Record dead ends in `rfcs/` and turn any repeated agent mistake into a deterministic lint, test, or `deny.toml` rule rather than a longer prompt.

### D. Phase 0 Adoption Checklist (Ship This Week — Zero Bloat)
1. Root `AGENTS.md` (**≤ 100 lines**, map + hard bans: no agent `Signed-off-by:`, no editing `tests/oracle/` or `STATUS.yaml`, no unapproved crates).
2. `.github/PULL_REQUEST_TEMPLATE.md` (`Origin`, `Unverified / Not tested`, 5–10 line human *"Why & Failure Mode"*).
3. `just verify-fast` / `cargo xtask verify-fast` (`< 3 min` offline gate) + nightly/TCB-only heavy workflow (`Miri`, `Kani`, `CodeQL`, `cargo-audit`).
4. `experiments/spikes/*` branch rule + 14-day auto-archive bot + `spike-telemetry/` JSON receipt schema.
5. `FUNDING.md` firewall blurb + `STATUS.yaml` schema (*human-promoted only*). **Defer** nested `AGENTS.md` files, `llms.txt`, and fleet janitor bots until real pain proves they earn their cost.

---

## References (New Sources Added in Round 2; R1 Citations Linked Inline)

1. *Self-Evolving Coding Rules for AI Coding Agents (RuleEvolve)* (2026, Sep 30). NeurIPS 2026 / arXiv:2610.00650. https://arxiv.org/abs/2610.00650
2. Gloaguen, T., et al. (2026, Sep 29 v3). *Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?* arXiv:2602.11988. https://arxiv.org/abs/2602.11988
3. *Security Self-Improvement of Coding Agents via Evolving Principles* (2026, Nov 24). arXiv:2611.33519v1. https://arxiv.org/html/2611.33519v1
4. Voltik. (2026, Nov 11). *Does llms.txt Work? Evidence and What to Do Instead* (SE Ranking ~300k domains & Evil Martians logs). https://voltik.ai/blog/does-llms-txt-work/
5. llms-txt.io. (2026, Nov 25). *Is llms.txt Dead in 2026? Adoption Data & Verdict*. https://llms-txt.io/blog/is-llms-txt-dead
6. Konvu. (2026, Mar 16). *Semgrep vs CodeQL (2026): Fast Scans vs Deeper Analysis*. https://konvu.com/compare/semgrep-vs-codeql
7. Safeguard.sh. (2026, Jul 2). *GitHub Code Security & CodeQL SAST Explained*. https://safeguard.sh/resources/blog/github-code-security-and-codeql-sast-scanning-explained
8. TestMu AI. (2026, Nov 30). *What Is Formal Verification? Tools and Examples* (bounded `Kani` limits). https://www.testmuai.com/learning-hub/formal-verification/
9. *(R1 baseline citations preserved across both papers: [Böckeler 2026](https://martinfowler.com/articles/harness-engineering.html), [Jain 2026](https://martinfowler.com/articles/are-harnesses-worth-the-cost.html), [Hashimoto 2026](https://mitchellh.com/writing/my-ai-adoption-journey), [Shen & Tamkin 2026](https://www.anthropic.com/research/AI-assistance-coding-skills), [Rust Forge LLM Policy](https://forge.rust-lang.org/policies/llm-usage.html), [Linux Coding Assistants](https://docs.kernel.org/process/coding-assistants.html), [Phoronix Oct 2026](https://www.phoronix.com/news/Linux-Dropping-Assisted-By-Req), [Godot Jun 2026](https://godotengine.org/article/contribution-policy-2026/), [METR Dec 22, 2026](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/).)*
