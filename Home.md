# joinfs-jfs-toolkit

A browser-based toolkit to **visualize** and **edit** [JoinFS](https://joinfs.net/) `.jfs` flight-recording files on a map and a video-editor-style timeline. No build step — plain HTML/CSS/JS (ES modules), no server backend.

## What it does

- **Load** one or more `.jfs` files (or `.gpx` tracks, converted on import) into a project. Each recorded aircraft becomes its own independent track, even when several share a source file.
- **Visualize** every track's flight path on a map — dark / OSM (light) / satellite tile layers — colored by altitude, with grey (theme-tuned) on-ground segments and gear/flaps/light event markers. A synced timeline shows one row per track with toggleable altitude and speed lanes.
- **Edit** a track's position in time (drag it along the timeline) or remove it from the project.
- **Save** the whole project back out as a single merged `.jfs` file that JoinFS can load and play back, choosing the FS2024 or other-builds tail format.

## Pages

- [Getting Started](Getting-Started) — running the app locally, loading your first `.jfs`/`.gpx` files
- [Map View](Map-View) — tile layers, altitude coloring, event markers, focus mode
- [Timeline View](Timeline-View) — altitude/speed lanes, zoom/pan, scrubbing, playback
- [Editing Tracks](Editing-Tracks) — moving and removing tracks, saving/exporting
- [Keyboard Shortcuts](Keyboard-Shortcuts)
- [Known Limitations](Known-Limitations)

## Keyboard shortcuts (quick reference)

| Key | Action |
|---|---|
| `Ctrl+S` | Save / export the project |
| `Ctrl+O` | Import a `.jfs` or `.gpx` file |
| `Space` | Play / pause |
| `L` | Cycle the map's tile layer (dark → OSM → satellite) |
| `Escape` | Clear the current track focus/selection |

## Project links

- [README](https://github.com/joeherwig/joinfs-jfs-toolkit#readme) — quick start and testing
- [REQUIREMENTS.md](https://github.com/joeherwig/joinfs-jfs-toolkit/blob/main/REQUIREMENTS.md) — full requirements
- [PLAN.md](https://github.com/joeherwig/joinfs-jfs-toolkit/blob/main/PLAN.md) — implementation plan, architecture, and detailed bug-fix history
- [docs/format-notes.md](https://github.com/joeherwig/joinfs-jfs-toolkit/blob/main/docs/format-notes.md) — `.jfs` binary format notes and edge cases

Sibling repos this toolkit builds on: [joinfs-gpx-to-jfs-webcomponent](https://github.com/joeherwig/joinfs-gpx-to-jfs-webcomponent) (embedded directly for GPX import) and [joinfs-map-websocket-webcomponent](https://github.com/joeherwig/joinfs-map-websocket-webcomponent) (map rendering conventions).
