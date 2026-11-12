# S3 — dx manifest-digest evidence: implementation specification — PROPOSED

Status: **for approval; not authorized** — no implementation, no issue filing,
no host change, no other stage. Repository: `dx-orchestrator` only. Author:
the AskPS Claude lane, 2026-10-12, against `v0.23.0` (`549ffea`). Review:
Kimi (dx code review), merge and tag: cwe. Box adoption afterwards is a
separate D-11 host change (not part of S3).

## 1. Problem

A `dx run` or `dx merge` bundle records the routing it resolved
(`artifacts/routing.json`), the command, and `run, model, pxx, identity`
provenance in EXECUTED — but not the manifest it resolved them from. Under
D-11 a manifest change is a recorded proposal with a dated backup and a
read-back, and the read-back can quote the file, never the run. A later
reader cannot tie a bundle to the manifest it ran under except by date.

## 2. Scope

In: `src/dx/config_loader.py` (one-read snapshot and digests), `dx run` and
`dx merge` bundles (one artifact, one check each), `dx doctor` (one line),
docs, tests, `CHANGELOG`, version `0.24.0` (additive).

Out, each named so nobody reads S3 as covering it: pxx's own
`~/.config/pxx/config.toml` (D-10; a separate consumer), the role-card
registry at `roles_path`, psguard's `roles.json` (already
integrity-manifested), refusing a run on a digest mismatch (that is
qualification, an ACP/AskPS concern in later stages), the bridge, and the
AskPS D-11 documentation (a later AskPS PR quotes the digest once it exists).

## 3. Definitions

- **Consumed snapshot**: the exact bytes `load_config` read in the single
  `read_bytes()` call that produced the parsed mapping dx used. Not the file
  as it is before or after; the bytes that were parsed.
- **Raw digest**: `sha256` of those bytes. Forensic identity: comments,
  whitespace, key order and duplicate keys all change it.
- **Normalized digest**: `sha256` of the canonical JSON serialisation of the
  parsed mapping — `json.dumps(mapping, sort_keys=True,
  separators=(",", ":"), ensure_ascii=False)` encoded UTF-8, after
  `yaml.safe_load` of the same bytes. Policy identity: a comment edit or a
  reorder leaves it unchanged; a value change changes it. YAML specifics,
  stated: anchors and merges are resolved by `safe_load` so the digest covers
  the effective values; duplicate keys are resolved by PyYAML "last wins"
  silently, so two files that differ only in a shadowed duplicate have equal
  normalized digests and different raw digests (recorded; refusing duplicate
  keys is a separate change, not S3); non-string scalars are typed by YAML
  (`600` is an int) and serialised as such. Both digests are recorded; the
  normalized one is the value a later qualification compares, the raw one is
  what a read-back compares with the backup file.
- **Effective configuration**: the manifest plus everything outside it that
  changes which values dx uses: `DX_CONFIG` (which file), `DX_LEDGER_REPO`,
  `DX_ROLES_PATH`, `DX_EVIDENCE_DIR`, `PSOPERATOR_REPO`, and the CLI flags
  that override sections (`--evidence-dir`, `--no-evidence`,
  `--task-branch`, the `--review*` flags). Recorded beside the digests so a
  reader sees the file and the effect of overrides, not one of the two.

## 4. Loader change (`config_loader.py`)

1. `load_config` reads the file **once** with `path.read_bytes()`, computes
   the raw digest from those bytes, parses with `yaml.safe_load(bytes)` (a
   bytes object; no second open), computes the normalized digest from the
   parsed mapping, and caches a single record keyed on the resolved path:

   ```python
   @dataclass(frozen=True)
   class ConfigSnapshot:
       path: Path
       raw_sha256: str
       normalized_sha256: str
       size_bytes: int
       read_utc: str          # when these bytes were read, informational
   ```
   together with the mapping, under the existing cache rule (path change or
   `force=True` replaces both at once; never one without the other).
2. `get_config_snapshot() -> ConfigSnapshot` returns the cached record for
   the mapping currently in use, loading if nothing is cached (so a caller
   never gets a digest for bytes other than the ones consumed). It never
   re-reads the file to answer.
3. `snapshot_effective(args) -> dict` (new, small) assembles the recorded
   effective configuration: the snapshot, the `DX_*`/`PSOPERATOR_REPO`
   variables present (name → value), the CLI overrides given, and the
   resolved values dx used: `ledger_repo` (`get_ledger_repo_path()`),
   `roles_path`, `evidence_root`, and the parsed `branches`, `review`,
   `approval` sections (or `null`). Values pass the bundle's existing
   redaction filter like every other artifact string.
4. Failure semantics unchanged: an unreadable or invalid manifest fails the
   command as today (fail closed). The digest adds no new failure mode to
   loading.

## 5. Bundle change (`cmd_run.py`, `cmd_merge.py`, `evidence.py`)

