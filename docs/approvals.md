# Operator approvals

Only the operator can approve. External actions (publishing, pushing, GitHub writes, social posts, model
downloads, autostart services) and changes to governance files all need an operator approval record.

## Signed approvals

From the module docstring of `core/approvals.py`: an approval is a canonical JSON statement

```
{v, kind, subject, decision, artifacts: {path: sha256}, operator, ts, nonce[, package]}
```

signed with the operator's passphrase-protected SSH key (`ssh-keygen -Y sign`, namespace `research-approval`).

- **Verification uses only the public key.** It is read from a fixed location outside the repository that only an
  elevated administrator can modify. The location is a constant, not configuration. Verification refuses the file
  whenever the verifying process could modify it or its folder. `ssh-keygen` is taken from fixed system locations,
  never from PATH.
- **What a signature binds:** the exact bytes of every approved file (changing any file afterwards voids it), the
  subject (no reuse for another item), the package path (no reuse in another package), the operator identity, and a
  nonce the database accepts only once.
- **Current decision:** the valid signed statement with the latest *signed* timestamp. A later `deny` wins over an
  older `approve`. An exact tie between different decisions counts as `deny`. Every decision is logged.
- **Signing is interactive.** `research approve` runs only from an interactive terminal, with a typed confirmation, and
  is denied to Claude in the project's settings. The database refuses unsigned approval rows.
- **Append-only ledger (planned).** Once the operator sets it up, every signed statement is also appended to an
  administrator-owned ledger that agents can only read. Verification then uses the database and the ledger together,
  so deleting a later denial from the database no longer revives an older approval.

Approval kinds include `publish`, `history_rewrite`, `github_write` and `governance_change`.

The docstring also states what is **not protected**: a process that captures the passphrase or reads signing memory;
any Administrator or SYSTEM process; offline guessing of a weak passphrase; a same-user process that rewrites the code,
the hook or the database; and pushes that skip the local hook.

**State in the sources:** the approval chain has been rehearsed end to end with a throwaway key (13 of 13 steps), but
it has never run with the operator's real key. Until that is set up, every approval fails closed, so nothing can be published.

## The pre-push hook: a compensating control

GitHub refused server-side branch protection for this private repository on the free plan (HTTP 403). The local
pre-push hook (`.githooks/pre-push` calling `scripts/prepush.py`) compensates. Its docstring says it refuses a push
when:

- the remote repository is not private;
- an input line is malformed, or a pushed ref is not a branch (tags need an operator decision first);
- the local repository has replace refs or grafts;
- a branch would be deleted or rewritten: `main` never; another branch only with a signed `history_rewrite` for exactly
  that ref, old tip and new tip;
- any branch other than the ordinary sync branch `research` is pushed without a signed `github_write` for exactly that
  ref and new tip;
- a governance file changes without a signed `governance_change` approval of its new content, checked in every pushed
  commit;
- `main` would gain a merge commit;
- a commit pushed to `main` carries results without a valid signed publication approval bound to their hashes,
  package path and item;
- any pushed commit contains credentials, personal emails, username paths, network identifiers or private-store
  content;
- `main`'s offline test suite fails on the exact pushed commit.

Any error while checking refuses the push. The sources say plainly that this is **not equivalent** to server-side
protection: it runs only on this machine, `git push --no-verify` skips it, and pushes from other clones or the web UI
never see it. API calls such as `gh api` never pass through it.

## History audit

Before the first push, the history was scanned with `scripts/audit_history.py main research`, with 0 findings. The
same scan runs inside the pre-push hook on every pushed commit, including binary and UTF-16 blobs. Commits use the
GitHub noreply identity, set per repository.

## Private by default

- The GitHub repository is private. Nothing becomes public without the operator's explicit approval.
- Two branches: `main` holds verified infrastructure only, and `research` is the working branch. Results live only on
  `research` until they are published.
- Publication is a dry run by default. It pins the source commit, re-verifies the built commit, and refuses without a
  signed decision.
- There is no posting adapter. Social or public posting requires an operator approval.

## Honest limits (from the threat model)

The threat model says confidentiality and cryptographic approval are **not** technically guaranteed against a
compromised agent until an isolation runbook is applied. Agents run as the operator's Windows user, so they could read the
encrypted key file, use a broadly scoped GitHub login, and write the database, the code and the hook. The controls stop
careless or rule-following agents and detect many deliberate attempts. Only separate credentials, keys, a separate
ledger and separate accounts would make the boundary technical. The upgrade paths it names are a hardware FIDO2 key
and server-side required status checks.
