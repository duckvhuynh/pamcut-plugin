# Tracking graphics on footage

Requires editor 0.1.5 or newer for planar tracks and 0.1.7 or newer for 3D camera tracks (`catalog_list` kind `tracking-mode` gives `trackKind` and `minimumEditorVersion`). Every track header in `document_get` has a `kind`:

- `planar`: follows one flat surface in a video clip (a parcel, a road, a roof, a wall) frame by frame, so a region outline, a logo or a label stays glued to it while the camera moves. The sections below up to "3D camera tracks" are about planar tracks.
- `camera`: a 3D solve of the drone or camera itself, made on the user's computer and imported into the editor. Graphics sit at real coordinates in the scene with correct parallax, and text and logos can stand upright on the ground. See "3D camera tracks (E5)".

## You cannot see the footage

- The server never analyses video and there is no tool that creates a track. Do not invent tracks, samples or corner positions.
- When the user wants graphics on their footage, ask them to make the track in the editor: select the video clip, open "Bám vào mặt phẳng", click the four corners of the flat surface (top-left, top-right, bottom-right, bottom-left on screen), analyse, then press "Áp dụng". Ask them which surface they picked and what it is.
- Then read the tracks: `document_get {projectId, sections: ["tracks"]}`. `projects_get` also shows `trackCount` when there are tracks.

## What a track header says

`document_get` returns headers only, never the per-frame samples (those stay in the track asset):

- `id` (pass it as `trackId`), `name`, `videoAssetId` (the video it follows; the video layer whose `assetId` is this plays it).
- `sourceSize {width, height}` and `referenceQuad`: the four corners the user clicked, in source pixels, ordered top-left, top-right, bottom-right, bottom-left.
- `sampleCount`, `rangeUs` (first and last tracked source time in microseconds) and `status {tracked, manual, lost}`: how many frames were followed automatically, fixed by hand, or lost.
- `geoCalibration` (optional): real longitude/latitude points the user matched to the image. Only then may a layer use `frame: "geo"`.

## Coordinates

With the default `frame: "reference"` a bound layer's `[lng, lat]` slots hold `[u, v]` on the reference image: `u = x / sourceSize.width` (0 left, 1 right) and `v = y / sourceSize.height` (0 top, 1 bottom). The surface outline is the reference quad divided by the source size: a quad `[[480,270],[1440,270],[1728,972],[192,972]]` in a 1920×1080 source is `[[0.25,0.25],[0.75,0.25],[0.9,0.9],[0.1,0.9]]`. Close a polygon ring by repeating its first point. Every coordinate must stay within 0–1 (TRACK_COORDS_OUT_OF_RANGE otherwise); the server never converts them.

With `frame: "geo"` the layer keeps real `[lng, lat]` and is projected through the track's geo calibration. Use it only when the header has `geoCalibration` (TRACK_GEO_UNCALIBRATED otherwise), and only with coordinates the user gave or a cited source states.

## Binding

Create the layer with its coordinates, then `bindLayerToTrack {layerId, trackId, videoLayerId?, mode?, frame?, outsideRange?}` in the same patch. The defaults fit almost every case: the screen clip of the track's video that overlaps the layer most, `plane` for polygons, routes and images, `screen-label` for text and callouts, `frame: "reference"` and `outsideRange: "hide"` (`hold` keeps the last pose after the tracked range). `catalog_list` kind `tracking-mode` lists the four ways:

| tracking-mode | Layer | How |
|---|---|---|
| plane-outline | polygon, route | Glowing outline of the surface: polygon ring = reference quad in `[u, v]` (R48). |
| plane-logo | image | Logo laid on the surface: `placement: "map"`, `geoCorners` = four `[u, v]` corners inside the quad (R49). |
| screen-label | callout, text | Upright label anchored to one point: callout `position`, or text with `map-flat`/`map-upright` placement whose `mapText.position` is the anchor (R50). |
| geo-region | polygon, route | Real lng/lat through `geoCalibration` (R51). |

