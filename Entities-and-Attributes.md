The data model used in AGRIDS is a heiracy of a vineyards, with vineyard at the top, with, blocks, vine rows, vines, polygons, lines, points and photos.
<img width="700"  alt="entities" src="https://github.com/user-attachments/assets/c1c52435-7a3f-4c42-8eb3-52b9d3ce1617" />

## Fiware Orion Entities Table
| Vineyard               | Block                       | Vine Row                    | Vine                     | Polygon                 | Line                      | Point                    | Photo                   |
|------------------------|-----------------------------|-----------------------------|--------------------------|-------------------------|---------------------------|--------------------------|-------------------------|
| vineyard_id: String    | block_id: String            | vine_row_id: String         | vine_id: String          | polygon_id: String      | line_id: String           | point_id: String         | photo_id: String        |
| name: String           | user_defined_id: String     | user_defined_id: String     | user_defined_id: String  | user_defined_id: String | user_defined_id: String   | user_defined_id: String  | user_defined_id: String |
| owner: String          | vineyard_id: String         | vineyard_id: String         | vineyard_id: String      | vineyard_id: String     | vineyard_id: String       | vineyard_id: String      | vineyard_id: String     |
| street_address: String | name: string                | block_id: String            | vine_row_id: String      | name: String            | name: String              | name: String             | vine_id: String         |
| geom: geo:json Polygon | date_start: DateTime        | under_vine_width: Float     | grapes_number: Float     | category: String        | category: String          | category: String         | timestamp: DateTime     |
|                        | date_end: DateTime          | vine_spacing: Float         | grapes_yield: Float      | class: String           | class: String             | class: String            | storage_url: String     |
|                        | row_spacing_m: Float        | anchor_post_distance: Float | rootstock: String        | geom: geo:json Polygon  | geom: geo:json LineString | location: geo:json Point |                         |
|                        | under_vine_width: Float     | post_spacing: Float         | variety: String          |                         |                           |                          |                         |
|                        | anchor_post_distance: Float | pruning_style: String       | clone: String            |                         |                           |                          |                         |
|                        | vine_spacing: Float         | clone: String               | location: geo:json Point |                         |                           |                          |                         |
|                        | clone: String               | variety: String             |                          |                         |                           |                          |                         |
|                        | variety: String             | rootstock: String           |                          |                         |                           |                          |                         |
|                        | rootstock: String           | trellis_type: String        |                          |                         |                           |                          |                         |
|                        | trellis_type: String        | geom: geo:json LineString   |                          |                         |                           |                          |                         |
|                        | geom: geo:json Polygon      |                             |                          |                         |                           |                          |                         |

Polygon, line and point are for other farm infrastructure such as buildings, drainage ditches and storage takes.

## Fiware Orion Entities

### Vineyard
The top-level spatial entity representing a vineyard site with a name, owner, location, and overall geometry.

```
"id": str(uuid.uuid4()),
"type": "Vineyard",
"vineyard_id": {
    "value": vineyard_id,
    "type": "String"
},
"name": {
    "value": vineyard_name,
    "type": "String"
},
"street_address": {
    "value": street_address,
    "type": "String"
},
"owner": {
    "value": owner,
    "type": "String"
},
"geom": {
    "type": "geo:json",
    "value": {
        "type": "MultiPoint",
        "coordinates": coordinates
    }
}
```

### Block
A defined area within a vineyard containing one or more vine rows, with uniform properties like variety and spacing.

```
"id": str(uuid.uuid4()),
"type": "Block",
"vineyard_id": {
    "value": vineyard_id,
    "type": "String"
},
"user_defined_id": {
    "value": user_defined_id,
    "type": "String"
},
"name": {
    "value": name,
    "type": "String"
},
"row_spacing_m": {
    "value": row_spacing_m,
    "type": "Float"
},
"variety": {
    "value": variety,
    "type": "String"
},
"clone": {
    "value": clone,
    "type": "String"
},
"rootstock": {
    "value": rootstock,
    "type": "String"
},
"trelis_type": {
    "value": trelis_type,
    "type": "String"
},
"anchor_post_distance": {
    "value": anchor_post_distance,
    "type": "Float"
},
"under_vine_width": {
    "value": under_vine_width,
    "type": "Float"
},
"vine_spacing_m": {
    "value": vine_spacing_m,
    "type": "Float"
},
"date_start": {
    "value": date_start,
    "type": "DateTime"
},
"date_end": {
    "value": date_end,
    "type": "DateTime"
},
"geom": {
    "type": "geo:json",
    "value": {
        "type": "MultiPoint",
        "coordinates": coordinates
    }
}
```

