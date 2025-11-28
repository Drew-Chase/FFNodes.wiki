# Architecture Overview

This document provides a comprehensive deep dive into the FFNodes system architecture, design patterns, and technical implementation details.

## System Overview

FFNodes uses a **client-server distributed architecture** built entirely in Rust for performance and safety. The system combines:

- **REST API** with WebSocket support for real-time updates
- **SQLite database** with WAL mode for concurrent access and persistence
- **Tokio async runtime** for high-performance concurrent operations
- **Event-driven file watching** with batch processing for efficiency

The server acts as the central coordinator, managing job queues, client connections, and file discovery. Multiple clients connect to the server, request encoding jobs, execute FFmpeg with hardware acceleration, and report progress back to the server.

## Component Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      FFNodes Server                             │
│                                                                 │
│  ┌──────────────────┐        ┌──────────────────────────────┐  │
│  │   REST API       │◄──────►│   WebSocket Progress         │  │
│  │  (Actix Web)     │        │   (Real-time streaming)      │  │
│  └────────┬─────────┘        └──────────────────────────────┘  │
│           │                                                     │
│  ┌────────┴──────────────────────────────────────────────────┐ │
│  │              Request Routing & Authentication              │ │
│  └────────┬──────────────────────────────────────────────────┘ │
│           │                                                     │
│  ┌────────┼─────────────────────────────────────┐              │
│  │        │          Business Logic             │              │
│  │  ┌─────▼──────┐  ┌──────────────┐  ┌───────▼────────────┐ │
│  │  │ Job Queue  │  │   Client     │  │  Job Scheduler     │ │
│  │  │ Manager    │  │   Manager    │  │  (Background Task) │ │
│  │  └─────┬──────┘  └──────┬───────┘  └───────┬────────────┘ │
│  │        │                 │                  │              │ │
│  │  ┌─────▼─────────────────▼──────────────────▼─────────┐   │ │
│  │  │               Shared State Layer                    │   │ │
│  │  │  (In-memory caches + synchronization primitives)    │   │ │
│  │  └─────┬───────────────────────────────────────────────┘   │ │
│  └────────┼────────────────────────────────────────────────────┘ │
│           │                                                     │
│  ┌────────▼──────────────────────────────────────────────────┐ │
│  │                 SQLite Database (WAL mode)                │ │
│  │  ┌──────────┐  ┌──────────┐  ┌────────┐  ┌────────────┐ │ │
│  │  │  media_  │  │ encoding_│  │clients │  │ encoding_  │ │ │
│  │  │  files   │  │   jobs   │  │        │  │  progress  │ │ │
│  │  └──────────┘  └──────────┘  └────────┘  └────────────┘ │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                 │
│  ┌─────────────────┐              ┌───────────────────────────┐│
│  │ Media Scanner   │              │   File Watcher (Notify)   ││
│  │ (FFprobe async) │              │   (Batch every 30s)       ││
│  └─────────────────┘              └───────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
                            ▲
                            │ REST API + WebSocket
                            │ (HTTP/HTTPS + WS/WSS)
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                   FFNodes Clients (Multiple Workers)            │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                  Tauri Application Layer                  │  │
│  │  ┌────────────────────┐      ┌───────────────────────┐   │  │
│  │  │  React Frontend    │◄────►│   Tauri Backend       │   │  │
│  │  │  (Dashboard UI)    │      │   (Rust Commands)     │   │  │
│  │  └────────────────────┘      └──────────┬────────────┘   │  │
│  └─────────────────────────────────────────┼────────────────┘  │
│                                             │                   │
│  ┌──────────────────────────────────────────▼────────────────┐ │
│  │               Business Logic Layer                         │ │
│  │  ┌─────────────┐  ┌───────────────┐  ┌────────────────┐  │ │
│  │  │ Job Manager │  │    Encoder    │  │  API Client    │  │ │
│  │  │  (Polling)  │  │   (FFmpeg)    │  │   (Reqwest)    │  │ │
│  │  └──────┬──────┘  └───────┬───────┘  └────────┬───────┘  │ │
│  │         │                  │                   │           │ │
│  │  ┌──────▼──────────────────▼───────────────────▼────────┐ │ │
│  │  │           GPU Detection & Hardware Accel             │ │ │
│  │  │  (WMI/D3D12 on Windows, Metal on macOS, VAAPI)       │ │ │
│  │  └───────────────────────────────────────────────────────┘ │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                 │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │          FFmpeg Process (Hardware Accelerated)             │ │
│  │  NVENC (NVIDIA) | AMF (AMD) | QSV (Intel) | Software      │ │
│  └────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

