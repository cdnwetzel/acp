# Integration authority contract v5 — state-machine correction + staged plan — PROPOSED

Status: **proposed; nothing is authorized** — no implementation, no issue
filing, no commit, no deployment. v5 = v3 + v4 + the corrections below (C1–C4)
and a staged implementation plan (§P). The contract stops expanding here;
later changes are increments reviewed on their own. Reviewer's remaining
blocker: durable failure/recovery identity (RELEASED_FAILED unhandled by the
claim; queue reconstruction resetting to ADMITTED; `recovery_authorized`
without payload, role, failed-attempt identity or consumption rule). Pins:
the envelope's immutable prefix boundary; INTEGRATE's own revocation at
landing.

## C1. Run-attempt identity (adds to v4 R4)

`exec_id` stays stable per unit. Every execution of it has a
**`run_attempt_id`**:

- first run: `sha256(exec_id ‖ hash(launch_authorized row))`;
- each recovery: `sha256(exec_id ‖ hash(recovery_authorized row))`.

`run_attempt_id` is written into `RUN_LOCK`, the queue file, the bundle
(`manifest.json` and the bundle directory name suffix), the candidate tag's
annotation and the EXECUTED evidence. Two runs of one `exec_id` are therefore
distinguishable by durable facts alone, and a recovery receipt is bound to the
attempt it recovers.

## C2. Durable state, derived — never a reset (replaces v4 R3's `run_state` row and R4 step 1)

The queue file's `run_state` is a **cache**. The state of an `exec_id` is
**derived from durable facts** on the box and in the dx ledger, in this
order, whenever a claim is evaluated or a queue file is rebuilt:

| Durable facts for `exec_id` (any `run_attempt_id`) | Derived state |
|---|---|
| EXECUTED row for the latest `run_attempt_id` | `EXECUTED` (absorbing; a claim returns the result) |
| gate REDLINE row | `GATE_REDLINE` (terminal) |
| `RUN_LOCK` naming `exec_id`, or `task/<id>` branch exists, with a live pid recorded | `CLAIMED` (refuse: held) |
| `RUN_LOCK` or branch exists, no live pid | `STRAY` (refuse; `dx doctor` names it; a person returns the checkout and records it) |
| bundle for the latest attempt with `branch.json.restored=false` | `PARKED` (refuse without recovery) |
| bundle for the latest attempt with exit ≠ 0 and no EXECUTED for that attempt | `FAILED` (refuse without recovery) |
| bundle present but unreadable, or lock/branch/bundle facts that contradict each other (e.g. a lock for attempt A and a bundle for attempt B with no release) | `UNRESOLVED` (refuse; only a person can resolve, via a recovery receipt whose `resolution` names what was found) |
| ADMITTED row and **no** other fact | `ADMITTED` (runnable, subject to R4 steps 2–4) |

Rules: a rebuilt queue file carries the derived state, never `ADMITTED` by
default; `RELEASED_FAILED` / `RELEASED_PARKED` are not states of their own —
release clears the lock and branch, and the bundle keeps the attempt
`FAILED`/`PARKED` until a recovery receipt is consumed; the claim's refusal
check is "derived state ∉ {`ADMITTED`, `EXECUTED`} → refuse", so every
failure, park, stray and ambiguity fails closed by construction; an ambiguous
crash yields `UNRESOLVED`, never a runnable task. "Latest attempt" = the
highest `run_attempt_id` by its creating row's position in ACP's ledger
(resolved over the read path), with the first run's authorization as attempt 0.

Crash windows inside the claim sequence (R4 step 4, lock → queue → branch):
lock written, queue not → `CLAIMED`/`STRAY` by the lock; lock and queue
written, branch not → `STRAY` (no pid) and the person removes the lock;
branch created, run started, crash → `STRAY`; run finished, bundle written,
release not → `FAILED`/`PARKED`/`EXECUTED` by the bundle and row, the lock
removed by the person's recorded step; none of these derive `ADMITTED`.

