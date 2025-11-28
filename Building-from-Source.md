# Building from Source

This guide covers compiling FFNodes server and client from source code for development, customization, or contributing to the project.

## Prerequisites

### For Server Development

- **Rust 1.83 or later** - Install from [rustup.rs](https://rustup.rs/)
  ```bash
  curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
  rustup update
  ```
- **FFmpeg/FFprobe** - For runtime execution
  - Or will auto-download from ffbinaries.com during development
- **SQLite development libraries** - For database support
  - **Linux**: `sudo apt install libsqlite3-dev` (Ubuntu/Debian)
  - **macOS**: Included with Xcode Command Line Tools
  - **Windows**: Automatically handled by Cargo
- **pkg-config and OpenSSL** - For HTTPS support
  - **Linux**: `sudo apt install pkg-config libssl-dev`
  - **macOS**: `brew install pkg-config openssl`
  - **Windows**: Install via [vcpkg](https://github.com/microsoft/vcpkg) or use pre-built binaries

### For Client Development

All server prerequisites, plus:

- **Node.js 18 or later** - Install from [nodejs.org](https://nodejs.org/)
  - Verify: `node --version` (should be >= 18.0.0)
- **pnpm 8.13.1 or later** - Install globally
  ```bash
  npm install -g pnpm
  ```
  - Verify: `pnpm --version` (should be >= 8.13.1)
  - **Required**: Project enforces minimum pnpm version
- **Tauri CLI dependencies** - Platform-specific
  - **Linux**: `sudo apt install libwebkit2gtk-4.0-dev libgtk-3-dev libayatana-appindicator3-dev librsvg2-dev`
  - **macOS**: Xcode Command Line Tools (`xcode-select --install`)
  - **Windows**: Microsoft Visual Studio C++ Build Tools

## Cloning the Repository

```bash
git clone https://github.com/Drew-Chase/FFNodes.git
cd FFNodes
```

The repository uses Git submodules for the wiki:
```bash
git submodule update --init --recursive
```

## Workspace Structure

FFNodes is a Cargo workspace with 5 members:

```
FFNodes/
├── Cargo.toml                    # Workspace manifest
├── Cargo.lock                    # Dependency lock file
├── ffmpeg/                       # FFmpeg library crate
│   ├── Cargo.toml
│   ├── src/
│   │   ├── lib.rs
│   │   └── builders/
│   ├── examples/
│   └── tests/
├── ffnodes-server/               # Server binary crate
│   ├── Cargo.toml
│   ├── build.rs                  # Build script
│   └── src/
│       ├── main.rs
│       ├── configuration/
│       ├── media_files/
│       └── jobs/
├── ffnodes-client/               # Client Tauri application
│   ├── package.json              # Frontend dependencies
│   ├── pnpm-lock.yaml
│   ├── src/                      # React frontend
│   ├── public/
│   └── src-tauri/                # Tauri backend (Rust)
│       ├── Cargo.toml
│       ├── build.rs
│       ├── tauri.conf.json
│       └── src/
│           ├── main.rs
│           ├── commands.rs
│           ├── job_manager.rs
│           └── encoder.rs
└── tools/                        # Development tools
    ├── update_version/           # Version management
    │   ├── Cargo.toml
    │   └── src/main.rs
    └── publish_docker/           # Docker testing
        ├── Cargo.toml
        └── src/main.rs
```

## Building the Server

### Development Build

```bash
# Build entire workspace (includes server, library, tools)
cargo build

# Build only server
cargo build --bin ffnodes_server

# Build with all optimizations (slower compile, faster runtime)
cargo build --release --bin ffnodes_server
```

Output:
- Debug: `target/debug/ffnodes_server`
- Release: `target/release/ffnodes_server`

### Running the Server

```bash
# Run in development mode
cargo run --bin ffnodes-server

# Run with specific log level
RUST_LOG=debug cargo run --bin ffnodes-server

# Run release build
./target/release/ffnodes_server
```

**Development Mode Behavior**:
- Changes working directory to `target/dev-env/server/`
- Creates `config.json` and `app.db` in that directory
- Debug-level logging enabled
- HTTP errors return full stacktraces

**Release Mode Behavior**:
- Uses current directory for `config.json` and `app.db`
- Info-level logging
- HTTP errors return sanitized messages
- Aggressive optimizations (LTO, single codegen unit)

### Testing the Server

```bash
# Run all tests in server package
cargo test -p ffnodes_server

# Run specific test
cargo test -p ffnodes_server test_name

# Run tests with output
cargo test -p ffnodes_server -- --nocapture
```

### Using Clippy (Linting)

Always use Clippy to verify code quality:

```bash
# Check entire workspace
cargo clippy

# Check server only
cargo clippy -p ffnodes_server

# Check with all features enabled
cargo clippy --all-features

# Apply Clippy suggestions automatically (experimental)
cargo clippy --fix
```

### Building FFmpeg Library Separately

The `ffmpeg` crate provides a reusable Rust wrapper:

```bash
# Build library
cargo build -p ffmpeg

# Run example
cargo run --example builder_demo

# Run library tests
cargo test -p ffmpeg

# Build documentation
cargo doc -p ffmpeg --open
```

## Building the Client

The client is a Tauri desktop application with React frontend.

### Prerequisites Check

Before building, verify tools are installed:

```bash
# Check versions
node --version    # Should be >= 18.0.0
pnpm --version    # Should be >= 8.13.1
cargo --version   # Should be >= 1.83.0
```

### Install Dependencies

Navigate to client directory and install Node dependencies:

```bash
cd ffnodes-client
pnpm install
```

This installs:
- React, TypeScript, Vite (build tool)
- TailwindCSS, HeroUI (UI framework)
- Zustand (state management)
- Framer Motion (animations)
- Tauri API bindings

### Development Mode

**Option 1: Full Tauri App (Recommended)**

Runs both Rust backend and React frontend with hot reload:

```bash
pnpm tauri-dev
```

This:
1. Starts Vite dev server on port `1420`
2. Compiles Tauri Rust backend
3. Opens desktop application window
4. Enables hot reload (frontend changes reflect instantly)
5. Provides DevTools for debugging

**Option 2: Frontend Only**

Runs only the React frontend (no Tauri backend):

```bash
pnpm dev
```

Use this for:
- Rapid UI development
- Testing frontend changes without recompiling Rust
- Working on components, styles, layouts

Access at: `http://localhost:1420`

### Production Build

Build complete Tauri application with installer:

```bash
pnpm tauri-build
```

This:
1. Compiles Rust backend in release mode
2. Builds React frontend with Vite (minified, bundled)
3. Creates platform-specific installer/bundle

Output locations:
- **Windows**: `src-tauri/target/release/bundle/msi/ffnodes-client-*.msi`
- **Linux**: `src-tauri/target/release/bundle/appimage/ffnodes-client-*.AppImage`
- **macOS**: `src-tauri/target/release/bundle/dmg/ffnodes-client-*.dmg`

### Frontend Build Only

Build frontend without Tauri (static files):

```bash
pnpm build
```

Output: `dist/` directory with static HTML, CSS, JS

Useful for:
- Testing frontend build process
- Debugging bundle size
- Deploying frontend separately (not typical for Tauri apps)

### Client Development Commands

| Command | Purpose |
|---------|---------|
| `pnpm install` | Install Node dependencies |
| `pnpm dev` | Start Vite dev server (frontend only) |
| `pnpm build` | Build frontend static files |
| `pnpm tauri-dev` | Run full Tauri app in development |
| `pnpm tauri-build` | Build production Tauri app with installer |

## Development Commands Reference

### Workspace-Level Commands

```bash
# Build everything
cargo build

# Build specific package
cargo build -p ffmpeg
cargo build -p ffnodes_server

# Run specific binary
cargo run --bin ffnodes-server
cargo run --bin update_version

# Test everything
cargo test

# Test specific package
cargo test -p ffmpeg
cargo test -p ffnodes_server

# Clean build artifacts
cargo clean

# Update dependencies
cargo update

# Check compilation without building
cargo check

# Generate and open documentation
cargo doc --open
```

### Package-Specific Commands

```bash
# Run FFmpeg library example
cargo run --example builder_demo

# Run update_version tool
cargo run --bin update_version -- 1.0.0

# Run publish_docker tool
cargo run --bin publish_docker
```

## Platform-Specific Notes

### Windows

**Prerequisites**:
- **Visual Studio Build Tools** - Required for Rust compilation
  - Download from: https://visualstudio.microsoft.com/downloads/
  - Install "Desktop development with C++"
- **WebView2** - Required for Tauri (usually pre-installed on Windows 10/11)

**Common Issues**:
- **Link errors**: Install Visual Studio Build Tools
- **OpenSSL errors**: Use `vcpkg install openssl:x64-windows`
- **Tauri errors**: Install WebView2 Runtime

**Building**:
```powershell
# Use PowerShell (not CMD)
cargo build --bin ffnodes_server
cd ffnodes-client
pnpm tauri-build
```

### Linux

**Prerequisites**:
- **Build essentials**: `sudo apt install build-essential` (Ubuntu/Debian)
- **SQLite dev**: `sudo apt install libsqlite3-dev`
- **OpenSSL dev**: `sudo apt install pkg-config libssl-dev`
- **Tauri deps**: `sudo apt install libwebkit2gtk-4.0-dev libgtk-3-dev libayatana-appindicator3-dev librsvg2-dev`

**Distribution-Specific**:
- **Ubuntu/Debian**: Use `apt` commands above
- **Fedora/RHEL**: Replace `apt` with `dnf`
- **Arch**: Replace `apt` with `pacman`

**Building**:
```bash
cargo build --bin ffnodes_server
cd ffnodes-client
pnpm tauri-build
```

### macOS

**Prerequisites**:
- **Xcode Command Line Tools**: `xcode-select --install`
- **Homebrew** (recommended): Install from [brew.sh](https://brew.sh/)
- **pkg-config**: `brew install pkg-config`
- **OpenSSL**: `brew install openssl`

**Apple Silicon (M1/M2/M3)**:
- Rust compiles natively for ARM64
- Tauri supports Apple Silicon
- No Rosetta needed

**Building**:
```bash
cargo build --bin ffnodes_server
cd ffnodes-client
pnpm tauri-build
```

**macOS Code Signing** (for distribution):
- Requires Apple Developer account
- Use `codesign` tool
- See Tauri documentation for signing instructions

## Debug vs Release Behavior

### Server

| Aspect | Debug Mode | Release Mode |
|--------|------------|--------------|
| **Working Directory** | `target/dev-env/server/` | Current directory |
| **Logging Level** | `debug` (verbose) | `info` (standard) |
| **Error Messages** | Full stacktraces | Sanitized messages |
| **FFmpeg Auto-Download** | Yes (from ffbinaries.com) | No (must be installed) |
| **Compile Time** | Fast (seconds) | Slow (minutes) |
| **Runtime Performance** | Slower | Optimized |
| **Binary Size** | Large (with debug info) | Small (stripped) |
| **Optimizations** | Minimal | Aggressive (LTO, single codegen) |

### Client

| Aspect | Development Mode | Production Build |
|--------|------------------|------------------|
| **Hot Reload** | Enabled (Vite HMR) | N/A |
| **DevTools** | Available | Disabled |
| **Source Maps** | Generated | Not generated |
| **Frontend Bundle** | Unminified | Minified |
| **Rust Backend** | Debug build | Release build |
| **Startup Time** | Slow (JIT compilation) | Fast (AOT compiled) |

## Troubleshooting Build Issues

### SQLx Offline Mode Errors

**Symptom**: `error: DATABASE_URL not set`

**Solution**: Use SQLx offline mode (queries checked at compile time without database):
```bash
export SQLX_OFFLINE=true
cargo build
```

Or add to `.cargo/config.toml`:
```toml
[env]
SQLX_OFFLINE = "true"
```

### Tauri Dependencies Missing (Linux)

**Symptom**: `webkit2gtk-4.0 not found` or similar

**Solution**: Install all Tauri dependencies:
```bash
sudo apt install libwebkit2gtk-4.0-dev libgtk-3-dev libayatana-appindicator3-dev librsvg2-dev
```

### pnpm Version Mismatch

**Symptom**: `Error: This project requires pnpm >=8.13.1`

**Solution**: Upgrade pnpm globally:
```bash
npm install -g pnpm@latest
pnpm --version  # Verify >= 8.13.1
```

### FFmpeg Not Found During Build

**Symptom**: FFmpeg library build fails to find FFmpeg

**Solution**: This is expected for library builds. FFmpeg is only needed at runtime, not compile time. If you need to test FFmpeg integration:

```bash
# Install FFmpeg system-wide
# Ubuntu/Debian
sudo apt install ffmpeg

# macOS
brew install ffmpeg

# Windows
# Download from ffmpeg.org and add to PATH
```

### Windows Visual Studio Build Tools Errors

**Symptom**: `link.exe not found` or similar linker errors

**Solution**:
1. Install Visual Studio Build Tools from https://visualstudio.microsoft.com/downloads/
2. Select "Desktop development with C++"
3. Restart terminal/PowerShell
4. Run `cargo build` again

### OpenSSL Errors (Windows)

**Symptom**: `Could not find OpenSSL`

**Solution Option 1** (vcpkg):
```powershell
# Install vcpkg
git clone https://github.com/Microsoft/vcpkg.git
cd vcpkg
.\bootstrap-vcpkg.bat
.\vcpkg integrate install

# Install OpenSSL
.\vcpkg install openssl:x64-windows
```

**Solution Option 2** (use vendored OpenSSL):
Add to `Cargo.toml`:
```toml
[dependencies]
openssl = { version = "*", features = ["vendored"] }
```

### Out of Memory During Compilation

**Symptom**: `SIGKILL` or compilation crashes

**Solution**: Limit parallel jobs:
```bash
cargo build -j 2  # Use only 2 cores
```

Or set in `.cargo/config.toml`:
```toml
[build]
jobs = 2
```

## Continuous Integration

FFNodes uses GitHub Actions for CI/CD. See `.github/workflows/` for:

- `docker-publish.yml` - Docker image building and publishing
- Additional workflows for testing, linting, etc.

To test locally before pushing, use `act`:
```bash
# Install act
brew install act  # macOS
# Or download from https://github.com/nektos/act

# Run workflows locally
act push
```

## Contributing

When building for contributions:

1. **Fork the repository** on GitHub
2. **Clone your fork**:
   ```bash
   git clone https://github.com/YOUR-USERNAME/FFNodes.git
   ```
3. **Create feature branch**:
   ```bash
   git checkout -b feature/my-feature
   ```
4. **Make changes and test**:
   ```bash
   cargo clippy  # Check for issues
   cargo test    # Run tests
   cargo build   # Verify it compiles
   ```
5. **Commit changes**:
   ```bash
   git add .
   git commit -m "feat: description of changes"
   ```
6. **Push to your fork**:
   ```bash
   git push origin feature/my-feature
   ```
7. **Create Pull Request** on GitHub

**Commit Message Convention**:
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `refactor:` - Code refactoring
- `test:` - Test additions/changes
- `chore:` - Build process, tooling changes

## Next Steps

- **Explore Custom Tools**: Learn about version management and Docker tools - [Custom Tools](Custom-Tools)
- **Customize Configuration**: Modify encoding templates and settings - [Configuration Guide](Configuration-Guide)
- **Read API Documentation**: Understand REST endpoints for integration - [API Documentation](API)
- **Study Architecture**: Deep dive into system design - [Architecture Overview](Architecture-Overview)

---

**Need Help?**
- Report issues: [GitHub Issues](https://github.com/Drew-Chase/FFNodes/issues)
- Discussions: [GitHub Discussions](https://github.com/Drew-Chase/FFNodes/discussions)
- API Reference: [API Documentation](API)
