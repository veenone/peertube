# MinIO Setup Guide for PeerTube

## ⚠️ License Warning

MinIO changed from Apache 2.0 to **AGPL v3** in 2021. Key implications:
- If you modify MinIO and distribute it, you must release source code
- The free "community edition" has reduced features (no web console SSO, limited admin UI)
- Commercial "AIStor" edition costs $96,000/year minimum
- For internal corporate use without distribution, AGPL is generally fine

**Alternative:** Consider [SeaweedFS](../seaweedfs/) (Apache 2.0 license) for a more permissive option.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                         MinIO                                │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                   MinIO Server                        │  │
│  │                                                       │  │
│  │   S3 API (:9000)         Console (:9001)             │  │
│  │       │                        │                      │  │
│  └───────┼────────────────────────┼──────────────────────┘  │
│          │                        │                         │
└──────────┼────────────────────────┼─────────────────────────┘
           │                        │
    ┌──────▼──────┐          ┌──────▼──────┐
    │ Nginx Proxy │          │ Nginx Proxy │
    │   :9000     │          │   :9001     │
    └──────┬──────┘          └─────────────┘
           │
    ┌──────▼──────┐
    │  PeerTube   │
    └─────────────┘
```

---

## CRITICAL: Virtual-Host Style Requirement

PeerTube **requires** virtual-host style S3 access (not path style):

| Style | URL Format | PeerTube Support |
|-------|------------|------------------|
| Path | `s3.corp.local/bucket/file` | ❌ NOT SUPPORTED |
| Virtual-host | `bucket.s3.corp.local/file` | ✅ REQUIRED |

This means you need:
1. `MINIO_DOMAIN` environment variable set
2. DNS entries for bucket subdomains (wildcard or specific)

---

## DNS Requirements

You need these DNS entries:

```
# MinIO API
s3.corp.local              →  <nginx-ip>

# Bucket subdomains (choose one option)
# Option A: Wildcard (recommended)
*.s3.corp.local            →  <nginx-ip>

# Option B: Specific buckets
peertube-videos.s3.corp.local    →  <nginx-ip>
peertube-playlists.s3.corp.local →  <nginx-ip>

# MinIO Console (optional)
s3-console.corp.local      →  <nginx-ip>
```

---

## File Structure

```
minio/
├── docker-compose.yml        # MinIO deployment
├── .env                      # Environment variables
├── nginx-minio.conf          # Nginx S3 proxy config
├── peertube-minio-config.yaml # PeerTube object storage config
└── README.md                 # This file
```

---

## Step 1: Configure Environment

```bash
cd C:\projects\peertube\minio

# Edit .env with secure credentials
notepad .env
```

Generate secure passwords:
```powershell
# PowerShell
[System.Web.Security.Membership]::GeneratePassword(32,4)

# Or OpenSSL
openssl rand -hex 24
```

---

## Step 2: Create Docker Network

```bash
# Create shared network for PeerTube and MinIO
docker network create peertube_network
```

---

## Step 3: Start MinIO

```bash
cd C:\projects\peertube\minio
docker compose up -d

# Check status
docker compose ps

# View logs
docker compose logs -f minio
```

---

## Step 4: Verify MinIO

```bash
# Check MinIO health
curl http://localhost:9000/minio/health/live

# Check bucket creation
docker compose logs minio-setup
```

### Access MinIO Console

1. Navigate to: `https://s3-console.corp.local:9001`
2. Login with `MINIO_ROOT_USER` / `MINIO_ROOT_PASSWORD`
3. Verify buckets exist: `peertube-videos`, `peertube-playlists`

---

## Step 5: Configure Nginx

Add `nginx-minio.conf` to your Nginx container:

```bash
# Copy to Nginx config directory
# Reload Nginx
docker exec <nginx_container> nginx -t
docker exec <nginx_container> nginx -s reload
```

### SSL Certificates

Generate certificates for:
- `s3.corp.local` (or `*.s3.corp.local` wildcard)
- `s3-console.corp.local`

---

## Step 6: Configure PeerTube

### Option A: Merge into production.yaml

Copy contents from `peertube-minio-config.yaml` into your PeerTube's `production.yaml`.

### Option B: Environment Variables

Add to PeerTube's docker-compose:

```yaml
environment:
  PEERTUBE_OBJECT_STORAGE_ENABLED: "true"
  PEERTUBE_OBJECT_STORAGE_ENDPOINT: "minio:9000"
  PEERTUBE_OBJECT_STORAGE_REGION: "us-east-1"
  PEERTUBE_OBJECT_STORAGE_CREDENTIALS_ACCESS_KEY_ID: "peertube_admin"
  PEERTUBE_OBJECT_STORAGE_CREDENTIALS_SECRET_ACCESS_KEY: "your_secret"
  PEERTUBE_OBJECT_STORAGE_VIDEOS_BUCKET_NAME: "peertube-videos"
  PEERTUBE_OBJECT_STORAGE_VIDEOS_PREFIX: "videos/"
  PEERTUBE_OBJECT_STORAGE_VIDEOS_BASE_URL: "https://peertube-videos.s3.corp.local:9000"
  PEERTUBE_OBJECT_STORAGE_STREAMING_PLAYLISTS_BUCKET_NAME: "peertube-playlists"
  PEERTUBE_OBJECT_STORAGE_STREAMING_PLAYLISTS_BASE_URL: "https://peertube-playlists.s3.corp.local:9000"
```

---

## Step 7: Restart PeerTube

```bash
cd ../peertube
docker compose restart peertube
```

---

## Step 8: Test Upload

1. Login to PeerTube as admin
2. Upload a test video
3. Check Jobs: Administration → System → Jobs
4. Filter by `move-to-object-storage`
5. Verify video plays back correctly

---

## Useful Commands

```bash
# MinIO Client (mc) commands
docker compose exec minio mc alias set local http://localhost:9000 $MINIO_ROOT_USER $MINIO_ROOT_PASSWORD

# List buckets
docker compose exec minio mc ls local

# List bucket contents
docker compose exec minio mc ls local/peertube-videos --recursive

# Check bucket policy
docker compose exec minio mc anonymous get local/peertube-videos

# Get bucket info
docker compose exec minio mc stat local/peertube-videos

# View MinIO server info
docker compose exec minio mc admin info local
```

---

## Troubleshooting

### "Access Denied" errors
- Verify credentials match between MinIO and PeerTube
- Check bucket policy is set to `download` (public read)
- Ensure bucket exists

### Videos upload but don't play
1. Check browser console for CORS errors
2. Verify `base_url` uses virtual-host style: `https://bucket.s3.domain`
3. Check Nginx CORS headers are applied
4. Verify DNS resolves bucket subdomain

### "Invalid endpoint" or connection errors
- Ensure `MINIO_DOMAIN` is set in MinIO environment
- Check PeerTube can reach MinIO: `docker exec peertube curl http://minio:9000`
- Verify network connectivity

### move-to-object-storage jobs failing
- Check PeerTube logs: `docker compose logs peertube`
- Verify MinIO credentials in PeerTube config
- Ensure bucket has write permissions

---

## Comparison: MinIO vs SeaweedFS

| Feature | MinIO | SeaweedFS |
|---------|-------|-----------|
| **License** | AGPL v3 ⚠️ | Apache 2.0 ✅ |
| **Web Console** | Limited (free) | Basic |
| **S3 Style** | Virtual-host only | Path + Virtual-host |
| **DNS Requirement** | Wildcard required | None |
| **Setup Complexity** | Medium | Medium |
| **Performance** | Excellent | Excellent (small files) |
| **Maturity** | Very Mature | Mature |

**Recommendation:** Use SeaweedFS for simpler setup (no wildcard DNS needed) and permissive licensing.

---

## Migration to SeaweedFS

If you want to switch from MinIO to SeaweedFS:

```bash
# Install rclone
# Configure source (MinIO)
rclone config
# Name: minio
# Type: s3
# Provider: Minio
# Endpoint: http://localhost:9000

# Configure destination (SeaweedFS)
# Name: seaweedfs
# Type: s3
# Provider: Other
# Endpoint: http://localhost:8333

# Sync data
rclone sync minio:peertube-videos seaweedfs:peertube-videos --progress
rclone sync minio:peertube-playlists seaweedfs:peertube-playlists --progress

# Update PeerTube config to point to SeaweedFS
# Restart PeerTube
```
