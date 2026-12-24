# docker-full-os

Docker Compose configurations for running full macOS and Windows virtual machines inside Docker containers with KVM hardware acceleration, using `dockurr/macos` and `dockurr/windows`.

## Available Configurations

| Compose File | OS | Image | Default Resources | Ports (localhost only) | Storage Directory |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `docker-compose-osx15.yml` | macOS 15 | `dockurr/macos` | 4 CPU, 8 GB RAM, 64 GB Disk | `8006` (Web), `5900` (VNC) | `./macos-storage` |
| `docker-compose-win10.yml` | Windows 10 | `dockurr/windows` | 4 CPU, 4 GB RAM, 64 GB Disk | `8006` (Web), `3389` (RDP) | `./win10-storage` |
| `docker-compose-win7.yml` | Windows 7 Ultimate (`7u`) | `dockurr/windows` | 4 CPU, 4 GB RAM, 64 GB Disk | `8006` (Web), `3389` (RDP) | `./win7-storage` |

## Prerequisites

- Linux host with KVM virtualization enabled (`/dev/kvm`)
- TUN/TAP kernel support (`/dev/net/tun`)
- Docker and Docker Compose v2 (`docker compose`)
- Sufficient free disk space for the configured `DISK_SIZE` (64 GB per VM by default) and installer downloads

## Usage

Start a VM using the `-f` flag with the desired Compose file:

```bash
# macOS 15
docker compose -f docker-compose-osx15.yml up -d

# Windows 10
docker compose -f docker-compose-win10.yml up -d

# Windows 7
docker compose -f docker-compose-win7.yml up -d
```

Check logs (useful during initial OS download and installation):

```bash
docker compose -f docker-compose-win10.yml logs -f
```

Stop a VM cleanly (all configs use `stop_grace_period: 2m` to allow graceful guest shutdown):

```bash
docker compose -f docker-compose-win10.yml down
```

## Accessing the VMs

All ports are bound to `127.0.0.1` so they are only accessible locally (use an SSH tunnel if connecting from a remote machine):

- **Browser Viewer**: Open `http://127.0.0.1:8006` in your browser.
- **VNC (macOS)**: Connect a VNC client to `127.0.0.1:5900`.
- **RDP (Windows)**: Connect an RDP client to `127.0.0.1:3389`.

## Storage and Shared Folder

- **Persistent Disks**: Each VM stores its virtual disk and installer files in its own directory (`./macos-storage`, `./win10-storage`, or `./win7-storage`), mounted at `/storage`.
- **Shared Folder**: `./shared` is mounted at `/shared` in every VM for exchanging files between the host and guests.
- Storage and shared directories are excluded from Git via `.gitignore`.

## Running Multiple VMs Simultaneously

Each Compose file binds `127.0.0.1:8006:8006` by default, and both Windows configurations bind `127.0.0.1:3389:3389`. To run more than one VM at the same time, update the host ports in the additional Compose file(s), for example:

```yaml
ports:
  - "127.0.0.1:8007:8006"
  - "127.0.0.1:3390:3389/tcp"
  - "127.0.0.1:3390:3389/udp"
```

## Customization

Edit the `environment` block in the corresponding Compose file to adjust `VERSION`, `RAM_SIZE`, `CPU_CORES`, or `DISK_SIZE`.
