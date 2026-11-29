# Ferro Glass offline maps

Prebuilt offline map packs (`.fgmap`) for the Ferro Glass app: offline routing (car and walking), ETA, turn-by-turn and place/address search with no signal.

- Download packs from the app (Maps tab -> Offline maps). The app reads `catalog.json` from this repo, checks each file's SHA-256 and swaps it in.
- Each release holds the packs built from one OpenStreetMap snapshot (via Geofabrik extracts).
- Combined packs route across state lines; single-state packs refuse trips that leave their area rather than detour.
- Catalog: https://raw.githubusercontent.com/BryantVanOrden/ferro-maps/main/catalog.json

## Packs (4, 1.09 GB total, release `osm-2026-11-28`)

| Pack | Area | Size | OSM data date | SHA-256 |
|---|---|---|---|---|
| [Arizona](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/arizona.fgmap) | AZ | 257 MB | 2026-11-27 | `ec8eb1f6f138` |
| [Colorado](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/colorado.fgmap) | CO | 257 MB | 2026-11-27 | `e5c20dec4040` |
| [Utah](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/utah.fgmap) | UT | 157 MB | 2026-11-27 | `cc70d75ab202` |
| [Arizona + Utah](https://github.com/BryantVanOrden/ferro-maps/releases/download/osm-2026-11-28/arizona-utah.fgmap) |  | 417 MB | 2026-11-27 | `0a1cee022962` |

## License and attribution
Map data (c) OpenStreetMap contributors, available under the Open Database License (ODbL) 1.0: https://www.openstreetmap.org/copyright. The packs are a derived database and are distributed under the ODbL.
