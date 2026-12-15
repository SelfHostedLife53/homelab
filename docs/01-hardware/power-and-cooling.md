# Power and Cooling

## Power path

```
Wall outlet ──> UPS (planned) ──> 10" PDU ──> OptiPlex, ProDesk, switch, kiosk, screen
                                      └──> PoE from the switch ──> UniFi AP
```

## Power budget

Mini PCs are efficient, which is why they make good homelab nodes. Measure real numbers with a plug-in watt meter and record them here.

| Device | Idle (W) | Load (W) | Measured? |
|---|---|---|---|
| OptiPlex 7070 Tiny (i7-9700T, 35 W TDP CPU) | ~10–15 | ~45–65 | TODO |
| HP ProDesk mini | ~8–15 | ~35–65 | TODO |
| UniFi switch (incl. PoE to AP) | TODO | TODO | TODO |
| UniFi AP (PoE) | ~5 | ~13 | from switch PoE stats |
| Kiosk mini PC + touchscreen | TODO | TODO | TODO |
| TrueNAS (with disks) | TODO | TODO | TODO |
| **Total** | | | |

> [!TIP]
> UniFi shows live PoE draw per port: Devices → switch → Ports → *PoE* column. Keep total PoE under about 80% of the switch's PoE budget.

## UPS plan

A UPS protects against short outages and, more importantly, gives the servers time to **shut down cleanly** so ZFS and databases are not interrupted mid-write.

- Size: total load × 1.25 headroom; a 600–900 VA line-interactive unit covers a mini-PC lab.
- Connect the UPS's USB to the machine that will run **NUT** (Network UPS Tools), ideally TrueNAS (System → Services → UPS) acting as the NUT server.
- Other machines (Proxmox nodes) run `nut-client` and shut down when TrueNAS signals low battery.
- Shutdown order: VMs/containers → Proxmox nodes → TrueNAS last.

## Start-up order after a power cut

1. Gateway and switch (network first, so DHCP is ready)
2. TrueNAS (storage before anything that mounts it)
3. OptiPlex 7070 Node (Pi-hole must be up before clients need DNS)
4. ProDesk Node
5. Kiosk, Mac Studio

Set this up so it happens automatically:
- **BIOS**: set *AC Recovery* / *After Power Loss* to **Power On** on every mini PC (Dell: BIOS → Power Management → AC Recovery → Power On; HP: Advanced → Power-On Options → After Power Loss → Power On).
- **Proxmox**: on each guest, Options → *Start at boot* = Yes, and *Start/Shutdown order* (Pi-hole = 1, proxy = 2, everything else after). Use *Startup delay* on Pi-hole so the network is up first.

## Cooling and airflow

- Mini PCs pull air in the front and exhaust out the back. Never block the rear.
- Keep at least a 1U gap above the hottest device.
- Do not mount the touchscreen directly above a mini PC's exhaust if the rack is enclosed.
- Target temperatures: CPU idle under 50 °C, sustained load under 85 °C; NVMe under 70 °C.

### Checking temperatures

```bash
# Proxmox hosts
apt install lm-sensors
sensors                       # CPU package and core temps
smartctl -a /dev/nvme0 | grep -i temp   # NVMe temperature
```

Glances shows sensor data on the Homepage Dashboard, and Uptime Kuma can alert on it via a push monitor.

## Troubleshooting

### A node did not come back after a power cut
**Cause:** BIOS *AC Recovery* is set to *Off* or *Last State*.
**Fix:** set it to *Power On* (see above). Check Proxmox guests have *Start at boot* enabled.

### Everything came back but nothing resolves names
**Cause:** clients came up before Pi-hole and cached failures, or Pi-hole's container is not set to start at boot.
**Fix:** start the Pi-hole container, then on clients renew DHCP or flush DNS (`sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder` on macOS, `resolvectl flush-caches` on Linux). Set Pi-hole's start order to 1. See Pi-hole.

### CPU throttling / fans loud on the OptiPlex
**Cause:** dust, a dried-out thermal paste, or a blocked exhaust.
**Check:** `sensors`; `cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_cur_freq` while under load.
**Fix:** clean with compressed air, re-paste if the unit is old, and check the rear clearance.

### PoE AP keeps rebooting
**Cause:** switch PoE budget exceeded, or a marginal cable causing PoE renegotiation.
**Fix:** check PoE draw in UniFi, try a different port or cable.

## Related
- [Rack Build](rack-build.md) · Hardware Inventory · Backups and Recovery
