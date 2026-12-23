# Live event map (MapLibre demo)

Small demo: MapLibre GL JS with OpenFreeMap tiles (no API key). Data is simulated.

Run: `python3 -m http.server 8765`, then open http://localhost:8765

## What to explain in an interview

- **Order of coordinates:** `[longitude, latitude]`.
- **Source and layer:** a source holds data (GeoJSON); a layer says how to draw it.
- **Live updates:** `map.getSource('riders').setData(...)` redraws moving points without rebuilding the map.
- **Style:** `['get', 'color']` reads the colour from each feature.
- **Interaction:** `map.on('click', layerId, ...)` opens a popup; `setLayoutProperty(..., 'visibility', ...)` toggles layers.
- **Next steps for production:** receive positions over Laravel Reverb, use clustering for many points, and vector tiles for large data.
