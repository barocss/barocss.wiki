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

Canonical delivery status and the next executable leaf belong to [Rendering Studio Roadmap](https://github.com/barocss/barocss/wiki/Rendering-Studio-Roadmap) and [#2098](https://github.com/barocss/barocss/issues/2098). This page supplies the requirement-to-feature mapping. Planner is updating that canonical roadmap; this research does not overwrite its concurrent edits, create duplicate execution cards or transfer other owners' work.

## Product outcome and boundaries

A user imports a supported CAD model, composes a scene, selects and transforms its objects, assigns materials, places lights, chooses a render camera, saves/reopens the project and exports a still image. The same workspace must support that complete flow.

The immediate target is a usable scene and still-image editor. Existing long-term creation, geometry, animation and simulation requirements remain visible in the later backlog. CAD modeling belongs to CAD Studio and its public providers. World owns spatial/bookmark mapping; Game owns gameplay; Virtual owns directed playback. Their independent progress must not become a reason to stop basic Rendering authoring.

No legacy Editor controller, renderer, file codec or UI code is adopted. Historical requirements and defects are reused as product input. Current public engines are checked again before each implementation contract.

## Sources and current proof

The audit catalogued **103 title-matched legacy Render Editor Issues plus umbrella #1029:104 total (9 open,95 closed)** and **51 `Render-Editor-*` Wiki pages**, then compared their basic workflow requirements with the new app and current Studio receipts. This is a scoped requirements inventory, not a claim that every historical test or provider receipt was rerun.

- Historical source index: [legacy product roadmap](https://github.com/barocss/barocss/wiki/Render-Editor-Product-Roadmap), [#1029](https://github.com/barocss/barocss/issues/1029), [#1048](https://github.com/barocss/barocss/issues/1048), [#1049](https://github.com/barocss/barocss/issues/1049), and the topic pages below.
- Current owner direction: [Studio Product Roadmap](https://github.com/barocss/barocss/wiki/Studio-Product-Roadmap), [Studio Execute Operations](https://github.com/barocss/barocss/wiki/Studio-Execute-Operations), [#2097](https://github.com/barocss/barocss/issues/2097), [#2098](https://github.com/barocss/barocss/issues/2098).
- Current new-app baseline: `394ebbe0f65e6ffb0642473c363c38cf6d61f1c8`, local branch `codex/rendering-studio-execute`. No Integration adoption or product release is implied.
- Native first workflow: [#2098 receipt](https://github.com/barocss/barocss/issues/2098#issuecomment-6230511206).
- One-asset read-only data: [#2104](https://github.com/barocss/barocss/issues/2104#issuecomment-6230612220).
- Two-Part project editing: [#2106](https://github.com/barocss/barocss/issues/2106#issuecomment-6230754522).
- Two real named views: [#2109 final receipt](https://github.com/barocss/barocss/issues/2109#issuecomment-6230966110).
- Open external failure: [GPU rejected Viewer construction #2107](https://github.com/barocss/barocss/issues/2107).

The reproducible metadata/source hash ledger is `apps/rendering-editor/docs/roadmap/source-index.json`. Wiki audit snapshot: `9a966c5abd9ca6f1f0681673295114e19e544654`. The ledger records each historical Issue URL/state/title/body digest and each topic page's digest/headings. Historical CLOSED state stays separate from new-app implementation status.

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
| F03 Object lifecycle and organization | Partial | Duplicate/delete an instance with independent identity; rename display labels; clear selection after deletion; useful source groups. Later: multi-select/groups/search. Adding a second CAD source is not Duplicate object. | #1315, #1481, #1484, #1734, #1130; [Scene Object Tools](https://github.com/barocss/barocss/wiki/Render-Editor-Scene-Object-Tools) |
| F04 Select and inspect | Native bounded | Exact admitted GPU/Outliner identity works. Extend coherently to added light/camera entities and future multi-selection; keep approximate display picking distinct from CAD topology selection. | #1465, #1654, #1332, #1947; [Contextual Inspector](https://github.com/barocss/barocss/wiki/Render-Editor-Mixed-Object-Inspector) |
| F05 Move/Rotate/Scale in the canvas | Partial | Current numeric XYZ position/rotation and uniform scale exist. Real draggable gizmos, axis/local-world rules, pivot choice, reset and supported nonuniform scaling remain. Preserve one gesture/one history action and Escape rollback. | #1242, #1276, #1306, #1443, #1535, #1881; [Direct Gizmos](https://github.com/barocss/barocss/wiki/Render-Editor-Direct-Gizmos) |
| F06 Viewport navigation and framing | Partial | Orbit/pan/zoom and Fit all exist. Separate temporary inspection view from saved render camera; Fit selected, clear orientation actions and focused shortcuts remain. Ordinary inspection should not repeatedly dirty project camera/history. | #1228, #1477, #1531, #1646, #1915; [Local Viewport](https://github.com/barocss/barocss/wiki/Render-Editor-Native-Local-Viewport-Plan) |
| F07 Render cameras and saved views | Partial | Numeric camera/projection and exactly two named perspective views work through an exact-base sidecar. General camera entity management, rename/update/delete/reorder views and explicit active render camera are not implemented. | #1628, #2109; [legacy camera requirements](https://github.com/barocss/barocss/wiki/Render-Editor-Product-Roadmap#blender-level-3d-creation-target--direct-owner-direction-2026-10-10) |
| F08 Basic material editing | Native bounded | Current color/roughness/metallic editing and files work. Keep a clear selected target and valid numeric correction. Textures, material graphs and legacy source shader profiles are not implied. | #1049; [Material Authoring](https://github.com/barocss/barocss/wiki/Render-Editor-Material-Authoring) |
| F09 Material workflow | Missing | Preview/Cancel/Apply, copy between objects, reusable bounded presets and material import/export using the current material profile. New-app copy must preserve destination identity and never link equal names accidentally. | #1565, #1577, #1676, #1917; [Material Preview](https://github.com/barocss/barocss/wiki/Render-Editor-Native-Material-Preview-Plan) |
| F10 Authored light objects | Missing | Add/select/rename/enable/delete multiple independent lights; edit color/intensity/direction; Undo/Redo; Save/fresh Open. A single global directional setting is not this feature. | #1445, #1582, #1585, #1616, #1868, #1882; [Authored Light Objects](https://github.com/barocss/barocss/wiki/Render-Editor-Authored-Light-Objects-Plan) |
| F11 Point and spot light editing | Missing | Point position/range and spot direction/cone/penumbra with real rendered effects and saved entity identity. Reuse current public Viewer lights; verify each selected profile. Keep these requirements after the first directional-object leaf. | #1445, #1624; [full light inventory](https://github.com/barocss/barocss/wiki/Render-Editor-Authored-Light-Objects-Plan#full-light-inventory-retained) |
| F12 Environment and render appearance | Partial | Background editing exists. Expose supported ambient/sky/ground/exposure/tone mapping with saved data and truthful limits. Shadow/quality controls require their own current provider admission; no fake photorealism settings. | #1049; [render controls](https://github.com/barocss/barocss/wiki/Render-Editor-Product-Roadmap#11-stage-6--animation-render-controls-and-bounded-export) |
| F13 Project management and recovery | Partial | New/Open/download Save and dirty guards exist. Project rename, explicit Save copy/duplicate, clear file state and actual recoverable workspace/autosave remain. A v2 conversion copy does not satisfy general project duplication. | #1136, #1153, #1163, #1927, #1961; [Unsaved Scene](https://github.com/barocss/barocss/wiki/Render-Editor-Applied-Unsaved-Scene) |
| F14 History and corrective input | Native bounded | Existing commands, source refresh and50-command history work. Every new entity/tool must join the same history and preserve invalid draft text, focus and accepted state. This is a requirement of each feature, not a reason to indefinitely defer features. | #1048/#1049; [interaction audit](https://github.com/barocss/barocss/wiki/Render-Editor-Interaction-Composition-Audit) |
| F15 Still-image output | Native bounded | Actual PNG with chosen dimensions works. Add explicit render-camera/output choice and supported background/render settings as those features arrive. PNG, original CAD export and display GLB remain separate formats. | #2098; [bounded export](https://github.com/barocss/barocss/wiki/Render-Editor-Product-Roadmap#11-stage-6--animation-render-controls-and-bounded-export) |
| F16 Source update and binding repair | Partial | Compatible refresh and matched/added/missing/incompatible diagnostics work. Safe manual remap remains a later contract after producer persistent IDs; never remap by name. | #2097, #2106, #1048 |
| F17 Coherent workspace and help | Partial | One Canvas, source groups and Object/Scene inspector exist. Entity-aware actions, discoverable shortcuts, concise limits/recovery help and accessible dialog/focus behavior must cover the new basic tools. | #1196, #1205, #1290, #1944; [Professional Workbench](https://github.com/barocss/barocss/wiki/Render-Editor-Professional-Workbench) |
| F18 Resource reliability and integration | External dependency / partial | Named current device-recovery checks exist; rejected construction cleanup #2107 is open. Complete affected lifecycle checks alongside delivered features; Integration owns shared adoption and broader product acceptance. | #2107, #2098, #674, #1254 |

## Proposed product order

This order is based on missing user actions and ready app/provider seams. It is a prioritization input for the canonical roadmap, not a dispatch into legacy Issues.

| Stage | User result | Functional slices | Exit criterion |
|---|---|---|---|
| B0 Existing foundation | Open CAD and produce a basic image | Retain current imports, selection, numeric transforms, basic material, two-Part files, PNG and named-view/data handoffs. | Existing native receipts stay intact. Label the admitted profiles. Do not spend the next iteration repeating the foundation's passed tests. |
| B1 Light authoring — next | Place and edit scene illumination | First independent directional light entities; then point and spot controls. Freeze explicit new saved light/entity contract and preserve v1/v2/read-only pins. | Add two lights, select/edit each, disable/remove one, Undo/Redo, actual Save/fresh Open/re-edit, distinct rendered effects. Point/spot stay explicit follow-up rows until delivered. |
| B2 Scene composition and direct manipulation | Build a useful scene without repeatedly importing CAD | Instance duplicate/delete/rename; numeric reset and pivot; real Move/Rotate/Scale gizmos; supported local/world/scale policy. | Two instances share source authority but have independent display edits; real canvas gesture, Cancel, one history action, Save/fresh Open. Schema rules for deleting source output instances are explicit. |
| B3 Camera and material workflow | Inspect freely and commit the desired image | Local viewport versus render camera, Fit selected/orientation; update/manage saved views; material Preview/Cancel/Apply and copy/presets. | Inspection leaves saved render camera unchanged until explicit Set; cancel restores accepted appearance; saved selected material/view reopens accurately. |
| B4 Project and output finish | Name, continue and export real work | Rename/Save copy/project recovery; supported environment/output settings and contextual help. | Genuine named project reopened in a fresh session, then changed and rendered through the chosen camera/settings without source/identity loss. |
| B5 Basic-product acceptance | One consistent production-style authoring loop | Fix real defects in B1-B4; apply the outstanding provider fix and perform the affected integration/lifecycle flow. | One supported CAD scene -> compose objects -> transform -> material -> multiple lights -> render camera -> Save/fresh Open -> re-edit -> PNG. Exact supported profiles/limits documented. |

B1 should start with the smallest complete visible light-entity flow. It must not stop permanently at another global intensity slider. B2-B4 remain visible now; they must not disappear while B1 is implemented. Cad producer approval and the GPU cleanup dependency proceed under their existing owners alongside independent authoring work. No dates or release promise follow from this order.

## Current implementation decisions to freeze, not guess

1. Existing project v1/v2 store exactly one `{intensity,direction}` light. Multiple light entities need an explicit compatible new contract/extension and migration choice. Keep scene-v1/views-v1 and their consumers pinned. Do not add fields silently to old files.
2. Existing instance placement has uniform `scale:number`; source-output coverage is required on Open. Delete-instance behavior and nonuniform transforms need deliberate document rules. A button alone cannot complete those features.
3. Existing navigation changes the authored camera through editor history. A local viewport must separate temporary inspection from render-camera authority and define explicit Set/Restore actions. Current strict Y-up camera files must not be widened accidentally for a Top shortcut.
4. Current materials are PBR scalar/color data. Legacy shader-source/uniform documents are historical requirements, not a current compatible material file. Start copy/presets/preview with the current admitted profile; add another material family only after public API admission.
5. The current public `@barocss/gpu/viewer` exports directional, point and spot light types. This is a ready API lead, not actual multi-light app acceptance or a hardware-capacity claim. Freeze bounded counts/fields and verify real images in the new app.
6. Current environment values are fixed inside the viewport while only background is authored. Environment UI requires saved authority as well as a visible effect.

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

## Audit checkpoint

The earlier `2098-r2-two-asset-recovery` comment was a frozen test proposal only. At this owner-directed roadmap checkpoint, no new test/product code was written and no new recovery failure was observed. That proposal is not the next active feature. Product checkpoint stays clean at `394ebbe0…`; this change adds research/documentation only. The current canonical next contract is being prepared by Planner for authored light objects.
