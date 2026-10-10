# A viewport-first Render workbench

Feature RE-U01. [#1196](https://github.com/barocss/barocss/issues/1196), child of #1029/#1048. Native parent `2b6fbd8a760381ea75ed8c9860273607bcf9bc82` includes Camera #1169 and Sphere #1180. Direct owner asks for a professional editor workspace. Status **merged; integration validation pending**. Exact #1196 local merge `bcf20f8e3856f901a9b2e268aba9335d3e14c1fd` includes the native child; [merge ACK](https://github.com/barocss/barocss/issues/1196#issuecomment-6095637242). Clean native child `e67e7f66ea0da14ce30a17cb18935d1ab8d9670e`. [Native receipt](https://github.com/barocss/barocss/issues/1196#issuecomment-6095584696).

Read-only observation of the user's52067 tab: two left columns for Workspace and Objects, always-open Source taking38% of the center, common Camera stacked above selected Surface, repeated document chrome. The user has a pending camera preview; that tab, source and preview are retained. Isolated host 52069 was used during implementation; final clean proof and deliverable use strict port 52071. All-state exact Render workbench/layout title searches found no bounded leaf.

## Visual and interaction direction

Visual thesis: neutral graphite surfaces, thin dividers, readable compact controls, one blue action accent and a dominant 3D viewport. Content plan: compact menu/file strip → document title/state/history → Scene/Projects browser, viewport, contextual Properties → optional Source/Problems drawer → concise status. No hero, cards, decorative gradients or technical feature prose.

Interaction thesis: clear hover/focus/active-tab feedback; real bounded pointer/keyboard panel resizing; explicit Source/Problems disclosure with input state retained. No animated dimensions or automatic error-driven canvas resizing. Host errors use a bounded bottom-right overlay that leaves Apply, Discard and camera navigation reachable; counts update in a fixed strip. Motion respects reduced-motion settings.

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


## Native completion and actual use

Open the [local native preview](http://127.0.0.1:52071/mixed.html#/mixed/surface_study). Use Scene to select the shown Sphere or Surface. Use Projects to switch the existing host documents. Use Object for selected properties and Camera for position, target, field of view and advanced fields. Source starts closed. Edit source opens and focuses its existing field; Source and Problems toggle the bottom drawer. Apply and Discard operate the complete existing draft from the viewport header. Hidden invalid fields still require correction. Problems provides existing correction controls and reveals the required Object field.

Drag a separator, or focus it and press arrow keys, Home or End. Shift-arrow changes by 24 pixels instead of 8. Layout state stays local and is not saved. The declared minimum is 1000 × 760 CSS pixels. At this minimum the initial real canvas is 492 × 572 pixels; the older two-dock/always-source layout was 365 × 378. Maximum drawer sizing retains at least 220 pixels of real canvas height. Camera preview remains pending through dock, drawer and separator changes. Cancel view restores the accepted camera and original orientation. The view axes follow the actual camera basis and do not pick or move geometry. Help → Editor layout explains these controls and keeps drafts.

Three clean native commits cover exactly the nine frozen paths. Both affected builds PASS0 on Node 22.22.0 at final child e67e7f66. Actual CUA/IAB WebGL2 final flow on fresh strict port 52071 covered minimum 1000 × 760 and desktop 1280 × 800; hidden Sphere and native raw guards; refused file Apply; persistent Discard clearing raw input and stale host edit error; Source reveal/focus, Help and source-draft retention; local dock/keyboard/pointer bounds; camera preview across layout and exact Cancel; source-closed Apply 26, Undo 27, Redo 28; actual Save 28, fresh native-picker Open 28, re-edit 29 and actual Save 29. The deliverable resets viewport override to the normal 1280 × 720. Earlier unchanged pane code also had real left/right/bottom pointer checks.

The actual layout-only Save 25 equals the original 1961-byte file exactly. Cold actual-file qualification PASS0 used 224 own source inputs and zero own dist inputs. The complete native model, front/rear/stored_guide IDs, unequal weights, knots, signed-zero Curve coordinates, camera and display remain exact. Re-edit changes only the explicit Sphere radius source and revision. No layout keys enter the document. The cold script does not drive GUI or claim GL proof. Hidden-field camera Use refusal was not replayed in this run; prior #1180 receipts stay separate. No broad integration recovery, device, IME or commercial parity acceptance ran.

First failures remain recorded: direct React isComposing caused TS2339 at 6a7b and was fixed using nativeEvent; a stale-coordinate first drag changed test state, but a fresh screenshot and owned tab produced the exact 40-pixel resize without changing authority (initial cause is unproven); the initial host error overlay covered viewport action hit targets, so its scoped placement moved to the bottom right and actual Discard/error recovery passed on the fresh final head.

Immutable manifest `/Users/user/.barocss-ai/v3/render-editor-1196/handoff-e67e7f66.json`, SHA256 `0c1db955721f20cc984846861ea8273297482e0be4c7551a267aad63778f9168`, contains 23 evidence files. Worktree `/Users/user/.codex/worktrees/render-editor-workbench/barocss`, branch `codex/render-editor-professional-workbench`. Sole Integration received the exact aggregate once. Delivery-tool acceptance is recorded; merge and integrated UI/file/recovery acceptance remain separate. The user's old 52067 pending camera preview and other inherited hosts remain untouched.


## Compact spacing and larger Canvas — #1205

The owner asks to minimize individual component spacing and enlarge the Canvas. [#1205](https://github.com/barocss/barocss/issues/1205) is the bounded five-path follow-up from immutable e67e7f66 to clean `f31188560daae33846b4d245eec257a1a2941264`. Native complete; integration validation pending. [Native receipt](https://github.com/barocss/barocss/issues/1205#issuecomment-6095649175). Only mixed CSS, local pane defaults and package/app readmes changed.

Panel/field margins are 4–6px. Menu/document/status bars are 32/30/20px. Viewport header is 44px and bottom strip 24px. Default docks are 180/240px; minima 160/220px. The current 1280 × 720 desktop canvas grows from 772 × 532 to 852 × 570 pixels, an 18.25% area increase. Source starts closed; existing inputs and canvas remain mounted. Current desktop CUA checked hidden invalid raw/Discard, Source preservation, camera preview/Cancel and all header hit targets, byte-exact original 1961-byte layout Save 25, and source-closed property Apply 26/presented 26.

The owner then explicitly said to stop repeated responsive screen tests. All temporary overrides were reset. No further viewport resizing or minimum/alternate-size campaign follows. An initial minimum expectation saw the default 1280 × 720 because the capability did not affect the tested tab; that state is preserved, not claimed as a minimum result.

Actual package build:library and app build PASS0 on Node 22.22.0. A wrong package build invocation returned zero without running a script; package-build.log is preserved as non-evidence, and qualified-package-build.log records the correct actual build. The same correction for #1196 at exact e67e is in qualified-final-package-build.log and [receipt](https://github.com/barocss/barocss/issues/1196#issuecomment-6095643530); the old immutable manifest remains untouched.

Compact preview: [local desktop workbench](http://127.0.0.1:52073/mixed.html#/mixed/surface_study). Manifest `/Users/user/.barocss-ai/v3/render-editor-1205/handoff-f3118856.json`, SHA256 `03673eb954b753b384e648541488e189c758814325222d5eb0c108fff42568cf`, eight evidence files. Sole Integration received the exact aggregate once. Integrated UI/file/recovery acceptance and full Blender product scope remain separate. Existing user tabs remain.


Compact #1205 is available at exact local merge `f0be3eaf38873e66e45bd1fcb822e36ef60d46d4`, ancestry to f3118856 verified. [Merge ACK](https://github.com/barocss/barocss/issues/1205#issuecomment-6095684872). Status merged; integration validation pending. Next functional [GPU Scene object tools](Render-Editor-Scene-Object-Tools) is prepared under #1210 from this actual merged parent; no old native range replay.
