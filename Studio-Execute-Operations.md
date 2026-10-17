# Studio Execute operations

Owner routing recorded on 2026-10-17 KST. The owner explicitly requested one dedicated Execute chat for each Studio. This supersedes the earlier planning-only limit for the bounded startup work below. Rendering remains the first working-product priority.

The four chats were created. A bounded wait confirmed an active first turn in each chat. This is startup evidence. It is not implementation, browser, merge, release or publication acceptance.

Planner stays in chat `01a1484d-4859-7f70-bb86-b28762bb1593`. Parent Issue: [#2096](https://github.com/barocss/barocss/issues/2096). [Product roadmap](Studio-Product-Roadmap).

## Dedicated roles and path ownership

| Dedicated chat | Stable chat ID | Issues | App-owned paths | First scope |
|---|---|---|---|---|
| Execute Rendering Studio | `01a14863-c0f3-7fc0-baca-021ff57396d3` | #2097 / #2098 | `apps/rendering-editor/**` | Freeze CAD connection M1, then build the first real new Rendering Editor flow. |
| Execute World Studio | `01a14863-c46e-7003-bb13-17c6a514f2cc` | #2099 | `apps/world-studio/**` | Define World asset, instance, group, file and update contracts. Implement only independent bounded work until shared contracts exist. |
| Execute Game Studio | `01a14863-c861-7260-a3de-fb2658351e64` | #2100 | `apps/game-studio/**` | Define bounded input, behavior, fixed clock, authored/runtime state and reset. Verify independent pure behavior first. |
| Execute Virtual Studio | `01a14863-cdb1-7852-9df3-b72a0b73f8f9` | #2101 | `apps/virtual-studio/**` | Prepare a desktop experience with pinned World, viewpoints, camera timing and reset. Confirm the product definition before expansion. |

No new CAD Studio chat is created. CAD Studio, its current Render workspace, and current engine module claims remain with their existing owners. Shared root/workspace/lock/registration/policy and serial adoption remain with Integration. The four Executes create their own managed worktrees after inspecting current origin/develop. They do not edit the shared old checkout or another chat's checkout.

## Work and dependency rules

1. Rendering freezes the actual CAD/import/source/revision/basis/files contract in #2097 before the first supported input profile reaches #2098 implementation. Native direct-geometry documents and CAD Studio feature models are separate routes. Missing producer support remains an explicit dependency.
2. World, Game and Virtual work in parallel on their own product contracts and independent pure work. They do not claim integration against an unfinished provider or create duplicate shared scene formats.
3. World consumes the actual #2097/#2098 asset/scene/file contract. Game needs that scene contract; a World is optional for its first interaction. Virtual needs a real World reference and Rendering camera/appearance. Game behavior is optional for Virtual.
4. Shared contract proposals and progress go in existing Issues. Those Issues are authoritative. This Wiki records role boundaries and routes; it does not maintain a second live task-status table. Planner checks compact chat snapshots and the Issue receipts.
5. Each Execute records its stable chat ID, exact baseline, own worktree, path claim, first bounded scope, tests, first failures and limits in its product Issue. Native completion, Integration adoption, actual integrated acceptance and release stay separate.
6. The old Render Editor is not a code base for the new Rendering Editor. It is already absent at the pinned starting develop. No restoration, app-code copy, CAD Studio modification or third-party replacement renderer is allowed.
7. No product push, routine product PR, merge into Integration, npm publication, deployment, release, model/schedule change or paused-supervisor restart follows from creating these chats. Existing release and engine authorities remain.

## Preparation handoff

Starting remote develop was `7bd82291afe9fedaedd7b92b940623604209ec70`. Temporary helpers in the Planner chat were stopped after the routing change. No product implementation file, test result, runtime install or source delta was transferred. Their preliminary API ideas are not a frozen contract. The unused parent preparation checkout is separate from each Execute's new worktree.

## Evidence references

- [CAD connection #2097](https://github.com/barocss/barocss/issues/2097)
- [Rendering #2098](https://github.com/barocss/barocss/issues/2098)
- [World #2099](https://github.com/barocss/barocss/issues/2099)
- [Game #2100](https://github.com/barocss/barocss/issues/2100)
- [Virtual #2101](https://github.com/barocss/barocss/issues/2101)

## Planner issue supply

The owner asked Planner to keep supplying necessary Issues. The current-chat heartbeat `studio-planner` checks the four dedicated Executes every 10 minutes. Existing unrelated or paused automations are unchanged. It notifies only for meaningful issue supply, completion, a real failure/blocker, or a required user decision. An unchanged or non-actionable check stays quiet.

Planner first checks current work, original acceptance, actual dependencies, existing open/closed Issues and path ownership. It reuses an existing task when it covers the requirement. A new bounded Issue needs a real user flow, owner/path set, priority, dependencies, measurable acceptance and reproducible checks. The next small ready task follows actual evidence. No arbitrary backlog growth or duplicate shared scene/provider work is allowed. Current #2097–#2101 remain the startup queue; no duplicate first-contract Issue is needed.

## First local contract receipts and next gates — 2026-10-17

World W0 (`04390c0e`), Game G0 (`234eeed8`) and Virtual V0 (`2e7c828e`) have local commit receipts in #2099, #2100 and #2101. These are bounded software/metadata/clock increments. They do not prove actual shared scene, browser, GPU, Integration or product acceptance. Rendering's first visible workflow remains in #2097/#2098.

- [World metadata artifact and verified file provider #2102](https://github.com/barocss/barocss/issues/2102) supplies the next missing World-only file/integrity seam. It does not resolve a Rendering scene.
- [Game real scene and success HUD #2103](https://github.com/barocss/barocss/issues/2103) carries the actual Rendering handoff prerequisite. Do not substitute the source proposal for a completed provider/file fixture.
- Virtual's existing #2101 needs the real World artifact/reference and Rendering camera/appearance contract. A duplicate adapter task is not needed while those prerequisites are missing.

The linked Issues own readiness, path leases, exact checks and current progress. The software receipts remain distinct from future composed acceptance. Planner's first World handoff was delivered once through the dedicated chat tool; delivery acceptance is not recipient completion.

## First Rendering native handoff and consumer boundary — 2026-10-17

Rendering has a first local implementation/evidence head `2fd2798a`. [Its native receipt](https://github.com/barocss/barocss/issues/2098#issuecomment-6230511206) reports the real CAD edit/file/PNG,20 browser groups and named device-recovery checks. Planner checked the commit and actual A100 artifact hash; no new browser run was performed by Planner. Full M1, producer approval, Integration adoption and release remain separate.

[Read-only Rendering v1 consumer handoff #2104](https://github.com/barocss/barocss/issues/2104) freezes the next named data entry, immutable project fixture and cold consumer receipt. [Game #2103](https://github.com/barocss/barocss/issues/2103) now carries that precise prerequisite. Do not import a moving Editor UI/viewport/controller or duplicate its codec in another Studio. World keeps #2102 for the metadata file provider, and Virtual waits for actual World plus Rendering data/camera contracts.

The pinned CAD source defines `CadDocumentV1` with document file version1. Embedded source language sourceVersion0 and report version0 are different fields. The connection planning page is corrected accordingly.

## World metadata artifact available to Virtual — 2026-10-17

[World file/integrity receipt #2102](https://github.com/barocss/barocss/issues/2102#issuecomment-6230526800) now fixes native commit `3ee68ef7`, two original metadata artifacts and their exact pins. Planner independently read the committed files and verified their SHA-256 values. Their `fixture-only:common-scene-r1` reference remains unresolved.

[Virtual experience metadata Save/Open #2105](https://github.com/barocss/barocss/issues/2105) consumes this real metadata/provider seam. It keeps visual scene/camera readiness separate and does not redefine World or Rendering schemas. Rendering's named data handoff remains #2104; Game's visible scene/HUD waits in #2103. Full World/Virtual, browser/scene, Integration and release gates are unchanged.

## Game v1 handoff and next Rendering scope — 2026-10-17

[Rendering scene-v1 receipt #2104](https://github.com/barocss/barocss/issues/2104#issuecomment-6230612220) fixes provider/code/fixture at `44d3c7e4` and evidence-only child `7a65a600`. Its13 cold consumer checks are data-only proof. Planner inspected the private package export and independently verified the tracked3864-byte fixture hash.

[Game #2103](https://github.com/barocss/barocss/issues/2103) now admits that bounded native data dependency and is handed to its Execute for the actual scene/HUD/browser/runtime/file flow. It stays on the immutable one-asset v1 provider. [Rendering two-asset #2106](https://github.com/barocss/barocss/issues/2106) is a separate explicit newv2 scope; it must preserve v1 files/consumer semantics and does not qualify World3-assets/10-instances. [Virtual #2105](https://github.com/barocss/barocss/issues/2105) uses the verified World metadata/file seam with scene/camera still unresolved. Full M1, Integration and release remain separate.


## Actual scene and camera dependencies — 2026-10-17

Rendering's [two-asset native receipt #2106](https://github.com/barocss/barocss/issues/2106#issuecomment-6230754522) preserves the original one-asset scene-v1 handoff. New v2 editing does not admit a v2 Studio consumer. [Named actual camera views #2109](https://github.com/barocss/barocss/issues/2109) adds a bounded sidecar against one exact v1 scene, actual camera capture/Save/fresh Open and a read-only view handoff. World owns bookmark mapping; Virtual owns playback timing.

[World real scene link #2108](https://github.com/barocss/barocss/issues/2108) composes the existing verified World metadata/file provider with the immutable Rendering scene-v1 public entry. Its first scope is one real asset, two real instances and one actual camera. Existing fixture-only3-assets/10-instances metadata remains unresolved and unchanged. This pure file/data work can run independently of the two-camera authoring work and does not need GPU.

[Virtual metadata/file receipt #2105](https://github.com/barocss/barocss/issues/2105#issuecomment-6230691999) is native software/file evidence only. Actual two-view playback still needs two authored Rendering cameras and their explicit World mapping. A symbolic camera name or World's one-camera link is insufficient. Virtual must not invent that missing contract.

[GPU construction cleanup #2107](https://github.com/barocss/barocss/issues/2107) is an actual blocking engine dependency of [Game #2103](https://github.com/barocss/barocss/issues/2103). Game has positive scene/HUD/file checks but reproduced an orphan device after failed public Viewer construction and Game Stop. The existing GPU owner retains the engine lease. Planner recorded the Issue without messaging another existing chat. Studio authors preserve their source pins and failures until a compatible immutable fix supports consumer reruns; they do not patch GPU or overwrite old snapshots.

The [Planner supply receipt in #2096](https://github.com/barocss/barocss/issues/2096) links exact native heads, checks and new bounded Issues. Code availability, native/browser evidence, the remaining failure gate, Integration adoption and public release remain separate.


## Two authored views and World admission — 2026-10-17

[Rendering named views #2109](https://github.com/barocss/barocss/issues/2109#issuecomment-6230935964) now supplies two actual camera states at native provider `81bff1af808029dda99fac9a980be54415f1dc51`, with a separate saved view-set pinned to the original v1 base file. Actual browser authoring/Save/fresh Open and independent CPU-data checks are recorded there. Planner independently verified both committed file hashes; no new browser run by Planner is claimed.

[World's final one-camera receipt #2108](https://github.com/barocss/barocss/issues/2108#issuecomment-6230960815) fixes native `63b432099bfbe824a9a67bbe0c615ddbdb285579` and evidence-only child `1467d40e`. Its real file/CPU scene flow remains one camera. [World two-view admission #2111](https://github.com/barocss/barocss/issues/2111) is the next bounded connection: a new composed scenePin, exact base/view-set pins and two actual view-ID bookmark mappings. Original one-camera and fixture-only metadata contracts remain preserved.

Virtual's actual two-view playback requires the completed World two-view result. Rendering camera availability alone does not satisfy that dependency. The existing GPU construction failure #2107 remains a separate lifecycle gate for visual consumers. No extra placeholder adapter or arbitrary Rendering task is supplied while these dependencies are pending. Exact checks, first failures, current readiness and native/Integration boundaries remain in the Issues.

Rendering's [final pending-file UI correction](https://github.com/barocss/barocss/issues/2109#issuecomment-6230966110) records a failed new browser case, repaired code `eac8b8f2` and8 final passing view groups. The pure reader/base/sidecar remain byte-identical; #2111 explicitly retains its valid81bff1af data pin. Preserve the original failure and both immutable receipts.


## Real Virtual scene and directed-view flow — 2026-10-17

[World two-view receipt #2111](https://github.com/barocss/barocss/issues/2111#issuecomment-6231073841) fixes native code/fixture `2cdbb8e394aa9d909d2b39fe2e880ad4cdb3ee3f`, evidence-only `80dc8584`, and the838-byte World referencing both actual Rendering views. Planner independently checked its file hash and committed public entry. These are actual CPU/file dependencies; World browser/GPU and Integration remain separate.

[Virtual actual scene/view/file flow #2112](https://github.com/barocss/barocss/issues/2112) consumes that public World entry and its original Rendering81bff1af dependency. Virtual owns the desktop host, bounded local transport for the Node/file provider, authored experience and directed timing. The first camera sampling profile is limited to the actual two perspective cameras with equal target/up/fov: linear eye position using the existing CameraState. This is an app-local timing choice; it adds no shared camera engine. Old symbolic experiences remain metadata-only rather than silently acquiring real geometry.

[Virtual #2112 positive native flow](https://github.com/barocss/barocss/issues/2112#issuecomment-6231280074) is now implemented at code `6d3713d0586eebd43897944bae6f06dd17acf144`, evidence-only `f36c823a`. It records actual World/two-view display,6s playback and real experience Save/fresh Open. The real no-context construction check remains FAILED_BLOCKED on existing engine-owned #2107; one orphan device remains after full teardown. Normal-path10 cycles are separate passing evidence. Game keeps the same blocker. Rendering retains first product priority; its current material-workflow leaf is #2115. No engine ownership, shared registration, Integration or release authority changes follow. Issues own exact checks and pins; the Wiki records this dependency direction.


## Human correction: Rendering product feature supply — 2026-10-17

The human asked Planner and Rendering Execute to reconstruct the extensive existing Issues/Wiki into the Studio's basic-feature roadmap and keep it updated. [Rendering Studio roadmap](Rendering-Studio-Roadmap) is the canonical product order/exits; [backlog index](Rendering-Studio-Backlog-Index) maps103 historical Issues and51 topical historical Wiki pages. New-app native implementation is partial, not planning-only and not a completed product. Authored lights [#2113](https://github.com/barocss/barocss/issues/2113) and instance lifecycle [#2114](https://github.com/barocss/barocss/issues/2114) are native complete; current next feature is [#2115 material workflow](https://github.com/barocss/barocss/issues/2115).

Planner must review missing Editor authoring features whenever Rendering needs work. Data handoffs, downstream activity and additional recovery-only checks do not substitute for scene/material/light/camera/output delivery. Wider CAD producer approval, consumer work and release readiness must not block an independently admitted Rendering feature. Keep the current task plus one next candidate small; do not create all milestone cards at once. Preserve current WIP, exact human instructions, frozen scopes and first failures before switching work. Run new verification when it proves the selected feature or resolves its concrete blocker.

Historical old Editor Issues/pages keep their original ownership and evidence; they are requirement references. No legacy code restoration/copy, CAD editing, engine lease transfer or shared/Integration action follows from this correction. Product completion, native/browser evidence, Integration adoption and release remain separate.


## Human follow-up order after material work — 2026-10-17

After #2115 completes its actual bounded material flow, Planner supplies Rendering Issues in the explicit order **Environment → Camera → Image output**. The canonical [Rendering roadmap](Rendering-Studio-Roadmap#execution-order-and-small-queue) defines the first bounded user flow and exit for each stage. Check actual native schema/API/receipt and existing Issues/claims before creating or updating the next card. Do not add later functionality to the active material task or create a bulk speculative queue.

On every feature completion, update the same roadmap and [feature inventory](Rendering-Studio-Feature-Inventory) rows with actual completed behavior, remaining scope, active/next Issue, native code/evidence pins and concrete blockers. Preserve original failures and the separate native/browser/file/Integration/release boundaries. User notification remains limited to meaningful supply, completion, actual failure/blocker or decision. This instruction changes neither the existing heartbeat interval/model nor any engine/CAD/Integration ownership.
