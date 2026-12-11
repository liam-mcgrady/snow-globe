# Snow globe

An interactive 3D globe for following snow: season snowfall, snow depth, live precipitation and forecasts, over real mountain terrain.

Open it at **https://liam-mcgrady.github.io/snow-globe/** (once GitHub Pages is on).

## Layers
- **3D terrain and satellite imagery:** AWS Terrain Tiles (Mapzen terrarium) and Esri World Imagery, rendered with MapLibre GL JS in globe view.
- **Snow on the ground (US):** NOAA/NWS NOHRSC snow analysis layers (season snowfall, snow depth, snow water equivalent and others), found automatically from NOAA's map services.
- **Falling now:** RainViewer radar, the last 2 hours plus a short nowcast, with a play loop.
- **Worldwide grid:** samples the current view from Open-Meteo for forecast new snow by day, season snowfall since Oct 1, or snow depth now.
- **Click any spot:** season snowfall, snow depth, last 7 days, next 7 days by day, temperature and freezing level.

Everything is one static `index.html`, no build step and no API keys.
