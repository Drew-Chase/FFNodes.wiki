# Configuration Guide

This comprehensive guide covers all FFNodes server configuration options, FFmpeg templates, environment variables, and advanced settings.

## Configuration File Location

The server looks for `config.json` in different locations depending on how it's run:

| Installation Method         | Configuration Path                                        |
|-----------------------------|-----------------------------------------------------------|
| **Debug build** (cargo run) | `target/dev-env/server/config.json`                       |
| **Production binary**       | `./config.json` (same directory as executable)            |
| **Docker container**        | `/app/data/config.json` (volume mounted from host)        |
| **Linux systemd service**   | `/var/lib/ffnodes/config.json` (WorkingDirectory setting) |
| **Windows service**         | Custom path specified in service configuration            |

**Auto-Generation**: If `config.json` doesn't exist, the server generates a default configuration with a new server GUID on first launch.

## Configuration Schema

### Complete Example

```json
{
  "port": 7456,
  "ffmpeg": "/usr/bin/ffmpeg",
  "ffprobe": "/usr/bin/ffprobe",
  "watch_directories": [
    "/mnt/media/movies",
    "/mnt/media/tv-shows",
    "/videos/archive"
  ],
  "server_guid": "550e8400-e29b-41d4-a716-446655440000",
  "jwt_secret": "a7f8c23d-9b1e-4f6a-8d3c-5e7b9a1f4c2d",
  "ffmpeg_template": "-i {INPUT} -map 0 -c:v h264{HWACCEL_CODE} -b:v 5M -maxrate 8M -bufsize 8M -profile:v high -vf \"scale='min(1920,iw)':-2\" -c:a aac -b:a 320k {OUTPUT}",
  "output_container": "mkv",
  "client_timeout_seconds": 300,
  "notify_batch_interval_seconds": 30
}
```

### Minimal Example

```json
{
  "port": 8080,
  "watch_directories": [
    "/videos"
  ]
}
```

Most fields have sensible defaults and are auto-detected. Only `watch_directories` is typically required.

## Field Reference

### port

**Type**: Integer
**Default**: `7456`
**Environment Variable**: `FFNODE_PORT`

The HTTP server port for the REST API and WebSocket endpoint.

**Example**:

```json
{
  "port": 8080
}
```

**Common Ports**:

- `7456` - Default
- `8080` - Common alternative (HTTP proxy)
- `3000` - Development server convention

**Security Note**: If exposing to internet, use a reverse proxy (Nginx, Caddy) with HTTPS rather than exposing this port directly.

### ffmpeg

**Type**: String (file path)
**Default**: Auto-detected from PATH
**Environment Variable**: None (only in config file)

Path to the FFmpeg binary executable.

**Auto-Detection**:

1. Checks PATH environment variable
2. Checks common locations: `/usr/bin/ffmpeg`, `/usr/local/bin/ffmpeg`, `C:\Program Files\ffmpeg\bin\ffmpeg.exe`
3. On development, auto-downloads from ffbinaries.com to `meta/ffmpeg/` if not found

**Example**:

```json
{
  "ffmpeg": "/usr/local/bin/ffmpeg"
}
```

**Windows**:

```json
{
  "ffmpeg": "C:\\Program Files\\ffmpeg\\bin\\ffmpeg.exe"
}
```

### ffprobe

**Type**: String (file path)
**Default**: Auto-detected from PATH
**Environment Variable**: None (only in config file)

Path to the FFprobe binary executable (used for metadata extraction).

**Auto-Detection**: Same logic as `ffmpeg` field.

**Example**:

```json
{
  "ffprobe": "/usr/local/bin/ffprobe"
}
```

### watch_directories

**Type**: Array of strings (directory paths)
**Default**: `[]` (empty array)
**Environment Variable**: `FFNODE_WATCH_DIRECTORIES`

Directories to monitor for media files. The server recursively scans these directories and creates encoding jobs for supported files.

**Example**:

```json
{
  "watch_directories": [
    "/mnt/media/movies",
    "/mnt/media/tv-shows",
    "/home/user/videos"
  ]
}
```

