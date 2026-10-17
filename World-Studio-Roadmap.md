> **2026-10-17 startup routing:** The owner has now authorized dedicated Studio Execute chats. Rendering starts the first working-product increment; other products start their independent contracts and bounded work. [Dedicated roles, IDs, ownership and dependency rules](Studio-Execute-Operations). Current execution scope and receipts are in the linked Issues. The earlier planning baseline below is retained.

# World Studio roadmap

Status: **PLANNING ONLY — IMPLEMENTATION NOT STARTED**. Recorded on 2026-10-17 KST.

Baseline: remote `develop` at `7bd82291afe9fedaedd7b92b940623604209ec70`. This is a source review. No new build, browser, GPU, file-dialog, or Physics test ran. Existing test files and old receipts do not prove acceptance at this head.

The owner requires a new **Rendering Editor**. Do not extend, copy, restore, or rename the legacy Render Editor. Reuse only qualified engine APIs and data contracts. CAD Studio has another owner. Its app, Render workspace, modeling tools, and history are outside this plan. No deletion occurs in this planning task.

Parent: [Studio-Product-Roadmap](https://github.com/barocss/barocss/wiki/Studio-Product-Roadmap). Priority **P1 / 20**. Product gate **M3**.

## Goal

Compose and save a reusable spatial environment from source-linked assets.

Current engine inputs: [packages/barocss-gpu/README.md:10–74](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-gpu/README.md#L10); [packages/barocss-viewer/README.md:3–57](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-viewer/README.md#L3); [packages/barocss-cad-interop/src/document.ts:18–59](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-cad-interop/src/document.ts#L18); [packages/barocss-gpu/src/engine-scene.ts:22–51](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-gpu/src/engine-scene.ts#L22).

The target app and user workflow are proposed. They were not found as a complete product in the pinned source.

## Scope and shared functions

- A hierarchy with reusable assets, instances, groups, placement, visibility, and selection.
- Shared appearance/environment settings and named view bookmarks.
- A World document with asset manifest, explicit source refresh, unresolved references, and Save/Open.
- A reference boundary for Game and Virtual. They consume a pinned World without changing its authored content.

Use the common asset/scene envelope, GPU core, picking/camera services, source-revision diagnostics, and file staging rules. Product-specific data stays in a separate document extension. Common editing interaction rules are designed for these products. Legacy Editor implementation is not their base.

Proposed app ownership: `apps/world-studio/**`. This is a planning path, not an active path lease. Existing engine owners retain their packages. Integration retains shared root/lock/registration. CAD Studio code is excluded.

## Dependencies

M1 asset/revision/basis contract and M2 scene/file behavior. Game logic, multiplayer, terrain generation, and streaming are not MVP dependencies.

All providers must be checked against current public exports and actual acceptance receipts at future startup. Historical #1029/#1048/#1049/#1050/#1236 do not establish a current Editor implementation or a removed renderer API.

## Milestones

| Step | Deliverable |
|---|---|
| W0 | Freeze World document, instance/group identity, common scene subset, and product-only fields. |
| W1 | Author one test space with 3 assets and 10 instances, groups, placement, visibility, appearance, and a bookmark. |
| W2 | Save/fresh Open, refresh one CAD-derived asset, detect a missing asset, and verify a downstream read-only World reference. |

No delivery date is committed. Estimate after entry contracts and provider gaps are known.

## Completion criteria

1. The 3-asset, 10-instance fixture retains asset/instance/group IDs, transforms, visibility, appearance and bookmarks after Save/fresh Open. This fixture is not a maximum-capacity claim.
2. Editing one instance does not change another instance or the original CAD source. Shared material edits follow an explicit shared-versus-copy rule.
3. An asset refresh updates compatible instances and reports incompatible or removed bindings. A missing asset does not discard the rest of the World.
4. The editor records Undo/Redo, focus/cancel, invalid-file retention, resize and cleanup results.
5. Game or Virtual can resolve the pinned World manifest through the common contract without importing World UI code.

## Deferred scope and risk

Terrain sculpting, procedural ecosystems, chunk streaming, LOD, large-world coordinates, pathfinding, server persistence, and collaboration require separate measured consumer cases.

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

https://github.com/barocss/barocss/issues/2099 · Parent https://github.com/barocss/barocss/issues/2096

Requires #2097 (asset contract) and the scene/file subset of #2098. Does not require Game or streaming.
