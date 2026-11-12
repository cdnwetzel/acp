# Integration authority contract v1 — ACP × dx on the opti3090 executor — PROPOSED

Status: **proposed; nothing is authorized** — no implementation, no issue
filing, no commit, no deployment. Supersedes the v0 draft of the same day
(kept for history). Author: the AskPS Claude lane, 2026-10-12, on the
owner's direction after the ACP reviewers' read of v0. Decider: Chris, for
both systems. The findings it answers are in `acp-dx-authority-map-20261012.md`.

Scope: one change, built by the box's executor role (pxx under psguard, dx
0.23.0 as ledger and gate, task branches), driven by one ACP lifecycle.
*Governed repo*: a repository in the box's executor scope (psguard `roles.json`
pxx scope, the same list the dx manifest's approval section reads). *Sandbox*:
a repository on the box that is not in that list.

## 1. Definitions

- **Attribution**: what a row says about who acted. **Authentication**: proof
  that the named person acted, a signature by a key the ledger registered,
  verified when the row is read. Authentication implies attribution.
- **Completion**: a machine fact (ACP `complete`, envelope `gate pass`; dx
  EXECUTED, pxx exit 0). **Evidence acceptance**: a person's decision that a
  lifecycle's evidence is sufficient and the work meets its criteria (ACP
  VALIDATE `human_approve`). **Landing authorization**: an authenticated
  decision that a candidate may land in a governed repo (dx SIGNED).
  **Landing**: the candidate is on the base branch (dx MERGED). A sandbox has
  no landing.
- **Qualification receipt**: a ledger row naming the digests of every
  configuration a lifecycle's results depend on. A lifecycle is **bound** to
  exactly one receipt at its start and stays bound until it ends.
- **Reference**: a field in a row naming a row of the other ledger by hash,
  plus the other ledger's head hash observed at the time of writing (§3).
- **External refusal**: a ledgered event recording that the other system, or
  an enforcement layer under it (psguard, git), refused this system's request.

## 2. Authority: one writer of record per decision

| Decision | Writer of record | Row carries | The other ledger's reference |
|---|---|---|---|
| Intent, criteria | ACP INTAKE `human_approve` (authenticated, §4) | artifact sha, reason, `by`, `sig` | — |
| Tasks, scopes | ACP PLAN `human_approve` (authenticated) | as above | dx ADMITTED evidence: `acp_plan=<hash>` |
| Qualification | ACP `config_qualified` (owner, authenticated); dx: the manifest digest in the bundle (**proposed dx issue, §9**) | digest set | ACP `lifecycle bound` names both; dx bundle carries the manifest digest |
| Where a worker may write | psguard `roles.json` (blessed, enforced) | integrity manifest | ACP plan scope ⊆ role scope; a psguard denial is an external refusal, never a model failure |
| A run was launched by a human | dx ADMITTED | `author_human`, `author_seat`, base on the base branch, intent sha, `acp_*` refs | ACP CODE adopts it by the reference that names ACP's own `code started` row (§3.2) |
| A candidate exists | dx EXECUTED + `candidate/<id>` tag + bundle | sha pinned by tag, `branch.json`, `PXX_SESSION_ID`, (proposed) manifest digest | ACP `diff/manifest.json`: `{candidate_sha, candidate_tag, dx_executed, dx_head, bundle_sha}`; ACP writes no git objects in a governed repo |
| Tests, review, verification | ACP artifacts; dx `result.tests` / `result.review` | strict parsers; receipts | cited by sha; evidence on both sides, acceptance on neither |
| Evidence acceptance | ACP VALIDATE `human_approve` (authenticated) | `dx_executed`, `dx_head`, artifact sha | named in the dx signing payload (§4.2) |
| Landing authorization | dx SIGNED (keyholder GPG, tier) | signature over the payload of §4.2, which names the ACP VALIDATE row | ACP `done` names MERGED, not SIGNED |
| Landing | dx MERGED + EVIDENCE | merge commit | ACP `lifecycle done`: `landing=dx`, `dx_merged=<hash>` |
| Exceptions | dx: reviewer REDLINE/INCOMPLETE, gate REDLINE (unwaivable), `--force`, `--allow-already-on-branch`. ACP: `owner_waiver` on an ACP REVIEW finding; `sandbox_override` (§7) | as each defines | an ACP waiver names only an ACP finding hash; a dx gate REDLINE halts the ACP lifecycle (§5) |
| Recovery | dx exit 4 `needs-checkout`; ACP `external_refusal` + operator resume | dx's message verbatim (bounded) | ACP CODE preflight is `dx doctor` posture ✅ (§6) |

