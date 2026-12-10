Playbook: Bất động sản (real estate)
For agents, developers and brokers who want buyers to see where a property is, what is around it and how to get
there, before they visit. Learned mostly from 141 viral property-location videos; cards V.. are in topic
"viral-patterns", recipes R.. in [recipes.md](recipes.md).

## Who watches and what they need

The viewer is a possible buyer or tenant scrolling on a phone. In order, they want to know: where is it (city,
district), how do I get there (main road, metro, bridge, airport), what is near (schools, hospitals, parks, malls),
which land exactly, and what it looks like. The reference videos answer in exactly that order and finish on the lot.

## Defaults when the user leaves them open

- Frame 9:16 for TikTok, Reels, Shorts and Zalo; 16:9 when they say YouTube, a website or a sales-office screen;
  1:1 for a Facebook feed post.
- Length 30 s for 9:16 (15 s for a teaser), 60–90 s for 16:9.
- Look: satellite (satellite-clean when you add your own labels), dimmed (R01) during road and network beats,
  natural during the lot and proof beats. Colour code (V11): yellow trunk road, cyan local roads, broad cyan water,
  a red hero pin, one saturated hue reserved for the project.
- Text in the user's language; a short title, the project name and one figure per beat at most.
- Ending: back on the lot (V10), then an optional contact or CTA card. The caveat card is required whenever a price,
  area, legal status, planning or an investment claim appears ([social-explainer.md](social-explainer.md), Section 7).

## Ask for (only what the request leaves out)

- The project: name and a pin or address (places_search); its outline only if the user has the geometry (a GeoJSON,
  a drawn polygon). Without it, use a centre pin.
- The amenities and hubs to show, in the order the user cares about (school, hospital, park, mall, metro, airport...).
- Any figure (price, m², distance, minutes, number of units) with its source, and the project's status (approved,
  under construction, proposed). Never fill these in.
- The logo, photos or renders, and drone footage, if they want them ([assets.md](assets.md); footage needs a track, E6).
- The channel (frame) and the contact line for the end card.

## E1 — Location: giới thiệu vị trí dự án

30 s, 9:16 (scale with [social-explainer.md](social-explainer.md), Section 1):
| Beat | Time | Build | Cards |
| --- | --- | --- | --- |
| Hook | 0–3 s | flyIn from the city to the site with the project name, or the outline flashing on a clean plate | V03, V04 |
| Where | 3–8 s | district context: thin white admin outline or a ground district name, the red pin | V06 |
| Access | 8–15 s | hero road or metro to the site, then a ring on the junction; R15 label riding the route | V11, V12 |
| Near | 15–22 s | R08 ring with radius, amenity pins staggered (catalog amenity) | V14 |
| The land | 22–26 s | outline then thin fill (R05), logo on the parcel (R12) or upright name (R11); tilt now | V15 |
| Close | 26–30 s | back on the lot, contact card; caveat card when figures were shown | V10 |

60–90 s, 16:9: add a regional chapter after "Where" (spokes to the city centre, airport and port, V13), a style handoff
from map to the user's aerial or render (V17), a lot board if the user supplies lots (V16), and a photo chapter (R41
polaroids or R13 floating photo pins) before the close. Keep one flash at most.

Built-in start: scene template "Giới thiệu địa điểm" (insertTemplate) for a quick location scene; compose the rest.

## E2 — Access: kết nối giao thông quanh dự án

When the request stresses a metro line, an expressway, a bridge or an airport near the project. Treat the line as a
supporting beat of E1: show it on the quiet base, then lead it to the site (V12). A routed drive uses addRoute with
a driving profile; a planned line is dashed (R23) and labelled "Dự kiến" with its source; a straight spoke is
illustrative (V13). Travel times come only from the user or a cited source. When the line itself is the subject
(its length, budget, schedule), switch to [playbook-planning.md](playbook-planning.md) P1.

## E3 — Region: khu vực, quận, phường quanh dự án

The district or new ward as the stage: addRegion (vn-current; see [social-explainer.md](social-explainer.md) Section 0 for wards merged
in 2025), ground name, then the project pin inside. Use V09 if several districts are shown in turn.

## E4 — Planning and phases: tiến độ, phân kỳ

Phases of one project on the same geometry: keep the polygon identity, change fill and status text together (R31),
milestones with R32 or the scene template "Dòng thời gian", status rows with R33. Approved, under construction and
proposed must look different (solid, current, dashed/hollow; R22, R23). Caveat card required.

## E5 — Comparison: so sánh hai dự án

Start from the built-in project "So sánh hai dự án" (R56) for 30 s 9:16, filling only the user's figures. Composed by
hand: two contrasting fills on one frame (V21), the same measures for both (distance to the centre, nearest school,
nearest metro), a caveat card.

## E6 — Footage: đồ họa trên video flycam

The user films the site; graphics glued to the footage need a track they make in the editor ([tracking.md](tracking.md):
"Bám vào mặt phẳng" for an outline or logo on the ground, "Bám camera 3D" for upright text and labels with
parallax). Ask for the track; never claim one that document_get sections ["tracks"] does not list. Footage is its
own chapter between map chapters (V22).

## Truthfulness for this audience

The strictest after planning: price, area, lot dimensions, legal status (sổ hồng, approval), distances and minutes
appear only with the user's source. A district or ward outline is not the project's land. A ring is not an
isochrone, a spoke is not a road. "Tiện ích trong bán kính 2 km" is fine when the radius is drawn as a radius.

## Check before showing

- The lot is on screen and still for at least 2 s; it is the same polygon at the start and the end.
- Labels do not cover the parcel; facts cards sit opposite the selection or over water (V19).
- Every number on screen has a source line or was given by the user; projected values carry "Dự kiến".
- The caveat card is readable for its whole hold ([social-explainer.md](social-explainer.md), Section 7).
