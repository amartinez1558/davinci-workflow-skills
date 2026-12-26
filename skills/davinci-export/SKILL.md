---
name: davinci-export
description: Use when exporting smaller graded clips or a finished timeline from DaVinci Resolve, re-exporting manual revisions, selecting render jobs, and checking encoded delivery files and captions.
metadata:
  version: '0.1.5'
---

# Export and delivery

Make the requested deliverable from the current approved timeline, verify it, then publish it. Consult [workflow contract](../../docs/workflow-contract.md) for broader coordination when available; the safeguards below also apply to standalone use.

## Establish the delivery contract

- Distinguish separate smaller clips from a single edited film. For already graded source clips, preserve their grade, source frame rate, audio, and intended clip boundaries unless the user requests a change. Do not impose a story timeline's rate on this batch.
- A film timeline can have a separately confirmed rate, such as exact 24 fps. Check the actual timeline and requested output; distinguish fractional rates from integer rates and avoid changing the timeline rate as an export shortcut.
- For a short follow-up such as “export,” carry forward the established delivery contract and later corrections, inspect the latest live edit, and proceed. Ask only for materially missing choices; do not force a technical questionnaire on a nontechnical editor.
- Establish resolution, aspect ratio, codec/container, size/quality goal, output destination, version name, and caption delivery from the brief or approved precedent. There is no universal bitrate, GOP, frame-rate, audio, or render-mode recipe.
- Make burned-in versus separate captions explicit. An SRT beside a clean video does not satisfy a requested captioned viewing copy. A filename containing `captioned` is not evidence that captions are visible.
- Reconcile the approved viewing style with native track/clip styles and external compositors before a subtitle revision. Do not treat numeric sizes as interchangeable or reuse stale tiles. Keep full editable/transcript cues separate from visible delivery cues, honor intentional disabled cues and check card-boundary omissions. Use [caption styling and visibility](../davinci-titles/references/captions.md) when available.

## Preserve the current edit

1. Inspect the live project and active timeline before any export. Save a checkpoint/project backup and snapshot current sources, in/out points, transforms, fades, enabled states, track structure, audio offsets/mix, subtitles, and graphics. Use this live state when the user has made manual changes; do not rebuild from a stale edit plan.
   Commit native control edits and verify persistence/artifacts; a changed UI value or false save return alone does not establish the saved state. Inspect mismatches before retrying.
2. Inspect the render queue and current render configuration. Set only the needed settings, then read them back through the available API and native Deliver UI where necessary: timeline/range, single versus individual clips, destination, naming, rate, dimensions, codec, audio, captions, proxy/optimized media, and render-cache use.
   Verify render-mode enumerations against the installed API and inspect the queued job: single-clip intent must produce one expected filename and full timeline range. Do not copy an old integer or assume a job-list readback uses the setter's numeric type. Check early output for unintended numbered individual files; stop only the owned job and isolate partial results before correcting it.
3. Verify actual linked media and any offline sources. Disabling “use proxy media” does not make a timeline of manually imported working files an all-original conform. Report the actual source mix.
4. Add and record only the intended job IDs, and start those jobs explicitly using the installed API's supported form or native UI. Do not clear the queue or render unrelated jobs. If a call times out, inspect job status and existing output before retrying to avoid duplicate work.
   Save large queue inventories locally; return counts and the owned job's settings/status rather than dumping historic jobs into chat.

## Stage, check, then publish

