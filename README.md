# PeerTube Corporate Video Platform

A complete deployment package for PeerTube with Keycloak SSO authentication and S3-compatible object storage (SeaweedFS or MinIO).

## Features

- **PeerTube** - Self-hosted video platform (YouTube alternative)
- **Keycloak OIDC** - Single Sign-On with corporate identity provider
- **S3 Object Storage** - Scalable video storage with two options:
  - **SeaweedFS** (Recommended) - Apache 2.0 license, simpler setup
  - **MinIO** - AGPL v3 license, maximum S3 compatibility
- **Nginx Reverse Proxy** - SSL termination and load balancing
- **Docker Compose** - Easy deployment and management

---

## Architecture

```
                         ┌─────────────────────────────────┐
                         │           Keycloak              │
                         │        (SSO Provider)           │
                         └─────────────┬───────────────────┘
                                       │ OIDC
                                       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                           Nginx Reverse Proxy                                 │
│                                                                               │
│   :8443 ──► PeerTube       :8333 ──► SeaweedFS S3   (or :9000 ──► MinIO)    │
└───────────────────────────────────┬───────────────────────────────────────────┘
                                    │
        ┌───────────────────────────┼───────────────────────────┐
        │                           │                           │
        ▼                           ▼                           ▼
┌───────────────┐          ┌───────────────┐          ┌───────────────┐
│   PeerTube    │          │  PostgreSQL   │          │     Redis     │
│    :9000      │          │    :5432      │          │    :6379      │
└───────┬───────┘          └───────────────┘          └───────────────┘
        │
        │ S3 API
        ▼
┌───────────────────────────────────────────────────────────────┐
│                      Object Storage                            │
│                                                                │
│   SeaweedFS (Apache 2.0)          OR          MinIO (AGPL v3) │
│   ├── Master :9333                            └── S3 :9000    │
│   ├── Volume :8080                                             │
│   ├── Filer  :8888                                             │
│   └── S3     :8333                                             │
└───────────────────────────────────────────────────────────────┘
```

---

## Directory Structure

```
C:\projects\peertube\
│
├── README.md                         # This file
├── SETUP-GUIDE.md                    # Detailed setup instructions
│
├── peertube\                         # PeerTube Application
│   ├── docker-compose.yml            # Default configuration
│   ├── docker-compose.seaweedfs.yml  # SeaweedFS-specific config
│   ├── docker-compose.minio.yml      # MinIO-specific config
│   ├── production.yaml               # PeerTube settings
│   └── .env                          # Environment variables
│
├── seaweedfs\                        # SeaweedFS S3 Storage
│   ├── docker-compose.yml            # SeaweedFS cluster
│   ├── s3.json                       # S3 credentials
│   ├── filer.toml                    # Metadata configuration
│   ├── .env                          # Environment variables
│   └── README.md                     # SeaweedFS documentation
│
├── minio\                            # MinIO S3 Storage
│   ├── docker-compose.yml            # MinIO server
│   ├── nginx-minio.conf              # Nginx proxy config
│   ├── peertube-minio-config.yaml    # PeerTube S3 config
│   ├── .env                          # Environment variables
│   └── README.md                     # MinIO documentation
│
└── nginx\                            # Nginx Configurations
    ├── nginx-peertube.conf           # PeerTube reverse proxy
    └── nginx-seaweedfs.conf          # SeaweedFS S3 proxy
```

---

## Quick Start

### Prerequisites

- Docker & Docker Compose
- Keycloak server (for SSO)
- DNS entries configured
- SSL certificates

### Option A: Deploy with SeaweedFS (Recommended)

```powershell
# 1. Create shared Docker network
docker network create peertube_network

# 2. Configure and start SeaweedFS
cd seaweedfs
# Edit s3.json - update all secretKey values
# Edit .env - match credentials
docker compose up -d
cd ..

# 3. Configure and start PeerTube
cd peertube
# Edit .env - update all values
docker compose -f docker-compose.seaweedfs.yml up -d

# 4. Get admin password
docker compose exec -u peertube peertube npm run reset-password -- -u root

# 5. Access PeerTube
# https://peertube.corp.local:8443
```

### Option B: Deploy with MinIO

```powershell
# 1. Create shared Docker network
docker network create peertube_network

# 2. Configure DNS (REQUIRED for MinIO)
# Add wildcard: *.s3.corp.local → your-nginx-ip

# 3. Configure and start MinIO
cd minio
# Edit .env - update credentials
docker compose up -d
cd ..

# 4. Configure and start PeerTube
cd peertube
# Edit .env - update for MinIO settings
docker compose -f docker-compose.minio.yml up -d

# 5. Get admin password
docker compose exec -u peertube peertube npm run reset-password -- -u root

# 6. Access PeerTube
# https://peertube.corp.local:8443
```

---

## S3 Storage Comparison

| Feature | SeaweedFS | MinIO |
|---------|-----------|-------|
| **License** | Apache 2.0 ✅ | AGPL v3 ⚠️ |
| **Commercial Use** | Free, no restrictions | Free, but copyleft applies |
| **S3 Port** | 8333 | 9000 |
| **URL Style** | Path style (simpler) | Virtual-host only |
| **DNS Requirements** | Single hostname | Wildcard DNS required |
| **Setup Complexity** | Simple | Medium |
| **Web Console** | Basic (Master UI) | Limited (free version) |
| **Small Files** | Excellent (O(1) seek) | Good |
| **Large Files** | Good | Excellent |
| **Maturity** | Mature | Very Mature |

