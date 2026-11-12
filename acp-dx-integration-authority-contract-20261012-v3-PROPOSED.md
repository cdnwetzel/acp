# Integration authority contract v3 — ACP × dx on the opti3090 executor — PROPOSED

Status: **proposed; nothing is authorized** — no implementation, no issue
filing, no commit, no deployment; owner decisions deferred (§13). Supersedes
v2 after the ACP reviewers' third design review, which returned: (1) the
tested tree is undefined for multi-task lifecycles; (2) admission verifies a
signature, not authorization state; (3) one ADMITTED row is not one
execution; (4) worktrees, hooks and trailers are checks, not boundaries; plus
two inconsistencies (A7 unrecorded digest; A16 VALIDATE resolution). Author:
the AskPS Claude lane. Decider: Chris, for both systems. Findings:
`acp-dx-authority-map-20261012.md`.

Scope: one ACP lifecycle, one or more tasks, built by the box's executor role
(pxx under psguard, dx 0.23.0 as ledger and gate, task branches). *Governed
repo*: in the executor scope (psguard `roles.json`). *Sandbox*: outside it.

## 1. Definitions

- **Attribution / authentication**: as v2. Authentication is a signature by a
  registered key with the right role, verified at read and at every gate that
  consumes the row.
- **Completion** (machine), **evidence acceptance** (ACP VALIDATE), **landing
  authorization** (dx SIGNED), **landing** (dx MERGED): as v2.
- **Execution identity** `exec_id` = `sha256(lifecycle_id ‖ attempt ‖ unit)`,
  where `unit` is `TASK-n` for a task or `INTEGRATE` for the integration
  candidate (§4.2).
- **Task candidate**: the commit a task's `dx run` produced, pinned by
  `candidate/<task id>`.
- **Integration candidate**: one commit, built by dx on a task branch from the
  base, that merges every task candidate of the attempt in dependency order
  (`--no-ff`, conflict = refusal), pinned by `candidate/<integration task id>`.
  Its **tree** is the exact tree ACP reviews, tests, verifies and accepts, and
  the exact tree that lands (§4.3). For a single-task attempt the integration
  candidate is built the same way (one merge), so the rule has no special case.
- **Launch authorization**: a signed ACP row per `exec_id` (§5.1), resolved by
  dx in ACP's verified ledger before ADMITTED (§5.2).
- **Execution claim**: the atomic act that makes one admitted task the one
  running on the box (§6).
- **Qualification receipt / route**: as v2 §8.
- **Reference**: a row hash of the other ledger plus that ledger's head as read
  under §3.1.
- **Ledger read path**: the way each system reads the other's ledger (§3.2).

## 2. Authority: one writer of record per decision

| Decision | Writer of record | The other ledger |
|---|---|---|
| Qualification | ACP `config_qualified` (signed, `qualify` key) | dx bundle manifest digest (**proposed**, §11) |
| Lifecycle start, governance class, receipt binding | ACP `lifecycle bound` (signed; first row) | — |
| Intent, criteria; tasks, scopes | ACP INTAKE / PLAN `human_approve` (signed) | — |
| A unit may be executed, by whom, from where | ACP `launch_authorized` (signed, per `exec_id`); revoked by `launch_revoked`; lifecycle ended by `lifecycle cancelled` / `denied` / `halted` | dx ADMITTED resolves and verifies it (§5.2) |
| Where a worker may write | psguard `roles.json` | ACP scope ⊆ role scope |
| A unit is admitted | dx ADMITTED (idempotent on `exec_id`, §6.1) | ACP `unit adopted` |
| A unit is executing | dx execution claim (§6.2) | ACP waits on it, never launches twice |
| A task candidate exists | dx EXECUTED (+ tag) | ACP `task complete` |
| The integration candidate exists | dx EXECUTED on the integration task (+ tag) | ACP `integration complete`; the tree digest is in every later evidence row |
| Review, tests, verification | ACP artifacts, produced against the integration candidate's tree (§4.3) | cited by sha; acceptance on neither side |
| Evidence acceptance | ACP VALIDATE `human_approve` (signed) naming the integration `exec_id`, its candidate sha and tree | named and resolved by the dx signing payload (§7.2) |
| Landing authorization | dx SIGNED on the integration candidate (keyholder GPG, tier) | ACP `done` names MERGED |
| Landing | dx MERGED of the integration candidate (one merge per attempt) | ACP `lifecycle done` |
| Exceptions | dx: reviewer REDLINE/INCOMPLETE; gate REDLINE; `--force`; `--allow-already-on-branch`. ACP: `owner_waiver`; `sandbox_override` (§9); `route_override` (§10) | a dx gate REDLINE halts the lifecycle |
| Recovery | dx exit 4 / stray claim; ACP `external_refusal` + operator resume (§8) | ACP preflight is `dx doctor` ✅ |

