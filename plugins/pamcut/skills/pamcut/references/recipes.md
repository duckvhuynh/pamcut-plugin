# Recipes

## How to use a recipe

- Send each recipe's list of `document_patch` bodies in order with your `projectId` and the latest `baseRevision`.
- Run each body with `dryRun: true` first.
- Replace every example UUID with a new one.
- Upload media first when a recipe names an asset.
- A recipe whose first step is `{"projects_create": {...}}` (R53–R56) makes the project: send that object as the arguments of `projects_create`, then send the bodies after it, if any, to the `projectId` it returns. Replace the sample values with the user's.
- Frames assume 30 fps; scale them to your project fps.
- These recipes assume 900 frames at 30 fps. Read `/composition/durationFrames` with `document_get`. On a new blank project it is 360. For a 30 s edit at 30 fps, replace it with 900 before adding layers, camera keys or shots. Skip the replacement if the project is already at least that long.
- The sample `expect` blocks use the 900-frame fixture. When preserving a longer project, use its retained duration for `/composition/durationFrames` and any layer end that follows the composition duration.
- Treat recipe timings and sizes as illustrative; follow `social-explainer` for pacing and type sizes.
- `addLayer` shifts the clip by `atFrame - props.startFrame` (the default start is 0), including its end. Set `props.startFrame` equal to `atFrame` so `props.endFrame` is absolute, or set absolute bounds afterwards with `retimeLayer`.
- Supply complete nested objects with `updateLayer`, which replaces them whole.

## Map and geometry

### R01 — Dark satellite stage

```json recipe=R01 fixture=blank
[
  {
    "operations": [
      { "op": "applyMapLook", "patch": { "stylePresetId": "satellite", "mapDarkness": 0.5, "grade": { "exposure": 0, "contrast": 1, "saturation": 0.85, "temperature": 0, "tint": 0 } } },
      {
        "op": "add",
        "path": "/map/post",
        "value": { "bloom": 0.6, "bloomThreshold": 0.7, "lut": 0, "vignette": 0.35, "grain": 0.05, "aberration": 0 }
      }
    ]
  }
]
```

```json expect=R01
{ "/map/mapDarkness": 0.5, "/map/grade": { "exposure": 0, "contrast": 1, "saturation": 0.85, "temperature": 0, "tint": 0 }, "/map/post/vignette": 0.35 }
```

Use the coordinates and numbers below as neutral examples. Use `regions_search` + `addRegion` for real administrative areas; keep the inline polygon geometry here for an offline-safe example.

### R02 — Neon route with a bright head and traveller

Use a luminous draw-on route to introduce a journey, with a dot travelling along the corridor; scale frames to your fps.

```json recipe=R02 fixture=blank
[
  {
    "operations": [
      { "op": "setCameraKeyframe", "frame": 0, "center": [106.7, 10.78], "zoom": 13, "pitch": 0, "bearing": 0 },
      { "op": "applyMapLook", "patch": { "stylePresetId": "satellite", "mapDarkness": 0.4 } },
      {
        "op": "addRoute",
        "id": "33330002-0000-4000-8000-000000000001",
        "profile": "manual",
        "waypoints": [[106.686, 10.764], [106.692, 10.774], [106.705, 10.781], [106.714, 10.796]]
      },
      {
        "op": "updateLayer",
        "layerId": "33330002-0000-4000-8000-000000000001",
        "props": {
          "name": "Illustrative neon journey",
          "strokeColor": "#41C8FF",
          "strokeWidth": 8,
          "neon": { "strokeColor": true },
          "glow": { "radius": 24, "spread": 4, "intensity": 1.2, "coreIntensity": 0.8, "bloom": true },
          "reveal": { "startFrame": 30, "endFrame": 180 },
          "head": "dot",
          "traveller": { "kind": "dot", "size": 20, "color": "#FFFFFF", "neon": true },
          "routeStyle": "solid",
          "fadeInFrames": 0,
          "fadeOutFrames": 0
        }
      }
    ]
  }
]
```

```json expect=R02
{
  "/layers/0/source/kind": "manual",
  "/layers/0/geometry/coordinates": [[106.686, 10.764], [106.692, 10.774], [106.705, 10.781], [106.714, 10.796]],
  "/layers/0/strokeColor": "#41C8FF",
  "/layers/0/strokeWidth": 8,
  "/layers/0/neon": { "strokeColor": true },
  "/layers/0/glow": { "radius": 24, "spread": 4, "intensity": 1.2, "coreIntensity": 0.8, "bloom": true },
  "/layers/0/reveal": { "startFrame": 30, "endFrame": 180 },
  "/layers/0/head": "dot",
  "/layers/0/traveller": { "kind": "dot", "size": 20, "color": "#FFFFFF", "neon": true },
  "/layers/0/endFrame": 900
}
```

Check in the preview:

- Scrub frames 30, 105 and 180; confirm that the cyan path grows from its first point to its last.
- Follow the bright dot at the advancing end; keep its hot core visible inside the soft halo.
- Hold after frame 180; confirm that the complete route stays inside the portrait frame.

### R03 — Network appearing one line at a time

Use three coloured routes to build a network in sequence; treat amber as the primary corridor, cyan as the connector and magenta as the branch, and scale frames to your fps.

```json recipe=R03 fixture=blank
[
  {
    "operations": [
      { "op": "setCameraKeyframe", "frame": 0, "center": [106.7, 10.78], "zoom": 13, "pitch": 0, "bearing": 0 },
      {
        "op": "addRoute", "id": "33330003-0000-4000-8000-000000000001", "profile": "manual", "atFrame": 0,
        "waypoints": [[106.69, 10.76], [106.7, 10.78], [106.708, 10.8]]
      },
      {
        "op": "updateLayer", "layerId": "33330003-0000-4000-8000-000000000001",
        "props": {
          "name": "Primary corridor - amber", "strokeColor": "#F6B34E", "strokeWidth": 8,
          "reveal": { "startFrame": 0, "endFrame": 20 }, "head": "none",
          "neon": { "strokeColor": true }, "fadeInFrames": 0, "fadeOutFrames": 0
        }
      },
      {
        "op": "addRoute", "id": "33330003-0000-4000-8000-000000000002", "profile": "manual", "atFrame": 20,
        "waypoints": [[106.685, 10.79], [106.7, 10.78], [106.715, 10.77]]
      },
      {
        "op": "updateLayer", "layerId": "33330003-0000-4000-8000-000000000002",
        "props": {
          "name": "Connector - cyan", "strokeColor": "#8DE7E7", "strokeWidth": 8,
          "reveal": { "startFrame": 20, "endFrame": 40 }, "head": "none",
          "neon": { "strokeColor": true }, "fadeInFrames": 0, "fadeOutFrames": 0
        }
      },
      {
        "op": "addRoute", "id": "33330003-0000-4000-8000-000000000003", "profile": "manual", "atFrame": 40,
        "waypoints": [[106.7, 10.78], [106.712, 10.786], [106.716, 10.8]]
      },
      {
        "op": "updateLayer", "layerId": "33330003-0000-4000-8000-000000000003",
        "props": {
          "name": "Branch - magenta", "strokeColor": "#DA61CF", "strokeWidth": 8,
          "reveal": { "startFrame": 40, "endFrame": 60 }, "head": "none",
          "neon": { "strokeColor": true }, "fadeInFrames": 0, "fadeOutFrames": 0
        }
      }
    ]
  }
]
```

```json expect=R03
{
  "/layers/0/source/kind": "manual",
  "/layers/1/source/kind": "manual",
  "/layers/2/source/kind": "manual",
  "/layers/0/strokeColor": "#F6B34E",
  "/layers/1/strokeColor": "#8DE7E7",
  "/layers/2/strokeColor": "#DA61CF",
  "/layers/0/reveal": { "startFrame": 0, "endFrame": 20 },
  "/layers/1/reveal": { "startFrame": 20, "endFrame": 40 },
  "/layers/2/reveal": { "startFrame": 40, "endFrame": 60 },
  "/layers/0/startFrame": 0,
  "/layers/1/startFrame": 20,
  "/layers/2/startFrame": 40,
  "/layers/0/endFrame": 900,
  "/layers/1/endFrame": 900,
  "/layers/2/endFrame": 900,
  "/composition/durationFrames": 900
}
```

Check in the preview:

- Scrub frames 10, 30 and 50; confirm that amber, cyan and magenta begin in that order, 20 frames apart.
- Hold at frame 90; confirm that all three completed lines remain visible and their colours stay distinct at the junction.

### R04 — Flight arcs radiating from a hub

Use flowing flight arcs as curved spokes to show connections from one hub; scale frames to your fps.

```json recipe=R04 fixture=blank
[
  {
    "operations": [
      { "op": "setCameraKeyframe", "frame": 0, "center": [106.7, 10.78], "zoom": 11.8, "pitch": 45, "bearing": 0 },
      {
        "op": "addRoute", "id": "33330004-0000-4000-8000-000000000001", "profile": "flight",
        "waypoints": [[106.7, 10.78], [106.66, 10.84]]
      },
      {
        "op": "updateLayer", "layerId": "33330004-0000-4000-8000-000000000001",
        "props": {
          "name": "Hub to northwest", "strokeColor": "#FFAA22", "strokeWidth": 6,
          "routeStyle": "flow", "flowSpeed": 1,
          "flight": { "enabled": true, "startAltitude": 0, "endAltitude": 0, "apexAltitude": 600, "groundTrack": false },
          "reveal": { "startFrame": 0, "endFrame": 120 },
          "traveller": { "kind": "none", "size": 16 }, "head": "none"
        }
      },
      {
        "op": "addRoute", "id": "33330004-0000-4000-8000-000000000002", "profile": "flight",
        "waypoints": [[106.7, 10.78], [106.74, 10.84]]
      },
      {
        "op": "updateLayer", "layerId": "33330004-0000-4000-8000-000000000002",
        "props": {
          "name": "Hub to northeast", "strokeColor": "#FFAA22", "strokeWidth": 6,
          "routeStyle": "flow", "flowSpeed": 1,
          "flight": { "enabled": true, "startAltitude": 0, "endAltitude": 0, "apexAltitude": 600, "groundTrack": false },
          "reveal": { "startFrame": 0, "endFrame": 120 },
          "traveller": { "kind": "none", "size": 16 }, "head": "none"
        }
      },
      {
        "op": "addRoute", "id": "33330004-0000-4000-8000-000000000003", "profile": "flight",
        "waypoints": [[106.7, 10.78], [106.7, 10.7]]
      },
      {
        "op": "updateLayer", "layerId": "33330004-0000-4000-8000-000000000003",
        "props": {
          "name": "Hub to south", "strokeColor": "#FFAA22", "strokeWidth": 6,
          "routeStyle": "flow", "flowSpeed": 1,
          "flight": { "enabled": true, "startAltitude": 0, "endAltitude": 0, "apexAltitude": 600, "groundTrack": false },
          "reveal": { "startFrame": 0, "endFrame": 120 },
          "traveller": { "kind": "none", "size": 16 }, "head": "none"
        }
      }
    ]
  }
]
```

```json expect=R04
{
  "/layers/0/geometry/coordinates": [[106.7, 10.78], [106.66, 10.84]],
  "/layers/1/geometry/coordinates": [[106.7, 10.78], [106.74, 10.84]],
  "/layers/2/geometry/coordinates": [[106.7, 10.78], [106.7, 10.7]],
  "/layers/0/routeStyle": "flow",
  "/layers/1/routeStyle": "flow",
  "/layers/2/routeStyle": "flow",
  "/layers/0/flight": { "enabled": true, "startAltitude": 0, "endAltitude": 0, "apexAltitude": 600, "groundTrack": false },
  "/layers/1/flight": { "enabled": true, "startAltitude": 0, "endAltitude": 0, "apexAltitude": 600, "groundTrack": false },
  "/layers/2/flight": { "enabled": true, "startAltitude": 0, "endAltitude": 0, "apexAltitude": 600, "groundTrack": false },
  "/composition/durationFrames": 900
}
```

Check in the preview:

- Scrub from frame 0 to 120; confirm that all three arcs grow from the same hub toward different endpoints.
- Play frames 150–240; confirm that the flow keeps moving along the completed arcs.
- Check the tilted view; keep the raised arcs and all endpoints inside the portrait frame.

### R05 — Region perimeter draw followed by neon focus

Use consecutive polygon clips to draw a boundary and then hold its luminous outline; scale frames to your fps. Match each clip's `props.startFrame` to its `atFrame` so the draw ends at frame 120 and the neon hold ends at frame 900.

```json recipe=R05 fixture=blank
[
  {
    "operations": [
      { "op": "setCameraKeyframe", "frame": 0, "center": [106.7, 10.78], "zoom": 13, "pitch": 0, "bearing": 0 },
      {
        "op": "addLayer", "type": "polygon", "id": "33330005-0000-4000-8000-000000000001", "atFrame": 0,
        "props": {
          "name": "Illustrative region - draw", "startFrame": 0, "endFrame": 120,
          "geometry": { "type": "Polygon", "coordinates": [[[106.688, 10.766], [106.712, 10.766], [106.712, 10.794], [106.688, 10.794], [106.688, 10.766]]] },
          "emphasis": "draw", "focus": { "enabled": true, "darkness": 0.6 },
          "fillColor": "#FFAA22", "fillOpacity": 0.25, "strokeColor": "#FFAA22", "strokeWidth": 6,
          "fadeInFrames": 0, "fadeOutFrames": 0
        }
      },
      {
        "op": "addLayer", "type": "polygon", "id": "33330005-0000-4000-8000-000000000002", "atFrame": 120,
        "props": {
          "name": "Illustrative region - neon", "startFrame": 120, "endFrame": 900,
          "geometry": { "type": "Polygon", "coordinates": [[[106.688, 10.766], [106.712, 10.766], [106.712, 10.794], [106.688, 10.794], [106.688, 10.766]]] },
          "emphasis": "neon", "focus": { "enabled": true, "darkness": 0.6 },
          "fillColor": "#FFAA22", "fillOpacity": 0.25, "strokeColor": "#FFAA22", "strokeWidth": 6,
          "glow": { "radius": 24, "spread": 4, "intensity": 1.2, "coreIntensity": 0.8, "bloom": true },
          "fadeInFrames": 0, "fadeOutFrames": 0
        }
      }
    ]
  }
]
```

```json expect=R05
{
  "/layers/0/geometry": { "type": "Polygon", "coordinates": [[[106.688, 10.766], [106.712, 10.766], [106.712, 10.794], [106.688, 10.794], [106.688, 10.766]]] },
  "/layers/1/geometry": { "type": "Polygon", "coordinates": [[[106.688, 10.766], [106.712, 10.766], [106.712, 10.794], [106.688, 10.794], [106.688, 10.766]]] },
  "/layers/0/emphasis": "draw",
  "/layers/1/emphasis": "neon",
  "/layers/0/startFrame": 0,
  "/layers/0/endFrame": 120,
  "/layers/1/startFrame": 120,
  "/layers/1/endFrame": 900,
  "/layers/0/focus": { "enabled": true, "darkness": 0.6 },
  "/layers/1/focus": { "enabled": true, "darkness": 0.6 },
  "/layers/0/fillOpacity": 0.25,
  "/layers/1/fillOpacity": 0.25,
  "/composition/durationFrames": 900
}
```

Check in the preview:

- Play the opening clip; confirm that the outline draws around the closed polygon.
- Scrub across frames 119 and 120; confirm that the same boundary switches to a neon hold without a gap or displaced edge.
- Compare the interior with the surrounding map; keep the interior readable through the translucent fill and the exterior visibly darker.

### R06 — Broad cyan river emphasis

Use a thick manual line to emphasise an illustrative river course with a broad cyan stroke; scale frames to your fps.

