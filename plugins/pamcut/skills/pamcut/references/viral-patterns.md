Viral patterns: editing techniques learned from viral map videos
These cards come from a frame-by-frame review of 268 short map videos that did well on Vietnamese TikTok: 141
property-location videos, 69 geography and history lessons, 39 map-fact shorts for creator channels, and a few
planning, news and business maps. They describe how the edits are built, not what the videos claim: a boundary,
figure, distance or plan seen in a reference video is never a fact for yours. Each audience playbook ([routing.md](routing.md)
says which) names the cards it uses; read only those. Recipe ids (R..) are in [recipes.md](recipes.md); check catalog_list
before using a preset, style or transition id.

## How to read a card

**When** says what the technique is for, **Build** how to make it with document_patch, **Watch** the mistake the
reference videos make or invite. "Seen" gives how common it was, so you know a habit from a one-off.

## Openings

### V01 — Question over the silhouette
Seen: the most common lesson and map-fact hook (about a third of lesson videos); on screen from frame 0, no build-up.
When: an explainer, a lesson or a comparison that starts from one place.
Build: addRegion (regions_search) with a strong fill and a white edge (R05), a two-line question as an R20 headline
in the title zone from frame 0, camera hold. The answer arrives in the following beats.
Watch: the question must be answered inside the video; an administrative outline is not a cadastral or legal
boundary.

### V02 — One number stamped on the shape
Seen: in about one lesson hook in five and in most ranked map-fact shorts.
When: the hook of a fact or a data video is a single striking figure.
Build: R05 region, R20 count-up placed on or just below the shape (not under the headline), unit and source in a
small static line.
Watch: the figure and its source come from the user; the count's intermediate values are animation only.

### V03 — Globe or region, down to the site
Seen: the opening of most long property videos (globe push-in or regional satellite descent) and of map-fact shorts.
When: the viewer must know where the place is before it matters.
Build: setCameraKeyframe on the site, then applyCameraPreset flyIn or swoop (R26 for country-to-site and an
orbit); hold 1.5–2 s on arrival before any label lands.
Watch: a fast zoom alone does not locate the site; keep one recognisable coast, river or road in view on the way down.
In a 15–30 s vertical video keep it to 2–4 s.

### V04 — Clean plate, then build in layers
Seen: about one property video in ten opens on a still, unlabelled plate and adds one layer at a time.
When: a location video with a single hero road or junction; short demos.
Build: hold the camera; reveal in order the hero road (R30 draw-on), the site (R05 perimeter then fill), then labels
(R10 ground names, R16 amenity pins); clear them in reverse (labels before lines) before the next idea.
Watch: never add more than two or three new things at once.

### V05 — Cut the scenic wait
Seen: long property videos often hold 8–34 s of clean aerial before any graphic; short viral cuts never do.
When: always, for 9:16 social videos.
Build: the first graphic (question, title, pin or outline) is on screen by 3 s; scenery from the user's footage goes
later as a proof chapter (V22).

## Structure

### V06 — Home pose and scale ladder
Seen: the backbone of most lessons and map-fact shorts: one national (or city) pose the camera returns to between
local chapters.
When: any video that visits several places or scales.
Build: write the home pose once (setCameraKeyframe), leave it with flyIn, come back with pullOut, then flyIn to the
next place; reuse the exact centre, zoom, pitch and bearing every time you return.
Watch: give each arrival 1.5 s to settle before its label; between far-apart places pull out first ([style.md](style.md)).

### V07 — Title-slot chapters on a locked pose
Seen: in lessons about names, dynasties, eras and phases: the camera holds and only a "Name – year" headline with a
small icon above it changes.
When: a timeline, name changes, project phases, the hours of an event.
Build: camera hold; one text layer per chapter in the same title zone (R20 style), optional R32 milestone timeline,
R43 captions if narrated; retimeLayer so each chapter ends where the next starts.
Watch: dates and statuses are the user's; keep each chapter at least 2 s plus about 1 s per 5 words.

### V08 — One proof object per beat on a stable map
Seen: the grammar of every long geography explainer: the map stays put while a label, a ring, a line, a photo card
or a number takes turns.
When: explainers, lessons, planning and news, any beat that makes a claim.
Build: per beat add exactly one proof layer (text, R08 ring, R30 line, R41 photo, R39 document, R20 figure) and
remove or dim the previous beat's proof layer (retimeLayer, R22 for dimming).
Watch: two numbers on screen at once compete; full-width cards must not hide the place they describe.