Invariants:

1. One writer of record per decision; the other system references, never restates, and never imports the other ledger.
2. Completion rows never carry acceptance semantics in either direction.
3. Evidence acceptance (VALIDATE) precedes landing authorization (SIGNED) precedes landing (MERGED) for a governed repo; a lifecycle whose VALIDATE is not named by a SIGNED payload has not authorized anything.
4. Every human decision row in either ledger is authenticated. dx already is for SIGNED; ACP's human rows become so (§4.1); dx ADMITTED inherits authentication from the signed ACP PLAN row it names (§3.2).
5. ACP writes no git objects in a governed repo. dx owns branches, tags, commits and merges there. The only exception is a lifecycle-bound, authenticated `sandbox_override`, and such a lifecycle can never land (§7).
6. A gate-written dx REDLINE is unwaivable on both sides and halts the ACP lifecycle.
7. A run is qualified only under the receipt its lifecycle is bound to. "Latest receipt" is never consulted at run time.
8. Nothing is retried automatically across the seam; every refusal is a row, and resume is an operator act that adopts what exists and writes nothing twice (§6).

## 3. Chronological cross-ledger linkage

### 3.1 The reference and what it proves

A reference written into ledger L1 at row A naming ledger L2 is the pair
`<L2>_<row>=<hash of row B>` and `<L2>_head=<hash of L2's last row H as read
when A was written>`, with B at or before H. Both ledgers are hash chains whose
row hashes cover `prev_hash`, so a row hash names a row **and its entire
prefix**.

What a reference proves (happens-before, not wall clock):

- B and everything before it in L2 existed, with that content, before A was
  appended to L1. Forward references are impossible: a hash that does not yet
  exist cannot be written.
- With H: L2's state as the writer saw it. On verification, H must be an
  ancestor of L2's current head (anti-rollback, the check ACP's standby already
  makes for its own snapshots); if it is not, L2 was forked or rewritten after
  A was written, and A's reference is rejected.
- Mutual references give a partial order: if A names B and a later L2 row C
  names A, then B < A < C. The union of both chains and all references must be
  acyclic; a cycle can only arise from a forged hash and is a verification
  failure.

What it does not prove: wall-clock time (`ts` is informational on both sides),
and that nothing was appended to L2 between H and the next reference. A reader
wanting "nothing happened in between" compares consecutive `_head` values.

Verification procedure for one lifecycle: collect every row with references
on both sides; resolve each `_row` and `_head` in the named ledger; check
ancestry of each `_head`; check the expected sequence in §3.2 and §3.3 by
reference edges only; any unresolved hash, non-ancestor head, missing
mandatory reference or duplicate adoption is a contract violation, reported by
ACP's `reconcile()` (extended with the cross-ledger section) and readable by
AskPS's review surface.

### 3.2 ADMITTED and CODE, reconciled

v0 left ACP `code started` unable to name the dx task. v1 closes the loop in
both directions:

| # | Ledger | Row | Mandatory references |
|---|---|---|---|
| 1 | ACP | `intake human_approve` (signed) | — |
| 2 | ACP | `plan human_approve` (signed) | — |
| 3 | ACP | `lifecycle bound` (§8: names the qualification receipt) | `config_qualified` row hash (same ledger) |
| 4 | ACP | `code started` | — |
| 5 | dx | ADMITTED | `acp_lifecycle`, `acp_plan=#2`, `acp_code_started=#4`, `acp_head`, `acp_task=TASK-n` |
| 6 | dx | EXECUTED (+ tag), or gate REDLINE, or exit ≠ 0 with no row | — |
| 7 | ACP | `code adopted` (one per dx task, written when ACP first reads #5) | `dx_admitted=#5`, `dx_head` |
| 8 | ACP | `code complete` with `diff/manifest.json`; or `external_refusal` (§5) | `dx_executed=#6`, `dx_head`, candidate tag, bundle sha, (proposed) manifest digest |

Rules: #5 names #4, so a dx task belongs to exactly one ACP CODE attempt, and
ACP can find its own task by searching dx for an ADMITTED whose evidence names
#4. #7 is the adoption row; a second ADMITTED naming the same #4 is a
violation (§6, §10 A4). The dx launch identity is the human who signed #2;
ADMITTED is thereby authenticated by reference, which the bridge's bearer
token cannot provide on its own. Rework: a new ACP attempt writes a new #4; the
new dx task's base is the predecessor's candidate (AskPS #23 rule) and its
ADMITTED also names `dx_predecessor=<old ADMITTED hash>` and the ACP row that
sent the work back.

### 3.3 VALIDATE and SIGNED, reconciled

v0 offered two orders. v1 fixes one: **VALIDATE, then SIGNED, then MERGED,
then `done`.** VALIDATE is evidence acceptance by the ACP owner; SIGNED is
landing authorization by a dx keyholder, and its signed payload names the
VALIDATE row (§4.2), so a keyholder cannot authorize landing of ACP-driven work
the owner has not accepted, and the owner's acceptance cannot be read as
authorization to land.

| # | Ledger | Row | Mandatory references |
|---|---|---|---|
| 9 | ACP | review / test / verify rows | artifact shas; may cite the dx bundle sha |
| 10 | dx | REDLINE / INCOMPLETE by a human reviewer (optional) | notes may cite #9 hashes |
| 11 | ACP | `validate human_approve` (signed) | `dx_executed=#6`, `dx_head` |
| 12 | dx | SIGNED | payload (§4.2) names `acp_validate=#11`, `acp_head`; dx records the payload digest in the row's evidence |
| 13 | dx | MERGED + EVIDENCE | — |
| 14 | ACP | `lifecycle done` | `landing=dx`, `dx_merged=#13`, `dx_head`; or `landing=none` with the reason (sandbox, override, abandoned) |

When Chris is both the ACP owner and the dx keyholder, #11 and #12 are two
signatures by one person over two different payloads; dx's tier records the
single-reviewer exception as it does today. ACP `done` without #13 must say
`landing=none`; ACP `done` is never written while a dx task of the lifecycle
is open.

## 4. Signing payloads

### 4.1 ACP human rows
`human_approve`, `human_deny`, `owner_waiver`, `sandbox_override`,
`config_qualified`, `lifecycle bound` carry `by` (attribution) and `sig`. The
signed payload is the canonical JSON of the row **without** `hash` and `sig`
and **with** `prev_hash`, so a signature binds the decision to the ledger
position it was made at and cannot be replayed at another position. Key
registration: a `key_registered` row (fingerprint, holder, role) at ledger
genesis or signed by an already-registered key; `verify_chain` verifies every
`sig` against the registered keys and fails the chain on a missing or invalid
signature for any of the row types above. Whether the key is Chris's dx GPG
key or a separate one is the owner's choice (§11).

### 4.2 dx SIGNED payload (the `.msg` the keyholder signs)
Today: task id, candidate sha, approval role. Proposed: the same, plus one
line per reference: `acp_lifecycle=<id>`, `acp_validate=<#11 hash>`,
`acp_head=<hash>`. `prepare_approval.py` includes them when the task's queue
file carries `acp_lifecycle` (written at admission from the validated
`external_ref`), and refuses to prepare a message without them for such a
task. `dx merge` verifies the signature as today and additionally checks that
the payload's `acp_lifecycle` equals the queue file's; the payload digest goes
into the SIGNED row's evidence. No ledger schema change.

### 4.3 dx ADMITTED reference carrier
The admit script gains a validated `external_ref` argument (pattern:
`acp:<lifecycle id>:<plan hash>:<code_started hash>:<head hash>`), written into
`evidence` as `acp_*` parts and into the queue file. The bridge's `/submit`
accepts the same field, pattern-checked, never free text from chat. Validity
of the hashes is ACP's check at adoption (#7), not the bridge's.

## 5. External refusal events

Written by the system that was refused, immediately, before any other row of
that phase. Fields: `source` (`dx.run`, `dx.gate`, `dx.merge`, `dx.bridge`,
`psguard`, `git`, `acp.preflight`, `acp.adopt`), `code` (the exit code or row
action), `message` (verbatim, bounded), the other ledger's row hash when one
exists, and `terminal` (bool). Never retried automatically.

| Refusal | ACP row | Effect on the lifecycle |
|---|---|---|
| bridge/admission refused (pilot parked, dirty, inline manifest) | `external_refusal source=dx.bridge terminal=false` | CODE halts; resume after `dx doctor` ✅ |
| `dx run` exit 1/2 (refused before pxx) | `external_refusal source=dx.run` | CODE halts; operator resume |
| `dx run` exit 3 (task failed, no candidate) | `worker_failed` (as today) + `dx_task` | rework attempt |
| `dx run` exit 4 (parked) | `external_refusal source=dx.run code=4 terminal=false` | CODE halts until a person returns the checkout; §6 |
| psguard denial inside the run | `external_refusal source=psguard` with the audit session id | not a model failure; scope question for the owner |
| dx gate REDLINE (control-plane) | `external_refusal source=dx.gate terminal=true` | lifecycle ends `halted:external`; VALIDATE never opens; `done` is never written |
| dx reviewer REDLINE/INCOMPLETE | `external_refusal source=dx.review terminal=false` | rework attempt (new #4) |
| `dx merge` pre-check refusal (conflict, base moved) | `external_refusal source=dx.merge terminal=false` | rework at the current base |
| ACP refuses after dx ADMITTED exists (adoption fails, preflight fails) | ACP `external_refusal source=acp.adopt`; **dx side**: a human writes ABANDONED naming the ACP row | dx task closed by a person, never by ACP |

## 6. Crash and resume

Principle: resume reads both ledgers, adopts what exists, writes nothing twice,
and halts on ambiguity. Windows, in lifecycle order:

| Crash between | On resume |
|---|---|
| #4 `code started` and dx ADMITTED | no dx task names #4 → CODE runs again from #4 (a new `code started` is not written; the attempt is the same) |
| dx ADMITTED and ACP `code adopted` | search dx for ADMITTED naming #4: exactly one → write #7 and continue; none → as above; more than one → halt `violation:duplicate_admission`, human resolves (ABANDON the extras) |
| ACP `code adopted` and dx EXECUTED (ACP died while the box ran) | read the dx task: EXECUTED exists → continue to #8; the bridge reports the job still running → wait or halt, never a second launch; exit 4 recorded → `external_refusal` code 4; no row and no job → `worker_failed`, operator decides |
| dx process crash mid-run | dx leaves the pilot parked (exit 4 or a stray `task/*` branch); ACP's next preflight (`dx doctor`) refuses; the person returns the checkout; ACP resumes at the adoption row |
| #11 VALIDATE and dx SIGNED | nothing to repair; SIGNED is a human act |
| dx SIGNED and MERGED (dx I/O failure after SIGNED) | dx's truthful state is SIGNED without MERGED, corrected by a human on the dx record (RL-009); ACP `done` waits |
| dx MERGED and ACP `done` | ACP reads MERGED for the task → writes #14 with the reference |
| ACP ledger lost, dx intact | ACP's own standby/receipt restoration; every dx row naming ACP hashes becomes a cross-check that the restored ACP ledger is the one dx saw (ancestry of each `acp_head`) |

The runner's existing rules stay: a done lifecycle refuses a second run; a
deny is terminal; `gate_open` is repaired on resume.

## 7. Sandbox override handling

- Governance class is **read, never declared**: at `lifecycle bound` (#3) ACP
  records the target repo path and whether it is in the box's executor scope,
  obtained from the box (a read of the executor's declaration via `dx doctor`
  or the bridge's read surface), as `governance=governed|sandbox` with the
  declaration's digest. Unobtainable → `governed` (fail closed).
- A sandbox lifecycle uses ACP's own pxx path (commits on the sandbox branch)
  and ends with `landing=none`. VALIDATE is its acceptance; no dx row exists.
- Requesting ACP's own git path on a governed repo is refused at #3 unless a
  `sandbox_override` row exists first: authenticated, lifecycle-bound, naming
  the repo, the reason, and an expiry (the lifecycle's end). Its effects are
  fixed: the lifecycle is marked `override=true` on every later row; CODE may
  commit; **the lifecycle cannot land** (`done` must say `landing=none
  reason=override`); no dx task is opened for it; and dx's
  `--allow-already-on-branch` stays a dx-only, banner-printing keyholder act
  that this contract never requests. An override is for drills and probes,
  never a route to landing.

## 8. Lifecycle-bound qualification receipts

- `config_qualified` (owner, signed): the digest set — VERIFY prompt,
  `ISOLATION_TOML`/`_BARE`, `contracts/verification.schema.json` (canonical),
  `endpoints.json` (canonical), pxx version floor, and the **expected dx
  manifest digest** for governed work (proposed dx issue, §9; until it lands
  the field is `unrecorded` and the check in §8.3 is post-hoc).
- `lifecycle bound` (#3, signed): names one `config_qualified` row by hash.
  Written once per lifecycle, before any worker runs. A lifecycle without it
  cannot start CODE.
- At every real-worker phase start, `run_all` recomputes the digests on disk
  and compares them with the **bound** receipt, never with the latest; a
  mismatch is `refused:qualification` (a row, not an exception swallowed) and
  the phase does not start. The comparison and both digest sets go into the
  envelope `run_manifest`.
- Requalification mid-lifecycle is not a thing: a new `config_qualified` row
  affects only lifecycles bound after it. To move a running lifecycle, the
  owner denies it and starts a new one bound to the new receipt.
- dx side: `code complete` (#8) records the bundle's manifest digest
  (proposed) and compares it with the bound receipt's expected value;
  mismatch → `refused:qualification` at CODE, which is completion refused, not
  acceptance withheld. Until dx records the digest, ACP records `unrecorded`
  and the owner accepts that limitation in the receipt.
- The schema check that exists today (`bare_payload_evidence`, observed sha ==
  sha of the file on disk) stays as the transmission check; §8.3 is the layer
  above it (file on disk == receipt).

## 9. Proposed dx issue — NOT filed, NOT an authorized change

Unchanged from v0 §6: `dx run` records the manifest's canonical digest in the
bundle (`artifacts/manifest.sha256`, a `manifest_digest` check) and `dx
doctor` prints it, so a D-11 read-back and §8 can quote the manifest a run
executed under. Filing is cwe's call, after AskPS #24.

## 10. Adversarial acceptance cases

Each case names the attack or fault, the expected outcome, and the clause that
produces it. "Refused" means a row is written and nothing advances.

| # | Case | Expected outcome | Clause |
|---|---|---|---|
| A1 | A process on the Mac appends `validate human_approve` without a registered key | `verify_chain` fails; `run_all` refuses to run on the ledger; the row is a visible forgery | §4.1 |
| A2 | Replay: a valid VALIDATE row hash from lifecycle X is put in the signing payload for lifecycle Y's task | `prepare_approval` refuses (lifecycle mismatch); `dx merge` refuses (payload `acp_lifecycle` ≠ queue file) | §4.2 |
| A3 | ACP ledger forked after dx referenced it (`acp_head` no longer an ancestor) | cross-ledger verification rejects every dx reference past the fork; lifecycle cannot reach `done` | §3.1 |
| A4 | Two ADMITTED rows name the same `code started` row (double launch after a crash) | resume halts `violation:duplicate_admission`; a human ABANDONs the extra | §3.2, §6 |
| A5 | ACP's own git path commits inline on a governed repo (no override row) | refused at #3; if it happened anyway, `dx merge` refuses the candidate as already on the branch, and no override can make it land | §7, dx 0.23.0 |
| A6 | Schema file edited after the lifecycle was bound | next real-worker start: on-disk digest ≠ bound receipt → `refused:qualification`; the transmission check alone would have passed | §8 |
| A7 | Box manifest changed under D-11 mid-lifecycle | post-hoc: `code complete` digest ≠ receipt → CODE refused; pre-run once the dx issue lands | §8, §9 |
| A8 | `owner_waiver` names a dx REDLINE row hash | refused by the waiver validator: finding id must be an ACP review finding hash | §2 exceptions |
| A9 | dx gate REDLINE, then an attempt to approve VALIDATE | VALIDATE gate never opened (`halted:external` terminal); approvals CLI refuses "gate not open" | §5 |
| A10 | dx exit 4, then a rerun of CODE | ACP preflight (`dx doctor`) refuses; the bridge refuses admission; row `external_refusal` each time | §5, §6 |
| A11 | `ts` manipulated on either ledger to reorder events | ordering is by references only; `ts` is informational; the proof is unaffected | §3.1 |
| A12 | `sandbox_override` requested on a governed repo, then an attempt to open a dx task for the same lifecycle | #3 marks `override=true`; admission for that lifecycle is refused (`external_ref` carries the flag); `done` must say `landing=none` | §7 |
| A13 | Keyholder signs an ACP-driven task with a payload lacking `acp_*` lines | `prepare_approval` refuses to build it; a hand-built message fails `dx merge`'s lifecycle check | §4.2 |
| A14 | One person is ACP owner and dx keyholder | permitted: two signatures over two payloads; dx tier records the single-reviewer exception; the contract gains nothing by pretending otherwise | §3.3 |
| A15 | A bridge-token holder submits a task with a fabricated `external_ref` | pattern passes at the bridge; ACP never adopts it (no `code started` row with that hash); the dx task is an orphan a human ABANDONs; the ADMITTED row's attribution is the token holder's mapped identity, and authentication by reference fails | §3.2, §4.3 |
| A16 | ACP VALIDATE approved, then the owner edits `validation.md` before the keyholder signs | the SIGNED payload names the VALIDATE row, whose artifact sha is bound; the keyholder's prepare step re-hashes and refuses on drift | §4.2, ACP `approvals.py` binding |
| A17 | dx SIGNED recorded, merge fails on I/O (SIGNED without MERGED) | truthful dx state; ACP `done` waits; a human corrects on the dx record | §6 |
| A18 | Qualification receipt rotated (new `config_qualified`) while a lifecycle runs | the running lifecycle stays bound to its own receipt; nothing changes for it; only new lifecycles bind the new one | §8 |
| A19 | Governance class cannot be read from the box at `lifecycle bound` | `governed` assumed; ACP's own git path refused; the lifecycle waits for a readable declaration | §7 |
| A20 | ACP `done` written while the dx task is still open (SIGNED, not MERGED) | contract violation detectable by reconcile: `done` lacks `dx_merged` and does not say `landing=none` | §3.3 |

## 11. Open for the owner

1. §4.1 key: Chris's dx GPG key as the ACP key too, or a separate registered key.
2. §7: whether sandboxes on the box come under psguard scopes (then
   `governance=governed` for them, override required) or stay outside.
3. §4.3: launch path for ACP-driven tasks — the bridge with `external_ref`, or
   the CLI over ssh as the approver. The contract works with either; the
   bridge gives the identity map, the CLI gives an ssh-authenticated session.
4. §8: whether the expected dx manifest digest is in the receipt now (recorded
   `unrecorded` until the dx issue lands) or added later.
