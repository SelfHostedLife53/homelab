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
