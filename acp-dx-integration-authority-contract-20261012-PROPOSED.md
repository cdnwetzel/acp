# Integration authority contract — ACP × dx on the opti3090 executor — PROPOSED

Status: **proposed, not authorized, nothing implemented.** Author: the AskPS
Claude lane, 2026-10-12, on the owner's direction. Reviewers: the ACP agents
(read-only input to them) and the AskPS Kimi lane. Decider: Chris, for both
systems. Companion: `acp-dx-authority-map-20261012.md` (the findings this
contract answers). Sources cited there; nothing new was run.

Scope: one change, built by the box's executor role (pxx under psguard, dx as
ledger and gate, task branches per dx 0.23.0), driven by one ACP lifecycle.
"Governed repo" below means a repository dx merges into; "sandbox" means one
nobody merges into.

## 1. Definitions (the words the rows use)

- **Attribution**: what a row says about who acted (a name, a seat, a role).
- **Authentication**: proof that the named person acted (a key the person
  holds, verified at the gate). A row can have attribution without
  authentication; it cannot have authentication without attribution.
- **Completion**: a machine fact — a phase or run finished and its gates
  passed (ACP `complete`, envelope `gate pass`; dx EXECUTED, pxx exit 0).
- **Acceptance**: a person's decision that the completed work may proceed
  (ACP `human_approve` at a gate; dx SIGNED).
- **Landing**: the change is on the base branch of a governed repo (dx MERGED).
  A sandbox has no landing.
- **Qualification**: a recorded configuration under which results were
  measured and accepted (ACP rows 106/140; dx manifest under D-11). A run is
  *qualified* only if it ran under the recorded digests.
- **Reference**: a field naming a row in the other ledger by `(ledger, row
  hash)`. References point backward only (§3).

## 2. Authority: one writer per decision

| Decision | Writer of record | What the row must carry | The other ledger's reference |
|---|---|---|---|
| Intent and acceptance criteria | ACP INTAKE `human_approve` | artifact sha, reason, **approver attribution + authentication (§4.1)** | dx ADMITTED `evidence`: `acp_lifecycle=<id> acp_intake=<row hash>` |
| Tasks and scopes | ACP PLAN `human_approve` | as above | dx ADMITTED `evidence`: `acp_task=TASK-n acp_plan=<row hash>`; the dx brief is the task text |
| Where a worker may write | psguard `roles.json` (blessed, enforced) | integrity manifest | ACP plan `scope` ⊆ role scope; a psguard refusal is ledgered by ACP as `worker_failed` with the refusal, never as a model failure |
| A run was launched by a human | dx ADMITTED (bridge or CLI, identity-mapped) | `author_human`, `author_seat`, base read on the base branch, intent sha | ACP CODE `started` detail: `dx_task=T-n dx_admitted=<row hash>` |
| A candidate exists | dx EXECUTED + `candidate/<id>` tag + bundle | sha pinned by tag, `branch.json` restored, `PXX_SESSION_ID` | ACP `diff/manifest.json` entry: `{candidate_sha, candidate_tag, dx_executed:<row hash>, bundle_sha}`; ACP CODE writes **no git objects** on a governed repo |
| Tests, review, verification | ACP TEST/REVIEW/VERIFY artifacts; dx bundle `result.tests` / `result.review` | strict parsers; receipts | each cites the other's artifact by sha; neither is acceptance; neither re-runs the other as proof |
| Acceptance of a governed change | **dx SIGNED** (keyholder GPG, tier) | signature over the candidate sha | ACP VALIDATE `human_approve` detail: `dx_signed=<row hash>` — VALIDATE on a governed repo is recorded **after** SIGNED, or as *pre-acceptance* (§4.3) |
| Acceptance of a sandbox change | ACP VALIDATE `human_approve` | attribution + authentication (§4.1) | none; ACP `done` says `landing=none` |
| Landing | **dx MERGED** | merge commit sha, EVIDENCE row | ACP `lifecycle done` detail: `landing=dx dx_merged=<row hash>` |
| Exceptions | dx: reviewer REDLINE/INCOMPLETE, gate REDLINE (control-plane, unwaivable), `--force`, `--allow-already-on-branch`. ACP: `owner_waiver` on an ACP REVIEW finding | as each system defines | an ACP waiver names only an ACP finding hash; it never names a dx row. A dx gate REDLINE is terminal for the ACP lifecycle (`denied:validate` with the row hash) |
| Recovery | dx exit 4 `needs-checkout`; ACP `worker_failed` + operator resume | dx's message verbatim in the ACP row | ACP CODE preflight = `dx doctor` branch posture ✅ before any launch; resume refused until then |
| Qualification | ACP `config_qualified` row (proposed, §4.4); dx manifest under D-11 + manifest digest in the bundle (proposed issue, §6) | digest sets | each run's evidence carries both digest sets; a mismatch refuses the run |

