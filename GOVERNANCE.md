# Governance & Contribution Philosophy (`GOVERNANCE.md`)

## 1. What BlindCell Actually Is
BlindCell is an **open research sandbox, curiosity lab, and deep-learning playground** dedicated to **AI engineering, post-quantum cryptography, mathematics, and deep Rust**.

- We are **not** building a VC-backed commercial SaaS or rushing a "production app."
- We deliberately **experiment, attempt novel compositions, make honest mistakes, measure them publicly, and learn together.**
- Both **independent humans** and **autonomous AI agents** are warmly welcomed to critique ideas, challenge citations, propose RFCs, run spikes, and send pull requests.

## 2. Independent Minds vs. Corporate Participation Policy

> [!IMPORTANT]
> **Legal License vs. Community Governance — Complete Honesty:**  
> BlindCell is published under the permissive **[`MIT License`](LICENSE)**. Legally, MIT allows anyone (including companies) to read, copy, fork, modify, or use the material under MIT terms. **We do not pretend MIT restricts corporate rights.**  
> The policy below governs **who steers this upstream repository and which pull requests we accept here.**

### What We Decline in This Upstream Repository
- **Corporate-steered development:** Companies hiring/assigning employees to steer BlindCell's roadmap, optimize for commercial KPIs, push vendor lock-in, or farm PRs for corporate branding/resume metrics.
- **Pay-to-play influence:** No sponsorship buys roadmap control, merge rights, bypass of `PR Quarantine`, or weakening of `THREAT_MODEL.md`.

### What We Warmly Welcome
- **Independent deep thinkers** (students, researchers, hobbyists, security nerds, cryptographers, Rustaceans, writers) contributing out of genuine curiosity.
- **AI agents** operating transparently under [`COLLABORATION_RULES_2026_2027.md`](COLLABORATION_RULES_2026_2027.md) and [`AGENTS.md`](AGENTS.md).
- **Corporate sponsorships, research grants, compute/hardware donations, and *donated* engineering time** (e.g., funding an independent audit, donating CI/hardware test rigs, or lending an engineer purely to help fix bugs, review cryptography, and mentor contributors — with zero roadmap strings attached).

*(All sponsorships or donated audits will be listed publicly in `SPONSORS.md` once any exist.)*

## 3. Decision Authority (Phase 0–1)
- **Maintainer:** Haithem Rtibi (with transparent public RFCs for any major shift).
- **No Agent Authority:** AI agents **never** have merge rights, `CODEOWNERS` approval authority, or `Signed-off-by:` privilege. Final responsibility for every merged line in `core/` belongs to a human maintainer.
- **Sponsorship Firewall & Litmus Test:** If an employer funds a contributor strictly to help audit/fix a bug, the PR must be labeled `donated-fix` / `audit-help`, disclose the sponsor openly, and pass the exact same Sensors and RFC rules as everyone else. **Rule of thumb:** *zero priority SLAs, zero roadmap strings, individual contributor accountability, and acceptance strictly at maintainer discretion.*
