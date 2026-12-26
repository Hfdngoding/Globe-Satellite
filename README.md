# Globe Satellite

A satellite globe that runs in the browser, built as a single HTML file.

**Live demo:** https://hfdngoding.github.io/Globe-Satellite/

## About

Globe Satellite lets you explore Earth from space down to street level. It offers a realistic 3D globe with day and night, clouds and stars, place search, region outlines and a flat satellite map with an optional 3D tilt.

## Screenshots

![Globe Satellite on desktop and mobile](showcase-desktop-mobile.jpg)

### Day, night and horizon

| Day | Night |
|:--:|:--:|
| ![Sunlit side of the globe](desktop-day.jpg) | ![City lights on the night side](desktop-night.jpg) |
| Sunlight over Southeast Asia and Australia. | City lights after dark. |

![Horizon glow and airglow](desktop-horizon.jpg)

*Twilight on the horizon, with a green airglow over the night side.*

### Places

<p align="center">
  <img src="places-gbk.jpg" alt="Gelora Bung Karno Main Stadium in satellite view, with its place card" width="360">
</p>

*Search a place to see it from above, with nearby pins and a place card. Shown: Gelora Bung Karno Main Stadium, Jakarta.*

### Settings

![Settings menu](desktop-menu.jpg)

*Switch between Realistic 3D Earth and Clean Blue Marble.*

### Mobile

| Day | Night | Settings |
|:--:|:--:|:--:|
| ![Day view on mobile](mobile-day.jpg) | ![Night view on mobile](mobile-night.jpg) | ![Settings on mobile](mobile-menu.jpg) |

## Features

- Realistic 3D Earth or clean Blue Marble view
- Day/night terminator, city lights, clouds, horizon glow and starfield
- Place search with suggestions and history; country borders and names are visible at globe scale in the flat views; in realistic 3D mode they fade in from about the 300 km scale (zoom 4 to 4.7)
- Cartographic boundary hierarchy: bold solid national borders, dashed disputed borders, dotted maritime boundaries, and progressively thinner internal boundaries
- Satellite, default and terrain map types, with a manual 3D tilt button
- Place cards with coordinates, directions, sharing and separate place, community street-photo and 360° galleries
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
- Overture Maps Foundation (places; place records can link to venue websites)
- OSRM (routing), Wikipedia/Wikimedia Commons and venue website previews (place photos); Panoramax and Mapillary (community street and 360° photos)
- Terrain Tiles (AWS), MapLibre GL JS, PMTiles

## Limitations

- Imagery is **not real time**. Its age differs from place to place.
- Place data can be incomplete, outdated or wrong.
- Administrative boundaries and country labels come from OpenFreeMap's OpenStreetMap-based tiles. The app uses the [OpenMapTiles boundary schema](https://github.com/openmaptiles/openmaptiles/blob/master/layers/boundary/boundary.yaml) (`admin_level`, `disputed`, `maritime`) and [place schema](https://github.com/openmaptiles/openmaptiles/blob/master/layers/place/place.yaml) (`class=country`); settled national land borders are bold solid, disputed borders dashed, maritime borders dotted, and internal boundaries progressively thinner. These symbols are a map-reading aid, not legal demarcations. Newly mapped borders appear after the provider refreshes its global dataset, not necessarily immediately.
- The stars are decorative, not a real star map.
- The app relies on free third-party services with usage limits. The Overture tiles used here are meant for data inspection, not production use.
- Map outlines are for reference only, not official boundaries.
