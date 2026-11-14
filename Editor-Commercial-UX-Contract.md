# Commercial Editor UI and UX Contract

Status: direct owner requirement, 2026-10-10. This is a product and delivery contract, not a claim of completed commercial quality.

## Products and responsibilities

Both products target commercial authoring workflows. The initial executable checkpoints are limited slices; their completion does not establish commercial parity.

| Product | Reusable module | Full shadcn application | Current milestone |
|---|---|---|---|
| CAD Editor | `packages/barocss-cad-editor` | `apps/cad-editor` | #1128 derivatives/curvature merged `262b83c7`; #1133 friendly names merged `dc6f5006`. #1140 unsaved replacement is native complete `1781f45c`; #1135 original Curve length is native complete `740251d8`, with source/compiled seven-stage author flows. Their serial adoption and later integrated checks remain separate; broader commercial scope is open. |
| Render Editor | `packages/barocss-render-editor` | `apps/render-editor` | #1130 contextual inspector merged `b92dae92`; #1136 scene title merged `0013d25d` (exact native `b92dae92`→`1db90e7b`, six owned blobs checked). #1143 applied Surface point is native complete `c776e14e`; #1153 independent scene duplication is native complete `80e3516c`. Serial adoption and later integrated checks remain pending. |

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
| Files | New/Open/Save have consistent menus and meaningful file identity/status. Resolve pending-field conflicts with Apply/Discard/Cancel. Before replacing accepted unsaved content, separately offer Download copy, explicit Continue without downloading and Cancel. | A valid accepted edit can be dirty with no pending fields. Cancellation keeps document/history/frame. Browser download initiation is not proof of disk persistence. |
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

