# Rack Build

The lab lives in a **10-inch (half-width) rack**. It holds the network gear, the two Proxmox mini PCs, the patch panel and a rack-mounted mini touchscreen that shows the Homepage Dashboard.

## What a 10-inch rack is

- **Width**: 10-inch racks have a 10" mounting face (about 254 mm rail-to-rail outer width, roughly 222 mm usable between rails). Standard 19" gear does not fit; use 10" shelves, 10" patch panels and 10" PDUs.
- **Rack unit (U)**: 1U = 1.75 in (44.45 mm) of vertical space. Every rail hole pattern repeats every 1U as three holes.
- **Rails**: square-hole rails use **cage nuts**; round or threaded rails take screws directly. Most 10" mini racks use M6 cage nuts or M6 threaded holes. Check before buying screws.
- **Depth**: mini PCs like the OptiPlex 7070 Tiny (about 7.2 in deep) fit on a standard 10" shelf; check the rack's depth against the deepest device plus about 3 in for cables.

## Layout (top to bottom)

Plan the layout **before** screwing anything in. Rule of thumb: patching high, heavy low, heat away from the screen.

| U | Device | Why here |
|---|---|---|
| 1 | Patch panel (keystone, 10") | Front patching at eye level; runs go to the rear for cable management |
| 2 | UniFi switch | Short patch cables from the panel directly above |
| 3 | Brush panel or 1U spacer | Hides slack, keeps patch cables tidy |
| 4–5 | Rack-mounted mini touchscreen (1280x720) | Viewable height; keep it away from the hottest exhaust |
| 6 | Shelf: kiosk mini PC (Ubuntu) | Short HDMI/USB run to the touchscreen |
| 7 | Shelf: OptiPlex 7070 Tiny (Proxmox, network services) | |
| 8 | Shelf: HP ProDesk (Proxmox, Nextcloud) | |
| 9 | Shelf or vented blank | Airflow gap |
| 10 | PDU (power strip) | Power at the bottom, away from data cables |

> [!NOTE]
> Record the final as-built positions in Hardware Inventory so anyone (or future you) can find a device by its U number.

## Tools and parts

- Phillips #2 screwdriver, cage nut tool (or a flat screwdriver)
- M6 cage nuts and screws (buy extra; they disappear)
- Velcro straps (not zip ties; they are reusable and do not crush cables)
- Label maker
- Cable tester and punch-down tool for the patch panel (see Cabling and Patch Panel)
- Rubber feet or anti-vibration pads for the rack base

## Assembly steps

1. **Unbox and inventory.** Lay out every frame piece, rail, screw bag and panel. Check against the manual's parts list before starting. A missing side bracket is easier to find now than with half the rack built.
2. **Build the frame.** Attach the top and bottom plates to the four vertical rails. Leave screws finger-tight until all four rails are on, then tighten diagonally (like changing a tyre) so the frame stays square.
3. **Check it is square.** Measure both diagonals of the front face; they should match within a couple of millimetres. If not, loosen, push the long diagonal in, and re-tighten.
4. **Feet or casters.** Fit them now while the rack is light and empty.
5. **Mark the U positions.** Count rail holes from the top and mark each U boundary with a paint pen or a strip of tape so devices line up at the same height on both sides.
6. **Install cage nuts** (square-hole rails only). Hook one lip into the hole, compress with the tool, pop the other lip in. Nuts go on the **inside** of the rail, with the opening facing the device.
7. **Mount from the bottom up.** PDU first, then shelves, then the screen, switch and patch panel. Mounting bottom-up means you are never holding a device above one that is already installed.
8. **Shelves.** Use at least two screws per side. Put the mini PCs on the shelves with their exhaust facing the rear and secure them with Velcro straps through the shelf vents so they cannot slide out.
9. **Touchscreen.** Mount it on its bracket, then run the HDMI and the USB touch cable to the kiosk PC shelf before connecting power.
10. **Dress the cables.** Power down the right side (viewed from the rear), data down the left. Leave a small service loop on each cable so a shelf can be pulled forward without unplugging anything.
11. **Label everything.** Both ends of every cable, and each device's front with its hostname.
12. **Power on in order:** PDU → switch → gateway (if in the rack) → Proxmox nodes → kiosk. See Power and Cooling for the full start-up order.

## Verification checklist

- [ ] Frame is square (diagonals match)
- [ ] Rack does not wobble when a shelf is pushed
- [ ] Every device sits flat and is strapped down
- [ ] Nothing blocks a mini PC's intake or exhaust
- [ ] Patch cables reach without strain; no cable hangs across the front of the screen
- [ ] All cables labelled at both ends
- [ ] As-built layout recorded in Hardware Inventory

## Troubleshooting

### Screws will not line up on one side
**Cause:** the frame is racked (not square) or a cage nut is in the wrong hole.
**Fix:** count holes from the top on both rails again; U boundaries are where the hole spacing is widest. Loosen the frame, square it (step 3), re-tighten.

### Cage nut keeps spinning
**Cause:** the nut is not fully seated or is the wrong size (M5 in an M6 hole).
**Fix:** pull it out, check the size, re-seat it with the tool so both lips click in.

### The rack rocks on the floor
**Fix:** adjust the levelling feet, or add a thin rubber pad. A rocking rack slowly loosens patch cables.

### Mini PC overheats after racking
**Cause:** intake against a solid panel or another device's exhaust.
**Fix:** see Power and Cooling.

## Related
- Cabling and Patch Panel · Power and Cooling · Hardware Inventory · Rack Kiosk
