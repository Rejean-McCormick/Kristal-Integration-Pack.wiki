# Guarded Local Kit Actions

The Node CLI's historical `author` command delegates a **small allowlist** of actions to an existing Python Local Kit tool. It does not bundle or replace the Authoring Kit runtime.

## Actions

| Action | Default behavior |
| --- | --- |
| `inspect` | Read-only |
| `status` | Read-only |
| `check` | Read-only |
| `read-surface` | Read-only; forwarded with `--require-ready` |
| `build-v9` | Write-capable; explicitly gated |
| `publish-v9` | Write-capable; explicitly gated |

```bash
node tools/kristal-bridge.mjs author \
  --action inspect --tool /kit/tools/tool.py --workspace /kit/workspace
```

For `build-v9` and `publish-v9`, **both** are required: environment variable `KRISTAL_ALLOW_WRITE=1` **and** `--confirm` equal to the specific action. These flags prevent accidental writes; they do **not** establish owner authorization, domain correctness or full rollback qualification.

The new v11 Authoring Kit actions (`import-dik-catalog`, `select-v11-catalog`, `recover-v11`) are **not** part of the Pack's historical `author` allowlist. Execute them separately in the **Authoring Kit** under the project's review procedure.

See [[diK-to-Authoring-Kit-Handoff]] and [[Architecture-and-Ownership]].

## Référence propriétaire — snapshot du 7 décembre 2026

Local C1 profile; not public distribution.

### Kristal-Integration-Pack — Guide d’utilisation pour les humains et les IA

**État opérationnel local au 7 décembre 2026.** 0.3.0-alpha.1 ; Framework 11.0.0-draft.4 épinglé.

Adaptation privée des observations diK et des graphes natifs validés pour le lecteur Konstellation ; pas de nouveau canon.

### État observé et limites

Les sidecars ont été exploités par Konstellation sur les graphes privés réels. Le mode strict conserve ses conditions d’admission ; le mode privé n’autorise ni publication, ni modification des graphes. Le Pack est un adaptateur, non une qualification indépendante. La suite intégrale n’a pas été rejouée après consolidation. Ne pas réinstaller un overlay historique sur le lecteur déjà intégré.

Source du dépôt : `docs/ai/USAGE_C1.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
