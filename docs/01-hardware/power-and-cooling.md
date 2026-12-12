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
