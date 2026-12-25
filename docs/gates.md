# Gates and status labels

## Lifecycle

Every research target is an **item** that moves through these states:

```
DISCOVERED -> SCREENED -> ELIGIBLE -> CLAIMED -> PLANNED -> EXECUTING -> CANDIDATE -> ADVERSARIAL_REVIEW
  -> REPRODUCIBILITY_CHECK -> APPROVED -> PUBLICATION_PENDING -> PUBLISHED -> MONITORED
side states: BLOCKED, REJECTED, DUPLICATE, PRIOR_RESOLUTION, RETRACTED, EXPIRED, FAILED
```

State changes happen only through an append-only `transitions` log. Each transition records the timestamp, worker,
role, evidence, validation outcome, artifacts and next action, plus a failure reason for failure states. A database
trigger refuses illegal moves, and it refuses moves by a role that is not allowed to make them. The roles and their
allowed moves are listed in an operator-owned file, `config/permissions.yaml`. Excerpt:

```yaml
transitions:
  researcher:
    - ELIGIBLE->CLAIMED
    - EXECUTING->CANDIDATE
    # ...
  orchestrator:
    - CANDIDATE->ADVERSARIAL_REVIEW
    - REPRODUCIBILITY_CHECK->APPROVED
    # ...
  publisher:
    - APPROVED->PUBLICATION_PENDING
    - PUBLICATION_PENDING->PUBLISHED
    # ...
operator_only_actions: [publish, external_post, github_write, governance_change, model_download]
```

## The gates

| Transition | Gate |
|---|---|
| SCREENED -> ELIGIBLE | **Eligibility.** The dossier is complete: question, primary sources (with URL and access date), prior art, equivalent terms, documented search queries, significance, approach, falsifiable success criteria (`falsified_if`) and a reproducibility plan. |
| CANDIDATE -> ADVERSARIAL_REVIEW | **Package.** The package has README, CLAIM (with Claim/Scope/Assumptions/Status sections), METHOD, EVIDENCE.json whose hashes match, REVIEW, LIMITATIONS (at least 3 items), verify.py and environment.json, and contains no credential-shaped strings. The gate also runs the package's verify.py on a clean copy (standard library only, 20 s limit). A failing package cannot enter review. |
| ADVERSARIAL_REVIEW -> REPRODUCIBILITY_CHECK | **Objections.** An accepting review of the current content, with no standing reject or revise verdict from any reviewer. The author cannot review. When cross-family review is required, the reviewer's model family must not have produced the result. |
| REPRODUCIBILITY_CHECK -> APPROVED | **Reproduction.** The latest reproduction, by a worker other than the author, passed in this cycle on the reviewed content. |
| APPROVED -> PUBLICATION_PENDING | **Prior-art recheck**, recorded after approval. |
| -> PUBLISHED | **Publication** gate plus a signed **operator approval** record. Retractions are operator-only. |

The eligibility gate's requirements are set in `config/gates.yaml` (excerpt):

```yaml
eligibility:
  required: [question, primary_sources, prior_art, equivalent_terms, search_queries, significance, approach, success_criteria, reproducibility_plan]
  min_primary_sources: 1
  min_search_queries: 2
package:
  required_files: [README.md, CLAIM.md, METHOD.md, EVIDENCE.json, REVIEW.md, LIMITATIONS.md, verify.py, environment.json]
  claim_sections: ["## Claim", "## Scope", "## Assumptions", "## Status"]
review:
  require_cross_family_when_available: true
  unresolved_disagreement_blocks: true
publication:
  require_operator_approval: true
```

Hardening added on 2026-12-13, all enforced:

- The transition function re-evaluates the gate inside its own transaction. The trigger accepts only a gate pass that
  is less than 120 seconds old.
- Every review and reproduction stores the content digest of the frozen snapshot it judged. Promotion requires that
  the current content equals the content of the accepted review.
- Author, author families, the cross-family requirement and the package path cannot be rewritten once set.
- Reviews and reproductions count only for the cycle in which their job started.

## What "APPROVED" means here

In this lifecycle, **APPROVED means reviewed and reproduced. It does not mean the operator approved it, and it does not mean
published.** The source's final report says it directly: "'APPROVED' in the lifecycle means reviewed and reproduced. No
item holds [the operator's] approval." Publication needs a separate signed approval from the operator (see [approvals.md](approvals.md)).
The source writes this state as **"APPROVED (not published)"**.

## Honest status labels

The source repository labels results by what was actually done, not by what was hoped. These are the labels it uses:

| Label | Meaning | Example in the sources |
|---|---|---|
| **Awaits operator signature** | Passed independent review and reproduction. State PUBLICATION_PENDING, with no operator approval. | B-003 (quantisation benchmark), C-005 (Arctic sea ice) |
| **APPROVED (not published)** | Reviewed and reproduced, nothing more. | APCR literature item (APCR-L1) |
| **Negative result** | The registered test found no effect. Reported as a finding, not hidden. | C-005: no significant slowdown detected (p = 0.325) |
| **Exploratory** | Looked for patterns without a prior hypothesis, or on data seen during design. Not confirmatory. | APCR: "Negative result (exploratory)" |
| **Not determinable as registered** | The preregistered rule withheld an answer, so no claim is made. | C-006 (CO2 seasonal amplitude) |
| **Design stage only** | Preregistration under review, no results. | C-007, C-008, C-009 |
| **Parked / suspended / retired** | Stopped, with the reason recorded (for example, review rounds that did not converge, or a dataset overlap). | C-004 parked, B-001 suspended then retired |
| **Not independent** | Only the producing model family has checked it, so the cross-family rule is not met. This page uses the label for the sources' wording "only Claude has checked". | APCR final decision; NeuroBridge final report (see [routing.md](routing.md)) |
| **Not a novel finding / demonstration** | The result is already known. It shows the pipeline working and claims nothing new. | C-004 (an earthquake b-value near 1 is long established) |

The integrity rules behind these labels (AGENTS.md, section 5) say never to confuse an experiment with a theorem, a
finite check with a proof, a formalized statement with the original conjecture, a missing search result with novelty,
a successful build with a valid conclusion, or internal AI review with external peer review. Unresolved disagreement
blocks promotion. Unverified external claims stay labelled as unverified. Skipped, queued, failed or unrun checks are
never described as passed.
