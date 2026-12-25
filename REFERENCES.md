# Unified References & Citation Index (`REFERENCES.md`)

All canonical URLs cited across BlindCell plans (`v1`–`v3`) and expert agent reviews (`Round 0`, `Round 1`, `Round 2`), collected and indexed on **December 25, 2026**.

**Total unique external URLs indexed:** `481`

> [!IMPORTANT]
> **Citation Hygiene Notes:**
> 1. **URLs in this index were cited during the December 24–25, 2026 research sessions.** Some external links may move, update, or require archival snapshots over time. Use the [`Citation Challenge`](.github/ISSUE_TEMPLATE/01-citation-challenge.yml) template if any link is broken, outdated, or mischaracterized.
> 2. **Corrections caught during Rounds 1–2:**
>    - Google Chrome's **March 15, 2027** P-256 distrust applies specifically to **ECDSA P-256 *CA* keys in TLS certificate chains** (`https://blog.google/security/keeping-https-connections-safe-in-chrome/`), not universally to hardware-bound P-256 keys.
>    - **`RFC 9935`** specifies X.509 ML-KEM OIDs (not hybrid KEM combiners); hybrid TLS 1.3 is `RFC 10024`.
>    - **`X-Wing`** (`draft-connolly-cfrg-xwing-kem`) pairs `X25519` with `ML-KEM-768`, **not** `ML-KEM-1024`.
>    - **Correction (Dec 25, 2026 audit):** **`GHSA-78pv-qq8x-94px` IS `CVE-2026-41990` (`ANT-2026-GSPVGEYA`)** — a stack buffer overflow in `gpg/libgcrypt` (`cipher/dilithium.c:189`) when an ML-DSA context string exceeds 255 bytes (`uint8_t pre[257]`), NOT a KEM-combiner binding bug. Official advisory: https://red.anthropic.com/2026/cvd/findings/ANT-2026-GSPVGEYA. (`CVE-2026-5479` remains excluded pending direct verification.)
>    - **Version note (`hayro`):** `hayro-svg` and `hayro-write` published `0.9.0` (Nov 2, 2026), while `hayro-interpret` docs showed `0.8.0` (Oct 4, 2026); the exact `hayro` core crate version will be pinned in **Spike 1** via `cargo build --locked`.

## 1. Post-Quantum Cryptography, Standards & December 2026 Advisories

- https://bitcoin.org/bip/93/  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md` (+2 more)
- https://brandefense.io/knowledge-hub/vulnerabilities/cve-2026-147386/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://brandefense.io/pqc/migration/applications-cloud-and-libraries/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://brandefense.io/pqc/standards/fips-140-3/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://brandefense.io/pqc/standards/hqc/  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/plans/plan-v2.md`
- https://crates.io/crates/pqcrypto-hqc  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`
- https://csrc.nist.gov/Projects/threshold-cryptography/tcall-1  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://csrc.nist.gov/csrc/media/Events/2024/accordion-cipher-mode-workshop-2024/documents/papers/committing-wide-encryption-mode.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://csrc.nist.gov/csrc/media/Presentations/2023/crclub-2023-03-08/images-media/20230308-crypto-club-slides--taming-the-many-EdDSAs.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://csrc.nist.gov/csrc/media/Presentations/2025/building-post-quantum-cloud-services/images-media/buillding-pw-cloud-services.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://csrc.nist.gov/csrc/media/Projects/threshold-cryptography/documents/TCall-1/Dfns-CoordMPC-PW02.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://csrc.nist.gov/csrc/media/Projects/threshold-cryptography/documents/TCall-1/Quorus-PW01.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://csrc.nist.gov/events/2026/mpts2026  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5314  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://csrc.nist.gov/pubs/fips/204/final  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://csrc.nist.gov/pubs/fips/205/final  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md` (+1 more)
- https://csrc.nist.gov/pubs/ir/8214/c/final  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/plans/plan-v2.md`
- https://csrc.nist.gov/pubs/sp/800/38/d/r1/2prd  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md` (+1 more)
- https://datatracker.ietf.org/doc/draft-connolly-cfrg-xwing-kem/  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://datatracker.ietf.org/doc/html/draft-irtf-cfrg-hybrid-kems-12  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/plans/plan-v2.md`
- https://github.com/chainguard-dev/openssl-fips-test  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://github.com/pq-code-package/mldsa-native/releases  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md` (+1 more)
- https://github.com/pq-code-package/mlkem-native/releases  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md` (+1 more)
- https://github.com/satoshilabs/slips/blob/master/slip-0039.md  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md` (+2 more)
- https://github.com/wolfSSL/wolfssl/blob/master/ChangeLog.md  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`
- https://nvd.nist.gov/vuln/detail/CVE-2025-27363?bpmtrackid=11  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://nvd.nist.gov/vuln/detail/CVE-2025-35968  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://nvd.nist.gov/vuln/detail/CVE-2025-6202  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://nvd.nist.gov/vuln/detail/CVE-2026-0462  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://nvd.nist.gov/vuln/detail/CVE-2026-123876  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://nvd.nist.gov/vuln/detail/CVE-2026-147386  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://nvd.nist.gov/vuln/detail/CVE-2026-22705  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/plans/plan-v2.md`
- https://nvd.nist.gov/vuln/detail/CVE-2026-25755  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://nvd.nist.gov/vuln/detail/CVE-2026-28386  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://nvd.nist.gov/vuln/detail/CVE-2026-42770  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md` (+1 more)
- https://nvd.nist.gov/vuln/detail/cve-2024-4367  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://nvd.nist.gov/vuln/detail/cve-2026-31431  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://nvd.nist.gov/vuln/detail/cve-2026-32308  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://nvd.nist.gov/vuln/detail/cve-2026-34971  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://nvd.nist.gov/vuln/search?resultType=records&cpeFilterMode=cpe&cpeName=cpe:2.3:a:freedesktop:poppler:-  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-227.pdf  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md` (+4 more)
- https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90C.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md` (+1 more)
- https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.203.pdf  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md` (+5 more)
- https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.204.pdf  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md` (+3 more)
- https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.205.pdf  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/plans/plan-v2.md`
- https://nvlpubs.nist.gov/nistpubs/ir/2025/NIST.IR.8545.pdf  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/plans/plan-v2.md`
- https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8214C.pdf  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`
- https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://openssl-library.org/post/2026-04-07-release-announcement/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md` (+1 more)
- https://openssl-library.org/source/old/3.5/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/systems-architect.md`
- https://passkeybridge.io/blog/ml-dsa-87-vs-slh-dsa-256-long-lived-pq-signatures  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md` (+1 more)
- https://portal.research.lu.se/en/publications/breaking-optimized-hqc-the-first-cache-timing-full-decryption-ora/  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/plans/plan-v2.md`
- https://postquantsystems.com/en/blog/hqc-fn-dsa/  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`
- https://quantumsecuritydefence.com/insights/fips-204-ml-dsa/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://quantumsecuritydefence.com/insights/fips-205-slh-dsa/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://skopx.com/post-quantum/post-quantum-algorithms  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://skopx.com/post-quantum/why-post-quantum-is-urgent-now  
  *Cited in:* `docs/plans/plan-v1.md`