### Vine Row
A linear segment within a block representing a row of vines, including structural and planting characteristics.

```
"id": str(uuid.uuid4()),
"type": "VineRow",
"vineyard_id": {
    "value": vineyard_id,
    "type": "String"
},
"block_id": {
    "value": block_id,
    "type": "String"
},
"user_defined_id": {
    "value": user_defined_id,
    "type": "String"
},
"orientation": {
   "value": orientation,
   "type": "Float"
},
"category": {
    "value": category,
    "type": "String"
},
"class": {
    "value": class_string,
    "type": "String"
},
"vine_spacing": {
    "value": vine_spacing,
    "type": "Float"
},
"under_vine_width": {
    "value": under_vine_width,
    "type": "Float"
},
"anchor_post_distance": {
    "value": anchor_post_distance,
    "type": "Float"
},
"post_spacing": {
    "value": post_spacing,
    "type": "Float"
},
"variety_row": {
    "value": variety,
    "type": "String"
},
"clone": {
    "value": clone,
    "type": "String"
},
"rootstock": {
    "value": rootstock,
    "type": "String"
},
"trelis_type": {
    "value": trelis_type,
    "type": "String"
},
"pruning_style": {
    "value": pruning_style,
    "type": "String"
},
"fruiting_wire_height": {
    "value": fruiting_wire_height,
    "type": "String"
},
"pruning_wire_height": {
    "value": pruning_wire_height,
    "type": "String"
},
"geom": {
    "type": "geo:json",
    "value": {
        "type": "LineString",
        "coordinates": coordinates
    }
}
```

### Vine
An individual vine plant located along a vine row, with attributes such as variety, yield, and precise geolocation.

```
"id": str(uuid.uuid4()),
"type": "Vine",
"vineyard_id": {
    "value": vineyard_id,
    "type": "String"
},
"vine_row_id": {
    "value": vine_row_id,
    "type": "String"
},
"user_defined_id": {
    "value": user_defined_id,
    "type": "String"
},
"variety": {
    "value": variety,
    "type": "String"
},
"clone": {
    "value": clone,
    "type": "String"
},
"rootstock": {
    "value": rootstock,
    "type": "String"
},
"grapes_number": {
    "value": grapes_number,
    "type": "Integer"
},
"grapes_yield": {
    "value": grapes_yield,
    "type": "Float"
},
"location": {
    "type": "geo:json",
    "value": {
        "type": "Point",
        "coordinates": coordinates
    }
}
```

### Polygon
A spatial area used to represent farm infrastructure or environmental features (e.g., buildings, wetlands) via a polygon geometry.

```
"id": str(uuid.uuid4()),
"type": "polygon",
"name": {
    "value": name,
    "type": "String"
},
"category": {
    "value": category,
    "type": "String"
},
"class": {
    "value": class_string,
    "type": "String"
},
"vineyard_id": {
    "value": vineyard_id,
    "type": "String"
},
"geom": {
    "type": "geo:json",
    "value": {
        "type": "MultiPoint",
        "coordinates": geom_coordinates
    }
}
```

### Line
A linear infrastructure element such as irrigation lines, drainage, or roads represented with line geometry.

```
"id": str(uuid.uuid4()),
"type": "line",
"name": {
    "value": name,
    "type": "String"
},
"category": {
    "value": category,
    "type": "String"
},
"class": {
    "value": class_string,
    "type": "String"
},
"vineyard_id": {
    "value": vineyard_id,
    "type": "String"
},
"geom": {
    "type": "geo:json",
    "value": {
        "type": "LineString",
        "coordinates": coordinates
    }
}
```

### Point
A single geospatial point representing specific items like sensors, buildings, or utility endpoints within the vineyard.

