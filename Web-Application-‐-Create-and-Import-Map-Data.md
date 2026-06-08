# Web Application - Create and Import Map Data

The web app is the main interface for creating and importing AGRIDS map data. After launching AGRIDS, open the application in your browser and use the create/import pages described below.

## Workflow Chooser

| Source data | Recommended page |
| --- | --- |
| No source file | `Create Map` |
| CSV with two labelled end posts per row | `Import Labelled End Posts` |
| CSV with unlabelled end posts | `Import Unlabelled End Posts` |
| CSV with vines and end posts | `Import Labelled End Posts` with `File has Vine Locations` |
| AGRIDS GeoJSON | `/import_geojson_file` |
| MapVit GeoJSON | `/import_mapvit` |

The main landing page links to:

- `View Vineyard`
- `Create Map`
- `Import Labelled End Posts`
- `Import Unlabelled End Posts`

![Create map workflow](https://github.com/LCAS/AGRIDS/assets/6209386/ce1c64f2-949d-422d-a6b5-df30579beb30)

Additional import/edit routes exist but may not be linked from the landing page:

- `/edit_map`
- `/import_geojson_file`
- `/view_geojson_file`
- `/import_mapvit`
- `/delete_entity`

## Vineyard IDs

Most create/import workflows require a `Vineyard ID`. This is the identifier used to group all Orion entities belonging to one vineyard.

Use a stable, unique, URL-safe value such as:

```text
riseholme
jojo
farm_a_block_trial_2026
```

Changing the vineyard ID creates or queries a different dataset. Reusing an existing vineyard ID adds or updates data for that vineyard.

## Create a Map from Scratch

Route:

```text
/create_map
```

Use this workflow when no source file exists.

1. Open `Create Map`.
2. Draw points, lines, and polygons with the Mapbox draw controls.
3. Draw block polygons for vineyard blocks.
4. Draw vine-row lines where required.
5. Use `Edit Properties` to switch from editing geometry to editing feature properties.
6. Click a feature and fill in values such as block name, short code, variety, vine spacing, under-vine width, and anchor-post distance.
7. Use `Edit Geometries` to return to shape editing.
8. Enter a unique vineyard ID.
9. Click `Save` to store the data in Orion.

The page can also download the current map as GeoJSON before saving.

## Edit an Existing Map

Route:

```text
/edit_map
```

Use this workflow to load an existing vineyard from Orion, edit the features in the browser, and save changes back to Orion.

1. Open `/edit_map`.
2. Select a vineyard from the dropdown.
3. Click `View`.
4. Edit geometry or properties.
5. Download GeoJSON if a local copy is needed.
6. Click `Save` to write the edited map back to Orion.

The edit page uses the same drawing and property-editing model as `Create Map`.

## Import Labelled CSV End Posts

Route:

```text
/import_csv
```

Use this workflow when the CSV already contains row labels and each vine row has two end posts with the same row number.

Required columns:

| Latitude | Longitude | Row |
| ---: | ---: | --- |
| 53.555 | -0.555 | 1 |
| 53.566 | -0.566 | 1 |
| 53.577 | -0.577 | 2 |
| 53.588 | -0.588 | 2 |

Rules:

- `Latitude` and `Longitude` are required.
- `Row` is required for labelled-row import.
- Each row number should have exactly two end-post records.
- The importer converts each pair of end posts into a `LineString` vine-row feature.

After upload:

1. Check the generated rows on the map.
2. Add or edit block polygons and properties.
3. Enter vineyard metadata: vineyard ID, name, address, owner.
4. Click `Save` to store the imported map in Orion.

![Labelled end-post CSV import](https://github.com/LCAS/AGRIDS/assets/6209386/b0f02681-adb2-4f70-acaa-6a90fa9909c5)

## Import CSV with Vine Locations

The labelled CSV page includes a `File has Vine Locations` option. Use it when the CSV contains individual vine records as well as end posts.

Expected columns include:

| Point | Latitude | Longitude | Type | Number | Row | Variety |
| --- | ---: | ---: | --- | ---: | ---: | --- |
| ROW01VINE01 | 53.26818125 | -0.52427621 | Vine | 1 | 1 | Pinot Noir |
| ROW01POLE01 | 53.26818842 | -0.52427737 | End Post | 1 | 1 |  |

Rules:

- `Type` must contain `Vine` for vine points and `End Post` for row end posts.
- `Row` groups vines and end posts by row.
- `Number` identifies the vine or end-post number within the row.
- `Variety` is used for vine properties where present.

The importer creates vine point features and row lines from grouped end posts.

## Import Unlabelled CSV End Posts

Route:

```text
/import_csv_click_points_bearing_select_points
```

Use this workflow when the CSV has end-post points but no row labels.

Required columns:

| Latitude | Longitude |
| ---: | ---: |
| 53.555 | -0.555 |
| 53.566 | -0.566 |
| 53.577 | -0.577 |
| 53.588 | -0.588 |

Workflow:

1. Upload the CSV.
2. The end posts appear as yellow points.
3. If every row has the same orientation, switch to `Edit Properties` and click two points that represent one row.
4. If different blocks have different row orientations, draw polygons around blocks of rows, then select a representative pair of end posts in each polygon.
5. Click `Generate Lines`.
6. Review generated rows.
7. If points turn red, they were not connected. Switch back to geometry editing and correct the generated lines or point layout.
8. Add blocks or infrastructure features as needed.
9. Enter vineyard metadata.
10. Click `Save`.

![Unlabelled end-post import](https://github.com/LCAS/AGRIDS/assets/6209386/8b8b45f3-9a3e-4614-8117-703f8f896a0d)

## Import AGRIDS GeoJSON

Route:

```text
/import_geojson_file
```

Use this route to import a GeoJSON feature collection into Orion.

Each feature must contain `properties.feature_type`.

Supported `feature_type` values:

| `feature_type` | Stored as |
| --- | --- |
| `point` | `point` entity |
| `line` | `line` entity |
| `polygon` | `polygon` entity |
| `row` | `VineRow` entity |
| `block` | `Block` entity |

Useful row/block properties:

- `user_defined_id`
- `block_id`
- `name`
- `variety`
- `anchor_post_distance`
- `under_vine_width`
- `vine_spacing`

Upload the file, enter the vineyard ID, and submit.

## View a GeoJSON File Without Storing It

Route:

```text
/view_geojson_file
```

This route uploads a GeoJSON file for browser visualisation and export. It does not use Orion as the source of data.

Available actions include:

- Toggle layers such as blocks, vine rows, vines, anchor posts, anchor lines, under-vine areas, mid-row lines, mid-row areas, points, lines, and polygons.
- Export Antobot XML from the uploaded GeoJSON.
- Inspect computed vineyard and block values displayed on the page.

## Import MapVit GeoJSON

Route:

```text
/import_mapvit
```

Use this workflow for MapVit-generated GeoJSON.

Required form values:

- `Vineyard ID`
- `Vine Spacing`
- `Under Vine Width`
- `Anchor Post Distance`
- GeoJSON file

MapVit features are read from `properties.type`.

Supported `type` values include:

- `point`
- `line`
- `polygon`
- `row`
- `block`

The importer writes supported features into Orion using the supplied spacing values for vine rows.
