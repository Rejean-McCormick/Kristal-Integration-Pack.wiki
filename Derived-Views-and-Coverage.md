# Derived Views and Lexical Coverage

## Educational policy pilot — cross-repository declaration check (V11)

Integration Pack receives an approved canonical graph and dictionary catalogue and produces a derived read view; it pins draft.4 and does not supply canonical admission.

Five supplied owner handoff files declare the same 14 shared fields, including `koa.unesco-mt1-10-repo-handoff/1.0`, branch `unesco-mt1-10`, baseline 41 concepts, 14 target locales (`en fr es de nl sv da no nn fi et af it pt`), one branch Kristal with article projections, unreviewed Wikidata candidates, `NOT_PROVEN_FOR_ALL_14`, and `CANDIDATE_INTEGRATION_ONLY`. Automatic exact match, canonical write, public upload and deployment are all false. This is field-by-field agreement of declarations, not proof that a complete branch graph, source XML extraction or 14-language runtime is available.

## Read-view envelope

`view` produces `profile: kristal.integration.read-view/v11.0-draft.1`, with `derived_only: true`. The output contains:

- `source`: namespace and graph IDs plus SHA-256 of graph, registry, crosswalk and catalog; the Framework version producing this output is draft.4.
- `requested_locale` and `coverage_counts`.
- `presentation`: individual semantic references (`semantic_id`, `kind`, `lexical`) for the graph's KQ/KP, with only **approved `exactMatch`** external references when available.
- `assertions`: the original graph's assertions copied into the derived output, retaining canonical identity endpoints and typed values.

`presentation[].lexical.status` is one of `direct`, `fallback`, or `missing`. Direct means the requested locale supplies the label; fallback means a declared fallback locale did; missing means no eligible term was resolved. These categories must not be combined as if they were all verified native translations.

## Lexical precedence

The reader uses declared layer priorities and language fallbacks from the Framework catalog. Equal-priority conflicting terms are rejected rather than choosing one arbitrarily. The full Framework dictionary audit runs before producing a view.

The optional Node consumer `overlay/server/integrations/kristal-v11-read-view.mjs` applies defensive **structural** checks to the derived envelope; it does not replay Framework validation or check underlying canonical inputs.

## Important limits

- A localized word is **never** a new semantic ID.
- A read view is a presentation artifact, not the authority for a new KQ or KP.
- Coverage describes dictionary presence, not scientific correctness, social authority, policy access, or translation quality.
- The read-only Node consumer is **not** automatically installed as an HTTP route.

See [[Framework-v11-Reader]], [[Architecture-and-Ownership]], and [[Security-and-Trust-Boundaries]].

## Référence propriétaire — snapshot du 7 décembre 2026

Candidate path, not production release.

### Knowledge Update 2 — native definitions

Private candidate, no publication or semantic admission. Reuses immutable V1 observation maps and shards. Native maps are independent, per dataset, pinned to the exact graph and scope. A native definition is only projected if the predicate has an explicit matching definition label in a digest-verified curated layer (no conflicting label in the six known languages), or a curated dictionary has an explicit definition field. All other string assertions are counted, not promoted. Undeclared language stays `und`. Qualifiers and source references are retained. No independent fact or review certification. Wikidata descriptions remain external observations, candidate mappings never become accepted. No external sitelinks acquired. The audit is not an exhaustive semantic classification of all assertions. Light public catalog digests are snapshot pins; any drift requires review. No automatic text translation. V1 remains intact, new preview on 4179. Kon private API uses existing C1 principal, entity and context validation; projection files remain outside Git, and are served only as individual cards.

Source du dépôt : `docs/KNOWLEDGE_NATIVE_CANDIDATE.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).

## KU3 — candidate local knowledge search (December 8)

The KU3 index is a regenerable, noncanonical read model bound to KU1/KU2 source reports and descriptors. Two separate SQLite FTS5 files (Light and Kon) remain outside Git and the static site. Occurrences retain dataset, local identity, namespace and graph digest. Q mappings retain candidate/source status; matching labels never merge identities.

Searchable fields include eligible source labels, exact-language lexical observations, curated dictionary labels and aliases, KU2 definitions, and eligible Light document paths/titles/excerpts/headings plus source-bound candidate translations. Unknown language is `und`. Private Kon document inventory/full text is excluded. Counts represent occurrences, not unique concepts.

Queries use accent-insensitive word-prefix conjunction, weighted title/alias fields, exact KQ/Q lookup independent of language, locale/domain/type filters and bounded pagination. The loopback HTML service opens one verified database immutable/read-only; no download/API, CORS, remote requests or external dependencies. It is not authenticated multi-user publication; other local users and browser history are privacy considerations. Kon reader links still require authenticated KU2 identity and graph verification. No semantic inference, canonical write, matching approval or public deployment.

Source: `docs/KNOWLEDGE_SEARCH_CANDIDATE.md`.
