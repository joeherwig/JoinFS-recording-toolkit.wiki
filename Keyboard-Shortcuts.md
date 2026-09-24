# Keyboard Shortcuts

| Key | Action |
|---|---|
| `Ctrl+S` | Save / export the project as a `.jfs` file |
| `Ctrl+O` | Import a `.jfs` or `.gpx` file |
| `Space` | Play / pause timeline playback |
| `L` | Cycle the map's tile layer (dark → OSM/light → satellite) |
| `Escape` | Clear the current track focus/selection |

Shortcuts are ignored while typing into a form control (e.g. the ICAO-type field in the GPX import modal), so they won't fire unexpectedly while you're filling in a form.

## Timeline gestures

These aren't keyboard shortcuts, but are the other input gestures worth knowing (see [Timeline View](Timeline-View) for detail):

| Gesture | Effect |
|---|---|
| Mouse wheel over the timeline | Zoom |
| Ctrl + mouse wheel | Pan horizontally |
| Shift + mouse wheel | Scroll vertically |
| Drag a row's canvas body | Shift that track's time offset |
| Drag the playhead | Scrub to a specific time |

## Language

There's no in-app language switcher (an earlier dropdown was removed because it had no visible effect on some setups). Instead, append `?lang=en` or `?lang=de` to the app's URL — otherwise it follows your browser's language settings automatically.