### V09 — Fixed frame, cycle the active layer
Seen: planning and zoning videos and comparisons: one frame, districts or zones light up in turn with a facts card in
a fixed slot.
When: zones, phases, merged wards, several districts, before/after.
Build: camera hold; applyGroupHighlight (R47) or R55 for a ward; dim the rest (R22); facts in one screen slot (R25 or
R33 status rows); a 1–3 s reset between items.
Watch: colour alone must not be the only cue: name each zone; add a small legend when colours carry meaning.

### V10 — Opener callback ending
Seen: about half of all lessons and three in four of one channel's videos end by returning to the opening frame and
question; property videos return to the lot.
When: short-form videos that should loop or close cleanly; long videos after a regional detour.
Build: copy the opening camera pose (and title, now answered or changed by one element) as the last 2–3 s; put a
brief call to action just before it if the audience needs one.
Watch: change one thing on return (the answer, a highlight) so it is not a repeat; it is not a seamless loop. Never
copy a platform end card or another channel's follow badge.

## Places, roads and access

### V11 — Road hierarchy on a quiet base
Seen: the colour code of almost every property video: dimmed satellite, a yellow trunk road, cyan local roads, broad
cyan water, a red hero pin.
When: the connectivity beat of a location video; any road network.
Build: R01 dark satellite or a muted style; trunk first, then locals (R03 network line by line, R30 heads); R06 for a
river or coast; R10 ground road names; one saturated hue reserved for the site.
Watch: one hue, one meaning: if cyan is water, roads take another colour; never colour a road red when red marks risk.

### V12 — Access before the parcel
Seen: property and site videos answer "how do I get here?" (a lit route or a ring on the junction) before "which
land?" (the outline).
When: a site that is hard to find at an angle or far from a landmark.
Build: R08 ring on the junction or R30/R02 route from a known landmark, R15 label riding the route, then R05 outline of
the site; tilt only after the outline is placed.
Watch: a routed line comes from addRoute with a real profile; a manual or straight line is illustrative and must look
it (R23 dashed); never turn line length into a travel time the user did not give.

### V13 — Spokes to the hubs that matter
Seen: in about one property video in five: dotted or straight spokes from the red pin to named cities, the airport,
the port.
When: "close to everything" claims at regional scale.
Build: addRoute with profile manual or flight from the pin to each hub, R04 arcs or R23 dashed lines, an end label per hub
(R10 or R16); draw them one after another.
Watch: a spoke is not a road and not a drive time; label it as distance-as-the-crow-flies or leave the number out.

### V14 — Catchment ring and amenity tags
Seen: in about one property video in five: thin transparent rings, sometimes two overlapping, with amenity chips inside.
When: walking-distance amenities, a station or school catchment.
Build: R08 ring with its radius in the label, then R16 amenity pins (catalog_list amenity: school, hospital, park,
mall, metro...) staggered 0.4–0.8 s; fade the ring before the next block.
Watch: a ring is not an isochrone; a 1:1 or 9:16 crop must not cut the ring.

### V15 — Fill to select, outline to read
Seen: property and site clips flash a saturated fill to select a parcel, then thin it to an outline so the imagery
shows.
When: any site or parcel on satellite imagery.
Build: R05 perimeter draw and fill, then setLayerAnimationKey to lower the fill opacity (R31 for a status colour,
R29 for a running border light).
Watch: draw the parcel only from geometry the user supplies; otherwise a centre pin, or a schematic labelled
"Minh họa" ([social-explainer.md](social-explainer.md), Section 7).

### V16 — Lot board near overhead
Seen: in more than one property video in four: cells, lot numbers and edge dimensions on a near top-down view.
When: plots for sale, subdivisions.
Build: only with lot polygons the user supplies: one polygon per lot (R05), lot numbers and dimensions as separate
text layers (R10), revealed shell → cells → numbers → dimensions; pitch 0–20 while they are on screen.
Watch: areas, dimensions and lot status are unverified unless the user gives a source; on oblique views the board
slides off the roofs, so keep it overhead.

