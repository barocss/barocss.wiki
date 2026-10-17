---
work_id: issue-2098
artifact_type: product-roadmap
status: ready_for_build
owner_role: BaroCSS Planner
source_request: https://github.com/barocss/barocss/issues/2098
last_updated: 2026-10-17
---

# Rendering Studio roadmap

**Product implementation has started. The product is incomplete.** Rendering Studio is the first product priority. Its next work must improve the Editor's actual authoring flow. World/Game/Virtual handoffs consume completed Rendering contracts; they do not replace Rendering feature delivery or block independent Editor work.

Canonical product Issue: [#2098](https://github.com/barocss/barocss/issues/2098). Input/source contract: [#2097](https://github.com/barocss/barocss/issues/2097). [Issue and Wiki index](Rendering-Studio-Backlog-Index). [Role/path rules](Studio-Execute-Operations). The earlier planning record is retained below, not current status.

## Camera and image-output progress — 2026-10-17

Planner checked the live #2119 Issue, compact Execute status, actual app working files and its local software receipt. **Camera is in progress, not accepted complete. Image output is the next leaf.** The completed scene/material/light/environment increments remain separately qualified native results.

| Area | Completed or implemented so far | Remaining work / evidence boundary |
|---|---|---|
| Scene foundation | #2113 authored lights, #2114 source-safe instance commands, #2115 material Copy/draft/Preview/Cancel/Apply and #2116 saved environment are bounded native complete with actual file/image receipts. Environment code `5a99864a`, evidence `a5c9cfde`. | Broader staging/material/CAD profiles, Integration adoption and full product acceptance remain separate. |
| Camera #2119 | Local WIP includes explicit v6 copy,1..4 stable-ID named shots, active-shot/root-camera consistency, shot commands and inspection-versus-authored-camera handling. Current local type-check, **60/60 software tests** and342-module build pass. | This WIP is not a final native commit/evidence handoff. A local real-browser receipt now reports pass, including actual saved-shot PNG and recovery-after-encoding checks. Final immutable code/fixture/evidence commits and preservation/cold-reader result remain pending. #2119 is still OPEN; do not call the native handoff complete. |
| Saved-shot PNG | Existing fixed-dimension PNG is already qualified on earlier scene revisions. Current Camera WIP adds accepted-shot capture while inspection differs, with inspection/DPR restoration. | **Positive local proof; final immutable handoff pending.** The browser receipt records fresh Open, distinct inspection and0 differing decoded pixels against the active-shot baseline. Planner independently hashed the actual two1280x800 PNG files: both are41500B/SHA256 `ed40b2f142ae4543d70a7ec2e3c901cc5895ff93644b82353a1ed5f863229b1f`. These generated files are not yet a committed Camera receipt. |
| Image output / RS6 / F15 | Existing actual current-view PNG and explicit pixel dimensions remain the working baseline. | The next bounded Image output Issue is supplied immediately after actual Camera completion. Freeze chosen saved-shot output, size/aspect/background and truthful progress/cancel/error/stale-state behavior from that completed schema; no output-workspace completion or new Issue is claimed yet. |

Update these same rows after the actual browser/file result. Record shot IDs/camera values, downloaded project/PNG hashes and dimensions, decoded-image comparisons and code/evidence pins. Preserve genuine first failures. All display canvases retain always-on HiDPI; image dimensions are output pixels. #2107 is still a separate GPU-owner initialization-cleanup gate. Native code/software checks, actual browser/file/device proof, Integration adoption and release are distinct.

## Product outcome and user flow

A CAD user can prepare a reusable visual scene and export a still image: **Open CAD → arrange objects → assign materials → set lights and environment → compose a camera view → render/export → Save/fresh Open/re-edit**. CAD source, scene appearance, preview geometry and output files have distinct ownership. Rendering does not edit CAD geometry.

The new Rendering Editor owns `apps/rendering-editor/**`. CAD Studio and its current Render workspace remain with their owner. Build from scratch; no legacy app/controller/viewport/history/codec copying. Use existing public engines. Shared root/lock/registration and local adoption belong to Integration.

## Verified starting point

Remote develop checked: `7bd82291afe9fedaedd7b92b940623604209ec70`. It has not adopted the new app. The separate Rendering worktree has local native code and scoped browser evidence. Do not confuse develop availability, native completion, actual browser checks and release.

| Existing increment | Actual result | Evidence and limits |
|---|---|---|
| First Editor | CAD import, picking, numeric transform, visibility, basic color/roughness/metallic, one directional setting, camera, history, Save/Open/refresh and PNG | [#2098 native receipt](https://github.com/barocss/barocss/issues/2098#issuecomment-6230511206), head `2fd2798a`. Narrow Part/Studio/native Surface profiles, not full CAD producer approval. |
| Two Part assets | Explicit v2 copy; independent source/asset/instance identity, edits/files/refresh | [#2106](https://github.com/barocss/barocss/issues/2106#issuecomment-6230754522), code `d23a5208`, evidence `8b30f15e`; at most2 Part assets/8 instances. |
| Named views | Two real captured cameras, separate exact-base view-set Save/Open and read-only data entry | [#2109 final result](https://github.com/barocss/barocss/issues/2109#issuecomment-6230966110), code `eac8b8f2`, evidence `394ebbe0`; view-set profile is v1 Part only. Final pending-file failure and repair preserved. |
| Authored lights | Directional/point/spot objects, stable IDs, staged Apply/Cancel, enable/remove/history and complete v3 Save/fresh Open/re-edit/PNG | [#2113 result](https://github.com/barocss/barocss/issues/2113#issuecomment-6231484682), code `febf8a02febd0b8973115f22bbc01ac841648c09`, evidence `626745ab6ad2d3391cf6ecffbaee9a03af6ebae6`; max4 total, same two-Part/8-instance bounds. |
| Source-safe instances | Exact-ID Duplicate/Rename/Remove,0..8 subset placements, complete retained sources/rig, matching-refresh deletion/clone retention, explicit body placement and full/empty v4 files | [#2114 result](https://github.com/barocss/barocss/issues/2114#issuecomment-6231643141), code `1873dd89c00abbcf3981e7eed39458a48309dd5f`, evidence `0d613db273cfc3242f57072dda86a568ed23f2f6`; actual full/empty Open, two GPU picks and PNG. |
| Material copy/draft and HiDPI | Exact-ID Copy/Paste, actual Preview/Cancel, one-command Apply/history, v4 files, display DPR2/3/fractional changes and fixed-size PNG | [#2115](https://github.com/barocss/barocss/issues/2115), Code `f14adca49b14a44ea04712e7a9dfaa3d6c97d046`, evidence `453ee27a25127446a5a9349fc91c282cfc6fe1fc`. Seven new material/HiDPI groups; existing consumers remain exact. |
| Authored environment | Explicit full v5 copy; sky/ground hemisphere light, ambient/exposure multiplier, ACES/None and background with corrective Apply/Cancel/history and real Save/fresh Open/PNG | [#2116](https://github.com/barocss/barocss/issues/2116), Code `5a99864a5ba8972f4a62a8856ca28786bf8b0fc3`, evidence `a5c9cfde25164068229127eb97d444920a2417d9`. Seven real environment groups; old scene/rig/materials and always-on HiDPI preserved. |
| Consumer data | Immutable one-asset scene-v1 and views-v1 entries | [#2104](https://github.com/barocss/barocss/issues/2104), [#2109](https://github.com/barocss/barocss/issues/2109). No v2/multi-asset consumer API is qualified. |

The app now has **source-safe instance editing in an explicit v4 project copy**, authored directional/point/spot lights, basic per-instance opaque material values and a current-view PNG dialog. Its real key/fill/accent scene preserves CAD/source/instance/camera authority through files and history. Native #2115 now adds value-copy/target draft and actual Preview/Cancel/Apply. #2116 also adds the complete authored environment v5 copy. Libraries/presets/portable material transfer, ground/shadows/HDRI/AO, complete camera composition and output workspace remain future increments.

[18 basic-feature source audit](Rendering-Studio-Feature-Inventory) supplies the detailed implemented/partial/missing matrix, current source constraints and original requirement links. It maps requirements to the stages below; the queue and exits on this page remain canonical.

## Product milestones and exit criteria

The stages describe product capabilities. They are not dates, automatic task dispatch or claims of completion. Small integer priorities order ready work; lower first. Each implementation child freezes its exact scope and checks before code.

| Stage | User goal and deliverable | Completion criterion | Current state / prerequisite |
|---|---|---|---|
| RS1 — CAD connection | Open supported CAD with exact source, IDs/revision, units/basis and explicit refresh | Fresh Open retains original sources; asymmetric size/orientation oracle; matched/removed/incompatible refresh diagnostics; invalid candidate retains accepted scene | **Partial native.** [#2097](https://github.com/barocss/barocss/issues/2097). Part and separate native Surface leaves exist. Wider Studio producer approval/persistent IDs remain blocked on source owner. |
| RS2 — Scene authoring | Object tree, rename, duplicate/remove, select/frame, Move/Rotate/Scale and visibility; numerical controls and usable canvas interactions | Two repeated parts retain independent instance IDs, source binding, material/pose and one-command Undo/Redo through Save/fresh Open. Last-instance/asset-removal semantics are explicit. Drag/cancel/focus checks follow actual changed controls | **Partial stage; native instance lifecycle complete [#2114](https://github.com/barocss/barocss/issues/2114#issuecomment-6231643141).** Duplicate/Rename/Remove,0..8 placements with complete sources/rig, actual full/empty files, explicit body placement and matching-refresh preservation work. Multi-select/groups/direct manipulation/pivot/nonuniform/source-asset removal remain subsequent increments. |
| RS3 — Material workflow | Existing PBR scalar values plus material copies/assignment and Preview/Cancel/Apply; later libraries/shared identity and qualified textures | Change selected target only, Cancel restores exact accepted state, Apply is one history command, accepted material survives fresh file Open | **Native bounded [#2115](https://github.com/barocss/barocss/issues/2115) complete.** Native bounded [#2115](https://github.com/barocss/barocss/issues/2115): accepted-value Copy/Paste, exact-ID target draft, actual Preview/repeat/Cancel, one-command Apply/Undo/Redo, no-op redo retention and full v4 Save/fresh Open/re-edit/PNG. Code `f14adca49b14a44ea04712e7a9dfaa3d6c97d046`, evidence `453ee27a25127446a5a9349fc91c282cfc6fe1fc`. Libraries/presets/portable import/export/shared material links and qualified textures remain. Source/sibling/rig/camera stay exact; no schema or public consumer expansion. |
| RS4 — Lighting and staging | Authored directional/point/spot objects, environment/exposure and later qualified ground/shadow setup | Real contributions; corrective edits/history/full file restoration; saved settings reproduce actual images after fresh Open | **Native bounded #2113 lights and [#2116 environment](https://github.com/barocss/barocss/issues/2116) complete.** Saved v5 hemisphere colors/ambient, exposure multiplier, ACES/None and background with real scene-preserving Apply/Cancel/history/files/PNG and HiDPI. Code `5a99864a5ba8972f4a62a8856ca28786bf8b0fc3`, evidence `a5c9cfde25164068229127eb97d444920a2417d9`. Ground geometry/shadows/HDRI/AO remain later; RS4 as a whole is partial. |
| RS5 — Camera and composition | Named shots tied to the authored scene, lens/projection controls and frame guides; navigation distinct from saved camera | Choose a named shot, adjust lens/composition, return to a saved shot without changing source; shot/camera IDs survive file Open; actual image matches selected shot | **Partial; [#2119 Camera](https://github.com/barocss/barocss/issues/2119) active.** The actual environment-scene camera leaf separates temporary inspection and accepted render shots, explicit capture/return and stable-ID saved shot control. Final file/image evidence is pending. Existing immutable v1 sidecars remain valid; broader composition remains visible. |
| RS6 — Still-image output | Chosen shot, explicit image dimensions/aspect/background, progress/cancel/errors and actual PNG output | Download exact chosen dimensions from the chosen shot; retained scene after export/cancel/error; reopen project and reproduce the named settings/image within frozen tolerance | **Basic current-view PNG exists.** Next bounded output increment follows authored shot/stage contracts. No claim that a viewport screenshot proves all output settings. |
| RS7 — Production project and exchange | One normal authored project flow, explicit format upgrades, source refresh diagnostics and narrowly admitted downstream contracts | Fresh Open/re-edit of the supported multi-asset material/light/camera scene; exact dependency manifest; no silent conversion, data loss or name matching | **Partial.** v1/v2/v3, explicit complete subset-placement v4, authored-environment v5 and the v1 named-view sidecar have separate native proof. General project rename/copy/recovery and scene-format shots remain. Keep immutable consumer pins; old read-only entries refuse v3/v4. World3/10 and broader native/Studio mixtures need new profiles. |
| RS8 — Composed acceptance | Actual complete RS1–RS7 user flow on an adopted head, supported device and real files | Named draw/pick/focus/cancel/resize/recovery/disposal checks, no orphan allocations, first failures retained, exact adoption/clean-install/manual limits reported | **Not complete.** [#2107](https://github.com/barocss/barocss/issues/2107) construction leak is open. Integration/registration, full supported-profile acceptance and release decisions remain separate. |

## Requirement traceability from existing work

These links retain historical requirements/evidence. No old implementation is adopted by listing it.

| Current area | Historical requirement sources | New-app decision |
|---|---|---|
| CAD/source files | #1048, #1092, #1380; Native Scene Document/Source Import pages | Use current public Part/Interop routes and explicit profiles; broader source ownership stays #2097. |
| Scene lifecycle and manipulation | #1315, #1481, #1484, #1734; #1242/#1443/#1535 | #2114 implements source-safe instance commands in explicit v4. Broader interactions/gizmos remain separate; no old controllers copied. |
| Materials | #1049, #1565, #1577, #1676, #1917 | #2115 supplies copied scalar/color values and real target draft Preview/Cancel/Apply in unchanged v4. Libraries/presets/portable transfer/textures remain product work. |
| Lights | #1445, #1624, #1868, #1882 | #2113 rebuilds real authored objects over the current public core; old separate directional/point workspaces are not restored. |
| Camera/shot workflow | #1477, #1628, #1646, #1915 | Separate navigation and saved-shot authority; build on current #2109 limits explicitly. |
| Files/output/reliability | #1163, #1380, #1872, #1961; current #2098/#2107 | Complete real authored project/output, actual candidate failures and cleanup; historical CI/screen checks stay pinned to their original sources. |
| CAD control-point/shape tools | #1541, #1546, #1555, #1861 | CAD owner scope; not transferred into Rendering. |
| Motion/Physics | #1050, #1255 | Later requirement decisions; not a prerequisite for a still-image product. |

## Execution order and small queue

**Current: [#2119 Camera](https://github.com/barocss/barocss/issues/2119), priority10, supplied to the existing Rendering Execute.** Environment #2116 is bounded native complete at code `5a99864a5ba8972f4a62a8856ca28786bf8b0fc3`, evidence `a5c9cfde25164068229127eb97d444920a2417d9`. #2119 separates temporary inspection from saved render shots on the actual environment scene, with explicit camera capture/return, stable shot identity and real file/image/HiDPI checks. Final Camera proof is pending. **Next: Image output**, supplied promptly after the actual Camera result; no new scope or redundant permission gate is needed.

1. **Completed native increment: [#2113, authored light objects](https://github.com/barocss/barocss/issues/2113#issuecomment-6231484682).** All three kinds now have real UI/document/history/full-file/PNG proof on the supported two-Part scene. Code `febf8a02`, evidence `626745ab`. Preserve the earlier proposal-only recovery checkpoint; do not turn it into another test-only campaign.
2. **Completed native increment: [#2114, source-safe instance lifecycle](https://github.com/barocss/barocss/issues/2114#issuecomment-6231643141).** Explicit v4 subset/zero-placement files, independent commands/history, matching-refresh custom clone/deleted absence and actual full/empty Open/PNG are verified. Code `1873dd89`, evidence `0d613db2`. Old v1/v2/v3 and consumer meanings remain unchanged.
3. **Completed native increment: [#2115, material copy/draft and real Preview/Cancel/Apply](https://github.com/barocss/barocss/issues/2115).** Actual target-only pixels, accepted-state preservation, Cancel/Apply/history/no-op, full v4 files and always-on HiDPI DPR2/3/fractional/silent changes are verified. Code `f14adca49b14a44ea04712e7a9dfaa3d6c97d046`, evidence `453ee27a25127446a5a9349fc91c282cfc6fe1fc`. Existing source/instance/rig/camera and cold consumer pins remain exact. Libraries/textures remain outside this leaf.
4. **Human-confirmed follow-up order: Environment → Camera → Image output**, after #2115 material work. Environment #2116 is now native complete. #2119 is the supplied Camera leaf from the actual v5 result. Image output follows its completed contract; do not create a speculative output card. The following first-flow targets keep each stage concrete.

| Follow-up order | First bounded product outcome | Entry and completion rule |
|---|---|---|
| 1. Environment / RS4 — [#2116 complete](https://github.com/barocss/barocss/issues/2116) | Authored ambient/sky/ground colors, exposure multiplier, ACES/None and background in a complete v5 scene | Native real image/Apply/Cancel/history/full fresh Open/re-edit/PNG and retained scene authority verified. Code `5a99864a5ba8972f4a62a8856ca28786bf8b0fc3`, evidence `a5c9cfde25164068229127eb97d444920a2417d9`. Ground meshes/shadows/HDRI/AO stay separate. |
| 2. Camera / RS5 — [#2119 active](https://github.com/barocss/barocss/issues/2119) | Separate temporary inspection navigation from authored render camera; compose and restore named shots under the actual camera/project contract | #2116 is complete; #2119 owns the bounded camera/shot flow and its exact pre-code schema/path freeze. Inspection preserves saved camera until explicit acceptance; selected shot/lens/IDs survive fresh Open and render the intended scene. Preserve existing pinned v1 view-set consumers and actual supported camera profiles. |
| 3. Image output / RS6 | Export from the chosen authored camera/shot with explicit size/aspect/background and truthful progress/cancel/error handling | After the real camera/shot result, freeze the output flow. Actual downloaded PNG dimensions/settings match the selected shot; fresh project Open reproduces saved intent; cancel/error retains accepted content. Current image/resource caps remain until separately justified. |

For every delivery, update the same milestone and feature rows with active Issue, implemented behavior, remaining work, exact native/evidence pins and next ready Issue. Keep source availability, software checks, actual browser/file evidence, Integration adoption and release separate. No calendar or release promise is added.
5. **Finally composed handoff/acceptance (RS7–RS8).** Record ready engine/native results as they arrive; do not postpone all feature work until unrelated release or wider CAD gates close.

The light, instance-lifecycle, bounded material copy/draft and Environment children are native complete. **Environment #2116 is native bounded complete; Camera #2119 is now supplied and active. Image output is the next candidate**, from its actual completed shot/schema/API. Camera completion proof is pending; no speculative output card is supplied. The milestone table holds the remaining product scope. Planner must inspect real completion and remaining feature gaps on every supply pass, not merely poll existing jobs or create downstream adapters. User-reported editing defects can take precedence with a concrete reproduction. Repeated verification is selected only for an unresolved blocker of the chosen feature or its acceptance.

## Display resolution requirement

Every current and future display canvas uses actual devicePixelRatio, including values above2 and live display changes, within device texture limits. PNG uses explicit output pixels and restores the latest display ratio. This requirement comes from the human HiDPI instruction; it does not change project schemas or other owners’ paths.

## Dependencies and completion boundaries

- **CAD owner:** supported wider producer/profile and stable identity approval. CAD Studio source edits remain excluded. Existing admitted Part/native leaves can progress independently.
- **GPU owner:** #2107 rejected-construction cleanup. Current light types/material/environment APIs are source-available, but each app flow must qualify its actual use. No old mount/renderer-family assumption.
- **Rendering Execute:** source consumption, authored scene/history/material/light/camera/output UI, own tests and local native commits.
- **Integration:** root/workspace/lock, serial source adoption and composed checks. Native results are not an integrated product or clean-install proof.
- **World/Game/Virtual:** consumers of explicitly admitted Rendering data. Their completion is not an entry gate for Editor features. No general Physics dependency for still-image authoring.

No calendar promise, offline path-tracing/video renderer, production launch, XR or unrestricted modeling scope is approved here. Animation/video/shader-graph opportunities stay later decisions, with existing historical requirements discoverable in the index.

## Saved-shot PNG acceptance — human clarification

Current local failure/repair boundary: PNG encoding initially held an export lock through GPU recovery, preventing accepted-shot reapplication. The app-owned correction releases that obsolete capture lock and rejects stale readback/inspection restoration across renderer epochs. A later local browser receipt passes this case; original failed receipts remain. This is separate from engine-owned #2107 rejected-construction leakage. No new engine claim or duplicate fix Issue is created.

Camera [#2119](https://github.com/barocss/barocss/issues/2119#issuecomment-6232223604) is **active; positive local PNG proof exists, final immutable handoff pending**. Save the actual shot project, fresh browser Open it, and verify the accepted active shot ID/camera. Export an accepted-shot baseline, deliberately change only temporary inspection to a visibly different view, then export at identical pixel dimensions. Decode the actual PNGs and compare against the saved-shot baseline with a declared same-device tolerance. A second saved shot must yield its expected distinct composition. Verify post-export inspection/latest-DPR restoration; record actual project/PNG hashes, dimensions, camera/shot IDs, image comparisons, code/evidence pins and concrete failures. DOM labels or camera JSON alone are not rendered-image proof.

Supply the single Image output Issue promptly after the actual Camera result. That next flow carries accepted-shot provenance through output size/aspect/background/progress/cancel/errors and fresh project Open. Update the same RS5/RS6 rows with proved behavior and remaining limits; keep pending checks pending. Always-on display HiDPI and fixed PNG output pixels remain separate. Native proof does not imply Integration adoption or release.

## Planner upkeep and verification

Issues own frozen scopes, exact code/evidence pins, checks and first failures. This page owns product goals, order, dependencies and exits. [Backlog index](Rendering-Studio-Backlog-Index) maps old Issues/pages to product areas without inheriting implementation or changing their ownership. Update this roadmap's current status when a real product increment completes; do not leave “implementation not started” as active status again.

Documentation verification: inspect current develop and native objects; compare actual app fields/public exports with claims; check linked Issues/pages and new task delivery; confirm no product-source diff. Actual app verification commands live in each frozen child. Release remains a separate decision.


<details>
<summary>Original planning baseline — retained history, not current product status</summary>

> **2026-10-17 startup routing:** The owner has now authorized dedicated Studio Execute chats. Rendering starts the first working-product increment; other products start their independent contracts and bounded work. [Dedicated roles, IDs, ownership and dependency rules](Studio-Execute-Operations). Current execution scope and receipts are in the linked Issues. The earlier planning baseline below is retained.

# Rendering Studio roadmap

Status: **PLANNING ONLY — IMPLEMENTATION NOT STARTED**. Recorded on 2026-10-17 KST.

Baseline: remote `develop` at `7bd82291afe9fedaedd7b92b940623604209ec70`. This is a source review. No new build, browser, GPU, file-dialog, or Physics test ran. Existing test files and old receipts do not prove acceptance at this head.

The owner requires a new **Rendering Editor**. Do not extend, copy, restore, or rename the legacy Render Editor. Reuse only qualified engine APIs and data contracts. CAD Studio has another owner. Its app, Render workspace, modeling tools, and history are outside this plan. No deletion occurs in this planning task.

Parent: [Studio-Product-Roadmap](https://github.com/barocss/barocss/wiki/Studio-Product-Roadmap). Priority **P0 / 10**. Product gate **M2**.

## Goal

Create a visual scene and still image from a CAD model in a completely new Rendering Editor.

Current engine inputs: [packages/barocss-gpu/README.md:10–74](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-gpu/README.md#L10); [packages/barocss-viewer/README.md:3–57](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-viewer/README.md#L3); [packages/barocss-cad-interop/src/document.ts:18–59](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-cad-interop/src/document.ts#L18); [packages/barocss-gpu/src/engine-scene.ts:22–51](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-gpu/src/engine-scene.ts#L22). Old Editor removal: [apps/cad-studio/handover/README.md:144–145](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/apps/cad-studio/handover/README.md#L144). Host-owned file gap: [packages/barocss-viewer/README.md:987–995](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-viewer/README.md#L987).

The target app and user workflow are proposed. They were not found as a complete product in the pinned source.

## Scope and shared functions

- A new scene document, asset references, Outliner, selection, placement, inspector, Undo/Redo, focus and cancel rules.
- Materials, directional/point/spot lights and cameras only within the current core support. Keep authored data separate from native geometry.
- Validate/stage/Open/Save, explicit CAD refresh, missing/stale bindings, and still-image export.
- Resolve legacy product references at implementation startup. Do not restore or import legacy Editor code. Preserve old files and history.

Use the common asset/scene envelope, GPU core, picking/camera services, source-revision diagnostics, and file staging rules. Product-specific data stays in a separate document extension. Common editing interaction rules are designed for these products. Legacy Editor implementation is not their base.

Proposed app ownership: `apps/rendering-editor/**`. This is a planning path, not an active path lease. Existing engine owners retain their packages. Integration retains shared root/lock/registration. CAD Studio code is excluded.

## Dependencies

M1 CAD connection contract; supported producer output; current public GPU/Viewer/Interop contracts. World and Game are not startup dependencies.

All providers must be checked against current public exports and actual acceptance receipts at future startup. Historical #1029/#1048/#1049/#1050/#1236 do not establish a current Editor implementation or a removed renderer API.

## Milestones

| Step | Deliverable |
|---|---|
| R0 | Freeze a new document schema and a new UI specification. Define source/project ownership and the old-file policy. |
| R1 | Complete the one-model visible editing loop with actual selection, placement, material, light, camera, and Undo/Redo. |
| R2 | Complete Save/fresh Open/re-edit, explicit CAD refresh, PNG, failure retention, focus, resize, device recovery, and disposal. |

No delivery date is committed. Estimate after entry contracts and provider gaps are known.

## Completion criteria

1. The M1 feature-model fixture and native fixture use their separate import profiles. Their original sources and binding IDs survive a fresh Open.
2. One actual scene supports select → place → material/light/camera edit → Undo/Redo → Save → fresh Open → re-edit → PNG. The exported image has the chosen dimensions.
3. A CAD refresh preserves unchanged mappings and reports removed targets. Invalid files and stale imports retain accepted scene/history.
4. No legacy Render Editor import, controller, viewport, history, or file codec is copied into the new Editor. Any old-file conversion is an explicit later adapter decision.
5. Keyboard focus, Escape/cancel, pointer loss, resize, device replacement and disposal have recorded browser results. No CAD Studio source path changes.

## Deferred scope and risk

Offline path tracing, video export, full shader IDE, procedural material graphs, photorealism claims, exact CAD authoring, and general mesh import are later scope decisions.

Record exact native/source/software/browser/file/lifecycle results separately. A successful software test, a screenshot, and a current GPU acceptance run are different evidence. Use existing #674/#1254 for composed acceptance debt rather than silently treating it as complete.

## Verification

Planning checks only:

```verify
git cat-file -e 7bd82291afe9fedaedd7b92b940623604209ec70:packages/barocss-gpu/src/viewer/index.ts
git cat-file -e 7bd82291afe9fedaedd7b92b940623604209ec70:packages/barocss-viewer/README.md
git show 7bd82291afe9fedaedd7b92b940623604209ec70:packages/barocss-gpu/README.md
```

Before any future implementation, freeze the app/package paths, fixtures, supported device/profile, numerical and resource budgets, and exact test commands. Then run affected builds and one actual user workflow that covers every completion criterion above. Do not run those workflows or create the app under this planning Issue.

## Planning Issue and dependencies

https://github.com/barocss/barocss/issues/2098 · Parent https://github.com/barocss/barocss/issues/2096

Requires #2097 (CAD contract). Existing #1048/#1049/#1236 are historical requirements, not reusable Editor implementations.

</details>