- https://symbolic.software/blog/2026-02-05-ce-labs/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://symbolic.software/blog/2026-02-17-ce-labs-mldsa/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://symbolic.software/blog/2026-04-07-cryspen-hax/  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md` (+2 more)
- https://symbolic.software/blog/2026-12-23-anthropic-crypto-dump/  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md` (+3 more)
- https://www.cryptomathic.com/blog/quantum-ready-cryptography-with-openssl-3.5-on-rhel-9.6  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://www.encryptionconsulting.com/overview-of-fips-203/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://www.ietf.org/archive/id/draft-sullivan-cfrg-raae-04.html  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/plans/plan-v2.md`
- https://www.ietf.org/archive/id/draft-wang-acegf-protocol-03.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://www.nist.gov/news-events/news/2025/03/nist-selects-hqc-fifth-algorithm-post-quantum-encryption  
  *Cited in:* `docs/plans/plan-v1.md`
- https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md` (+3 more)
- https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/plans/plan-v2.md`
- https://www.rfc-editor.org/info/rfc9497/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://www.rfc-editor.org/info/rfc9591/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://www.rfc-editor.org/info/rfc9935/  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md` (+1 more)
- https://www.rfc-editor.org/info/rfc9936/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://www.rfc-editor.org/rfc/rfc10024.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://www.uscc.gov/research/threats-americas-encrypted-data-china-ai-and-quantum-computing  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`, `docs/plans/plan-v1.md`

## 2. Combiners, Key-Committing AEAD, Threshold Crypto, Obfuscation & Formal Proofs

- https://arxiv.org/abs/2008.09317  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/plans/plan-v2.md`
- https://arxiv.org/html/2609.03547v1  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/plans/plan-v2.md`
- https://ciphermuseum.com/ciphers/kerckhoffs.html  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/plans/plan-v2.md`
- https://dblp.uni-trier.de/rec/journals/iacr/BellareH22.html  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md` (+2 more)
- https://dfns.co/labs  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`
- https://eprint.iacr.org/2026/1462  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/plans/plan-v2.md` (+1 more)
- https://fieldseal.dev/docs/spec-v0.1/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md`
- https://ieee-focs.org/FOCS-2022-Papers/pdfs/FOCS2022-4Bu7jGV9xIcveUWYj3oWoi/551900b023/551900b023.pdf  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`
- https://mojoauth.com/security-guides/blake2b-vs-blake3  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md`
- https://raw.githubusercontent.com/BLAKE3-team/BLAKE3-specs/master/blake3.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md`, `docs/plans/plan-v3.md`
- https://who.rocq.inria.fr/Gaetan.Leurent/files/MAC_CA19.pdf  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/plans/plan-v2.md`
- https://www.boazbarak.org/Papers/obfuscate.pdf  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/plans/plan-v2.md`, `docs/plans/plan-v3.md`
- https://www.inkandswitch.com/keyhive/notebook/01/  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/plans/plan-v2.md`
- https://www.jar2.com/Cryptome_Archive/CryptFiles/cryptome.org/2014/09/crypto-reverse-firewalls.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md` (+1 more)
- https://www.usenix.org/system/files/sec21-len.pdf  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md` (+4 more)

## 3. ORAM, Hardware/TPM Flaws, Kernel Isolation & Cold Hardware

