# Prerequisites and Framework Pinning

## Independent pin check — 2026-12-08

The supplied Integration Pack `contracts/v11-framework-pin.json` was checked against the supplied Framework using `python tools/v11/check_consumer_pin.py --consumer-pin <pack-pin-path>` from the Framework root. All **13/13** consumed file hashes matched and the checker returned `local_source_bytes_match: true` for `11.0.0-draft.4`. This is a read-only source-hash observation, not Kit registration, integration runtime certification, activation or publication permission.

## Required tools

- Python 3.11+ with the Framework's `jsonschema` runtime dependency.
- Node.js 22+ for the stand-alone CLI; use Node 24.15+ when reproducing the historical Konstellation release environment.
- Exact local Framework `11.0.0-draft.4` for v11 checks and handoff.
- Optional Kompiler service for **legacy** commands only, reachable on a local loopback interface.

## What the v11 pin protects

`contracts/v11-framework-pin.json` specifies the profile `kristal-integration-framework-pin/v11.0-draft.4`, exact Framework version and SHA-256 of **13** consumed files: `VERSION`, eight v11 schema files and four v11 Python tool files. The list includes `tools/v11/interop_preflight.py`.

Before importing or running Framework validators, `tools/v11_integration.py` checks the exact version and content hashes. A different Framework checkout is a **review requirement**, not a reason to force execution.

```bash
python tools/v11_integration.py check \
  --framework /absolute/path/to/Kristal-Framework-v11.0.0-draft.4 \
  --registry /path/registry.json --graph /path/graph.json \
  --crosswalk /path/crosswalk.json --catalog /path/catalog.json
```

For historical **Kompiler v10** live tests, `contracts/contract-set.json` is a different source with a different trust model. Its SHA-256 must be obtained and approved independently for the actual Framework checkout; do **not** copy a digest from an old C5 report as a universal production value.

## Files deliberately not bundled

- Framework checkout and upstream executable dependencies.
- Authoring Kit and diK runnable distributions.
- Real Wikidata snapshots, secrets, local Kristal collections, and production Reader Policies.

See [[Verification-and-Release]] and [[Security-and-Trust-Boundaries]].

## Référence propriétaire — snapshot du 7 décembre 2026

Exact release-specific pins; no silent upgrades.

### Lot 1 — Authoring Kit draft.4 consumer alignment (2026-10-27)

**Status:** documented alignment; independent Kit draft.4 qualification is not included in this Integration Pack snapshot.

### Baselines

- Integration Pack source: **`0.3.0-alpha.1`** (unchanged).
- Required Kristal Framework checkout: **`11.0.0-draft.4`**, pinned by **13** file-level SHA-256 digests in `contracts/v11-framework-pin.json` (unchanged).
- Documented Authoring Kit lot-1 candidate: **`4.0.0-draft.4`**. The October 27 lot-1 record reports a **byte-for-byte identical** Framework draft.4 pin file to the Pack's file; Kit source was not provided here for independent verification.
- Historical cross-repository qualification on October 17 used **Authoring Kit `4.0.0-draft.3`** with a separate draft.3 pin, using an isolated temporary demo workspace. That test result must **not** be represented as a fresh draft.4 run.

Source du dépôt : `docs/LOT1_KIT_ALIGNMENT.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, issus du rapport historique et distincts des vérifications V10).
