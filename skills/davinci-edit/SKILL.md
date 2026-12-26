---
name: davinci-edit
description: Use when assembling or revising documentaries, event recaps, promos, music montages, or mixed-format videos in DaVinci Resolve, including pacing, action selection, dialogue, captions, and manual edits.
metadata:
  version: '0.2.2'
---

# DaVinci edit

Build the requested story while preserving the user's current work. Treat the current brief and later corrections as authority; examples and historic feedback inform judgment rather than becoming fixed settings for every film.

## Establish the edit boundary

- Read the brief, approved script, review notes, available-media inventory, and existing request audit. Separate spoken words, picture suggestions, production instructions, and unresolved questions. Do not silently turn a suggestion in an attached document into an instruction.
- Inspect the live project and selected timeline before editing, duplicating, or re-exporting. Save a recoverable project checkpoint and snapshot timeline identity, frame rate/start, duration, track layout, picture edits, source ranges, captions, titles, audio, and relevant effects. A saved plan or old project export may predate manual changes.
- Build the next version from that live state. Preserve manual edits and prior versions; an export-only request uses the latest live edit rather than rebuilding an older schedule. Do not render when the user explicitly requests a saved edit without export.
- Map review timestamps to the reviewed version. If timings changed, use dialogue/shot anchors to map them into the new version and label both time domains. Keep each comment traceable as fixed, partial, pending asset, or needing clarification.
- When simplifying video tracks, move existing native items into non-conflicting tracks while preserving source ranges, precise timing, stacking/composite order, transitions, retimes, grades and Fusion effects. Retain the layers needed for sharp portrait foregrounds over blurred backgrounds. Delete tracks only after they are empty, and compare the visible result with the live checkpoint rather than flattening or rebuilding the edit.

## Choose the editing approach

Use the brief to decide what leads each section: speech and meaning for a dialogue-led story; action, reactions and musical phrases for a recap or montage; a combination for mixed videos. A script, interview introduction, caption track or dialogue trim table is not required for every video. Apply the dialogue-specific rules below where speech leads. For music-led sequences, read [recap and montage editing](references/recap-and-montage.md).

## Shape the story

- Follow the approved dialogue order and retain breathing room around meaningful thoughts. Put a person's story-specific B-roll after their introduction unless the brief deliberately calls for a preview.
- Choose cutaways for the exact spoken idea, person, place, event, and action. A visually attractive shot or a different filename is insufficient. Cover visible interview edits with relevant picture; retain the interview face if the available cutaway would mislead or distract.
- Build purposeful action sequences: an exterior approach, settling at a table, indoor work, then reading can establish progression when the narration supports it. Avoid returning to an earlier action stage without a clear narrative reason. Let complete actions or emotional moments hold.
- When feedback asks for quicker cutting, shorten redundant establishing shots and idle portions, especially near the opening. Judge the whole sequence at playback speed; do not replace purposeful holds with an arbitrary universal shot length.
- Avoid repeating the same source or perceptually similar setup when the brief asks for no repeats. Reserve a shot for its strongest narrative match. Prefer genuinely different action, scale, angle, or context over filename variety.
- Prefer high-frame-rate sources for slow motion; generally do not slow 24/30 fps footage (including 23.976/29.97). If low-frame-rate footage must be slowed, set the clip's Retime Process to Optical Flow, verify the setting, and check rendered playback for smooth motion and interpolation artifacts. Verify source handles, internal cuts, and retimed duration; do not slow synchronized speech or silently change interview timing.
- For Ken Burns effects, use the original still image with native Dynamic Zoom rather than pre-rendering an animated video. Preserve editable start/end framing and inspect the crop and motion in playback.

## Handle gaps honestly

Keep a concrete remaining-footage/recording audit: version-relative timestamp or range, priority, requested person/event/place/action, why needed, acceptable alternatives, and current status. Ask for exact missing coverage rather than filling gaps with unrelated people, décor, food, music performance, or a different gathering.

Use visible draft placeholders when the brief calls for them; a text overlay on a black 50% background is an available requested treatment, not a universal final-film style. Label the actual missing asset, preserve required pending montage/recording slots, and keep the audit synchronized. If no placeholder treatment is requested, retain relevant interview coverage and report the gap. Never imply that illustrative relationship footage depicts an unverified historic event.

## Make text readable and editable

- Preserve approved spoken wording in a native editable subtitle track and matching sidecar when required. Keep burned captions and editable captions aligned if a captioned review export is requested.
- Prefer one-line cues grouped into complete phrases or clauses when that is the brief or established preference. Avoid orphan words and awkward cue boundaries. Measure rendered width within safe margins and check reading time against delivery pace; do not copy a previous film's font size or character limit blindly.
- A translucent dark caption backing can provide contrast without a black text outline; do not add a stroke automatically. Honor a no-outline preference in the native track style, any clip overrides, and external caption-burn settings while retaining the backing and safe placement.
- Coordinate titles/name cards through [davinci-titles](../davinci-titles/SKILL.md) when available. Independently preserve approved wording and identities, inspect clearance, and distinguish duplicate-word suppression from an explicit caption-free interval. Use only active cards, retain readable cue remainders outside the requested interval, and avoid brief caption flashes. Preserve speech/audio and a full transcript; record intentional omissions.
- For dialogue trimming reviews, generate the requested table from the actual subtitle/script rows of the reviewed cut, with elapsed timestamps and a clear removal column. Preserve the recipient's schema and wording; distinguish deleting a spoken passage from hiding a caption. Regenerate or map review times after edits rather than applying an old table to a newer cut.

## Verify the revision