```json recipe=R06 fixture=blank
[
  {
    "operations": [
      { "op": "setCameraKeyframe", "frame": 0, "center": [106.7, 10.78], "zoom": 13, "pitch": 0, "bearing": 0 },
      {
        "op": "addRoute", "id": "33330006-0000-4000-8000-000000000001", "profile": "manual",
        "waypoints": [[106.69, 10.76], [106.698, 10.768], [106.695, 10.777], [106.706, 10.784], [106.702, 10.792], [106.711, 10.8]]
      },
      {
        "op": "updateLayer", "layerId": "33330006-0000-4000-8000-000000000001",
        "props": {
          "name": "Illustrative river", "strokeColor": "#28E9DF", "strokeWidth": 16,
          "routeStyle": "solid", "head": "none", "traveller": { "kind": "none", "size": 16 },
          "reveal": { "startFrame": 0, "endFrame": 1 }, "fadeInFrames": 0, "fadeOutFrames": 0
        }
      }
    ]
  }
]
```

```json expect=R06
{
  "/layers/0/source/kind": "manual",
  "/layers/0/geometry/coordinates": [[106.69, 10.76], [106.698, 10.768], [106.695, 10.777], [106.706, 10.784], [106.702, 10.792], [106.711, 10.8]],
  "/layers/0/strokeColor": "#28E9DF",
  "/layers/0/strokeWidth": 16,
  "/layers/0/routeStyle": "solid",
  "/layers/0/head": "none",
  "/layers/0/traveller": { "kind": "none", "size": 16 },
  "/layers/0/reveal": { "startFrame": 0, "endFrame": 1 }
}
```

Check in the preview:

- Inspect frame 1; confirm that the full river course appears as a broad, continuous cyan stroke.
- Play through the hold; confirm that no head, traveller or moving dashes appear on the river.

### R07 — Photo clipped to a region

Use a polygon image fill to illustrate an area with a photograph clipped to its boundary; upload a photo first and scale frames to your fps.

Run the two `document_patch` steps below separately. In step 1, replace the example `addMedia.assetId` with the uploaded image ID and create a temporary image layer. After saving step 1, call `document_get`, find that image layer by its ID, and read its actual `assetId`. Use that value for the polygon's `fillImage.assetId` in step 2, with the latest revision as `baseRevision`, then remove the temporary layer.

`addMedia` deduplicates by `(kind, SHA-256)`: if `/assets` already contains an image with identical bytes, it reuses that asset's ID instead of adding the uploaded ID. `createdIds` returns the created layer ID, not the asset ID. The example IDs and expectations below apply to the harness's fresh project; read the layer's `assetId` before step 2 in an existing project.

If the image is already in `/assets`, use that existing asset ID directly in `fillImage.assetId`, skip step 1, and omit `removeLayer` from step 2.

```json recipe=R07 fixture=media
[
  {
    "operations": [
      { "op": "addMedia", "assetId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaa1", "id": "33330007-0000-4000-8000-000000000001" }
    ]
  },
  {
    "operations": [
      { "op": "setCameraKeyframe", "frame": 0, "center": [106.7, 10.78], "zoom": 13, "pitch": 0, "bearing": 0 },
      {
        "op": "addLayer", "type": "polygon", "id": "33330007-0000-4000-8000-000000000002",
        "props": {
          "name": "Illustrative photo region",
          "geometry": { "type": "Polygon", "coordinates": [[[106.686, 10.768], [106.708, 10.764], [106.714, 10.788], [106.698, 10.798], [106.688, 10.788], [106.686, 10.768]]] },
          "fillImage": { "assetId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaa1", "enabled": true, "kind": "image" },
          "fillColor": "#FFFFFF", "fillOpacity": 1,
          "strokeColor": "#28E9DF", "strokeWidth": 6, "neon": { "strokeColor": true },
          "emphasis": "none", "fadeInFrames": 0, "fadeOutFrames": 0
        }
      },
      { "op": "removeLayer", "layerIds": ["33330007-0000-4000-8000-000000000001"] }
    ]
  }
]
```

```json expect=R07
{
  "/layers/0/id": "33330007-0000-4000-8000-000000000002",
  "/layers/0/type": "polygon",
  "/layers/0/geometry": { "type": "Polygon", "coordinates": [[[106.686, 10.768], [106.708, 10.764], [106.714, 10.788], [106.698, 10.798], [106.688, 10.788], [106.686, 10.768]]] },
  "/layers/0/fillImage": { "assetId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaa1", "enabled": true, "kind": "image" },
  "/layers/0/fillOpacity": 1,
  "/layers/0/neon": { "strokeColor": true },
  "/assets/0/id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaa1",
  "/assets/0/kind": "image"
}
```

Check in the preview:

- Inspect the region with a real uploaded photo; confirm that the picture ends exactly at the polygon boundary.
- Check outside the silhouette; confirm that the map stays visible without a separate rectangular image overlay.
- Check the bright border; keep it legible without obscuring the photo's edges.

### R08 — Illustrative 500 m catchment with ground pulses

Use a metric radar marker to suggest a 500 m station catchment with pulsing ground locator rings; treat the radius as an example and scale frames to your fps.

```json recipe=R08 fixture=blank
[
  {
    "operations": [
      { "op": "setCameraKeyframe", "frame": 0, "center": [106.7, 10.78], "zoom": 14, "pitch": 45, "bearing": 0 },
      {
        "op": "addLayer", "type": "marker", "id": "33330008-0000-4000-8000-000000000001", "position": [106.7, 10.78],
        "props": {
          "name": "Illustrative 500 m catchment", "color": "#28E9DF", "size": 20,
          "markerStyle": "dot", "emphasis": "radar",
          "radar": {
            "enabled": true, "mode": "meters", "radiusMeters": 500, "radiusPixels": 60,
            "cycleSeconds": 3, "opacity": 0.65, "strokeWidth": 2, "rings": 3, "placement": "map"
          },
          "fadeInFrames": 0, "fadeOutFrames": 0
        }
      }
    ]
  }
]
```

```json expect=R08
{
  "/layers/0/type": "marker",
  "/layers/0/position": [106.7, 10.78],
  "/layers/0/emphasis": "radar",
  "/layers/0/radar": {
    "enabled": true, "mode": "meters", "radiusMeters": 500, "radiusPixels": 60,
    "cycleSeconds": 3, "opacity": 0.65, "strokeWidth": 2, "rings": 3, "placement": "map"
  },
  "/layers/0/endFrame": 900,
  "/composition/durationFrames": 900
}
```

Check in the preview:

- Play frames 0–180; confirm that three staggered rings expand and fade around the marker on a repeating three-second cycle.
- Check the tilted view; confirm that the rings lie on the map plane and read as flattened ellipses around the ground point.
- Inspect the largest pulse; keep the full 500 m example radius inside the frame.

## Text, media and 3D

### R10 — Place name lying on the ground

Use this to stamp a district, road or landmark name flat on the map plane so it rotates and foreshortens with terrain; replace the example UUID and scale frames to your fps.

```json recipe=R10 fixture=blank
[
  {
    "operations": [
      { "op": "addLayer", "type": "text", "atFrame": 30, "id": "44440010-0000-4000-8000-000000000001", "props": { "startFrame": 30, "endFrame": 900 } },
      {
        "op": "updateLayer",
        "layerId": "44440010-0000-4000-8000-000000000001",
        "props": {
          "name": "Ground place label",
          "text": "HARBOR DISTRICT",
          "fontFamily": "Be Vietnam Pro",
          "fontSize": 56,
          "fontWeight": 800,
          "color": "#FFFFFF",
          "align": "center",
          "textPlacement": "map-flat",
          "mapText": {
            "position": [106.7009, 10.7769],
            "altitudeMeters": 0,
            "widthMeters": 600,
            "bearing": 25,
            "thicknessMeters": 0
          },
          "textStyle": {
            "case": "uppercase",
            "letterSpacing": 4,
            "stroke": { "enabled": true, "color": "#0E1116", "width": 3 }
          },
          "fadeInFrames": 12,
          "fadeOutFrames": 12,
          "motion": { "enter": "fade", "exit": "fade" }
        }
      }
    ]
  }
]
```

```json expect=R10
{
  "/layers/0/type": "text",
  "/layers/0/textPlacement": "map-flat",
  "/layers/0/fontSize": 56,
  "/layers/0/mapText/position": [106.7009, 10.7769],
  "/layers/0/mapText/altitudeMeters": 0,
  "/layers/0/mapText/widthMeters": 600,
  "/layers/0/mapText/bearing": 25,
  "/layers/0/mapText/thicknessMeters": 0
}
```

Check in the preview:
- The place name lies flat on the ground along the 25-degree bearing and foreshortens whenever the camera pitches.
- Adjust `fontSize` for larger or smaller glyphs inside the text box. `mapText.widthMeters` sets the ground width of the entire projected plane, so changing it also scales the label on the map. Keep the ground footprint fixed when tuning typography, then check the intended zoom and pitch for wrapping and legibility.
- The dark stroke keeps every letter readable over bright streets and dark satellite imagery.
- The text stays locked to its ground coordinate without drifting during pans or zooms.

### R11 — Upright 3D brand lettering

Use this to stand extruded brand or project lettering upright above a parcel in world space; replace the example UUID and scale frames to your fps.

```json recipe=R11 fixture=blank
[
  {
    "operations": [
      { "op": "addLayer", "type": "text", "atFrame": 30, "id": "44440011-0000-4000-8000-000000000001", "props": { "startFrame": 30, "endFrame": 900 } },
      {
        "op": "updateLayer",
        "layerId": "44440011-0000-4000-8000-000000000001",
        "props": {
          "name": "Upright brand lettering",
          "text": "APEX TOWER",
          "fontFamily": "Montserrat",
          "fontSize": 72,
          "fontWeight": 900,
          "color": "#FFFFFF",
          "align": "center",
          "textPlacement": "map-upright",
          "mapText": {
            "position": [106.7009, 10.7769],
            "altitudeMeters": 20,
            "widthMeters": 320,
            "bearing": 0,
            "thicknessMeters": 18
          },
          "textStyle": {
            "case": "uppercase",
            "letterSpacing": 4,
            "stroke": { "enabled": true, "color": "#0E1116", "width": 2 }
          },
          "fadeInFrames": 15,
          "fadeOutFrames": 12,
          "motion": { "enter": "fade", "exit": "fade" }
        }
      }
    ]
  }
]
```

```json expect=R11
{
  "/layers/0/type": "text",
  "/layers/0/textPlacement": "map-upright",
  "/layers/0/mapText/altitudeMeters": 20,
  "/layers/0/mapText/thicknessMeters": 18
}
```

Check in the preview:
- Under a pitched camera (35–55 degrees), the letters stand upright above the parcel with visible extruded sidewalls.
- Changing camera bearing reveals the world-oriented side and back faces instead of billboarding flat to the screen.
- The white fill and dark outline keep the brand name sharp against dark terrain.

### R12 — Project logo laid on the parcel

Use this to lay a project logo or site plan flat inside a convex ground quadrilateral as a perspective decal; upload or import the image first, replace the example `assetId` and UUID, and scale frames to your fps.

```json recipe=R12 fixture=media
[
  {
    "operations": [
      {
        "op": "addMedia",
        "assetId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaa1",
        "atFrame": 30,
        "id": "44440012-0000-4000-8000-000000000001"
      },
      {
        "op": "updateLayer",
        "layerId": "44440012-0000-4000-8000-000000000001",
        "props": {
          "name": "Parcel logo",
          "placement": "map",
          "mapFit": "contain",
          "geoCorners": [
            [106.697, 10.78],
            [106.705, 10.78],
            [106.705, 10.774],
            [106.697, 10.774]
          ],
          "opacity": 0.95,
          "fadeInFrames": 12,
          "fadeOutFrames": 12,
          "motion": { "enter": "fade", "exit": "fade" }
        }
      }
    ]
  }
]
```

```json expect=R12
{
  "/layers/0/type": "image",
  "/layers/0/placement": "map",
  "/layers/0/mapFit": "contain",
  "/layers/0/assetId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaa1",
  "/layers/0/geoCorners": [
    [106.697, 10.78],
    [106.705, 10.78],
    [106.705, 10.774],
    [106.697, 10.774]
  ]
}
```

Check in the preview:
- The image lies flat on the map inside the `[NW, NE, SE, SW]` quadrilateral and tilts in perspective with the ground.
- `mapFit: "contain"` preserves the logo's proportions without stretching it to the quad borders.
- All four corners remain locked to the same ground footprint across camera moves.

### R13 — Floating photo pin

Use this to anchor a screen-facing photo or cutout sprite to a map coordinate so it scales with zoom; upload or import the image first, replace the example `assetId` and UUID, and scale frames to your fps.

```json recipe=R13 fixture=media
[
  {
    "operations": [
      {
        "op": "addMedia",
        "assetId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaa1",
        "atFrame": 60,
        "id": "44440013-0000-4000-8000-000000000001"
      },
      {
        "op": "updateLayer",
        "layerId": "44440013-0000-4000-8000-000000000001",
        "props": {
          "name": "Floating photo pin",
          "placement": "map-pin",
          "mapPin": {
            "position": [106.7009, 10.7769],
            "widthMeters": 450,
            "aspectRatio": 1.78,
            "rotation": 0
          },
          "fit": "cover",
          "fadeInFrames": 12,
          "fadeOutFrames": 12,
          "motion": { "enter": "pop", "exit": "fade" }
        }
      }
    ]
  }
]
```

```json expect=R13
{
  "/layers/0/type": "image",
  "/layers/0/placement": "map-pin",
  "/layers/0/assetId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaa1",
  "/layers/0/mapPin/position": [106.7009, 10.7769],
  "/layers/0/mapPin/widthMeters": 450,
  "/layers/0/mapPin/aspectRatio": 1.78,
  "/layers/0/mapPin/rotation": 0
}
```

Check in the preview:
- The photo faces the camera upright above its pinned coordinate rather than lying flat on the ground.
- Zooming in or out scales the image proportionally with ground distance via `widthMeters`.
- The pin stays inside the safe area and pops in cleanly without clipping the frame edges.

### R14 — Photo callout with connector (polaroid stand-in)

The callout's `offset: [x, y]` moves the card from the projected anchor in fractions of the shorter canvas edge. Each value must be in `[-1, 1]`. Positive x moves right and positive y moves down. Here `[0.06, -0.18]` is about 65 px right and 194 px up on a 1080 × 1920 canvas. Use the same units for R15.

Use this to link a framed site photo card to a map anchor with a curved leader line, like airport explainers that pin photo cards to the map; replace the example UUIDs and scale frames to your fps. Upload or import the image first, then run step 1 (`addMedia`) to register it in `/assets` through a temporary image layer. Do not assume the uploaded `assetId` survives import unchanged: if `/assets` already holds an image with identical `kind` and SHA-256 bytes, `addMedia` reuses that existing document asset ID instead of adding the uploaded one, and `createdIds` returns the new layer ID rather than the asset ID. After step 1, call `document_get`, read the actual `assetId` from the created image layer, and pass that value as `imageAssetId` in step 2 (which creates the anchor and callout, then removes the temporary image layer while `/assets` keeps the image referenced by the callout). If the image is already in `/assets`, skip step 1 and omit `removeLayer` in step 2.

