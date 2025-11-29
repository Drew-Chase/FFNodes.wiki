# Docker Deployment

Docker is the **recommended** deployment method for FFNodes server. This guide covers everything from quick start to production deployments with network storage and multi-architecture support.

## Why Docker?

Docker provides several advantages over native installations:

- **FFmpeg Included**: FFmpeg and FFprobe pre-installed - no manual setup required
- **Isolated Environment**: Runs in container with consistent behavior across systems
- **Easy Updates**: Pull new image and recreate container in seconds
- **Rollback Support**: Keep previous images for instant rollback if needed
- **Multi-Architecture**: Same commands work on x86_64 and ARM64 (including Raspberry Pi)
- **Security**: Runs as non-root user with minimal permissions
- **Resource Control**: Limit CPU, memory, and I/O usage via Docker
- **Health Monitoring**: Built-in health checks for container orchestration

## Docker vs Native Installation

| Feature | Docker | Native |
|---------|--------|--------|
| **FFmpeg Setup** | Included automatically | Manual installation required |
| **Updates** | Pull new image (30 seconds) | Download, install, configure |
| **Isolation** | Full process isolation | Shares system resources |
| **Port Conflicts** | Easy to remap ports | Requires config changes |
| **Multi-Instance** | Run multiple servers easily | Complex setup |
| **Resource Limits** | Built-in Docker limits | Requires systemd/cgroups |
| **Auto-start** | Docker restart policies | Systemd service setup |
| **Backup** | Volume backup | Manual file backup |
| **ARM64 Support** | Automatic platform detection | Manual binary download |

## Multi-Architecture Support

FFNodes Docker images support multiple CPU architectures:

- **linux/amd64** - Intel and AMD x86_64 processors (most common)
- **linux/arm64** - ARM 64-bit processors (Raspberry Pi 4, Apple Silicon via Rosetta, AWS Graviton)

Docker automatically pulls the correct architecture for your platform. No special configuration needed.

## Quick Start

### Pull and Run

```bash
# Pull latest image
docker pull ghcr.io/drew-chase/ffnodes/ffnodes-server:latest

# Run with default configuration (port 7456)
docker run -d \
  --name ffnodes-server \
  -p 7456:7456 \
  -v $(pwd)/config:/app/config \
  -v $(pwd)/media:/app/data \
  ghcr.io/drew-chase/ffnodes/ffnodes-server:latest

# Or run with custom port (8080)
docker run -d \
  --name ffnodes-server \
  -p 8080:8080 \
  -e FFNODE_PORT=8080 \
  -v $(pwd)/config:/app/config \
  -v $(pwd)/media:/app/data \
  ghcr.io/drew-chase/ffnodes/ffnodes-server:latest
```

> **Note**: The default port in the Docker image is **7456**. To use a different port (e.g., 8080), set the `FFNODE_PORT` environment variable and update the port mapping accordingly.

> **Volume Structure**: The container automatically watches `/app/data` for media files. Configuration (config.json, app.db) and logs are stored in `/app/config`. Simply mount your media directory to `/app/data` and a persistent config directory to `/app/config`.

### Verify It's Running

```bash
# Check container status
docker ps | grep ffnodes-server

# View logs
docker logs ffnodes-server

# Extract server GUID (needed for client connections)
docker logs ffnodes-server | grep "Server GUID"
```

### Test API Endpoint

```bash
# If using default port 7456
curl http://localhost:7456/api/status

# If using custom port 8080
curl http://localhost:8080/api/status
```

You should see:
```json
{
  "total_media_files": 0,
  "pending_jobs": 0,
  "active_jobs": 0,
  "connected_clients": 0
}
```

## Docker Compose Setup (Recommended)

For production deployments, use Docker Compose for easier management and configuration.

### Default Environment Variables

The Docker image includes these default environment variables (from Dockerfile):

