# TODO: High-Performance Lima with IO Optimizations

This guide explains how to compile, run, and test the performance-optimized Lima version from this branch. These changes aim to match OrbStack's file IO performance on macOS using `virtiofs` with custom `queueSize`, `syncMode: none`, and Rosetta 2.

## 1. Prerequisites
- macOS 13.5 or later (macOS 14.x recommended).
- Apple Silicon (M1/M2/M3) for Rosetta 2 support.
- [Go](https://go.dev/dl/) installed (1.21 or later).
- Homebrew (optional, for dependencies).

## 2. Compilation
Compile Lima from the current source:

```bash
# Clean previous builds
make clean

# Build native binaries for macOS
make native
```

The compiled binaries will be located in the `_output/bin` directory.

## 3. Running with the "Fast" Template
Use the new `fast` template which includes all optimizations:

```bash
# Add the compiled bin to your PATH (for the current session)
export PATH="$PWD/_output/bin:$PATH"

# Create and start a new instance using the fast template
limactl start templates/fast.yaml
```

Wait for the VM to start. It will use:
- `vmType: vz` (Apple Virtualization Framework)
- `mountType: virtiofs`
- `virtiofs.queueSize: 1024` (Optimized for throughput)
- `syncMode: none` (Aggressive IO - matches OrbStack behavior)
- `cachingMode: cached`
- `rosetta: true` (High-speed x86_64 execution)

## 4. Performance Testing
Inside the VM, you can test the IO performance.

```bash
# Log into the VM
lima

# Test file creation/write speed
dd if=/dev/zero of=testfile bs=1M count=1000 conv=fdatasync

# Test a typical Node.js workload (heavy IO)
# (Assuming you have a project in your home directory)
cd ~/your-project
time yarn install
```

## 5. Using this Lima from Podman on another Mac
To use this performance-optimized Lima instance from a Podman client on a different Mac:

### A. On the "Server" Mac (where Lima is running):
1. Ensure the Lima instance is running.
2. Find the SSH port for the instance:
   ```bash
   limactl list fast --format '{{.SSHLocalPort}}'
   ```
3. Expose the Podman socket via SSH. Lima by default listens on localhost. You may need to use an SSH tunnel or configure Lima to expose the socket on a reachable IP.

### B. On the "Client" Mac (Remote Podman):
1. Install Podman: `brew install podman`.
2. Create a remote connection to the Lima instance:
   ```bash
   podman system connection add remote-lima \
     ssh://<USER>@<SERVER_IP>:<SSH_PORT>/run/user/<UID>/podman/podman.sock \
     --identity ~/.ssh/lima
   ```
   *Note: You may need to copy the Lima private key from the server Mac (`~/.lima/fast/ssh.key`) to your client Mac.*

3. Set it as the default:
   ```bash
   podman system connection default remote-lima
   ```

4. Run podman commands:
   ```bash
   podman ps
   ```

## 6. How to Push the Branch
Since I cannot push directly to your remote repository without credentials, please run the following commands to push this branch to your fork:

```bash
# Add your fork as a remote (if not already added)
git remote add myfork https://github.com/ozkanpakdil/lima.git

# Push the branch
git push myfork fast-io-optimization
```
