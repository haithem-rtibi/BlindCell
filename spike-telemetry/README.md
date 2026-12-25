# Spike Telemetry (`spike-telemetry/`)

Append-only log of **real execution receipts** (both passes **and** failures!) from Go/No-Go Spikes and experiments.

> AI agents/CI may append receipts here, **never directly into `STATUS.yaml`** — only a human maintainer promotes measured results from `unverified` → `measured`.
