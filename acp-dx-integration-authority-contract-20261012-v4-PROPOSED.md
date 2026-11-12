# Integration authority contract v4 — focused revision of v3 — PROPOSED

Status: **proposed; nothing is authorized** — no implementation, no issue
filing, no commit, no deployment; owner decisions deferred. This revision
replaces v3 §4.3, §5.2 (claim-time part), §6, §7.2 and adds cases A37–A41.
Every other section of v3 stands unchanged and is not restated. Reviewer
blockers answered: (1) the first-parent rule is wrong for multi-task
integration; (2) the execution claim prevents concurrency, not repeat
execution; (3) authority can go stale between admission and execution, and an
admission lookup must not imply permission. Details: queue reconstruction
data; mandatory evidence-validity checks before landing authorization.

## R1. Landing: integration base and tree equality (replaces v3 §4.3 rows 15–16 and the invalidation paragraph)

The integration candidate is built by sequential `merge --no-ff` of the task
candidates (v3 §4.2), so its first parent is the previous integration merge,
not the base. The base is therefore **recorded, not inferred**:

- Row 9 (`launch_authorized` for `INTEGRATE`) carries `integration_base`
  (the base HEAD ACP read) and the ordered candidate list.
- `dx integrate` starts its task branch at `integration_base` and writes
  `integration_base=<sha> tree=<tree sha> candidates=<ordered shas>` into the
  integration EXECUTED's evidence and into `artifacts/integration.json`.
- Row 14 (VALIDATE) and the SIGNED payload (R4) name `integration_base`,
  the candidate sha and the **accepted tree**.

Row 16, `dx merge` of the integration candidate, under `MergeLock`:

1. re-read the base HEAD; it must equal `integration_base` from the SIGNED
   payload, the queue file and the EXECUTED evidence (three copies, all
   equal); otherwise refuse "base moved since integration";
2. `merge-base --is-ancestor integration_base <candidate>` must hold;
3. compute `git merge-tree --write-tree <base HEAD> <candidate>`; it must be
   conflict-free and its tree must **equal the accepted tree** from the
   payload; otherwise refuse "merged tree ≠ accepted tree";
4. perform `merge --no-ff`; read the merge commit's tree; it must equal the
   accepted tree, else abort by recorded human correction (it cannot differ
   after 1–3 under the lock, so a difference is a violation, not a path);
5. write MERGED with `tree=<sha>` and the EVIDENCE row.

Invalidation: a base that moved (another lifecycle landed) fails step 1; a
reworked task changes the candidate list and fails v3 §5.2 check 4 for any
reuse; both open attempt n+1 with a new `INTEGRATE`. Nothing is re-based under
dx's name.

## R2. Admission lookup is not permission (replaces v3 §6.1)

Under `AdmitLock`:

- **Lookup**: scan for ADMITTED with this `exec_id`. Found → if the queue file
  is missing, **rebuild it from the row** (R3) → return
  `{"task_id": T, "admission": "existing", "run_state": <queue run_state>}`.
  This output is a lookup. It confers nothing; whether T may execute is
  decided only at the claim (R4), which revalidates authority.
- **New**: v3 §5.2 checks 1–6 → append ADMITTED → write the queue file →
  return `{"task_id": T, "admission": "new", "run_state": "ADMITTED"}`.

## R3. Queue reconstruction data (detail 1)

The queue file is a **pure function of the ADMITTED row**. The row's
`evidence` string carries every queue field as `key=value` parts (`title` and
other free text quoted and escaped), and `queue_sha256=<digest of the
canonical queue JSON>` so a rebuild is verifiable:

