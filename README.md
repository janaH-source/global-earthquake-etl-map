# global-earthquake-etl-map
Interactive map that fetches, filters, and plots live USGS earthquake data in the browser
Global Earthquake ETL & Map

A lightweight web project that pulls live earthquake data from the public USGS GeoJSON feed, cleans the records in the browser, and plots them on an interactive map.

What It Does

• Extract: Fetches live USGS earthquake summary feeds directly in the browser with no API key or backend server.
• Transform: Filters out non-earthquake events (like quarry blasts), drops records with missing magnitudes or invalid coordinates, removes duplicate IDs, and flips GeoJSON's [longitude, latitude] order into [latitude, longitude] for mapping.
• Load: Plots scaled markers colored by depth (shallow, intermediate, deep) and tracks Raw, Loaded, and Dropped counts to surface data-quality filtering.

Design Trade-Off

Running the ETL pipeline client-side keeps hosting free and setup simple via GitHub Pages, at the cost of not storing historical snapshots unless paired with a scheduled workflow later.

Status

Repository and GitHub Pages deployment are configured under janah-source/global-earthquake-etl-map. Final map file upload is queued for desktop polish.
