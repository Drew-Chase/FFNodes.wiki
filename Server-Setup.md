# Server Setup

The FFNodes server is the central coordinator that manages encoding jobs, monitors client connections, and watches for new media files. This guide covers all installation methods across different platforms.

## Prerequisites

Before installing the FFNodes server, ensure you have:

- **FFmpeg and FFprobe**: Must be installed and accessible from the command line
  - Download from [ffmpeg.org](https://ffmpeg.org/download.html)
  - Or install via package manager (apt, brew, chocolatey, etc.)
  - **Note**: Docker installations include FFmpeg automatically
- **Operating System**: Windows 10/11, Linux (any distribution), or macOS 10.15+
- **Network**: Open port for REST API (default: 7456 or configured port)
- **Storage**: Sufficient space for SQLite database and logs

## Installation Methods

### Docker (Recommended)

Docker is the **recommended** installation method for production deployments. It provides:
- FFmpeg pre-installed (no manual setup required)
- Isolated environment with consistent behavior
- Easy updates and rollback
- Multi-architecture support (x86_64 and ARM64)

**Quick Start**:
```bash
docker run -d --name ffnodes-server \
  -p 8080:8080 \
  -v $(pwd)/data:/app/data \
  -v $(pwd)/logs:/app/logs \
  ghcr.io/drew-chase/ffnodes/ffnodes-server:latest
```

For complete Docker setup instructions including environment variables, volume management, and production configurations, see the **[Docker Deployment Guide](Docker-Deployment)**.

### Linux Native Installation

Linux native installation is ideal for direct system integration and offers several convenient installation methods.

#### Option 1: Installation Script (Recommended for Linux)

The quickest way to install on Linux:

```bash
curl -fsSL https://raw.githubusercontent.com/Drew-Chase/FFNodes/main/install.sh | bash
```

This script will:
- Detect your system architecture (x86_64 or ARM64)
- Download the appropriate binary from GitHub releases
- Install to `/usr/local/bin/ffnodes-server`
- Set appropriate permissions
- Optionally create systemd service

#### Option 2: AppImage (Portable)

AppImage provides a portable, self-contained executable:

1. Download the latest AppImage from [GitHub Releases](https://github.com/Drew-Chase/FFNodes/releases)
2. Make it executable:
   ```bash
   chmod +x ffnodes-server-*.AppImage
   ```
3. Run directly:
   ```bash
   ./ffnodes-server-*.AppImage
   ```

#### Option 3: Manual Binary Installation

1. Download the Linux binary from [GitHub Releases](https://github.com/Drew-Chase/FFNodes/releases)
2. Extract the archive:
   ```bash
   tar -xzf ffnodes-server-linux-*.tar.gz
   ```
3. Move to system directory:
   ```bash
   sudo mv ffnodes-server /usr/local/bin/
   sudo chmod +x /usr/local/bin/ffnodes-server
   ```
4. Verify installation:
   ```bash
   ffnodes-server --version
   ```

#### Systemd Service Setup (Linux)

For production Linux deployments, configure FFNodes as a systemd service to enable auto-start on boot and centralized logging.

**1. Create systemd service file**:

```bash
sudo nano /etc/systemd/system/ffnodes-server.service
```

**2. Add service configuration**:

```ini
[Unit]
Description=FFNodes Distributed Video Encoding Server
Documentation=https://github.com/Drew-Chase/FFNodes
After=network.target

[Service]
Type=simple
User=ffnodes
Group=ffnodes
WorkingDirectory=/var/lib/ffnodes
ExecStart=/usr/local/bin/ffnodes-server
Restart=on-failure
RestartSec=10s

# Environment variables (optional)
Environment="RUST_LOG=info"
Environment="FFNODE_PORT=8080"
Environment="FFNODE_WATCH_DIRECTORIES=['/mnt/videos','/mnt/media']"

# Security hardening
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/ffnodes /var/log/ffnodes

# Resource limits
LimitNOFILE=65536
LimitNPROC=4096

[Install]
WantedBy=multi-user.target
```

**3. Create dedicated user and directories**:

```bash
# Create ffnodes user (no login shell)
sudo useradd --system --no-create-home --shell /bin/false ffnodes

# Create working directory
sudo mkdir -p /var/lib/ffnodes
sudo mkdir -p /var/log/ffnodes

# Set ownership
sudo chown -R ffnodes:ffnodes /var/lib/ffnodes
sudo chown -R ffnodes:ffnodes /var/log/ffnodes
```

**4. Enable and start service**:

```bash
# Reload systemd to recognize new service
sudo systemctl daemon-reload

# Enable auto-start on boot
sudo systemctl enable ffnodes-server

# Start the service
sudo systemctl start ffnodes-server

# Check status
sudo systemctl status ffnodes-server
```

**5. View logs with journalctl**:

```bash
# Follow logs in real-time
sudo journalctl -u ffnodes-server -f

# View last 100 lines
sudo journalctl -u ffnodes-server -n 100

# Filter by time
sudo journalctl -u ffnodes-server --since "1 hour ago"

# Extract server GUID from logs
sudo journalctl -u ffnodes-server | grep "Server GUID"
```

**6. Service management commands**:

```bash
# Start service
sudo systemctl start ffnodes-server

# Stop service
sudo systemctl stop ffnodes-server

# Restart service
sudo systemctl restart ffnodes-server

# View status
sudo systemctl status ffnodes-server

# Disable auto-start
sudo systemctl disable ffnodes-server

# Re-enable auto-start
sudo systemctl enable ffnodes-server
```

### Windows Installation

#### Option 1: winget (Recommended for Windows)

Install via Windows Package Manager:

```powershell
winget install FFNodes.FFNodesServer
```

#### Option 2: MSI Installer

1. Download the MSI installer from [GitHub Releases](https://github.com/Drew-Chase/FFNodes/releases)
2. Double-click the MSI file
3. Follow the installation wizard
4. Server will be added to PATH automatically

#### Option 3: Manual Binary Installation

1. Download the Windows binary (`.zip`) from [GitHub Releases](https://github.com/Drew-Chase/FFNodes/releases)
2. Extract the archive to your preferred location (e.g., `C:\Program Files\FFNodes`)
3. Add the directory to your PATH environment variable
4. Open PowerShell and verify:
   ```powershell
   ffnodes-server --version
   ```

#### Running as Windows Service

To run FFNodes as a Windows service, use `NSSM` (Non-Sucking Service Manager):

1. Download NSSM from [nssm.cc](https://nssm.cc/)
2. Extract and open Command Prompt as Administrator
3. Install service:
   ```cmd
   nssm install FFNodesServer "C:\Program Files\FFNodes\ffnodes-server.exe"
   nssm set FFNodesServer AppDirectory "C:\ProgramData\FFNodes"
   nssm set FFNodesServer DisplayName "FFNodes Server"
   nssm set FFNodesServer Description "Distributed video encoding server"
   nssm set FFNodesServer Start SERVICE_AUTO_START
   nssm start FFNodesServer
   ```

### macOS Installation

#### Option 1: Homebrew (Recommended for macOS)

Install via Homebrew:

```bash
brew install drew-chase/tap/ffnodes-server
```

#### Option 2: Manual Binary Installation

1. Download the macOS binary from [GitHub Releases](https://github.com/Drew-Chase/FFNodes/releases)
2. Extract the archive:
   ```bash
   tar -xzf ffnodes-server-macos-*.tar.gz
   ```
3. Move to system directory:
   ```bash
   sudo mv ffnodes-server /usr/local/bin/
   sudo chmod +x /usr/local/bin/ffnodes-server
   ```
4. Allow execution (if macOS blocks it):
   ```bash
   xattr -dr com.apple.quarantine /usr/local/bin/ffnodes-server
   ```

### Building from Source (Cargo)

For developers or custom builds:

```bash
cargo install ffnodes-server --git https://github.com/Drew-Chase/FFNodes.git
```

Or clone and build manually:

```bash
git clone https://github.com/Drew-Chase/FFNodes.git
cd FFNodes
cargo build --release --bin ffnodes-server
```

See [Building from Source](Building-from-Source) for detailed instructions.

## First Run

### Starting the Server

**Linux/macOS**:
```bash
ffnodes-server
```

**Windows**:
```powershell
ffnodes-server
```

**Docker**:
```bash
docker start ffnodes-server
```

**Linux systemd**:
```bash
sudo systemctl start ffnodes-server
```

### What Happens on First Launch

On first run, the server will:

1. **Generate Configuration File**:
   - Creates `config.json` in the working directory
   - Generates a unique server GUID (required for client authentication)
   - Sets default values for all configuration options

2. **Initialize Database**:
   - Creates `app.db` SQLite database
   - Enables WAL (Write-Ahead Logging) mode for concurrent access
   - Creates tables: `media_files`, `encoding_jobs`, `clients`, `encoding_progress`

3. **Display Server GUID**:
   - Logs the server GUID to console
   - **Important**: Save this GUID - clients need it to connect

4. **Start HTTP Server**:
   - Binds to configured port (default: 7456)
   - Logs: `Starting production server at http://127.0.0.1:7456...`

### Finding Your Server GUID

The server GUID is displayed in logs on startup. You can also find it in:

**Native Installation**:
- Look for `config.json` in the same directory as the executable
- Open `config.json` and find the `server_guid` field

**Docker**:
```bash
docker logs ffnodes-server | grep "Server GUID"
```

**Linux systemd**:
```bash
sudo journalctl -u ffnodes-server | grep "Server GUID"
```

## Configuration File Location

The server looks for `config.json` in different locations depending on how it's run:

| Installation Method | Config Location |
|---------------------|----------------|
| **Debug build** | `target/dev-env/server/config.json` |
| **Production binary** | `./config.json` (same directory as executable) |
| **Docker** | `/app/data/config.json` (mounted volume) |
| **Linux systemd** | `/var/lib/ffnodes/config.json` (WorkingDirectory) |
| **Windows service** | Custom working directory (specified in service config) |

See [Configuration Guide](Configuration-Guide) for complete configuration reference.

## Real-World Use Cases

### Home Media Server

Perfect for standardizing and converting your entire video library across multiple computers:

**Setup**:
1. Install server on a central machine (NAS, home server, or always-on PC)
2. Configure watch directories pointing to your media folders:
   ```json
   "watch_directories": [
     "/mnt/media/movies",
     "/mnt/media/tv",
     "/mnt/media/home-videos"
   ]
   ```
3. Install clients on workstations, laptops, or other devices
4. Server automatically detects new files and creates encoding jobs
5. Clients process videos using available hardware acceleration

**Benefits**: Distribute encoding workload, standardize format (e.g., all to H.264 MP4), reduce storage space

### Security Footage Encoding Server

Continuously encode surveillance video to reduce storage requirements:

**Setup**:
1. Install server on DVR/NVR machine or dedicated encoding server
2. Configure watch directory pointing to camera storage:
   ```json
   "watch_directories": ["/var/cctv/raw-footage"]
   ```
3. Set FFmpeg template for low-bitrate high-compression encoding:
   ```json
   "ffmpeg_template": "-i {INPUT} -c:v h264{HWACCEL_CODE} -crf 28 -preset slow -c:a copy {OUTPUT}"
   ```
4. Install clients on available machines for distributed processing

**Benefits**: Reduce storage by 60-80%, process footage faster than real-time, maintain quality for forensic review

### Content Creation Workflow

Batch process video projects across editing workstations:

**Setup**:
1. Install server on a shared project directory server
2. Configure watch directory for export folder:
   ```json
   "watch_directories": ["/projects/video-exports"]
   ```
3. Set high-quality encoding template:
   ```json
   "ffmpeg_template": "-i {INPUT} -c:v h264{HWACCEL_CODE} -preset slow -crf 18 -c:a aac -b:a 320k {OUTPUT}"
   ```
4. Editors export raw/intermediate files to watched folder
5. Clients automatically encode to delivery format

**Benefits**: Automate delivery encoding, leverage workstation GPUs overnight, consistent output quality

## Troubleshooting

### FFmpeg Not Found

**Symptom**: Server fails to start with "FFmpeg not found" error

**Solution**:
1. Install FFmpeg:
   - **Linux**: `sudo apt install ffmpeg` (Ubuntu/Debian) or `sudo yum install ffmpeg` (RHEL/CentOS)
   - **macOS**: `brew install ffmpeg`
   - **Windows**: Download from [ffmpeg.org](https://ffmpeg.org/download.html) and add to PATH
2. Verify installation: `ffmpeg -version`
3. If FFmpeg is installed but not in PATH, specify full path in `config.json`:
   ```json
   {
     "ffmpeg": "/usr/local/bin/ffmpeg",
     "ffprobe": "/usr/local/bin/ffprobe"
   }
   ```

### Port Already in Use

**Symptom**: Server fails to start with "Address already in use" error

**Solution**:
1. Check what's using the port:
   - **Linux/macOS**: `sudo lsof -i :7456` or `sudo netstat -tulpn | grep 7456`
   - **Windows**: `netstat -ano | findstr :7456`
2. Either stop the conflicting process or change FFNodes port:
   - Edit `config.json`: `"port": 8080` (or any free port)
   - Or set environment variable: `FFNODE_PORT=8080 ffnodes-server`

### Permission Errors

**Symptom**: "Permission denied" when accessing files or directories

**Solution**:
1. **Linux/macOS**: Ensure the user running FFNodes has read access to watch directories:
   ```bash
   sudo chmod -R 755 /path/to/videos
   ```
2. **Linux systemd**: If using systemd service, ensure the `ffnodes` user has appropriate permissions:
   ```bash
   sudo chown -R ffnodes:ffnodes /var/lib/ffnodes
   ```
3. **Docker**: Ensure volume mounts have correct permissions:
   ```bash
   sudo chown -R 1000:1000 ./data ./logs
   ```

### Database Initialization Errors

**Symptom**: Server fails with SQLite errors on startup

**Solution**:
1. Check disk space: `df -h`
2. Verify write permissions in working directory
3. Delete corrupt database and restart (loses job history):
   ```bash
   rm app.db app.db-shm app.db-wal
   ffnodes-server
   ```

### Systemd Service Won't Start

**Symptom**: `sudo systemctl start ffnodes-server` fails

**Solution**:
1. Check service status for error details:
   ```bash
   sudo systemctl status ffnodes-server
   ```
2. View full logs:
   ```bash
   sudo journalctl -u ffnodes-server -n 50
   ```
3. Common issues:
   - Binary not found: Verify `ExecStart` path is correct
   - Permission issues: Ensure `ffnodes` user exists and has permissions
   - Missing dependencies: Install FFmpeg system-wide

### Server GUID Not Found

**Symptom**: Can't locate server GUID after installation

**Solution**:
1. Check `config.json` in working directory
2. Restart server and look for log line: `Server GUID: <uuid>`
3. If `config.json` is missing, server will generate a new one on next start

## Next Steps

- **Configure Watch Directories**: Edit `config.json` to monitor your media folders - [Configuration Guide](Configuration-Guide)
- **Install Clients**: Set up worker clients on your devices - [Client Installation](Client-Installation)
- **Customize Encoding**: Adjust FFmpeg template for your needs - [Configuration Guide](Configuration-Guide)
- **Start Encoding**: Follow the complete workflow - [Getting Started Guide](Getting-Started)

---

**Need Help?**
- Report issues: [GitHub Issues](https://github.com/Drew-Chase/FFNodes/issues)
- Discussions: [GitHub Discussions](https://github.com/Drew-Chase/FFNodes/discussions)
- API Reference: [API Documentation](API)
