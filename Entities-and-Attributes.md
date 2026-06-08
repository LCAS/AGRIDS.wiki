# Entities and Attributes

AGRIDS stores vineyard map data as FIWARE Orion entities. The data model is hierarchical:

![AGRIDS entity hierarchy](https://github.com/user-attachments/assets/c1c52435-7a3f-4c42-8eb3-52b9d3ce1617)

```text
Vineyard
  BlockArea
  Block
    VineRow
      Vine
        Photo
  point / line / polygon infrastructure
```

`Vineyard`, `Block`, `BlockArea`, `VineRow`, `Vine`, and `Photo` use capitalised type names. Infrastructure features use lowercase Orion types: `point`, `line`, and `polygon`.

> [!IMPORTANT]
> Keep `vineyard_id` consistent across related entities. It is the main key the web app uses to load, group, visualise, and export a vineyard.

## Entity Summary

| Entity type | Purpose | Key relationship |
| --- | --- | --- |
| `Vineyard` | Top-level vineyard/site record | `vineyard_id` |
| `BlockArea` | Zone or management block area | `vineyard_id` |
| `Block` | Variety or planting block | `vineyard_id` |
| `VineRow` | Row line within a block | `vineyard_id`, `block_id` |
| `Vine` | Individual vine point | `vineyard_id`, `vine_row_id` |
| `Photo` | Image or sensor file reference | `vine_id`, `storage_url` |
| `point` | Infrastructure point | `vineyard_id` |
| `line` | Infrastructure line | `vineyard_id` |
| `polygon` | Infrastructure polygon | `vineyard_id` |

## Vineyard

The top-level spatial entity for a vineyard site.

Important attributes:

- `vineyard_id`: user-facing vineyard identifier used by the web app.
- `name`: vineyard name.
- `street_address`: address or site description.
- `owner`: owner or organisation.
- `geom`: vineyard geometry, stored as `geo:json`.

Example shape:

```json
{
  "id": "<uuid>",
  "type": "Vineyard",
  "vineyard_id": { "type": "String", "value": "riseholme" },
  "name": { "type": "String", "value": "Riseholme" },
  "street_address": { "type": "String", "value": "..." },
  "owner": { "type": "String", "value": "..." },
  "geom": {
    "type": "geo:json",
    "value": { "type": "MultiPoint", "coordinates": [] }
  }
}
```

## BlockArea

`BlockArea` represents a zone block or management area. The view page labels this layer as `Zone Blocks`.

Important attributes:

- `vineyard_id`
- `user_defined_id`
- `name`
- `date_start`
- `date_end`
- `geom`

## Block

`Block` represents a variety or planting block. The view page labels this layer as `Variety Blocks`.

Important attributes:

- `vineyard_id`
- `user_defined_id`
- `name`
- `row_spacing_m`
- `variety`
- `anchor_post_distance`
- `under_vine_width`
- `vine_spacing_m`
- `date_start`
- `date_end`
- `geom`

The web app uses block geometry and row data to calculate block area, row count, total row length, under-vine area, mid-row area, and vine count.

## VineRow

`VineRow` represents a row line in a vineyard.

Important attributes:

- `vineyard_id`
- `block_id`
- `user_defined_id`
- `orientation`
- `category`
- `class`
- `vine_spacing`
- `under_vine_width`
- `anchor_post_distance`
- `post_spacing`
- `geom`

The view page derives anchor posts, anchor lines, under-vine polygons, mid-row lines, mid-row areas, vine-row boundaries, and topological-map features from vine-row geometry and spacing attributes.

## Vine

`Vine` represents an individual vine point.

Important attributes:

- `vineyard_id`
- `vine_row_id`
- `user_defined_id`
- `variety`
- `clone`
- `rootstock`
- `location`
- `grapes_number`
- `grapes_yield`

`grapes_number` is used by the vine grape-number layer and historical query examples.

## Photo

`Photo` links robot image or sensor files to vine entities.

Important attributes:

- `photo_id`
- `user_defined_id`
- `vine_id`
- `timestamp`
- `storage_url`

`storage_url` should point to the object location in MinIO or another storage backend.

## Infrastructure Features

AGRIDS stores non-vineyard infrastructure as lowercase entity types:

- `point`
- `line`
- `polygon`

These are used for features such as buildings, tracks, drainage, storage tanks, or other map annotations.

Common attributes:

- `vineyard_id`
- `user_defined_id`
- `name`
- `category`
- `class`
- `location` for points
- `geom` for lines and polygons

## GeoJSON Import Properties

AGRIDS-style GeoJSON imported through `/import_geojson_file` expects each feature to include `properties.feature_type`.

Supported values:

- `point`
- `line`
- `polygon`
- `row`
- `block`

MapVit GeoJSON imported through `/import_mapvit` expects `properties.type` with values such as:

- `point`
- `line`
- `polygon`
- `row`
- `block`

The import helpers map these values to Orion entities.

## Naming and Type Notes

| Area | Convention |
| --- | --- |
| Vineyard records | Use a stable, unique `vineyard_id` such as `riseholme` |
| Core entity types | `Vineyard`, `BlockArea`, `Block`, `VineRow`, `Vine`, `Photo` |
| Infrastructure entity types | Lowercase `point`, `line`, `polygon` |
| AGRIDS GeoJSON import | Use `properties.feature_type` |
| MapVit GeoJSON import | Use `properties.type` |
