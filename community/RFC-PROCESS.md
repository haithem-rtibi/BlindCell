# RFC Process (`community/RFC-PROCESS.md`)

BlindCell uses a lightweight, transparent Request for Comments (RFC) workflow to keep the architecture small, honest, and auditable as it moves from Blueprint (`v3`) to code.

## Lifecycle

1. **Draft Discussion:** Open a [`Design RFC`](../.github/ISSUE_TEMPLATE/04-design-rfc.yml) issue outlining the problem, proposed change, affected crates (`blindcell-tcb` vs. `blindcell-shell`), and threat-model delta.
2. **Primary Sources & Trade-offs:** Every cryptographic, kernel, or dependency proposal must cite primary standards/papers/CVEs **and** list honest downsides (RAM, latency, battery, UX, crate count, audit surface).
3. **Spike First (When Measurable):** Performance, compatibility, or UX claims require a minimal reproducible spike before acceptance.
4. **TCB Gate Check:** Any RFC adding a crate or `unsafe` block inside `blindcell-tcb` (`≤ 35` crate cap) faces strict scrutiny and must explain why it cannot live inside `blindcell-shell` behind `SF-IPC`.
5. **Decision & Record:** Accepted RFCs are committed to `docs/rfcs/NNNN-short-title.md`; rejected RFCs are kept closed with rationale so the same dead-ends are not retried (matching our `v1 → v2 → v3` archive culture).

## Minimum RFC Sections

- **Summary** (2–4 sentences)
- **Motivation & Threat-Model Impact**
- **Detailed Design** (bytes, formats, failure modes, platform differences)
- **Alternatives Considered & Why Rejected**
- **Sources** (canonical URLs)
- **Unresolved Questions / Verification Spike**
