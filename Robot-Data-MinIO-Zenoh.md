# Robot Data, MinIO, and Zenoh

AGRIDS can store robot sensor data, such as images, outside Orion and reference it from Orion `Photo` entities.

The optional robot-data components live under:

```text
AGRIDS/zenoh/minio
```

## Purpose

Use this stack when robot data should be transported through Zenoh and stored in MinIO:

```text
ROS2 image topic
  -> Zenoh publisher script
    -> Zenoh router
      -> MinIO / S3 backend
        -> Orion Photo entity with storage_url
```

## MinIO

Install MinIO using the instructions from MinIO or the repository example:

```bash
wget https://dl.min.io/server/minio/release/linux-amd64/archive/minio_20240204223613.0.0_amd64.deb -O minio.deb
sudo dpkg -i minio.deb
```

Create a storage directory:

```bash
mkdir ~/minio
```

Start MinIO:

```bash
nohup minio server ~/minio --console-address :9001 --ftp="address=:8021" --ftp="passive-port-range=30000-40000" &
```

Open the console:

```text
http://localhost:9001
```

The MinIO API is normally available at:

```text
http://localhost:9000
```

Replace default credentials for real deployments.

## Zenoh with S3/MinIO Storage

Install Zenoh and the S3 backend:

```bash
echo "deb [trusted=yes] https://download.eclipse.org/zenoh/debian-repo/ /" | sudo tee -a /etc/apt/sources.list > /dev/null
sudo apt update
sudo apt install zenoh zenoh-backend-s3
```

Edit:

```text
AGRIDS/zenoh/minio/zenoh_minio.json5
```

Set the MinIO server IP, port, and access keys for your deployment.

Start Zenoh:

```bash
zenohd -c zenoh_minio.json5
```

The example config exposes a REST endpoint on port `10000`.

## Zenoh with ROS2 Images

The repository includes example scripts:

| Script | Purpose |
| --- | --- |
| `zenoh_publish_ros2_image.py` | Subscribe to a ROS2 image topic, convert/publish image data through Zenoh. |
| `zenoh_subscribe_store_image.py` | Subscribe to a Zenoh topic and store received images in MinIO. |
| `zenoh_subscribe_store_image_orion.py` | Store images and create Orion image/photo metadata. |
| `zenoh_retrieve_image.py` | Retrieve stored image data. |
| `zenoh_publish_image.py` | Publish an image through Zenoh. |

Review host IPs, topic names, bucket paths, and credentials before use.

## Photo Entities

AGRIDS `Photo` entities store metadata and a link to the object-storage location.

Important attributes:

- `photo_id`
- `user_defined_id`
- `vine_id`
- `timestamp`
- `storage_url`

The file itself should live in MinIO or another object store. Orion stores the reference and metadata, not the binary image payload.
