---
work_id: issue-2101
artifact_type: product-roadmap-status
status: blocked
owner_role: BaroCSS Planner
source_request: https://github.com/barocss/barocss/issues/2101
last_updated: 2026-10-17
---

# Virtual Studio — current product boundary

**The bounded desktop positive flow is implemented locally. Full lifecycle/product acceptance remains incomplete.** [#2112 actual receipt](https://github.com/barocss/barocss/issues/2112#issuecomment-6231280074) · [Parent #2101](https://github.com/barocss/barocss/issues/2101) · [Studio operations](Studio-Execute-Operations).

- Native code/real experience fixture: `6d3713d0586eebd43897944bae6f06dd17acf144`; evidence-only `f36c823a9cf3f6e8028eb160fb73f8ee8524660c`.
- Actual immutable World views-v1 `2cdbb8e394aa9d909d2b39fe2e880ad4cdb3ee3f` with Rendering81bff1af. Real source/geometry and two camera IDs are consumed through the public Node/file provider and bounded loopback transport. No placeholder scene or camera.
- Actual World Open/Accept, two view selection, ordinary6s directed Start/Stop-resume/Reset, authored experience download/fresh chooser Open and idle entry restore are reported passing. Exact graph/fixture/853-byte experience SHA,51 software/6 provider/9 browser phases and normal-path10 cleanup cycles remain in the Issue.
- **BLOCKED #2107:** real device allocation followed by injected no-context leaves1 orphan device after full app dispose. The preserved failure is exit1/FAILED_BLOCKED. Harness destruction is not product cleanup. A compatible immutable GPU-owner fix and actual consumer retake are required; #2112 stays open.
- Local positive/browser proof is not Integration adoption, complete failure acceptance or release. Manual OS-dialog operation, other browsers/devices and broader scene/pose profiles are unqualified. Game/Physics are not used by this leaf.

Rendering remains the first product priority with its [current feature roadmap](Rendering-Studio-Roadmap) and #2113 lights. No additional Virtual task is invented while this known failure gate awaits the existing owner. The original product goals/exits below remain as historical planning requirements; their planning-only wording is superseded by this current status.


<details>
<summary>Original Virtual product planning specification</summary>

> **2026-10-17 startup routing:** The owner has now authorized dedicated Studio Execute chats. Rendering starts the first working-product increment; other products start their independent contracts and bounded work. [Dedicated roles, IDs, ownership and dependency rules](Studio-Execute-Operations). Current execution scope and receipts are in the linked Issues. The earlier planning baseline below is retained.

# Virtual Studio roadmap

Status: **PLANNING ONLY — IMPLEMENTATION NOT STARTED**. Recorded on 2026-10-17 KST.

Baseline: remote `develop` at `7bd82291afe9fedaedd7b92b940623604209ec70`. This is a source review. No new build, browser, GPU, file-dialog, or Physics test ran. Existing test files and old receipts do not prove acceptance at this head.

The owner requires a new **Rendering Editor**. Do not extend, copy, restore, or rename the legacy Render Editor. Reuse only qualified engine APIs and data contracts. CAD Studio has another owner. Its app, Render workspace, modeling tools, and history are outside this plan. No deletion occurs in this planning task.

Parent: [Studio-Product-Roadmap](https://github.com/barocss/barocss/wiki/Studio-Product-Roadmap). Priority **P2 / 40**. Product gate **M5**.

## Goal

Compose a desktop virtual experience with navigation and directed camera views over a saved World.

Current engine inputs: [packages/barocss-gpu/README.md:10–74](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-gpu/README.md#L10); [packages/barocss-viewer/README.md:3–57](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-viewer/README.md#L3); [packages/barocss-cad-interop/src/document.ts:18–59](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-cad-interop/src/document.ts#L18); [packages/barocss-gpu/src/engine-scene.ts:22–51](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-gpu/src/engine-scene.ts#L22). Existing clip/pose inputs do not supply a Virtual product timeline: [packages/barocss-gpu/src/index.ts:64–110](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-gpu/src/index.ts#L64).

The target app and user workflow are proposed. They were not found as a complete product in the pinned source.

## Scope and shared functions

- A Virtual document with a pinned World, experience entry point, two named viewpoints, and a bounded camera sequence.
- Desktop navigation, start/stop/reset, focus rules, and an optional admitted Game interaction.
- Experience Save/Open and explicit World/asset refresh with diagnostics.
- A preview workflow that records capabilities and unsupported devices. XR, avatars and live production are not implicit requirements.

Use the common asset/scene envelope, GPU core, picking/camera services, source-revision diagnostics, and file staging rules. Product-specific data stays in a separate document extension. Common editing interaction rules are designed for these products. Legacy Editor implementation is not their base.

Proposed app ownership: `apps/virtual-studio/**`. This is a planning path, not an active path lease. Existing engine owners retain their packages. Integration retains shared root/lock/registration. CAD Studio code is excluded.

## Dependencies

M3 World reference contract and Rendering appearance/camera data. M4 is needed only when the experience uses Game behavior. Confirm this working product definition before implementation.

All providers must be checked against current public exports and actual acceptance receipts at future startup. Historical #1029/#1048/#1049/#1050/#1236 do not establish a current Editor implementation or a removed renderer API.

## Milestones

| Step | Deliverable |
|---|---|
| V0 | Confirm the product scenario: desktop walkthrough and directed experience. Freeze experience/World ownership and camera timing. |
| V1 | Open one World, switch between two views, run one camera sequence, and stop/reset. |
| V2 | Save/fresh Open, update a pinned dependency explicitly, exercise one optional interaction, and verify cleanup and keyboard access. |

No delivery date is committed. Estimate after entry contracts and provider gaps are known.

## Completion criteria

1. One World opens with pinned assets, units and transforms. Two named views and a camera sequence survive fresh Open.
2. Start/stop/reset return to the defined entry state. Optional Game behavior follows its admitted clock/reset contract and does not modify the World.
3. Navigation, camera control and text input have explicit focus behavior. Runtime listeners and frame work stop on disposal.
4. A missing or stale World/asset produces a diagnostic and retains the last accepted experience. Refresh requires a candidate acceptance step.
5. Desktop browser support and visible output are checked at an exact head. No XR, avatar, presence, multiplayer or live-broadcast completion is claimed.

## Deferred scope and risk

WebXR/VR/AR, avatars, presence, multi-user sessions, motion capture, live production, video encoding and digital-twin synchronization need separate product and device requirements.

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

https://github.com/barocss/barocss/issues/2101 · Parent https://github.com/barocss/barocss/issues/2096

Requires #2099 and Rendering camera/appearance from #2098. Requires #2100 only for behavior-enabled experiences. Confirm Virtual product definition first.

</details>
