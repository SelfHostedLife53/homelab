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
