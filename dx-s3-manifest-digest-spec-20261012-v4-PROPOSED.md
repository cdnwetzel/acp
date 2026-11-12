# S3 — dx manifest-digest evidence: specification v4 (corrections to v3) — PROPOSED

Status: **for approval; not implemented** — implementation starts only on
cwe's word, on a feature branch, with independent review; no merge, release
or host adoption follows from approval. Against dx main `cf155fb`. v4 = v3
with three corrections from review: the self-referential digest, the
binary-encoding claim, and the secret-fingerprint wording with redaction of
observation errors. Everything else in v3 (and v2 §§1, 2, 4.1, 6, 7, 8, 9)
stands.

## C1. The effective digest lives outside the bytes it hashes (replaces v3 R2's `config.json` field list and check)

`artifacts/config.json` is the captured record **without** any digest of
itself. Its fields: `manifest` (path, raw_sha256, normalized_sha256 or
null, normalization_error or null, size_bytes, read_utc), `overrides_env`,
`overrides_cli`, `resolved`, `captured_utc`, `redaction.findings`.

`effective_sha256 = sha256(the exact bytes of config.json as captured)` is
computed once at capture and carried in the run's `EffectiveConfig` record,
then written to **two places outside the artifact**: the bundle
`manifest.json` check entry (`checks.manifest_digest.detail`, together with
the raw and normalized digests, all full-length) and the bundle README's
digest line. `SHA256SUMS` (boundary 4) independently covers `config.json`
as it covers every artifact.

Check `manifest_digest`: `ok` iff the captured record exists and
`sha256(bytes written to config.json) == effective_sha256` **held in the
record, not read from the file**. The check now genuinely verifies the
written artifact against a value the artifact does not contain. Test: a
byte flipped in `config.json` after emission fails `SHA256SUMS`; a
`config.json` whose bytes differ from the captured bytes at write time fails
the check; the check value in `manifest.json` equals an independent
`sha256sum artifacts/config.json`.

## C2. Binary is content-addressed, not reversible (corrects v3 R1)

`{"t:binary": {"sha256": "<hex>", "len": n}}` identifies binary content; it
cannot reconstruct it. The tagged form is therefore **reversible for the
supported round-trip types only**: mappings with string keys, lists, `str`,
`bool`, `int`, `None`, finite `float`, and `timestamp` (ISO 8601 round-trips
to the same `date`/`datetime`). Binary and non-finite floats are
canonicalised for digesting, not for reconstruction. Tests split
accordingly: a round-trip test over the supported types (parse → tag →
reconstruct → equal), and a digest-only test for binary and non-finite
floats (same input → same digest; different content → different digest;
no reconstruction asserted).

## C3. Hashes fingerprint; they do not store (corrects v3 R3's last paragraph) — and observation errors are redacted

Corrected claim: no digest boundary **stores plaintext**. A digest of a
secret-bearing configuration still fingerprints it: anyone holding a
candidate file can confirm or deny that it is the one a run used. That is
the raw digest's purpose (a read-back compares it with the dated backup),
and it is a property to state, not to deny: the bundle lets a reader test
"is this the manifest?" and never "what is in the manifest?".

`artifacts/config-observed.json`'s `unavailable` field is passed through
the bundle's redaction filter before the write, like every other artifact
string, because an `OSError` message can carry a path or a filename an
operator chose. Test: an observation error containing a credential-shaped
string is written as `[REDACTED:<label>]`.

Endpoint normalisation for `resolved.route.endpoint` is stated fully:
`scheme://host[:port]/path` — userinfo, **query and fragment** removed.
Tests: `http://u:p@h:1/p?k=v#f` records as `http://h:1/p`, with a redaction
finding for the userinfo and a `route.endpoint_stripped: ["userinfo",
"query", "fragment"]` note listing what was removed.

## C4. Tests and acceptance (adds to v3 R5)

- C1: the three tests above; `manifest.json`'s check detail carries the
  three full digests; `config.json` contains no `effective_sha256` key
  (asserted).
- C2: round-trip over supported types; digest-only for binary and
  non-finite floats; the claim text in docs says "content-addressed" for
  binary.
- C3: observation-error redaction; query and fragment removal; the
  `endpoint_stripped` note.
- Acceptance adds: 9. No artifact contains a digest of itself. 10. The
  docs state that digests fingerprint configuration and store nothing.
