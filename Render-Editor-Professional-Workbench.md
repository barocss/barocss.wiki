# A viewport-first Render workbench

Feature RE-U01. Prepared child of1029/1048 from actual merged `2b6fbd8a760381ea75ed8c9860273607bcf9bc82`, including camera1169 and Sphere1180. Direct owner says the current UI looks amateur and asks for a professional editor workspace. Status prepared; not implemented or verified.

Read-only observation of the user's52067 tab: two left columns for Workspace and Objects, always-open Source taking38% of the center, common Camera stacked above selected Surface, repeated document chrome. The user has a pending camera preview; that tab, source and preview are retained. New isolated host52069 is used for implementation/proof. All-state exact Render workbench/layout title searches found no bounded leaf.

## Visual and interaction direction

Visual thesis: neutral graphite surfaces, thin dividers, readable compact controls, one blue action accent and a dominant 3D viewport. Content plan: compact menu/file strip → document title/state/history → Scene/Projects browser, viewport, contextual Properties → optional Source/Problems drawer → concise status. No hero, cards, decorative gradients or technical feature prose.

Interaction thesis: clear hover/focus/active-tab feedback; real bounded pointer/keyboard panel resizing; explicit Source/Problems disclosure with input state retained. No animated dimensions or automatic error-driven canvas resizing. Error notices stay overlays and counts update in a fixed strip. Motion respects reduced-motion settings.

```
File  Edit  Workspace  Help                   Open  Save
Document name                  Draft / file state  Undo Redo
+----------------------+-----------------------------------+----------------------+
| Scene | Projects     | Perspective  Orbit Pan  Apply     | Object | Camera      |
| Sphere / CAD asset   |                                   | selected properties  |
| shown/stored objects |        actual 3D viewport         |                      |
|                      |                     view axes     |                      |
|                      | Source  Problems                   |                      |
|                      | optional source/diagnostics drawer |                      |
+----------------------+-----------------------------------+----------------------+
Status
```

Use existing shadcn menu/dialog/button primitives. The package offers one optional React projectBrowser slot; host-owned project routes/file/menu behavior stays in the app. Scene/Projects share one left dock, both stay mounted. Object/Camera share one right inspector, all Sphere/Surface/camera fields stay mounted. Object selection and corrective focus switch the relevant panel. No decorative Add, picking, transform, shading, lighting, animation or timeline controls.

Source starts collapsed. Its real textarea and state remain mounted. Edit source opens the drawer and focuses its existing textarea. Apply and Discard remain visible outside Source, so normal property authoring does not require code. Problems is explicitly opened; existing diagnostics, retained/unavailable notices and field correction controls remain reachable. Hidden raw fields still block complete Apply, File and camera Use. Tabs use named controls, roving keyboard navigation, hidden nonfocusable panels and stable focus return.

Left default220px/min180/max300; right default280px/min240/max360; center at least320px at declared minimum1000×760. Source default240px, min160, max360 and additionally bounded by actual center height so viewport remains at least220px. Resize separators support pointer capture/cancel and keyboard arrows/Home/End; widths/heights are local UI state, not file data. Retain the same mounted canvas/presenter; its existing resize path updates projection only. Pending camera preview/Source/raw authoring/revision/history are retained through layout actions.

Semantic Sphere/Surface/source/problem icons replace generic diamonds. An optional read-only view orientation SVG uses actual public GPU prepareCamera view basis from preview or accepted camera. It shows world-axis directions, not a selectable camera object, world grid, geometry marker or picking/gizmo algorithm. No projection kernel/parser/renderer is copied.

## Reference decision

Official indexed [Blender Regions5.1](https://docs.blender.org/manual/en/5.1/interface/window_system/regions.html) describes a prominent main region and compact editor headers with common tools. Indexed [Blender Areas5.0](https://docs.blender.org/manual/en/5.0/interface/window_system/areas.html) describes resizing editor areas by their borders. Adopt those task principles, not Blender engine/API or commercial parity. Direct latest manual opens failed402; only indexed official text was read, no external UI executed. Our actual native source/controls remain the contract.

## Owned paths and proof

NINE owned paths: package mixed-react.tsx, new mixed-workbench-layout.tsx, new mixed-workbench-icons.tsx, style.css, README; app mixed-app.tsx, style.css, README, new workbench-layout-flow.mjs. Package helper owns reusable layout/icons/React/CSS; app helper owns host chrome/slot/styles/Help. Primary owns documentation, cold-file flow, affected builds, actual CUA proof/commits/immutable handoff. Two existing helpers are not alone and preserve peers. No provider/session/controller/document/root/lock/dependency or old immutable handoff changes.

ONE focused actual CUA/WebGL2 flow at1000×760 plus normal desktop: genuine prior1961-byte saved25 original two-Surface+Curve document; dominant collapsed-source viewport, panel/tab/resize/keyboard/focus actions; camera preview while layout changes remains pending, Cancel; hidden Sphere/Surface invalid fields still refuse persistent Apply/File/cameraUse, corrective focus and Discard; Help; unchanged-layout Save25 byte-exact to original; radius edit through persistent Apply26/Undo27/Redo28, real Save28 → fresh native-picker Open28 → re-edit29 → actual Save29/cold complete native model/source/IDs/weights/knots/-0/camera/display unchanged except explicit Sphere edit/revision. Layout/selection/projection changes are not authoring and never saved. Record first failures, native completion, exact serial merge and later integrated UI/file/recovery separately. No broad tests/readers/packed/device/IME/recovery/parity/publication campaign. The cold script checks real files; CUA drives GUI.
