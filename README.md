# Walking around Paris

A walking simulation of Le Marais on a real basemap, with live Paris time, weather and Vélib’ bike availability.

## Files
- `index.html`: the whole app (HTML, CSS and JavaScript). No build step, no API keys.
- `README.md`: this file.

## Deploy on Netlify
1. Unzip the download.
2. Go to https://app.netlify.com/drop and sign in.
3. Drag the `site` folder onto the page.
4. Open the address Netlify gives you. You can rename the site in its settings.

To update, edit `index.html` and drag the folder onto the site's Deploys page.

To deploy from Git instead, put these files at the repository root, leave the build command empty and set the publish directory to `.`.

## Run locally
Run `python3 -m http.server` in this folder, then open http://localhost:8000.

## Data
| Data | Source | Refresh |
|---|---|---|
| Basemap | CARTO, OpenStreetMap | As you move the map |
| Streets and signal locations | Overpass API (OpenStreetMap) | On page load |
| Weather | Open-Meteo | 10 minutes |
| Vélib’ stations | opendata.paris.fr | 1 minute |

**Simulated:** walkers, their daily crowd pattern and traffic light timings. They are illustrative and should not be used for navigation or planning decisions.

## Change the area
In `index.html`, update the map centre in `setView`, both bounding boxes (the Overpass query and the Vélib’ URL), the weather coordinates and the "Le Marais" text.

## Before sharing widely
- Check the usage terms of CARTO, Open-Meteo and the Overpass API, especially for commercial use.
- Every visitor queries Overpass directly. For heavy traffic, save the street data as a JSON file in the site and load that instead.
- Keep the map attribution visible.

## Troubleshooting
- Streets don't load: the Overpass server may be busy. Wait a minute and reload.
- A tile says "offline" or "unavailable": that data source didn't respond. Check the browser console for the error.
