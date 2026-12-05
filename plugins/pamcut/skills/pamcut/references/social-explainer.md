# Social Explainer — Vertical Map-Video Reference

Apply to `9:16` vertical map explainers (real estate, infrastructure, planning, comparisons) for TikTok, Instagram Reels, and YouTube Shorts. Follow linked `recipes` IDs for patches.

## 0. Start From a Built-in Template

When the request is a 30 s vertical explainer of one of the four genres in Section 2 (a route such as a metro line or expressway, an airport and its connections, ward or zone planning, two projects compared), start from the matching built-in project template instead of composing the beats by hand:

Such a template fixes the frame, the length and the look: it is a `9:16` vertical video of `30s` with its own dark satellite map, palette and type. Do not ask the user for an aspect ratio, a length or a look; use the template's. Only when the user asks for another frame (16:9, 1:1) or length, tell them the template exists for `9:16` and `30s` only, and offer it as is or a video composed by hand from Section 2.

1. **Pick:** `catalog_list {kind:"builtin-template"}`; choose the entry with `scope: "project"` whose label and description match the request: route (R53), airport and connections (R54), ward or zone planning (R55), two projects compared (R56). Each is `900` frames (`30s` at `30` fps), authored for `aspectRatios: ["9:16"]`, with the Section 1 beats already laid out, including the caveat card and the CTA card.
2. **Ask, never invent:** read its `inputs`. Each `required: true` input (a figure, date, name or source) takes a value from the user's request or a source they cite. When the request lacks one, ask the user for it before creating the project; never estimate it, reuse an example or keep the placeholder (`[số liệu]`, `[nguồn]`). A milestone date the user's source does not give is `"Chưa công bố"`, never a guessed year; milestone states stay `planned` unless the user says a step is done. `projects_create` refuses an unfilled one with `TEMPLATE_VALUES_REQUIRED` and lists `inputs [{id, label}]`: ask for exactly those.
3. **Fill `values`** by input id: `location` is the `position` `[lng, lat]` of a `places_search {query}` result (the field is `query`, not `q`); `route` is two or more such positions in travel order; `area` is a `regionId` from `regions_search {q, dataset}` (pass the string or `{regionId}`; a `revision` is not needed); text and numbers are the user's words with their units and projection tags (`Dự kiến`, `~`, Section 7). Vietnamese figures use dots for thousands and commas for decimals: "47.900 tỷ" is `47900`, "11,5 km" is `11.5`. Keep the caveat text default unless the user gives stricter wording, and fill its source line.
   - **A ward that no longer exists:** Vietnam merged its wards and dropped districts on 1 July 2025. Search `vn-current` first; when a ward the user names is not there (for example Thủ Thiêm), search `vn-legacy` (`level: 3` is a pre-2025 ward) and use that boundary. Then say so in the video: keep the template's boundary caption and make it name the old boundary (R55 replaces it with "Ranh giới phường cũ (trước 7/2025), có thể khác ranh quy hoạch"), and tell the user which unit you used. Never present a legacy outline as a current ward.
4. **Create:** `projects_create {title, templateId, values}` without `aspectRatio` (another frame is `TEMPLATE_ASPECT_UNSUPPORTED`). Give the user the `editorUrl`.
5. **Touch up (optional):** `document_get`, then small `document_patch` edits: palette (Section 5), an extra pin, a narration with a caption preset (R43). Keep the caveat and CTA cards; never change a figure to one the user did not give.

Scene templates (`scope: "layers"`: a caveat card, a CTA end card, a timeline) go into an existing project with the `insertTemplate` operation at the beat's `atFrame`, under the same required-input rule (R57). When no template matches, compose the beats from Section 2 and the recipes.

## 1. Beat Structure

Use five beats: **Hook → Context → Data → Caveat → CTA**. Require Caveat on real-estate, infrastructure, land-value, and planning videos; omit only on non-advisory travel/geography.

