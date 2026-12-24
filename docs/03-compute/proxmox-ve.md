# Proxmox VE

Proxmox Virtual Environment is the hypervisor on both mini PCs. It runs **LXC containers** (lightweight, share the host kernel) and **KVM virtual machines** (full OS with their own kernel), all managed from a web UI on port 8006.

## Concepts

| Term | Meaning |
|---|---|
| **Node** | One physical Proxmox host (the OptiPlex 7070 Node, the ProDesk Node) |
| **LXC container (CT)** | Isolated Linux userspace sharing the host kernel. Tiny overhead; perfect for Pi-hole, NPM, Uptime Kuma. Managed with `pct`. |
| **VM** | Full virtual machine via KVM/QEMU. Needed for non-Linux OSes, or when a guest needs its own kernel. Managed with `qm`. |
| **Unprivileged CT** | Container root is mapped to an unprivileged UID on the host (100000+). Safer; the default. |
| **Storage** | `local` (directory: ISOs, templates, backups) and `local-lvm` (LVM-thin: guest disks) on a default install |
| **vmbr0** | The Linux bridge that connects guests to the physical NIC, like a virtual switch |
| **vzdump** | The built-in backup tool |
| **Datacenter** | Settings shared by every node (users, permissions, realms, backups, storage) |
| **GUID** | Each guest has a numeric ID (100, 101, ...) used in every CLI command |

## Install

1. Download the latest Proxmox VE ISO and write it to a USB stick (`dd`, balenaEtcher or Ventoy).
2. **BIOS first** (Dell: F2; HP: F10):
   - Enable **Intel Virtualization Technology (VT-x)** and **VT-d**
   - Disable **Secure Boot** if the installer will not boot (recent Proxmox versions support Secure Boot, but disabling it avoids surprises)
   - *AC Recovery* = Power On (see [Power and Cooling](../01-hardware/power-and-cooling.md))
   - SATA mode **AHCI** (not RAID)
3. Boot the USB (Dell: F12; HP: F9) → *Install Proxmox VE (Graphical)*.
4. Target disk: the NVMe; filesystem `ext4` (simple) or `ZFS RAID0` (snapshots, checksums; uses more RAM).
5. Country/time zone `America/Los_Angeles`; root password (password manager); email for alerts.
6. Network: management interface = the onboard NIC; **hostname as an FQDN** (for example `pve1.home.arpa`); static IP `<OPTIPLEX_IP>/24`, gateway `<GATEWAY_IP>`, DNS `<PIHOLE_IP>` (use `1.1.1.1` during the very first install if Pi-hole does not exist yet).
7. Reboot, remove the USB, browse to `https://<OPTIPLEX_IP>:8006`, log in as `root` with realm *Linux PAM*.

## Post-install

### Repositories (no subscription)
Node → **Updates → Repositories**:
1. Select the `enterprise` repository → **Disable** (and the Ceph enterprise one).
2. **Add** → *No-Subscription* → Add.
3. Node → Updates → **Refresh**, then **Upgrade** (opens a shell running `apt dist-upgrade`).

CLI equivalent: `apt update && apt full-upgrade -y`.

### Basics
```bash
apt install -y vim htop iftop lm-sensors ethtool curl
timedatectl            # confirm time zone and NTP
```

### Trust the local CA (needed for Authentik OIDC)
```bash
cp rootCA.crt /usr/local/share/ca-certificates/homelab-root.crt
update-ca-certificates
```

## Networking

Default `/etc/network/interfaces` (simplified):
```
auto lo
iface lo inet loopback

iface eno1 inet manual

auto vmbr0
iface vmbr0 inet static
    address <OPTIPLEX_IP>/24
    gateway <GATEWAY_IP>
    bridge-ports eno1
    bridge-stp off
    bridge-fd 0
```