- New artifact `artifacts/config.json` in `dx.role_task.v1` and
  `dx.merge_gate.v1` bundles:

  ```json
  {
    "manifest": {"path": "...", "raw_sha256": "...", "normalized_sha256": "...",
                 "size_bytes": 4321, "read_utc": "..."},
    "overrides": {"DX_LEDGER_REPO": "...", "cli": {"task_branch": true}},
    "resolved": {"ledger_repo": "...", "roles_path": "...", "evidence_root": "...",
                 "branches": {...} | null, "review": {...} | null, "approval": {...} | null},
    "post_run_raw_sha256": "..." | null
  }
  ```
  `post_run_raw_sha256` is one extra read of the file at emission time,
  **informational only**: it tells a reader whether the file changed while
  the run was going; it is never the binding and never a check.
- New check `manifest_digest` in both families: `ok` iff the snapshot used for
  emission is the same cached record the run resolved its route from (same
  object; the run keeps a reference taken at route resolution and passes it
  to `_emit_evidence`), `path="artifacts/config.json"`,
  `detail="normalized <12 hex> raw <12 hex>"`. `ok=False` with a detail if no
  snapshot was taken (a programming error, surfaced, never silent).
- Schema names unchanged (`dx.role_task.v1`, `dx.merge_gate.v1`): artifacts
  and checks are open sets in both. `README.md` inside the bundle gains one
  line naming the two digests. `SHA256SUMS` covers the new artifact as it
  covers every other.
- Older bundles lack the artifact; readers treat absence as "unrecorded".

## 6. TOCTOU

- The binding is the consumed snapshot: one `read_bytes()`, digest and parse
  from the same bytes, cached as one record. No path is hashed before or
  after; nothing re-reads to compute the digest.
- `dx run` resolves the route (`get_route_for_role`) before pxx starts, which
  populates the cache; the run takes `get_config_snapshot()` at that moment
  and hands the record to emission. A change to the file during the run does
  not alter what was consumed; it shows only in `post_run_raw_sha256`.
- pxx receives its routing through the environment (`PXX_BASE_URL`,
  `PXX_MODEL`, `PXX_PROVIDER`, `PXX_NATIVE_TIMEOUT`) built from the same
  parsed mapping, so the snapshot covers what pxx was told. pxx's own config
  file is out of scope (§2).
- The bridge asks dx questions in separate processes (`_ask_dx`), each
  loading the file independently; S3 does not try to make those agree with
  the run's snapshot. A later AskPS change may record the bridge's snapshot
  at admission for comparison; not S3.
- `validate_manifest()` (doctor) uses `force=True` and therefore produces its
  own snapshot; doctor prints that one, labelled as doctor's read.

## 7. Doctor (`cmd_doctor.py`)

In section 5, after a successful `validate_manifest()`, one line:
`   digest: normalized <12 hex> raw <12 hex> (<size> bytes, read <utc>)`.
This is what a D-11 read-back quotes and compares with the dated backup's
raw digest (`sha256sum`) and with the run bundles' `config.json`.

## 8. Tests (all hermetic; real temporary files, no mocked loader)

`tests/test_config_loader.py`:
- raw and normalized digests both computed from one read (count opens via a
  wrapped `Path.read_bytes`; exactly one per load);
- a comment/whitespace/key-order edit changes raw and not normalized; a value
  edit changes both;
- duplicate keys: raw differs, normalized equal to the last-wins file (the
  documented limitation, asserted so it is known);
- anchors resolved before hashing;
- cache: `DX_CONFIG` change yields a new snapshot; `force=True` replaces
  snapshot and mapping together; `get_config_snapshot()` never re-reads
  (open count unchanged across calls).

`tests/test_cmd_run.py` / `tests/test_cmd_merge.py`:
- bundle contains `artifacts/config.json` with digests equal to the loader's
  for the manifest the run used; `manifest_digest` check ok; `SHA256SUMS`
  covers it;
- overrides recorded when set (`DX_LEDGER_REPO`, `--task-branch`), absent
  when not;
- editing the file after route resolution and before emission: the recorded
  digests are unchanged and `post_run_raw_sha256` differs;
- merge bundle carries the same artifact and check.

`tests/test_cmd_doctor.py`: the digest line prints after validation and
matches the loader's snapshot for the same file.

Docs: `README.md` evidence section (one line and the check name),
`docs/task-branches.md` untouched, `TUTORIAL.md` version comment,
`CHANGELOG.md` `[0.24.0]` Added; test-count sentence updated.

## 9. Acceptance (what the reviewer verifies)

1. One read per load, digests from that read, cached as one record.
2. Every `dx run` and `dx merge` bundle has `config.json` and the
   `manifest_digest` check; the digests equal an independent
   `sha256sum`/canonical-JSON computation over the same file.
3. The effective-configuration block names every override that was in
   force and the resolved values dx used.
4. Doctor prints the digest line; its value equals a run bundle's for an
   unchanged file.
5. No behaviour change for runs and merges beyond the added artifact and
   check; suite, ruff, mypy green on 3.11–3.13.
6. Nothing in S3 refuses a run on any digest value.

## 10. Not decided here

Whether `0.24.0` ships S3 alone or with other dx-only stages (S4a, S5) is
cwe's release call; S3 is complete on its own. Box adoption and the AskPS
D-11 note are separate, later, and under D-11.
