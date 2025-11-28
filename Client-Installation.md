# Client Installation

The FFNodes client is a desktop application that connects to your FFNodes server and processes encoding jobs using your computer's GPU hardware acceleration. This guide covers installation and initial setup for end users.

## Prerequisites

Before installing the FFNodes client, ensure you have:

- **Operating System**: Windows 10/11, Linux (any distribution with GUI), or macOS 10.15+
- **Network**: Ability to reach your FFNodes server via HTTP/HTTPS
- **Server GUID**: The unique identifier from your FFNodes server (see [Server Setup](Server-Setup))
- **GPU (Optional but Recommended)**: For hardware-accelerated encoding
  - NVIDIA GPU with NVENC support
  - AMD GPU with AMF support
  - Intel CPU/GPU with Quick Sync support
  - Apple Silicon with VideoToolbox support
- **FFmpeg**: **NOT required** - The client uses the server's encoding template

> **Note**: Unlike the server, the client does NOT need FFmpeg installed. The server provides the encoding template, and the client executes it using parameters optimized for your hardware.

## Installation Methods

### Windows Installation

#### Option 1: winget (Recommended)

The easiest way to install on Windows 10/11:

```powershell
winget install FFNodes.FFNodesClient
```

#### Option 2: MSI Installer

1. Download the latest MSI installer from [GitHub Releases](https://github.com/Drew-Chase/FFNodes/releases)
2. Look for: `ffnodes-client-windows-*.msi`
3. Double-click the MSI file to launch the installer
4. Follow the installation wizard
5. The client will be added to your Start Menu

#### Option 3: Portable Executable (No Installation)

1. Download the portable ZIP from [GitHub Releases](https://github.com/Drew-Chase/FFNodes/releases)
2. Extract to your preferred location (e.g., `C:\Tools\FFNodes`)
3. Run `ffnodes_client.exe` directly

### Linux Installation

#### AppImage (Recommended for Linux)

AppImage provides a self-contained, portable application:

1. Download the latest AppImage from [GitHub Releases](https://github.com/Drew-Chase/FFNodes/releases)
2. Look for: `ffnodes-client-linux-*.AppImage`
3. Make it executable:
   ```bash
   chmod +x ffnodes-client-*.AppImage
   ```
4. Run directly:
   ```bash
   ./ffnodes-client-*.AppImage
   ```

**Optional**: Integrate with desktop environment:
```bash
# Move to applications directory
sudo mv ffnodes-client-*.AppImage /opt/ffnodes-client.AppImage

# Create desktop entry
cat > ~/.local/share/applications/ffnodes-client.desktop <<EOF
[Desktop Entry]
Type=Application
Name=FFNodes Client
Exec=/opt/ffnodes-client.AppImage
Icon=ffnodes
Categories=AudioVideo;Video;
Terminal=false
EOF
```

### macOS Installation

#### Option 1: Homebrew (Recommended)

```bash
brew install drew-chase/tap/ffnodes-client
```

#### Option 2: DMG Installer

1. Download the latest DMG from [GitHub Releases](https://github.com/Drew-Chase/FFNodes/releases)
2. Look for: `ffnodes-client-macos-*.dmg`
3. Open the DMG file
4. Drag the FFNodes Client app to your Applications folder
5. Launch from Applications or Spotlight

**First Launch Security**:

macOS may block the app on first launch. To allow it:
1. Open System Settings → Privacy & Security
2. Scroll to "Security" section
3. Click "Open Anyway" next to the FFNodes Client message
4. Alternatively, right-click the app → Open → confirm

## First Launch

### Welcome Screen

On first launch, you'll see the FFNodes Client welcome screen with two authentication options:

1. **OAuth Login** - Authenticate with Google, GitHub, Microsoft, or Facebook
2. **Display Name** - Skip OAuth and enter a simple display name

### OAuth vs Display Name

| Authentication Method | Pros | Cons | Best For |
|-----------------------|------|------|----------|
| **OAuth** | Persistent identity across devices, profile pictures, email tracking | Requires internet for first login, more complex setup | Multi-user environments, professional setups |
| **Display Name** | Simple, no external accounts, works offline | No persistence across reinstalls, basic identification | Home users, testing, offline environments |

**For most users**: Start with "Display Name" for simplicity.

**For teams**: Use OAuth to track which team members are encoding what.

See [OAuth Setup Guide](OAUTH_SETUP) for detailed OAuth configuration.

## Initial Configuration

### Step 1: Enter Server URL

1. Enter your FFNodes server URL
   - **Local**: `http://localhost:8080` (if server on same machine)
   - **Network**: `http://192.168.1.100:8080` (replace with server IP)
   - **Remote**: `https://your-domain.com` (if publicly accessible)

2. Verify the port matches your server configuration

### Step 2: Provide Server GUID

1. Enter the server GUID you saved during server setup
2. Format: `550e8400-e29b-41d4-a716-446655440000` (example)

**Don't have your GUID?**

- **Native Install**: Check `config.json` in server directory
- **Docker**: Run `docker logs ffnodes-server | grep "Server GUID"`
- **Linux systemd**: Run `sudo journalctl -u ffnodes-server | grep "Server GUID"`

### Step 3: Test Connection

1. Click "Test Connection" button
2. Client will attempt handshake with server
3. Success indicators:
   - ✓ "Connection successful"
   - Server info displayed (version, uptime, etc.)
   - GPU detection results shown

### Step 4: GPU Detection

The client automatically detects your GPU hardware:

**Successful Detection**:
```
GPU Detected: NVIDIA GeForce RTX 3080
Encoder: h264_nvenc, hevc_nvenc
Status: Hardware acceleration enabled
```

**Software Fallback**:
```
GPU: Software Encoder
Encoder: libx264, libx265
Status: Software encoding (slower)
```

See "GPU Hardware Acceleration" section below for details.

### Step 5: Save Configuration

1. Click "Save & Connect"
2. Client stores configuration and connects to server
3. You'll be redirected to the main dashboard

## Client Interface Overview

### Dashboard

The main dashboard displays:

- **Current Job**: Video file currently being encoded
  - File name and size
  - Progress bar (percentage complete)
  - Frame count, FPS, encoding speed
  - Estimated time remaining
- **Queue**: List of upcoming jobs assigned to this client
- **Statistics**: Total jobs completed, total data processed, average FPS

### Sidebar Navigation

- **Home**: Main dashboard with current job and statistics
- **Queue**: Detailed view of pending jobs
- **History**: Completed and failed jobs with logs
- **Settings**: Configuration, server connection, GPU info
- **About**: Version information and links

### System Tray Integration

The client minimizes to system tray for background operation:

- **Click icon**: Restore window
- **Right-click menu**:
  - "Open Dashboard"
  - "Pause Encoding" / "Resume Encoding"
  - "Settings"
  - "Quit"

### Settings Page

Access via sidebar → Settings:

- **Server Connection**: Change server URL or GUID
- **GPU Information**: View detected hardware and capabilities
- **Encoding Settings**: Number of concurrent jobs (default: based on GPU)
- **Appearance**: Theme selection (light/dark/auto)
- **Advanced**: Log level, update checks, startup behavior

## GPU Hardware Acceleration

### Automatic Detection

The client automatically detects and configures hardware acceleration on launch.

**Supported GPUs**:

| Vendor | Technology | Encoders | Performance |
|--------|-----------|----------|-------------|
| **NVIDIA** | NVENC | `h264_nvenc`, `hevc_nvenc` | Fastest (5-10x realtime) |
| **AMD** | AMF | `h264_amf`, `hevc_amf` | Very Fast (4-8x realtime) |
| **Intel** | Quick Sync | `h264_qsv`, `hevc_qsv` | Fast (3-6x realtime) |
| **Apple** | VideoToolbox | `h264_videotoolbox`, `hevc_videotoolbox` | Fast (3-6x realtime) |

**Software Fallback**: If no GPU detected, uses `libx264`/`libx265` (slower, 0.5-2x realtime)

### How GPU Detection Works

**Windows**:
- Uses WMI (Windows Management Instrumentation) to query video controllers
- Checks GPU vendor: NVIDIA, AMD, Intel
- Automatically selects appropriate encoder

**macOS**:
- Detects Apple Silicon (M1/M2/M3) → VideoToolbox
- Detects Intel CPU → Quick Sync (if supported)

**Linux**:
- Checks `/dev/dri` for Direct Rendering Infrastructure devices
- VAAPI for Intel/AMD GPUs
- NVENC for NVIDIA (via nvidia-smi)
- Falls back to software if no GPU detected

### Viewing GPU Information

To view detailed GPU info:
1. Open Settings → GPU Information
2. View detected hardware:
   - GPU vendor and model name
   - H.264 encoder name
   - H.265/HEVC encoder name
   - Detection method used

### Hardware Acceleration Not Working?

See "Troubleshooting" section below.

## Real-World Usage Scenarios

### Home Workstation

Use your desktop PC overnight to process encoding jobs:

1. Install client on primary workstation
2. Configure to connect to home server
3. Enable "Start on login" in settings
4. Let it run in background (system tray)
5. GPU encodes videos while you sleep

### Laptop on the Go

Contribute processing power when connected to home network:

1. Install client on laptop
2. Configure same server as desktop
3. Disable "Start on login" (only encode when needed)
4. Manually start encoding when plugged in and idle
5. Pause when unplugging or needing full performance

### Multi-GPU Workstation

Maximize encoding throughput with multiple GPUs:

1. Install client once
2. Increase concurrent jobs in settings (e.g., 4-6 concurrent)
3. Client will spawn multiple FFmpeg processes
4. Each process can use separate GPU or share GPU resources
5. Monitor GPU utilization to optimize concurrent job count

## Troubleshooting

### Connection Refused

**Symptom**: "Connection refused" or "Failed to connect to server"

**Solutions**:
1. **Verify server is running**:
   - Native: Check if process is running
   - Docker: `docker ps | grep ffnodes-server`
   - systemd: `sudo systemctl status ffnodes-server`

2. **Check server URL**:
   - Correct IP address?
   - Correct port? (default: 7456 or 8080)
   - HTTP vs HTTPS?

3. **Firewall issues**:
   - Server firewall allows inbound connections on port
   - Client firewall allows outbound connections
   - Network firewall (router) allows traffic between client and server

4. **Test with curl**:
   ```bash
   curl http://192.168.1.100:8080/api/status
   ```
   Should return JSON with server status

### Invalid GUID

**Symptom**: "Invalid server GUID" or "Authentication failed"

**Solutions**:
1. **Verify GUID is correct**:
   - Must match server's `config.json` exactly
   - Format: `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` (UUID)
   - No spaces, quotes, or extra characters

2. **Extract GUID from server**:
   - See "Step 2: Provide Server GUID" section above

3. **Server regenerated GUID**:
   - If you deleted `config.json`, server generates new GUID
   - Get new GUID and update client configuration

### GPU Not Detected

**Symptom**: "Software Encoder" shown instead of GPU

**Solutions**:

**Windows**:
1. **Verify GPU is installed and working**:
   - Open Device Manager → Display Adapters
   - Should see NVIDIA/AMD/Intel GPU listed
2. **Update GPU drivers**:
   - NVIDIA: Download from [nvidia.com/drivers](https://www.nvidia.com/drivers)
   - AMD: Download from [amd.com/support](https://www.amd.com/support)
   - Intel: Windows Update or [intel.com/support](https://www.intel.com/support)
3. **Restart client** after driver update

**Linux**:
1. **Install GPU drivers**:
   - NVIDIA: Install proprietary drivers via package manager
   - AMD: Usually included in kernel (AMDGPU driver)
   - Intel: Usually included in kernel (i915 driver)
2. **Verify `/dev/dri` exists**:
   ```bash
   ls -la /dev/dri
   ```
3. **Check permissions**:
   ```bash
   sudo usermod -a -G video $USER  # Add user to video group
   ```
4. **Logout and login** to apply group changes

**macOS**:
1. **Apple Silicon**: VideoToolbox always available (no drivers needed)
2. **Intel Mac**: Update to latest macOS for best Quick Sync support

### OAuth Login Fails

**Symptom**: "OAuth authentication failed" or redirect doesn't work

**Solutions**:

See detailed troubleshooting in [OAuth Setup Guide](OAUTH_SETUP).

Quick fixes:
1. **Check browser opens**: Client should open browser automatically
2. **Allow popup**: Some browsers block popup windows
3. **Redirect URL mismatch**: Must match OAuth app configuration
4. **Try different OAuth provider**: Google, GitHub, Microsoft, Facebook

### Client Shows "Unhealthy" or Crashes

**Symptom**: Client crashes, freezes, or becomes unresponsive

**Solutions**:

1. **Check logs**:
   - Windows: `%APPDATA%\gh.drew-chase.ffnodes\logs\`
   - Linux: `~/.local/share/gh.drew-chase.ffnodes/logs/`
   - macOS: `~/Library/Application Support/gh.drew-chase.ffnodes/logs/`

2. **Reduce concurrent jobs**:
   - Open Settings → Encoding Settings
   - Decrease "Max concurrent jobs" (try 1 or 2)
   - GPU may be overloaded

3. **Check disk space**:
   - Encoding requires temporary space for output files
   - Ensure sufficient free space on output drive

4. **Update client**:
   - Download latest version from GitHub Releases
   - Newer versions may fix stability issues

### Port 1420 Already in Use (Development)

**Symptom**: "Port 1420 already in use" when running client

**Solution**:

This only affects developers running the client from source (not end users).

If you see this error with installed client, it's a bug. Report it on GitHub Issues.

## Auto-Start Configuration

### Windows

1. Press `Win + R`, type `shell:startup`, press Enter
2. Create shortcut to FFNodes Client in Startup folder
3. Client will launch on login

### Linux

**GNOME/Ubuntu**:
1. Open "Startup Applications"
2. Click "Add"
3. Name: "FFNodes Client"
4. Command: `/path/to/ffnodes-client.AppImage`
5. Enable

**KDE Plasma**:
1. System Settings → Autostart
2. Add Script → Select AppImage

### macOS

1. System Settings → General → Login Items
2. Click "+" button
3. Navigate to Applications → FFNodes Client
4. Add to list

## Updating the Client

### Windows (winget)

```powershell
winget upgrade FFNodes.FFNodesClient
```

### macOS (Homebrew)

```bash
brew upgrade ffnodes-client
```

### Manual Update (All Platforms)

1. Download latest version from [GitHub Releases](https://github.com/Drew-Chase/FFNodes/releases)
2. Install/extract as you did originally
3. Client configuration persists (no need to reconfigure)

## Uninstalling the Client

### Windows

**If installed via winget**:
```powershell
winget uninstall FFNodes.FFNodesClient
```

**If installed via MSI**:
1. Settings → Apps → Installed Apps
2. Find "FFNodes Client"
3. Click "Uninstall"

### Linux

```bash
# Remove AppImage
rm /opt/ffnodes-client.AppImage

# Remove desktop entry
rm ~/.local/share/applications/ffnodes-client.desktop

# Remove configuration (optional)
rm -rf ~/.local/share/gh.drew-chase.ffnodes
```

### macOS

1. Drag FFNodes Client from Applications to Trash
2. Remove configuration (optional):
   ```bash
   rm -rf ~/Library/Application\ Support/gh.drew-chase.ffnodes
   ```

## Next Steps

- **Start Encoding**: Begin processing jobs from your server - [Getting Started Guide](Getting-Started)
- **OAuth Setup**: Configure social login providers - [OAuth Setup](OAUTH_SETUP)
- **Server Configuration**: Customize encoding templates and settings - [Configuration Guide](Configuration-Guide)
- **Build from Source**: Compile client with custom modifications - [Building from Source](Building-from-Source)

---

**Need Help?**
- Report issues: [GitHub Issues](https://github.com/Drew-Chase/FFNodes/issues)
- Discussions: [GitHub Discussions](https://github.com/Drew-Chase/FFNodes/discussions)
- API Reference: [API Documentation](API)
