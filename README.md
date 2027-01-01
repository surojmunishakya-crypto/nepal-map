# Nepal Map V2

A mobile-friendly Nepal mapping prototype inspired by KakaoMap, built with Leaflet and OpenStreetMap.

## V2 features
- Nepal map with OpenStreetMap road and place tiles
- Place, city and address search restricted to Nepal using Nominatim
- Quick-search categories: food, hospitals, hotels, tourism, transport and pharmacies
- Browser GPS location button
- Nepal district boundary overlay loaded from geoBoundaries (ADM2)
- Searchable district list and tap-to-zoom district selection
- Responsive phone and desktop layout

## Run locally
Open `index.html` in a browser with internet access. For reliable browser geolocation, use HTTPS or localhost.

## Publish with GitHub Pages
1. Open your `nepal-map` GitHub repository.
2. Replace the existing `index.html` and `README.md` with these V2 files.
3. Commit the changes to the `main` branch.
4. In Settings → Pages, ensure GitHub Pages is enabled for `main` / root.
5. Open your existing GitHub Pages URL and refresh. The URL should remain the same.

## Data and service notes
- Map tiles: © OpenStreetMap contributors.
- Search: Nominatim (OpenStreetMap). Please use responsibly; its public service has usage limits and is not intended for high-volume production traffic.
- District boundaries: geoBoundaries gbOpen Nepal ADM2 dataset, fetched at runtime. Confirm the dataset count and legal/source terms before a public production launch.
- This is a prototype, not a full navigation engine. It does not yet provide live traffic, turn-by-turn routing, verified business listings, offline maps, or a native mobile app.
