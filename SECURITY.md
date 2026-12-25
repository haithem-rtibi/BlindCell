# Security Policy (`SECURITY.md`)

## Pre-Code Notice

> [!CAUTION]
> **BlindCell is currently a pre-code architecture blueprint.** There are no released binaries, no supported production versions, and **no security audit has been performed yet**. Do **not** rely on any draft or prototype built from these specs to protect sensitive personal, journalistic, medical, legal, or financial data.

## Reporting Design Flaws & Future Vulnerabilities

- **Design-level flaws in the public `v3` blueprint:** Please open a public issue using the [`Attack Hypothesis`](.github/ISSUE_TEMPLATE/02-attack-hypothesis.yml) template so the entire community can learn, reproduce, and patch the spec transparently.
- **Sensitive vulnerabilities in future code releases (`v0.1+`):** Once code is published, GitHub Private Vulnerability Reporting will be enabled on this repository. Until then, public design-review issues are preferred.

## Scope & Honest Expectations

Before filing an attack report, check [`THREAT_MODEL.md`](THREAT_MODEL.md):
- **In scope:** Flaws in `THREEC-Cell`, `SP 800-227` combiner, `CTX CMT-4`, `Path ORAM Z=5` / `Tier 2` leakage, `SF-IPC` framing, `KZN-DIODE-CDR` / `BiDi-Cage`, `kzn-metronome`, `Codex32` recovery, or CI supply-chain gates (`G1–G6`).
- **Explicitly documented as irreducible single-host limits (welcome as new mitigations, not surprise bugs):** Ring-0 kernel compromise, hypervisor/SMM/ME/PSP compromise, physical DMA, physical camera analog hole, or coercion/rubber-hose attacks on a single unlocked device.
