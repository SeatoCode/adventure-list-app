# Adventure List

A personal, map-first app for weekend trips around NSW: camping, beaches, hikes, swim holes and restaurants.
Press "Where to this weekend?" to get three ranked picks based on the forecast, drive time and what you haven't done yet.

## Run it
Open `index.html` in a browser. The map, photos and weather need an internet connection.

## Put it on your phone (GitHub Pages)
Repository Settings > Pages > Deploy from a branch > `main` / root. Open the https link it gives you on your phone.
Location only works over https, so use the Pages link rather than opening the file directly.

## Data
The places are written into `index.html` (search for `const PINS`). `pins.json` is a copy for reference.
Drive times are rough straight-line estimates. Weather comes from Open-Meteo. Map tiles come from OpenFreeMap.
Check park closures and fire bans before you go.
