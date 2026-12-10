---
name: pamcut
description: Make and edit Pamcut map videos through the Pamcut MCP server - routes and journeys between places, highlighted countries and provinces, markers and titles, camera moves, map styles, music, narration scripts and captions. It first works out who the video is for (real estate, content creators, planning and public works, marketing and presentations, news, education, personal stories) and what kind of video it is, then follows a playbook learned from viral map videos. Use when the user asks for a map video, an animated travel route, a project location or amenities video, a geography or history explainer, a storm or event map, a data or network map, a wedding or trip map, or a change to an existing Pamcut project.
---

# Pamcut map videos

Pamcut is a map-video editor. Its MCP tools let you create a project, edit its document (layers, camera, map look,
narration), check the result and give the user a link to open it in the editor, where they watch it and export the video.

## When to use

- The user wants a video that shows places on a map: a trip or delivery route, a journey between cities, a property or
  shop location, a country, province or district highlight, data on a map.
- The user wants to change a Pamcut project they already have (they name it or paste its editor link).

## Connect Pamcut first

The Pamcut plugin adds the Pamcut connector (`https://app.pamcut.com/api/mcp/directory`); every Pamcut video is made
through its tools.

- **The tools are available** (`projects_list`, `document_patch` and the rest): go on with the workflow.
- **The tools are missing or ask for sign-in:** the user has not connected their Pamcut account yet. Ask them to
  connect it: in Claude Code, type `/mcp`, choose `plugin:pamcut:pamcut`, then Authenticate; on claude.ai, connect
  Pamcut when Claude asks. A Pamcut page opens in the browser; they sign in and choose Allow. Then continue.
- **Pamcut refuses a write with `INSUFFICIENT_SCOPE`:** the user allowed read-only access ("Chỉ đọc"). They
  disconnect the agent at https://app.pamcut.com/settings/mcp and sign in again with "Đọc và sửa" (read and write).
- **Never make the video another way.** Do not render frames or a video yourself (FFmpeg, HTML, canvas, a video
  library), write a project file by hand or send map screenshots instead. When Pamcut cannot be reached or a call
  stays blocked, tell the user what is blocking it and what they can do, then wait.

## Workflow

1. **Route, then ask for what is missing.** Read [references/routing.md](references/routing.md) first: from the purpose, subject, channel and voice of the
   request it picks one audience (real estate, creator, planning, marketing, news, education, story) and one kind of
   video, and names the playbook to read (`playbook-<audience>`, cards in `viral-patterns`). Say your reading in one
   line. The playbook lists what to ask for and the defaults for that audience. If the request does not say them, ask in one short message for: the places (in order
   for a route), the aspect ratio (9:16 for phone stories and short videos, 16:9 for YouTube and screens, 1:1 for
   feeds), the length in seconds, and the look (map style, mood, language of the text and the voice). Use the defaults
   in [references/style.md](references/style.md) only for what the user leaves open. For social explainer videos, read
   [references/social-explainer.md](references/social-explainer.md) first: a built-in
   explainer template fixes the frame (9:16), the length and the look, so ask only for the facts it requires.
2. **Learn the current schema.** Read [references/workflow.md](references/workflow.md), [references/operations.md](references/operations.md), [references/style.md](references/style.md) and [references/recipes.md](references/recipes.md) (also [references/social-explainer.md](references/social-explainer.md) for social/explainer videos); `catalog_list` for every
   id you write (map styles, transitions, fonts, voices, effect presets, templates). Never invent an id.
3. **Create or open the project.** `projects_create` with a `recipe` (blank, location, journey, region, data-showcase)
   or a `templateId`, and the `aspectRatio`; or `projects_list` / `projects_get`. Note the revision.
4. **Build it with `document_patch`**, sending the `baseRevision` you last read. Use `dryRun: true` when you are not
   sure an operation is right: it validates without saving. A good order: map look, routes (`places_search`, then
   `addRoute`), regions (`regions_search`, then `addRegion`), markers and titles, camera, then music or narration.
   Times are frames at 30 fps (see [references/units.md](references/units.md)).
If the previews_create tool is available:
5. **Check, then show.** `previews_create` renders a contact sheet of the saved revision. Look at it yourself with the
   checklist in [references/workflow.md](references/workflow.md), fix what is wrong, then send the user the image link
   and the `editorUrl`, with one line on what you made.
If it is not:
5. **Show.** Give the user the `editorUrl` and say in a few lines what you made (places, length, style, camera moves),
   so they know what to look for.
6. **Take feedback.** Apply each change with `document_patch` from the latest revision. If the user edited the project
   in the editor meanwhile, you get `REVISION_CONFLICT`: read it again and reapply your change.
7. **Export in the editor.** The server does not export video. When the user is happy, remind them to open the
   `editorUrl` and press Export ("Xuất video") in the editor. The export dialog offers 24, 29.97, 30, 59.94 and
   60 fps; when the main footage was recorded at 29.97 or 59.94 (most DJI drones and phones), suggest exporting at
   that rate so every source frame shows exactly once (see [references/units.md](references/units.md)).

## References

- [references/routing.md](references/routing.md): read first; who the video is for, what kind it is, which playbook to follow.
- Audience playbooks, each with defaults, what to ask, beat sheets and truthfulness rules:
  [estate](references/playbook-estate.md), [creator](references/playbook-creator.md),
  [planning](references/playbook-planning.md), [marketing](references/playbook-marketing.md),
  [news](references/playbook-news.md), [education](references/playbook-education.md),
  [story](references/playbook-story.md).
- [references/viral-patterns.md](references/viral-patterns.md): editing techniques (V01-V24) learned from 268 viral map videos.
- [references/workflow.md](references/workflow.md): the order of tool calls and how to check a result.
- [references/style.md](references/style.md): pacing, camera moves, map styles and effects for a good-looking map video.
- [references/units.md](references/units.md): seconds to frames, coordinates and camera ranges.
- [references/catalog.md](references/catalog.md): which `catalog_list` kind feeds which document field.
- [references/operations.md](references/operations.md): every `document_patch` operation with an example, error codes,
  common validation errors and warnings.
- Save project templates, choose a licence and check moderation status. [Community templates](references/templates.md)
- [references/assets.md](references/assets.md): uploading, importing, placing and deleting media.
- [references/narration.md](references/narration.md): voice-over scripts, voices, captions and timing to the voice.
- [references/recipes.md](references/recipes.md): `document_patch` recipes for existing editor effects.
- [references/animation.md](references/animation.md): line highlights, colour/numeric keyframes and traveller distance labels.
- [references/spatial-media.md](references/spatial-media.md): floating pins, tilted rings, ground logos, upright titles and model icons.
- [references/social-explainer.md](references/social-explainer.md): planning a social explainer video.

Spatial media: [references/spatial-media.md](references/spatial-media.md) describes floating pins, metric tilted rings, ground logos, upright text and catalog models. These require editor 0.1.2 or newer; query catalog metadata before using a preset.

- [references/presentation.md](references/presentation.md): native infographic, chart, report, stamp, transition and caption components (editor 0.1.3+).
- [references/tracking.md](references/tracking.md): glowing outlines, logos and labels glued to footage with a planar track the user made in the editor (editor 0.1.5+), and parallax-correct outlines, upright text, logos and labels at real coordinates with an imported 3D camera track (editor 0.1.7+).
- [references/limits.md](references/limits.md): the numeric limits a document must stay within (frames, layers,
  text lengths, dataset sizes).
