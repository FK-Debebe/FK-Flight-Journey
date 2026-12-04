FK Flight Journey V1.3.3
Upload index.html, style.css, app.js and README.txt to GitHub Pages. Delete flight_data.json and airports.json from the previous version; this version does not use them. Previously public data remains in Git history; follow GitHub sensitive-data removal guidance or recreate repository if appropriate. No personal logbook is included. Import a full ForeFlight CSV; data is stored locally in IndexedDB. Sample is fictional and temporary. Backups contain private data; keep them private. Airport lookup downloads the generic OurAirports catalog. FAA and street map tiles require internet. Not for navigation.

Three tabs share one application state. Home contains the map and dynamic year buttons; Logbook Management contains all-logbook totals, annual hours, import and backups; How to Use contains instructions. Fullscreen supports native browser mode and expanded fallback. CSS and JS URLs are versioned.

Entering fullscreen automatically fits the currently displayed airports after the map resizes. Exiting fullscreen retains the existing resize behavior.

V1.3.2: Fractional zoom (0.1 increments), tighter fullscreen padding, and a final fit after the map container settles. Fit airports uses fractional zoom in normal and fullscreen views.

V1.3.3: Distance labels checkbox (enabled by default). Unboxed 10 px labels show rounded direct great-circle NM for routes strictly greater than 20 NM; collision avoidance and connection visibility apply.
