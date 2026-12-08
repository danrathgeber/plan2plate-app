# Plan 2 Plate logo (December 2026)

The mark is a place setting: a green plate with a check mark, a fork on the left and a knife on the right.
In the name it takes the place of the "2": **PLAN [plate] PLATE**.

## Colours
| Use | Hex |
|---|---|
| Brand green (the only green in the logo) | `#27BD5C` |
| Ink (near-black) | `#17241C` |
| White | `#FFFFFF` |

Font: **Oswald SemiBold** (Google Fonts). In these files the letters are outlines, so they look right without the font installed.

## Files
| File | Use |
|---|---|
| `p2p-logo-main.svg` / `.png` | Main logo on white or light backgrounds: PLAN black, PLATE green |
| `p2p-logo-on-green.svg` / `.png` | On the green brand colour (app header): PLAN white, white plate, PLATE black |
| `p2p-logo-on-dark.svg` / `.png` | On black or dark photos: PLAN white, PLATE green, white cutlery |
| `p2p-logo-stacked.svg` / `.png` | Square spaces (social profile, signage): mark above PLAN 2 PLATE, only the 2 in black |
| `p2p-mark.svg` / `.png` | The mark alone, on light backgrounds |
| `p2p-mark-white.svg` / `.png` | The mark alone, on green |
| `p2p-mark-on-dark.svg` / `.png` | The mark alone, on dark |
| `p2p-app-icon.svg`, `p2p-app-icon-1024/512/192.png` | App icon: white mark on a green rounded square |
| `p2p-app-icon-square.svg`, `apple-touch-icon-180.png` | iPhone and iPad home-screen icon (square corners: iOS rounds them) |
| `p2p-app-icon-maskable.svg`, `p2p-app-icon-maskable-512/192.png` | Android adaptive icon (full-bleed, mark in the safe zone) |
| `favicon-48.png`, `favicon-32.png` | Browser tab icon |
| `p2p-logo-sheet.png` | All versions on one page |

PNG files have transparent backgrounds, except the app icons.

## Rebuilding
`python3 tools/make_logo.py <oswald-latin-600-normal.woff>` writes the SVGs; `node tools/render_logo.js` exports the PNGs.