| Queue field | Source in the row |
|---|---|
| `task_id`, `author_seat`, `author_human` | the row's own fields |
| `base_sha` | the row's `sha` |
| `state` | `ADMITTED` (the row's action) |
| `lease_seat`, `lease_ts` | `author_seat`, `ts` |
| `approve_role`, `mode`, `project`, `title`, `thread`, `supersedes`, `base_branch`, `exec_id`, `acp_authorization`, `acp_head`, `launch_identity`, `integration_base` (integration tasks), `attempt` | evidence parts of the same name |
| `run_state` (R4) | `ADMITTED` on rebuild; later states live only in the queue file **and** are each mirrored by a durable dx fact (an EXECUTED row, a candidate tag, a bundle, `RUN_LOCK`), so a lost queue file never loses state that matters |

Rebuild: parse the parts, assemble canonical JSON, compare with
`queue_sha256`; mismatch → refuse (the row is the record; a rebuild that does
not reproduce it is a violation to be read by a person). `PROVENANCE_KEYS`
and the ledger schema are unchanged; this is content of the free-text field.

## R4. Execution claim with durable state and revalidation (replaces v3 §6.2)

`dx run` performs the claim as one sequence under `RUN_LOCK`, taken first:

1. **Durable terminal-state check** (dx's own record wins over the queue):
   - an EXECUTED row exists for this `exec_id` → **return the existing
     result** (candidate sha, tag, bundle) without executing; exit 0 with a
     "already executed" line; the queue `run_state` is repaired to `EXECUTED`
     if it says otherwise;
   - a gate REDLINE exists → terminal; refuse;
   - queue `run_state` ∈ {`FAILED`, `PARKED`} (or a stray `task/<id>` branch
     or a bundle with exit ≠ 0 and no EXECUTED) → refuse unless an ACP
     `recovery_authorized` row (signed, naming `exec_id` and the failed
     attempt's bundle sha) resolves live (R5); explicit recovery, never an
     implicit retry;
   - `run_state` = `CLAIMED` with a live pid → refuse "claim held"; without a
     live pid → stray claim, `dx doctor` names it, a person returns it.
2. **Revalidation of authority at the execution boundary**: repeat v3 §5.2
   checks 1–5 against ACP's live verified ledger; record the ACP head read
   as `acp_head_at_claim`. Any failure → `dx.claim` refusal, nothing created.
3. **Local bindings**: clean checkout on the base; base HEAD equals the
   authorization's `base_sha` (or the predecessor's EXECUTED sha); brief sha
   equals the delivered brief.
4. **Claim**: write `run_state=CLAIMED`, `acp_head_at_claim`, pid, host, start
   into the queue file and `RUN_LOCK` (one commit); `git switch -c
   task/<id> <base_sha>` (atomic; exists → refuse and roll back the state to
   its previous value).
5. Run; on return write the terminal `run_state` (`EXECUTED`, `FAILED`,
   `PARKED`) before releasing; release = branch deleted + lock removed +
   `run_state=RELEASED_<terminal>`.

A delayed duplicate caller after a successful release finds EXECUTED at step 1
and gets the result without a second execution. A duplicate after a failure
finds `FAILED` and is refused without recovery authorization.

**Cancellation boundary.** A `launch_revoked` or `lifecycle cancelled` row is
effective against any claim whose `acp_head_at_claim` is at or after it
(step 2 refuses). A revocation written after `acp_head_at_claim` does not
interrupt the running pxx (nothing in the ledger can), but the result is
**inadmissible**: v3 §5.2 check 4 for `INTEGRATE` and R5 refuse any candidate
whose `exec_id` has a revocation later than its `acp_head_at_claim`, and ACP
records `task complete` with `revoked_after_claim=true` so the candidate is
evidence of what ran, never an input to integration.

State machine per `exec_id`: `AUTHORIZED → ADMITTED → CLAIMED → {EXECUTED,
FAILED, PARKED, GATE_REDLINE} → RELEASED_<terminal> | PARKED`; `FAILED/PARKED
→ (recovery_authorized) → CLAIMED`; `EXECUTED` is absorbing (claims return
it); `GATE_REDLINE` is terminal.

## R5. Evidence-validity checks before landing authorization (replaces v3 §7.2; detail 2)

At VALIDATE approval ACP materialises the **evidence snapshot**: a canonical
manifest `artifacts/evidence.manifest.json` listing every artifact of the
attempt (`intake.json`, `plan.json`, `diff/manifest.json`, `review.md`,
`test.log`, `verification.md`, `validation.md`, `envelope.jsonl` through the
gate record, `integration.json`) with its sha256, plus `integration_base`,
candidate sha and tree. The VALIDATE row's `detail` carries
`evidence_sha256` = sha256 of that manifest, and the signed payload covers it.

`prepare_approval.py` and `dx merge` both, over the read path (v3 §3.2):

1. resolve row 14 in ACP's verified ledger: exists, `validate human_approve`,
   signed by an `approve` key, latest VALIDATE of the lifecycle, names this
   `exec_id`, `integration_base`, candidate and tree, no `cancelled`/`halted`
   after it;
2. fetch `evidence.manifest.json` and every listed artifact, recompute every
   sha and the manifest digest, and require equality with `evidence_sha256`;
3. require that every task `exec_id` listed in the integration has no
   revocation later than its `acp_head_at_claim` (R4);
4. **refuse** when any of 1–3 cannot be performed (read path down, artifact
   missing, digest mismatch). There is no warning mode: an unverifiable
   acceptance is not an acceptance.

The SIGNED payload (`.msg`) carries: task id, candidate sha, `tree`,
`integration_base`, approval role, `exec_id`, `acp_lifecycle`,
`acp_validate`, `evidence_sha256`, `acp_head`, `task_head`. dx records the
payload digest in SIGNED. Drift of any artifact after approval therefore
fails step 2 at prepare and again at merge; the keyholder is never asked to
sign over evidence that no longer matches the accepted snapshot.

## R6. Proposed dx items (adds to v3 §11)
7. `run_state` in the queue file written by `dx run` under `RUN_LOCK`, with the
   durable-state check and claim-time revalidation of R4.
8. ADMITTED evidence carrying the full queue content and `queue_sha256` (R3).
9. `integration_base`/`tree` three-way equality and merge-tree equality at
   merge (R1); `evidence_sha256` verification at prepare and merge (R5).
10. `recovery_authorized` resolution at claim (R4).

## R7. Adversarial cases added

| # | Case | Expected outcome | Clause |
|---|---|---|---|
| A37 | **Two-task integration lands**: the integration commit's first parent is the task-1 merge | step 1 compares base HEAD with the recorded `integration_base`, not the first parent; ancestry holds; merge-tree equals the accepted tree; MERGED | R1 |
| A38 | **Delayed duplicate after successful release**: a second `dx run T-n` arrives after the branch was deleted and the lock released | step 1 finds EXECUTED → returns the existing candidate; no claim, no second execution | R4 |
| A39 | **Revocation after admission, before claim** | revalidation at claim reads the revocation (at or before `acp_head_at_claim`) → `dx.claim` refusal; nothing created | R4 |
| A39b | **Revocation after claim** | execution completes; the candidate is inadmissible to integration and landing (R4 boundary, R5 step 3); ACP records `revoked_after_claim=true` | R4, R5 |
| A40 | **Acceptance evidence unavailable or drifted at prepare**: Mac unreachable, or `test.log` edited after approval | prepare refuses (cannot perform step 2, or digest mismatch); `dx merge` repeats and refuses the same way; no warning mode | R5 |
| A41 | **Re-launch after FAILED without recovery authorization** | step 1 refuses; with a resolved `recovery_authorized` naming the failed bundle, a new claim proceeds | R4 |
| A31 (restated) | Torn admission | the queue file is rebuilt from the row and verified against `queue_sha256`; a non-reproducing rebuild is refused as a violation | R2, R3 |
| A22/A30 (restated) | Simultaneous duplicates | one ADMITTED (lookup for the other); one claim (`RUN_LOCK` + atomic branch); the loser is refused, not queued | R2, R4 |

## R8. Owner decisions
Deferred, as v3 §13, until the reviewers accept this revision.