### Recommendation

- **SeaweedFS** for most deployments - simpler setup, no DNS wildcard needed, permissive license
- **MinIO** if you need maximum S3 compatibility or are already familiar with MinIO

---

## Configuration

### Required Environment Variables

Edit `peertube/.env`:

```bash
# PeerTube
PEERTUBE_HOSTNAME=peertube.corp.local
PEERTUBE_PORT=8443
PEERTUBE_DB_PASSWORD=<secure-password>
PEERTUBE_SECRET=<64-char-hex-secret>

# Keycloak
KEYCLOAK_URL=https://keycloak.corp.local
KEYCLOAK_REALM=corp
KEYCLOAK_CLIENT_ID=peertube
KEYCLOAK_CLIENT_SECRET=<from-keycloak>

# S3 Storage (SeaweedFS)
S3_HOSTNAME=s3.corp.local
S3_PORT=8333
S3_ACCESS_KEY=peertube_access_key
S3_SECRET_KEY=<secure-secret>
```

### Generate Secure Secrets

```powershell
# Database password
openssl rand -base64 24

# PeerTube secret (64 hex chars)
openssl rand -hex 32

# S3 secret key
openssl rand -hex 32
```

---

## Keycloak OIDC Setup

### 1. Create Client in Keycloak

| Setting | Value |
|---------|-------|
| Client type | OpenID Connect |
| Client ID | `peertube` |
| Client authentication | ON |
| Standard flow | Enabled |

### 2. Configure Access Settings

| Setting | Value |
|---------|-------|
| Root URL | `https://peertube.corp.local:8443` |
| Valid redirect URIs | `https://peertube.corp.local:8443/plugins/auth-openid-connect/router/code-cb` |
| Web origins | `https://peertube.corp.local:8443` |

### 3. Install OIDC Plugin in PeerTube

1. Login as admin
2. Go to **Administration** → **Plugins/Themes**
3. Search for `auth-openid-connect`
4. Install and configure with Keycloak details

---

## DNS Requirements

### For SeaweedFS

```
peertube.corp.local     →  <nginx-ip>
s3.corp.local           →  <nginx-ip>
```

### For MinIO (additional)

```
peertube.corp.local     →  <nginx-ip>
s3.corp.local           →  <nginx-ip>
*.s3.corp.local         →  <nginx-ip>   # Wildcard required!
s3-console.corp.local   →  <nginx-ip>   # Optional (MinIO web UI)
```

---

## SSL Certificates

Generate certificates for:

| Service | Domain | Port |
|---------|--------|------|
| PeerTube | `peertube.corp.local` | 8443 |
| SeaweedFS S3 | `s3.corp.local` | 8333 |
| MinIO S3 | `s3.corp.local` + `*.s3.corp.local` | 9000 |
| MinIO Console | `s3-console.corp.local` | 9001 |

---

## Useful Commands

### PeerTube

```bash
# View logs
docker compose logs -f peertube

# Reset admin password
docker compose exec -u peertube peertube npm run reset-password -- -u root

# Backup database
docker compose exec peertube_postgres pg_dump -U peertube peertube > backup.sql

# Restart
docker compose restart peertube
```

### SeaweedFS

```bash
# Cluster status
curl http://localhost:9333/cluster/status

# S3 health check
curl http://localhost:8333/

# Weed shell (admin CLI)
docker compose exec seaweed-master weed shell
> s3.bucket.list
> volume.list
```

### MinIO

```bash
# Health check
curl http://localhost:9000/minio/health/live

# List buckets
docker compose exec minio mc ls local

# Access console
# https://s3-console.corp.local:9001
```

---

## Troubleshooting

### OIDC Login Not Working

- Verify redirect URI matches exactly in Keycloak
- Check client is set to "confidential"
- Ensure OIDC plugin is enabled and configured

### Videos Not Moving to S3

```bash
# Check PeerTube logs
docker compose logs peertube | grep -i "object"

# Test S3 connectivity from PeerTube
docker compose exec peertube curl http://seaweed_s3:8333/
# or for MinIO
docker compose exec peertube curl http://minio:9000/
```

### Videos Upload but Don't Play

1. Check browser console for CORS errors
2. Verify `base_url` is browser-accessible
3. Check Nginx CORS headers are applied
4. For MinIO: verify wildcard DNS is working

### MinIO: "Invalid endpoint" Error

- Ensure `MINIO_DOMAIN` is set
- Verify DNS wildcard is configured
- Check bucket subdomains resolve correctly

---

## Corporate Features Pre-configured

- ✅ **Public registration disabled** - Users can only login via Keycloak SSO
- ✅ **Federation disabled** - Content stays internal
- ✅ **User quotas** - 5GB total, 1GB daily per user
- ✅ **Live streaming** - Enabled for webinars/town halls
- ✅ **Transcoding** - 360p to 1080p for bandwidth flexibility
- ✅ **Search index disabled** - Content stays private

---

## Support

For detailed setup instructions, see:
- [SETUP-GUIDE.md](SETUP-GUIDE.md) - Complete deployment guide
- [seaweedfs/README.md](seaweedfs/README.md) - SeaweedFS documentation
- [minio/README.md](minio/README.md) - MinIO documentation

---

## License

This deployment configuration is provided as-is for corporate use.

- **PeerTube** - AGPL v3
- **SeaweedFS** - Apache 2.0
- **MinIO** - AGPL v3
- **PostgreSQL** - PostgreSQL License
- **Redis** - BSD 3-Clause
- **Nginx** - BSD 2-Clause
