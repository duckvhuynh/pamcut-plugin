Playbook: Nhà sáng tạo nội dung (content creator)
For people growing a channel: travel vlog maps, documentary maps and map-fact shorts for TikTok, Reels and YouTube
Shorts. Learned from 39 viral map-fact shorts plus the openings and endings of the lesson and property videos; cards
V.. are in [viral-patterns.md](viral-patterns.md), recipes R.. in [recipes.md](recipes.md).

## Who watches and what they need

A scroller who decides in two seconds. The reference shorts put the whole hook on screen at frame 0 (a question, a
number or a striking highlight), change something every 2.5–4.5 s, and end where they started so the video loops.

## Defaults when the user leaves them open

- Frame 9:16. Length 30–45 s for a vlog map insert or a map-fact short; 60 s only when the user asks.
- Look: satellite for travel; dark or navigation-night for glowing routes; outdoors for mountains; glow-globe for a
  world opener (check catalog_list map-style).
- Text: one two-line headline at a time (V18), white plus one accent; captions in the user's language if narrated.
- Music from catalog audio (assets_import_catalog) when they have none.
- Ending: callback to the opening frame (V10); the user's own handle on a CTA card (scene "Thẻ kêu gọi cuối video")
  only if they want one. No caveat card unless the short makes an investment, planning or health claim.

## Ask for (only what the request leaves out)

- For a journey: the stops in order, the travel mode per leg (road, flight, boat), photos or clips per stop, the
  total days.
- For a fact short: the question or claim, the places, and the figures with a source.
- Their channel handle if they want an end card; their language.

## C1 — Journey: vlog hành trình

30–45 s:
| Beat | Time | Build | Cards |
| --- | --- | --- | --- |
| Hook | 0–3 s | the title of the trip over the whole route already faint, or the first stop with a big day count | V03, V02 |
| Legs | 3–35 s | route drawn leg by leg (addRoute; R02 neon with a bright head, R15 label riding it), a photo pin at each stop (R13 or R41), 4–6 s per stop | V23 |
| Total | 35–41 s | pull out to the whole route with the total distance from the route itself or the user | V06 |
| Close | 41–45 s | back on the first frame or the best stop | V10 |

Built-in start: scenes "Hành trình A → B" or "Hành trình 3 điểm". A traveller (catalog traveller) on the route
reads well for road trips. Road legs use profile driving; flights profile flight; boat legs profile manual. Legs longer than 950 km need a stop in between ([operations.md](operations.md), addRoute).

## C2 — Map-fact explainer and comparison: video kiến thức bản đồ

The formula of the best-performing shorts:
1. 0–3 s: the question over the silhouette (V01) or one number on the shape (V02).
2. 3–8 s: the first highlight lands; the home country in red (V21).
3. Cases, 6–10 s each: fly in, fill (or the user's flag clipped inside, R07), one big figure below the shape, pull out
   to reset (V21); or one proof object per beat for a "why" question (V08).
4. Last 3–5 s: back to the home frame with the answer (V10).
For infrastructure curiosities (the longest bridge, a strait crossing) use the same rhythm with a line drawn (R30) and
a cross-section image the user supplies (R39).

## C3 — Location: review một địa điểm

A café, a beach, a viewpoint: fly in (V03), pin and ground name (R10), two or three nearby spots as amenity pins (R16),
a photo chapter (R41), back on the pin. Keep it under 20 s for a vlog insert.

## C4 — Data and rankings: bảng xếp hạng trên bản đồ

Top-N one at a time from N to 1, one colour per place and one figure each (R20), a wide reset between places; data
from the user's table (addDataset) or the scene "Trình diễn dữ liệu".

## C5 — Footage: bản đồ chen giữa cảnh quay

The map is a short chapter between the user's clips: 3–6 s locator (fly in, pin, title) before each new place. Graphics
on the footage itself need a track the user makes ([tracking.md](tracking.md)).

## Truthfulness for this audience

Light but real: figures and rankings carry a source line; straight lines are labelled "đường chim bay"; a fact you
cannot confirm is asked, not guessed. Do not copy another channel's look, end card or follow badge.

## Check before showing

- The hook is fully on screen by 1 s and readable at phone size.
- Something changes every 2.5–4.5 s; no hold without a reason longer than 5 s.
- Text sits inside the platform safe area ([social-explainer.md](social-explainer.md), Section 3).
