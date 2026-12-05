document_patch operations
operations (1-200) run in order. RFC 6902 JSON Patch (add/remove/replace/move/copy/test, JSON Pointer paths into the document) can be mixed with the operations below; at most 50 of the elements may be operations from the list below (more is PATCH_INVALID with code TOO_MANY_OPERATIONS; split the patch). Frames are integers at 30 fps (seconds x 30 = frames).
Input: {projectId, baseRevision, operations, dryRun?}. Result: revision, summary, warnings, editorUrl, createdIds (operation index -> id of the layer, group, dataset or keyframe it created, else null). A patch that changes nothing returns unchanged: true and saves no revision.
- dryRun saves nothing but still calls providers (places, routing, regions) and counts against the user's place and region quota.
- There is no product duration ceiling. A blank project starts at 360 frames (12 s at 30 fps). For a 30 s edit at 30 fps, read the current duration and, if it is below 900, start the patch with `{"op":"replace","path":"/composition/durationFrames","value":900}` before adding layers or shots. Keep a longer duration. Layers inserted inside the current video are capped at its end, while inserting at or past the end can extend it. `fitDuration` fits the timeline to the content end.
- To reference a new layer later in the same patch, pass your own UUID id to addLayer/addEffectPreset/addRoute/addRegion/addMedia/addNarration and use it as layerId afterwards.
- Map-pin tracked text sources cannot be removed by the server (DETACH_NEEDS_EDITOR); the user removes them in the editor.
- projects_create {title, templateId, values?, aspectRatio?, idempotencyKey?} makes a project from a whole-project template (yours, a gallery-template, or a builtin-template with scope "project"; one with scope "layers" is inserted with insertTemplate). values follow the rules of insertTemplate below; leave out aspectRatio to get the template's own frame (another frame it is not authored for is TEMPLATE_ASPECT_UNSUPPORTED). The same idempotencyKey (UUID) makes a retry safe.

## Operations (one JSON example each)

### addLayer

New layer with editor defaults at atFrame (default 0). props merge first, then the clip shifts by atFrame minus its startFrame (default 0); endFrame and route reveal frames shift by the same amount. If inserted inside the current video, the end is capped at the video end. Set props.startFrame equal to atFrame to keep props.endFrame absolute, or use retimeLayer afterwards. position [lng, lat] defaults to the camera centre; id (your new UUID) lets later operations refer to it.

```json
{"op":"addLayer","type":"text","props":{"text":"Hanoi"},"atFrame":0,"id":"11111111-1111-4111-8111-111111111111"}
```

### updateLayer

Merge fields into a layer. id and type cannot change.

```json
{"op":"updateLayer","layerId":"11111111-1111-4111-8111-111111111111","props":{"text":"Ha Noi"}}
```

### updateLayer

Polygon `extrusion` (editor 0.1.4+): enabled, style solid or glass, baseMeters and heightMeters 0-100000, color (default the fillColor), opacity 0-1, wallTint, rim {enabled, color, widthPx 0.5-24, opacity 0-1, verticalEdges}. Polygon `massing`: enabled, mode illustrative or footprints, seed (integer), density 0-1, minHeightMeters and maxHeightMeters 0-1000 (min not above max), footprints (at most 200 {id, ring, heightMeters, baseMeters?}, closed rings of at most 64 points), color, opacity. In updateLayer and addLayer props the object you send is merged over the layer's current one (extrusion rim merged the same way), so `{"extrusion": {"heightMeters": 600}}` keeps the glass style and rim and `{"massing": {"density": 0.8}}` keeps footprints mode and its footprints. An existing value always wins over the defaults, including `enabled: false`: send `enabled: true` to turn a disabled extrusion, rim or massing back on. Fields neither sent nor already set take the defaults (extrusion: enabled, solid, base 0, height 300, opacity 1 or 0.35 for glass, no rim unless rim is given; a given rim defaults to #FACC15, 3 px, opacity 1; massing: enabled, illustrative, seed 1, density 0.5, 12-60 m); Changing style without sending opacity moves an opacity still at the old style's default (1 solid, 0.35 glass) to the new style's default; an opacity you set (for example 0.6) is kept. null removes the whole field; null is not accepted inside a partial (for example rim: null). To hide the rim send `rim: {"enabled": false}`; to drop an optional key (color, wallTint, rim, footprints) send `extrusion: null` or `massing: null`, then the new object in a later operation of the same patch. Out-of-range values fail with EXTRUSION_INVALID or MASSING_INVALID, path /operations/<i>/props/<field>/<key>; on another layer type with LAYER_TYPE_MISMATCH. Heights are presentation values, not survey data; label illustrative massing as illustrative (recipes R44-R47).

```json
{"op":"updateLayer","layerId":"11111111-1111-4111-8111-111111111111","props":{"extrusion":{"enabled":true,"heightMeters":200,"rim":{"color":"#FACC15"}}}}
```

### retimeLayer

