# Web Application - Visualise Data

The primary visualisation route is:

```text
/vineyard_geojson_orion
```

This page reads vineyard data from Orion, builds derived map layers, calculates summary metrics, and exports selected data products.

![Visualise vineyard data](https://github.com/LCAS/AGRIDS/assets/6209386/4eb1d1ea-9b3d-4008-8e1e-259559fef0c2)

## Visualisation Checklist

1. Select the vineyard.
2. Choose only the layers needed for inspection or export.
3. Click map features to inspect properties.
4. Review vineyard and block metrics below the map.
5. Export the required format.

## Select a Vineyard

Use the `Select Vineyard` dropdown and click `View`.

The dropdown is populated from Orion `Vineyard` entities. The selected `vineyard_id` is then used to query related `Block`, `BlockArea`, `VineRow`, `Vine`, `point`, `line`, and `polygon` entities.

## Layer Toggles

The view page includes checkboxes for showing or hiding layers.

| Layer | Source or derivation |
| --- | --- |
| `Vineyard Boundary` | `Vineyard` geometry |
| `Zone Blocks` | `BlockArea` entities |
| `Variety Blocks` | `Block` entities |
| `Vine Rows` | `VineRow` entities |
| `Vines` | `Vine` entities |
| `Vines Grape Number` | `Vine` entities styled by `grapes_number` |
| `Anchor Posts` | Derived from vine-row endpoints and `anchor_post_distance` |
| `Anchor Lines` | Derived from vine-row geometry |
| `Under Vine Areas` | Derived polygons around vine rows using `under_vine_width` |
| `Mid Row Lines` | Derived between adjacent rows |
| `Mid Row Areas` | Derived polygons between adjacent rows |
| `Vine Row Boundaries` | Derived row-boundary polygons |
| `Topological Map` | Derived navigation nodes and edges |
| `Points` | `point` infrastructure entities |
| `Lines` | `line` infrastructure entities |
| `Polygons` | `polygon` infrastructure entities |

`All` toggles the visible layers together.

## Feature Popups

Click map features to inspect available properties. Depending on the layer, popups can show:

- Vineyard or block name.
- Row identifier.
- Block identifier.
- Feature category and class.
- Area, perimeter, or length.
- Total rows, row length, mid-row area, or vine count for blocks.

## Computed Metrics

The page calculates vineyard-level and block-level metrics from stored and derived geometry:

- Total block area.
- Total vine rows.
- Total vines.
- Total vine-row length.
- Total mid-row area.
- Per-block row count.
- Per-block row length.
- Per-block mid-row area.
- Per-block vine count.

These values are displayed below the map and are also used in PDF report export.

## Exports

The export controls are on the view page.

![Export controls](https://github.com/LCAS/AGRIDS/assets/6209386/98bf7427-6ff8-47c2-9c53-e9df9a96242d)

| Export | Output filename pattern | Notes |
| --- | --- | --- |
| `GeoJSON` | `<vineyard_id>.geojson` | Uses selected layer checkboxes. |
| `Antobot XML` | `<vineyard_id>_antobot.xml` | Uses generated mid-row lines and row width. |
| `PDF Report` | `<vineyard_id>_data.pdf` | Includes vineyard and block metrics. |
| `Topological Map: Map` | `<vineyard_id>.tmap2.yaml` | Exports topological map YAML. |
| `Topological Map: Datum` | `<vineyard_id>_datum.yaml` | Exports map datum YAML. |
| `Topological Map: KML` | `<vineyard_id>.kml` | Exports KML for selected/derived map data. |

The Flask route also contains an export action for vine-row boundaries GeoJSON. If exposed in the UI, it returns:

```text
<vineyard_id>_vine_row_boundaries.geojson
```

## How Layer Selection Affects Exports

GeoJSON and KML exports build their output from selected checkboxes. Select only the layers needed before exporting.

For example:

- Select `Variety Blocks` and `Vine Rows` to export a compact vineyard layout.
- Add `Anchor Posts`, `Anchor Lines`, `Under Vine Areas`, or `Mid Row Areas` for derived operational geometry.
- Select `Topological Map` before exporting navigation-oriented data.

Antobot XML and topological-map exports are based on generated row/mid-row/topological data rather than every visible layer.

## GeoJSON File Viewer

Route:

```text
/view_geojson_file
```

This page visualises an uploaded GeoJSON file without using Orion as the source. It supports similar layer toggles and can export Antobot XML from the uploaded file.
