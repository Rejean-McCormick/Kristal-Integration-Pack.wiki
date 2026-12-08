# Contract shapes in the snapshot

**Snapshot / référence : 2026-12-07.** Candidate projections; neither canonical source replacement nor public qualification.

Static extract of checked-in descriptors, not a validator. Nested constraints, references, composed schemas and native behavior must be checked in the original files.

[Related reference](Framework-v11-Reader) · [Home](Home)

## `contracts/knowledge-index.candidate.schema.json`

SHA-256: `0d2502faeed047061bc515968ab7454b3d2ac4d76d22059c31f2f55e5685a0cc`

- `title`: `"Private derived knowledge index candidate"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `format` | yes | const="koa.knowledge-index/1" |
| `publication_authorized` | yes | const=false |
| `semantic_authority` | yes | const=false |
| `reader` | yes | enum=["light","kon"] |
| `source_sha1` | yes | type="string"; pattern="^[a-f0-9]{40}$" |
| `catalog_sha256` | yes | type=["string","null"]; pattern="^[a-f0-9]{64}$" |
| `locales` | yes | const=["fr","en","es","it","fi","de"] |
| `maps` | yes | type="object"; additionalProperties={"$ref":"#/$defs/descriptor"} |
| `shards` | yes | type="object"; additionalProperties={"$ref":"#/$defs/descriptor"} |

Named definitions: `descriptor`.

## `contracts/knowledge-native-map.candidate.schema.json`

SHA-256: `baca3e8ae9902cd682be67dfbc4fc05629fd5c9f2f1c6ae0661190909ca05aa4`

- `title`: `"Private derived native knowledge map (candidate)"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `format` | yes | const="koa.knowledge-native-map/1" |
| `publication_authorized` | yes | const=false |
| `reader` | yes | enum=["light","kon"] |
| `id` | yes | type="string" |
| `namespace_id` | yes | type="string" |
| `graph_sha256` | yes | pattern="^[0-9a-f]{64}$" |
| `definitions` | yes | type="object"; additionalProperties=false |
