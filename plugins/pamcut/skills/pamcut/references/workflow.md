Pamcut workflow for agents
1. Read topic "routing" first: it picks who the video is for and what kind it is, and names the playbook topic ("playbook-<audience>") with that audience's defaults, questions and beat sheets. Then ask the user for what the request leaves out: the places (in order for a route), the aspect ratio (catalog_list kind aspect-ratio; 9:16 vertical, 16:9 horizontal, 1:1 square), the length and the look (map style, mood, language). Topic "style" has defaults for what they leave open. A built-in explainer template (topic "social-explainer", Section 0) already fixes the frame, length and look: ask only for the facts it requires.
   reference_get (topic "units", "limits", "document-schema" + part, "operations", "style", "recipes"; also "social-explainer" for social/explainer videos) to learn the current schema and the document_patch operations before writing.
   catalog_list gives the ids a field accepts (map styles, transitions, fonts, audio, voices, presets, templates...); topic "catalog" says which kind feeds which field.
2. projects_create for a new project (recipe and aspectRatio, or templateId + values for a whole-project template), or projects_get / projects_list for an existing one.
3. document_get with sections (or layerIds / layerTypes) to read only what you need. Note the revision.
4. document_patch with baseRevision set to the revision you last read. On REVISION_CONFLICT, read again and retry.
   Routes: places_search, then pass the place ids (or [lng, lat] waypoints) to addRoute. Regions: regions_search {q, dataset, level?}, then pass the regionId (and the revision, when the result has one) to addRegion; places_search takes {query, near?}, not q. Templates: catalog_list (builtin-template or gallery-template), then projects_create for a whole-project template (builtin-template scope "project") or insertTemplate for a scene (scope "layers"); fill required inputs only with the user's facts.
   Media: assets_create_upload + PUT + assets_complete, assets_import_url or assets_import_catalog, then addMedia (topic "assets"). Unplaced assets still use storage quota: assets_list, then assets_delete the ones you will not use.
   Voice-over: narration_voices, addNarration, narration_generate, then place camera moves and text by the sentence times it returns (topic "narration").
   dryRun first when unsure: it saves nothing but still calls providers and counts against the user's place and region quota.
   Read result.warnings after each patch: PC-TEXT-001 (text may overflow its box) and PC-TEXT-002 (low text contrast) need a fix; PATCH_INVALID is explained in topic "operations" (Common validation errors).
If the previews_create tool is available:
5. previews_create to render a contact sheet of the saved revision (up to 6 frames; without frames the server picks the first frame, the middle of each camera move, each journey stop and the last frame; pass one frame to see it at full size). Look at the image yourself before the user does:
   - Text: every title, label and caption is readable, inside the frame, not cut off or overflowing its box, not covered by another layer or by the captions.
   - Geography: the route, the markers and the region are inside the frame at the moment they matter, the camera is not on empty sea or a blank area, the route goes to the right places in the right order.
   - Look: the map style, colours, aspect ratio and language match what the user asked for; nothing pops in or out without reason.

   For a 30 s explainer video, request frames [30,150,330,570,690,840] with previews_create and check:

   - Text is inside the platform safe area from the social-explainer topic.
   - Labels are not overlapping.
   - The glow is not hiding terrain.
   - The caveat card is readable.

   Stills cannot prove smooth motion: tell the user to watch the export.
   Fix what is wrong with document_patch and preview again (one preview at a time, 60 a day). Then give the user the image link and the editorUrl so they can open the result in the editor.
If it is not:
5. Give the user the editorUrl so they can open the result in the editor, with a few lines on what you made (places, length, style, camera moves).

   For an explainer video, ask the user to check:

   - Text is inside the platform safe area from the social-explainer topic.
   - Labels are not overlapping.
   - The glow is not hiding terrain.
   - The caveat card is readable.

   Frames you inspect cannot prove smooth motion: ask the user to watch the export and check that motion is smooth.
6. Ask for feedback and apply it with document_patch from the latest revision; change the layers you have (updateLayer, retimeLayer) instead of rebuilding the project.
7. The server does not export video. When the user is happy, remind them to open the editorUrl and press Export ("Xuất video") in the editor. For footage recorded at 29.97 or 59.94 fps (DJI drones, phones), suggest picking that export rate.
Units: 30 fps, seconds x 30 = frames, coordinates are [lng, lat], zoom 0-20, pitch 0-85 (see topic "units").