Invariants:

1. One writer of record per decision; the other references, never restates, never imports the other ledger (reading it through §3.2 is not importing).
2. Completion rows never carry acceptance semantics.
3. What is accepted is what lands: VALIDATE, SIGNED and MERGED all name the same integration candidate commit and tree; a base that moved after integration invalidates the evidence and refuses the merge (§4.3).
4. Every human decision row is authenticated. dx ADMITTED is written only after resolving the launch authorization as a live, unrevoked, in-scope row of an open lifecycle in ACP's verified ledger (§5.2).
5. ACP writes no git objects in a governed checkout; an override lifecycle runs in a separate clone under a separate principal with no write path to the governed checkout (§9).
6. A gate-written dx REDLINE is unwaivable and halts the lifecycle.
7. A run is qualified only under the receipt bound as the lifecycle's first row.
8. Admission is atomic and idempotent on `exec_id`; execution is claimed atomically and at most once at a time per governed repo (§6).
9. No automatic retry across the seam; resume adopts what exists, writes nothing twice, halts on ambiguity.
10. A signed payload is never rewritten; a stale one is refused (§7.3).

## 3. Linkage and ledger read paths

### 3.1 Content linkage; order from the protocol
Unchanged from v2: a hash reference binds content (the row and its prefix).
Ordering assurance comes from the writer resolving the referenced row and the
other ledger's head H in a chain it verified **before** taking its own append
lock, and from every verifier re-resolving and checking H is an ancestor of
the current head. `ts` is informational.

### 3.2 Read paths (new)
Each side reads the other's ledger **live and read-only**, as a verified
chain, whenever a decision depends on the other's state (§5.2, §7.2, §8).

- dx → ACP: the admit script and `prepare_approval.py` read ACP's
  `state.jsonl` and `keys` over the established ssh path (box → jump host →
  Mac) with a read-only account, verify the chain and every signature with
  ACP's registered keys, and use nothing else. Unreachable or unverifiable →
  **refuse**. No excerpt supplied by the launcher is ever used for
  authorization: an excerpt is stale by construction.
- ACP → dx: ACP reads `ledger.jsonl` and the queue files on the box the same
  way (Mac → jump host → box, read-only), verifies the chain with
  `tools/verify_chain.py`'s rule, and resolves candidate tags through a
  read-only `git` on the box. Unreachable → refuse the step.
- Neither side caches a read for authorization; a cached copy may be kept
  for reporting only, labelled as such.

## 4. Sequences

### 4.1 Per task (unchanged from v2 except the rows named)
| # | Ledger | Row | Bindings |
|---|---|---|---|
| 0 | ACP | `lifecycle bound` (signed, first row) | receipt, repo, governance class + digest, `override` |
| 1–2 | ACP | INTAKE, PLAN `human_approve` (signed) | — |
| 3 | ACP | `code started` (attempt n) | — |
| 4k | ACP | `launch_authorized` (signed) for TASK-k | §5.1 |
| 5k | dx | ADMITTED after §5.2 resolution; idempotent (§6.1) | `exec_id`, `acp_authorization`, `acp_head`, base |
| 6k | ACP | `unit adopted` | `dx_admitted`, `dx_head` |
| 7k | dx | execution claim → EXECUTED (+ tag) / REDLINE / exit ≠ 0 | §6.2 |
| 8k | ACP | `task complete` / `external_refusal` / `worker_failed` | `dx_executed`, candidate tag, bundle sha |

Bases: task 1 = base HEAD as ACP read it (§3.2) immediately before 4·1;
a dependent task = its predecessor's candidate; independent tasks = the base
HEAD. Execution is serial on the box (§6.2); completed candidates accumulate
as tags and are not on the base.

