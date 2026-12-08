# Contrats présents dans le snapshot

**Snapshot / référence : 2026-12-07.** Contrats du dépôt ; aucune preuve de publication Roblox.

Inventaire statique des descripteurs, pas un validateur. Les contraintes imbriquées et références doivent être résolues dans les fichiers originaux.

[Page de référence](Catalogues-et-contrats) · [Home](Home)

## `schemas/city.schema.json`

SHA-256: `73329400fe2062875d9d8c636f4f70732daa1365ed890a791a8017bd8a6c63e6`

- `$id`: `"https://schemas.kincity.example/city.schema.json"`
- `title`: `"Kin City city"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `schema_version` | yes | type="string"; const="kincity.city/1.0" |
| `city_id` | yes | type="string"; pattern="^[a-z][a-z0-9_]*(\\.[a-z][a-z0-9_]*)*$" |
| `display_name` | yes | type="string"; minLength=1 |
| `seed` | yes | type="integer"; minimum=0 |
| `start_place_key` | yes | type="string"; pattern="^[a-z][a-z0-9_]*$" |
| `district_ids` | yes | type="array"; minItems=1; uniqueItems=true; items: type="string" |
| `layout` | yes | type="object"; additionalProperties=false |

## `schemas/place_recipe.schema.json`

SHA-256: `1445e899e094f74a6a807095f5ac639b999d4a2b9bb4bbf6c3980a5b5040e6a6`

- `$id`: `"https://kincity.example.invalid/schemas/kincity.place-recipe-1.0"`
- `title`: `"Kin City KC34 declarative place recipe contribution (NOT a Roblox runtime loader)"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `schema_version` | yes | const="kincity.place-recipe/1.0" |
| `place_key` | yes | enum=["city","city_hall","ekoh_tower","library","campus","justice_palace","innovation_lab","museum","orgo_center"] |
| `owner_branch` | yes | enum=["B01","B02","B03","B04","B05","B06","B07","B08","B10"] |
| `requires_contracts_version` | yes | const="KC34-DOC-1.0" |
| `recipe_revision` | yes | type="string"; minLength=1 |
| `seed_policy` | yes | const="CITY_SEED_XOR_PLACE_HASH" |
| `profiles_supported` | yes | const=["LITE","STANDARD","SHOWCASE"] |
| `decorations` | yes | type="array"; items: type="object" |
| `implementation_status` | yes | enum=["NOT_CONNECTED_TO_WORLD_BUILDER","INTEGRATION_PROPOSED","CONNECTED_STAGING"] |

## `schemas/spatial.schema.json`

SHA-256: `15c3809340347bc70e4534a0ba1ebe68482dbed3e6c5fa29149a2bc899dbfea1`

- `$id`: `"https://schemas.kincity.example/spatial.schema.json"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `schema_version` | yes | const="kincity.spatial/1.0" |
| `unit` | yes | const="stud" |
| `coordinate_system` | yes | type="string" |
| `ground_floor_elevation_studs` | yes | type="number" |
| `envelope_clearance_studs` | yes | type="number"; minimum=1 |
| `structures` | yes | type="array"; minItems=1; items: type="object" |
| `places` | yes | type="array"; minItems=1; items: type="object" |

Named definitions: `xyz`, `xzSize`.

## `schemas/doors.schema.json`

SHA-256: `448ca824c4f130a0d7aa494ed5747cfd1dd4b08c0c11e3eecd41c5791dc567e0`

- `$id`: `"https://schemas.kincity.example/doors.schema.json"`
- `title`: `"Kin City doors"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `schema_version` | yes | type="string"; const="kincity.doors/1.0" |
| `doors` | yes | type="array"; minItems=1; items: type="object" |
