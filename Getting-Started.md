# Getting Started

This guide walks you through the complete workflow from installation to your first encoding job, providing a hands-on introduction to FFNodes.

## Prerequisites Checklist

Before you begin, ensure you have:

- ☐ **Server installed** and accessible
  - See [Server Setup](Server-Setup) or [Docker Deployment](Docker-Deployment)
- ☐ **FFmpeg installed** on server machine
  - Or using Docker (FFmpeg included)
- ☐ **Server GUID** saved
  - Extract from logs or `config.json`
- ☐ **Client installed** on worker machine(s)
  - See [Client Installation](Client-Installation)
- ☐ **Network connectivity** between client and server
  - Test with: `curl http://SERVER_IP:PORT/api/status`
- ☐ **Media files** ready to encode
  - Supported formats: mp4, mkv, avi, mov, webm, etc. (47+ formats)

## Step-by-Step Workflow

### Step 1: Starting the Server

#### Using Docker (Recommended)

```bash
# Pull latest image
docker pull ghcr.io/drew-chase/ffnodes/ffnodes-server:latest

# Run with basic configuration
docker run -d \
  --name ffnodes-server \
  -p 8080:8080 \
  -v $(pwd)/data:/app/data \
  -v $(pwd)/logs:/app/logs \
  ghcr.io/drew-chase/ffnodes/ffnodes-server:latest

# View logs
docker logs -f ffnodes-server
```

#### Using Native Installation

**Linux/macOS**:
```bash
ffnodes-server
```

**Windows PowerShell**:
```powershell
ffnodes-server
```

#### Verify Server is Running

1. **Check logs** for "Server ready" message
2. **Note the server GUID** displayed in logs:
   ```
   Server GUID: 550e8400-e29b-41d4-a716-446655440000
   ```
3. **Test API endpoint**:
   ```bash
   curl http://localhost:8080/api/status
   ```
   Should return:
   ```json
   {
     "total_media_files": 0,
     "pending_jobs": 0,
     "active_jobs": 0,
     "connected_clients": 0
   }
   ```

### Step 2: Connecting the Client

#### Launch Client Application

- **Windows**: Start Menu → FFNodes Client
- **Linux**: Run AppImage or desktop shortcut
- **macOS**: Applications → FFNodes Client

#### Configure Connection

1. **Enter Server URL**:
   - Local: `http://localhost:8080`
   - Network: `http://192.168.1.100:8080` (replace with server IP)
   - Remote: `https://yourdomain.com`

2. **Provide Server GUID**:
   - Paste the GUID from Step 1
   - Format: `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`

3. **Choose Authentication Method**:
   - **Display Name**: Simple name like "My Workstation" (recommended for beginners)
   - **OAuth**: Sign in with Google, GitHub, Microsoft, or Facebook

4. **Test Connection**:
   - Click "Test Connection"
   - Wait for success message
   - GPU detection results will be shown

5. **Save Configuration**:
   - Click "Save & Connect"
   - Client connects to server and enters ready state

#### Verify Client Connected

**In client dashboard**:
- Should show "Connected" status
- Server info displayed (version, uptime)
- GPU info displayed (if detected)

**On server** (check via API):
```bash
curl http://localhost:8080/api/clients
```

Should show your connected client:
```json
[
  {
    "id": "client-uuid",
    "display_name": "My Workstation",
    "computer_name": "DESKTOP-ABC123",
    "active_jobs": 0,
    "connected_at": "2025-01-28T10:30:00Z"
  }
]
```

### Step 3: Adding Media Files

#### Configure Watch Directories

Edit server `config.json` to specify directories to monitor:

**Native Installation**:
```bash
nano config.json  # or vim, or any text editor
```

**Docker**:
```bash
docker exec -it ffnodes-server vi /app/data/config.json
# Or edit ./data/config.json on host
```

Add watch directories:
```json
{
  "port": 8080,
  "watch_directories": [
    "/mnt/media/movies",
    "/mnt/media/tv"
  ]
}
```

Save and restart server:

**Docker**:
```bash
docker restart ffnodes-server
```

**Native**:
- Press `Ctrl+C` to stop server
- Run `ffnodes-server` again

#### Add Video Files

Copy or move video files to watched directories:

