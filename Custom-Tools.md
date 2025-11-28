# Custom Tools

FFNodes includes custom development tools to automate common tasks like version management and Docker workflow testing. These tools are part of the Cargo workspace and can be built and run alongside the main project.

## Overview

The repository includes two custom tools in the `tools/` directory:

| Tool | Purpose | Location |
|------|---------|----------|
| **update_version** | Automates version updates across all configuration files and creates git tags | `tools/update_version/` |
| **publish_docker** | Tests Docker publishing workflow locally using GitHub Actions | `tools/publish_docker/` |

Both tools are Cargo workspace members and can be compiled with the rest of the project.

## update_version Tool

Automates the tedious process of updating version numbers across multiple configuration files, ensuring consistency and reducing human error.

### Purpose

Manually updating versions requires changing 5 different files:
- 3 `Cargo.toml` files (server, client, library)
- 1 `package.json` (frontend dependencies)
- 1 `tauri.conf.json` (Tauri application config)

Missing even one file causes version inconsistencies. This tool handles all updates automatically.

### Usage

```bash
cargo run --bin update_version -- <version>
```

**Examples**:
```bash
# Release version
cargo run --bin update_version -- 1.0.0

# Beta version
cargo run --bin update_version -- 1.0.0-beta

# Release candidate
cargo run --bin update_version -- 2.0.0-rc.1
```

### What It Does

When you run the tool with a version number, it performs these steps:

#### 1. Updates Cargo.toml Files

Uses regex to update the `version` field in `[package]` section:

- `ffnodes-client/src-tauri/Cargo.toml`
- `ffmpeg/Cargo.toml`
- `ffnodes-server/Cargo.toml`

**Pattern**: `version = "X.Y.Z"` → `version = "NEW_VERSION"`

**Important**: Only updates the **first** occurrence (in `[package]`), leaves dependency versions unchanged.

#### 2. Updates Frontend Configuration

Updates version in JavaScript/TypeScript configuration files:

- `ffnodes-client/package.json`
- `ffnodes-client/src-tauri/tauri.conf.json`

**Pattern**: `"version": "X.Y.Z"` → `"version": "NEW_VERSION"`

#### 3. Runs Cargo Check

Validates that the project still compiles after version changes:

```bash
cargo check
```

This also updates `Cargo.lock` with the new version numbers.

#### 4. Stages All Changes

Adds updated files to git staging area:

```bash
git add \
  ffnodes-client/src-tauri/Cargo.toml \
  ffmpeg/Cargo.toml \
  ffnodes-server/Cargo.toml \
  ffnodes-client/package.json \
  ffnodes-client/src-tauri/tauri.conf.json \
  Cargo.lock
```

#### 5. Creates Git Commit

Commits with standardized message:

```
Updated version to v{version}
```

**Example**: `Updated version to v1.0.0`

#### 6. Pushes Commit

Pushes the commit to the remote repository (typically `origin`):

```bash
git push
```

#### 7. Creates Git Tag

Creates an annotated tag with the version:

```bash
git tag v{version}
```

**Example**: `git tag v1.0.0`

#### 8. Pushes Tag

Pushes the tag to trigger Docker image builds (GitHub Actions):

```bash
git push --tags
```

### Files Modified

| File | Field Updated | Format |
|------|--------------|--------|
| `ffnodes-client/src-tauri/Cargo.toml` | `version = "..."` | Rust TOML |
| `ffmpeg/Cargo.toml` | `version = "..."` | Rust TOML |
| `ffnodes-server/Cargo.toml` | `version = "..."` | Rust TOML |
| `ffnodes-client/package.json` | `"version": "..."` | JSON |
| `ffnodes-client/src-tauri/tauri.conf.json` | `"version": "..."` | JSON |
| `Cargo.lock` | All workspace packages | Auto-generated |

### Trigger Points

Use this tool when:

1. **Preparing a Release**:
   - Before building release binaries
   - Before creating release on GitHub
   - To trigger automated Docker builds

