# Cabling and Patch Panel

Every permanent run in the rack terminates on a **keystone patch panel**, with the long runs going to the rear for cable management. Devices connect to the switch with short front patch cables, so a device can be swapped without touching the permanent wiring.

## How it works

```
Wall/room run ──> rear of keystone jack (punched down) ──> front of patch panel
                                                              │ short patch cable
                                                              ▼
                                                        UniFi switch port
```

- **Permanent link**: solid-core cable from the wall or device location to the back of a keystone jack. Solid core is stiffer and is meant to be punched down, not crimped and flexed.
- **Patch cable**: stranded, flexible, pre-made, 0.5–1 ft for in-rack jumps.
- **Keystone jack**: snaps into the panel; each one is a numbered port.

## Standards used

| Item | Choice | Why |
|---|---|---|
| Category | Cat6 (Cat6A for anything that may go 10GbE later) | 1 GbE now, 2.5/5 GbE headroom |
| Wiring standard | **T568B** at both ends | Matches almost every pre-made cable; never mix A and B on one run |
| Patch cable colours | Blue = servers, Yellow = uplinks, Green = APs (PoE), Red = management, Grey = everything else | Read the rack at a glance |
| Labels | Port number on the panel; `P<panel port> → SW<switch port>` on each patch cable | |

### T568B pin order

| Pin | Colour |
|---|---|
| 1 | White/Orange |
| 2 | Orange |
| 3 | White/Green |
| 4 | Blue |
| 5 | White/Blue |
| 6 | Green |
| 7 | White/Brown |
| 8 | Brown |

## Terminating a keystone jack (punch-down)

1. Strip about 1.5 in of jacket. Do not nick the conductors; test-bend them, and if a conductor snaps, cut back and strip again.
2. Cut off the rip cord and the plastic spline (Cat6).
3. Keep twists **as close to the termination as possible**, no more than 0.5 in untwisted. Untwisting is the number-one cause of failed Cat6 tests.
4. Lay each conductor into its slot following the jack's **B** colour code (printed on the jack).
5. Punch down with the cutting side of the blade facing **outward**, so the tool trims the excess.
6. Snap on the dust cap/strain relief, then clip the jack into the panel from the rear.
7. **Test** the run with a cable tester before dressing the cable (see below).

## Rear cable management

- Run permanent cables along the **left rear** rail and power along the **right rear** rail, so data and power do not run in parallel for long distances.
- Leave a **service loop** of about 1 ft behind the panel so a jack can be re-terminated without pulling a new cable.
- Bundle with Velcro every 6–8 in. Never cinch tight: crushing Cat6 changes its impedance.
- Respect the minimum bend radius (about 4× the cable diameter; roughly 1 in for Cat6).

## Port map

| Panel port | Goes to | Switch port | Cable colour | Notes |
|---|---|---|---|---|
| 1 | UniFi gateway LAN | TODO | Yellow | Uplink |
| 2 | OptiPlex 7070 Tiny | TODO | Blue | VLAN trunk if VLANs are enabled (see Proxmox VE) |
| 3 | HP ProDesk | TODO | Blue | |
| 4 | TrueNAS | TODO | Blue | |
| 5 | Kiosk mini PC | TODO | Grey | |
| 6 | UniFi AP | TODO | Green | PoE |
| 7 | Mac Studio | TODO | Blue | |
| 8 | Spare | | | |

Keep this table in sync with IP and DNS Inventory and the UniFi port names (UniFi → Devices → switch → Ports → click a port → name it).

## Testing

| Test | Tool | Pass |
|---|---|---|
| Wire map | Basic continuity tester | All 8 lights in sequence 1–8 on both units |
| Link speed | Plug in a laptop, check `ethtool eth0` (Linux) or *Network* details (macOS) | 1000 Mb/s full duplex (or faster) |
| Real throughput | `iperf3 -s` on one host, `iperf3 -c <host>` on another | ~940 Mbit/s on gigabit |

## Troubleshooting

### Tester shows lights out of order (e.g. 3 and 6 swapped)
**Cause:** a split pair or T568A at one end and T568B at the other.
**Fix:** re-terminate the end that does not match the jack's B colour code.

### One light never comes on
**Cause:** a conductor not fully seated in the IDC slot, or a broken conductor.
**Fix:** re-punch that conductor. If it still fails, cut the jack off and re-terminate.

### Link negotiates at 100 Mb/s instead of 1 Gb/s
**Cause:** gigabit needs all four pairs; 100 Mb/s works on two. A bad brown or blue pair is the usual culprit.
**Check:** `ethtool eno1 | grep -E 'Speed|Duplex'` on the Proxmox host, or the port speed in UniFi → Devices → switch → Ports.
**Fix:** test the run, re-terminate, replace the patch cable.

### Link flaps (up/down) in the UniFi logs
**Cause:** marginal termination, a crushed cable, or a bad patch cable.
**Fix:** swap the patch cable first (cheapest), then test the permanent link. Check the switch port's error counters in UniFi.

### iperf3 shows far less than ~940 Mbit/s on gigabit
**Cause:** duplex mismatch, too many untwisted inches at a jack, or the host's NIC (see OptiPlex 7070 Node for the Intel e1000e hang issue).

## Related
- [Rack Build](rack-build.md) · UniFi Network · Hardware Inventory
