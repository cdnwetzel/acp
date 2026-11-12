# Integration authority contract v2 — ACP × dx on the opti3090 executor — PROPOSED

Status: **proposed; nothing is authorized** — no implementation, no issue
filing, no commit, no deployment, no owner decision requested yet. Supersedes
v1 (same day) after the ACP reviewers' design review, which returned four
blockers: launch authorization verified at admission, per-task atomic
idempotency, qualification binding timing and route overrides, and override
non-landing enforced by isolation. Also incorporated: the prepare → sign →
locked-append protocol with stale-head refusal, and the correction that a
hash reference is content linkage whose ordering assurance comes from the
enforced protocol. Author: the AskPS Claude lane. Decider: Chris, for both
systems. Findings: `acp-dx-authority-map-20261012.md`.

Scope: one ACP lifecycle whose CODE phase holds one or more tasks, each built
by the box's executor role (pxx under psguard, dx 0.23.0 as ledger and gate,
task branches). *Governed repo*: in the box's executor scope (psguard
`roles.json` pxx scope). *Sandbox*: a repo on the box outside that scope.

## 1. Definitions

- **Attribution** / **authentication**: what a row says about who acted /
  proof that the named person acted (a signature by a registered key,
  verified at read and at every gate that consumes the row).
- **Completion** (machine), **evidence acceptance** (ACP VALIDATE),
  **landing authorization** (dx SIGNED), **landing** (dx MERGED): as v1. A
  sandbox has no landing.
- **Execution identity** (`exec_id`): a stable per-task identifier,
  `sha256(lifecycle_id ‖ attempt ‖ TASK-n)`, minted by ACP in the launch
  authorization and carried by every row about that task in both ledgers.
- **Launch authorization**: a signed ACP row binding one execution to its
  exact task, repository, base, scope, qualification receipt, brief and
  launch identity. dx verifies it before ADMITTED (§4).
- **Qualification receipt**: a signed row naming the digests of every
  qualification-bearing configuration. A lifecycle binds to one receipt as
  its first row (§8). **Route**: transport to a qualified endpoint; recorded,
  not qualification-bearing (§8.3).
- **Reference**: a field naming a row of the other ledger by hash plus that
  ledger's head hash as read under the protocol of §3.1.
- **External refusal**: a ledgered event that the other system or an
  enforcement layer under it (psguard, git) refused this system's request.

## 2. Authority: one writer of record per decision

| Decision | Writer of record | Row carries | The other ledger |
|---|---|---|---|
| Qualification | ACP `config_qualified` (owner, signed) | digest set (§8.1) | dx bundle manifest digest (**proposed issue, §9**) |
| Lifecycle start, governance class, receipt binding | ACP `lifecycle bound` (signed; the first row of the lifecycle) | receipt hash, target repo, governance class + declaration digest, `override` flag | — |
| Intent, criteria; tasks, scopes | ACP INTAKE / PLAN `human_approve` (signed) | artifact sha, reason, `by`, `sig` | — |
| A task may be executed, by whom, from where | ACP `launch_authorized` (signed, one per `exec_id`) | §4.1 fields | dx ADMITTED names it and **verifies** it |
| Where a worker may write | psguard `roles.json` | integrity manifest | ACP scope ⊆ role scope; denial = external refusal |
| A run is admitted | dx ADMITTED (idempotent on `exec_id`, §5) | `exec_id`, `acp_authorization`, `acp_head`, launch identity, base | ACP `task adopted` |
| A candidate exists | dx EXECUTED + `candidate/<id>` tag + bundle | sha by tag, `branch.json`, session id, (proposed) manifest digest | ACP `task complete` → `diff/manifest.json` entry |
| Tests, review, verification | ACP artifacts; dx `result.*` | parsers; receipts | cited by sha; acceptance on neither side |
| Evidence acceptance | ACP VALIDATE `human_approve` (signed) | all `dx_executed` hashes of the lifecycle | named in each dx signing payload |
| Landing authorization | dx SIGNED per candidate (keyholder GPG, tier) | payload of §4.3 | ACP `done` names MERGED rows |
| Landing | dx MERGED per candidate, in dependency order | merge commit | ACP `lifecycle done` |
| Exceptions | dx: reviewer REDLINE/INCOMPLETE; gate REDLINE (unwaivable); `--force`; `--allow-already-on-branch`. ACP: `owner_waiver` (ACP finding only); `sandbox_override` (§7); `route_override` (§8.3) | each as defined | a dx gate REDLINE halts the lifecycle |
| Recovery | dx exit 4; ACP `external_refusal` + operator resume (§6) | verbatim message | ACP preflight is `dx doctor` ✅ |

