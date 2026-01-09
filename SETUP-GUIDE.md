# PeerTube Deployment Guide
## With Keycloak OIDC + S3 Object Storage (MinIO or SeaweedFS)

## Overview

This deployment package provides everything needed to run PeerTube with:
- **Keycloak OIDC** authentication (SSO)
- **S3 Object Storage** (choice of MinIO or SeaweedFS)
- **Nginx** reverse proxy with SSL

---

## Directory Structure

```
C:\projects\peertube\
│
├── peertube\                         # PeerTube application
│   ├── docker-compose.yml            # PeerTube + PostgreSQL + Redis
│   ├── docker-compose.minio.yml      # PeerTube with MinIO config
│   ├── docker-compose.seaweedfs.yml  # PeerTube with SeaweedFS config
│   ├── production.yaml               # PeerTube configuration
│   └── .env                          # Environment variables
│
├── seaweedfs\                        # SeaweedFS S3 (Apache 2.0) ✅
│   ├── docker-compose.yml
│   ├── s3.json                       # S3 credentials
│   ├── filer.toml                    # Metadata config
│   └── .env
│
├── minio\                            # MinIO S3 (AGPL v3) ⚠️
│   ├── docker-compose.yml
│   ├── peertube-minio-config.yaml
│   ├── nginx-minio.conf
│   └── .env
│
├── nginx\                            # Nginx configurations
│   ├── nginx-peertube.conf
│   └── nginx-seaweedfs.conf
│
└── SETUP-GUIDE.md                    # This file
```

---

## Choose Your S3 Backend

| Feature | SeaweedFS | MinIO |
|---------|-----------|-------|
| **License** | Apache 2.0 ✅ | AGPL v3 ⚠️ |
| **Web Console** | Basic | Limited (free version) |
| **S3 URL Style** | Path + Virtual-host | Virtual-host only |
| **DNS Requirements** | None | Wildcard DNS required |
| **Setup Complexity** | Simple | Medium |
| **Small Files** | Excellent | Good |
| **Large Files** | Good | Excellent |

### Recommendation

- **SeaweedFS** — Better for most corporate deployments
  - No wildcard DNS needed
  - Apache 2.0 license (no legal concerns)
  - Simpler configuration

- **MinIO** — Better if you need
  - Maximum S3 compatibility
  - Already familiar with MinIO
  - Don't mind AGPL licensing

---

## Quick Start

### Option A: PeerTube + SeaweedFS (Recommended)

```powershell
cd C:\projects\peertube

# 1. Create shared network
docker network create peertube_network

# 2. Configure SeaweedFS credentials
cd seaweedfs
notepad s3.json  # Update secretKey values
notepad .env     # Match credentials

# 3. Start SeaweedFS
docker compose up -d
cd ..

# 4. Configure PeerTube
cd peertube
notepad .env  # Update all credentials
# Use docker-compose.seaweedfs.yml settings

# 5. Start PeerTube
docker compose up -d
```

### Option B: PeerTube + MinIO

```powershell
cd C:\projects\peertube

# 1. Create shared network
docker network create peertube_network

# 2. Configure MinIO
cd minio
notepad .env  # Update MINIO_ROOT_PASSWORD

# 3. Start MinIO
docker compose up -d
cd ..

# 4. Set up DNS (REQUIRED for MinIO)
# Add wildcard: *.s3.corp.local → nginx-ip

# 5. Configure PeerTube
cd peertube
notepad .env
# Use docker-compose.minio.yml settings

# 6. Start PeerTube
docker compose up -d
```

---

## Keycloak OIDC Configuration

### 1. Create Keycloak Client

1. Log into Keycloak Admin Console
2. Select your realm (e.g., `corp`)
3. Go to **Clients** → **Create client**

### 2. Client Settings

| Setting | Value |
|---------|-------|
| Client type | OpenID Connect |
| Client ID | `peertube` |
| Client authentication | **ON** |
| Standard flow | ✅ Enabled |

### 3. Access Settings

| Setting | Value |
|---------|-------|
| Root URL | `https://peertube.corp.local:8443` |
| Valid redirect URIs | `https://peertube.corp.local:8443/plugins/auth-openid-connect/router/code-cb` |
| Web origins | `https://peertube.corp.local:8443` |

### 4. Get Client Secret

1. Go to **Credentials** tab
2. Copy the **Client secret**
3. Add to PeerTube `.env` as `KEYCLOAK_CLIENT_SECRET`

---

## Install OIDC Plugin

After PeerTube is running:

1. Login as admin
2. Go to **Administration** → **Plugins/Themes**
3. Click **Search** tab
4. Search for `auth-openid-connect`
5. Click **Install**

### Configure Plugin

