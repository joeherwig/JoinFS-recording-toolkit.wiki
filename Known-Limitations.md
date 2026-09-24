# Known Limitations

These are v1 scope cuts, documented deliberately rather than silently — see [PLAN.md](https://github.com/joeherwig/joinfs-jfs-toolkit/blob/main/PLAN.md) for the full implementation plan and rationale behind each.

- **Non-aircraft scenery objects (`Obj[]`) are dropped on save.** They're not visualized or editable, and a project containing them shows a warning banner rather than silently losing them.
- **Livery is only preserved when saving with the FS2024 build variant.** The "other builds" (FSX/P3D/MSFS2020/X-Plane) tail layout has no livery field at all — see [Editing Tracks](Editing-Tracks#build-variant-fs2024-vs-other).
- **Event markers only recognize a fixed set of simulator variables** — gear position, flaps position, and light states/strobe. Other recorded variables are preserved byte-for-byte on save but don't produce a marker.
- **No per-frame trim/split or value editing.** Editing is whole-track time-shift and whole-track removal only — see [Editing Tracks](Editing-Tracks).
- **Tail-layout detection on read is a heuristic**, not a guarantee (the `.jfs` format has no explicit marker for which build variant wrote a file at certain version boundaries). A post-load sanity check (track count, callsigns, frame counts) is the safety net for genuinely ambiguous files — if something looks obviously wrong after loading, it's worth double-checking the source file.
- **The playhead marker is a simple rotated arrow**, not a full aircraft-type-shaped icon. An icon upgrade (matching `joinfs-map-websocket-webcomponent`'s aircraft-icon pipeline) is a deferred follow-up.
- **Control-surface deflections and angular velocity/acceleration are read but not modeled or exposed** by the toolkit — they're always written back as zero/neutral on save. See `docs/format-notes.md` in the main repo.
- **GPX import requires an extra modal step.** It embeds the real `joinfs-gpx-to-jfs-webcomponent` converter (not a silent/automatic reimplementation) so you can review/adjust the conversion — see [Getting Started](Getting-Started).
- **No project-file/autosave format.** Re-opening the exported `.jfs` is the resume-editing workflow.
