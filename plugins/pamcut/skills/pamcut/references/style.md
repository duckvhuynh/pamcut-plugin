Style: pacing, camera and map look for a good map video
For catalog_list ids below, list the kind again before you use one; the catalog is the source of truth. Recipe ids point to [recipes.md](recipes.md).

## Defaults when the user leaves something open

- Length: 15-30 s for a vertical 9:16 social video, 30-60 s for a horizontal 16:9 one; about 4-6 s per place.
- Map style: satellite for travel, real estate and landscapes; streets for city guides and directions; dark or
  navigation-night for night, data and bright routes; light for clean data maps.
- Text and voice in the user's language; map labels in the same language (applyMapLook patch field language, for example "vi" or "en").
- Easing easeInOut for camera moves.

## Pacing

- Open wide for 2-3 s so the viewer knows where they are (a country or city view), then move in.
- Alternate moving and holding. A camera move takes 2-4 s (60-120 frames); hold at least 1.5-2 s (45-60 frames) on
  every place the viewer must read or recognise. Do not keep the camera moving for the whole video.
- One idea per scene: one place, one leg of the route or one fact. Show a title for at least 2 s plus about 1 s per
  5 words; end it with the scene.
- Introduce at most two or three new things at once (a route, a marker and its label); bring the next one in when the
  previous one has landed.
- End on a hold of 2-3 s on the destination or on the whole route, with the closing title.
- With narration, the voice sets the pace: time the camera and the text to its segments ([narration.md](narration.md)).

## Camera

applyCameraPreset starts from the camera at `frame`, so first frame the subject there with setCameraKeyframe
(center, zoom, pitch, bearing), then apply the preset at the same frame. `frames` is the length of the move.
- flyIn: starts 2 zoom levels further out, looking straight down, and ends on the framed pose. An opening or an arrival.
- pullOut: from the framed pose to 2 zoom levels out, looking straight down. A reveal of the wider area or an ending.
- tilt: same place, from looking straight down to a pitch of at least 35 degrees. Gives depth to a city or a building.
- swoop: starts 2 zoom levels out, rotated 60 degrees and looking down, and ends on the framed pose tilted to at least
  35 degrees. The most dramatic arrival; use it once or twice per video.
- orbit: one full turn around the centre (at least 4 frames; 150-300 frames reads well). For a landmark or a property,
  at a close zoom (14-17) with some pitch; not for a country-wide view.
- hold: the camera stays still for `frames`. Use it to keep a pose while text or the route plays.
easing: easeInOut (default, smooth start and stop), easeOut (fast start, soft landing; good for arrivals), easeIn
(soft start, fast end; good before a cut), linear (constant speed; good for a long orbit), easeOutBounce (playful).

Your own moves: two setCameraKeyframe calls, one at the start frame and one at the end frame; the camera eases between
them. A preset replaces the keyframes inside its interval, so add your own keys before or after it. At most 120 camera
keyframes.

Framing:
- Zoom about 3 for a continent, 5-6 for a country, 10-12 for a city, 15-17 for streets and buildings. Above 18 the map
  gets blurry (warning PC-CAMERA-010).
- Pitch 0-60 keeps the map readable; above 60 the horizon and sky come into view. Use pitch with buildings3d
  (an applyMapLook patch field) for city close-ups.
- Keep the subject near the centre and leave room for the text: in 9:16 put titles in the top or bottom third, in
  16:9 on the left or right third.
- For a region, addRegion with focus: true sets a keyframe that frames it. For a route, frame all its points (centre
  between them, zoom out until they fit) for the overview shot.
- Distances: a camera move between far-apart places at a high zoom flashes past; pull out first (pullOut), move at a
  low zoom, then fly in at the destination.

## Map look

Set the base style with applyMapLook {patch: {stylePresetId}} (catalog_list map-style):
- satellite: real imagery. satellite-clean: imagery without labels (add your own text).
- streets: general purpose, clear roads and labels. outdoors: terrain, parks and trails.
- light, dark: quiet backgrounds that let routes, regions and data stand out.
- navigation-day, navigation-night: road-focused, for driving routes.
- basic-warm, basic-overcast: soft, minimal backgrounds.
- pencil (hand-drawn, no map labels), frank (ivory paper), blueprint (blue technical drawing): illustrated looks.
- glow-globe: a glowing globe for world and continent views; meant for zoomed-out shots.
Other applyMapLook patch fields (in the same patch object):
- mapDarkness 0-1 darkens the map but not your routes, markers and text; 0.3-0.5 makes them pop on satellite or streets.
- labelVisibility {poi, place, road}, roadVisibility, boundaryVisibility: hide map labels and lines that compete with
  your own (for example poi: false on a busy city map).
- language: the label language; scaleFactor 0.5-3 makes map labels larger on a small vertical screen (1.2-1.5).
A globe instead of a flat map for world views is the projection "globe" (JSON Patch replace /map/projection).

Changing the style during the video (for example satellite to dark when the story moves to data): give a camera
keyframe a stylePresetId and a mapTransition (catalog_list map-transition: cut, dissolve, ink, wipe, iris, or a shader
transition such as whip-pan or light-leak), and optionally mapTransitionFrames 1-90 (default 30, dissolve when no
transition is set). setCameraKeyframe does not take these fields: set them with JSON Patch `add` on that keyframe
(/camera/keyframes/<index>/stylePresetId, its index from document_get section camera; `replace` fails when the keyframe
does not have the field yet). A custom shader asset as the transition: `add` its manifest to /assets, then in the next
operation `add` mapTransitionAssetId on the keyframe ([assets.md](assets.md)). Use one or two style changes per
video, at a scene change, not on every keyframe.

