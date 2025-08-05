# Agricultural Robotics Integrated Data Storage (AGRIDS)

## Setup
AGRIDS runs in a Docker container.

### 1. Install Docker
* Install [Docker](https://docs.docker.com/engine/install/) or [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/)

### 2. Download AGRIDS
* Create and navigate to the folder you want AGRIDS to be saved.

Either clone the GitHub repository or download the zip files for AGRIDS

* Clone the AGRIDs repository `git clone https://github.com/LCAS/AGRIDS.git -b release/v1.0.0`

* Or download the [zip files](https://github.com/LCAS/AGRIDS/releases), under the latest release, then Assets, then Source code (zip).

### 3. Install AGRIDS
* In the terminal navigate to AGRIDS folder created earlier.
* In the terminal run `docker compose up -d`

This will download the Docker containers and start AGRIDS.

### 4. Run AGRIDS
* In a web browser, go to https://localhost (if this dosent work go to http://localhost:5000)