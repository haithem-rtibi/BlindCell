# BlindCell — Agent Operating Guide (`AGENTS.md`)

**Repo Phase:** Phase 0 (Pre-Code Research Sandbox — AI, Cryptography, Math & Deep Rust).
**Audience:** Humans and AI coding agents (Linux Foundation AAIF `AGENTS.md` format). Keep this file `<= 90` lines.

## Mission & Identity
- BlindCell is an **open curiosity & research playground** — NOT a production product.
- Experiment, try novel ideas, measure honestly, and document failures as wins.
- **Do NOT** store or claim safety for real secrets. Never use marketing words ("unbreakable", "military-grade", "AI-proof").

## Three Repository Lanes
1. **`labs/`** (`experiments/spikes/*`): Fast, playful experiments & throwaway spikes. 2-line hypothesis/result note. Zero blocking line-by-line review. Failures go to append-only `spike-telemetry/`.
2. **`docs/rfcs/`** (and `docs/`): Proposals, open conjectures (`research-open`), math/crypto/architecture critiques.
3. **`core/`** (`blindcell-tcb`, `blindcell-shell`, core specs & control-plane files): Strict Sensors + PR Quarantine + human comprehension note (`5–10` lines). *(`<= 35` crate cap & `mrustc` DDC apply to `blindcell-tcb` only.)*

## Hard Bans
- **NEVER** add `Signed-off-by:` on behalf of an AI agent; disclose assisting agent/model in PR body only.
- **NEVER** modify `PR Quarantine` paths (`AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `.mcp.json`, `.agents/skills/`, `Cargo.lock`, `build.rs`, `deny.toml`, `vet.toml`, `tests/oracle/`, `proofs/`, `STATUS.md`, `STATUS.yaml`, `.github/workflows/`) unless the task explicitly targets them.
- **NEVER** invent crate names (`slopsquatting`), CVE IDs, URLs, or benchmark numbers. Verify every source before citing.
- **NEVER** add telemetry, LLM SDKs, or network calls inside offline/cold/crypto modules.
- **Banned / Deferred (see `STATUS.yaml`):** `libcrux`, `HQC-256` (until final `FIPS 207`), `RP2350`, `Tauri WebView`, `iced_wgpu`, `comet`, default `AccessKit`, SSD `Decoy Vault`, anti-OCR/VLM font tricks.
- **Do NOT** silently bypass tests, weaken assertions, or add `unsafe` / `.unwrap()` to silence the borrow checker.

## Single Source of Truth & Verification Commands
- Read `STATUS.yaml` (machine-readable ledger) and `STATUS.md` before proposing work.
- Read `COLLABORATION_RULES_2026_2027.md` for PR caps (`<= 400` changed logic LOC), cross-vendor review (`author != reviewer`), and sponsorship policy.
- Until `Cargo.toml` lands in Spike 1, verify docs cleanly:
  - Check markdown links, zero stray local paths, and YAML syntax (`python3` / `yamllint`).
  - Once `xtask` exists (Spike 1+): run `cargo xtask verify` (`--locked`, `-C debuginfo=0`, `tcb <= 35` crates, zero `accesskit`/`wgpu`/`comet` symbols via `nm`).

## Contribution & Tone
- English only across repo files, issues, and PRs (ESL prose warmly welcomed; don't play "AI detector").
- Both **humans and AI agents** are welcome to critique, open issues, and submit PRs.
- Corporate **steering / employee roadmaps** are declined; corporate **sponsorships, grants, and donated audits/bug-fixes** are welcome (see `GOVERNANCE.md`).