## Data Flow Diagram

### Complete Workflow: File Detection to Job Completion

```
┌──────────────────────────────────────────────────────────────────────┐
│                        SERVER STARTUP                                 │
└────────┬─────────────────────────────────────────────────────────────┘
         │
         ▼
   Load config.json
   (or generate new)
         │
         ▼
   Initialize SQLite DB
   (enable WAL mode)
         │
         ▼
   Start Job Scheduler ──────┐
   (background task 60s)     │ (Monitors stale jobs)
         │                    │
         ▼                    │
   Start File Watcher ───────┤ (Detects new/deleted files)
   (Notify, batch 30s)       │
         │                    │
         ▼                    │
   Initial Media Scan ───────┤ (Probe all existing files)
   (FFprobe, 10 concurrent)  │
         │                    │
         ▼                    ▼
   Start HTTP Server    ┌─────────────┐
   (Actix Web + WS)     │ Background  │
         │              │   Tasks     │
         │              │  Running    │
         ▼              └─────────────┘
┌────────────────────────────────────────┐
│       SERVER READY                     │
│  Waiting for client connections...     │
└────────────────────────────────────────┘
         │
         │ Client connects
         ▼
┌──────────────────────────────────────────────────────────────────────┐
│                    CLIENT HANDSHAKE                                   │
│                                                                       │
│  Client ─────POST /api/handshake────────►  Server                    │
│          {                                    │                       │
│            server_guid,                       ▼                       │
│            display_name,              Validate GUID                   │
│            computer_name                      │                       │
│          }                                    ▼                       │
│                                         Generate JWT                  │
│                                               │                       │
│  Client ◄────Response {client_id}──────  Store in DB                 │
│              {ffmpeg_template}                │                       │
│                                               ▼                       │
│                                    Client registered in              │
│                                    'clients' table                    │
└──────────────────────────────────────────────────────────────────────┘
         │
         │ Client starts job polling
         ▼
┌──────────────────────────────────────────────────────────────────────┐
│                      JOB REQUEST CYCLE                                │
│                                                                       │
│  Client ──POST /api/jobs/request/{id}──►  Server                     │
│                                               │                       │
│                                               ▼                       │
│                                        Query pending jobs             │
│                                        ORDER BY priority DESC         │
│                                               │                       │
│                                               ▼                       │
│                                    ┌─────────────────┐                │
│                                    │   Job found?    │                │
│                                    └────┬────────┬───┘                │
│                                    YES  │        │  NO                │
│                                         ▼        ▼                    │
│  Client ◄──────Job Details────── Assign to   204 No                  │
│         {input_path, output,      client    Content                  │
│          job_id, template}          │            │                   │
│                                     ▼            │                   │
│                            Status='assigned'     │                   │
│                                     │            │                   │
│  ┌──────────────────────────────────┘            │                   │
│  │                                               │                   │
│  ▼                                               ▼                   │
│ Process job                              Wait & retry                │
│                                          (poll again)                │
└──────────────────────────────────────────────────────────────────────┘
         │
         │ Job assigned
         ▼
┌──────────────────────────────────────────────────────────────────────┐
│                    JOB EXECUTION                                      │
│                                                                       │
│  Client ───POST /api/jobs/{id}/start──►  Server                      │
│                                              │                        │
│                                              ▼                        │
│                                      Status='in_progress'             │
│                                              │                        │
│  ┌───────────────────────────────────────────┘                       │
│  │                                                                    │
│  ▼                                                                    │
│ Parse FFmpeg template                                                │
│ - Replace {INPUT}                                                    │
│ - Replace {OUTPUT}                                                   │
│ - Replace {HWACCEL_CODE}                                             │
│  │                                                                    │
│  ▼                                                                    │
│ Detect GPU hardware                                                  │
│ (NVENC, AMF, QSV, Software)                                          │
│  │                                                                    │
│  ▼                                                                    │
│ Spawn FFmpeg process                                                 │
│ with hardware accel                                                  │
│  │                                                                    │
│  ├────────── Parse output ─────────┐                                 │
│  │           (frame, fps,          │                                 │
│  │            bitrate, speed)       │                                 │
│  │                                  │                                 │
│  │   ┌──────────────────────────────┘                                 │
│  │   │                                                                │
│  │   │ Every 5 seconds:                                              │
│  │   └──POST /api/jobs/{id}/progress──►  Server                      │
│  │      {frame, fps, bitrate, speed}        │                        │
│  │                                           ▼                        │
│  │                                   Update 'encoding_progress'       │
│  │                                           │                        │
│  │                                           ▼                        │
│  │                                   Broadcast via WebSocket          │
│  │                                                                    │
│  │   Every 60 seconds:                                               │
│  └───POST /api/heartbeat/{client_id}──►  Server                      │
│                                              │                        │
│                                              ▼                        │
│                                      Update last_heartbeat            │
│                                                                       │
│  Wait for FFmpeg completion...                                       │
│  │                                                                    │
│  ├────────── Success ───────┐                                        │
│  │                           │                                        │
│  │                           ▼                                        │
│  │  Extract output metadata                                          │
│  │  (size, bitrate)                                                  │
│  │           │                                                        │
│  │           ▼                                                        │
│  │  POST /api/jobs/{id}/complete──►  Server                          │
│  │  {output_size, bitrate}             │                             │
│  │                                     ▼                             │
│  │                            Status='completed'                     │
│  │                                     │                             │
│  │                                     ▼                             │
│  │                            Update media_files                     │
│  │                            (processed=true)                       │
│  │                                                                    │
│  └────────── Failure ──────┐                                         │
│                            │                                         │
│                            ▼                                         │
│           POST /api/jobs/{id}/fail──►  Server                        │
│           {error_message}                  │                         │
│                                            ▼                         │
│                                   Status='failed'                    │
│                                            │                         │
│                                            ▼                         │
│                                   Increment retry_count              │
│                                            │                         │
│                                            ▼                         │
│                                   Requeue with lower                 │
│                                   priority (if retries < max)        │
└──────────────────────────────────────────────────────────────────────┘
         │
         │ Job completed
         ▼
   Client requests next job
   (cycle repeats)
```

