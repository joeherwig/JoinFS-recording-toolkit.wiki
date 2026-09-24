# Editing Tracks

The toolkit's editing model is deliberately small in v1: you can move a track in time, or remove it. There's no per-frame trimming or value editing.

## Moving a track in time

Drag a row's canvas body left/right in the [timeline](Timeline-View) (mouse or touch) to shift when that track's aircraft appears, relative to the rest of the project. This changes the track's time offset only — the underlying frame data is untouched until you save. A newly-imported track always starts at project time `t=0` until you move it.

## Removing a track

Click the **×** button on a row's sidebar to remove that track from the project entirely. This is immediate and not undoable — if you didn't mean to, re-import the source file.

## Saving / exporting

Press the **Save** button (or `Ctrl+S`) to export the whole project as a single `.jfs` file that JoinFS can load and play back. Before writing, all track offsets are rebased so the earliest effective frame time is ~0 (matching how JoinFS's own recorder shifts appended frame times), and every track still in the project is merged into one file — regardless of which source file(s) or GPX imports it originally came from.

### Build variant (FS2024 vs. other)

The toolbar's build-variant dropdown controls the tail layout written for each aircraft:

- **FS2024 (with livery)** — the 3-string tail layout, livery preserved when the source track has one. This is the default, since it's the most common current build.
- **Other builds** (FSX/P3D/MSFS2020/X-Plane) — the 2-string tail layout. Livery is **not** written at all in this format — not just left empty, the field is genuinely absent — so saving with this option drops livery information if the track had any.

Your choice is remembered in the browser (`localStorage`) and pre-selected the next time you open the app, so you don't need to re-pick it every session.

### Re-opening a saved project

There's no separate project file — re-opening the `.jfs` you exported is the way to resume editing later. Every track it contains loads back in exactly as it was when saved (offsets already baked in).
