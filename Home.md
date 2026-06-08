# AGRIDS

AGRIDS, Agricultural Robotics Integrated Data Storage, is a web-based system for storing, visualising, importing, and exporting vineyard map data for agricultural robotics workflows.

![AGRIDS component flowchart](https://github.com/LCAS/AGRIDS/assets/6209386/35a2fee6-12c0-4017-b69d-ba13e399ace6)

## At a Glance

| Need | Start with | Outcome |
| --- | --- | --- |
| Deploy AGRIDS | [Setup Instructions](Setup-Instructions) | Docker Compose launch, service checks, web app access |
| Understand the stack | [Architecture and Components](Architecture-and-Components) | Know what each service stores or transports |
| Import vineyard data | [Create and Import Map Data](Web-Application-%E2%80%90-Create-and-Import-Map-Data) | CSV, GeoJSON, and MapVit data loaded into Orion |
| View and export maps | [Visualise Data](Web-Application%E2%80%90-Visualise-Data) | Layers, metrics, reports, GeoJSON, KML, topological map files |
| Integrate with scripts/API | [API](API) and [Developer Scripts](Developer-Scripts) | Query or write AGRIDS entities directly |

The deployable system combines:

- A Flask web application for creating, importing, viewing, editing, and exporting vineyard maps.
- FIWARE Orion as the NGSI-v2 context broker for vineyard entities.
- MongoDB, Cygnus, and STH-Comet for persistence and short-term history.
- Optional MinIO and Zenoh components for robot sensor data such as images.

## Start Here

For a new deployment, read these pages in order:

1. [Setup Instructions](Setup-Instructions)
2. [Architecture and Components](Architecture-and-Components)
3. [Web Application - Create and Import Map Data](Web-Application-%E2%80%90-Create-and-Import-Map-Data)
4. [Web Application - Visualise Data](Web-Application%E2%80%90-Visualise-Data)
5. [Operations and Troubleshooting](Operations-and-Troubleshooting)

For application users:

- [Web Application - Create and Import Map Data](Web-Application-%E2%80%90-Create-and-Import-Map-Data)
- [Web Application - Visualise Data](Web-Application%E2%80%90-Visualise-Data)
- [Entities and Attributes](Entities-and-Attributes)

For administrators and integrators:

- [Web Application - Admin](Web-Application-%E2%80%90-Admin)
- [API](API)
- [Robot Data, MinIO, and Zenoh](Robot-Data-MinIO-Zenoh)
- [Developer Scripts](Developer-Scripts)

## Main Workflows

AGRIDS supports these main workflows:

- Create vineyard maps from scratch in the browser.
- Import labelled or unlabelled CSV end-post data and generate vine rows.
- Import CSV files that include individual vine locations.
- Import AGRIDS-style GeoJSON and MapVit GeoJSON.
- Store vineyard, block, vine-row, vine, point, line, polygon, and photo entities in Orion.
- Visualise stored vineyards with selectable map layers.
- Export GeoJSON, Antobot XML, PDF reports, KML, and topological map YAML files.

## Component Overview

The web app reads and writes vineyard entities through FIWARE Orion. Orion stores the current entity state and can notify Cygnus so historical values are persisted in MongoDB and exposed through STH-Comet. MinIO and Zenoh are optional components for robot data transfer and storage.

## Videos

- [AGRIDS Demo Video](https://www.youtube.com/watch?v=8N8bEK5EBhI)
- [AGRIDS Presentation](https://www.youtube.com/watch?v=CEKvy9WFA8E)