- Use a visible staging destination such as `staging/`; do not create dot-prefixed hidden staging folders. Prefer staging outside Dropbox sync when practical to avoid uploading temporary renders. Preserve an existing delivered version and its companions before replacement. Check storage headroom for intermediates and backup files; never delete source originals to make an export fit.
- Verify job success and nonempty output, then probe dimensions, frame rate, frame count/duration, audio streams/channels, and expected filenames/count for clip batches. Compare against source/timeline expectations, including intentional retiming.
- Recheck newly added or slipped source ranges for color interpretation, action/motion and synchronized audio even after an earlier finishing milestone. A prior version’s QC does not cover new frames; preserve the user’s edits and report issues outside the requested export scope.
- Decode the full deliverable for technical errors when feasible. Inspect decoded frames at intro/outro fades, graphics, changed shots, transitions, and representative caption intervals. Check that burned captions actually appear, remain readable, and clear lower thirds; native subtitle positioning can differ in the rendered output.
- Validate intentional black intervals against the brief instead of treating every black frame as a coverage failure. For a music-only lead-in, verify its exact duration, music presence, subsequent picture fade and narration/caption onset. Confirm requested caption styling in the final encode as well as the native settings.
- If an authorized external caption burn or final encode is used, reuse the current project's proven compositor/settings when suitable, keeping content and version paths separate from reusable logic. Verify the final result against the native render, preserve cue timing, and check intentionally omitted title-duplicate cues. Retain editable captions and a sidecar when requested.
- Measure the actual final encoded audio against the requested true-peak ceiling; record loudness separately. Check representative listening and lip sync, and state when full human review was not performed.
- Compare native and encoded pictures with the same source/proxy preference, grade and frame; separate body and caption regions when only the final copy has burned captions. Match external cues against the live track and native sidecar where available, accounting for timeline start timecode.
- After the owned job completes and temporary audit states are restored, compare the settled live timeline with the pre-export snapshot. If a read is transient or inconsistent during rendering, re-read after completion before diagnosing an edit or attempting a repair. Save the delivered milestone and a short QC record tied to the exact final file, optionally including a checksum for replacement/sync verification.
- Publish the checked file and matching companions only after QC passes. For a cloud-backed destination, verify the final local file and the provider's sync/upload state when available; file existence alone proves neither remote availability nor successful upload. Report unverified cloud state honestly.

After QC, move the deliverable and required companions into `output/` (or the agreed final destination) and verify them at their final paths. If publication requires copying, verify the destination before deleting the staged copies. As part of delivery, remove this task’s unneeded generated staging assets and diagnostics, then remove empty staging folders; report any retained files and why. Keep originals, backups, proxies and intermediates still linked by the project. Do not delete a folder wholesale merely because it is named staging, and do not clean unrelated or pre-existing files without authorization.

Previous delivered output versions are separate from temporary staging. Ask whether the user wants to clean them up, naming the candidate versions and their sizes; keep them until the user approves the specific cleanup. Do not treat a new export as permission to delete older delivered versions.

Report the final path, version, format, size, caption mode, checks performed, and remaining placeholders or review limits. Do not describe decoding or sampled frames as a full editorial, listening, or calibrated-color approval.

## Changing frame rate or resolution late

- A timeline with clips cannot change frame rate. Create a new empty timeline with the target frame rate and resolution set through custom timeline settings, append the finished timeline as one nested clip, and render the new timeline. Say that Resolve converts the frame rate.
- After stopping or cancelling a render, confirm Resolve no longer reports a render in progress before previewing frames or starting another job; delete cancelled jobs and any partial output files they left (ask before deleting).
- When the user asks to restart version numbering, export the project and the render with the new number, remove superseded version files only with permission, and keep earlier stage files that are a different step.
- Finish by checking the output with ffprobe (codec, size, frame rate, duration, audio) and a few extracted frames (graphics, a Ken Burns photo, the ending fade).
- Render settings such as `VideoQuality` persist between jobs. Reset bitrate after rendering a high-quality intermediate or the delivery file becomes several times larger.
- Subtitle track style (font size, position) cannot be set by scripting, and listing a large subtitle track can hang the scripting bridge. When the user asks for a different subtitle size or position, render without subtitles and burn the cues in afterwards: draw one transparent PNG per cue (match the previous look by measuring a frame of the last delivery), list them with durations in an ffconcat file with blank PNGs for gaps, and overlay that on the render with ffmpeg (this works without libass). Show a comparison frame of old and new before encoding everything.
- Burn subtitles in with `ExportSubtitle: True, SubtitleFormat: "BurnIn"` when the share target cannot show sidecars, and verify cues on frames of the encoded file (timeline stills may not show subtitles).
