# Map View

The map (built on [Leaflet](https://leafletjs.com/)) shows every track in the project as a flight path, regardless of how many source files or aircraft contributed them. It automatically zooms/pans to fit all currently-included tracks whenever a track is added or removed — not on every unrelated update, so toggling a lane or dragging a track's time offset never yanks the view around.

## Tile layers

Click the layer-stack icon (top right) — or press `L` — to cycle through three map styles:

| Dark (schematic) | Light (OSM) | Satellite |
|---|---|---|
| ![Dark schematic tile layer](images/overview-loaded.png) | ![Light OSM tile layer](images/map-light-osm.png) | ![Satellite imagery tile layer](images/map-satellite.png) |

## Altitude coloring and on-ground segments

Each track's flight path is colored by altitude using an ADSBExchange/tar1090-style ramp — low altitudes read orange/red, cruise altitudes green/blue, the highest altitudes violet. On-ground segments (decoded from the recording's `GroundFlags` bit, not inferred from altitude) render in a flat grey — tuned per tile theme (a lighter grey on the dark theme, a warm yellow on satellite imagery) so the ground track stays visible against every basemap instead of blending in.

## Event markers

Gear, flaps, and light state changes decoded from the recording appear as small markers along the path; hovering one shows a tooltip describing what happened:

![Hovering a "Gear: Down" event marker on the map](images/event-marker-tooltip.png)

Each track has its own **EVT** toggle (in the timeline sidebar, see [Timeline View](Timeline-View)) that shows/hides its markers — independent of whether that track is focused.

## Focus mode

Click a track's path on the map (or its row in the timeline sidebar) to focus it: every other track dims and desaturates in both the map and the timeline, while the focused track keeps full color. This makes it easy to trace a single aircraft's path when several tracks overlap:

![Focus mode: one track dimmed, the other kept at full opacity/color](images/focus-mode.png)

To clear the focus, click the focused track again, click empty map background, press `Escape`, or use the toolbar's **Clear selection** button.