## Job State Machine

```
                    ┌─────────────────┐
                    │   File Created  │
                    │  (File Watcher) │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │   FFprobe Scan  │
                    │  (Extract Meta) │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │     PENDING     │◄─────────┐
                    │ (In job queue)  │          │ Requeued after
                    └────────┬────────┘          │ failure or
                             │                   │ timeout
                             │ Client requests   │
                             ▼                   │
                    ┌─────────────────┐          │
             ┌──────│    ASSIGNED     │          │
             │      │ (Reserved for   │          │
             │      │    client)      │          │
             │      └────────┬────────┘          │
             │               │                   │
             │               │ Client starts     │
             │               ▼                   │
             │      ┌─────────────────┐          │
             │      │  IN_PROGRESS    │          │
             │      │ (FFmpeg running)│          │
             │      └────────┬────────┘          │
             │               │                   │
             │      ┌────────┴─────────┐         │
             │      │                  │         │
             │  Success               Failure    │
             │      │                  │         │
             │      ▼                  ▼         │
             │ ┌──────────┐      ┌──────────┐   │
             │ │COMPLETED │      │  FAILED  │───┘
             │ └──────────┘      └──────────┘
             │                        │
             │ Client timeout         │ Max retries
             │ or disconnect          │ exceeded
             │      │                 │
             └──────┴─────────────────┴──────►┌──────────┐
                                               │ CANCELED │
                                               └──────────┘

State Transitions:
  PENDING     → ASSIGNED      : Client requests job
  ASSIGNED    → IN_PROGRESS   : Client starts execution
  ASSIGNED    → PENDING       : Client timeout (stale job)
  IN_PROGRESS → COMPLETED     : FFmpeg success + client reports
  IN_PROGRESS → FAILED        : FFmpeg error + client reports
  IN_PROGRESS → PENDING       : Client disconnect (job scheduler)
  FAILED      → PENDING       : Retry (if attempts < max)
  FAILED      → CANCELED      : Max retries exceeded
  *           → CANCELED      : File deleted (file watcher)
```

