# BlindCell Roadmap (`community/ROADMAP.md`)

> **Important:** Dates and durations below are **planning estimates**, not promises. No phase advances until its **exit gate** passes publicly.

```mermaid
flowchart LR
    P0["Phase 0 (NOW)\nPublic Blueprint v3\n& Community Critique"] --> S["Go / No-Go Spike\n4 Weekend Code Proofs\nReal Benchmarks"]
    S --> A["v0.1 Alpha (Est. 12 wks)\nDesktop + Live USB\nblindcell-tcb + CDR + UI"]
    A --> B["v0.2 Beta (Est. +4 wks)\nAndroid/iOS + Split-Silicon\nConstant-Rate Sync"]
    B --> AU["External Security Audit\n& Reproducible Builds\n+ mrustc DDC"]
    AU --> V1["v1.0 Release\nProduction-Ready\n+ Optional OTP v1.1"]
```

---

## Phase Gates & Exit Criteria

| Phase | Deliverables | Exit Gate (Must Be Publicly Verified) |
| :--- | :--- | :--- |
| **Phase 0 — Blueprint** *(Current)* | Published `v1→v2→v3` specs, full roundtable transcript, `REFERENCES.md`, `STATUS.md`, `THREAT_MODEL.md`, issue templates | Initial community critique window complete; major spec blockers addressed via RFCs. |
| **Go / No-Go Spike** | 4 minimal standalone prototypes ([`GO-NO-GO-SPIKE.md`](GO-NO-GO-SPIKE.md)) | All 4 spikes pass (or failing assumptions replaced via RFC and re-tested). |
| **`v0.1` Alpha** *(Desktop / Live USB)* | `blindcell-tcb` (`SP 800-227`, `THREEC-Cell`, `CTX CMT-4`, `Z=5 Path ORAM`, `A/B Stash`, `Codex32`, `kzn-metronome`) + `KZN-DIODE-CDR` (`hayro (0.8.x/0.9.x)`, `wasmi v2.0.4`, `BiDi-Cage`) + `iced 0.14 tiny-skia` + `HarfRust` (`Arabic RTL/LTR`, `Markdown`, `Tables`, `PDF`, `Tasks`) + CI Gates `G1–G6` | CI green across Linux/macOS/Windows; continuous fuzzing running; still labeled **"Alpha — not audited, do not store critical secrets."** |
| **`v0.2` Beta** *(Mobile, Sync & Split-Silicon)* | `Android 10–17` (`isolatedProcess + ASharedMemory`), `iOS` (`wasmi` domain), `BC-UR` QR bridge with offline phone / `Precursor/Baochip + Xous`, `kzn-sync-blind` constant-rate sync (epoch-rekeyed CRDT), blinded `OTS` over `Tor` | Cross-platform round-trip vault tests green; battery/TBW telemetry published; UX feedback incorporated. |
| **External Audit Gate** | Independent third-party cryptography + systems review, reproducible release hashes, `mrustc` DDC verification on `blindcell-tcb` | All Critical/High audit findings fixed and re-verified publicly; full audit report linked from `README.md`. |
| **`v1.0` Release** | Production-eligible release; follow-on roadmap: `OTP Expert Mode` (`Wegman-Carter` + `Burn-Before-Emit`), final `FIPS 207 (HQC)` once standardized, threshold `ML-DSA` when mature, `rORAM`/`BULKOR` for `T2` | Zero open Critical/High issues; documented migration/recovery drills passed by external testers. |