```dockerfile
ENV RUST_LOG=info
ENV FFNODE_PORT=7456
ENV FFNODE_OUTPUT_CONTAINER=mkv
ENV FFNODE_WATCH_DIRECTORIES='["/app/data"]'
ENV FFNODE_FFMPEG_TEMPLATE="-i {INPUT} -map 0 -c:v h264{HWACCEL_CODE} -b:v 5M -maxrate 8M -bufsize 8M -profile:v high -vf \"scale='min(1920,iw)':-2\" -c:a aac -b:a 320k {OUTPUT}"
ENV FFNODE_CLIENT_TIMEOUT_SECONDS=300
ENV FFNODE_NOTIFY_BATCH_INTERVAL_SECONDS=30
```

You can override any of these by passing environment variables with `-e` flag or in docker-compose.yml.

### Basic Configuration

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  ffnodes-server:
    image: ghcr.io/drew-chase/ffnodes/ffnodes-server:latest
    container_name: ffnodes-server
    restart: unless-stopped
    ports:
      - "7456:7456"  # Default port
    volumes:
      - ./config:/app/config  # Configuration and database
      - ./media:/app/data     # Media files to encode
    environment:
      - RUST_LOG=info
      # Override default port if desired
      # - FFNODE_PORT=8080
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost:7456/api/status"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 5s
```

Run with:
```bash
docker-compose up -d
```

### Production Configuration

For production, add named volumes, network configuration, and resource limits:

```yaml
version: '3.8'

services:
  ffnodes-server:
    image: ghcr.io/drew-chase/ffnodes/ffnodes-server:latest
    container_name: ffnodes-server
    restart: unless-stopped
    networks:
      - ffnodes-net
    ports:
      - "7456:7456"  # Default port, or use 8080:8080 with FFNODE_PORT override
    volumes:
      - ffnodes-config:/app/config     # Named volume for config and database
      - /mnt/media:/app/videos:ro      # Mount video library read-only
      - /mnt/archive:/app/archive:ro   # Additional media sources
    environment:
      # Logging
      - RUST_LOG=info

      # Server configuration (defaults shown)
      - FFNODE_PORT=7456                # Override to 8080 if desired
      - FFNODE_OUTPUT_CONTAINER=mkv

      # Watch directories (JSON array format) - override default ['/app/data'] if needed
      - FFNODE_WATCH_DIRECTORIES=["/app/videos", "/app/archive"]

      # Client timeout (seconds) - default is 300
      - FFNODE_CLIENT_TIMEOUT_SECONDS=300

      # File watcher batch interval (seconds) - default is 30
      - FFNODE_NOTIFY_BATCH_INTERVAL_SECONDS=30

      # Custom FFmpeg template (optional, override default template)
      # Default: -i {INPUT} -map 0 -c:v h264{HWACCEL_CODE} -b:v 5M -maxrate 8M -bufsize 8M -profile:v high -vf "scale='min(1920,iw)':-2" -c:a aac -b:a 320k {OUTPUT}
      # - FFNODE_FFMPEG_TEMPLATE=-i {INPUT} -map 0 -c:v h264{HWACCEL_CODE} -preset medium -crf 23 -c:a aac {OUTPUT}

      # Custom server GUID (optional, auto-generated if not set)
      # - FFNODE_SERVER_GUID=your-custom-guid-here

    # Resource limits
    deploy:
      resources:
        limits:
          cpus: '4.0'
          memory: 4G
        reservations:
          cpus: '1.0'
          memory: 1G

    # Health check (adjust port if FFNODE_PORT is changed)
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost:7456/api/status"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 5s

    # Logging configuration
    logging:
      driver: "json-file"
      options:
        max-size: "100m"
        max-file: "10"

# Named volumes for persistent data
volumes:
  ffnodes-config:

# Custom network
networks:
  ffnodes-net:
    driver: bridge