## Database Schema

```
┌─────────────────────────────────────────────────────────────────────┐
│                         media_files                                 │
├─────────────────────────────────────────────────────────────────────┤
│ PK  path                 TEXT    (File system path)                 │
│     size                 INTEGER (Bytes)                             │
│     bit_rate             INTEGER (bps)                               │
│     duration             REAL    (Seconds)                           │
│     width                INTEGER (Pixels)                            │
│     height               INTEGER (Pixels)                            │
│     frames               INTEGER (Total frames)                      │
│     encoding_complexity  INTEGER (width×height×bitrate×duration)    │
│     retry_count          INTEGER (Encoding attempts)                 │
│     processed            BOOLEAN (Successfully encoded)              │
│     last_modified        INTEGER (Unix timestamp)                    │
│     created_at           TEXT    (ISO 8601)                          │
│     updated_at           TEXT    (ISO 8601)                          │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  │ 1:N
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        encoding_jobs                                │
├─────────────────────────────────────────────────────────────────────┤
│ PK  id                   TEXT    (UUID)                              │
│ FK  media_file_path      TEXT    → media_files(path)                │
│ FK  assigned_client      TEXT    → clients(id)                      │
│     status               TEXT    (pending|assigned|in_progress|     │
│                                   completed|failed|canceled)         │
│     priority             INTEGER (size × complexity / (retries+1))  │
│     output_path          TEXT    (Destination file path)            │
│     output_size          INTEGER (Bytes, after encoding)            │
│     output_bitrate       INTEGER (bps, after encoding)              │
│     error_message        TEXT    (If failed)                        │
│     created_at           TEXT    (ISO 8601)                          │
│     assigned_at          TEXT    (ISO 8601)                          │
│     started_at           TEXT    (ISO 8601)                          │
│     completed_at         TEXT    (ISO 8601)                          │
└─────────────────────────────────────────────────────────────────────┘
                      │                             ▲
                      │ 1:1                         │ N:1
                      ▼                             │
┌───────────────────────────────────┐   ┌──────────────────────────────┐
│      encoding_progress            │   │          clients             │
├───────────────────────────────────┤   ├──────────────────────────────┤
│ PK  job_id       TEXT (UUID)      │   │ PK  id          TEXT (UUID)  │
│ FK             → encoding_jobs(id)│   │     display_name TEXT         │
│     frame        INTEGER           │   │     computer_name TEXT       │
│     fps          REAL              │   │     connected_at TEXT        │
│     bitrate      TEXT              │   │     last_heartbeat TEXT      │
│     speed        TEXT              │   │     disconnected_at TEXT     │
│     updated_at   TEXT              │   └──────────────────────────────┘
└───────────────────────────────────┘

Indexes:
  - media_files(processed, last_modified)   # Fast pending file lookup
  - encoding_jobs(status, priority DESC)     # Priority queue ordering
  - encoding_jobs(assigned_client, status)   # Client's active jobs
  - clients(last_heartbeat)                  # Stale client detection
```

