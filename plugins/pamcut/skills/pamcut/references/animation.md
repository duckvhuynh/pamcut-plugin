# Animation

E1 line effects require editor 0.1.1 and shared contract 0.2.86 or newer. Read `catalog_list` kind `line-style`; each result gives `minimumEditorVersion`. Use `applyLineStyle` and `setLayerAnimationKey` through `document_patch`, not a second animation clock. Preview and export evaluate the requested document frame, including fractional motion-blur samples.

## Borders and moving highlights

Routes and polygons accept optional `strokeBands` (at most four unique `{id,color,widthPx,opacity}` entries). Width uses reference pixels; the widest band draws first. Absent/empty bands use legacy strokeColor/strokeWidth. When bands exist, key their colours by stable ID; scalar strokeColor and strokeWidth are not visible animation targets.

`pathAccent` is `{enabled,mode,periodFrames,phase,tailFraction,headSizePx,reverse,rings,count?,color?}`. `mode` is `comet` or `reveal-head`; `rings` is `exterior` or `all`; `count` is 1–4 equally spaced highlights. The period is 1–216000 frames, phase is -1000–1000 cycles, tailFraction is 0.001–1 and headSizePx is 0–160. Keep authored settings when setting enabled=false. Keyable numeric paths are pathAccent.periodFrames, pathAccent.phase, pathAccent.tailFraction and pathAccent.headSizePx. Animated periods integrate reciprocal period over source time so changes and reverse seeking are deterministic. Comets use geographic distance, preserve phase through horizon clipping, and never connect islands or holes. A reveal-head follows the visible reveal boundary.

Polygon `strokeStyle` and route `routeStyle` accept solid/dashed/flow/dotted; the style operation's `overrides.strokeStyle` maps to the correct layer field. Grey `stopped` is only a visual convention, not evidence of real project status.

## Numeric and colour keys

Call `setLayerAnimationKey` with layerId, absolute document frame, optional values, optional colorValues and easing. At least one value is required. The frame must lie in the unlocked clip. Keys merge at the same source frame; other channels and existing key identity remain. At most 120 keys per layer, with strictly increasing source times. Trim/split offsets retain motion continuity. Easing belongs to the destination key and applies to its incoming interval.

`colorValues` is an array of `{channel,id?,color}`. Colour is six-digit hex. Scalar channels: color, fillColor, strokeColor, backgroundColor, highlightColor, accentColor. Text: text.fill and text.stroke. Moving highlight: pathAccent. Bands: strokeBand with its stable band id. Gradient stops: gradient.color, gradient.fillColor, gradient.strokeColor, gradient.backgroundColor, gradient.highlightColor, gradient.accentColor or gradient.text, with the stable stop id. A missing/hidden target is refused. A scalar colour key does not replace a gradient. Colour-only saved keys still have values:{}.

Colours interpolate in OKLab with linear-sRGB gamut clamping; final hex is the exact keyed value. Check intermediate colours and retain sourced status labels. Replacing a style prunes tracks whose band/stop targets no longer exist. See executable recipes R29–R31 and operations for JSON examples.

## Extruded regions (E2)

Editor 0.1.4 or newer. An extruded polygon adds numeric keys `extrusion.heightMeters`, `extrusion.baseMeters`, `extrusion.opacity`, `extrusion.rim.widthPx`, `extrusion.rim.opacity` and colour channels `extrusion.color`, `extrusion.rim.color`; they exist only while the extrusion (and rim) exist, and removing them prunes their keys. The roof is base + height at the evaluated frame. `applyGroupHighlight` writes ordinary keys on these channels plus `opacity` and `glow.intensity`. Heights are presentation values, not survey data. Fields and defaults: operations (updateLayer); recipes R44-R47.

## Traveller distance label

A callout following `target:{layerId:<route>,anchor:"traveller"}` can set `distanceLabel:{unit:"auto"|"m"|"km",precision:0|1|2,prefix?,suffix?}`. The display is authored geographic path length multiplied by travelled journey fraction, including holds/reverse direction and split route families. It is not independently verified road distance. Removing the route freezes the visible label and removes the dynamic binding. Manual/proposed routes need an illustrative qualifier.

## Verification

Check the saved revision at starts, ends, reverse seeks, wrap seams, holds and horizon crossings. Inspect consecutive decoded MP4 frames and compare preview, browser export and headless output. Contact sheets alone do not establish motion continuity. Preserve unchanged legacy documents and Mapbox attribution.


## E3 spatial annotations (editor 0.1.2 / shared 0.2.87)

Floating-pin numeric paths include mapPin.altitudeMeters, mapPin.stem.widthPx, mapPin.halo.radiusMeters, mapPin.halo.widthPx and mapPin.halo.opacity. Marker rings use siteRing.radiusXMeters/radiusYMeters/altitudeMeters/bearingDeg/tiltDeg/rollDeg/widthPx, plus siteRing.pathAccent numeric fields. The matching decoration object must exist for its channel to be available; stored keys are preserved while the decoration is disabled.

Colour values use channel names, not numeric property paths: `mapPin.stem`, `mapPin.halo`, `siteRing`, `siteRing.pathAccent`. Do not append `.color`. Example: `{"channel":"siteRing","color":"#22D3EE"}` inside setLayerAnimationKey.colorValues. See [spatial-media.md](spatial-media.md) for placement and complete settings.
