# Integration authority contract v6 — attempt identity, consumption, stage dependencies — PROPOSED

Status: **provisional planning baseline, not a frozen correctness claim;
nothing is authorized.** v6 = v3 + v4 + v5 + the corrections C6–C8 and the
re-cut stage plan §P′. Reviewer's points: two attempt-id formulas; an
authorization is not an executed attempt; consumption must survive cleanup;
stage dependencies and the one-repository rule.

## C6. One attempt-id derivation (replaces v5 C1 and the `new_run_attempt_id` field of C3)

`run_attempt_id = sha256(exec_id ‖ hash(authorizing_row))`, where the
authorizing row is the `launch_authorized` row (first attempt) or the
`recovery_authorized` row (each recovery). Computed by both sides **after**
the authorizing row is appended, from its hash; carried nowhere before that.
`recovery_authorized` therefore drops `new_run_attempt_id`; its own hash is
the identity of the attempt it authorizes. The receipt's other fields stand
(`exec_id`, `lifecycle_id`, `attempt`, `failed_run_attempt_id`, `failed_state`,
`failed_bundle_sha256`, `resolution`, `acp_head`, `prev_hash`, `by`, `sig`).

## C7. Authorized, claimed, completed (replaces the "latest attempt" rule of v5 C2/C3)

Three distinct facts about an attempt:

- **authorized**: its authorizing row exists in ACP's ledger;
- **claimed**: a durable claim fact in dx names that row's hash (C8);
- **completed**: dx holds a completion fact for its `run_attempt_id` — an
  EXECUTED row, or a bundle with a terminal exit (`FAILED`/`PARKED`), or a
  gate REDLINE.

Rules: writing an authorization (first or recovery) changes nothing in dx and
never replaces the failure it recovers; "the latest attempt" for state
derivation and for a receipt's `failed_run_attempt_id` means the **latest
claimed** attempt, by the order of dx's claim facts, never the latest
authorized; an authorized-but-unclaimed attempt is pending and is the only
kind a claim may consume; of several pending receipts only the latest is
usable (supersession) and it must still name the latest claimed attempt and
its true derived state. A claim is refused when no pending authorization
exists, when the pending one is superseded or revoked, or when the latest
claimed attempt is not in a state the receipt names.

## C8. Durable consumption fact (replaces v5 C3 check 3 and the lock/queue reliance)

The claim's first act, under `RUN_LOCK` and before any branch or queue write,
is a **dx ledger row**: `action=EVIDENCE`, `task_id`, `sha=<base>`, evidence
`kind=claim exec_id=… run_attempt_id=… authorizing_row=<hash>
acp_head_at_claim=<hash> host=… start=…`. The ledger is append-only and
hash-chained, so neither queue loss nor lock removal nor bundle cleanup can
make the authorizing row reusable: consumption = "a claim row names this
authorizing row's hash", checked by scanning dx's own ledger. The same runner
that writes EXECUTED writes this row (RL-008 unchanged: a human-launched
runner appends). State derivation (v5 C2) gains: a claim row for attempt A
with no completion fact and no live pid → `STRAY`/`UNRESOLVED`, never
`ADMITTED`; a claim row with a completion fact → that state; ADMITTED with no
claim row → `ADMITTED`.

## C9. Cases added

| # | Case | Expected outcome | Clause |
|---|---|---|---|
| A50 | Receipt written, never claimed; a second receipt written | both pending; only the latest usable; neither changes the derived state (`FAILED` stays) | C7 |
| A51 | Receipt consumed, then queue deleted and lock removed by cleanup | the claim row remains; the receipt hash is found consumed; re-use refused | C8 |
| A52 | Two receipts name different "latest" attempts | the one that names the latest *claimed* attempt is usable only if it is also the latest receipt; otherwise refused | C7 |
| A53 | Claim row written, process dies before the branch | derived `STRAY` from the claim row with no completion and no pid; a new receipt is required, naming this attempt and `STRAY` | C8 |

## §P′. Stage plan, re-cut: one repository per increment, producer before consumer

Compatibility gate (every consumer stage): the consumer merges only after its
producer's release is tagged, pinned on the box under D-11 and read back; the
consumer **refuses** (never falls back) when the producer feature is absent,
checking `dx --version` or the feature's presence explicitly.

| Stage | Repo | Content | After | Gate / owner choice |
|---|---|---|---|---|
| S3 | dx | manifest-digest evidence (separate spec, `dx-s3-manifest-digest-spec-20261012-PROPOSED.md`) | — | standalone; useful alone |
| S0 | ACP | key registry, signed human rows, stale-head refusal | — | choice #1 |
| S1 | ACP | evidence snapshot manifest, immutable-prefix entries | S0 | — |
| S2 | ACP | `lifecycle bound` first row; receipts; route overrides | S0 | choice #5 |
| S4a | dx | `AdmitLock` primitive (ledger_writer); `queue_sha256` helper; rebuild rule | — | — |
| S4b | AskPS | admit script: full queue content in evidence, lock, idempotent lookup with rebuild | S4a released + pinned | refuses on dx < S4a |
| S5 | dx | `RUN_LOCK`; `run_attempt_id`; claim EVIDENCE row (C8); derived state (v5 C2, C8); claim refusal; release | S4a | — |
| S6a | ops | read-only accounts and keys, both directions; D-11 proposals for the box side | — | choice #4 |
| S6b | dx | ACP ledger reader (verify chain + signatures over the read path) as a library, with tests against fixtures; unreachable → refuse | S0 (format), S6a | — |
| S7a | ACP | `exec_id`; `launch_authorized`/`launch_revoked`/`recovery_authorized` rows and payloads (C6); no dx calls; tested with a stub | S0 | choice #3 (shape of the launch) |
| S8a | AskPS + dx (two PRs: dx `--authorization` resolution via S6b; AskPS bridge `authorization` field) | admission resolution (v3 §5.2) | S6b, S7a, S4b | AskPS part refuses on dx < S8a-dx |
| S8b | dx | claim-time revalidation, cancellation boundary (R4), recovery consumption (C7/C8) | S5, S6b, S8a-dx | — |
| S7b | ACP | `code` worker path `dx`: adopt / task complete / external refusals | S8a, S8b | — |
| S9 | dx | `dx integrate`: `integration_base`, `tree` | S5 | — |
| S10a | dx | `dx merge`: payload parsing, integration-base and tree equality, VALIDATE resolution and evidence verification via S6b, `task_head` | S1, S6b, S9 | — |
| S10b | AskPS | `prepare_approval.py`: payload fields, resolution and verification (same library) | S10a released + pinned | refuses on dx < S10a |
| S11 | ACP | override principal and isolation | S2 | choice #2; optional |
| S12 | box | proving lifecycle, read independently | S7b, S8b, S10b | — |

S3, S4a, S5 and S6b are dx-only and change nothing for the existing bridge
path. S0–S2 and S7a are ACP-only. The first cross-ledger write is S7b.