- The video clip must be on screen (`placement: "screen"`); set it with `setSpatialPlacement` first (TRACK_VIDEO_PLACEMENT).
- Keep bound layers inside the video clip's time and the tracked range; outside it they hide (or hold).
- A route in the reference frame must be a drawn line (`source.kind: "manual"`, an `addLayer` route with `[u, v]` geometry), never an `addRoute` road route: a routed path is real lng/lat (TRACK_LAYER_UNSUPPORTED).
- A reference-bound layer has no place on the map: do not point camera shots, callout targets or darkness scopes at it (lint PC-TRACK-009). Point them at real map layers, or bind with `frame: "geo"`.
- Map-only effects are ignored on a bound layer and linted PC-TRACK-006: extrusion and massing, metric circles and measurement labels, flight arcs, 3D travellers, text thickness/altitude, callout distance labels.
- `unbindLayerFromTrack {layerId}` removes the binding and keeps the coordinates, which are still `[u, v]`: redraw or remove the layer afterwards (R52). Removing a bound layer needs no unbind first.

## Keep the tracked clip

- Never remove, replace or re-import the last clip that plays a tracked video. Without a clip the track header and its samples are deleted with it, its layers lose their binding, and you cannot recreate a track: only the user can, by analysing the video again in the editor. Removing one of several clips of the same video (a split) moves its bound layers to another clip.
- Keep that clip on screen. Moving it to a map, map-pin or ground placement while layers are bound to it is refused (TRACK_VIDEO_PLACEMENT on each bound layer's `trackBinding`); unbind those layers first only if the user asked to stop following the footage.
- Retime or trim the clip only as the user asks: the track follows source time, so the graphics stay on the surface, but they hide where the clip no longer shows the tracked range.
- Never edit `/tracks` with JSON Patch: a header that no longer matches its samples is refused (TRACK_SAMPLES_INVALID).

## Lost spans ("Cần chỉnh lại")

`status.lost > 0` means the tracker lost the surface on some frames (a cut, motion blur, water or foliage, something passing in front). The editor marks those spans "Cần chỉnh lại" on the track timeline and bound layers are not drawn there. You cannot see where they are: tell the user how many frames were lost and ask them to correct the spans in the editor (manual corners or control points) or to trim the clip, rather than shortening layers by guesswork. A track with `sampleCount: 0` has no data yet (PC-TRACK-007): ask the user to analyse it.

## Local footage and previews

Tracked footage is often a large file the user keeps on their own computer: its video asset has `storage: "local"` and is never uploaded. Server previews and renders cannot read it, so they draw a slate "Video cục bộ không có trên máy này" in the video's place with the bound graphics on top. That is expected: check that labels and outlines exist and read well, not how they sit on the footage, and tell the user to check placement and export in the editor on the computer that has the video. Do not report the slate in a preview image as an error.

## 3D camera tracks (E5)

A camera track is the solved camera of every frame of one shot (where the drone was and where it looked), plus a few thousand sparse 3D points of the scene. Once it is registered to real coordinates, a polygon, route, label or upright text placed at real `[lng, lat]` is drawn where that place is in the footage, frame after frame, with the parallax of a real object.

### How the user makes one (you cannot)

- The solve runs only on the user's own computer, with the companion command line `pamcut-camera` (it uses COLMAP). Nothing is uploaded and there is no MCP tool that solves a camera, uploads footage or creates a track. Never ask the user to upload the video, never offer to analyse it, and never claim a camera track exists until `document_get {projectId, sections: ["tracks"]}` lists one with `kind: "camera"`.
- Tell the user the steps in the editor's words:
  1. `pamcut-camera probe <video>` lists the shots (scene cuts) with their start and end times. A solve needs one continuous shot that moves (an orbit or a fly-over); a cut breaks it.
  2. `pamcut-camera solve <video> --shot <n> --out <name>.pmcam` solves that shot (add `--mask x,y,w,h` over a watermark or burned-in caption, `--srt <file>` for DJI telemetry). It prints progress and a report; `pamcut-camera inspect <name>.pmcam` summarises the result.
  3. In the editor, select the video clip, open "Bám camera 3D", import the `.pmcam` file, then register it: match at least 3 recognisable points on the video (corners of a building, a road junction, a parcel corner) to real places on the map. The dialog shows each point's error; points under 4 px are good.
- Then read the tracks again. Ask the user what the shot shows and for the real coordinates or the names of the places to mark: you cannot see the footage either.

### What a camera header says

`document_get` (sections `["tracks"]` or the whole document) returns headers only, never the poses or sparse points (they stay in the track asset):

- `id` (pass it as `trackId`), `name`, `kind: "camera"`, `videoAssetId` (the video the solve belongs to).
- `sourceSize` and `intrinsics {model, fx, fy, cx, cy, distortion}`: the solved lens, in source pixels.
- `sampleCount` (one pose per decoded frame), `pointCount` (sparse points), `rangeUs` (first and last solved source time, microseconds) and `status {solved, lost}`. Bound layers are not drawn on lost frames.
- `groundPlane`: the solve's ground, which defines the `local` frame.
- `registration` (only once the user registered the track): `method` (`points` or `telemetry`), `origin {lng, lat, altM}` (the site datum), `pointCount` (control points), `rmsM`/`maxM` (fit error in metres) and `rmsPx`/`maxPx` (error on the video at 1080p). Without it the track has no real coordinates.

### Frames and coordinates

Camera bindings always use `mode: "world"`. `frame` decides what the layer's `[lng, lat]` slots mean:

- `geo` (the default when the header has `registration`): real `[lng, lat]`. Heights are metres above the registration origin, so `altitudeMeters: 0` stands on the registered ground. Use only coordinates the user gave or a cited source states.
- `local` (the default without a registration): the solve's own ground frame, scaled so the camera's median height above the ground is 1. The slots hold ground `[x, y]` and heights in that unit: 1 is "as high as the drone flies", never metres (the metric scale exists only in a registration). You cannot see where anything is in it, so for real placement and real sizes ask the user to register the track and use `geo`. If the user wants a placeholder before that, put it near `[0, 0]` (the ground under the shot's centre) and size it relative to the flying height: upright text about 0.3–0.5 wide, a logo about 0.1–0.2 tall, a parcel outline about 0.5–1 across, then ask the user to check it in the editor. TRACK_CAMERA_UNREGISTERED means `geo` was asked for an unregistered track.

Coordinates are never converted between frames. Planar modes (`plane`, `screen-label`) and the `reference` frame never bind a camera track (TRACK_KIND_MISMATCH, lint PC-TRACK-011); leave `mode` and `frame` out to get the defaults.

### What binds in world mode

| tracking-mode | Layer | How |
|---|---|---|
| world-outline | polygon, route | Parcel outline or route at real `[lng, lat]`, lying on the ground with parallax (R58). A road route from `addRoute` binds in `geo` only; in `local` draw it by hand. |
| world-upright-text | text | `textPlacement: "map-upright"` with `mapText {position, altitudeMeters, widthMeters, bearing, thicknessMeters: 0}`: letters standing on the ground at `position`, `widthMeters` wide, facing along `bearing` (R59). |
| (ground text) | text | `textPlacement: "map-flat"` with the same `mapText`: letters painted flat on the ground at `position`, foreshortened with the camera. |
| (point label) | text | `textPlacement: "map"`: an upright, screen-facing label anchored at `mapText.position`. |
| world-upright-text | image | A logo or sign standing on the ground: `bindLayerToTrack {..., upright: {position, altitudeMeters, heightMeters, widthMeters?, bearing}}` puts the image on map placement and binds it in one step (R61). Width defaults to the image's aspect. Four `geoCorners` lay it on the ground instead. |
| (label) | callout, text | A callout's `position` is its anchor in the scene; its `offset` draws the stem up to the card, which stays upright and readable (R60). |

- Heights are real: an upright sign 8 m tall next to a 3 m fence looks like it. Pick `heightMeters` and `widthMeters` the user would recognise, and keep text and logos near what they label.
- `bearing` is clockwise from north: 0 reads left to right towards the east. Turn it to face where the drone looks from (ask the user if you do not know).
- Stacking is automatic. Within each contiguous run of world-mode layers bound to the same camera track and clip, ground geometry (polygons, routes, ground images, flat text) draws first, then upright layers (upright text and images, map labels, callouts) far to near by camera depth at each frame. Layers that draw nothing at that frame (hidden, out of range, audio) do not split a run. So swapping two such layers in the list changes nothing on screen. To force one on top, bind it differently or put a non-camera layer between them.
- `updateLayer` edits a bound layer in place: move `mapText.position`, change `upright.heightMeters`, retime it. An image `upright` outside a camera world binding is refused (TRACK_UPRIGHT_UNBOUND, lint PC-TRACK-012).
- A polygon or route the user drew on the footage in the editor (editor 0.1.13 or newer) can carry `trackBinding.altitudes`: the height of each stored position above the frame's ground (metres in `geo`, solve units in `local`), so its corners sit on uneven terrain. Leave it as it is. It only applies while it has one entry per position, so an edit that adds or removes positions puts the whole shape back on the ground; ask the user to redraw it on the footage instead.
- Thickness and other map-only effects (extrusion, massing, metric circles, flight arcs, 3D travellers) are ignored on bound layers and linted PC-TRACK-006; keep `thicknessMeters` at 0.
- `unbindLayerFromTrack` removes the binding; an upright image goes back to screen placement.
- The rules of "Keep the tracked clip" above apply unchanged: never remove the last clip of the solved video, keep it on screen, and never edit `/tracks` with JSON Patch (TRACK_SAMPLES_INVALID; for camera tracks the intrinsics and registration residuals are checked against the poses too).

### Accuracy and lost frames

`registration.maxPx` above 4 (lint PC-TRACK-013) means some control points miss by more than 4 px at 1080p: graphics may sit visibly off. Tell the user which numbers you see and ask them to fix or add control points in "Bám camera 3D"; do not move layers by guesswork to compensate. `status.lost > 0` means frames the solver could not place (fast turns, blur, cuts): bound layers hide there. Ask the user to solve another shot or trim the clip. Previews of local footage show the slate "Video cục bộ không có trên máy này" with the graphics drawn over it, as for planar tracks: check that the graphics exist and read well, and let the user check placement and export in the editor on the computer that has the video.

## Occlusion behind foreground objects (E5.2)

Requires editor 0.1.9 or newer. A camera track can have `occluders`: foreground objects the user masked (a tree row, a building, a pole) so graphics placed behind them disappear behind them, glow and shadows included, and come back as the drone moves past.

### How the user makes them (you cannot)

- The masks are made on the user's computer with `pamcut-camera segment` (SAM 2): in "Bám camera 3D", step "Vật che", the user clicks a few + and − points on one frame per object and names it ("Hàng cây"), runs the command the editor shows, and imports the `.pmmask` file. Corrections are more clicks on a bad frame and another run. There is no MCP tool that segments footage or uploads a mask, and the footage is never uploaded.
- Never invent occluders or edit their `maskAssetId`, `maskSha256` or `objectId`: a mask made on another video, other camera samples or without that object is refused (TRACK_MASK_INVALID, lint PC-TRACK-014).

### What an occluder says

`document_get` lists each occluder of a camera track, never the mask itself: `id`, `name`, `objectId`, `enabled`, `growPx` (−32 to 32: grows or shrinks the mask edge), `featherPx` (0 to 32: softens it), and the mask figures `frames`, `presentFrames` (frames where the object is visible), `absentFrames` (frames where it is out of view: an empty mask, not a failure), `coveragePct` (mean share of the frame it covers), `depthKnownPct` and `lowConfidenceFrames` (visible frames where the segmentation is unsure). `maskSummary: "unavailable"` means the mask could not be read yet: read again.

- Depth decides what is behind: on each frame a layer hides under an occluder only where the mask covers it and the object is nearer to the camera than the layer (its anchor, or the centre of a polygon or route). Where the object's depth is unknown it counts as in front of everything, so a low `depthKnownPct` hides more than you might expect.
- Many `lowConfidenceFrames` mean the mask may slip off the object there: tell the user and ask them to add corrective clicks in "Vật che" rather than retiming layers by guesswork.

### Per layer: `occlusion`

A layer bound to a camera track has `trackBinding.occlusion` `auto` (the default when absent: hidden behind nearer occluders) or `off` (always drawn over the footage, for titles and labels that must stay readable). Set it with `bindLayerToTrack {..., occlusion}`; binding the same layer again to the same track without it keeps its mode (another track starts from `auto`). Planar tracks have no occluders: occlusion on them is refused (TRACK_OCCLUSION_UNSUPPORTED, lint PC-TRACK-015). Turn an occluder off or soften it for every layer with JSON Patch on `/tracks/<i>/occluders/<j>/enabled`, `growPx` or `featherPx` only. R62 puts a project name behind a tree row.