- [CAD Editor Product Roadmap](https://github.com/barocss/cad/wiki/CAD-Editor-Product-Roadmap)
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

## Historical native startup checkpoint ledger — 2026-10-10

| Editor | Actual owned evidence | Remaining acceptance |
|---|---|---|
| CAD CE-F01 | [#1043 native receipt](https://github.com/barocss/barocss/issues/1043#issuecomment-6083940974), immutable `397ac1e591375d8b5ce67ffc859bebcbd98db409 -> dadc5bc7fddfb0f7c6d40994b73f4d743378edc5`. Exactly35 package/app files, clean author checkout, affected library/app builds and final same-child source009/compiled003 flows passed. Actual download, fresh Open/re-edit, unchanged Curve, genuine field/file/Viewer refusals, history/lifetime and Help keyboard/focus were observed. Main task UI and contextual Help are separated. | Sole Integration adoption and shared registration #1051 remain separate. #1044 draft/selection transitions is the author's next selected functional work. This two-asset Surface/Curve profile is not general commercial CAD acceptance. |
| Render RE-M1 | [#1047 native receipt](https://github.com/barocss/barocss/issues/1047#issuecomment-6084084763), immutable `397ac1e591375d8b5ce67ffc859bebcbd98db409 -> 444644354c799cdec6271916f929b1e190ced96e`. Exactly31 package/app files, clean checkout, affected builds and explicit published-map root/React/types/CSS passed. Actual Chrome source edits, camera/history, saved file/fresh Open/re-edit, invalid/allocation refusals, combined Open compensation, context loss/unavailable/explicit recovery and resource/listener/observer cleanup passed. #1058/#1060 repairs are native verified; first failures remain. | Sole Integration adoption and shared registration #1051 remain separate. Original-native composition #1048 needs Viewer restriction/replacement contract #1061. Refined error category/action/count follow-up #1066 remains separate from this functional receipt. No all-device/IME/commercial parity is claimed. |

Planner inspected the actual CAD source009 initial screenshot, existing source009/compiled003 files, and the Render restorable-browser/source-browser.json, 44464435-compiled/compiled-flow.json, immutable handoff and accepted-app.png. No extra runtime campaign was run. All earlier author failures remain preserved. A clean native author checkpoint does not establish current shared-app availability, npm publication or full commercial quality.

Render Stage5's bounded common-depth provider is [GPU #1059](https://github.com/barocss/barocss/issues/1059), merged locally at `f043159f971644a0890bded899d092fed8568309`. Its one-Sphere/one-Surface profile does not imply arbitrary mixed scenes. The pure original-source document foundation [#1092](https://github.com/barocss/barocss/issues/1092) is merged at `475791e5fb2a42dd27cf446c1c86727f29497a7e`, with the CAD importer registered at `7c8a1446139b02df52c56628da488056d8b3839f`. Actual mixed session/app consumption is active [#1099](https://github.com/barocss/barocss/issues/1099); integrated screen/file/recovery checks remain pending. Provider code availability and completed app UX are distinct stages.

## Ready refinement from observed UI — #1066

[Render error task-state refinement #1066](https://github.com/barocss/barocss/issues/1066) follows the actual accepted-app screenshot after a deliberate allocation refusal: Diagnostics0 accompanies one presentation error, raw allocation copy and a live preview/recovery action. The controller correctly retains accepted data and clears its error after successful recovery. This card refines count/category, concise actionable copy, optional technical Details and appropriate actions for retained versus unavailable preview. It does not reopen the context-recovery defect or erase native #1047 acceptance. Owned React/app paths and one same short real flow are frozen; the author chooses its own ready work order.


## Feature-level UX records — owner clarification, 2026-10-10

Maintain this record in each feature's existing GitHub Issue and link it from the owning roadmap. Extend an active Issue when its scope already matches; do not create a duplicate planning card. Both editors target commercial products. Each module selects ready work from real dependencies and retains its current implementation claim.

| Record | Required content |
|---|---|
| User task | Who performs the task, the initial document/selection, and the visible result. |
| Entry and controls | Where the action starts; exact concise labels, default values, units and relevant selection. |
| Interaction states | Start, raw draft, preview if supported, commit, cancel; loading, empty, error and recovery behavior when applicable. |
| Authority and history | Authored data versus display/simulation; what Apply, Undo/Redo and Save change or preserve. |
| Input and focus | Keyboard path, Escape/Enter policy, IME/text editing, modal focus return and selection transitions. |
| Supported workspace size | Declared minimum window and any supported compact layout; how users reach tools, Inspector, Apply/Cancel and File commands. Keep dirty/draft status visible at a named location when panels or navigation collapse. Do not infer mobile support from a CSS breakpoint. |
| Failure | Field or compact notice, retained input/data/viewport, and the next valid action. Technical details are expandable. |
| Dependencies and limits | Actual engine API and admitted profile; identify absent providers and a linked Issue. Never create inactive decorative tools. |
| Contextual Help | Command/inspector entry point, topic/manual anchor, actual supported profile and next valid action; closing Help returns focus and preserves raw drafts. |
| Reference decision | Official URL, review date, specific observed workflow, adopted or rejected choice and reason. A reference is not capability evidence. |
| Completion | Exact native/merge SHA, actual affected build and focused flow; separately record pending integrated and commercial validation. |

### Task copy and information placement

Use action and property labels such as `Add length`, `Height (mm)`, `Apply`, `Cancel`, `Position` and `Recover preview`. A field error states the correction, for example `Enter a positive height.` A presentation failure states the next action, for example `Preview unavailable. Recover preview to continue.` These are copy examples; they must match the actual failed operation and retained state before use.

Keep algorithms, feature lectures, public API names, revision diagnostics and capability inventories in contextual Help, manuals and Wiki. Show a consequential restriction beside the attempted action when the user needs it to decide. Routine panels should present useful controls, selection and concise status. Use the existing shadcn components and spacing consistently across each application.

### Current issue application

- CAD [#1097](https://github.com/barocss/barocss/issues/1097): Add/Edit/Remove length and explicit dependency repair rows; units, retained raw input, cancel/focus return and native authoring/history remain in the task contract.
- Render [#1099](https://github.com/barocss/barocss/issues/1099): edit original sources and camera/display input, apply one complete mixed frame, Save/fresh Open and re-edit; named profile limits and source-versus-preview errors remain clear.
- Follow the same record for later sketches, NURBS, assemblies, materials, lights, simulation and exports. A later feature appears as a tracked requirement until its real provider and executable scope are ready.

### Reference and observation practice

The official [Onshape Feature Basics](https://cad.onshape.com/help/Content/PartStudio/feature_basics.htm), reviewed 2026-10-10, documents selection-aware fields, Tab navigation, accept/cancel and contextual Help. Adapt those interaction principles to our actual CAD operations and shadcn UI; do not copy unsupported tools or geometry claims. Existing official FreeCAD, Blender and Babylon references above remain useful planning inputs; verify the relevant page or actual interface before recording a new observation.

Inspect ordinary menus-closed authoring and a relevant failure state during the feature's already-required focused actual flow. Record concrete layout, focus or copy defects in the existing Issue or a bounded linked bug. This does not add a separate broad visual/accessibility/device campaign or delay merged-code availability. Broader commercial acceptance stays tracked separately.

### Supported workspace layout record — 2026-10-10

The current Render styles contain compact-layout breakpoints, including a host rule that hides `.app-document-state` below760px. This is source observation, not an executed layout defect or a supported-device claim. Each editor declares its intended minimum workspace size and the compact-layout access path in the owning feature record. If a supported layout collapses an area, identify where Apply/File actions and unsaved/draft status remain reachable and visible. Observe one relevant supported size within the feature's existing focused flow when its layout changes; record a concrete failure in the matching Issue if found. Do not add a broad viewport/device campaign or an extra approval gate.


## Earlier code availability checkpoint — 2026-10-10

| Product | Actual availability | Current work / pending scope |
|---|---|---|
| CAD Editor | #1043 startup merged `338d586c08909459b02e3d42bcefe25d6d12d904`, with actual Integration receipt [6085003067](https://github.com/barocss/barocss/issues/1043#issuecomment-6085003067). Whole-source edit #1093 merged `0aa5ee031d2afd8aee0ae4461d179e9c38f218a0`. | #1097 length lifecycle merged `bf8114e4be163050e9d44f9eed1ae729fcb09478`; #1116 selected construction properties merged `7ff00c2b9d59ff089f06916474bfe8e258bd9446`. #1121 native IGES review source003/compiled002 completed and merged `d22f62de08c12cf49dd2a7cb0f856098c09761c1`; current #1128 derivatives/curvature inspection is selected. Later integrated validation and full commercial scope remain separate. Later merged screen/file/recovery checks remain tracked under #674; no commercial completion claim. |
| Render Editor | #1047 startup merged `7ba424b6cf2657a5c69db09acc716c71d104812a`, with actual Integration receipt [6085003634](https://github.com/barocss/barocss/issues/1047#issuecomment-6085003634). Refined error UI #1066 merged `00a6e6e6ece9f5bcdd1542a50ffc05f9e8a6c72e`; original-source mixed foundation #1092 merged `475791e5fb2a42dd27cf446c1c86727f29497a7e`. | #1099 bounded actual mixed viewport/file native flow is available and merged `04613b328e01d0efe802cac56de2d791f424361c`. #1113 original native-file import is available and merged `6a04c2bfea969c438fa6453e98dd54881a414d0a`. #1122 Position XYZ first source/API/file/actualGL flow completed and merged `1b8707a887c29ca5bd007fe3e190f1f834aad78d`; current #1130 inspector is a prepared candidate. Later integrated validation and full commercial scope remain separate. Later integrated checks remain under #674. |

This earlier checkpoint preserves what was known at those handoffs. Use the product table at the top and each owning roadmap for current work. No historical native or pending check is upgraded by a later merge.


## Commercial feature coverage and screen records — owner clarification, 2026-10-10

The complete product scope stays in the two owning roadmaps. Do not narrow either commercial product to its current prototype. Maintain one compact coverage row per user capability: stable feature key, user outcome, entry/inspector, native provider and limits, existing or linked child Issues, delivered subset, remaining scope, UX design state, native status, merged availability and actual product evidence. These columns are independent: available engine code does not mean a usable editor workflow exists. Historical receipts remain below the current summary.

Before implementing a selected feature, record its short screen specification in its existing Issue or linked Wiki section. Use a compact wireframe or annotated current screenshot when placement is unclear. Record the ordinary task view, edited/invalid draft and relevant failure/recovery view; empty/loading states only when applicable. Name visible controls, units, defaults, primary action, contextual Help and focus return. Reuse existing shadcn controls, spacing, typography and panel behavior. This is part of the functional contract, not a new review or approval gate.

| Information | Task workspace | Contextual Help or expandable details | Development records |
|---|---|---|---|
| Current task | Concise command, selected object, relevant properties, units, Apply/Cancel and state | Usage example and advanced options | User story and interaction contract |
| Input failure | Field correction and preserved draft | Relevant supported range or correction guidance | Exact provider error and first failure |
| Export decision | Format, selection, consequential loss/estimate and explicit download action | Full entity mapping, provenance, loss report and technical certification details | API, byte checks and executed evidence |
| Engine capability | Actual admitted controls | Supported profile and limits | SHA, dependencies, build/source graph and planned support |

Do not insert a feature-description paragraph, algorithm tutorial, roadmap card or benchmark/test badge into normal authoring panels. A concise restriction remains visible when it changes the user's decision. For example, an estimated construction volume must remain labeled as an estimate; a geometry export that omits feature history must state that loss at export review. Hiding such information in Help alone would make the operation misleading.

Each completed slice updates its current coverage row and manual topic. Keep normal authoring and failure-state observations within the already-required short real flow. Record the relevant viewport, layout, labels, input retention and keyboard/focus result from that flow. Create or reuse a bounded defect Issue for a concrete failure. Commercial acceptance across accessibility, recovery, representative models, scale and supported devices remains separate tracked work; do not run a broad campaign on this instruction.

### Current feature application

- CAD [#1121](https://github.com/barocss/barocss/issues/1121): concise Export IGES flow with format/selection and actionable losses. Use human-readable body names first; qualified identity and editable export IDs belong in secondary Details or advanced naming. A short decision summary may state Geometry only, History excluded and Names shortened/collisions when the actual report supports them. Never turn geometryLoss:none into a generic No loss claim. Full identity mappings, entity codes, signed-zero diagnostics and certification details belong in expandable report/Help surfaces. Preserve meaningful warnings, captured native bytes, raw fields and focus. Existing source/geometry limits remain honest.
- Render [#1122](https://github.com/barocss/barocss/issues/1122): Position with X/Y/Z and scene-unit labels. Original-mm conversion, source-versus-display semantics and numerical profile belong in the Surface position Help topic. Invalid raw input stays editable; no rendering or hidden Apply while typing.
- CAD #1116 measurement copy remains Volume estimate and Geometric centroid for its actual construction profile; do not imply certified Solid volume or a mass center.
- Owners maintain their full feature inventory and choose their next ready Issue from real dependencies. No global FIFO, second assignment, new engine or extra permanent Work follows from this clarification.

### Object and asset management coverage

Track rename, duplicate, remove and asset replacement explicitly as commercial user workflows under existing Render #1029/#1048 and the owning roadmap. Distinguish a human-readable display label from original native identity. Each operation needs actual selection, reference repair, draft conflict, history and file semantics before implementation. Existing source-text add/remove/reorder or a bounded original-source import does not prove a structured asset-management UI. Mark unsupported workflows planned and open a bounded child only when a real executable contract is ready; do not expand #1122 or assume a new AST writer.

### Reference decisions checked for this clarification

Official documentation was read; no external application UI run is claimed. [Onshape Feature Basics](https://cad.onshape.com/help/Content/PartStudio/feature_basics.htm) describes selection-aware dialogs, keyboard traversal, accept/cancel and contextual Help. Adopt those task principles only for our admitted native operations. [Babylon Editor scene composition](https://editor.babylonjs.com/documentation/basics/composing-scene) documents scene hierarchy, central preview, selection-specific inspector and assets. Adapt the information hierarchy to our Render workflow; gizmos, formats and renderer capabilities require our own tracked implementation. These references guide UX, not engine adoption or commercial parity.


## Latest inspected prototype task screens — 2026-10-10

Planner inspected saved native #1121 ordinary IGES decision screen and #1122 ordinary XYZ authoring screen, actual file/flow artifacts and exact native package/app blobs at the announced merges. #1121 presents named bodies, IGES/mm/selection and meaningful geometry/history/name-loss decisions with secondary naming/report details; actual captured file is1863bytes. #1122 uses Position XYZ in scene units and contextual Help; actual1780byte Save/fresh Open/re-edit preserves the full original source and asset revision. First Close CSS failure remains recorded, and the1122 buffer-null case is controlled injection in real GL, not a natural device failure. These observations add no new browser run or current merged-provider acceptance. The source-backed object-selection/inspector mismatch is tracked by1130. Commercial completeness, broad accessibility/device/IME/scale and release evidence remain open.


## Engine capability to editor workflow — direct owner direction, 2026-10-10

Direct owner message Sentinel_1c59904732b081919bc6b8d96b5db459 asks the two editors to focus on efficient authoring with actual CAD/GPU functions. They are distinct from the AI UI package @barocss/render and its #1126. Existing owners/current claims remain; no restart, new global priority or audit gate.

Each owning roadmap maintains a current capability-to-UI table. Cover public user capabilities in task families, not every validation/helper export as a separate button. Columns: user workflow, actual public provider/profile/limits and fixed code SHA, reusable/host entry, exposure mode (structured UI, source only, API only), exposed/missing/awaiting actual prerequisite, matching Issue and evidence stage. A missing UI transaction or consumer bridge is distinct from an absent native algorithm.

Group controls within select -> edit/properties -> preview/Apply -> Undo/Redo -> Save/fresh Open/re-edit. Show only the relevant contextual tools, defaults, units and keyboard actions. Native source/geometry/references and display/simulation state remain separate. Invalid drafts/refusals/recovery keep the declared authority. Technical explanations and internal evidence belong in contextual Help/manual/Wiki. Actual consequential restrictions remain at the decision.

Observed examples guide the table without claiming full coverage:

| Capability | Current boundary | Tracking |
|---|---|---|
| Full original Source0 Surface scalar edit | Actual #1071 source-preserving provider and #1093 editor transaction; selected degree/grid/field profile must be stated | Exposed structured workflow; remaining broader Surface control families stay separate |
| Original Curve coefficient edit | Old normal/Wide emits one-Curve source and selects degree1..3. Full-source degree1..5/64-pole writer #1134 is code available at shared `6cb37048`, retaining unedited siblings | Provider code is available; a Curve coefficient editor UI, qualified live-reference refresh and actual editor file/history/display acceptance remain separate missing workflows. Do not discard sibling objects or infer GUI completion |
| Original native analysis | Actual D2/curvature providers and #1128 editor query; #1135 adds original Curve length and interval estimates with its own degree1..3 profile, units and refusals | #1128 merged `262b83c7`; length #1135 native complete `740251d8`, awaiting serial adoption. Estimated uncertainty is not a certified bound; later integrated acceptance remains separate |
| Mixed object contextual properties | Actual oneSphere/oneSurface source/XYZ/color controls; local row selection is not rendered picking | #1130 is merged at `b92dae92`; hidden raw field validity and file guards remain. Later integrated validation stays separate. |
| Qualified material, light, topology and simulation | Check each actual provider and the selected editor presentation route; support elsewhere does not establish the current route | Reuse #1048/#1049 and owning native/consumer Issues; freeze any missing seam before controls |

Owners compare confirmed gaps with existing Issues before creating bounded functional children. Update this table alongside current implementation and its already-required short real flow. It must not turn into a broad test, permission or paperwork gate. Full B-Rep/freeform/part/assembly and rendering product targets stay in the owning roadmaps; native implementation, exact merge availability, real editor adoption and commercial validation are separate.
