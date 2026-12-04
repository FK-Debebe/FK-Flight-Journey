FK FLIGHT JOURNEY — Version 1.0

DEPLOY
1. Extract the ZIP.
2. Upload index.html, style.css, app.js, airports.json and flight_data.json to the root of your GitHub Pages repository.
3. Enable GitHub Pages for the repository branch and open its published URL.
4. The site needs Internet access for Leaflet, FAA chart tiles, street tiles and optional airport lookup. It is not a PWA and has no service worker.

LOCAL PREVIEW
Run `python -m http.server 8000` from this folder, then visit http://localhost:8000. Opening index.html directly with file:// may block JSON requests.

PILOT MODE
Export a complete ForeFlight CSV, switch to Pilot Mode, choose or drag in the CSV, then confirm replacement. The app saves a minimized logbook snapshot in IndexedDB for this browser and website origin. It does not retain or transmit raw CSV, names, emails, instructor comments or signatures. Re-import the complete export to reflect edits or deletions. Private JSON backup is available for reference; restoring from JSON is not implemented. Keep original ForeFlight exports for recovery. Clear Data deletes local snapshot. Clearing browser site data can also erase it. Data is not synced across devices.

PUBLIC MODE
Included flight_data.json is a sanitized initial snapshot from the provided December 3, 2026 export. It includes dates, airport identifiers, hours, PIC/solo, landings and logged distance; it does not contain aircraft registrations. Review before publishing because flight dates and locations are public. Pilot Mode > Export public JSON creates a replacement flight_data.json. Upload it to the same repository and replace the old file. No automatic upload to GitHub. Public visitors see the published snapshot, not your private browser database.

MAP
Official FAA ArcGIS VFR Sectional and Terminal layers with OSM street fallback. New identifiers are resolved from OurAirports open data where unique matches exist. Ambiguous or unresolved airports remain in the list without map markers. Airport locations are approximate; route lines are not GPS tracks. Intermediate identifiers from From/To are not proof of landing. Logged distance is the sum of the CSV Distance field, which can be blank or zero; it is not estimated route mileage. For recap only, NOT FOR NAVIGATION.

TESTING
JavaScript syntax check and parser test against supplied CSV: 126 entries, 163.7 hours, 17 airport identifiers, 357 logged landings. Parsed airport paths matched the original recap. Live chart tile delivery and full browser interactions have not been validated end-to-end.