**Environment Variable Format** (JSON array as string):

```bash
export FFNODE_WATCH_DIRECTORIES='["/videos","/archive"]'
```

**Important Notes**:

- Paths are canonicalized on load (resolved to absolute paths)
- Supports network mounts (NFS, SMB/CIFS, etc.)
- Read-only access is sufficient - server only reads files
- Large directories (10,000+ files) may take time for initial scan (10 concurrent FFprobe)
- File watcher uses batch processing (30-second default) to reduce overhead

**Supported Platforms**:

- **Linux**: Standard paths (`/mnt/`, `/media/`, etc.)
- **Windows**: Drive letters (`C:\Videos`, `D:\Media`, `\\\\SERVER\\Share`)
- **macOS**: Standard paths (`/Volumes/`, `/Users/`, etc.)

### server_guid

**Type**: String (UUID format)
**Default**: Auto-generated (UUID v4)
**Environment Variable**: `FFNODE_SERVER_GUID`

Unique server identifier for client authentication. Clients must provide this GUID during handshake.

**Format**: `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`

**Example**:

```json
{
  "server_guid": "550e8400-e29b-41d4-a716-446655440000"
}
```

**Important Notes**:

- **Do NOT share publicly** - Acts as authentication secret
- Auto-generated on first run if not specified
- Extract from logs: Look for `Server GUID: <uuid>` in startup output
- Can be customized via environment variable for containerized deployments
- Changing this will disconnect all existing clients (they must reconfigure)

### jwt_secret

**Type**: String (UUID format)
**Default**: Auto-generated (UUID v4)
**Environment Variable**: None

JWT token signing secret for client authentication tokens.

**Example**:

```json
{
  "jwt_secret": "a7f8c23d-9b1e-4f6a-8d3c-5e7b9a1f4c2d"
}
```

**Important Notes**:

- Auto-generated on first run
- Added automatically for backwards compatibility (older configs may not have this field)
- Used internally for JWT token generation (client ID tokens)
- Keep secret - treat like a password

### ffmpeg_template

**Type**: String (FFmpeg command template)
**Default**: (see below)
**Environment Variable**: `FFNODE_FFMPEG_TEMPLATE`

FFmpeg command template with placeholders for dynamic values.

**Default Template**:

```
-i {INPUT} -map 0 -c:v h264{HWACCEL_CODE} -b:v 5M -maxrate 8M -bufsize 8M -profile:v high -vf "scale='min(1920,iw)':-2" -c:a aac -b:a 320k {OUTPUT}
```

**Placeholders**:

- `{INPUT}` - Replaced with input file path
- `{OUTPUT}` - Replaced with output file path
- `{HWACCEL_CODE}` - Replaced with hardware acceleration suffix:
    - `_nvenc` - NVIDIA NVENC
    - `_amf` - AMD AMF
    - `_qsv` - Intel Quick Sync
    - `` (empty) - Software encoding

**Example**: Client with NVIDIA GPU encoding `video.mp4`:

```bash
ffmpeg -i /videos/video.mp4 -map 0 -c:v h264_nvenc -b:v 5M -maxrate 8M -bufsize 8M -profile:v high -vf "scale='min(1920,iw)':-2" -c:a aac -b:a 320k /output/video.mp4
```

See "FFmpeg Template System" section below for more examples.

### output_container

**Type**: String
**Default**: `"mp4"`
**Environment Variable**: `FFNODE_OUTPUT_CONTAINER`

Output container format (file extension without dot).

**Example**:

```json
{
  "output_container": "mkv"
}
```

**Supported Formats**:

- `mp4` - MPEG-4 Part 14 (most compatible)
- `mkv` - Matroska (most flexible)
- `webm` - WebM (web-optimized)
- `avi` - Audio Video Interleave
- `mov` - QuickTime Movie
- `flv` - Flash Video
- Any format supported by FFmpeg

**Format Selection Tips**:

- **mp4**: Best for compatibility (all devices/browsers)
- **mkv**: Best for preserving all streams and metadata
- **webm**: Best for web streaming (smaller file size)

