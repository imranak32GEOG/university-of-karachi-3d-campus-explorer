# University of Karachi — 3D Campus Explorer

A browser-based interactive campus map inspired by the interaction style of [Bahria Town in 3D](https://bahria-town-3d.netlify.app/). It includes a 3D map view, 2D toggle, searchable campus directory, category filters, fly-to-place selection, optional browser geolocation, and directions through Google Maps.

## Open it

1. Extract the ZIP file.
2. Open `index.html` in a modern browser with an internet connection. No Visual Studio Code or local server is required for normal use.
3. For publishing, drag the extracted `uok-3d-campus` folder into Netlify Drop, or connect the folder/repository to Netlify.

## Project structure

- `index.html` — application shell
- `assets/css/style.css` — responsive interface
- `assets/js/map.js` — MapLibre 3D map, building extrusion, navigation and place selection
- `assets/js/search.js` — search and category filtering
- `assets/js/places.js` — campus directory records
- `data/campus_places.geojson` — GeoJSON starter for verified campus points
- `netlify.toml` — static hosting configuration

## Important data and accuracy notes

- The initial map centre is based on the University of Karachi location published by the Higher Education Commission of Pakistan.
- The directory is an initial list based on University of Karachi's public website. A selected place is looked up through OpenStreetMap Nominatim; geocoding results can be missing or imprecise. Confirm every point on the ground or against authoritative campus GIS data before using it for navigation.
- 3D building shapes/heights are shown only where the OpenFreeMap/OpenStreetMap basemap has building data. Missing buildings are not evidence that a building does not exist.
- Map tiles, geocoding and directions require an internet connection and are subject to their providers' availability and usage policies. This is a client-side starter, not an official University of Karachi product.

## Updating the directory

Edit `CAMPUS_PLACES` in `assets/js/places.js`. Each record has `name`, `category`, `icon`, `query`, and optional `description`. For authoritative mapping, add verified `[longitude, latitude]` coordinates as `coords: [67.x, 24.x]` for each place. The included GeoJSON is intentionally empty rather than populated with guessed coordinates.

## Deployment

The included `netlify.toml` publishes the project root as a static site. No build command is needed.
