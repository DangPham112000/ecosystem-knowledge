# Maps

_Updated 2026-12-24._

Google Maps Platform does not serve billing accounts in Vietnam (see [google-cloud.md](google-cloud.md)). Apps use free OpenStreetMap services instead, called from the browser without a key. First used by Journei (#60).

| Need | Service | Rules |
| --- | --- | --- |
| Map | MapLibre with OpenFreeMap tiles (`https://tiles.openfreemap.org/styles/liberty`) | Keep the attribution the style adds. |
| Place search | Photon (`https://photon.komoot.io/api/`) | Fair use; send one request at a time. It returns loose matches, so compare names before saving a result nobody checked. |
| Routes | FOSSGIS OSRM (`https://routing.openstreetmap.de/routed-car/` and `routed-foot/`) | At most one request per second, credit it and link to openstreetmap.org/fixthemap. Cache routes. |

They come without an uptime promise, so an app must stay usable when one does not answer. OpenStreetMap knows fewer places in China than Google.

Links to `https://www.google.com/maps/...` are plain URLs and are fine.