Invariants:

1. Exactly one writer of record per decision; the other system references, never restates.
2. Neither system imports the other's ledger. References are strings; readers verify by resolving the hash in the named ledger.
3. Completion rows never carry acceptance semantics, in either direction. An ACP `complete` cannot cause a dx row; a dx EXECUTED cannot cause an ACP `human_approve`.
4. Acceptance of a governed change is authenticated (SIGNED). An attributed-only row (ACP VALIDATE today) is pre-acceptance.
5. ACP never writes git objects in a governed repo. dx owns branches, tags, commits and merges there.
6. A gate-written dx REDLINE is unwaivable on both sides.
7. A run is qualified only if its evidence carries digests equal to the latest qualification row of each system.

## 3. Chronological cross-ledger linkage

Rows are written in this order for one governed change. Every reference names
a row that already exists in the other ledger at the moment of writing, so a
reference is proof of order without trusting clocks (both ledgers are
hash-chained; a reference to row *R* also pins everything before *R*). Forward
references are impossible by construction: a hash that does not exist cannot
be named.

| # | Ledger | Row | References (backward only) |
|---|---|---|---|
| 1 | ACP | `intake started` … `intake human_approve` | — |
| 2 | ACP | `plan … human_approve` | — |
| 3 | ACP | `code started` | — (the dx task does not exist yet) |
| 4 | dx | ADMITTED (human-launched runner; the human of row 2) | `acp_lifecycle`, `acp_intake`=#1, `acp_plan`=#2, `acp_task` |
| 5 | dx | EXECUTED (+ tag) or REDLINE (gate) | — |
| 6 | ACP | `code complete` with `diff/manifest.json` | `dx_admitted`=#4, `dx_executed`=#5, `candidate_tag`; or `worker_failed` naming #5's REDLINE / dx exit 4 |
| 7 | ACP | review / test / verify rows | artifact shas; may cite the dx bundle sha |
| 8 | dx | REDLINE / INCOMPLETE by a human reviewer (optional) | notes may cite ACP #7 row hashes |
| 9 | dx | SIGNED | the signed `.msg` carries `acp_lifecycle` and #7's VERIFY row hash (proposed dx change: `prepare_approval.py` puts them in the message the keyholder signs; today the message is task + sha + role) |
| 10 | ACP | `validate human_approve` | `dx_signed`=#9 (governed) — or pre-acceptance without it (§4.3) |
| 11 | dx | MERGED + EVIDENCE | — |
| 12 | ACP | `lifecycle done` | `landing=dx`, `dx_merged`=#11; or `landing=none` |

Rules:

- A reference field is `<system>_<row>=<64-hex row hash>`; ledger identity is
  implied by the prefix (`acp_`, `dx_`). dx rows carry references in the
  free-text `evidence` field (no schema change; `PROVENANCE_KEYS` untouched);
  ACP rows carry them in `detail`.
