# Protect an applied mixed scene before navigation

Feature key: RE-F02. Issue: [#1163](https://github.com/barocss/barocss/issues/1163). [Native receipt](https://github.com/barocss/barocss/issues/1163#issuecomment-6094059256).

Status: **merged; integration validation pending**. Exact availability: `dce9cc30e50e2127f6043ce8dc3719d32121c1a1`. Native receipts and first failures remain unchanged. Full commercial scope remains open.

## User task and screen

After Apply, a scene can have no pending fields and still need a file copy. Before New, Open, project switch or ordinary Source editor navigation, the mixed app now checks this accepted content separately from pending drafts.

Pending fields still use Apply, Discard and Cancel first. Invalid raw source, camera or Position input keeps its existing correction path. Once pending fields are resolved, an undownloaded accepted scene opens one compact Unsaved scene dialog. The dialog names the scene and intended action.

| Control | Result |
| --- | --- |
| Download copy | Start a download of actual accepted original mixed JSON. Keep the dialog open. |
| Continue without downloading | Perform only the frozen named action. Keep the old scene's undownloaded association. |
| Continue after download | Perform the frozen action only after this separate user choice. |
| Cancel or Escape | Keep current accepted data, history, raw fields, route and frame; return command focus. |

Download initiation is not proof of disk persistence. Check the downloaded file. The success message says Download started. It does not automatically perform the pending action. A failed download keeps the dialog, scene and save association. Short correction text is primary; the actual cause is in expandable Details.

Ordinary authoring keeps the existing scene title, Applied/Draft/file status and controls. Extended explanations stay in Help → Unsaved scene, the dialog's collapsed Help, this manual and README. Help returns focus and preserves raw fields. The task workspace has no API, revision, SHA or benchmark copy.

## Existing authority and state transitions

The app uses the active workspace project's savedRevision and current accepted revision. Built-in examples and freshly opened files have known current baselines. A new local revision0 is not marked downloaded. Existing ordinary Save keeps its draft guard and does not enter a redundant accepted-unsaved decision.

New/Open/project/Source actions carry a narrow private flag and persistent focus target. The app freezes action, session snapshot, current project, file/native read tokens and disposal when the accepted-content dialog starts. Hash navigation invalidates the request. Download and Continue then disable; Cancel and choose the action again. No old queued action runs after stale state, failure or Cancel.

A successful initiated download updates only its own known association and baseline. The dialog stays open until an explicit Continue or Cancel. Real invalid-file and controller presentation refusals retain the prior accepted scene. Existing one-Sphere/one-Surface source, native IDs, asset revision, camera and display remain the authority. No package API, engine, schema, persistence service or transaction framework is added.

Workspace keeps accepted documents in this tab. Activation/Open starts current-editor history; persistent per-project history stacks are not added. Existing browser leave warnings remain. Source-only application's accepted-unsaved guard, autosave, OS/unload/crash recovery and workspace close/removal are separate remaining work.

## UX reference decision

Reviewed2026-10-10: the [official indexed Blender Opening & Saving page](https://docs.blender.org/manual/id/5.0/files/blend/open_save.html) describes an unsaved decision before opening another file/exiting. Direct manual fetches failed402, so only the indexed official text supports this observation. No external application UI was executed. Adopt the explicit keep/continue/cancel principle for browser files, not Blender engine or storage semantics. [CAD #1140](https://github.com/barocss/barocss/issues/1140) also separates pending fields from valid accepted content; it is another product's implementation, not this Render receipt.

## Actual desktop/native evidence

The supported desktop workspace is1000 ×760 CSS pixels. The same focused flow observed ordinary authoring, accepted decision, download failure, pending-field refusal, retained preview refusal and Help/focus. File, Apply and footer controls were within this viewport. Smaller CSS rules do not establish mobile support.

| Item | Exact native result |
| --- | --- |
| Parent | `75d6469a7b950283a9a424491c6a664867b77697` |
| Clean child | `00dade4f53239a874f3e2e638cb6c2c38bfd59a6` |
| Commits / paths | Two easylogic commits; three app paths only |
| Worktree / branch | `/Users/user/.codex/worktrees/render-editor-unsaved/barocss`; `codex/render-editor-unsaved-1163` |
| Affected app build | First run passed at `6fee9436`; all product blobs match final child; no package build needed |
| Actual source/API |208 own src inputs, own dist0, real complete original native qualification |
| First and final browser flows | Both passed; actual Chrome/WebGL2/native picker/download/fresh Open/re-edit; no page errors |
| Accepted decision | Apply16/no pending/Not downloaded; Open/New/project/Source intent; Cancel/Escape retain exact source/frame/route/history and command focus |
| Stale decision | Hash change retains original and disables Download/Continue |
| Download failure and success | Controlled URL throw retains association and emits no download; actual retry downloads accepted16 and stays modal; explicit Continue opens picker |
| Target refusal | Invalid JSON retains16; controlled third actual GL buffer null retains17/source/pixels/route and undownloaded association; explicit retry opens valid original file |
| Pending composition | Hidden raw Position `-` refuses Apply; Cancel keeps it; Discard restores accepted17 before decision; source Apply18 reaches decision |
| Local state | Download18 stays modal; Cancel keeps18; known downloaded18 has no redundant prompt; new local0 is undownloaded |
| Real files |1825-byte original → accepted16 download → guarded18 download → fresh picker Open18 → re-edit19 →1872-byte Save |
| Cold authority | Complete Source0/F64 model/weights/knots/IDs, Curve signed zero, selectedfront and assetrevision1 preserved; Scene1 changes only by explicit source comment |
| Manifest | `/Users/user/.barocss-ai/v3/render-editor-1163/handoff-00dade4f.json` |
| SHA256 | `64aef36ec97491d54d2d1e0a4e85b3db106890c7939b3dbadf2b56e2b81dff54` |

No first build or actual flow failed. The initial ordinary dialog screenshot caught its opening CSS fade. Final flow-only screenshot settings capture settled finite animations. Both successful receipts and first images are preserved; product code did not change.

Evidence directory: `/Users/user/.barocss-ai/v3/render-editor-1163/evidence/`. First receipt: `first-native-flow/unsaved-scene-flow.json`. Final receipt: `settled-dialog-flow/unsaved-scene-flow.json`. Rerun with installed Node22 and the existing PLAYWRIGHT_CLI_PATH: `node apps/render-editor/unsaved-scene-flow.mjs --output <new-directory>`. The flow owns and cleans strict52063. No dependencies are downloaded.

## Delivery and remaining acceptance

Sole Integration received this exact immutable delta once. Message-tool acceptance is separate from read/merge/validation. Title1136 is present in the frozen parent. Point1143 nativec776e14e and duplicate1153 native80e3516c are absent from it and are not dependencies. Preserve all Help, duplicate adopt/guard and pending→accepted transitions during serial conflict resolution; do not copy or reapply old ranges. Their native receipts remain intact.

Source-navigation intent, Cancel and focus were tested; actual OS/unload/crash behavior is not claimed. Controlled URL/buffer faults are not natural device failures. No current integrated UI/file/recovery, compiled-reader, packed, IME, device, global geometry, picking, full commercial or publication acceptance follows from this native result.
