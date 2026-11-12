# S3 — dx manifest-digest evidence: implementation specification v2 — PROPOSED

Status: **for review and approval; not authorized** — no implementation, no
issue filing, no release, no host adoption. Repository: `dx-orchestrator`
only. Prepared against **current main `cf155fb`** (the run-intent merge;
`pyproject` 0.24.0, release packaging pending separately). None of the five
files this spec changes moved between `549ffea` and `cf155fb`. Author: the
AskPS Claude lane, 2026-10-12. Review: Kimi; merge: cwe. Supersedes v1
after the ACP reviewers' three corrections: capture the effective
configuration when consumed, not at emission; define the YAML
canonicalization domain; keep informational reads informational. Also:
full digests in machine-readable output, `[Unreleased]`, and the
`--no-evidence` boundary.

## 1. Problem (unchanged)
A bundle records the routing it resolved and the command it ran, not the
manifest it resolved them from. Under D-11 a read-back can quote the file,
never the run.

## 2. Scope
In: `config_loader.py` (one-read snapshot, digests, canonicalization),
`cmd_run.py` and `cmd_merge.py` (capture at consumption, one artifact, one
check), `evidence.py` (nothing structural; artifact and check are open
sets), `cmd_doctor.py` (one line), tests, docs, `CHANGELOG` under
`[Unreleased]`. Version: no bump in this change; cwe decides packaging.

Out, named: pxx's `~/.config/pxx/config.toml` (D-10), the role-card registry
at `roles_path`, psguard's `roles.json`, `dx learn` (reads the manifest for
the ledger path but writes no bundle), the bridge, refusing a run on any
digest value, the AskPS D-11 note.

**Boundary:** a run launched with `--no-evidence` writes no bundle and
therefore records no digest; the doctor line is the only record for such a
run. Every bundle that *is* written carries the artifact and the check.

## 3. Definitions
- **Consumed snapshot**: the bytes of the single `read_bytes()` call from
  which the mapping dx used was parsed.
- **Raw manifest digest**: sha256 of those bytes.
- **Normalized manifest digest (NMD)**: sha256 of the canonical JSON of the
  parsed mapping (§4.2). It is a *manifest* identity, not a policy identity:
  it excludes environment overrides, CLI flags and every external
  configuration (§2). The effective-configuration record (§5) has its own
  digest for that.
- **Effective configuration record**: an immutable record captured at the
  moment the run resolved its configuration (§5).
- **Full digests** everywhere a machine or a read-back reads: 64 hex
  characters. Twelve-character forms appear only in human-oriented lines
  and are marked as abbreviations.

## 4. Loader (`config_loader.py`)

### 4.1 One read, one record
`load_config` reads the file once (`path.read_bytes()`), computes the raw
digest from those bytes, parses `yaml.safe_load(bytes)` from the same
object, attempts canonicalization (§4.2), and caches **one** record:

```python
@dataclass(frozen=True)
class ConfigSnapshot:
    path: Path
    raw_sha256: str
    normalized_sha256: str | None     # None when canonicalization is unsupported
    normalization_error: str | None   # why, when None above
    size_bytes: int
    read_utc: str
```
together with the mapping, under the existing path-keyed cache rule;
`force=True` or a path change replaces both at once, never one alone.
`get_config_snapshot()` returns the cached record for the mapping in use
and never re-reads to answer. Loading gains **no** failure mode: a manifest
that loads today loads after this change; an unsupported value for
canonicalization yields `normalized_sha256=None` with the reason recorded,
and the raw digest is always present.

### 4.2 Canonicalization domain (explicit)
`canonical_manifest_json(mapping) -> bytes` serialises
`json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False,
allow_nan=False)` encoded UTF-8, over a mapping transformed as follows.
Supported without transformation: `dict` with `str` keys, `list`, `str`,
`bool`, `int`, `None`, finite `float`. Explicit handling of what
`yaml.safe_load` can also produce (each verified against PyYAML on 3.12):

| Loader output | Handling | Reason |
|---|---|---|
| `datetime.date` / `datetime.datetime` (unquoted `2026-10-12`, `…T10:00:00Z`) | serialised as `{"__yaml__": "timestamp", "value": "<isoformat>"}` | typed, reversible, sorts stably |
| `bytes` (`!!binary`) | `{"__yaml__": "binary", "sha256": "<hex>", "len": n}` | content-addressed, no raw bytes in JSON |
| non-finite float (`.nan`, `.inf`, `-.inf`) | `{"__yaml__": "float", "value": "nan" | "inf" | "-inf"}` | JSON has no token; `allow_nan=False` would raise |
| non-`str` mapping key (`1:`, `true:`, `null:`) | **unsupported** → `normalized_sha256=None`, `normalization_error="non-string key at <path>"` | YAML key equality collapses `1`/`true` ("last wins" across types); dx reads no such manifest |
| recursive alias (`a: &a [*a]`) | **unsupported** → `None`, error `"cycle at <path>"` (detected by an id-set walk before `json.dumps`) | `json.dumps` raises `ValueError: Circular reference` |
| duplicate keys | PyYAML keeps the last silently; NMD hashes what was parsed; the raw digest differs from a file without the duplicate | documented limitation; refusing duplicates is a separate change |
| anchors / merge keys (`<<:`) | resolved by `safe_load` before hashing | the digest covers effective values |
| `str` subclasses / ordered mappings | plain `dict`/`str` after `safe_load`; no special case | — |