## Server Subsystems

### Media File Scanner

Recursively scans configured directories for supported video/audio files and extracts metadata.

**Key Features**:
- **Concurrent Processing**: Processes up to 10 files simultaneously using `tokio::spawn`
- **Smart Re-probing**: Only re-probes files when `last_modified` timestamp changes
- **Complexity Calculation**: `(width × height) × bitrate × duration` for priority weighting
- **Format Detection**: Automatically recognizes 47+ video/audio formats by extension

**Process Flow**:
1. Walk directory tree recursively
2. Filter files by supported extensions
3. Check if file exists in database with same `last_modified`
4. If new or modified, spawn FFprobe task to extract metadata
5. Calculate encoding complexity score
6. Insert/update `media_files` table
7. Create job in `encoding_jobs` table with calculated priority

### File Watcher

Monitors configured directories for file system changes using the `notify` crate.

**Key Features**:
- **Event Types**: Create, Modify, Delete
- **Batch Processing**: Collects events for 30 seconds (configurable) before processing
- **Debouncing**: Prevents duplicate processing of rapid file changes
- **Automatic Job Management**: Creates jobs for new files, cancels jobs for deleted files

**Rationale**: Batch processing reduces database load during bulk file operations (e.g., copying many files).

### Job Queue

Priority-based FIFO queue with in-memory cache and SQLite persistence.

**Priority Formula**:
```
priority = file_size × encoding_complexity / (retry_count + 1)
```

**Behavior**:
- **Largest First**: Bigger files get higher priority (start long jobs early)
- **Complex First**: Higher resolution/bitrate files prioritized
- **Retry Deprioritization**: Failed jobs get exponentially lower priority with each retry

**Queue Operations**:
- **Push**: Add new job with calculated priority
- **Pop**: Retrieve highest priority `PENDING` job
- **Reassign**: Move stale `ASSIGNED` or `IN_PROGRESS` jobs back to `PENDING`

### Client Manager

Manages client connections, authentication, and heartbeat monitoring.

**Authentication Flow**:
1. Client sends `POST /api/handshake` with server GUID, display name, computer name
2. Server validates GUID matches config
3. Server generates UUID for client
4. Server stores client in `clients` table
5. Server returns client_id (JWT token) and FFmpeg template

**Heartbeat System**:
- Clients send `POST /api/heartbeat/{client_id}` every 60 seconds
- Server updates `last_heartbeat` timestamp
- Job scheduler checks for clients with `last_heartbeat > timeout` (default 300s)
- Stale clients marked as disconnected, jobs reassigned

### Job Scheduler

Background task (runs every 60 seconds) that detects and recovers from stale jobs.

**Detection Logic**:
```sql
SELECT * FROM encoding_jobs
WHERE status IN ('assigned', 'in_progress')
  AND (NOW() - started_at) > client_timeout_seconds
```

**Recovery Actions**:
1. Mark job status as `PENDING`
2. Clear `assigned_client` field
3. Increment `retry_count` in `media_files` table
4. Recalculate priority (lower due to retry penalty)
5. Log event for monitoring

### Template System

Server-defined FFmpeg command template with simple placeholder replacement.

**Placeholders**:
- `{INPUT}` - Replaced with input file path
- `{OUTPUT}` - Replaced with output file path
- `{HWACCEL_CODE}` - Replaced with hardware acceleration suffix

**Hardware Acceleration Codes**:
- `_nvenc` - NVIDIA NVENC (e.g., `h264_nvenc`)
- `_amf` - AMD AMF (e.g., `h264_amf`)
- `_qsv` - Intel Quick Sync (e.g., `h264_qsv`)
- `` (empty) - Software encoding (e.g., `h264`)

