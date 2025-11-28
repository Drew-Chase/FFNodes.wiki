# Welcome to FFNodes

FFNodes is a Rust-based distributed video encoding system that leverages the power of FFmpeg to process multiple video and audio files across multiple devices simultaneously. Whether you're managing a massive video library, encoding security footage, or processing content creation projects, FFNodes provides an efficient, scalable solution for distributed media encoding.

Built with performance and reliability in mind, FFNodes uses a client-server architecture where a central server coordinates encoding jobs across multiple worker clients. Each client automatically detects available GPU hardware acceleration (NVIDIA NVENC, AMD AMF, Intel Quick Sync, Apple VideoToolbox) and optimizes encoding accordingly. The system intelligently prioritizes jobs, monitors client health, and automatically reassigns work if a client becomes unresponsive.

FFNodes supports 47+ video and audio formats out of the box and provides a flexible template system for customizing FFmpeg encoding parameters. Real-time progress monitoring via WebSocket keeps you informed of encoding status across your entire distributed fleet.

## Quick Navigation

### Getting Started
- [Getting Started Guide](Getting-Started) - Complete workflow from installation to your first encoding job
- [Server Setup](Server-Setup) - Install and configure the FFNodes server
- [Client Installation](Client-Installation) - Install worker clients on your devices
- [Docker Deployment](Docker-Deployment) - **Recommended** containerized server deployment

### Configuration & Usage
- [Configuration Guide](Configuration-Guide) - Complete reference for server configuration options
- [OAuth Setup](OAUTH_SETUP) - Configure Google, GitHub, Microsoft, or Facebook authentication

### For Developers
- [Building from Source](Building-from-Source) - Compile server and client from source code
- [Development Quick Start](QUICKSTART) - Frontend development guide for the client application
- [Custom Tools](Custom-Tools) - Documentation for version management and Docker publishing tools
- [API Documentation](API) - Complete REST API and WebSocket specification
- [Architecture Overview](Architecture-Overview) - Deep dive into system design and components

## Feature Highlights

- **Distributed Encoding** - Process videos across multiple devices simultaneously for maximum throughput
- **Hardware Acceleration** - Automatic detection and use of NVENC (NVIDIA), AMF (AMD), Quick Sync (Intel), and VideoToolbox (Apple)
- **Smart Job Queue** - Priority-based queue processes largest and most complex files first with automatic retry on failure
- **GUID Authentication** - Secure client connections with server-generated unique identifiers
- **Intelligent File Watching** - Automatic detection of new files with batch processing to reduce overhead
- **Client Health Monitoring** - Heartbeat system with automatic job reassignment if clients become unresponsive
- **Real-time Progress** - WebSocket streaming provides live updates on encoding progress, frame rates, and speed
- **Flexible Templates** - Customize FFmpeg encoding parameters with placeholder-based template system
- **47+ Format Support** - Automatic recognition of webm, mkv, mp4, avi, mov, flv, and 40+ other video/audio formats
- **SQLite Persistence** - Reliable job queue and metadata storage with WAL mode for concurrent access
- **Cross-Platform** - Server and client run on Windows, Linux, and macOS on both x86 and ARM architectures
- **Docker Ready** - Pre-built multi-architecture container images with FFmpeg included

## System Requirements

### Server
- **Rust**: 1.83 or later
- **FFmpeg/FFprobe**: Must be installed and accessible (auto-included in Docker image)
- **Memory**: Minimum 2GB RAM (more for large file libraries)
- **Storage**: Space for SQLite database and configuration
- **Network**: Open port for REST API (default: 8080)

### Client
- **Rust**: 1.83 or later (for building from source)
- **Node.js**: 18 or later (for building from source)
- **pnpm**: 8.13.1 or later (for building from source)
- **GPU**: Optional but recommended for hardware acceleration
  - NVIDIA GPU with NVENC support
  - AMD GPU with AMF support
  - Intel CPU/GPU with Quick Sync support
  - Apple Silicon with VideoToolbox support
- **FFmpeg**: Not required on client (server provides encoding template)

## Quick Start

Get up and running in three simple steps:

### 1. Install the Server

**Docker (Recommended)**:
```bash
docker run -d --name ffnodes-server \
  -p 8080:8080 \
  -v $(pwd)/data:/app/data \
  -v $(pwd)/logs:/app/logs \
  ghcr.io/drew-chase/ffnodes/ffnodes-server:latest
```

**Other Options**: See [Server Setup](Server-Setup) for Windows, Linux, macOS, and Cargo installation methods.

### 2. Install Worker Clients

Install the FFNodes client on each device you want to use for encoding:

- **Windows**: `winget install FFNodes.FFNodesClient`
- **Linux**: Download AppImage from [releases](https://github.com/Drew-Chase/FFNodes/releases)
- **macOS**: `brew install drew-chase/tap/ffnodes-client`

See [Client Installation](Client-Installation) for detailed instructions.

### 3. Configure and Start Encoding

1. Extract your server GUID: `docker logs ffnodes-server | grep "Server GUID"`
2. Launch the client application and enter your server URL and GUID
3. Configure watch directories in your server's `config.json`
4. Add video files to watched directories and encoding begins automatically

Read the [Getting Started Guide](Getting-Started) for a complete walkthrough.

## Real-World Use Cases

- **Home Media Server** - Convert and standardize your entire video library across multiple computers
- **Security Footage Encoding** - Continuously encode surveillance video to reduce storage requirements
- **Content Creation Workflow** - Batch process video projects across editing workstations
- **Archive Conversion** - Migrate legacy format libraries to modern codecs using distributed processing

## Technology Stack

**Server**: Rust, Actix Web, SQLx (SQLite), Tokio (async runtime), Notify (file watching)

**Client Backend**: Rust, Tauri 2.x, Tokio, Reqwest (HTTP client), WMI (GPU detection)

**Client Frontend**: React 18, TypeScript, Vite, TailwindCSS, HeroUI, Zustand (state management), Framer Motion

**FFmpeg Library**: Custom Rust wrapper with builder pattern, async/await, UTF-16 encoding support

## Community & Support

- **GitHub Repository**: [Drew-Chase/FFNodes](https://github.com/Drew-Chase/FFNodes)
- **Documentation**: You're reading it! Check the sidebar for specific topics
- **Issue Tracking**: [GitHub Issues](https://github.com/Drew-Chase/FFNodes/issues)
- **Discussions**: [GitHub Discussions](https://github.com/Drew-Chase/FFNodes/discussions)

## Project Status

FFNodes is actively developed and currently undergoing a Rust rewrite (2025). The server provides a REST API for job management, and the client is a fully functional Tauri desktop application with GPU detection, progress reporting, and OAuth authentication support.

---

**Need Help?**
- Report issues: [GitHub Issues](https://github.com/Drew-Chase/FFNodes/issues)
- Discussions: [GitHub Discussions](https://github.com/Drew-Chase/FFNodes/discussions)
- API Reference: [API Documentation](API)
