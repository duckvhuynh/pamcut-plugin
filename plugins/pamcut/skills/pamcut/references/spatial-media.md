# Spatial media

Requires editor 0.1.2 or newer. Use catalog_list kind=spatial-preset and inspect minimumEditorVersion. Every placement has distinct camera behavior; do not call all of them a single 3D mode.

Use document_patch with `{op:"setSpatialPlacement",layerId,placement,settings}`. The operation respects layer/group locks, validates the complete result and preserves inactive layouts. A region-bound text must be detached in the editor before assigning an independent map-flat/map-upright position. Use dryRun first. addMedia accepts the same optional placement/settings at creation; supply both together. Settings are direct mode-specific fields, not a nested patch to unrelated layer fields.

| Layer | placement | settings |
|---|---|---|
| image/video | screen | optional rect, otherwise restore the existing screen rectangle |
| image/video | map | geoCorners and optional mapFit; the four geographic corners define the ground plane |
| image/video | map-pin | complete mapPin: position, widthMeters, aspectRatio, rotation, optional altitudeMeters/stem/halo |
| text | screen | optional rect |
| text | map-flat/map-upright | existing mapText settings: position, widthMeters, bearing, altitudeMeters, thicknessMeters |
| marker | site-ring | siteRing and optional position |
| model3d | model | optional position, scale, rotation, altitudeMeters; the existing GLB renderer is reused |

Read reference_get topic=document-schema part=layer:image/text/marker/model3d for exact required fields and limits. Screen media faces the screen. A floating pin also faces the screen but its centre is projected at its geographic altitude; its stem joins the ground anchor. Ground logos and upright text rotate with the map. Model rotations use the existing model contract, not siteRing angles.

## Floating pin

Import the image first, create it with addMedia, then set map-pin. Keep the complete existing mapPin when modifying it; omitted decorations preserve legacy rendering. Altitude is 0–100000 metres. Stem width is 0.1–24 px; halo radius is 0.1–10000 metres and opacity 0–1. Optional decorations can be disabled without deleting their settings.

For a project overview: use a modest altitude above the site, a narrow white stem and a cyan ground halo, with readable widthMeters. Keep the logo anchored through an orbit and a push-in, then inspect the full stem and halo at both the first and last frames. Numeric keyframe paths use `mapPin.altitudeMeters`, `mapPin.stem.widthPx` and `mapPin.halo.radiusMeters`; colourValues use channels `mapPin.stem` and `mapPin.halo` (without a `.color` suffix), for example `{"channel":"mapPin.stem","color":"#FFFFFF"}`. Query animation reference for available channels and use setLayerAnimationKey.

## Tilted site ring

Create a marker at a user-provided site position, then set placement site-ring with settings.siteRing. The authored default is radii 100/60 m, altitude 100 m, bearing 0°, tilt 30°, roll 0°, cyan and width 2 px. These dimensions are decoration, not a surveyed boundary or a legal claim. An actual boundary must come from trusted geometry.

Ring geometry starts east/north/up at the marker. Apply roll around local north, tilt around local east, then bearing clockwise around up. Signed vertex heights remain intact for tilted rings. The ground anchor gates visibility on globe: when it is hidden, hide the ring and pin decorations as a whole. Buildings and terrain do not occlude these annotations.

The optional siteRing.pathAccent reuses E1 comet/shimmer settings; do not use route-only reveal-head or polygon ring selectors. Distances and phase are measured on the metric 3D ring before horizon clipping. Keyframe paths are prefixed `siteRing.pathAccent.*`; phase and time use absolute document frame, so reverse seeking is deterministic.

## Ground logo and upright title

Use image map with user-provided geoCorners for a logo on a parcel. Use text map-upright for an upright brand/title, or map-flat for ground lettering. Preserve the source logo ratio using mapFit. Do not fabricate project geometry or camera-survey alignment. Preview at multiple bearings to catch back-facing text, excessive thickness and overlap.

`mapText.widthMeters` scales the complete text rectangle, not the visible glyph bounds. A small font inside a wide `rect` stays tiny on the map. Font size is based on a 1080 px short edge: approximate glyph height in metres is `widthMeters * fontSize * min(compositionWidth,compositionHeight) / (1080 * rect.width * compositionWidth)`, before font metrics and perspective. Check that the full title fits one line or has enough rectangle height for wrapping. For an illustrative 16:9 title at zoom 16–17, a starting point is rect width 0.5/height 0.22, fontSize 100 and widthMeters 250; these dimensions are not a universal default. Keep the title near the camera target and at a modest altitude, then inspect every planned bearing and zoom for clipping/overlap. A geographically fixed upright title naturally becomes narrow near an edge-on bearing and reads from its back during an orbit; use a floating pin or screen caption when it must face the viewer throughout.

## Original model icons

Query catalog_list kind=model for airport, station, school, hospital, house and factory icons. Read each item's source/provenance, review status, normalized bounds and defaultScale. An agent visual review is not owner approval; owner-pending items remain reviewable drafts under Q6. The models are illustrative, not geographic reconstructions.

Call assets_import_catalog with projectId and modelId (exactly one of modelId/audioId), then addMedia with the returned assetId. Position the model at a supplied location. Recognized catalog bytes use defaultScale automatically; explicit placement settings.scale overrides it. Files are verified by size, SHA-256 and GLB structure; an unavailable or mismatched file must be reported rather than replaced silently. No upload of personal footage is needed for these bundled icons.

## Review

Check Mercator and globe, a camera orbit and push-in, horizon hiding, selection/dragging, reverse seek and export. Keep annotation anchors stable and avoid implying that an illustrative model is a real surveyed building. Production acceptance is a separate user review; local fixture checks do not replace it.
