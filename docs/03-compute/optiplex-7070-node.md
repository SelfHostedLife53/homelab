# OptiPlex 7070 Node

The Dell OptiPlex 7070 Tiny is the **network-services host**: almost everything the rest of the lab depends on runs here. Hardware details: [Hardware Inventory](../01-hardware/hardware-inventory.md#optiplex-7070-tiny).

## Guests

| ID | Name | Type | vCPU | RAM | Disk | IP | Start order | Note |
|---|---|---|---|---|---|---|---|---|
| 101 | pihole | LXC | 1 | 1 GB | 8 GB | `<PIHOLE_IP>` | 1 | Pi-hole |
| 102 | npm | LXC (Docker) | 1 | 1 GB | 8 GB | `<NPM_IP>` | 2 | Nginx Proxy Manager |
| 103 | uptime-kuma | LXC (Docker) | 1 | 512 MB | 4 GB | `<KUMA_IP>` | 3 | Uptime Kuma |
| 104 | homepage | LXC (Docker) | 1 | 512 MB | 4 GB | `<HOMEPAGE_IP>` | 3 | Homepage Dashboard |
| 105 | authentik | LXC (Docker) or VM | 2 | 2–3 GB | 16 GB | `<AUTHENTIK_IP>` | 3 | Authentik |
| host | tailscale | on the host | | | | | n/a | Tailscale subnet router |
| host | glances | on the host | | | | `:61208` | n/a | Glances |

> [!NOTE]
> IDs above are the documented plan. Confirm with `pct list` / `qm list` and correct this table if they differ.

**RAM budget:** about 6–8 GB used of 32 GB, leaving plenty of headroom for experiments or a monitoring VM (Prometheus/Grafana) later.

## Role in the lab
- Hosts DNS (Pi-hole); if this node is down, the network has no DNS until a second Pi-hole exists on the ProDesk.
- Hosts the proxy, monitoring and SSO.
- Runs the Tailscale subnet router on the host itself.

## Setup summary
1. BIOS: VT-x/VT-d on, AC Recovery = Power On, SATA = AHCI.
2. Install Proxmox ([Proxmox VE](proxmox-ve.md#install)) with hostname `pve1.home.arpa` and `<OPTIPLEX_IP>`.
3. Post-install repos and updates, install the root CA.
4. Create guests in start order: Pi-hole → NPM → the rest.
5. Install Tailscale on the host (Tailscale).
6. Install Glances as a service (Glances).
7. Apply the NIC fix below.
8. Add the backup job (Backups and Recovery).

## Planned upgrades
- 2.5" SATA SSD in the free bay for logs/metrics (Loki/Prometheus) so they do not wear the boot NVMe.
- Second Pi-hole on the ProDesk Node for DNS redundancy.