Record source timecode/frame indices separately from timeline frames and elapsed review time. Resolve source handles, inclusive/exclusive out conventions, clip start offsets, speed changes, and exact frame rates before applying a cut list. Verify a known source frame and a timeline boundary before bulk edits.

Review transitions, story order, subject introductions, source identity, caption boundaries, title duplication, headroom, and lower-third clearance in the live timeline and sampled rendered frames when a render is authorized. Landscape-only briefs require checking displayed orientation and rotation metadata, not container dimensions alone. Inspect exposure per shot; defer color-specific work to an appropriate grading workflow rather than assuming one correction fits all footage.

When resuming after final manual tweaks, compare the live edit and latest user export with the prior milestone by timeline instance and source range. Preserve deliberate reframes, leveling, split source moments, transitions, fades and music slips; do not infer that a matching filename means matching content or that every manual offset is verified sync. Treat the latest user choices as the current baseline, without turning their exact settings into defaults for another film.

Compare the result with the live snapshot: unrelated audio, manual B-roll changes, effects, and approved timing should survive. Reconcile every requested change and remaining asset gap before calling the edit ready. State which playback, listening, lip-sync, reading, and color checks actually ran; sampled frames do not establish full human approval.

For the repository's supplemental handoff and operation conventions, read [the workflow contract](../../docs/workflow-contract.md) when available. This skill's essential rules do not depend on that file or on another skill being installed.

## Timeline scripting cautions

- Check the project's timecode mode; non-drop-frame math (frame = h*216000+m*3600+s*60+f at 59.94) gave wrong frames when a drop-frame formula was used.
- `Project.SaveProject` may be unavailable; use `ProjectManager.SaveProject()` and `ExportProject(name, path, True)`.
- Scripted calls time out quickly; run long work in a thread, log to a temp file and read it back.
- Reviewers' timeline markers (with notes) are the feedback channel: read `GetMarkers()` and clip-level `GetMarkers()` before changing anything, and clear placeholder markers when footage is placed.
- Cover cut points and splices with b-roll; never remove a covering clip without re-checking.

## Removing pauses and Smooth Cut

- To remove a time range from every track at once, place a temporary clip on a spare top track spanning exactly the range and `DeleteClips([clip], True)` (ripple). Process ranges from last to first. Photo items cut through will split; delete the second half without ripple and `SetEnd` the first half to restore a single Ken Burns move.
- Find cut points with ffmpeg `silencedetect` on the processed audio (about -32 dB, 0.6 s) rather than transcript gaps alone; keep ~0.5 s of room tone.
- `TimelineItem.AddTransition({"type":"Smooth Cut","category":"simple","position":"start","alignment":"center","duration":12})` adds Smooth Cut to on-camera jump cuts; cuts covered by b-roll do not need it.

## Marker feedback and handover sheets

- When the user edits the timeline and leaves markers, read every marker on all tracks and the timeline, treat the note as the instruction, make the change, then delete only markers that were resolved. Keep a marker (and ask) when the note is a question or the fix is a judgment call.
- If a note says a shot looks like an earlier one, compare it by file and by contents against the whole timeline and swap in an unused shot, not just a different take of the same scene. If the user later says to keep a clip they adjusted, keep it and clear the marker.
- For Ken Burns notes about cut-off faces, preview the framing on the still with the window drawn, then move the keyed window so faces stay inside at both ends of the move; check the valid range for the zoom.
- Build the handover sheet from the final rendered video, not the plan: video-based timecodes, one row per script line with transcript, what is on screen (b-roll names with times, graphics, fades), a decision column and a notes column. Drop proposal and suggestion columns. Map source time to timeline time through the A-roll clips so cuts and trimmed pauses are reflected.

## Speed-ups, sentence-safe cuts and feedback rounds

- To speed up talking (for example 1.1x) on a new frame rate, render the graded A-roll once at the target speed and frame rate as a video-only intermediate, process the dialogue separately (cleanup chain, then a pitch-preserving tempo change such as ffmpeg atempo), mux both into one A/V file, and cut every segment from that file at 100%. Cuts then stay in sync and remain editable; b-roll keeps real-time speed and is re-timed by mapping source seconds through the cut list.
- Build the cut list from word timings, then refine every in/out point against the audio envelope: search backwards from the first kept word for its true onset (soft words like "But", "And", "I" start earlier than transcripts say), and forwards from the last kept word for its tail, bounded by the neighbouring words. Check that no boundary lands above the speech threshold except deliberate flub cuts, which go at the deepest local dip.
- Fix restarts by segmenting the audio energy around the flub and keeping the complete final attempt; say which flubs were fixed by inference so the user can listen.
- `TimelineItem.GetLeftOffset()` is in timeline frames, not source frames; use `GetSourceStartFrame()`/`GetSourceStartTime()` or divide by the timeline rate when carrying clips to another timeline.
- Changing the speed again (for example 1.1x to 1.05x) does not need a rebuild from scratch. Render a new A/V intermediate at the new speed, duplicate the finished timeline, swap only the A-roll segments (same source ranges at the new rate), then move every other item through a mapping of old timeline frame to source second to new timeline frame. Move items from right to left with `TimelineItem.SetPosition`, keep contiguous b-roll contiguous, extend with `SetEnd`, and rescale any keyframes. Clips without source handles cannot extend; move them so they still butt against their neighbour rather than leaving a gap. Regenerate tiled layers (grain) instead of moving hundreds of tiles.
- Subtitle words the transcript dropped (one long token covering a whole phrase) show up as a single word with an unusually long duration. Check the audio there and restore the spoken words in the fix list.
- Put each new feedback round on a new sheet tab built from the rendered version (line, video timecode, transcript, what is on screen, decision, notes) so earlier tabs can be locked.