```

## Environment Variables Reference

All configuration can be provided via environment variables (overrides `config.json`).

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `RUST_LOG` | String | `info` | Log level: `trace`, `debug`, `info`, `warn`, `error` |
| `FFNODE_PORT` | Integer | `7456` | HTTP server port |
| `FFNODE_OUTPUT_CONTAINER` | String | `mkv` | Output container format: `mp4`, `mkv`, `webm`, etc. |
| `FFNODE_WATCH_DIRECTORIES` | JSON Array | `["/app/data"]` | Directories to monitor for media files |
| `FFNODE_FFMPEG_TEMPLATE` | String | (see below) | FFmpeg command template with placeholders |
| `FFNODE_CLIENT_TIMEOUT_SECONDS` | Integer | `300` | Time before reassigning jobs from unresponsive clients |
| `FFNODE_NOTIFY_BATCH_INTERVAL_SECONDS` | Integer | `30` | File watcher batch processing interval |
| `FFNODE_SERVER_GUID` | String | Auto-generated | Custom server GUID for client authentication |

### Default FFmpeg Template

```
-i {INPUT} -map 0 -c:v h264{HWACCEL_CODE} -b:v 5M -maxrate 8M -bufsize 8M -profile:v high -vf "scale='min(1920,iw)':-2" -c:a aac -b:a 320k {OUTPUT}
```

**Placeholders**:
- `{INPUT}` - Replaced with input file path
- `{OUTPUT}` - Replaced with output file path
- `{HWACCEL_CODE}` - Replaced with `_nvenc`, `_amf`, `_qsv`, or empty string (software encoding)

### Example Environment Variables

**Watch Multiple Directories**:
```yaml
environment:
  - FFNODE_WATCH_DIRECTORIES=["/app/videos", "/app/tv-shows", "/app/movies", "/app/archive"]
```

**Custom Encoding Template** (high quality, slower):
```yaml
environment:
  - FFNODE_FFMPEG_TEMPLATE=-i {INPUT} -c:v h264{HWACCEL_CODE} -preset slow -crf 18 -c:a aac -b:a 320k {OUTPUT}
```

**Debug Logging**:
```yaml
environment:
  - RUST_LOG=debug
```

## Volume Management

### Core Volumes

| Container Path | Purpose | Recommended Host Mount |
|----------------|---------|------------------------|
| `/app/config` | Configuration (`config.json`), database (`app.db`), and logs | `./config` or named volume |
| `/app/data` | Default directory for media files to encode (automatically watched) | `./media` or named volume |
| Additional directories | Extra media sources (requires `FFNODE_WATCH_DIRECTORIES` override) | `/mnt/media:/app/videos`, etc. |

### Volume Permissions

The container runs as user `ffnodes` (UID 1000). Ensure volumes have appropriate permissions:

```bash
# Create directories
mkdir -p ./config ./media

# Set ownership (if needed)
sudo chown -R 1000:1000 ./config ./media

# Verify permissions
ls -la ./config ./media
```

### Named Volumes vs Bind Mounts

**Bind Mounts** (simpler, files visible on host):
```yaml
volumes:
  - ./config:/app/config
  - ./media:/app/data
```

**Named Volumes** (Docker-managed, better performance):
```yaml
volumes:
  - ffnodes-config:/app/config
  - ffnodes-media:/app/data

volumes:
  ffnodes-config:
  ffnodes-media:
```

### Network Storage (NFS/SMB/CIFS)

#### NFS Mount (Linux/macOS)

Mount NFS share on host, then bind mount to container:

```bash
# Install NFS client
sudo apt install nfs-common  # Ubuntu/Debian

# Mount NFS share
sudo mkdir -p /mnt/nfs-media
sudo mount -t nfs 192.168.1.100:/export/media /mnt/nfs-media

# Add to /etc/fstab for persistence
echo "192.168.1.100:/export/media /mnt/nfs-media nfs defaults 0 0" | sudo tee -a /etc/fstab
```

Then in `docker-compose.yml`:
```yaml
volumes:
  - /mnt/nfs-media:/app/videos:ro
environment:
  - FFNODE_WATCH_DIRECTORIES=["/app/videos"]
```

#### SMB/CIFS Mount (Windows Share)

```bash
# Install CIFS utilities
sudo apt install cifs-utils  # Ubuntu/Debian