- https://arxiv.org/html/1202.5150v3  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md` (+3 more)
- https://arxiv.org/html/2512.12006v2  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`
- https://arxiv.org/html/2606.17358v1  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://arxiv.org/html/2606.17358v3  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`
- https://arxiv.org/pdf/1202.5150  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://cdn.trustedcomputinggroup.org/production/TPM_Rev_2_0_Part_1_Architecture_00_96_130315_21a0c1058b.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md`
- https://cwfletcher.github.io/content/research/2018.jacm.pathoram.paper.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://doc.qubes-os.org/en/latest/user/security-in-qubes/split-gpg.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://doc.qubes-os.org/en/r4.3/user/security-in-qubes/split-gpg-2.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://docs.kernel.org/admin-guide/hw-vuln/core-scheduling.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/red-kernel-hw.md`
- https://docs.kernel.org/security/landlock.html  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/plans/plan-v2.md`
- https://docs.kernel.org/userspace-api/seccomp_filter.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://github.com/Cosmian/oram  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`
- https://github.com/betrusted-io  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/red-kernel-hw.md`
- https://github.com/betrusted-io/betrusted-scripts/blob/main/README.md  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/red-kernel-hw.md`
- https://github.com/betrusted-io/xous-core  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/red-kernel-hw.md` (+1 more)
- https://github.com/veracrypt/VeraCrypt/security/advisories/GHSA-jjcr-75w7-58jp  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/plans/plan-v2.md`
- https://man7.org/linux/man-pages/man2/madvise.2.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/red-kernel-hw.md`
- https://man7.org/linux/man-pages/man2/memfd_secret.2.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/red-kernel-hw.md`
- https://man7.org/linux/man-pages/man2/mlock.2.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/red-kernel-hw.md`, `docs/plans/plan-v3.md`
- https://man7.org/linux/man-pages/man2/seccomp.2.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/systems-architect.md`
- https://medium.com/@marryy1515m/amd-just-confirmed-your-motherboards-tpm-chip-can-be-faked-bfb919fbbca2  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md`
- https://nightly.tails.net/test_Tails_ISO_stable-flatpak/builds/97/cucumber-html-reports/report-feature_5_2622904403.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://pages.cs.wisc.edu/~yxy/pubs/PathORam.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://people.csail.mit.edu/devadas/pubs/PathORAMJACM.pdf  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md` (+2 more)
- https://people.iiis.tsinghua.edu.cn/~gaomy/pubs/bulkor.s&p24.pdf  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md` (+2 more)
- https://pulsesecurity.co.nz/articles/TPM-sniffing  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`
- https://safeguard.sh/resources/blog/tails-release-history-amnesic-live-system-tor-persistent-storage-and-the-update-model  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://safeguard.sh/resources/blog/what-is-landlock-and-how-is-it-different-from-seccomp  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://sel4.systems/Research/pdfs/comprehensive-formal-verification-os-microkernel.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://support.lenovo.com/at/de/product_security/ps500865  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://support.lenovo.com/us/en/product_security/ps500906  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md` (+1 more)
- https://veracrypt.io/en/Plausible%20Deniability.html  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`
- https://veracrypt.io/en/Wear-Leveling.html  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/plans/plan-v2.md`, `docs/plans/plan-v3.md`
- https://wikilinux.org/page/seccomp/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/systems-architect.md`
- https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3059.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7029.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7048.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7064.html  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md` (+3 more)
- https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7079.html  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md` (+1 more)
- https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/Studies/Attacks_TPM2/Study_Attacks_TPM2.pdf?__blob=publicationFile&v=9  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/plans/plan-v2.md`
- https://www.igorslab.de/en/amd-confirms-two-tpm-2-0-vulnerabilities-ryzen-3000-to-ryzen-ai-require-updated-firmware/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md`
- https://www.raspberrypi.com/news/security-through-transparency-rp2350-hacking-challenge-results-are-in/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/red-kernel-hw.md`
- https://www.usenix.org/system/files/woot25-karl.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.usenix.org/system/files/woot25-lee.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.usenix.org/system/files/woot25-muench.pdf  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md` (+2 more)

## 4. Frontier AI Red-Teaming, Side-Channels, Traffic ML & Supply Chain

- https://alignment.anthropic.com/2026/pretraining-misalignment/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://arxiv.org/abs/2511.03675  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://arxiv.org/abs/2609.17817  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/ai-adversary.md`
- https://arxiv.org/abs/2609.31877  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://arxiv.org/html/2508.11563v1  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/plans/plan-v2.md`
- https://arxiv.org/html/2511.03675  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`
- https://arxiv.org/html/2603.07030v1  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`
- https://arxiv.org/html/2607.24888v1  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md` (+4 more)
- https://arxiv.org/html/2609.33597v1  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/ai-adversary.md` (+1 more)
- https://blog.quarkslab.com/defeating-ai-assisted-reverse-engineering-or-at-least-trying-to.html  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/plans/plan-v2.md`
- https://blog.quarkslab.com/pixiefail-nine-vulnerabilities-in-tianocores-edk-ii-ipv6-network-stack.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://blog.quarkslab.com/state-of-post-quantum-cryptography-implementations.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://cloud.google.com/blog/topics/threat-intelligence/2025-zero-day-review  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://cloud.google.com/blog/topics/threat-intelligence/vulnerability-discovery-and-exploitation-trends-in-the-ai-era  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/plans/plan-v2.md`
- https://d-central.tech/llm-binary-reverse-engineering-32-percent/  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`
- https://github.com/OWASP/AISVS/blob/main/1.0/research/chapters/C07-Model-Behavior/C07-03-Output-Safety-Privacy-Explainability.md  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/ai-adversary.md`
- https://github.com/anthropics/crypto-notes/blob/main/notes/000001-threshold-ml-dsa/references.md  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://github.com/openai/codex/issues/34871  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://github.com/rust-lang/cargo/issues/5720  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/ai-adversary.md`, `docs/plans/plan-v3.md`
- https://github.com/thepowersgang/mrustc/blob/master/README.md  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/systems-architect.md` (+1 more)
- https://labs.cloudsecurityalliance.org/research/csa-research-note-slopsquatting-ai-supply-chain-20260419-csa/  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/plans/plan-v2.md`
- https://openai.com/index/vulnerability-response-with-ai/  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`
- https://red.anthropic.com/2026/cvd/  
  *Finding record for `GHSA-78pv-qq8x-94px` / `CVE-2026-41990`:* https://red.anthropic.com/2026/cvd/findings/ANT-2026-GSPVGEYA  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/ai-adversary.md` (+1 more)
