# Cloud Storage Stack — NextCloud (PHP-FPM) + Nginx + MariaDB + Redis + MinIO

Self-hosted "Drive" alternative: NextCloud as the user-facing app, MinIO as
the S3-compatible object storage backend, with encryption at rest enabled
on the MinIO bucket.

## Folder Structure

```
cloud-storage-stack/
├── docker-compose.yml     # all 6 services
├── .env.example           # copy to .env and fill in secrets
├── README.md               # this file
└── nginx/
    └── default.conf        # reverse proxy -> PHP-FPM config
```

## Services

| Service     | Container    | Purpose                                   |
|-------------|--------------|--------------------------------------------|
| nginx       | nc_nginx     | Reverse proxy, serves static files, proxies `.php` to PHP-FPM |
| app         | nc_app       | NextCloud running on PHP-FPM               |
| db          | nc_db        | MariaDB — NextCloud metadata               |
| redis       | nc_redis     | Cache + file locking                       |
| minio       | nc_minio     | S3-compatible object storage                |
| minio-init  | nc_minio_init| One-shot: creates bucket + enables SSE-S3 encryption at rest |

## Prerequisites

- Docker Engine 24+
- Docker Compose v2 (`docker compose`, not `docker-compose`)
- Ports `8080`, `9000`, `9001` free on the host

## Setup & Run

```bash
# 1. Unzip / clone into a folder and cd into it
cd cloud-storage-stack

# 2. Create your real environment file
cp .env.example .env

# 3. Edit .env and set real passwords
nano .env

# 4. Start the stack (detached)
docker compose up -d

# 5. Watch it come up (optional)
docker compose logs -f
```

## Verify

```bash
docker compose ps
```

All 5 long-running services (nginx, app, db, redis, minio) should show
`Up`/`running`. `minio-init` will show `Exited (0)` — that's expected,
it's a one-shot job that creates the bucket and enables encryption, then exits.

## Access

- **NextCloud**: http://localhost:8080
  - First load walks you through finishing setup.
  - Login with the admin user/password set in `.env`
    (`NEXTCLOUD_ADMIN_USER` / `NEXTCLOUD_ADMIN_PASSWORD`).

- **MinIO Console**: http://localhost:9001
  - Login with `MINIO_ROOT_USER` / `MINIO_ROOT_PASSWORD` from `.env`.
  - You should see the bucket named in `MINIO_BUCKET` already created,
    with encryption enabled (check bucket settings → Encryption).

## Connect NextCloud to MinIO (S3 as primary/external storage)

1. In NextCloud, go to **Settings → Administration → External Storage**.
2. Enable the "External storage support" app if not already enabled
   (Apps → Search "External storage").
3. Add new storage:
   - **Storage type**: Amazon S3
   - **Bucket**: value of `MINIO_BUCKET` in `.env`
   - **Hostname**: `minio`
   - **Port**: `9000`
   - **Region**: leave blank or `us-east-1`
   - **Enable SSL**: unchecked (demo uses plain HTTP internally)
   - **Enable Path Style**: checked (required for MinIO)
   - **Access Key**: value of `MINIO_ROOT_USER`
   - **Secret Key**: value of `MINIO_ROOT_PASSWORD`
4. Save. Upload a file in NextCloud — you'll see the corresponding object
   appear in the MinIO Console under that bucket.

## Enable NextCloud's own encryption layer (second layer, app-level)

```bash
docker compose exec app php occ app:enable encryption
docker compose exec app php occ encryption:enable
docker compose exec app php occ encryption:status
```

## Stopping / Resetting

```bash
# Stop containers, keep data
docker compose down

# Stop and wipe all data (fresh start)
docker compose down -v
```

## Troubleshooting

- **"Access through untrusted domain"** on first load: add your hostname
  to `NEXTCLOUD_TRUSTED_DOMAINS` in `docker-compose.yml` under the `app`
  service environment, then `docker compose up -d` again.
- **502 from nginx**: the `app` (PHP-FPM) container is still starting —
  give it 20-30s on first boot, check `docker compose logs app`.
- **MinIO bucket not encrypted**: check `docker compose logs minio-init`
  to confirm the `mc encrypt set sse-s3` command ran successfully.