**Example Template**:
```
-i {INPUT} -map 0 -c:v h264{HWACCEL_CODE} -preset medium -crf 23 -c:a aac -b:a 320k {OUTPUT}
```

**Client-side Replacement** (NVIDIA GPU detected):
```
-i /videos/input.mp4 -map 0 -c:v h264_nvenc -preset medium -crf 23 -c:a aac -b:a 320k /videos/output.mp4
```

## Client Architecture

### Tauri Backend

The client uses Tauri 2.x to create a native desktop application with a Rust backend and React frontend.

**Key Modules**:
- **commands.rs**: Tauri commands exposed to frontend via `invoke()`
- **job_manager.rs**: Polls server for jobs, manages execution queue
- **encoder.rs**: Spawns FFmpeg processes, parses output, reports progress
- **api.rs**: HTTP client for REST API communication with server
- **gpu.rs**: Hardware detection (WMI on Windows, Metal on macOS, VAAPI on Linux)
- **config.rs**: Persistent configuration using `tauri-plugin-store`
- **logger.rs**: File-based logging with `tracing` and `tracing-appender`

**State Management**:
- Tauri managed state for shared data between commands
- Frontend uses Zustand for React state
- Configuration persisted via tauri-plugin-store (JSON key-value storage)

### Job Manager

**Polling Loop**:
1. Request job from server: `POST /api/jobs/request/{client_id}`
2. If job received:
   - Parse job details (input path, output path, job ID)
   - Submit to encoder queue
3. If no job (204 No Content):
   - Wait 30 seconds
   - Retry

**Concurrency**:
- Configurable max concurrent jobs per client (default: 4)
- Each job runs in separate async task
- Semaphore controls concurrency limit

**Heartbeat**:
- Separate async task sends heartbeat every 60 seconds
- Continues even when no jobs are running
- Prevents server from timing out the client

### Encoder

**FFmpeg Process Management**:
1. Parse template and replace placeholders
2. Detect GPU hardware and select acceleration code
3. Build complete FFmpeg command
4. Spawn process with `tokio::process::Command`
5. Stream stdout/stderr

**Progress Parsing**:
FFmpeg outputs progress to stderr in format:
```
frame= 1250 fps= 45.2 bitrate=2500kbits/s speed=1.5x
```

Parser extracts these values using regex and sends to server every 5 seconds.

**Error Handling**:
- Non-zero exit codes captured
- Stderr logged to file for debugging
- Error message sent to server with `POST /api/jobs/{id}/fail`

### GPU Detection

**Windows**:
- Uses WMI (Windows Management Instrumentation) to query GPU hardware
- Direct3D 12 API via `windows` crate to detect NVIDIA/AMD GPUs
- Returns: NVENC (NVIDIA), AMF (AMD), QSV (Intel), or Software

**macOS**:
- Detects Apple Silicon or Intel
- Apple Silicon: VideoToolbox (hardware accelerated)
- Intel: QSV (if supported) or Software

**Linux**:
- Checks for `/dev/dri` devices
- VAAPI for Intel/AMD
- NVENC for NVIDIA (via nvidia-smi)
- Fallback to software

### Frontend

Built with React 18, TypeScript, and modern web technologies.

**Key Libraries**:
- **React Router**: Client-side routing and navigation
- **Zustand**: Lightweight state management (global app state)
- **TailwindCSS**: Utility-first CSS framework for styling
- **HeroUI**: Component library (Material Design 3)
- **Framer Motion**: Declarative animations for smooth UI transitions
- **Vite**: Fast build tool with HMR (Hot Module Replacement)

**Features**:
- **Bento Grid Layout**: Modern, card-based dashboard design
- **OAuth Integration**: Google, GitHub, Microsoft, Facebook authentication
- **Real-time Updates**: WebSocket connection for live progress
- **Movie Posters**: TMDB API integration for media library visualization

