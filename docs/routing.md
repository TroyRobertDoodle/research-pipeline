# Routing by capability

## How routing works

Each job names a **capability**. `config/routing.yaml` maps each capability to an ordered list of models. The first
available model runs the job. After a failed validation, the job moves one step down the list (escalation). A full
concurrency slot never causes escalation: the job waits. A prompt that does not fit a model's context is refused, not
truncated: Ollama is called with `truncate: false`, and an overflow escalates to a model with a larger context. Jobs of
kind `shell` never use a model.

Excerpt of `config/routing.yaml`:

```yaml
escalation:
  escalate_after_validation_failures: 1
capabilities:
  extraction: [qwen-local, claude-haiku]
  classification: [qwen-local, claude-haiku]
  transformation: [qwen-local, claude-haiku]
  search_queries: [qwen-local, claude-haiku]
  summarization: [qwen-local, claude-sonnet]
  test_generation: [qwen-local, claude-sonnet]
  routine_code: [aider-qwen, claude-sonnet]
  reasoning: [claude-opus, gpt-codex]
  planning: [claude-opus]
  architecture: [claude-opus, gpt-codex]
  debugging: [claude-opus, gpt-codex]
  significance: [claude-opus, gpt-codex]
  review: [gpt-codex, claude-opus]
  verification: [gpt-codex, claude-sonnet]
```

The routing file also has benchmark-only capabilities (one per strategy under test), which are left out here.

## Who gets what

| Kind of work | First choice | Fallback |
|---|---|---|
| Extraction, classification, transformation, search queries | local Qwen | Claude Haiku |
| Summarization, test generation | local Qwen | Claude Sonnet |
| Routine code (sandbox only) | Aider driving local Qwen | Claude Sonnet |
| Reasoning, architecture, debugging, significance | Claude Opus | GPT (Codex) |
| Planning | Claude Opus | none |
| Review | GPT (Codex) | Claude Opus |
| Verification | GPT (Codex) | Claude Sonnet |
| Reconciling, publishing, gates, checkers, graders | deterministic code | never a model |

Model families set the concurrency limits in `config/gates.yaml`: **claude 3, local 1 (the GPU), gpt 1**. A trigger
enforces them even for raw SQL. Claude workers started elsewhere on the machine count against the same limit. The
registry in `config/models.yaml` never assumes that a listed model works. Availability is checked at runtime, before
every claim.

The self-improvement loop may change only routing entries and model `options`. It can never change gates,
permissions, adapters, credentials, publication or operator oversight. A change is accepted only when its gain exceeds
the baseline's run-to-run spread on a frozen held-out set. `research rollback` restores the previous version.

## Claude and GPT as reviewers

Claude does the work and GPT is the independent inspector. The source's status file states the rule: **"Claude never
reviews Claude's work."** The APCR program charter repeats it.

How it is enforced:

- A trigger (`reviews_independent`) refuses a review by the author worker.
- When cross-family review is required (`require_cross_family_when_available: true`), the reviewer's model family must
  not have produced the result. Verify jobs exclude the author's worker and the author's family.
- The routing list for `review` puts GPT first. Claude Opus is listed only as a fallback, and the cross-family check
  still applies to it.

## Where the rule was not met (labelled)

The sources do not record a formal waiver. They record two places where only Claude checked the work, and they label
both openly:

| Work | What the sources say | Label |
|---|---|---|
| APCR final decision (adaptive reasoning program, 2026-12-22) | "only Claude has checked the final decision". GPT reviewed earlier stages but not the final result or its correction. An independent GPT review is due after 2026-12-27. | **Not independent (Claude-only check), pending GPT review** |
| NeuroBridge final report (literature study, kept on a separate local branch) | "Final report written by Claude Opus only, with no GPT check of those parts and no outside expert review." | **Not independent (Claude-only), no external review** |

Neither result counts as independently reviewed. Neither has the operator's approval.

## Other routing rules from the sources

- OpenRouter is never used unless the operator invokes it directly. There is no OpenRouter adapter.
- Claude Code is driven through its native executable, not through shell wrapper scripts, to avoid unsafe argument
  quoting.
- Personal data from the operator's private stores is never sent to a non-Claude model and is never indexed. The GPT adapter
  refuses it, and a database trigger keeps it out of research memory.
