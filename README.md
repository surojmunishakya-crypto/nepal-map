# Nepal Map — starter prototype

This is a mobile-friendly web map prototype using:
- Leaflet for interactive map display
- OpenStreetMap tiles (with attribution)
- GeoBoundaries open administrative boundary metadata for Nepal ADM2 districts
- Browser geolocation (user permission required)

## Run / publish
1. Create a public GitHub repository named `nepal-map`.
2. Upload `index.html` to the repository root.
3. In GitHub, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Choose branch `main` and folder `/ (root)`, then Save.
6. Wait for the Pages URL to appear and open it on your phone.

## Notes
- This is an early prototype, not a production navigation service.
- Boundary loading requires internet access and the external GeoBoundaries API.
- OpenStreetMap tiles require visible attribution. The public OSM tile service has usage rules and is not unlimited commercial hosting.
- Before a commercial Nepal launch, verify dataset accuracy, licensing/attribution, privacy, performance, accessibility, and hosting requirements.
- Keep the app in GitHub and test changes before publishing.