```json recipe=R14 fixture=media
[
  {
    "operations": [
      {
        "op": "addMedia",
        "assetId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaa1",
        "atFrame": 60,
        "id": "44440014-0000-4000-8000-000000000002"
      }
    ]
  },
  {
    "operations": [
      {
        "op": "addLayer",
        "type": "marker",
        "atFrame": 60,
        "position": [106.7009, 10.7769],
        "id": "44440014-0000-4000-8000-000000000001",
        "props": {
          "name": "Site anchor",
          "startFrame": 60,
          "endFrame": 900,
          "color": "#F59E0B",
          "size": 24,
          "markerStyle": "dot",
          "fadeInFrames": 12,
          "fadeOutFrames": 12
        }
      },
      {
        "op": "addLayer",
        "type": "callout",
        "atFrame": 60,
        "position": [106.7009, 10.7769],
        "id": "44440014-0000-4000-8000-000000000003",
        "props": { "startFrame": 60, "endFrame": 900 }
      },
      {
        "op": "updateLayer",
        "layerId": "44440014-0000-4000-8000-000000000003",
        "props": {
          "name": "Site photo card",
          "text": "North Terminal",
          "subtitle": "Illustrative site view",
          "target": {
            "layerId": "44440014-0000-4000-8000-000000000001",
            "anchor": "center"
          },
          "imageAssetId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaa1",
          "offset": [0.06, -0.18],
          "fontSize": 28,
          "color": "#FFFFFF",
          "backgroundColor": "#0E1218",
          "accentColor": "#F59E0B",
          "style": "glass-dark",
          "shape": "card",
          "connector": "curve",
          "fadeInFrames": 12,
          "fadeOutFrames": 12,
          "motion": { "enter": "pop", "exit": "fade" }
        }
      },
      {
        "op": "removeLayer",
        "layerIds": ["44440014-0000-4000-8000-000000000002"]
      }
    ]
  }
]
```

```json expect=R14
{
  "/layers/0/id": "44440014-0000-4000-8000-000000000001",
  "/layers/1/type": "callout",
  "/layers/1/target/layerId": "44440014-0000-4000-8000-000000000001",
  "/layers/1/target/anchor": "center",
  "/layers/1/connector": "curve",
  "/layers/1/shape": "card",
  "/layers/1/imageAssetId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaa1"
}
```

Check in the preview:
- The photo card sits offset above the amber anchor dot with a smooth curved connector joining them.
- The uploaded photo, title and subtitle render cleanly inside the dark glass card without clipping.
- Panning or zooming moves the anchor and card together while keeping the curved stem attached.

### R15 — Label that rides the route head

Use this to attach a pill label to a drawing route's moving traveller head so distance or corridor text travels with the stroke; replace the example UUIDs and scale frames to your fps.

```json recipe=R15 fixture=blank
[
  {
    "operations": [
      {
        "op": "addRoute",
        "profile": "manual",
        "waypoints": [
          [106.685, 10.768],
          [106.701, 10.777],
          [106.718, 10.788]
        ],
        "atFrame": 30,
        "id": "44440015-0000-4000-8000-000000000001"
      },
      {
        "op": "updateLayer",
        "layerId": "44440015-0000-4000-8000-000000000001",
        "props": {
          "name": "Corridor route",
          "strokeColor": "#38BDF8",
          "strokeWidth": 8,
          "head": "dot",
          "traveller": {
            "kind": "dot",
            "size": 24,
            "color": "#FFFFFF"
          },
          "reveal": {
            "startFrame": 30,
            "endFrame": 210
          }
        }
      },
      {
        "op": "addLayer",
        "type": "callout",
        "atFrame": 30,
        "id": "44440015-0000-4000-8000-000000000002",
        "props": { "startFrame": 30, "endFrame": 900 }
      },
      {
        "op": "updateLayer",
        "layerId": "44440015-0000-4000-8000-000000000002",
        "props": {
          "name": "Route head chip",
          "text": "Segment A · ~4 km",
          "target": {
            "layerId": "44440015-0000-4000-8000-000000000001",
            "anchor": "traveller"
          },
          "offset": [0.04, -0.09],
          "fontSize": 28,
          "color": "#FFFFFF",
          "backgroundColor": "#0E1218",
          "style": "glass-dark",
          "shape": "pill",
          "connector": "straight",
          "fadeInFrames": 10,
          "fadeOutFrames": 12,
          "motion": { "enter": "pop", "exit": "fade" }
        }
      }
    ]
  }
]
```

```json expect=R15
{
  "/layers/0/type": "route",
  "/layers/1/type": "callout",
  "/layers/1/target/layerId": "44440015-0000-4000-8000-000000000001",
  "/layers/1/target/anchor": "traveller",
  "/layers/1/shape": "pill"
}
```

Check in the preview:
- Scrubbing from frame 30 to frame 210 advances the dark pill smoothly with the route's leading dot.
- The stem offsets the pill clear of the route stroke so the corridor text stays readable throughout the draw-on.
- After frame 210, the pill holds steadily at the route endpoint so the viewer can finish reading.

### R16 — Teardrop amenity pin + PNG cutout + bottom brand strip

Use this to combine a world-anchored teardrop amenity pin with a screen-placed PNG cutout and persistent bottom brand strip inside the 9:16 safe area; upload or import the cutout PNG first, replace the example `assetId` and UUIDs, and scale frames to your fps.

```json recipe=R16 fixture=media
[
  {
    "operations": [
      {
        "op": "addEffectPreset",
        "presetId": "amenity-pin-airport",
        "atFrame": 30,
        "position": [106.7009, 10.7769],
        "id": "44440016-0000-4000-8000-000000000001"
      },
      {
        "op": "updateLayer",
        "layerId": "44440016-0000-4000-8000-000000000001",
        "props": {
          "name": "Airport pin",
          "color": "#F59E0B",
          "amenity": {
            "icon": "airport",
            "label": "Hub Airport",
            "style": "pin"
          }
        }
      },
      {
        "op": "addMedia",
        "assetId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaa1",
        "atFrame": 30,
        "id": "44440016-0000-4000-8000-000000000002"
      },
      {
        "op": "updateLayer",
        "layerId": "44440016-0000-4000-8000-000000000002",
        "props": {
          "name": "Foreground cutout",
          "placement": "screen",
          "fit": "contain",
          "rect": {
            "x": 0.12,
            "y": 0.44,
            "width": 0.22,
            "height": 0.13,
            "rotation": 0
          },
          "fadeInFrames": 12,
          "fadeOutFrames": 12,
          "motion": { "enter": "rise", "exit": "fade" }
        }
      },
      {
        "op": "addLayer",
        "type": "text",
        "atFrame": 0,
        "id": "44440016-0000-4000-8000-000000000003"
      },
      {
        "op": "updateLayer",
        "layerId": "44440016-0000-4000-8000-000000000003",
        "props": {
          "name": "Bottom brand strip",
          "text": "DEMO STUDIO · MAP SERIES",
          "textPlacement": "screen",
          "rect": {
            "x": 0.12,
            "y": 0.58,
            "width": 0.6,
            "height": 0.06,
            "rotation": 0
          },
          "fontFamily": "Be Vietnam Pro",
          "fontSize": 26,
          "fontWeight": 700,
          "color": "#FFFFFF",
          "align": "left",
          "textStyle": {
            "case": "uppercase",
            "letterSpacing": 1.5,
            "lineHeight": 1.2,
            "background": {
              "enabled": true,
              "color": "#0E1218",
              "opacity": 0.88,
              "padding": 14,
              "radius": 12
            }
          },
          "fadeInFrames": 12,
          "fadeOutFrames": 12,
          "motion": { "enter": "fade", "exit": "fade" }
        }
      }
    ]
  }
]
```

```json expect=R16
{
  "/layers/0/type": "marker",
  "/layers/0/amenity/icon": "airport",
  "/layers/0/amenity/style": "pin",
  "/layers/1/type": "image",
  "/layers/1/placement": "screen",
  "/layers/1/rect/y": 0.44,
  "/layers/2/type": "text",
  "/layers/2/textPlacement": "screen",
  "/layers/2/rect/y": 0.58
}
```

Check in the preview:
- The teardrop airport pin sits cleanly on its map coordinate with the icon and label legible over the basemap.
- Both the screen-placed PNG cutout and dark brand strip stay above `y = 0.65` and left of `x = 0.72` (clear of the 9:16 bottom UI zone and lower-right icon rail).
- The cutout and brand strip remain fixed on screen without colliding with each other while the map moves behind them.

## Data, states and camera

Use each recipe independently on a blank 900-frame, 30 fps, 9:16 project; scale frames to your fps. Treat every example number, status and coordinate as illustrative. Replace them with supplied or verified inputs before publishing. Match layer and camera array indices against `document_get` when adapting these patches to an existing project; resolve a generated chart through `createdIds` before editing it.

### R20 — Two-tone headline with a counting number

Use two text layers to pair a white heading with an amber count that animates a map metric; scale frames to your fps.

In a factual explainer, set `counter.to` to the exact sourced figure and match its units and precision. Keep any projection tag and source visible in separate static text alongside the count. Values between `from` and `to` are animation only. Use the settled frame for published stills and numeric verification.

```json recipe=R20 fixture=blank
[
  {
    "operations": [
      { "op": "applyMapLook", "patch": { "stylePresetId": "dark" } },
      {
        "op": "addLayer", "type": "text", "id": "55550020-0000-4000-8000-000000000001",
        "props": {
          "name": "Example headline", "text": "Illustrative total", "textPlacement": "screen",
          "rect": { "x": 0.18, "y": 0.16, "width": 0.64, "height": 0.1, "rotation": 0 },
          "fontFamily": "Inter", "fontSize": 60, "fontWeight": 800, "color": "#FFFFFF", "align": "left",
          "endFrame": 180, "textReveal": "none"
        }
      },
      {
        "op": "addLayer", "type": "text", "id": "55550020-0000-4000-8000-000000000002",
        "props": {
          "name": "Example count", "text": "1200 units", "textPlacement": "screen",
          "rect": { "x": 0.18, "y": 0.27, "width": 0.64, "height": 0.12, "rotation": 0 },
          "fontFamily": "Inter", "fontSize": 84, "fontWeight": 800, "color": "#F59E0B", "align": "left",
          "endFrame": 180, "textReveal": "none",
          "counter": { "enabled": true, "from": 0, "to": 1200, "decimals": 0, "prefix": "", "suffix": " units", "durationFrames": 45, "grouping": true }
        }
      }
    ]
  }
]
```

```json expect=R20
{
  "/layers/0/type": "text", "/layers/0/color": "#FFFFFF",
  "/layers/1/type": "text", "/layers/1/color": "#F59E0B",
  "/layers/1/counter": { "enabled": true, "from": 0, "to": 1200, "decimals": 0, "prefix": "", "suffix": " units", "durationFrames": 45, "grouping": true },
  "/composition/durationFrames": 900
}
```

Check in the preview:

- Keep the white heading above the amber number without overlap.
- Scrub frames 0–43 to check the animated count. Verify the completed number and unit at frame 44, allowing for the locale-specific grouping separator.
- Hold the completed number through frame 179 and keep both lines inside the portrait frame. Allow at least 1.5 s of reading time after settlement in an adapted explainer.

### R21 — Not approved stamp and dark caveat card

Use a stamp above a separate caveat card for an illustrative unapproved state, with a dark panel and a vivid caution label; scale frames to your fps.

`textReveal: "stamp"` uses word-staggered reveal timing. Reveal progress reaches 1 after `min(revealFrames, endFrame - startFrame - 1)` frames for clips longer than one frame; `revealFrames` defaults to 60. Here that is frame 60 (2 s at 30 fps), leaving frames 60–179 for the settled hold. For a faster caveat entrance, set `revealFrames` to 15–20 and keep the reading hold, or cut to a static stamp with `textReveal: "none"`.

```json recipe=R21 fixture=blank
[
  {
    "operations": [
      { "op": "applyMapLook", "patch": { "stylePresetId": "dark", "mapDarkness": 0.4 } },
      {
        "op": "addLayer", "type": "text", "id": "55550021-0000-4000-8000-000000000001",
        "props": {
          "name": "Example approval stamp", "text": "Not approved", "textPlacement": "screen", "textReveal": "stamp",
          "rect": { "x": 0.18, "y": 0.27, "width": 0.64, "height": 0.12, "rotation": -6 },
          "fontFamily": "Inter", "fontSize": 64, "fontWeight": 900, "color": "#FACC15", "align": "center",
          "endFrame": 180
        }
      },
      {
        "op": "addLayer", "type": "text", "id": "55550021-0000-4000-8000-000000000002",
        "props": {
          "name": "Example caveat card", "text": "Illustrative status only.\nVerify before use.", "textPlacement": "screen", "textReveal": "none",
          "rect": { "x": 0.18, "y": 0.48, "width": 0.52, "height": 0.14, "rotation": 0 },
          "fontFamily": "Inter", "fontSize": 36, "fontWeight": 600, "color": "#FFFFFF", "align": "center", "endFrame": 180,
          "textStyle": { "background": { "enabled": true, "color": "#0B0F14", "opacity": 0.85, "padding": 24, "radius": 16 } }
        }
      }
    ]
  }
]
```

```json expect=R21
{
  "/layers/0/text": "Not approved", "/layers/0/textReveal": "stamp",
  "/layers/1/textStyle/background": { "enabled": true, "color": "#0B0F14", "opacity": 0.85, "padding": 24, "radius": 16 }
}
```

Check in the preview:

- Play the entrance to see the tilted yellow stamp settle above the card by frame 60.
- Keep the white caveat readable on its rounded dark background, with clear space around both lines.
- Hold the settled stamp and card together until frame 179.

### R22 — Desaturate the map for an inactive state

Use map-only saturation keys to introduce an inactive state while retaining a coloured warning over the monochrome map; scale frames to your fps.

Read `/map/gradeAnimation` first. The creation below is for a missing animation; if `/map/gradeAnimation/keys` exists, append each new key with `add /map/gradeAnimation/keys/-` instead of replacing the animation. Preserve existing keys and use distinct IDs and frames.

```json recipe=R22 fixture=blank
[
  {
    "operations": [
      { "op": "applyMapLook", "patch": { "stylePresetId": "satellite" } },
      {
        "op": "add", "path": "/map/gradeAnimation",
        "value": { "keys": [
          { "id": "55550022-0000-4000-8000-000000000001", "frame": 60, "easing": "linear", "values": { "grade.saturation": 1 } },
          { "id": "55550022-0000-4000-8000-000000000002", "frame": 90, "easing": "linear", "values": { "grade.saturation": 0 } }
        ] }
      },
      {
        "op": "addLayer", "type": "text", "id": "55550022-0000-4000-8000-000000000003", "atFrame": 60,
        "props": {
          "name": "Example inactive warning", "text": "Inactive · example", "textPlacement": "screen", "textReveal": "none",
          "rect": { "x": 0.18, "y": 0.18, "width": 0.64, "height": 0.12, "rotation": 0 },
          "fontFamily": "Inter", "fontSize": 52, "fontWeight": 800, "color": "#FACC15", "align": "center",
          "startFrame": 60, "endFrame": 150,
          "textStyle": { "background": { "enabled": true, "color": "#0B0F14", "opacity": 0.85, "padding": 16, "radius": 12 } }
        }
      }
    ]
  }
]
```

```json expect=R22
{
  "/map/gradeAnimation/keys/0/frame": 60, "/map/gradeAnimation/keys/0/values/grade.saturation": 1,
  "/map/gradeAnimation/keys/1/frame": 90, "/map/gradeAnimation/keys/1/values/grade.saturation": 0,
  "/layers/0/type": "text", "/layers/0/color": "#FACC15", "/layers/0/startFrame": 60, "/layers/0/endFrame": 150
}
```

The last saturation key holds to the end of the video, even after the warning layer ends. If colour should return for the CTA, append a hold key at its start and a restore key 30 frames later; for a CTA starting at frame 750 (scale frames to your fps):

```json
{
  "operations": [
    { "op": "add", "path": "/map/gradeAnimation/keys/-", "value": { "id": "55550022-0000-4000-8000-000000000004", "frame": 750, "easing": "linear", "values": { "grade.saturation": 0 } } },
    { "op": "add", "path": "/map/gradeAnimation/keys/-", "value": { "id": "55550022-0000-4000-8000-000000000005", "frame": 780, "easing": "linear", "values": { "grade.saturation": 1 } } }
  ]
}
```