### client_timeout_seconds

**Type**: Integer (seconds)
**Default**: `300` (5 minutes)
**Environment Variable**: `FFNODE_CLIENT_TIMEOUT_SECONDS`

Time in seconds before considering a client unresponsive and reassigning its jobs.

**Example**:

```json
{
  "client_timeout_seconds": 600
}
```

**Behavior**:

- Clients send heartbeat every 60 seconds
- If `(now - last_heartbeat) > client_timeout_seconds`, client marked as disconnected
- All `in_progress` jobs assigned to that client are requeued
- Retry count incremented, priority recalculated (lower due to retry penalty)

**Recommendations**:

- **Local network**: 300 seconds (default) is sufficient
- **Network storage**: Increase to 600-900 seconds (NFS/SMB latency)
- **Unstable connections**: Increase to 1200 seconds (20 minutes)
- **Development**: Decrease to 60-120 seconds for faster testing

### notify_batch_interval_seconds

**Type**: Integer (seconds)
**Default**: `30`
**Environment Variable**: `FFNODE_NOTIFY_BATCH_INTERVAL_SECONDS`

File watcher batch processing interval. Events are collected for this duration before processing.

**Example**:

```json
{
  "notify_batch_interval_seconds": 60
}
```

**Behavior**:

- File system events (create, modify, delete) are accumulated
- After interval elapses, all events are processed in batch
- Reduces database load during bulk file operations
- Prevents duplicate processing of rapid file changes

**Recommendations**:

- **Bulk imports**: Increase to 60-120 seconds
- **Real-time monitoring**: Decrease to 10-15 seconds
- **Default**: 30 seconds balances responsiveness and efficiency

## FFmpeg Template System

The template system provides flexible encoding configuration while allowing clients to optimize for their hardware.

### Template Placeholders

| Placeholder      | Replaced With                | Example                            |
|------------------|------------------------------|------------------------------------|
| `{INPUT}`        | Input file path              | `/videos/input.mp4`                |
| `{OUTPUT}`       | Output file path             | `/output/input.mp4`                |
| `{HWACCEL_CODE}` | Hardware acceleration suffix | `_nvenc`, `_amf`, `_qsv`, or empty |

### Hardware Acceleration Codes

| Code       | Hardware         | Encoders                   | Performance     |
|------------|------------------|----------------------------|-----------------|
| `_nvenc`   | NVIDIA GPU       | `h264_nvenc`, `hevc_nvenc` | 5-10x realtime  |
| `_amf`     | AMD GPU          | `h264_amf`, `hevc_amf`     | 4-8x realtime   |
| `_qsv`     | Intel Quick Sync | `h264_qsv`, `hevc_qsv`     | 3-6x realtime   |
| `` (empty) | Software         | `libx264`, `libx265`       | 0.5-2x realtime |

### Example Templates

#### High Quality (Slow, Large Files)

```json
{
  "ffmpeg_template": "-i {INPUT} -c:v h264{HWACCEL_CODE} -preset slow -crf 18 -c:a aac -b:a 320k {OUTPUT}"
}
```

**Use Case**: Archival, master copies, high-quality delivery

#### Balanced (Default)

```json
{
  "ffmpeg_template": "-i {INPUT} -map 0 -c:v h264{HWACCEL_CODE} -b:v 5M -maxrate 8M -bufsize 8M -profile:v high -vf \"scale='min(1920,iw)':-2\" -c:a aac -b:a 320k {OUTPUT}"
}
```

**Use Case**: General-purpose, good quality, reasonable size

#### Fast (Quick, Smaller Files)

```json
{
  "ffmpeg_template": "-i {INPUT} -c:v h264{HWACCEL_CODE} -preset fast -crf 28 -c:a aac -b:a 128k {OUTPUT}"
}
```

**Use Case**: Security footage, surveillance, backup encoding

#### 4K to 1080p Downscale

```json
{
  "ffmpeg_template": "-i {INPUT} -vf \"scale=1920:1080\" -c:v h264{HWACCEL_CODE} -preset medium -crf 23 -c:a copy {OUTPUT}"
}
```