- https://www.anthropic.com/news/joint-statement-cryptography  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md` (+2 more)
- https://www.anthropic.com/research/discovering-cryptographic-weaknesses  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/plans/plan-v2.md`
- https://www.anthropic.com/research/discovering-vulnerabilities-with-claude  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/plans/plan-v2.md`
- https://www.elastic.co/security-labs/threat-command/llm-reversing-vs-llm-obfuscation  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/plans/plan-v2.md`
- https://www.ijsat.org/papers/2025/4/9559.pdf  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/plans/plan-v2.md`
- https://www.irregular.com/research/vibe-password-generation  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`
- https://www.mdpi.com/1999-5903/18/1/8  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`
- https://www.mdpi.com/2076-3417/16/2/563  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://www.mdpi.com/2079-9292/15/16/3509  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://www.sentinelone.com/labs/blinding-llm-agents-open-source-tool-aims-to-defeat-ai-assisted-reverse-engineering/  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/plans/plan-v2.md`, `docs/plans/plan-v3.md`
- https://www.usenix.org/conference/usenixsecurity25/presentation/zou-yunkai  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/plans/plan-v2.md` (+1 more)

## 5. UI, Arabic BiDi, PDF/Markdown Parsers, Sandboxes, OS Capture & CVEs

- http://www.cs.bilkent.edu.tr/~erman/CS577/StefanovVSFRYD-CCS13.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://access.redhat.com/security/cve/cve-2026-115889  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://access.redhat.com/security/cve/cve-2026-14108  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://access.redhat.com/security/cve/cve-2026-147386  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://access.redhat.com/security/cve/cve-2026-3108  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://access.redhat.com/security/cve/cve-2026-80713  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://aclanthology.org/2026.findings-emnlp.1368.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://acmccs.github.io/papers/p1807-almeidaA.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://api.jomardpublishing.com/api/main/articles/view?source=storage/journals/journal-of-modern-technology-and-engineering/issues/pdf/2026/timing-leakage-assessment-of-dipper-software-implementations.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/ai-adversary.md`
- https://app.opencve.io/cve/?product=wasmtime&vendor=bytecodealliance  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://arxiv.org/pdf/2602.07666  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://arxiv.org/pdf/2607.01504  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://arxiv.org/pdf/2609.38830  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://assets-eu.researchsquare.com/files/rs-11639965/v1_covered_8563de06-a26c-4d3e-9a06-2b65c14c81fd.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/ai-adversary.md`
- https://automerge.org/blog/2026-november/  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`
- https://bytecodealliance.org/articles/wasmtime-security-advisories  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://community.owasp.org/attacks/CSV_Injection  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/red-kernel-hw.md` (+1 more)
- https://comsec-files.ethz.ch/papers/phoenix_sp26.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://crates.io/crates/hayro/0.8.0  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://crates.io/crates/wasmi  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/systems-architect.md`
- https://cvefeed.io/vuln/detail/CVE-2026-48725  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://dawid.dev/sec/unicode/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/ai-adversary.md`, `docs/plans/plan-v3.md`
- https://dawid.dev/sec/unicode/bidirectional-unicode-text-warning  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://developer.android.com/about/versions/17/behavior-changes-17  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://developer.android.com/about/versions/17/behavior-changes-all  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://developer.android.com/develop/background-work/background-tasks/bg-work-restrictions  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://developer.android.com/guide/topics/manifest/service-element  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://developer.android.com/ndk/reference/group/native-service  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/red-kernel-hw.md`
- https://developer.android.com/topic/performance/memory/guide/process-splitting  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://developer.apple.com/documentation/appkit/nswindow/sharingtype-swift.enum/none  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/plans/plan-v2.md`
- https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.security.cs.allow-jit  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://developer.apple.com/documentation/foundation/process  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://developer.apple.com/documentation/security/app-sandbox  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://developer.apple.com/documentation/security/discovering-and-diagnosing-app-sandbox-violations  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://developer.apple.com/documentation/security/protecting-keys-with-the-secure-enclave  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://developer.apple.com/documentation/xcode/identifying-high-memory-use-with-jetsam-event-reports  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://developer.apple.com/documentation/xcode/reducing-your-app-s-memory-use  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://developer.apple.com/forums/thread/803896  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://discuss.kde.org/t/exclude-application-from-capture/34171  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`
- https://discuss.zetetic.net/c/sqlcipher/5  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/plans/plan-v2.md`
- https://docs.rs/hayro  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://docs.rs/hayro/latest/src/hayro/lib.rs.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://docs.wasmtime.dev/examples-pulley.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://docs.wasmtime.dev/stability-platform-support.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://dwheeler.com/trusting-trust/wheelerd-trust.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://feedly.com/cve/CVE-2026-156313  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://files.usenix.org/s3fs-public/cdn/woot19-paper_fifield_0.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://forums.theregister.com/forum/all/2025/08/01/microsoft_recall_captures_credit_card_info/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://github.com/LaurenzV/krilla  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/systems-architect.md`
- https://github.com/Londopy/capture-bypass  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`
- https://github.com/advisories/GHSA-2cgv-28vr-rv6j  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://github.com/advisories/GHSA-2fgp-24rx-f2r7  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://github.com/advisories/GHSA-2m2p-wc26-4j7x  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://github.com/advisories/GHSA-3wc5-fcw2-2329  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://github.com/advisories/GHSA-7gmj-67g7-phm9  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/plans/plan-v2.md`
- https://github.com/advisories/GHSA-hcp2-x6j4-29j7  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`
- https://github.com/advisories/GHSA-jhxm-h53p-jm7w  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://github.com/advisories/GHSA-v8qj-hxv7-mgvv  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://github.com/advisories/GHSA-wgrm-67xf-hhpq  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://github.com/bytecodealliance/wasmtime/issues/12229  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://github.com/bytecodealliance/wasmtime/security/advisories/GHSA-897f-g5gm-fmxm  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://github.com/docling-project/docling.rs/blob/master/docs/PDF_CONFORMANCE.md  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/systems-architect.md`
- https://github.com/emilk/egui/blob/main/docs/accessibility.md  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://github.com/emilk/egui/issues/1016  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://github.com/harfbuzz/harfrust  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://github.com/harfbuzz/harfrust/blob/main/README.md  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/red-kernel-hw.md` (+1 more)
- https://github.com/harfbuzz/harfrust/issues/288  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/red-kernel-hw.md`
- https://github.com/harfbuzz/rustybuzz  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://github.com/iced-rs/iced  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/red-kernel-hw.md` (+2 more)
- https://github.com/laurenzv/hayro  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://github.com/nodejs/node/issues/59965  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`
- https://github.com/orgs/tauri-apps/discussions/10852  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/plans/plan-v2.md`
- https://github.com/pop-os/cosmic-text  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://github.com/pop-os/cosmic-text/issues/378  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://github.com/pop-os/cosmic-text/issues/512  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://github.com/pop-os/cosmic-text/releases  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/systems-architect.md` (+1 more)
- https://github.com/pulldown-cmark/pulldown-cmark  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://github.com/sqlcipher/sqlcipher/releases  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`
- https://github.com/tauri-apps/tauri/issues/14200  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/plans/plan-v2.md`
- https://github.com/wasmi-labs/wasmi/blob/main/docs/migration-v1-to-v2.md  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/red-kernel-hw.md`
- https://github.com/wasmi-labs/wasmi/issues/1880  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/red-kernel-hw.md` (+1 more)
- https://github.com/wasmi-labs/wasmi/releases  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/red-kernel-hw.md`
- https://github.com/xaitax/TotalRecall  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://ismalicious.com/cve/CVE-2026-115838  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md` (+1 more)
- https://jasongross.github.io/papers/2019-fiat-crypto-ieee-sp.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://lib.rs/crates/denise-winit  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/systems-architect.md` (+1 more)
- https://lib.rs/crates/hayro  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://lib.rs/crates/hayro-syntax  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://loro.dev/blog/v1.0  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/plans/plan-v1.md`
- https://mupdf.com/releases/cve  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://people.csail.mit.edu/devadas/pubs/ecu-hpca14.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://psirt.com/advisory/RUSTSEC-2026-0426  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md` (+1 more)
- https://pulldown-cmark.github.io/pulldown-cmark/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://radar.offseq.com/threat/forge-ed25519-signature-verification-accepts-small-order-public-keys-cve-2026-125335-dbc2491817f26db8  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md` (+1 more)
- https://raoufabedini.dev/write-ups/invisible-window-research  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`
- https://rarebuildsoftware.com/blog/microsoft-recall-windows-11-disable-2026.html  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/plans/plan-v2.md`
- https://rustsec.org/advisories/RUSTSEC-2026-0385.html  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/plans/plan-v2.md`
- https://safeguard.sh/resources/blog/wasmtime-winch-sandbox-escape  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://scispace.com/pdf/a-review-of-secret-sharing-schemes-4iy4ogl0u8.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://security-tracker.debian.org/tracker/CVE-2024-28244  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://security-tracker.debian.org/tracker/CVE-2024-28245  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://security-tracker.debian.org/tracker/CVE-2024-28246  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://security.berkeley.edu/news/cve-2026-31431-linux-kernel-local-privilege-escalation  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://socket.dev/actions/package/nicpwns/glyphguard  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/ai-adversary.md`, `docs/plans/plan-v3.md`
- https://socprime.com/blog/cve-2025-27840-vulnerability-in-esp32-bluetooth-chips/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://socradar.io/blog/cve-2026-145459-apple-mobilebackup-zero-day/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://socradar.io/blog/wasmtime-sandbox-escape-cranelift/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://support.apple.com/en-is/guide/security-pdf/secc7c82e533/web  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://support.apple.com/en-is/guide/security/secc7c82e533/web  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`
- https://support.apple.com/guide/mac-help/turn-restrict-access-apple-intelligence-mchlb2e44f94/mac  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://thehackernews.com/2026/10/two-critical-wasmtime-flaws-could-let.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://trustworthy.systems/publications/nicta_full_text/1852.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://ubuntu.com/security/CVE-2025-38352  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://vulnerabilities.ncsc.nl/vulnerability.html?id=2026/cve-2026-31790  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://wasmruntime.com/en/tutorials/wasmtime  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://www.apple.com/newsroom/2026/12/things-to-try-with-siri-ai/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://www.bamsoftware.com/hacks/zipbomb/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/red-kernel-hw.md` (+1 more)
- https://www.cisa.gov/known-exploited-vulnerabilities-catalog?search=CVE-2026-31431&field_date_added_wrapper=all&field_cve=&sort_by=field_date_added&items_per_page=20&url=&f%5B0%5D=vendor_project%3A858  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.cve.org/CVERecord?id=CVE-2026-123876  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.cve.org/CVERecord?id=CVE-2026-14108  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.cve.org/CVERecord?id=CVE-2026-40671  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.cve.org/CVERecord?id=CVE-2026-41149  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.cve.org/CVERecord?id=CVE-2026-99798  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.flamingo.run/blog/how-to-disable-windows-recall  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://www.hertzbleed.com/hertzbleed.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://www.ioactive.com/raspberry-pi-2350-hacking-challenge/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/red-kernel-hw.md`
- https://www.ioactive.com/signal-windows-desktop-contentprotection-bypass/  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/plans/plan-v2.md`
- https://www.iroh.computer/  
  *Cited in:* `docs/plans/plan-v1.md`