Any other type (none known from `safe_load`) → unsupported with its type
name in the error. Tests cover every row.

## 5. Capture at consumption (`cmd_run.py`, `cmd_merge.py`)

`dx run` resolves its configuration before pxx starts: route
(`get_route_for_role`), approval, review flags, branches, ledger path,
roles path, evidence root. **At that point**, and not later, the run builds
one immutable record and serialises it once:

```python
@dataclass(frozen=True)
class EffectiveConfig:
    snapshot: ConfigSnapshot
    overrides_env: tuple[tuple[str, str], ...]   # DX_CONFIG, DX_LEDGER_REPO, DX_ROLES_PATH, DX_EVIDENCE_DIR, PSOPERATOR_REPO — present ones, read here
    overrides_cli: tuple[tuple[str, str], ...]   # --evidence-dir, --no-evidence, --task-branch, --review* as given
    resolved: tuple[tuple[str, str], ...]        # ledger_repo, roles_path, evidence_root, branches/review/approval as canonical JSON or "null", route endpoint/model/provider/timeout
    captured_utc: str
    effective_json: bytes                        # canonical JSON of all of the above, produced here
    effective_sha256: str                        # sha256(effective_json)
```
The record is passed by value through the run to `_emit_evidence`, which
writes `effective_json` **verbatim** as `artifacts/config.json` and never
calls the loader, `os.environ` or `args` again for it. The check
`manifest_digest` is `ok` iff the record exists and
`sha256(effective_json) == effective_sha256` at write time (a cheap
tamper/mutation guard on the bytes actually written), `path=
"artifacts/config.json"`, `detail="normalized <64 hex or null> raw <64
hex> effective <64 hex>"`. Object identity is not relied on anywhere: the
bytes captured at consumption are the bytes written.

`dx merge` captures its record at the gate's resolution point (before the
signature step) the same way; its bundle carries the same artifact and
check.

`artifacts/config.json` (the serialised record) also carries one
**informational** field added at emission, outside `effective_json`'s
digest: `post_run_raw_sha256` — a second `read_bytes()` of the same path at
emission, `"<hex>"`, or `"unavailable: <reason>"` on any `OSError`. It is
not a check and cannot fail emission.

Schema names unchanged. The bundle README gains one human line with the
abbreviated digests and a pointer to `config.json` for the full values.
`SHA256SUMS` covers the new artifact.

## 6. TOCTOU
The binding is the consumed snapshot and the record built at consumption;
nothing hashes a path before or after, and emission re-reads only for the
informational field. pxx receives its routing through the environment built
from the same mapping, so the record covers what pxx was told; pxx's own
config is out of scope. The bridge's separate `_ask_dx` processes each load
the file themselves; S3 does not reconcile those with the run's snapshot.
`validate_manifest()` (doctor) uses `force=True` and prints its own
snapshot, labelled as doctor's read.

## 7. Doctor
After a successful `validate_manifest()` in section 5, one line with
**full** digests, machine-readable, the line a D-11 read-back quotes:
`   digest: normalized=<64 hex|null> raw=<64 hex> bytes=<n> read=<utc>`
and, when `normalized` is null, a second line naming
`normalization_error`.

## 8. Tests
`test_config_loader.py`: one read per load (wrapped `Path.read_bytes`
counter); comment/whitespace/order edits change raw not NMD; a value edit
changes both; every row of §4.2 (timestamp, binary, nan/inf, non-string
key → None with reason, cycle → None with reason, duplicate key → raw
differs/NMD equal, anchors resolved); cache replacement on `DX_CONFIG`
change and on `force`; `get_config_snapshot()` never re-reads.
`test_cmd_run.py` / `test_cmd_merge.py`: `config.json` equals the record
captured before pxx ran; overrides recorded when set and absent when not;
a file edited between resolution and emission leaves the recorded digests
unchanged and sets `post_run_raw_sha256` to the new value; a file deleted
before emission yields `post_run_raw_sha256="unavailable: …"` and the
bundle is still written with the check ok; `--no-evidence` writes no
bundle (existing behaviour asserted next to the new one); a manifest with
an unsupported canonicalization still runs and records `normalized: null`
with the reason. `test_cmd_doctor.py`: the digest line prints full values
equal to the loader's snapshot. Docs: README evidence section (artifact,
check, boundary), bundle README line, `CHANGELOG` `[Unreleased]`, test
count sentence.

## 9. Acceptance
1. One read per load; digests from that read; one cached record.
2. The record is captured before pxx starts and written verbatim; the
   check verifies the written bytes against the captured digest.
3. Every §4.2 row behaves as the table says, with a test.
4. Informational post-run read never fails emission.
5. Doctor prints full digests.
6. No behaviour change for runs and merges beyond the artifact and check;
   suite, ruff, mypy green on 3.11–3.13; `[Unreleased]` entry; no version
   bump in this change.
