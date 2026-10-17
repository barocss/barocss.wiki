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

Canonical delivery status and the next executable leaf belong to [Rendering Studio Roadmap](https://github.com/barocss/barocss/wiki/Rendering-Studio-Roadmap) and [#2098](https://github.com/barocss/barocss/issues/2098). The [consolidated backlog index](https://github.com/barocss/barocss/wiki/Rendering-Studio-Backlog-Index) lists all historical source records. This page supplies the requirement-to-feature mapping. The latest completed native leaf is [#2116 authored environment](https://github.com/barocss/barocss/issues/2116). Code `5a99864a5ba8972f4a62a8856ca28786bf8b0fc3`, evidence `a5c9cfde25164068229127eb97d444920a2417d9`. Explicit full v5 copy saves sky/ground hemisphere light, ambient, exposure multiplier, ACES/None and background with corrective Apply/Cancel, history, actual Save/fresh Open/re-edit/PNG and retained source/material/instance/rig/camera. Always-on HiDPI and old v4 fixed-environment reset are verified. **Current: [#2119 Camera](https://github.com/barocss/barocss/issues/2119); next: Image output after actual Camera completion**. Ground/shadows/HDRI/AO, Integration, complete product acceptance and release remain separate. This supporting research does not overwrite concurrent canonical-page edits, create duplicate execution cards or transfer other owners' work.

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

Saved-shot PNG acceptance is explicit in [#2119](https://github.com/barocss/barocss/issues/2119#issuecomment-6232223604): actual Save/fresh Open, exact accepted shot ID/camera, decoded PNG equality against its baseline while temporary inspection differs, a distinct second-shot composition and inspection/latest-DPR restoration. **A local browser receipt now passes saved-shot PNG comparison; final committed Camera handoff is pending.** Planner independently verified the actual baseline and different-inspection export have the same41500B/SHA256 `ed40b2f142ae4543d70a7ec2e3c901cc5895ff93644b82353a1ed5f863229b1f`; this is generated local evidence, not a final native/Integration receipt. Actual file/image receipts will update F07 and output status; labels/JSON alone are insufficient.

## Status rules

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
| F06 Viewport navigation and framing | Local WIP; #2119 browser proof pending | Earlier orbit/pan/zoom and Fit all exist. #2119 local WIP separates temporary inspection from saved render camera; final actual pointer/pick/history/HiDPI proof is pending. Fit selected, orientation actions and broader composition remain later scope. | #1228, #1477, #1531, #1646, #1915; [Local Viewport](https://github.com/barocss/barocss/wiki/Render-Editor-Native-Local-Viewport-Plan) |
| F07 Render cameras and saved views | Local WIP; #2119 browser/file proof pending | Earlier numeric camera/projection and v1 two-view sidecar are qualified. #2119 now implements strict v6 shots/active camera and add/update/rename/remove/reorder controls in local WIP. Type-check,60 software tests and build pass; final native commit and actual camera/browser/file/image proof are pending. Broader camera composition remains later scope. | #1628, #2109; [legacy camera requirements](https://github.com/barocss/barocss/wiki/Render-Editor-Product-Roadmap#blender-level-3d-creation-target--direct-owner-direction-2026-10-10) |
| F08 Basic material editing | Native bounded | Current color/roughness/metallic editing and files work. Keep a clear selected target and valid numeric correction. Textures, material graphs and legacy source shader profiles are not implied. | #1049; [Material Authoring](https://github.com/barocss/barocss/wiki/Render-Editor-Material-Authoring) |
| F09 Material workflow | Native bounded (#2115) | Native bounded [#2115](https://github.com/barocss/barocss/issues/2115): accepted-value Copy/Paste, exact-ID target draft, actual Preview/repeat/Cancel, one-command Apply/Undo/Redo, no-op redo retention and full v4 Save/fresh Open/re-edit/PNG. Code `f14adca49b14a44ea04712e7a9dfaa3d6c97d046`, evidence `453ee27a25127446a5a9349fc91c282cfc6fe1fc`. Libraries/presets/portable import/export/shared material links and qualified textures remain. Source/sibling/rig/camera stay exact; no schema or public consumer expansion. | #1565, #1577, #1676, #1917; [Material Preview](https://github.com/barocss/barocss/wiki/Render-Editor-Native-Material-Preview-Plan) |
| F10 Authored light objects | Native bounded (#2113) | Directional/point/spot Add/select/rename/edit/enable/remove, staged Apply/Cancel, Undo/Redo and full v3 Save/fresh Open work, with four lights maximum. Light gizmos and broader rig management remain later scope. | #1445, #1582, #1585, #1616, #1868, #1882; [Authored Light Objects](https://github.com/barocss/barocss/wiki/Render-Editor-Authored-Light-Objects-Plan) |
| F11 Point and spot light editing | Native bounded (#2113) | Point position/range and spot direction/cone/penumbra work in the same authored rig. Separate contributions and exact file identity are verified on the two-Part fixture. No photometric accuracy, unrestricted capacity or new consumer API claim. | #1445, #1624; [full light inventory](https://github.com/barocss/barocss/wiki/Render-Editor-Authored-Light-Objects-Plan#full-light-inventory-retained) |
| F12 Environment and render appearance | Native bounded (#2116) | Authored sky/ground hemisphere colors, ambient0..4, exposure multiplier0..8, ACES/None and background work in an explicit full v5 copy. Corrective Apply/Cancel, one-command history/no-op, actual Save/fresh Open/re-edit/PNG, retained scene authority and always-on HiDPI are verified. Code `5a99864a5ba8972f4a62a8856ca28786bf8b0fc3`, evidence `a5c9cfde25164068229127eb97d444920a2417d9`. Ground geometry/shadows/HDRI/AO/quality remain separate qualified work. | #2116, #1049; [render controls](https://github.com/barocss/barocss/wiki/Render-Editor-Product-Roadmap#11-stage-6--animation-render-controls-and-bounded-export) |
| F13 Project management and recovery | Partial | New/Open/download Save and dirty guards exist. Project rename, explicit Save copy/duplicate, clear file state and actual recoverable workspace/autosave remain. A v2 conversion copy does not satisfy general project duplication. | #1136, #1153, #1163, #1927, #1961; [Unsaved Scene](https://github.com/barocss/barocss/wiki/Render-Editor-Applied-Unsaved-Scene) |
| F14 History and corrective input | Native bounded | Existing commands, source refresh and50-command history work. Every new entity/tool must join the same history and preserve invalid draft text, focus and accepted state. This is a requirement of each feature, not a reason to indefinitely defer features. | #1048/#1049; [interaction audit](https://github.com/barocss/barocss/wiki/Render-Editor-Interaction-Composition-Audit) |
| F15 Still-image output | Earlier PNG native bounded; saved-shot proof pending | Earlier actual PNG with chosen dimensions works. #2119 local WIP adds accepted-shot output while inspecting; a positive local receipt records decoded PNG equality after fresh Open and distinct-shot/restoration; Planner verified both output file hashes. Final immutable camera/evidence handoff remains pending. RS6 output settings/background/progress/cancel/error workflow follows actual Camera completion. PNG, original CAD export and display GLB remain separate formats. | #2098; [bounded export](https://github.com/barocss/barocss/wiki/Render-Editor-Product-Roadmap#11-stage-6--animation-render-controls-and-bounded-export) |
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
| RS5 Camera and composition | Inspect freely and choose an intended shot | Numeric camera and two-view sidecar exist. Local viewport versus saved render camera, Fit selected/orientation and scene-format shot/lens/view management remain. | Inspection leaves saved camera unchanged until explicit Set; the chosen shot/camera survives file reopen and renders coherently. |
| RS6 Image output | Export a reproducible intended image | Actual current-view PNG exists. Named-shot output settings and supported render controls follow camera/staging contracts. | The chosen camera/settings/resolution produce an actual image that matches saved authored intent. |
| RS7 Complete project and exchange | Name, save and continue supported work | v1/v2/v3 files, explicit complete subset-placement v4 and authored-environment v5 and immutable old consumers exist. General rename/Save copy/recovery and scene-format shots remain; complete authored state accompanies each feature. | One complete supported project reopens with all authored objects/materials/lights/cameras/settings and original source pins. |
| RS8 Composed product acceptance | Use the whole basic authoring flow reliably | Named local receipts exist. GPU cleanup #2107, shared Integration adoption and supported product acceptance remain separate. | CAD -> compose -> transform -> material -> multiple lights -> render camera -> Save/fresh Open -> re-edit -> PNG, at an exact supported integrated head. |

Current delivery order is **RS4 lights (#2113 native complete) -> RS2 instance lifecycle (#2114 native complete) -> RS3 material copy/draft (#2115 native bounded complete) -> Environment (#2116 native bounded complete) -> Camera (#2119 active) -> Image output (RS6)**. Each next bounded Issue follows the actual predecessor contract/receipt. #2119 is the single supplied Camera leaf. Its completion proof is pending; Image output is the next candidate from the real result, with no speculative output card. Other scene/material/staging/project gaps remain visible in their stages.

#2113 admits all three existing public light kinds under a finite rig contract. It requires one complete authored project, not another user-managed light sidecar. Existing v1/v2 and immutable scene/views consumers retain their meanings and pins. Do not broaden that leaf into gizmos, environment, materials or every later lighting feature.

CAD producer approval and GPU cleanup proceed under their existing owners alongside independent authoring work. Necessary validation accompanies each changed feature; repeated foundation checks do not replace missing basic tools. No dates or release promise follow from this order.

## Display resolution requirement

Every current and future display canvas uses actual devicePixelRatio, including values above2 and live display changes, within device texture limits. PNG uses explicit output pixels and restores the latest display ratio. This requirement comes from the human HiDPI instruction; it does not change project schemas or other owners’ paths.

## Current implementation decisions to freeze, not guess

1. Existing project v1/v2 retain exactly one `{intensity,direction}` light. #2113 adds an explicitly confirmed new v3 project copy with ordered0..4 directional/point/spot records. Old codecs/files and scene-v1/views-v1 consumers remain unchanged and reject v3; no new public consumer entry is admitted.
2. Old v1/v2/v3 retain source-output coverage on Open. #2114 explicitly adds v4 with0..8 subset placements and complete original manifests. Matching refresh retains duplicate multiplicity and deleted absence. Uniform scale remains unchanged; nonuniform transforms and source-asset removal need separate contracts.
3. Existing navigation changes the authored camera through editor history. A local viewport must separate temporary inspection from render-camera authority and define explicit Set/Restore actions. Current strict Y-up camera files must not be widened accidentally for a Top shortcut.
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
