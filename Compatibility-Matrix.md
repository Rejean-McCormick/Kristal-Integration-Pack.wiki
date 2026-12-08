# Compatibility Matrix

This matrix distinguishes **source compatibility** from **completed end-to-end qualification**.

| Interface | Pinned or expected version | Evidence and limit |
| --- | --- | --- |
| Framework v11 | Exact `11.0.0-draft.4` checkout | `VERSION` plus 13 SHA-256-pinned files; local tests reported |
| Framework v11 view format | `kristal.integration.read-view/v11.0-draft.1` | Consumer accepts structurally compatible older draft.3-derived views; structural reading is not revalidation of canon |
| diK import receipt | `dik.large-import/1.0-candidate` from `1.0.0-alpha.7` | Synthetic shape, hash and idempotency key tested; **no actual diK binary output tested** |
| Authoring Kit — lot 1 candidate | **`4.0.0-draft.4`** | Repository documentation records a byte-for-byte Framework draft.4 pin alignment; no independent Kit draft.4 source comparison or end-to-end test is included in this Pack snapshot |
| Authoring Kit — historically qualified | **`4.0.0-draft.3`** | October 17 temporary demo-workspace import/register/select/check passed; that Kit checkout was pinned to Framework draft.3 |
| Arketype | `1.6.0` | Ecosystem documentation baseline; not runtime-qualified by this Pack |
| Kompiler protocol | `kompiler.capabilities` and `kompiler.context-pack` `1.0`/`1.1` | Local bridge validation; historical C5 against Kompiler 0.8 |
| Legacy state projection | Kristal v6 | Only derived from a compatible v7 Surface via Kompiler |
| Legacy Konstellation overlay | Historical unmodified `1.0.0-rc.2` source | Candidate with strict install refusal; no new production build or live browser requalification |
| Konstellation app runtime | Node.js 24.15+ recommended in upstream release environment | Pack's stand-alone CLI can use Node 22+; does not certify host application |

The Pack does **not** silently upgrade the Kit's own Framework pin, reinterpret old schema content, or bypass independent approval requirements. The `4.0.0-draft.4` alignment is an **October 27 documentation baseline**, not a repetition of the October 17 `draft.3` qualification. The actual Kit source, latest release state, and external approvals must be checked in the Kit repository.

See [[Authoring-Kit-Lot1-Alignment]] for the version/evidence split.

See [[Prerequisites-and-Pinning]], [[Qualification-and-Testing]], and [[Limits-and-Roadmap]].

## Référence propriétaire — snapshot du 7 décembre 2026

Version-specific alignment; not universal compatibility.

### Contrats produits et consommés

| Entrée ou sortie | Autorité | Usage |
|---|---|---|
| `kristal_semantic_graph`, `kristal_identity_registry` | Framework v11 | Entrées canon, validées en lecture |
| `kristal_external_crosswalk` | Framework v11 | Références Wikidata externes, preuve `KS` |
| `kristal_dictionary_catalog` + couches | Framework v11 / diK | Lecture de labels, priorités, hash et repli |
| `kristal_dik_coverage_report` | Framework v11 | Sortie de `coverage`, certitude de couverture lexicalement bornée |
| `kristal.integration.read-view/v11.0-draft.1` | Ce Pack | **Projection non canonique** de présentation, assertions KQ/KP intactes |
| `kompiler.context-pack/1.0-1.1` / projection v6 | Kompiler | Compatibilité historique, **pas** un décodeur générique v11 |

### Régression et protocole de qualification

```bash
node --test tests/*.test.mjs
python -m unittest discover -s tests -p 'test_*.py' -v
# Validation réelle du Framework (pas exécutée automatiquement par CI sans checkout explicite)
KRISTAL_FRAMEWORK_ROOT=/chemin/kristal-11.0.0-draft.4 node --test tests/v11.test.mjs
KRISTAL_FRAMEWORK_ROOT=/chemin/kristal-11.0.0-draft.4 python -m unittest tests.test_v11_integration -v
python tools/verify_manifest.py
```

**Refus testés** : propriété textuelle, Q Wikidata utilisé comme KQ, couches modifiées après hachage, Wikidata sans exactMatch accepté, mauvais namespace, conflit lexical, écrasement de sortie, dérive des outils/schémas Framework, entrée/projection invalide.

**Non qualifié / hors périmètre** : installation sur un Konstellation existant, build Astro/Svelte, parcours navigateur, politique de lecture multiutilisateur, authentification C1/C2, publication distante, migration diK/Authoring Kit, performance de 300 langues en production. L'overlay v10 ne doit pas être réinstallé sur une application Konstellation déjà intégrée.

Source du dépôt : `docs/ALIGNMENT_V11.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
