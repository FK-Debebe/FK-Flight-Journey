FK Flight Journey - Flight Map Creator V1.4.1
Upload index.html, style.css, app.js and README.txt to GitHub Pages. Delete flight_data.json and airports.json from the previous version; this version does not use them. Previously public data remains in Git history; follow GitHub sensitive-data removal guidance or recreate repository if appropriate. No personal logbook is included. Import a full ForeFlight CSV; data is stored locally in IndexedDB. Sample is fictional and temporary. Backups contain private data; keep them private. Airport lookup downloads the generic OurAirports catalog. FAA and street map tiles require internet. Not for navigation.

Three tabs share one application state. Home contains the map and dynamic year buttons; Logbook Management contains all-logbook totals, annual hours, import and backups; How to Use contains instructions. Fullscreen supports native browser mode and expanded fallback. CSS and JS URLs are versioned.

Entering fullscreen automatically fits the currently displayed airports after the map resizes. Exiting fullscreen retains the existing resize behavior.

V1.3.2: Fractional zoom (0.1 increments), tighter fullscreen padding, and a final fit after the map container settles. Fit airports uses fractional zoom in normal and fullscreen views.

V1.3.3: Distance labels checkbox (enabled by default). Unboxed 10 px labels show rounded direct great-circle NM for routes strictly greater than 20 NM; collision avoidance and connection visibility apply.

V1.3.4: Distance labels enlarged to 14 px bold with a subtle white text halo (no box); collision bounds and route offsets updated.

V1.3.5: Distance labels moved directly onto route lines and changed to high-contrast white text with a dark halo for readability over charts and route colors.

V1.3.6: Distance labels use measured text widths, rotated collision footprints, short-route priority and a dense search along each route. Route popups show direct distance even when labels cannot fit.

V1.4: aviation header, compact map toolbar with dynamic years and Filters popover, larger map, collapsible bottom-left Logged Airports overlay, overlay-aware label placement and fit padding. Three navigation tabs and all existing local logbook functions remain. On narrow screens the toolbar wraps.

V1.4.1: Compact aviation sunset banner using aviation-banner.jpg, connected toolbar and map, retained navigation and all map controls. Deploy all five files together.

V1.4.2: Single scrollable toolbar, dynamic newest-first Year dropdown, map-local Fit airports and Filters. Schematic routes bend around unrelated markers or use gaps when necessary; direct distances remain unchanged.

V1.4.3: Normal map frame fills the available viewport below the header, with explicit flex sizing and resize handling. Existing fullscreen fitting is retained.

V1.4.4: Fit airports uses balanced 16–28 pixel viewport padding without reserving a full-width strip for the floating airport panel. Fractional zoom precision increased to 0.05. Collapse the airport panel if it covers an airport.

V1.4.5: Minimal schematic route bends with five-pixel marker clearance, bounded displacement, and small gaps for residual intersections. Direct distances and map fitting unchanged.

V1.5: Export PNG in the map toolbar saves the current viewport and visible overlays with a branded header, selected period and map-provider attribution. Export is local; visible chart tiles are fetched using CORS. Missing/blocked tiles require confirmation and are flagged in the exported image. Review before sharing. No personal name or aircraft registration is added.

V1.5.1: Added FK ATC COM Trainer link in shared header navigation. Opens https://atc.fwdskillzone.com/ in a new tab; no changes to logbook data, map or PNG export logic.

V1.5.3: Airport colors and size reflect filtered destination arrivals. 5+ teal, 3–4 orange, 2 purple, 1 green, 0 gray. Local flights and intermediate identifiers excluded. Older snapshots infer final destination; reimport complete CSV for explicit To field. Legend above Logged Airports and in PNG footer.

V1.5.3: Airport labels now try to avoid route lines and prefer clear positions around each airport before using a fallback position.

V1.5.4: Visit colors, sizes, and counts use every inbound connection in the recorded From/To sequence, including intermediate destinations and returns to the starting airport. Local circuits excluded. Counts are not verified landings. Existing saved paths work without reimporting.

V1.5.5: CSV imports automatically retry unresolved airport coordinates twice (three total attempts), with 1.5 and 4 second delays and a 12 second timeout per catalog request. Already resolved airports are retained. If retries are exhausted, import still succeeds and unresolved identifiers remain visible in Logbook Management. Manual Resolve missing airports remains available. No change to saved data format.

V1.5.6: Every airport appearing in the selected flights has a minimum of one visit. Existing inbound connection counts are unchanged when positive; departure-only and local-flight-only airports receive one visit. The gray zero-visit category is removed from the on-screen and exported PNG legends. Counts are not verified landings. No reimport required.

V1.5.7: Visit colors are green for 1, purple for 2, orange for 3, and teal for 4 or more. Map and PNG legends use the updated thresholds. Existing visit counts and stored data are unchanged.

V1.5.8: Normalize known airport aliases and matching catalog records in the displayed flight view, including existing saved logbooks. Preserve raw flight records, collapse consecutive equivalent identifiers, and retain canonical catalog records in backups. Unresolved or ambiguous codes may remain separate.

V1.5.9: Verified aliases always take precedence over differing cached airport names or coordinates. Canonical coordinates are preferred when valid; otherwise valid alias coordinates are reused. Existing saved logbooks are normalized on display without rewriting original flight records. Unknown aliases still require matching catalog records.
