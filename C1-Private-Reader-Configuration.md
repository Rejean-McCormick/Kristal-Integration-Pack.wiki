# C1 Private Reader Configuration

**December 7, 2026 snapshot review.** December 7: Pack 0.3.0-alpha.1 has a private C1 reader-configuration path in addition to the strict v11 derived view; Framework draft.4 remains pinned.

## Strict path
Use Python 3.11+ and jsonschema with the exact Framework pin. `tools/v11_integration.py check` validates explicit registry, graph, crosswalk and catalog; `view` yields a noncanonical derived view; `coverage` separates direct/fallback evidence. New output paths only. No fallback for invalid pin/hash. The historical Kompiler bridge is separate.

## Private C1 path
Prefer a validated existing configuration. `tools/c1_private_reader_config.py` consumes an explicit native C2 transmission and already-produced C1 observations, plus selected Framework/diK roots and topic; output remains outside Git. It calls `dik.private_lexical.select_observation`, verifies hashes, ML6 profile and absence of promotion. Candidate/accepted declared exact external references can be shown only in this private presentation scope. No KQ/KP canonical admission. `--large-mesh` is only for MESH.

## Consumer contract
The strict `kristal.integration.read-view/v11.0-draft.1` preserves original assertions, stable semantic IDs, source digests and lexical status with `derived_only: true`. Kompiler's pinned private use and EncyKlopedia's structural preflight are distinct from public serving. No automatic lexical approval or public release flags.

## Repository evidence

- `docs/ai/USAGE_C1.md`
- `docs/BRANCH04_FINAL_READ_CHAIN.md`
- `tools/c1_private_reader_config.py`
- `tools/v11_integration.py`

Reported results come from these sources; application test campaigns were not rerun for this wiki update.
