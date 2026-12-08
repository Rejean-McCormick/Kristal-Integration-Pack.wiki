# Command-line Reference

Run commands from the Integration Pack repository root. Paths in examples are illustrative and must refer to actual checkouts or data.

## Framework v11 — Python

```text
python tools/v11_integration.py check|coverage|view \
  --framework DIR --registry FILE --graph FILE \
  --crosswalk FILE --catalog FILE \
  [--locale TAG | --locales TAG,TAG] [--out NEW_FILE]
```

- `check`: no locale flags.
- `coverage`: optional `--locales`, not `--locale`.
- `view`: required `--locale`, not `--locales`.
- All operations validate the pinned Framework first.

## Framework v11 — Node bridge

```text
node tools/kristal-bridge.mjs v11 --operation check|coverage|view \
  --framework DIR --registry FILE --graph FILE \
  --crosswalk FILE --catalog FILE [--locale TAG|--locales TAG,TAG] [--out NEW_FILE]
```

## diK/Kit handoff — Python or Node

```text
python tools/v11_handoff.py --framework DIR --catalog FILE \
  --registry FILE --crosswalk FILE [--graph FILE] [--locales TAG,TAG] \
  [--kit-import-candidate] [--dik-job FILE] [--out NEW_FILE]

node tools/kristal-bridge.mjs v11-handoff --framework DIR \
  --catalog FILE --registry FILE --crosswalk FILE \
  [--graph FILE] [--locales TAG,TAG] \
  [--kit-candidate yes] [--dik-job FILE] [--out NEW_FILE]
```

The `dik-job.json` check is allowed only in candidate mode. None of these commands **registers** or **selects** a catalog.

## Historical local Kompiler CLI

```text
node tools/kristal-bridge.mjs doctor
node tools/kristal-bridge.mjs run --query FILE --out NEW_FILE
node tools/kristal-bridge.mjs project --pack FILE --out NEW_DIRECTORY [--surface ID]
node tools/kristal-bridge.mjs author --action inspect|status|check|read-surface|build-v9|publish-v9 \
  --tool FILE --workspace DIR [--confirm ACTION]
```

The CLI rejects unsupported commands, unknown or duplicated flags, and arbitrary shell arguments. `author` write actions also require `KRISTAL_ALLOW_WRITE=1`.

## Installer, C3, checks

```text
python tools/install.py KONSTELLATION_PATH --status
python tools/install.py KONSTELLATION_PATH                  # preview
python tools/install.py KONSTELLATION_PATH --apply          # legacy only, guarded
python tools/install.py KONSTELLATION_PATH --rollback
python tools/check_c3_readiness.py --collection DIR --mode scan|validate-index
python tools/verify_manifest.py
```

See [[Framework-v11-Reader]], [[Legacy-Kompiler-Bridge]], [[Installer-and-Rollback]], and [[C3-Collection-Checks]].

## C1 — préparation de la lecture privée (configuration, non admission)

Le compilateur `tools/c1_private_reader_config.py` consomme une transmission C2 et un rapport C1 déjà produits. Il ne fait ni résolution lexicale supplémentaire ni admission canonique.

```bash
python tools/c1_private_reader_config.py --transmission HANDOFF.json --observations DIAGNOSTIC_DIR --framework FRAMEWORK_DIR --dik DIK_DIR --topic agriculture --output-root PRIVATE_OUTPUT --principal local-user
```

| Option | Contrat du parseur et du traitement |
|---|---|
| `--transmission` | Fichier JSON `koa.c2.handoff/1`, statut `PRIVATE_PRODUCTION_RECEIPTS_VERIFIED` |
| `--observations` | Répertoire contenant `C1-REF-SUMMARY.json` et `external-observations.jsonl` |
| `--framework`, `--dik` | Checkouts propriétaires nécessaires à la lecture ; le Framework est vérifié par le lecteur épinglé |
| `--topic` | Répétable, défaut `agriculture`, maximum 20 sujets distincts |
| `--large-mesh` | Exclusivement avec `--topic mesh-mesh-001` seul |
| `--output-root` | Hors sources et hors arbre Git ; création d'un nouveau répertoire |
| `--principal` | Principal autorisé par la configuration, défaut `local-user` |

Le traitement exige les indicateurs privés, les reçus vérifiés, zéro observation bloquée et les empreintes des entrées natives conformes au rapport. Il vérifie une observation par référence externe et par langue (`fr`, `en`, `es`, `it`, `fi`, `de`). Un mapping candidat reste candidat. Les sorties sont la configuration `v11-reader.local.json`, les fichiers `*.external.json` et `C1-READER-REPORT.json`. Ce rapport indique explicitement `reader_browser_tested: false`. Les chemins locaux implicites du script ne sont pas des prérequis universels : fournir les paramètres explicites sur un autre poste. Ne pas publier les configurations ou sidecars privés.

Source : `tools/c1_private_reader_config.py` et `tests/test_c1_private_reader_config.py` (inspection statique, tests non exécutés).

## KU3 candidate search — separate local index and server

The December 8 Python parsers declare:

```text
python tools/knowledge_search.py --v1 PATH --v2 PATH --run PATH --config PATH --output PATH
python tools/knowledge_search_serve.py --root PATH --reader light|kon --ui PATH --port PORT --reader-port PORT
```

These are candidate interfaces, not an installation recipe: use the pinned KU1/KU2 descriptors and owner-approved local inputs. The two server ports must be distinct integers in 1024–65535. The search process opens one verified read-only database and serves loopback HTML. Do not expose it externally. See [Derived Views and Coverage](Derived-Views-and-Coverage).

Sources: `tools/knowledge_search.py`, `tools/knowledge_search_serve.py`, `docs/KNOWLEDGE_SEARCH_CANDIDATE.md`.