### VLAN-aware bridge (for the planned VLANs)
Node → System → Network → `vmbr0` → tick **VLAN aware** → Apply Configuration. This adds:
```
    bridge-vlan-aware yes
    bridge-vids 2-4094
```
Then give a guest a VLAN by setting **VLAN Tag** on its network device (CT: Network tab; VM: Hardware → Network Device). The UniFi switch port must carry those VLANs tagged ([UniFi Network](../02-network/unifi-network.md#6-vlan-trunk-to-proxmox-when-vlans-are-enabled)).

> [!CAUTION]
> Network changes can lock you out. Make them from the **local console** (keyboard + monitor) or have a way back in. Proxmox applies network changes live with `ifreload -a`; a typo can drop the host off the network.

## Creating guests

### LXC container (most services)
```bash
pveam update
pveam available --section system | grep -E 'debian|ubuntu'
TPL=$(pveam available --section system | awk '/debian-12-standard/ {print $2}' | tail -1)
pveam download local "$TPL"

pct create <id> "local:vztmpl/$TPL" \
  --hostname <name> --cores 1 --memory 1024 --swap 512 \
  --rootfs local-lvm:8 \
  --net0 name=eth0,bridge=vmbr0,ip=<ip>/24,gw=<GATEWAY_IP> \
  --nameserver <PIHOLE_IP> --unprivileged 1 --features nesting=1 \
  --onboot 1
pct start <id>
pct enter <id>
```
`nesting=1` is required for Docker inside an LXC and for systemd in newer distros.

### VM
GUI → *Create VM*: upload the ISO to `local`, CPU type **host** (best performance, exposes AVX etc.), VirtIO SCSI single + `discard=on` + `iothread=1`, VirtIO network, install `qemu-guest-agent` inside the VM, and tick *QEMU Guest Agent* under Options.

### Common commands
| Task | LXC | VM |
|---|---|---|
| List | `pct list` | `qm list` |
| Start / stop | `pct start <id>` / `pct shutdown <id>` | `qm start <id>` / `qm shutdown <id>` |
| Shell / console | `pct enter <id>` | `qm terminal <id>` (serial) or noVNC |
| Config file | `/etc/pve/lxc/<id>.conf` | `/etc/pve/qemu-server/<id>.conf` |
| Resize disk | `pct resize <id> rootfs +4G` | `qm resize <id> scsi0 +10G` |
| Unlock | `pct unlock <id>` | `qm unlock <id>` |
| Snapshot | `pct snapshot <id> pre-upgrade` | `qm snapshot <id> pre-upgrade` |

## Storage

```bash
pvesm status              # all storages, usage
lvs                       # LVM-thin usage (Data% and Meta%)
df -h
```
- Add the TrueNAS NFS share for backups: Datacenter → Storage → Add → **NFS** → server `192.168.1.88`, export path, content *VZDump backup file*. See Backups and Recovery.
- Keep `local-lvm` below about 80% full. An LVM-thin pool that hits 100% can corrupt every guest on it.

## Two nodes: cluster or not?

With only two nodes a Proxmox cluster has a **quorum problem**: if one node is off, the other loses quorum (needs > 50% of votes) and refuses to start guests or change configs.

- **Not clustered** (simplest): manage each node at its own URL. Recommended unless you need live migration.
- **Clustered**: add a **QDevice** (a tiny third vote, for example on a Raspberry Pi or the kiosk PC) with `pvecm qdevice setup <ip>`. Emergency only: `pvecm expected 1` on the surviving node.

## Access control
- Keep `root@pam` for admin work, protected with a strong password and TOTP (Datacenter → Permissions → Two Factor).
- SSO via Authentik gives **read-only** access: the Authentik group maps to the Proxmox role **PVEAuditor** on path `/`.
- API token for the Homepage Dashboard widget: Datacenter → Permissions → API Tokens → user `homepage@pve`, privilege separation on, role PVEAuditor on `/`.

## Maintenance
| Task | How | When |
|---|---|---|
| Updates | Node → Updates → Refresh → Upgrade; reboot if a new kernel was installed | Monthly |
| Backups | Datacenter → Backup jobs (see Backups and Recovery) | Nightly |
| Check disks | `smartctl -a /dev/nvme0` | Monthly |
| Check thin pool | `lvs` | Monthly |
| Clean old kernels | `apt autoremove --purge` | After kernel upgrades |
