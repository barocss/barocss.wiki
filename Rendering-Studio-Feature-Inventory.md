---
work_id: 2098-basic-feature-roadmap-rebuild
artifact_type: feature-inventory-and-priority-map
status: done
owner_role: Execute Rendering Studio
source_request: Research existing Issues and Wiki and reconstruct the basic feature roadmap for the new Rendering Studio.
last_updated: 2026-10-17
---

# Rendering Studio basic feature inventory

**The product is incomplete.** The new app has a bounded working CAD-to-image foundation. It does not yet have a complete basic scene-authoring toolset. This inventory reorganizes existing requirements for the new `apps/rendering-editor` product. Closed legacy Issues do not mean those features exist in the new app.

Canonical delivery status and the next executable leaf belong to [Rendering Studio Roadmap](https://github.com/barocss/barocss/wiki/Rendering-Studio-Roadmap) and [#2098](https://github.com/barocss/barocss/issues/2098). The [consolidated backlog index](https://github.com/barocss/barocss/wiki/Rendering-Studio-Backlog-Index) lists all historical source records. This page supplies the requirement-to-feature mapping. The latest completed native leaf is [#2121 project Rename and Save a copy](https://github.com/barocss/barocss/issues/2121). Code/actual downloaded fixtures `f26324f38ace665d6b236df16803f5af2ef43f8a`, final evidence `a9be779815570b71fe0eaddd70fea8be17f2dc4f` (validation-only child `56e39eed9bb83e00d8ca870edc31e4543f07e44c`; original evidence `83ed4065509fb55902a33c0e058aa42b385bdb7c`). The first two actions in the ordered list below now have actual file/independent edit/image proof. Next: item3 save-state guidance and bounded recovery scope; no new task is activated here. Always-on HiDPI and existing camera/output contracts remain exact. Whole-product,broader profiles,Integration and release remain incomplete.

## Product outcome and boundaries

A user imports a supported CAD model, composes a scene, selects and transforms its objects, assigns materials, places lights, chooses a render camera, saves/reopens the project and exports a still image. The same workspace must support that complete flow.

The immediate target is a usable scene and still-image editor. Existing long-term creation, geometry, animation and simulation requirements remain visible in the later backlog. CAD modeling belongs to CAD Studio and its public providers. World owns spatial/bookmark mapping; Game owns gameplay; Virtual owns directed playback. Their independent progress must not become a reason to stop basic Rendering authoring.

No legacy Editor controller, renderer, file codec or UI code is adopted. Historical requirements and defects are reused as product input. Current public engines are checked again before each implementation contract.

## Sources and current proof

The audit catalogued **104 historical/umbrella Issues (103 Render Editor records plus parent #1029;9 open,95 closed)** and **51 `Render-Editor-*` Wiki pages**, then compared their basic workflow requirements with the new app and current Studio receipts. This is a scoped requirements inventory, not a claim that every historical test or provider receipt was rerun.

- Historical source index: [legacy product roadmap](https://github.com/barocss/barocss/wiki/Render-Editor-Product-Roadmap), [#1029](https://github.com/barocss/barocss/issues/1029), [#1048](https://github.com/barocss/barocss/issues/1048), [#1049](https://github.com/barocss/barocss/issues/1049), and the topic pages below.
- Current owner direction: [Studio Product Roadmap](https://github.com/barocss/barocss/wiki/Studio-Product-Roadmap), [Studio Execute Operations](https://github.com/barocss/barocss/wiki/Studio-Execute-Operations), [#2097](https://github.com/barocss/barocss/issues/2097), [#2098](https://github.com/barocss/barocss/issues/2098).
- Current new-app baseline: `394ebbe0f65e6ffb0642473c363c38cf6d61f1c8`, local branch `codex/rendering-studio-execute`. No Integration adoption or product release is implied.
- Native first workflow: [#2098 receipt](https://github.com/barocss/barocss/issues/2098#issuecomment-6230511206).
- One-asset read-only data: [#2104](https://github.com/barocss/barocss/issues/2104#issuecomment-6230612220).
- Two-Part project editing: [#2106](https://github.com/barocss/barocss/issues/2106#issuecomment-6230754522).
- Two real named views: [#2109 final receipt](https://github.com/barocss/barocss/issues/2109#issuecomment-6230966110).
- Open external failure: [GPU rejected Viewer construction #2107](https://github.com/barocss/barocss/issues/2107).

The reproducible metadata/source hash ledger is `apps/rendering-editor/docs/roadmap/source-index.json`. Wiki audit snapshot: `9a966c5abd9ca6f1f0681673295114e19e544654`. The ledger records each historical Issue URL/state/title/body digest and each topic page's digest/headings. Historical CLOSED state stays separate from new-app implementation status.

Saved-shot PNG acceptance in #2119 is now backed by immutable native code/fixture/evidence and actual decoded-image proof. Code `d12ca0180cf625e5c1521f9b8cf91916598a861d`, evidence `7427c760bd087f087db1bf8357224a3353df6a55`. Both actual1280x800 files are41500B/SHA256 ed40b2f142ae4543d70a7ec2e3c901cc5895ff93644b82353a1ed5f863229b1f with0 differing pixels while inspection differs. Exact project/shot/camera and restoration provenance are recorded below; expanded RS6 output work remains next.

## Actual saved-shot PNG proof — native #2119

Code `d12ca0180cf625e5c1521f9b8cf91916598a861d`, evidence `7427c760bd087f087db1bf8357224a3353df6a55`. Raw tracked receipts: `apps/rendering-editor/evidence/camera-v6/{browser-receipt,saved-shot-png-proof}.json`; actual artifacts remain in that owned worktree. Comparison project is exact committed `fixtures/camera-v6/two-shots.rendering-v6` (FOV48); `authored.rendering-v6` records later FOV46 re-edit.

- Actual saved project SHA256 **70e4e26073ea41b6ee287245992aff86a8b0b8bf4629c80217cc9e38fcb4f8c2**; fresh Open active shot ID **shot_055a8c6c-8512-4649-9a0a-88197bde626a**.
- Exact CameraState: `{"projection":"orthographic","position":[0.3679725023940662,0.49969990017285587,0.3665124434295558],"target":[0.07999999959021806,0.023499999608844517,-0.027499999105930328],"up":[0,1,0],"fovY":48}`.
- Baseline `fresh-active-shot-baseline.png` and output while inspecting `fresh-active-shot-from-different-inspection.png`: **1280x800,41500B each**, SHA256 **ed40b2f142ae4543d70a7ec2e3c901cc5895ff93644b82353a1ed5f863229b1f**, **0 differing decoded RGB pixels**.
- The reopened saved-shot display versus the intentionally different inspection has **91,719 changed model pixels** excluding UI label bands. Output restores that actual inspection with **0 changed model pixels**. A different saved perspective shot differs by **48,857 PNG pixels**; exact other shot/camera/hash are in the tracked proof.
- Actual DPR2/3 display-camera picking passes. During PNG encoding, DPR3→1.25 still outputs exact1280x800 accepted-shot pixels and restores the actual inspection camera/latest1063x833 backing for850x666 CSS. Encoder refusal restores inspection. Actual GPU recovery during encoding refuses stale PNG/inspection and restores accepted active shot.

This is real rendered-image/file proof on Chrome155.0.8059.80 / Apple Metal-3. Physical monitor switching/other hardware, Integration and release remain separate. This original camera proof is preserved; bounded RS6 output is now qualified by #2120 below.

## Actual still-image output — native #2120

**Bounded PNG output is complete; the whole product is incomplete.** Code/actual fixtures `d86749f20aaaaddaebed3964b7692e814108a449`, final evidence `5f1b2f2234216f2043458f15129b0987569634b2` (includes the correction to first evidence `ad55e5ee2a291fa6e1cc4456e4bd7df02c309686`). Transient integer sizes/derived aspect, scene/custom solid background, truthful render+readback/encoding states, pre-start and pending Cancel/Close/Escape, safe drain/Retry, exact project/renderer guards and latest-HiDPI restoration use the same public Viewer. No project revision or codec change.

Actual Save/fresh Open keeps the9131B two-shot v6 file (SHA25670e4e26073ea41b6ee287245992aff86a8b0b8bf4629c80217cc9e38fcb4f8c2) and6281B empty file (SHA256bdad887aab0dcb886faa0bdc8a6de26381b4b4709fb18c5c7052a8f9f997442d). The1280x800 active-shot output remains41500B/SHA256ed40b2f142ae4543d70a7ec2e3c901cc5895ff93644b82353a1ed5f863229b1f with0 decoded changed pixels from immutable #2119 and from different inspection. Actual640x480 custom-solid/other-shot images differ; empty321x217 output has exactly the requested RGB. Per-image project/shot/camera/settings/size/hash is in apps/rendering-editor/evidence/output/output-proof.json.

65 software tests,8 final real output groups and cold scene13/views14 checks pass. Headed Chrome155.0.8059.80/Apple Metal-3 nonfallback. Actual held GPU/encoder cancellation and readback/encoder/envelope/handoff errors yield no PNG, then Retry succeeds. Actual device recovery, late validation Cancel/pagehide, delayed file reads, one URL lifetime and DPR3→1.25 are qualified. Prior1,366 generated artifacts/192 protected tracked files and old HiDPI watchers remain exact. Original failures are retained: one final old-Camera drag yielded0 changed pixels, while the unchanged-code standalone rerun passes8 groups. Its intermittent cause remains unconfirmed; no repair is claimed. Old v1 20/Environment7/Material7 and final Camera8 pass; pending-output pagehide uses dispatched lifecycle events, while old v1 independently tests actual Back.

Limits remain4096 per side/8,388,608 pixels,40MiB produced Blob,one attempt and no retained preview collection. Settings are not serialized; transparent/gradient/HDRI,aspect lock,presets,other formats/batch/video/path tracing remain. This #2120 output checkpoint is preserved. The later #2121 section qualifies project Rename/copy; recovery remains separate. #2107/#2097,Integration/clean install/other hardware/physical monitors and release remain separate.

## Ordered work list — human request, 2026-10-17

Work through one user action at a time. The first two actions share existing #2121 and the complete v6 contract. Later rows are candidates requiring their own dependency/scope check; this list creates no bulk Issues or engine ownership transfer.

| Order | User action | Existing requirement | Current disposition |
|---|---|---|---|
| 1 | Rename current project | #2121,#1136,#1927; F13/RS7 | Native bounded complete for v6: name-only history,Undo/Redo/no-op,actual Save/fresh Open/PNG. |
| 2 | Save a named independent copy | #2121,#1153; F13/RS7 | Native bounded complete for v6: actual detached new-ID file,fresh Open/independent edits,original state retained. |
| 3 | Clear save-state guidance and bounded recovery | #1163,#1961; Applied Unsaved Scene Wiki; F13/RS7 | Next scope review: existing dirty/leave guards are not recovery. Freeze persistence/retention/failure behavior before a separate bounded implementation. |
| 4 | Frame the selected object | #1228, #1477, #1531; F06/RS5 | Remaining: current Fit frames all. Check the current public bounds/camera API before selecting this leaf. |
| 5 | Move/rotate/scale directly in canvas | #1242, #1276, #1306, #1443, #1535, #1881; F05/RS2 | Remaining: numerical controls exist. Freeze display-only gizmo/axis/cancel/history and provider dependencies. |
| 6 | Reuse material presets | #1565, #1577, #1676, #1917; F09/RS3 | Remaining: Copy/draft/Preview/Cancel/Apply is complete; preset/library/profile admission stays separate. |
| 7 | Ground and shadows | Lighting/staging and deferred render-quality sources; F12/RS4 | Remaining: accepted hemisphere environment exists. Check real engine support before scheduling geometry/shadow work. |

Always-on display HiDPI applies to every row, including silent and fractional DPR changes. Native implementation, actual browser/file proof, Integration and release remain separate.

## Actual project Rename and independent copy — native #2121

**The first two ordered actions are native bounded complete for v6; F13/RS7 as a whole remains partial.** Code/actual downloaded fixtures `f26324f38ace665d6b236df16803f5af2ef43f8a`, final evidence `a9be779815570b71fe0eaddd70fea8be17f2dc4f` (validation-only child `56e39eed9bb83e00d8ca870edc31e4543f07e44c`; original evidence `83ed4065509fb55902a33c0e058aa42b385bdb7c`). Rename changes only the exact accepted project name, one history command with Undo/Redo/no-op. Save a copy downloads a detached same-schema scene with new root ID/name while original entity/source/shot IDs,accepted bytes/history/dirty/checkpoint/redo,selection/inspection and transient output settings remain unchanged. Fresh Open of the actual copy starts independent history and supports real environment/camera/material edits and PNG.

The extended final7-group run explicitly fresh-opens the renamed original as well as the independent copy,retains exact Unicode/whitespace and measures0 changed saved-shot pixels. The earlier complete native run/committed fixtures stay exact. Actual renamed9097B/SHA25624ba6b058847f1ffdd3baa0cd19e0e3079a2e4cac15b94c7b725d575d544dfd0; independent copy9094B/SHA256353637d26f68c3d4156cbafc3a540db122f1d072a09d03ab2937207bfc28203a; empty copy6240B/SHA25605857428271638097bc5e6599aca9c9d5e2de0e6a2b3e773df8d11022db1f4ab. Full actual files/IDs/names/shot-camera are in fixtures/project-actions/manifest.json. Original,renamed and fresh-copy1280x800 shot PNGs retain41500B/SHA256ed40b2f142ae4543d70a7ec2e3c901cc5895ff93644b82353a1ed5f863229b1f with0 differing decoded pixels. Independent accepted edits change the copied image; the original remains exact. Empty copied files retain complete sources/rig/environment/shots and exact authored RGB.

71 software tests,7 final real project-action groups,old Camera8/output8 and committed cold scene13/views14 pass. Headed Chrome155/Apple Metal-3 nonfallback. Invalid/Unicode/control/length,Cancel/Escape/IME/focus,no-op/checkpoint,clean/dirty/redo,URL/anchor/collision failures and actual Retry,existing drafts/pending output/delayed files,actual recovery/stale dialog,one URL and DPR3→1.25 are verified. Entire Viewport plus1,958 prior generated artifacts/223 protected tracked files remain exact. New immediate draft-lock button-state defect was repaired and its failure retained. The intermittent zero-delta initial drag remains unconfirmed; standalone final and old-Camera flows pass without weakening assertions. No pointer repair is claimed.

V1–v5 controls remain unavailable with existing Save/PNG semantics. Names/filename suggestions are distinct; no schema upgrade,physical filesystem overwrite/OS write guarantee,autosave/recovery/cloud/recent library or wider feature result. Next is ordered item3: clarify save state and freeze bounded recovery semantics before implementation. Other rows remain candidates requiring real provider checks. #2107/#2097,Integration/clean install/physical monitors/other hardware and release remain separate.

## Status rules

Current #2120 output checks are **pending**: actual integer PNG size/aspect, scene/custom solid output background without authored mutation, zero download on pre-start/running Cancel, readback/encoder/stale-device errors and safe retry/restoration. Camera saved-shot provenance already has its own committed proof; it does not complete these new output settings/states.

- **Native bounded**: a specific supported profile has app and actual flow evidence. Wider product scope is not complete.
- **Partial**: a useful subset exists; listed essential behavior is missing.
- **Missing**: the current new app has no feature/control/document contract for this outcome.
- **External dependency**: another owner must supply or qualify a stated capability. Record that dependency without blocking unrelated app work.
- **Later**: retained requirement outside the basic still-image milestone.

Every feature also records source availability, local implementation/actual flow, Integration adoption and release separately. Test counts do not substitute for a feature status. No aggregate percentage is assigned without a finite agreed feature set.

## Basic feature map

| ID / feature | New-app status at baseline | Concrete remaining outcome | Main existing requirement sources |
|---|---|---|---|
| F01 Import and retain CAD sources | Partial | Broader producer-approved feature/assembly profiles; explicit profile errors; keep native/Studio/Part boundaries visible. Current narrow Part/Studio/native Surface routes have separate proof. | #2097, #1048; [Native Source Import](https://github.com/barocss/barocss/wiki/Render-Editor-Native-Source-Import) |
| F02 Compose a multi-asset scene | Native bounded | Two Part assets/four actual fixture instances work; broader mixed-profile and larger scene support need separate admission. Do not relabel the old3/10 World metadata as rendered support. | #2106, #1092, #1113; [Native Surface Add](https://github.com/barocss/barocss/wiki/Render-Editor-Native-Surface-Add-Plan) |
| F03 Object lifecycle and organization | Native bounded (#2114) | Duplicate/rename/remove exact-ID instances,0..8 placements, complete retained sources/rig, history/files and matching-refresh deletion/clone retention now work. Explicit Place source body permits continued editing from empty. Multi-select/groups/search and source-asset removal remain later scope. | #1315, #1481, #1484, #1734, #1130; [Scene Object Tools](https://github.com/barocss/barocss/wiki/Render-Editor-Scene-Object-Tools) |
| F04 Select and inspect | Native bounded | Exact admitted GPU/Outliner identity works. Extend coherently to added light/camera entities and future multi-selection; keep approximate display picking distinct from CAD topology selection. | #1465, #1654, #1332, #1947; [Contextual Inspector](https://github.com/barocss/barocss/wiki/Render-Editor-Mixed-Object-Inspector) |
| F05 Move/Rotate/Scale in the canvas | Partial | Current numeric XYZ position/rotation and uniform scale exist. Real draggable gizmos, axis/local-world rules, pivot choice, reset and supported nonuniform scaling remain. Preserve one gesture/one history action and Escape rollback. | #1242, #1276, #1306, #1443, #1535, #1881; [Direct Gizmos](https://github.com/barocss/barocss/wiki/Render-Editor-Direct-Gizmos) |
| F06 Viewport navigation and framing | Native bounded (#2119) | Actual orbit/pan/wheel/Fit are local and leave accepted camera/history/checkpoint exact. Restore returns the saved shot; ordinary edits/history retain actual inspection. Real display-camera GPU picks pass at DPR2/3. Code `d12ca0180cf625e5c1521f9b8cf91916598a861d`, evidence `7427c760bd087f087db1bf8357224a3353df6a55`. Fit selected/orientation and broader composition remain later scope. | #2119, #1228, #1477, #1531, #1646, #1915; [Local Viewport](https://github.com/barocss/barocss/wiki/Render-Editor-Native-Local-Viewport-Plan) |
| F07 Render cameras and saved views | Native bounded (#2119) | Complete v6 copy supports1..4 stable-ID named shots, active camera consistency, Add/Set/Restore/select/rename/lens/projection/remove/reorder and history/no-op. Actual Save/fresh Open/re-edit/accepted-shot PNG passes, including equal names. Code `d12ca0180cf625e5c1521f9b8cf91916598a861d`, evidence `7427c760bd087f087db1bf8357224a3353df6a55`. Broader physical lens/DOF, hierarchy/gizmos/orientation/composition remain. | #2119, #1628, #2109; [camera requirements](https://github.com/barocss/barocss/wiki/Render-Editor-Product-Roadmap#blender-level-3d-creation-target--direct-owner-direction-2026-10-10) |
| F08 Basic material editing | Native bounded | Current color/roughness/metallic editing and files work. Keep a clear selected target and valid numeric correction. Textures, material graphs and legacy source shader profiles are not implied. | #1049; [Material Authoring](https://github.com/barocss/barocss/wiki/Render-Editor-Material-Authoring) |
| F09 Material workflow | Native bounded (#2115) | Native bounded [#2115](https://github.com/barocss/barocss/issues/2115): accepted-value Copy/Paste, exact-ID target draft, actual Preview/repeat/Cancel, one-command Apply/Undo/Redo, no-op redo retention and full v4 Save/fresh Open/re-edit/PNG. Code `f14adca49b14a44ea04712e7a9dfaa3d6c97d046`, evidence `453ee27a25127446a5a9349fc91c282cfc6fe1fc`. Libraries/presets/portable import/export/shared material links and qualified textures remain. Source/sibling/rig/camera stay exact; no schema or public consumer expansion. | #1565, #1577, #1676, #1917; [Material Preview](https://github.com/barocss/barocss/wiki/Render-Editor-Native-Material-Preview-Plan) |
| F10 Authored light objects | Native bounded (#2113) | Directional/point/spot Add/select/rename/edit/enable/remove, staged Apply/Cancel, Undo/Redo and full v3 Save/fresh Open work, with four lights maximum. Light gizmos and broader rig management remain later scope. | #1445, #1582, #1585, #1616, #1868, #1882; [Authored Light Objects](https://github.com/barocss/barocss/wiki/Render-Editor-Authored-Light-Objects-Plan) |
| F11 Point and spot light editing | Native bounded (#2113) | Point position/range and spot direction/cone/penumbra work in the same authored rig. Separate contributions and exact file identity are verified on the two-Part fixture. No photometric accuracy, unrestricted capacity or new consumer API claim. | #1445, #1624; [full light inventory](https://github.com/barocss/barocss/wiki/Render-Editor-Authored-Light-Objects-Plan#full-light-inventory-retained) |
| F12 Environment and render appearance | Native bounded (#2116) | Authored sky/ground hemisphere colors, ambient0..4, exposure multiplier0..8, ACES/None and background work in an explicit full v5 copy. Corrective Apply/Cancel, one-command history/no-op, actual Save/fresh Open/re-edit/PNG, retained scene authority and always-on HiDPI are verified. Code `5a99864a5ba8972f4a62a8856ca28786bf8b0fc3`, evidence `a5c9cfde25164068229127eb97d444920a2417d9`. Ground geometry/shadows/HDRI/AO/quality remain separate qualified work. | #2116, #1049; [render controls](https://github.com/barocss/barocss/wiki/Render-Editor-Product-Roadmap#11-stage-6--animation-render-controls-and-bounded-export) |
| F13 Project management and recovery | Partial; Rename/copy native bounded complete (#2121) | V6 name-only history and independent new-ID named copy download/fresh Open/re-edit/PNG verified. Code/actual downloaded fixtures `f26324f38ace665d6b236df16803f5af2ef43f8a`, final evidence `a9be779815570b71fe0eaddd70fea8be17f2dc4f` (validation-only child `56e39eed9bb83e00d8ca870edc31e4543f07e44c`; original evidence `83ed4065509fb55902a33c0e058aa42b385bdb7c`). Original bytes/checkpoint/redo/inspection/output settings stay exact. Clear file state,bounded recovery/autosave/recent files remain. | #2121,#1136,#1153,#1163,#1927,#1961; [Unsaved Scene](https://github.com/barocss/barocss/wiki/Render-Editor-Applied-Unsaved-Scene) |
| F14 History and corrective input | Native bounded | Existing commands, source refresh and50-command history work. Every new entity/tool must join the same history and preserve invalid draft text, focus and accepted state. This is a requirement of each feature, not a reason to indefinitely defer features. | #1048/#1049; [interaction audit](https://github.com/barocss/barocss/wiki/Render-Editor-Interaction-Composition-Audit) |
| F15 Still-image output (#2120 active) | Native bounded accepted-shot PNG (#2119); wider output pending | Actual saved-shot baseline and export from a deliberately different inspection are both1280x800 with0 differing decoded pixels, same41500B/SHA256 ed40b2f142ae4543d70a7ec2e3c901cc5895ff93644b82353a1ed5f863229b1f. Different saved shot and inspection/restoration/DPR are verified. Code `d12ca0180cf625e5c1521f9b8cf91916598a861d`, evidence `7427c760bd087f087db1bf8357224a3353df6a55`. #2120 owns the active size/aspect/background/progress/cancel/error/settings workspace; acceptance is pending; other CAD/GLB formats remain separate. | #2119, #2098; [actual saved-shot proof](https://github.com/barocss/barocss/wiki/Rendering-Studio-Roadmap#actual-saved-shot-png-proof--native-2119) |
| F16 Source update and binding repair | Partial | Compatible refresh and matched/added/missing/incompatible diagnostics work. Safe manual remap remains a later contract after producer persistent IDs; never remap by name. | #2097, #2106, #1048 |
| F17 Coherent workspace and help | Partial | One Canvas, source groups and Object/Scene inspector exist. Entity-aware actions, discoverable shortcuts, concise limits/recovery help and accessible dialog/focus behavior must cover the new basic tools. | #1196, #1205, #1290, #1944; [Professional Workbench](https://github.com/barocss/barocss/wiki/Render-Editor-Professional-Workbench) |
| F18 Resource reliability and integration | External dependency / partial | Named current device-recovery checks exist; rejected construction cleanup #2107 is open. Complete affected lifecycle checks alongside delivered features; Integration owns shared adoption and broader product acceptance. | #2107, #2098, #674, #1254 |

## Product stages and functional order

The eight stages below follow the corrected current #2098 product roadmap. Stage numbers describe product coverage; they are not a command to stop all work at an unresolved external dependency.

| Stage | User result | Current boundary and next functional outcome | Exit criterion |
|---|---|---|---|
| RS1 CAD connection | Import supported original CAD and refresh it safely | Bounded current profiles and two-Part v2 work. Wider producer identity/approval remains with CAD; independent Editor features can continue. | A declared supported profile preserves source/revision/units/bindings across files and explicit updates. |
| RS2 Scene authoring | Compose and manipulate a useful scene | Pick/numeric pose/visibility/history exist. Native #2114 adds source-safe duplicate/remove/rename and explicit source-body placement with0..8 placements. Later: multi-select/groups, gizmos/reset/pivot. | Independent display instances retain original CAD authority; commands, real canvas interactions, Undo/Redo and files agree. |
| RS3 Material workflow | Reuse and safely adjust appearance | Native bounded [#2115](https://github.com/barocss/barocss/issues/2115): accepted-value Copy/Paste, exact-ID target draft, actual Preview/repeat/Cancel, one-command Apply/Undo/Redo, no-op redo retention and full v4 Save/fresh Open/re-edit/PNG. Code `f14adca49b14a44ea04712e7a9dfaa3d6c97d046`, evidence `453ee27a25127446a5a9349fc91c282cfc6fe1fc`. Libraries/presets/portable import/export/shared material links and qualified textures remain. Source/sibling/rig/camera stay exact; no schema or public consumer expansion. | A selected destination changes, the source/other objects remain exact, Cancel restores appearance and saved state reopens. |
| RS4 Lighting and staging | Arrange real illumination | **Native bounded #2113 lights and #2116 environment complete.** Full v5 saves hemisphere ambient/sky/ground, exposure multiplier, ACES/None and background while preserving the real rig/materials/sources/camera. Code `5a99864a5ba8972f4a62a8856ca28786bf8b0fc3`, evidence `a5c9cfde25164068229127eb97d444920a2417d9`. Ground geometry/shadows/HDRI/AO and broader staging remain; RS4 as a whole is partial. | Actual contributions, Apply/Cancel/history, complete Save/fresh Open/re-edit/PNG with stable scene authority. |
| RS5 Camera and composition | Inspect freely and choose an intended shot | **Native bounded #2119 complete.** Full v6 named shots, explicit capture/return, local navigation, camera commands and real saved-shot image/file proof. Code `d12ca0180cf625e5c1521f9b8cf91916598a861d`, evidence `7427c760bd087f087db1bf8357224a3353df6a55`. Fit selected/orientation, hierarchy/gizmos and broader lens/composition remain. | Inspection leaves saved camera unchanged; selected shot survives actual fresh Open and outputs its intended image. |
| RS6 Image output (#2120 supplied) | Export a reproducible intended image | **Accepted-shot PNG foundation verified in #2119** by actual Save/fresh Open/decoded comparison while inspection differs. Code `d12ca0180cf625e5c1521f9b8cf91916598a861d`, evidence `7427c760bd087f087db1bf8357224a3353df6a55`. #2120 is the active bounded output settings/size/aspect/background/progress/cancel/error/stale-state feature; proof is pending. | Chosen camera/settings/resolution produce an actual reproducible intended image. |
| RS7 Complete project and exchange | Name,save and continue supported work | Existing complete v1–v6 files/readers remain; #2121 v6 Rename/independent copy is native bounded complete. Code/actual downloaded fixtures `f26324f38ace665d6b236df16803f5af2ef43f8a`, final evidence `a9be779815570b71fe0eaddd70fea8be17f2dc4f` (validation-only child `56e39eed9bb83e00d8ca870edc31e4543f07e44c`; original evidence `83ed4065509fb55902a33c0e058aa42b385bdb7c`). Recovery/file-state and wider interchange remain partial. | Actual supported project reopens with all authored state and original source pins; copied work edits independently. |
| RS8 Composed product acceptance | Use the whole basic authoring flow reliably | Named local receipts exist. GPU cleanup #2107, shared Integration adoption and supported product acceptance remain separate. | CAD -> compose -> transform -> material -> multiple lights -> render camera -> Save/fresh Open -> re-edit -> PNG, at an exact supported integrated head. |

Completed bounded sequence: **Lights #2113 → Instances #2114 → Material #2115 → Environment #2116 → Camera #2119 → Image output #2120 → project Rename/Save a copy #2121**. Follow the ordered work list one action at a time. Item3 requires a bounded save-state/recovery contract; no bulk future Issues or downstream work are activated.

#2113 admits all three existing public light kinds under a finite rig contract. It requires one complete authored project, not another user-managed light sidecar. Existing v1/v2 and immutable scene/views consumers retain their meanings and pins. Do not broaden that leaf into gizmos, environment, materials or every later lighting feature.

CAD producer approval and GPU cleanup proceed under their existing owners alongside independent authoring work. Necessary validation accompanies each changed feature; repeated foundation checks do not replace missing basic tools. No dates or release promise follow from this order.

## Display resolution requirement

Every current and future display canvas uses actual devicePixelRatio, including values above2 and live display changes, within device texture limits. PNG uses explicit output pixels and restores the latest display ratio. This requirement comes from the human HiDPI instruction; it does not change project schemas or other owners’ paths.

## Current implementation decisions to freeze, not guess

1. Existing project v1/v2 retain exactly one `{intensity,direction}` light. #2113 adds an explicitly confirmed new v3 project copy with ordered0..4 directional/point/spot records. Old codecs/files and scene-v1/views-v1 consumers remain unchanged and reject v3; no new public consumer entry is admitted.
2. Old v1/v2/v3 retain source-output coverage on Open. #2114 explicitly adds v4 with0..8 subset placements and complete original manifests. Matching refresh retains duplicate multiplicity and deleted absence. Uniform scale remains unchanged; nonuniform transforms and source-asset removal need separate contracts.
3. #2119 v6 separates local inspection from saved active render shot and provides explicit Set/Restore. V1-v5 keep their old navigation/file semantics. Strict Y-up/FOV/degenerate bounds remain; arbitrary Top/roll and physical lens profiles require later admission.
4. Current materials are PBR scalar/color data. Legacy shader-source/uniform documents are historical requirements, not a current compatible material file. Start copy/presets/preview with the current admitted profile; add another material family only after public API admission.
5. #2113 uses public `@barocss/gpu/viewer` lights with total4, finite artist coefficients and metres/Y-up. Its key/fill/accent scene and four-total cap have real browser evidence. This does not certify every possible rig, other devices or broader hardware capacity.
6. #2116 explicitly adds a complete v5 environment copy with saved hemisphere colors/ambient/exposure/tone mapping and background. Old v1-v4 keep the exact original fixed environment. Ground geometry/shadows/HDRI/AO require later contracts.

## Long-term requirements retained

| Requirement group | Source | Disposition for the new product |
|---|---|---|
| Structured primitives and parametric creation | #1180, #1210, #1236; [Scene Object Tools](https://github.com/barocss/barocss/wiki/Render-Editor-Scene-Object-Tools), primitive-scene Wiki v1/v2/v3 | Later admitted scene-creation profile. Current CAD-import app does not have it. Reuse qualified public geometry, never the retired Editor. |
| Native Surface point/pole/shape editing | #1143, #1541, #1546, #1555, #1861 | CAD/provider-authoring boundary. Keep as requirement history; it is not a missing Rendering material or display-transform control. |
| General indexed mesh, texture/material language and mixed SDF/CAD rendering | #1236, #1183/#1184, #1049; [Authored Mesh Consumer](https://github.com/barocss/barocss/wiki/Render-Editor-Authored-Mesh-Consumer) | Separate provider/profile adoption after basics. No arbitrary mesh/GLB or shader-graph support is inferred. |
| Animation, keys, scrubbing, display/uniform tracks | #1255; [Source Animation](https://github.com/barocss/barocss/wiki/Render-Editor-Source-Animation) | Retain later authoring milestone. Do not confuse it with the current two-view sidecar or Virtual playback. |
| Physics proxy preview, Play/Pause/Step/Reset | #1050 | Optional future product contract; Game/Physics owners retain runtime/proxy semantics. Not a basic still-image completion criterion. |
| Native source/display asset export | #1901, #1908; legacy Stage6 | Separate original-source versus display-interchange outcomes with exact loss/units/revision rules. PNG does not complete them. |
| Higher render quality, shadows, offline/path tracing and video | Legacy Stage6 and current #2098 deferred scope | Later measured provider-backed options. No photorealism, video or commercial parity claim from the current renderer. |
| Production scale, accessibility, recovery, device support and release packaging | Legacy Stage7; #674/#1254, #2107 | Product gate after basic capabilities plus essential checks within each delivered feature. Publication/release remains separately authorized. |

No historical Issue is closed/reopened/reassigned by this inventory. A future executable child links the original requirement and states exactly what transfers. The old Wiki and original successful/failed evidence remain intact.

## How to maintain the roadmap

For every functional slice:

1. Before code, update its feature row with one active leaf, source requirement links, owner, exact supported contract and one user flow. State a concrete external dependency if needed.
2. At completion, record implemented behavior, actual visible/file result, exact native code/evidence heads and remaining limits. Update the canonical roadmap's feature status and next functional leaf in the same handoff.
3. Link software, real browser/file, Integration and release evidence separately. Keep unresolved functions visible after a smaller child closes.
4. Open a test-only leaf when there is a real defect, a changed behavior needing verification or a remaining release gate. Do not refill the queue with repeated recovery/file/hash checks while missing basic user actions have ready dependencies.
5. Refresh the source index when a requirement materially changes. Keep one current canonical roadmap plus this supporting source map; avoid append-only checkpoints that leave the visible page saying implementation has not started.

## Historical audit checkpoint

The earlier `2098-r2-two-asset-recovery` comment was a frozen test proposal only. At research commit `f953a360…`, product code still matched `394ebbe0…`; that audit wrote no product/test code and observed no new recovery failure. Preserve this checkpoint and proposal as history. The later native #2113 light and #2114 instance deliveries are recorded above. The recovery proposal remains inactive; the current canonical queue governs the next feature.
