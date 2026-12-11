# ATMOS 3D — starter application

A mobile-first weather PWA built with HTML, CSS and JavaScript.

## Included
- Live current conditions, hourly forecast and 7-day forecast via Open-Meteo
- City search worldwide and saved locations
- Interactive OpenStreetMap map; tap a point to load its forecast
- Weather-condition animated CSS artwork
- Temperature chart, precipitation-probability timeline, weather details
- Installable PWA manifest and service worker

## Important limitations in this first build
- The rain timeline uses hourly forecast precipitation probabilities. It is not a true minute-by-minute nowcast.
- The map currently provides interactive map exploration, not a live precipitation radar overlay. The Rain/Clouds/Temperature controls are clearly marked as placeholders until a provider and terms are selected.
- Data requires an internet connection. The app shell can be cached, but fresh weather data cannot be guaranteed offline.
- This is a starter release, not an official severe-weather warning service.

## Data attribution
Weather data: Open-Meteo (https://open-meteo.com/), CC BY 4.0. Free API use is subject to Open-Meteo's current terms and non-commercial limits. Map data: © OpenStreetMap contributors (https://www.openstreetmap.org/copyright).

## Run locally
Serve this folder from HTTPS or localhost. Opening index.html directly may prevent geolocation and service worker features.

## Publish free
1. Extract the ZIP on your Android phone.
2. Create a public GitHub repository named `atmos-3d`.
3. Upload the contents of this folder (not the outer folder itself).
4. In repository Settings → Pages, choose Deploy from a branch → `main` → `/ (root)` → Save.
5. Wait for the Pages URL, usually `https://YOUR-USERNAME.github.io/atmos-3d/`.
6. Open it in Chrome on Android. Use Chrome menu → Install app or Add to Home screen.

## Package for Android
After the HTTPS site is live:
1. Open https://www.pwabuilder.com/
2. Enter your published website URL.
3. Review the PWA report and choose Package for stores → Android → Other Android for a test APK.
4. Download the package and extract it; install the APK on your phone after allowing Chrome/Files to install unknown apps for this one file.
5. Google Play publishing requires a Play Console developer account and its registration fee; a generated APK does not bypass that fee.

This project is not affiliated with Open-Meteo or OpenStreetMap.