Change startFrame and/or endFrame. Retiming writes what the editor writes for the same change, chosen by the edges you change: startFrame alone is the start trim handle (the clip's content keeps its time: chart/data reveal and exit, route reveal, media source start and animation offsets follow); endFrame alone is the end trim handle; both (including the same length at a new start) move the clip to startFrame with its content and intro, then trim the end. A video, audio or Lottie start before its source is PATCH_INVALID with code RETIME_BEFORE_SOURCE, naming the earliest start frame. Narration sentence times count from the layer start, so startFrame alone on a voiced narration layer shortens it under its audio and is PATCH_INVALID "Câu thuyết minh vượt khỏi lớp."; to move it, give startFrame and endFrame with the same length (or set atFrame in addNarration).

```json
{"op":"retimeLayer","layerId":"11111111-1111-4111-8111-111111111111","startFrame":30,"endFrame":150}
```

### removeLayer

Remove layers and detach what followed them. One locked layer fails (LAYER_LOCKED); among several, locked layers are skipped with a warning, and if all are locked nothing changes.

```json
{"op":"removeLayer","layerIds":["11111111-1111-4111-8111-111111111111"]}
```

### groupLayers

Group layers; createdIds holds the group id. Locked layers among several are left out with a LAYER_LOCKED warning; if all are locked it fails with LAYER_LOCKED.

```json
{"op":"groupLayers","layerIds":["11111111-1111-4111-8111-111111111111","22222222-2222-4222-8222-222222222222"],"name":"Intro"}
```

### setCameraKeyframe

Camera keyframe at a frame (pitch and bearing default to the current values). Bearing is in degrees in `[0, 360)`, with `0` north up. Normalize imported bearings with `((bearing % 360) + 360) % 360` before sending either this operation or a JSON Patch to a camera keyframe (`-15` → `345`, `360` → `0`). `mapText.bearing` is a separate text-plane rotation and accepts signed degrees from `-3600` to `3600`.

```json
{"op":"setCameraKeyframe","frame":60,"center":[105.85,21.03],"zoom":9,"pitch":30,"bearing":0}
```

### applyCameraPreset

Camera move over `frames` frames that starts from the camera at `frame` (frame the subject there first with setCameraKeyframe). preset (catalog_list camera-preset): tilt, orbit, flyIn, pullOut, swoop, hold. It replaces the camera keyframes inside the move; a move that overlaps a camera shot is PATCH_INVALID. createdIds holds its first keyframe.

```json
{"op":"applyCameraPreset","preset":"orbit","frame":0,"frames":90,"easing":"easeInOut"}
```

### applyPreset

Exactly one of {layerIds, textPresetId} (text layers), {layerIds, chartPresetId} (chart layers), {layerIds, captionPresetId} (narration layers), {layerIds, presentationPresetId} (existing asset-backed image/callout), {layerIds, extrusionPresetId, overrides?} (polygon layers), or {layerIds, kind, patch} (style patch for that layer kind). Ids come from catalog_list (text-style, chart-preset, caption-preset, presentation-preset, extrusion-preset). Non-matching layers are skipped with a warning; a single non-matching layer fails with LAYER_TYPE_MISMATCH.

```json
{"op":"applyPreset","layerIds":["11111111-1111-4111-8111-111111111111"],"textPresetId":"headline"}
```

### applyPreset

extrusionPresetId (solid-island, glass-block, soft-slab, growing-district) replaces the polygon's extrusion and resets extrusion animation: every extrusion.* key (height, base, opacity, colour, rim width, opacity and colour) is removed, so a non-growth preset after growing-district stops the growth; geometry, massing and other keys stay. Re-run applyGroupHighlight afterwards if needed. overrides takes extrusion fields except enabled (style, baseMeters, heightMeters, color, opacity, wallTint, a partial rim) and, for growing-district, durationFrames (growth from 0 at the clip start, default 45, clamped to the clip). growing-district replaces earlier height keys. Bad overrides fail with EXTRUSION_PRESET_INVALID at /operations/<i>/overrides/<key>. A growth track that would push the layer past 120 keys also fails with EXTRUSION_PRESET_INVALID, reported at /operations/<i> with the schema pointer (for example /numericAnimation/keys) in the message; with several layers that layer is skipped with PRESET_SKIPPED.

```json
{"op":"applyPreset","layerIds":["11111111-1111-4111-8111-111111111111"],"extrusionPresetId":"growing-district","overrides":{"heightMeters":240,"durationFrames":60}}
```

### applyLineStyle

Apply a `catalog_list` `line-style` preset to routes or polygons. `overrides` accepts style fields only, never geometry, IDs, targets or timing. Keep complete nested objects when overriding. A single missing, locked or nonmatching layer fails; in a multi-selection it is skipped with a warning. Unknown preset IDs fail with PRESET_NOT_FOUND. Replacing bands/paints prunes keys whose stable colour targets no longer exist.

```json
{"op":"applyLineStyle","layerIds":["11111111-1111-4111-8111-111111111111"],"presetId":"looping-comet"}
```

### setLayerAnimationKey

Merge numeric `values` and/or `colorValues` at an absolute document `frame` inside an unlocked layer. Existing key IDs and other channels remain. Colour entries are `{channel,id?,color}` with six-digit hex; scalar channels include strokeColor, fillColor and color; text uses text.fill/text.stroke, bands use strokeBand plus their stable id, gradient stops use gradient.fillColor (or gradient.text) plus the stop id. Extruded polygons add numeric extrusion.heightMeters, extrusion.baseMeters, extrusion.opacity, extrusion.rim.widthPx, extrusion.rim.opacity and colour extrusion.color, extrusion.rim.color (rim channels need a rim). Only an existing visible target can be keyed; gradients never turn into solids implicitly. Destination-key easing applies to the incoming interval; colours interpolate in OKLab. The layer source offset preserves keys after trimming. Empty payloads and invalid channels/bounds are refused atomically. Path highlight period uses frames and integrates reciprocal period, including fractional export subframes.

```json
{"op":"setLayerAnimationKey","layerId":"11111111-1111-4111-8111-111111111111","frame":90,"values":{"opacity":1},"colorValues":[{"channel":"strokeColor","color":"#22c55e"}],"easing":"easeInOut"}
```

### applyGroupHighlight

Light polygons one after another with ordinary keyframes (no runtime state). Exactly one of groupId (members in document order) or layerIds (in that order); order lists the ids to light, in sequence, and leaves other members untouched. With R = rampFrames (default min(10, stepFrames / 2)): all lit layers dim to dimOpacity over [startFrame, startFrame + R]; layer i rises over R from startFrame + R + i x stepFrames to highlight (opacity default 1, optional heightMeters, color, rimColor, glowIntensity 0-4), holds holdFrames and dims again; restore (default true) returns every layer to its earlier values after the last one. Keys merge with existing ones (same targets inside the window are replaced, so a rerun is idempotent). Atomic: a member that is not a polygon fails with LAYER_TYPE_MISMATCH, a locked one with LAYER_LOCKED. A highlight channel a layer lacks (heightMeters or color without extrusion, rimColor without a rim) is skipped with warning GROUP_HIGHLIGHT_SKIPPED.

```json
{"op":"applyGroupHighlight","layerIds":["11111111-1111-4111-8111-111111111111","22222222-2222-4222-8222-222222222222"],"startFrame":30,"stepFrames":30,"holdFrames":15,"dimOpacity":0.35,"highlight":{"heightMeters":300,"rimColor":"#FFFFFF"}}
```

### applyMapLook

Patch the document's map look: stylePresetId (catalog_list map-style), buildings3d, language, font, scaleFactor, labelVisibility, boundaryVisibility, roadVisibility, mapDarkness (0-1), grade, isolationBackground. If you include `grade`, supply all five fields (`exposure`, `contrast`, `saturation`, `temperature`, `tint`). The patch replaces the grade object whole. Start from the saved `/map/grade` when changing one channel, or from the neutral values `0, 1, 1, 0, 0` in that order when there is no grade.

```json
{"op":"applyMapLook","patch":{"stylePresetId":"streets","grade":{"exposure":0,"contrast":1,"saturation":0.85,"temperature":0,"tint":0}}}
```

### addEffectPreset

Layer from catalog_list kind effect-preset (a marker, amenity pin, styled text, callout or arrow) at position (default the camera centre). span is the length of an arrow in degrees (default 0.004). Optional id (your new UUID) lets later operations refer to it.

```json
{"op":"addEffectPreset","presetId":"marker-dot-pulse","atFrame":30,"position":[105.85,21.03]}
```

### addDataset

Add a table: exactly one of dataset (full object) or sample (cities, stores, asean-gdp, monthly-revenue, visitor-mix). createdIds holds the dataset id.

```json
{"op":"addDataset","sample":"cities"}
```

### addDataLayer

Map layer showing a dataset.

```json
{"op":"addDataLayer","datasetId":"33333333-3333-4333-8333-333333333333","atFrame":0}
```

### addChartLayer

Chart of a dataset; kind optional. Optional id (your new UUID) lets a later updateLayer in the same patch style it.

```json
{"op":"addChartLayer","datasetId":"33333333-3333-4333-8333-333333333333","kind":"bar","atFrame":0}
```

### addChartLayer

Waffle, gauge and pictogram need the capacity the user supplied in settings, keyed by the same kind: waffle {rows, columns, total} (rows and columns 1-20, at most 400 cells), gauge {min, max} (max above min), pictogram {rows, columns, unitsPerIcon} (at most 400 icons and rows x columns x unitsPerIcon at most 1e12). Never infer a denominator. Thresholds are added afterwards with updateLayer (recipes R37, R38).

```json
{"op":"addChartLayer","datasetId":"33333333-3333-4333-8333-333333333333","kind":"gauge","settings":{"gauge":{"min":0,"max":100}},"id":"44444444-4444-4444-8444-444444444444"}
```

### fitDuration

Fit the duration to the end of the content (speeds are not changed).

```json
{"op":"fitDuration"}
```

### addRoute

Route through 2-10 points: exactly one of placeIds (from places_search) or waypoints [lng, lat]. profile manual/flight joins the points; driving/walking/cycling use the routing service and fail with its code (ROUTE_NOT_FOUND, ROUTE_TOO_COMPLEX, ROUTE_PROFILE_UNAVAILABLE) instead of drawing a straight line.

```json
{"op":"addRoute","placeIds":["place-id-1","place-id-2"],"profile":"driving","atFrame":0,"id":"22222222-2222-4222-8222-222222222222"}
```

### addRoute

Consecutive points must be at most 950 km apart in a straight line (ROUTE_TOO_LONG names the leg); for a longer trip add stops in between, in the same addRoute (Hà Nội, Huế, TP.HCM works; Hà Nội, TP.HCM does not). Each leg counts once against the route quota. Very detailed routes are simplified to 5000 points.

```json
{"op":"addRoute","waypoints":[[105.85,21.03],[106.7,10.78]],"profile":"driving"}
```

### addRoute

Same with coordinates.

```json
{"op":"addRoute","waypoints":[[105.85,21.03],[106.7,10.78]],"profile":"flight"}
```

### addRegion

Boundary polygon for a regionId from regions_search (vn-current, vn-legacy, gbopen-<ISO3>, country:<ISO3>). Pass the revision regions_search returned when its result has one (it has none for a search without level outside the Vietnam tables; never for country:); REGION_REVISION_CHANGED means the data was rebuilt: search again or leave revision out. focus: true also sets a camera keyframe at atFrame framing the region.

```json
{"op":"addRegion","regionId":"country:VNM","atFrame":0,"focus":true}
```

### insertTemplate

Insert a template (yours, or a builtin-template with scope "layers" or a gallery-template id from catalog_list) as one group at atFrame; values keyed by the template's input ids. A built-in template has no files; packaged media of the others is copied (max 10 copies a minute; dryRun copies nothing).

- Required inputs (catalog_list required: true; figures, dates, names, sources) take the user's own values. One left out, blank or at its placeholder default fails with TEMPLATE_VALUES_REQUIRED, which lists each input's id and label: ask the user for those, never invent them.
- A template authored for some frames only (aspectRatios) fails with TEMPLATE_ASPECT_UNSUPPORTED in a project of another frame.

Values by input type (a value of the wrong shape is refused with TEMPLATE_VALUES_INVALID):
- number: a finite number.
- boolean: true or false.
- location: one position [lng, lat].
- route: at least two positions [lng, lat].
- enum: one of the input's options.
- area: a regionId from regions_search, as the string, {regionId} or {regionId, revision} (only with a revision the search returned; leaving it out takes the current boundary). The server looks up its boundary like addRegion (an id without one is REGION_NOT_FOUND); the template's region polygon becomes that boundary and the layers and camera placed on it move with it. The value is kept as the plain regionId.
- dataset: {dataset, columns}, where dataset is a table like the one addDataset takes and columns maps each column id of the template's table to a column id of yours; leave it out to keep the template's table.
- text: a string (the other string inputs, such as multiline, color and font, also take a string).

```json
{"op":"insertTemplate","templateId":"33333333-3333-4333-8333-333333333333","values":{"title":"Hello"},"atFrame":0}
```

### addNarration

New narration layer read from exactly one of script (plain text, split into sentences) or srt (SubRip cues, kept at their times), at most 1 MiB of UTF-8, like a script file dropped in the editor. A script layer starts at atFrame (default 0); an SRT layer starts at 0 (atFrame is refused). The video grows to fit the narration. voice {engine: vieneu or kokoro, id} takes an id from narration_voices (default id "default"); style natural, news or story sets speed and the pause between sentences; speed 0.7-1.5 overrides it; captions merges over the defaults: mode off, sentence, karaoke (default), highlight, reveal or word, rect {x, y, width, height} (0-1 of the frame), fontFamily, fontSize, fontWeight, color, highlightColor, background none, box or shadow, backgroundColor, align, maxLines 1-3. Text only: the audio comes from narration_generate. id (your new UUID) lets later operations refer to it.

```json
{"op":"addNarration","script":"Xin chào Hà Nội. Hôm nay chúng ta đi dạo quanh hồ Gươm.","voice":{"engine":"vieneu","id":"default"},"style":"story","captions":{"mode":"word","fontSize":60},"atFrame":30,"id":"11111111-1111-4111-8111-111111111111"}
```

### addNarration

Same from SRT cues.

```json
{"op":"addNarration","srt":"1\n00:00:00,000 --> 00:00:02,500\nXin chào.\n\n2\n00:00:03,000 --> 00:00:05,000\nĐây là Hà Nội.\n"}
```

### updateNarration

Edit a narration layer like its panel: voice, style, speed and captions (merged over the current ones), and/or a new script or srt that replaces every sentence (an SRT moves the layer to frame 0). A new script drops the generated audio; its file is deleted after the save, so run narration_generate again. Not a narration layer: LAYER_TYPE_MISMATCH; locked: LAYER_LOCKED.

```json
{"op":"updateNarration","layerId":"11111111-1111-4111-8111-111111111111","script":"Câu mới thứ nhất. Câu mới thứ hai.","speed":1.1,"captions":{"mode":"highlight"}}
```

### setSpatialPlacement

Set one layer's explicit placement with validated settings, preserving dormant layouts. The layer or its group must be unlocked. Modes and complete settings are documented in reference_get topic spatial-media. Incompatible layer/mode pairs fail with SPATIAL_PLACEMENT_INVALID and the patch remains atomic.

```json
{"op":"setSpatialPlacement","layerId":"11111111-1111-4111-8111-111111111111","placement":"site-ring","settings":{"siteRing":{"enabled":true,"radiusXMeters":100,"radiusYMeters":60,"altitudeMeters":100,"bearingDeg":0,"tiltDeg":30,"rollDeg":0,"color":"#22D3EE","widthPx":2}}}
```

### addMedia

Optional placement/settings apply the same validated spatial-media contract at creation. Both must be supplied together. Legacy calls without them keep their existing behavior.

Put a ready asset of this project (from assets_complete, assets_import_url or assets_import_catalog) into the document as an image, video, audio, Lottie or 3D model layer starting at atFrame, like the editor's media import. position [lng, lat] places a model (default the camera centre). A built-in track keeps its library name; a built-in sound effect has no fades. id (your new UUID) lets later operations refer to it. Fonts, shaders and track samples (planar or camera) are not layers (ASSET_NOT_MEDIA).

```json
{"op":"addMedia","assetId":"22222222-2222-4222-8222-222222222222","atFrame":0,"id":"11111111-1111-4111-8111-111111111111"}
```

### bindLayerToTrack

Glue a polygon, route, map-placed image, map-placed text or callout to a track the user made in the editor (list them with document_get sections ["tracks"]; tracks cannot be created and cameras cannot be solved over MCP). videoLayerId defaults to the screen clip of the track's video that overlaps the layer most; outsideRange is hide (default) or hold. Coordinates are never converted. The layer or its group must be unlocked. See reference_get topic tracking.

- Planar track (`kind: "planar"`): mode defaults to plane for polygons, routes and images and screen-label for text and callouts; frame defaults to reference, where the layer's [lng, lat] slots already hold reference-image [u, v] in 0-1 (u right, v down); geo needs the track's geoCalibration.
- Camera track (`kind: "camera"`): mode is world. frame defaults to geo when the header has a registration: real [lng, lat], altitudes in metres above the registration origin. Without one it is local: ground-frame [x, y] of the solve. An image stands upright with `upright {position, altitudeMeters, heightMeters, widthMeters?, bearing}` given in this operation (the image goes to map placement without corners), or lies on the ground with four geoCorners. Text binds with textPlacement map (a label at mapText.position), map-flat (lying on the ground) or map-upright (standing on the ground). `occlusion` is `auto` (the default: the layer hides where one of the track's `occluders` is in front of it) or `off` (always drawn over the footage); binding the layer again to the same track without it keeps the mode it had (binding it to another track starts from `auto`). Planar tracks have no occluders (TRACK_OCCLUSION_UNSUPPORTED).

```json
{"op":"bindLayerToTrack","layerId":"11111111-1111-4111-8111-111111111111","trackId":"33333333-3333-4333-8333-333333333333","outsideRange":"hide"}
```

```json
{"op":"bindLayerToTrack","layerId":"22222222-2222-4222-8222-222222222222","trackId":"44444444-4444-4444-8444-444444444444","upright":{"position":[106.702,10.778],"altitudeMeters":0,"heightMeters":12,"bearing":30}}
```

```json
{"op":"bindLayerToTrack","layerId":"55555555-5555-4555-8555-555555555555","trackId":"44444444-4444-4444-8444-444444444444","occlusion":"off"}
```

### unbindLayerFromTrack

Remove a layer's track binding. Its coordinates stay as stored (still [u, v] for the reference frame, ground units for the local frame), so move or redraw the layer before showing it on the map. An upright image loses its upright placement and goes back to screen placement. A layer that is not bound is left unchanged.

```json
{"op":"unbindLayerFromTrack","layerId":"11111111-1111-4111-8111-111111111111"}
```

## Errors (PATCH_INVALID.errors[].code or the tool error code) and the next step

- PATCH_INVALID: Nothing saved. errors[] has path (/operations/<i> or a document JSON pointer), message and code. Fix those operations and resend.
- REVISION_CONFLICT: The project changed since baseRevision. Read it again, reapply, retry with currentRevision.
- LAYER_NOT_FOUND: A layerId is not in the document. Re-read the layer ids. applyPreset and applyLineStyle with several layers skip an unknown id with a warning; other operations fail the whole patch unless their multi-selection rules explicitly allow skipping.
- LAYER_LOCKED: The targeted layer (or its group) is locked. Ask the user to unlock it.
- SPATIAL_PLACEMENT_INVALID: Settings are invalid for this layer/mode. Read spatial-media and the layer schema. A region-bound text must be detached in the editor before assigning an independent map position.
- ANIMATION_INVALID: Put the document frame inside the unlocked clip, keep values within property bounds, and choose a currently visible colour target (band/gradient stop IDs must exist).
- TOO_MANY_OPERATIONS: The patch has more than 50 high-level operations (RFC 6902 elements are not counted). Split it into several patches, each from the revision the previous one returned.
- LAYER_TYPE_MISMATCH: The preset does not fit that layer type (text layers for textPresetId, chart layers for chartPresetId, polygons for extrusionPresetId), updateNarration targets a layer that is not a narration layer, extrusion or massing is set on a layer that is not a polygon, or applyGroupHighlight names a layer that is not a polygon.
- ID_TAKEN: The id you supplied (layer, dataset) is already used. Use a fresh UUID.
- DETACH_NEEDS_EDITOR: The removed layer is the source of map-pin tracked text, which the server cannot detach. Nothing changed; the user must remove it in the editor.
- REGION_PREPARING: Region data is being prepared. Wait retryAfterSeconds (Retry-After), then repeat the same call.
- REGION_ID_INVALID: regionId is malformed. Take it verbatim from regions_search.
- REGION_INVALID: The region cannot be added (for example a revision on country:, or an unknown revision). Search again and use the returned revision.
- REGION_LEVEL_UNAVAILABLE / REGION_PARENT_UNAVAILABLE: regions_search with dataset country takes no level or parentId. Drop them.
- COUNTRY_GEOMETRY_MISMATCH: The country boundary failed verification (503). Retry later or use another region.
- ASSET_UNAVAILABLE: The asset is not a ready asset of this project (addMedia assetId, or an asset listed in the document). Upload or import the file into this project and use the asset it returns.
- ASSET_NOT_MEDIA: addMedia takes image, video, audio, Lottie and model assets. A font goes on a text layer (fontAssetId), a shader on a camera keyframe or map.userEffect: add its manifest to /assets and set that field with JSON Patch in the same patch. A track asset holds planar tracking samples, 3D camera poses or occlusion masks made by the editor: bind layers to its track with bindLayerToTrack.
- TRACK_NOT_FOUND: trackId is not in the document's tracks. Read document_get sections ["tracks"]; with none, ask the user to make one in the editor ("Bám vào mặt phẳng", or import a `pamcut-camera` result in "Bám camera 3D").
- TRACK_LAYER_NOT_FOUND: The layerId of bindLayerToTrack or unbindLayerFromTrack is not in the document. Re-read the layer ids.
- TRACK_LAYER_UNSUPPORTED: Only polygons, routes, map-placed images (four corners, or upright for a camera track), map-placed text without legacy video tracking or a region label, and callouts without a target can be bound, each with its one mode (planar: plane for shapes and images, screen-label for text and callouts; camera: world). A route in the reference or local frame must be drawn (manual source), not routed by addRoute.
- TRACK_VIDEO_MISMATCH: videoLayerId is not a video layer that plays the track's video (videoAssetId), or no clip plays it. Pick the clip that plays that video.
- TRACK_VIDEO_PLACEMENT: The tracked video clip is not on screen. Set its placement to screen with setSpatialPlacement first.
- TRACK_GEO_UNCALIBRATED: frame geo needs the track's geoCalibration, which the user adds in the editor. Use frame reference with [u, v] coordinates instead.
- TRACK_COORDS_OUT_OF_RANGE: In the reference frame every coordinate of the layer is [u, v] within 0-1. Draw it from the track's referenceQuad (pixels divided by sourceSize).
- TRACK_KIND_MISMATCH: The mode or frame does not fit the track kind: camera tracks bind with mode world and frame geo or local, planar tracks never do. Leave mode and frame out to get the track's defaults.
- TRACK_CAMERA_UNREGISTERED: frame geo needs the camera track's registration, which the user adds in the editor with at least 3 control points. Use frame local with the solve's ground units, or ask the user to register the track.
- TRACK_UPRIGHT_UNBOUND: An upright image exists only inside a world binding to a camera track. Pass upright in bindLayerToTrack (images only; text stands up with textPlacement map-upright).
- TRACK_OCCLUSION_UNSUPPORTED: occlusion is only for layers bound to a camera track. Drop it, or bind the layer to a camera track (`kind: "camera"`).
- TRACK_MASK_INVALID: An occluder of a camera track no longer matches its mask asset (made on another video or other camera samples, or without that object). Do not edit occluders' mask fields with JSON Patch; ask the user to run `pamcut-camera segment` on the track again and re-import the mask in the editor.
- TRACK_SAMPLES_INVALID: A track header no longer matches its samples asset (size, count, range or status counts; for camera tracks also intrinsics and registration residuals). Do not edit tracks with JSON Patch; ask the user to analyse the video again, or to re-import or re-register the camera track, in the editor.
- NARRATION_INVALID: addNarration needs exactly one of script or srt (an SRT takes no atFrame); updateNarration takes at most one of them and at least one field to change.
- NARRATION_SCRIPT_EMPTY: No sentence or valid SRT cue was found in the script. Send text with at least one sentence.
- NARRATION_SCRIPT_TOO_BIG: The script is larger than 1 MiB of UTF-8. Split it over several narration layers.
- NARRATION_INVALID_TIME: The narration would end past the largest frame. Use a shorter script or earlier times.
- CATALOG_ITEM_NOT_FOUND: assets_import_catalog audioId/modelId is unknown. List ids with catalog_list kind=audio/model.
- CATALOG_FILE_MISMATCH: The bundled audio/model failed pinned size, checksum or GLB verification (503). Retry later.
- URL_NOT_ALLOWED: assets_import_url refuses this address (not public https, credentials, non-default port or a non-public redirect). Use a public https URL or upload the file.
- URL_FETCH_FAILED: The download failed or took over 30 s. Check the URL, retry later, or use assets_create_upload.
- URL_TOO_LARGE: The file is over 20 MiB. Use a smaller file.
- URL_IMPORT_BUSY: Too many URL imports are running. Retry after retryAfterSeconds.
- UNSUPPORTED_MEDIA: The file is not a supported media type, or its bytes do not match the declared type. Send a real image, video, audio, font, Lottie, glTF or shader file.
- ASSET_INTEGRITY_FAILED: The uploaded bytes differ from the declared size or sha256. Start a new assets_create_upload with the exact bytes.
- UPLOAD_EXPIRED: The upload window ended before assets_complete. Start a new assets_create_upload.
- STORAGE_QUOTA_EXCEEDED: The project's or account's storage quota is full (assets not in the document count too). Call assets_list, then assets_delete the assets with inDocument false that you do not need, and retry; if every asset is in use, ask the user which media to remove.
- ASSET_IN_USE: assets_delete refuses an asset the document still uses, or one a video export is using. Remove the layers (or the font or shader fields) that use it with document_patch, then delete it; or wait for the export to finish.
- ASSET_NOT_FOUND: Unknown asset id, an asset of another project, or one already deleted. List the project's assets with assets_list.
- NARRATION_CHANGED: The narration layer changed while the audio was being made. Read the project again and run narration_generate again.
- NARRATION_JOB_ACTIVE: A narration_generate is already running for this user. Poll narration_get with the narrationJobId in the error, then retry.
- NARRATION_JOB_NOT_FOUND: Unknown or expired (24 h) narrationJobId. Call narration_generate again.
- NARRATION_TIMEOUT: The generation ran over its time limit and nothing was saved. Call narration_generate again: sentences the voice service already made usually come from its cache and are not charged again. If it times out again, split the script over several narration layers.
- NARRATION_ABANDONED: The generation was interrupted (server restart). Call narration_generate again.
- NARRATION_TOO_LONG: The audio is over 20 MiB. Split the script over several narration layers.
- DOCUMENT_INVALID: The result would exceed the cloud document limits. Remove content or split the video.
- TTS_DISABLED: The text-to-speech service is turned off. Tell the user.
- TTS_QUOTA_EXCEEDED: The daily character quota is used up. Retry after retryAfterSeconds (daily reset at UTC midnight); check chars.remaining in narration_voices.
- TTS_RATE_LIMITED / TTS_BUSY: The voice service is limiting or busy. Retry after retryAfterSeconds.
- TTS_UNAVAILABLE: The voice service is down or at capacity. Retry after retryAfterSeconds: a short wait (about 30 s) for an outage, until the UTC daily reset when its daily capacity is used up.
- TTS_VOICE_UNKNOWN: The voice is not available. Pick {engine, id} from narration_voices.
- ROUTE_INVALID: addRoute needs exactly one of waypoints or placeIds.
- ROUTE_TOO_LONG: Two consecutive points are more than 950 km apart (extra maxLegKm, leg). Add an intermediate stop.
- ROUTE_NOT_FOUND / ROUTE_PROFILE_UNAVAILABLE: The routing service has no such road route. ROUTE_TOO_COMPLEX: the road geometry is far too large (over 200 000 points). Change the points or use profile manual or flight.
- PLACE_NOT_FOUND: A placeId has no map position. Run places_search again for current ids.
- PLACES_UPSTREAM_ERROR: The place service is busy or failed. Retry later.
- PRESET_NOT_FOUND: Unknown preset id or kind. List ids with catalog_list (text-style, chart-preset, effect-preset, line-style, extrusion-preset).
- PRESET_INVALID: applyPreset needs exactly one of textPresetId, chartPresetId, captionPresetId, presentationPresetId, extrusionPresetId (overrides only with it), or kind with patch.
- EXTRUSION_INVALID / MASSING_INVALID: A polygon extrusion or massing value is out of range or unknown (path names the field, for example /operations/0/props/extrusion/rim/widthPx). Check the ranges under updateLayer.
- EXTRUSION_PRESET_INVALID: applyPreset extrusionPresetId overrides hold a field that is not an extrusion style field or a value out of range (path /operations/<i>/overrides/<key>), or the growth keys would pass the 120-key limit (path /operations/<i>, pointer in the message). enabled, ids and geometry cannot be overridden.
- GROUP_HIGHLIGHT_INVALID: applyGroupHighlight needs exactly one of groupId or layerIds; frames are integers (stepFrames at least 1), dimOpacity and highlight.opacity 0-1, highlight.heightMeters 0-100000, colours #RRGGBB, glowIntensity 0-4, order only ids of the group without repeats, and the keys must stay inside the safe frame range and 120 keys per layer.
- GROUP_NOT_FOUND: applyGroupHighlight groupId is not a group of the document. Use the id groupLayers returned in createdIds.
- GROUP_HIGHLIGHT_EMPTY: The group has no layers. Group the polygons first, or pass layerIds.
- DATASET_NOT_FOUND: datasetId is not in the document. Run addDataset first (createdIds gives the id).
- DATASET_UNUSABLE: The table lacks what the layer needs: addChartLayer needs a numeric column; addDataLayer needs a location column (latitude and longitude, country, province or H3 index). Add one or pick another dataset.
- DATASET_INVALID: addDataset needs exactly one of dataset or sample, and a valid dataset.
- CHART_SETTINGS_REQUIRED: addChartLayer kind waffle, gauge or pictogram has no settings for that kind. Ask the user for the total, min/max or units per icon; do not invent one.
- CHART_SETTINGS_INVALID: addChartLayer settings break the shared rules (gauge max must exceed min, a waffle or pictogram has at most 400 cells, a pictogram represents at most 1e12) or name another kind than kind. The message names the rule; fix the values.
- PRESENTATION_PRESET_INVALID: applyPreset presentationPresetId cannot apply to that layer, for example polaroid on a callout without imageAssetId. Import the user's image and set imageAssetId first. In a multi-layer selection the layer is skipped with warning PRESET_SKIPPED.
- TEMPLATE_NOT_FOUND: No such template for this user. List ids with catalog_list.
- TEMPLATE_NOT_PROJECT: projects_create needs a whole-project template. Create a project, then insertTemplate.
- TEMPLATE_IS_PROJECT: insertTemplate refuses a whole-project template. Use projects_create with templateId.
- TEMPLATE_VALUES_INVALID: values do not match the template's inputs. Check their ids and types.
- PROJECT_LIMIT_REACHED: The user has 20 projects; the error lists them. Reuse one or ask the user to delete one.
- RATE_LIMITED: Too many calls or a provider quota is used up. Wait, then retry.

## Common validation errors

PATCH_INVALID saves nothing; each errors[] entry has path, message and code.
- path /operations/<i> is the operation that failed (i counts from 0 in your operations array). A document pointer such as /layers/3/reveal points into the document as it would be after the patch: document.layers[3], read it with document_get.
- code is a Pamcut code from the list above, or a schema code: invalid_type (wrong JSON type), too_small / too_big (out of range), invalid_enum_value (an id that is not in the list; the message lists the accepted ones, or take one from catalog_list), invalid_string (wrong format), unrecognized_keys (a field that layer type does not have; see reference_get topic "document-schema" part layer:<type>), custom (a rule across fields; the message, in Vietnamese, names it), or PC-<AREA>-<n> from the editor's checks that run after the schema.
Common fixes (the PATCH_INVALID forms below come from JSON Patch values and updateLayer props; the same mistake in a high-level operation field is an input validation error, see the last item):
- Coordinates must be numbers, [lng, lat]: ["105.85", "21.03"] fails with invalid_type "Expected number, received string" at .../position/0; send [105.85, 21.03]. Swapped [21.03, 105.85] fails with too_big at .../position/1 (latitude above 85.05).
- Frames must be integers: 74.5 fails with invalid_type "Expected integer, received float"; round seconds x 30 first.
- Colours are "#RRGGBB": "red" or "#fff" fail with invalid_string.
- A route's reveal must sit inside its clip (startFrame <= reveal.startFrame < reveal.endFrame <= endFrame), error custom at /layers/<i>/reveal. retimeLayer keeps it inside; when you set startFrame, endFrame or reveal with updateLayer or JSON Patch, set all of them.
- Common custom errors: at /layers/<i>/endFrame "Khoảng clip không hợp lệ." (the clip ends before it starts or after the video; use retimeLayer or fitDuration), at /layers/<i>/rect "Đối tượng vượt khung hình." (a text box outside the frame; rect x, y, width and height are 0-1 of the frame and x + width, y + height must stay within 1), at /camera/keyframes/<i>/frame "Camera cần mốc 0..." (camera keyframes must start at frame 0, increase and stay inside the duration).
- Ids of map styles, transitions, fonts and presets are exact catalog_list ids: "night" for a map style is invalid_enum_value; use "navigation-night" or "dark".
- A high-level operation with a wrong type or out-of-range value (for example setCameraKeyframe center ["105.85", "21.03"], frame 74.5, or addLayer position [21.03, 105.85]) is refused before anything runs, with "Input validation error: Invalid arguments for tool document_patch: operations.<i>: Invalid input". Compare it with the operation's example above.

## Warnings

Warnings (result.warnings; the patch is still saved): DURATION_GREW (video got more than 10 minutes longer; informational), PRESET_SKIPPED / PRESET_FIELDS_SKIPPED (layers or fields that did not fit a preset), LAYER_NOT_FOUND / LAYER_TYPE_MISMATCH / LAYER_LOCKED from applyPreset with several layers (those layers were skipped), LAYER_LOCKED from removeLayer and groupLayers with several layers (the locked ones were left out), TEMPLATE_ROUTE_FALLBACK (a routed line kept the template's own geometry), GROUP_HIGHLIGHT_SKIPPED (a highlight channel that layer lacks was left out), TEMPLATE_DISTANCE, NARRATION_SCRIPT_WARNING (how the script was read: sentences or cues left out, split or unreadable), and the editor's checks PC-<AREA>-<n> (for example PC-TEXT-001 text may overflow its box, PC-TEXT-002 low text contrast, PC-CAMERA-010 camera zoom above 18): fix them before showing the user.
