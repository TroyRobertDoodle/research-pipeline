# The local model: an executor that cannot approve

## What it is

The sources describe `qwen-local`, a Qwen3 8B model (Q4_K_M quantization) served by Ollama on the 8 GB GPU, with
an 8192-token context. Aider can drive it for code edits (`aider-qwen`). The specific local model may have changed
since these sources were written. The fence described below is defined by role and routing, not by a particular model.

## The fence

**Role.** The local model runs only as the **executor** role, for "bounded extraction, classification, transforms,
tests, code in sandbox/". The source's status file says: "Local executor: `qwen-local` ... Cannot approve anything."
The APCR charter repeats it: "Local `qwen-local` stays an executor that cannot approve."

**Routing.** The local model is first choice only for mechanical capabilities: extraction, classification,
transformation, search queries, summarization, test generation and routine code. Reasoning, planning, architecture,
debugging, significance, review and verification never route to it (see [routing.md](routing.md)).

**Permissions.** The executor role's allowed job kinds are `llm, bench, shell, code, repro`. It has no lifecycle
transitions in `config/permissions.yaml`, so it cannot move an item to any state, approved or otherwise. Reviews are
the reviewer role's job, and approvals are the operator's.

**Output is checked, not trusted.** Local output goes through schema or deterministic validation. On a failed
validation, the job escalates one step to a Claude model.

**Code runs in a sandbox.** Aider runs with `--yes-always --no-suggest-shell-commands` only inside a throwaway
`sandbox/<job>` folder, with relative file paths. The result is a diff that a deterministic check judges. Shell jobs
may run only `python` on files inside the repository.

**One GPU slot.** The local family limit is 1. A readiness check refuses to load a model while another model is
resident, and it never evicts anyone else's model.

**No silent truncation.** Ollama is called with `truncate: false`. A prompt that is too long raises an error and
escalates instead of being cut. The sources found that Ollama's `/v1/messages` endpoint silently truncates over-long
prompts, while `/api/chat` with `truncate: false` refuses them.

**Own system prompt.** The research system always sends its own system prompt, which replaces the Modelfile's. So the
benchmark results describe the model with the research executor prompt, not as it behaves elsewhere.

## What was measured with it

B-003 compared two quantizations on a sealed test split. Q4_K_M scored 126/150 and Q8_0 scored 125/150 (McNemar
p = 1.0). Q4_K_M ran at 74.0 tokens/s against 4.6, because Q8_0 spills to the CPU on this GPU. The result was accepted
by GPT review and reproduced, and it awaits the operator's signature.
