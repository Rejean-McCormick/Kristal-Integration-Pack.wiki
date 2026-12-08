# Historical Konstellation Overlay

The Integration Pack includes **candidate source overlays** for an older Konstellation + Kompiler integration:

- `overlay/server/integrations/kompiler-bridge.mjs` — local HTTP bridge.
- `overlay/src/components/KompilerPanel.svelte` — optional UI component.
- `overlay/server/integrations/kristal-v11-read-view.mjs` — defensive v11 derived-view consumer, **not installed automatically**.

The legacy bridge provides these Konstellation routes where intentionally installed in a compatible host:

| Method | Route | Role |
| --- | --- | --- |
| GET | `/api/kompiler/capabilities` | Query local backend capabilities |
| POST | `/api/kompiler/validate` | Validate a Kompiler request |
| POST | `/api/kompiler/run` | Execute an authorized query |
| POST | `/api/kompiler/projection` | Request a derived projection |

## Branch 04 read producer boundary

> Source: `docs/BRANCH04_FINAL_READ_CHAIN.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

**Scope:** `TARGET_DESIGN` plus named local tests; not a public release, current Git HEAD or production assertion.

The Pack is the **producer** of `kristal.integration.read-view/v11.0-draft.1`. Its `tools/v11_integration.py` delegates input and lexical validation to the exact pinned Framework 11.0.0-draft.4 checkout. It returns stable KQ/KP/KA/KS references, original assertions, source SHA-256s, `direct/fallback/missing` lexical statuses and accepted Wikidata exactMatch annotations. `derived_only: true` is mandatory.

**Consumer evidence (scope-specific):** Kompiler 0.8.0-alpha.1 already pins the Pack tool and Framework pin hashes, calls a local-only view on explicit consent, then creates a Context Pack. In this branch an independent EncyKlopedia private Node preflight also checks the actual Pack output against the same four source files. It reports `STRUCTURALLY_VERIFIED_NOT_PUBLIC` rather than creating a public article. The Pack itself is unmodified; its existing hashed release manifest remains valid.

**Do not add:** public release flags, auto-approval of lexical candidates, a new Framework registry owner, implicit conversion to a v6 Context Pack, or an EncyKlopedia public-serving route.

**Verification:** `KRISTAL_FRAMEWORK_ROOT=... python -m unittest tests.test_v11_integration -v`; Kompiler's `test_v11_cross_reader_preflight.py` with three explicit repository roots; EncyKlopedia's `npm run verify`. The actual Framework checkout was available only as a separate, supplied snapshot and was not modified by this branch.

## Before even considering installation

The provided 2026-10-12 Konstellation snapshot **already had an integration** with different bridge/panel bytes. Its status check returned **`DO_NOT_REINSTALL_EXISTING_INTEGRATION`**. **Do not run `--apply` to replace that existing owner integration.** Coordinate any changes in the Konstellation-owned repository.

On a separately verified **unmodified historical** Konstellation `1.0.0-rc.2` checkout only, the installer can preview, apply and roll back the original overlay. See [[Installer-and-Rollback]].

## Application qualification not included

- No complete Astro/Svelte application build or browser end-to-end test was performed against the supplied host.
- Shared/multiuser integration is **blocked** until reader-specific upstream Kompiler authorization is enforced for every request.
- This Pack neither deploys Konstellation nor creates an alternative fleet or concept navigator.
- The v11 read-view module is not a new public HTTP service.

See [[Legacy-Kompiler-Bridge]] and [[Security-and-Trust-Boundaries]].