| Beat | 15s (5 beats) | 30s (5–7 beats) | 60s (8–12 beats) |
|:---|:---|:---|:---|
| **Hook** | `0–2.5s` | `0–3s` | `0–4s` |
| **Context** | `2.5–5s` | `3–7s` | `4–11s` |
| **Data** | `5–9.5s` (1–2 sub-beats) | `7–20s` (3–4 sub-beats, `3–4.5s`) | `11–44s` (5–7 sub-beats, `4–7s`; map, chart, photo/report) |
| **Caveat** | `9.5–13s` (`3.5s`) | `20–25s` (`5s`) | `44–53s` (`9s`; risk evidence + `5s` disclaimer) |
| **CTA** | `13–15s` | `25–30s` | `53–60s` |

### Pacing & Reading Speed

- **One idea per beat:** One focus/metric/claim per beat. Refresh Data visuals every `2.5–4.5s` over continuous camera moves (R26, R27) or style shifts (R28). On `60s` cuts, add a cutaway (report/photo/chart) or `1.5–2.5s` headline-free pan every `15–20s`.
- **Voiceover caps:** `30–35` EN words/`38–45` VI syllables (`15s`); `60–75` EN/`75–95` VI (`30s`); `120–150` EN/`150–190` VI (`60s`).
- **Broadcast ceilings:** [Netflix English](https://partnerhelp.netflixstudios.com/hc/en-us/articles/217350977-English-USA-Timed-Text-Style-Guide) caps at `20 CPS` (with spaces/punctuation); [Netflix Vietnamese](https://partnerhelp.netflixstudios.com/hc/en-us/articles/220447048-Vietnamese-Timed-Text-Style-Guide) caps at `17 CPS` (`15%` stricter: stacked diacritics, `~12%` expansion, `3.5–4` chars/syllable vs. EN `~5`).
- **Short-form targets:** EN `2.0–2.5 words/s` (`12–15 CPS`, ceiling `18–20`, `hold≥0.35×words+0.5s`); VI `2.5–3.2` syllables (`tiếng`)/s (`12–15 CPS`, ceiling `17`, `hold≥0.30×syllables+0.5s` or `chars/14+0.5s`). Give VI `15–25%` longer holds or trim copy. Caveats use `hold≥chars÷CPS+0.5s` (`20` EN/`17` VI; Section 7).
- **Floors & clock:** Hold titles/KPIs/pills `≥1.2s` (`~0.5s` refocus+read); `0.85s` min synced captions (R25); max `5–7s`/cue. Start clock post-entrance (`1–2` EN/`2–3` VI→`1.2s`; `3–5` EN/`5–8` VI→`1.6–2.9s`; `6–7` EN/`8–10` VI→`2.6–3.5s`). Read key numbers twice silently (R20); check warning/caveat holds (R21, R22).

## 2. Four Genre Beat Sheets

`30s` baselines (scale via Section 1 for `15s`/`60s`). Fill `{PLACEHOLDERS}` only from user input or cited sources; never invent/reuse examples. Link only matching recipes; compose unrecipied items manually or defer.

### 2.1 Infrastructure Line (Metro / Expressway)
- **Hook (`0–3s`):** `{NUMBER} {UNIT} · {PROJECT}`: held dark aerial view (`<4s`, no transit); glowing trunk draws on + KPI headline (R01, R02, R20).
- **Context (`3–7s`):** `{ORIGIN}→{DESTINATION}` (`{COUNT}` lines): wide `{CITY}` view; trunk + staggered branches (R03; dim secondary lines manually).
- **Data (`7–20s`):** *Phasing (`7–12s`):* `{STAGE_A}: ~{DISTANCE} · {COUNT} {STATIONS}`: corridor neon route + riding chip (R02, R15, R27; manual station dots). *Schedule (`12–16s`):* `{DATE_A}→{DATE_B}` *(Expected)*: dimmed map + milestone timeline (filled past, one current, hollow future; R32). *Catchment (`16–20s`):* `{RADIUS}` around `{HUB}`: tilted close-up, pulsing rings (R08).
- **Caveat (`20–25s`):** `Planned ≠ Built` + `{RISK}`: monochrome map (R22); dashed proposed route (R23) vs. solid active corridor; caveat card (R21).
- **CTA (`25–30s`):** `Which {CORRIDOR} stop next?`: restore glow on manual wide pull-out (no recipe); follow/comment pills.

### 2.2 Airport + Access Roads
- **Hook (`0–3s`):** `{PROJECT} · {DATE}` *(Proposed)*: held dark macro view, glowing `{PROJECT}` perimeter, concentric pulses (R01, R05, R08; R26 descent only `≥4s`).
- **Context (`3–7s`):** `~{DISTANCE}` to `{CITY_CENTER} · {NUMBER} {UNIT}`: flight arcs + airport pin to `{CITY_CENTER}`; capacity KPI + photo card (R04, R14, R16, R20).
- **Data (`7–20s`):** *Demand (`7–12s`):* `{EXISTING_HUB}: {NUMBER} {UNIT}`: fly to `{EXISTING_HUB}` (R26 descent/orbit `≥4.5s`) + stacked capacity bar (R24). *Access (`12–16s`):* `{ACCESS_ROAD} · ~{DISTANCE}`: corridor neon route + riding chip (R02, R15; R27 `≥4s`). *Gaps (`16–20s`):* `{RING_ROAD} · {INCOMPLETE_STATUS}`: finished arcs cyan, gaps risk-red dashed + warning pill (R03, R23).
- **Caveat (`20–25s`):** `{FACTOR_A} · {FACTOR_B} · {FACTOR_C}`: monochrome map (R22); manual value drivers (legality, planning, progress) + caveat card (R21).
- **CTA (`25–30s`):** `Tracking {GATEWAY_AREA}?`: manual regional pull-out (no recipe); follow/comment prompt.

### 2.3 Ward / District Planning
- **Hook (`0–3s`):** `{WARD} · {NUMBER} {UNIT}` *(Target)*: held angled `{WARD}` translucent polygon, perimeter draw-on, KPI count-up (R05, R20).
- **Context (`3–7s`):** `{SOURCE} ({DATE}) · {AREA}`: site-plan decal (R12) or report card (R14), clipped photo region (R07), manual sub-units merging into `{WARD}`.
- **Data (`7–20s`):** *Structure (`7–13s`):* `{COUNT}` nodes · `{RIVER}`/`{HIGHWAY}`: cyan waterways, ground labels, staggered photo/amenity pins (R06, R10, R13, R16). *Zoning (`13–20s`):* `{SUBZONE_A}: {PERCENT}` vs. `{SUBZONE_B}`: split `{WARD}` along `{DIVIDER}`, clipped imagery + stacked share bars (R05, R07, R24).
- **Caveat (`20–25s`):** `{RISK}` + `{MITIGATION_REQ}`: monochrome map (R22); red risk zone (adapt R05); requirement + caveat card (R21).
- **CTA (`25–30s`):** `Next {CITY} ward to unpack?`: manual pull-out to `{WARD}` silhouette (no recipe) + comment prompt.

### 2.4 Comparing Two Projects
- **Hook (`0–3s`):** `{PROJECT_A} · {NUMBER} {UNIT}`: held dark terrain; glowing `{PROJECT_A}` silhouette, upright 3D label, two-tone headline (R01, R05, R11, R20).
- **Context (`3–7s`):** `{PROJECT_B} · {DATE}→{OUTCOME}`: flash-cut to `{PROJECT_B}` (R28) in benchmark hue; manual date range (`{DATE_A}–{DATE_B}`) + precedent outcome.
- **Data (`7–20s`):** *Scale (`7–13s`):* `{PROJECT_A}: {METRIC_A}` vs. `{PROJECT_B}: {METRIC_B}`: matched-scale map views + stacked proportion chart (R24). *Maturity (`13–20s`):* `{STAGE_A} · {STAGE_B} · {STAGE_C} · {STAGE_D}`: dimmed map + policy/approval/build/operation status rows on one shared stage grid (R33).
- **Caveat (`20–25s`):** `{UNKNOWN_ITEM}: Unannounced`: monochrome map (R22); unapproved stamp + caveat card (R21); manual dashed `?` cards.
- **CTA (`25–30s`):** `{PROJECT_A} vs. {PROJECT_B}?`: pair projects, manual question badge + bottom brand strip (R16).

## 3. 9:16 Layout & Platform UI Safe Areas

Fill `1080×1920px` (`0–1`) full-bleed with map imagery. Express overlays as fractions (`0–1`, paired with `1080×1920px`) inside safe bounds (R16, R20, R21, R25).

### Platform UI Dead Zones (`1080×1920px` & Frame Fractions)

Treat this table as **approximate, from third-party guides; check the platform's current template** for the intended placement before publishing. Use the conservative combined rectangle and lower-right notch below as the layout rule; apply stricter format-specific bounds where required.

Separate **strict/ad/dynamic-tag margins** (TikTok Shop/anchors, expanded captions, YouTube Related/Shopping tags, boosted Meta Reels) from **organic margins** (unboosted, short captions, no tags):

| Platform | Strict / Ad / Dynamic-Tag Dead Zones | Organic-Only Minimal | Citations |
|:---|:---|:---|:---|
| **TikTok** | Top `0.125`(`240px`); Bottom `0.344`(`660px`; `0.528`/`1,014px` download-card add-ons → `y≤0.472`/`906px`); Left `0.111`(`120px`); Right `0.111`(`120px`) upper + `0.278`(`300px`) rail below `y=0.438`(`840px`) | Top `0.056–0.078`(`108–150px`); Bottom `0.167–0.252`(`320–484px`); Left `0.041–0.056`(`44–60px`); Right `0.111–0.130`(`120–140px`) | [Socialync](https://www.socialync.io/tools/safe-zones/tiktok), [SuperCarousels](https://supercarousels.com/free-tools/tiktok-safe-zone), [Clear Cortex](https://clear-cortex.com/insights/tiktok-safe-zones), [TikTok Ads](https://ads.tiktok.com/resources/help/article/tiktok-interactive-add-on-download-card-ad-specifications?lang=en), [Ignite](https://www.ignitesocialmedia.com/content-creation/what-are-the-safe-zones-for-tiktoks-and-instagram-reels/), [Kapwing](https://www.kapwing.com/video-editor/tiktok/safe-zone) |
| **Instagram Reels** | Top `0.140`(`269px`); Bottom `0.350`(`672px`); Left `0.060`(`65px`); Right `0.060`(`65px`) + lower-right cluster (`0.111–0.139`/`120–150px` organic; `0.210×0.400`/`227×768px` Meta cutout) | Top `0.060–0.130`(`115–250px`); Bottom `0.167–0.219`(`320–420px`); Left `0.060`(`65px`); Right `0.111–0.139`(`120–150px`) | [Hootsuite](https://blog.hootsuite.com/social-media-image-sizes-guide/), [Billo](https://billo.app/blog/meta-ads-safe-zones/), [Exemplary](https://exemplary.ai/instagram-reels-size), [AdMakeAI](https://admakeai.com/blog/instagram-reel-size), [SocialNewsDesk](https://www.socialnewsdesk.com/blog/attention-instagram-creators-updated-image-and-video-dimensions-for-2025/) |
| **YouTube Shorts** | Top `0.150`(`288px`); Bottom `0.350`(`672px`; Subscribe, title, Related/Shopping tags); Left `0.044`(`48px`); Right `0.178`(`192px`; `0.778×0.500`/`840×960px` core) | Top `0.073–0.150`(`140–288px`); Bottom `0.167–0.219`(`320–420px`; `≥0.260`/`500+px` tags); Left `0.044`(`48px`); Right `0.111–0.139`(`120–150px`) | [Google Ads](https://support.google.com/google-ads/answer/13547298?hl=en), [Socialync](https://www.socialync.io/tools/safe-zones/youtube-shorts), [Revid](https://www.revid.ai/youtube-shorts-safe-zone), [Sprout Social](https://sproutsocial.com/insights/social-media-video-specs-guide/) |

Instagram crops covers to **3:4 grids** (`y:0.125–0.875`/`240–1680px`, `1080×1440px`) and **4:5 feeds** (`y:0.148–0.852`/`285–1635px`, `1080×1350px`).

### Conservative Combined Safe Area & Zones

- **Combined margins:** Top `0.150`(`288px`), Bottom `0.350`(`672px`, `y≤0.650`/`1248px`), Left `0.111`(`120px`), Right `0.178`(`192px`), plus **lower-right notch** (`x>0.722`/`780px` below `y=0.438`/`840px`, `0.278`/`300px` wide). **Excludes TikTok download-card add-on ads** (require format-specific `0.528`/`1,014px` bottom, `y≤0.472`/`906px`).
- **Safe rectangles:** Primary `x:0.111–0.822, y:0.150–0.650` (`0.711×0.500`, `768×960px`, `x:120–888, y:288–1248px`); centered text column `x:0.178–0.822, y:0.150–0.650` (`0.644×0.500`, `696×960px`, `x:192–888, y:288–1248px`).
- **Organic exception:** Only unboosted posts with zero Shop/anchor/Related tags may put secondary map labels to `y=0.750`(`1440px`, `0.250`/`480px` bottom); never titles, KPIs, caveats, captions.
- **Title Zone (`y:0.150–0.266`/`288–510px`, `x:0.178–0.822`/`192–888px`):** Kicker, headline/KPI, 1-line subtitle over dark top scrim (R20).
- **Map Focus Zone (`y:0.250–0.563`/`480–1080px`, `0.625`/`1200px` uncaptioned; `x:0.111–0.822`/`120–888px`, `x≤0.722`/`780px` below `y=0.438`/`840px`):** Hero polygon, corridor, pins, charts, photo cards (R05, R13, R14, R16, R24).
- **Caption Zone (`y:0.552–0.650`/`1060–1248px`, `x:0.178–0.822`/`192–888px`, `x≤0.722`/`780px` right):** `1–2` line captions, caveat card, brand strip, CTA pills (`≥0.013`/`24px` below map pills; R16, R21, R25).
- **Micro-Attribution (`y:0.154–0.167`/`296–320px` or `y:0.633–0.648`/`1216–1244px`, `x:0.119–0.704`/`128–760px`):** Safe-bound credit; never `y>0.938`(`1800px`).

## 4. Typography Hierarchy (`1080×1920px`)

| Tier | Size | Style & Placement | Cap (EN/VI) |
|:---|:---|:---|:---|
| **1. Headline** | `64–88px` (kicker `24–30px`, `+8–12%` tracking) | ExtraBold/Black(`800–900`) geometric sans; uppercase/title; `1.05–1.15×` leading; screen-locked (R20) | `3–5w`/`5–8 syl` |
| **2. Number (KPI)** | `84–120px` | ExtraBold/Black tabular lining numerals; accent hue; screen-locked (R20) | `1` KPI/beat |
| **3. Unit / Spec** | `28–40px` (`35–45%` KPI) | SemiBold `#FFFFFF`, beside/below KPI; separate with `·` | `≤6w`/`≤10 syl` |
| **4. Map Label** | `26–34px` pill / `34–48px` ground | Bold `#FFFFFF`, dark capsule (`80–90%` opaque, `1px` border, stem; R14, R15); flat ground/upright 3D with halo (R10, R11) | `2–4w`/`2–5 syl` |
| **5. Caption** | `34–44px` | SemiBold–Bold(`600–700`) sans; `1.25–1.35×` leading; `≤2` lines; `≤26–30` chars/line (R25) | `3–7w`/`5–10 syl` |

- **Two-tone rule:** Pair `#FFFFFF` structure words with **one** semantic accent on focal numeral/trigger (`[Accent: {NUMBER}] [White: {UNIT}]`; `[White: {STAGE}] [Accent: {STATUS}]`; R20). Max two title colors; tint only active word in karaoke captions.
- **Contrast & Vietnamese:** Enforce `≥4.5:1` (`≥7:1` small VI diacritics). Use manual black top scrim (`0–0.28`/`0–28%`/`~0–538px` at `1080×1920px`; no recipe) behind unboxed titles, `#0E1116`(`85%`) pills, dark box (R25) or `2–3px` outline+shadow captions. Forbid Thin/Light weights, heavy glow `<32px` (smears `ễ, ậ, ữ`), bare thin italic prose over streets.

## 5. Semantic Colour Roles, Palettes & Dark-Satellite Grading

Lock one hue per role per video; never color a neutral project/road red when red marks risk, overload, or gaps (R02, R03, R06).

| Role | Palette A — Amber Corridor *(Transit/Airport)* | Palette B — Emerald Civic *(Ward/Flood)* | Palette C — Coastal Benchmark *(Comparison)* |
|:---|:---|:---|:---|
| **Project** | `#F59E0B` | `#14B8A6` | `#FACC15` *(Subject A)* |
| **Rail** | `#C084FC` | `#A855F7` | `#E879F9` |
| **Road** | `#38BDF8` | `#60A5FA` | `#3B82F6` |
| **Airport** | `#FDE047` | `#F59E0B` | `#FB923C` |
| **Water** | `#0284C7` | `#22D3EE` | `#06B6D4` |
| **Risk / Negative** | `#EF4444` | `#F43F5E` | `#FB7185` |
| **Positive** | `#2DD4BF` | `#4ADE80` | `#2DD4BF` *(Benchmark B)* |
| **Inactive** | `#71717A` | `#64748B` | `#78716C` |
| **UI Card** | `#0E1218` | `#10151A` | `#121419` |
| **Primary Text** | `#FFFFFF` | `#FFFFFF` | `#FFFFFF` |

Dim secondary routes in `≥4`-branch networks so active corridors lead.

### Dark-Satellite Grading & Stack

- **Dynamic grading:** Dim satellite `40–55%` (R01: darkness + post effects) and cut saturation `35–50%` separately (adapt R22; R01 omits saturation); lighten darkness `25–35%` on fast fly-ins; deepen `60–70%` + manual blur behind charts/timelines; drop map saturation to `0%` (monochrome) on stalled/Caveat beats while warnings stay vivid (R22).
- **Scrim & stack:** Apply vignette (R01) + manual black top scrim (`0–0.28`/`0–28%`/`~0–538px` at `1080×1920px`; no recipe). Stack bottom-to-top: graded satellite → scrim/vignette → translucent fills (`15–35%`, streets visible; R05) → glowing strokes (bloom, saturated stroke, bright core; R02) → world pins/pills → screen text/cards/captions → safe credits.

## 6. Motion Grammar

E1 line effects: use `catalog_list` kind `line-style`, then `applyLineStyle` (R29/R30). A bright base border, draw-on reveal and moving highlight are independent. Use `setLayerAnimationKey` for a sourced status colour transition (R31); colour must not imply an unverified legal or construction status. A traveller `distanceLabel` is computed from the authored route and journey progress, not a verified road distance: identify manual/proposed geometry as illustrative.

**Conditional two-phase rhythm:** non-caveat beats **`≥4.0s`** run camera transit (`1.5–3.0s`) then hold/ultra-slow drift (`2.5–6.0s`). Beats **`<4.0s`** (`15s` Hook/Context/CTA, `30s` Hook, short Data sub-beats) skip transit (hold/straight cut), preserving Section 1 floors. **Exempt Caveat beats and held disclaimer/caveat cards from transit** (any length): camera holds, map desaturates/dims while card enters (`0.2–0.3s`/cut), reading clock starts post-entrance (`entrance+hold` fits `3.5s`/`5s`). Freeze/dim behind timelines/charts; avoid nonstop aggressive motion.

| Element | Entrance | Duration | Hold / Behavior |
|:---|:---|:---|:---|
| **Headline** | Rise+fade (**one** style/video) | `0.25–0.40s` | Hold `≥1.2s` (Section 1); fade out. |
| **Primary KPI** | Tabular count-up (R20) | `0.6–1.2s` | Hold `≥1.5s` post-settle. |
| **Route** | Camera-synced draw-on (R02, R03, R04) | `1.5–3.5s` | Leading dot or riding chip (R15). |
| **Region** | Perimeter draw-on + fill fade (R05) | `1.0–2.0s`+`0.4–0.6s` | Perimeter holds as data swaps. |
| **Map Pin/Pill** | Ground dot+stem+capsule pop (R08, R14, R16) | `0.25–0.35s` | Exit old pills before next. |
| **Caveat Stamp** | Stamp + parallel desaturation (R21, R22) | `0.2–0.3s` card or cut (`0.4–0.6s` desat; `≤0.3s` `15s`). Cut to a static stamp if the built-in reveal would use up reading time. | Camera holds. Start the reading hold once the card and any stamp have settled (EN `4.0–4.5s`/VI `4.3–4.5s` in a `5s` beat; EN `2.8–3.2s`/VI `3.1–3.2s` in a `3.5s` beat). |
| **Caption** | Cut or live word-tint (R25) | `0–0.1s` | No slow slides/bounces. |

- **Density:** Reveal `≤2–3` elements at once; cap `≤3` pills/cluster. Stagger chain labels `0.4–0.8s`; stagger stacked chart rows (R24) or manual milestones/criteria `1.5–2.5s`.
- **Camera & transitions:** On `≥4.0s` non-caveat beats: macro descent `1.5–3.5s` (hold `≥2.5s`; R26); corridor follow `1.5–4.5s` (R27); push-in `1.5–2.5s`; close-up orbit `4.0–7.0s` at tight zoom, `35–55°` tilt (R26; never country-scale/chained). Distant jumps: manual wide pull, pan, descend. Prefer cuts/continuous moves; cap white flashes (R28) or manual cloud wipes `≤1–2`/video.

## 7. Truthfulness Rules

1. **Source-only facts:** Take all figures, dates, distances, budgets, capacities, populations, rankings, and legal status solely from user input or cited sources. Never invent, extrapolate, round up, or reuse template/recipe figures; ask/omit when absent.
2. **Label projections:** Tag unbuilt/unapproved/target values `"Proposed"`/`"Expected"`/`"Target"` (EN) or `"Đề xuất"`/`"Dự kiến"`/`"Mục tiêu"` (VI); prefix estimates with `~`. Separate planned (dashed lines, hollow nodes, desaturated) from active (solid strokes, filled nodes; R22, R23).
   - **Count-up (R20):** Intermediate numbers are animation only. Keep the exact sourced final figure, its precision and units, and the applicable projection tag and source visible during the final hold. Keep the tag and source visible during the count too. Use a settled frame for published screenshots, thumbnails and factual comparisons. Mark any mid-count QA still as animation in progress.
3. **Mandatory caveat card:** Require on real-estate, land-value, infrastructure-investment, and planning explainers; camera holds (no transit) while map dims/desaturates and card enters (`0.2–0.3s`/cut; R21, R22). Start clock post-entrance (`hold≥chars÷CPS+0.5s`; `20` EN/`17` VI, spaces/punctuation counted); trim copy or extend beat so `entrance+hold` fits:
   - **VI standard (`64` chars→`4.26s`; `0.2–0.3s`+`4.3–4.5s` hold→`4.5–4.8s` in `5s` beat):** `"LƯU Ý: Nguồn công bố, có thể thay đổi; không phải tư vấn đầu tư."`
   - **EN standard (`70` chars→`4.00s`; `0.2–0.3s`+`4.0–4.5s` hold→`4.2–4.8s` in `5s` beat):** `"NOTE: Cited public data only; plans may change; not investment advice."`
   - **Condensed `15s` (`3.5s` beat; `0.2–0.3s`/cut):** VI (`43` chars→`3.03s`, hold `3.1–3.2s`→`3.1–3.5s`) `"LƯU Ý: Tham khảo; không phải tư vấn đầu tư."` / EN (`44` chars→`2.70s`, hold `2.8–3.2s`→`2.8–3.5s`) `"NOTE: Reference only; not investment advice."`
4. **Geometry integrity:** Never freehand parcel, ward, or station borders. Draw closed polygons only from verified user/authoritative geometry (R05); else place a center pin or schematic labeled `"Illustrative alignment & boundaries"` / `"Hướng tuyến & ranh giới mang tính minh họa"` (R08, R23). Preserve full national geography on country views.
5. **Credit imagery & map sources:** Keep legible credits inside safe bounds while imagery appears; repeat URLs in post description:
   - **Pamcut basemap — Mapbox:** Preserve the Mapbox logo and credit `© Mapbox © OpenStreetMap`; for a satellite style, also include **Mapbox's imagery credit as shown in the editor** ([Attribution](https://docs.mapbox.com/help/dive-deeper/attribution/)).
   - **User-supplied imagery only:** Add the following source credits only when the user supplies imagery from that source; they are not alternative credits for Pamcut's basemap. Match the wording to the actual asset and its terms.
     - **Esri / Maxar:** Use the asset's listed providers, for example `Satellite imagery: Esri, Maxar, Earthstar Geographics` only if all three are credited for that asset ([Terms](https://www.esri.com/en-us/legal/terms/web-site-service)).
     - **Copernicus Sentinel-2:** For modified imagery, use `Contains modified Copernicus Sentinel data {YEAR}` with the actual source year ([FAQ](https://documentation.dataspace.copernicus.eu/FAQ.html)).
     - **Google Maps / Earth:** Preserve the supplied imagery's displayed attribution and verify that the intended use is permitted ([Geo Guidelines](https://www.google.com/permissions/geoguidelines/)).
   - Have the owner confirm the legal wording before publishing.

## 8. QA Checklist

Pass both gates before shipping; stills never prove smooth motion. Cross-check `recipes` preview notes (R02, R05, R15, R20–R22, R25–R28).

### Gate A — Beat-Start & Mid-Beat Stills

Check stills at beat starts/peaks at `30` fps (`15s`: `1, 3.5, 7, 11.5, 14s` → frames `[30,105,210,345,420]`; `30s`: `1, 5, 11, 19, 23, 28s` → frames `[30,150,330,570,690,840]`; `60s`: every beat start, cutaway, Caveat, CTA):

- **Safe zone:** Titles, KPIs, pills, legends, caveats, captions, credits fit inside `x:0.111–0.822, y:0.150–0.650` (`x:120–888, y:288–1248px`), clear of lower-right notch (`x>0.722`/`780px` below `y=0.438`/`840px`); TikTok download-card add-ons need `y≤0.472`/`906px` bottom instead.
- **Zero collisions:** No overlap across headlines, capsules, stems, glowing strokes, captions.
- **Phone legibility (`~360px`):** Crisp VI diacritics, `≥4.5:1` contrast over satellite, no thin bare text on streets.
- **Grading & color:** Terrain recognizable; glow never washes out roads or fuses lines; semantic palette holds.
- **Truthfulness & credits:** Check settled KPI frames against their sources, including units and projection tags. Keep the caveat card, schematic disclaimer and credits inside safe bounds.

### Gate B — Motion & Playback (Required)

Watch full export and step frames across cuts/reveals:

- **Camera pacing:** Non-caveat beats `≥4.0s` run `1.5–3.0s` transits (`≤4.5s` on `≥7s` Data beats), settle `≥2.5s`; beats `<4.0s` use cuts/hold-only; Caveat beats/held disclaimer cards skip transit (camera holds while map desaturates/dims); no speed spikes, horizon glitches, dizzying drift.
- **In-frame travel:** Routes, moving markers, polygons stay inside Map Focus Zone while narrated.
- **Anchor stability:** World-anchored pins, pills, boundaries track smoothly without jitter, lag, pop-outs.
- **Reading & sync:** KPIs hold `≥1.5s` post-count; titles/callouts hold `≥1.2s` post-entrance; caveats fit `0.2–0.3s`/cut entrance + post-entrance `hold≥chars÷CPS+0.5s` (`20` EN/`17` VI) in beat (`5s`/`3.5s`); captions obey `≤17 CPS` (VI)/`≤20 CPS` (EN); zero `1–2` frame flashes.
- **Clean state shifts:** Caveat desaturation, cutaways, layer exits align to beat boundaries with no orphan graphics.
