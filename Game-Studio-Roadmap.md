> **2026-10-17 startup routing:** The owner has now authorized dedicated Studio Execute chats. Rendering starts the first working-product increment; other products start their independent contracts and bounded work. [Dedicated roles, IDs, ownership and dependency rules](Studio-Execute-Operations). Current execution scope and receipts are in the linked Issues. The earlier planning baseline below is retained.

# Game Studio roadmap

Status: **PLANNING ONLY — IMPLEMENTATION NOT STARTED**. Recorded on 2026-10-17 KST.

Baseline: remote `develop` at `7bd82291afe9fedaedd7b92b940623604209ec70`. This is a source review. No new build, browser, GPU, file-dialog, or Physics test ran. Existing test files and old receipts do not prove acceptance at this head.

The owner requires a new **Rendering Editor**. Do not extend, copy, restore, or rename the legacy Render Editor. Reuse only qualified engine APIs and data contracts. CAD Studio has another owner. Its app, Render workspace, modeling tools, and history are outside this plan. No deletion occurs in this planning task.

Parent: [Studio-Product-Roadmap](https://github.com/barocss/barocss/wiki/Studio-Product-Roadmap). Priority **P1 / 30**. Product gate **M4**.

## Goal

Author and run one small interactive scene with clear edit, play, pause, step, and reset states.

Current engine inputs: [packages/barocss-gpu/README.md:10–74](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-gpu/README.md#L10); [packages/barocss-viewer/README.md:3–57](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-viewer/README.md#L3); [packages/barocss-cad-interop/src/document.ts:18–59](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-cad-interop/src/document.ts#L18); [packages/barocss-gpu/src/engine-scene.ts:22–51](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-gpu/src/engine-scene.ts#L22). Physics limits: [packages/barocss-physics/README.md:3–16](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-physics/README.md#L3); [packages/barocss-physics/README.md:164–194](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-physics/README.md#L164). Clip sampling: [packages/barocss-gpu/src/index.ts:64–110](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-gpu/src/index.ts#L64).

The target app and user workflow are proposed. They were not found as a complete product in the pinned source.

## Scope and shared functions

- A Game document with scene or World references, input bindings, one bounded behavior/trigger/action model, and an initial state.
- An app-owned runtime clock with Play/Pause/Step/Reset and authored/runtime separation.
- One visible interaction and success condition. Prefer a non-Physics interaction if the requested case has no qualified Physics profile.
- Save/Open of authoring data and initial state; runtime failures stop with diagnostics and retain editable content.

Use the common asset/scene envelope, GPU core, picking/camera services, source-revision diagnostics, and file staging rules. Product-specific data stays in a separate document extension. Common editing interaction rules are designed for these products. Legacy Editor implementation is not their base.

Proposed app ownership: `apps/game-studio/**`. This is a planning path, not an active path lease. Existing engine owners retain their packages. Integration retains shared root/lock/registration. CAD Studio code is excluded.

## Dependencies

M2 scene/asset/file rules. A World reference is optional for the first fixture. Any Physics use requires an admitted current profile and explicit run length; generic stacking or long-running simulation is not assumed.

All providers must be checked against current public exports and actual acceptance receipts at future startup. Historical #1029/#1048/#1049/#1050/#1236 do not establish a current Editor implementation or a removed renderer API.

## Milestones

| Step | Deliverable |
|---|---|
| G0 | Freeze input, behavior, clock, reset, data ownership, and chosen simulation profile. |
| G1 | Run one scene with one input, one trigger/action and one visible success state. |
| G2 | Verify pause/step/reset, repeated play, Save/fresh Open, stale asset handling, focus isolation, and runtime cleanup. |

No delivery date is committed. Estimate after entry contracts and provider gaps are known.

## Completion criteria

1. Input produces the specified visible result from the saved initial state. Pause advances zero steps; Step advances one declared step.
2. Play does not mutate authored asset, scene, CAD source, or saved initial state. Reset returns to the specified initial state. Two repeated runs use the same declared inputs and step sequence.
3. Fresh Open restores authored rules, bindings, source revisions and initial state. The plan does not require arbitrary in-flight Physics state restoration.
4. Keyboard input is inactive in text fields and outside the active play surface. Stop/dispose releases runtime listeners and clock work.
5. If the capsule controller is selected, stay within its current 32-box/240-step/1/120 s profile. A longer session, moving platform, arbitrary terrain or dynamic pushing requires a separate qualification Issue.

## Deferred scope and risk

General script execution, sandboxed user code, multiplayer, navigation AI, arbitrary Physics worlds, console/mobile builds, and production game export are separate decisions.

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

https://github.com/barocss/barocss/issues/2100 · Parent https://github.com/barocss/barocss/issues/2096

Requires the scene/file subset of #2098. #2099 is optional for the first fixture. Requires a qualified Physics profile only if the chosen interaction uses Physics.
