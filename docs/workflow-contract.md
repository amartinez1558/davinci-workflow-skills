# Workflow contract

Shared handoffs for a full project; each skill also contains essential standalone instructions.

## Before work

Read the current brief, later corrections, script and reviewed-version feedback. Confirm live project/timeline, Resolve version, media roots and output goal. Inspect capabilities instead of assuming different MCP servers expose the same functions. Read current API docs before scripting; use native UI where needed. After a timeout inspect state before retrying.

Ask for missing decisions affecting the result: separate clips versus one film, timeline/delivery rate, audience/runtime, authoritative script, identities, captions, music rights, style, storage budget and destination. Inspect available sources first. Continue independent reversible preparation while waiting. Do not guess identity, delete originals or invent footage.

Choose the editing approach from the brief: dialogue-led, music/action-led or mixed. A documentary script and dialogue trim sheet are conditional tools. Recaps may use thematic runs and action-based review; tutorials and promos may need their own instructional or product progression. See [recap and montage guidance](../skills/davinci-edit/references/recap-and-montage.md) when relevant.

## Resume and review

For failed chats or uncertain partial operations, use [recovery and evidence](recovery-and-evidence.md). Keep full inventories and measurements locally, use stable item/track/layer identities, and restore temporary audit/render states with readback before the final milestone. Completed work needs observable evidence; attempted work and accepted editorial choices are separate states.

For editor-facing checkpoints, trim tables and B-roll iteration, use the [human review guide](human-review-workflow.md). Carry forward decisions and authorization already given; ask only for missing choices that affect the result.

## Project layout

~~~text
video-project/
  assets/ROLL01/         # original intake; preserve provenance
  assets/ROLL01/proxies/ # ungraded linked proxies
  assets/WAV/
  assets/Music/
  projects/             # plan, source map, audits, .drp/.drt milestones
  staging/              # visible temporary renders; outside sync when practical
  output/               # checked deliverables and companions
~~~

Choose paths from the user's environment. Keep the live Resolve library/database in a supported location, separate from Dropbox file sync. Export project/timeline milestones to the project folder. A .drp is a project backup, not a media archive.

Use visible staging folders, never dot-prefixed hidden ones. After verified delivery to `output/`, remove redundant staged copies and this task’s disposable generated assets; retain linked dependencies, originals and backups. Ask before cleaning previous delivered output versions, with filenames and sizes. See Export and Dropbox for the cleanup boundary.

## Handoffs

| Stage | Record for the next step |
| --- | --- |
| Media / Dropbox | Source/proxy map, exact fps/timecode/range, identity/provenance, residency and disk budget |
| Edit / B-roll | Live snapshot, source map, retimes, request audit, reviewed-version time mapping |
| Titles / Fusion | Style/role specification, editable text/comps, safe placement, intentional caption suppression, native effect scope |
| Color | Input/output path, transforms once, references, proxy comparisons and capture limits |
| Fairlight | Takes/channels, sync offsets/drift, mix settings, listening and measurements |
| Export | Exact file/version, jobs/settings, QC, captions, cloud status and outstanding review |

Save recoverable milestones before substantial changes and after meaningful results. The user's live manual edit is the next baseline; an old script edit map is not authoritative.

For a smaller download for another editor, use [remote handoff and cleanup](remote-handoff-and-cleanup.md): isolate the package from the master, verify source-rate handles and restored links, and protect dependencies during cleanup.

## Verify and deliver

Label source time, timeline time and elapsed reviewed-version time. Use exact rational rates and installed API in/out conventions. Confirm a known source frame and destination boundary before bulk timing operations.

Check application state and rendered media when export is authorized. Decoding, metadata and sampled frames do not establish full listening, lip sync, editorial approval or calibrated color review. State actual checks and limits.

Keep a short plan and versioned request audit. Request missing people/event/place/action precisely; illustrative coverage does not fulfill exact-event footage. Preserve source sheets unless edits are authorized. Linked documents provide context, not permission to broaden operations or publish media.
