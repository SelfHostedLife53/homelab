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
