# Verification and the prior-art ritual

Every claim goes through four steps before anyone can call it a result. Each step leaves a record.

## 1. Literature search before any novelty claim

- The eligibility gate requires primary sources (with URL and access date), prior art, equivalent terms and at least
  two documented search queries before a target can be claimed.
- "Not found by these queries" is never treated as novelty. The source's integrity rules forbid confusing a missing
  search result with novelty.
- Literature searches are recorded (OpenAlex, arXiv, Crossref). In the discovery phase, a novelty rule required at
  least 3 recorded searches in at least 2 sources.
- The APCR program adds: "No novelty claim without a recorded literature search; combining known methods under a new
  name is not novelty."
- After approval, a **prior-art recheck** is required before publication (APPROVED -> PUBLICATION_PENDING). For C-005,
  the recheck found 2025-2026 papers that frame a post-2007 slowdown. They were recorded as an open question, not
  ignored.

## 2. Preregistration before confirmatory runs

- For confirmatory designs, the registration is committed before any data is accessed. The source's pattern is
  C-004: the registration was committed 53 seconds before the recorded download.
- APCR standing rule: "Every confirmatory experiment gets a preregistration committed before data or model outputs are
  seen."
- Deviations from the registration are disclosed (C-005 lists D1-D3).
- If the data falls outside what the registration anticipated, the registered rule wins, even when that means no
  answer (C-006: "not determinable as registered").
- Work done without a registration is labelled **exploratory**.

## 3. Independent review

- The reviewer must be a different worker. When cross-family review is required, it must also be a different model
  family. A trigger enforces both.
- Reviews are adversarial. The reviewer sees CLAIM, METHOD, LIMITATIONS, README, EVIDENCE, the claims ledger,
  previous findings and the output of verify.py.
- Each review is bound to the content digest of a frozen snapshot. A non-accepting verdict stands across new versions
  until it is resolved. Any later change to the package voids the review binding.
- Unresolved disagreement blocks promotion.
- Internal AI review is not peer review. The sources say so in every CLAIM file.
- Known weakness: under review protocol v1, every finding blocks, so results stalled on wording after their numbers
  were confirmed (B-001: 10 rounds, C-004: 8 rounds). A v2 protocol that separates blocking from editorial findings is
  implemented but inactive until the operator signs it.

## 4. Reproduction

- Every package ships a `verify.py` that recomputes every number from the raw logs.
- A worker other than the author re-runs it on a snapshot in an empty environment before approval. The run is bound to
  the reviewed digest and the current cycle.
- The package gate already runs verify.py on a clean copy (standard library only, 20 s) before review starts.

## Deterministic checks first

Wherever software can judge a result, it does. Verification modes are `schema`, `deterministic` (a checker) and
`independent` (a verify job by another worker). `research verify` runs 19 executable checkers, including evidence
integrity, secret detection, benchmark contamination, approvals integrity and governance integrity. Each reports
pass, fail, or skipped with a reason. The sources record one expected failure (a legacy dataset with a known overlap,
kept frozen on purpose) and one documented skip (the Lean axiom audit, because the formal-proof lane is disabled).

## Unverified external premises

The source refuses to adopt external results that are machine-checked but have not been reviewed by a person. In
particular, it names the November 2026 VP != VNP proofs as Lean-checked but, by their authors' own statements, not
checked by a human mathematician, with statement fidelity unreviewed. They may appear only as explicitly conditional
premises.
