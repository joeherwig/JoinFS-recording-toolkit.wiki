# Timeline View

The timeline is a video-editor-style view with one row per track along a shared time axis, shown below the map.

![Timeline with two track rows, each showing an altitude lane](images/overview-loaded.png)

## Rows and lanes

Each row has a sidebar (color swatch, callsign, three toggles, remove button) and a canvas band showing that track's data over time:

- **ALT** — altitude, filled area
- **SPD** — speed, stroked line
- **EVT** — gear/flaps/light event markers (see [Map View](Map-View))

The two data lanes are stacked and overlaid on the same row rather than shown side by side, and each toggle is independent — you can show altitude only, speed only, both, or neither (which collapses the row to a thin flat bar). On-ground stretches render in the same theme-tuned grey used on the map; airborne stretches use the same altitude-color ramp.

## Zoom, pan, and scroll

| Gesture | Effect |
|---|---|
| Mouse wheel | Zoom the timeline (independent of the map's zoom) |
| Ctrl + mouse wheel | Pan horizontally |
| Shift + mouse wheel, or the native scrollbar | Scroll vertically (when there are more tracks than fit) |
| Drag the playhead / scrubber | Jump to a specific time |

The time ruler stays pinned to the top while scrolling, so elapsed time since project start is always readable. Zooming keeps the current playhead position in view — it won't scroll off-screen mid-zoom, even during active playback. The first time tracks are loaded into an empty project, the timeline auto-fits to show the full duration of everything loaded; later additions/removals don't force a re-fit, so a zoom level you've since chosen is preserved.

## Playback

The transport bar (bottom left) has play/pause, a speed multiplier (`0.5x`–`50x`), and zoom +/- buttons. Press `Space` to toggle play/pause. Playback stops and resets to the start automatically when it reaches the end of the last track.

## Focus mode

Clicking a row's sidebar focuses that track, dimming and desaturating every other row (synced with the map — see [Map View](Map-View)#focus-mode). Clicking the focused row again, or pressing `Escape`, clears the focus.