| Setting | Value |
|---------|-------|
| Discover URL | `https://keycloak.corp.local/realms/corp/.well-known/openid-configuration` |
| Client ID | `peertube` |
| Client Secret | (from Keycloak) |
| Scope | `openid email profile` |
| Username property | `preferred_username` |
| Mail property | `email` |
| Display name property | `name` |

---

## Nginx Configuration

Add these configs to your Nginx container:

### For SeaweedFS
- `nginx/nginx-peertube.conf` — PeerTube on port 8443
- `nginx/nginx-seaweedfs.conf` — S3 API on port 8333

### For MinIO
- `nginx/nginx-peertube.conf` — PeerTube on port 8443
- `minio/nginx-minio.conf` — S3 API on port 9000, Console on 9001

---

## SSL Certificates

Generate certificates for:

| Service | Domain | Port |
|---------|--------|------|
| PeerTube | `peertube.corp.local` | 8443 |
| SeaweedFS S3 | `s3.corp.local` | 8333 |
| MinIO S3 | `s3.corp.local` (+ `*.s3.corp.local`) | 9000 |
| MinIO Console | `s3-console.corp.local` | 9001 |

---

## Verify Deployment

### Check Services

```bash
# PeerTube
curl -I https://peertube.corp.local:8443/api/v1/config

# SeaweedFS
curl http://localhost:9333/cluster/status  # Master
curl http://localhost:8333/                 # S3

# MinIO
curl http://localhost:9000/minio/health/live
```

### Test Video Upload

1. Login to PeerTube
2. Upload a test video
3. Check **Administration** → **System** → **Jobs**
4. Filter by `move-to-object-storage`
5. Verify job completes
6. Play video to confirm playback works

---

## Troubleshooting

### OIDC Login Not Working
- Verify redirect URI matches exactly in Keycloak
- Check Keycloak client is set to "confidential"
- Ensure plugin is enabled and configured

### Videos Not Moving to S3
- Check PeerTube logs: `docker compose logs peertube`
- Verify S3 credentials match
- Test S3 connectivity from PeerTube container

### Videos Upload but Don't Play
- Check browser console for CORS errors
- Verify `base_url` is accessible from browser
- Check Nginx CORS headers

### MinIO-Specific: "Invalid endpoint"
- Ensure `MINIO_DOMAIN` is set
- Verify wildcard DNS is configured
- Check bucket subdomains resolve

---

## Useful Commands

```bash
# View logs
docker compose logs -f <service>

# Restart service
docker compose restart <service>

# Get admin password
docker compose exec -u peertube peertube npm run reset-password -- -u root

# Backup database
docker compose exec peertube_postgres pg_dump -U peertube peertube > backup.sql

# List S3 buckets (SeaweedFS)
docker compose exec seaweed-master weed shell
> s3.bucket.list

# List S3 buckets (MinIO)
docker compose exec minio mc ls local
```

---

## Architecture Diagram

```
                         ┌─────────────────────────────────┐
                         │           Keycloak              │
                         │     (OIDC Authentication)       │
                         └─────────────┬───────────────────┘
                                       │
                                       │ OIDC
                                       │
┌──────────────────────────────────────┼───────────────────────────────────────┐
│                                      │                                        │
│   ┌──────────────────────────────────▼───────────────────────────────────┐   │
│   │                         Nginx Reverse Proxy                           │   │
│   │                                                                       │   │
│   │   :8443 ─────► PeerTube                                              │   │
│   │   :8333 ─────► SeaweedFS S3  (or :9000 for MinIO)                   │   │
│   │   :9001 ─────► MinIO Console (optional)                              │   │
│   └───────────────────────────────────────────────────────────────────────┘   │
│                                      │                                        │
│              ┌───────────────────────┼───────────────────────┐               │
│              │                       │                        │               │
│              ▼                       ▼                        ▼               │
│   ┌──────────────────┐   ┌──────────────────┐   ┌──────────────────┐        │
│   │    PeerTube      │   │   PostgreSQL     │   │     Redis        │        │
│   │    :9000         │   │    :5432         │   │    :6379         │        │
│   └────────┬─────────┘   └──────────────────┘   └──────────────────┘        │
│            │                                                                  │
│            │ S3 API                                                          │
│            ▼                                                                  │
│   ┌──────────────────────────────────────────────────────────────────┐      │
│   │                    Object Storage                                 │      │
│   │                                                                   │      │
│   │   SeaweedFS (:8333)          OR          MinIO (:9000)           │      │
│   │   ├── Master (:9333)                     └── S3 + Console        │      │
│   │   ├── Volume (:8080)                                              │      │
│   │   ├── Filer (:8888)                                               │      │
│   │   └── S3 Gateway (:8333)                                          │      │
│   └──────────────────────────────────────────────────────────────────┘      │
│                                                                              │
│                              Docker Networks                                 │
└──────────────────────────────────────────────────────────────────────────────┘
```