## C3. `recovery_authorized` (adds to v4 R4)

An ACP row, signed by a key holding the **`recover`** role (registered like
the others; the owner may give one key several roles). Payload (canonical row
without `hash`/`sig`, with `prev_hash`): `exec_id`, `lifecycle_id`,
`attempt` (ACP code attempt), `failed_run_attempt_id`, `failed_state`
(`FAILED` | `PARKED` | `STRAY` | `UNRESOLVED`), `failed_bundle_sha256` (the
bundle manifest's digest, or `none` for a stray with no bundle),
`resolution` (what the person did and found — free text, bounded),
`new_run_attempt_id` (= `sha256(exec_id ‖ failed_run_attempt_id ‖
prev_hash)`, so it is fixed before signing and unique per receipt),
`acp_head`, `by`, `sig`.

Resolution at the claim (over the read path, under `RUN_LOCK`):

1. the row exists, verifies, is signed by a `recover` key, and names this
   `exec_id` and the lifecycle's current attempt;
2. `failed_run_attempt_id` **is the latest attempt** (C2) and its derived
   state equals `failed_state`; `failed_bundle_sha256` equals the bundle on
   disk (or `none` and no bundle exists);
3. **single use**: no durable fact (lock, queue, bundle, EXECUTED) anywhere
   names `new_run_attempt_id`; the claim writes it into `RUN_LOCK` and the
   queue file as its first act, so a second claim naming the same receipt
   finds the fact and is refused "recovery consumed";
4. the receipt is the latest `recovery_authorized` for this `exec_id` (a
   newer one supersedes), and no `launch_revoked`/`lifecycle cancelled`
   follows it.

A receipt therefore authorizes exactly one new attempt against exactly one
identified failure; it cannot be replayed, cannot cover a later failure, and
cannot be used after a newer receipt or a revocation.

## C4. Two acceptance pins (adds to v4 R5)

- **Immutable prefix of append-only artifacts.** For `envelope.jsonl` (and any
  other append-only file in the evidence manifest) the manifest entry records
  `records=N`, `bytes=B`, `prefix_sha256` over exactly the first `B` bytes,
  and `last_record_hash` (the sidecar chain head at the gate record).
  Verification hashes exactly `B` bytes and checks record `N`'s hash; later
  legitimate appends are outside the boundary and are not drift. A file
  shorter than `B`, or whose first `B` bytes differ, is drift.
- **INTEGRATE's own revocation.** R5 step 3 also requires: the INTEGRATE
  `exec_id` has no `launch_revoked` later than its `acp_head_at_claim`; its
  `launch_authorized` is the latest for that `exec_id`; and the lifecycle's
  current attempt is the one the integration belongs to. A revoked or
  superseded integration cannot be signed or merged.

## C5. Cases added

| # | Case | Expected outcome | Clause |
|---|---|---|---|
| A42 | **Failure after release**: run fails, lock and branch released, a second caller arrives | derived state `FAILED` (bundle, no EXECUTED) → refused without a receipt | C2 |
| A43 | **Queue loss after failure**: queue file deleted after a failed run | rebuild derives `FAILED` from the bundle, not `ADMITTED`; claim refused | C2 |
| A44 | **Recovery-receipt replay**: the same receipt presented for a second claim | `new_run_attempt_id` already present in durable facts → "recovery consumed" | C3 |
| A45 | **Crash between lock, queue and branch updates** (each ordering) | `CLAIMED`/`STRAY`/`UNRESOLVED` as C2 derives; never `ADMITTED`; a person resolves with a receipt naming what was found | C2 |
| A46 | **Envelope appended after VALIDATE** (reconcile or later gate records) | prefix of `B` bytes unchanged → not drift; verification passes | C4 |
| A47 | **INTEGRATE revoked after its claim**, tasks intact | R5 refuses at prepare and at merge; a new `INTEGRATE` authorization is required | C4 |
| A48 | Receipt names an older failed attempt after a newer failure | C3 check 2 fails (not the latest attempt) → refused | C3 |
| A49 | Receipt signed by an `approve` key without `recover` | C3 check 1 fails | C3 |

## §P. Staged implementation plan — bounded; nothing here is authorized

Principles: each stage is one PR in one repository, reviewed by the other
lane (ACP: Chris's ACP agents; dx and AskPS: Claude authors, Kimi reviews,
cwe merges and tags; the box: D-11 proposal, backup, read-back); each stage
is useful alone and leaves every existing path working; no stage depends on
an owner decision it does not name; dx issues are filed by cwe when the
stage that needs them is scheduled, not before.

| Stage | Repo | Content | Depends on | Owner decision it needs | Done when |
|---|---|---|---|---|---|
| S0 | ACP | `key_registered` rows with roles; signed `human_*`/`owner_waiver` rows; prepare→sign→append with stale-head refusal; `verify_chain` verifies signatures (v3 §7.1, §7.3) | — | #1 keys | suite green; a forged approve row fails the chain |
| S1 | ACP | evidence snapshot manifest at VALIDATE with `evidence_sha256`; immutable-prefix entries (R5, C4) | S0 | — | drift and legitimate appends distinguished by tests |
| S2 | ACP | `lifecycle bound` as first row; `config_qualified` receipts; per-phase digest comparison; `route_override` (v3 §10) | S0 | #5 `unrecorded` | A6, A18, A25 as tests |
| S3 | dx | manifest digest in the bundle + `dx doctor` line (v3 §11.1) | — | — | bundle check present; doctor prints it |
| S4 | dx + AskPS | ADMITTED evidence carries the full queue content + `queue_sha256`; `AdmitLock`; idempotent lookup with queue rebuild (R2, R3) | — | — | A31 as a test; bridge selftest green |
| S5 | dx | `RUN_LOCK`; `run_attempt_id`; derived state (C2); claim refusal on derived state; release semantics (R4 without ACP revalidation) | S4 | — | A38, A42, A43, A45 as tests |
| S6 | ops (both hosts) | the read-only read paths in both directions (v3 §3.2): accounts, keys, jump route; D-11 proposals for the box side | — | #4 read-path accounts | each side can verify the other's chain live; unreachable → refuse, tested |
| S7 | ACP | `exec_id`; `launch_authorized`, `launch_revoked`, `recovery_authorized` rows and payloads (v3 §5.1, C3); `code` worker path `dx`: adopt / task complete / external refusals (v3 §4.1, §8) | S0, S6 | #3 launch path | a lifecycle drives one dx task on a sandbox copy of the pilot |
| S8 | dx + AskPS | admission resolution of authority (v3 §5.2); claim-time revalidation and cancellation boundary (R4); recovery-receipt consumption (C3) | S5, S6, S7 | — | A15, A29, A39, A44, A48 as tests |
| S9 | dx | `dx integrate` with `integration_base` and `tree` (v3 §4.2, R1) | S5 | — | A33, A37 as tests |
| S10 | dx + AskPS | `prepare_approval` / `dx merge`: payload fields, VALIDATE resolution, evidence verification, integration-base and tree equality, INTEGRATE revocation (R1, R5, C4) | S1, S6, S9 | — | A16, A32, A40, A47 as tests |
| S11 | ACP | override principal and isolation (v3 §9); protected-ref audit | S2 | #2 override principal | A23 as a test; optional, only if overrides are wanted |
| S12 | box | proving lifecycle: two tasks, integration, VALIDATE, SIGNED, MERGED, `done`; read independently by the other lane | S8–S10 | — | the §4 sequence observed in both ledgers with every reference resolving |

Increments S3, S4 and S5 touch dx only and change nothing for the existing
bridge path, so they can start first and be reviewed on their own. S0–S2 are
ACP-internal. Nothing before S7 writes a cross-ledger reference. The owner's
five choices (v3 §13) gate S0, S2, S6, S7 and S11 respectively and can be
taken one at a time as those stages are scheduled.
