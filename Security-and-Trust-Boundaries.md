# Security and Trust Boundaries

The Pack is intentionally **read-only by default** and rejects operations it cannot authorize or verify.

## Local bridge security rules

> Source: `docs/SECURITE.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

The bridge permits only local loopback HTTP (`127.0.0.1`, `localhost`, or `[::1]`) with no URL credentials/path or redirects. The CLI caps response bodies at 8 MB and the Konstellation overlay caps them at 2 MB by default; both enforce request timeouts and an explicit endpoint allowlist.

Konstellation's route adapter requires **both** `read` and `kompiler` scopes where installed, along with its existing origin/auth/rate-limit checks. The local-scoped feature is opt-in (`KONSTELLATION_ENABLE_KOMPILER_LOCAL=true`). A remote/shared deployment must **not** enable it until the principal's Reader Policy and allowable upstream targets are bound **unavoidably** to every Kompiler request. The bridge does not currently prove this mapping.

- Never forward a Konstellation principal's wide service token into Kompiler as an implicit right to all sources.
- Protect Context Packs, JSON projections, receipts and source metadata. They may contain confidential content even if the state is described as a “derived view.”
- `/v1/projections/v6` creates a derived representation only when a compatible v7 Surface is available, and cannot certify or publish a Kristal state.
- CLI authoring is limited to named Kit actions; `build-v9`/`publish-v9` require `KRISTAL_ALLOW_WRITE=1` plus exactly matching `--confirm`. This does not substitute for owner authorization or a transaction rollback service.
- C3 `scan` / `validate-index` checks local **structure**, not independent qualification, consent, release, publication, or activation.
- No scripts in this pack write to `kristal-public`, `kristal-private`, Manager, Bootstrap, or GitHub. `GitSink.bat` is a legacy utility that is **not** invoked by the integration workflow.
- Backups are checksummed and rollback refuses upstream drift; existing Konstellation integrations differing from the packaged overlay are **not overwritten**.

### Negative tests to retain

Unsupported protocol/version, fake target ID, nonloopback origin, redirect, unauthorized endpoint, oversized response, unknown CLI option, existing output directory, modified owner bridge, wrong contract-set SHA, missing public C3 index, unauthorized reader scope.

## Framework v11 / diK

- Run only the **exact SHA-256-pinned** Framework `11.0.0-draft.4` validators and preflight code.
- Keep KQ/KP/KA/KS separate from display terms and Wikidata Q/P identifiers.
- Accept only reviewed `accepted + exactMatch` crosswalk semantics; no fuzzy-label identity inference.
- Preserve originals. Reports generated with `--out` must go to new paths.
- A diK `dik-job.json` receipt proves consistency of selected files, not approval, upstream authenticity or authority to select a catalog.
- Kit catalog registration and selection always remain **distinct, explicit owner operations**.

## Local Kompiler access

The stand-alone bridge permits **loopback HTTP only** (`localhost`, `127.0.0.1`, `[::1]`), disallows redirects, embeds no URL credentials and applies a 30-second request timeout and 8 MB response cap. The legacy Konstellation overlay uses its own origin/scope/size checks; the supplied security notes describe a default **2 MB** response cap there.

Secrets belong in scoped environment variables (for example `KOMPILER_TOKEN`), never in committed source or wiki examples. Derived Context Packs and projection receipts can still expose confidential data.

## Multiuser warning

**Do not enable the legacy Kompiler route for shared/multiuser traffic.** The source documentation does not demonstrate an unavoidable mapping from every Konstellation reader's policy and target privileges to each upstream Kompiler request. A global service credential is not a substitute for per-reader authorization.

## Publication and owner boundaries

- The Pack does not publish to GitHub, rewrite private/public collections, operate Manager, create signed commitments, or activate Kristals.
- C3 structural diagnostics are not independent C1 or C2 grants.
- Historical overlay installation/rollback is guarded and does not supersede Konstellation owner review.
- `GitSink.bat` and `ZmartZnap.pyw` are retained provenance utilities, not part of the documented v11 operation flow; do not run them for this workflow.

See [[Installer-and-Rollback]], [[diK-to-Authoring-Kit-Handoff]], and [[Limits-and-Roadmap]].
