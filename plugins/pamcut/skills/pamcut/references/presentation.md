# Native presentation components

Requires editor 0.1.3 or newer. Query catalog metadata and focused `document-schema` layer parts before authoring. These are editable native layers; never render a screenshot of text/data to replace the controls. Only use the user's supplied facts, stages, dates and quantities. A visual treatment is not evidence that a proposal is approved.

## Infographics and shapes

Use `addLayer` type infographic with a content kind of milestones, status-rows or checklist (recipes R32, R33, R34), or `addEffectPreset` infographic-milestones, infographic-status-rows or infographic-checklist. Read part=layer:infographic for required typography, colors and item fields. Items/stages have stable unique IDs; retain them while editing/reordering. Milestone states are a completed prefix, at most one current stage, then planned stages. Status rows share the same stage grid; fractional stage progress is supported. An unchecked checklist item must not become checked merely to fill the composition.

Progress and reveal use source time, including trim/split offsets. Author a clear final state and animate progress instead of repeatedly replacing content. Use a native shape rectangle with a black-to-transparent paint for a scrim (preset shape-scrim, recipe R35), ellipse/path for an encircling annotation (preset shape-handdrawn-circle with drawProgress keys, recipe R36). A screen shape stays on screen; geographic encircling uses route geometry and must be labelled illustrative if it is not a sourced boundary. Paths use fixed points, not per-frame random jitter.

## Quantitative charts

Create or reuse a dataset and call `addChartLayer` with kind waffle, gauge or pictogram (recipe R37). Use exactly one numeric series and the intended aggregate. State the denominator/capacity explicitly in `settings`: waffle rows/columns/total, gauge min/max, or pictogram rows/columns/unitsPerIcon. Missing capacity fails with CHART_SETTINGS_REQUIRED; gauge max not above min, more than 400 cells, a pictogram population over 1e12 or settings for another kind fail with CHART_SETTINGS_INVALID. Never invent a population or treat missing data as zero. Geometry clamps to capacity but the value label retains the true number and an overflow/underflow indicator. Partial final cells/icons represent fractions.

Bar thresholds use the chart's actual value units and axis, including horizontal and stacked bars. Add stable threshold IDs, values, optional labels, colors and stroke widths through updateLayer (pass your own `id` to addChartLayer so the same patch can reference it; recipe R38). A threshold outside the data range must remain visible. Do not carry active thresholds into unsupported chart families.

## Report and caution sequence

Import a report image supplied by the user; add it as an image layer and apply presentationPresetId document-report, which sets screen placement (recipe R39). Its document viewport fits image width and scrolls through only the overflow. Highlight rectangles are normalized to the original image, not to the visible crop; intervals use source frames `[startFrame,endFrame)`. Image and highlights must move and clip together. A short image has no negative scroll distance. This workflow does not parse PDFs or invent OCR text.

Use textStyle.stamp for a single/double border and whole-block impact, with textReveal stamp (recipe R40). The stamp delayFrames/durationFrames control the same text-and-frame transform; impact, delay and duration only apply while textReveal is stamp. Without this configuration, legacy stamp behavior remains supported. Keep the full frame and overshoot inside the composition; use an explicit caution such as “MINH HỌA — CHƯA PHÊ DUYỆT” only when it accurately reflects the user's context. Dark caution cards reuse the existing text background.

An image callout can use photoFrame polaroid (presentationPresetId polaroid, recipe R41); a callout without imageAssetId fails with PRESENTATION_PRESET_INVALID. Its card tilts while the connector's geographic anchor stays fixed. The polaroid draws its own white frame, so callout style, shape, decoration and accent colour do not apply while photoFrame is set. Preserve the user's image asset, caption and target. Do not create an asset-dependent preset with a fake asset ID; attach the treatment after importing the actual image.

## Transitions and captions

Use camera cutTransition clouds or iris on a cut key when the complete outgoing/incoming scene, including text overlays, must transition (recipe R42). A map-style transition only changes the basemap; it cannot hide overlays. Check endpoints and the fully covered midpoint before accepting a cut.

Query catalog_list kind=caption-preset, then call `applyPreset {layerIds,captionPresetId}` on a narration layer (recipe R43). The preset changes only caption appearance and mode (karaoke, active word or two-line reveal); it never retimes words or segments, and preserves voice, generated audio, script and segments. The text-style preset `caption` is a different catalog: it styles a text layer, not narration captions. Confirm Vietnamese wrapping, active-word timing and safe areas against the actual narration.

## Review boundaries

Review exact reveal/impact boundaries, integer and fractional frames, reverse seeks, and saved/reopened projects. Use source-time behavior after trim and split. Build fixtures through dryRun then save; inspect preview and decoded MP4 from the same revision. Production and owner acceptance are separate from local tests.

Two static map captures may be arranged side by side as images. Two independently animated map viewports are not supported by this phase; do not advertise a static cutout as a second live camera.
