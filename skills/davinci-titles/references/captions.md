# Caption styling and visibility

Use for subtitle-size changes, name-card clearance or switching between native and external caption burns. Record project-specific choices; no font size, plate opacity or fade duration here is a preset.

## Establish the actual style

Inspect the latest approved viewing copy, native track style, per-cue overrides and any external caption compositor. Numeric sizes are not equivalent across fonts, raster sizes, Text+, native subtitles and external tools. Record the renderer, face/style, size and units, position, backing and wrapping with the reviewed version.

Apply a concrete instruction such as “set the native size to 64” directly. When the renderer is unclear, infer it from the current review and instructions; ask only if the alternatives would materially change the result. Do not silently switch to a different-looking native burn or rerun stale external tiles. If changing delivery paths, show representative native frames for the requested review before exporting; a review-before-export instruction remains a gate until the user authorizes export.

After resizing, inspect short and longest cues at delivery resolution over real footage. Recheck word wrapping, orphan words, bottom/side margins, backing extent and reading time. A character limit is a wrapping control, not proof of pixel fit. Keep card details legible independently of the name. A size-only re-export preserves wording, cue timing, card states and unrelated picture/audio.

## Suppress captions within the requested scope

- Distinguish “hide the repeated introduction” from “no subtitles while the name card is visible.” The latter authorizes caption-free intervals even when speech is not duplicated by the card; neither instruction deletes speech/audio.
- Derive exclusion ranges from enabled card instances. Unless the user requests only a hold or another narrower range, use the whole card item's timeline interval, including entrance/exit fades, to avoid caption flashes. A disabled card creates no exclusion interval. Retain its spoken caption unless separately instructed.
- Inspect every intersecting cue. Trim or split a cue that crosses an exclusion boundary when its remaining text and duration are readable. Avoid a few-frame flash or an orphan word. If a remainder cannot stand alone, resegment with neighboring cues when speech timing permits, or record a whole-cue omission and the small extra hidden range; clarify if meaningful adjacent speech would be lost. Do not change picture or speech timing to solve caption layout.
- Keep a full transcript and omission/trim ledger. Editable cue count can exceed visible cue count. Generate the viewing sidecar/external burn from the intended visible cues, excluding disabled cues; verify the chosen native/export path actually honors those states.

At delivery, check a card hold, its first/last frames, captions resuming afterward and a long cue in the final encoded file. Separate successful frame/style checks from motion or listening approval.