## Effects

Use [recipes.md](recipes.md) for the executable patches behind each look:

- Dark satellite stage: R01.
- Neon route with a bright head and traveller: R02.
- Network appearing one line at a time: R03.
- Flight arcs radiating from a hub: R04.
- Region perimeter draw followed by neon focus: R05.
- Broad cyan river emphasis: R06.
- Photo clipped to a region: R07.
- Illustrative 500 m catchment with ground pulses: R08.
- Place name lying on the ground: R10.
- Upright 3D brand lettering: R11.
- Project logo laid on the parcel: R12.
- Floating photo pin: R13.
- Photo callout with connector (polaroid stand-in): R14.
- Label that rides the route head: R15.
- Teardrop amenity pin + PNG cutout + bottom brand strip: R16.
- Two-tone headline with a counting number: R20.
- Not approved stamp and dark caveat card: R21.
- Desaturate the map for an inactive state: R22.
- Dashed route for proposed work: R23.
- Stacked bar chart on the ground: R24.
- Caption text in a navy box: R25.
- Country-to-site fly-in, then slow orbit: R26.
- Travel along a coast with a path shot: R27.
- Style change with a white flash: R28.
- Islands rising one after another with a yellow rim: R44.
- Glass block with illustrative massing: R45.
- District growing from the ground: R46.
- Regions lit one after another: R47.

## Routes, regions, markers and text

addRoute and addRegion only create the layer (addRoute {waypoints | placeIds, profile, atFrame, id}, addRegion
{regionId, revision, atFrame, focus, id}). The look below is made of fields of that layer: set them afterwards with
updateLayer {layerId: createdIds[i] (or the id you passed), props: {...}}. updateLayer merges top-level props only, so a
nested object you send (traveller, journey, focus, reveal) replaces the old one whole: send every required field of it.
Routes:
- addRoute profile driving, walking or cycling follows roads; flight joins the points for air travel; manual draws
  straight lines.
- Contrast: props strokeColor bright ("#F59E0B" or "#22D3EE") on satellite and dark styles, deep on light styles;
  strokeWidth 6-10; routeStyle solid, flow or dashed.
- Glow/neon: props neon {strokeColor: true} and glow give the route a bright core and soft halo (recipe R02);
  keep the terrain visible beneath the glow.
- The line draws during props reveal {startFrame, endFrame} (inside the layer's clip): match it to the camera move that
  follows it.
- props traveller {kind, size, autoRotate?, color?} rides along the line as it draws: kind from catalog_list traveller
  (dot, arrow, car, motorcycle, plane), size 8-160 is required, autoRotate: true for car and plane.
- props journey {reverse, stops} pauses the traveller at each place: reverse (false) is required, stops [{progress 0-1,
  holdFrames, label?}] with increasing progress; frame the camera on each stop.
- props endEffect none, erase, retract or flash ends the line; head none, dot or arrow marks its tip.
Regions: addRegion focus: true only adds a camera keyframe that frames the region. The region layer's own props focus
{enabled: true, darkness 0.5-0.7} is a different thing: it darkens the map outside the region while the region is shown.
props fillOpacity 0.2-0.4 keeps the map visible; emphasis pulse, draw, scan, stripes or neon animates the region. The
draw takes props revealFrames (default 60); 30-45 frames suits a short beat.
Use glow with neon emphasis for a luminous boundary after the perimeter draw (recipe R05).
For routes and regions, props numericAnimation keyframes can animate strokeWidth and glow.intensity; regions can
also animate fillOpacity and focus.darkness. Animate grade.saturation in /map/gradeAnimation for a map-only inactive
state (recipe R22), keeping route and warning colours distinct.
Markers: addEffectPreset (catalog_list effect-preset) gives ready markers and pins, for example marker-dot-pulse,
marker-dot-radar, amenity-pin-hotel, and entrances such as marker-enter-drop; arrows (arrow-curve, arrow-flow...) point
from one place to another. A marker's emphasis pulse or radar draws the eye to it; use one emphasised marker at a time.
Text: short titles (3-6 words) and labels (1-3 words). applyPreset textPresetId (catalog_list text-style, for example
headline, caption, label) styles them; textReveal (catalog_list text-reveal: typewriter, rise, wipe...) animates their
entrance over props revealFrames (default 60; 15-30 frames for a quick title, a callout's draw decoration uses the
same field); motion {enter, exit} fade, rise, slide, pop... animates the layer over fadeInFrames/fadeOutFrames (at most
30). Keep one reveal style and length for every title of a video.

## Avoid

- More than one dramatic move (swoop, orbit) in a row, or a style change on every scene.
- Text over busy imagery without contrast: add mapDarkness, a text style with a background, or move the text.
  Check result.warnings for PC-TEXT-001 (text may overflow its box) and PC-TEXT-002 (low contrast).
- Spinning (orbit) or tilting at a country-wide zoom: it disorients and hides labels.
- Routes and markers that leave the frame during the move that is meant to show them.