**Use Case**: Reducing storage, web streaming, device compatibility

#### Copy Streams (Re-mux Only)

```json
{
  "ffmpeg_template": "-i {INPUT} -c copy {OUTPUT}"
}
```

**Use Case**: Change container format without re-encoding (fast, lossless)

#### Extract Audio Only

```json
{
  "ffmpeg_template": "-i {INPUT} -vn -c:a aac -b:a 320k {OUTPUT}",
  "output_container": "m4a"
}
```

**Use Case**: Music library conversion, podcast processing

## Environment Variable Override

All configuration fields can be overridden via environment variables. Environment variables take precedence over `config.json`.

### Available Variables

| Environment Variable                   | Config Field                    | Type                                               |
|----------------------------------------|---------------------------------|----------------------------------------------------|
| `FFNODE_PORT`                          | `port`                          | Integer                                            |
| `FFNODE_OUTPUT_CONTAINER`              | `output_container`              | String                                             |
| `FFNODE_WATCH_DIRECTORIES`             | `watch_directories`             | JSON Array (string)                                |
| `FFNODE_FFMPEG_TEMPLATE`               | `ffmpeg_template`               | String                                             |
| `FFNODE_SERVER_GUID`                   | `server_guid`                   | String (UUID)                                      |
| `FFNODE_CLIENT_TIMEOUT_SECONDS`        | `client_timeout_seconds`        | Integer                                            |
| `FFNODE_NOTIFY_BATCH_INTERVAL_SECONDS` | `notify_batch_interval_seconds` | Integer                                            |
| `RUST_LOG`                             | (logging level)                 | String (`trace`, `debug`, `info`, `warn`, `error`) |

### Usage Examples

**Linux/macOS**:

```bash
export FFNODE_PORT=8080
export FFNODE_WATCH_DIRECTORIES='["/videos","/archive"]'
export FFNODE_OUTPUT_CONTAINER=mkv
ffnodes-server
```

**Docker Compose**:

```yaml
environment:
  - FFNODE_PORT=8080
  - FFNODE_WATCH_DIRECTORIES=["/videos","/archive"]
  - FFNODE_OUTPUT_CONTAINER=mkv
  - FFNODE_CLIENT_TIMEOUT_SECONDS=600
```

**Windows PowerShell**:

```powershell
$env:FFNODE_PORT = "8080"
$env:FFNODE_WATCH_DIRECTORIES = '["/videos"]'
ffnodes-server
```

**systemd Service**:

```ini
[Service]
Environment = "FFNODE_PORT=8080"
Environment = "FFNODE_WATCH_DIRECTORIES=['/mnt/media']"
ExecStart = /usr/local/bin/ffnodes-server
```

## Supported Video Formats

FFNodes automatically detects and processes these file formats (47+ formats):

**Common Formats**:
`webm`, `mkv`, `mp4`, `m4v`, `avi`, `mov`, `wmv`, `flv`, `mpg`, `mpeg`, `ogv`, `3gp`

**All Supported Formats**:
`webm`, `mkv`, `flv`, `vob`, `ogv`, `ogg`, `rrc`, `gifv`, `mng`, `mov`, `avi`, `qt`, `wmv`, `yuv`, `rm`, `asf`, `amv`, `mp4`, `m4p`, `m4v`, `mpg`, `mp2`, `mpeg`, `mpe`, `mpv`, `svi`, `3gp`, `3g2`, `mxf`, `roq`, `nsv`, `f4v`, `f4p`, `f4a`, `f4b`, `mts`, `m2ts`, `ts`

**Detection**: By file extension (case-insensitive)

**Adding Custom Formats**:

Currently requires code modification:

1. Edit `ffnodes-server/src/media_files/scanner.rs`
2. Add extension to `SUPPORTED_FORMATS` array
3. Recompile server

## Watch Directories

### Multiple Directories

Monitor multiple locations simultaneously:

```json
{
  "watch_directories": [
    "/mnt/nfs-media/movies",
    "/mnt/nfs-media/tv",
    "/local/videos",
    "/archive/old-media"
  ]
}
```

