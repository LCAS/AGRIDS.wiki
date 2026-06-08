# Operations and Troubleshooting

Use this page when starting, stopping, checking, or debugging a local AGRIDS deployment.

## First Checks

| Symptom | Check first |
| --- | --- |
| Web app loads but no data appears | `FIWARE_ORION_BASE_URL` and Orion health |
| Only part of a vineyard appears | Orion query `limit` |
| Imports fail to save | Orion reachable from Flask |
| Exports are empty | Required layers selected and vineyard has matching entities |
| Image workflows fail | MinIO and Zenoh are running and credentials match |

## Start Services

Start FIWARE services:

```bash
cd AGRIDS/orion/docker
./services cygnus
```

Start Flask:

```bash
cd AGRIDS/flask
export FIWARE_ORION_BASE_URL=http://localhost:1026/v2/entities/
python flask_web_server.py
```

Open:

```text
http://localhost:5000
```

## Stop Services

From `AGRIDS/orion/docker`:

```bash
./services stop
```

Important: the wrapper uses `docker compose down -v --remove-orphans`. The `-v` flag removes Docker volumes. Treat this as a data-reset operation unless your database is stored outside Docker volumes and you understand the compose configuration.

> [!WARNING]
> Back up MongoDB before running destructive stop/reset workflows on a shared or production deployment.

## Check Service Status

List FIWARE containers:

```bash
docker ps --filter name=fiware-
```

Check Orion:

```bash
curl http://localhost:1026/version
```

Check Cygnus:

```bash
curl http://localhost:5080/v1/version
```

Check MongoDB and Orion health:

```bash
docker inspect --format='{{.State.Health.Status}}' db-mongo
docker inspect --format='{{.State.Health.Status}}' fiware-orion
```

List Orion entities:

```bash
curl "http://localhost:1026/v2/entities?limit=1000"
```

## Common Problems

### Flask Opens but No Vineyard Data Appears

Check `FIWARE_ORION_BASE_URL`. The source default points to a development hostname:

```text
http://cabbage-xps-8900:1026/v2/entities/
```

For local deployment, start Flask with:

```bash
export FIWARE_ORION_BASE_URL=http://localhost:1026/v2/entities/
python flask_web_server.py
```

### Orion Returns Only Some Entities

Orion returns 20 entities by default. Add `limit=1000` to larger queries:

```bash
curl "http://localhost:1026/v2/entities?type=VineRow&q=vineyard_id==riseholme&limit=1000"
```

### `./services cygnus` Fails

Check:

- Docker is running.
- `docker compose` is available.
- Ports `1026`, `5051`, `5080`, `8666`, and `27017` are free.
- The `.env` file exists in `AGRIDS/orion/docker`.

Then retry:

```bash
cd AGRIDS/orion/docker
./services cygnus
```

### MongoDB Is Not Healthy

Check container status:

```bash
docker ps --filter name=db-mongo
docker logs db-mongo
```

The compose file maps MongoDB data to:

```text
~/VISTA/orion/mongodb
```

Confirm this path is writable by the deployment user.

### Flask Import Errors

The Flask app imports packages including Flask, requests, MinIO, pandas, geojson, shapely, numpy, matplotlib, pyproj, geopy, reportlab, and yaml-related topological-map helpers.

Install missing packages in your Python environment before running:

```bash
python flask_web_server.py
```

### MinIO or Zenoh Features Do Not Work

MinIO and Zenoh are optional and are not started by the FIWARE compose stack.

Check:

- MinIO is running on `localhost:9000`.
- MinIO console is available on `localhost:9001`.
- Zenoh is running with the expected config.
- The Flask or script MinIO credentials match your MinIO deployment.

### Public Secure API Does Not Work Locally

Routes such as `/v2_secure/entities` and local API-key generation are not part of this checkout's Flask app. They belong to deployment-specific wrappers or hosted infrastructure.