- https://www.mobilehackinglab.com/blog/cve-2025-27363-freetype-oob-write  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.ndss-symposium.org/wp-content/uploads/2019/02/ndss2019_07B-3_Chakraborti_paper.pdf  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md`
- https://www.notebookcheck.net/Windows-11-How-to-turn-off-Copilot-Recall-and-other-AI-features.1445376.0.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://www.ox.security/ox-radar/cve/CVE-2025-66627/  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/ai-adversary.md` (+2 more)
- https://www.ox.security/ox-radar/cve/CVE-2026-3308/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://www.searchenginejournal.com/the-accessibility-tree-is-how-ai-agents-read-your-site-its-breaking/578171/  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/plans/plan-v2.md`
- https://www.sentinelone.com/vulnerability-database/cve-2023-20572/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://www.sentinelone.com/vulnerability-database/cve-2025-24495/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://www.sentinelone.com/vulnerability-database/cve-2026-2648/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://www.sentinelone.com/vulnerability-database/cve-2026-49978/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.sentinelone.com/vulnerability-database/cve-2026-95626/  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/plans/plan-v2.md`
- https://www.sentinelone.com/vulnerability-database/cve-2026-95627/  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`
- https://www.tenable.com/cve/CVE-2026-45038  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.unicode.org/reports/tr9/tr9-51.html  
  *Cited in:* `docs/00-evolution-v1-to-v3.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md` (+2 more)
