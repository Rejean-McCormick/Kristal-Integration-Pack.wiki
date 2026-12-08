# Authoring Kit Lot 1: Compatibility and Evidence

**Documentation review: October 27, 2026**  
**Integration Pack version: `0.3.0-alpha.1` (unchanged)**  
**Reader Framework pin: `11.0.0-draft.4` (unchanged)**

## What changed in the documentation

The Pack's `README.md` and `docs/LOT1_KIT_ALIGNMENT.md` identify **Kristal Authoring Kit `4.0.0-draft.4`** as the **lot-1 integration candidate**. The latter document reports a **byte-for-byte identical** copy of `contracts/v11-framework-pin.json` between the Pack and this candidate Kit. That pin checks **13 source files** from the exact Framework draft.4 checkout.

This is a **reported alignment**, not a verified Kit draft.4 test in this archive. The Kit repository itself was not part of the supplied Integration Pack code snapshot. The Pack's own `VERSION`, pin file, Python/Node entry points and approval boundaries remain unchanged.

## Do not conflate these two evidence sets

| Evidence | Date | Kit version | What it supports |
| --- | --- | --- | --- |
| Integration Pack v0.3 local qualification | October 17, 2026 | `4.0.0-draft.3` | Recorded temporary demo-workspace preflight, import/register, select and `check-v11`; the older Kit carried its draft.3 Framework pin |
| Lot-1 alignment note | October 27, 2026 | `4.0.0-draft.4` candidate | Reports matching draft.4 Framework pin; not proof of a fresh Kit execution, production readiness, or end-to-end qualification |

To verify a real local checkout **without changing data**:

1. Obtain the exact Framework `11.0.0-draft.4`, the candidate Kit `4.0.0-draft.4`, and this Pack `0.3.0-alpha.1` from independently trusted locations.
2. Confirm the Kit's `contracts/v11-framework-pin.json` is byte-for-byte identical to the Pack's file. A JSON parser alone does **not** prove equality.
3. Follow the candidate Kit's own `qualify-v11` instructions, using the correct checkouts and evidence directories; record the actual outcome instead of borrowing the draft.3 result.
4. Validate an incoming diK catalog using the Pack's read-only `v11-handoff`. Only after separate review may the Kit owner import, register, select or recover a catalog.

## Authority boundaries

- **Framework:** canonical KQ/KP/KA/KS identity contracts, source schemas, semantic validation and dictionary audits.
- **diK:** imported lexical snapshots and review proposals; an alpha.7 `dik-job.json` SHA-256 is a consistency receipt, not proof of source authenticity or human approval.
- **Integration Pack:** nonmutating Framework validation, coverage, derived views and handoff preflight. It never selects, publishes, installs the Kit or changes canonical data.
- **Authoring Kit:** explicit authorized catalog registration/selection and its recovery procedures.

**Blocked without further evidence:** real diK executable receipt qualification, full draft.4 Kit cross-repository run, public/multiuser Konstellation host authorization, production deployment, and independent upstream provenance.

See [[Home]], [[Compatibility-Matrix]], [[Qualification-and-Testing]], [[diK-to-Authoring-Kit-Handoff]], and the repository's `docs/LOT1_KIT_ALIGNMENT.md`.

## Référence propriétaire — snapshot du 7 décembre 2026

Scoped v11 handoff; not all authoring flows qualified.

### diK alpha.7 → Integration Pack 0.3 → Authoring Kit draft.4 (lot 1 candidate)

> **Mise à jour documentaire du 27 octobre 2026.** L'Authoring Kit **`4.0.0-draft.4`** est désormais le candidat lot 1 selon `LOT1_KIT_ALIGNMENT.md` (`LOT1_KIT_ALIGNMENT.md`), avec le même verrou Framework `11.0.0-draft.4` annoncé. Les essais croisés enregistrés le **17 octobre 2026** concernaient **l'Authoring Kit `4.0.0-draft.3`**, pas draft.4. Le snapshot du Pack ne contient ni le code du Kit draft.4 ni de nouvelle preuve de qualification croisée. Les étapes d'adoption ci-dessous restent des exemples **à vérifier sur le Kit autorisé**.

### 3. Adoption explicite **uniquement par l'Authoring Kit**

Après revue, dans le dépôt du Kit :

```bash
python tools/kristal.py import-dik-catalog /workspace \
  --catalog /nouveau-import/catalog.json --revision revison-humaine-001 \
  --register --artifact-id urn:review:001 --contract-id projet.dictionary.v11
python tools/kristal.py select-v11-catalog /workspace \
  --catalog <chemin-retourne-par-import-dik-catalog>
python tools/kristal.py check-v11 /workspace
```

Les chemins, droits et artefacts doivent être contrôlés par l'opérateur. Les commandes sont présentées comme un exemple de workflow, **pas** déclenchées par le Pack. En cas de crash Kit, utiliser les modes `recover-v11 status|finish|rollback` selon le journal; ne pas improviser une réparation à la main.

Source du dépôt : `docs/DIK_KIT_HANDOFF_V11.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
