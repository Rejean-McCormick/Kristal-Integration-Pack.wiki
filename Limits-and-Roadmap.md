# Limits and Roadmap

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** Status PRIVATE_KNOWLEDGE_FINAL_QUALIFICATION_READY is scoped to the dated private pinned Windows chain. The later ML6 normal reader and general production rollout are distinct. Framework draft.4 and owner pins remain unchanged. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## Current release boundaries

- The Pack is a **candidate** read-only v11 adapter and a separately guarded legacy Konstellation/Kompiler overlay.
- No canonical KQ/KP mutation, schema migration, dictionary activation, authoring registration, or publication is performed by the v11 path.
- The old v6 projection requires a compatible v7 Surface; it cannot generally convert v9, v10 or v11 semantic states.
- The real diK alpha.7 executable and a production-size Wikidata dump have **not** been qualified end-to-end in this Pack release.
- Full Konstellation build, browser tests, multiuser policy enforcement and live Kompiler HTTP integration are still separate.
- No production signatures, reviewer authentication or C1/C2/C3 release gates are implemented here.

## Priorities for a future stable integration

1. Re-run the handoff against the **exact distributed diK alpha.7 artifacts**, using representative and permissioned source data.
2. Qualify the Authoring Kit and Framework on common reviewed pins, including crash recovery and registered catalog revisions.
3. Complete Konstellation owner integration and enforce per-principal Reader Policies across all Kompiler requests; only then consider shared deployment.
4. Perform source and browser tests on the actual host at its supported Node version, plus failure and authorization negative tests.
5. Qualify C3 and any public/private distribution through the responsible owner systems; avoid new navigation or publishing authorities.
6. Review and version the contract manifests whenever a Framework validator or semantic schema changes.

The architecture should remain **non-canonical at the Integration Pack boundary**. Stabilization is an evidence and integration effort, not an invitation to infer identities from labels.

See [[Qualification-and-Testing]] and [[Architecture-and-Ownership]].

## Référence propriétaire — snapshot du 7 décembre 2026

Qualification scope, not blanket runtime qualification.

### Introduction

<!-- koa-c1-docs-20261207:begin -->
> **Actualisation opérationnelle — 7 décembre 2026 :** Adaptation privée des observations diK et des graphes natifs validés pour le lecteur Konstellation ; pas de nouveau canon.  
> **Point d’entrée actuel :** Guide d’utilisation pour les humains et les IA (`ai/USAGE_C1.md`) — commandes, interfaces, choix du périmètre, preuves et limites. Lire ce guide avant de suivre une procédure ancienne. Les états datés, anciens bilans et consignes de reprise ci-dessous restent des archives lorsqu’ils décrivent une situation antérieure ; les contrats, pins, verrous et preuves propriétaires restent applicables. Cette actualisation ne confère aucune qualification indépendante ni autorisation de publication.
<!-- koa-c1-docs-20261207:end -->

> **Historique uniquement :** ce rapport concerne Integration Pack **0.2.0-alpha.1** avec Framework draft.3 et Kit draft.1. Pour la nouvelle version, consulter QUALIFICATION_030_ALPHA1 (`QUALIFICATION_030_ALPHA1.md`).

### Limites explicites

Les tests ci-dessus ne prouvent PAS que les routes réelles de Konstellation, les politiques de lecture, l'exécution Kompiler C5 distante, l'installation GitHub, les migrations de Kristals historiques, un dump Wikidata massif ou 300 langues ont été qualifiés. Les contrôles du consommateur JavaScript sont structurels : seule la validation Framework épinglée traite les références et preuves canoniques. Toute intégration hôte exige une revue de son propriétaire et une nouvelle qualification de bout en bout.

L'exécution regroupée de toute la suite Python avec l'environnement d'intégration activé a été interrompue dans l'environnement d'exécution ; les deux sous-suites (6 + 13 tests) ont ensuite été exécutées **séparément** avec succès. Il serait inexact de présenter le premier essai groupé comme réussi.

Source du dépôt : `docs/QUALIFICATION_V11.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