Each directory is scanned recursively for supported files.

### Path Canonicalization

On load, the server canonicalizes all paths (converts to absolute paths):

- Relative paths resolved: `./videos` → `/home/user/ffnodes/videos`
- Symlinks resolved: `/data/media` → `/mnt/storage/media`
- Network paths preserved: `\\\\SERVER\\Share` (Windows) or `/mnt/nfs-share` (mounted)

### Network Paths

**NFS/SMB Mounts (Linux)**:

```json
{
  "watch_directories": [
    "/mnt/nfs-media",
    "/mnt/smb-share"
  ]
}
```

**Windows Network Shares**:

```json
{
  "watch_directories": [
    "Z:\\Media",
    "\\\\192.168.1.100\\Videos"
  ]
}
```

**Important**: Mount network shares on the host before starting the server. The server cannot mount shares itself.

### Performance Considerations

**Initial Scan**:

- Processes up to 10 files concurrently with FFprobe
- Large directories (10,000+ files) may take 10-30 minutes for initial scan
- Subsequent scans use smart re-probing (only checks modified files)

**File Watcher**:

- Uses `notify` crate (inotify on Linux, FSEvents on macOS, ReadDirectoryChangesW on Windows)
- Batch processing reduces overhead during bulk operations
- Event debouncing prevents duplicate processing

**Large Libraries**:

- Consider multiple smaller directories instead of one massive root
- Each directory can be on different physical storage
- Server maintains single database across all directories

## Resetting Configuration

### Generate New Configuration

Delete `config.json` and restart the server:

**Linux/macOS**:

```bash
rm config.json
ffnodes-server
```

**Docker**:

```bash
docker exec ffnodes-server rm /app/data/config.json
docker restart ffnodes-server
```

**Windows**:

```powershell
Remove-Item config.json
ffnodes-server
```

Server will generate a new configuration with:

- New `server_guid` (clients must reconfigure!)
- New `jwt_secret`
- Default values for all fields

### Backup Before Resetting

Always backup your configuration first:

```bash
cp config.json config.json.backup
```

### Reset Specific Fields

To reset specific fields while keeping others:

1. Open `config.json` in a text editor
2. Delete the fields you want to reset
3. Restart the server
4. Server will add missing fields with defaults

**Example**: Reset only `server_guid`:

```json
{
  "port": 8080,
  "watch_directories": [
    "/videos"
  ]
}
```

On next start, server adds `server_guid`, `jwt_secret`, `ffmpeg_template`, etc.

## Best Practices

### Security

- **Never commit `config.json` to version control** - Contains authentication secrets
- **Use environment variables for sensitive values** in containerized deployments
- **Restrict file permissions**: `chmod 600 config.json` (owner read/write only)
- **Use HTTPS reverse proxy** for public-facing servers (Nginx, Caddy)

### Performance

- **Increase `client_timeout_seconds`** for network storage or unstable connections
- **Adjust `notify_batch_interval_seconds`** based on file import patterns
- **Use SSD storage** for database (`app.db`) and configuration
- **Monitor disk I/O** - Large concurrent encoding can saturate disk

### Maintenance

- **Backup `config.json` regularly** - Losing `server_guid` disconnects all clients
- **Document custom templates** - Comment your FFmpeg parameters
- **Test template changes** with a small test file first
- **Monitor logs** (`RUST_LOG=info`) for errors and warnings

## Next Steps

- **Start Encoding**: Begin processing media files - [Getting Started Guide](Getting-Started)
- **Deploy with Docker**: Use containerized deployment - [Docker Deployment](Docker-Deployment)
- **Install Clients**: Set up worker nodes - [Client Installation](Client-Installation)
- **Server Setup**: Complete server installation - [Server Setup](Server-Setup)

---

**Need Help?**

- Report issues: [GitHub Issues](https://github.com/Drew-Chase/FFNodes/issues)
- Discussions: [GitHub Discussions](https://github.com/Drew-Chase/FFNodes/discussions)
- API Reference: [API Documentation](API)
