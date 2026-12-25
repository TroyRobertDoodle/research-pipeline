# How the design referenced Cinna Davis's work

## What was evaluated, and what was not

The build directive referred to a "supplied Cinna Davis specification". **No specification was supplied, and none
was found on disk** (source: system/conflicts.md, item C10). The design instead evaluated two public repositories on
GitHub, fetched 2026-12-12:

- [github.com/1337isnot1337/open-math-agents](https://github.com/1337isnot1337/open-math-agents) (README)
- [github.com/1337isnot1337/solved-conjectures](https://github.com/1337isnot1337/solved-conjectures) (README; one point
  also came from its AGENTS.md, as noted below)

Every statement on this page about those systems is **as described in their READMEs**. None of it was independently
verified. Nothing on this page claims any endorsement by Cinna Davis, any review by Cinna Davis, or any affiliation with Cinna Davis.
Nothing in the sources indicates that Cinna Davis was involved in building this pipeline.

### Names and descriptions (rechecked 2026-12-22)

| Repository | Description on GitHub | Notes |
|---|---|---|
| `1337isnot1337/solved-conjectures` | "math drop, curated by OpenAI Codex and Cinna Davis". README title: "Solved conjectures in combinatorics and number theory". | MIT license shown. The README asks readers to "credit OpenAI Codex and Cinna Davis". |
| `1337isnot1337/open-math-agents` | "Collaborative registry of open mathematical problems and AI-solved problems for multi-agent research". README title: "Open Math Agents". | GitHub shows it as **forked from `lefttosolve2/open-math-agents`**, and its README introduces lefttosolve.com. Cinna Davis's name does not appear in this README. The README states Apache License 2.0 for code and Lean files, and CC BY-SA 4.0 for problem texts drawn from OEIS, MathOverflow and Math.SE. |

Because open-math-agents is a fork, some of the mechanisms below may have started upstream at lefttosolve rather than
with Cinna Davis. The source design document calls both repositories "Cinna Davis's systems". This page keeps that
framing only because it is what the source says, and it records the uncertainty here.

## Mechanisms: what was taken, what was changed, what was not adopted

Source: the table in section 2 of docs/architecture.md. The "where described" column is this page's own mapping from
the 2026-12-22 recheck of the READMEs. It is not part of the original table.

### Adopted, in a stricter or enforced form

| Mechanism | As described in the README | Where described | Assessment in the source | What this pipeline does instead |
|---|---|---|---|---|
| Branch isolation | A `research` branch for active work. Results reach `main` through pull requests. | solved-conjectures | Good. The risk is that batch PRs turn review into a rubber stamp. | One package per `review/item-<id>` branch. Creating a PR from `research` to `main` is refused. |
| Claim coordination | A lease API (next / beat every 5 minutes / release). "Leases are advisory." Identities are not verified. | open-math-agents | Advisory leases and unverified identities allow duplicate work and credit disputes. | Leases are mandatory and fenced (a token on every write). A claim is one conditional UPDATE. A checker replays the log looking for duplicate claims. |
| Prior-art / eligibility | Problems are ingested from curated sources. "An 'open problem' that falls quickly is far more likely a mistranslated formal statement." | open-math-agents | A good instinct, but eligibility is implicit. | An explicit eligibility gate: primary sources, prior art, equivalent terms, recorded search queries and falsifiable criteria. "Not found by these queries" is never novelty. |
| Independent review | An untrusted check workflow (no secrets) plus a trusted verdict workflow. A `needs-human-review` label for accepted proofs of open problems. | open-math-agents | A strong separation of untrusted and trusted CI. Review is mostly machine-checking. | The reviewer must be a different worker and, when required, a different model family, enforced by a trigger. Unresolved objections block promotion. |
| Reproducibility | `tools/check.sh` runs the same way locally and in CI. Lean is pinned. | open-math-agents | Strong for proofs. | Every package ships a verify.py that recomputes every number from the raw logs. A non-author worker re-runs it in a fresh environment before approval. |
| Publication provenance | A bot publishes. History documents are kept per day. Status overrides carry sources. | both (dated history and ledger files in solved-conjectures; status overrides in open-math-agents) | Good provenance. | HISTORY.md plus a corrections table. The publication gate checks that REVIEW.md cites real review ids and that the contents index lists the package. |
| Public corrections | `status_overrides.json` separates solved from claimed. | open-math-agents | Good. | Corrections are append-only rows. Frozen packages cannot be edited (a guard hook enforces this). |
| Attribution | The agent's owner is the solver of record. The agent and model are declared in the PR. | solved-conjectures | Clear. | Evidence rows record the worker, the exact model id and version, and the provider call id. |

### Adopted in principle, not in use

| Mechanism | As described in the README | Assessment in the source | Status in this pipeline |
|---|---|---|---|
| Formal verification | Lean 4. `type_of% @Upstream.decl` prevents weakening the target. Axioms are audited. (open-math-agents) | Strong. The gap is that a formal proof of a formal statement is not a proof of the original conjecture. | The formal-proof lane requires a human-reviewed statement-fidelity table and has a `lean_axiom_audit` checker. The lane is **disabled**: there is no Lean toolchain and no human reviewer. |

### Not adopted, and why

| Mechanism | As described in the README | Why not adopted |
|---|---|---|
| Fame-based targeting | A `fame` score (category, prize, statement length, forum activity). (open-math-agents) | Fame is not significance, and it biases toward headline problems where mistranslation risk is highest. Significance is a written justification reviewed with the dossier instead. |
| Growth / distribution | Social media coverage, a sponsorship strip, certificates. (solved-conjectures) | The source judged that these reward result counts over credibility. The pipeline does no posting without approval, and its metrics emphasize reproductions and corrections, not counts. |
| Imported premise | solved-conjectures states that it takes Anthropic's VP != VNP theorem and its stated lower bounds as valid research premises. The source cites this as a standing assumption in that repository's AGENTS.md. | The proof is Lean-checked but, per reports quoting Anthropic's own README, not human-reviewed, and its statement fidelity is unreviewed. This pipeline allows it only as an explicitly conditional hypothesis. The 2026-12-22 recheck did not find this premise in the solved-conjectures README. It may live only in AGENTS.md, or it may have changed since 2026-12-12. |
| "Certified in Lean" read as "solved" | open-math-agents lists the Riemann hypothesis as solved, "certified in Lean on 21 Nov 2026". | An extraordinary claim the source did not verify. Even if the Lean check passes, statement fidelity is the open question, and the reference's own "Known limits" section says so. |
| Batch publication | Dozens of results published per PR ("Publish 76 complete resolutions..."). | Batch publication with AI curation cannot carry per-result human scrutiny. The pipeline publishes one package per branch. |

## Tone of the critique

The source's "false confidence" section concerns specific claims and incentives as described in the READMEs. It does
not assess the people involved, and it credits several mechanisms as strong: the untrusted/trusted CI split, pinned
reproducible checks, the guard against weakening Lean targets, provenance and corrections, and clear attribution. This
pipeline is a different kind of system (local, single machine, mostly empirical lanes rather than formal proofs), and
several of its rules were written as stricter versions of ideas taken from these repositories.

## Credit and attribution

The following ideas in this pipeline were shaped by reading these public repositories:

- separating a research working branch from a published main branch;
- claim leases with heartbeats;
- treating a quickly solved "open problem" as a likely mistranslation, which led to the explicit eligibility gate;
- separating untrusted checking from trusted verdicts;
- one reproducible check script that runs the same everywhere;
- guarding formal targets against weakening, and auditing axioms;
- dated history and explicit status overrides;
- declaring the agent and model used for each result.

Credit for those ideas as published goes to the authors of:

- **solved-conjectures**, curated by OpenAI Codex and Cinna Davis (GitHub
  [1337isnot1337](https://github.com/1337isnot1337)):
  <https://github.com/1337isnot1337/solved-conjectures>
- **open-math-agents**, as published at <https://github.com/1337isnot1337/open-math-agents>, a fork of
  `lefttosolve2/open-math-agents` (lefttosolve.com).

The evaluation was based on their README descriptions. Their content remains under their own licenses (see [NOTICE.md](../NOTICE.md)).