```bash
# Example: Copy test video
cp ~/Downloads/sample-video.mp4 /mnt/media/movies/
```

**Supported Formats**: mp4, mkv, avi, mov, webm, flv, ogv, and 40+ more

#### Watch Server Scan Files

Server will automatically:
1. Detect new files (file watcher, 30-second batch)
2. Extract metadata using FFprobe
3. Calculate encoding complexity
4. Create encoding jobs in database
5. Add jobs to priority queue

**Monitor scan progress**:
```bash
# Docker
docker logs -f ffnodes-server

# Native (view logs in terminal)
```

Look for log messages like:
```
[INFO] File watcher: 5 new files detected
[INFO] Scanning: /mnt/media/movies/sample-video.mp4
[INFO] Created job for: sample-video.mp4 (priority: 1500000)
```

#### Verify Jobs Created

Check system status:
```bash
curl http://localhost:8080/api/status
```

Should show pending jobs:
```json
{
  "total_media_files": 5,
  "pending_jobs": 5,
  "active_jobs": 0,
  "connected_clients": 1
}
```

### Step 4: Starting Encoding

Encoding starts automatically! Clients poll the server for jobs every 30 seconds.

#### What Happens Automatically

1. **Client Polls Server**:
   - `POST /api/jobs/request/{client_id}`
   - Every 30 seconds

2. **Server Assigns Job**:
   - Retrieves highest priority pending job
   - Assigns to requesting client
   - Returns job details

3. **Client Starts Encoding**:
   - Notifies server: `POST /api/jobs/{job_id}/start`
   - Parses FFmpeg template
   - Detects GPU and replaces `{HWACCEL_CODE}`
   - Spawns FFmpeg process

4. **Progress Reporting**:
   - Client parses FFmpeg output every 5 seconds
   - Sends progress: `POST /api/jobs/{job_id}/progress`
   - Server updates database and broadcasts via WebSocket

5. **Heartbeat**:
   - Client sends `POST /api/heartbeat/{client_id}` every 60 seconds
   - Keeps connection alive
   - Server monitors for timeouts

#### View Current Job (Client Dashboard)

The client dashboard shows:
- **Current Job**:
  - File name: `sample-video.mp4`
  - Progress: `45%` (with progress bar)
  - Frame: `1250 / 2500`
  - FPS: `45.2`
  - Speed: `1.5x` (encoding faster than realtime)
  - Time remaining: `2:30` (estimated)

- **Queue**: List of upcoming jobs assigned to this client

### Step 5: Monitoring Progress

#### Client Dashboard

Watch real-time progress in the client application:
- Frame count updates every 5 seconds
- FPS (frames per second) shows encoding performance
- Speed (e.g., "1.5x") indicates encoding speed relative to video playback speed
- Progress bar fills as encoding advances

#### Server API (Command Line)

**System Status**:
```bash
curl http://localhost:8080/api/status
```

Output:
```json
{
  "total_media_files": 5,
  "pending_jobs": 3,
  "active_jobs": 2,
  "connected_clients": 1
}
```

**Active Jobs**:
```bash
curl http://localhost:8080/api/jobs/active
```

Output:
```json
[
  {
    "id": "job-uuid-1",
    "media_file_path": "/videos/movie1.mp4",
    "status": "in_progress",
    "assigned_client": "client-uuid",
    "priority": 15000000,
    "started_at": "2025-01-28T10:35:00Z"
  },
  {
    "id": "job-uuid-2",
    "media_file_path": "/videos/movie2.mkv",
    "status": "in_progress",
    "assigned_client": "client-uuid",
    "priority": 12000000,
    "started_at": "2025-01-28T10:40:00Z"
  }
]
```

**Connected Clients**:
```bash
curl http://localhost:8080/api/clients
```

Output:
```json
[
  {
    "id": "client-uuid",
    "display_name": "My Workstation",
    "computer_name": "DESKTOP-ABC123",
    "active_jobs": 2,
    "connected_at": "2025-01-28T10:30:00Z"
  }
]
```

#### WebSocket Real-time Monitoring

For real-time progress updates, connect to WebSocket endpoint:

**Using `websocat`** (install from package manager):
```bash
websocat ws://localhost:8080/api/ws/progress
```

