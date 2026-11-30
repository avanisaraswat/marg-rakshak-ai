# MARGRAKSHAK AI

Premium road-safety prototype: **Safer roads. Smarter journeys.**

## Run locally

Open `index.html` directly, or serve the folder with any static server:

```text
cd 2026-08-27/files-pasted-by-the-user-build/outputs/parivahan-saathi
npx serve . -l 4173
```

## Demo access

Use the role switcher in the top-right to move between Driver, Traffic Authority, and Administrator experiences. All seeded records are fictional and clearly marked as demo data. New reports persist in the current browser via `localStorage` and immediately appear on the shared map and authority queue.

## Implemented

- Premium responsive command-center UI with role-based navigation.
- Driver dashboard, hazard report workflow, evidence upload, shared records, route comparison, alerts, and live map.
- Authority command center, verification queue, incident management, analytics, and lifecycle actions.
- Administrator overview, users/roles, risk/alert configuration, and audit history.
- Leaflet + OpenStreetMap map tiles, browser geolocation, accuracy circle, configurable radius, live-location start/stop, Haversine nearby search, and optional Nominatim reverse geocoding / Overpass discovery.
- Honest source labels for Community Report, Authority Verified, OpenStreetMap Data, and Simulated Demo.
- Deterministic prototype risk/trust values, simulated routing, and simulated AI-detection disclosure.

## Important limitations

- This is a frontend prototype, not a production multi-user backend. `localStorage` is local to the browser.
- GPS and external map/OSM services require browser permission and network access. External providers may rate-limit or be unavailable.
- Nominatim and Overpass results are contextual/mapped information; absence of a result does not mean the road is safe.
- AI detection is simulated; no trained model is claimed. Routing is simulated; no driving route or safety guarantee is claimed.
- Use only fictional demo information. Do not upload sensitive personal data.

## Validation

`node --check app.js` passes. The app is structured as a static deployment (`index.html`, `styles.css`, `app.js`) and works without a build step.
