---
name: davinci-fusion
description: Use when building or repairing Fusion node graphs, editable motion graphics, text shading, animation, alpha, or compositing in DaVinci Resolve.
metadata:
  version: '0.1.3'
---

# Fusion construction and compositing

Build the smallest editable composition that provides the requested controls. Reuse native nodes, existing templates and supplied example graphs. A static graphic can use an appropriate asset; do not force a Fusion build solely because this skill is loaded. For reference interpretation and title design, use [davinci-titles](../davinci-titles/SKILL.md) when available; the construction safeguards below apply independently.

For the broader project workflow, consult [workflow contract](../../docs/workflow-contract.md) when available. The safeguards here apply when this folder is installed alone.

## Before changing graphics

- Inspect the current project, timeline, frame rate, resolution, existing graphics, subtitle tracks, and latest manual edits. Save a milestone and snapshot affected clip positions, sources, properties, fades, enabled states, and subtitle cues.
- Establish the requested text, hierarchy, display duration, and delivery size from the brief. Confirm identities and exact quotations; use approved placeholders such as `Jane Doe · [Student year]` rather than inventing missing details.
- Inspect available tool/API documentation before constructing or modifying nodes. Use the native UI when a required control is unavailable through scripting; do not invent an API or silently substitute a different effect.

## Construct and connect

- Inspect actual node types, connections and supported input IDs before setting values. A successful assignment to an unknown or inactive input does not establish a working effect; read it back and inspect the image.
- When locking a composition or opening an undo group, ensure exception cleanup unlocks/closes it and inspect partial nodes before retrying. For animation, set/read keys on the actual connected modifier (such as a BezierSpline), not an input proxy assumed to expose the same methods.
- Keep text, shading, shadow/backing and animation controls editable and named by purpose. Reuse a proven graph for related instances while preserving each instance's text, placement and duration. Avoid repeated script copies tied to version names; separate per-project content from the shared construction.
- Check merge order, foreground/background inputs, alpha and premultiplication when adding blur, shadows or transparency. Inspect over both bright and dark footage for halos, clipped effect bounds or an unexpected full-frame plate.
- Preserve composition frame bounds and map animation keys to the item's actual local time. Verify entrance, hold and exit at playback speed; a fully visible middle frame does not prove a fade or animation works.
- Change spoken captions only within the requested scope: duplicated wording for a duplicate-removal request, or the visible interval for an explicit caption-free card request. A disabled card does not hide its spoken caption. Retain readable cue remainders and a full transcript; do not create brief flashes or delete speech/audio. A card alone is not a reason to hide captions.
- A native Color FX or adjustment-layer request requires that native effect at its intended scope. A Fusion/raster substitute is not equivalent; use the installed API or UI and verify it exists once.

## Verify the actual result

1. Read back composition text, font, layout, duration, placement, and fades. Compare against the pre-edit snapshot; changes outside the requested graphic and caption intervals need investigation.
2. Inspect actual Resolve viewer frames at the target resolution: full title, animation boundaries, intro/outro fades, and lower-third/subtitle overlaps. Inspect rendered frames when an export is authorized or a current matching render exists. A generated design preview alone is insufficient; a saved-edit-only request does not require a new render.
3. Check glyphs, wrapping, edge clipping, contrast, alpha, background extent, and screen time. When exporting, recheck caption clearance in the final encoded output, where subtitle placement may differ from the viewer. Otherwise report encoded-output checks deferred.
4. Save the project milestone and report changed graphics, intentional caption removals, and review limits. A typography-only request does not authorize an unrequested re-export or changes to picture/audio.

If scripting or the UI stops responding, inspect the current state before retrying. Do not repeatedly add compositions or overwrite the timeline on an uncertain result.

## Animated grain backgrounds and overlays

- ProRes 4444 alpha `.mov` loops may be ignored (rendered opaque) by Resolve; use RGBA PNG sequences instead, imported as one clip.
- Sequences import at timeline fps; retime each timeline item with `SetSpeed({"Percentage":25.0})`, `RETIME_NEAREST`, then `SetEnd` to the wanted length.
- Real film grain is a static base texture plus fine per-frame noise (fine plus very soft low-frequency noise, luminance only). Do not translate or shift the texture between frames; it reads as jitter. Use identical noise in the background and overlay frames so the texture is continuous.
- New filenames are safer than overwriting sequence frames: Resolve caches stale media, so import the new sequence and rebuild the tracks.
- Build the opaque grain background track under b-roll and the rounded-frame overlay track above it from the same contiguous runs of b-roll (gaps of 3 frames or less), and rebuild both whenever b-roll is extended or replaced.

