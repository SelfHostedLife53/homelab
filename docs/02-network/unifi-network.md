# UniFi Network

The Ubiquiti UniFi ecosystem is the network's backbone: routing, firewall, DHCP, switching and Wi-Fi. The lab's guiding rule: **self-host a service only where UniFi lacks it or does it worse.** That is why DNS filtering (Pi-hole), reverse proxying (Nginx Proxy Manager) and remote access (Tailscale) are self-hosted, while DHCP, the firewall and speed tests stay on UniFi.

## What each piece does

| Component | Job |
|---|---|
| Gateway | Routes between the internet and the LAN, NAT, firewall, **DHCP server**, hosts the **UniFi Network application** (the controller) |
| Switch | Connects wired devices; supplies **PoE** to the AP; carries VLAN tags |
| Access point | Broadcasts Wi-Fi SSIDs; each SSID can map to a VLAN |
| UniFi Network app | Single pane for config, stats, firmware, client list |

## How it works

### Adoption
UniFi devices are managed by the Network application. A new device boots in a *factory default* state, finds the controller (via Layer 2 discovery on the same subnet, or a `set-inform` URL), and is **adopted**. From then on the controller pushes its config; changing settings on the device directly is pointless because the controller will overwrite them.

### DHCP and DNS hand-off
When a client joins, the gateway's DHCP server gives it: an IP, the subnet mask, the default gateway, and **DNS servers**. In this lab the DHCP DNS option points to `<PIHOLE_IP>` **only**, so every client asks Pi-hole for names. See Pi-hole.

### VLANs (planned layout)
A VLAN splits one physical network into isolated broadcast domains. Traffic between VLANs has to pass through the gateway, where firewall rules decide what is allowed.

| VLAN | ID | Purpose | Can reach |
|---|---|---|---|
| Default | 1 | Trusted clients | Everything |
| Management | TODO | Proxmox, TrueNAS, switch, NPM admin UIs | Internet for updates |
| Servers | TODO (optional) | Service IPs | Internet |
| IoT | TODO | TVs, smart devices | Internet + DNS to Pi-hole only |
| Guest | TODO | Visitors | Internet only |

> [!IMPORTANT]
> Whatever the VLAN layout, **every VLAN must be allowed to reach `<PIHOLE_IP>` on port 53 (TCP and UDP)**. Blocking DNS between VLANs is the most common reason a new VLAN "has no internet".