You'll receive JSON events:
```json
{"event": "job_assigned", "job_id": "uuid", "client_id": "uuid"}
{"event": "progress", "job_id": "uuid", "frame": 1250, "fps": 45.2, "speed": "1.5x"}
{"event": "completed", "job_id": "uuid", "output_size": 125829120}
```

**Using browser console**:
```javascript
const ws = new WebSocket('ws://localhost:8080/api/ws/progress');
ws.onmessage = (event) => console.log(JSON.parse(event.data));
```

## Common Workflows

### Adding More Clients

To speed up encoding, add more worker clients:

1. Install client on additional machines
2. Configure each with same server URL and GUID
3. Use unique display names (e.g., "Laptop", "Desktop", "Server")
4. All clients poll server independently
5. Server distributes jobs across all connected clients

**Benefits**:
- Linear scaling: 2 clients = 2x throughput
- Automatic load balancing
- Heterogeneous hardware: Mix NVIDIA, AMD, Intel GPUs

### Pausing/Resuming Encoding

**Pause Encoding**:
1. Close client application (or minimize to tray)
2. Jobs in progress are marked as stale after timeout
3. Server reassigns jobs to other clients

**Resume Encoding**:
1. Launch client application
2. Client reconnects to server
3. Automatically starts requesting new jobs

**Graceful Shutdown** (if you want to finish current job first):
- Wait for current job to complete
- Client dashboard shows "0 active jobs"
- Close application

### Prioritizing Specific Files

Job priority is calculated automatically, but you can influence it:

**Method 1: File Size** (larger files = higher priority)
- Large files get higher priority by default
- Priority formula: `file_size × encoding_complexity / (retry_count + 1)`

**Method 2: Manual Database Edit** (advanced)
```sql
-- Increase priority for specific file
UPDATE encoding_jobs
SET priority = 99999999
WHERE media_file_path LIKE '%important-video.mp4%';
```

**Method 3: Separate Watch Directories**
- High-priority directory: Scan first
- Low-priority directory: Scan later
- Add directories to `watch_directories` in preferred order

### Changing Encoding Settings

To change encoding quality, bitrate, or codec:

1. **Stop server** (to prevent new jobs)
2. **Edit `config.json`**:
   ```json
   {
     "ffmpeg_template": "-i {INPUT} -c:v h264{HWACCEL_CODE} -preset slow -crf 18 -c:a aac {OUTPUT}"
   }
   ```
3. **Restart server**
4. **New jobs use new template**
5. **Existing jobs** (in progress or pending) use old template

See [Configuration Guide](Configuration-Guide) for template examples.

## Understanding Job Priority

### Priority Formula

```
priority = file_size (bytes) × encoding_complexity / (retry_count + 1)
```

**Where**:
- `file_size` = File size in bytes
- `encoding_complexity` = `(width × height) × bitrate × duration`
- `retry_count` = Number of times job has failed

### Why Largest Files Encode First

1. **Largest files = highest priority**
   - Start long jobs early to maximize throughput
   - Small files fill gaps between large jobs
2. **Complex videos prioritized**
   - 4K video gets higher priority than 720p
   - High bitrate gets higher priority than low bitrate
3. **Failed jobs deprioritized**
   - Each retry divides priority by `(retry_count + 1)`
   - Prevents repeatedly retrying broken files

### Example Priority Calculation

**File 1**: Large 4K movie
- Size: 10 GB = 10,737,418,240 bytes
- Resolution: 3840×2160
- Bitrate: 20,000,000 bps
- Duration: 7200 seconds
- **Priority**: `10,737,418,240 × (3840×2160 × 20,000,000 × 7200) / 1`
- **Result**: Extremely high priority (encodes first)

**File 2**: Small SD clip
- Size: 100 MB = 104,857,600 bytes
- Resolution: 640×480
- Bitrate: 1,000,000 bps
- Duration: 60 seconds
- **Priority**: `104,857,600 × (640×480 × 1,000,000 × 60) / 1`
- **Result**: Low priority (encodes last)

### Retry Behavior

When a job fails:
1. `retry_count` incremented
2. Priority recalculated (lower)
3. Job requeued as `pending`
4. Other jobs encode first
5. Failed job retried later

After 3 failures (configurable):
- Job marked as `canceled`
- Check error message in database or logs

