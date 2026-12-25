# Credits

## Cinna Davis

This pipeline design was informed by the public work of **Cinna Davis** (GitHub
[1337isnot1337](https://github.com/1337isnot1337)), as described in the READMEs of:

- [solved-conjectures](https://github.com/1337isnot1337/solved-conjectures): "Proofs, counterexamples and
  reproducible checks curated by OpenAI Codex and Cinna Davis."
- [open-math-agents](https://github.com/1337isnot1337/open-math-agents): "Collaborative registry of open mathematical
  problems and AI-solved problems for multi-agent research". GitHub shows this repository as forked from
  `lefttosolve2/open-math-agents` (lefttosolve.com), so credit for its mechanisms may be shared with that upstream
  project.

What was taken, changed and not adopted is set out in [docs/reference-cinna-davis.md](docs/reference-cinna-davis.md).
This credit does not imply endorsement by, review by, or affiliation with Cinna Davis.

## Tools and services named in the sources

- **Claude** and **Claude Code** (Anthropic): orchestration and research work.
- **GPT** through the **Codex CLI** (OpenAI): independent review.
- **Qwen3** (local model, run through **Ollama**), with **Aider** for sandboxed code edits.
- **SQLite** (WAL mode): the job queue and lifecycle store.
- **ssh-keygen** (OpenSSH): signed operator approvals.
- **uv**: Python environment and pinned dependencies.
- **gh** (GitHub CLI) and **git**: repository operations.
- **OpenAlex**, **arXiv** and **Crossref**: recorded literature searches.
- **USGS**, **NSIDC** and **NOAA**: public datasets used in the lane C studies.
