# Global Earthquake ETL & Map

An interactive Leaflet map that retrieves live earthquake summary feeds from the USGS GeoJSON service and processes the returned records in the browser.

- **Live application:** https://janah-source.github.io/global-earthquake-etl-map/
- **Portfolio:** https://janah-source.github.io/geospatial-etl-portfolio/

## Technologies
JavaScript (ES6+), Fetch API, USGS GeoJSON, Leaflet 1.9.4, OpenStreetMap tiles, HTML, and CSS.

## Browser-based ETL

### Extract
The application requests one of three USGS summary feeds:
- Past day, all earthquakes (`all_day`)
- Past week, magnitude 2.5+ (`2.5_week`)
- Past month, magnitude 4.5+ (`4.5_month`)

The request is made directly from the browser; no API key or application backend is used.

### Transform and validate
The JavaScript checks that each record:
- Is identified by USGS as an earthquake event.
- Has a finite numeric magnitude.
- Has finite latitude, longitude, and depth values.
- Has latitude and longitude within their valid geographic ranges.
- Has an event ID that has not already been processed in the current feed.

Records that fail these checks are excluded from the map.

### Load and visualize
Leaflet displays the accepted events as circle markers. Marker radius is scaled from magnitude, and marker color represents depth:
- Shallow: under 70 km
- Intermediate: 70–300 km
- Deep: over 300 km

Each marker has a popup with magnitude, place, depth, and event time. The interface reports Raw, Loaded, and Dropped record counts and includes feed selection, refresh, loading status, and request-error messaging.

## Hosting
The application is published as a static site on GitHub Pages. The repository currently has no custom `.github/workflows` deployment file.

## Source
See [index.html](./index.html) for the complete implementation.