- https://www.usenix.org/legacy/event/sec10/tech/full_papers/Watson.pdf  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/plans/plan-v2.md`
- https://www.vulncheck.com/advisories/sqlite-before-3.55.0-memory-leak-via-fts5-sqlite3fts5exprand  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/plans/plan-v2.md`
- https://www.zetetic.net/sqlcipher/sqlcipher-api/  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`

## 6. Additional Primary Sources & Engineering References

- http://osresearch.net/Heads-threat-model/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- http://osresearch.net/Keys/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://aaifs.org/post-quantum-cryptography-2026-standards-migration/556688/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://ahajiabadi.github.io/publications/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://aiche.app/comparisons/voice-typing-privacy-comparison-2026  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`
- https://app.opencve.io/cve/?vendor=rustcrypto  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`
- https://ariaqr.com/learn/qr-code-version  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`
- https://arxiv.org/abs/2308.01074  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://arxiv.org/abs/2406.12027  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://arxiv.org/abs/2507.06185  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://arxiv.org/abs/2509.10540  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://arxiv.org/abs/2605.21779  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://arxiv.org/abs/2605.27565  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://arxiv.org/html/1706.03852v3  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://arxiv.org/html/1711.04243v1  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md`
- https://arxiv.org/html/2308.15009v2  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://arxiv.org/html/2504.11622v1  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://arxiv.org/html/2505.05697v1  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`
- https://arxiv.org/html/2509.18548v1  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://arxiv.org/html/2510.11195v2  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/ai-adversary.md`
- https://arxiv.org/html/2512.02318v4  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://arxiv.org/html/2601.19207  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://arxiv.org/html/2603.19340v6  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://arxiv.org/html/2604.25562v1  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/ai-adversary.md`
- https://arxiv.org/html/2605.30106v1  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://arxiv.org/html/2606.09402v2  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://arxiv.org/html/2607.19396v2  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://arxiv.org/html/2610.12866v1  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://attacker.tld/leak?note=  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://aviatrix.ai/threat-research-center/ascii-smuggling-phishing-unicode-characters-2026/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://aviatrix.ai/threat-research-center/in-the-wild-attack-ai-agents-trust-markdown/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://aviatrix.ai/threat-research-center/randreaper-uefi-data-wiper-poses-as-windows-chkdsk-while-erasing-drives/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://blog.google/security/keeping-https-connections-safe-in-chrome/  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/plans/plan-v2.md`
- https://blog.jyotiprakash.org/hashes-macs-and-lightweight-aead/  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`
- https://blog.trailofbits.com/2024/01/16/leftoverlocals-listening-to-llm-responses-through-leaked-gpu-local-memory/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://bughunters.google.com/blog/mitigating-url-based-exfiltration-in-gemini  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://christianmainka.de/cve/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/ai-adversary.md`
- https://chromium.googlesource.com/chromium/src/+/refs/tags/128.0.6613.5/docs/security/android-sandbox.md  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://citizenlab.ca/research/forcedentry-nso-group-imessage-zero-click-exploit-captured-in-the-wild/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://cloud.google.com/blog/products/identity-security/beyond-source-code-the-files-ai-coding-agents-trust-and-attackers-exploit  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://comsec.ethz.ch/phoenix  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://crates.io/crates/paraxiom-pqc  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`
- https://dangerzone.rocks/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://dev.to/abdalrohman/opencode-ditched-electron-for-its-own-rust-ui-framework-should-anyone-trust-rune-2m3g  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/systems-architect.md`
- https://developer.blockchaincommons.com/animated-qrs/  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/plans/plan-v2.md`
- https://dgl.cx/2023/09/ansi-terminal-security  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://discuss.ocaml.org/t/ann-verifying-the-ocaml-bootstrap/18986  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://doc.texslide.com/en/blog/whatsnew-0.9.5  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://docs.citrix.com/us/en/citrix-workspace-app/app-protection/app-protection-blocking-unauthorized-ai.html  
  *Cited in:* `docs/plans/plan-v1.md`