```
"id": str(uuid.uuid4()),
"type": "point",
"name": {
    "value": name,
    "type": "String"
},
"category": {
    "value": category,
    "type": "String"
},
"class": {
    "value": class_string,
    "type": "String"
},
"vineyard_id": {
    "value": vineyard_id,
    "type": "String"
},
"location": {
    "type": "geo:json",
    "value": {
        "type": "Point",
        "coordinates": coordinates
    }
}
```

Polygon, line and point are for other farm infrastructure such as buildings, drainage ditches and storage tanks.

### Photo
A timestamped image linked to a specific vine, storing its URL and associated vineyard feature.

```
"id": str(uuid.uuid4()),
"type": "Photo",
"vine_id": {
    "type": "String",
    "value": vine_id
},
"photo_url": {
    "type": "URL",
    "value": photo_url
},
"vineyard_id": {
    "type": "String",
    "value": vineyard_name
},
"timestamp": {
    "type": "DateTime",
    "value": timestamp
}
```

## Entity Attribute Classes and Categories

Format
```
"Category": [
    "Class_1",
    "Class_2",
    "Class_3"
]
```

### Polygon
A spatial area used to represent farm infrastructure or environmental features (e.g., buildings, wetlands) via a polygon geometry.

```
"Building": [
    "Building - Tasting room",
    "Neighbouring Utilities – Schools, sports fields, residential etc",
    "Winery building"
],
"Field feature": [
    "Composting Area",
    "Conservation area",
    "Degraded area",
    "Environmentally Sensitive Area",
    "Eroded area",
    "Evaporation Ponds",
    "Native Vegetation",
    "Pond",
    "Seepage Pads",
    "Threatened Species",
    "Wetlands",
    "Wildlife area",
    "Runway"
],
"Hazardous items": [
    "Mixing Area",
    "No fly zones"
],
"Site": [
    "Equipment Clean Down",
    "Picnic area",
    "Staff parking",
    "Washdown area"
]
```

### Line
A linear infrastructure element such as irrigation lines, drainage, or roads represented with line geometry.

```
"Field feature": [
    "Footpath",
    "Natural waterways",
    "Underground drainage line",
    "Trackways"
],
"Hazardous items": [
    "Disposal Trenches"
],
"Site": [
    "Hard Track",
    "On farm roads"
],
"Utilities": [
    "Electricity cable - overhead",
    "Electricity cable - underground",
    "Gas line"
],
"Water": [
    "Irrigation line",
    "Irrigation line (depth)",
    "Irrigation submain",
    "Mains water",
    "River"
]
```

### Point
A single geospatial point representing specific items like sensors, buildings, or utility endpoints within the vineyard.

```
"Building": [
    "Building - Ageing",
    "Building - Tasting room",
    "Farm House",
    "House",
    "Site Office",
    "Tasting room",
    "Toilets",
    "Winery building",
    "Worker Accommodation",
    "Workshop"
],
"Field feature": [
    "Composting Area",
    "Conservation area",
    "Evaporation Ponds",
    "Pond",
    "Seepage Pads",
    "Trees",
    "Dam",
    "Foot path stile",
    "Rock pile",
    "Underground drainage outlet"
],
"Hazardous items": [
    "Chemical mixing area",
    "Chemical storage",
    "Controlled Waste",
    "Discharge point",
    "Fertiliser Storage",
    "Fuel Storage",
    "Mixing Area",
    "Waste Collection point",
    "Waste storage point"
],
"Site": [
    "Fire evacuation point",
    "Fire hydrant",
    "First Aid kit location",
    "Delivery points",
    "Dip Sites",
    "Equipment Clean Down",
    "Exit point",
    "Extraction point",
    "Flushing Point",
    "General parking",
    "Ground Control Point",
    "Loading area",
    "Manhole",
    "Picnic area",
    "Pit",
    "Septic Tank",
    "Washdown area",
    "Entrance",
    "Temperature sensor point"
],
"Tech point location": [
    "Temperature sensor point"
],
"Utilities": [
    "Electric point - outside",
    "Electricity pylon",
    "Telegraph pole"
],
"Water": [
    "Irrigation Controller",
    "Irrigation Filter",
    "Irrigation Pump",
    "Irrigation Valve",
    "Mains water meter",
    "Pressure Main",
    "Water storage",
    "Water Tank",
    "Water Tap"
]
```