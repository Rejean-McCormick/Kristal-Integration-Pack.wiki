# Kristal Integration Pack Wiki

<!-- koa-wiki-source-review-20261223:begin -->
> **Source review — 23 December 2026.** The 11 December KU1–KU9 record adds a private Knowledge Gateway, exact contextual identity and scoped consultation with unchanged canonical ownership.
>
> **Version/scope: ** 0.3.0-alpha.1 (private integration candidate). See [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23) for sources, limitations and dated evidence.
<!-- koa-wiki-source-review-20261223:end -->

> **December 7, 2026 snapshot update.** December 7: Pack 0.3.0-alpha.1 has a private C1 reader-configuration path in addition to the strict v11 derived view; Framework draft.4 remains pinned.

- [C1 Private Reader Configuration](C1-Private-Reader-Configuration)
- [Architecture multilingue cible](Architecture-multilingue-cible)

**Version: 0.3.0-alpha.1 · Status: integration candidate, not production-qualified**

The Kristal Integration Pack connects selected **Konstellation**, **Kompiler**, **Kristal Framework v11**, **diK**, and **Kristal Authoring Kit** workflows without making itself an identity authority, canonical editor, or publisher.

It has two independent integration paths:

1. **Framework v11 read-only tools:** validate semantic inputs, calculate lexical coverage, generate a derived reading view, and preflight diK dictionary handoff to the Authoring Kit.
2. **Legacy Konstellation/Kompiler bridge:** query local Kompiler, produce a Context Pack and, when a suitable v7 Surface exists, request a *derived* v6 projection. Historical overlay installation is guarded and **not appropriate for an already integrated Konstellation checkout**.

## Current compatibility baseline

| Component | Baseline in this release | Meaning |
| --- | --- | --- |
| Integration Pack | `0.3.0-alpha.1` | This wiki documents its source and tested interfaces |
| Kristal Framework | `11.0.0-draft.4` | Exact-version and SHA-256-pinned v11 tools/contracts |
| diK | `1.0.0-alpha.7` | Candidate dictionary snapshots and `dik-job.json` receipts |
| Kristal Authoring Kit | **`4.0.0-draft.4` (lot 1 candidate)** | Documented to use the same Framework draft.4 pin; independent qualification not established by this Pack snapshot |
| Arketype | `1.6.0` | Ecosystem template builder, not an identity authority |
| Konstellation / Kompiler | Historical v10/v6 bridge | Compatibility maintained; full host deployment not requalified |

**Evidence boundary (October 27, 2026):** the Pack's recorded October 17 cross-repository test used **Authoring Kit `4.0.0-draft.3`** and a temporary workspace. The later **draft.4 lot-1 pin alignment** is recorded in `docs/LOT1_KIT_ALIGNMENT.md`; the Kit draft.4 source and a fresh cross-repository test result were not included with the Pack snapshot. Do not treat the documented alignment as a production release or a new passing test run. See [[Authoring-Kit-Lot1-Alignment]].

## Start here

- [[Getting-Started]] — setup and a first read-only v11 check.
- [[Architecture-and-Ownership]] — who owns what in the ecosystem.
- [[Framework-v11-Reader]] — `check`, `coverage`, and `view`.
- [[diK-to-Authoring-Kit-Handoff]] — verified handoff with no automatic activation.
- [[Legacy-Kompiler-Bridge]] — historical Context Pack and v6 projection path.
- [[Qualification-and-Testing]] — precise executed evidence and remaining gaps.
- [[Authoring-Kit-Lot1-Alignment]] — draft.4 candidate alignment versus historical draft.3 test evidence.

This wiki is documentation for the **delivered Pack**. It does not imply that a wiki publishing step, GitHub deployment, real Wikidata bulk import, or Konstellation production test has occurred.

## December 8 candidate: KU3 Knowledge Search

A new local, regenerable SQLite FTS5 search candidate adds separate Light and Kon indexes; it does not replace the Framework or reader authorization. See [Derived Views and Coverage](Derived-Views-and-Coverage) and [CLI Reference](CLI-Reference). Integration and real-corpus performance remain unqualified.