# Create credentials file
sudo nano /root/.smbcredentials
```

Add credentials:
```
username=your-username
password=your-password
domain=WORKGROUP
```

Secure it:
```bash
sudo chmod 600 /root/.smbcredentials
```

Mount share:
```bash
# Create mount point
sudo mkdir -p /mnt/smb-media

# Mount SMB share
sudo mount -t cifs //192.168.1.200/media /mnt/smb-media -o credentials=/root/.smbcredentials,uid=1000,gid=1000

# Add to /etc/fstab for persistence
echo "//192.168.1.200/media /mnt/smb-media cifs credentials=/root/.smbcredentials,uid=1000,gid=1000 0 0" | sudo tee -a /etc/fstab
```

Then in `docker-compose.yml`:
```yaml
volumes:
  - /mnt/smb-media:/app/videos:ro
environment:
  - FFNODE_WATCH_DIRECTORIES=["/app/videos"]
```

## Extracting Server GUID

The server GUID is required for client authentication. Extract it from logs:

```bash
# View logs and find GUID
docker logs ffnodes-server | grep "Server GUID"
```

Output:
```
Server GUID: 550e8400-e29b-41d4-a716-446655440000
```

Alternatively, read from `config.json`:
```bash
docker exec ffnodes-server cat /app/config/config.json | grep server_guid
```

## Real-World Deployment Examples

### Example 1: Home Media Server (Local Storage)

**Scenario**: Convert video library on local disks

```yaml
version: '3.8'

services:
  ffnodes-server:
    image: ghcr.io/drew-chase/ffnodes/ffnodes-server:latest
    container_name: ffnodes-media-server
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - ./config:/app/config
      - /media/movies:/app/movies:ro
      - /media/tv:/app/tv:ro
      - /media/output:/app/output
    environment:
      - RUST_LOG=info
      - FFNODE_PORT=8080
      - FFNODE_WATCH_DIRECTORIES=["/app/movies", "/app/tv"]
      - FFNODE_OUTPUT_CONTAINER=mp4
```

### Example 2: Network Storage Server (NFS)

**Scenario**: Encode videos from NAS with NFS share

```yaml
version: '3.8'

services:
  ffnodes-server:
    image: ghcr.io/drew-chase/ffnodes/ffnodes-server:latest
    container_name: ffnodes-nas-encoder
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - ffnodes-config:/app/config
      - /mnt/nfs-media:/app/nfs-media:ro    # NFS mount from NAS
      - /mnt/nfs-output:/app/nfs-output     # Output to NAS
    environment:
      - RUST_LOG=info
      - FFNODE_PORT=8080
      - FFNODE_WATCH_DIRECTORIES=["/app/nfs-media"]
      - FFNODE_OUTPUT_CONTAINER=mkv
      - FFNODE_CLIENT_TIMEOUT_SECONDS=600   # Longer timeout for network storage

volumes:
  ffnodes-config:
```

### Example 3: Raspberry Pi ARM64 Deployment

**Scenario**: Run server on Raspberry Pi 4 (ARM64) with USB storage

```yaml
version: '3.8'

services:
  ffnodes-server:
    image: ghcr.io/drew-chase/ffnodes/ffnodes-server:latest
    container_name: ffnodes-rpi
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - ./config:/app/config
      - /mnt/usb-drive:/app/videos:ro
    environment:
      - RUST_LOG=info
      - FFNODE_PORT=8080
      - FFNODE_WATCH_DIRECTORIES=["/app/videos"]

    # Resource limits for Raspberry Pi
    deploy:
      resources:
        limits:
          cpus: '2.0'           # Leave cores for other tasks
          memory: 2G            # Don't exceed available RAM
```

**Note**: Docker automatically pulls the ARM64 image on Raspberry Pi. No special configuration needed.

### Example 4: Multi-Node with Docker Swarm

**Scenario**: High-availability setup with multiple server instances (advanced)

```yaml
version: '3.8'

