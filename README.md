# netportal-qcow2

NetPortal packaged as a bootable QCOW2 virtual appliance — a self-contained VM image that boots and starts NetPortal automatically, with no manual install step.

Built from the unmodified [`netportal-5.6.run`](https://github.com/nshelke23/net2.0) installer running against an Ubuntu 24.04 base image, then trimmed of build-only tooling, docs, unused daemons, and package-index cache. See the [Releases](../../releases) page for the image and its checksum.

## What's inside

- Ubuntu 24.04 LTS base
- NetPortal (FastAPI backend, Svelte frontend, Caddy reverse proxy)
- PostgreSQL 16
- QEMU/KVM (VM-backed lab nodes)
- Docker engine (container-backed lab nodes — demo images not pre-loaded; `docker pull`/`docker load` on first use)
- Dynamips (Cisco router emulation)
- Cisco IOL support (32-bit compat libraries)

## Getting started

Boot the image directly in QEMU/KVM:

```sh
qemu-system-x86_64 \
  -m 6144 -smp 4 -enable-kvm \
  -drive file=netportal-os-5.6-final.qcow2,if=virtio,format=qcow2 \
  -netdev user,id=net0,hostfwd=tcp::8080-:80 \
  -device virtio-net-pci,netdev=net0
```

Then browse to `http://localhost:8080/`.

**Default login**: `root` / `netportal` — change this after first login.

### Proxmox / other KVM-based hypervisors

Import the QCOW2 directly as a VM disk. Recommended minimums: 4 vCPU, 6GB RAM, disk grown as needed (virtual size is 30GB, actual usage grows from there).

### VMware (Workstation / ESXi)

QCOW2 isn't natively supported — convert it first:

```sh
qemu-img convert -O vmdk netportal-os-5.6-final.qcow2 netportal-os-5.6-final.vmdk
```

### Bare metal

Not supported by this image — QCOW2 is a virtual disk format, not installation media. A bare-metal installer is a separate, not-yet-built artifact.

## Verifying a download

```sh
sha256sum -c netportal-os-5.6-final.qcow2.sha256
```

## Size

The current release is ~800MB compressed (30GB virtual disk, grows as used). Demo container images are intentionally not bundled to keep the download small — see the release notes for what that trades off.
