# Contributing to BlindCell

Thank you for helping scrutinize BlindCell **before** production code is locked in! Right now, the highest-value contributions are **rigorous critiques, counter-proofs, citation checks, and empirical spike benchmarks**.

---

## Ways to Contribute Today (Phase 0 — Blueprint & Spike)

1. **Challenge a Citation or Claim** — Use the [`Citation Challenge`](.github/ISSUE_TEMPLATE/01-citation-challenge.yml) template if any URL, CVE, standard, parameter size, or conclusion in [`REFERENCES.md`](REFERENCES.md) or [`plan-v3.md`](docs/plans/plan-v3.md) is inaccurate, outdated, or over-generalized.
2. **Try to Break `v3`** — Use the [`Attack Hypothesis`](.github/ISSUE_TEMPLATE/02-attack-hypothesis.yml) template against any track in [`community/OPEN-CHALLENGES.md`](community/OPEN-CHALLENGES.md).
3. **Run a Weekend Spike & Share Real Numbers** — Follow [`community/GO-NO-GO-SPIKE.md`](community/GO-NO-GO-SPIKE.md) and submit measurements (OS, CPU, disk, exact crate versions, commands, raw output) using [`Spike Benchmark`](.github/ISSUE_TEMPLATE/03-spike-benchmark.yml).
4. **Propose a Design Change (RFC)** — Follow [`community/RFC-PROCESS.md`](community/RFC-PROCESS.md) and open a [`Design RFC`](.github/ISSUE_TEMPLATE/04-design-rfc.yml).

---

## Ground Rules

- **English only** for issues, PRs, RFCs, and docs (so international cryptographers and engineers can review everything).
- **Primary sources over vibes:** Back technical claims with RFCs, NIST documents, peer-reviewed papers, advisories, CVEs, or reproducible benchmark commands.
- **Radical honesty:** If a feature is insecure, impractical, or broken on a platform, say so plainly. Do not add marketing language ("unbreakable", "military-grade", "AI-proof").
- **Supply-chain hygiene (future code PRs):**
  - Never add crates to `blindcell-tcb` without an RFC (hard ceiling: `≤ 35` crates).
  - Changes to `build.rs`, `proc-macro` crates, `Cargo.lock`, `.github/workflows/`, or AI instruction files (`.cursorrules`, `AGENTS.md`, `CLAUDE.md`) require explicit maintainer + hardware-key sign-off (`PR Quarantine`).
  - Zero telemetry, zero LLM SDKs, zero network access in offline/cold modules.

## AI-Assisted Contributions

AI tools may assist research and drafting, **provided the human author personally verifies every citation, CVE ID, equation, and code line** before opening an issue or PR. Unverified AI-slop package names (`slopsquatting`) or hallucinated CVEs will be rejected immediately.
