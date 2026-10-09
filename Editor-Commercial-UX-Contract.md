# Commercial Editor UI and UX Contract

Status: direct owner requirement, 2026-10-10. This is a product and delivery contract, not a claim of completed commercial quality.

## Products and responsibilities

Both products target commercial authoring workflows. The initial executable checkpoints are limited slices; their completion does not establish commercial parity.

| Product | Reusable module | Full shadcn application | Current milestone |
|---|---|---|---|
| CAD Editor | `packages/barocss-cad-editor` | `apps/cad-editor` | [#1043](https://github.com/barocss/barocss/issues/1043): native Surface edit, accepted document, Save/Open |
| Render Editor | `packages/barocss-render-editor` | `apps/render-editor` | [#1047](https://github.com/barocss/barocss/issues/1047): scene source, camera, accepted history, Save/Open |

The module owns reusable sessions/controllers, React bridges, panels, slots and callbacks. The application owns menus, routes, file transport, workspace layout and complete task composition. Engine algorithms remain with CAD/GPU/Viewer/Physics/Loader. Integration alone owns common root/lock/dev registration [#1051](https://github.com/barocss/barocss/issues/1051).

## User-facing information

The main workspace shows only information needed for the current task:

- Document title and concise unsaved/draft state.
- Object names, current selection and relevant tools.
- Editable properties with native units and field-level validation.
- Short action labels, explicit command completion/cancellation and actionable errors.
- A persistent, stable viewport and useful navigation/selection feedback.

Do not place architecture explanations, public API signatures, internal IDs/revision dumps, SHA/build/test evidence, prototype disclaimers, planned-feature lists or roadmap prose in ordinary task panels. Stable human-readable object names are primary; raw identity/provenance is inspectable only when useful through an advanced details/help surface.

Put extended explanations and capability limitations in contextual Help, a manual, README and Wiki. A limitation affecting the attempted operation must still be explained at that operation: what is unsupported, what was retained and the next valid action. Do not replace honest error handling with hidden refusals.

Prefer progressive disclosure: basic properties first; relevant advanced controls on request. Tooltips identify actions/shortcuts; they do not contain a feature specification. Developer diagnostic data may remain available to evidence tools without becoming app copy.

## Workspace and command behavior

| Area | Requirement | Current boundary |
|---|---|---|
| Layout | Clear hierarchy: document/file actions, tools, object tree, viewport, contextual inspector. Use restrained spacing and consistent shadcn controls. | No requirement to duplicate another editor's full layout. |
| Selection | Tree and inspector agree on the active authored object. Distinguish hover, selected and pending edits. | Do not imply precise canvas picking where the provider lacks it. |
| Commands | Every authored operation has a clear start, preview/draft, commit and cancel path appropriate to that operation. | First controls expose only admitted native operations. |
| Properties | Show useful names and units; retain typed drafts and IME input. Invalid Apply preserves accepted state and gives a concise correction. | Technical limits remain documented per capability. |
| History | Undo/Redo availability and dirty/draft status are understandable; view navigation and native authoring are distinguished. | Follow each module's frozen history/serialization contract. |
| Files | New/Open/Save have consistent discoverable menus and meaningful file identity/status. Resolve actual dirty conflicts with Apply/Discard/Cancel. | Browser download initiation is not proof of disk persistence. |
| Errors | Field error or compact stable notice; detailed causes are expandable. Keep viewport dimensions and focus stable. | Real defect [#1058](https://github.com/barocss/barocss/issues/1058) tracks refusal-induced Render viewport resizing. |
| Accessibility | Named controls, visible focus, keyboard escape/confirmation, readable contrast, logical focus order. Preserve editable text and composition behavior. | Check the current workflow; wider accessibility acceptance is a later tracked stage. |
| Empty/loading/recovery | Useful initial task, explicit current loading state and recoverable failure. Keep accepted authored data available when presentation fails. | Do not claim prior pixels survive context loss or failed recovery. |
| Availability | Expose supported actions. For a blocked required action, explain its actual dependency in Help/context. | No dummy functional buttons or decorative future toolbars. |

## Feature and UX inventory by stage

Each editor maintains its detailed roadmap below. For every feature record: user task, interaction, document authority, real provider/API dependency, refusal/recovery, keyboard/focus behavior, limits, linked Issue and evidence status.

| CAD stage | User workflow and UX scope | Tracking |
|---|---|---|
| Foundation | Open, select, inspect, edit native Surface fields, Apply/Discard, Undo/Redo, download/Open/re-edit. | #1043; draft/selection transitions #1044 |
| Document inventory | Complete authored body inventory, qualified selection, explicitly bounded visible set and fit. | #1045 |
| Parametric features | Feature creation/edit/recompute, dependency references and failed-feature recovery. | #1046 and CAD native contracts |
| Sketches/constraints | Sketch plane, geometry tools, constraints, degrees of freedom, solver feedback. | CAD roadmap dependencies; not an implemented first-stage tool set |
| NURBS/freeform | Control geometry, refinement, construction, continuity/curvature inspection. | Actual native capability-specific Issues; degree/query/display support stated separately |
| Topology/assembly | Native faces/edges, joins, parts/instances, placement/mates and qualified selection. | Closed Shell/Boolean/mates dependencies remain explicit |
| Exchange/drawings/quality | Import diagnostics, engineering queries, drawing views, recovery, scale and measured quality. | Scoped provider and editor Issues before implementation |

| Render stage | User workflow and UX scope | Tracking |
|---|---|---|
| Foundation | Multi-object source and camera authoring, inventory, diagnostics, Apply/Discard, history and file lifecycle. | #1047; stable refusal UI #1058 |
| Native asset composition | Load original CAD definitions, qualified tree/selection and actual Viewer scenes. | #1048 |
| Appearance | Supported material/uniform/light/camera authoring with contextual inspector and real preview. | #1049 |
| Simulation preview | Explicit edit/play/pause/reset modes and source-linked initial configuration. | #1050; real Physics limits |
| Combined view | Shared depth/selection across SDF and native mesh when an actual provider seam is ready. | Separate GPU/Viewer contracts; not current first-milestone evidence |
| Animation/render/export | Author tracks/render settings, playback and export with explicit supported output. | Detailed Render roadmap candidate contracts |
| Product quality | Recovery, accessible authoring, scaling and release readiness. | Later measured acceptance; broad campaigns remain deferred for now |

No feature is marked implemented from a mockup, reference screenshot, Issue creation or a provider's unrelated test. Use planned, native, prototype-integrated and fully-validated labels with exact evidence. Keep the user's feature inventory separate from implementation receipts.

## Reference review and execution

Study established editors' task flows when designing each feature: information hierarchy, selection, command lifecycle, contextual properties, file behavior and recovery. Record the observed pattern, our design decision, native dependency and source link. External implementation is a reference; it does not replace our engine or establish our capability.

Before each owned Issue, freeze a short user story and interaction states as well as the functional contract. Update the Wiki feature inventory and link the Issue. Each Execute chooses its own ready work; Planner reviews roadmap coverage, missing dependencies and duplicate cards.

During the already-required short actual workflow, inspect the screen and keyboard/focus behavior as well as native/file/runtime results. Preserve first failures and fix concrete defects. Do not add a broad test, independent reader, packed parity or whole-workspace campaign for this refinement. Continue implementation after affected build and focused real flow.

The two precise roadmaps remain authoritative for feature details:

- [CAD Editor Product Roadmap](CAD-Editor-Product-Roadmap)
- [Render Editor Product Roadmap](Render-Editor-Product-Roadmap)

## Official reference patterns

These are design references, not runtime dependencies or compatibility evidence. Recommendations are adapted to our actual provider contracts.

| Reference | Observed design pattern | Our decision |
|---|---|---|
| [FreeCAD interface design](https://freecad.github.io/Website/dev/design/elements/) | Consistent task panels with common controls first and expandable advanced settings. | CAD selection opens contextual properties; optional Details/Help holds technical explanations. |
| [Onshape Feature Basics](https://cad.onshape.com/help/Content/PartStudio/feature_basics.htm) | Selection-aware feature fields, keyboard navigation, explicit accept/cancel and local error feedback. | Consistent Apply/Discard, supported Escape behavior, preserved drafts, actionable field errors; selection changes resolve actual draft conflicts. |
| [Onshape Document Management](https://cad.onshape.com/help/Content/Document/document_management.htm) | Distinct editable workspaces, history and immutable versions. | Clearly distinguish current document, pending edits and file status; persistent versions/recovery stay planned until actual storage exists. |
| [Babylon Editor scene composition](https://editor.babylonjs.com/documentation/basics/composing-scene) | Graph, preview, inspector and assets organized around scene composition. | Render inventory and contextual inspector surround the viewport; source authoring is a focused editing area. Future CAD/material asset panels reuse this hierarchy. |
| [Blender viewport navigation](https://docs.blender.org/manual/en/latest/editors/3dview/navigate/introduction.html) | Visible orientation and camera navigation controls. | Discoverable navigation and reset use actual camera provider APIs; no unsupported picking/gizmo capability is implied. |
| [Blender recovery](https://docs.blender.org/manual/en/latest/troubleshooting/recover.html) | Separate backup/recovery workflows for saved and unsaved work. | File lifecycle is explicit now; autosave/recent files/recovery require actual persistence contracts in later Issues. |

First-stage constraints remain binding: CAD Curve is read-only in #1043; Render inventory selection is not precise SDF canvas picking; browser download status stays truthful. Future commercial controls appear only when their native and host contracts are ready.

## Current executed checkpoint ledger — 2026-10-10

| Editor | Actual owned evidence | Remaining acceptance |
|---|---|---|
| CAD CE-F01 | [#1043 native receipt](https://github.com/barocss/barocss/issues/1043#issuecomment-6083940974), immutable `397ac1e591375d8b5ce67ffc859bebcbd98db409 -> dadc5bc7fddfb0f7c6d40994b73f4d743378edc5`. Exactly35 package/app files, clean author checkout, affected library/app builds and final same-child source009/compiled003 flows passed. Actual download, fresh Open/re-edit, unchanged Curve, genuine field/file/Viewer refusals, history/lifetime and Help keyboard/focus were observed. Main task UI and contextual Help are separated. | Sole Integration adoption and shared registration #1051 remain separate. #1044 draft/selection transitions is the author's next selected functional work. This two-asset Surface/Curve profile is not general commercial CAD acceptance. |
| Render RE-M1 | [#1047 native receipt](https://github.com/barocss/barocss/issues/1047#issuecomment-6084084763), immutable `397ac1e591375d8b5ce67ffc859bebcbd98db409 -> 444644354c799cdec6271916f929b1e190ced96e`. Exactly31 package/app files, clean checkout, affected builds and explicit published-map root/React/types/CSS passed. Actual Chrome source edits, camera/history, saved file/fresh Open/re-edit, invalid/allocation refusals, combined Open compensation, context loss/unavailable/explicit recovery and resource/listener/observer cleanup passed. #1058/#1060 repairs are native verified; first failures remain. | Sole Integration adoption and shared registration #1051 remain separate. Original-native composition #1048 needs Viewer restriction/replacement contract #1061. Refined error category/action/count follow-up #1066 remains separate from this functional receipt. No all-device/IME/commercial parity is claimed. |

Planner inspected the actual CAD source009 initial screenshot, existing source009/compiled003 files, and the Render restorable-browser/source-browser.json, 44464435-compiled/compiled-flow.json, immutable handoff and accepted-app.png. No extra runtime campaign was run. All earlier author failures remain preserved. A clean native author checkpoint does not establish current shared-app availability, npm publication or full commercial quality.

Render Stage5's bounded common-depth provider is [GPU #1059](https://github.com/barocss/barocss/issues/1059), currently PLANNED: exact public envelope, shared clip/depth semantics, ownership and budgets require a freeze before implementation. It does not gate either editor's startup. Existing native Curve/Surface shared-depth evidence does not prove SDF/native Surface cross-pipeline occlusion.

## Ready refinement from observed UI — #1066

[Render error task-state refinement #1066](https://github.com/barocss/barocss/issues/1066) follows the actual accepted-app screenshot after a deliberate allocation refusal: Diagnostics0 accompanies one presentation error, raw allocation copy and a live preview/recovery action. The controller correctly retains accepted data and clears its error after successful recovery. This card refines count/category, concise actionable copy, optional technical Details and appropriate actions for retained versus unavailable preview. It does not reopen the context-recovery defect or erase native #1047 acceptance. Owned React/app paths and one same short real flow are frozen; the author chooses its own ready work order.
