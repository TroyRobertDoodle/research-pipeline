# research-pipeline

How one person set up a local research pipeline ("research-system"), and how its design referenced the public work of
Cinna Davis. This repository is documentation only. It holds no code, no research database and no results data.

## Using this

**What it is.** A written description of a design for running AI-assisted research with hard checks: a job queue,
capability-based model routing, lifecycle gates enforced in the database, independent cross-model review,
reproduction by a second worker, and signed human approval before anything is published. The pages describe the
design and quote short config excerpts. The private source repository they summarise is not included, so there is
nothing here to install or run.

**How to reuse it.**

1. Start with the diagram and lifecycle below, then read [docs/gates.md](docs/gates.md) for the states, the gates
   and the status labels.
2. Read [docs/routing.md](docs/routing.md) and [docs/local-model.md](docs/local-model.md) to see how work is split
   between a strong planner, an independent reviewer from a different model family, and a small local model that is
   limited to mechanical work.
3. Read [docs/verification.md](docs/verification.md) and [docs/approvals.md](docs/approvals.md) for the review,
   reproduction and signed-approval steps, including the limits the design admits to.
4. To build something similar, pick the pieces that fit your setup. The YAML excerpts show the shape of the config,
   not a complete or tested configuration. The tools the original setup used are listed in [CREDITS.md](CREDITS.md)
   (for example SQLite, Ollama, `ssh-keygen -Y sign`, git and the GitHub CLI). None of them is required to read or
   adapt the ideas.

**License.** MIT: free to use, copy, modify and share, including commercially; keep the copyright and license
notice. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md). The public repositories referenced in
[CREDITS.md](CREDITS.md) keep their own licenses.

## What the pipeline is

A local research orchestrator on one Windows PC with WSL2 and an 8 GB GPU. Three kinds of model do the work:

- **Claude** (Claude Code) plans, researches and runs the orchestration.
- **GPT** (Codex CLI) is the independent reviewer.
- **A local Qwen model** (through Ollama) does bounded, mechanical work and can never approve anything.

Work is a queue of jobs in SQLite (WAL mode). Workers claim jobs atomically, route each job to a model by capability,
run it through an adapter, validate the output, get it independently verified when required, and record evidence.
Research targets ("items") move through a fixed lifecycle. Its gates are database triggers, not instructions in a
prompt, so an agent cannot talk its way past them. Only the human operator can approve a result, and does it with a signed
statement.

In the source repository's own words: "Claude runs the work, GPT reviews it independently, a separate worker re-runs it
to reproduce the numbers, and only [the operator] can approve a result (by signature)."

## Diagram

```mermaid
flowchart TD
    OP[Operator] -->|research CLI| Q[(SQLite WAL queue:\njobs, items, transitions,\nreviews, approvals, evidence)]
    Q -->|atomic claim, fenced lease| W[Workers 1..N]
    W --> R{Router: capability ->\nordered model list}
    R -->|mechanical work| L[Local Qwen via Ollama\n1 GPU slot, executor only]
    R -->|reasoning, planning| C[Claude\nup to 3 slots]
    R -->|review, verification| G[GPT via Codex\n1 slot]
    L --> V[Validate: schema or\ndeterministic checker]
    C --> V
    G --> V
    V --> E[Evidence recorded]
    E --> GATES[Lifecycle gates\nin DB triggers]
    GATES -->|independent review +\nnon-author reproduction| APP[APPROVED\nreviewed and reproduced,\nnot published]
    APP -->|signed operator approval| PUB[PUBLISHED]
    OP -.signs.-> PUB
```

Text version of the lifecycle:

```
DISCOVERED -> SCREENED -> ELIGIBLE -> CLAIMED -> PLANNED -> EXECUTING -> CANDIDATE -> ADVERSARIAL_REVIEW
  -> REPRODUCIBILITY_CHECK -> APPROVED -> PUBLICATION_PENDING -> PUBLISHED -> MONITORED
side states: BLOCKED, REJECTED, DUPLICATE, PRIOR_RESOLUTION, RETRACTED, EXPIRED, FAILED
```

## Pages

| Page | Covers |
|---|---|
| [docs/gates.md](docs/gates.md) | Gates, lifecycle states and the honest status labels |
| [docs/routing.md](docs/routing.md) | Which model or tool gets which kind of work; the Claude/GPT review rule and where it was not met |
| [docs/verification.md](docs/verification.md) | Prior-art search, preregistration, independent review and reproduction |
| [docs/local-model.md](docs/local-model.md) | How the local Qwen model is fenced to mechanical work |
| [docs/approvals.md](docs/approvals.md) | Signed operator approvals, the pre-push hook, the history audit, private by default |
| [docs/reference-cinna-davis.md](docs/reference-cinna-davis.md) | How the design referenced Cinna Davis's public repositories |
| [CREDITS.md](CREDITS.md) | Credits and attribution |
| [NOTICE.md](NOTICE.md) | Rights notice |

## Where things stand (as of 2026-12-22, per the source repository)

Nothing has been published, and no result holds the operator's signed approval yet. Two studies passed independent review and
reproduction and await the operator's signature. The rest are parked, not determinable, at the design stage, or exploratory.
Several are negative results, and they are labelled that way.

## Sources

Everything here is summarised from the source repository's README.md, AGENTS.md, CLAUDE.md, docs/architecture.md,
docs/operations.md, docs/threat-model.md, system/conflicts.md, config/*.yaml, the module docstrings of
core/approvals.py and scripts/prepush.py, RESULTS.md and FINAL-REPORT.md. The STATUS.md file and the APCR program
charter supplied the review rule and the places where it was not met. Config is quoted only in excerpts.