services:
  ffnodes-server:
    image: ghcr.io/drew-chase/ffnodes/ffnodes-server:latest
    deploy:
      replicas: 2               # Run 2 instances
      restart_policy:
        condition: on-failure
      resources:
        limits:
          cpus: '4.0'
          memory: 4G
    ports:
      - "8080:8080"
    volumes:
      - ffnodes-config:/app/config
      - nfs-storage:/app/videos:ro
    environment:
      - RUST_LOG=info
      - FFNODE_PORT=8080
      - FFNODE_WATCH_DIRECTORIES=["/app/videos"]
    networks:
      - ffnodes-swarm

volumes:
  ffnodes-config:
    driver: local
  nfs-storage:
    driver: local
    driver_opts:
      type: nfs
      o: addr=192.168.1.100,rw
      device: ":/export/media"

networks:
  ffnodes-swarm:
    driver: overlay
```

Deploy to swarm:
```bash
docker stack deploy -c docker-compose.yml ffnodes
```

## Multi-Architecture Support

### Automatic Platform Detection

Docker automatically selects the correct image for your CPU:

```bash
# On x86_64 machine
docker pull ghcr.io/drew-chase/ffnodes/ffnodes-server:latest
# Pulls: linux/amd64 image

# On Raspberry Pi 4 (ARM64)
docker pull ghcr.io/drew-chase/ffnodes/ffnodes-server:latest
# Pulls: linux/arm64 image
```

### Manual Platform Selection

Force a specific platform:

```bash
# Force ARM64 on Apple Silicon (if not using Rosetta)
docker run --platform linux/arm64 \
  -d --name ffnodes-server \
  -p 8080:8080 \
  ghcr.io/drew-chase/ffnodes/ffnodes-server:latest
```

### Verify Platform

```bash
docker inspect ffnodes-server | grep Architecture
```

## Building Custom Images

### Local Build (Single Platform)

```bash
# Clone repository
git clone https://github.com/Drew-Chase/FFNodes.git
cd FFNodes

# Build for current architecture
docker build -t ffnodes-server:custom .

# Run custom image
docker run -d --name ffnodes-server -p 8080:8080 ffnodes-server:custom
```

### Multi-Platform Build (x86_64 + ARM64)

Requires Docker Buildx:

```bash
# Create buildx builder
docker buildx create --name ffnodes-builder --use

# Build for both platforms
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t ffnodes-server:custom \
  --load \
  .
```

### Customizing Dockerfile

Common customizations:

**Change FFmpeg version**:
```dockerfile
# In runtime stage, replace:
RUN apt-get update && apt-get install -y ffmpeg