2. **Version Bumps**:
   - Major version: `2.0.0` (breaking changes)
   - Minor version: `1.1.0` (new features)
   - Patch version: `1.0.1` (bug fixes)
   - Pre-release: `1.0.0-beta`, `1.0.0-rc.1`

3. **CI/CD Integration**:
   - Part of release workflow
   - Automated by release manager or CI system

### Evolution History

**Recent Changes**:
- **v0.1.12**: Added `Cargo.lock` to git tracking, switched from `cargo update` to `cargo check`
- **v0.1.10**: Automated git add, commit, tag, and push operations
- **v0.1.9**: Switched from Serde JSON parsing to Regex for more reliable replacement

### Example Output

```bash
$ cargo run --bin update_version -- 1.0.0

Updating version to: 1.0.0

✓ Updated ffnodes-client/src-tauri/Cargo.toml
✓ Updated ffmpeg/Cargo.toml
✓ Updated ffnodes-server/Cargo.toml
✓ Updated ffnodes-client/package.json
✓ Updated ffnodes-client/src-tauri/tauri.conf.json

Running cargo check...
    Checking ffmpeg v1.0.0
    Checking ffnodes_server v1.0.0
    Checking ffnodes-client v1.0.0
    Finished dev [unoptimized + debuginfo] target(s) in 2.34s

Git operations:
✓ Added 6 files to staging
✓ Committed: "Updated version to v1.0.0"
✓ Pushed commit to origin
✓ Created tag: v1.0.0
✓ Pushed tag to origin

Version update complete!
Docker images will be built automatically via GitHub Actions.
```

## publish_docker Tool

Provides a convenient way to test Docker image building workflows locally before pushing changes to GitHub.

### Purpose

The GitHub Actions workflow for Docker publishing (`.github/workflows/docker-publish.yml`) can be complex to debug. This tool allows you to:

- Test Docker builds locally before pushing commits
- Validate multi-platform builds work correctly
- Debug workflow issues without polluting Git history with test commits
- Simulate the exact GitHub Actions environment

### Usage

```bash
cargo run --bin publish_docker
```

No arguments required. The tool automatically runs the Docker publishing workflow using your local repository state.

### What It Does

#### 1. Runs GitHub CLI with Act

Executes the `gh act` command with Docker container options:

```bash
gh act --container-options "--privileged --user 0"
```

**Why `gh act`?**
- `act` is a tool that runs GitHub Actions workflows locally
- Installed as a GitHub CLI extension: `gh extension install nektos/gh-act`
- Uses Docker containers to simulate GitHub Actions runners

**Container Options**:
- `--privileged` - Allows Docker-in-Docker (needed for building images)
- `--user 0` - Runs as root inside container (required for Docker commands)

#### 2. Executes Docker Workflow

Runs `.github/workflows/docker-publish.yml` on your local machine:
- Sets up Docker Buildx
- Configures QEMU for multi-platform builds
- Builds images for `linux/amd64` and `linux/arm64`
- Validates image builds successfully

#### 3. Streams Output in Real-time

Uses async Tokio tasks to stream stdout and stderr:
- You see build progress as it happens
- Error messages displayed immediately
- Identical output to GitHub Actions logs

### Prerequisites

Before using this tool, install required dependencies:

#### 1. GitHub CLI (gh)

**macOS**:
```bash
brew install gh
```

**Linux**:
```bash
# Ubuntu/Debian
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update
sudo apt install gh
```

**Windows**:
```powershell
winget install GitHub.cli
```

#### 2. Act Extension

```bash
gh extension install nektos/gh-act
```

#### 3. Docker with Buildx

Ensure Docker is installed and running:
```bash
docker --version
docker buildx version
```

### Use Cases

#### Pre-Commit Testing

Before committing Dockerfile changes:

```bash
# Make changes to Dockerfile
vim Dockerfile

# Test build locally
cargo run --bin publish_docker

# If successful, commit
git add Dockerfile
git commit -m "fix(docker): update base image"
```

#### Multi-Platform Validation

Verify builds work on both amd64 and arm64:

```bash
cargo run --bin publish_docker

# Check for architecture-specific errors
# Look for "linux/amd64" and "linux/arm64" in output
```

#### Workflow Debugging

If GitHub Actions fails, reproduce locally:

```bash
# Run locally with same environment
cargo run --bin publish_docker

# Check error messages
# Fix issues in Dockerfile or workflow
# Re-test locally
# Push fixes
```

### Example Output

```bash
$ cargo run --bin publish_docker

Running Docker publish workflow locally...

[Docker Publish/Build and push] 🏃  Start
[Docker Publish/Build and push] 🐳  docker pull node:16-buster-slim
[Docker Publish/Build and push] 🐳  docker build -t act-docker-publish-build-and-push:latest .
[Docker Publish/Build and push]   | #1 [internal] load .dockerignore
[Docker Publish/Build and push]   | #2 [internal] load build definition from Dockerfile
[Docker Publish/Build and push]   | #3 [internal] load metadata for docker.io/library/rust:1.91-bookworm
[Docker Publish/Build and push]   | #4 [builder 1/6] FROM docker.io/library/rust:1.91-bookworm
[Docker Publish/Build and push]   | #5 [builder 2/6] RUN apt-get update && apt-get install -y pkg-config libssl-dev
[Docker Publish/Build and push]   | #6 [builder 3/6] WORKDIR /build
[Docker Publish/Build and push]   | #7 [builder 4/6] COPY Cargo.toml Cargo.lock ./
[Docker Publish/Build and push]   | #8 [builder 5/6] COPY ffmpeg/ ./ffmpeg/
[Docker Publish/Build and push]   | #9 [builder 6/6] RUN cargo build --release --bin ffnodes_server
[Docker Publish/Build and push]   | #10 [stage-1 1/4] FROM debian:bookworm-slim
[Docker Publish/Build and push]   | #11 [stage-1 2/4] RUN apt-get update && apt-get install -y ffmpeg ca-certificates wget
[Docker Publish/Build and push]   | #12 [stage-1 3/4] RUN useradd --create-home --shell /bin/bash ffnodes
[Docker Publish/Build and push]   | #13 [stage-1 4/4] COPY --from=builder /build/ffnodes_server /app/ffnodes_server
[Docker Publish/Build and push]   | #14 exporting to image
[Docker Publish/Build and push]   | #14 exporting layers done
[Docker Publish/Build and push]   | #14 writing image sha256:abc123... done
[Docker Publish/Build and push] ✅  Success - Build and push

Workflow completed successfully!
```

### Related Files

| File | Purpose |
|------|---------|
| `.github/workflows/docker-publish.yml` | GitHub Actions workflow definition |
| `Dockerfile` | Multi-stage build configuration |
| `.dockerignore` | Files excluded from Docker build context |

## Building the Tools

Both tools are part of the Cargo workspace and can be built normally:

### Build All Tools

```bash
# From repository root
cargo build

# Tools built to:
# - target/debug/update_version
# - target/debug/publish_docker
```

### Build Specific Tool

```bash
# Update version tool
cargo build --bin update_version

# Publish docker tool
cargo build --bin publish_docker
```

### Release Builds

```bash
# Build with optimizations
cargo build --release --bin update_version
cargo build --release --bin publish_docker

# Binaries in:
# - target/release/update_version
# - target/release/publish_docker
```

## Integration with CI/CD

### update_version Integration

The `update_version` tool integrates with the release process:

**Manual Release**:
1. Developer runs: `cargo run --bin update_version -- 1.0.0`
2. Tool updates files, commits, creates tag, pushes
3. GitHub Actions detects new tag `v1.0.0`
4. Workflow `.github/workflows/docker-publish.yml` triggers
5. Docker images built and published to GHCR

**Automated Release** (future enhancement):
- CI system runs tool on release branch merge
- Automatically increments version based on conventional commits
- Creates GitHub Release with changelog

### publish_docker Integration

Used for local testing before pushing:

**Development Workflow**:
1. Developer makes Dockerfile changes
2. Runs `cargo run --bin publish_docker` to test
3. Validates build works locally
4. Commits and pushes with confidence
5. GitHub Actions builds successfully (already tested locally)

