# A smaller, recoverable remote handoff

Use when another editor needs an editable project without downloading every source. A `.drp` contains project data, not a self-contained media bundle. Keep the live Resolve library/database outside ordinary file sync.

## Choose scope and protect the master

Offer used media with agreed handles for a smaller revision package, whole used sources for more freedom, or proxies for a lighter offline edit that will need original-backed finishing. Establish the timeline, requested handle duration, expected reframing/color latitude and recipient Resolve version/Free-or-Studio edition and OS where known. “DaVinci Resolve” alone does not confirm effect or font compatibility; document unknowns while completing independent preparation.

Save/checkpoint the current master, then work in a duplicate. Remove other timelines and unused Media Pool items only in that duplicate, after identifying dependencies. Keep every master version and its original links intact. Inventory the actual linked original/working/proxy mix; trimming existing working files does not turn them into camera originals.

## Copy and trim with source-aware handles

- Inspect the installed **Media Management** dialog/API. Record selection scope, Copy versus Transcode, trim/consolidation choices, destination hierarchy and relink behavior. Test a small representative set before scaling. Distinguish media transcodes from graded individual-clip renders; document any baked transforms or retimes rather than assuming equivalence to originals.
- State whether the requested handles mean source time or playable timeline time, and how much is needed at each end. Account for slow motion, speed ramps and reused/disjoint ranges. If the control uses source frames, use `ceil(source_seconds × source_fps)` per end for each exact source rate, grouping batches if the dialog accepts only one value. For five source seconds at each end, 24 fps needs 120 frames per end, 59.94 needs 300, and 119.88 needs 600. A uniform 120 is only about two seconds at 59.94 fps. These are examples, not fixed defaults.
- Audit the resulting source in/out room per used instance and retime mapping. Record source-edge shortages and frame-rounding conventions rather than promising unavailable handles. Retain longer or whole files when trimming/relinking cannot preserve the edit; list those size exceptions.
- Read back actual media paths after copying and reopening. Some files may copy without relinking. Retain a source-to-package manifest and verify matched frames before targeted relinking; do not globally relink the master to solve a package-only problem.
- A copy can be a hard link on some systems/workflows. Check file identity/link counts where applicable before treating it as independent or modifying it. To break a hard link, copy into a new independent temporary file and replace the package entry; never write through the shared inode. Verify content and independence, protecting the source throughout.

## Prove portability and explain how to open it

Create a native Resolve project archive when appropriate, then restore it as a separate project from the final package location. Check every required media path exists inside the package, or explicitly document allowed external dependencies. Audit optional proxy links too: a package can have valid primary media while silently pointing to the owner's proxy folder. Do not test a detached package by moving or deleting the owner's originals.

Compare timeline duration/rate, source ranges, retimes, enabled states, grades/effects, graphics and caption cues with the saved master. Sample actual picture/audio, not just filenames; a validation render must be authorized. Include a checked captioned reference when useful and explain any difference between its burned typography/audio finishing and the editable native settings. Report full versus visible cue counts separately.

Supply a short opening guide: which folder to download, how to **Restore Project Archive** for a `.dra`, tested Resolve version/edition, fonts, LUT locations, effect requirements, actual source mix, known limits and how to return an edited `.drp`/`.drt` with new assets. Bundle only assets whose redistribution is permitted. Verify required LUT copies rather than assuming the archive embedded them. Local package verification and completed cloud upload are separate states.

## Cleanup without breaking retained work

Apply the [staging and delivery boundary](workflow-contract.md#project-layout). Carry forward specific cleanup authorization; a new export alone does not authorize deleting older deliveries.

Inventory candidate paths, roles, sizes and retention decisions before deletion. Check all retained master timelines, Media Pool items, stills, Fusion Loaders and handoff packages—not just the active cut. A tiny SRT in `output/` or a diagnostic WAV in `review/` may still be an imported source. Folder names, file extensions and old version labels do not prove disposability. If a safe relink fails, keep the source at its original path and report the exception.

Keep originals, needed working media/proxies, saved project milestones and useful feedback/audit records. Remove only verified disposable files within the authorized scope. Report retained dependency exceptions, logical bytes removed versus observed disk space reclaimed, final deliverable/package paths and any remaining staging. Do not confuse deleting a Dropbox-backed source with making it online-only.
