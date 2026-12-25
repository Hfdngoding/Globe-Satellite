# Globe Satellite

A satellite globe that runs in the browser, built as a single HTML file.

**Live demo:** https://hfdngoding.github.io/Globe-Satellite/

## About

Globe Satellite lets you explore Earth from space down to street level. It offers a realistic 3D globe with day and night, clouds and stars, place search, region outlines and a flat satellite map with an optional 3D tilt.

**Short description (for the GitHub “About” box):**
> Browser-based satellite globe with realistic day/night Earth, place search and region outlines. Single HTML file.

## Screenshots

![Globe Satellite on desktop and mobile](showcase-desktop-mobile.jpg)

### Day, night and horizon

| Day | Night |
|:--:|:--:|
| ![Sunlit side of the globe](desktop-day.jpg) | ![City lights on the night side](desktop-night.jpg) |
| Sunlight over Southeast Asia and Australia. | City lights after dark. |

![Horizon glow and airglow](desktop-horizon.jpg)

*Twilight on the horizon, with a green airglow over the night side.*

### Places, boundaries and settings

| ![Dashed outline around the Giza pyramid complex](03-region-outline.jpg) | ![Settings menu](desktop-menu.jpg) |
|:--:|:--:|
| Search a place and see its outline, here the Giza pyramid complex. | Switch between Realistic 3D Earth and Clean Blue Marble. |

<!-- After uploading 05-stadium.jpg, move these lines out of this comment:
![Satellite view of a stadium](05-stadium.jpg)

*Street-level satellite view of a stadium.*
-->

### Mobile

| Day | Night | Settings |
|:--:|:--:|:--:|
| ![Day view on mobile](mobile-day.jpg) | ![Night view on mobile](mobile-night.jpg) | ![Settings on mobile](mobile-menu.jpg) |

## Features

- Realistic 3D Earth or clean Blue Marble view
- Day/night terminator, city lights, clouds, horizon glow and starfield
- Place search with suggestions, history and region outlines
- Satellite, default and terrain map types, with a manual 3D tilt button
- Place cards with coordinates, directions, sharing and open photos
- Optional location dot, shown only when you turn it on
- Responsive layout for desktop and mobile
- Interface in 10 languages, with short error messages in 20

## Usage

Open the live demo in a modern browser with an internet connection. To self-host, put `index.html` on any HTTPS host such as GitHub Pages. Location features require HTTPS and your permission.

## Data and credits

- Esri World Imagery (Esri, Maxar, Earthstar Geographics)
- NASA GIBS / Worldview: Blue Marble, city lights, VIIRS, Landsat (HLS)
- Cloud maps by matteason/live-cloud-maps, from EUMETSAT data
- OpenStreetMap contributors, via OpenFreeMap, Nominatim, Photon and Overpass
- Overture Maps Foundation (places)
- OSRM (routing), Wikimedia Commons (photos)
- Terrain Tiles (AWS), MapLibre GL JS, PMTiles

## Limitations

- Imagery is **not real time**. Its age differs from place to place.
- Place data can be incomplete, outdated or wrong.
- The stars are decorative, not a real star map.
- The app relies on free third-party services with usage limits. The Overture tiles used here are meant for data inspection, not production use.
- Map outlines are for reference only, not official boundaries.