- A reader verifying linkage resolves each named hash in the named ledger and
  checks the named row's `seq`/position is earlier than the referencing row's
  own write (by the referenced ledger's chain, not by `ts`).
- Row 10 before row 9 is a contract violation for a governed repo. Row 12
  without row 11 must say `landing=none`.
- Rework: a new ACP lifecycle (or ACP attempt) and a new dx task whose base is
  the predecessor's candidate (AskPS #23 rule); its ADMITTED references the
  predecessor's dx task and the ACP row that sent it back.

## 4. What each side changes (all proposed; owners decide)

### 4.1 ACP: approvals get attribution and authentication
`human_approve` / `human_deny` / `owner_waiver` carry `by` (attribution) and
an authentication receipt. Minimum that meets the seam: a detached signature
over the canonical row-without-hash by a key the ledger's genesis names, with
the fingerprint in the row and verification in `verify_chain`. The planned
`approver_role` (integration-patterns §5) is attribution only and does not
satisfy invariant 4.

### 4.2 ACP: CODE on a governed repo invokes dx
`phases/code.py` gains a `worker="dx"` path: preflight `dx doctor` posture,
launch through the bridge (`/submit` with the approver's mapped identity) or
`dx run --task-branch` as a human-launched runner, read EXECUTED and the tag,
write the manifest entry from them, never `git add/commit`. The existing pxx
path stays for sandboxes. Exit 4 → `worker_failed` with dx's message.

### 4.3 ACP: VALIDATE on a governed repo is sequenced after SIGNED, or declared pre-acceptance
Either the gate opens only when a `dx_signed` reference can be supplied, or
VALIDATE's artifact states "pre-acceptance: landing requires a keyholder" and
`done` is withheld until MERGED is referenced. The owner chooses; the contract
only forbids the silent third reading.

### 4.4 ACP: qualification receipts with runtime refusal
A `config_qualified` row (digests of the VERIFY prompt, `ISOLATION_TOML`,
`contracts/verification.schema.json`, `endpoints.json`, pxx version floor),
written by the owner when a requalification is accepted; `run_all` computes
the same digests at start and refuses on mismatch, recording the comparison in
the envelope `run_manifest`. This generalises the existing transmission check
(`bare_payload_evidence`) one level up.

### 4.5 dx / AskPS: references in rows and in the signed message
ADMITTED `evidence` accepts `acp_*` parts (admit script: a validated
`external_ref` argument, pattern-checked, never free text from chat);
`prepare_approval.py` includes `acp_lifecycle` and the VERIFY row hash in the
`.msg` the keyholder signs; the bridge's `/submit` gains the same validated
field. No ledger schema change.

## 5. Open for the owner

1. Which of §4.1's authentication forms (GPG like dx; or an OS-level
   attestation) — and whether Chris's dx keyholder key is the ACP key too.
2. §4.3: sequence VALIDATE after SIGNED, or pre-acceptance?
3. Is the box's bridge the launch path for ACP (token + identity map), or the
   CLI over ssh as chris (RL-008 human-launched runner by the gate approver)?
4. Whether the sandboxes on the box come under psguard scopes (then
   invariant 5 applies to them too) or stay ACP-governed.

## 6. Proposed dx issue — NOT filed, NOT an authorized change

Title: `dx run` should record the manifest's content digest in the evidence
bundle and `dx doctor` should print it.

Body (draft): EXECUTED provenance pins `run, model, pxx, identity`
(`executed.py:66`) and `command.txt` pins the argv, but the manifest the run
executed under (`~/.config/dx/hardware_manifest.yml`: endpoints, models,
`review:`, `branches:`) is tied to the run only by date. Under D-11 a manifest
change is a recorded proposal with a dated backup and a read-back, and the
read-back can only quote the file, not the run. Proposal: `artifacts/
manifest.sha256` (canonical YAML digest and the resolved path) in every
bundle, a `manifest_digest` check in `checks`, and a `dx doctor` line printing
the digest so a D-11 read-back quotes it. No ledger schema change; `review:`
and `branches:` read-backs on AskPS #24 would be the first users. Filing is
cwe's call (dx-orchestrator issue, after #24).
