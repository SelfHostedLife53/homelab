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

## Setup

### 1. Gateway and controller
1. Connect the gateway's WAN port to the modem/ONT, and a laptop to a LAN port.
2. Open `https://192.168.1.1` (or use the UniFi app) and run the setup wizard. Sign in with a UI account or create a local admin.
3. Update firmware first: *UniFi Devices* → select gateway → *Update*.
4. Settings → System → enable **auto-backups** (weekly, keep 30).

### 2. Switch and AP
1. Connect the switch to a gateway LAN port; connect the AP to a **PoE** port on the switch.
2. They appear in *UniFi Devices* as *Pending Adoption*. Click **Adopt**.
3. Update firmware on each.
4. Name every switch port to match [Cabling and Patch Panel](../01-hardware/cabling-and-patch-panel.md#port-map).

### 3. Fixed IPs for servers
For every server in IP and DNS Inventory: *Client Devices* → click the device → settings (gear) → **Fixed IP Address** → enter the address → Apply. The client keeps that address forever, even after a reboot.

> [!TIP]
> Keep fixed IPs **outside** the DHCP pool (for example servers on `.2–.99`, pool on `.100–.250`) so a fixed address is never handed to someone else.

### 4. Point DHCP DNS at Pi-hole
Settings → Networks → *Default* → DHCP → **DNS Server**: turn off *Auto*, enter `<PIHOLE_IP>` (and `<PIHOLE2_IP>` once the second Pi-hole exists). Repeat on each VLAN.

Also:
- Turn **off** UniFi *Ad Blocking* and *Content Filtering* on networks that use Pi-hole; two filters fighting makes problems hard to diagnose.
- IPv6: if the ISP provides IPv6, either set the IPv6 DNS (RDNSS) to Pi-hole's IPv6 address, or clients will quietly use the ISP's IPv6 DNS and bypass Pi-hole.

### 5. Wi-Fi
Settings → WiFi → Create: WPA2/WPA3, a strong passphrase (stored in the password manager), map the SSID to the right network/VLAN. Use a separate SSID for IoT.

### 6. VLAN trunk to Proxmox (when VLANs are enabled)
Ports → the OptiPlex's port → *Port Profile*/*Native VLAN* = Management, *Tagged VLANs* = Allow All (or the specific server VLANs). The Proxmox bridge must be VLAN-aware; see Proxmox VE.

## Maintenance
- Firmware: review release notes, then update gateway last (it drops the network briefly).
- Check *Insights* → *Client Devices* weekly for unknown devices.
- Download a manual backup (Settings → System → Backups) before every major change.

## Troubleshooting

### Device stuck in "Adopting" or shows "Adoption Failed"
**Cause:** the device cannot reach the controller's inform URL, usually because it is on a different subnet/VLAN or has old controller details.
**Fix:**
1. SSH to the device (default credentials `ubnt`/`ubnt` after a factory reset).
2. `set-inform http://<GATEWAY_IP>:8080/inform`
3. Click *Adopt* in the UI again, then repeat `set-inform` once more if it sits at *Provisioning*.
4. If still stuck: factory reset (hold the reset button about 10 s) and adopt again.

### A device shows "Disconnected" or "Heartbeat Missed"
**Check:** is it powered (PoE budget)? Is the uplink cable fine? Is the port profile still on the right VLAN?
**Fix:** power-cycle the port from the controller (Ports → port → *Power Cycle* for PoE devices).

### Clients get an IP but "no internet"; websites will not load by name
**Cause:** DNS. Almost always Pi-hole is down, or the VLAN cannot reach it.
**Check:** `nslookup google.com <PIHOLE_IP>` from the client. If that times out, Pi-hole is down or blocked. If `ping 1.1.1.1` works but names do not, it is DNS for certain.
**Fix:** see Pi-hole. Emergency workaround: temporarily set the DHCP DNS to `1.1.1.1` and renew leases.

### Some ads still get through / Pi-hole shows few queries from a client
**Cause:** the client is using IPv6 DNS from the ISP, a hard-coded DNS (Chromecast, some smart TVs use `8.8.8.8`), or DNS-over-HTTPS in the browser.
**Fix:** set IPv6 DNS to Pi-hole or disable IPv6 on that network; add a firewall rule (or a UniFi NAT rule) that redirects outbound port 53 to Pi-hole; turn off *Secure DNS* in the browser.

### Server got a different IP after a reboot
**Cause:** no fixed IP, or the MAC changed (a new NIC, a VM with a new MAC).
**Fix:** set the Fixed IP again on the right client entry. For Proxmox guests, keep the MAC in the guest's network config the same when re-creating it.

### New VLAN has no internet
**Check in order:** DHCP enabled on that network? DNS set to Pi-hole? Firewall rule allows the VLAN to reach Pi-hole on 53? Pi-hole is set to answer non-local subnets (Pi-hole → Settings → DNS → *Interface settings* → *Permit all origins*, or list the subnet)?

### Speed is far below the ISP plan
**Check:** the UniFi built-in speed test (gateway); if that is fine, test a wired client; if wired is fine, it is Wi-Fi (channel width, interference, AP placement).

## Related
- Pi-hole · [Cabling and Patch Panel](../01-hardware/cabling-and-patch-panel.md) · Proxmox VE · IP and DNS Inventory · Security Baseline
