Playbook: Marketing và thuyết trình (business maps and presentations)
For marketing teams, sales managers and anyone presenting numbers by place: quarterly results by province, branch and
dealer networks, store openings, campaign reach. Adapts the comparison and data habits of the reference videos to
business data; cards V.. are in [viral-patterns.md](viral-patterns.md), recipes R.. in [recipes.md](recipes.md).

## Who watches and what they need

A manager in a meeting or a customer on social. They need the number first, the place second, and one comparison at
a time; in a meeting the clip loops behind the speaker, so it must read without sound.

## Defaults when the user leaves them open

- Frame 16:9 for slides and meeting screens, 1:1 for a feed post, 9:16 for a campaign short.
- Length 20–30 s for a slide insert (it should loop cleanly), 30–45 s for social.
- Look: light or basic-warm for a clean business map, dark for a glowing network; the brand's colours for the
  subject (ask for them), neutral for the rest.
- Text: a short headline with one figure (R20), units and period on the same line, a source or "Nội bộ" line.
- Ending: the whole network or map with the total, the logo (scene "Thẻ kêu gọi cuối video" or a logo image);
  return to the opening frame for a clean loop (V10). No caveat card unless the user asks.

## Ask for (only what the request leaves out)

- The table: place, value, unit, period (and the comparison period if they want growth). Never invent or round.
- The hub (head office, warehouse) for a network; the brand colours and logo.
- Where it plays (slide, screen, feed) and whether it should loop.

## M1 — Numbers by region: số liệu theo tỉnh, vùng, quốc gia

Two forms:
- Choropleth or values on regions: addDataset with the user's table, then addDataLayer ([operations.md](operations.md)); or the
  scene "Trình diễn dữ liệu" with the user's table mapped onto it.
- Region by region: light each region in turn (R47) with its figure (R20), a wide reset between groups (V21); bars on
  the ground (R24) or a chart layer (addChartLayer) for shares; a threshold line (R38) for a target.
Compare periods with the same frame and two states of one layer, never two different scales.

## M2 — A location: khai trương, điểm bán mới

A store or branch opening: fly in (V03), the pin with the logo (R12 on the ground or R16 pin with a PNG cutout), the
catchment ring and nearby landmarks (V14), the address and opening date on a card, logo end card.

## M3 — Network and expansion: mạng lưới, mở rộng

Hub and spokes: arcs from the hub to each place (R04), drawn one after another, with the new count per region; the
active destination brighter than the rest; finish on the whole network with the total. Real delivery routes use
addRoute with a driving profile; arcs are illustrative.

## Truthfulness for this audience

The user's data is the only data; keep its precision and units, and show the period. Internal figures can carry
"Nội bộ" instead of a public source when the user says so.

## Check before showing

- Every figure matches the user's table, with unit and period.
- The loop point (last frame to first) does not jump if it plays behind a speaker.
- Brand colours are used for the subject only; text keeps 4.5:1 contrast on the map.