## Keep overlays light and crash-safe

- A heavy comp (wide blur or defocus plus several duplicated text/shadow chains on a full-length adjustment clip) can hang Resolve or crash it at render time. If one piece of the timeline crashes Resolve, suspect that comp first and rebuild it simpler instead of retrying.
- Prefer a pre-made transparent PNG for static text, drop shadow and darkening (draw it once with an image library at timeline size), placed on its own track, plus one Fusion tool for the part that must be live (for example a single blur on an adjustment clip with a keyed size).
- To fade a clip in or out inside Fusion, route MediaIn into a Merge as the foreground and give the Merge a transparent Background tool (zero alpha) as the background; a Merge with no background renders black. Keyframe the Merge Blend.
- Fusion keyframes on retimed or lower-frame-rate clips use the clip's own frame units, not timeline frames. Read the comp's render range and scale fade keys by that ratio, then check frames at the fade start, middle and end.
- Verify graphics on rendered frames (still export or get_image) before declaring them done; if previews fail while a render is flagged in progress, clear the render first.

## Image sequences, masks and grades on a new timeline

- PNG sequences import at the project's default rate (often 59.94), not the timeline's. Set the pool clip's FPS to the timeline rate before placing animated graphics, or they play too fast and end early, leaving gaps.
- A Fusion comp on a timeline item works in the clip's native frame (a 1080x1920 portrait clip gives a portrait comp). For rounded corners on portrait or 4:3 clips, a RectangleMask of Width 1 and Height 1 with a corner radius, on a Merge over a transparent Background, rounds the clip's own edges.
- Prefer pre-rendered PNG sequences (lower thirds, quote titles, fades to black) over animated Fusion text; keep Fusion for live operations like a blur on a duplicated clip.
- `SetCDL` applies, but a slope near 1.2 can be barely visible; verify brightening on a rendered frame before reporting it.
- `CopyGrades` works across timelines (call it from the source item with target items from another timeline), which carries effects such as a vignette OFX.
- Frame-style inner shadows: an Edit-page effect the user adds as an example may be invisible to scripting. Bake the look into the overlay PNG sequence instead (blur and slightly offset the frame's alpha, clip it to the hole, about 45% black), then swap media with `MediaPoolItem.ReplaceClip`. For portrait or 4:3 clips inside a wide frame, put the plain (unshadowed) overlay behind them and add an inner shadow that follows the clip's own rounded mask (soft inverted RectangleMask on a black Merge, then the rounding mask).
- If a source is renamed after it is placed, the clip renders as "Media Offline" with no error; relink it with `ReplaceClip(newPath)` and check a rendered frame.
- Ken Burns timing: key a still's move linearly from its first to last frame (two keys, Bezier handles on the straight line, via `SetKeyFrames` on the Size and XYPath X/Y splines) unless the user asks for easing. After any trim, split or `SetEnd` of a still that already has a comp, the comp's render range does not follow (`COMPN_RenderStart/End` stay old), so the move ends early and holds or starts mid-way. Read the comp range and key at it, or delete and re-append the still and add a fresh comp after setting its length. Then check a frame near the start and end of the clip.
- Clip comps on non-24 fps video (29.97, 30, 59.94 sources on a 24p timeline) count frames in source units. After lengthening a clip, or even on a fresh comp, the render range can stop short, and the clip turns black or fails the render ("Fusion composition ... could not be processed") for its last fifth or so. Set `COMPN_RenderEnd`/`COMPN_GlobalEnd` to at least ceil(timeline frames x source fps / 24) and look at the clip's last frames before rendering.
- Before rescaling keyframes after a length change, read every BezierSpline in the comp, multiply key times and handle x-offsets by (new-1)/(old-1), write them back with `SetKeyFrames(..., True)`, then update the comp range.
- "Start tight on these people, then zoom out": ask the user which grid cells the people are in rather than identifying faces, then key a hold (about 1 s) at the tight framing followed by a linear move to the wide framing. For a photo fitted inside the frame, the centre that puts image point (ix, iy) at frame centre is cx = 0.5 - (ix-0.5)*iw*S, cy = 0.5 + (iy-0.5)*ih*S, where iw/ih are the fitted image's width/height as fractions of the frame.
- Flag near-static moves (combined size and centre change under about 0.025) and give them a visible move.