Invariants:

1. One writer of record per decision; the other references, never restates, never imports the other ledger.
2. Completion rows never carry acceptance semantics in either direction.
3. For a governed repo: VALIDATE precedes SIGNED precedes MERGED precedes `done`; a SIGNED payload names the VALIDATE row; `done` names every MERGED row or says `landing=none` with a reason.
4. Every human decision row in either ledger is authenticated. dx ADMITTED is authenticated by **verifying** the signed launch authorization it names, before it is written; attribution by reference is not enough (reviewer blocker 1).
5. ACP writes no git objects in a governed checkout. Under `sandbox_override` it writes only in a disposable clone whose refs never reach the governed checkout, and such candidates are rejected by dx (§7).
6. A gate-written dx REDLINE is unwaivable on both sides and halts the lifecycle.
7. A run is qualified only under the receipt its lifecycle bound as its first row; "latest receipt" is never consulted at run time; a route override changes transport only.
8. Admission is atomic and idempotent on `exec_id`: for one `exec_id` there is at most one ADMITTED row, whatever the number of concurrent or repeated submissions.
9. Nothing is retried automatically across the seam; every refusal is a row; resume adopts what exists and writes nothing twice.
10. A signed payload is never rewritten. If the ledger state it was prepared against has changed, the append is refused and a new payload is prepared (§4.4).

## 3. Cross-ledger linkage

### 3.1 What a reference is, and where the ordering assurance comes from

A hash reference is **content linkage**: naming row B's hash binds the
referencing row to B's exact content and, because B's hash covers its
`prev_hash`, to B's entire prefix. That is all a hash by itself gives.

The **ordering assurance** (B happened before A) comes from the enforced
read/verify/append protocol, not from the hash:

1. The writer of A **resolves** B and reads the other ledger's head H in the
   other ledger, verifying that ledger's chain up to H, **before** it takes
   its own ledger's append lock.
2. Under its own lock, it appends A with `<other>_row=hash(B)` and
   `<other>_head=H` (and, for signed rows, the payload was prepared against
   its own head; §4.4).
3. Every later verifier re-resolves B and H in the other ledger and checks
   that H is an ancestor of that ledger's current head (anti-rollback, the
   check ACP's standby already makes), and that B is at or before H.

Under that protocol A's existence proves that B and H were present, with
that content, in a chain the writer verified, before A was appended; mutual
references across the two ledgers then give a partial order that must be
acyclic. Without the protocol (a writer that copies a hash it did not resolve)
the reference is still content linkage but proves nothing about order; the
verifier's step 3 is what catches a copied reference to a forked or rewritten
ledger. Wall-clock `ts` is informational on both sides.

Verification for a lifecycle: ACP's `reconcile()` gains a cross-ledger
section that performs step 3 for every reference in both directions and
checks the sequences of §3.2–§3.3 by reference edges only. AskPS's review
surface reads the same result; neither system imports the other's ledger.

### 3.2 Sequence through CODE, per task

| # | Ledger | Row | Mandatory references / bindings |
|---|---|---|---|
| 0 | ACP | `lifecycle bound` (signed; first row) | `config_qualified` hash; target repo; governance class + declaration digest; `override` (§7) |
| 1 | ACP | `intake … human_approve` (signed) | — |
| 2 | ACP | `plan … human_approve` (signed) | — |
| 3 | ACP | `code started` | — |
| 4k | ACP | `launch_authorized` (signed), one per task k | §4.1: `exec_id`, task, repo, `base_sha`, scope, receipt hash, brief sha, launch identity, `acp_head` |
| 5k | dx | ADMITTED (after **verifying** 4k; idempotent on `exec_id`, §5) | `exec_id`, `acp_authorization=hash(4k)`, `acp_head`, base = 4k's `base_sha` |
| 6k | ACP | `task adopted` | `exec_id`, `dx_admitted=hash(5k)`, `dx_head` |
| 7k | dx | EXECUTED (+ tag), or gate REDLINE, or exit ≠ 0 | — |
| 8k | ACP | `task complete`, or `external_refusal` / `worker_failed` (§5–6) | `exec_id`, `dx_executed=hash(7k)`, `dx_head`, candidate tag, bundle sha, (proposed) manifest digest |
| 9 | ACP | `code complete` with `diff/manifest.json` | one entry per task from 8k; no git objects of ACP's own |

