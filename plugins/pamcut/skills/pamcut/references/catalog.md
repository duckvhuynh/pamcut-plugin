Catalogs (catalog_list, kind -> where the id goes in the document)
- map-style: map.stylePresetId (applyMapLook) and camera.keyframes[].stylePresetId
- map-transition: camera.keyframes[].mapTransition (how the map changes to a key's stylePresetId)
- camera-preset: preset of the applyCameraPreset operation
- text-reveal: textReveal of a text layer
- font: fontFamily of a text layer
- amenity: amenity.icon of a marker
- amenity-style: amenity.style of a marker
- aspect-ratio: aspectRatio of projects_create, composition.aspectRatio
- traveller: traveller.kind of a route
- voice: voice {engine, id} of a narration layer; the user generates the voice with it in the editor
- builtin-template, gallery-template: templateId. A builtin-template has scope "project" (a whole video: projects_create {templateId, values}) or "layers" (a scene: the insertTemplate operation), durationFrames, aspectRatios (the frames it is authored for) and inputs [{id, label, type, group?, required, default, options?, min?, max?, step?}], the keys of values; a required input takes the user's own figure, date, name or source (its default is a placeholder). A gallery-template that is a whole-project template goes to projects_create too.
- effect-preset: presetId of the addEffectPreset operation (markers, amenity pins, text and callout styles, arrows)
- text-style: textPresetId of the applyPreset operation (text layers); chart-preset: chartPresetId of applyPreset (chart layers)
- line-style: presetId of applyLineStyle (routes and polygons); layered-neon, reveal-head, looping-comet, region-glow, stopped, dotted. Presets keep base outlines and motion separate; only comet presets loop. Inspect returned supported layer types before applying.
- extrusion-preset: extrusionPresetId of the applyPreset operation (polygons, editor 0.1.4+); solid-island (yellow rim), glass-block (cyan glass, bright edges), soft-slab, growing-district (height keyed from 0). An extrusion preset resets extrusion animation (every extrusion.* key); re-run applyGroupHighlight afterwards if needed. Heights are presentation values, not survey data.
- audio: audioId of assets_import_catalog (built-in music and sound effects)
- data-sample: sample of the addDataset operation
- palette: palette.scheme of a data layer (it names the ramp; palette.colors holds the colours that are drawn)
- tracking-mode: which layer types bind to a track and the mode, frame and outsideRange bindLayerToTrack uses; trackKind says which kind of track each entry needs. planar (editor 0.1.5+): plane-outline, plane-logo, screen-label, geo-region (needs the track's geoCalibration). camera (editor 0.1.7+): world-outline (polygon, route) and world-upright-text (text, image), mode world, frame geo (needs the camera track's registration). Tracks are made in the editor; see [tracking.md](tracking.md).
Each call returns { kind, items, total, nextCursor }. Filter with q (accent-insensitive) and group; page with limit and cursor.

- spatial-preset: placement settings for ground logos, floating pins, upright titles and tilted rings. Apply with setSpatialPlacement; these are not applyPreset line styles. Minimum editor version is included.
- model: original normalized GLB icons with provenance, review status and bounds. Import through assets_import_catalog {modelId}, then addMedia. Owner review status must not be overstated.
