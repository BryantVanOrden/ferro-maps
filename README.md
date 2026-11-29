# Ferro Glass offline maps

Prebuilt offline map packs (`.fgmap`) for the Ferro Glass app: offline routing (car and walking), ETA, turn-by-turn and place/address search with no signal.

- Download packs from the app (Maps tab -> Offline maps). The app reads `catalog.json` from this repo, checks each file's SHA-256 and swaps it in.
- Each release holds the packs built from one OpenStreetMap snapshot (via Geofabrik extracts).
- Combined packs route across state lines; single-state packs refuse trips that leave their area rather than detour.
- Catalog: https://raw.githubusercontent.com/BryantVanOrden/ferro-maps/main/catalog.json

## Packs (16, 2.58 GB total, release `osm-2026-11-28`)

| Pack | Area | Size | OSM data date | SHA-256 |
|---|---|---|---|---|
| [Arizona](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/arizona.fgmap) | AZ | 257 MB | 2026-11-27 | `ec8eb1f6f138` |
| [Arkansas](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/arkansas.fgmap) | AR | 112 MB | 2026-11-27 | `23feb35c5bb1` |
| [Colorado](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/colorado.fgmap) | CO | 257 MB | 2026-11-27 | `e5c20dec4040` |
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
| [Utah](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/utah.fgmap) | UT | 157 MB | 2026-11-27 | `cc70d75ab202` |
| [Wyoming](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/wyoming.fgmap) | WY | 55 MB | 2026-11-27 | `d4f5af5c2491` |
| [Arizona + Utah](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/arizona-utah.fgmap) |  | 417 MB | 2026-11-27 | `0a1cee022962` |

## License and attribution
Map data (c) OpenStreetMap contributors, available under the Open Database License (ODbL) 1.0: https://www.openstreetmap.org/copyright. The packs are a derived database and are distributed under the ODbL.