Bases for a multi-task plan: task 1's `base_sha` is the governed repo's base
HEAD as ACP read it through dx's read surface immediately before 4·1; a task
that declares a dependency on task j has `base_sha` = task j's candidate sha
(the AskPS #23 rework rule generalised); independent tasks share the base
HEAD. dx creates each `task/<id>` at that sha. dx runs one task at a time on
the box (`MAX_CONCURRENT = 1`), so ACP sequences 4k…8k per task and never
holds two open admissions for one lifecycle without a declared dependency
order. If the base moved between ACP's read and admission, admission refuses
(stale base, §4.2) and ACP re-authorizes; never an automatic rebase.

Rework: a new attempt mints new `exec_id`s; the new task's `base_sha` is the
predecessor's candidate; 4k names `predecessor_exec_id` and the row that sent
the work back; 5k names `dx_predecessor=<old ADMITTED hash>`.

### 3.3 Sequence through landing

| # | Ledger | Row | Mandatory references |
|---|---|---|---|
| 10 | ACP | review / test / verify rows | artifact shas; may cite dx bundle shas |
| 11 | dx | reviewer REDLINE / INCOMPLETE (optional) | may cite #10 hashes |
| 12 | ACP | `validate human_approve` (signed) | every `dx_executed` hash of the lifecycle, `dx_head` |
| 13k | dx | SIGNED per candidate, in dependency order | payload (§4.3): `exec_id`, `acp_validate=hash(12)`, `acp_head`, `task_head` |
| 14k | dx | MERGED per candidate + EVIDENCE | — |
| 15 | ACP | `lifecycle done` | `landing=dx` + every `dx_merged` hash + `dx_head`; or `landing=none reason=<sandbox|override|abandoned|halted>` |

`done` is never written while any dx task of the lifecycle is open.

## 4. Authorization and signing

### 4.1 `launch_authorized` (ACP, signed, per task)
Fields, all mandatory: `exec_id`; `lifecycle_id`; `attempt`; `task_id`
(TASK-n); `plan_row` (hash of #2); `repo` (path as the box declares it) and
`governance_digest` (from #0); `base_branch`; `base_sha`; `scope` (sorted
paths); `receipt` (hash of the bound `config_qualified`); `brief_sha256`
(the exact task text dx will receive as `--message`); `launch_identity`
(the mapped human who will be `author_human`); `predecessor_exec_id` or
null; `acp_head` (the ACP head after #3 as read under lock); `prev_hash`;
`by`; `sig`. The signed bytes are the canonical row without `hash`/`sig`.

### 4.2 Admission verifies, then writes (dx)
The launcher (bridge `/submit` with an `authorization` field, or the CLI with
`--authorization <file>`) delivers the row's canonical bytes and signature.
The admit script, **before any write and under the admission lock (§5)**:

1. verifies `sig` against a key registered for launch authorization in dx's
   keyholder registry (the ACP approver's key; registration is a dx-side
   human act, like keyholder registration today);
2. checks every binding against what it can observe: `repo` equals the
   executor scope; `scope` ⊆ the pxx role scope in `roles.json`;
   `base_branch` equals the manifest's `branches.base`; `base_sha` equals the
   HEAD it reads on that branch with a clean tree (AskPS #23 preflight) or,
   when `predecessor_exec_id` is set, the predecessor's EXECUTED sha;
   `brief_sha256` equals the sha of the brief delivered; `launch_identity`
   equals the identity the bridge resolved or the ssh session's mapped user;
   `receipt` is present (and, once dx records manifest digests, the receipt's
   expected dx digest equals the live manifest's);
3. then writes ADMITTED with `exec_id`, `acp_authorization`, `acp_head` in
   `evidence` and in the queue file.

Any failed check refuses before ADMITTED, naming the field. A copied
authorization with any altered field fails step 1 (signature) or step 2
(binding); a verbatim copy resubmitted is absorbed by idempotency (§5). The
bearer token or ssh key remains the transport credential; the signature is
the authorization.

### 4.3 dx SIGNED payload (the `.msg` the keyholder signs)
Today: task id, candidate sha, approval role. Proposed: plus `exec_id`,
`acp_lifecycle`, `acp_validate=<hash of #12>`, `acp_head`, and
`task_head=<hash of the task's latest dx row at prepare time>`.
`prepare_approval.py` refuses to build a payload without them when the queue
file carries `exec_id`. `dx merge` verifies the GPG signature as today and
additionally: `acp_lifecycle` and `exec_id` equal the queue file's, and the
task has **no dx row newer than `task_head`** (a REDLINE, a re-admission or
an EVIDENCE row after prepare makes the payload stale; §4.4). The payload
digest is recorded in the SIGNED row's evidence. No ledger schema change.

### 4.4 Prepare → sign → locked append, with stale-state refusal
Human signing takes time and the ledger is live, so every signed row on both
sides follows one protocol:

1. **Prepare** (no lock held during signing): read the ledger state the
   payload will be bound to, build the payload, write it to a file, print its
   digest. ACP: `prev_hash` = the current head (ACP's per-sandbox ledger makes
   whole-ledger binding right). dx: `task_head` = the task's latest row
   (whole-ledger binding would be wrong on a ledger shared by many tasks).
2. **Sign**: the person signs the file bytes with their registered key.
3. **Append** (under the ledger lock; dx: `MergeLock`, ACP: `state.transact`):
   re-read; if the bound state changed (ACP: head ≠ `prev_hash`; dx: a newer
   row for the task than `task_head`, or the candidate sha differs), **refuse
   with the reason and leave the signed file untouched**; the person prepares
   a new payload against the new state and signs again. Otherwise append the
   row = payload + `sig` (+ `hash`). A signed payload is never edited, never
   re-based, never partially applied.

Registered keys: ACP adds `key_registered` rows (fingerprint, holder, roles:
`approve`, `authorize_launch`, `qualify`) at genesis or signed by a registered
key; `verify_chain` verifies every signed row type and fails the chain on a
missing or invalid signature. dx registers the ACP approver's key for the
`authorize_launch` role in its keyholder registry; SIGNED stays with
keyholders under the tier.

## 5. Admission atomicity and idempotency (dx)

An `AdmitLock` in the ledger repo (the `MergeLock` pattern: a committed lock
file, held for the duration of one admission, so a bridge submit and a CLI
submit cannot interleave). Under it the admit script: scans the ledger for an
ADMITTED whose evidence carries the same `exec_id`; if found, **returns that
task id and writes nothing** (idempotent); otherwise verifies §4.2 and writes
exactly one ADMITTED. Two legitimate tasks of one CODE phase have different
`exec_id`s and get two tasks; two submissions of one task, concurrent or
repeated, get one row and the same task id. The bridge's in-process lock
stays as the first line; the ledger lock is the guarantee. ACP's `task
adopted` row is likewise written once per `exec_id` under `state.transact`
with a verify step that refuses a second adoption.

## 6. External refusals, crash and resume

External refusal rows as v1 §5 (fields: `source`, `code`, `message`,
other-ledger hash, `terminal`), now keyed by `exec_id`. Additions: `source=
dx.admit` for a failed §4.2 check (field named; `terminal=false`; ACP
re-authorizes after fixing the binding, e.g. a moved base), and
`source=dx.sign` for a stale payload refusal (§4.4; not a lifecycle event,
reported to the person).

Resume principle unchanged: read both ledgers, adopt what exists, write
nothing twice, halt on ambiguity. Windows, per task where applicable:

| Crash between | On resume |
|---|---|
| 4k written, 5k not | dx has no ADMITTED with that `exec_id` → submit again with the same 4k (idempotent); if the base moved, `dx.admit` refusal → new 4k′ with a new `attempt` |
| 5k written, 6k not | dx has exactly one ADMITTED for `exec_id` → write 6k; two → impossible under §5; if seen, `violation:duplicate_admission`, human resolves |
| 6k written, 7k not (ACP died while the box ran) | EXECUTED for the task → continue to 8k; bridge job still running → wait, never a second launch; exit 4 → `external_refusal` code 4; nothing and no job → `worker_failed` |
| dx crash mid-run | pilot parked; ACP preflight (`dx doctor`) refuses until returned; resume at 6k |
| 12 and 13k | nothing to repair; a stale payload is refused at append (§4.4) |
| 13k and 14k (dx I/O failure after SIGNED) | truthful dx state SIGNED-without-MERGED, corrected by a human on the dx record; `done` waits |
| 14k and 15 | ACP reads MERGED for every task → writes 15 |
| ACP ledger lost | ACP standby restoration; every dx `acp_head` is a cross-check that the restored ledger is the one dx verified |

## 7. Sandbox override: isolation, not a label

- Governance class is read at #0 from the box's declaration (digest
  recorded); unobtainable → `governed`.
- A sandbox lifecycle uses ACP's own pxx path on the sandbox and ends
  `landing=none reason=sandbox`.
- A `sandbox_override` row (signed; lifecycle-bound; names repo, reason,
  expiry = lifecycle end) is required before ACP's own git path may touch a
  governed repository, and it permits only the following, enforced by
  construction and verified after:
  1. ACP executes against a **disposable clone** (`git clone --no-hardlinks
     <governed checkout> <scratch>` at `base_sha`, or a worktree whose branch
     is `acp-override/<lifecycle_id>`), never against the governed checkout.
     The clone path is recorded in the row and lies in the sandbox class
     (psguard scope for it is the owner's question, §11).
  2. In the clone, only the branch `acp-override/<lifecycle_id>` may advance;
     `base_branch` and every other ref are frozen: `receive.denyCurrentBranch`
     and a pre-push/pre-receive guard on the governed checkout refuse any ref
     update from the clone; ACP never runs `push`, `fetch` or `remote add`
     toward the governed checkout.
  3. Every override commit carries the trailer `ACP-Override: <lifecycle_id>`.
     **dx rejects override-associated candidates** (proposed dx change): the
     merge pre-check refuses any candidate whose commits carry that trailer,
     and `dx run` refuses a `--seed-patch` containing it. No dx task is opened
     for an override lifecycle (admission refuses a 4k whose #0 has
     `override=true`).
  4. At lifecycle end the clone is archived into the evidence bundle and
     deleted; ACP records the governed checkout's full ref digest
     (`git for-each-ref` sha256) at #0 and at `done`, and `done` refuses to
     write if they differ.
- `landing=none reason=override` remains the stated outcome; it is now a
  consequence of 1–4, not the mechanism.

## 8. Lifecycle-bound qualification

### 8.1 The receipt
`config_qualified` (owner, signed): canonical digests of every
qualification-bearing input for **every** real-worker phase, INTAKE and PLAN
included — per-phase prompts, `ISOLATION_TOML` and `_BARE`,
`contracts/verification.schema.json`, the **policy projection** of
`endpoints.json` (per phase: `worker`, `model`, `provider`, and any decoding
parameters; **not** `endpoint`, `forward`, `access`, `supervision`), the pxx
version floor, and the expected dx manifest digest for governed work (or
`unrecorded` until §9 lands, which the owner accepts explicitly in the
receipt).

### 8.2 Binding time, reconciled
`lifecycle bound` is the **first row of the lifecycle** and sets the
lifecycle id; `intake started` follows it. So the receipt is bound before the
first real worker (INTAKE's pxx ask), which v1 stated but sequenced wrongly.
At every real-worker phase start `run_all` recomputes the digests and compares
with the bound receipt; mismatch → `refused:qualification` row, phase not
started; both digest sets go into the envelope `run_manifest`. A later
`config_qualified` affects only lifecycles bound after it; moving a running
lifecycle means denying it and starting a new one.

### 8.3 Route overrides without requalification
Transport is not policy. A `route_override` row (signed; names the phase, the
qualified policy digest it applies to, the replacement route fields, and an
expiry or lifecycle binding) permits a different `endpoint`/`forward`/`access`
for the **same** policy projection, for example the off-LAN path through the
jump host instead of the LAN forward. The run records the actual route and
the override row hash in the envelope `worker_call`; the qualification
comparison (§8.2) is unaffected because the policy projection is unchanged. A
route override that changes model, provider or decoding parameters is
rejected at append: that is a new qualification, not a route.

## 9. Proposed dx issue — NOT filed, NOT an authorized change

Unchanged: `dx run` records the manifest's canonical digest in the bundle and
`dx doctor` prints it (`artifacts/manifest.sha256`, a `manifest_digest`
check). Two further dx-side items this contract would need, **also proposed
only**: the `.msg` fields and `task_head` staleness check of §4.3–4.4, and
the override-trailer rejection of §7.3. Filing is cwe's call, after AskPS #24.

## 10. Adversarial acceptance cases

| # | Case | Expected outcome | Clause |
|---|---|---|---|
| A1 | A process on the Mac appends `validate human_approve` without a registered key | `verify_chain` fails; `run_all` refuses the ledger | §4.4 |
| A2 | Replay: lifecycle X's VALIDATE hash in a payload for lifecycle Y | `prepare_approval` refuses (lifecycle/exec mismatch); `dx merge` refuses | §4.3 |
| A3 | ACP ledger forked after dx referenced it | verifier step 3: `acp_head` not an ancestor → every later reference rejected; no `done` | §3.1 |
| A4 | Duplicate ADMITTED for one `exec_id` (any cause) | impossible under `AdmitLock`+scan; if observed, `violation:duplicate_admission`, human resolves | §5 |
| A5 | ACP's own git path on a governed checkout without an override row | refused at #0; if forced, dx merge refuses the inline candidate; no override can land it | §7 |
| A6 | Schema or prompt file edited after binding | next phase start: digest ≠ bound receipt → `refused:qualification` | §8.2 |
| A7 | Box manifest changed under D-11 mid-lifecycle | admission refuses (receipt's expected digest, once §9 lands); until then CODE refused post-hoc at 8k | §4.2, §8 |
| A8 | `owner_waiver` naming a dx row hash | waiver validator refuses: finding id must be an ACP review finding | §2 |
| A9 | dx gate REDLINE, then VALIDATE approve attempted | gate never opened; `halted:external` terminal | §6 |
| A10 | dx exit 4, then CODE rerun | ACP preflight refuses; bridge refuses admission; rows each time | §6 |
| A11 | `ts` manipulated | ordering by protocol and references; `ts` informational | §3.1 |
| A12 | Override lifecycle tries to open a dx task | admission refuses (#0 `override=true` in the authorization's lifecycle) | §7 |
| A13 | Keyholder signs an ACP-driven candidate with a payload lacking `acp_*`/`exec_id` | `prepare_approval` refuses to build; hand-built payload fails `dx merge` | §4.3 |
| A14 | One person is ACP owner and dx keyholder | permitted; two signatures over two payloads; tier records the exception | §3.3 |
| A15 | **Copied valid references, altered task/base/scope/brief/identity** (reviewer blocker 1) | §4.2 step 1 fails (signature over the altered bytes) or step 2 fails (binding vs observed HEAD/scope/identity); refused **before** ADMITTED; a verbatim copy returns the existing task id and writes nothing | §4.1–4.2, §5 |
| A16 | `validation.md` edited after VALIDATE, before signing | VALIDATE row binds the artifact sha; prepare re-hashes and refuses | §4.3 |
| A17 | SIGNED then merge I/O failure | truthful SIGNED-without-MERGED; human corrects; `done` waits | §6 |
| A18 | New `config_qualified` while a lifecycle runs | running lifecycle unaffected; only later lifecycles bind it | §8.2 |
| A19 | Governance class unreadable at #0 | `governed` assumed; own git path refused | §7 |
| A20 | `done` written while a dx task is open | reconcile flags: no `dx_merged` and no `landing=none` | §3.3 |
| A21 | **Two legitimate tasks in one CODE phase** (reviewer blocker 2) | two `exec_id`s → two authorizations, two ADMITTED, two adoptions; dependency order sets task 2's base to task 1's candidate; two SIGNED/MERGED in order | §3.2, §5 |
| A22 | **Concurrent duplicate submissions** of one `exec_id` (bridge and CLI at once) | `AdmitLock` serialises; the first writes ADMITTED, the second scans, finds it, returns the same task id; one row | §5 |
| A23 | **Override writes to the base branch** | the governed checkout is never the working tree; ref updates from the clone are refused by the guard; the ref digest at `done` must equal #0's, else `done` refuses; a trailer-bearing commit reaching a candidate is refused by dx | §7 |
| A24 | **Ledger head moves while Chris signs** (ACP: a reconcile or waiver row lands; dx: a REDLINE lands on the task) | append refuses the stale payload with the reason; the signed file is not modified; a new payload is prepared against the new state | §4.4 |
| A25 | Route override that also changes the model | rejected at append as a qualification change, not a route | §8.3 |
| A26 | Launch authorization reused for a second attempt after a rework | `exec_id` includes `attempt`; the old authorization's `base_sha` no longer matches (predecessor candidate rule) → `dx.admit` refusal; a new 4k is required | §3.2, §4.2 |
| A27 | Authorization signed by a registered `approve` key that lacks the `authorize_launch` role | §4.2 step 1 fails: key role mismatch | §4.4 |

## 11. Open for the owner — after this revision is accepted, not before

1. §4.4 keys: Chris's dx GPG key registered in ACP for `approve`/`authorize_launch`/`qualify`, or separate keys per role.
2. §7: psguard scope for the disposable-clone path on the box, or overrides executed only on the Mac's clone.
3. §4.2: launch path for ACP-driven tasks — bridge with `authorization`, or CLI over ssh; both verify the same signed row.
4. §8.1: expected dx manifest digest recorded as `unrecorded` until §9 lands, or the receipt waits for it.