## Complete Data Flow

### 1. Server Startup Sequence
1. Load or generate `config.json` with server GUID
2. Connect to SQLite database (`app.db`)
3. Enable WAL mode for concurrent access
4. Create tables if they don't exist
5. Start job scheduler background task (60s interval)
6. Start file watcher with configured directories
7. Perform initial media file scan (FFprobe all files)
8. Start Actix Web HTTP server
9. Register REST API routes
10. Start WebSocket endpoint
11. Log "Server ready" message with GUID

### 2. Client Connection and Handshake
1. User launches client application
2. Client loads configuration (server URL, GUID)
3. Client sends `POST /api/handshake` with credentials
4. Server validates GUID
5. Server generates UUID for client
6. Server stores client in `clients` table
7. Server returns `client_id` and `ffmpeg_template`
8. Client stores `client_id` for subsequent requests
9. Client starts heartbeat task (sends every 60s)
10. Client starts job manager task (polls for jobs)

### 3. Job Assignment Process
1. Client sends `POST /api/jobs/request/{client_id}`
2. Server queries database:
   ```sql
   SELECT * FROM encoding_jobs
   WHERE status = 'pending'
   ORDER BY priority DESC
   LIMIT 1
   ```
3. If job found:
   - Server updates `status = 'assigned'`
   - Server sets `assigned_client = client_id`
   - Server sets `assigned_at = NOW()`
   - Server returns job details
4. If no job:
   - Server returns 204 No Content
   - Client waits 30 seconds and retries

### 4. Encoding Execution
1. Client receives job details
2. Client sends `POST /api/jobs/{job_id}/start`
3. Server updates `status = 'in_progress'`, `started_at = NOW()`
4. Client parses template and replaces placeholders
5. Client detects GPU and selects hardware acceleration
6. Client spawns FFmpeg process
7. Client parses FFmpeg output every 5 seconds:
   - Extract frame, fps, bitrate, speed
   - Send `POST /api/jobs/{job_id}/progress` with values
8. Server updates `encoding_progress` table
9. Server broadcasts progress via WebSocket to all listeners
10. Client waits for FFmpeg to complete

### 5. Progress Reporting
1. FFmpeg outputs to stderr: `frame=1250 fps=45.2 bitrate=2500kbits/s speed=1.5x`
2. Client parses values with regex
3. Client sends to server every 5 seconds
4. Server updates `encoding_progress` table:
   ```sql
   UPDATE encoding_progress
   SET frame = ?, fps = ?, bitrate = ?, speed = ?, updated_at = NOW()
   WHERE job_id = ?
   ```
5. Server broadcasts WebSocket message:
   ```json
   {
     "event": "progress",
     "job_id": "uuid",
     "frame": 1250,
     "fps": 45.2,
     "bitrate": "2500kbits/s",
     "speed": "1.5x"
   }
   ```

### 6. Job Completion/Failure
**Success**:
1. FFmpeg exits with code 0
2. Client extracts output file metadata (size, bitrate)
3. Client sends `POST /api/jobs/{job_id}/complete` with metadata
4. Server updates job: `status = 'completed'`, `completed_at = NOW()`
5. Server updates media_files: `processed = true`
6. Server broadcasts WebSocket: `{"event": "completed", "job_id": "uuid"}`
7. Client requests next job

**Failure**:
1. FFmpeg exits with non-zero code
2. Client captures stderr output
3. Client sends `POST /api/jobs/{job_id}/fail` with error message
4. Server updates job: `status = 'failed'`, `error_message = error`
5. Server increments `media_files.retry_count`
6. Server recalculates priority (lower due to retry penalty)
7. If `retry_count < max_retries`:
   - Server requeues job: `status = 'pending'`
8. Else:
   - Server marks job: `status = 'canceled'`