### 4.2 Integration (new)
| # | Ledger | Row | Bindings |
|---|---|---|---|
| 9 | ACP | `launch_authorized` (signed) for `INTEGRATE`: the ordered list of task `exec_id`s and candidate shas, the base sha, the receipt | §5.1 |
| 10 | dx | ADMITTED (integration task; worker = `git`, no pxx) | as 5k |
| 11 | dx | execution claim → **`dx integrate`** (proposed, §11): from a clean checkout on the base, `task/<id>` at the base sha, `merge --no-ff` each candidate in the recorded order, conflict → abort, branch deleted, refusal; success → tag `candidate/<id>`, return to base → EXECUTED with `tree=<tree sha>` in evidence | — |
| 12 | ACP | `integration complete` | `dx_executed`, candidate sha, **tree sha**, `dx_head` |

The integration candidate's first parent is the base sha of row 9. Its tree is
the snapshot digest every later row names.

### 4.3 Review, test, verify, accept, land
| # | Ledger | Row | Bindings |
|---|---|---|---|
| 13 | ACP | REVIEW / TEST / VERIFY, **against the integration candidate's tree**: ACP materialises it in a read-only disposable clone (fetched from the box over the read path; on the box in a sandbox when the tests need the box) and every artifact header carries `candidate=<sha> tree=<tree sha>` | — |
| 14 | ACP | `validate human_approve` (signed): `integration_exec_id`, candidate sha, tree sha, every task `dx_executed`, `dx_head` | — |
| 15 | dx | SIGNED on the integration task; payload §7.2 | `acp_validate=hash(14)` |
| 16 | dx | MERGED: `merge --no-ff` of the integration candidate onto the base **only if** the base HEAD equals the candidate's first parent and the merge-tree pre-check is clean; the EVIDENCE row records the merged tree, which equals the candidate's tree by construction (a `--no-ff` merge of a commit whose first parent is the base yields that commit's tree) | — |
| 17 | ACP | `lifecycle done`: `landing=dx`, `dx_merged`, tree sha; or `landing=none reason=…` | — |

Evidence preservation and invalidation: the evidence of 13–14 is about one
tree. It stays valid exactly while the base HEAD equals the integration
candidate's first parent. If the base moved (another lifecycle landed), the
pre-check in 16 refuses with "base moved since integration"; the attempt is
not re-based or re-merged under dx's name; ACP opens attempt n+1 whose
integration (row 9) names the new base and the same task candidates (they are
still valid as *task* evidence; only the combined evidence is re-run). A
reworked task invalidates the integration the same way (new attempt). Testing
task candidates individually is never acceptance evidence; it is dx's own
per-run gate.

## 5. Launch authorization: fields and resolution

### 5.1 `launch_authorized` fields (signed by an `authorize_launch` key)
`exec_id`, `lifecycle_id`, `attempt`, `unit` (`TASK-n` or `INTEGRATE`),
`plan_row` (hash of the PLAN approval), `plan_artifact_sha256`, `repo`,
`governance_digest`, `base_branch`, `base_sha`, `scope` (tasks) or
`candidates` (integration: ordered `[exec_id, candidate sha]`), `receipt`,
`brief_sha256` (tasks), `launch_identity`, `predecessor_exec_id` or null,
`acp_head`, `prev_hash`, `by`, `sig`.

### 5.2 What admission resolves and checks, before any write
Under `AdmitLock` (§6.1), against ACP's live verified ledger (§3.2):

1. **Chain and signature**: ACP's chain verifies to its current head; the
   authorization row exists at the claimed hash; its `sig` verifies with a key
   that has `authorize_launch` in a `key_registered` row that precedes it and
   has no later `key_revoked`.
2. **Lifecycle status**: the lifecycle has `lifecycle bound` as its first row;
   no `lifecycle done`, `cancelled`, `denied:*`, `halted:*` row exists; the
   row's `attempt` equals the lifecycle's current attempt (the count of
   `code started` rows); `acp_head` is an ancestor of the current head.
3. **Not revoked or superseded**: no `launch_revoked` names this `exec_id`;
   no later `launch_authorized` names the same `exec_id` (a re-authorization
   supersedes; only the latest is usable) — the launcher's copy must be the
   latest.
4. **Plan membership**: `plan_row` is the latest PLAN approval of the
   lifecycle and its `artifact_sha256` equals `plan_artifact_sha256`; the
   task id is in that plan with exactly the `scope` listed (dx reads
   `plan.json` from ACP's artifacts over the same path, hashed against the
   row); for `INTEGRATE`, every listed `exec_id` has an ACP `task complete`
   row whose `dx_executed` names an EXECUTED in dx's own ledger with the
   listed candidate sha, and no listed task has a later attempt.
5. **Bound qualification**: `receipt` equals the lifecycle's `lifecycle bound`
   receipt; that `config_qualified` row exists, is signed by a `qualify` key
   and is not superseded *for this lifecycle* (binding is per lifecycle; a
   newer receipt elsewhere is irrelevant); when dx records manifest digests
   (§11), the receipt's expected digest equals the live manifest's; when it
   does not, the receipt says `unrecorded` and **no check is made** (accepted
   limitation, §12 A7).
6. **Local bindings** (as v2): `repo` = executor scope; `scope` ⊆ role scope;
   `base_branch` = manifest base; `base_sha` = clean base HEAD, or the
   predecessor's EXECUTED sha; `brief_sha256` = delivered brief;
   `launch_identity` = resolved identity; `override` is false in row 0.

Any failure → refusal naming the check, before ADMITTED (`dx.admit` external
refusal on the ACP side). An old authorization that is still signed but
revoked, superseded, from a closed lifecycle or a stale attempt fails 2–4.

## 6. Admission, execution claim, recovery

### 6.1 Admission (ledger + queue file, torn-write safe)
Under `AdmitLock`: scan for ADMITTED with this `exec_id`. Found → ensure the
queue file exists and **rebuild it from the row if missing** (the row's
`evidence` carries everything the queue file needs: `exec_id`, base branch,
authorization hash, `acp_head`; the row's `sha` is the base), then return the
task id, writing no row. Not found → §5.2, then append the row, then write
the queue file, then release. A crash between append and queue write leaves a
row without a file; the next submit (same `exec_id`) repairs it under the
lock. A queue file without a row cannot occur (the row is written first).

### 6.2 Execution claim (atomic, one per governed repo)
Admission does not execute. The claim is two atomic steps in order, both by
`dx run`:

1. **`RUN_LOCK`** in the ledger repo (the `MergeLock` pattern: a committed
   lock file naming `exec_id`, task id, host, pid, start), taken before the
   branch preflight; held → refuse "another run holds the claim".
2. **`git switch -c task/<id> <base_sha>`** — ref creation is atomic; an
   existing branch → refuse (already a claim, or a parked run).

Release = branch deleted on return + lock removed (one commit). Exit 4 keeps
both (parked). The bridge's in-process `MAX_CONCURRENT = 1` stays as a
courtesy; the lock and the ref are the guarantee, and a CLI launcher competing
with the bridge loses at step 1 or 2. Two callers that both received the same
task id from idempotent admission cannot both execute: the second's claim
fails and is reported as `dx.run` refusal `claim held`.

State machine per `exec_id`: `AUTHORIZED` (ACP row) → `ADMITTED` (dx row +
queue) → `CLAIMED` (lock + branch) → `EXECUTED | FAILED | GATE_REDLINE` →
`RELEASED` (branch gone, lock gone) | `PARKED` (exit 4). Recovery: `CLAIMED`
with no live pid (crash) → `dx doctor` reports the stray claim; a person
returns the checkout (branch delete, lock removal, one recorded step);
admission and claims refuse meanwhile. `PARKED` → same. `RELEASED` with
EXECUTED → the candidate tag is the durable result; the task is done whatever
happens to the bridge's job table.

"One task at a time" and many completed-but-unmerged tasks are consistent:
execution is serial through the claim; results are tags, never base commits;
landing is one merge of the integration candidate per attempt (§4.3).

## 7. Signing

### 7.1 ACP human rows
As v2 §4.1/4.4: canonical row without `hash`/`sig`, with `prev_hash`;
`key_registered` rows with roles `approve`, `authorize_launch`, `qualify`,
`override`; `verify_chain` verifies every signed row type.

### 7.2 dx SIGNED payload and VALIDATE resolution (corrects A16)
Payload (`.msg`): task id (integration), candidate sha, **tree sha**, approval
role, `exec_id`, `acp_lifecycle`, `acp_validate=<hash of row 14>`, `acp_head`,
`task_head`. `prepare_approval.py` **resolves row 14 in ACP's live verified
ledger** (§3.2): it exists, is a `validate human_approve` signed by an
`approve` key, is the latest VALIDATE decision of the lifecycle, names this
`exec_id`, candidate and tree, and no `cancelled`/`halted` row follows it.
The VALIDATE row binds `validation.md`'s sha at approval time (ACP's own
binding); dx does not re-hash the artifact. An edit of `validation.md` after
approval is an ACP reconcile finding (`artifact drifted`), surfaced by
`prepare_approval` if ACP's reconcile report is readable, and never a reason
for dx to accept or refuse on its own. `dx merge` repeats the resolution,
verifies the GPG signature, checks `exec_id`/lifecycle against the queue
file, checks `task_head` (§7.3), and records the payload digest in SIGNED.

### 7.3 Prepare → sign → locked append
As v2 §4.4: ACP binds the whole head (`prev_hash`); dx binds the task's latest
row (`task_head`) and the candidate sha; the append refuses a stale payload
and never edits the signed file.

## 8. External refusals; crash and resume
Rows as v2 §6, keyed by `exec_id`; new sources: `dx.admit` (a §5.2 check,
named), `dx.claim` (claim held / branch exists), `dx.integrate` (merge
conflict between task candidates: the attempt needs rework, the failing pair
is named), `dx.merge` (base moved since integration; conflict). Resume
windows as v2 §6 plus: `ADMITTED` without queue file → repaired at next submit
(§6.1); `CLAIMED` without pid → human returns the checkout; integration
EXECUTED but base moved before SIGNED → `dx.merge` refusal at 16, attempt
n+1 (§4.3).

## 9. Override isolation: boundaries, not checks

- **Separate clone, separate principal.** An override lifecycle executes in a
  fresh `git clone` of the governed repo into a path owned by a dedicated OS
  user (`acp-override` on the box, or the Mac's own clone), with the governed
  checkout **not writable by that user** (filesystem permissions, and on the
  box psguard scope for that user excludes the governed checkout). The clone's
  `origin` is removed after cloning; the principal holds no ssh key, token or
  credential that can push, fetch into, or write the governed checkout or the
  dx ledger. Worktrees are excluded (shared objects and refs); hooks and
  trailers remain as **audit checks**, not as the boundary.
- **Protected refs and concurrency policy.** In the governed checkout the
  protected set is `refs/heads/<base>`, `refs/tags/candidate/*`,
  `refs/heads/task/*`. During an override lifecycle every change to a
  protected ref must be explained by a dx ledger row (another lifecycle's
  MERGED moving the base; another task's claim/tag). ACP's `done` for the
  override lifecycle compares protected refs at #0 and at `done` and accepts
  a difference **iff** each differing ref maps to a dx row written in between
  (`dx_head` at #0 → `dx_head` at `done`); an unexplained change is a
  violation. Unprotected refs are not compared. This replaces the global ref
  digest of v2, which would have rejected unrelated legitimate merges.
- dx-side rejection of override-associated candidates (trailer check in the
  merge pre-check) stays as a proposed audit check (§11), not the boundary.
- Outcome `landing=none reason=override` is a consequence of the boundary;
  no dx task can be opened for an override lifecycle (§5.2 check 6).

## 10. Qualification
As v2 §8: receipt covers every real-worker phase; bound as the first row;
compared at every phase start against the bound receipt; route overrides are
transport only. Correction: when the dx manifest digest is `unrecorded`, the
receipt records the limitation and **no comparison is claimed anywhere**.

## 11. Proposed dx items — NOT filed, NOT authorized
1. Manifest digest in the bundle and in `dx doctor` (unchanged).
2. `dx integrate <id>`: the integration task's executor (§4.2), reusing the
   task-branch and candidate-tag machinery; EXECUTED evidence gains `tree=`.
3. `prepare_approval.py` / `dx merge`: payload fields of §7.2, resolution of
   the VALIDATE row over the read path, `task_head` staleness, first-parent
   and tree checks at merge.
4. `RUN_LOCK` (§6.2) and `AdmitLock` with queue-file repair (§6.1).
5. Admit script: `--authorization` resolution over the read path (§5.2).
6. Merge pre-check audit: refuse candidates carrying `ACP-Override:` (§9).

## 12. Adversarial acceptance cases
A1–A6, A8–A14, A17–A27 as v2 unless restated below.

| # | Case | Expected outcome | Clause |
|---|---|---|---|
| A7 (corrected) | Box manifest changed mid-lifecycle while the receipt says `unrecorded` | **no refusal and none claimed**; the limitation is recorded in the receipt and in every `task complete`; once §11.1 lands, §5.2 check 5 refuses at admission | §5.2, §10 |
| A15 | Copied authorization with altered fields | signature or binding failure before ADMITTED; a verbatim copy is absorbed by idempotency | §5.2, §6.1 |
| A16 (corrected) | `validation.md` edited after VALIDATE approve | the row still binds the original sha; prepare resolves the row (not the file) and surfaces ACP's `artifact drifted` reconcile finding if readable; the keyholder decides with that in view; dx does not re-hash | §7.2 |
| A21 | Two legitimate tasks | two task `exec_id`s, then one `INTEGRATE` whose candidate is what is tested and lands | §4.1–4.3 |
| A22 | Concurrent duplicate submissions | one ADMITTED; both get the task id; only one claim succeeds | §6.1–6.2 |
| A23 | Override writes to the base branch | the override principal cannot write the governed checkout (permissions, psguard); protected-ref changes at `done` must map to dx rows | §9 |
| A24 | Head moves during signing | stale payload refused; new payload | §7.3 |
| A28 | **Combined-task interaction**: tasks pass their own `dx run` gates, the integration candidate's tests fail | TEST at 13 fails on the integration tree → no VALIDATE; attempt reworked; per-task green is never acceptance evidence | §4.3 |
| A29 | **Cancellation before launch**: `launch_revoked` or `lifecycle cancelled` after 4k, before submit | §5.2 checks 2–3 fail at resolution → refused before ADMITTED | §5.2 |
| A30 | **Duplicate execution after idempotent admission**: bridge job and CLI both run `dx run T-n` | the second fails at `RUN_LOCK` or at branch creation → `dx.claim` refusal; one execution | §6.2 |
| A31 | **Torn admission**: crash after the ledger append, before the queue file | next submit with the same `exec_id` finds the row, rebuilds the queue file under `AdmitLock`, returns the task id; `dx run` before that refuses "no queue file" (fail closed) | §6.1 |
| A32 | **Unrelated concurrent merge**: another lifecycle lands while this one's integration awaits SIGNED | 16's first-parent check refuses "base moved since integration"; attempt n+1 re-integrates on the new base; the other lifecycle's MERGED explains the base ref change for any override lifecycle's protected-ref audit | §4.3, §9 |
| A33 | Integration conflict between two task candidates | `dx integrate` aborts, names the pair, deletes the branch, returns to base; no candidate, no EXECUTED; `dx.integrate` refusal; rework | §4.2 |
| A34 | Stale authorization: re-authorized (superseded) row submitted | §5.2 check 3 fails: not the latest for the `exec_id` | §5.2 |
| A35 | Read path down (Mac unreachable from the box) at admission or prepare | refuse; no excerpt accepted; nothing written | §3.2 |
| A36 | Task candidate reworked after integration | the old integration's `candidates` list no longer matches the latest attempt → check 4 fails for any reuse; a new `INTEGRATE` is required | §5.2 |

## 13. Open for the owner — deferred until the reviewers accept v3
1. Keys and roles (§7.1): one key or several.
2. The override principal on the box (`acp-override` user + psguard scope) versus overrides only on the Mac (§9).
3. Launch path: bridge with `authorization`, or CLI over ssh (§5.2 applies to both).
4. Read-path accounts: the read-only ssh identities each side uses (§3.2).
5. Whether the receipt waits for §11.1 or records `unrecorded` (§10).
