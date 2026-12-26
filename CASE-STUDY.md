# Independent Verification Track Record — 2-Page Case Study (2026-12-26)

**Correctover / Guigui Wang** · Independent conformance corpus & verdict verification
Contact: wangguigui@correctover.com · All claims below are re-derivable from public GitHub API artifacts.

---

## Case 1 — PANW pan-mcp-relay: startup zombie-state root cause + fix

**Symptom (user-reported, open 2+ months, zero vendor response):** relay in stdio mode accepts the MCP handshake then never serves; "Request timed out -32001".

**Our work:**
- Reproduced at unit level, two scenarios: slow AIRS startup blocks event loop 8s; unreachable AIRS raises ConnectionError out of the catch, wraps into ExceptionGroup, kills lifespan — server alive but never serving.
- Fix patch: `wait_for` timeout + transport-exception fallback → degraded mode with explicit `DISABLED_ERROR` / not-decidable disposition (fail-closed preserved). PR #12 with repro scripts + tests; follow-up import-compat fix PR #13 (mcp 2.0 `McpError`→`MCPError` rename, verified against wheel contents 1.12.1–2.0.0).
- Three isolated checks + architecture cut (fail_open vs fail_closed) posted to the stalled scan-tool thread (#5, awaiting review 2 months).

**What this demonstrates:** root-cause analysis on a vendored security relay, fix delivered as testable patch, disposition vocabulary (not-decidable) carried through.

## Case 2 — ATDRP (agentic commerce dispute resolution): second-author conformance corpus, 2 official runs

**Our work:** authored a 12-case independent conformance set pinned to RFC text (sha256-anchored, JSON-only, CI-gated), offered it publicly; the protocol's official runner (TruceHQ) executed it twice, posting results with sha256.

**Results across 2 runs:**
- 7/12 agreement at run 2; all 5 differences itemized as spec questions (pro-rata allocation, mandate-reuse label, two-valued vs three-valued dispositions, finding naming) — queued to the spec author, zero posture.
- **2 checker defects surfaced by our cases:** (1) records without a required `claim` were graded with an empty list instead of being refused — runner tightened its checker; (2) duplicate-success-receipt records (same payment, different amounts) were silently decided — acknowledged as a real gap, fix under consideration.
- Symmetric caveat published up front: the independent author can misread the rules too; both sides corrected publicly (our claim-scope defect fixed and re-anchored within hours).

**What this demonstrates:** corpus design that surfaces implementation defects in *someone else's* verifier — not self-testing. Run record with sha256 anchors: github.com/DSHCorrectover/atdrp-second-author-cases#run-record

## Supporting evidence (same methodology, other tables)

- x402 #4921: independent replay of a 6-case vector set with negative controls (tamper isolation verified); terminology distinctions adopted into the implementation design by the maintainer.
- openai/openai-agents-python: our session-isolation vector led to merged fix #6179 (shipped 0.26.0).
- Method everywhere: pin-commit + sha256 + offline replay + divergent readings kept side-by-side + three-valued disposition (including `undecidable`).

---

## Engagement (fixed price, prepaid)

**Sprint Verification — USD 5,000.** One repository or protocol surface: independent audit (root cause + reproducible POC + three-state dispositions + reconciliation table), 2-week sprint, deliverables re-derivable without our tooling. Inquiry: open a sprint-inquiry issue or email wangguigui@correctover.com. Rates for ongoing CI-gate / verdict-dossier engagements on request.

*All artifacts referenced are public; no claim in this document requires trust in us — every number re-runs from pinned sources.*
