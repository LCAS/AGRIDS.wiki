# Architecture and Components

AGRIDS combines a web application, a FIWARE data backend, and optional robot-data storage components.

## Component Map

| Component | Role | Default port |
| --- | --- | ---: |
| Flask web app | Browser UI for import, visualisation, editing, and export | `5000` |
| Orion | Current-state NGSI-v2 entity store | `1026` |
| MongoDB | Database for Orion and historical data | `27017` |
| Cygnus | Persists Orion notifications | `5051`, `5080` |
| STH-Comet | Reads short-term history | `8666` |
| MinIO | Optional object storage for robot files | `9000`, `9001` |
| Zenoh | Optional robot-data transport | `10000` |

## Runtime Data Flow

```text
Browser
  -> Flask web app
    -> FIWARE Orion
      -> MongoDB
      -> Cygnus notifications
        -> MongoDB / STH-Comet history

Robot / ROS2 data
  -> Zenoh
    -> MinIO object storage
      -> Photo entities in Orion reference stored files
```

## Flask Web Application

Location:

```text
AGRIDS/flask/flask_web_server.py
```

The Flask app provides browser workflows for:

- Creating vineyard maps.
- Importing CSV, GeoJSON, and MapVit data.
- Viewing stored vineyard data from Orion.
- Editing stored map data.
- Exporting GeoJSON, Antobot XML, PDF reports, KML, and topological map YAML.
- Deleting Orion entities through a simple local admin route.

The app runs on port `5000` when started directly.

## FIWARE Orion

Orion is the NGSI-v2 context broker. AGRIDS stores the current state of vineyard entities in Orion.

Default local endpoint:

```text
http://localhost:1026/v2/entities
```

The Flask app queries Orion by entity type and `vineyard_id`, for example:

```text
?type=VineRow&q=vineyard_id==riseholme&limit=200
```

## MongoDB

MongoDB stores data for Orion and STH-Comet. It is started by the Docker Compose stack and exposed on port `27017`.

The compose file stores MongoDB data under:

```text
~/VISTA/orion/mongodb
```

Check this path before changing deployment storage or resetting containers.

## Cygnus

Cygnus receives Orion notifications and persists historical context data to MongoDB. It exposes:

- Notification service port `5051`
- API/status port `5080`

The repository includes scripts for creating, checking, and deleting Orion subscriptions.

## STH-Comet

STH-Comet reads historical values from MongoDB. It is exposed on port `8666`.

The Flask app imports helper modules for historical vine data queries, such as retrieving recent or time-windowed grape-number values.

## MinIO

MinIO is optional object storage for robot sensor data such as images. It is not started by the FIWARE compose stack in this checkout.

Typical ports:

- API: `9000`
- Console: `9001`

Photo entities in Orion can reference stored files through their `storage_url` attribute.

## Zenoh

Zenoh is optional middleware for moving robot data into AGRIDS storage. The repository includes Zenoh configs and scripts under:

```text
AGRIDS/zenoh/minio
```

The Zenoh REST/S3 bridge can expose port `10000`.
