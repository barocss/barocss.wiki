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
