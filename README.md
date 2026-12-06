# homelab-rack-3d

A 3D model of a 10" homelab rack in the browser. It is one `index.html` file using three.js from a CDN, so there is no build step.

**Live:** https://mirza42069.github.io/homelab-rack-3d/

The panel on the page has three switches:
- Rack: DeskPi RackMate T1 (8U) or T2 (12U)
- IndiHome ONT: in the rack or on the wall
- U7 Pro Wall: on top of the rack (table stand) or on the wall

## Layout (T1, 8U)

| U | Device | Size W×H×D (mm) |
|---|---|---|
| top | UniFi U7 Pro Wall on UACC-U7-Pro-Wall-TS stand | 103×150×36 (portrait) |
| 1 | UniFi Cloud Gateway Ultra (1U shelf) | 141.8×30×127.6 |
| 2 | UniFi USW Lite 8 PoE (1U shelf) | 163.7×31.7×99.6 |
| 3–4 | IndiHome ONT, model TBD (2U shelf) | ~185×32×140 placeholder |
| 5–7 | Beelink ME Pro (3U shelf) | 166×112×121 |
| 8 | 1U power strip (suggested) | — |

The T1 is full when the ONT sits in the rack. Moving the ONT to the wall frees 2U, and the T2 leaves 4U spare for later.

Sizes come from vendor spec pages and retailer listings. To change a size, edit the `dims` array in `DEV` inside `index.html`. Check the DeskPi wiki for exact rack depth before buying.

Run it locally by opening `index.html` in a browser, or with `npx serve`.
