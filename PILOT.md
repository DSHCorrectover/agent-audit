# First-Customer Pilot — Correctover

## Purpose

We need a very small number of real deployments to complete a full, offline-reproducible verification and produce the first publicly citable dossier.

This is an exchange, not a standard commercial engagement:

- **You receive:** a complete, signed, offline-replayable evidence pack and a written dossier (method, results, explicit limitations), mapped to SOC 2 CC6-8 / EU AI Act Art.12/15 / ISO 42001.
- **We receive:** permission to publish a desensitized summary (industry descriptor like "a payments-infrastructure company" or logo + problem type + result — your choice, agreed before work starts) and the ability to state that a real deployment was verified under the published method.

## Scope

- One deployment / one clear authorization boundary
- Focus: authorization-decision evidence (five binding checks: subject / params / tool / freshness / verdict integrity; two independently written verifiers; zero-disagreement requirement)
- Not a broad security audit of the entire system

## How to apply

1. Open a new issue in [correctover-scan](https://github.com/DSHCorrectover/correctover-scan/issues/new?template=pilot-request.yml) using the **Reproducibility Pilot request** template.
2. Fill in the required fields (deployment description, what triggers your need, case-reference preference).
3. We respond asynchronously — no calls.

## Method (all public, all replayable)

Fixed vectors + SHA-256 locks, public-source builds, signed CCS receipts (Ed25519, RFC 8785 canonical JSON, hash-chained), retractions stay public. Track record: draft-correctover-ccs rev 12, third-party replay rows from independent operators, upstream fixes credited by maintainers.

Commercial contact: wangguigui@correctover.com


**Before scoping, read the 2-page track record**: [CASE-STUDY.md](CASE-STUDY.md) — two public cases (root-cause fix shipped upstream; second-author corpus with two official runs) plus the engagement terms.
