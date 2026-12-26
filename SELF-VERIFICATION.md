# Self-Verification Case — ECR/RA Verifier Stack (2026-12-26)

> **Independence grade: SELF-VERIFIED.** Verifier and subject are the same organization. This dossier demonstrates the *method* end-to-end on a real deployment surface; it is not an external attestation. Closing that independence gap is exactly what the [first-customer pilot](PILOT.md) exists for.

## Subject

Correctover ECR/RA (Recovery Admission) verifier stack — authorization-decision evidence for agent recovery actions (v1–v3 vector suites, 576 fixed vectors).

## Method

- Fixed vectors, SHA-256 locked, byte-replayable (`generate_and_check.py` + `verify-recovery.py`, both public in this repository)
- Two independently written verifiers, **zero-disagreement requirement**
- Negative branches exercised live (tamper/revocation/chain-break), not just happy paths

## Results (2026-12-26 run, exit 0 both scripts)

- **Agreement: 576/576**
- Action distribution: ALLOW 14 · REFUSES 550 · HOLD 6 · DOWNGRADE 2 · ESCALATE 4
- Reason highlights: integrity-digest-tampered 288 · delegation-tail-mismatch 72 · delegation-broken-chain 72 · identity-revoked (propagated 36 / local 36)
- **Digest-only column: tampered→REFUSES 288/288, intact→BINDS 288/288 (live negative branch: True)**
- Status: **PASS**

## Vector locks (SHA-256)

```
da4421e14eed6f810d5a2689cf79d6c3dec571caeb623c5ef138210309276ee2  recovery-admission-v1-vectors.json
fca212ef68a6b383f130a7203992109244b35c0cdfe4277815c0d18a152a2842  recovery-admission-v2-vectors.json
be82c7f79b104f0befd16e7e174cff616998fa9bf501d3cb5cf7e4e8e1e14eda  recovery-admission-v3-vectors.json
```

## Scope & limitations

- Scope: authorization-decision evidence only — not a broad security audit.
- Independence: self-verified (grade SELF-VERIFIED). External third-party re-verification is the pilot's purpose: [apply](https://github.com/DSHCorrectover/correctover-scan/issues/new?template=pilot-request.yml).
- All numbers above are re-derivable by running the two public scripts against the locked vectors; no number in this dossier is hand-written.

## Related track record

- SymCrypt ML-DSA: 3,003/3,003 cross-run agreement (maintainer-tagged)
- openai/openai-agents-python: session-isolation vector led to fix #6179 (merged 0.26.0)
- MCP registry census: 42,163 servers, weekly refresh, DOI + government deposit
- ATDRP second-author corpus (SEP#303): 2 official conformance runs by TruceHQ surfaced 2 checker defects (claim-less records silently graded; duplicate-success-receipt records silently decided) and 5 spec questions, all itemized for the text — [run record](https://github.com/DSHCorrectover/atdrp-second-author-cases#run-record-official-runs-by-trucehq-posted-with-sha256)