Check in the preview:

- Compare frames 60, 75 and 90 to see the satellite map lose colour over one second.
- Keep the warning yellow throughout the transition and the monochrome hold.
- Scrub back before frame 60 to confirm the map returns to full saturation.

### R23 — Dashed route for proposed work

Use a dashed illustrative alignment to distinguish a proposed phase from active solid routes; scale frames to your fps.

```json recipe=R23 fixture=blank
[
  {
    "operations": [
      { "op": "applyMapLook", "patch": { "stylePresetId": "dark" } },
      { "op": "setCameraKeyframe", "frame": 0, "center": [106.7, 10.78], "zoom": 12, "pitch": 0, "bearing": 0 },
      {
        "op": "addRoute", "id": "55550023-0000-4000-8000-000000000001", "profile": "manual",
        "waypoints": [[106.69, 10.76], [106.7, 10.78], [106.71, 10.8]]
      },
      {
        "op": "updateLayer", "layerId": "55550023-0000-4000-8000-000000000001",
        "props": { "name": "Proposed illustrative alignment", "routeStyle": "dashed", "strokeColor": "#38BDF8", "strokeWidth": 8, "reveal": { "startFrame": 0, "endFrame": 90 } }
      },
      {
        "op": "addLayer", "type": "text", "id": "55550023-0000-4000-8000-000000000002",
        "props": {
          "name": "Proposal label", "text": "Proposed\nIllustrative alignment", "textPlacement": "screen",
          "rect": { "x": 0.18, "y": 0.16, "width": 0.64, "height": 0.12, "rotation": 0 },
          "fontFamily": "Inter", "fontSize": 38, "fontWeight": 700, "color": "#FFFFFF", "align": "center", "textReveal": "none"
        }
      }
    ]
  }
]
```

```json expect=R23
{
  "/layers/0/type": "route", "/layers/0/routeStyle": "dashed", "/layers/0/source/kind": "manual",
  "/layers/0/reveal": { "startFrame": 0, "endFrame": 90 },
  "/layers/1/text": "Proposed\nIllustrative alignment"
}
```

Check in the preview:

- Play frames 0–90 to see the dashed cyan route draw from the first waypoint to the last.
- Keep gaps visible along the completed route and retain the proposal label above it.
- Keep all three waypoints within the portrait map view.

### R24 — Stacked bar chart on the ground

Use inline example data to place a stacked comparison chart on the map plane; scale frames to your fps.

Run step 1 to add the dataset and chart. Before step 2, call `document_get` and compute the new chart's index as `document.layers.length - 1`: `addChartLayer` appends it as the last layer. Confirm its ID matches step 1's saved `createdIds[3]`, then replace **every** `/layers/0/` prefix in step 2 with `/layers/<that index>/` and use the revision just read. Index 0 below applies only to the empty-project example. If the revision changes, read and locate the chart by its saved ID again. The expect pointers also assume the empty fixture; locate this dataset and chart by ID when checking an existing project.

```json recipe=R24 fixture=blank
[
  {
    "operations": [
      { "op": "applyMapLook", "patch": { "stylePresetId": "dark" } },
      { "op": "setCameraKeyframe", "frame": 0, "center": [106.7, 10.78], "zoom": 13, "pitch": 40, "bearing": 0 },
      {
        "op": "addDataset",
        "dataset": {
          "id": "55550024-0000-4000-8000-000000000001", "name": "Illustrative units",
          "columns": [
            { "id": "55550024-0000-4000-8000-000000000002", "name": "Example", "type": "category" },
            { "id": "55550024-0000-4000-8000-000000000003", "name": "Part A", "type": "number" },
            { "id": "55550024-0000-4000-8000-000000000004", "name": "Part B", "type": "number" }
          ],
          "rows": [["Option A", 20, 30], ["Option B", 30, 40]]
        }
      },
      { "op": "addChartLayer", "datasetId": "55550024-0000-4000-8000-000000000001", "kind": "bar-stacked" }
    ]
  },
  {
    "operations": [
      { "op": "replace", "path": "/layers/0/style/showLegend", "value": true },
      { "op": "add", "path": "/layers/0/placement", "value": "ground" },
      { "op": "add", "path": "/layers/0/geoCorners", "value": [[106.69, 10.79], [106.71, 10.79], [106.71, 10.77], [106.69, 10.77]] },
      { "op": "add", "path": "/layers/0/sort", "value": "none" },
      { "op": "add", "path": "/layers/0/reveal", "value": { "style": "grow", "order": "row", "delayFrames": 0, "durationFrames": 60 } }
    ]
  }
]
```

```json expect=R24
{
  "/datasets/0/rows": [["Option A", 20, 30], ["Option B", 30, 40]],
  "/layers/0/datasetId": "55550024-0000-4000-8000-000000000001",
  "/layers/0/chartKind": "bar-stacked", "/layers/0/placement": "ground",
  "/layers/0/style/showLegend": true,
  "/layers/0/category": "55550024-0000-4000-8000-000000000002",
  "/layers/0/series": ["55550024-0000-4000-8000-000000000003", "55550024-0000-4000-8000-000000000004"],
  "/layers/0/geoCorners": [[106.69, 10.79], [106.71, 10.79], [106.71, 10.77], [106.69, 10.77]],
  "/layers/0/sort": "none"
}
```

Check in the preview:

- Compare the settled bars after frame 60: Option A totals 50 example units and Option B totals 70.
- Distinguish Part A from Part B in each stacked bar and its legend.
- Confirm the chart follows the tilted ground quadrilateral and remains readable at the chosen zoom.

### R25 — Caption text in a navy box

Use the caption preset for a short screen caption on a navy subtitle band; scale frames to your fps.

```json recipe=R25 fixture=blank
[
  {
    "operations": [
      {
        "op": "addLayer", "type": "text", "id": "55550025-0000-4000-8000-000000000001",
        "props": {
          "name": "Example caption", "text": "Read the map\none step at a time.", "textPlacement": "screen", "textReveal": "none",
          "rect": { "x": 0.18, "y": 0.55, "width": 0.52, "height": 0.1, "rotation": 0 },
          "fontFamily": "Inter", "fontSize": 38, "align": "center", "endFrame": 150
        }
      },
      { "op": "applyPreset", "layerIds": ["55550025-0000-4000-8000-000000000001"], "textPresetId": "caption" }
    ]
  }
]
```

```json expect=R25
{
  "/layers/0/type": "text", "/layers/0/color": "#ffffff", "/layers/0/fontWeight": 600,
  "/layers/0/textStyle/background": { "enabled": true, "color": "#0f172a", "opacity": 0.8, "padding": 12, "radius": 8 },
  "/layers/0/endFrame": 150
}
```

Check in the preview:

- Keep the white caption centred on a navy rounded box with visible padding.
- Read both lines at phone size without covering the main map focus.
- Hold the caption through frame 149, then remove it at frame 150.

For a project with an existing voice-over, replace the example `layerId` below with that narration layer's ID from `document_get`, then send this patch body. Keep this example outside the executable recipe because the blank fixture has no narration.

```json
{
  "operations": [
    {
      "op": "updateNarration", "layerId": "55550025-0000-4000-8000-000000000002",
      "captions": { "background": "box", "backgroundColor": "#0f172a" }
    }
  ]
}
```

### R26 — Country-to-site fly-in, then slow orbit

Use a wide establishing view followed by a local descent and restrained orbit to reframe from country to site; scale frames to your fps.

Read `/camera/shots` first. If it exists, append each shot with `add /camera/shots/-` instead of adding an array at `/camera/shots`, which replaces existing shots. Preserve their IDs and time ranges; assign new IDs and avoid overlapping shots when combining recipes.

A shot owns frames `[startFrame, endFrame)`. Ordinary camera interpolation uses the first shot pose to bridge from earlier keys and samples the last shot frame (`endFrame - 1`) for the outgoing anchor at `endFrame`. If another shot starts at that frame, its first pose controls the camera there. Match the outgoing and incoming poses for a seamless cut, or leave a gap for interpolation. Place manual framing keys outside the shot and away from its exact boundaries, where the automatic anchors take precedence. Keep the subject and map style consistent across the bridge. With no later camera key or shot, the outgoing pose holds. Scrub both sides of each seam in the editor.

```json recipe=R26 fixture=blank
[
  {
    "operations": [
      { "op": "applyMapLook", "patch": { "stylePresetId": "satellite" } },
      { "op": "setCameraKeyframe", "frame": 0, "center": [107, 16], "zoom": 4.5, "pitch": 0, "bearing": 0 },
      { "op": "setCameraKeyframe", "frame": 90, "center": [109.2, 13.75], "zoom": 13, "pitch": 45, "bearing": 0 },
      { "op": "applyCameraPreset", "preset": "flyIn", "frame": 90, "frames": 90, "easing": "easeInOut" },
      {
        "op": "add", "path": "/camera/shots",
        "value": [
          {
            "id": "55550026-0000-4000-8000-000000000001", "name": "Example site orbit", "kind": "orbit",
            "startFrame": 240, "endFrame": 390,
            "target": { "kind": "point", "position": [109.2, 13.75], "altitude": 0 },
            "direction": "clockwise", "startBearing": 0, "sweep": 60, "distanceMeters": 2400, "pitch": 45
          }
        ]
      }
    ]
  }
]
```

```json expect=R26
{
  "/camera/keyframes/0/frame": 0, "/camera/keyframes/0/zoom": 4.5,
  "/camera/keyframes/1/frame": 90, "/camera/keyframes/1/zoom": 11, "/camera/keyframes/1/pitch": 0,
  "/camera/keyframes/2/frame": 179, "/camera/keyframes/2/center": [109.2, 13.75], "/camera/keyframes/2/zoom": 13,
  "/camera/shots/0/kind": "orbit", "/camera/shots/0/startFrame": 240, "/camera/shots/0/endFrame": 390,
  "/camera/shots/0/sweep": 60, "/camera/shots/0/pitch": 45,
  "/composition/durationFrames": 900
}
```

Check in the preview:

- Travel from the country-scale view at frame 0 to the example site, completing the local fly-in at frame 179.
- Scrub the automatic bridge from frame 179 toward the first orbit pose and compare frames 239 and 240 for a framing jump.
- Turn 60 degrees over frames 240–389 with the site centred. Compare frames 389 and 390 at the exit, then check the final hold.

### R27 — Travel along a coast with a path shot

Use a path of camera positions to follow a coastline while looking toward an illustrative coastal target; scale frames to your fps.

Each path waypoint is a numeric `[longitude, latitude, altitudeMeters]` tuple. Use 2–5,000 positions, longitude in `[-180, 180]`, latitude in `[-85.051129, 85.051129]` and altitude in `[0, 20000000]` meters. The point target's `altitude` is also in meters. Keep the camera above its look-at target through the entire path. Here `5000` means 5 km of camera altitude.

Read `/camera/shots` first. If it exists, append each shot with `add /camera/shots/-` instead of adding an array at `/camera/shots`, which replaces existing shots. Preserve their IDs and time ranges; assign new IDs and avoid overlapping shots when combining recipes.

```json recipe=R27 fixture=blank
[
  {
    "operations": [
      { "op": "applyMapLook", "patch": { "stylePresetId": "satellite" } },
      { "op": "setCameraKeyframe", "frame": 0, "center": [109.25, 13.75], "zoom": 11, "pitch": 45, "bearing": 0 },
      {
        "op": "add", "path": "/camera/shots",
        "value": [
          {
            "id": "55550027-0000-4000-8000-000000000001", "name": "Example coastal path", "kind": "path",
            "startFrame": 0, "endFrame": 180,
            "positions": [[109.23, 13.72, 5000], [109.23, 13.75, 5000], [109.23, 13.78, 5000]],
            "target": { "kind": "point", "position": [109.25, 13.75], "altitude": 0 }
          }
        ]
      }
    ]
  }
]
```

```json expect=R27
{
  "/camera/shots/0/kind": "path", "/camera/shots/0/startFrame": 0, "/camera/shots/0/endFrame": 180,
  "/camera/shots/0/positions": [[109.23, 13.72, 5000], [109.23, 13.75, 5000], [109.23, 13.78, 5000]],
  "/camera/shots/0/target": { "kind": "point", "position": [109.25, 13.75], "altitude": 0 }
}
```

Check in the preview:

- Compare frames 0, 90 and 179 to see the camera advance beside the coast while looking toward the same target.
- Keep the coastline visible and watch the middle waypoint for an abrupt change of direction.
- Compare the last path frame (179) with the first frame outside the shot (180). With no later camera key or shot, the final view holds.

### R28 — Style change with a white flash

Use a brief white flash to bridge a map-style change with a bright scene transition; scale frames to your fps.

```json recipe=R28 fixture=blank
[
  {
    "operations": [
      { "op": "applyMapLook", "patch": { "stylePresetId": "satellite" } },
      { "op": "setCameraKeyframe", "frame": 0, "center": [106.7, 10.78], "zoom": 12, "pitch": 30, "bearing": 0 },
      { "op": "setCameraKeyframe", "frame": 150, "center": [106.7, 10.78], "zoom": 12, "pitch": 30, "bearing": 0 },
      { "op": "add", "path": "/camera/keyframes/1/stylePresetId", "value": "dark" },
      { "op": "add", "path": "/camera/keyframes/1/mapTransition", "value": "flash-through-white" },
      { "op": "add", "path": "/camera/keyframes/1/mapTransitionFrames", "value": 12 }
    ]
  }
]
```

```json expect=R28
{
  "/map/stylePresetId": "satellite", "/camera/keyframes/1/frame": 150,
  "/camera/keyframes/1/stylePresetId": "dark",
  "/camera/keyframes/1/mapTransition": "flash-through-white", "/camera/keyframes/1/mapTransitionFrames": 12
}
```

Check in the preview:

- Hold the satellite view through frame 138, then watch the flash complete at frame 150.
- Step through frame 144 to see the white midpoint between the satellite and dark styles.
- Keep the camera framing unchanged across the transition and retain the dark style afterwards.

## Animated borders and colours

### R29 — Vệt sáng chạy quanh vùng

This executable example uses an explicitly illustrative test triangle. For a real province/parcel, replace the geometry with verified source geometry (or use `addRegion`) before applying the style. Do not present the triangle as a real administrative boundary. The full base outline remains while two highlights travel independently of camera movement.

```json recipe=R29 fixture=blank
[
  {"operations":[
    {"op":"addLayer","type":"polygon","id":"29292929-2929-4929-8929-292929292929","props":{"name":"Vùng minh họa thử hiệu ứng","geometry":{"type":"Polygon","coordinates":[[[108.1,16.0],[108.3,16.0],[108.2,16.2],[108.1,16.0]]]},"emphasis":"none"}},
    {"op":"applyLineStyle","layerIds":["29292929-2929-4929-8929-292929292929"],"presetId":"region-glow"}
  ]}
]
```

```json expect=R29
{"/layers/0/type":"polygon","/layers/0/pathAccent/enabled":true,"/layers/0/pathAccent/mode":"comet"}
```

Check frames 0, 30, 60 and consecutive frames around the loop seam. Islands and holes must never be connected by a tail. Check the same frames on globe with a partly hidden boundary. `rings: "exterior"` excludes holes; `all` includes them without joining them.

### R30 — Tuyến vẽ dần có đầu sáng

The manual line below is illustrative, not road routing. Keep that qualification in the video or substitute verified route geometry. The highlight follows the reveal/traveller, including its holds and direction; it does not run ahead of the revealed path.

