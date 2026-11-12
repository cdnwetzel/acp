# S3 — dx manifest-digest evidence: implementation specification v3 — PROPOSED

Status: **for approval; not authorized** — no implementation, no issue
filing, no release, no host adoption. Repository: `dx-orchestrator` only,
against current main `cf155fb` (release head `1bf294f` differs only in
`CHANGELOG.md`). Supersedes v2 after review: typed-encoding collisions,
separation of captured configuration from post-run observation, secret-safe
capture with explicit digest boundaries, and the `--no-evidence` wording.
Author: the AskPS Claude lane, 2026-10-12/13. Review: Kimi; merge: cwe.

Sections 1 (problem), 2 (scope and exclusions), 4.1 (one read, one record),
6 (TOCTOU), 7 (doctor), 8 (tests) and 9 (acceptance) stand as in v2 except
where this revision says otherwise below.

## R1. Collision-free canonical form (replaces v2 §4.2)

The normalized manifest digest (NMD) is sha256 over the canonical JSON
(`sort_keys=True`, `separators=(",", ":")`, `ensure_ascii=False`,
`allow_nan=False`, UTF-8) of a **tagged tree** in which every node is
unambiguous by construction:

- a parsed mapping becomes a JSON object whose keys are the original keys
  **prefixed with `k:`**; a non-`str` key makes the manifest unsupported
  (`normalized_sha256 = null`, `normalization_error = "non-string key at
  <path>"`) — the manifest still loads (v2 §4.1, no new failure mode);
- a parsed list becomes a JSON array;
- `str`, `bool`, `int`, `None` and finite `float` are emitted as themselves;
- every value JSON cannot carry becomes a one-key object whose key starts
  with `t:` — `{"t:timestamp": "<isoformat>"}`, `{"t:binary": {"sha256":
  "<hex>", "len": n}}`, `{"t:float": "nan" | "inf" | "-inf"}`;
- a cycle (`a: &a [*a]`) makes the manifest unsupported with
  `normalization_error = "cycle at <path>"`, detected by an id-set walk
  before serialisation; anchors and merge keys are resolved by `safe_load`
  before the walk; duplicate keys keep PyYAML's last-wins value (NMD hashes
  what was parsed; the raw digest differs from a file without the
  duplicate; refusing duplicates is a separate change).

Because every genuine key carries `k:` and every type tag carries `t:`, a
manifest whose own key is literally `t:timestamp` or `__yaml__` serialises
as `k:t:timestamp` / `k:__yaml__` and can never be read as a tag. The form
is reversible, so a reader can reconstruct the parsed tree from the
canonical bytes if it ever needs to. Tests: one per row above, plus the
collision case itself (a manifest containing `t:timestamp:` and
`__yaml__:` keys hashes differently from one containing a real timestamp).

## R2. Captured configuration and post-run observation are two artifacts (replaces v2 §5's single file)

- `artifacts/config.json` — the **captured** record, written **verbatim**
  from the bytes produced at consumption (v2 §5 `EffectiveConfig.effective_
  json`); nothing added at emission. Fields: `manifest` (path, raw_sha256,
  normalized_sha256 or null, normalization_error or null, size_bytes,
  read_utc), `overrides_env` (names present; values per R3), `overrides_cli`,
  `resolved` (per R3), `captured_utc`, `effective_sha256`.
- `artifacts/config-observed.json` — the **observation**, written at
  emission: `{"path": …, "observed_utc": …, "post_run_raw_sha256": "<hex>"
  | null, "unavailable": null | "<OSError name>: <reason>"}`. One extra
  `read_bytes()` of the same path; any `OSError` yields `unavailable`, never
  an exception; it is not a check and cannot fail emission.
- Check `manifest_digest`: `ok` iff the captured record exists and
  `sha256(bytes written to config.json) == effective_sha256`;
  `path="artifacts/config.json"`; `detail` carries the three **full**
  digests. The check never reads `config-observed.json`.
- Both files are listed in `SHA256SUMS` like every artifact. The bundle
  README names the captured digests and, separately, whether the file
  changed during the run (from the observation), labelled as such.

## R3. Secret-safe capture and explicit digest boundaries (new)

What is recorded, and what never is:

| Recorded | Never recorded |
|---|---|
| digests of the manifest (raw, NMD) | the manifest's bytes or parsed values, except the resolved fields below |
| `overrides_env`: the **names** of `DX_CONFIG`, `DX_LEDGER_REPO`, `DX_ROLES_PATH`, `DX_EVIDENCE_DIR`, `PSOPERATOR_REPO` that are set, and their values **only if** the value is a filesystem path (`os.path.isabs` after `expanduser`); any other value is recorded as `"<non-path, sha256:<hex>>"` | any other environment variable |
| `overrides_cli`: flags as given | — |
| `resolved`: `ledger_repo`, `roles_path`, `evidence_root` (paths); `branches` and `review` sections (no secrets by construction: booleans, names, modes); `approval` (declaration path, role, ai_root); route: `endpoint` **with URL userinfo removed** (`scheme://host[:port]/path`), `model`, `provider`, `timeout_s` | endpoint userinfo, query strings, headers, API keys, tokens; `roles.*` beyond the route used |

Capture applies the bundle's existing redaction filter (RL-011) to the
record **at capture, before hashing**, so `effective_sha256` is the digest of
the redacted bytes and equals the digest of the bytes written; the record's
`redaction.findings` names any field it touched. Consequences stated:

- **Boundary 1 — raw manifest digest**: over the file bytes; reproducible by
  anyone with the file (`sha256sum`); records nothing of the content.
- **Boundary 2 — NMD**: over the canonical tagged tree; reproducible by
  anyone with the file and this spec's algorithm; records nothing of the
  content.
- **Boundary 3 — `effective_sha256`**: over the redacted captured record;
  reproducible only from the record itself (it binds the bundle's record, it
  does not re-derive the live configuration); a reader compares a later
  run's record to it field by field, not by recomputing from the host.
- **Boundary 4 — `SHA256SUMS`**: over every artifact, both files included.

No digest boundary covers a secret: boundaries 1–2 see the file only through
a hash, boundary 3 sees redacted fields, and the observation file carries a
hash and an error string only.

## R4. `--no-evidence` (replaces v2 §2's boundary paragraph)

A run launched with `--no-evidence` writes no bundle, so no captured record
and no observation exist for it anywhere. `dx doctor`'s digest line is
doctor's own read of the file at doctor's time; it is not evidence about any
run and must not be cited as one. Every bundle that *is* written carries
`config.json`, `config-observed.json` and the `manifest_digest` check.

## R5. Tests and acceptance (adds to v2 §8–9)

- R1: every row, the collision case, reversibility of the tagged form.
- R2: `config.json` bytes equal the captured bytes; `config-observed.json`
  present with a hash, or `unavailable` when the file is deleted or made
  unreadable before emission, with the bundle still written and the check
  ok; the check does not change when the observation changes.
- R3: a manifest whose route endpoint carries userinfo yields a record with
  the userinfo removed and a redaction finding; a non-path `DX_*` value is
  recorded as its digest marker, never its value; the record contains no
  manifest value outside the `resolved` allowlist (asserted by diffing the
  record's keys against the allowlist).
- R4: `--no-evidence` writes nothing, asserted beside the new tests.
- Acceptance adds: 7. The captured record contains no field outside R3's
  allowlist and no URL userinfo. 8. The observation cannot fail emission.