## Output Files

### Output Location

Output files are saved in the **same directory** as the input file with the configured container extension.

**Example**:
- Input: `/videos/input.mkv`
- Output: `/videos/input.mp4` (if `output_container = "mp4"`)

**Important**: Output filename matches input filename, only extension changes.

### Output Naming Convention

```
{input_basename}.{output_container}
```

**Examples**:
- `movie.mkv` → `movie.mp4`
- `episode-01.avi` → `episode-01.mp4`
- `concert.webm` → `concert.mp4`

### Name Conflicts

If output file already exists:
- **Current behavior**: Overwrites existing file
- **Future enhancement**: Configurable suffix (e.g., `movie-encoded.mp4`)

To avoid conflicts:
- Use different `output_container` than input format
- Or move encoded files to separate directory

### Verifying Completed Jobs

**Check via API**:
```bash
curl http://localhost:8080/api/status
```

If `pending_jobs` and `active_jobs` are both `0`, all jobs are complete.

**Check filesystem**:
```bash
ls -lh /videos/*.mp4  # List output files
```

**Verify encoding worked**:
```bash
ffprobe /videos/output.mp4  # Check metadata
ffplay /videos/output.mp4   # Play video (if ffplay installed)
```

## Next Steps

### Customize Encoding

Adjust encoding quality, bitrate, resolution, and codec:
- See [Configuration Guide](Configuration-Guide) for FFmpeg template examples
- Test templates with small files first
- Monitor output quality and file size

### Set Up OAuth Authentication

Use social login for professional setups:
- See [OAuth Setup](OAUTH_SETUP) for Google, GitHub, Microsoft, Facebook configuration
- Provides persistent identity across devices
- Tracks which team members encode what files

### Monitor with WebSocket

Integrate real-time progress into custom dashboards:
- Connect to `ws://SERVER:PORT/api/ws/progress`
- Receive JSON events for all job state changes
- Build custom monitoring tools or integrations

### Build from Source

Customize server or client with modifications:
- See [Building from Source](Building-from-Source) for compilation instructions
- Modify encoding logic, add features, fix bugs
- Contribute improvements back to the project

### Scale Your Setup

Expand your distributed encoding infrastructure:
- Add more worker clients for higher throughput
- Use network storage (NFS, SMB) for centralized media
- Deploy server with Docker Swarm or Kubernetes
- See [Docker Deployment](Docker-Deployment) for advanced examples

## Troubleshooting First Run Issues

### No Jobs Created After Adding Files

**Check**:
1. Files in watched directory? `ls -la /mnt/media/movies/`
2. Supported format? (mp4, mkv, avi, mov, webm, etc.)
3. Server detected files? Check logs for "File watcher" messages
4. FFprobe working? Test: `ffprobe /path/to/video.mp4`

**Solution**: Restart server to force re-scan

### Client Not Receiving Jobs

**Check**:
1. Client shows "Connected" status in dashboard?
2. Pending jobs exist? `curl http://SERVER:8080/api/status`
3. Client heartbeat working? Check server logs for heartbeat messages
4. Firewall blocking requests? Test: `curl http://SERVER:8080/api/jobs/request/test`

**Solution**: Restart client and verify connection

### Encoding Very Slow

**Check**:
1. GPU detected? Client dashboard → Settings → GPU Information
2. Hardware acceleration working? Look for `_nvenc`, `_amf`, `_qsv` in FFmpeg command (client logs)
3. Correct drivers installed? Update GPU drivers
4. Disk I/O bottleneck? Check disk usage with `iostat` or Task Manager

**Solution**: Enable hardware acceleration or add more workers

### Output Files Missing

**Check**:
1. Job completed? `curl http://SERVER:8080/api/status` (check `pending_jobs` and `active_jobs`)
2. Output directory writable? Check permissions
3. Disk space available? `df -h`
4. Check logs for errors: Look for "Failed to write output" messages

**Solution**: Fix permissions or free up disk space

---

**Need Help?**
- Report issues: [GitHub Issues](https://github.com/Drew-Chase/FFNodes/issues)
- Discussions: [GitHub Discussions](https://github.com/Drew-Chase/FFNodes/discussions)
- API Reference: [API Documentation](API)
