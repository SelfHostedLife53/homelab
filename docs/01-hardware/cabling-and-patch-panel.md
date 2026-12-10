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
