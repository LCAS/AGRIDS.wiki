# Setup Instructions

AGRIDS is normally launched with Docker Compose from the released application package. This is the preferred deployment path for users who want the complete app stack running with one command.

This source checkout also contains a FIWARE Docker Compose wrapper under `AGRIDS/orion/docker` and a Flask app that can be run directly from `AGRIDS/flask`. Use that split workflow when developing the app or when the top-level application compose file is not present in your checkout.

## Quick Start

| Deployment type | Command | Open |
| --- | --- | --- |
| Release/application package | `docker compose up -d` | `https://localhost` or `http://localhost:5000` |
| Source checkout/development | `./services cygnus`, then `python flask_web_server.py` | `http://localhost:5000` |

> [!NOTE]
> Use the Docker Compose release path first when the application compose file is present. Use the split FIWARE + Flask path when working from this source checkout or developing the Flask app.

## Prerequisites

Install:

- Docker with the `docker compose` command.
- Git, if cloning from GitHub.
- Python 3 with `pip` or a virtual environment for the Flask app.
- A web browser.

Optional components:

- MinIO, if storing image or sensor files.
- Zenoh and `zenoh-backend-s3`, if bridging robot data to MinIO.
- MongoDB Compass, if inspecting MongoDB directly.

## Download AGRIDS

Clone the repository:

```bash
git clone https://github.com/LCAS/AGRIDS.git
cd AGRIDS
```

For a tagged release, clone or check out the release branch/tag recommended by the project release page.

## Start AGRIDS with Docker Compose

From the AGRIDS application directory, run:

```bash
docker compose up -d
```

Then open:

```text
https://localhost
```

If HTTPS is not configured in your local deployment, try:

```text
http://localhost:5000
```

Use this path when your release/download includes the application Docker Compose file.

## Source Checkout / Development Startup

If your checkout does not include the top-level application compose file, start the FIWARE services and Flask app separately.

## Start the FIWARE Stack

The FIWARE Docker services are under `AGRIDS/orion/docker`.

```bash
cd AGRIDS/orion/docker
./services cygnus
```

This starts:

- Orion context broker
- Cygnus
- STH-Comet
- MongoDB

The service wrapper reads `AGRIDS/orion/docker/.env` for image versions and ports.

## Required Ports

Default ports used by this repository:

| Component | Port | Purpose |
| --- | ---: | --- |
| Flask web app | `5000` | AGRIDS browser application |
| Orion | `1026` | NGSI-v2 entity API |
| Cygnus notification service | `5051` | Notifications from Orion to Cygnus |
| Cygnus API | `5080` | Cygnus status API |
| STH-Comet | `8666` | Short-term history API |
| MongoDB | `27017` | Database used by Orion/STH-Comet |
| MinIO API | `9000` | Object storage API, optional |
| MinIO console | `9001` | Object storage web console, optional |
| Zenoh REST | `10000` | Zenoh REST/S3 bridge, optional |

## Health Checks

Run these checks before debugging the web app. If Orion is not healthy, imports, visualisation, and exports that depend on stored data will not work.

Check Orion:

```bash
curl http://localhost:1026/version
```

Check Cygnus:

```bash
curl http://localhost:5080/v1/version
```

Check Docker containers:

```bash
docker ps --filter name=fiware-
docker inspect --format='{{.State.Health.Status}}' db-mongo
docker inspect --format='{{.State.Health.Status}}' fiware-orion
```

MongoDB is exposed on `localhost:27017` and can also be checked with MongoDB Compass.

## Run the Flask Web App

From the Flask app directory:

```bash
cd AGRIDS/flask
python flask_web_server.py
```

Then open:

```text
http://localhost:5000
```

The app listens on `0.0.0.0:5000` in debug mode when run directly.

## Flask Configuration

The Flask server reads these environment variables:

| Variable | Purpose | Default in this checkout |
| --- | --- | --- |
| `FIWARE_ORION_BASE_URL` | Base URL for Orion entity requests | `http://cabbage-xps-8900:1026/v2/entities/` |
| `MINIO_SERVER` | MinIO host and port | `cabbage-xps-8900:9000` |
| `MINIO_ACCESS_KEY` | MinIO access key | Development value in source |
| `MINIO_SECRET_KEY` | MinIO secret key | Development value in source |
| `MINIO_SECURE` | Whether MinIO uses TLS | `False` |

For a local deployment, set Orion explicitly before starting Flask:

```bash
export FIWARE_ORION_BASE_URL=http://localhost:1026/v2/entities/
python flask_web_server.py
```

Set MinIO variables only if you use image or object-storage workflows.

## Important Deployment Notes

- Several example scripts contain hard-coded development hostnames such as `cabbage-xps-8900` or `localhost`. Review scripts before using them outside a local deployment.
- Some scripts contain example MinIO credentials. Replace them for real deployments.
- Orion returns only 20 entities by default. Use `limit=1000` when querying larger vineyards.
- The `./services stop` command removes Docker volumes with `down -v`. Treat it as a data-reset operation unless you have changed the compose file or backed up the database.

> [!WARNING]
> Do not expose the development Flask server directly on a public network. Put production deployments behind an appropriate reverse proxy, TLS configuration, and authentication layer.
