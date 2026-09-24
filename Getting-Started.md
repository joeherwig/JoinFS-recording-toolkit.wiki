# Getting Started

## Running the app

`joinfs-jfs-toolkit` is a plain HTML/CSS/JS app (ES modules) with no build step and no backend — it just needs to be served over `http://` (not opened as a `file://` URL, since browsers block ES module imports from `file://`).

Clone the repo, then serve it with any static file server, for example:

```sh
npx serve .
```

or, in VS Code, right-click `index.html` → **Open with Live Server**.

Then open the printed URL (e.g. `http://localhost:5500/`) in a Chromium-based browser (recommended — see [File System Access API](#file-system-access-api) below).

![Empty project — no tracks loaded yet](images/overview-empty.png)

## Loading your first tracks

There are two ways to add a track to the project:

- **Import button** (or `Ctrl+O`) — opens a file picker for `.jfs` and `.gpx` files.
- **Drag and drop** a `.jfs` or `.gpx` file onto the map or the timeline.

A `.jfs` file is decoded directly — if it contains multiple recorded aircraft, each one becomes its own independent track.

A `.gpx` file is routed through the real [`joinfs-gpx-to-jfs-webcomponent`](https://github.com/joeherwig/joinfs-gpx-to-jfs-webcomponent) converter, opened as a modal dialog so you can review/adjust the conversion (ICAO type, callsign, livery, ground-elevation correction, target build variant) before it's added to the project:

![The GPX-to-JFS conversion modal, embedded from the real gpx-to-jfs-webcomponent](images/gpx-import-modal.png)

Once loaded, tracks appear both on the map and as rows in the timeline below it:

![Two tracks loaded — one from GPX import, one from a .jfs file](images/overview-loaded.png)

## File System Access API

In Chromium-based browsers (Chrome, Edge), import/save use the native File System Access API (`showOpenFilePicker`/`showSaveFilePicker`). In other browsers, the app falls back to a standard `<input type=file>` picker and a Blob download for saving — everything still works, just without a native "Save As" dialog.

## Next steps

- [Map View](Map-View) — tile layers, altitude coloring, event markers
- [Timeline View](Timeline-View) — lanes, zoom/pan, scrubbing, playback
- [Editing Tracks](Editing-Tracks) — moving/removing tracks and saving
- [Keyboard Shortcuts](Keyboard-Shortcuts)