```json recipe=R30 fixture=blank
[
  {"operations":[
    {"op":"addLayer","type":"route","id":"30303030-3030-4030-8030-303030303030","props":{"name":"Tuyến minh họa có đầu sáng","geometry":{"type":"LineString","coordinates":[[108.2,16.0],[108.2,16.8]]},"reveal":{"startFrame":0,"endFrame":120}}},
    {"op":"applyLineStyle","layerIds":["30303030-3030-4030-8030-303030303030"],"presetId":"reveal-head"}
  ]}
]
```

```json expect=R30
{"/layers/0/type":"route","/layers/0/pathAccent/enabled":true,"/layers/0/pathAccent/mode":"reveal-head"}
```

Check forward and reverse seeks at frames 0, 30, 60, 119 and 120; export must match. To attach a computed distance chip, use a callout with `target:{layerId:<route id>,anchor:"traveller"}` and `distanceLabel:{unit:"km",precision:1,prefix:"~",suffix:" minh họa"}`. It measures authored path distance travelled, not straight-line displacement or independent verified road length.

### R31 — Đổi màu trạng thái

This demonstrates a visual colour transition only. Supply the actual status and its source; do not infer operating/approved status from the preset colour. Colour-only keys retain `values:{}` in the saved document and interpolate in OKLab.

```json recipe=R31 fixture=blank
[
  {"operations":[
    {"op":"addLayer","type":"polygon","id":"31313131-3131-4131-8131-313131313131","props":{"name":"Vùng minh họa đổi màu","fillColor":"#64748b","strokeColor":"#64748b"}},
    {"op":"setLayerAnimationKey","layerId":"31313131-3131-4131-8131-313131313131","frame":0,"colorValues":[{"channel":"fillColor","color":"#64748b"},{"channel":"strokeColor","color":"#64748b"}]},
    {"op":"setLayerAnimationKey","layerId":"31313131-3131-4131-8131-313131313131","frame":90,"colorValues":[{"channel":"fillColor","color":"#22c55e"},{"channel":"strokeColor","color":"#22c55e"}],"easing":"easeInOut"}
  ]}
]
```

```json expect=R31
{"/layers/0/numericAnimation/keys/0/frame":0,"/layers/0/numericAnimation/keys/1/frame":90,"/layers/0/numericAnimation/keys/1/colorValues/0/color":"#22c55e"}
```

Inspect frame 45 as an in-progress transition and frame 90 as the settled state. A banded border uses `channel:"strokeBand",id:<band id>` instead of scalar strokeColor; gradient stops use `gradient.fillColor` plus their stop id.

Legacy tracked text on footage (`textPlacement: "video"` with `videoTrack.samples`) keeps working; never invent its samples. For new work glue layers to a planar track the user made in the editor (see "Graphics on footage (E4)" below, R48–R52) or to a 3D camera track they imported (see "Graphics in the 3D scene of footage (E5)", R58–R62), and [tracking.md](tracking.md).

## Presentation (E6)

These recipes need editor 0.1.3 or newer and use the native layers described in `presentation`. Every label, date, stage, count and capacity below is illustrative example input. Replace it with facts the user supplied; never infer a state, denominator or approval from the visual treatment.

### R32 — Milestone timeline

A completed prefix, one current milestone, then planned ones. Dates are display text the user supplied; the clock never fills them in. The reveal exposes the track and nodes in order over 60 frames.

```json recipe=R32 fixture=blank
[
  {"operations":[
    {"op":"addLayer","type":"infographic","id":"32323232-3232-4232-8232-323232323232","props":{
      "name":"Ví dụ mốc dự án","startFrame":0,"endFrame":180,
      "rect":{"x":0.08,"y":0.12,"width":0.84,"height":0.22,"rotation":0},
      "content":{"kind":"milestones","items":[
        {"id":"survey","label":"Khảo sát","date":"Q1","state":"complete"},
        {"id":"design","label":"Thiết kế","date":"Q2","state":"complete"},
        {"id":"permit","label":"Cấp phép","date":"Q3","state":"current"},
        {"id":"build","label":"Thi công","date":"Q4","state":"planned"}
      ]},
      "reveal":{"delayFrames":0,"durationFrames":60}
    }}
  ]}
]
```

```json expect=R32
{"/layers/0/type":"infographic","/layers/0/content/kind":"milestones","/layers/0/content/items/2/state":"current","/layers/0/reveal/durationFrames":60}
```

Check frames 0, 30 and 60: the completed connector stops at the current node, and planned nodes stay hollow. Keep item ids when reordering or renaming.

### R33 — Shared-stage status rows

Every row shares one stage grid. `stageProgress` is in stages (0 to the stage count), so 1.5 fills half of the second stage. `progress` animates all rows together.

```json recipe=R33 fixture=blank
[
  {"operations":[
    {"op":"addLayer","type":"infographic","id":"33333333-3333-4333-8333-000000000033","props":{
      "name":"Ví dụ tiến độ hạng mục","startFrame":0,"endFrame":180,
      "rect":{"x":0.08,"y":0.4,"width":0.84,"height":0.26,"rotation":0},
      "content":{"kind":"status-rows",
        "stages":[{"id":"plan","label":"Lập kế hoạch"},{"id":"approve","label":"Phê duyệt"},{"id":"deliver","label":"Triển khai"}],
        "rows":[{"id":"road","label":"Đường dẫn","stageProgress":3},{"id":"bridge","label":"Cầu","stageProgress":1.5},{"id":"park","label":"Công viên","stageProgress":0.5}]}
    }},
    {"op":"setLayerAnimationKey","layerId":"33333333-3333-4333-8333-000000000033","frame":0,"values":{"progress":0}},
    {"op":"setLayerAnimationKey","layerId":"33333333-3333-4333-8333-000000000033","frame":60,"values":{"progress":1},"easing":"easeOut"}
  ]}
]
```

```json expect=R33
{"/layers/0/content/kind":"status-rows","/layers/0/content/rows/1/stageProgress":1.5,"/layers/0/numericAnimation/keys/1/values/progress":1}
```

Check frame 30 (rows at half their final fill) and frame 60 (road complete, bridge halfway through approval, park halfway through planning).

### R34 — Checklist with sequential ticks

Ticks draw in item order through the reveal; unchecked items stay unchecked. Only tick what the user confirmed.

```json recipe=R34 fixture=blank
[
  {"operations":[
    {"op":"addLayer","type":"infographic","id":"34343434-3434-4434-8434-343434343434","props":{
      "name":"Ví dụ danh sách kiểm tra","startFrame":0,"endFrame":180,
      "rect":{"x":0.1,"y":0.3,"width":0.8,"height":0.24,"rotation":0},
      "content":{"kind":"checklist","items":[
        {"id":"source","label":"Có nguồn số liệu","checked":true},
        {"id":"map","label":"Bản đồ đã đối chiếu","checked":true},
        {"id":"approval","label":"Chờ phê duyệt","checked":false}
      ]},
      "reveal":{"delayFrames":10,"durationFrames":45}
    }}
  ]}
]
```

```json expect=R34
{"/layers/0/content/items/2/checked":false,"/layers/0/reveal/delayFrames":10}
```

### R35 — Screen gradient scrim behind a headline

A screen rectangle with a black-to-transparent fill gradient keeps white title text readable over a bright map. The catalog preset supplies the gradient stops; it stays on screen while the camera moves.

```json recipe=R35 fixture=blank
[
  {"operations":[
    {"op":"applyMapLook","patch":{"stylePresetId":"satellite"}},
    {"op":"addEffectPreset","presetId":"shape-scrim","atFrame":0,"id":"35353535-3535-4535-8535-353535353535"},
    {"op":"addLayer","type":"text","id":"35353535-3535-4535-8535-000000000002","props":{
      "name":"Ví dụ tiêu đề","text":"Tiêu đề ví dụ","textPlacement":"screen","textReveal":"none",
      "rect":{"x":0.08,"y":0.08,"width":0.84,"height":0.1,"rotation":0},"fontSize":56,"fontWeight":800,"color":"#FFFFFF","endFrame":180
    }}
  ]}
]
```

```json expect=R35
{"/layers/0/type":"shape","/layers/0/geometry/kind":"rect","/layers/0/paints/fillColor/kind":"gradient","/layers/0/paints/fillColor/stops/1/opacity":0,"/layers/1/type":"text"}
```

### R36 — Hand-drawn circle around a number

The preset stores fixed sampled points (no per-frame jitter); `drawProgress` keys draw the stroke on. Place the rect over the number you want to circle. For a geographic extent, use the `arrow-handdrawn-circle` effect preset instead and label it as illustrative.

```json recipe=R36 fixture=blank
[
  {"operations":[
    {"op":"addLayer","type":"text","id":"36363636-3636-4636-8636-000000000001","props":{
      "name":"Ví dụ con số","text":"1.200","textPlacement":"screen","textReveal":"none",
      "rect":{"x":0.3,"y":0.42,"width":0.4,"height":0.1,"rotation":0},"fontSize":72,"fontWeight":800,"color":"#FFFFFF","align":"center","endFrame":180
    }},
    {"op":"addEffectPreset","presetId":"shape-handdrawn-circle","atFrame":0,"id":"36363636-3636-4636-8636-000000000002"},
    {"op":"updateLayer","layerId":"36363636-3636-4636-8636-000000000002","props":{"rect":{"x":0.24,"y":0.39,"width":0.52,"height":0.16,"rotation":-4}}},
    {"op":"setLayerAnimationKey","layerId":"36363636-3636-4636-8636-000000000002","frame":15,"values":{"drawProgress":0}},
    {"op":"setLayerAnimationKey","layerId":"36363636-3636-4636-8636-000000000002","frame":45,"values":{"drawProgress":1},"easing":"easeInOut"}
  ]}
]
```

```json expect=R36
{"/layers/1/type":"shape","/layers/1/geometry/kind":"path","/layers/1/geometry/closed":true,"/layers/1/numericAnimation/keys/1/values/drawProgress":1}
```

Check frames 15, 30 and 45: the loop starts empty, is half drawn, then closes around the number.

### R37 — Waffle, gauge and pictogram with explicit capacity

Quantitative kinds need their capacity in `settings`: waffle `total`, gauge `min`/`max`, pictogram `unitsPerIcon`. Missing capacity is CHART_SETTINGS_REQUIRED; capacity outside the shared rules (gauge max not above min, more than 400 cells, pictogram population over 1e12) or settings for another kind is CHART_SETTINGS_INVALID. Each chart aggregates the one numeric series.

```json recipe=R37 fixture=blank
[
  {"operations":[
    {"op":"addDataset","dataset":{"id":"37373737-3737-4737-8737-000000000001","name":"Ví dụ tỷ lệ hoàn thành",
      "columns":[{"id":"37373737-3737-4737-8737-000000000002","name":"Giá trị","type":"number"}],"rows":[[37.5]]}},
    {"op":"addChartLayer","datasetId":"37373737-3737-4737-8737-000000000001","kind":"waffle","settings":{"waffle":{"rows":10,"columns":10,"total":100}},"id":"37373737-3737-4737-8737-000000000003"},
    {"op":"addChartLayer","datasetId":"37373737-3737-4737-8737-000000000001","kind":"gauge","settings":{"gauge":{"min":0,"max":100}},"id":"37373737-3737-4737-8737-000000000004"},
    {"op":"addChartLayer","datasetId":"37373737-3737-4737-8737-000000000001","kind":"pictogram","settings":{"pictogram":{"rows":2,"columns":10,"unitsPerIcon":5}},"id":"37373737-3737-4737-8737-000000000005"}
  ]}
]
```

```json expect=R37
{"/layers/0/chartKind":"waffle","/layers/0/waffle":{"rows":10,"columns":10,"total":100},"/layers/1/gauge":{"min":0,"max":100},"/layers/2/pictogram":{"rows":2,"columns":10,"unitsPerIcon":5}}
```

The three charts overlap at the default rect; move them with `updateLayer` rect before showing them together. At the settled frame the waffle fills 37.5 cells, the gauge needle points to 37.5 % of its arc and the pictogram fills 7.5 icons. A value above capacity keeps its true label and an overflow mark.

### R38 — Bar threshold line

Add a dashed threshold through `updateLayer` on a bar, horizontal-bar or stacked-bar chart. `value` uses the chart's value units; the automatic axis includes it.

```json recipe=R38 fixture=blank
[
  {"operations":[
    {"op":"addDataset","dataset":{"id":"38383838-3838-4838-8838-000000000001","name":"Ví dụ sản lượng",
      "columns":[{"id":"38383838-3838-4838-8838-000000000002","name":"Năm","type":"category"},{"id":"38383838-3838-4838-8838-000000000003","name":"Sản lượng","type":"number"}],
      "rows":[["2023",80],["2024",95],["2025",130]]}},
    {"op":"addChartLayer","datasetId":"38383838-3838-4838-8838-000000000001","kind":"bar","id":"38383838-3838-4838-8838-000000000004"},
    {"op":"updateLayer","layerId":"38383838-3838-4838-8838-000000000004","props":{"thresholds":[{"id":"target","value":120,"label":"Mục tiêu ví dụ","color":"#EF4444","widthPx":3}]}}
  ]}
]
```

```json expect=R38
{"/layers/0/chartKind":"bar","/layers/0/thresholds":[{"id":"target","value":120,"label":"Mục tiêu ví dụ","color":"#EF4444","widthPx":3}]}
```

Key the line colour with `setLayerAnimationKey` channel `chart.threshold` plus the threshold id. Remove thresholds before switching to a line, pie or other family.

### R39 — Report image with a timed highlight

Run with a report image the user supplied. `applyPreset` `document-report` sets screen placement and an empty viewport; `updateLayer` then sets the whole `document` object. Highlight rects are normalized to the source image; intervals are source frames `[startFrame,endFrame)`. Animate `document.scroll` for a tall image (a short image has no scroll range).

```json recipe=R39 fixture=media
[
  {"operations":[
    {"op":"addMedia","assetId":"aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaa1","atFrame":0,"id":"39393939-3939-4939-8939-393939393939"},
    {"op":"applyPreset","layerIds":["39393939-3939-4939-8939-393939393939"],"presentationPresetId":"document-report"},
    {"op":"updateLayer","layerId":"39393939-3939-4939-8939-393939393939","props":{"document":{"scroll":0,"highlights":[
      {"id":"row-2","rect":{"x":0.05,"y":0.3,"width":0.9,"height":0.12},"mode":"fill","color":"#FDE047","opacity":0.45,"startFrame":30,"endFrame":120},
      {"id":"total","rect":{"x":0.05,"y":0.7,"width":0.9,"height":0.12},"mode":"outline","color":"#EF4444","opacity":1,"startFrame":90,"endFrame":180}
    ]}}},
    {"op":"setLayerAnimationKey","layerId":"39393939-3939-4939-8939-393939393939","frame":0,"values":{"document.scroll":0}},
    {"op":"setLayerAnimationKey","layerId":"39393939-3939-4939-8939-393939393939","frame":150,"values":{"document.scroll":1},"easing":"easeInOut"}
  ]}
]
```

```json expect=R39
{"/layers/0/type":"image","/layers/0/placement":"screen","/layers/0/assetId":"aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaa1","/layers/0/document/highlights/1/mode":"outline","/layers/0/numericAnimation/keys/1/values/document.scroll":1}
```

Check frames 29/30 and 119/120 for the fill interval and 89/90 for the outline. Image and highlights scroll and clip together. This does not read text from the image; place highlights over rows you can see.

### R40 — Impact stamp with a double frame

`textStyle.stamp` draws the frame and `textReveal: "stamp"` plays one whole-block impact: scale and rotation overshoot, contact, then settle over `durationFrames` after `delayFrames`. Keep `impact` moderate and the rect narrow enough that the overshoot stays inside the frame; the authored `rect.rotation` adds to the impact rotation.

