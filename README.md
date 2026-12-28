# Homelab

Build log and documentation for my homelab: a 10-inch rack, UniFi networking, Proxmox on mini PCs, Pi-hole, a reverse proxy with a private CA, Tailscale, TrueNAS with a media stack, Nextcloud, Authentik SSO, monitoring on a rack touchscreen, and a self-hosted LLM on a Mac Studio.

Started 2026-12-07. New progress lands most days; see the [build log](BUILD-LOG.md).

## Contents

### Hardware

- [Cabling and Patch Panel](docs/01-hardware/cabling-and-patch-panel.md)
- [Hardware Inventory](docs/01-hardware/hardware-inventory.md)
- [Power and Cooling](docs/01-hardware/power-and-cooling.md)
- [Rack Build](docs/01-hardware/rack-build.md)

### Network

- [Pi-hole](docs/02-network/pi-hole.md)
- [UniFi Network](docs/02-network/unifi-network.md)

### Compute

- [OptiPlex 7070 Node](docs/03-compute/optiplex-7070-node.md)
- [Proxmox VE](docs/03-compute/proxmox-ve.md)

## Conventions

- Internal names use `home.arpa` (RFC 8375), resolved by Pi-hole.
- Values that are still being recorded from the live system are marked `TODO`.
- No secrets are stored in this repository.
