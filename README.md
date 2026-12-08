# homelab-rack-3d

A 3D model of a 10" homelab rack in the browser. It is one `index.html` file using three.js from a CDN, so there is no build step.

**Live:** https://mirza42069.github.io/homelab-rack-3d/

The panel on the page lets you configure the setup and inspect the build:
- **Rack:** DeskPi RackMate T2 (12U) or T1 (8U)
- **IndiHome ONT:** in the rack (2U shelf) or wall-mounted
- **U7 Pro Wall:** on top of the rack (`UACC-U7-Pro-Wall-TS` aluminum table stand) or wall-mounted
- **Display toggles:** Cables (front slim Cat6A patch cords, rear trunk/fiber/power), Labels, and Dark/Light studio lighting
- **Camera presets:** Hero, Front, Rear (cuts away the back wall to show rear couplers, fiber rosette, and I/O ports), Patch & AP, and Orbit
- **Rack elevation:** the slot list is drawn to scale, so a 3U device is a 3U-tall row; hover or click a row to highlight it in 3D and fly the camera to it
- **Keyboard:** `1`–`4` camera presets, `C` cables, `L` labels, `T` theme, `O` orbit, `H` panel, `Esc` clear selection

## Layout (T2, 12U)

| U | Device | Size W×H×D (mm) |
|---|---|---|
| top | UniFi U7 Pro Wall on UACC-U7-Pro-Wall-TS stand | 103×150×36 (portrait) |
| 1 | 10" 12-port keystone patch panel + RJ45 keystone couplers | 1U |
| 2 | UniFi USW Lite 8 PoE (1U shelf) | 163.7×31.7×99.6 |
| 3 | UniFi Cloud Gateway Ultra (1U shelf) | 141.8×30×127.6 |
| 4–5 | IndiHome ONT, model TBD (2U shelf) | ~185×32×140 placeholder |
| 6–8 | Beelink ME Pro 2-bay (3U shelf) | 166×112×121 |
| 9–11 | spare | — |
| 12 | 1U power strip (suggested) | — |

## Clean cabling

The wall and room cable runs plug into the **back** of the RJ45 keystone couplers in the patch panel. Short patch cords, 15–30 cm and flat or slim Cat6, then run from the **front** of the patch panel to the switch directly below it. If a device moves, you only swap a short patch cord and never touch the long runs.

With the patch panel included, the T1 (8U) is completely full when the ONT is in the rack, and there is no room for a power strip. That is why the T2 is now the default.

Sizes come from vendor spec pages and retailer listings. To change a size, edit the `dims` array in `DEV` inside `index.html`. Check the DeskPi wiki for exact rack depth before buying.

Run it locally by opening `index.html` in a browser, or with `python -m http.server`.