```json recipe=R40 fixture=blank
[
  {"operations":[
    {"op":"addLayer","type":"text","id":"40404040-4040-4040-8040-404040404040","props":{
      "name":"Ví dụ con dấu","text":"MINH HỌA","textPlacement":"screen","textReveal":"stamp",
      "rect":{"x":0.2,"y":0.4,"width":0.6,"height":0.12,"rotation":-6},
      "fontFamily":"Inter","fontSize":72,"fontWeight":900,"color":"#EF4444","align":"center","endFrame":180,
      "textStyle":{"stamp":{"frame":"double","widthPx":3,"gapPx":6,"paddingPx":18,"radiusPx":6,"impact":0.5,"delayFrames":6,"durationFrames":24}}
    }}
  ]}
]
```

```json expect=R40
{"/layers/0/textReveal":"stamp","/layers/0/textStyle/stamp/frame":"double","/layers/0/textStyle/stamp/durationFrames":24,"/layers/0/rect/rotation":-6}
```

Check frame 6 (invisible start), about frame 19 (contact), frame 30 (settled) and the widest overshoot in between. Use "MINH HỌA" or a caution only when it reflects the user's context.

### R41 — Polaroid photo callout

Run with a photo the user supplied. The temporary image layer registers the asset (read the real `assetId` from it as in R14 if `/assets` already held the same bytes). `presentationPresetId: "polaroid"` needs a callout with `imageAssetId`; without one it fails with PRESENTATION_PRESET_INVALID. The card tilts around its centre while the connector's map anchor stays fixed.

```json recipe=R41 fixture=media
[
  {"operations":[
    {"op":"addMedia","assetId":"aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaa1","atFrame":0,"id":"41414141-4141-4141-8141-000000000001"}
  ]},
  {"operations":[
    {"op":"addLayer","type":"callout","atFrame":0,"position":[106.7009,10.7769],"id":"41414141-4141-4141-8141-000000000002","props":{"startFrame":0,"endFrame":180}},
    {"op":"updateLayer","layerId":"41414141-4141-4141-8141-000000000002","props":{
      "name":"Ví dụ ảnh hiện trường","text":"Ảnh ví dụ","subtitle":"Nguồn: người dùng cung cấp",
      "imageAssetId":"aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaa1","offset":[0.06,-0.2]
    }},
    {"op":"applyPreset","layerIds":["41414141-4141-4141-8141-000000000002"],"presentationPresetId":"polaroid"},
    {"op":"removeLayer","layerIds":["41414141-4141-4141-8141-000000000001"]}
  ]}
]
```

```json expect=R41
{"/layers/0/type":"callout","/layers/0/imageAssetId":"aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaa1","/layers/0/photoFrame":{"kind":"polaroid","rotationDeg":-5,"borderPx":16,"captionGapPx":12,"shadow":true}}
```

The polaroid card uses its own white frame: callout style, shape, decoration and accent colour do not apply while `photoFrame` is set. Tune `photoFrame.rotationDeg` (−30 to 30) with `updateLayer`, supplying the whole object.

### R42 — Clouds cut between two scenes

`cutTransition` on a camera key with `transition: "cut"` covers the whole picture, map and overlays, and swaps scenes only under full cloud cover. A `mapTransition` only changes the basemap and cannot hide overlays. `iris` works the same way.

```json recipe=R42 fixture=blank
[
  {"operations":[
    {"op":"setCameraKeyframe","frame":0,"center":[105.85,21.03],"zoom":11,"pitch":0,"bearing":0},
    {"op":"setCameraKeyframe","frame":120,"center":[106.7,10.78],"zoom":11,"pitch":0,"bearing":0},
    {"op":"add","path":"/camera/keyframes/1/transition","value":"cut"},
    {"op":"add","path":"/camera/keyframes/1/cutTransition","value":"clouds"},
    {"op":"add","path":"/camera/keyframes/1/cutTransitionFrames","value":24},
    {"op":"addLayer","type":"text","id":"42424242-4242-4242-8242-000000000001","props":{
      "name":"Ví dụ cảnh 1","text":"Hà Nội","textPlacement":"screen","textReveal":"none",
      "rect":{"x":0.1,"y":0.1,"width":0.8,"height":0.08,"rotation":0},"fontSize":56,"fontWeight":800,"color":"#FFFFFF","align":"center","endFrame":120
    }},
    {"op":"addLayer","type":"text","atFrame":120,"id":"42424242-4242-4242-8242-000000000002","props":{
      "name":"Ví dụ cảnh 2","text":"TP. Hồ Chí Minh","textPlacement":"screen","textReveal":"none","startFrame":120,
      "rect":{"x":0.1,"y":0.1,"width":0.8,"height":0.08,"rotation":0},"fontSize":56,"fontWeight":800,"color":"#FFFFFF","align":"center","endFrame":240
    }}
  ]}
]
```

```json expect=R42
{"/camera/keyframes/1/frame":120,"/camera/keyframes/1/transition":"cut","/camera/keyframes/1/cutTransition":"clouds","/camera/keyframes/1/cutTransitionFrames":24}
```

Check the first and last transition frames against each scene and the fully covered midpoint: no map or title shows through a gap.

### R43 — Caption preset on a narration

`captionPresetId` changes caption appearance and mode only (karaoke, active word or two-line reveal). Script, voice, generated audio, segment timing and the clip stay unchanged. Text-style presets such as `caption` are a different catalog for text layers.

```json recipe=R43 fixture=blank
[
  {"operations":[
    {"op":"addNarration","script":"Đây là lời đọc ví dụ. Câu thứ hai giữ nhịp đọc.","atFrame":0,"id":"43434343-4343-4343-8343-434343434343"},
    {"op":"applyPreset","layerIds":["43434343-4343-4343-8343-434343434343"],"captionPresetId":"karaoke-box"}
  ]}
]
```

```json expect=R43
{"/layers/0/type":"narration","/layers/0/captions/mode":"karaoke","/layers/0/captions/background":"box","/layers/0/captions/maxLines":2}
```

The user generates the audio in the editor's narration panel, then checks Vietnamese wrapping and word timing there.

## Extruded regions (E2)

These recipes need editor 0.1.4 or newer (`catalog_list` kind `extrusion-preset` gives `minimumEditorVersion`). A polygon `extrusion` raises the region into a solid or glass body with an optional rim on its roof; `massing` adds decorative blocks inside it. Heights are presentation values, not survey data: never present them as real elevations, building heights or volumes. Illustrative massing is generated from a seed, not from real buildings; label it "Minh họa" in the video. The square geometries below are test shapes in open sea: replace them with geometry the user supplied or `addRegion`, and keep them labelled as illustrative until then.

### R44 — Các đảo nhân tạo nổi khối, mép vàng

Five regions take the `solid-island` preset (solid body, warm yellow rim), then each height is keyed from 0 to 200 m, 12 frames after the previous one, so the islands rise one after another. Before a layer's first key the height interpolates from the static `extrusion.heightMeters` (here the preset's 200 m), so an island whose growth starts later would sink from 200 m and then rise: every island therefore also gets a `{"extrusion.heightMeters": 0}` key at frame 0 (its clip start) and holds 0 until its own growth begins.

```json recipe=R44 fixture=blank
[
  {"operations":[
    {"op":"setCameraKeyframe","frame":0,"center":[3.24,0.13],"zoom":9.5,"pitch":55,"bearing":20},
    {"op":"addLayer","type":"polygon","id":"44444444-4444-4444-8444-000000000001","props":{"name":"Đảo minh họa 1","fillColor":"#0EA5E9","geometry":{"type":"Polygon","coordinates":[[[3.0,0.1],[3.06,0.1],[3.06,0.16],[3.0,0.16],[3.0,0.1]]]}}},
    {"op":"addLayer","type":"polygon","id":"44444444-4444-4444-8444-000000000002","props":{"name":"Đảo minh họa 2","fillColor":"#0EA5E9","geometry":{"type":"Polygon","coordinates":[[[3.1,0.1],[3.16,0.1],[3.16,0.16],[3.1,0.16],[3.1,0.1]]]}}},
    {"op":"addLayer","type":"polygon","id":"44444444-4444-4444-8444-000000000003","props":{"name":"Đảo minh họa 3","fillColor":"#0EA5E9","geometry":{"type":"Polygon","coordinates":[[[3.2,0.1],[3.26,0.1],[3.26,0.16],[3.2,0.16],[3.2,0.1]]]}}},
    {"op":"addLayer","type":"polygon","id":"44444444-4444-4444-8444-000000000004","props":{"name":"Đảo minh họa 4","fillColor":"#0EA5E9","geometry":{"type":"Polygon","coordinates":[[[3.3,0.1],[3.36,0.1],[3.36,0.16],[3.3,0.16],[3.3,0.1]]]}}},
    {"op":"addLayer","type":"polygon","id":"44444444-4444-4444-8444-000000000005","props":{"name":"Đảo minh họa 5","fillColor":"#0EA5E9","geometry":{"type":"Polygon","coordinates":[[[3.4,0.1],[3.46,0.1],[3.46,0.16],[3.4,0.16],[3.4,0.1]]]}}},
    {"op":"applyPreset","layerIds":["44444444-4444-4444-8444-000000000001","44444444-4444-4444-8444-000000000002","44444444-4444-4444-8444-000000000003","44444444-4444-4444-8444-000000000004","44444444-4444-4444-8444-000000000005"],"extrusionPresetId":"solid-island"},
    {"op":"setLayerAnimationKey","layerId":"44444444-4444-4444-8444-000000000001","frame":0,"values":{"extrusion.heightMeters":0}},
    {"op":"setLayerAnimationKey","layerId":"44444444-4444-4444-8444-000000000001","frame":30,"values":{"extrusion.heightMeters":200},"easing":"easeOut"},
    {"op":"setLayerAnimationKey","layerId":"44444444-4444-4444-8444-000000000002","frame":0,"values":{"extrusion.heightMeters":0}},
    {"op":"setLayerAnimationKey","layerId":"44444444-4444-4444-8444-000000000002","frame":12,"values":{"extrusion.heightMeters":0}},
    {"op":"setLayerAnimationKey","layerId":"44444444-4444-4444-8444-000000000002","frame":42,"values":{"extrusion.heightMeters":200},"easing":"easeOut"},
    {"op":"setLayerAnimationKey","layerId":"44444444-4444-4444-8444-000000000003","frame":0,"values":{"extrusion.heightMeters":0}},
    {"op":"setLayerAnimationKey","layerId":"44444444-4444-4444-8444-000000000003","frame":24,"values":{"extrusion.heightMeters":0}},
    {"op":"setLayerAnimationKey","layerId":"44444444-4444-4444-8444-000000000003","frame":54,"values":{"extrusion.heightMeters":200},"easing":"easeOut"},
    {"op":"setLayerAnimationKey","layerId":"44444444-4444-4444-8444-000000000004","frame":0,"values":{"extrusion.heightMeters":0}},
    {"op":"setLayerAnimationKey","layerId":"44444444-4444-4444-8444-000000000004","frame":36,"values":{"extrusion.heightMeters":0}},
    {"op":"setLayerAnimationKey","layerId":"44444444-4444-4444-8444-000000000004","frame":66,"values":{"extrusion.heightMeters":200},"easing":"easeOut"},
    {"op":"setLayerAnimationKey","layerId":"44444444-4444-4444-8444-000000000005","frame":0,"values":{"extrusion.heightMeters":0}},
    {"op":"setLayerAnimationKey","layerId":"44444444-4444-4444-8444-000000000005","frame":48,"values":{"extrusion.heightMeters":0}},
    {"op":"setLayerAnimationKey","layerId":"44444444-4444-4444-8444-000000000005","frame":78,"values":{"extrusion.heightMeters":200},"easing":"easeOut"}
  ]}
]
```

```json expect=R44
{"/layers/0/extrusion/style":"solid","/layers/0/extrusion/rim/color":"#FACC15","/layers/0/numericAnimation/keys/0/frame":0,"/layers/0/numericAnimation/keys/0/values/extrusion.heightMeters":0,"/layers/1/numericAnimation/keys/0/frame":0,"/layers/1/numericAnimation/keys/0/values/extrusion.heightMeters":0,"/layers/1/numericAnimation/keys/1/frame":12,"/layers/4/extrusion/rim/widthPx":3,"/layers/4/numericAnimation/keys/0/frame":0,"/layers/4/numericAnimation/keys/0/values/extrusion.heightMeters":0,"/layers/4/numericAnimation/keys/1/frame":48,"/layers/4/numericAnimation/keys/1/values/extrusion.heightMeters":0,"/layers/4/numericAnimation/keys/2/frame":78,"/layers/4/numericAnimation/keys/2/values/extrusion.heightMeters":200}
```

Check frames 0, 6, 30, 54 and 78: every island is flat at 0 and 6 (none sinks), island 1 is fully raised at 30 while island 5 is still flat, and every rim sits on its roof. Key `extrusion.rim.color` or `extrusion.color` with `colorValues` to change the colour over time.

### R45 — Glass block with illustrative massing

The `glass-block` preset gives a translucent cyan body with bright edges; `massing` in `updateLayer` adds seeded decorative blocks inside the region that show through the glass. Fields left out of `massing` take their defaults. The caption says the blocks are illustrative.

```json recipe=R45 fixture=blank
[
  {"operations":[
    {"op":"setCameraKeyframe","frame":0,"center":[3.03,0.13],"zoom":12,"pitch":60,"bearing":30},
    {"op":"addLayer","type":"polygon","id":"45454545-4545-4545-8545-000000000001","props":{"name":"Khối kính minh họa","fillColor":"#22D3EE","geometry":{"type":"Polygon","coordinates":[[[3.0,0.1],[3.06,0.1],[3.06,0.16],[3.0,0.16],[3.0,0.1]]]}}},
    {"op":"applyPreset","layerIds":["45454545-4545-4545-8545-000000000001"],"extrusionPresetId":"glass-block"},
    {"op":"updateLayer","layerId":"45454545-4545-4545-8545-000000000001","props":{"massing":{"enabled":true,"mode":"illustrative","seed":7,"density":0.4,"minHeightMeters":15,"maxHeightMeters":80}}},
    {"op":"addLayer","type":"text","id":"45454545-4545-4545-8545-000000000002","props":{
      "name":"Nhãn minh họa","text":"Khối nhà minh họa","textPlacement":"screen","textReveal":"none",
      "rect":{"x":0.08,"y":0.08,"width":0.84,"height":0.1,"rotation":0},"fontSize":56,"fontWeight":800,"color":"#FFFFFF","endFrame":180
    }}
  ]}
]
```

```json expect=R45
{"/layers/0/extrusion/style":"glass","/layers/0/extrusion/opacity":0.35,"/layers/0/extrusion/rim/verticalEdges":true,"/layers/0/massing/mode":"illustrative","/layers/0/massing/seed":7,"/layers/1/type":"text"}
```

