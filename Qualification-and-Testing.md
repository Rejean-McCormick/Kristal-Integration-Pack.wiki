# Qualification and Testing

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** KU6/7 add the localized 13-section presentation model, opt-in HTTP and reader integration; KU8/9 describe content-addressed private catalog, replay, targeted startup, launcher and final private smoke evidence. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## Independent snapshot check — V11

`python -m pytest -q tests` on 2026-12-08: 53 passed, 16 skipped, one failure (`TestCards.test_native_v6`, missing `dik` module). The native V6 test is blocked by a missing sibling dependency, not a proof of a code regression. The independent 13-file Framework pin match from V10 still applies; real diK/Kit integration and private content were not qualified.

## Independent pin check — 2026-12-08

The supplied Integration Pack `contracts/v11-framework-pin.json` was checked against the supplied Framework using `python tools/v11/check_consumer_pin.py --consumer-pin <pack-pin-path>` from the Framework root. All **13/13** consumed file hashes matched and the checker returned `local_source_bytes_match: true` for `11.0.0-draft.4`. This is a read-only source-hash observation, not Kit registration, integration runtime certification, activation or publication permission.

**Local qualification record: October 17, 2026 · Integration Pack 0.3.0-alpha.1**

> **Historical evidence, not a draft.4 Kit test.** The later October 27 documentation identifies **Authoring Kit `4.0.0-draft.4`** as the lot-1 candidate with a reported matching Framework draft.4 pin. The actual Kit draft.4 code and a fresh qualification report were not supplied in this snapshot. See [[Authoring-Kit-Lot1-Alignment]].

The supplied qualification report records **29 passing Python tests and 15 passing Node tests** with locally available, pinned Framework draft.4 and Authoring Kit draft.3 sources. It also records a successful **temporary demo-workspace** sequence: Framework preflight → Kit `import-dik-catalog --register` → Kit `select-v11-catalog` → `check-v11`. The original graph was unchanged.

These are **recorded results for the source release**, not a claim that the wiki creation step repeated all cross-repository testing.

## Current private read limits (source FR)

> Source: `docs/QUALIFICATION_V11.md`. The scope, version and qualification limits of the cited source apply; the cited section reports prior owner evidence; the independent rerun, where applicable, is described separately.

<!-- koa-c1-docs-20261207:begin -->
> **Actualisation opérationnelle — 7 décembre 2026 :** Adaptation privée des observations diK et des graphes natifs validés pour le lecteur Konstellation ; pas de nouveau canon.  
> **Point d’entrée actuel :** Guide d’utilisation pour les humains et les IA (`docs/ai/USAGE_C1.md`) — commandes, interfaces, choix du périmètre, preuves et limites. Lire ce guide avant de suivre une procédure ancienne. Les états datés, anciens bilans et consignes de reprise ci-dessous restent des archives lorsqu’ils décrivent une situation antérieure ; les contrats, pins, verrous et preuves propriétaires restent applicables. Cette actualisation ne confère aucune qualification indépendante ni autorisation de publication.
<!-- koa-c1-docs-20261207:end -->

> **Historique uniquement :** ce rapport concerne Integration Pack **0.2.0-alpha.1** avec Framework draft.3 et Kit draft.1. Pour la nouvelle version, consulter QUALIFICATION_030_ALPHA1 (`docs/QUALIFICATION_030_ALPHA1.md`).

# Qualification de la candidate 0.2.0-alpha.1 — édition 2026-10-16

### Limites explicites

Les tests ci-dessus ne prouvent PAS que les routes réelles de Konstellation, les politiques de lecture, l'exécution Kompiler C5 distante, l'installation GitHub, les migrations de Kristals historiques, un dump Wikidata massif ou 300 langues ont été qualifiés. Les contrôles du consommateur JavaScript sont structurels : seule la validation Framework épinglée traite les références et preuves canoniques. Toute intégration hôte exige une revue de son propriétaire et une nouvelle qualification de bout en bout.

L'exécution regroupée de toute la suite Python avec l'environnement d'intégration activé a été interrompue dans l'environnement d'exécution ; les deux sous-suites (6 + 13 tests) ont ensuite été exécutées **séparément** avec succès. Il serait inexact de présenter le premier essai groupé comme réussi.

## Reproduce unit and integration checks

```bash
export KRISTAL_FRAMEWORK_ROOT=/absolute/path/to/Kristal-Framework-v11.0.0-draft.4
export KRISTAL_AUTHORING_KIT_ROOT=/absolute/path/to/Kristal-Authoring-Kit-4.0.0-draft.3
python -m unittest discover -s tests -p 'test_*.py' -v
node --test tests/*.test.mjs
python tools/verify_manifest.py
```

A GitHub Actions CI workflow exists at `.github/workflows/ci.yml`, with read-only tests and checksum verification. The published record **does not establish that a remote GitHub run has occurred**. Unit-only execution without external Framework/Kit sources does not establish the same cross-repository qualification.

## Specific negative gates recorded

- Wrong Framework version, schema/tool drift and malformed semantic identities.
- Modified dictionary layer digest, invalid namespace and incompatible lexical candidate layers.
- Unknown diK receipt, source pins / catalog digest mismatch, unrecognized transform, idempotency mismatch, and output overwrite attempts.
- Host overlay reinstall safeguards and legacy CLI restrictions.

## Explicitly not qualified

- Running the delivered executable **diK alpha.7** to generate the source receipt being checked. The recorded receipt tests used **synthetic contract-conforming fixtures**.
- Real massive Wikidata dumps, authenticated human review, multiuser Konstellation Reader Policies, public HTTP/browser flows, and Astro/Svelte full build.
- Production publishing, Kubernetes deployment, Manager/Bootstrap/C1/C2/C3 approvals, disaster recovery, or complete v11/diK TCK certification.
- Independent verification of the **Authoring Kit draft.4** pin or end-to-end draft.4 qualification. The tested draft.3 Kit checkout had a separate Framework draft.3 pin; the newer draft.4 match is documented but was **not** a rerun of these tests.

Read [[Limits-and-Roadmap]], [[Verification-and-Release]], [[Compatibility-Matrix]], and [[Authoring-Kit-Lot1-Alignment]] before declaring an environment ready.
