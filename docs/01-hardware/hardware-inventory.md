# Hardware Inventory

Every physical device in the lab. Record serials and purchase dates here so warranty claims and resale are easy.

## Servers and compute

### OptiPlex 7070 Tiny
| Field | Value |
|---|---|
| Role | Proxmox VE host for Pi-hole, Nginx Proxy Manager, Tailscale subnet router, Uptime Kuma, Homepage Dashboard, Authentik |
| CPU | Intel Core i7-9700T (8 cores / 8 threads, 35 W TDP, VT-x and VT-d) |
| RAM | 32 GB DDR4 (2× SO-DIMM; max 64 GB) |
| Storage | 512 GB NVMe (boot + guests); one free 2.5" SATA bay (planned: SSD for logs) |
| NIC | Intel I219-LM 1 GbE (see the e1000e note in OptiPlex 7070 Node) |
| Rack position | Shelf, U7 |
| Serial / Service Tag | TODO |
| Notes | Service Tag gives warranty and driver lookup on dell.com/support |

### HP ProDesk
| Field | Value |
|---|---|
| Role | Proxmox VE host for Nextcloud (data stored locally) |
| Model | TODO (e.g. ProDesk 400/600 G-series Mini) |
| CPU / RAM / Storage | TODO |
| Rack position | Shelf, U8 |
| Serial | TODO |

### TrueNAS server
| Field | Value |
|---|---|
| Role | TrueNAS SCALE: pool `Stateless_Cinema`, media apps, Jellyfin |
| IP | 192.168.1.88 |
| Hardware | TODO (chassis, CPU, RAM, disks and their serials) |
| Disks | TODO: model, size, serial, bay for each disk. Needed when ZFS reports a failing disk by serial |

### Mac Studio
| Field | Value |
|---|---|
| Role | Orion LLM, TASE |
| Chip | Apple M2 Ultra |
| Memory | 128 GB unified |
| Storage | TODO |
| Network | Ethernet (LAN) + Tailscale (`mac-studio`) |

### Kiosk mini PC
| Field | Value |
|---|---|
| Role | Rack Kiosk: Firefox showing the Homepage Dashboard |
| OS | Ubuntu |
| Display | Rack-mounted mini touchscreen, 1280x720 |
| Model | TODO |

## Network

| Device | Model | Role | Notes |
|---|---|---|---|
| UniFi gateway | TODO | Routing, firewall, DHCP, runs the UniFi Network app | UniFi Network |
| UniFi switch(es) | TODO | Core switching, PoE for the AP | Record PoE budget |
| UniFi access point | TODO | Wi-Fi | PoE-powered from a switch |
| Keystone patch panel | 10", TODO ports | Permanent runs | [Cabling and Patch Panel](cabling-and-patch-panel.md) |

## Clients on the tailnet

| Device | Notes |
|---|---|
| MacBook Pro | Orion client |
| iPhone | Tailscale app, local CA profile installed |
| iPad Pro 12.9" (5th gen) | Tailscale app, local CA profile installed |
| Linux laptop | Needs `--accept-routes` (see Tailscale) |

## Rack elevation (as built)

| U | Device |
|---|---|
| 1 | Patch panel |
| 2 | UniFi switch |
| 3 | Brush panel / spacer |
| 4–5 | Touchscreen |
| 6 | Kiosk mini PC |
| 7 | OptiPlex 7070 Tiny |
| 8 | HP ProDesk |
| 9 | Vented blank |
| 10 | PDU |

Update this table if anything moves. It should always match the physical rack.

## Spares and consumables
- Spare Cat6 patch cables (0.5 ft, 1 ft)
- Keystone jacks, cage nuts, Velcro
- A USB stick with the current Proxmox VE ISO (see Proxmox VE)
- A USB stick with the TrueNAS SCALE ISO

## Related
- [Rack Build](rack-build.md) · IP and DNS Inventory · [Power and Cooling](power-and-cooling.md)