The same seed always gives the same blocks, inside the region and outside its holes, at most 400. For blocks the user supplied, use `mode: "footprints"` with `footprints` `[{id, ring, heightMeters, baseMeters?}]` (at most 200, rings closed with at most 64 points; the schema does not check that they lie inside the region and blocks outside it still render, so draw them inside it yourself; only a template that replaces the region's geometry drops footprints outside the new one); still label them as the user's data, not survey results.

### R46 — Growing district

The `growing-district` preset keys the height from 0 at the clip start to its final height; its first key sits on the clip start, so the district holds 0 from its first visible frame instead of sinking from the static height. `overrides` change the extrusion fields and `durationFrames` (the growth length, clamped to the clip); here the district grows to 240 m over 60 frames.

```json recipe=R46 fixture=blank
[
  {"operations":[
    {"op":"setCameraKeyframe","frame":0,"center":[3.03,0.13],"zoom":11,"pitch":55,"bearing":0},
    {"op":"addLayer","type":"polygon","id":"46464646-4646-4646-8646-000000000001","props":{"name":"Khu vực minh họa","fillColor":"#F59E0B","geometry":{"type":"Polygon","coordinates":[[[3.0,0.1],[3.06,0.1],[3.06,0.16],[3.0,0.16],[3.0,0.1]]]}}},
    {"op":"applyPreset","layerIds":["46464646-4646-4646-8646-000000000001"],"extrusionPresetId":"growing-district","overrides":{"heightMeters":240,"durationFrames":60}}
  ]}
]
```

```json expect=R46
{"/layers/0/extrusion/heightMeters":240,"/layers/0/numericAnimation/keys/0/frame":0,"/layers/0/numericAnimation/keys/0/values/extrusion.heightMeters":0,"/layers/0/numericAnimation/keys/1/frame":60,"/layers/0/numericAnimation/keys/1/values/extrusion.heightMeters":240}
```

Applying the preset again replaces its earlier height keys instead of stacking on them. Check frames 0, 30 and 60 and a reverse seek.

### R47 — Light up a group of regions one after another

`applyGroupHighlight` compiles a sequential highlight into ordinary keys: every region dims to `dimOpacity` after `startFrame`, then each one in turn rises to `highlight` (here taller and with a white rim), holds `holdFrames` and dims again; after the last one all return to their earlier values (`restore` defaults to true). Here `extrusion` is given in `addLayer` props: left-out fields take their defaults and `rim: {}` gives the default yellow rim.

```json recipe=R47 fixture=blank
[
  {"operations":[
    {"op":"setCameraKeyframe","frame":0,"center":[3.13,0.13],"zoom":10,"pitch":50,"bearing":15},
    {"op":"addLayer","type":"polygon","id":"47474747-4747-4747-8747-000000000001","props":{"name":"Vùng minh họa A","fillColor":"#6366F1","extrusion":{"enabled":true,"heightMeters":120,"rim":{}},"geometry":{"type":"Polygon","coordinates":[[[3.0,0.1],[3.06,0.1],[3.06,0.16],[3.0,0.16],[3.0,0.1]]]}}},
    {"op":"addLayer","type":"polygon","id":"47474747-4747-4747-8747-000000000002","props":{"name":"Vùng minh họa B","fillColor":"#6366F1","extrusion":{"enabled":true,"heightMeters":120,"rim":{}},"geometry":{"type":"Polygon","coordinates":[[[3.1,0.1],[3.16,0.1],[3.16,0.16],[3.1,0.16],[3.1,0.1]]]}}},
    {"op":"addLayer","type":"polygon","id":"47474747-4747-4747-8747-000000000003","props":{"name":"Vùng minh họa C","fillColor":"#6366F1","extrusion":{"enabled":true,"heightMeters":120,"rim":{}},"geometry":{"type":"Polygon","coordinates":[[[3.2,0.1],[3.26,0.1],[3.26,0.16],[3.2,0.16],[3.2,0.1]]]}}},
    {"op":"applyGroupHighlight","layerIds":["47474747-4747-4747-8747-000000000001","47474747-4747-4747-8747-000000000002","47474747-4747-4747-8747-000000000003"],
      "startFrame":30,"stepFrames":30,"holdFrames":15,"rampFrames":8,"dimOpacity":0.35,"highlight":{"heightMeters":300,"rimColor":"#FFFFFF"}}
  ]}
]
```

```json expect=R47
{"/layers/0/extrusion/rim/color":"#FACC15","/layers/0/numericAnimation/keys/0/frame":30,"/layers/0/numericAnimation/keys/1/values/opacity":0.35,"/layers/0/numericAnimation/keys/2/frame":46,"/layers/0/numericAnimation/keys/2/values/extrusion.heightMeters":300,"/layers/2/numericAnimation/keys/3/frame":106,"/layers/2/numericAnimation/keys/6/frame":137}
```

For regions grouped with `groupLayers`, pass `groupId` (from its `createdIds`) instead of `layerIds`; members are lit in document order unless `order` lists them. Every member must be an unlocked polygon. The keys are normal keyframes: edit them with `setLayerAnimationKey`, and run the same operation again to replace them. Check frames 30, 46, 76, 106 and 137.

## Graphics on footage (E4)

These recipes need editor 0.1.5 or newer (`catalog_list` kind `tracking-mode`). They run on a project where the user has already made a planar track in the editor ("Bám vào mặt phẳng"); you cannot make one. Read it first with `document_get` sections `["tracks"]` and replace the example ids: `trackId` `eeeeeeee-eeee-4eee-8eee-eeeeeeeeeee1` is the track's `id`, and `eeeeeeee-eeee-4eee-8eee-eeeeeeeeeee2` the screen video clip that plays its `videoAssetId`. The example track follows a 1920×1080 source whose `referenceQuad` is `[[480,270],[1440,270],[1728,972],[192,972]]`, which is `[[0.25,0.25],[0.75,0.25],[0.9,0.9],[0.1,0.9]]` in `[u, v]` (pixels divided by `sourceSize`); its clip and tracked range cover frames 0–300, and it has 20 lost frames and a geo calibration. The footage is a local file: previews show a slate in its place with the graphics on top (see [tracking.md](tracking.md)).

### R48 — Glowing outline of the tracked parcel

The polygon ring is the reference quad in `[u, v]`, closed by repeating its first point; `bindLayerToTrack` with only `layerId` and `trackId` picks the plane mode, the reference frame, the screen clip of the track's video and hides the outline outside the tracked range. The outline is drawn only on tracked frames, so it disappears on the lost span: ask the user to fix the span marked "Cần chỉnh lại" in the editor.

```json recipe=R48 fixture=tracked
[
  {"operations":[
    {"op":"addLayer","type":"polygon","id":"48484848-4848-4848-8848-000000000001","props":{"name":"Viền lô đất","startFrame":0,"endFrame":300,"geometry":{"type":"Polygon","coordinates":[[[0.25,0.25],[0.75,0.25],[0.9,0.9],[0.1,0.9],[0.25,0.25]]]},"fillColor":"#22D3EE","fillOpacity":0.12,"strokeColor":"#22D3EE","strokeWidth":6,"neon":{"strokeColor":true},"glow":{"radius":24,"spread":4,"intensity":1.2,"coreIntensity":0.8,"bloom":true}}},
    {"op":"bindLayerToTrack","layerId":"48484848-4848-4848-8848-000000000001","trackId":"eeeeeeee-eeee-4eee-8eee-eeeeeeeeeee1"}
  ]}
]
```

```json expect=R48
{"/layers/1/type":"polygon","/layers/1/geometry/coordinates/0/2":[0.9,0.9],"/layers/1/trackBinding":{"trackId":"eeeeeeee-eeee-4eee-8eee-eeeeeeeeeee1","videoLayerId":"eeeeeeee-eeee-4eee-8eee-eeeeeeeeeee2","mode":"plane","frame":"reference","outsideRange":"hide"}}
```

Check in the editor (not the slate preview) that the outline sits on the parcel edges at the first, middle and last tracked frames, and that it is hidden, not drifting, on the lost span.

### R49 — Logo laid on the tracked surface

Upload or import the logo first. A ground image (`placement: "map"`) takes four `geoCorners` in the order top-left, top-right, bottom-right, bottom-left; here they are `[u, v]` points inside the reference quad, and `mapFit: "contain"` keeps the logo's proportions.

```json recipe=R49 fixture=tracked
[
  {"operations":[
    {"op":"addMedia","assetId":"aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaa1","atFrame":0,"id":"49494949-4949-4949-8949-000000000001"},
    {"op":"updateLayer","layerId":"49494949-4949-4949-8949-000000000001","props":{"name":"Logo trên lô đất","endFrame":300,"placement":"map","mapFit":"contain","geoCorners":[[0.4,0.45],[0.6,0.45],[0.64,0.65],[0.36,0.65]],"opacity":0.95}},
    {"op":"bindLayerToTrack","layerId":"49494949-4949-4949-8949-000000000001","trackId":"eeeeeeee-eeee-4eee-8eee-eeeeeeeeeee1"}
  ]}
]
```

```json expect=R49
{"/layers/1/type":"image","/layers/1/placement":"map","/layers/1/geoCorners":[[0.4,0.45],[0.6,0.45],[0.64,0.65],[0.36,0.65]],"/layers/1/trackBinding/mode":"plane","/layers/1/trackBinding/frame":"reference"}
```

The logo foreshortens with the camera like paint on the ground. Keep it well inside the quad so small tracking errors never push it off the surface.

### R50 — Upright label anchored to the parcel

A callout bound in `screen-label` mode (the default for callouts) projects only its `position` and stays upright and readable. `outsideRange: "hold"` keeps it at the last tracked pose after the range instead of hiding it. Write the label text from the user's facts; the example is a placeholder.

```json recipe=R50 fixture=tracked
[
  {"operations":[
    {"op":"addLayer","type":"callout","id":"50505050-5050-4050-8050-000000000001","props":{"name":"Nhãn lô đất","text":"Khu đất dự án","startFrame":15,"endFrame":300,"position":[0.5,0.3],"offset":[0,-0.12],"fontSize":40,"color":"#FFFFFF","backgroundColor":"#0F172A"}},
    {"op":"bindLayerToTrack","layerId":"50505050-5050-4050-8050-000000000001","trackId":"eeeeeeee-eeee-4eee-8eee-eeeeeeeeeee1","outsideRange":"hold"}
  ]}
]
```

```json expect=R50
{"/layers/1/type":"callout","/layers/1/position":[0.5,0.3],"/layers/1/trackBinding/mode":"screen-label","/layers/1/trackBinding/outsideRange":"hold"}
```

For a title without a card, bind a text layer with `map-flat` or `map-upright` placement whose `mapText.position` is the `[u, v]` anchor; keep `thicknessMeters` and `altitudeMeters` at 0 (they are ignored on footage).

### R51 — Real coordinates through the geo calibration

Only when the track header has `geoCalibration`: `frame: "geo"` keeps real `[lng, lat]` and projects them through the calibration, so a boundary the user supplied lands on the footage. Without a calibration the operation fails with TRACK_GEO_UNCALIBRATED; use `[u, v]` instead. The square below is a test shape inside the example calibration, not a real parcel.

```json recipe=R51 fixture=tracked
[
  {"operations":[
    {"op":"addLayer","type":"polygon","id":"51515151-5151-4151-8151-000000000001","props":{"name":"Ranh giới minh họa","startFrame":0,"endFrame":300,"geometry":{"type":"Polygon","coordinates":[[[106.7005,10.7795],[106.7035,10.7795],[106.7035,10.7765],[106.7005,10.7765],[106.7005,10.7795]]]},"fillColor":"#F59E0B","fillOpacity":0.2,"strokeColor":"#F59E0B","strokeWidth":4}},
    {"op":"bindLayerToTrack","layerId":"51515151-5151-4151-8151-000000000001","trackId":"eeeeeeee-eeee-4eee-8eee-eeeeeeeeeee1","frame":"geo"}
  ]}
]
```

```json expect=R51
{"/layers/1/trackBinding/frame":"geo","/layers/1/trackBinding/mode":"plane","/layers/1/geometry/coordinates/0/0":[106.7005,10.7795]}
```

Label a boundary from the user or a cited source as such; mark this test square "Minh họa".

### R52 — Stop following the footage

`unbindLayerFromTrack` removes the binding and keeps the coordinates, which are still `[u, v]` (near 0°, 0° on a map). Remove or redraw the layer afterwards; here the second patch removes it.

```json recipe=R52 fixture=tracked
[
  {"operations":[
    {"op":"addLayer","type":"callout","id":"52525252-5252-4252-8252-000000000001","props":{"name":"Nhãn tạm","text":"Nhãn tạm","startFrame":0,"endFrame":300,"position":[0.5,0.5],"offset":[0,-0.1],"fontSize":36,"color":"#FFFFFF","backgroundColor":"#0F172A"}},
    {"op":"bindLayerToTrack","layerId":"52525252-5252-4252-8252-000000000001","trackId":"eeeeeeee-eeee-4eee-8eee-eeeeeeeeeee1"}
  ]},
  {"operations":[
    {"op":"unbindLayerFromTrack","layerId":"52525252-5252-4252-8252-000000000001"},
    {"op":"removeLayer","layerIds":["52525252-5252-4252-8252-000000000001"]}
  ]}
]
```

```json expect=R52
{"/layers/0/type":"video","/layers/0/id":"eeeeeeee-eeee-4eee-8eee-eeeeeeeeeee2","/tracks/0/id":"eeeeeeee-eeee-4eee-8eee-eeeeeeeeeee1"}
```

Removing a bound layer needs no unbind first. Never remove or replace the last clip of the tracked video: that deletes the track and its samples, which you cannot recreate (only the user can, in the editor), and changing that clip away from screen placement is refused while layers are bound to it.

## Explainer templates (E7)

These recipes need editor 0.1.6 or newer (`catalog_list` kind `builtin-template` gives `minimumEditorVersion`). R53–R56 each make a whole 30 s 9:16 explainer from a built-in project template (`scope: "project"`) with one `projects_create` call; R57 adds the scene templates to an existing project with `insertTemplate`. Read the template's `inputs` from `catalog_list` first; the ids below are those inputs.

The figures, dates, names and sources are the sample values of the plan's fixture prompts, standing in for what the user tells you; they are not facts. Fill every `required` input only from the user's request or a source they cite. When a required figure or source is missing, ask the user before creating the project. When a required date is missing from the source the user gave (a milestone the source does not date), fill it with `"Chưa công bố"` rather than guessing a year. Milestone states stay `planned` unless the user says a step is done. Locations are the `position` `[lng, lat]` of a `places_search` result; an area is a `regionId` from `regions_search`. A figure keeps the decimals it is given (`length: 11.5` settles on 11.5); a `…Decimals` input is a minimum: it can add places (`2` shows 11.50), never drop given ones.

After the call, give the user the `editorUrl`. Touches are optional: `document_get`, then small `document_patch` edits (palette, an extra pin, a narration with R43); keep the caveat and CTA cards and never change a figure to one the user did not give.

### R53 — Route explainer: a metro line

Prompt: "Làm video 30 s về tuyến metro số 2 TP.HCM Bến Thành – Tham Lương: dài 11 km, 10 ga, tổng vốn 47.900 tỷ đồng, dự kiến khai thác 2030, nguồn: MAUR." The prompt dates neither the approval nor the start of works, so `m1Date` and `m2Date` are "Chưa công bố"; `start` and `end` are the `places_search` positions of the two termini.

```json recipe=R53 fixture=create
[
  {"projects_create":{"title":"Metro số 2 TP.HCM","templateId":"7e3a0000-0000-4000-8000-0000000000a6","values":{
    "start":[106.6983,10.7725],"end":[106.6401,10.8243],
    "lineName":"Tuyến metro số 2 TP.HCM","startName":"Bến Thành","endName":"Tham Lương",
    "length":11,"stations":10,"investment":47900,
    "m1Date":"Chưa công bố","m2Date":"Chưa công bố","openingYear":"2030",
    "source":"MAUR"
  }}}
]
```

```json expect=R53
{"/composition/aspectRatio":"9:16","/composition/durationFrames":900,"/layers/8/text":"Tuyến metro số 2 TP.HCM","/layers/10/counter/to":11,"/layers/16/counter/to":10,"/layers/18/counter/to":47900,"/layers/20/content/items/0/date":"Chưa công bố","/layers/20/content/items/2/date":"2030","/layers/24/text":"Thông tin có thể thay đổi; kiểm tra nguồn chính thức.","/layers/26/text":"MAUR"}
```

The line between the termini is straight and captioned as schematic; stations are not drawn along it. Check the settled count-ups (frames 80, 380 and 470: length, stations, investment; each counts for 35 frames from its beat start) against the prompt, and the caveat card from frame 615.

### R54 — Airport and its connection

Prompt: "Video 30 s về sân bay Long Thành và kết nối: cách TP.HCM 40 km, công suất giai đoạn 1 25 triệu khách/năm, cao tốc TP.HCM – Long Thành – Dầu Giây, dự kiến 2026, nguồn: ACV." The phase is part of the figure, so `capacityLabel` says it; `distanceLabel` names what the distance is measured from.

```json recipe=R54 fixture=create
[
  {"projects_create":{"title":"Sân bay Long Thành","templateId":"7e3a0000-0000-4000-8000-0000000000a7","values":{
    "airport":[107.0213,10.7915],"city":[106.7009,10.7769],
    "airportName":"Sân bay Long Thành","cityName":"TP.HCM","connectionName":"Cao tốc TP.HCM – Long Thành – Dầu Giây",
    "distance":40,"distanceLabel":"Cách TP.HCM","capacity":25,"capacityLabel":"Công suất giai đoạn 1","openingYear":"2026",
    "source":"ACV"
  }}}
]
```

```json expect=R54
{"/composition/aspectRatio":"9:16","/layers/8/text":"Sân bay Long Thành","/layers/9/text":"Cách TP.HCM","/layers/10/counter/to":40,"/layers/14/text":"Công suất giai đoạn 1","/layers/15/counter/to":25,"/layers/17/text":"Cao tốc TP.HCM – Long Thành – Dầu Giây","/layers/18/text":"Dự kiến","/layers/19/text":"2026","/layers/25/text":"ACV"}
```

"Dự kiến" (`yearLabel`) keeps the year a projection; change it only to the wording the source uses.

### R55 — Ward planning from a region

Prompt: "Video 30 s quy hoạch phường Thủ Thiêm: diện tích 657 ha, 3 khu chức năng (trung tâm tài chính, dân cư, công viên), nguồn: Quyết định quy hoạch 1/2000." `area` is the `regionId` of the ward from `regions_search` (`q` "Thủ Thiêm"). Thủ Thiêm was merged away in July 2025, so `vn-current` has no such ward and `vn-legacy` does (level 3, a pre-2025 ward); use the id the search returns. The server loads its boundary like `addRegion` and the template's illustrative outline becomes that boundary; zones are one per line. Because the outline is the old ward, the second body rewrites the boundary caption to say so. A project made from a built-in template keeps the template's layer ids, so the caption is the layer named "Chú thích ranh giới" with id `7e3a00a8-0000-4000-8000-000000000008`; find it by that name in `document_get` if the id is not there.

```json recipe=R55 fixture=create
[
  {"projects_create":{"title":"Quy hoạch Thủ Thiêm","templateId":"7e3a0000-0000-4000-8000-0000000000a8","values":{
    "area":{"regionId":"vn-legacy:3:Nzg4MDk"},
    "areaName":"Phường Thủ Thiêm","zones":"Trung tâm tài chính\nDân cư\nCông viên","areaSize":657,
    "source":"Quyết định quy hoạch 1/2000"
  }}},
  {"operations":[
    {"op":"updateLayer","layerId":"7e3a00a8-0000-4000-8000-000000000008","props":{"text":"Ranh giới phường cũ (trước 7/2025), có thể khác ranh quy hoạch"}}
  ]}
]
```

```json expect=R55
{"/composition/aspectRatio":"9:16","/layers/2/boundarySource/regionId":"vn-legacy:3:Nzg4MDk","/layers/7/text":"Ranh giới phường cũ (trước 7/2025), có thể khác ranh quy hoạch","/layers/4/text":"Phường Thủ Thiêm","/layers/9/counter/to":657,"/layers/11/text":"Trung tâm tài chính\nDân cư\nCông viên","/layers/13/text":"Quyết định quy hoạch 1/2000"}
```

The caption says the outline is the administrative boundary, which may differ from the plan's; keep that, and name the old boundary whenever the ward comes from `vn-legacy`. An id without a boundary is `REGION_NOT_FOUND`: search again rather than drawing an outline by hand.

### R56 — Two projects compared

Prompt: "So sánh hai dự án: Vinhomes Grand Park (271 ha, 2019) và The Global City (117 ha, 2023), nguồn: chủ đầu tư." Both areas share `areaUnit`; `areaLabel` and `yearLabel` stay generic because the prompt does not say what the years mark.

```json recipe=R56 fixture=create
[
  {"projects_create":{"title":"Vinhomes Grand Park và The Global City","templateId":"7e3a0000-0000-4000-8000-0000000000a9","values":{
    "a":[106.8417,10.8422],"b":[106.7712,10.8035],
    "nameA":"Vinhomes Grand Park","nameB":"The Global City",
    "areaA":271,"areaB":117,"yearA":"2019","yearB":"2023",
    "source":"Chủ đầu tư"
  }}}
]
```

```json expect=R56
{"/composition/aspectRatio":"9:16","/layers/5/text":"Vinhomes Grand Park","/layers/7/text":"The Global City","/layers/15/counter/to":271,"/layers/17/text":"2019","/layers/21/counter/to":117,"/layers/23/text":"2023","/layers/29/text":"Chủ đầu tư"}
```

Points are reference positions of the two projects, captioned as such; compare the two cards at one settled frame (around 450).

### R57 — Scene templates in an existing video

The three scene templates (`scope: "layers"`, every frame ratio, 150 frames each) go into a video you are composing by hand: a timeline in the Data beat, the caveat card in the Caveat beat and the CTA end card in the CTA beat of a 30 s video. Each is one group starting at `atFrame` and brings no camera keys. The timeline has four milestones; a date the source does not give is "Chưa công bố", and states stay `planned` unless the user says otherwise. `handle` is the user's own channel name: ask for it.

```json recipe=R57 fixture=blank
[
  {"operations":[
    {"op":"insertTemplate","templateId":"7e3a0000-0000-4000-8000-0000000000ac","atFrame":300,"values":{
      "title":"Tiến độ tuyến metro số 2",
      "m1Label":"Phê duyệt","m1Date":"Chưa công bố",
      "m2Label":"Khởi công","m2Date":"Chưa công bố",
      "m3Label":"Hoàn thành","m3Date":"Chưa công bố",
      "m4Label":"Dự kiến khai thác","m4Date":"2030",
      "source":"MAUR"
    }},
    {"op":"insertTemplate","templateId":"7e3a0000-0000-4000-8000-0000000000aa","atFrame":600,"values":{"source":"MAUR"}},
    {"op":"insertTemplate","templateId":"7e3a0000-0000-4000-8000-0000000000ab","atFrame":750,"values":{"handle":"@kenhcuaban"}}
  ]}
]
```

```json expect=R57
{"/composition/durationFrames":900,"/layers/1/startFrame":300,"/layers/2/content/items/3/date":"2030","/layers/2/content/items/0/state":"planned","/layers/7/startFrame":600,"/layers/7/text":"Thông tin có thể thay đổi; kiểm tra nguồn chính thức.","/layers/9/text":"MAUR","/layers/12/text":"@kenhcuaban","/groups/2/name":"Thẻ kêu gọi cuối video"}
```

Check that each card sits inside the safe area and holds long enough to read (social-explainer Sections 1 and 7). In a video longer than 30 s, move `atFrame` to the beat starts.

## Graphics in the 3D scene of footage (E5)

These recipes need editor 0.1.7 or newer (`catalog_list` kind `tracking-mode`, entries with `trackKind: "camera"`). They run on a project where the user has solved a shot with `pamcut-camera` on their own computer, imported the `.pmcam` in "Bám camera 3D" and registered it with at least three control points; you cannot do any of that, and the footage is never uploaded. Read the track first with `document_get` sections `["tracks"]` and replace the example ids: `trackId` `eeeeeeee-eeee-4eee-8eee-eeeeeeeeeee3` is the header's `id` (`kind: "camera"`), and `eeeeeeee-eeee-4eee-8eee-eeeeeeeeeee2` the screen video clip that plays its `videoAssetId`. The example track has a `registration` with `origin` `{lng: 106.702, lat: 10.778, altM: 0}`, 280 solved and 20 lost frames, and its clip and solved range cover frames 0–300. Every coordinate below is a test position near that origin, not a real site: use the places and sizes the user gives. Bindings default to `mode: "world"` and, because the track is registered, `frame: "geo"`.

### R58 — Parcel outline in the 3D scene

A polygon at real `[lng, lat]` lies on the registered ground; through the solved camera it keeps its place and perspective as the drone orbits, including parallax against nearer objects.

```json recipe=R58 fixture=camera
[
  {"operations":[
    {"op":"addLayer","type":"polygon","id":"58585858-5858-4858-8858-000000000001","props":{"name":"Ranh lô đất (minh họa)","startFrame":0,"endFrame":300,"geometry":{"type":"Polygon","coordinates":[[[106.7015,10.7775],[106.7025,10.7775],[106.7025,10.7785],[106.7015,10.7785],[106.7015,10.7775]]]},"fillColor":"#22D3EE","fillOpacity":0.15,"strokeColor":"#22D3EE","strokeWidth":6,"neon":{"strokeColor":true},"glow":{"radius":24,"spread":4,"intensity":1.2,"coreIntensity":0.8,"bloom":true}}},
    {"op":"bindLayerToTrack","layerId":"58585858-5858-4858-8858-000000000001","trackId":"eeeeeeee-eeee-4eee-8eee-eeeeeeeeeee3"}
  ]}
]
```

```json expect=R58
{"/layers/1/type":"polygon","/layers/1/geometry/coordinates/0/2":[106.7025,10.7785],"/layers/1/trackBinding":{"trackId":"eeeeeeee-eeee-4eee-8eee-eeeeeeeeeee3","videoLayerId":"eeeeeeee-eeee-4eee-8eee-eeeeeeeeeee2","mode":"world","frame":"geo","outsideRange":"hide"}}
```

Label an outline from the user or a cited source as such; mark a test shape "Minh họa". The outline hides on lost frames.

### R59 — Upright text standing in the scene

Text with `map-upright` placement stands on the ground at `mapText.position`: `widthMeters` is its real width, `altitudeMeters` lifts it (0 = on the ground) and `bearing` turns it (0 reads towards the east). Keep `thicknessMeters` at 0; thickness is ignored on footage.

```json recipe=R59 fixture=camera
[
  {"operations":[
    {"op":"addLayer","type":"text","id":"59595959-5959-4959-8959-000000000001","props":{"name":"Chữ dựng đứng","startFrame":0,"endFrame":300,"text":"KHU A","fontFamily":"Montserrat","fontSize":72,"fontWeight":900,"color":"#FFFFFF","align":"center","textPlacement":"map-upright","mapText":{"position":[106.702,10.778],"altitudeMeters":0,"widthMeters":40,"bearing":30,"thicknessMeters":0}}},
    {"op":"bindLayerToTrack","layerId":"59595959-5959-4959-8959-000000000001","trackId":"eeeeeeee-eeee-4eee-8eee-eeeeeeeeeee3"}
  ]}
]
```

```json expect=R59
{"/layers/1/type":"text","/layers/1/textPlacement":"map-upright","/layers/1/mapText/widthMeters":40,"/layers/1/mapText/altitudeMeters":0,"/layers/1/trackBinding/mode":"world","/layers/1/trackBinding/frame":"geo"}
```

To raise it above a roof, change `mapText.altitudeMeters` with `updateLayer` (send the whole `mapText`). Check in the editor that the letters stand on the spot the user meant, at the first, middle and last solved frames.

### R60 — Label with a stem to a point in the scene

A callout's `position` is the anchor in the scene; `offset` draws the stem up to the card, which stays upright and readable while the anchor follows the footage. `outsideRange: "hold"` keeps it at the last solved pose after the range.

```json recipe=R60 fixture=camera
[
  {"operations":[
    {"op":"addLayer","type":"callout","id":"60606060-6060-4060-8060-000000000001","props":{"name":"Nhãn trạm biến áp","text":"Trạm biến áp","startFrame":15,"endFrame":300,"position":[106.7022,10.7781],"offset":[0,-0.12],"fontSize":40,"color":"#FFFFFF","backgroundColor":"#0F172A"}},
    {"op":"bindLayerToTrack","layerId":"60606060-6060-4060-8060-000000000001","trackId":"eeeeeeee-eeee-4eee-8eee-eeeeeeeeeee3","outsideRange":"hold"}
  ]}
]
```

```json expect=R60
{"/layers/1/type":"callout","/layers/1/position":[106.7022,10.7781],"/layers/1/trackBinding/mode":"world","/layers/1/trackBinding/outsideRange":"hold"}
```

Write the label from the user's facts; the example is a placeholder.

### R61 — Logo standing on the ground

Upload or import the logo first. `upright` in `bindLayerToTrack` stands the image on the ground (bottom edge centred on `position`) and binds it in one step: `heightMeters` is its real height and the width follows the image's aspect unless `widthMeters` is given.

```json recipe=R61 fixture=camera
[
  {"operations":[
    {"op":"addMedia","assetId":"aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaa1","atFrame":0,"id":"61616161-6161-4161-8161-000000000001"},
    {"op":"updateLayer","layerId":"61616161-6161-4161-8161-000000000001","props":{"name":"Biển logo dựng đứng","endFrame":300,"opacity":0.95}},
    {"op":"bindLayerToTrack","layerId":"61616161-6161-4161-8161-000000000001","trackId":"eeeeeeee-eeee-4eee-8eee-eeeeeeeeeee3","upright":{"position":[106.7018,10.7779],"altitudeMeters":0,"heightMeters":8,"bearing":30}}
  ]}
]
```

```json expect=R61
{"/layers/1/type":"image","/layers/1/placement":"map","/layers/1/upright":{"position":[106.7018,10.7779],"altitudeMeters":0,"heightMeters":8,"bearing":30},"/layers/1/trackBinding/mode":"world","/layers/1/trackBinding/frame":"geo"}
```

Resize or move it with `updateLayer` and the whole `upright` object. `unbindLayerFromTrack` returns the image to screen placement.

### R62 — Project name behind a tree row

Needs editor 0.1.9 or newer and a camera track with an occluder the user masked in "Vật che" (`pamcut-camera segment`). Read `document_get` sections `["tracks"]`: the example track has one occluder, `name` "Hàng cây", `objectId` `trees`, with depth known on 93% of its frames. Stand the name where the user says it is, behind the trees as seen from the drone; `occlusion: "auto"` (the default, written out here) hides the letters wherever the tree row is nearer to the camera, and they come back as the drone flies past. Use `"off"` instead for a title that must always stay readable.

```json recipe=R62 fixture=camera
[
  {"operations":[
    {"op":"addLayer","type":"text","id":"62626262-6262-4262-8262-000000000001","props":{"name":"Tên dự án sau hàng cây","startFrame":0,"endFrame":300,"text":"KHU ĐÔ THỊ XANH","fontFamily":"Montserrat","fontSize":72,"fontWeight":900,"color":"#FFFFFF","align":"center","textPlacement":"map-upright","mapText":{"position":[106.702,10.778],"altitudeMeters":0,"widthMeters":60,"bearing":30,"thicknessMeters":0}}},
    {"op":"bindLayerToTrack","layerId":"62626262-6262-4262-8262-000000000001","trackId":"eeeeeeee-eeee-4eee-8eee-eeeeeeeeeee3","occlusion":"auto"}
  ]}
]
```

```json expect=R62
{"/layers/1/type":"text","/layers/1/textPlacement":"map-upright","/layers/1/trackBinding/mode":"world","/layers/1/trackBinding/frame":"geo","/layers/1/trackBinding/occlusion":"auto","/tracks/0/occluders/0/objectId":"trees"}
```

Ask the user to check in the editor that the name disappears behind the trees and reappears, and that its glow goes with it. If the trees cover it too long, move it with `updateLayer` (the whole `mapText`), or set `featherPx` or `growPx` of the occluder.
