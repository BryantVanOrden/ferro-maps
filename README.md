# Ferro Glass offline maps

Prebuilt offline map packs (`.fgmap`) for the Ferro Glass app: offline routing (car and walking), ETA, turn-by-turn and place/address search with no signal.

- Download packs from the app (Maps tab → Offline maps). The app reads `catalog.json` from this repo, checks each file's SHA-256 and swaps it in.
- Each release holds the packs built from one OpenStreetMap snapshot (via Geofabrik extracts).
- Combined packs (for example Arizona + Utah) route across state lines; single-state packs refuse trips that leave their area rather than detour.

## License and attribution
Map data © OpenStreetMap contributors, available under the Open Database License (ODbL) 1.0: https://www.openstreetmap.org/copyright. The packs are a derived database and are distributed under the ODbL.