**Benefits**:
- Faster iteration (no waiting for CI)
- Reduced failed CI builds
- Immediate feedback on Docker issues

## Tool Source Code

### update_version Tool Structure

```rust
// tools/update_version/src/main.rs

fn main() {
    let version = get_version_from_args();

    // Update Cargo.toml files
    update_cargo_toml("ffnodes-client/src-tauri/Cargo.toml", &version);
    update_cargo_toml("ffmpeg/Cargo.toml", &version);
    update_cargo_toml("ffnodes-server/Cargo.toml", &version);

    // Update JavaScript/TypeScript configs
    update_json("ffnodes-client/package.json", &version);
    update_json("ffnodes-client/src-tauri/tauri.conf.json", &version);

    // Validate build
    run_cargo_check();

    // Git operations
    git_add_files();
    git_commit(&format!("Updated version to v{}", version));
    git_push();
    git_tag(&format!("v{}", version));
    git_push_tags();
}
```

### publish_docker Tool Structure

```rust
// tools/publish_docker/src/main.rs

use tokio::process::Command;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let mut child = Command::new("gh")
        .arg("act")
        .arg("--container-options")
        .arg("--privileged --user 0")
        .stdout(Stdio::piped())
        .stderr(Stdio::piped())
        .spawn()?;

    // Stream stdout and stderr concurrently
    let stdout = tokio::spawn(stream_output(child.stdout));
    let stderr = tokio::spawn(stream_output(child.stderr));

    let status = child.wait().await?;

    stdout.await?;
    stderr.await?;

    if !status.success() {
        eprintln!("Workflow failed");
        std::process::exit(1);
    }

    Ok(())
}
```

## Best Practices

### update_version Tool

- **Always review changes**: Run `git diff` before the tool commits
- **Test after update**: Ensure project still compiles
- **Backup before major bumps**: Create a branch before major version changes
- **Follow semantic versioning**: Use meaningful version numbers (MAJOR.MINOR.PATCH)

### publish_docker Tool

- **Run before pushing**: Always test Docker builds locally first
- **Check both platforms**: Verify amd64 and arm64 outputs
- **Monitor resource usage**: Docker builds can be resource-intensive
- **Clean up after testing**: Remove test images: `docker image prune`

## Troubleshooting

### update_version: Git Errors

**Symptom**: `fatal: not a git repository` or push fails

**Solution**:
- Ensure you're in the repository root
- Check git remote is configured: `git remote -v`
- Ensure you have push permissions to repository

### publish_docker: gh act Not Found

**Symptom**: `command not found: gh act`

**Solution**:
```bash
# Install gh CLI first
brew install gh  # macOS
# or sudo apt install gh  # Linux

# Then install act extension
gh extension install nektos/gh-act
```

### publish_docker: Docker Permission Denied

**Symptom**: `permission denied while trying to connect to Docker daemon`

**Solution**:
```bash
# Linux: Add user to docker group
sudo usermod -aG docker $USER
newgrp docker

# Or run with sudo (not recommended)
sudo cargo run --bin publish_docker
```

### update_version: Cargo Check Fails

**Symptom**: `cargo check` fails after version update

**Solution**:
- Version update likely exposed compilation error
- Fix compilation issues before retrying
- If error is unrelated, revert changes: `git reset --hard HEAD`

## Next Steps

- **Build from Source**: Compile server and client - [Building from Source](Building-from-Source)
- **Configure Server**: Customize encoding templates - [Configuration Guide](Configuration-Guide)
- **Deploy with Docker**: Use containerized deployment - [Docker Deployment](Docker-Deployment)
- **Contribute**: Submit improvements to the project - [GitHub Repository](https://github.com/Drew-Chase/FFNodes)

---

**Need Help?**
- Report issues: [GitHub Issues](https://github.com/Drew-Chase/FFNodes/issues)
- Discussions: [GitHub Discussions](https://github.com/Drew-Chase/FFNodes/discussions)
- API Reference: [API Documentation](API)
