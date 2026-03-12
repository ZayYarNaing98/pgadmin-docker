# pgAdmin with Docker

Run pgAdmin 4 locally using Docker Compose.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

## Setup

1. Clone or copy this repository.
2. (Optional) Update the credentials in `docker-compose.yml`:
   ```yaml
   PGADMIN_DEFAULT_EMAIL: admin@admin.com
   PGADMIN_DEFAULT_PASSWORD: admin
   ```

## Usage

**Start:**
```bash
docker compose up -d
```

**Stop:**
```bash
docker compose down
```

**Stop and remove data volume:**
```bash
docker compose down -v
```

## Access

Open http://localhost:5050 in your browser.

| Field    | Value           |
|----------|-----------------|
| Email    | admin@admin.com |
| Password | admin           |

## Connecting to a PostgreSQL Database

In pgAdmin, go to **Servers > Register > Server** and fill in:

| Field    | Value                                      |
|----------|--------------------------------------------|
| Name     | Any name                                   |
| Host     | Your machine's IP (if Postgres is on host) |
| Port     | 5432                                       |
| Username | Your Postgres username                     |
| Password | Your Postgres password                     |

> **Note:** Do not use `localhost` as the host — use your machine's LAN IP (e.g. `192.168.x.x`) or `host.docker.internal` on Mac/Windows. On Linux, use `172.17.0.1` (default Docker bridge gateway) or your machine's IP.

## Data Persistence

pgAdmin data (saved servers, preferences) is stored in a Docker volume named `pgadmin_data`. It persists across container restarts unless you run `docker compose down -v`.
