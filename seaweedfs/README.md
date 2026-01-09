# SeaweedFS Setup Guide for PeerTube

## ✅ License: Apache 2.0

SeaweedFS uses the permissive Apache 2.0 license - no copyleft restrictions, safe for any commercial use.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    SeaweedFS Cluster                         │
│                                                              │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐              │
│  │  Master  │◄──►│  Volume  │◄──►│  Filer   │              │
│  │  :9333   │    │  :8080   │    │  :8888   │              │
│  └──────────┘    └──────────┘    └──────────┘              │
│       │                               │                     │
│       │              ┌────────────────┘                     │
│       │              │                                      │
│       │         ┌────▼─────┐                               │
│       └────────►│ S3 API   │◄──── PeerTube                 │
│                 │  :8333   │                                │
│                 └──────────┘                                │
└─────────────────────────────────────────────────────────────┘
```

## Components

| Component | Port | Purpose |
|-----------|------|---------|
| Master | 9333 | Cluster coordination, volume assignment |
| Volume | 8080 | Actual data storage |
| Filer | 8888 | File system abstraction, metadata |
| S3 | 8333 | S3-compatible API gateway |

---

## Advantages over MinIO

| Feature | SeaweedFS | MinIO |
|---------|-----------|-------|
| **License** | Apache 2.0 ✅ | AGPL v3 ⚠️ |
| **S3 URL Style** | Path + Virtual-host | Virtual-host only |
| **DNS Requirements** | None ✅ | Wildcard required |
| **Setup Complexity** | Simple | Medium |
| **Small Files** | Excellent | Good |

---

## File Structure

```
seaweedfs/
├── docker-compose.yml    # SeaweedFS cluster deployment
├── s3.json               # S3 credentials and access control
├── filer.toml            # Metadata backend configuration
├── .env                  # Environment variables
└── README.md             # This file
```

---

## Quick Start

```powershell
cd C:\projects\peertube\seaweedfs

# 1. Configure credentials
notepad s3.json    # Change all secretKey values!
notepad .env       # Match credentials

# 2. Create shared network
docker network create peertube_network

# 3. Start SeaweedFS
docker compose up -d

# 4. Verify
curl http://localhost:9333/cluster/status
curl http://localhost:8333/
```

---

## Configuration Files

### s3.json - S3 Credentials

Configure access keys for:
- `admin` - Full admin access
- `peertube` - PeerTube service account (Read, Write, List)
- `readonly` - Read-only access
- `anonymous` - Public read access

**Important:** The `peertube` credentials must match what you configure in PeerTube!

### filer.toml - Metadata Backend

Default: LevelDB (embedded database, good for single-node)

For production, consider:
- PostgreSQL
- MySQL
- Redis

### .env - Environment Variables

Configure:
- Volume size limits
- Replication strategy
- Port mappings

---

## Verify Installation

```bash
# Check cluster status
curl http://localhost:9333/cluster/status

# Check S3 API
curl http://localhost:8333/

# List buckets (after init completes)
docker compose logs seaweed-init
```

---

## Create Buckets Manually

If the init container fails:

```bash
docker compose exec seaweed-master weed shell

# In weed shell:
s3.bucket.create -name peertube-videos
s3.bucket.create -name peertube-playlists
exit
```

---

## Connect to PeerTube

Use `docker-compose.seaweedfs.yml` in the peertube folder:

```bash
cd ../peertube
docker compose -f docker-compose.seaweedfs.yml up -d
```

Or update the main docker-compose.yml environment variables:
```yaml
PEERTUBE_OBJECT_STORAGE_ENDPOINT: "seaweed_s3:8333"
PEERTUBE_OBJECT_STORAGE_VIDEOS_BASE_URL: "https://s3.corp.local:8333/peertube-videos"
```

---

## Useful Commands

```bash
# View logs
docker compose logs -f seaweed-s3

# Check cluster status
curl http://localhost:9333/cluster/status

# List volumes
curl http://localhost:9333/vol/status

# Weed shell (admin CLI)
docker compose exec seaweed-master weed shell

# In weed shell:
> s3.bucket.list
> volume.list
> fs.ls /
```

---

## Troubleshooting

### S3 connection refused
- Check seaweed-s3 container is running
- Verify filer is healthy first (S3 depends on it)

### Buckets not created
- Check seaweed-init logs
- Create manually via weed shell

### Videos not moving to S3
- Verify PeerTube can reach seaweed_s3:8333
- Check credentials match between s3.json and PeerTube config
- Review PeerTube logs for errors

---

## Scaling

### Add More Volume Servers

Uncomment `seaweed-volume2` in docker-compose.yml:

```bash
docker compose up -d seaweed-volume2
```

### Enable Replication

Change `DEFAULT_REPLICATION` in `.env`:
- `000` = no replication
- `001` = 1 copy on same rack
- `010` = 1 copy on different rack
- `100` = 1 copy on different data center
