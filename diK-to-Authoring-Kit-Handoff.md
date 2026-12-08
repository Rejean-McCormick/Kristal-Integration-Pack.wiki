# diK → Authoring Kit: Read-only Handoff

`tools/v11_handoff.py` is an optional preflight for incoming diK dictionary artifacts. **It does not import, register, select, activate, publish, or migrate anything.** It calls the pinned Framework draft.4 `tools/v11/interop_preflight.py` and rejects an unexpected result profile or input digests.

## Private read update and authority boundary (source FR)

> Source: `docs/DIK_KIT_HANDOFF_V11.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

<!-- koa-c1-docs-20261207:begin -->
> **Actualisation opérationnelle — 7 décembre 2026 :** Adaptation privée des observations diK et des graphes natifs validés pour le lecteur Konstellation ; pas de nouveau canon.  
> **Point d’entrée actuel :** Guide d’utilisation pour les humains et les IA (`docs/ai/USAGE_C1.md`) — commandes, interfaces, choix du périmètre, preuves et limites. Lire ce guide avant de suivre une procédure ancienne. Les états datés, anciens bilans et consignes de reprise ci-dessous restent des archives lorsqu’ils décrivent une situation antérieure ; les contrats, pins, verrous et preuves propriétaires restent applicables. Cette actualisation ne confère aucune qualification indépendante ni autorisation de publication.
<!-- koa-c1-docs-20261207:end -->

# diK alpha.7 → Integration Pack 0.3 → Authoring Kit draft.4 (lot 1 candidate)

> **Mise à jour documentaire du 27 octobre 2026.** L'Authoring Kit **`4.0.0-draft.4`** est désormais le candidat lot 1 selon `LOT1_KIT_ALIGNMENT.md` (`docs/LOT1_KIT_ALIGNMENT.md`), avec le même verrou Framework `11.0.0-draft.4` annoncé. Les essais croisés enregistrés le **17 octobre 2026** concernaient **l'Authoring Kit `4.0.0-draft.3`**, pas draft.4. Le snapshot du Pack ne contient ni le code du Kit draft.4 ni de nouvelle preuve de qualification croisée. Les étapes d'adoption ci-dessous restent des exemples **à vérifier sur le Kit autorisé**.

### Sécurité et version

- Le Pack verrouille **exactement Framework `11.0.0-draft.4`** et 13 fichiers du contrat/outillage v11 par SHA-256. Il rejette un Framework inattendu au lieu d'exécuter du code d'une autre version.
- Les schémas v11 et les outils de lecture utilisés gardent les octets observés en draft.3 ; le précontrôle draft.4 est un ajout. **Historiquement**, le Kit draft.3 avait son propre pin Framework draft.3. Le candidat Kit draft.4 est déclaré aligné sur le pin draft.4 dans le lot 1 ; une comparaison indépendante des fichiers et une qualification croisée restent nécessaires sur le code Kit réel.
- Le lecteur Node accepte les vues `read-view/v11.0-draft.1` générées depuis Framework draft.3 ou draft.4, **sans** confondre cette vérification structurelle avec une validation canonique.
- Pas de réseau, de téléchargement de dump, d'agent partagé, de fusion de KQ, d'équivalence par libellé ni de modification Konstellation.
- Le Pack **ne réinstalle pas** les overlays historiques sur une instance Konstellation déjà intégrée. Son installateur reste strict.

## Mode 1: inspect an existing v11 catalog

```bash
FW=/path/to/Kristal-Framework-v11.0.0-draft.4
S="$FW/examples/v11"
python tools/v11_handoff.py \
  --framework "$FW" \
  --catalog "$S/dictionaries/catalog.json" \
  --registry "$S/identity-registry.example.json" \
  --crosswalk "$S/external-crosswalk.example.json" \
  --graph "$S/semantic-graph.example.json" \
  --locales fr-CA,en
```

`--locales` requires `--graph`. Without either, the preflight can focus on catalog and identity metadata without computing graph coverage.

## Mode 2: review an incoming diK alpha.7 snapshot

Use the unmodified `catalog.json` and `dik-job.json` **inside the same content-addressed snapshot directory**, with registry and crosswalk inputs matching the job receipt:

```bash
python tools/v11_handoff.py \
  --framework "$FW" \
  --catalog /snapshots/KEY/catalog.json \
  --registry /workspace/identity-registry.json \
  --crosswalk /workspace/external-crosswalk.json \
  --kit-import-candidate \
  --dik-job /snapshots/KEY/dik-job.json \
  --out ./preflight.json
```

`--kit-import-candidate` requires incoming dictionary layers of kind `wikidata` only. The optional receipt check binds the catalog and inputs to a specific diK alpha.7 import; this is **not** proof that a human has approved the source data or match.

Node equivalent:

```bash
node tools/kristal-bridge.mjs v11-handoff \
  --framework "$FW" --catalog /snapshots/KEY/catalog.json \
  --registry /workspace/identity-registry.json \
  --crosswalk /workspace/external-crosswalk.json \
  --kit-candidate yes --dik-job /snapshots/KEY/dik-job.json
```

**Node uses `--kit-candidate yes`; Python uses `--kit-import-candidate`.** Do not interchange the flags.

## Mode 3: only after separate review, use the Kit

**Version scope:** commands below illustrate a separate Kit-owned workflow. The previous October 17 cross-repository exercise used **Kit `4.0.0-draft.3`**. The current **`4.0.0-draft.4` lot-1 candidate** is described in `docs/LOT1_KIT_ALIGNMENT.md`, but its executable and fresh test results were not supplied here. Verify the commands, checked-out Kit version, approved project and Framework pin **in the Kit repository** before executing any state-changing action.


In the **Authoring Kit** repository, not in this Pack:

```bash
python tools/kristal.py import-dik-catalog /workspace \
  --catalog /snapshots/KEY/catalog.json \
  --revision reviewed-001 --register \
  --artifact-id urn:reviewed:dictionary:001 \
  --contract-id project.dictionary.v11

# Use the returned catalog revision path after checking the result:
python tools/kristal.py select-v11-catalog /workspace \
  --catalog /path/returned/from/import
python tools/kristal.py check-v11 /workspace
```

The Authoring Kit owns state registration, catalog selection and recovery (`recover-v11`). A `preflight_pass` response is **not** a selection decision.

See [[diK-Alpha7-Receipts]], [[Architecture-and-Ownership]] and [[Qualification-and-Testing]].