9. Server broadcasts WebSocket: `{"event": "failed", "job_id": "uuid"}`
10. Client requests next job

### 7. Monitoring and WebSocket Events
WebSocket broadcasts these event types to all connected listeners:
- `client_connected`: New client registered
- `client_disconnected`: Client timed out or closed connection
- `job_assigned`: Job assigned to client
- `progress`: Encoding progress update
- `completed`: Job completed successfully
- `failed`: Job failed with error

## Technology Stack

### Server Technologies
- **Actix Web** - High-performance async web framework for REST API
- **SQLx** - Async SQL toolkit with compile-time query checking (SQLite)
- **Tokio** - Async runtime for concurrent operations
- **Notify** - Cross-platform file system watcher
- **Anyhow** - Flexible error handling for internal errors
- **Thiserror** - Derive macro for custom error types in public APIs
- **Serde** - Serialization/deserialization for JSON and config files
- **UUID** - Generate unique identifiers for jobs and clients

### Client Backend Technologies
- **Tauri 2.x** - Desktop application framework with Rust backend
- **Tokio** - Async runtime for concurrent operations
- **Reqwest** - HTTP client for REST API communication
- **WMI** - Windows Management Instrumentation for GPU detection (Windows)
- **windows** crate - Direct3D 12 API bindings for GPU detection
- **tauri-plugin-store** - Persistent key-value storage
- **tracing** - Structured logging framework
- **tracing-appender** - File-based log rotation

### Client Frontend Technologies
- **React 18** - UI framework with hooks and concurrent features
- **TypeScript** - Type-safe JavaScript for robust code
- **Vite** - Fast build tool with HMR (Hot Module Replacement)
- **TailwindCSS** - Utility-first CSS framework
- **HeroUI** - Material Design 3 component library
- **React Router** - Client-side routing
- **Zustand** - Lightweight state management
- **Framer Motion** - Animation library for smooth transitions

### FFmpeg Library Technologies
- **Builder Pattern** - Fluent API for constructing FFmpeg/FFprobe commands
- **Tokio** - Async process spawning and I/O
- **Serde JSON** - Parse FFprobe JSON output
- **Encoding Detection** - UTF-8/UTF-16 detection for Windows compatibility
- **Auto-download** - Fetches FFmpeg binaries from ffbinaries.com if not in PATH

## Design Patterns

### Builder Pattern
Used in FFmpeg library for constructing type-safe commands:
```rust
FFprobeBuilder::new(ffmpeg)
    .input("video.mp4")?
    .show_streams()
    .show_format()
    .output_format(ProbeFormat::JSON)
    .build()?
    .execute_json().await?
```

### Repository Pattern
Database access abstracted behind repository interfaces:
- `MediaFileRepository` - CRUD operations on `media_files` table
- `JobRepository` - CRUD operations on `encoding_jobs` table
- `ClientRepository` - CRUD operations on `clients` table

### Observer Pattern
WebSocket broadcasts state changes to all connected observers:
- Clients subscribe to WebSocket endpoint
- Server publishes events when jobs change state
- Observers react to events (UI updates, logging, etc.)

### Command Pattern
Tauri commands encapsulate backend operations:
```rust
#[tauri::command]
async fn start_encoding(state: State<AppState>) -> Result<(), String> {
    // Implementation
}
```

Frontend invokes commands declaratively:
```typescript
await invoke('start_encoding');
```

### State Machine Pattern
Jobs follow strict state transitions:
- `PENDING` → `ASSIGNED` → `IN_PROGRESS` → `COMPLETED`/`FAILED`
- Invalid transitions prevented at database level
- State changes trigger events and side effects

---

**Need Help?**
- Report issues: [GitHub Issues](https://github.com/Drew-Chase/FFNodes/issues)
- Discussions: [GitHub Discussions](https://github.com/Drew-Chase/FFNodes/discussions)
- API Reference: [API Documentation](API)