- https://docs.kernel.org/admin-guide/kernel-parameters.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://docs.kernel.org/userspace-api/mseal.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://docs.vates.tech/security-advisories/advisories/2026/vates-sa-2026-068  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://dwheeler.com/trusting-trust/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://ecdsa.com/learn/hardware-backed-keys  
  *Cited in:* `docs/plans/plan-v1.md`
- https://ejolles.github.io/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://elephas.app/resources/what-is-app-intents  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://eunomia.dev/blog/2025/02/16/wasi-and-the-webassembly-component-model-current-status/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://evertrust.io/blog/post-quantum-crypto-myths/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://evil.com  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://exemplary.ai/enterprise/blog/air-gapped-ai-operating-requirements  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://experts.illinois.edu/en/publications/constants-count-practical-improvements-to-oblivious-ram/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://exploitr.com/articles/password-storage-argon2id-bcrypt-scrypt/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://froxi.ai/blog/app-store-guideline-2-5-2-rejection-ai-built-apps  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://gigagpu.com/nvme-vs-ssd-ai-workloads/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://github.com/Ameyanagi/ReShiki/blob/main/docs/changes/release-0.12.0-windows-security.md  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/systems-architect.md`
- https://github.com/Mattbusel/qstate/blob/main/docs/PAPER.md  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md` (+1 more)
- https://github.com/anomalyco/rune/blob/dev/research/02-rust-ui-ecosystem.md  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/red-kernel-hw.md`
- https://github.com/b7n0de/proofbundle/blob/main/THREAT_MODEL.md  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/ai-adversary.md`
- https://github.com/chamodanethra/biometric_signature  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://github.com/freedomofpress/dangerzone  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://github.com/ghostty-org/ghostty/discussions/9774  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://github.com/kivikakk/comrak  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://github.com/linebender/parley  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://github.com/mbaneshi/persian-cli/blob/dev/README.md  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://github.com/samuel-lucas6/draft-lucas-generalised-committing-aead/blob/main/draft-lucas-generalised-committing-aead.md  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`, `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://github.com/sebastienrousseau/kyberlib/security/policy  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://github.com/skyline69/tron-terminal  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://github.com/slint-ui/slint/issues/12648  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://github.com/slint-ui/slint/issues/14890  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://github.com/storytold/vectorcraft/issues/1202  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://github.com/wilsonglasser/oryxis/blob/main/CHANGELOG.md  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/systems-architect.md`
- https://good.com  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://hackerone.com/reports/1212822  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://hacktricks.wiki/en/generic-methodologies-and-resources/pentesting-wifi/wifi-privacy-tracking-and-side-channels.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://hybridkey.me/2023/02/07/aead-key-commitment.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://issues.chromium.org/issues/562221093  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://issuetracker.google.com/496302307  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/red-kernel-hw.md`
- https://issuetracker.google.com/issues/37056065  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://labs.cloudsecurityalliance.org/research/csa-research-note-mior-skyfall-sev-snp-confidential-ai-20261/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://labs.cloudsecurityalliance.org/research/csa-research-note-unicode-instruction-injection-ai-skills-20/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://lamco.ai/blog/xdg-desktop-portal-generic-wayland-introduction/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://learn.microsoft.com/en-us/windows/security/hardware-security/kernel-dma-protection-for-thunderbolt  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://lib.rs/crates/ml-kem  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`
- https://lib.rs/text-processing  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/systems-architect.md`
- https://ludahex.nl/blog/characters-you-cant-see/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://lwn.net/Articles/1088279/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md` (+3 more)
- https://man7.org/linux/man-pages/man3/_Exit.3p.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://mbed-tls.readthedocs.io/en/latest/security-advisories/mbedtls-security-advisory-2026-03-compiler-induced-constant-time-violations/  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`
- https://medium.com/@androidlab/android-17-memory-limits-why-your-app-is-killed-in-the-background-and-how-to-detect-it-4317052f0308  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://model-checking.github.io/kani/reference/experimental/stubbing.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md`
- https://news.ycombinator.com/item?id=46185323  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/red-kernel-hw.md`
- https://notes.amalpk.in/posts/android-fundamentals-uids-sandbox/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://opentimestamps.org/  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`
- https://outshift.cisco.com/blog/quantum/ai-cryptanalysis-post-quantum-cryptography  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`, `docs/plans/plan-v2.md`
- https://par.nsf.gov/servlets/purl/10391723  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md`
- https://pi.dev/packages/@agent-sh/computer-use-linux  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://platypusattack.com/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://pmc.ncbi.nlm.nih.gov/articles/PMC11510748/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://pmc.ncbi.nlm.nih.gov/articles/PMC13422512/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://pqca.org/blog/2026/post-quantum-cryptography-migration-explained-and-how-pqca-helps/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://pqprobe.com/blog/x25519mlkem768-vs-xwing  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://projectzero.google/2021/12/a-deep-dive-into-nso-zero-click.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://qsentinel.com/knowledge-base/post-quantum/formal-verification-and-high-assurance-post-quantum-cryptographic-software/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://quantumsecuritydefence.com/quantum-news/mobile-os-pqc-android-ios-comparison/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://reproducible-builds.org/docs/why/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://research.poh.org/captcha-benchmarking/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://securelist.com/uefi-bootkit-blackx/121539/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://security.utoronto.ca/advisories/copy-fail-linux-kernel-lpe-and-container-escape/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://supportportal.thalesgroup.com/csm?id=kb_article_view&sys_kb_id=b45f02132b601710ffaaf3c3d891bf0a  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://thunderclap.io/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://thunderspy.io/ts2.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://trust-lightshed.github.io/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://www.adversis.io/resources/sample-ai-penetration-test-report  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.cisa.gov/known-exploited-vulnerabilities-catalog  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.cisa.gov/known-exploited-vulnerabilities-catalog?search=linux%20kernel&field_date_added_wrapper=all&field_cve=&sort_by=field_date_added&items_per_page=20&url=&f%5B0%5D=vendor_project%3A858&page=1  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.cisa.gov/news-events/alerts/2025/05/06/cisa-adds-one-known-exploited-vulnerability-catalog  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.cisa.gov/news-events/bulletins/sb26-159  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.cisa.gov/news-events/bulletins/sb26-166  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.cisa.gov/news-events/bulletins/sb26-194  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.codenameone.com/vs/codename-one-vs-qt/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://www.computer.org/csdl/journal/tq/2026/01/11146805/29GBGrrgc8g  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://www.computer.org/csdl/proceedings-article/sp/2025/223600a098/22K50uO6vo4  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://www.csoonline.com/article/567525/hardware-and-firmware-vulnerabilities-a-guide-to-the-threats.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.cyera.com/research/one-megabyte-to-root-how-a-size-check-broke-dockers-last-line-of-defense  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.darpa.mil/news/2025/aixcc-results  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://www.emergentmind.com/topics/visual-prompt-injection  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/ai-adversary.md`
- https://www.eset.com/blog/en/research/blacklotus-uefi-bootkit-myth-confirmed/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.f5.com/labs/articles/weekly-threat-bulletin-november-11th-2026  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.goodix.com/en/about_goodix/newsroom/company_news/detail/4947  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://www.hertzbleed.com/gpu.zip/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://www.ideaxecution.com/p-256-apple-apps-secure-enclave-passkeys-cryptokit/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://www.igorslab.de/en/leakwatch-week-33-2026-windows-zero-day-amd-intel-vulnerabilities-new-malware/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.linuxfromscratch.org/blfs/advisories/consolidated.html  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.microsoft.com/en-us/security/blog/2026/09/03/ascii-smuggling-crosses-over-from-ai-prompt-injection-to-phishing-evasion/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://www.microsoft.com/en-us/security/blog/2026/11/12/trained-to-betray-how-post-training-supply-chain-attacks-hijack-coding-agents/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://www.mozilla.org/en-US/security/advisories/mfsa2024-22/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.networkcritical.com/blogs/what-is-a-data-diode/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.opensourcealternatives.to/item/sniffnet  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/systems-architect.md`
- https://www.otakit.app/blog/apple-guideline-2-5-2-explained  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://www.ox.security/ox-radar/cargo/ml-dsa/  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/crypto-redteam.md`
- https://www.pandastack.ai/blog/io-uring-security-risks-sandboxing/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.pentestpartners.com/security-blog/android-ai-ux-is-great-until-it-leaks-your-data/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://www.pixnapping.com/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://www.quorumcyber.com/threat-intelligence/logofail-widespread-firmware-vulnerabilities-unveiled-in-major-device-brands/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.reco.ai/blog/echoleak-vulnerability  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://www.researchgate.net/publication/305472580_Message_Transmission_with_Reverse_Firewalls-Secure_Communication_on_Corrupted_Machines  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://www.researchgate.net/publication/373065582_Practical_Algorithm_Substitution_Attacks_on_Real-world_Public-key_Cryptosystems  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md`
- https://www.securityweek.com/apple-patches-meta-reported-zero-day-linked-to-extremely-sophisticated-attack/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
- https://www.semanticscholar.org/paper/How-to-share-a-secret-with-cheaters-Tompa-Woll/cd0580bf1cd25963627868aeb027cc2faf66b674  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/dr-crypto.md`
- https://www.startupdefense.io/mitre-atlas-case-studies/aml-cs0041-rules-file-backdoor-supply-chain-attack-on-ai-coding-assistants  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://www.techscience.com/cmc/v87n1/66095/html  
  *Cited in:* `docs/agent-reviews/round-0-v1-to-v2/ai-adversary.md`
- https://www.trackawesomelist.com/rust-unofficial/awesome-rust/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://www.usenix.org/conference/usenixsecurity24/presentation/chen-boru  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-2/dr-crypto.md`
- https://www.usenix.org/conference/usenixsecurity26/cycle1-accepted-papers  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/ai-adversary.md`
- https://www.zetetic.net/blog/page2  
  *Cited in:* `docs/plans/plan-v1.md`
- https://x-zoneservers.com/learn/nvme-vs-ssd-vs-hdd-hosting  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/systems-architect.md`
- https://zecurit.com/endpoint-management/patch-tuesday/aug-2026/  
  *Cited in:* `docs/agent-reviews/round-1-2-v2-to-v3/full-roundtable-debate.md`, `docs/agent-reviews/round-1-2-v2-to-v3/round-1/red-kernel-hw.md`
