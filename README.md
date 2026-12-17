# inDrive Next Maroc — prototype installable

This folder contains the supplied single-file HTML prototype plus the files needed to host it as a lightweight Progressive Web App (PWA).

## What this is — and what it is not

- It is a **concept prototype** for presentation and testing.
- Booking, driver matching, OTP, payments, driver verification, trip tracking, safety alerts and SOS flows are simulated in the browser.
- It is **not an official inDrive product**, is not connected to inDrive systems, and must not be used to request real rides or emergencies.
- No backend, real SMS, payment provider, live map service or driver database is connected.

## Files

- `index.html` — the application UI and demo interactions.
- `manifest.webmanifest` — app name, launch mode and icons.
- `sw.js` — service worker for the static app shell cache.
- `icons/` — app icons, including the iPhone Home Screen icon.

## Free iPhone installation (no App Store)

The easiest route for this HTML prototype is GitHub Pages + Safari's **Add to Home Screen** feature. This installs a Home Screen web app shortcut; it does not create a signed native `.ipa` file.

### 1. Put the files on GitHub

1. Create a new GitHub repository, for example `indrive-next-prototype`.
2. Upload **the contents of this folder** to the repository's top level. `index.html` must be at the repository root, beside `manifest.webmanifest` and `sw.js`.
3. Commit the files.

> GitHub Pages on GitHub Free requires a public repository. The published website is public too. Do not put real phone numbers, personal information, API keys or private data in this demo repository.

### 2. Enable GitHub Pages

1. Open the repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Choose branch `main` and folder `/ (root)`, then save.
5. Wait for the Pages deployment to finish. GitHub will show the website URL, usually `https://YOUR-USERNAME.github.io/indrive-next-prototype/`.

### 3. Add it to your iPhone

1. Open that HTTPS website URL in **Safari** on your iPhone (not inside the GitHub app or another in-app browser).
2. Tap **Share**.
3. Scroll down and tap **Add to Home Screen**. If it is not visible, choose **Edit Actions** and add it.
4. Enable **Open as Web App** if iOS shows that option.
5. Tap **Add**. The inDrive Next icon should appear on the Home Screen.

The first visit requires an internet connection. The service worker attempts to cache the app shell so the static prototype can reopen offline after it has loaded successfully once. Some browser features and all simulated server-backed features still require appropriate real services, which this prototype does not include.

## Updating the prototype

Edit `index.html` (or the other files), upload the changed files to the same repository and commit. Reopen the site in Safari while connected to the internet to receive the latest version. If an older version remains, close the Home Screen app and reopen it after refreshing the site in Safari.

## Local testing on Windows

You can open `index.html` directly in a desktop browser to inspect the UI. For service-worker/PWA testing, use an HTTPS host such as GitHub Pages or a local development server on `localhost`; opening the file directly as `file://` does not enable service workers.


## Real map (prototype)

- The home screen uses Leaflet with the authenticated Esri World Imagery raster tile layer and an OpenStreetMap street-map fallback/switch. The satellite view currently shows imagery without a separate roads/labels overlay.
- To activate satellite imagery, create a free ArcGIS Location Platform account, create an API key with the `premium:user:basemaps` privilege, and paste it into the app's map-key dialog. The key is stored in this browser's local storage, not committed to GitHub. Restrict the browser key to `walidaatif042-cell.github.io` and the basemap privilege only. Client-side API keys are visible to visitors inspecting the browser, so never grant them additional privileges.
- Esri currently lists 2 million free basemap tiles per month; requests above the free allowance are chargeable. Check current pricing and billing settings before using it heavily.
- Tap the map on the home screen to choose a destination. A single, user-initiated reverse-geocoding request is made through Nominatim and throttled to at most one request per second.
- The location button requests browser/iPhone geolocation permission over HTTPS.
- Map attribution is displayed on the map. Esri imagery is used for this non-commercial concept prototype only; check the current Esri terms and arrange a suitable license before commercial use.
- The public OpenStreetMap tile service is best-effort and subject to its usage policy. Do not prefetch map areas or promise map availability/offline maps.
- The PWA caches only same-origin app-shell files. Map tiles and geocoding need an internet connection.

Policies: [Esri terms](https://www.esri.com/en-us/legal/terms/web-site-service) · [OSM tile policy](https://operations.osmfoundation.org/policies/tiles/) · [Nominatim policy](https://openstreetmap.github.io/owg-website/policies/nominatim/)


## Road routing and pickup selection

- The app requests the iPhone/browser's current location (with permission) when the home screen opens. The user can also refresh GPS, or set a different pickup point by searching for a place or tapping the map.
- Road geometry, distance and estimated duration are fetched from the OSRM public demo server using the driving profile. The fastest returned option is selected by estimated duration; available alternatives can be tapped on the map or in the route sheet.
- This is a non-commercial prototype integration only. The OSRM public demo server is limited to reasonable non-commercial use, no more than one request per second, and has no uptime guarantee. Do not use this shared demo server for a production ride-hailing service. Run your own OSRM server or use a contracted routing provider before any real-world launch.
- The route estimate is based on mapped road data, not live traffic. A route is not drawn when routing fails; the prototype shows an error instead of a straight-line substitute.
- Address search/reverse geocoding uses explicit user actions and is throttled to at most one request per second. The public Nominatim service does not permit client-side autocomplete; do not turn the search button into an autocomplete API.

Routing: [OSRM HTTP API](https://project-osrm.org/docs/v26.5.0/http) · [OSRM demo-server policy discussion](https://github.com/Project-OSRM/osrm-backend/issues/7172) · [Nominatim usage policy](https://operations.osmfoundation.org/policies/nominatim/) · [OpenStreetMap attribution](https://www.openstreetmap.org/copyright)


## Animated driver movement (prototype simulation)

- After an offer is accepted, the demo creates a nearby sample driver start point and requests a drivable road route to the selected pickup. A car marker animates along the returned road geometry.
- After the user confirms boarding, the same marker animates along the selected pickup-to-destination driving route. The driver route and marker are removed when the trip is completed or cancelled.
- Driver starting coordinates and movement are simulated sample data. This is not real-time driver tracking: a real version requires a driver application, a backend to receive GPS updates with permission, and a secure location stream to the passenger app.
- OSRM road geometry comes from OpenStreetMap-based routing data and its public demo server has no uptime guarantee and is restricted to reasonable non-commercial use, max. one request per second.
