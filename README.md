# Ferro Glass offline maps

Prebuilt offline map packs (`.fgmap`) for the Ferro Glass app: offline routing (car and walking), ETA, turn-by-turn and place/address search with no signal.

- Download packs from the app (Maps tab -> Offline maps). The app reads `catalog.json` from this repo, checks each file's SHA-256 and swaps it in.
- Each release holds the packs built from one OpenStreetMap snapshot (via Geofabrik extracts).
- Combined packs route across state lines; single-state packs refuse trips that leave their area rather than detour.
- Catalog: https://raw.githubusercontent.com/BryantVanOrden/ferro-maps/main/catalog.json

## Packs (27, 9.98 GB total, release `osm-2026-11-28`)

| Pack | Area | Size | OSM data date | SHA-256 |
|---|---|---|---|---|
| [Alabama](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/alabama.fgmap) | AL | 145 MB | 2026-11-27 | `28b23471d2f6` |
| [Arizona](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/arizona.fgmap) | AZ | 257 MB | 2026-11-27 | `ec8eb1f6f138` |
| [Arkansas](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/arkansas.fgmap) | AR | 112 MB | 2026-11-27 | `23feb35c5bb1` |
| [California](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/california.fgmap) | CA | 863 MB | 2026-11-27 | `9e72a6cbb523` |
| [Colorado](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/colorado.fgmap) | CO | 257 MB | 2026-11-27 | `e5c20dec4040` |
| [Florida](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/florida.fgmap) | FL | 548 MB | 2026-11-27 | `060b5e36cf56` |
| [Georgia](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/georgia.fgmap) | GA | 273 MB | 2026-11-27 | `b84601d5055c` |
| [Idaho](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/idaho.fgmap) | ID | 115 MB | 2026-11-27 | `95026f3fe393` |
| [Kansas](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/kansas.fgmap) | KS | 145 MB | 2026-11-27 | `942b4bc928cd` |
| [Louisiana](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/louisiana.fgmap) | LA | 110 MB | 2026-11-27 | `9a3d246a65ab` |
| [Mississippi](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/mississippi.fgmap) | MS | 86 MB | 2026-11-27 | `c21bc88ada7f` |
| [Missouri](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/missouri.fgmap) | MO | 239 MB | 2026-11-27 | `859715808634` |
| [Nebraska](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/nebraska.fgmap) | NE | 92 MB | 2026-11-27 | `f739f7c7cb68` |
| [Nevada](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/nevada.fgmap) | NV | 107 MB | 2026-11-27 | `405a0576f44c` |
| [New Mexico](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/new-mexico.fgmap) | NM | 104 MB | 2026-11-27 | `183465bc9fa6` |
| [Oklahoma](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/oklahoma.fgmap) | OK | 143 MB | 2026-11-27 | `81bb6dded2a7` |
| [Tennessee](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/tennessee.fgmap) | TN | 181 MB | 2026-11-27 | `9cfa67f56910` |
| [Texas](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/texas.fgmap) | TX | 787 MB | 2026-11-27 | `139eac63acaa` |
| [Utah](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/utah.fgmap) | UT | 157 MB | 2026-11-27 | `cc70d75ab202` |
| [Wyoming](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/wyoming.fgmap) | WY | 55 MB | 2026-11-27 | `d4f5af5c2491` |
| [Arizona + Utah](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/arizona-utah.fgmap) |  | 417 MB | 2026-11-27 | `0a1cee022962` |
| [Gulf Coast (LA, MS, AL, FL)](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/gulf-coast.fgmap) | LA, MS, AL, FL | 898 MB | 2026-11-27 | `07e41a695aad` |
| [Nevada + California](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/nevada-california.fgmap) | NV, CA | 973 MB | 2026-11-27 | `fce42ae9d0a3` |
| [Plains (NE, KS, MO, OK)](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/plains.fgmap) | NE, KS, MO, OK | 628 MB | 2026-11-27 | `f636eef8f6b0` |
| [Rockies (CO, WY, ID)](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/rockies.fgmap) | CO, WY, ID | 430 MB | 2026-11-27 | `31a4444bf51b` |
| [South Central (TX, OK, AR, LA)](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/south-central.fgmap) | TX, OK, AR, LA | 1163 MB | 2026-11-27 | `b60834f24b4f` |
| [Southeast (GA, AL, TN, MS)](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/southeast.fgmap) | GA, AL, TN, MS | 694 MB | 2026-11-27 | `8f2fe7ffb466` |

## License and attribution
Map data (c) OpenStreetMap contributors, available under the Open Database License (ODbL) 1.0: https://www.openstreetmap.org/copyright. The packs are a derived database and are distributed under the ODbL.
