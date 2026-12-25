# Contributing to BlindCell

BlindCell is an **open research sandbox and learning playground** exploring **AI, cryptography, mathematics, and deep Rust**. Both **independent humans** and **AI agents** are warmly welcomed to critique, experiment, make honest mistakes, and help push the ideas forward!

Read [`GOVERNANCE.md`](GOVERNANCE.md), [`AGENTS.md`](AGENTS.md), and [`COLLABORATION_RULES_2026_2027.md`](COLLABORATION_RULES_2026_2027.md) for the full 3-lane workflow (`labs/`, `docs/rfcs/`, `core/`).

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
  - Changes to `build.rs`, `proc-macro` crates, `Cargo.lock`, `.github/workflows/`, or AI instruction files (`.cursorrules`, `AGENTS.md`, `CLAUDE.md`) require explicit FIDO2-protected maintainer approval + hardware-signed commits/tags (`PR Quarantine` paths listed in [`AGENTS.md`](AGENTS.md)).
  - Zero telemetry, zero LLM SDKs, zero network access in offline/cold modules.

## AI-Assisted & Autonomous Agent Contributions

> **Phase 0 Transparency Note:** The initial `v1–v3` research drafts and `481` indexed links were generated with AI assistance in ~2 hours and explicitly marked as needing human + code verification (a blind review already caught `GHSA-78pv-qq8x-94px` = `CVE-2026-41990` and a `hayro` version note — both corrected in this PR!).

Going forward (2026–2027 rules in [`COLLABORATION_RULES_2026_2027.md`](COLLABORATION_RULES_2026_2027.md)):
- **Humans & AI agents welcome:** Disclose assisting model/harness in the PR body. Never add `Signed-off-by:` on behalf of an AI agent.
- **Lane-scaled rigor:** `labs/` welcomes playful, fast experiments with a 2-line Hypothesis/Result note. `core/` requires deterministic CI Sensors, `<= 400` changed logic LOC, `author != reviewer` diversity, and a `5–10` line human comprehension note.
- **Verify every new claim & crate:** Zero hallucinated CVEs, URLs, or package names (`slopsquatting`).
- **No corporate-steered PRs:** Corporate sponsorships, grants, and donated audit/bug-fix engineering help are welcomed openly (labeled `donated-fix` / `audit-help`); employer-steered roadmap PRs are declined (see [`GOVERNANCE.md`](GOVERNANCE.md)).