# With:
RUN apt-get update && apt-get install -y ffmpeg=7:6.0-1
```

**Add additional tools**:
```dockerfile
RUN apt-get update && apt-get install -y \
    ffmpeg \
    ca-certificates \
    wget \
    htop \              # Add htop
    vim \               # Add vim
    && rm -rf /var/lib/apt/lists/*
```

## Health Checks

The Docker image includes a built-in health check that queries `/api/status` every 30 seconds.

### View Health Status

```bash
# Check health status
docker ps --filter name=ffnodes-server --format "table {{.Names}}\t{{.Status}}"
```

Output:
```
NAMES            STATUS
ffnodes-server   Up 2 hours (healthy)
```

### Health Check Configuration

Customize in Docker Compose:

```yaml
healthcheck:
  test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost:8080/api/status"]
  interval: 60s      # Check every 60 seconds
  timeout: 5s        # Fail if takes > 5 seconds
  retries: 5         # Mark unhealthy after 5 failures
  start_period: 10s  # Don't check for first 10 seconds
```

### Integration with Monitoring

Health checks integrate with orchestration tools:

- **Docker Compose**: Automatically restart unhealthy containers with `restart: unless-stopped`
- **Docker Swarm**: Remove unhealthy tasks and create new ones
- **Kubernetes**: Liveness/readiness probes based on health checks
- **Watchtower**: Only update healthy containers

## Updating the Container

### Pull New Image and Recreate

```bash
# Pull latest image
docker pull ghcr.io/drew-chase/ffnodes/ffnodes-server:latest

# Stop and remove old container
docker stop ffnodes-server
docker rm ffnodes-server

# Create new container (same volumes = data persists)
docker run -d \
  --name ffnodes-server \
  -p 7456:7456 \
  -v $(pwd)/config:/app/config \
  -v $(pwd)/media:/app/data \
  ghcr.io/drew-chase/ffnodes/ffnodes-server:latest
```

### Update with Docker Compose

```bash
# Pull latest image
docker-compose pull

# Recreate containers with new image
docker-compose up -d
```

### Automatic Updates with Watchtower

Install Watchtower to automatically update containers:

```yaml
services:
  watchtower:
    image: containrrr/watchtower
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    command: --interval 86400  # Check daily
```

Watchtower will automatically:
1. Check for new images
2. Pull updated images
3. Recreate containers with new images
4. Preserve volumes (data persists)

## Troubleshooting

### Container Fails to Start

**Check logs**:
```bash
docker logs ffnodes-server
```

**Common issues**:
- Port already in use: Change host port mapping `-p 8081:7456`
- Volume permission errors: Fix ownership `sudo chown -R 1000:1000 ./config ./media`
- Missing volume directories: Create them `mkdir -p ./config ./media`
- Invalid JSON in `FFNODE_WATCH_DIRECTORIES`: Use single quotes outside, double quotes inside: `'["/app/data"]'`

### Permission Denied Errors

**Symptom**: "Permission denied" accessing `/app/config` or `/app/data`

**Solution**:
```bash
# Fix ownership
sudo chown -R 1000:1000 ./config ./media

# Verify
docker exec ffnodes-server ls -la /app/config
```

### Port Conflicts

**Symptom**: "Address already in use" or "port is already allocated"

**Solution**: Change host port (container port stays 7456 by default):
```bash
docker run -d --name ffnodes-server -p 8080:7456 ...
```

### FFmpeg Not Working

**Symptom**: Jobs fail with "FFmpeg not found" or similar errors

**Verify FFmpeg in container**:
```bash
docker exec ffnodes-server ffmpeg -version
docker exec ffnodes-server ffprobe -version
```

If FFmpeg is missing (shouldn't happen with official image), rebuild container.

### ARM64-Specific Issues

**Symptom**: Container crashes or "exec format error" on Raspberry Pi

**Solution**:
1. Verify ARM64 platform: `docker inspect ffnodes-server | grep Architecture`
2. Should show: `"Architecture": "arm64"`
3. If showing `amd64`, force platform: `docker run --platform linux/arm64 ...`
4. Ensure Raspberry Pi OS is 64-bit (not 32-bit)

### Network Storage Issues

**Symptom**: Files not detected or "No such file or directory"

**Solution**:
1. Verify mount on host: `ls -la /mnt/nfs-media`
2. Check container can access: `docker exec ffnodes-server ls /app/videos`
3. Verify permissions: NFS export must allow UID 1000
4. Check network connectivity: `ping 192.168.1.100` (NAS IP)
5. Ensure `FFNODE_WATCH_DIRECTORIES` matches mounted paths

### Health Check Failing

**Symptom**: Container shows "unhealthy" status

**Check health logs**:
```bash
docker inspect ffnodes-server | grep -A 20 Health
```

**Common causes**:
- Server not responding: Check logs `docker logs ffnodes-server`
- Wrong port in health check: Ensure health check uses same port as `FFNODE_PORT`
- Server taking too long to start: Increase `start_period` in health check config

## Next Steps

- **Configure Watch Directories**: Set `FFNODE_WATCH_DIRECTORIES` to monitor your media folders
- **Install Clients**: Set up worker clients to process encoding jobs - [Client Installation](Client-Installation)
- **Customize Encoding**: Adjust FFmpeg template for your quality/speed requirements - [Configuration Guide](Configuration-Guide)
- **Complete Workflow**: Follow the end-to-end guide - [Getting Started](Getting-Started)

---

**Need Help?**
- Report issues: [GitHub Issues](https://github.com/Drew-Chase/FFNodes/issues)
- Discussions: [GitHub Discussions](https://github.com/Drew-Chase/FFNodes/discussions)
- API Reference: [API Documentation](API)
