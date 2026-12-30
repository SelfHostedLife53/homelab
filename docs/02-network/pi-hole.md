# Pi-hole

Pi-hole is the **only DNS server** for every device in the lab and on the home network. It blocks ad and tracker domains, answers the local `home.arpa` names, and forwards everything else upstream.

## What it does
- **DNS sinkhole**: when a device asks for a domain on a blocklist, Pi-hole answers `0.0.0.0` (or NXDOMAIN), so the ad never loads.
- **Local DNS**: answers `*.home.arpa` with the IP of Nginx Proxy Manager so friendly names work everywhere (see Local DNS).
- **Query log**: shows what every device is looking up, which makes it the first stop when debugging any "can't reach X" problem.
- **Split DNS target for Tailscale**: remote devices send `home.arpa` lookups to Pi-hole through the subnet router (see Tailscale).

## How it works

```
Client ──DNS query──> Pi-hole (FTL engine, built on dnsmasq)
                         │
                         ├─ on a blocklist? ──> answer 0.0.0.0 (blocked)
                         ├─ local record / home.arpa? ──> answer from local config
                         ├─ in cache? ──> answer from cache
                         └─ else ──> forward to upstream resolver ──> cache ──> answer
```

- **FTL** (Faster Than Light) is Pi-hole's DNS engine. In Pi-hole v6 it also serves the web interface and the REST API, so there is no separate lighttpd/PHP.
- **Gravity** is the compiled blocklist database (`/etc/pihole/gravity.db`), rebuilt from your adlists by `pihole -g`.
- **Configuration (v6)**: one file, `/etc/pihole/pihole.toml`. Edit it via the web UI (Settings, with *Expert* mode on) or `pihole-FTL --config <key> <value>`.

## Where it runs
Unprivileged Debian LXC on the [OptiPlex 7070 Node](../03-compute/optiplex-7070-node.md): 1 vCPU, 512 MB–1 GB RAM, 4–8 GB disk. Start order **1** with a short startup delay so it is the first guest up.

## Setup

### 1. Create the container (Proxmox shell on the OptiPlex)
```bash
pveam update
TPL=$(pveam available --section system | awk '/debian-12-standard/ {print $2}' | tail -1)
pveam download local "$TPL"

pct create 101 "local:vztmpl/$TPL" \
  --hostname pihole --cores 1 --memory 1024 --swap 512 \
  --rootfs local-lvm:8 \
  --net0 name=eth0,bridge=vmbr0,ip=<PIHOLE_IP>/24,gw=<GATEWAY_IP> \
  --nameserver 1.1.1.1 --unprivileged 1 --features nesting=1 \
  --onboot 1 --startup order=1,up=30
pct start 101
pct enter 101
```
> The container uses `1.1.1.1` for its **own** lookups so Pi-hole never depends on itself to install or update.

### 2. Install Pi-hole
```bash
apt update && apt full-upgrade -y && apt install -y curl
curl -sSL https://install.pi-hole.net | bash
```
Installer choices: interface `eth0`, any upstream (changed later), install the web interface, log queries, privacy level 0 (show everything).

### 3. Set the admin password
```bash
pihole setpassword
```
Store it in the password manager.

### 4. Upstream DNS
Settings → DNS → choose upstreams (for example Quad9 `9.9.9.9` and Cloudflare `1.1.1.1`), or run Unbound locally for fully recursive resolution (see *Optional: Unbound* below).

### 5. Let other subnets and the tailnet use it
Settings → DNS → *Interface settings*:
- **Allow only local requests** works when every client is on `192.168.1.0/24`. Tailscale subnet-routed queries arrive with the subnet router's LAN IP (source NAT is on by default), so they count as local.
- Choose **Permit all origins** only if VLANs or other subnets query it directly **and** port 53 is not reachable from the internet (it is not; the UniFi gateway does not forward it).

### 6. Point the network at it
In UniFi, set the DHCP DNS server to `<PIHOLE_IP>` only (see [UniFi Network](unifi-network.md#4-point-dhcp-dns-at-pi-hole)). Renew leases on clients, or wait for them to renew.

### 7. Local DNS for home.arpa
See Local DNS for the wildcard and the direct records.

### 8. Blocklists
Adlists → add lists (start conservative: the default StevenBlack list plus one or two more). Then:
```bash
pihole -g      # rebuild gravity
```

### Optional: Unbound (recursive resolver)
Unbound resolves names by walking from the root servers itself instead of trusting Google/Cloudflare/Quad9.
```bash
apt install -y unbound
# /etc/unbound/unbound.conf.d/pi-hole.conf: listen on 127.0.0.1 port 5335 (see docs.pi-hole.net/guides/dns/unbound)
systemctl restart unbound
dig pi-hole.net @127.0.0.1 -p 5335      # should return an A record
```
Then set Pi-hole's only upstream to `127.0.0.1#5335`.

## High availability (recommended)
Pi-hole is a single point of failure: if it stops, every device on the network loses name resolution.
1. Run a second Pi-hole on **different hardware** (the ProDesk Node) at `<PIHOLE2_IP>`.
2. Keep them in sync with **nebula-sync** (works with Pi-hole v6's API) running as a small container on either node.
3. Hand out both addresses in UniFi DHCP.

## Maintenance
| Task | Command | When |
|---|---|---|
| Update Pi-hole | `pihole -up` | Monthly, after reading release notes |
| Update the OS | `apt update && apt full-upgrade` | Monthly |
| Update gravity | `pihole -g` (also runs weekly automatically) | Weekly |
| Backup config | Settings → Teleporter → Export | Before every change, and monthly |
| Status | `pihole status` | Any time |