### V17 — Style handoff on the same geometry
Seen: a white flash marks the jump from map to aerial in long property videos; explainers restyle a map into a
diagram with the coast and main road in the same place.
When: changing chapters (map → satellite, satellite → schematic) without losing the viewer.
Build: two camera keys with the same pose and a different stylePresetId; mapTransition flash-through-white (R28) or
dissolve from catalog_list map-transition; keep the geometry layers on through the change.
Watch: at most one or two flashes per video; compare a frame before and after the change: the coast and the road must
not move.

## Text and cards

### V18 — Two-line headline with an accent payoff
Seen: every long explainer keeps a two-line headline locked in the top zone: a white lead-in and a yellow or gold
payoff word; a separate subtitle band sits below the subject.
When: any 9:16 explainer, lesson or news short.
Build: R20 two-tone headline in the title zone, R35 scrim over bright imagery, R43 captions or R25 boxed caption in
the caption zone ([social-explainer.md](social-explainer.md), Sections 3–4 for zones and sizes).
Watch: two title colours at most; Vietnamese diacritics need size and contrast (no thin weights over streets).

### V19 — Cards in negative space
Seen: documents, photos and fact panels sit over the sea, the sky or an empty side, with a leader line to the place.
When: citing a document, showing a photo, a facts panel next to a selection.
Build: R39 report image, R41 polaroid or R14 callout with connector, placed opposite the selection; remove the card
before returning to the outline.
Watch: a document card does not prove a differently coloured map; the user supplies the document and its source.

### V20 — One focus ring instead of arrows
Seen: lessons circle a single point with one yellow ring rather than arrows; stamps (a red X, a warning triangle)
mark what was removed or at risk.
When: a dense coast or city where arrows clutter; a verdict on one item.
Build: R08 as a single ring, R36 hand-drawn circle around a number, R40 impact stamp, R34 checklist ticks.
Watch: one ring at a time; a ring marks attention, not an extent.

## Comparisons, journeys, events

### V21 — Anchor colour and one big metric per case
Seen: the formula of map-fact comparison shorts: the home country in red, each compared place in its own colour (or
its flag clipped inside, R07), one large yellow number below the shape, a wide pull-out between cases, a return to
the home country.
When: rankings and "X vs the world" comparisons; two projects.
Build: R05 per region in categorical colours (R07 when the user supplies flag images), R20 figure per case, pullOut
then flyIn between cases (R42 clouds as an alternative bridge), R56 for two projects.
Watch: same metric definition and unit for every case; colours are categories, not a value scale.

### V22 — Proof chapter and clean reset
Seen: long property videos and news reports break dense map chapters with clean footage, photos or renders, then
rebuild the map.
When: between chapters, or as evidence after a claim.
Build: retime the map layers out, addMedia the user's footage or photos ([assets.md](assets.md)), or bind graphics to it
with a track the user made ([tracking.md](tracking.md)); come back to the same map pose.
Watch: the agent cannot see or make footage: ask for it, never promise it.

### V23 — Long link with a labelled distance
Seen: journey and diaspora lessons open with a long pale or dashed line between two far places and its straight-line
distance.
When: journeys, voyages, migrations, "how far is X from Y".
Build: addRoute (profile flight or manual for an arc, driving, walking or cycling for a real trip), R30 draw-on or R23 dashed,
R15 label riding the head, R10 at the destination.
Watch: say "đường chim bay" / "straight-line" when the line is not a route; a routed distance comes from addRoute.

### V24 — Time-stamped chapters for an unfolding event
Seen: event lessons and news shorts: a date or count hook on the affected region, where it started, the spread
region by region with a time title, an evidence inset, then the home frame.
When: storms, floods, battles, outbreaks, any chronology.
Build: V07 title slot with the time of each step; the path as a route through the user's points (profile manual) with
R30; affected regions with R47 in time order; R40 stamp or R21 card for warnings; source credit in the caption zone.
Watch: every time, position and figure comes from the agency or source the user names; label forecasts as forecasts.

## Making a short cut from a long reference

Most reference videos run 45–300 s; social cuts should run 15–60 s. Keep: the hook by 3 s (V01, V02, V03), one place
chapter, one proof beat per claim (V08), one access or comparison beat, the callback (V10). Drop: the scenic wait,
repeated regional spokes, the second flash, long photo chapters.
