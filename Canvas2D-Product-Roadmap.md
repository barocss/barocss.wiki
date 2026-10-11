## 현재 Canvas2D 완료 경계와 다음 결과 · 2026-10-11

아래 과거 계획의 상태 표시는 이 요약으로 대체합니다. 기존 소유권·파일·거부·cleanup 계약과 최초 실패 기록은 그대로 남깁니다. [현재 실행 표와 근거](https://github.com/barocss/barocss/issues/660#issuecomment-6110395548)

| 범위 | 현재 상태 | 남은 조건과 유한한 결과 |
| --- | --- | --- |
| #1447 pointer path | CLOSED입니다. 코드 a8280264와 capture-loss 증거 2041a56f가 있습니다. | 아래의 before-code 표시는 이력이며 새 구현 대기가 아닙니다. [#1447](https://github.com/barocss/barocss/issues/1447) |
| #1452 RGB key | 8c451be3로 채택 후 CLOSED입니다. | 채택된 범위만 완료로 읽습니다. [#1452](https://github.com/barocss/barocss/issues/1452) |
| #1451 SVG arcs | 94a2a776 부분 채택입니다. 원래 session cleanup 부채는 열려 있습니다. | 원래 lifecycle/cleanup 조건을 실제 해당 세션 증거로 충족해야 합니다. #1548이 이를 대신 해소하지 않습니다. [#1451](https://github.com/barocss/barocss/issues/1451) |
| 다음 제품 결과 | #1566 SVG download, #1567 draft applicability, #1568 atlas seek는 before-code입니다. | 각각 저장 가능한 SVG, 적용 가능/불가능한 draft의 명확한 판정, 정해진 atlas 위치 이동이라는 유한한 사용자 결과로 닫습니다. 기존 계약의 실제 파일·화면·거부·cleanup 증거를 요구합니다. [#1566](https://github.com/barocss/barocss/issues/1566) · [#1567](https://github.com/barocss/barocss/issues/1567) · [#1568](https://github.com/barocss/barocss/issues/1568) |
| 이전 native 완료 | #1283/#1392/#1406은 native 완료와 정확한 채택 receipt 미확인을 구분합니다. | 기존 증거와 채택 범위를 먼저 대조하며, 완료된 흐름을 재실행하거나 자동 종료하지 않습니다. [현재 공백](https://github.com/barocss/barocss/issues/660) |

[#664](https://github.com/barocss/barocss/issues/664)는 닫힌 과거 prototype이며 열린 패키지 운영은 #660에서 추적합니다. 모듈은 실제 의존성에 맞게 자기 작업을 선택하고, Integration만 immutable delta를 직렬 채택하여 즉시 SHA·범위를 알립니다. 현재 통합 #1254/#674 수용, 전체 제품 완료와 출시는 별개입니다. 이 문서 정리가 새 코드나 실제 실행 성공을 뜻하지 않습니다.

---

# 2026-10-11 #1447 source binding clarification BEFORE binding changes / no owned-set expansion

The exact18-path owner contract and claim6104429805 remain. Runtime reuses unchanged `examples/canvas2d-scene/scene-history.mjs`. This old provider is untyped JS; the NEW owned controller/adapter remain strict checkJs:true. In owned public-types.ts, define an exact TYPE-ONLY SceneHistory interface and ambient `@example/scene-history` module; tsconfig paths may resolve that type entry. The SOURCE/emitted esbuild preparation aliases this example-only runtime specifier to the exact unchanged ../scene-history.mjs. This adds no runtime provider/copy, source tree edits, eighteenth-plus path, arbitrary-any declaration or weakened actual-host checking. Old provider typing is not newly qualified. Paired actual adapter probes still exercise the real unchanged SceneHistory runtime. Source-default/public source and emitted API mappings remain distinct. Freeze this alias/config and exact source hashes before browser GO. No native/browser was run for this clarification. Root publishes this clarification before implementing the alias binding. All original functional semantics/parent935baseline/claims/first-failure preservation/one actual flow/two Download-oneOpen/ownership/history/adoption limits are retained.

# 2026-10-11 exact author freeze: existing1447 FIRST / new1451 SVG arcs / new1452 RGB key

Functional contracts bb27881d501a839626da998b2702055078e2ad31 preceded direct1451/1452. Planner received ONLY new numbers/titles. All THREE independent source/build/browser lanes use ONLY adopted parent c8a914debde531fcb78c225e4f1e637bf5d78894. NEW plain sparse checkouts contain complete Canvas2D/examples/root files; other modules skip only in per-worktree metadata. Each clean before code/all935 baseline working blobs/all322 source-host-config hashes verified; shared common Git config3a063086 unchanged. No product code yet. Each exact owned set follows. Root alone index+README suffixes for1451/1452, workers their remaining13;1447 worker18new example paths. ROOTsource/probe/driver/hash GO before any navigation; actual Save FULLRETURN/rootfile before separate physical upload; every screenshot FULLRETURN/root view BEFORE native Dispose/cleanup. No completed flow replay.

## #1447

ONLY parent `c8a914debde531fcb78c225e4f1e637bf5d78894`, branch `codex/canvas2d-1447`, checkout `/Users/user/.barocss-ai/v3/wt/canvas2d-pointer-path-creation-native`, port31447, isolated browserc2d1447. Exact18 paths:

- `examples/canvas2d-scene/pointer-path-creation/index.html`
- `examples/canvas2d-scene/pointer-path-creation/style.css`
- `examples/canvas2d-scene/pointer-path-creation/fixture.mjs`
- `examples/canvas2d-scene/pointer-path-creation/authoring.mjs`
- `examples/canvas2d-scene/pointer-path-creation/main.mjs`
- `examples/canvas2d-scene/pointer-path-creation/flow.mjs`
- `examples/canvas2d-scene/pointer-path-creation/public-types.ts`
- `examples/canvas2d-scene/pointer-path-creation/tsconfig.json`
- `examples/canvas2d-scene/pointer-path-creation/README.md`
- `examples/canvas2d-scene/pointer-path-creation/evidence/probe.mjs`
- `examples/canvas2d-scene/pointer-path-creation/evidence/focused.json`
- `examples/canvas2d-scene/pointer-path-creation/evidence/build-observations.json`
- `examples/canvas2d-scene/pointer-path-creation/evidence/browser-flow.js`
- `examples/canvas2d-scene/pointer-path-creation/evidence/browser-observations.json`
- `examples/canvas2d-scene/pointer-path-creation/evidence/saved-document.json`
- `examples/canvas2d-scene/pointer-path-creation/evidence/edited-document.json`
- `examples/canvas2d-scene/pointer-path-creation/evidence/screenshot.png`
- `examples/canvas2d-scene/pointer-path-creation/evidence/observation.md`

Baseline proof `/tmp/c2d1447-before.json` SHA256 `99d1e50e940421971ec36a01dc44d230f9043800117737ea5e3c44ce6e75faf8`. Claim follows this publication BEFORE code.

## #1451

ONLY parent `c8a914debde531fcb78c225e4f1e637bf5d78894`, branch `codex/canvas2d-1451`, checkout `/Users/user/.barocss-ai/v3/wt/canvas2d-svg-arcs-native`, port31451, isolated browserc2d1451. Exact16 paths:

- `packages/barocss-canvas2d/src/svg.ts`
- `packages/barocss-canvas2d/src/index.ts`
- `packages/barocss-canvas2d/README.md`
- `packages/barocss-canvas2d/consumer/README.md`
- `packages/barocss-canvas2d/consumer/svg-arcs.mjs`
- `packages/barocss-canvas2d/consumer/svg-arc-types.ts`
- `packages/barocss-canvas2d/consumer/tsconfig.svg-arc.json`
- `packages/barocss-canvas2d/consumer/evidence/svg-arcs/probe.mjs`
- `packages/barocss-canvas2d/consumer/evidence/svg-arcs/focused.json`
- `packages/barocss-canvas2d/consumer/evidence/svg-arcs/browser-flow.js`
- `packages/barocss-canvas2d/consumer/evidence/svg-arcs/browser-observations.json`
- `packages/barocss-canvas2d/consumer/evidence/svg-arcs/source.svg`
- `packages/barocss-canvas2d/consumer/evidence/svg-arcs/saved-scene.json`
- `packages/barocss-canvas2d/consumer/evidence/svg-arcs/screenshot.png`
- `packages/barocss-canvas2d/consumer/evidence/svg-arcs/observation.md`
- `examples/canvas2d-scene/svg-v5.html`

Baseline proof `/tmp/c2d1451-before.json` SHA256 `a9800f7a4f781baf179a5a5f35f26b845416657ab8bc29d45d34740d0e632f8a`. Claim follows this publication BEFORE code.

## #1452

ONLY parent `c8a914debde531fcb78c225e4f1e637bf5d78894`, branch `codex/canvas2d-1452`, checkout `/Users/user/.barocss-ai/v3/wt/canvas2d-image-color-key-native`, port31452, isolated browserc2d1452. Exact16 paths:

- `packages/barocss-canvas2d/src/image-color-key.ts`
- `packages/barocss-canvas2d/src/index.ts`
- `packages/barocss-canvas2d/README.md`
- `packages/barocss-canvas2d/consumer/README.md`
- `packages/barocss-canvas2d/consumer/sprite-blend.html`
- `packages/barocss-canvas2d/consumer/sprite-blend.mjs`
- `packages/barocss-canvas2d/consumer/image-color-key-types.ts`
- `packages/barocss-canvas2d/consumer/tsconfig.image-color-key.json`
- `packages/barocss-canvas2d/consumer/evidence/image-color-key/probe.mjs`
- `packages/barocss-canvas2d/consumer/evidence/image-color-key/focused.json`
- `packages/barocss-canvas2d/consumer/evidence/image-color-key/browser-flow.js`
- `packages/barocss-canvas2d/consumer/evidence/image-color-key/browser-observations.json`
- `packages/barocss-canvas2d/consumer/evidence/image-color-key/saved-document.json`
- `packages/barocss-canvas2d/consumer/evidence/image-color-key/exported.png`
- `packages/barocss-canvas2d/consumer/evidence/image-color-key/screenshot.png`
- `packages/barocss-canvas2d/consumer/evidence/image-color-key/observation.md`

Baseline proof `/tmp/c2d1452-before.json` SHA256 `b26aa4d0c595d395392f227ccdbb99acd78a817390dd86dd54a4df68b782cb3d`. Claim follows this publication BEFORE code.

Original1425 INCOMPLETE/separate1435 bounded correction/original1407 INCOMPLETE/separate1410 correction, all prior natives and first failures/pending adoptions/deferred1032/archives/shared dirt preserved.1428 exact adopted CLOSED receipt6104341540; other completed natives never redone. Broader1254/674 acceptance UNRUN.

# 2026-10-11 owner adoption and next concurrent author contracts

## #1428 exact adopted and scoped CLOSED

Native ddf60f777803a66240b3c8166671b76fb54a1ecb (ONLY parent ebae6a1409467638b3c2aeaac7049991c368180e) was adopted at c8a914debde531fcb78c225e4f1e637bf5d78894 (ONLY parent 3d73185e2d2adddc22bbed60afaf2a1d278af6a5). Root independently verified the single-parent patch topology, all16 owned base/native/current-parent/adopted blobs (13 exact and3 full current-parent+exact native additive suffixes), current adopted ancestry, original named clean checkout/working blobs and retained native proof. Actual Issue1428 is CLOSED; owner receipt6104341540. Original sole674 handoff6104115509 was updated in place. No build/type/probe/browser/file flow was rerun. Original native first failures and selected-native-interior limits remain fixed. Broader current1254/674 runtime acceptance stays UNRUN.

## Three separate concurrent author scopes

Existing READY1447 is selected FIRST. New SVG endpoint-arc import and encoded RGB key preparation follow independently on the same intended adopted parent c8a914debde531fcb78c225e4f1e637bf5d78894. These are functional pre-code contracts; publication precedes new direct Issues. Exact clean author checkouts, source/owned inventories and claims still must precede any code. Root plus THREE transient full workers use disjoint source/build/browser lanes. Root alone commits/handoffs; Integration alone adopts. No completed native replay/current integrated-UI start gate/new permanent chat/model/cadence/product push/PR/npm/install/packed/full-producer/performance/GC/context-loss campaign.

Original1425 remains contract-INCOMPLETE; separate1435 bounded correction and completed1429 remain OPEN exact-adoption pending. Original1425FIRST1435SECOND and sole handoff6104115509 stay authoritative. All prior completed natives/first failures/pending/deferred1032/archives/shared dirty sources remain preserved.

---
work_id: canvas2d-pointer-path-creation-1447
artifact_type: contract
status: proposal
owner_role: ExecuteCanvas2D
source_request: repeated-concurrent-implementation+existing-ready-1447
last_updated: 2026-10-11
---

# #1447 pointer-created Q/C artwork — owner pre-code contract

Existing READY [#1447](https://github.com/barocss/barocss/issues/1447), Planner Wiki54740324 beforeIssue, takes priority over new candidates. This is a private proposal, not code, a build or an executed flow. Root must publish the final functional contract/clean parent/18-path freeze/claim BEFORE product code.

Proposed ONLY parent: adopted c8a914debde531fcb78c225e4f1e637bf5d78894. It replaces the earlier3d73185 proposal before freeze and includes adopted1428 SVG; pointer providers are unchanged. Reuse adopted1370 public-control adapter and unchanged scene-history; unadopted1406 split, completed1425/1435/1428/1429 or895 campaigns are excluded.

## Exact eighteen NEW owned paths

All under `examples/canvas2d-scene/pointer-path-creation/`:

1. index.html
2. style.css
3. fixture.mjs
4. authoring.mjs
5. main.mjs
6. flow.mjs
7. public-types.ts
8. tsconfig.json
9. README.md
10. evidence/probe.mjs
11. evidence/focused.json
12. evidence/build-observations.json
13. evidence/browser-flow.js
14. evidence/browser-observations.json
15. evidence/saved-document.json
16. evidence/edited-document.json
17. evidence/screenshot.png
18. evidence/observation.md

No core/schema/renderer/document/package/index/root/lock/manifest/old-example or original-proof edits. `../scene-history.mjs` and `../path-control-editing/controls.mjs` remain immutable imported providers. One worker owns all18 plus its isolated ignored build/Node/private browser/server outputs; root owns Wiki/GH/review/sole nativecommit/handoff, Integration alone adopts. Worker is not alone and preserves other lanes.

## Public source and compatibility profile

Public source-default `@barocss/canvas2d` → this exact checkout's `packages/barocss-canvas2d/src/index.ts`; document entry → `src/document.ts`. No private schema/compiler/renderer getter/import. Public createPathBuilder methods are moveTo, quadraticCurveTo, bezierCurveTo, lineTo, closePath, build; createDisplayTree/createPath/addChild, PathHandle.setPath, viewportToWorld/worldToViewport and handle.toLocal/toWorld are available. Existing hitTestAll is copied bounded top-first API from CLOSED895; no new stack API.

Scene schema29/current tree, logical-px/Xright/Ydown, v1 complete document. Source-default package exposes TS; real browser therefore runs the prepared public SOURCE BUNDLE, not raw TS and not a claim of native emitted UI. One source/emitted controlled adapter/public-API probe and explicit emitted declaration imports qualify emitted consumption separately. The actual browser SOURCE flow runs ONCE. General pen modes, multi-segment paths, stylus/pressure, clipboard and arbitrary importer/editor remain outside this profile.

## Base artwork, IDs and bounded authoring

Logical480×320, DPR2/backing960×640/full2457600RGBA bytes. Initial VIEW fixed panX12/panY8/zoom1.1, reset to these documented defaults on Open because view is not serialized. Root Back opaque[26,31,41,255]/255 width480/height320 at0/layer-10. Parent group at(40,32), scaleX1.2/scaleY1.1/rotationPI/12/layer0/visibletrue/alpha1/hitModeauto. Parent children in authored order Marker and StableSprite: Marker at(260,60),16×16, green[64,255,64,255]/255/layer10; StableSprite at(260,95),24×24, layer10/opacity1/nearest/normal/anchor0/tint1, imageIdStableCyan. The one owned caller-defined1×1RGBA asset is [0,255,255,255]. No decode/font/2D/bitmap producer.

Initial scene has exactly4nodes/one4-byte asset and **ZERO paths or Q/C commands**. Every accepted path derives its start/end/control values from recorded actual native events, never an initial static curve. Unrelated Back/Marker/StableSprite fields/assets/paint/hit witnesses remain exact. Parent metadata excluding children remains exact; authored created paths append without rearranging originals.

Example caps:8 authored single-curve paths/12totalnodes/40storedcommands, one StableCyan asset4bytes, Scene UTF8≤64KiB/document≤96KiB (inside unchanged public1MiB/48MiB/16assets/32MiB/device limits),50 history entries. Creation point primitives finite within±512, normalizing derived -0 to+0; derived closing Y must also fit this bound. A control edit keeps endpoints and unowned commands/styles exact. Complete public builder/tree/renderer admission still enforces real geometry/device/refusal limits. Consumer/profile errors are explicitly distinct from actual provider errors.

IDs `CreatedQ1`, `CreatedC2`, then one globally monotonic suffix. Reserve at first start placement, increment through cancellations without reusing a consumed ID; max256reservations before SCENE_LIMIT. Check full existing node/context IDs; reserve set is example state, not a library ID-generator API. On Open derive the next free suffix from admitted authored IDs, preserving saved identities. Asset namespace is separate. Mode selection, selection/drafts and reserved counters are not document fields.

## Actual pointer placement and independent coordinate contract

Creation is a multi-phase consumer transaction. Choose Q/C mode; click start and end; C additionally clicks first control. These placements are CPU draft data only, with no new Scene node/history/GL. Final control pointerdown captures the pointer on persistent stage; a real move of at least0.5 local pixels supplies the final control and makes the first complete preview. Later moves reuse that ONE preview renderer. Pointerup without valid movement cancels the whole draft; start/end clicks themselves intentionally require no drag.

Actual frozen intended requests:

- Q: start(20,90), end(110,90), control press(65,35) → real drag(65,25).
- C: start(140,95), end(230,95), first-control click(160,25), second-control press(210,135) → real drag(210,125).
- First accepted edit: Q control →(65,45).
- Post-Open accepted edit: Q control →(65,35).
- Additional canceled Q uses distinct start/end around(270,145)/(330,145), final-control press(300,100) → move(300,90), then real Escape. It is never committed.

Each accepted Q builds M(S),Q(C,E),L(E.x,E.y+20),L(S.x,S.y+20),Z; C builds M(S),C(C1,C2,E),the same derived two Ls,Z. Each has5commands, identity path transform and declared solid nonzero fill +same-color2px stroke: Qblue[0,128,255,255]/255/Cpink[255,64,128,255]/255. Creation styles are consumer choices; no implicit general smoothing.

CSS event→actual canvas DOMRect/backing/DPR → logical viewport → public renderer.viewportToWorld → public Parent.toLocal exactly once. Identity path transform makes that authored path-local position. Existing adopted control adapter maps later edits through public Path.toLocal. Overlays use public Path.toWorld/worldToViewport and actual DOMRect; they are outside Scene and do not intercept unrelated paint.

Record every actual received client coordinate/rect/pointerId/isTrusted. Independent manual inverse first removes VIEW, subtracts Parent translation, rotates by−PI/12, divides by1.2/1.1. Compare authored values to that **actual received** input oracle tolerance1e-8. Record requested-CDP versus received-coordinate quantization separately; do not require1e-8 parity with intended requests. No rounding to backing pixels and no CAD exact-coordinate claim. Public view-basis probes plus actual CSS/backing and copied accepted transforms are the currentness signature; no private renderer getter.

## Preview, admitted swap and history boundaries

Keep BASE accepted scene/tree/renderer/assets/canvas untouched and alive for the whole transaction. First valid complete move creates fresh copied full CPU tree/new node through public builder/createPath/addChild, snapshots source data/assets and allocates ONE fresh preview renderer. Admit all assets/scene/view and render it before showing it. Later moves create another full copied CPU candidate but use the SAME preview renderer updateScene+render. No incomplete M-only geometry is submitted to renderer.

On any preview/candidate error immediately discard/close preview and restore/display BASE; accepted source/asset/frame/history stay exact. An update followed by render is not a combined atomic rollback guarantee; a preview may be disturbed before it is discarded. Native errors remain visible, not silently substituted. On successful pointerup, last successfully rendered full candidate is admitted; prepare copied CPU ledger/history before publishing the accepted session, then swap and only afterwards release old BASE. One completed creation=one history entry, one completed control drag=one entry; no entry per move/placement. Failure/cancel/no-motion adds none.

Reuse existing50-entry SceneHistory with a public parse/stringify validation +no-op render facade AFTER GPU admission. It is CPU snapshot history, not a new core engine or a claim that its render facade admitted GPU. Stage history/ledger separately before accepted swap so rejection cannot corrupt the prior position/redo branch. Consumer history shows source identity and exact copied data; mode/selection are transient. Selection fallback resets when Undo removes a selected created node.

Actual sequence uses **Undo twice, Redo twice** after creation+control edit: first Undo removes the edit, second Undo removes created C, first Redo restores exactly the same C ID/commands, second Redo restores the Q edit. A lone Undo after an edit would not prove removal of created artwork. Open replaces/reset history to length1/position0; restored edit then adds exactly one entry.

Cancel on real Escape, owned pointercancel/lostcapture, blur, incompatible CSS/backing/view/accepted transform signature, stale generation, document replacement, competing operation or disposal. Reject competing pointer IDs without overwriting current primary draft/capture; only own pointer is released. Save/history controls disable while a draft/gesture is active. File-text/Open and pending serialization use entry+postawait disposed/currentness guards; no late resurrected canvas/tree/listeners. Open performs public parse/reconstruct/profile admission and complete candidate rendering before accepted swap; unsupported topology/IDs/assets dispose candidate and retain BASE. Callback/observer registration is owned; bind failures close candidate before swap.

## ONE native source browser/file flow

Before navigation install external all-GL/native-is handles/EventTarget target+callback+capture identities/native set/release pointer/observer/URLs/asyncHash/errors/request tracking. No unsupported Node dynamic imports in CLI VM: any AST/preparation data are assembled by a separate Node22 runner before approved navigation.

1. Bootstrap initial4nodes/asset4, no paths. Actual Q start/end/control placement+drag →commit newQ. Actual C start/end/c1/c2 placement+drag →commit newC. Prove actual commands from received events and true new IDs.
2. Actual Q control drag →commit. Undo2/Redo2 prove edit undo and removal/restoration of created C identity/data. Frame/unrelated asset/color/hit witnesses independent; actual paths were not fixture substitutions.
3. Start a third creation, first valid move allocates one complete preview, real Escape restores prior full2457600 frame/source/history and closes preview. Additional explicitly attributed BEFORE-FIRST-MOVE controls cover no-motion and five cancellation/currentness cases (pointercancel/lostcapture/blur/CSSresize/stale-generation), plus competing pointer. They allocate no renderer. For controlled events report synthetic versus actual native signals; a controlled token test is not proof of external camera/transform rollback. Real CSSresize may change display size transiently; restore CSS and compare unchanged native backing/frame/source. Native actual capture state is queried for every unique recorded pointer ID before close.
4. Controlled NaN coordinate draft refuses with accepted Scene/frame/history unchanged and candidate0; distinguish consumer guard from provider. Separately one bounded actual public builder NaN refusal may provide the required provider error witness before GPU, clearly labeled controlled and not committed artwork. No broad producer suite.
5. Download1 through real public complete v1 serializer. Phase FULLYRETURN, all async hashes settled, URL revoked, native completed downloading/downloaded1, actual filepath/freshmtime/bytes/SHA/canonical current Scene/all asset4 copied to evidence/saved-document.json. Root verifies it BEFORE the separate physical chooser.
6. ONE physical input chooser/CLI upload of that genuine file; no run-code chooser handlers/pending old phase/setFiles loops. Fresh complete renderer/tree/all fields/IDs/asset4/full2457600frame match saved state, view resets to declared defaults, history length1/position0, selection/draft resets to admitted Q. No pointer creation/asset/font helper rerun on Open.
7. Real restored Q control drag to requested(65,35), preserving all unowned commands/new C/unrelated fields/assets; received inverse/data/paint-hit proof. Download2 with DISTINCT filename `pointer-path-edited-document.json`, native downloading/downloaded second event and independentfreshmtime/bytes/SHA/canonical scene copied to evidence/edited-document.json. Phase FULLYRETURN and root nativefile2 review. First filename `pointer-path-document.json` is not overwritten. **No second Open and PNG0.**
8. Screenshot fully RETURN then root views actual artwork/control UI BEFORE terminal. Dispose only afterwards, query all native resources/listeners/captures/observer/URLs, late pointer/repeat inert, disable controls. Close own browser/server only after persisted API proof.

Expected11GL (ALL actual, including unexpected ones): bootstrap1/Qcreation-preview2/Ccreation-preview3/Qedit-preview4/Undo5&6/Redo7&8/canceledthird-preview9/freshOpen10/restorededit-preview11. Every context has one texture for StableCyan; expect eachshader4/program2/buffer3/VAO2/texture1/FBO0. All created/deleted/native-live0/error0/noLoss before closure; do not hide an unexpected or failed candidate.11 is below typical16 active-context ceiling; no hardware/performance claim.

Expected native capture12/release12: actual final-control/edit drags5 (Q,C,firstedit,realEscape,restorededit), no-motion1 +five pre-move cancellation/currentness1each +competing-pointer1. Creation placements do not capture; only final-control/edit pointerdown does. Lost capture may release externally; ledger attributes that release and owner must not double-release. All actual set/release target+pointer IDs and final stage.hasPointerCapture(uniqueID)==false required, not just internal captureActive counters.

Exactly16 owned host EventTarget callbacks: stage pointerdown/move/up/cancel/lostpointercapture5; window blur/keydown2; mode/path/control select change3; Apply/Undo/Redo/Download/Dispose button click5; file inputchange1. Overlay slots use delegated stage handlers, not per-overlay listeners. Renderer native lost/restored2×11=22; **ALL38 identities** added/removed/active0 with targets/type/callback/capture before close. External audit listeners are separately attributed, not an all-DOM guarantee. One ResizeObserver disconnect, observed-target setempty; no ticker. Native Save URLs2revoked. Source asset no decoder/font/private2D/bitmap; expected0. Callback populations, capture counts and contexts are observations, not grounds to silently omit unexpected ones.

## Independent shape and file oracles

At intended Q values the Bernstein midpoint is(65,57.5) beforeedit and(65,67.5) aftercy45: local strip(65,62.5) changes Qinsideblue to Back while source endpoints remain. Use recorded actual coefficients to calculate an independent midpoint; fixed interior witnesses have margin against received-coordinate quantization. Cubic midpoint at intendedS/C1/C2/E is(185,80); ±12 localY provide declared insidepink/outsideBack away from stroke. Manual Parent*VIEW forward maps these points, Marker and cyanSprite centers to native sample/hit queries; frozen selected-interiorRGBA tolerance2. Native wholeframe file match is same-runtime exact2457600bytes, not a global raster/Bézier boundary certificate. Current background/view leaves expected transparent viewport strips; do not mistake CSS background for framebuffer.

Read full Scene/ID/command/transform/paint/parent-child/asset bytes independently. File1 vsfile2 includes only expected restored control differences and real native artifact hashes. Reopening is not inferred from screenshot. History removal/restoration equality includes source IDs, controls and unrelated data. Every failed/canceled state comparison names excluded intentional diagnostics/reservation/generation counters; accepted artwork/assets/frame/history remain exact.

## Exact preparation/build/type/probe commands

Node22.22 path `/Users/user/.nvm/versions/node/v22.22.0/bin`, existing direct primary ignored dependency runtime in isolated checkout; no install/shared output writes.

- Once: `pnpm --filter @barocss/canvas2d build:library` for own emitted public JS/declarations needed by explicit compiled consumption; no package source changed.
- ONE affected SOURCE example build/preparation: `node examples/canvas2d-scene/pointer-path-creation/flow.mjs --source /tmp/c2d1447-source`. Implement this actual command with esbuild aliasing only this checkout's public index/document source entries and bundling the new example +unchanged imported history/control adapters; copy own HTML/CSS into OUT, not root. No browser starts in preparation.
- `flow.mjs --emitted OUT` may expose the declared equivalent emitted alias profile for reproducibility, but a second native/UI preparation/run is not required or claimed in this bounded flow. Paired probe imports/bundles emitted PUBLIC API directly in memory; it does not need a second successful example/UI campaign.
- `node_modules/.bin/tsc -p examples/canvas2d-scene/pointer-path-creation/tsconfig.json --noEmit`: strict checkJs true over actual owned fixture/authoring/controller/preparation code +public types, public source paths and EXPLICIT ../../../packages/barocss-canvas2d/dist/index.js/document.js declaration imports. Fix actual errors and retain first runs. Do not claim strict host checking from checkJs:false.
- ONE successful `node examples/canvas2d-scene/pointer-path-creation/evidence/probe.mjs`: actual adapter/controller source against independently source-bundled/emitted public APIs, received CSS inverse, builder commands/copy semantics, history/control candidates/ID freshness/Undo-created-node removal/currentness/disposal/refusal cases. Model native stage with explicitly controlled resource doubles only where needed; GPU/frame/native capture proof belongs actual browser, not static unused counters. No inert-import/zero-allocation claim without actual observation.
- Native own server/CLI session/port selected in authorfreeze; source-bundled prepared output only. Approved evidence/browser-flow.js and every dynamically loaded source/prep/private harness hash frozen before navigation. Root source/probe/types/driver GO precedes actual flow. Preserve original first setup/type/probe/fixture/runtime errors; no successful numerical rerun or accepted Q/C/Edit/Save/Open replay/source-driver retuning after acceptance.

## Current source anchors and status boundaries

path-builder.ts1..24 exactpublicmethods; scalar27..33 ±1e6/finite/-0 admission, sequence256cap. index.ts23..24 exports builder. display-tree publicPointConversion/createPath/fromScene current29; adopted controls.mjs generic q/c1/c2 copy adapter/localPoint/viewBasis. scene-history.mjs1..75 actualcopied50-entry implementation, rendererfacade semantics are consumer-owned. Reuse these without changing their original source or15path1370 proof. Existing1406 split is unadopted and not used. ExistinghitTestAll renderer725..748/#895 is not new work.

Original ready contract54740324 beforeIssue. No current implementation/run/qualification at this proposal. Root publishes beforecode; author native, Integration adoption and composed1254/674/file/release acceptance remain distinct. No product push/PR/npm/deploy/newpermanentchat/model/cadence or broad suite/packed/performance campaign.


---
work_id: canvas2d-svg-arc-import
artifact_type: contract
status: ready_for_build
owner_role: ExecuteCanvas2D
source_request: heartbeat
last_updated: 2026-10-11
---

# Bounded SVG endpoint arcs into editable existing paths

## Status and parent

Proposal only. No product source, build, probe, browser or remote mutation follows from this private document. Root must publish the functional contract before creating its Issue, then publish exact author freeze and claim before code. The only compatible parent is `c8a914debde531fcb78c225e4f1e637bf5d78894`. Adopted #1428 is complete and is not replayed. Root owns Wiki/GH, reviews, final source/driver hash freeze, sole native commit and handoff. Integration alone adopts. Workers are not alone and must preserve all other checkouts, pending natives, source and evidence.

## User result and existing source gap

Import a solid SVG badge whose single path mixes straight edges with a partial, rotated elliptical edge. Canvas2D draws copied native C commands. A host edits those controls through public PathHandle.setPath, saves a current v1 document, opens it into fresh handles, and edits again.

At adopted source, svg.ts pathPattern and commands accept explicit absolute M/L/Q/C/Z. The original #707 contract and retained unsupported-arc.svg deliberately refuse A. Existing PathBuilder.arc is a completed signed-sweep circular builder (#925), starts a new M subpath and uses one radius. PathBuilder.ellipse (#882) is a complete four-C oval. Public path scale/rotation can display an isolated partial ellipse, but transforms the whole mixed path and stroke and does not process SVG endpoint flags or radius correction. Hand-writing the SVG endpoint conversion in a host repeats nontrivial geometry and parser admission. No duplicate circular or full-ellipse helper is added. All-state searches for Canvas2D elliptical/endpoint/SVG arc normalization found no matching executable child.

## New public profile and old compatibility

Add synchronous `importSVGArcElement(root: Element): { scene: SceneV5; diagnostics: SVGImportDiagnostics }`. Return the SAME diagnostics shape and an authored SceneV5, as the existing importer does. No new public Scene, PathCommand, document version, arc node, arc metadata, renderer primitive, shape exporter, glyph/image/gradient support or dependencies.

Use the smallest shared private import core/profile. Existing `importSVGElement` retains exact old accepted output, ID generation, errors and A refusal. Keep all old fixtures and evidence immutable. Only the new profile accepts explicit uppercase absolute A in addition to the existing explicit M/L/Q/C/Z grammar. Do not accept relative commands, omitted command repetition, H/V/S/T, arbitrary paints, CSS, images, text, filters, external references, skew/matrix or unsupported inheritance. Existing viewport, viewBox, transform order and representable solid paint semantics remain.

## New-profile bounded DOM admission

Before the existing unbounded collect or token materialization, walk native childNodes iteratively. Do not use Array.from on an unbounded attributes/children list.

- At most 255 Elements, INCLUDING the SVG root. Source non-root Elements become Scene nodes, with two generated wrappers: E-1+2 = E+1 <=256.
- At most 1024 DOM nodes visited, including text/comments. Read each native childNodes.length and refuse >1024 BEFORE copying/pushing children. Stop before pushing a node beyond the total visit allowance.
- DOM node depth <=16 (root depth1). Independent normalized Scene depth <=16 and nodes <=256 apply before admission. Element source depth d becomes Scene depth d+1; source element depth16 can therefore refuse derived Scene depth17. Do not promise that every DOM-depth16 input is accepted.
- At most16 attributes per Element; check native attributes.length BEFORE array materialization. Bound each name/value JS string length <=1048576 BEFORE UTF8 encoding. Sum UTF8 attribute names and values <=1048576. This is an attribute budget, not a claim that all comments or native parser allocations fit that byte count.
- At most32 source paths; at most256 explicit source commands and256 normalized output commands per path. Check token/command budgets incrementally BEFORE accumulating an excess array. All core Scene geometry/flattening limits remain independent gates.
- In the new host, also reject a source file >1MiB before file.text/DOMParser. DOMParser remains a host facility. Source API accepts an Element; no ordinary-object getter-zero or inert DOM-import claim is made.

Budget excess is SCENE_LIMIT. Other unsupported XML/grammar remains UNSUPPORTED_FEATURE. Malformed supported numeric/flag geometry is INVALID_SCENE. Existing old-profile behavior is not changed by these new guards.

## A grammar and math

Each explicit A requires exactly `rx ry rotation largeArc sweep x y`. Flags must be raw lexical tokens `0` or `1`, not 1.0, signed values or adjacent compressed flag syntax. Coordinates are finite within +/-1e6. Input numeric negative zero refuses under existing numeric policy. Rotation magnitude <=360 degrees. Radii are nonnegative, either0 or in [.001,1e6]; negative radii and smaller positive radii refuse as an explicitly narrower profile.

Use the previous current point, including correct M and Z tracking. Equal endpoints omit A without inserting a new subpath. If either radius is0, emit L to the final endpoint. An otherwise empty/unrepresentable derived path must refuse before adoption; do not fabricate drawable geometry. The new profile may report INVALID_SCENE for derived empty geometry while preserving old-profile error behavior.

For a nondegenerate arc:

1. Rotate the half endpoint difference into ellipse coordinates.
2. Compute normalized ratios and stable hypot. If their norm exceeds1, enlarge both radii by that norm, preserving the radius ratio. Refuse corrected radii, centers, angles or generated coordinates that are nonfinite or outside authored bounds. Avoid the rx^2*ry^2 center formula and unstable cancellation: use h=hypot(u,v), u=xPrime/rx and v=yPrime/ry. If h>1, after radius correction set the primed center to0 (the corrected endpoints are diametrically opposed). Otherwise require0<h<=1 and use sqrt((1-h)*(1+h)) with normalized u/h,v/h to form the primed center. This avoids squared-radius products, negative-radicand epsilon policies and cancellation of1-h*h. Any nonfinite or unrepresentable intermediate refuses; no arbitrary clamp or geometry substitution.
3. Choose center sign from the two flags. Use atan2 of cross/dot for start and signed sweep, with the SVG sweep adjustment. Refuse unrepresentable derived geometry.
4. Split the signed sweep into at most8 intervals of magnitude <=pi/4. For each interval use tangent controls with `k = 4/3 * tan(delta/4)` on the unit circle, then apply the rotated ellipse affine. Emit C only, with no new M or Z. Pin the final endpoint to the literal authored endpoint. Normalize DERIVED -0 to +0.
5. Preserve subsequent L/Q/C/Z and current-point semantics. Build only a complete private candidate. A failure returns no partial result and changes no caller Element or accepted host state.

This is approximate cubic geometry. There is NO universal accuracy, exact ellipse/circle, exact native SVG boundary, source parameter recovery or whole-frame native SVG parity claim. The algorithm and work bounds are frozen; independent bounded probes and interior native witnesses establish only their recorded scope.

Primary rules: [W3C SVG2 endpoint arc syntax](https://www.w3.org/TR/SVG2/paths.html#PathDataEllipticalArcCommands), [endpoint-to-center conversion](https://www.w3.org/TR/SVG/implnote.html#ArcConversionEndpointToCenter), [radius correction](https://www.w3.org/TR/SVG/implnote.html#ArcCorrectionOutOfRangeRadii). These support the proposed interpretation. No new algorithm/runtime proof has executed yet.

## Explicit public source5-to-editable29 consumer construction

Reuse examples/canvas2d-scene/svg-v5.html with explicit `?arcs=1` mode and a new consumer/svg-arcs.mjs. Preserve the default old branch, fixed old fixtures and evidence. Provide accurate heading/caption explaining approximate normalized controls. No invisible 5-to29 version relabel: createDisplayTreeFromScene rejects Scene0..5.

Keep the importer SceneV5 and unchanged diagnostics as separate source records. Construct the editable tree through public createDisplayTree(source.contextId), recursively using ONLY createFrame, createContainer and createPath plus parent.addChild in source order. Check kinds before field access. Preserve IDs/layers/transform/clip/dimensions/fill/stroke and every copied command. Current snapshot29 obtains explicit visible=true, alpha=1, hitMode=auto and current stroke defaults butt/bevel/empty-zero dash/miterLimit4. Omitted pivot/mask/hitArea remain omitted. Do not infer extra author state. Probe every authored field/hierarchy relation by ID and order; compare defaults separately and prove independent command ownership.

The resulting current Scene29 supports public PathHandle.setPath. A v1 Save contains current Scene29 with zero assets. Fresh public stageCanvasDocument and createDisplayTreeFromScene reconstruct29 directly. Cold Open performs no SVG parsing/arc conversion, font preparation or source-profile inference. Saved source5/diagnostics are not falsely restored from the current document. Clear source-only provenance on cold Open and show that it opened an editable normalized document.

## Fixed source SVG and edits

Commit evidence/svg-arcs/source.svg BEFORE runtime; it is a bounded authored input fixture, not a manufactured download. Logical600x300, DPR2, backing1200x600, full2880000 RGBA bytes. Root SVG id SVGArcBoard, width600, height300, viewBox0 0 600 300. Two authored root children:

- SourceBackgroundPath, sibling layer0: closed full600x300 rectangle, solid #202838.
- SourceGroup, sibling layer1: `translate(90 15) rotate(5) scale(2)`. Child ArcPath, layer0: `M 60 120 L 140 120 A 20 40 90 0 1 100 100 L 60 100 Z`, fill #2266cc, stroke #eef2ff, width4, bevel join, butt cap, nonzero fill.

The input quarter has analytic center(140,100), radii(20,40), axis rotation90degrees and sweep+pi/2. It yields two <=pi/4 C segments within the same authored path. Source IDs, two generated wrapper IDs and order are recorded completely; no source ID collision is silently retagged.

First edit: copy all ArcPath commands; change first generated C.c1y by -12 through public PathHandle.setPath while preserving fill/stroke/other commands. Save this edit once. Restored edit: copy the reopened commands and change the last generated C.c2x by +10. These are ordinary C edits, not recovered ellipse parameters. Caller arrays are mutated after candidate admission to prove copied ownership.

Refusals before any new candidate renderer: malformed flag, too-small nonzero radius/derived out-of-range geometry, and normalized-command budget excess, each from a separate retained source draft. Capture actual causal error messages/codes, draft, canonical acceptedScene, IDs, arrays, full frame, hits and candidate/draw/resource counts. Reading observations for proof is not a zero-GL-read claim. A refused call preserves all accepted state. A source5 failure does not alter editable29.

## Host operations and lifetime population

New mode has a typed operation status and generation/disposal checks at every await boundary. Entry disposed allocates nothing. Stage a copied current tree and render it on a candidate canvas before replacing the accepted canvas; catch candidate failure and dispose exactly once. Store copied CPU Scene/source records. Rebind the accepted pointer and release all prior owned subscriptions before/at swap. Do not claim general atomic renderer transactions.

For this ONE flow the accepted renderer population is FIVE: default, source import, first C edit, document Open, restored C edit. Each edit deliberately uses a copied tree and candidate renderer before swap. Refused source drafts create no renderer. Each GL expects shader4/program2/buffer3/VAO2; textures/FBO/renderbuffer0. Track actual created/deleted object identities and native is*0/error0/not-lost for all5 before closure.

One native pointerdown callback per accepted canvas, plus two renderer context callbacks per canvas:15 actual canvas identities total. Eight owned controls: open-svg change; edit click; refuse click; Save click; Open-button click; Open-input change; Dispose click; window pagehide. Total23 DOM callback identities, each add/remove once and active0. One public stage pointer subscription per accepted session:5 added/5 removed separately. Pointer dispatch uses public hitTest and dispatchPointer; real events and semantic ArcPath/source-background hits are recorded. Terminal late pointer is inert; controls disable; repeated Dispose is stable. Track actual identities, not literal totals alone.

The actual native SVG reference is oracle-only, never a renderer fallback or displayed accepted replacement. Driver makes one same-origin Blob URL from the actual uploaded source SVG, calls native HTMLImage.decode once, draws into one private2D scratch at1200x600, reads reference pixels, then clears image src/revokes URL/resets scratch in finally. Save creates and revokes one additional URL. Expected actual image1/decode1/private2D1/bitmap0/URLs2. Every created backing and URL remains in the ledger, including failed candidates. Query native dimensions zero before page closure. No font work, ticker, pointer capture, PNG generation/export/decoding or JSON asset preparation.

## Independent focused and native acceptance

Use Node22 existing direct primary runtime, no install. One affected build; final existing common plus new scoped actual checkJs host/explicit source+emitted types. One eventual successful paired probe, preserving all initial failures and no successful rerun. Tests use actual profile/bridge source, not a mirrored implementation.

- Independent high-precision endpoint/ellipse/conic calculations and binary Bernstein evaluation; literal90degree quarter; all four flag combinations; radius correction; zero/equal endpoints; rotated/noncircular arcs; derived conditioning refusal; exact endpoints/sequence; source and result copies.
- New DOM attr/element/all-node/depth/string/UTF8, explicit/normalized command and path budgets, normalized wrapper depth; refusals before unbounded collection and excess accumulation. Max32 paths/256 commands each remain subject to existing geometry limits.
- Compare all legacy import results and errors, including A refusal, against an exact parent provider. No old browser campaign. Complete bridge authored fields/order/defaults and copies. Current source5 remains5; editable29 is constructed through public APIs, not a tag mutation.

Sole actual browser flow:

1. Open the new query mode once. Record browser/version, exact default population and all init facilities.
2. ONE separate physical SVG chooser/upload of committed source.svg. Record actual File.text1/inputchange and bytes. Import with new profile, build editable29 publicly, admit candidate before swap and prove all fields/copies. Native reference uses the actual uploaded file, not converted C commands as expected pixels. Check fixed deep interior/stroke/background points at actual backing pixel centers with independent literal inverse Group affine and tolerance2. No edge/whole-frame cross-renderer parity claim.
3. Use real source pointer, first public C edit and independent Bernstein/retained-other-fields witnesses. Run the three early source refusals, keeping all first errors and drafts. ONE v1 Save fully RETURNED, running=false/completed=true, genuine native file fresh mtime/SHA and canonical bytes. STOP for Root actual artifact verification BEFORE any JSON chooser.
4. ONE separate physical JSON chooser/upload of that genuine file. Fresh canvas/renderer/tree29, zero assets, all nodes/commands/IDs/transforms/paint/clip/order/canonical and complete2880000 frame equal to saved frame; actual File.text and no importer/arc calls. Public restored C edit leaves the reopened source-independent data and unrelated fields intact. Real restored pointer. Return screenshot for Root inspection BEFORE terminal cleanup.
5. Dispose once, late real pointer, repeat Dispose and disabled controls. ALL5 GL/native resources, all23 DOM identities/public5 subscriptions, scratch/image/2URLs cleaned before page close. Preserve every warning, first failure and population. Browser/server close only after full proof. PNG0. No accepted replay or source/approved-driver changes after first accepted input.

Initial native points are local(80,110) inside straight band, (110,117) inside arc region, (120,108) outside arc, (80,121) lower stroke-only, (80,99) upper stroke-only, (50,110) left background, (150,110) right background, plus root(20,20) background. At actual backing pixel centers invert only the literal transform; fill #2266cc, stroke #eef2ff, background #202838. These fixed points are away from curved boundaries; source SVG and C approximation are compared only at these interior witnesses. Edits use separate independent Bernstein/paint witnesses fixed before browser GO.

## Exact proposed sixteen paths

Root owns index and both additive README suffixes. Worker owns the other13 and sole ignored build/runtime/browser/server.

1. packages/barocss-canvas2d/src/svg.ts
2. packages/barocss-canvas2d/src/index.ts
3. packages/barocss-canvas2d/README.md
4. packages/barocss-canvas2d/consumer/README.md
5. examples/canvas2d-scene/svg-v5.html
6. packages/barocss-canvas2d/consumer/svg-arcs.mjs
7. packages/barocss-canvas2d/consumer/svg-arc-types.ts
8. packages/barocss-canvas2d/consumer/tsconfig.svg-arc.json
9. packages/barocss-canvas2d/consumer/evidence/svg-arcs/probe.mjs
10. packages/barocss-canvas2d/consumer/evidence/svg-arcs/focused.json
11. packages/barocss-canvas2d/consumer/evidence/svg-arcs/browser-flow.js
12. packages/barocss-canvas2d/consumer/evidence/svg-arcs/browser-observations.json
13. packages/barocss-canvas2d/consumer/evidence/svg-arcs/source.svg
14. packages/barocss-canvas2d/consumer/evidence/svg-arcs/saved-document.json
15. packages/barocss-canvas2d/consumer/evidence/svg-arcs/screenshot.png
16. packages/barocss-canvas2d/consumer/evidence/svg-arcs/observation.md

Build/types receipts live in focused.json/observation.md and private logs; no seventeenth build file. Do not touch original SVG importer proofs or existingarc/ellipse/gradient/Manual/core/schema/lock/common config files. No 1406/1393 dependency or rerun. Broader1254/integrated producer/pack/install/performance/GC/context-loss/release acceptance remains separate and UNRUN. Report exact parent/native scope and first records; Root alone commits/handoffs. No product push, PR, publication, new chat or cadence change.


---
work_id: canvas2d-image-color-key
artifact_type: contract
status: ready_for_review
owner_role: ExecuteCanvas2D
source_request: currentcanvas2dheartbeat
last_updated: 2026-10-11
---

# Encoded RGB color-key cutout preparation

Private draft only. No Wiki/Issue/claim/code/build/probe/browser acceptance is claimed. Publish the functional contract and exact author freeze before implementation. Latest intended parent `c8a914debde531fcb78c225e4f1e637bf5d78894` adopts #1428 and adds the root `exportSceneGradientSVG` export. Compared with its `3d73185e2d2adddc22bbed60afaf2a1d278af6a5` parent, image-color.ts/image-alpha-mask.ts/image-alpha-matte.ts and their public image exports are unchanged. Exact author parent is frozen only later. Existing ready #1447 proceeds independently first. Other worktrees and immutable completed native proof remain untouched.

## User result and alternatives

Remove a flat encoded-RGB background from an icon/sprite without replacing the original source pixels or reducing nonmatched partial alpha. image-color.ts55–72 preserves alpha; image-alpha-mask.ts55–71 uses one clamped affine RGB factor; image-alpha-matte.ts36–52 needs a caller-built mask. A single affine factor cannot remove an interior key while fully preserving colors on both sides along the same RGB line. A private matte-generation loop or elaborate multi-pass composition can implement the predicate; this is not a claim of mathematical impossibility. A named bounded one-pass operation avoids that private algorithm and its extra temporary images.

All-state exact applyImageColorKey/colorKeyImageAsset/chroma-key/background-removal searches returned0. Broader color-key results338/976/908 are unrelated. No existing matching ready implementation is identified. Existing libraries, image providers and old consumers are reused.

## Required public API and exact byte semantics

Export `type ImageRGBKey = [number, number, number]` and synchronous `applyImageColorKey(asset: ImageAssetInput, key: ImageRGBKey, tolerance: number): ImageAssetInput` from the root entry. All three arguments are required; no alias, optional default, normalized Color4, new Scene effect, or new document field.

Key channels and tolerance are primitive integer bytes0..255, finite and not negative zero. For each source texel, match iff `abs(R-keyR)<=tolerance && abs(G-keyG)<=tolerance && abs(B-keyB)<=tolerance`. Equivalent maximum-component-distance semantics are allowed. Bounds are inclusive. Matched output alpha is0. Every RGB byte remains EXACT, including newly hidden keyed RGB and already hidden RGB. Every nonmatched alpha remains EXACT, including1/64/128/255 and existing0. Alpha is not used for key membership. Extent and top-to-bottom rows are unchanged.

Tolerance0 keys exact RGB only;255 keys every texel. No feathering, desaturation, foreground extraction, physical color distance, linear-light, decoded cross-device key quality, ICC/HDR/EXIF, or photo-background quality claim.

## Full preflight, errors and resources

Admit the complete asset, complete key and tolerance before budgets or copied typed pixels. Asset: Object.prototype ORnull ordinary record with exactly enumerable own data width/height/pixels; integer dimensions1..4096/no-0; ordinary exact-prototype Uint8Array/exact nonshared RGBA8 extent. Reject ANY own override of buffer/byteLength/byteOffset/length. Do not enumerate pixel indices/own keys; unrelated pixel getters are not read. Key: ordinary Array.prototype array with own length3 data and exact length+three enumerable own data indices, no holes/extras/symbols/accessors. Values/tolerance are checked without coercion/getter invocation.

Malformed asset/key/tolerance throws INVALID_ASSET. A valid oversized asset throws ASSET_LIMIT only AFTER complete option validation; valid oversized asset plus malformed key/tolerance is INVALID_ASSET with typed-copy0. Input and same-size output each≤1MiB. One owned source RGBA copy and one independent output RGBA array, maximum2MiB internal typed payload. No pixel scratch, DOM/GPU/fetch/global retention/automatic registration. O(N) copy/pass. Output object/array independent from input/caller. Budget is internal typed payload, not process peak/GC or renderer/host copies.

## Exact sixteen owned paths

All paths below have package prefix `packages/barocss-canvas2d/`.

Root owns only additive index export and two README suffixes, preserving FULL existing contents:

- `src/index.ts`
- `README.md`
- `consumer/README.md`

Future worker owns the remaining thirteen:

- `src/image-color-key.ts`
- `consumer/sprite-blend.html`
- `consumer/sprite-blend.mjs`
- `consumer/image-color-key-types.ts`
- `consumer/tsconfig.image-color-key.json`
- `consumer/evidence/image-color-key/probe.mjs`
- `consumer/evidence/image-color-key/focused.json`
- `consumer/evidence/image-color-key/browser-flow.js`
- `consumer/evidence/image-color-key/browser-observations.json`
- `consumer/evidence/image-color-key/saved-document.json`
- `consumer/evidence/image-color-key/exported.png`
- `consumer/evidence/image-color-key/screenshot.png`
- `consumer/evidence/image-color-key/observation.md`

No schema/renderer/document/provider/default fixture/root/config/lock/dependency changes. Ignored affected build/dist and isolated server/browser/private raw output are worker-owned. Root sole commit/handoff/serial Integration, no worker commit or product push/release.

## Existing consumer mode and EXACT fixture

Reuse sprite-blend with explicit `?key=1`. The no-query red1×1 default, normal/add/invalid/mask/Save/Open/edit/PNG controls and their live behavior remain. Key mode changes only its inline source asset and adds a Key control/mode-specific explanatory text; no second host or external fixture edit.

Context `BlendConsumer`, current authored Scene29, logical100×80/DPR2/back200×160. Back layer0 at10,10/80×60, fill[.25,.25,.25,1]. Main Sprite layer1 at20,20/30×30/anchor0/opacity1/nearest/full3×2. Original Follower layer2 at55,20/30×30 with the same source Atlas/full3×2/identity tint/normal blend. Transform scales1/rotation0; stage IDs/order Back/Sprite/Follower stay exact. GL clear outside Back is transparent; CSS white is not the framebuffer oracle.

Row-major Source Atlas3×2, exactly24 bytes:

```
[40,160,80,255], [35,165,75,128], [34,160,80,255],
[46,160,80,64],  [40,160,86,1],   [7,8,9,0]
```

Required key[40,160,80], tolerance5. Derived Keyed3×2 RGB bytes identical, row-major output alpha `[0,0,255,64,1,0]`. First exact key and the ±5 corner clear; -6/+6 red and +6 blue miss. The already hidden7/8/9 stays exact. Nonmatched64/1 remain exact. Original Follower retains all24 original bytes and display/data; Main Sprite alone switches to `Keyed` full crop. Preserve its30×30 geometry/20,20 position; reset only main styling to tint identity/RGBmatrix null/alphaMask null/opacity1/normal blend for literal key acceptance. Existing normal/add controls continue to work with current pixels; no blend renderer change.

## Host admission, snapshots and cold Open

Call the required public helper BEFORE cloned-tree edits, canvas/candidate construction, registration, counters, status or swap. Preparation refusal retains complete accepted scene/tree/resources/pixels/hits/canonical document/identities, with getter0 and no candidate/GL allocation/draw before diagnostic observations. Compare accepted stable fields separately from GL diagnostic counters; do not mask document differences.

On success construct a copied tree, resolve all three kinds, set derived full crop, register Atlas+Keyed in a fresh renderer, submit/render candidate, and acquire separate renderer-owned CPU snapshots BEFORE swap. Failed candidate is disposed and prior scene remains. Only successful adoption increments key preparation counter. The returned prepared pixels stay caller-owned; mutations after the ONE actual Key button result must not change renderer/host snapshots or later Save. Expose a narrow observation of that exact first physical-handler result if needed; never call helper a second time merely to test mutation.

Visible generation1 default →2 Key adoption →3 fresh Open; edit/PNG do not increment host generation. Serialize accepted Scene29 and exactly referenced Atlas24+Keyed24. Cold Open stages saved assets on fresh renderer/tree; retain loaded Atlas (do not overwrite it with hardcoded default), add a missing default Atlas only where the existing default control contract needs it. Current Back/Sprite/Follower ID/kind/context/crop admission stays explicit. No key helper on Open, no inferred saved key/tolerance/profile or scheduler state. The file stores pixels, not the key rule. A public restored position edit moves Main Sprite to8,0; Follower stays55,20.

Preserve entry disposed guard before Open canvas/stage and post-await guard that closes the staged renderer before binding/swap if disposed. No general competing-Open feature is added. Keep terminal CPU snapshots readable after Dispose; late physical pointer must be inert, controls disabled, repeated Dispose idempotent. No product/source/driver changes after accepted flow.

## Lifecycle scope frozen before browser

Expected ALL4 actual GLs: initial, Key candidate, fresh Open and public PNG export; textures1/2/2/2 respectively because Follower keeps Atlas referenced. EACH shader4/program2/buffer3/VAO2/FBO0; all created/deleted match/native is*live0/getError0/noLoss before page closure. No actual context may be omitted, including failed setup/candidate contexts.

Native DOM callback EXPECTATION in the successful key-mode flow: three exact canvas pointerdown bindings (one per visible generation), eight renderer webglcontext callbacks (two per GL), four host diagnostic webglcontextlost callbacks (one per GL), and ten control callbacks (nine buttons including Key plus one JSON input). Total25 exact target/type/callback/capture identities. This classification is traced to existing sprite-blend.mjs15 (diagnostic callback),79–81 (pointer binding),108–110 (eight old buttons and JSON input), plus the new Key button; renderer.ts568–569 adds and890–891 removes its two callbacks per renderer. Public exportCanvasDocumentPNG in document.ts163–190 stages another renderer on the instrumented factory canvas and disposes it in finally, so its fourth GL and diagnostic listener are included. Existing anonymous diagnostic/control callbacks must be retained for their idempotent removal; all actual native identities inactive before closure. Keep all contexts audit-visible.25 is the planned successful population, not permission to omit an unexpected context/listener: retain every created target/identity and explain any count difference. Private tree-route subscriptions are a separate scope, not counted as native DOM identities; clear obsolete/terminal subscriptions or guard terminal routes without claiming a DOM count for them. Actual physical late-pointer safety is measured through the canvas binding.

ONE public PNG decode uses one real ImageBitmap and one private2D scratch; close bitmap once/reset scratch0×0 in finally. Native Save/PNG Blob URLs each revoke once and their timers settle or are explicitly disposed before closing the page. No context-loss/performance/GC campaign. Root reviews source/probe/driver and freezes actual source/driver/hash inventory before any navigation.

## Independent gates and ONE actual flow

ONE Node22 affected build, current common check and scoped strict actual source host+explicit source/emitted-root required synchronous typings. ONE successful paired numerical probe. Independent oracle uses per-channel lower/upper interval membership, not provider maximum-distance math. Whole-byte cases include fixed24 literal, all8 ±5 corners and ±6 misses in each channel/direction, all256 source alpha values, tolerance0/255, black/white keys, thin/nonsquare/random input, no-match copy/source mutation/output isolation. Full asset/key/tolerance getter/refusal priority and four metadata guards; no indexed pixel-key scan/unrelated getter reads; typed-allocation0 on refusals; measured4096×64 source/output exact1MiB each/2MiB. Preserve first failures; do not rerun successful probes or completed flows.

Actual mode flow on ONE page:

1. Observe original Main/Follower source24. ONE physical Key button calls helper once. Assert derived literal24/source unchanged/originalFollower24; exact Scene29/three IDs/full crop; all128000 framebuffer bytes against independent pixel-centre nearest/premultiplied gray Back/transparent-clear oracle with tolerance2, and real pointer Sprite/Back/Follower routes for keyed holes/remaining pixels. Capture actual physical-handler prepared result and mutate its returned pixels; renderer/CPU document stay original literal. Valid malformed/key getter/oversized options refuse BEFORE any candidate/registration/draw; diagnostic reads are counted honestly, not called zero.
2. ONE Save must fully RETURN; verify actual genuine file bytes/SHA/mtime/events/canonical48 referenced bytes before root approval. Only then use a SEPARATE physical JSON chooser and ONE upload. Fresh generation3 restores EVERY Scene29 field, Atlas24+Keyed24/IDs/context/fullcrop/canonical/file/frame/identities, helperOpen0. No duplicate upload, helper replay or inferred key rule.
3. Restored public edit to8,0; ONE public PNG download, verify actual native bytes/header/SHA/mtime/events before decode. Public decoder/new bitmap/private2D readback must match ALL128000 premultiplied framebuffer bytes within2, using the independent full-frame oracle including areas outside gray Back. Return the readable screenshot; root views BEFORE terminal cleanup.
4. Owned API Dispose, disabled controls, one late real canvas pointer and repeated Dispose; ALL4GL/25 native callback identities/source-route safety/bitmap/private2D/URL cleanup before page/browser/server closure. CPU Atlas/Keyed24+24 and canonical serialization remain exact after Dispose. Retain all raw logs/native artifacts/first failures and source/driver after hashes. No original normal/add/mask full producer replay, Source29 migration, packed/install/release/broaderRoot1254/674 acceptance is claimed.


# Three independent Canvas2D natives and separate refusal correction (2026-10-11)

Root and three transient workers implemented disjoint source/build/browser lanes concurrently. Existing ready #1425 was selected first. Functional Wiki541580a preceded direct1428/1429, authorfreeze536157df and claims6103664977/5178/5371 preceded code. Separate actual1425button cause defect was preserved, contractWiki d92f41ec preceded direct1435; exactfreeze00493797/claim6103952685 preceded correction code. Planner received only new1428/1429/1435 numbers/titles. Root reviewed source/probe/drivers before navigation, inspected every readable screenshot before terminal Dispose, verified every genuine downloaded artifact before separate physicalupload, made sole local native commits. No new permanentchat/model/cadence or productpush/PR/npm/install/pack/fullproducer/performanceGC/contextloss campaign.

| Issue | Native | ONLYparent | Clean checkout / branch | Owned/unowned/sourceSHA | Author |
|---|---|---|---|---|---|
|1425 original subtree|946c03fe4bd7f49c325a6ecf7f75b8d32daa524a|ebae6a1409467638b3c2aeaac7049991c368180e|/Users/user/.barocss-ai/v3/wt/canvas2d-subtree-duplicate-native / codex/canvas2d-1425|16/922/326|6103937042|
|1428 native gradientSVG|ddf60f777803a66240b3c8166671b76fb54a1ecb|ebae6a1409467638b3c2aeaac7049991c368180e|/Users/user/.barocss-ai/v3/wt/canvas2d-svg-gradient-native / codex/canvas2d-1428|16/919/322|6103901562|
|1429 Blob/Open ownership|8b1bc2a03bf7f7250d03342715fb2df32fa09ca7|ebae6a1409467638b3c2aeaac7049991c368180e|/Users/user/.barocss-ai/v3/wt/canvas2d-blob-open-generation-native / codex/canvas2d-1429|14/921/323|6103945351|
|1435 separate refusal correction|f3cfe41a7eea06cb8962b38ec51dd2b420a4dc4d|946c03fe4bd7f49c325a6ecf7f75b8d32daa524a|/Users/user/.barocss-ai/v3/wt/canvas2d-subtree-refusal-cases-native / codex/canvas2d-1435|8/937/325|6104095091|

Each is one commit/one parent/namedbranchclean. Root independently verifies allownedbase-native-working blobs/allunownedbaseline working+HEAD/frozen sources+approveddrivers; proofs `/tmp/c2d{1425,1428,1429,1435}-native-proof.json`. Root initial source baselines925each, correction938, commonGitconfig3a063086 unchanged; completeCanvas+examples/rootfiles sparse pernewworktree only. Ignoreddist frozenbyowners; no all-emitted hash certificate. One-line evidence-prose correction beforefirst1429handoff amended unhanded2870b883 to final8b1bc2a0 because adoptionbelongsIntegration; source/driver/runtime unchanged.

## Original #1425 preserved contract-INCOMPLETE

`duplicateSceneSubtree` validates sourcefirst/Scene29only, complete copied7kind subtree/reference identities, exactplain maps/callergetter0, independentmapaliaseswhenbothinventories valid, samelayer/sameparent/immediateaftersource/parentlocaloffset, prospective coordinate/node and finalwholeScene limits. CPUonly/no pixelsDOMGPU/font/file/history cloning. Existinghost copies real nativeImage/HI and stages freshrendererbeforeSwap; EditCopy realOK/pinkcurve/magentaimage keepssourceHI/blue/green/BackMarker/Parentmetadataexact with intentionaloverlap/layer witness.

Node22 affected316.6KiB FIRSTPASS/finalcommon+scopedstrictactualhost/source/emittedtypes; ONEsuccessfulpaired347. Initial hosttype4+mechanicalstaged.release2/probefixture nullproto comparator retained. Freshaccessor+extraasset map is347 evidence; missingstandalone wasnot347 and is separateactualsupplement.

ONEMacChrome155 originalacceptedflow withphysicalDuplicate1/EditCopy1/fourphysicalbutton errors/Save1 fullyRETURN thenseparatephysicalchooser/upload1/fresh17nodes-all4assets-allScene/canonical/full1664000SHA844f5198dee34fff34e60d1dc67ad3f94652d01df401fd07bc5618e19b5d1857/nohelperfontOpen/rootreadableHI-OKimage beforeterminal. Genuine10226fileSHA1415a31d150fcaa0ebf5e0f759e522c35ba5ba1ed9d18903fcf29d33ec6ddc22 mtime1791678938570084695. Independentliteralparentinverse/Bernstein controlstrip/nativeatlas actualpixel-center paint-hit; nativeglyph fixtureonly/noanalyticshapingcertificate. Originalphase2 equality FAILED ONLYassetregistryorder; diagnosis allID-sorted dimensions/pixels/otherkeys equal. Rootauthorized ONEremaining-only SAMEPAGE continuationfullasset-ID comparison/fullframe/curve/glyph/remainingpointers/screenshot, noacceptedactionreplay/source-driveredit. Error/parser/raw/continuationSHA preserved.

Original CheckRefusals missing/accessor inputs useexistingCopy nodeIDs andstopatearliernodecollision. Runtimecode/retention/getter0/nodebudget don'tprove thosecauses. Originaloverallcontract remainsINCOMPLETE and neverrelabeledPASS. RootseparateTWO actualfreshID publichelper CPUcalls prove exactmissing/accessormessages/getter0/observableUint8constructor0/allstate/identity/frame/resources/drawretained; nativeTextEncoderinternal allocations/diagnosticGLreads outsidezero claims. Supplementdoesnotrepairbutton. Separate1435 supplieschangedfunctionproof.

ALL4GL textures2/4/4/4 EACHshader4/program2/buffer3/VAO2/FBO0createddeletedmatch/native0/error0/noLoss. Exact19EventTarget identities+4publicsubscriptions removedbeforeclose/3scratch0x0/bitmap1closed/URL1revoked/latepointer/repeatdisabled. Five acceptedclicks+one late. PNG0. Window/rejection/nativeerrors0; favicon404console1/fourReadPixelswarningsretained. Browser/serverclosed. Source326+approveddriver0a19962a87ed2cadbb9e749ff0a8b3b96921f0571ae49068a2a03501d95c195f unchanged. Rootrawchecker firstwrongfinalwrapperKeyError retained thenreadonlyschemafixed. Independentpeer offline source/raw/files/screens addsno productruntime.

## #1428 bounded radial/linear native SVG

New `exportSceneGradientSVG` uses localconcentricradial cx/cy=fx/fy/fr0/r/userSpaceOnUse/pad/sRGB/opaque8bitstops, oldsolid+linear and perpaint inheritedalpha, completehiddenunsupportedscan, collision-safeC2DGradient definitions32/stops64/289attempts/ASCII1MiB appendguard. Legacy solid10190prefixa47e606d exact/oldlinearoutputs-refusals/namespace preserved. Noimporter/schema/providerexpansion.

Node22 affected313.7KiB FIRSTPASS/types/ONEsuccessfulpaired197, eachnewprofile6/legacy3/ownership2/unsupported11/malformed13. Fourfixtureerrors/initial13scopeannotationsretained. Actualsource1270036UTF8 byteguardSCENE_LIMIT message verified; largest8192commands/32defs64stops/310604ASCII. Outputoverflow source-reviewed notmanufacturedpubliccase.

ONE11stageMacChrome155 initial/publicr40→30/threeunsupporteddrafts full281600retained/ONESVGSave1498SHA3d82368701938a32b6fab6ebe92c497f5b2afcecaac547a8b81d96292cb348e6 mtime1791679399045333496 fullyRETURN→rootnativeXMLfileproof→separatephysicalupload1/nativeHTMLImage.decode1/completeXML8uniqueIDs/perleafalpha/nolinks/EIGHTindependentactualpixel-centre affinemath interiors tol2 source0-native1. Reeditpubliccx45/r45 retainsnativefiletext+all281600 nativepixels exact. RootcomparisonimagebeforeDispose. ALL1GL/native0error0/noLoss/exact3canvas+7control=10callbacks/private2D0x0/bothimagesclear/URLs2revoked/bitmap0/latepointer/repeatdisabled BEFOREclose. JSONSaveOpenPNG0/runtime0/externalrequests0/fourReadPixelswarningsretained. Ownbrowser/serverclosed. Source322+driverdfdc910d0f2537515710c8faa25a120263f15adbbf18f5338e6049c6ccb410bc fixed. Rootfirstgenericnativechecker afterguardparentKeyError retained; actualtopology/blobs/sourcepassed beforelookup, readonlyschemaadaptation noeffect.

## #1429 stale Blob decode ownership

Privateepoch+capturedrenderer guardsnewestload/Openintent inclfailednewOpen/tokenBEFOREFile.text/staleerrors/oneclosestagedownership/postadopttransfer/terminalDispose5controls/cachedobserve/repeatlateentries0. Publicdecoder/API/Scene6/Openadmission preserved; Save/sampleonlyterminalguards/liveoldtryBlobpolicy unchanged.

312.1KiB FIRSTPASS/finalcommon+scopedtypes/ONEactualTypeScriptAST source/emitted124assertions/18caseseachFIRSTPASS. OriginalparentGLOBALwrongrenderer128000registration is controlledVM baseline, notoldbrowserreplay. InitialNodeListtype failure repairedforEach; rootpostadopt/staleclose sourceedges repairedbeforeacceptance.

ONE5stageactualChromium148/SwiftShader (not155). ONEphysical genuine1392PNG1380SHAff77f4ee/mtime1791658260532358616 realbitmap200160mintedthenCONTROLLEDpromisehold/phaseFULLRETURN→SEPARATEphysical genuine1249Scene6JSON733SHAd21911e0/mtime1791628850287825223/nativeFile.text1/freshallScene6+16/canonical/full307200/pixelhits→releaseoldrealdecoder128000SHA83cd2f844e2779d4520dfe07d4e5213ccde075669aa7be204e466c55804fc244 ignoredonce BEFOREGPU/status. Onlyfresh16registered; twoindependentliteralnearest/premulWHOLE307200oracles max0tol2/fullframeexactSHAb2c1f31d2fa4bc43cda1ec2992d77a8db5db5bf0e6aa763ab3817f51c9542c26. Controlhold notphysicalnetworklatency/cancel. Rootactualimage/statusbeforeDispose; displayedearlierdiagnostic0/0 isunchangedOpenevent snapshot, live1/1 separate. ALL2GL tex0/1/exact9callbackidentities/native0error0/noLoss/one2D0x0/onebitmapclosed/lateentries0/repeatdisabled BEFOREclosure. SavePNGdownloadURLs0; app/rejection/nativeerrors0/favicon404console1/fourwarningsretained. Browserclosed; ownserverSIGTERMcompletion exit1/processsocketabsent correctlyrecordedexpectedstop, not143. Source323/driver48845333523db8b32f74b65c9a5cc0c686daed535050b6991aa62087121aaf0a unchanged; peer offlineaddsno productruntime.

## #1435 separate correction

Onlytwoactualexistinghostfunctions changed: maps optionalRefusalprefix/defaultCopyexact, checkRefusals freshmissing/accessorIDs+exactmessage. Eightownedpaths, no core/index/README/Open/provider change. 316.6KiB build/common/originalscopedactualhost+source/emittedtypes FIRSTPASS; ONEpaired82 uses SAMEactualAST hostagainstsource-bundled/emittedPUBLIChelper, nottwohostbuilds. Source10derivedfromsavedoriginal17/4assets; original17baseline threecollisions retained; correctedsource10+17 fourcauses/messages/getter0. UnusedCPUdrawsstub0 explicitlyNOTnative proof. Missingignorednode_modules link repairedbeforebuild/noinstall/APIcalls.

Initialapproveddriverb659a72dfeb416a27dd4b2adb1152d47cda7280f98ed889a7573bcfbd21284f0 firstFAILED CLI_VM Node dynamicimportcallback BEFOREhostnavigation/renderer/button. Itsrequestobserver+initScript werequeued. Actualaboutblank/requests0/canvas0/productLife0/privatefixture0 confirmed and firstblankbrowserclosed; no doubledinstrumentation. Node22 actualASTconfigpreparation outsideCLI/helperAPIcalls0 andevidence-onlyconfigurationinjection replaced unsupportedNodeimports. Correctedapproveddriverfe0a8406830bac4c617d90d448391362f2e4b83d31999c230c559f608bf9068b/actualhostSHA8cbb39abb2c5e389b7fe4a193ca825f69b653fdafdaf572bd30230bc52eae5df/extraction60a237caa6f3af5b89f89e13c3ed77d8720fca96e7e863b95bc2af937b246d1d/privateHTML/server/Nodeprep/config/CLI+probe hashes frozenbeforefreshsolehostnavigation. No successfulprobe or originalflowreplay/productsourcechange fromrepair.

ONE3-stageactualMacChrome155 CLEARLYCONTROLLED privateAST-extractedhost fixture, genuine10226document/SceneVERSION29 with17NODES/all4assets/publicrenderer-tree setup (notbootstrap/font/decode/physicalOpen). ONEphysicalcorrectedCheckRefusals reachesfourliteralcauses collision/missingasset/accessor/nodebudget, getter0, completeacceptedScene/assets/canonical/identities/full1664000SHA844 exact/resource/drawunchanged. Diagnosticreadsdisclosed. RootactualreadablescreenshotbeforeDispose; shorthandScene17 onprivatecaption meansnodecount17, notschema17. ALL1GL4textures/exact3callbackscreateddeleted/native0error0/noLoss/font2DbitmapURLsfilesdownloads0/repeatdisabled BEFOREclose. Initialblank0 +actual1GL allincluded. Actualsame-runtime retention proveschangedfunction; notoriginalwholepageintegration/analyticglyphrender proof. Original1425receiptINCOMPLETE retained. Source325+all7dynamicprivatefile hashes unchanged; rootrawreview/sourcepeerstaticreview addsno productruntime. Browser/serverclosed afterAPIproof; ownserverPID43126 exit143. Consoleerrors0/fourReadPixelswarningsretained. NoDuplicateEditSaveOpenPNG.

## Sole serial adoption and preserved limits

Sole handoff [6104115509](https://github.com/barocss/barocss/issues/674#issuecomment-6104115509). Integration1428/1429 independently, original1425 FIRST then1435 SECOND onceeach. Fullcurrentparent index/README plusexactnativeadditivesuffixes forindependent1425/1428/1429; otherownedpaths exact. Correction1435 preservesallcurrenthostcontent exceptexacttwofunctionincrement. Actualoneparenttopology/base-final/currentadoptedancestry/retainedcleanproof decidesscopedclosure; patchnativeancestrynotassumed. FourIssuesOPEN exactadoptionpending;1425 requiresoriginal+correction, originalreceiptsneverrelabelPASS. CurrentRoot1254/674UNRUN.

Prior1406/1407/1410/1392/1393/1394 nativepending unchanged; original1407INCOMPLETE/separate1410PASS; old1283/1284/1285/ff6ce96pending, original1296aggregateFAILED/corrected1296/separate1304PASS, deferred1032 and allclosedhistories/cleanuprefs preserved. Sixownarchivedmanagedworktrees not recreated; original1370/1355savedbytes losslesslyarchived despitegenericCLIpathreuse. Sharedprimaryplaywright-dir/IntegrationRender+kiosk dirt untouched. Existingreadyownedfirst; no completednative redo/currentintegratedUI gate/unchangedwaitingcards. No productpush/PR/npm/install/packed/fullproducer/performanceGC/contextloss/newpermanentchat/model/cadence. AutomationACTIVE10min/target/FULLhistory preserved, notifyonlymeaningfulcompletion/failure/useraction.


## Current native delivery checkpoint — 2026-10-11

[#1428 native radial SVG receipt](https://github.com/barocss/barocss/issues/1428#issuecomment-6103901562): `ddf60f777803a66240b3c8166671b76fb54a1ecb`, affected build/probe and one real native SVG export/display/re-edit flow passed. [#1429 native stale Blob receipt](https://github.com/barocss/barocss/issues/1429#issuecomment-6103945351): `8b1bc2a03bf7f7250d03342715fb2df32fa09ca7`, suppression before GPU/state writes and actual cleanup passed. Both await exact Integration adoption.

Original #1425 `946c03fe` retains INCOMPLETE refusal coverage. [Separate #1435 correction](https://github.com/barocss/barocss/issues/1435#issuecomment-6104095091) is native-complete at `f3cfe41a7eea06cb8962b38ec51dd2b420a4dc4d`, with four actual distinct causes and accepted full-state/frame/resource retention. Its extracted-function physical diagnostic flow is not a replay of original Duplicate/Open. Adopt original then correction once; never relabel the original receipt PASS. Current #1254/#674 acceptance remains unrun. Owners choose their next useful design-tool increment from existing Issues.

---

# Retained #1435 exact author freeze BEFORE claim/code (2026-10-11)

Functional Wiki d92f41ecf0f61679d000c88cb10c47785d439f17 preceded [Issue1435](https://github.com/barocss/barocss/issues/1435). Original #1425 sole native946c03fe4bd7f49c325a6ecf7f75b8d32daa524a, author6103937042, immutable contract-INCOMPLETE/runtime retained asset-order fixture failure, is preserved as exact ONLY parent. No original accepted flow is replayed.

## Exact checkout and ownership

Parent `946c03fe4bd7f49c325a6ecf7f75b8d32daa524a`. NEW clean plain isolated checkout `/Users/user/.barocss-ai/v3/wt/canvas2d-subtree-refusal-cases-native`, branchcodex/canvas2d-1435. Complete Canvas+examples/rootfiles sparse checkout; othermodules skipped through per-worktree Git metadata only. All938 baselineworkingblobs/325source hashes verified BEFOREcode, commonGitconfig3a063086a1bb05dec4a79002664d015604a80d6ce7e4628ac7873fb6cf500246 unchanged. Direct existingprimaryignorednode_modules/Node22, noinstall.

/root/parallel_ready_audit owns EXACTeight paths below and isolatedsource/build/dist/probe/privateHTTP31435/browserc2d1435. Rootowns Wiki/GH/source-driverreview/rootactualscreenshotBEFOREDispose/solecommit/handoff. Worker is not alone and must not revert other owners. Existing1428/1429native/source/evidence remain unchanged. All938 baselineHEAD+working unowned paths protected; original1425sourcehost is the soleexistingownedpath. No code yet at this freeze.

- packages/barocss-canvas2d/consumer/subtree-duplicate.mjs
- packages/barocss-canvas2d/consumer/evidence/subtree-refusal-cases/probe.mjs
- packages/barocss-canvas2d/consumer/evidence/subtree-refusal-cases/focused.json
- packages/barocss-canvas2d/consumer/evidence/subtree-refusal-cases/build-observations.json
- packages/barocss-canvas2d/consumer/evidence/subtree-refusal-cases/browser-flow.js
- packages/barocss-canvas2d/consumer/evidence/subtree-refusal-cases/browser-observations.json
- packages/barocss-canvas2d/consumer/evidence/subtree-refusal-cases/screenshot.png
- packages/barocss-canvas2d/consumer/evidence/subtree-refusal-cases/observation.md

## Pre-code execution clarification

The existing host.mjs has no emitted-host artifact. The paired evidence means the SAME actual TypeScript-AST extracted corrected host maps/checkRefusals functions and dependencies, called against independently source-bundled vs emitted PUBLIC HELPER. It does not claim two separate host builds. Include active/disposed, Canvas2DError, counts/refusals, observation/current/find/copy/assets/sample/world as required. Record extraction SHA from actualsource and baseline.

The sole actual browser harness must navigate a separate clearly named private HTML served from/tmp on same-origin ownHTTP31435. Do NOT navigate originalsubtree-duplicate.html: its bootstrap would allocate extraGL/font/decode. Map only ownWT compiledmodules/actualextractedsource/genuineoriginal1425saved-document. PubliccontrolledScene17+4asset renderer/tree setup is explicitly a fixture, not physicalOpen/oldproducerreplay. ONE physicalharnessCheckRefusals must call actualcorrectedsourcefunction. All4 causes distinctexactcode-message/getter0/acceptedstatefull1664000/frame/resources/draw unchanged. Diagnosticobservationreads honest. Rootviewsreadablescreenshot beforeterminal; expectONEGL shader4program2buffer3VAO2textures4FBO0 andexact2nativecontext+1button identities, ALLactualincluded/createddeletedmatch/native0error0/noLoss. Terminalbuttondisabled/removal/repeat; zero newfont/native2D/bitmap/URLs/pointer/capture/ticker expected. Request inventory sameoriginonly. Buildexistingcommon+scopedactualsource/emittedtypes, ONEsuccessfulpairedprobe; oldbaselinemaskingcontrolledCPU witness included. Preserve everyfirstfailure; no successfulrerun/acceptedreplay/source-drivereditsafteraccept.

Default Duplicate Copy maps unchanged. Missing/accessor use separate Refusal namespace whose absence is proved for existing source10 and genuineaccepted17. Record exact messages. EightpathsONLY, noREADME/index/core/schema/renderer/provider/document/Openadmission/config/manifest/root/lock changes. Functionalcontract fulltext d92f41ec applies with this explicit attributionclarification.

Original1425 FIRST/correction1435 SECOND onceeach; originalreceiptneverrelabeledPASS. Combinedclosure only afterexactbothadoptions. Broader1254/674UNRUN. No productpush/PR/npm/install/packed/fullproducer/performanceGC/contextloss/newpermanentchat/model/cadencechange. Freezepublication and claim MUST precede anyproductwrite.


---
work_id: canvas2d-subtree-refusal-correction
artifact_type: contract
status: ready_for_author_freeze
owner_role: ExecuteCanvas2D
source_request: canvas2d-heartbeat-1425-actual-defect
last_updated: 2026-10-11
---

# Separate correction: distinct subtree refusal diagnostics after duplication

This contract precedes a new Issue, ownership claim and code. Original #1425 remains immutable contract-INCOMPLETE. Its helper and accepted Duplicate/Edit/Save/physicalOpen flow are not rewritten or replayed. The actual physical Check Refusals used already-present Copy IDs, so its missing-asset and accessor-map inputs stopped at node collision. Same-page supplemental public-helper calls with fresh IDs separately proved both intended errors/getter0/state and full1664000 frame retention; they do not repair the original button. The original freshOpen assertion also failed only because asset registry order changed; a single authorized remaining-only continuation compared complete asset records by ID and retained the original fixture failure.

## Source change

Modify only existing consumer/subtree-duplicate.mjs logic and new narrowly owned evidence. Preserve public helper, schema, renderer, file/admission and accepted editing logic. Keep maps() default Copy IDs for Duplicate unchanged. Add a bounded optional prefix or an equivalent private fresh refusal-map builder. Missing-asset and accessor-map cases must use IDs absent from the actual source and accepted-copy node/asset namespaces, with correct selected inventory except the one deliberate defect. The collision case remains deliberately invalid; the valid256-node ->257 case remains SCENE_LIMIT. Because the accepted original host admits only its fixed10/17-node scenes, a fixed distinct Refusal prefix is sufficient if all existing source and Copy IDs are explicitly checked in focused evidence. Do not add a new public option or widen Open.

Each diagnostic row records name, code, exact message, and accepted-state retention. Preserve code/error identity and zero accessor invocation. No extra helper calls beyond the four planned refusal cases, no font/raster/candidate allocation, no accepted Scene/asset mutation. Observational GL reads from observation() remain honest; no zero-read claim.

## Exact proposed ownership

All under packages/barocss-canvas2d/:
- consumer/subtree-duplicate.mjs
- consumer/evidence/subtree-refusal-cases/probe.mjs
- consumer/evidence/subtree-refusal-cases/focused.json
- consumer/evidence/subtree-refusal-cases/build-observations.json
- consumer/evidence/subtree-refusal-cases/browser-flow.js
- consumer/evidence/subtree-refusal-cases/browser-observations.json
- consumer/evidence/subtree-refusal-cases/screenshot.png
- consumer/evidence/subtree-refusal-cases/observation.md

Eight paths. Original16 source/evidence remain unchanged except this new increment's one existing host file. No README/index/core/provider/types/config/root/lock/package manifest change. Reuse original strict common/scoped host+source/emitted type gate. Parent MUST be the sole clean #1425 native commit after its retained incomplete receipt is committed; freeze exact parent/eight paths/named isolated checkout and claim before code. Worker owns all eight; root owns publication/source-driver/screenshot review/sole commit/handoff. Worker is not alone and must not revert other owners' work.

## Focused proof

One affected Node22 build; final common and original scoped strict actual host/source+emitted public types. One successful paired source/emitted probe AST-extracts actual maps/checkRefusals with their narrow dependencies, invokes real public helper and compares literal branch messages. Use genuine saved #1425 Scene17 from original10226-byte downloaded document, plus the bootstrap source10 obtained from the saved authored Scene by removing the known Copy subtree. Keep malformed document assumptions out of the product. Four distinct cases per fixture; fresh namespaces, exact selected7-node/2-reference inventory, collision/missing/accessor/budget messages, getter0, accepted allfields/assets/canonical unchanged. Include original frozen function comparison to explicitly reproduce its two masked collision messages on Scene17. This controlled CPU harness is not original UI replay. No successful repeated probe.

## One bounded actual browser proof

Use a private controlled extracted-host harness, clearly named on screen. Parse the genuine original saved document and install its complete17-node Scene/all4 exact asset buffers with public createDisplayTreeFromScene/createCanvas2D/setImageAsset/updateScene/render. This is controlled fixture setup, not physical Open, original host bootstrap, duplicate, edit, save or glyph generation. Use the actual TypeScript-AST extracted corrected maps/checkRefusals and required narrow observation/current/find/copy dependencies; bind one visible Check Refusals button to the actual function. No copied hand-maintained implementation. Record source extraction SHA and exact source/emitted identities.

Before navigation root reviews source/probe/driver hashes. Before one physical button click, establish Scene17/all4assets/canonical/full1664000 framebuffer and identities. ONE click executes four distinct public helper refusals. Expected missing message 'assetIds has unknown or missing fields', accessor 'assetIds.SourceImage must be a data field', getter0, collision and node-budget exact messages captured from real helper. All17 fields/all4 buffers/canonical/full1664000 frame byte-exact; no new renderer/context/resource/candidate or draw. Diagnostic reads excluded from no-write claim. No claim of independent glyph shaping or broad rendering acceptance: the frame is a same-runtime retention oracle for this correction.

Root inspects a readable actual screenshot showing four distinct names/codes/messages and retention BEFORE Dispose. Exact expected ONE GL with shader4/program2/buffer3/VAO2/textures4/FBO0, two native renderer context callbacks plus one harness button callback; all actual contexts included and resources created=deleted/native0/error0/noLoss before close. Terminal disables button, removes exact callback identities, repeat Dispose inert. No native image decode, bitmap, scratch, Blob URL, fetch font, pointer/capture/observer/ticker expected. Read genuine document via same-origin private fixture fetch only; record requests and no external requests. No Save/Open/PNG/download/accepted Duplicate/Edit, no replay of original workflows. Preserve every first failure and controlled-harness attribution. This bounded actual extraction test proves the changed refusal function; it is not a new whole-page integration claim.

## Delivery

Original #1425 native FIRST, correction SECOND, each once. Integration preserves original accepted artifact and original incomplete/fixture failures. Corrected branch diagnostics are attributed only to separate correction native. Original receipt is never relabeled PASS. Combined scoped delivery may close only after both exact adoptions; broader #1254/#674 acceptance remains UNRUN. No product push, PR/npm release, install/packed/fullproducer/performance/GC/contextloss/new permanent chat/model/cadence change.


# Three Canvas2D author freezes BEFORE claims/code (2026-10-11)

Functional contracts541580a4aea12fb44244820455ed82f14d1da49c preceded directnew1428/1429; existingready1425 hadPlannercontract9071491/publishedd97d480 beforeitsIssue and is selectedFIRST. Allthree are independent on exact adoptedparentebae6a1409467638b3c2aeaac7049991c368180e, not dependents on unadopted natives. No productcode/build/browser has started. RootplusTHREE fulltransient workers, disjointisolatedsource/build/dist/browserports.

NEW plain isolated sparse worktrees contain COMPLETECanvas2D package/examples/rootfiles. Othermodule skips are per-worktree metadata only. Existingextensions.worktreeConfigtrue; commonGitconfigSHA3a063086a1bb05dec4a79002664d015604a80d6ce7e4628ac7873fb6cf500246 unchanged. Eachall925baselineworkingblobs/320source-host-configSHA/exactHEAD-namedbranch-clean verifiedBEFOREcode. ExistingprimaryNode22 runtime will linkdirectly onlyAFTERclaims; noinstall. Alloldnative/archivedproof/pinnedinputs/protectedRender+kiosk unchanged.

## #1425 Authored subtree duplication

ONLYparent `ebae6a1409467638b3c2aeaac7049991c368180e`; branch`codex/canvas2d-1425`; checkout`/Users/user/.barocss-ai/v3/wt/canvas2d-subtree-duplicate-native`; FULLworker/root/parallel_ready_audit/port31425/browserc2d1425. Exact16ownedpaths:

- `packages/barocss-canvas2d/src/scene-subtree-duplicate.ts`
- `packages/barocss-canvas2d/src/index.ts`
- `packages/barocss-canvas2d/README.md`
- `packages/barocss-canvas2d/consumer/README.md`
- `packages/barocss-canvas2d/consumer/subtree-duplicate.html`
- `packages/barocss-canvas2d/consumer/subtree-duplicate.mjs`
- `packages/barocss-canvas2d/consumer/subtree-duplicate-types.ts`
- `packages/barocss-canvas2d/consumer/tsconfig.subtree-duplicate.json`
- `packages/barocss-canvas2d/consumer/evidence/subtree-duplicate/probe.mjs`
- `packages/barocss-canvas2d/consumer/evidence/subtree-duplicate/focused.json`
- `packages/barocss-canvas2d/consumer/evidence/subtree-duplicate/build-observations.json`
- `packages/barocss-canvas2d/consumer/evidence/subtree-duplicate/browser-flow.js`
- `packages/barocss-canvas2d/consumer/evidence/subtree-duplicate/browser-observations.json`
- `packages/barocss-canvas2d/consumer/evidence/subtree-duplicate/saved-document.json`
- `packages/barocss-canvas2d/consumer/evidence/subtree-duplicate/screenshot.png`
- `packages/barocss-canvas2d/consumer/evidence/subtree-duplicate/observation.md`

Root owns index+README2 for1425/1428 andREADME2 for1429, Wiki/GH/claim/source-driver-review/screenshot-beforeDispose/fileproof/solecommit/handoff. Worker owns remaining13/13/12plusitsisolatedignoredbuild/runtime. RootGO/hash BEFORE ANYnavigation; sources/approveddriversfixed afterfirstacceptedoperation. Entirepublishedfunctionalcontract applies, including resource populations and everyfirstfailure retention. No hiddenrerun/replay/duplicateSaveOpenPNG/excludedcontexts. Integration alone adopts exactnatives once preservingFULLcurrentREADME/index+exactadditivesuffixes. CurrentRoot1254/674UNRUN; noproductpush/PR/npm/install/pack/performanceGC/contextloss/permanentchat/model/cadence.

## #1428 Native gradient SVG

ONLYparent `ebae6a1409467638b3c2aeaac7049991c368180e`; branch`codex/canvas2d-1428`; checkout`/Users/user/.barocss-ai/v3/wt/canvas2d-svg-gradient-native`; FULLworker/root/image_rotate_execute/port31428/browserc2d1428. Exact16ownedpaths:

- `packages/barocss-canvas2d/src/svg-export.ts`
- `packages/barocss-canvas2d/src/index.ts`
- `packages/barocss-canvas2d/README.md`
- `packages/barocss-canvas2d/consumer/README.md`
- `packages/barocss-canvas2d/consumer/current-v29-svg.html`
- `packages/barocss-canvas2d/consumer/current-v29-svg.mjs`
- `packages/barocss-canvas2d/consumer/svg-gradient-types.ts`
- `packages/barocss-canvas2d/consumer/tsconfig.svg-gradient.json`
- `packages/barocss-canvas2d/consumer/evidence/svg-gradient/probe.mjs`
- `packages/barocss-canvas2d/consumer/evidence/svg-gradient/focused.json`
- `packages/barocss-canvas2d/consumer/evidence/svg-gradient/build-observations.json`
- `packages/barocss-canvas2d/consumer/evidence/svg-gradient/browser-flow.js`
- `packages/barocss-canvas2d/consumer/evidence/svg-gradient/browser-observations.json`
- `packages/barocss-canvas2d/consumer/evidence/svg-gradient/saved.svg`
- `packages/barocss-canvas2d/consumer/evidence/svg-gradient/screenshot.png`
- `packages/barocss-canvas2d/consumer/evidence/svg-gradient/observation.md`

Root owns index+README2 for1425/1428 andREADME2 for1429, Wiki/GH/claim/source-driver-review/screenshot-beforeDispose/fileproof/solecommit/handoff. Worker owns remaining13/13/12plusitsisolatedignoredbuild/runtime. RootGO/hash BEFORE ANYnavigation; sources/approveddriversfixed afterfirstacceptedoperation. Entirepublishedfunctionalcontract applies, including resource populations and everyfirstfailure retention. No hiddenrerun/replay/duplicateSaveOpenPNG/excludedcontexts. Integration alone adopts exactnatives once preservingFULLcurrentREADME/index+exactadditivesuffixes. CurrentRoot1254/674UNRUN; noproductpush/PR/npm/install/pack/performanceGC/contextloss/permanentchat/model/cadence.

## #1429 Stale Blob/Open generation

ONLYparent `ebae6a1409467638b3c2aeaac7049991c368180e`; branch`codex/canvas2d-1429`; checkout`/Users/user/.barocss-ai/v3/wt/canvas2d-blob-open-generation-native`; FULLworker/root/image_crop_execute/port31429/browserc2d1429. Exact14ownedpaths:

- `packages/barocss-canvas2d/README.md`
- `packages/barocss-canvas2d/consumer/README.md`
- `packages/barocss-canvas2d/consumer/image-decode.html`
- `packages/barocss-canvas2d/consumer/image-decode.mjs`
- `packages/barocss-canvas2d/consumer/blob-open-generation-types.ts`
- `packages/barocss-canvas2d/consumer/tsconfig.blob-open-generation.json`
- `packages/barocss-canvas2d/consumer/evidence/blob-open-generation/probe.mjs`
- `packages/barocss-canvas2d/consumer/evidence/blob-open-generation/focused.json`
- `packages/barocss-canvas2d/consumer/evidence/blob-open-generation/build-observations.json`
- `packages/barocss-canvas2d/consumer/evidence/blob-open-generation/browser-flow.js`
- `packages/barocss-canvas2d/consumer/evidence/blob-open-generation/browser-observations.json`
- `packages/barocss-canvas2d/consumer/evidence/blob-open-generation/screenshot.png`
- `packages/barocss-canvas2d/consumer/evidence/blob-open-generation/observation.md`
- `packages/barocss-canvas2d/consumer/evidence/blob-open-generation/source-review.json`

Root owns index+README2 for1425/1428 andREADME2 for1429, Wiki/GH/claim/source-driver-review/screenshot-beforeDispose/fileproof/solecommit/handoff. Worker owns remaining13/13/12plusitsisolatedignoredbuild/runtime. RootGO/hash BEFORE ANYnavigation; sources/approveddriversfixed afterfirstacceptedoperation. Entirepublishedfunctionalcontract applies, including resource populations and everyfirstfailure retention. No hiddenrerun/replay/duplicateSaveOpenPNG/excludedcontexts. Integration alone adopts exactnatives once preservingFULLcurrentREADME/index+exactadditivesuffixes. CurrentRoot1254/674UNRUN; noproductpush/PR/npm/install/pack/performanceGC/contextloss/permanentchat/model/cadence.

# Three independent Canvas2D author contracts BEFORE new Issues/code (2026-10-11)

Existing ready #1425 is selected FIRST. Two independently justified gaps are prepared alongside it: portable native radial-gradient SVG and stale Blob/Open host request ownership. These scopes use disjoint isolated source/build/browser lanes. No product code/build/runtime follows from this contract alone. Root publishes before the two new Issues, freezes exact parent/paths/claims before code, and commits native author results; Integration alone adopts. Completed natives and prior failures remain immutable.

## C2D124 — Native gradient SVG export

---
work_id: canvas2d-gradient-svg
artifact_type: contract
status: ready_for_build
owner_role: ExecuteCanvas2D
source_request: heartbeat
last_updated: 2026-10-11
---

# Native SVG display of copied Scene29 gradient artwork

This is a functional contract before Issue/author freeze/code. It does not assert implementation or executed acceptance. Root publishes this contract, creates the Issue, freezes exact parent/ownership and claims the work before code. Exact chosen parent: `ebae6a1409467638b3c2aeaac7049991c368180e`. Other native1406/1407/1410/1393 and shared dirty Render/kiosk work remain unchanged.

## User result and actual source gap

Export an editable radial-filled badge, heat spot or diagram marker as a scalable standard SVG file. The caller can open the file in a native browser SVG image without converting it to pixels or requiring our Scene JSON reader.

The current public renderer already draws concentric two-stop radial paint in local coordinates. `src/schema.ts:358–365` validates its center/radius/stops and radius0.001..1e6. `src/renderer.ts:67–77` computes `t=clamp(distance(local,center)/radius,0,1)`, encoded RGB interpolation and effective alpha. Positive nonuniform transforms act on this local circle. The adopted native SVG writer `svg-export.ts:244` explicitly refuses radial. Existing linear1386 and solid985 are complete and are not reopened.

Existing APIs can author this source. PNG preserves a raster but loses vector geometry. JSON preserves our Scene but is not portable SVG. A manual SVG DOM adapter would repeat full hierarchy/leaf-alpha/visibility/ID/paint/limit mapping. A narrow shared exporter profile is therefore a file capability, not a path microhelper. Stage A's completed radial paint and Stage F's usable public consumers/file limits support the result. No pack/install1032 or broad1254 campaign follows.

All-state audit: title SVG+radial0, title SVG+gradient0, exact exportSceneGradientSVG0. Broad radial-export results contain completed1386/976 and674/1254, not this profile. This is a bounded duplicate audit. Old SVG importer still supports its narrower solid subset; native gradient display is not a claim that our importer can reconstruct gradient files.

## New public profile

Add `exportSceneGradientSVG(input: unknown, logicalSize: Size): SVGExportResult` to the existing exporter and root export. Reuse the existing result union. Only copied, validated Scene29 is supported; other valid versions return complete unsupported diagnostics. Preserve input immutability and existing ordinary-data/getter0 validation/error precedence.

Support group/path only, original IDs/context and sibling-index layer order. Transforms use the existing positive-scale/representable rotation policy; pivot absent/zero, hitMode auto, no group hitArea/mask. Keep current butt/bevel/empty zero-offset dash/miterLimit4 stroke restriction and eight-bit paint grid. No rectangle/frame/image/glyph, clip/mask, signed scale/pivot expansion, stroke expansion, new Scene/schema or importer change.

Solid and linear paint retain the current native semantics. The new admission is concentric radial with both stop alphas exactly1 and RGB on the existing8-bit grid (current1e-12 predicate, bytes rounded once). Use local center/radius exactly from the copied source. No off-center focus, elliptical radial parameter, arbitrary stop list, alpha-stop interpolation, linearRGB conversion or font/image embedding. Normative mapping: [W3C SVG2 radial gradients](https://www.w3.org/TR/SVG2/pservers.html#RadialGradients). The specification defines the circle/focal-circle attributes and user-space coordinate behavior. It supports this proposed mapping; actual browser parity remains UNRUN until the scoped flow executes.

Emit `<radialGradient>` with explicit `cx`, `cy`, `fx=cx`, `fy=cy`, `fr=0`, `r=radius`, `gradientUnits="userSpaceOnUse"`, `spreadMethod="pad"` and `color-interpolation="sRGB"`; stops0/1 have stop-opacity1. Linear definitions keep local endpoints and the same units/pad/sRGB policy. Element transforms act on local gradient geometry. Concentric SVG math matches the renderer's local normalized distance, while native SVG arithmetic and renderer Float32/coverage are not a universal device/edge pixel-parity promise.

Flatten inherited visibility/alpha into EACH leaf fill-opacity and stroke-opacity. Do not use SVG group opacity, which would change overlapping-paint semantics. Gradient fill alpha is effective node alpha because both stops are opaque; solid/stroke alpha also multiplies the paint alpha.

## Complete admission, IDs and budgets

Inspect the entire copied Scene, including hidden and unsupported descendants, before emitting output or assigning definition IDs. Return complete unsupported diagnostics without partial SVG; keep malformed/schema/work-limit errors distinct. Validate Scene and logicalSize with the existing precedence before subset emission. No DOM, fetch, browser, GPU or external URLs in the helper.

The new combined linear/radial definition namespace is `C2DGradientN`, monotonic and skipping ALL source/context IDs. Maximum32 gradient definitions/64 stops/289 candidate attempts follows the existing32-path/256-node bounds. All fill references are local `url(#id)`; no source ID is reassigned or reused by a definition. Existing sourceIdMap covers original context/nodes, not fictitious definition provenance.

Keep public validation bounds256 nodes/depth16/256 commands per Path/8192 commands maximum/source1MiB. Enforce outputASCII≤1MiB before retaining fragments; the same ASCII byte count is UTF8. If valid input cannot reach that output refusal, record the source-reviewed branch and largest legal witness rather than manufacture a public overflow claim.

## Preserve old APIs and minimum private structure

Refactor only the native gradient writer below the legacy solid body into one private admission/definition/emission core parameterized by profile. `exportSceneLinearSVG` calls its original linear-only profile, retains original `C2DLinearGradientN` IDs, exact serialization/ordering/features and radial refusal strings. `exportSceneGradientSVG` permits radial and uses the new combined namespace. Reuse safe number/paint/path/transform/append logic; do not copy another300-line exporter or broaden an old public contract.

The first10,190 bytes of parent svg-export.ts — original solid export and helpers — stay byte exact. Parent prefix SHA-256: `a47e606d244d68b92291a85197b9dff66149d0400fbc48015d1044878443e82d`. Old solid outputs/refusals and old linear outputs/refusals are regression witnesses, not old browser campaigns. Source/index/README are not publication/registry evidence.

## Existing host and exact fixture

Reuse `consumer/current-v29-svg.html/mjs?gradient=1`. Query dispatch is gradient first, else linear, else default. Keep default and `?linear=1` behavior and their original evidence. Shared private lifecycle/track/decode helpers may be reused with explicit mode options; the new mode does not import/use/register JSON actions or create a restored retained session. Hide the old opened-JSON canvas and JSON controls. Show only the original canvas and native SVG image, with accurate gradient-specific heading/caption/image alt text BEFORE browser acceptance. No inherited “solid only”, “radial refused” or “Open reconstructs a tree” claim in this route. Disposal remains available; late operations cannot adopt native image state after disposal.

Fixed logical320×220, DPR1/backing320×220, identity view. Four Paths and one Group:

1. `Background`, root layer0, identity, rectanglePath0,0..320,220, solid `[32/255,40/255,56/255,1]`, nonzero.
2. `GradientGroup`, root layer1, translation20,20, scale1.25,.75, rotation.2 radians, alpha.5, visibletrue.
3. `RadialPath`, group layer0, local translation20,20, scale1/rotation0, alpha.8; outer rectanglePath0,0..80,80 and an evenodd hole8,8..24,24. Radial center40,40/radius40, red `[1,0,0,1]`→blue `[0,0,1,1]`; white stroke `[1,1,1,.5]`, width8, butt/bevel/empty zero-offset dash/miterLimit4.
4. `LinearPath`, group layer1, local translation140,20, rectanglePath0,0..80,40, alpha1; linear from0,0 to80,0, opaque green→blue, no stroke.
5. `C2DGradient1`, root layer2, translation245,155, rectanglePath25×25, opaque green solid, nonzero. This reserves the first new definition candidate; accepted definitions must be C2DGradient2 and3.

One original public radial edit BEFORE Save changes radius40→30 and leaves every unrelated paint/transform/ID unchanged. After native file Open, a second source-only public edit changes center40,40→45,40 and radius30→45. The native uploaded file/text/pixels remain unchanged; only the original source rendering changes. No fresh GL session is needed for either edit.

## Frozen manual pixel oracle

Choose actual backing pixel centers `(ix+.5,iy+.5)`; do not assume requested local sample points land exactly on a pixel. Subtract Group translation20,20; rotate by-.2; divide axes by1.25 and.75; subtract the relevant Path translation20,20 or140,20. This literal affine inverse is independent of renderer/public conversion helpers.

Radial `t=clamp(hypot(localX-cx,localY-cy)/radius,0,1)`, RGB `255*(1-t),0,255*t`, fill alpha `.5*.8=.4`. Stroke alpha `.5*.8*.5=.2`; outside-fill white stroke over background is rounded `[77,83,96,255]`. Linear `t=clamp(localX/80,0,1)`, RGB `0,255*(1-t),255*t`, alpha.5. Source-over each applicable paint in Scene order over Background32,40,56, with final byte rounding and fixed tolerance2. Do not assert raster edges/joins or universal native coverage parity.

Predetermined roles, away from boundaries:

- Radial center local40,40.
- Radial half-radius local55,40 after first edit radius30.
- Radial pad local75,75 (distance beyond radius).
- Hole local16,16: Background and semantic source fall-through.
- Radial stroke-only local40,-2: inside width8 strip, outside fill, far from corners.
- Linear middle local40,20.
- Reserved solid path local12,12 and unrelated Background12,12.

Convert these local roles with the literal forward Group affine formula only to select sample pixels; compute expected values with the inverse at actual centers. Recompute radial roles after the second source edit from the actual frozen new center/radius; native-file expected values remain the saved first-edit profile. Compare premultiplied GL and native scratch samples consistently; Background makes the final fixture opaque. Check fill and stroke opacity in XML as exact independent attributes as well as the stroke pixel.

## ONE actual file and lifetime flow

Before runtime: ONE affected Node22 build, strict actual old/new host plus source/emitted types and ONE successful paired independent public probe. Root independently reviews source/probe/approved driver and freezes hashes before browser navigation. No product/approved-driver edits after accepted source; keep all first failures and every created population.

ONE new-mode actual page: initial mixed source/independent interior math/real source pointer hits → public radius edit30 → typed unsupported radial stop-alpha/off-grid/pivot copied drafts retain accepted tree/renderer/frame/canonical and corrective draft → ONE genuine gradient-scene.svg Save fully RETURN → root verifies fresh native UTF8 bytes/SHA/mtime/XML → separate physical file chooser/ONE upload/File.text1 → HTMLImage.decode1/native SVG display/all source IDs/definition kinds/attributes/local geometry/complete XML and independent interiors → source-only public reedit45,40/r45 proves uploaded file unchanged → real source pointers/readable comparison screenshot fully RETURN/root inspect → terminal Dispose/late pointer/disabled/idempotence and all native API cleanup BEFORE page closure.

No JSON Save/Open or PNG operation; all counters remain0. Old solid importer is not a success gate for this file. XML inspection rejects parser errors, non-SVG namespace, script/style/image/foreignObject, external href/event attributes and nonlocal url references in uploaded native content. Restrict native input to the emitted SVG/group/path/defs/linearGradient/radialGradient/stop structure and declared attributes; this is a bounded own-file consumer, not a general SVG sanitizer. Use an operation generation for File.text/decode/readback/adoption; stage the native image offscreen and keep the previous visible image/text/pixels/URL until success. Recheck current token/disposal at each await boundary, revoke a stale or failed candidate URL, clear its image src, and reset scratch in finally. No async chooser handler may survive phase1; physical upload is a separate CLI action after fully returned Save. Source Scene remains the editable authority; native file display is not fresh retained-tree reconstruction. No second physical SVG upload or save to repair an assertion. Capture first failures and bounded same-page corrections transparently.

Expected full population: ONE original GL context, shader4/program2/buffer3/VAO2/texture0/FBO0/renderbuffer0; native create=delete/isLive0/error0 and notlost before closure. ONE exact host canvas pointerdown callback identity, add1/remove1/active0. Track the renderer's webglcontextlost and webglcontextrestored identities separately: ALL THREE canvas identities added once/removed once/active0 before closure. Track actual owned controls separately: save/edit/refuse/dispose/open-button clicks, SVG input change and pagehide (seven identities), with no JSON registration. Diagnostic verifier error/rejection hooks are labeled separately and are not silently counted as product controls. ONE private Canvas2D scratch for native image readback; finally and Dispose release width/height0. HTMLImage.decode1, ImageBitmap0. Two object URLs: Save URL immediately revoked, upload URL retained for display then revoked at Dispose; no active src after terminal cleanup. NativeImage dimensions/removal and URL state are measured, not invented. No excluded legacy/bootstrap/rejected/restored context. Preserve original proofs and scoped source hashes; close own browser/server after API evidence.

## Focused probe and source/type gates

One paired source-bundle/emitted public probe, with independent XML parsing/traversal rather than emitter-string mirroring. Literal mixed radial/linear attributes, global-ID collision corpus, transformed local geometry, inherited fill/stroke alpha and hidden visibility; exact sourceIdMap and no external URLs. Validate opaque stop alpha1/eight-bit grid, radial radius/center getter/malformed refusal, complete unsupported descendant diagnostics, invalid Size and other-version behavior, input/output immutability, no DOM/fetch invocation, full limits and budget-before-subset precedence. Radius/math schema refusals use the real validator, not a new radial parser policy.

Independent largest legal scene witness verifies actual source≤1MiB, up to8192 commands/32 definitions/64 stops and bounded output. No fabricated unreachable overflow. Keep old linear accepted XML byte exact against the chosen baseline and old radial/other refusal diagnostics exact; old solid10190-byte prefix and literal outputs exact. The old public provider witnesses are narrow regressions, not a full legacy producer/unit/browser replay.

Types explicitly import required synchronous source/emitted `exportSceneGradientSVG`, Size and SVGExportResult; invalid/missing required args and union narrowing are meaningful checks. Actual current-v29-svg.mjs strict JS remains checked without broad transitive fixture annotation campaigns. No package install/config/root/lock/manifest or build of other packages.

## Exact16 owned paths

All prefixed `packages/barocss-canvas2d/`:

- src/svg-export.ts
- src/index.ts — root owns the additive new export
- README.md — root owns additive suffix
- consumer/README.md — root owns additive suffix
- consumer/current-v29-svg.html
- consumer/current-v29-svg.mjs
- consumer/svg-gradient-types.ts
- consumer/tsconfig.svg-gradient.json
- consumer/evidence/svg-gradient/probe.mjs
- consumer/evidence/svg-gradient/focused.json
- consumer/evidence/svg-gradient/build-observations.json
- consumer/evidence/svg-gradient/browser-flow.js
- consumer/evidence/svg-gradient/browser-observations.json
- consumer/evidence/svg-gradient/saved.svg
- consumer/evidence/svg-gradient/screenshot.png
- consumer/evidence/svg-gradient/observation.md

Worker owns13 remaining paths and only its isolated build/dist/browser/port/private outputs after root author freeze. Root owns the three additive export/doc paths, Wiki/Issue/claim/commit/handoff. This private contract does not authorize code before those steps. Exact branch/worktree/port follow in author freeze. No new agents/shared writes/reverting other work.

## Honest exclusions

No radial shader replay, pathsplit1406/convex1393/diagram1407/1410 redo, linear1386/solid985 original-flow redo, clipped/Rect SVG expansion, SVG gradient importer, fonts/bitmap embedding, arbitrary stops/transparent gradient stops, shaping, device/performance/GC/context-loss campaigns, broad producer/pack/installed acceptance, product push/PR/npm/release. Native completion, exact local adoption and later broad Root1254/674 acceptance remain separate. Current chosen parent and final scope must be reverified in the author freeze.


## C2D125 — Pending Blob generation correction

---
work_id: canvas2d-blob-generation
artifact_type: contract
status: ready_for_build
owner_role: ExecuteCanvas2D
source_request: currentcanvas2dheartbeat
last_updated: 2026-10-11
---

# Pending Blob decode must not overwrite a newer Open

## Status and fixed parent

This is a private contract for root review. No Issue, implementation, build, or browser acceptance is claimed. Root must publish the contract and author freeze and post the claim before code starts.

Exact intended parent: `ebae6a1409467638b3c2aeaac7049991c368180e`. Integration and other author worktrees are read-only. A new isolated checkout, branch, server port, and browser session will be assigned before implementation. Root owns the Wiki, Issue, two README suffixes, sole commit, and handoff. The worker owns the remaining twelve paths and ignored build/runtime outputs in its isolated checkout.

## User failure and source evidence

The existing local-file consumer already accepts PNG, JPEG, and WebP. A new image importer is unnecessary. Its `image-decode.mjs:47–50` awaits `decodeImageBlob`, then registers the result on the GLOBAL current renderer. Its `openText:91–100` can replace that renderer while decoding is pending. The raster input and JSON input handlers at103–111 start those operations independently. Thus an older file selection can finish after Open and replace the newly opened image. This is a source-supported possible ordering; it has not yet been observed in a browser.

Existing game.mjs237–248 demonstrates a request-generation guard before renderer admission. The decoder itself already releases its scratch and bitmap in image-decode.ts46–52. This correction is host request ownership, not a new CPU image helper, decoder cancellation API, or replacement for the existing public decoder.

All-state searches `image-decode.mjs stale` and `BlobConsumer generation` returned0. Existing #777 introduces the public decoder/local-file host. #1249 changes decoder scratch cleanup and expressly preserves that host. #1285 covers cache fetcher reentry, a different scope. Preserve all their original proof.

## Request semantics

- Keep public host `loadBlob(blob)` and `openText(text)` as ONE-argument async operations. Keep active-operation decoder errors and existing Open mismatch error identity/message. No package export, provider, schema, Scene version, document envelope, or dependency change.
- Use a private monotonically increasing request epoch distinct from the existing visible `generation` counter. `generation` retains its accepted-Open meaning. A request captures its epoch and current renderer identity before any async work.
- Every raster selection and JSON selection is a new intent. A later intent supersedes an earlier one even if the later Open subsequently fails. Rejected newer Open retains the accepted scene/resource/frame but does not revive older pending work.
- A physical JSON input handler captures the request BEFORE calling `File.text()`. After that await it checks the SAME request and passes it to a private Open operation. An old File.text completion must never call the public wrapper and create a new request. The public one-argument wrapper creates a request only for a direct public call.
- After decode settles, require live host, matching epoch, and matching renderer identity before any `setImageAsset`, scene update, render, or success status. A stale decoded success is discarded; it admits no image/renderer and changes no accepted state or status. A stale decode rejection is ignored. The public decoder has already completed its own cleanup in either case.
- Before creating an Open canvas/stage, check the request. After `stageCanvasDocument` resolves, check it again. Dispose a staged renderer once if its request is stale or the host is disposed, before any canvas swap or adoption. Keep the existing COMPLETE `withImage` Scene6 equality admission and mismatch error. Stage-owned failures retain the existing stage cleanup/error policy.
- Active errors propagate to the current caller. Physical handlers report them only if their captured request is still current. Older errors cannot replace a newer status. Stale completion returns normally as ignored; it does not invent a decoder error code.
- The live raster success continues to update the existing renderer as before. This contract adds no general image transformation or renderer-transaction refactor. Native acceptance below exercises only the stale case and one fresh Open.

## Bounded public host disposal

Add an owned `Dispose` button and public host `dispose()` in the two existing host files. It is idempotent, invalidates pending request tokens, disables controls, removes the EXACT five owned DOM control callbacks, and calls the current renderer's public dispose. The five callbacks are sample-click, raster-change, Save-click, JSON-change, and Dispose-click; record target, type, callback identity, and capture flag.

Retain a copied accepted observation before disposal so `observe()` remains readable without calling a disposed renderer. Late `loadBlob`/`openText` entry returns without decode, File.text, stage, canvas creation, registration, status change, or accepted-state change. Pending decode or staged Open still follows the stale rules above. A stale async completion may update only its explicitly labelled ignored-work diagnostic. Repeated Dispose does not change the observation.

Existing Save and sample controls retain their live behavior. Add ONLY disposed-entry and after-await suppression to prevent a late owned control completion from creating a download or replacing terminal status. Do not add general Save/sample request supersession, new download behavior, or a new producer acceptance flow. `makePng` remains the historical diagnostic generator; its independent generation behavior is not a scene request and is not repaired/replayed here.

`tryBlob` remains the historical live refusal diagnostic: it does not begin/supersede scene requests, and its live codes/retention predicate remain unchanged. Only terminal entry/after-await handling may return `{code:'DISPOSED',retained:true}` without reading a disposed renderer or showing a late status. This is a host diagnostic outcome, not a change to `decodeImageBlob` errors. Do not add generic live diagnostic supersession or replay the decoder provider suite.

## Existing limits and default compatibility

Keep nonempty PNG/JPEG/WebP Blob decoding, encoded8MiB, decoded dimensions1..4096 and32MiB RGBA8, copied browser-decoded top-to-bottom straight RGBA8, and `INVALID_ASSET`/`ASSET_LIMIT`/`UNSUPPORTED_FEATURE`. Native File inputs use the existing public admission. No new pixel math, metadata/getter policy, scratch budget, or package ABI is needed.

Keep `BlobConsumer` Scene6, logical160×120/DPR2/backing320×240, yellow Back20,20/80×80, RGBA2 Sprite20,20/80×80/nearest/anchor0, and whole-source Open admission. Keep existing sample, raster selection, Save, and JSON Open controls and messages while live. Add only the owned Dispose control. No Scene29 upgrade, public editable-handle/pointer feature, or atlas/catalog persistence claim.

## EXACT fourteen owned paths

Root owns the first two additive suffixes; preserve all existing contents.

1. `packages/barocss-canvas2d/README.md`
2. `packages/barocss-canvas2d/consumer/README.md`
3. `packages/barocss-canvas2d/consumer/image-decode.html`
4. `packages/barocss-canvas2d/consumer/image-decode.mjs`
5. `packages/barocss-canvas2d/consumer/blob-open-generation-types.ts`
6. `packages/barocss-canvas2d/consumer/tsconfig.blob-open-generation.json`
7. `packages/barocss-canvas2d/consumer/evidence/blob-open-generation/probe.mjs`
8. `packages/barocss-canvas2d/consumer/evidence/blob-open-generation/focused.json`
9. `packages/barocss-canvas2d/consumer/evidence/blob-open-generation/build-observations.json`
10. `packages/barocss-canvas2d/consumer/evidence/blob-open-generation/browser-flow.js`
11. `packages/barocss-canvas2d/consumer/evidence/blob-open-generation/browser-observations.json`
12. `packages/barocss-canvas2d/consumer/evidence/blob-open-generation/screenshot.png`
13. `packages/barocss-canvas2d/consumer/evidence/blob-open-generation/observation.md`
14. `packages/barocss-canvas2d/consumer/evidence/blob-open-generation/source-review.json`

No src/index/provider/renderer/schema/document, fixtures, prior evidence, package/root/config/dependency edits. No fifteenth product input file. Private CLI/raw/build inputs may be retained in private output paths with exact manifest/hash references.

## Genuine retained inputs, no new input manufacture

Use the ORIGINAL #1392 downloaded PNG, not a new generated test image. Retained native file `/tmp/.playwright-cli/sprite-sampling.png` is1380bytes SHA256`ff77f4ee22c1d235205d154d1056e83b8e0408352656df65af767f89d6fc52a8`, originalmtimeNS1791658260532358616, native downloading/downloaded1/1 in `/tmp/c2d1392-native-png.json`. Its exact committed copy is `/Users/user/.codex/worktrees/canvas2d-area-downsample/barocss/packages/barocss-canvas2d/consumer/evidence/image-downsample/exported.png`. PNG header200×160 yields128000 decoded RGBA bytes.

Open the ORIGINAL #1249 native document `/tmp/.playwright-cli/decoded-document.json`,733bytes SHA256`d21911e0e15367cee060458b8b14f85248f6b376805864f7d9cc7309cf47553c`, originalmtimeNS1791628850287825223. Its committed copy is `packages/barocss-canvas2d/consumer/evidence/decode-cleanup/saved-document.json`; it stores Scene6 and one RGBA2 asset2×2/16bytes. Root verifies exact actual native paths, SHA, mtime, and committed-byte equality again before physical use. Neither input is newly saved/downloaded/manufactured. The pending PNG's128000-byte asset necessarily differs from the saved16-byte asset; using the matching original2×2PNG would not prove this regression.

## Bounded focused and strict gates

One Node22 affected library build; current common check and a new strict actual-source-host config with explicit source/public emitted-root declarations. Existing ignored runtime links directly to the primary dependency runtime; no install. Record commands, exits, bundle size, source hashes, and first failures. Do not rerun successful gates without a concrete repair.

ONE paired source/emitted focused run uses the actual host operation text, not mirrored replacement logic. First execute the exact old-parent extracted loadBlob under a controlled deferred decode and swapped GLOBAL renderer and retain the observed wrong registration witness. This is a controlled Node baseline witness, not an old browser-flow replay.

For the new operations cover current success, superseded decode success/error, latest failed Open still cancelling an older decode, File.text intent capture before await/no fresh begin from old text, stale-before-stage zero allocation, stale staged renderer disposal, active mismatch/error identity, disposed entry and disposal during awaited decode/stage. Retain accepted scene/bytes/status/caller identity. Test terminal controls/diagnostic suppression narrowly; do not rerun the provider suite. Label controlled facilities and source/emitted public bindings. No native timing/lifetime claim from VM mocks.

## ONE actual corrected flow

Root reviews source, focused result, types, and driver and freezes all source/driver hashes BEFORE any browser navigation or accepted operation.

1. Navigate ONE existing image-decode page. Before its module executes, instrument ALL actual WebGL2 contexts/native is* resources, exact owned-control and renderer-context listener identities, decoder scratch canvases, native bitmap mint/close, File.text/native file changes, and error/status/registration calls. Bootstrap remains background-only: one GL, textures0.
2. Physically choose the ORIGINAL #1392 PNG once. Call the real native createImageBitmap, let it mint the real200×160 bitmap, then hold the wrapper promise before the host decoder receives it. This hold is CONTROLLED scheduling, not a claim about physical file latency. Record bitmap minted/held, exact file metadata, and pending work. No helper is replaced with a synthetic asset.
3. After that phase fully RETURNS with no script pending, use a SEPARATE physical JSON chooser and ONE upload of the original733-byte document. Require native JSON File.text1, an actual fresh canvas/renderer, accepted whole Scene6/Back+Sprite/asset16/canonical file, all307200 observed framebuffer bytes and an independent whole-frame nearest-pixel-centre/premultiplied oracle with byte tolerance2, plus four-texel semantic hits and Open success status. The stored row-major asset is `[255,0,0,255,0,0,0,0,0,0,255,255,0,255,0,255]`; outside the20..100 rectangle GL clear is transparent, and transparent source falls through to yellow Back. Use actual backing centres, not CSS screenshot values. Do not Save or Export PNG.
4. Release EXACTLY the held real bitmap. The real decoder draws once, returns its copied128000-byte asset, resets its own created2D canvas width/height0, and closes the real bitmap once. The host discards that stale asset BEFORE registration/update/render/status. Assert one ignored completion, stale asset admissions0/newGL0, unchanged fresh renderer/canvas identities, all accepted Scene/16bytes/canonical/frame/hits, and no old Decoded success/error status. Keep all contexts visible. No accepted decode or Open replay.
5. Return screenshot readiness; root views the actual restored original image/status BEFORE terminal cleanup.
6. Call the owned public Dispose through its real control. Prove ALL2GL per-context created/deleted match, native isShader/isProgram/isBuffer/isVertexArray/isTexture/isFramebuffer live0, getError0/noLoss, textures0/1 respectively, exact five owned control callbacks and four renderer context callbacks removed with their original targets/identities/capture flags, and decoder scratch0×0/bitmapclosed. There are no host pointer bindings; do not invent a pointer-cleanup claim. Disabled controls, terminal late public loadBlob/Open entry allocation0/status unchanged, idempotent Dispose and readable retained accepted observation are narrow checks. No additional accepted file operation or provider replay.
7. Only after API cleanup proof close this browser/server and verify source/driver/prior-proof hashes. Retain all first failures, controlled-hold attribution, original input provenance, raw logs, and actual lifetime population. Source and driver stay immutable after the first accepted flow; no hidden replay/duplicate upload/excluded context.

This native correction, exact Integration adoption, and broader current-root acceptance are separate. No product push, PR, release, pack/performance/GC/context-loss campaign, new permanent chat, or cadence/model change.


## Existing ready #1425 — Exact owner subtree contract

---
work_id: canvas2d-subtree-1425
artifact_type: contract
status: ready_for_build
owner_role: ExecuteCanvas2D
source_request: currentcanvas2dheartbeat+1425
last_updated: 2026-10-11
---

# #1425 Authored subtree duplication — pre-code owner proposal

Status: private proposal only. No product write/build/runtime. Ready Issue #1425 follows Planner Wiki Canvas2D-Authored-Subtree-Duplication (9071491/d97d480). Parent proposed by root: ebae6a1409467638b3c2aeaac7049991c368180e; Canvas delta from adopted572ca35 is0. Root publishes final contract/freeze/claim before code.

## Public API and admission

`duplicateSceneSubtree(input: unknown, sourceId: string, options: SceneSubtreeDuplicateOptions): SceneSubtreeDuplicateResult`

`SceneSubtreeDuplicateOptions = { nodeIds: Record<string,string>; assetIds: Record<string,string>; offset: {x:number;y:number} }`.
`SceneSubtreeDuplicateResult = {scene:SceneV29; duplicateRootId:string; nodeIdMap:Record<string,string>; assetIdMap:Record<string,string>}`.

1. Run existing internal `validateScene(input)` first. Preserve original INVALID_SCENE/SCENE_LIMIT errors, getters0 and full current descriptor/cycle/alias validation. Do not read sourceId/options first. Valid versions0..28 refuse UNSUPPORTED_FEATURE after their complete validation. Version29 only proceeds; invalid/future version remains existing INVALID_SCENE.
2. Validate sourceId as the existing ASCII ID grammar /^[A-Za-z][A-Za-z0-9_-]{0,63}$/. Missing source node or malformed ID: INVALID_SCENE. Find its parent authored array and complete preorder descendant inventory in the validated private copy.
3. Options must be a plain object (Object.prototype or null), with exactly three own enumerable data fields nodeIds/assetIds/offset; offset exactly x/y. Maps must be plain Object.prototype-or-null records with own enumerable data string fields only; no symbols/accessors/extra or missing keys. Map inventory capped at selected nodes<=256 and referenced leaf assets<=256. Do not add a distinct-record or alias refusal to these options. The same nodeIds/assetIds record is admitted when each exact inventory and separate namespace is independently valid; each returned map is copied independently. Existing Scene object/array alias rules remain unchanged in validateScene. Reads use admitted descriptors, not coercion or caller getters. Proxy trap isolation is not promised.
4. Node map keys must exactly equal selected node IDs. Asset map keys exactly equal distinct imageId/atlasId references in selected preorder (including hidden descendants). Repeated selected references share one mapped asset ID. Empty asset map is valid if inventory empty. Every value is a grammar-valid string. New node IDs must be unique and absent from ALL scene node IDs and contextId. New asset IDs must be unique and absent from ALL scene imageId/atlasId references. These are separate namespaces: node-vs-asset equality is admitted; no fictitious external registry inventory is inferred. All map/options mistakes: INVALID_SCENE. Source validation errors take precedence over map errors; complete map/offset shape and identity admission precede candidate-derived limits.
5. Offset x/y finite, no negativezero, within±1e6; invalid offset: INVALID_SCENE. Apply binary64 `oldRoot.transform.x + offset.x` and similarly y, parent-local logical pixels. Derived nonfinite/out-of-range values: SCENE_LIMIT; derived negativezero normalized+0. Preserve scale/rotation/pivot/layer, exact descendant transforms and all authored fields.
6. Copy the selected subtree independently, remap every node ID and imageId/atlasId, insert immediately after original in SAME parent authored array. ContextId/unit/version, original subtree fields/assets and unrelated Back/Marker nodes remain equal; Parent metadata excluding its changed children array remains equal, and its authored child order is explicitly [SourceRoot,CopySourceRoot,Marker] in the frozen host fixture. All seven current kinds and every currently admitted optional field are copied, including signed scales, pivots, frame clips, group masks/hitArea, visibility/alpha/hitMode, path fill/gradients/stroke/dash, Sprite sampling/crops/slice/tile/tint/blend/matrix/mask, glyph original UTF16 text/layout/ranges. No hand-maintained seven-kind semantic parser; reuse copied validated data and final validator.
7. Revalidate the whole final Scene with current `validateScene` before returning. Existing derived limits are SCENE_LIMIT (node256/depth16/path32/glyphRun32/glyph64 each/commands256 each/geometry16384 vertices/mask8&256points/two inherited masks/UTF8 JSON1MiB); copied geometry remains subject to existing compile/device limits in host. Explicitly precheck prospective total node count and root coordinate addition as derived SCENE_LIMIT. Other final schema errors retain existing code. Do not widen schema or hide final validation failure.
8. Return a wholly independent Scene and maps, deterministic output map insertion order selected preorder / first referenced asset encounter; output maps may be null-prototype records to safely retain valid keys such as constructor/toString. No input/result/map shared mutable nested objects. No pixel bytes, GPU, DOM, file/font work, listener/capture/history/selection cloning; inert CPU import. No migration/clipboard/multiselect/constraint-layout claim.

The helper does not impose a16-asset pixel registry cap on a Scene reference-only operation. Host/document separately enforce16 assets/32MiB RGBA, device textures, document48MiB. Source validation already copies/serializes at most admitted1MiB; no new unbounded asset work. Existing schema's own prelimit-key-enumeration behavior is preserved, not silently described as improved by this new helper.

## Exact sixteen owned paths

All relative to packages/barocss-canvas2d/:

1. src/scene-subtree-duplicate.ts (worker)
2. src/index.ts (ROOT additive export)
3. README.md (ROOT suffix)
4. consumer/README.md (ROOT suffix)
5. consumer/subtree-duplicate.html (worker)
6. consumer/subtree-duplicate.mjs (worker)
7. consumer/subtree-duplicate-types.ts (worker)
8. consumer/tsconfig.subtree-duplicate.json (worker)
9. consumer/evidence/subtree-duplicate/probe.mjs (worker)
10. consumer/evidence/subtree-duplicate/focused.json (worker)
11. consumer/evidence/subtree-duplicate/build-observations.json (worker)
12. consumer/evidence/subtree-duplicate/browser-flow.js (worker)
13. consumer/evidence/subtree-duplicate/browser-observations.json (worker)
14. consumer/evidence/subtree-duplicate/saved-document.json (worker)
15. consumer/evidence/subtree-duplicate/screenshot.png (worker)
16. consumer/evidence/subtree-duplicate/observation.md (worker)

Worker owns13 paths, root3. No fixture asset copies/newPNG, schema/renderer/document/commonconfig changes. Existing read-only2×2PNG provider consumer/evidence/image-decode/rgba2.png is genuine #777 bytes:98bytes/SHA256279d9172f27590cb0ead5b25bf87c61253a8bd417895990bc79cae574153b6cd (checked read-only at proposedparent). Existing native rasterizeBrowserText supplies #996-style glyph asset in bootstrap without replaying its former flow. No borrowed precomputed glyph output: real HI and OK rasters are prepared in THIS sole flow, explicit current18px monospace and rasterDPR1, preserving native whole-label textStart0/textEnd2 and matching prepared layout. Duplicate itself performs0font/helper calls; Edit explicitly prepares OK once, not a semantic rename over HI pixels. ColdOpen prepares0 fonts/rasters.

## Fixed real host fixture

Logical400×260, DPR2 => backing800×520, whole1664000 RGBA bytes. View pan0/zoom1. Background Back root layer-10 rect400×260, fill[26,31,41,255]/255. Root Parent group at(30,28), scale1.05/1.05, rotationPI/36; children SourceRoot and Marker. Parent layer0, visibletrue/alpha1/hitModeauto; no pivot. SourceRoot group at(12,14), scale1/1 rotation0, layer0. Its one child Frame at(0,0), width148/height116, fill[48,55,68,255]/255, cliptrue. Frame children all layer0 in order:

- Rect at(10,10), width30/height20, fill[255,192,64,255]/255.
- Line at0,0 from(10,42) to(98,42), width3, stroke[64,255,64,255]/255.
- Path at0,0, M10,55 Q45,35,90,65 L90,82 L10,82 Z; nonzero fill[0,128,255,255]/255.
- Image at(10,88), width32/height24, nearest/normal/opacity1/anchor0/tint1; imageId SourceImage, exact2×2 decoded RGBA: red opaque, transparent black, blue opaque, green opaque. No crop.
- Glyph at(52,88), native18px monospace HI, rasterDPR1, opacity1/nearest, atlasId SourceAtlas; complete real helper layout/baseline/text preserved. Bootstrap font check once and native raster once.

Marker is Parent sibling at(155,28), width10/height10 green[64,255,64,255]/255, layer10. Source selected inventory exactly7nodes: SourceRoot,Frame,Rect,Line,Path,Image,Glyph (all7kinds). Outside count3: Back,Parent,Marker. Total bootstrap10nodes -> duplicate17nodes; assets2->4. Fresh maps each old node to Copy+oldName (CopySourceRoot,CopyFrame,etc); SourceImage->CopyImageAsset, SourceAtlas->CopyAtlasAsset. Offset(128,0) gives copy root(140,14) BEFORE parent transform, preserves layer0 and immediate sibling order [SourceRoot,CopySourceRoot,Marker]. The duplicate render need not equal a world-x128 shift; independent affine forward uses fixed Parent rotation/scale, then root translation. Exact world displacement is(134.4*cos(PI/36),134.4*sin(PI/36)), not(128,0). SourceFrame spans parentx12..160, CopyFrame140..288:20px authored overlap. At parentlocal(155,90), original shows Frame fill while the later same-layer copy shows CopyPath blue then pink afterEdit. Root/group sibling insertion therefore has a genuine actual overlap/tie-order witness. Marker center(160,33) lies over CopyRect after duplication and stays green/hitMarker because unrelated higherlayer10 is preserved.

ONE physical Edit Copy changes only copied Path Q control from(45,35) to(45,47) and fill to[255,64,128,255]/255; replaces copied image green pixel with magenta[255,0,255,255], preserving other12bytes; prepares native OK through same already-ready18px monospace/rasterDPR1 and copied atlas ID, replacing ONLY copied Glyph complete text/layout/atlas. Original HI/SourceAtlas remains exact. Edited copy image and prepared native pixels are mutated by a controlled caller after candidate registration to prove registered/caller/result isolation; accepted registry copies remain exact. Helper duplicate output/maps are likewise independently mutated in focused probe, not the accepted host input.

Frame interiors avoid clipped/boundary pixels. Independent affine computes pixel/hit samples from parent-local coordinates for original Rect local(25,20), copied Rect local(32,20) outside Marker, Image red/transparent/blue/green-or-magenta source pixel centers, Path midpoint±12 interior/exterior away from all strokes, overlap(155,90), and Marker center(160,33). Actual glyph ink point is selected from real native alpha bytes and mapped independently; readable HI and OK screenshot is visually inspected by root, not inferred from measure. Native glyph wholeframe oracle uses observed native atlas pixels; no analytic font/cross-platform coverage claim. Whole framebuffer beforeSave/freshOpen must be byte-exact in same runtime. Full all4asset buffers/layout/Scene fields/canonical IDs compared, not sample-only Save/Open evidence.

## ONE accepted real flow and cleanup

Install external WebGL and EventTarget identity/2D/bitmap/URL/font/helper/request tracking BEFORE sole navigation. Mac installed Chrome155 preferred; report actual binary version/platform/font. No install/download/font fetching.

1. Bootstrap fetch ONE genuine same-origin PNG, native public decoder once; await18px monospace readiness, native glyph helper HI once. Freshrenderer generation1/assets2; Scene10.
2. Physical Duplicate once calls public helper once and snapshots each original via public getImageAsset. Independent asset copy map plus copied Scene/tree/handles in fresh candidate renderer; set all4assets, update/render fully before accepted swap; old base remains alive/unchanged on refusal, disposal only after accepted swap. Generation2/assets4. Pointer actual copied vs original rectangle/asset and stage routes; observe parent-local offset/layer/insertion order/source/unrelated equality.
3. Physical Edit Copy once creates fresh copied Scene/asset candidate and real OK helper, then renders before swap. Generation3/assets4. Preserve SourceRoot7nodes/2assets exactly, Back/Marker exactly, Parent metadata excluding children exactly, and the explicit three-child order. Preserve only the frozen UNOBSCURED original painted/hit witnesses; the overlap intentionally changes under the later copy; demonstrate copied path/text/image changes and caller-byte mutation isolation.
4. ONE physical Check Refusals invokes exactly FOUR clearly labeled controlled helper inputs: new-node collision INVALID_SCENE; missing asset map INVALID_SCENE; accessor map INVALID_SCENE/getter0; valid256node source+one selectedleaf duplication =>257node SCENE_LIMIT. All errors exact, no RGBA typed pixel copies/candidate allocations, no GL/draw/update/accepted generation change; accepted entire Scene/assets/frame/hit/document retained. These are controlled input injections into actual public helper, not authored accepted changes. Native TextEncoder may allocate internal UTF8 bytes during schema validation; this is not a claim of0alltyped allocations. No fake asset/device overflow claim.
5. Physical Save once serializes v1 document ALL4assets/all17nodes. Fully returned phase, pending hash0, native completed download1, actual file path/mtime/SHA/exact canonical bytes verified by root BEFORE chooser. Copy only actual completed download into saved-document.json, no in-memory fabricated substitute.
6. Separate physical chooser click+ONE CLI upload of that same downloaded file; no run-code filechooser handlers/setFiles/pending async flow. Cold Open parse native hashes and freshrenderer/tree/handles/assets; public duplicate/helper/font counts unchanged during Open; gen4/Open1. All4asset bytes/layout/Scene/IDs/pivots/optional presence/canonical17nodes/offset/source/copy/unrelated/full1664000 frame and pointer routes restored. Preparation metadata not inferred; accepted saved glyph semantics retained.
7. Screenshot phase fully RETURN; ROOT actual screenshot inspection before terminal.
8. Dispose via public API; repeatedDispose and late physical canvaspointer inert/controlsdisabled. Exactly4GL expected with texture create populations2/4/4/4; all shader/program/buffer/VAO/FBO/native handles, loss/errors and unexpected contexts tracked, every context included. Exactlyone host canvas pointerdown callback per accepted generation =>4added4removed/active0 before pageclose; tree public subscriptions all explicitly disposed. Host control/file callbacks also exact tracked and removed: six button click handlers Duplicate/EditCopy/CheckRefusals/Save/Open/Dispose plus filechange1 =>7added7removed/active0; host-owned11identities. Separately measure each renderer's native webglcontextlost/webglcontextrestored callback identities:2 per context, total8added8removed/active0. Record all19 combined actual identities with target/type/callback/capture and removal before pageclose; this is scoped Canvas/host cleanup, not an all-DOM-listener claim. No pointer capture/observer/ticker created by host. Decoder bitmap1 closed; native temporary2D decoder1+rasterHI1+rasterOK1 all0×0; owned Save URL1 revoked. Record real facilities even if counts differ; do not exclude unexpected allocations or claim all-clean based only host counters. Close ownbrowser/server AFTER persisted API cleanup.

No second Duplicate/Edit/Save/Open, no PNG/canvas export, no old campaign replay. All first setup/source/type/probe/runtime failures retained. No product/driver change after first accepted flow; diagnose and preserve first failure before any root-approved evidence-only continuation.

## Build/types/independent focused evidence

Node22.22, directexistingprimary ignorednode_modules symlink, isolatedignored dist/sourcebundle name; noinstall/root writes.
ONE affected `pnpm --filter @barocss/canvas2d build:library`, final reused common strict tsc, scoped `tsc -p packages/barocss-canvas2d/consumer/tsconfig.subtree-duplicate.json --noEmit` actual checked host/source API plus explicit ../dist public import types. Host only compiled root/document import map. Preserve exact exited commands/build logs/first failures in build-observations.
ONE successful paired in-memorysourcebundle/emittedroot probe. Independent descriptor inventory and expected ID rewrite authored literal fixtures; don't use helper output as expected. All7kinds/alloptional contracts (both gradient types/clip/mask/tile/slice separatevalidfixtures/signedscale/pivot/UTF16range), root+nested source selection, repeated reference remap, sameLayer tie-order, negative parent-scale offset mapping, result/input/maps independence, empty assets, nullproto/toString safe records, separate namespaces, hidden refs, malformed scene-first precedence/validoldversionUNSUPPORTED, maps/accessors/getter0/symbol/-0/no coercion; an admitted selected image with node id==imageId and shared nodeIds/assetIds record (same valid old-key/new-value inventory) must return independently copied maps; missing/extra/oldID/newcollision, offset-derived±1e6, legal256node then257refusal, path32/glyph32/mask8/vertices/1MiB derived caps (only construct actual schema-valid public witnesses; disclose unreachable cap rather than fabricated run claim). Inert import and helper calls without DOM/fetch/font/GL. Public helper owns no typedpixels, so allocation observations are CPU object copies, not asset bytes. Source/emitted first-pass statuses separately recorded; no successful numerical rerun or broad suite.

ROOT independently reviews source/probe/types/driver and captures ALL actual source/config/host/document guard hashes BEFORE navigation. Root native commit/handoff; Integration alone exact adoption. CurrentRoot1254/674/install/release remain UNRUN.

## Source anchors / duplicate evidence

schema.ts226/229:1MiB/IDgrammar; object233..255 and array258..276 getter/alias admission; transform317..333 parentlocalcoords; nodes512..579 existing7kind/total256/depth16/ID/visible/alpha/pivot admission; paths609..611 max32; glyph694..703 max32/64/geometry16384; validateScene739..779 exact full copy+version+UTF8cap. renderer.ts594..615 copies registration/16assets/32MiB/device caps and getImageAsset618..622 copiedRGBA. document.ts78..98 referencedassets/nativeSHA/canonical48MiB. Issue1425/Wiki audit names702/703/747/753/705 as existing copy/rebuild infrastructure, not remapped authored duplication. Fresh own audit found no other unimplemented Canvas ready before1425; completed1392/3/4/1406/7/1410 and1283/4/5 remain immutable pending adoption, not prerequisites to replay.


2026-10-11 LATEST #1406 COMPLETE / ORIGINAL #1407 PRESERVED + #1410 CORRECTION COMPLETE / SIX OWN WORKTREES ARCHIVED:

This record supersedes active implementation wording only. Original #1407 remains immutable contract-INCOMPLETE with its actual Open reset/caption failure, static explicit-zero pivot gap, initial reference setup failures and five native-reference backing query gap. Separate #1410 implements and proves the bounded correction. Original accepted label/path flows were not replayed.

## Sole native handoff

| Issue | Native | ONLY parent | Clean author checkout / branch |
| --- | --- | --- | --- |
|1406 path split|81e38c6bc95ecb96f9cf8c1169c1cf4339da26c0|572ca35de6581b634c11919de9a1881bf5a72d28|/Users/user/.barocss-ai/v3/wt/canvas2d-path-split-native / codex/canvas2d-1406|
|1407 original two labels|7e6c7d97bdf9c783f3ed16bfa00faf99dddff8c1|572ca35de6581b634c11919de9a1881bf5a72d28|/Users/user/.barocss-ai/v3/wt/canvas2d-diagram-browser-labels-native / codex/canvas2d-1407|
|1410 separate correction|79f448b97563b8479c5bfae5a7fa3b6deefe893e|7e6c7d97bdf9c783f3ed16bfa00faf99dddff8c1|/Users/user/.barocss-ai/v3/wt/canvas2d-diagram-open-reset-native / codex/canvas2d-1410|

Root independently verified EACH one commit/one parent/named branch clean/all owned base-native-working/all unowned baseline working+HEAD/source and approved driver hashes. Proofs /tmp/c2d{1406,1407,1410}-native-proof.json. Root reviewed sources/drivers and viewed every required readable screenshot BEFORE Dispose. Transient full workers used isolated source/build/browser lanes; root made sole commits. Owned paths16/16/11; protected SHA325/326/326; drivers89c099ee70410a409bb589671b39369dc3bde7215f4259cb242fde3afd740771 / 7c2f931d7285175bcaaf096fe932d1db92ec754750038bc465086a58248774f6 / a7be7589b134857f044fa130884ed5b36e3665c0ab845aaa7c5a0ea0c3e18769. Ignored outputs frozen by owners; no all-emitted hash certificate.

### #1406 path splitting

splitPathSegment validates/copied authored L/Q/C, required0<t<1, binary64deCasteljau, noDOMGPU, M/Z unsupported. Existing opt-in path controls reuse public coordinate conversion/lazy preview/history; default controls unchanged. Node22 affected316.0KiB/strict actual host+source/emittedtypes passed; ONE successful paired1270 checks, separateofflineBigInt55(noAPI) and peer17617(no runtime). First probe harness/type preparation errors retained. ONE16-stage actual Chromium148/SwiftShader FIRSTPASS: fixed dyadic split/full2457600 unchanged, independent Bernstein paint/hit, shared anchor real drag/one history/UndoRedo, Escape/five controlled beforeMove cancellations/NaN retention, genuine SaveFULLRETURN/rootfile proof then SEPARATEphysicalchooser/upload1, fresh ALLScene29/canonical/frame/helperOpen0/historyreset/restored anchor edit. Actual pointer received inverse1e-8 is distinct from requested quantization. Save1865bytes SHA3b14d74875ef4f0680d3559beccf8f9e6238052e52b66e93cfdaa91809be2f51/mtime1791661529342817203; PNG0. ALL8GL shader4program2buffer3VAO2tex0FBO0 EACHcreate-deleteequal/native0/error0/noLoss/exact15callback identities15/15/0/nativecapture8release8/observerdisconnect1/URLrevoked/disabledlateinert/repeatDispose BEFOREpageclose. Browser/serverclosed. Author6101580867.

### Original #1407 diagram labels

Opt-in existing diagram stores two independent copied native Unicode whole-label assets, per-node font readiness/admission/candidate lifetime, rotatedFrame/container drag/connector. Default H/I retained. Node22 affected312.1KiB/types +ONE successful paired174 actual-host probe passed after retained JSDoc/nonnull/center-oracle preparation errors. ONE14-stage actual MacChrome155.0.8059.39/system-ui16/DPR2: native readable reference/Apply설계A2 then capturedA move/B unchanged, three retained refusals, genuine45082 SaveFULLRETURN then physicalupload1, freshALL9Scene29/layout/position/paint/twoRGBA/canonical/full1382400/profileNULL/fonthelperOpen0, restoredB圖面C3/A수정A4, genuinePNG17483/publicdecodewhole1382400max0tol2 +six independent rotated interiors. FileSHA8fea49aed7f8945fb45eb17aeb4b0570b06e63cf7676141dc7c4bb7353765c77/mtime1791662247494930360; PNGSHAf6cc540259490c42033488694f4eae4f35aa8126e6d79cacf5271af3cb6a3e76/mtime1791662627690157730. ALL6GL texture2 each shader4program2buffer3VAO2FBO0create-deleteeq/native0/error0/noLoss/exact30callbacks30/30/0/bitmapclosed/URLsrevoked/disabledlateinert BEFOREclose. Nine tracked2D nativelyqueried0x0; first5 reference scratches source-finally reset but NOTindividual-native-query. Reference init undefinedfacilities then aboutblankSubtleCrypto failures preserved; rootauthorized ONLYunexecutedtail availabilityguard, no redraw/navigation/accepted replay. Actual original reset observation FAILED(selectedB/stale32W draft retained) and wrongH/Icaption; static explicitzero labelpivot gap UNRUN. Original receiptstatusINCOMPLETE/runtimeFlowPASS stays; peer29356offline review adds no runtime. Author6103325038, prior defect6101637286.

### Separate #1410 correction

Contract75bbddc beforeIssue1410; invaliddraft setupclarification5af7a4f and explicitzero additionf1fc43d BEFOREclaim/code. Exact11paths/freeze9fb7f0d7d3f10ce028371ba683f93fa7521d7932/claim6103322510 BEFOREcode. Successful Open resets A selector/both semantic drafts/A input only AFTERadopt; refused/stale Open controls retained. Mode-only paragraphs truthful, default exact prose retained. Comparison expected labels use public setPivot(0,0) only for explicit savedzero; actual/caller presence preserved/nonzero+othernodezero refused. One312.1KiB affectedbuild/reusedcommonstrict actualhost+source/emittedtypes FIRSTPASS; ONEsuccessfulfocused94(source/emitted four pivotadmissions/sixrefusals/six actualextractedOpen controlledcases), initialprivateprobeparse failure before public assertions retained. ONE6-stage actual MacChrome155 correction FIRSTPASS: bootstrap two native labels; TWOphysicalinvalidApplyA-U0001/B-U007F HOST_LABEL beforefont/helper/candidate0, acceptedApply0/selectedB/two stale drafts; ONEphysicalchooser/upload genuineoriginal45082 file; freshall9Scene/assets/canonical/profileNULL/nohelperfont/Open0, resetA/drafts설계A2+圖面B2/inputA2, exactcaptions; ALL1382400 frameSHA c4453c3770da63129ca5b7f0a2291cceeeba9f8d3d9f3bf903ba5e349ab92e35 equals ORIGINALobserved saved frame, not independent analytic glyph oracle. Root actual screenshot inspected beforeterminal. ALL2GL each shader4program2buffer3VAO2texture2FBO0created=deleted/native0/error0/noLoss/exact10callbacks10/10/0/ALL2scratch0x0/noURLsbitmap/nativecapture/latepointer/disabledrepeat BEFOREclosure. SavePNGdragacceptedApply0/no new download/no original flow replay. Final receipt and author 6103444296.

## Serial adoption and preserved limits

Sole handoff https://github.com/barocss/barocss/issues/674#issuecomment-6103445525. Integration1406 independent, original1407FIRST1410SECOND onceeach. FULLcurrentparent index/README plus exactnative additive suffixes; otherownedpaths exact. Actual one-parent topology/base-final/current adopted ancestry/retained clean proof decide closure; patch native ancestry not assumed. 1406/1407/1410 OPEN pending exactadoption; #1407 requires both original and correction, original receipt never relabeled PASS. CurrentRoot1254/674UNRUN. No productpush/PR/npmrelease/install/packed/fullproducer/performanceGC/contextloss/newpermanentchat/model/cadencechange. Pending1392/1393/1394 and1283/1284/1285/evidenceff6ce96, original1296aggregateFAILED/corrected1296/separate1304PASS, deferred1032 and cleanuprefs retained.1386 exactadopted572ca35/CLOSED/owner6101227235 proof thisturn, no runtime replay.

## Authorized unused own-worktree cleanup and proof storage

Actual human cleanup request verified from Integration userMessage01a12824-ca5d-7c51-9837-b52cffd75e08. Root used app archive_worktree sequentially on SIX clean CLOSED exact-adopted OWN managed paths: /Users/user/.codex/worktrees/{canvas2d-svg-linear-1386,canvas2d-path-controls,canvas2d-browser-ellipsis,canvas2d-image-outline,canvas2d-unicode-labels,canvas2d-sampling-retention}/barocss. Freshattachments ALLarchived_worktree/filesystemabsent/nativebranchesexactretained. Originaloldpaths now HISTORICAL, use recoverable app archive and external ignored-proof archive when actuallyneeded; do not repeatedly recreate. Beforearchive independent68957 trackedworking/native and84 adoptedpaths/ancestry/CLOSED/clean/noactiveusage verified; needed ignoreddist/CLI/private/native proof lossless external archives reread equal. /Users/user/.barocss-ai/v3/native-archives/20261011-canvas2d-cleanup/managed-six-summary.json SHAeda62b7c7e17e09706bc648d239b0e73d9de956d836968b068174bf1096e4095; backup36,520KiB; /tmp/c2d-cleanup-managed-six-result.json. Primarydependencies notcopied/commonGitconfigSHA3a063086a1bb05dec4a79002664d015604a80d6ce7e4628ac7873fb6cf500246 unchanged. Protectedactive1410/original1407input/unadopted1406/1392-4 andotherownerpaths untouched. Rootobserveddisk7968→10165MiB, concurrentIntegrationcleanup prevents exclusiveattribution; priorlogicalcheckoutdu2,265,072KiB isnotexclusivefreedspace.

Original1370/1355 genericCLI paths were reused by laterflows; original committed savedbytes remain exact and losslesslyarchived, caveatrecorded/no replay. Before1407commit firstshellheredocENOSPC failed BEFOREGit/index/productwrites; premature followingnativechecker correctlyfailedparentbecauseuncommitted. Bothpreserved. Root couldnotidentifyownChrome cache anddeletedNONE. Four OWNprivateparsed duplicateJSON files compressed losslessly and verified original bytes+SHA, mapping /tmp/c2d-proof-archive-20261011.json, external prior-private-parsed-archives.tar.gz SHA63a328138880478b80ae9a03f9e15b41048f9e41c93f1113c307d4124cee65e9. OldprivateJSONpaths historical .gz now; committedproof/rawlogs/nativefiles unchanged. Ownverifiedrecovery65,124,122bytes; observedlargerfree increase includedotherownercleanup, notattributedours. Rootretry1407commitPASS, source/driver/acceptance unchanged. #1410 peer224934 offline raw receipt/byte comparisons add no product runtime or functional API assertions. Explicit-zero admissions/refusals are source/emitted actual-host CPU evidence only; native correction Open used absent-pivot originalfile. Runtime/native errors0/fourReadPixelswarnings retained; browser/serverclosed.

Next existingreadyownedfirst; completed native/adoption cleanup neverredo. Ifnone, meaningful actualsource/roadmap gap +allstateduplicates, WikiBEFOREdirectIssue, parent/ownership/claimsBEFOREcode, then independent isolated implementations concurrently withinroot+THREEmax. No unchanged waiting cards/currentintegratedUI gate. Automation ACTIVE/original10-minute cadence/target/FULLhistory preserved; notifyonlymeaningful completion/failure/useraction.

## C2D123 / #1410 author freeze BEFORE code

Exact ONLY parent `7e6c7d97bdf9c783f3ed16bfa00faf99dddff8c1`, original immutable1407 native with disclosed reset/caption/explicit-zero policy gaps. Clean new plain sparse checkout `/Users/user/.barocss-ai/v3/wt/canvas2d-diagram-open-reset-native`, branch `codex/canvas2d-1410`; all936 package/example baseline working blobs and326 protected source/host/config hashes verified before edits. Common Git config SHA256 unchanged3a063086a1bb05dec4a79002664d015604a80d6ce7e4628ac7873fb6cf500246; sparse skips are new per-worktree metadata only. Existing Node22 dependency runtime will link directly to primary; no install. Source/driver frozen again before browser.

Exactly11 owned paths:

- `packages/barocss-canvas2d/README.md`
- `packages/barocss-canvas2d/consumer/README.md`
- `packages/barocss-canvas2d/consumer/diagram.html`
- `packages/barocss-canvas2d/consumer/diagram.mjs`
- `packages/barocss-canvas2d/consumer/diagram-host.mjs`
- `packages/barocss-canvas2d/consumer/evidence/diagram-label-open-reset/probe.mjs`
- `packages/barocss-canvas2d/consumer/evidence/diagram-label-open-reset/focused.json`
- `packages/barocss-canvas2d/consumer/evidence/diagram-label-open-reset/browser-flow.js`
- `packages/barocss-canvas2d/consumer/evidence/diagram-label-open-reset/browser-observations.json`
- `packages/barocss-canvas2d/consumer/evidence/diagram-label-open-reset/screenshot.png`
- `packages/barocss-canvas2d/consumer/evidence/diagram-label-open-reset/observation.md`

Root owns two additive READMEs, Wiki/GH, source/driver review, readable screenshot review and sole commit/handoff. Worker /root/parallel_ready_audit owns remaining9 full source/probe/types/build/browser/evidence lane, isolatedport31410/browserc2d1410/dist. No original1407/1406 source/evidence/build changes. Root plus three transient maximum; reviewer read-only. Correction requirements are the published75bbddc,5af7a4f,f1fc43d contracts above, not post-code requirements.

One build/reusedtypes/focused extracted Open and source/emitted zero-pivot admission checks; ONE actual physicalOpen original genuine45082file after2expectedHOST_LABEL refusals, acceptedApply0/dragSavePNG0; all saved Scene/layout/bytes/full1382400 observed-original-frameSHA c4453c3770da63129ca5b7f0a2291cceeeba9f8d3d9f3bf903ba5e349ab92e35, controlreset/profileNULL/fonthelper0; root accurate/readable screenshot before ALL2GL/10callbacks/bootstrap2scratch cleanup. Preserve failures/no accepted replay/source-driver edits after first Open. Sole Integration1407FIRST1410SECOND onceeach, additiveREADME preserveFULLcurrentparent; currentRoot1254/674UNRUN. No productpush/PR/npmrelease/install/pack/performanceGC/contextloss/newpermanentchat/model/cadence.

## C2D123 / #1410 pre-code zero-pivot admission addition

Independent static review found one more original1407 contract discrepancy: a saved label pivot may be absent or explicit `{x:0,y:0}`, but `readBrowserDiagram` compares against an absent-pivot template and rejects the explicit-zero form. This is a static unexecuted admission limitation; the actual original native file has absent pivots and its runtime receipts stay unchanged.

The same bounded correction adds `consumer/diagram-host.mjs` to ownership, for exactly11 paths (previous10 plus this existing host). When constructing only the comparison template, use the existing public label `setPivot(0,0)` only when the corresponding copied saved label has an explicit zero pivot. Preserve its presence in the returned copied tree/serialization. Reject every nonzero label pivot; keep other node topology/fields/refusals unchanged. Do not normalize or mutate the caller Scene. Source/emitted focused actual-host checks admit absent, A-zero, B-zero and both-zero pivots with exact snapshots/copies and reject nonzero label pivots and zero pivots on unallowed other nodes. This additive CPU admission correction requires no extra browser Open: the ONE physical original-file flow continues to verify its absent pivots. No old runtime replay is claimed for the static cases. All reset/caption requirements and expected refusal setup remain unchanged.

This addition is published BEFORE correction exactparent/path claim and code. The prior10-path count below is historical and superseded by11 here.

## C2D123 / #1410 pre-code acceptance clarification

The first prepared contract said to install two separate corrective drafts without Apply. Actual host stores a per-node draft when Apply is invoked. The focused correction flow therefore uses TWO physical Apply attempts with distinct invalid control strings (A U+0001, B U+007F); both must report HOST_LABEL before font readiness/helper/candidate and retain accepted scene/bytes/frame. They are expected refusals, not accepted Apply replay. Then selectB and use ONE physical chooser/upload of the original1407 genuine file. Accepted Applies, drag, Save and PNG remain0 in this correction. Required reset, copied pixels/profileNULL, accurate paragraphs and ALL2GL/10callbacks/scratch cleanup remain unchanged. This clarification is published BEFORE correction parent claim/code/browser. The first draft wording remains historical below.

## C2D123 prepared correction: browser diagram Open resets edit controls

A static root review after #1407 accepted Apply/drag/Save, before physical Open, found an unmet frozen coldOpen requirement. `startBrowserLabels.openText` adopts fresh scene/renderer and clears drag, but retains `keyInput.value`, per-node `drafts`, and `textInput.value`. A prior B selection or corrective invalid draft can therefore remain after opening stored A/B text. The new-mode screenshot also retains inherited prose claiming fixed H/I raster labels. The original source/driver and completed actions are immutable; this is a separate linked correction, not a rewritten first-pass receipt.

No matching all-state title result was found for diagram selection reset. Existing #1407 remains the implementation owner. This contract is published before a direct correction Issue and before correction code. Exact parent and paths will be claimed after root makes the original #1407 sole native commit. No dependency on current integrated UI or Issue CLOSED.

### Required behavior and exact scope

In `?labels=1` only, after successful cold document admission, select A as the initial edit target; replace both separate corrective drafts with each copied restored GlyphRun semantic text; set the text input to restored A text. Do this only after candidate adoption. A refused or superseded Open preserves prior edit target/drafts and accepted state. Fresh renderer still owns the default view; existing drag/capture cleanup and profileNULL remain. Open performs no native font readiness/raster helper. No defaults/H-I route, assets, saved scene, geometry, provider, schema or renderer semantics change.

Give the two existing explanatory paragraphs stable DOM targets and show accurate new-mode text describing two independent browser-prepared labels and stored-pixel restoration. The default H/I route retains its exact existing wording. Keep product text free of verifier details.

Exactly10 owned paths under `packages/barocss-canvas2d/`: `consumer/diagram.mjs`, `consumer/diagram.html`, additive `README.md` and `consumer/README.md`, and new `consumer/evidence/diagram-label-open-reset/{probe.mjs,focused.json,browser-flow.js,browser-observations.json,screenshot.png,observation.md}`. Root owns the two README suffixes/sole commit/handoff; a full worker owns other8. Separate checkout/build/server/browser. Original1407 source/evidence outside these paths remains unchanged.

### Bounded acceptance

One affected Node22 package build and reused strict common/scoped actual1407 consumer/public source-emitted types. One actual-host extracted controlled probe covers successful Open after B selection and two distinct invalid corrective drafts, resetting A/both restored texts; refusal retains all edit controls; stale Open has zero adoption/control mutation; helper/font0 during Open. Preserve any first failure; no redundant provider suite.

ONE actual correction browser flow: bootstrap the existing two native labels on declared Mac Chrome; select B and put distinct unaccepted corrective drafts on A/B without Apply; use ONE physical chooser/upload of the already genuine1407 saved JSON45082 bytes/SHA8fea49aed7f8945fb45eb17aeb4b0570b06e63cf7676141dc7c4bb7353765c77; after fullRETURN verify fresh canvas/tree/renderer, all nine saved IDs/layouts/all two asset bytes/canonical frame, selectionA/drafts savedA2/B2/inputA2/profileNULL/helpers-fontunchanged. Root inspects readable screenshot and accurate paragraphs BEFORE terminal Dispose. ALL2 actualGL contexts, exact10 canvas callback identities, all bootstrap scratch0x0, URLs/bitmaps0, disabled controls/late pointer/repeatDispose and nativeis-live0/error0 BEFORE page close. No accepted Apply/drag, Save, PNG or original1407 workflow replay; existing genuine file is reused as input, never manufactured or downloaded again.

Original #1407 first native file/edit flow will finish without source changes and explicitly disclose the reset defect. Correction acceptance belongs only to its new exact head. Sole Integration adopts original1407 first, this correction second, once each; exact blob/topology/adopted ancestry/retained proof governs scoped closure. CurrentRoot1254/674 remainsUNRUN. No productpush/PR/install/pack/release/performance/contextloss/new permanent chat/model/cadence change.

## C2D121/#1406 pre-navigation evidence count correction (2026-10-11 KST)

Source/probe/driver review found that the five controlled cancellation witnesses each begin with pointerdown before first movement. The planned capture/release population is therefore EIGHT: two completed anchor drags, one real Escape gesture, and five controlled pre-move cancellations. Earlier capture3 wording counted only the three moved gestures and is superseded for this count only. All five cancellation witnesses remain; expected eight GL contexts and fifteen exact callback identities are unchanged. No browser navigation or accepted gesture has occurred at this correction. Source/helper contract, owned paths, parent, claims, one Save/physical Open and PNG0 remain fixed.

Root approved the path helper/source/probe and reviewed driver SHA25689c099ee70410a409bb589671b39369dc3bde7215f4259cb242fde3afd740771. Final source and driver hashes must be frozen before navigation. Diagram label source review also hardened primitive key/text admission, bootstrap controls, all nine node kinds, drag retention rollback and partial callback setup cleanup before its first focused probe/browser. These are pre-acceptance corrections, not accepted-flow replay.

## C2D121/#1406 and C2D122/#1407 author freeze BEFORE claims/code (2026-10-11 KST)

Functionalcontract17aef20df0dd03e4fa29da3b6d54d79a71526763 preceded both directIssues. Independentcontractreview GO; pending-font-to-drag race/5sfonttimeout/exactcoldglyphpolicy were fixed BEFOREpublication. All-constant fullpath M0,L0 is schemaINVALID_SCENE; constant selected L insideotherwise drawablepath is UNSUPPORTED_FEATURE, preservingfullvalidationprecedence.

ExactadoptedparentBOTH `572ca35de6581b634c11919de9a1881bf5a72d28`. #1406 branchcodex/canvas2d-1406 NEWplain `/Users/user/.barocss-ai/v3/wt/canvas2d-path-split-native`; #1407 branchcodex/canvas2d-1407 NEWplain `/Users/user/.barocss-ai/v3/wt/canvas2d-diagram-browser-labels-native`. Eachclean/all925ownedpackage+examplebaselineblobs/all324protectedsource-host-config hashes frozen in /tmp/c2d{1406,1407}-before.json (actualcollectorcounts authoritative). Root+twoFULLworkers plus independentthirdreview; sources/consumers/buildoutputs/browserports31406/31407 are disjoint. Commonindex/packageREADME may be changed only by root in their ownseparatecheckouts; no sharedsourcewrite. Workerowns14 remainingpaths perIssue, rootowns2 additivepackage/docs paths perIssue.

Exact16paths each follow. Ownershipclaims MUST follow this publishedfreeze BEFOREanyproductcode. Rootreviews source/probe/approveddriver before navigation; SavefullRETURN→rootnativefileproof→SEPARATEphysicalupload1 and screenshotRETURN→rootinspect→terminalAPIcleanupBEFOREclose. ONE affectedbuild/finaltypes/focusedprobe/actualflow each; allfirstfailures retained/no acceptedreplay. Rootsolecommit/handoff; soleIntegrationexactadoption/current1254/674UNRUN. Original1392/1393/1394pending and1386CLOSEDproof remainimmutable. No productpush/PR/npmrelease/install/newpermanentchat/model/cadence.

### #1406 exact owned paths

- packages/barocss-canvas2d/src/path-split.ts
- packages/barocss-canvas2d/src/index.ts
- packages/barocss-canvas2d/README.md
- examples/canvas2d-scene/path-control-editing/main.mjs
- examples/canvas2d-scene/path-control-editing/controls.mjs
- examples/canvas2d-scene/path-control-editing/index.html
- examples/canvas2d-scene/path-control-editing/README.md
- examples/canvas2d-scene/path-control-editing/public-types.ts
- examples/canvas2d-scene/path-control-editing/tsconfig.json
- examples/canvas2d-scene/path-control-editing/evidence/path-split/probe.mjs
- examples/canvas2d-scene/path-control-editing/evidence/path-split/focused.json
- examples/canvas2d-scene/path-control-editing/evidence/path-split/browser-flow.js
- examples/canvas2d-scene/path-control-editing/evidence/path-split/browser-observations.json
- examples/canvas2d-scene/path-control-editing/evidence/path-split/saved-document.json
- examples/canvas2d-scene/path-control-editing/evidence/path-split/screenshot.png
- examples/canvas2d-scene/path-control-editing/evidence/path-split/observation.md

### #1407 exact owned paths

- packages/barocss-canvas2d/README.md
- packages/barocss-canvas2d/consumer/README.md
- packages/barocss-canvas2d/consumer/diagram.html
- packages/barocss-canvas2d/consumer/diagram.mjs
- packages/barocss-canvas2d/consumer/diagram-host.mjs
- packages/barocss-canvas2d/consumer/diagram-label-types.ts
- packages/barocss-canvas2d/consumer/tsconfig.diagram-label.json
- packages/barocss-canvas2d/consumer/evidence/diagram-browser-labels/probe.mjs
- packages/barocss-canvas2d/consumer/evidence/diagram-browser-labels/focused.json
- packages/barocss-canvas2d/consumer/evidence/diagram-browser-labels/browser-flow.js
- packages/barocss-canvas2d/consumer/evidence/diagram-browser-labels/browser-observations.json
- packages/barocss-canvas2d/consumer/evidence/diagram-browser-labels/saved-document.json
- packages/barocss-canvas2d/consumer/evidence/diagram-browser-labels/exported.png
- packages/barocss-canvas2d/consumer/evidence/diagram-browser-labels/screenshot.png
- packages/barocss-canvas2d/consumer/evidence/diagram-browser-labels/restored-screenshot.png
- packages/barocss-canvas2d/consumer/evidence/diagram-browser-labels/observation.md

## Two independent Canvas2D continuation contracts BEFORE Issues/code (2026-10-11 KST)

Fresh ready audit found no unimplemented Canvas2D-owned slice. Completed1392/1393/1394 remain immutable/pending;1386 actualadoption572ca35 is verifiedCLOSED. Currentlocaldevelop1614fdf9 has no Canvas2D/example delta since572ca35. Both new tasks use that fixed adoptedparent and available public APIs, with no siblingnative dependency or integratedUI wait. Source/roadmap/all-state duplicates and independent contract review precede this publication. Root will create direct Issues, freeze exactparent/ownership/claims BEFOREcode, then run two full transient workers concurrently plus independentreview in disjoint source/build/browser outputs. No native completion or acceptance is claimed by these contracts.

Fresh available701MiB was smaller than two full379.5MiB checkouts. Root created NEW plain Git sparse checkouts of the COMPLETECanvas package/examples/rootfiles under ~/.barocss-ai/v3/wt; each925 Canvas/example blobs independently match572ca35 and bothclean. Pendingmanagednativecheckouts and sharedRender/kiosk dirt remain preserved. Existing worktreeConfig alreadytrue; per-worktree sparse metadata only, no dependencyinstall. First --no-checkout emptyindex/sparse-population/read-tree preparation records are retained; all corrected BEFOREproductcode, no author/runtime evidence was replayed.

### C2D121 — Authored segment subdivision and inserted-anchor editing

# Proposed pre-code authored path subdivision / inserted anchor editing contract

Functional contract prepared for Wiki publication before Issue/code. No implementation or runtime acceptance yet.
Audited adopted head572ca35de6581b634c11919de9a1881bf5a72d28. Parent/branch/worktree,
Wiki-before-Issue publication and ownership claim must be frozen by root before code.
Completed1370/1386 and pending-complete1392/1393/1394 are preserved, never replayed.

## User result

A library caller inserts an editable anchor in an existing authored L/Q/C segment without
changing its mathematical curve. Two copied commands replace one original command. The
existing editor then moves that new anchor, undoes/redoes a completed edit, saves the complete
original commands, opens them on a fresh renderer and resumes anchor editing. This is source
geometry refinement and editing, not renderer tessellation, approximate polyline sampling,
curve degree conversion, smoothing or a new Scene primitive.

## Exact public API

Add src/path-split.ts and root export:

splitPathSegment(commands: readonly PathCommand[], index: number, t: number): PathCommand[]

All three arguments are required; there is no default index/t or existing builder mutation.
PathCommand is the existing schema type. The function owns no Scene/handle IDs, paint,
transform or hierarchy. It returns a fresh ordinary array of independent command objects.
Unselected commands stay in source order with the same kinds/fields/numeric values; only the
selected command is replaced by its left/right same-degree pair. Source and returned arrays
cannot share command objects; later caller/returned mutation cannot alter each other or a
later result. IDs and other authored fields remain the host's original copied data.

### Full validation and error precedence

0. Before calling the full validator, inspect only ordinary array identity/prototype and its
   own built-in length DATA descriptor, without reading caller properties or enumerating
   indexed keys. Non-array/foreign array/bad length metadata -> INVALID_SCENE; source length
   outside2..256 -> SCENE_LIMIT. This bounds the command traversal before the existing
   validator's Reflect.ownKeys scan. Oversized arrays refuse BEFORE visiting command records
   (even if a later record is malformed); this explicit helper budget precedence is intentional.
   This is not a universal resource bound for arbitrary hostile Proxy/native reflection traps.
1. Validate and copy the FULL bounded supplied command sequence through existing validateScene:
   a private synthetic currentScene29/logical-px/context+onePath, identity transform,
   visible=true/alpha1/hitModeauto and fully declared current stroke
   {color:[0,0,0,1],width:1,cap:'butt',join:'bevel',dash:{lengths:[],offset:0},miterLimit:4}. This reuses native
   command grammar, coordinate and sequence checks without changing schema.ts or exposing
   a new schema/version profile. No caller Scene or paint is silently assumed. Require
   ordinary Array.prototype/dense own enumerable indexed data entries and built-in length;
   command records use the actual schema plain-object rule (Object.prototype OR null)
   and exact enumerable own data fields for their kind,
   no unknown keys/symbols/accessors, finite coordinate ±1e6 and no input negative zero.
   Existing aliases/cycles/sequence refusals remain. Null-prototype command records are admitted,
   while foreign prototypes and reused command-object aliases refuse. Frozen valid inputs are admitted.
   Within the length bound, existing command/sequence/source byte rules retain their actual
   INVALID_SCENE or SCENE_LIMIT codes. Synthetic scene traversal is exactly one node/depth1. Validation invokes no getters. A malformed/source-overlimit input
   takes precedence over bad index/t. No separate weakened command parser is added. The admitted256-command payload may make
   the1MiB source-string ceiling unreachable; do not manufacture or claim a public byte-overflow
   refusal to exercise that inherited branch.
2. index must be a primitive finite integer, not negative zero, within the copied array.
   Invalid/missing/wrong-type/out-of-range index -> INVALID_SCENE.
3. t must be a primitive finite Number, not negative zero, strictly0<t<1. Missing,wrong-type,
   NaN/infinity,0/1/outside endpoints -> INVALID_SCENE. Invalid t precedes target/budget.
4. Target must be L,Q or C. M and Z -> UNSUPPORTED_FEATURE (closing Z edges are excluded).
   An all-identical-coefficient constant selected segment also -> UNSUPPORTED_FEATURE;
   there is no useful new anchor in it. Full source can otherwise contain valid M/Z and
   multiple subpaths. Obtain the selected start by walking the validated sequence, honoring
   each M/subpath start and Z cursor reset. Do not assume the predecessor has endpoint fields.
5. Splitting adds exactly one command. If copied length+1>256 -> SCENE_LIMIT BEFORE derived
   pair/output construction. Do not clamp t or truncate/discard commands to make it fit.
6. Compute the selected pair, inspect every derived coordinate, and validate the complete
   output again through the same schema grammar. Nonfinite/out-of-range derived values or
   a half that has become entirely constant after binary64 rounding -> SCENE_LIMIT, with
   no successful partial array. A loop whose split endpoint equals another endpoint but
   whose controls remain drawable is not automatically refused. Derived -0 is normalized
   to ordinary0; original unselected coordinates already passed the no-negative-zero rule.
   Any other derived-output schema failure is SCENE_LIMIT, while original source errors
   retain their original code. The caller's input is unchanged on every refusal.

Budget: input≤256/output≤256; at most six interpolation points for C, three for Q, one for L.
At most256 copied source commands and256 returned commands; no unbounded curve recursion,
path tessellation, JSON result envelope, pixel/typed scratch, DOM/GPU/fetch, assets or global
retained state. Existing source-validation allocation is part of its existing bounded contract;
no claim that refusal creates zero ordinary CPU objects. Import/helper CPU operation is inert.

### Binary64 formula and output mapping

For every scalar use mix(a,b,t)=(1-t)*a+t*b, with binary64 operations in that order. Use the
same t at all levels. With0<t<1 and accepted |a|,|b|≤1e6, each product is finite with
magnitude≤1e6 and the raw sum has magnitude≤2e6, far below binary64 overflow. The ideal
convex combination lies in±1e6; binary64 edge rounding is still checked against the actual
Scene range at EVERY derived point/level. A coordinate outside that range refuses SCENE_LIMIT
rather than clamping. Each later level consumes already bounded derived points. This proves
finite arithmetic work, not exact mathematical equality or a global error certificate. This is
not exact rational/CAD/native source-coordinate certification.
Original end coordinates are copied directly to the right segment, not recomputed.

L with P0=start,P1=end: S=mix(P0,P1,t); emit L(S), L(originalP1).
Q with P0,start P1=control,P2=end: A=mix(P0,P1,t), B=mix(P1,P2,t), S=mix(A,B,t);
emit Q(controlA,endS), Q(controlB,originalP2).
C with P0,start P1=firstControl,P2=secondControl,P3=end:
A=mix(P0,P1,t), B=mix(P1,P2,t), C=mix(P2,P3,t),
D=mix(A,B,t), E=mix(B,C,t), S=mix(D,E,t);
emit C(firstA,secondD,endS), C(firstE,secondC,originalP3).

Unsplit source parameter v maps to left u=v/t when v≤t, right u=(v-t)/(1-t) otherwise.
A separate Bernstein polynomial oracle compares source and reparameterized pair at fixed and
seeded dyadic/non-dyadic interior samples; supplement with endpoint/tangent relations and
literal commands. Do not use the production subdivision implementation as its own oracle.
No universal bit-identical renderer/device raster claim follows from mathematical subdivision.

## Existing editor profile and providers

Reuse examples/canvas2d-scene/path-control-editing/index.html?split=1.
Without this query, original1370 controls/default selection/error/history/file behavior stays.
Add only a hidden-by-default Insert midpoint button and an end-anchor overlay. Existing
q/c1/c2 functions/Target remain their old public example contracts; append separate endpoint
lookup/copied-anchor candidate functions in controls.mjs. The original candidate(...slot:'end')
type refusal stays meaningful. The split profile chooses the Cubic at index1 and parameter.5.
The new end anchor is visible only while index1 and index2 are the subdivided C pair.
Existing delegated stage pointer handlers own it, so no separate endpoint callback is needed.
Default pages do not register the new Insert listener. Overlay handles are excluded from files.

Reuse fixture.mjs/style.css unchanged: logical480x320/DPR2/back960x640, viewpan12,8/zoom1.1.
Curves group transform translate40,32/scaleX1.2/scaleY1/rotatePI/12. Cubic child translate150,16;
Quadratic and green Marker remain unchanged. Source Cubic commands:
M(0,60), C((25,0),(75,100),(110,60)), L(110,120), L(0,120), Z.

ONE insertion at index1/t.5 gives EXACT dyadic command literals:
M(0,60),
C((12.5,30),(31.25,40),(51.25,52.5)),
C((71.25,65),(92.5,80),(110,60)),
L(110,120), L(0,120), Z.
It adds one CPU history entry only after fresh candidate GPU admission. Original endpoints,
closing contour, fills/strokes, transforms, source IDs/order, Quadratic and Marker stay exact.
New shared anchor is the first C endpoint; second C starts at that implicit cursor. Moving it
changes that endpoint only and naturally changes both half-curves. Controls are retained;
no smooth/C1 continuity constraint or automatic adjacent-control adjustment is promised.

## Candidate/history/lifetime boundary

Use existing public PathHandle.setPath on a copied candidate tree, retaining copied fill/stroke
and all other data. Admit a fresh renderer before accepted tree/frame/history swap. Existing
SceneHistory50 CPU no-op renderer facade runs AFTER GPU admission; no core history changes.
Insertion is one transaction. Each completed anchor drag is one transaction, irrespective of
pointermove count. No-op/cancelled gestures do not add history entries. Undo/Redo stage copied
GPU candidates before moving the existing CPU history cursor, preserving the accepted state
if candidate admission fails. Selection resets if an undo removes the inserted anchor.

Keep ONE lazy preview renderer per gesture on first valid move; reuse it for later moves with
fresh CPU candidates. BASE renderer/tree stays alive and unchanged. A preview failure restores
BASE/disposes preview/cancels; updateScene+render is not claimed to be one atomic native call.
Escape/pointercancel/lostcapture/blur/actual CSS/backing/view/ancestor change/stalegeneration
cancel and retain BASE, no partial history entry. An insertion during an active gesture first
cancels it. Disposed operations and late reads/pointers cannot adopt new state or allocate.
Existing actual public view-basis and CSS/backing/DPR/ancestor signatures are reused.

## ONE actual flow, frozen evidence and resource populations

1. Sole compiled split-mode navigation: originalC/Q/Marker, helperCalls0, native frame retained.
2. ONE physical Insert midpoint. Compare every literal split command, full source IDs/paints/
   transforms/other commands, one new history entry. Independently evaluate original and pair
   Bernstein curves at frozen parameters. For this fixed dyadic/context fixture, compare the
   complete2457600 native frame before/after insertion exactly; this is bounded native evidence,
   not universal subdivision raster parity. Record independent curve paint/hits, not only a
   changed-frame hash. No accidental line/cap/contour break is allowed.
3. Drag only the new anchor using actual native received CSS PointerEvent coordinates through
   public viewportToWorld/toLocal. Intended target(62,42) is a driver request; independently
   inverse the ACTUAL received CSS coordinate and compare copied endpoint within1e-8. Report
   requested-to-received quantization separately, never assert requested target parity1e-8.
   Four moves reuse one preview; pointerup commits one history entry. Compare both half commands,
   unchanged controls/originalend/L/Z/Q/Marker, changed native paint/hits.
4. Undo/Redo only the completed anchor drag (insertion stays). One actual Escape gesture after
   two preview moves restores BASE completeframe and history. Other controlled cancel/lost/
   blur/resize/stale-token refusal witnesses run BEFORE first move, so they create no extraGL.
   One invalid-coordinate corrected draft retains accepted commands/frame; no new API helper
   or old1370 accepted flow is replayed for these witnesses.
5. Save originalScene29/assets[] ONCE; phase fully RETURNED completedtrue/runningfalse before
   separate physical chooser/upload1. Verify genuine native completed file, allbytes/canonical,
   SHA/freshmtime/Downloading1/Downloaded1; root artifact review precedes chooser. No pending
   in-script chooser listener/setFiles/upload loop.
6. Fresh canvas/tree/renderer Open: allcommands/IDs/order/paints/transforms/Q/Marker and ALL
   saved2457600 frame bytes exact; no split helper/recomputation on Open. Existing history resets.
7. One restored new-anchor drag (request70,50, actual received inverse authoritative) and new
   CPU history entry. Evaluate copied halves and independent interior paint/hits; Q/Marker
   original data unchanged. Screenshot fully RETURNED, root actual image inspection before
   terminal Dispose. No PNG route is added: PNG0.
8. Dispose/repeat/real late pointer; disabled controls/hidden overlays/ResizeObserver disconnect,
   pointer captures released, every owned callback removed BEFORE pageclose. Close ownbrowser/
   server only after all native receipts are persisted. Include any failure-created context,
   never silently omit a first failed startup or replay accepted gestures/code afterward.

Independent pixels: evaluate each C half at u=.5 from actual copied command coefficients, then
local midpoint+(0,+12) filled pink[255,64,128,255]/hitCubic and midpoint+(0,-12) background
[26,31,41,255]/null. Manually apply fixed parent affine, childtranslate and view (not public
transform helpers as the oracle), snap to device centres, frozen tolerance2. Also original
Quadratic interiorblue[0,128,255,255]/hitQuadratic and Markercentre[64,255,64,255]/hitMarker.
Avoid raster boundaries; no wholeframe analytic oracle/general device or GPU precision promise.

Expected8 GL contexts: initial, insertion, completedanchorpreview, Undo, Redo, Escapepreview,
freshOpen, restoredanchorpreview. Each shader4/program2/buffer3/VAO2/texture0/FBO0 created=
deleted/nativeis*live0/error0/noLoss beforeclosure. Expected15 exact callback/target/capture
registrations: existing14 plus one Insert control in splitmode; endpoint uses stage delegation.
Capture/release3 pairs (two completed drags plus Escape), active0. ResizeObserver observes
stage+actualdisplayedcanvases and disconnects beforeclosure. Count every actual population even
if it differs from this successful plan. Two actual canvas selection clicks (Cubic+Marker)
may be used with declared hit/selection observation; record one real late inert click separately.
Asset/PNG/private2D/ImageBitmap0, file BlobURLs revoked beforeclosure.

## Exact16 owned paths and execution roles

Package prefix packages/barocss-canvas2d/:
- src/path-split.ts
- src/index.ts (ROOT owns additive export)
- README.md (ROOT owns additive suffix)

Example prefix examples/canvas2d-scene/path-control-editing/:
- main.mjs
- controls.mjs
- index.html
- README.md (append split profile)
- public-types.ts
- tsconfig.json
- evidence/path-split/probe.mjs
- evidence/path-split/focused.json
- evidence/path-split/browser-flow.js
- evidence/path-split/browser-observations.json
- evidence/path-split/saved-document.json
- evidence/path-split/screenshot.png
- evidence/path-split/observation.md

Worker owns remaining14 paths plus isolated ignored build/port/browser in its future isolated plain sparseWT;
root owns two package export/docs paths, Wiki/Issue/claim/source+probe+driver reviews/solecommit/
handoff. No edits to fixture.mjs/style.css/schema/renderer/path.ts/path-builder.ts/display-tree/
SceneHistory/document/manifest/root/lock. Original1370 native branch/all15 nativeproof blobs and
its existing evidence directory remain immutable and attributed to that originalhead; this new
child's additive host code is not a rewrite of that receipt. No shared dirty Integration edits.

ONE Node22 affected package build. Strict actual owned example source and explicit emitted
public types, old default type contracts retained, new split+anchor contracts explicit. ONE
paired source-bundle/emitted-root bounded independent probe: L/Q/C literals, multipleM/Z cursor,
parameterreparameterization via independent Bernstein/dyadicBigInt witnesses, both source/result
copy isolation/frozen inputs/null-prototype command admission/reused-object alias refusal,
all malformed descriptors/getters0/source/full limit/index/t/error
precedence/M/Z/constanttarget/derivedcollapse/256output. Compare old helper/default adapter
behavior statically and with bounded unchanged providers; do not redo old native browser flows.
Source/host/probe and approveddriver hashes fixed after rootreview BEFORE sole navigation.
Every first preparation/build/type/probe/browser error retained; no accepted replay/source-driver
edit/duplicate Save/upload/excludedcontext. Native/soleadoption/currentRoot1254/674/publication
remain separate; no release/pack/install/performance/GC/general CAD or Unicode campaign.

## Duplicate and readiness evidence

Actual adopted572ca35 includes public pointconversion/path handles/builder/history/document and
1370 consumer providers. No dependency on pending1392/1393/1394. path-builder.ts4–18/90–104
only append primitives; display-tree.ts811–820 copiesdata/replaceswholecommands; path.ts190–215
private adaptive midpoint flattening emits draw samples, not authored commands; controls.mjs3–14
supports q/c1/c2 only. Wiki Path-Control-Editing23 excluded arbitrary insertion; this is a new
profile beyond completed scope, not correction of1370. All-state GH subdivision/split/deCasteljau
plus title segment/insert/endpoint searches found only completed669/678 adaptive draw capability
and unrelated text/image/CAD cards, no matching owned source-subdivision/anchor insertion leaf.
Caller manual deCasteljau + PathBuilder/setPath is currently possible, but every caller owns its
strict full grammar/cursor/budget/copy/refusal calculation. Exposing private flattened points
would change authored curves into approximate geometry and does not satisfy this requirement.


### C2D122 — Two independent Unicode labels in the existing draggable diagram

# Private candidate — two editable browser labels in the existing draggable diagram

Status: functional contract published before Issue/code. No implementation or runtime acceptance yet. Exact audited adopted parent `572ca35de6581b634c11919de9a1881bf5a72d28`. Preserve shared Integration Render/kiosk dirt, completed native1394/1392/1393, old diagram evidence and Manual app sources. Root publishes the contract before a direct Issue and author freeze/claim before code.

## Actual gap and duplicate boundary

The package diagram exposes two draggable grouped nodes, a connector and transformed clipping Frame, but `consumer/diagram-host.mjs:6,42–50` admits only H/I. Its asset guard at21–29 accepts exactly one16×12/768-byte DiagramAtlas. Reconstruction at87–101 rebuilds those fixed labels and compares the complete scene. `consumer/diagram.mjs:232–235` only toggles A H/I; file Open at275–277 requires one fixed atlas. The HTML6–7 explicitly describes the fixed atlas.

Manual already supplies an editable single ASCII ellipsis label with a separate outline, real JSON Save/fresh Open and current-profile edits. `apps/library-docs/scripts/snippets/diagram-label-host.mjs:182–205` prepares it;41–71 constrains its one fixed group and printable ASCII text; its retained `apps/library-docs/evidence/diagram-label-checkpoint.md` records completed actual native file/edit flow. Do NOT create a duplicate generic editable-label/ellipsis/outline/SaveOpen Issue. Manual paths stay outside this scope.

The distinct result is user-entered text on each of TWO independently draggable diagram nodes, with unchanged node positions, clipping, connector and nonedited label bytes. This is a new consumer capability. It is not a new text provider, a rerun of996 or1150, or deferred broad1254 acceptance.

Available now: public `rasterizeBrowserText` with `textPolicy:'unicode-single-line'` (`src/browser-text.ts:123–173`; public index56–57), `GlyphRun.setLayout` (`src/display-tree.ts:863–865`), copied asset registration, Scene29 reconstruction/document Save/Open/PNG, existing diagram capture/parent-local conversion and center connector (`diagram-host.mjs:53–56`). No dependency on unadopted1394 paragraph or1392/1393, no core/index/schema/renderer/document modification.

All-state GitHub title audits found only CLOSED996 for diagram, no diagram browser/text/Unicode title. The broader diagram-label search returned996 and distinct completed providers1150/1170/1186/1355, plus Manual1247 and broad1254. Current Manual1247 already covers its single-label workflow. No existing unimplemented owned two-node browser-label contract was found. This is a bounded audit result, not a claim that every repository body was exhaustively classified.

Roadmap support: `Canvas2D-Product-Roadmap.md:2185` diagram result includes nested objects/glyph/pointer/SaveOpen; StageD2197–2209 requires an explicit consumer text path, font readiness, input/measurement policy, resource updates, disposal and stored-font/raster relationship. These are capability goals; this proposal does not relabel them implementation evidence.

## Consumer contract

Reuse existing `diagram.html`, `diagram.mjs`, `diagram-host.mjs` through explicit `?labels=1`. Preserve the original fixed H/I default, UI semantics and old evidence. New mode uses context `BrowserGlyphDiagramConsumer`, logical360×240/DPR2/backing720×480. Keep the same nine IDs/order: Back, DiagramFrame, Connector, NodeA, BoxA, LabelA, NodeB, BoxB, LabelB. Frame50,30/rotation.08/260×170/clip; A25,40 and B150,85; boxes90×50; connector endpoints remain frame-local node centers45,25. No node-size/auto-layout expansion.

Add node A/B selection, a text input with a separate corrective draft per node, and Apply. Initial native labels are `설계 A1` and `圖面 B2` (five UTF16 units each). Required current profile is16px system-ui/DPR2/unicode-single-line. Host admits primitive key A/B and text1..32 well-formed UTF16 units, nonblank, no C0/DEL/C1/U2028/U2029 or unpaired surrogate; preserve spaces and source exactly. Validate before font readiness. Do not trim, normalize or manufacture unsupported glyph coverage.

Host reuses the existing bounded five-second readiness policy from text-raster-host.mjs: await actual document.fonts.ready and load, then check; always clear the timer. Timeout reports named HOST_FONT_TIMEOUT. A controlled focused timeout witness is separate from an actual platform timeout claim. Recheck generation, same accepted session, drag and disposal at each await boundary. Show meaningful preparing/accepted/refused status without exposing verifier or implementation details in the user flow. A request generation plus accepted-session identity guards superseded or disposed readiness before helper/candidate. A node pointerdown increments requestedGeneration and cancels a pending font-wait Apply BEFORE its first pointermove. Checks before the helper, candidate creation and adoption require the same accepted session, matching token, !disposed and !drag. A controlled focused witness pauses font readiness, starts a drag without any move, then resolves readiness and asserts zero helper/candidate/adoption; the active drag and accepted state remain authoritative. The public helper is synchronous. Its inherited limits/errors/copies apply. Narrow host admission requires the complete padded logical quad<=66×26 (the90×50 box interior at12,12). Oversize labels produce named HOST_LABEL_BOUNDS after native raster preparation and before any tree/renderer candidate. Syntax/key errors produce named HOST_LABEL; native helper errors retain their real public codes. Do not fabricate a provider ASSET_LIMIT for the narrower host bound.

Use distinct `DiagramLabelAAtlas` and `DiagramLabelBAtlas`. Position each GlyphRun so its complete quad starts at node-local12,12: transform x=12-quad.x, y=12-quad.y, baseline0. Whole semantic range0..text.length; full crop0,0,asset.width,asset.height; nearest/opacity1. Each source extent<=132×52 and27,456 bytes is a derived host bound; two assets<=54,912 bytes. This ratio is the host geometry mapping, not proof of a reopened font/DPR preparation profile.

Prepare an edit on a copied current Scene/tree and copied two-asset map. Change only the selected public GlyphRun layout and its atlas; preserve the other label's layout/bytes, both group positions, Frame and Connector. Successful copied swaps preserve IDs, data, positions and order; reconstructed handle objects are fresh, not the same objects. Register BOTH assets on a new candidate renderer before updateScene/render. Attach fresh listeners and swap only after successful current-generation admission; then unbind/dispose the old session. Refusal retains accepted canvas/tree/renderer/scene/bytes/hits/frame/canonical data while preserving the corrective draft/error. A candidate built after supersession/disposal is disposed once. Source-reviewed cleanup and controlled focused facilities cover these races; no broad late-flow campaign.

Existing captured node drag uses copied-tree scene transactions on the current renderer, preserving prepared labels/asset maps and updating the connector through public coordinate conversion. Do not allocate a new renderer for every pointermove. Transfer library/native capture and remove old closures as the existing host does. New text edits are disabled during an active drag, with a clear host state; ordinary node selection can use the existing clicked-node result.

## Cold document and restored edits

Save snapshots accepted Scene and BOTH copied asset bytes before asynchronous serialization. Only the accepted state is serialized, never corrective drafts, selection, capture or font/profile metadata. New-mode filenames are diagram-browser-labels-document.json and diagram-browser-labels.png; original default filenames remain fixed. One genuine native download must fully RETURN before the separate physical chooser/upload.

Open uses current public parse/stage validation and copied Scene reconstruction. Validate expected context, all nine kinds/order/parents, fixed frame/boxes/connector-center relation and both complete referenced assets before visible adoption. Admit any saved label text/bytes satisfying the bounded host policy; do NOT call font readiness/helper or compare against current-font-generated bytes. Require exactly ONE glyph per label; full crop x0/y0/width=asset.width/height=asset.height; range0..text.length; baseline0; opacity1; nearest sampling; label alpha1, unit scale, rotation0 and zero/absent pivot. Require quad.width=asset.width/2 and quad.height=asset.height/2, finite quad positions and label transform x=12-quad.x/y=12-quad.y so the quad begins at node-local12,12. These physical-to-logical mapping constraints do not infer font or preparation profile. Require all stored positions to satisfy the existing finite host position policy. Fresh canvas/tree/renderer/listener identities; reset view/selection/drag/capture. Preparation metadata is unknown/null. Old H/I files remain supported by the unchanged default route, not silently converted by this new route.

A restored explicit Apply prepares the selected label through the current profile and public setLayout on a copied restored tree. The other asset and all geometric identities/positions remain unchanged. No text mutation through private fields, no saved-font inference, undo/editor framework/per-character shaping/caret/general accessibility expansion.

## ONE meaningful actual flow

Fresh declared Mac Chrome/font setup and native independent reference for the two small labels; readable Hangul/CJK required before accepted workflow. No tofu/font download/named-face/general coverage claim. Controlled probe is not native glyph proof.

New-mode bootstrap → actual click selects NodeA → Apply `설계 A2`, verify original range/all native-reference RGBA, B unchanged, copied registration and connector/positions/order unchanged → captured real drag A by a bounded observed local displacement, verify public center-derived connector and label route/transparent fall-through → actual malformed/control/surrogate and too-wide label refusals preserve corrective drafts and complete accepted state → ONE Save fully RETURN and genuine native UTF8/SHA/mtime receipt → separate physical chooser/ONE upload → fresh Scene29/all nine IDs/parents/all bytes/layout/frame/canonical/profileNULL/no helper/font onOpen → explicit restored B edit `圖面 C3`, then public A edit `수정 A4`, verify each independent asset replacement preserves the other and geometry → ONE PNG export/public decode dimensions and predefined independent interior pixels → readable initial/restored screenshots → Dispose/real late pointer/disabled controls/idempotence.

Whole720×480=1,382,400-byte display is retained for exact Save/Open equality; independent numeric oracle uses the native label atlases and predefined interior/clip/box/connector points, not guessed antialiased rotated raster boundaries. No broad full-device pixel parity claim.

Account for every created GL context, category resource object and exact pointerdown/move/up/cancel/lostcapture callback identity; record create/delete/native-live-zero/error-zero BEFORE page closure, ALL native 2D scratch0×0/decoder bitmap close/URL revoke, accepted callbacks removed and late pointer inert. No excluded bootstrap/rejected/PNG context. Freeze source and approved driver hashes before the accepted page, keep all first failures and native files, never replay accepted Apply/Save/Open/PNG to improve proof. Root reviews source/probe/driver before browser and readable screenshots before terminal cleanup. Native completion and later exact adoption/root1254 checks remain distinct.

## Exact16 proposed owned paths

All prefixed `packages/barocss-canvas2d/`:

1. README.md (additive consumer suffix only)
2. consumer/README.md (additive consumer suffix only)
3. consumer/diagram.html
4. consumer/diagram.mjs
5. consumer/diagram-host.mjs
6. consumer/diagram-label-types.ts
7. consumer/tsconfig.diagram-label.json
8. consumer/evidence/diagram-browser-labels/probe.mjs
9. consumer/evidence/diagram-browser-labels/focused.json
10. consumer/evidence/diagram-browser-labels/browser-flow.js
11. consumer/evidence/diagram-browser-labels/browser-observations.json
12. consumer/evidence/diagram-browser-labels/saved-document.json
13. consumer/evidence/diagram-browser-labels/exported.png
14. consumer/evidence/diagram-browser-labels/screenshot.png
15. consumer/evidence/diagram-browser-labels/restored-screenshot.png
16. consumer/evidence/diagram-browser-labels/observation.md

One affected package build; common strict consumer check and scoped actual old/new host plus explicit source/emitted public types. One bounded actual-host focused extraction/import probe for label layout/asset policy/cold topology/center equations/copies/refusal/generation/cleanup, using controlled facilities where required. Do not rerun public provider's completed numerical suite. Runtime link is to the existing primary dependency checkout, no install. Isolated sparse WT/own server/browser/ignored dist; root owns publication/author freeze/commit/handoff.

## Minimum alternatives

- Generic Manual label editing or provider-adoption-only source substitution: reject, already done by Manual1247/1150 and existing browser-text host.
- Change the fixed H/I default in place: reject, loses original teaching contract and old file policy.
- Unicode paragraph/ellipsis/new font engine or dynamic box resizing: reject for this slice; pending1394 and geometry/layout expansion are independent.
- Selected-node text editing with per-node assets in opt-in existing diagram: choose only if the owner wants this concrete two-node app capability. It adds real consumer behavior without a core API leaf.

Read-only operational records: first guessed examples/diagram glob, top-level HANDOFF.md and browser-font.mjs were absent; actual package consumer and tools/ai-v3/HANDOFF.md were read. Broad initial GH body/Wiki display was truncated; later bounded title/source/checkpoint reads supplied the actual evidence. No product or runtime mutation occurred.


### Delivery boundary

Each task requires one affected Node22 build, final common/scoped actual ownedsource+explicit compiledtypes, one bounded independentfocused probe, root source/probe/approveddriver hash GO BEFORE meaningful actualflow. Save must fullyRETURN before separatephysicalchooser/ONEupload; root nativefile proof precedes upload and actual screenshot inspection precedes terminalDispose. Everycreated GL context/nativeobject/callback/private2D/bitmap/URL cleanup is proved BEFOREpageclosure. Preserve firstfailures; no acceptedreplay/source-driveredit/duplicateSaveOpenPNG/excludedcontext. Root alone commits/handoffs; Integration alone adopts exactimmutable deltas once with fullcurrentparent/additiveindex/README suffixes. Current1254/674 staysUNRUN. Planner receives ONLY new Issue numbers/titles. No productpush/PR/npmrelease/install/fullproducer/performanceGC/contextloss/newpermanentchat/model/cadence.

2026-10-11 LATEST #1386 EXACT ADOPTED CLOSED / #1392+#1393+#1394 NATIVE COMPLETE PENDING:
## #1386 scoped owner adoption verified without runtime replay

Native `8869c4fb3911896ef009f97b2cab9288a28b6ae2`, ONLYparent `7a41ab5e9cb58a1fcbc3dfe25049ac4b6abe61c9`, was adopted once at `572ca35de6581b634c11919de9a1881bf5a72d28`, ONLYparent `4ae895123bd37238599f1ad4f6b7db2a2b8e76ba`. Root independently verified actual single-parent patch topology/all16owned base-native-currentparent-adopted blobs:13 exact base/final and3 FULL currentparent index/README plus exact native additive suffixes. Current adopted ancestry/original managed named branch codex/canvas2d-1386/exactHEAD-clean-allownedworkingblobs/retained nativeproof confirmed; native ancestry is not assumed. Proof `/tmp/c2d1386-adopted-proof.json`; prior nativeproof SHA256 `96348655ccb6b1c7974935e181a8ff7ba424b8fd8b996c234f6c3b5768f11b0d`.

Actual GH1386 CLOSED. [Owner receipt6101227235](https://github.com/barocss/barocss/issues/1386#issuecomment-6101227235). Original sole handoff6100663114 was updated in place; no duplicate handoff. Scoped implementation delivery is complete. Original305.2KiB build/types/16322 paired probe/ONE10-stage browser/SVG975+JSON1887/two physical uploads/ALL2GL/exact2callbacks/preDispose screenshot and all first preparation failures remain attributed to the immutable native range. Native SVG selected-interior maximum1 at frozen tolerance2 is not whole-frame parity, editable gradient SVG import or broader current Root acceptance.

NO new product build/types/probe/browser/SaveOpenPNG ran in this adoption audit. Current1254/674 acceptance remains UNRUN. Existing1392/1393/1394 natives remain complete/OPEN pending sole exact adoption; old1283-1285/ff6ce96 pending, deferred1032, original1296 aggregate FAILED/corrected1296/separate1304 PASS and all closed histories remain unchanged. Shared Render/kiosk dirt/root/lock untouched. No productpush/PR/npmrelease/install/fullproducer/performanceGC/contextloss/new permanent chat/model/cadence.

Fresh open-owned audit contains only completed1392/1393/1394, old completed1283/1284/1285, deferred1032 and Physics-owned776; no unimplemented ready owned Issue. Root continues bounded read-only source/roadmap/duplicate investigation for meaningful independent work. No new contract/Issue/code/runtime claim follows from an audit alone. Existing ready work takes priority when available; never redo completed natives or create unchanged waiting duplicates. Original automation ACTIVE10-minute cadence/target/fullhistory preserved; notify only material completion/failure/user action.

2026-10-11 LATEST THREE CONCURRENT NATIVES COMPLETE / #1392+#1393+#1394 OPEN UNADOPTED / #1386 PRESERVED:
## Sole handoff: three independent Canvas2D natives completed concurrently

Functional Wiki contract838ecc40 preceded direct1392/1393/1394. Freezeeb9da597 and allthreeclaims precededcode; Planner received onlynewnumbers/titles. RootplusTHREEfullworkers used disjoint managed source/hosts/types/probes/buildoutputs/browserports. Root reviewed code and approved drivers before navigation, inspected each required screenshot before terminal cleanup, checked native artifacts/receipts/blobs/hashes, and made sole commits. Shared dirtyRender/kiosk/root/lock unchanged.

ALL ONLYparent `b946e045bdbfbde73986bbf2fdad0440b69e26ed`. Each native is ONEcommit/ONEparent/clean named branch. Complete owned package/examples/rootfiles are present; othermodule sparse skips are per-worktree Git metadata/commonGitconfig unchanged.

| Issue | Native | Clean worktree | Owned / unowned / protectedSHA | Author |
| --- | --- | --- | --- | --- |
|1392|`56e94049fb88243b57250118b9ebbfcf8bf1b08d`|`/Users/user/.codex/worktrees/canvas2d-area-downsample/barocss`|16 /910 /322|https://github.com/barocss/barocss/issues/1392#issuecomment-6101136182|
|1393|`12f8d785ee3bdf86a96e74a0510a8c1c21f300c4`|`/Users/user/.codex/worktrees/canvas2d-convex-intersection/barocss`|15 /911 /322|https://github.com/barocss/barocss/issues/1393#issuecomment-6101136351|
|1394|`078e562a905bcec9858a001fcda0a24282085484`|`/Users/user/.codex/worktrees/canvas2d-browser-paragraph/barocss`|17 /909 /321|https://github.com/barocss/barocss/issues/1394#issuecomment-6101136542|

### #1392 coverage-area downsampling

downsampleImageAsset: exact integer footprint coverage/alpha-weighted encodedRGB/finalhalfup/shape+bothdims beforebudgets/copies/identityONEcopy includinghiddenRGB/shrinkalpha0RGBA0/no scratch. Input/outputeach1MiB/2MiB conservativeceiling; executedlargestnonidentity2096896 distinct fromequality. Node22affected308.9KiB/common+scopedactualsourcecompiledtypes FIRSTPASS; ONEpairedindependentmicrocell probe4208466channelchecks/each46smallwholecases59refusals/getter0/indexscan0/refusedtypedalloc0. Source/emitted fixedcases shared and32randomcorpora distinctsequential, explicitlydisclosed.
ONE11stageactual148SwiftShaderflowFIRSTPASS/physicalDownsample1/full4literalpurpleRGBA/actualsourcecopy+output mutation isolation/refusalsretention/ALL128000default-derived-moved-PNGframesmax0. Save933byteSHAa8e9db23f44cee4060bf6b22b20f11c4738b58c6376df64fd51d3c06f2dce710/mtime1791658180287790094FULLRETURN beforeSEPARATEphysicalchooser/upload1/freshALL4bytes-SpriteBack-context-crop-canonical/fullframe/helperOpen0/public8,0. ONEPNG1380SHAff77f4ee22c1d235205d154d1056e83b8e0408352656df65af767f89d6fc52a8/mtime1791658260532358616/publicdecodeall128000. RootpreDisposeimageinspected. ALL4GL textures1/2/2/1 EACHshader4program2buffer3VAO2FBO0deleteeq/nativeis0/error0/noLoss/exact3canvascallback identities3/3/0/scratch0x0/bitmap1closed/URLtimers2settled BEFOREpageclose;6trusted+late1/disabledrepeat/CPUafterDispose4canonicalexact. DOMcontrolsdisabled only, no allDOMlistenerremovalclaim. Runtimeerrors0/4warnings/browser-serverclosed/322source+driver662unchanged. No functionalfirstfailure; readonlyfreeze lookup retained.

### #1393 convex intersection

intersectConvexPolygons: copied3..32integer±4096 strictlyconvex-simple contours/eitherwinding/exactBigInt+reducedrational/propercrossing-containment-disjoint/contact-overlapUNSUPPORTED/512bit-2048visit-64outputguards/canonicalYdownclockwise-lexstart/Numberconversiononce/collapseguard. BOTHsourceIDs are caller-order operation provenance, notboundarylineage. Legacy709 unchanged. Sourceguardbounds notmanufacturedpublicoverflowrefusals.
Node22affected313.0KiB/finalstrictownedhost+sourcecompiledtypes; ONEpairedindependentedgeenumeration+rationalhull probe988checks/each58admitted22refused/legacy3outputs. Initialwrongcwd ownfiles/fourbuildTS/twohostannotation errorsretainedandfixedbeforebrowser. ONE8stageactual148SwiftShaderFIRSTPASS/physicalCompute1/fixed6rationalpoints/deepinteriorhalfplaneGPU-hit/refusalfull998400retained/Save2093SHA5e2912cb45a729d6d76a7eb05ea746513ec463eb032b76dcd21cf131a8a23f16/mtime1791658219340437306RETURN thenphysicalchooser/upload1/freshALLScene29operand+resultcommands-IDs-paint-geometry/full998400exact/helperOpen0/restoredright72 publicedit+recompute fixed5fractions/newpixel-hitstrip/Markerunchanged. Rootimagebeforeterminal. PNG0. ALL4GLtex0 EACHshader4program2buffer3VAO2FBO0create-deleteeq/native0/error0/noLoss/exact4canvascallback identities4/4/0/controlURLs0/5trusted+late1/disabledrepeat BEFOREclose. Favicon404ONEconsoleerror +4warnings retained; JS/rejection/nativeGL/assertionerrors0. Browser/serverclosed;322source+driveraa4unchanged.

### #1394 native grapheme paragraph

rasterizeBrowserParagraphText: originalwellformedUTF161..128/LFnonblankhardlines/allspacesandnativegraphemes preserved/max4lines/requirednativebasedirection+graphemebreakpolicy/maxWidth-lineAdvance/font-atlasId/optionalDPR+physicalalignment. ALLcompleteprefix candidates→greatestfit/nonmonotonic/cachemetrics<=512measures4draw/no fitfifthlineASSET_LIMITbeforeDraw/missingSegmenterbeforecanvas/paragraph-onlysurrogate-boundaryguard/onecopiedatlas1024x2561MiB/finally0x0. NativeIntl/Canvas ownssegmentation/shaping; old5modes/defaults preserved.
Firstbuild311.2PASS occurredbefore rootrequestedhardening; changed-sourceFINAL311.4PASS, common/scopedtypesFIRSTPASS. ONEpairedcontrolledCanvas/Segmenterprobe1260assertions/each13accepted83refusals/maxobserved506 vsguard512/no successfulrerun. ONE17stageactualMacChrome155.0.8059.39/system-ui24/DPR2/locale ko/rootreadablepreaccept-native-reference +initial/restoredHangul-CJK-decomposedé-familyglyphscreenshots, no tofu inthese fixtures/no fontcertificate. Original26-unittext width120ranges[0,9],[9,23],[24,26]/18nativeprefixmeasures3draws/ALL152736RGBA222x172; restoredSAMEtext240ranges[0,23],[24,26]/14measures2draws/ALL158592RGBA336x118. WHOLE737280initial/restored/PNGmax0tol2. Actual6typedrefusals scratchdraw/read0/candidate0/GLdraw0 whilehostdiagnosticreads retained. DirectRTL8-unitمرحباA1 ALL35360nativebytes/ranges/bounds equal; no extra renderer/file.
ONEgenuineJSON204697SHAd93af7bb1c35578a173670964d24c2eebfa626cfa570240d80e95b1acad982a6/mtime1791658469934869638FULLRETURN thenphysicalchooser/upload1/freshalloriginaltext-UTF16layout-RGBA-IDscontext/canonical/fullframe/nohelperfontSegmenterOnOpen/profileNULL. Restoredpublicreflow+setLayout; ONEPNG15938SHAdea625f725fbcc3f5d0c3f6883c0bdd8ed01a5227f1d57b09b3ba334907bf8ce/mtime1791658634586482001/publicdecodeall737280. ALL5GLtexture1 EACHshader4program2buffer3VAO2FBO0create-deleteeq/native0/error0/noLoss/exact4callback identities4/4/0/ALL12private2D0x0/bitmap1closed/URL2revoked/6trusted+late1 BEFOREpageclose;disabledrepeat. Intentionalhosttypederrors6 separateJS/nativeerrors0/fourwarnings. PostruntimePASS offlineensure_asciiFalse unpaired-surrogate draft collector error retained/reparsedJSONescapes/no replay. Browser/serverclosed;321source+driver28cunchanged.

### Serial adoption and preserved limits

Root proof/tmp/c2d{1392,1393,1394}-native-proof.json; allownedbase-native-workingblobs/910-911-909unownedbaseline and591priorproof each retained. Independentpeer offline1392/1394 checks119/128 add NOproductruntime; root1393raw/fixedgeometry/lifetime review is independent. Source/host/config/docs and approveddrivers unchanged from rootGO; ignoredemitted outputs frozenbyowners, no all-emittedhashcertificate. No acceptedreplay/duplicateSaveOpenPNG/excludedcontexts/currentRoot1254_674 qualification.
Sole Integration adopts each exactnative once and preserves FULLcurrentparent index/README plusexact additive suffixes. Each is independent onb946; no siblingnative dependency or assumed native ancestry forpatchadoption. Actualtopology/allbase-finalblobs/currentadoptedancestry/retainedcleanproof decide scopedownerclosure. All3Issues OPEN pendingexactadoption;1386nativecompletepending unchanged. Priorclosed1370/1371/1372 andotheradoptions/original1296aggregateFAILED/corrected1296/separate1304PASS/pending1283-1285-ff6ce96/deferred1032/cleanuprefs intact. No productpush/PR/npmrelease/install/fullproducer/performanceGC/contextloss/newpermanentchat/model/automationcadence change.

Sole handoff [6101146717](https://github.com/barocss/barocss/issues/674#issuecomment-6101146717). Author1392 [6101136182](https://github.com/barocss/barocss/issues/1392#issuecomment-6101136182),1393 [6101136351](https://github.com/barocss/barocss/issues/1393#issuecomment-6101136351),1394 [6101136542](https://github.com/barocss/barocss/issues/1394#issuecomment-6101136542).

Next existingreadyowned first; do not redo any completednative or wait for currentintegratedUI merelybecauseIssueOPEN. If none, inspect meaningful actualsource/roadmap gaps andallstateduplicates, WikiBEFOREnewIssue/parent-ownership-claimsBEFOREcode andimplementindependenttasksconcurrently. No unchangedwaitingduplicates. Original automationACTIVE10-minute cadence/target/fullhistory preserved; notifyonlymaterialcompletion/failure/useraction.

## #1392 C2D118 + #1393 C2D119 + #1394 C2D120 author freeze BEFORE code (2026-10-11 KST)

No existing unimplemented ready owned Issue was found. Functional three contracts838ecc40ac6c9b57ad87ed2079aaa0ba93a188da preceded these direct Issues. Planner received ONLY new numbers/titles1392/1393/1394. ExactlyadoptedparentALLb946e045bdbfbde73986bbf2fdad0440b69e26ed; prior1370/1371/1372 exactadoptions alreadyclosed,1386native8869c4fb stayscomplete/unadopted/unchanged and is not a runtime prerequisite. Shared Integration Render/kiosk dirt is untouched. Root+THREE transient FULL execution workers use distinct source/host/evidence/worktrees/builds/browserports; each owns its complete native scope. Root reviews source/probe/driver, inspects actual screenshot BEFOREterminal, independently verifiesblobs/hashes/receipts and makes the sole commit/handoff.

- #1392: cleanmanaged `/Users/user/.codex/worktrees/canvas2d-area-downsample/barocss`, branch `codex/canvas2d-1392`, EXACT16owned paths;915baselineCanvas+exampleblobs/318initialsource-host-configSHA. Complete module/examples remain checked out; othermodule skips are per-worktree metadata only/commonGitconfigunchanged. Baseline `/tmp/c2d1392-before.json`.
- #1393: cleanmanaged `/Users/user/.codex/worktrees/canvas2d-convex-intersection/barocss`, branch `codex/canvas2d-1393`, EXACT15owned paths;915baselineCanvas+exampleblobs/318initialsource-host-configSHA. Complete module/examples remain checked out; othermodule skips are per-worktree metadata only/commonGitconfigunchanged. Baseline `/tmp/c2d1393-before.json`.
- #1394: cleanmanaged `/Users/user/.codex/worktrees/canvas2d-browser-paragraph/barocss`, branch `codex/canvas2d-1394`, EXACT17owned paths;915baselineCanvas+exampleblobs/318initialsource-host-configSHA. Complete module/examples remain checked out; othermodule skips are per-worktree metadata only/commonGitconfigunchanged. Baseline `/tmp/c2d1394-before.json`.

### Frozen names and actual flows

#1392: downsampleImageAsset inimage-downsample.ts/requiredwidth-heightwithininput/currentasset1MiB preflight/copy+output2MiBceiling/identityONEcopyexacthiddenRGB/shrinkintegercoverage-alphaweightedencodedRGB/finalhalfup/no scratch. Largestnonidentity4096x64→4095x64 has2096896bytes, not claimedexact2MiB. Existing sampling?area=1/fixed4x2BlueRedRedBlue→1x1literal[128,0,128,255]/100x80DPR2/back200x160/explicit40x30at20,20/whole128000frame/refusals/copies/ONEgenuineSavefullRETURN→separatephysicalchooserupload1/freshALL4bytes-currentScene29-IDs-context-crop/file/restore8,0/ONEPNGpublicdecodewholeframe/screenshotBEFOREDispose/allGL+exactcallbackidentities/native0/disabled-late-repeat/CPUafterDispose. Ownbrowserc2d1392/server31392/build-dist onlythisWT.

#1393: intersectConvexPolygons(newconvex-intersection.ts) reusesPolygonContour/PolygonBooleanResult/operationintersection/[]orONEfixedResultContour1/outer/sourceIds BOTHcallerIDs callerorder asOPERATIONprovenance, notboundary-edge lineage. Exactplain3..32pointinteger±4096 IDs64/eitherwinding/strictsimple+convex/getter0; contacts/overlap UNSUPPORTED_FEATURE, propercrossings/strictcontainment/disjoint admitted. Fullcopy beforegeometry; exactBigInt normalizedrational/canonicalpositivearea(ClockwiseYdown)/lexicographicstart/no duplicatecollinear/outputNumberonce. Maximum64output/1024interoperandtests/2048clipvisits; every numerator/denominator intermediate512bitceiling includingrawproducts, normalizedafteroperations. No manufactured valid bit-overflow refusal claim; serializedbinary64 is notrendererFloat32/CADexact. Existingboolean-v5.html/mjs?convex=1, logical260x240DPR2/full998400; fixeddiamond[(40,80),(80,40),(120,80),(80,120)] andtriangle[(65,51),(155,57),(65,141)] independentlyexpectedfractions; restoredrightx65→72 givessecondfixedrationaloracle. Bothoperands authoredasScene29Pathcommands/stroke; blueResult/greenMarker; oneCompute/refusalretained/ONEgenuineScene29SaveRETURN→physicalupload1/freshALLcommands-paints-IDs-fullframe/helperOpen0/publicrestoredsourceedit+recompute/physicalpointers/screenshot-beforeDispose/all4GLtex0/exact4callbacks/native0. PNG0 required/run. Existing709 resultfile/default/API unchanged. Ownbrowserc2d1393/server31393/WT-dist.

#1394: rasterizeBrowserParagraphText/BrowserParagraphTextOptions-Raster; requireddirectionltr|rtl,breakPolicygrapheme,maxWidth,lineAdvance,font,atlasId,text/optionalDPR1andphysicallineAlignleft|center|right. UTF16wellformed1..128/LFhardlines<=4eachnonblank/no otherC0-DEL-C1-U2028-U2029/keepallspaces+clusters/no normalization. NativeIntl.Segmenter('und',grapheme) actualresolvedlocale; missingfacilityUNSUPPORTED_FEATUREbeforecanvas; noUAX14/ownedshaping/BiDi-conformance/caretclaim. ALLremainingprefixcandidates→greatestfit/cachedmetrics/no monotonicassumption/max512measure4draw/>4line-nofitASSET_LIMITbeforeDraw. OriginalUTF16rangesexcludeonlyhardLF; whitespace-onlySOFTline allowed/preserved/counts4. Whole-labelquad/originaltext/currentfiniteink-outwardpadding2-DPRceil-1024x256-1MiB/finally0x0 preserved. NativeCanvasdirection usedmeasure+draw. Existingolddefaults/shapes/errors/unicode-singleline/ASCIILF-wrapped-ellipsis stayfixed. No Scene/documentpolicy fields.
Actualexistingbrowser-textlogical320x144DPR2/back640x288/newParagraphprofile24pxsystem-ui/width120/lineAdvance30/ltr/left/exact26-unit'설계 圖面 é 👩‍👩‍👧‍👦 A1\n국제'. RetainedMacChrome155 setup is reverifiedcurrentversion/fontprofile beforeflow, nofontdownload/namedfacecertificate. Independentnativefullcandidate/grapheme/range/metrics/RGBA/reference visualHangul-CJK-combining-familyemoji MUSTreadable/nottofu beforefirstacceptedparagraph. ONEacceptedParagraph/actualearlyrefusals and nofit/fifthline retaincorrectivedraft/canonical/fullframe/ONE SavefullyRETURN→separatephysicalchooserupload1/freshoriginal26UTF16+ALLRGBA/layout-IDs-context-fullframe/nohelperfontSegmenterOnOpen/profileNULL. RestoredpublicSAMEtext reflowwidth240+setLayout andsecondreadablescreenshot, ONEPNGpublicdecodewhole737280frameoracle±2. Samepage directpublicRTL'مرحبا A1'/width160 comparednativeRTLfullRGBA/metrics/range; no extra renderer/file. No extraRTLpreview was approved: keep it a direct facility witness unless actualnative reference itself is briefly inspected thenreset0x0. Rootbothscreenshots beforefinalDispose/allGL+exactcallbacks/ALL2DbitmapsURLs closed; no acceptedreplay/source-driveredit. Ownbrowserc2d1394/server31394/WT-dist.

### Exact owned paths

#### #1392

- packages/barocss-canvas2d/src/image-downsample.ts
- packages/barocss-canvas2d/src/index.ts
- packages/barocss-canvas2d/README.md
- packages/barocss-canvas2d/consumer/README.md
- packages/barocss-canvas2d/consumer/sprite-sampling.html
- packages/barocss-canvas2d/consumer/sprite-sampling.mjs
- packages/barocss-canvas2d/consumer/image-downsample-types.ts
- packages/barocss-canvas2d/consumer/tsconfig.image-downsample.json
- packages/barocss-canvas2d/consumer/evidence/image-downsample/probe.mjs
- packages/barocss-canvas2d/consumer/evidence/image-downsample/focused.json
- packages/barocss-canvas2d/consumer/evidence/image-downsample/browser-flow.js
- packages/barocss-canvas2d/consumer/evidence/image-downsample/browser-observations.json
- packages/barocss-canvas2d/consumer/evidence/image-downsample/saved-document.json
- packages/barocss-canvas2d/consumer/evidence/image-downsample/exported.png
- packages/barocss-canvas2d/consumer/evidence/image-downsample/screenshot.png
- packages/barocss-canvas2d/consumer/evidence/image-downsample/observation.md

#### #1393

- packages/barocss-canvas2d/src/convex-intersection.ts
- packages/barocss-canvas2d/src/index.ts
- packages/barocss-canvas2d/README.md
- examples/canvas2d-scene/boolean-v5.html
- examples/canvas2d-scene/boolean-v5.mjs
- examples/canvas2d-scene/convex-intersection-README.md
- examples/canvas2d-scene/convex-intersection-types.ts
- examples/canvas2d-scene/tsconfig.convex-intersection.json
- examples/canvas2d-scene/evidence/convex-intersection/probe.mjs
- examples/canvas2d-scene/evidence/convex-intersection/focused.json
- examples/canvas2d-scene/evidence/convex-intersection/browser-flow.js
- examples/canvas2d-scene/evidence/convex-intersection/browser-observations.json
- examples/canvas2d-scene/evidence/convex-intersection/saved-document.json
- examples/canvas2d-scene/evidence/convex-intersection/screenshot.png
- examples/canvas2d-scene/evidence/convex-intersection/observation.md

#### #1394

- packages/barocss-canvas2d/src/browser-text.ts
- packages/barocss-canvas2d/src/index.ts
- packages/barocss-canvas2d/README.md
- packages/barocss-canvas2d/consumer/README.md
- packages/barocss-canvas2d/consumer/browser-text.html
- packages/barocss-canvas2d/consumer/browser-text.mjs
- packages/barocss-canvas2d/consumer/browser-paragraph-types.ts
- packages/barocss-canvas2d/consumer/tsconfig.browser-paragraph.json
- packages/barocss-canvas2d/consumer/evidence/browser-paragraph/probe.mjs
- packages/barocss-canvas2d/consumer/evidence/browser-paragraph/focused.json
- packages/barocss-canvas2d/consumer/evidence/browser-paragraph/browser-flow.js
- packages/barocss-canvas2d/consumer/evidence/browser-paragraph/browser-observations.json
- packages/barocss-canvas2d/consumer/evidence/browser-paragraph/saved-document.json
- packages/barocss-canvas2d/consumer/evidence/browser-paragraph/exported.png
- packages/barocss-canvas2d/consumer/evidence/browser-paragraph/screenshot.png
- packages/barocss-canvas2d/consumer/evidence/browser-paragraph/restored-screenshot.png
- packages/barocss-canvas2d/consumer/evidence/browser-paragraph/observation.md

All other package/example/root/lock paths remainunchanged. ONE affectedNode22build/scopedactualsource+compiledtypes/ONEpairedfocusedprobe each, no fullproducer/packed/installation/performanceGC/contextlosscampaign/productpushPRnpmrelease. Keepallfirstfailurelogs/resources/sourceguards and originalnative proof; nativecomplete staysOPENpendingexactIntegrationadoption; currentRoot1254/674UNRUN. Notifyonlymaterialcompletion/failure/useraction; no newpermanentchat/model/cadence.

## Three independent Canvas2D continuation contracts BEFORE Issues/code (2026-10-11 KST)

Existing open owned audit found no unimplemented ready slice; completed1386 stays immutable. Current adopted sourceb946e045bdbfbde73986bbf2fdad0440b69e26ed has no Canvas delta since9d8cb20e except already verified1371/1372 providers. All-state duplicate checks found no matching area-downsample/convex-intersection/grapheme-paragraph contract. These new library capabilities are disjoint and may be implemented concurrently by root plus THREE transient full workers in separate managed worktrees/builds/browserports. Publication precedes direct Issues; exact owner branches/paths/baselines and claims follow BEFORE any code. Native completion, actual adoption and broaderRoot1254/674 remain separate.

Actual free disk907MiB was smaller than three full379.5MiB checkouts. Root uses three new managed worktrees with per-worktree sparse checkout of the COMPLETE Canvas2D package/examples plus root files; existing worktreeConfig was alreadyenabled, commonGitconfig and shared dirtysource stay exact. This changes fresh checkout metadata only, not product/root/lock or historical native checkouts. Each worktree uses existing ignoredruntime links, noinstall.

### C2D118 — Coverage-area downsampling

# Private coverage-area downsampling plan — no implementation

## Exact16 owned package paths

All paths below have prefix `packages/barocss-canvas2d/`.

1. src/image-downsample.ts
2. src/index.ts
3. README.md
4. consumer/README.md
5. consumer/sprite-sampling.html
6. consumer/sprite-sampling.mjs
7. consumer/image-downsample-types.ts
8. consumer/tsconfig.image-downsample.json
9. consumer/evidence/image-downsample/probe.mjs
10. consumer/evidence/image-downsample/focused.json
11. consumer/evidence/image-downsample/browser-flow.js
12. consumer/evidence/image-downsample/browser-observations.json
13. consumer/evidence/image-downsample/saved-document.json
14. consumer/evidence/image-downsample/exported.png
15. consumer/evidence/image-downsample/screenshot.png
16. consumer/evidence/image-downsample/observation.md

No image-resize/schema/renderer/display-tree/document/Scene/shared root/lock changes. Library export and both README sections are additive suffixes. Preserve every prior sampling/extrude/retention proof. Runtime/build outputs remain ignored; no install.

## Required public API and admission

`downsampleImageAsset(asset: ImageAssetInput, width: number, height: number): ImageAssetInput`, synchronous, required dimensions, no options/mode/alias/default.

Validate the complete asset shape and BOTH requested dimensions before any budget test or typed copy. Ordinary Object.prototype/null-prototype asset only; exactly three enumerable own data fields width/height/pixels; source dimensions integers1..4096; reject -0. Exact ordinary Uint8Array.prototype pixels, nonshared exact RGBA8 extent; check only own overrides buffer/byteLength/byteOffset/length. No indexed pixel key scan or unrelated iterator/getter evaluation. Required output dimensions must be integer1..source.width/height, no -0, no enlargement. Malformed shape/metadata/extent/dimensions or enlargement: INVALID_ASSET. Once all shape/dimension admission passes, source or output>1MiB: ASSET_LIMIT. All refused preflight cases getter0/typedalloc0. Existing resize semantics/error precedence stay unchanged.

One owned source copy and one output RGBA Uint8Array at most; each1MiB, combined≤2097152 bytes. Identity(width==source.width AND height==source.height) returns the independent source copy directly, with exact hiddenRGB and ONEtypedcopy. No pixel scratch, DOM, GPU, async work, registration or persistent global state.

## Exact shrinking algorithm

For source(sw,sh), target(dw,dh), target cell(x,y):

- Horizontal footprint in integer units is [x*sw,(x+1)*sw]; source column sx covers [sx*dw,(sx+1)*dw]. wx is their nonnegative overlap length. Vertical wy uses y*sh and sy*dh analogously.
- Weight=wx*wy. Every full target footprint has totalWeight=sw*sh.
- Sum A=ΣsourceAlpha*weight. Sum C=ΣsourceChannel*sourceAlpha*weight for each encoded8-bit RGB channel.
- Output alpha=floor((2*A+totalWeight)/(2*totalWeight)). If rounded alpha==0, all output RGBA bytes are0.
- Otherwise each RGB=floor((2*C+A)/(2*A)), rounding only once after the entire footprint; no intermediate pass quantization. Source alpha0 hiddenRGB contributes no color during shrinking.

Scalar Number arithmetic is exact: sourcePixels≤262144, largest C≤65025*262144<2^35 and doubled numerators<2^36. Only nonzero overlaps are visited. The source/target grid intersection count≤(sw+dw-1)*(sh+dh-1)<4*sourcePixels. No floating boundary drift, separable scratch, gamma conversion or quality/performance claim. Identity is explicitly exact-byte copying, unlike shrinking zero-alpha normalization.

## Independent bounded probe

ONE paired source-bundle/emitted-root run, after ONE affected build. Independent BigInt oracle intersects source/target rational rectangles or integrates expanded common-coordinate cells; it must not mirror the provider loop. Whole output bytes, fixed noninteger3→2/5→3 footprints, two-axis/thin/asymmetric shapes, alpha0/1/127/128/255, half ties, source-copy independence, identity exacthiddenRGB, supplementary constant/opaque-energy witnesses, and deterministic bounded random cases. Full metadata/accessor/dimension/extent/enlargement/oversize refusals getter0/typedalloc0/no indexedkeyscan. Measure exact1MiB source/output identityONEcopy and maximum2MiB nonidentity source/output payload using an admitted shrinking shape; output cannot independently exceed input when enlargement is forbidden, so do not fabricate such a case. Record real first setup/probe/type failures; no successful rerun.

Note: exact2MiB nonidentity cannot occur under monotone strictly smaller pixel count and source≤1MiB; the2MiB ceiling is the conservative upper bound, not an equality witness. Measure the largest attainable nonidentity shape (e.g.4096×64→4095×64 gives1048576+1048320=2096896 typedbytes). This mathematical distinction must stay honest in acceptance evidence.

## Existing consumer and ONE actual flow

Use existing sprite-sampling.html/mjs with explicit ?area=1 mode and an inline4×2 fixture. Default mode, Nearest/Linear/Invalid/Extrude controls and original proof remain unchanged; old successful flows are not replayed.

The area-mode Atlas has two literal rows Blue,Red,Red,Blue, every cell opaque. Source bytes32; original Sprite at20,20, logical40×30/anchor0/full4×2 crop/nearest. Original Back remains yellow10,10/70×60, SamplingConsumer logical100×80/DPR2/backing200×160. ONE Downsample to1×1 gives exact owned [128,0,128,255]. Public copied tree sets newimageID Downsampled/full1×1 crop and explicit same40×30 geometry. Prepare before clone/canvas/admission; admit new renderer with original Atlas and Downsampled before swap. Host cache uses separate renderer-owned snapshots so mutation of actual helper-return pixels cannot alter registration or postDispose canonicalserialization. Increment successful preparation only after admission.

Freeze helper/source/host/types/probe and browser driver; root review/hash GO precedes acceptance. One page only:

1. Default area fixture observation; ONE physical Downsample click; all4 output bytes/oldsource32/current IDs/fullcrop/geometry, candidate identities and oldrenderer disposal. One actual returned-helper mutation isolation check. Independent whole128000 premultiplied frame and deep hit samples from literal purple Sprite/yellow Back/transparent remainder. Real canvas pointers.
2. Getter/malformed/extents/enlargement/validoversize preflight through the actual host wrapper: getter0/typedalloc0/newcanvas0/candidate0/drawread0 before diagnostic observations. Complete stable scene/frame/assets/hits/canonical/identities retained.
3. ONE genuine JSON Save fully returned before a SEPARATE physical chooser/ONEupload. Actual native download file mtime/SHA/canonical bytes. Fresh canvas/tree/renderer, Scene29/context/BackSprite IDs/fullcrop/ALL4 and document intent exact; no downsample preparation on Open. Restore missing host Atlas without replacing the loaded referenced Downsampled.
4. Restored public position8,0. Whole128000 moved-frame oracle and physical pointer routes. ONE native PNG export; public decode and independent whole128000 premultiplied RGBA≤2; decoder scratch/bitmap cleanup. Screenshot returned and inspected before Dispose.
5. API Dispose before page closure, every actual GL context tracked before imports: default/Downsample/Open/PNG, textures1/2/2/1, native created/deleted equality/is*live0/error0/no loss. Exact three pointer callback target/function/capture ledgers ADD3/REMOVE3/active0. Late real pointer, disabled controls, repeated Dispose, owned CPU downsample/canonical afterDispose. Close own browser/server. Preserve all first errors/logs; no accepted replay/source or driver edits after acceptance.

No general minification/mipmap chain/GPU filtering/seam/gamma/perceptual-quality/device/contextloss/pack/install/release claim. Save stores prepared resource bytes/current scene, not the downsampling recipe. Ready for Wiki-first author contract/claim; no product code/build/probe/browser/Issue/Wiki work has run.


### C2D119 — Convex non-orthogonal intersection

# Proposed bounded convex intersection native contract (private; no product work)

## Public API and provenance

New src/convex-intersection.ts exports intersectConvexPolygons(left: PolygonContour, right: PolygonContour): PolygonBooleanResult. Existing exported PolygonContour/PolygonBooleanResult are reused from boolean.ts. Result operation is intersection; inputIds left/right each have their single caller ID. contours is [] or one {id:'ResultContour1',orientation:'outer',sourceIds:[left.id,right.id],points}. sourceIds is ordered operation provenance, never a boundary-edge lineage claim. ResultContour1 is a fixed result-record ID, not automatic reservation of IDs in a caller Scene. Caller owns display ID admission. The existing booleanOrthogonalPolygons body/result/errors remain unchanged.

Inputs are exact ordinary enumerable own-data records {id,points}; ASCII IDs follow existing1..64 grammar and are unique across operands. points is a dense ordinary Array with3..32 own indexed data points, built-in length, no extras/symbols/accessors. Each exact ordinary point has integer x/y in[-4096,4096], no negative zero, no getters/foreign prototypes. Fully inspect/copy BOTH arguments before geometry calculations. Malformed/unsupported data uses UNSUPPORTED_FEATURE; valid budget excess uses SCENE_LIMIT. Point-count min failure is malformed; max failure is budget. Either winding is accepted. Reject repeated vertices, zero edges, zero area, collinear vertices, nonsimple and non-strictly-convex rings. Every input must be checked for simplicity, not inferred solely from adjacent-turn signs (self-crossing stars can have equal turn signs).

Before clipping, inspect all interoperand edge pairs with exact BigInt orientations. Any endpoint on another segment, vertex contact or collinear overlap refuses; proper crossings, strict containment, and strictly disjoint input are admitted. Parallel disjoint edges are allowed. BigInt/normalized rational intersections avoid intermediate binary64 classification. Rational points use positive reduced denominators. Final canonical output has positive shoelace area (clockwise in Y-down), lexicographic x then y start, and no repeated/collinear consecutive output vertices. Empty or zero-area intersection produces[] only if no forbidden contact was admitted. Convert each exact rational coordinate to finite Number once at output; renderer Float32/source/CAD exact-coordinate equality is not claimed. Preserve rational ordering and fail unsupported if conversion collapses distinct vertices or invalidates the promised strictly-convex output.

Bounds:32vertices per operand/64 aggregate; <=1024 interoperand edge-pair tests; each ring <=496 nonadjacent pair candidate checks; clip work<=2048 point-halfplane visits and output<=64vertices; normalized rational arithmetic derives from bounded original edge intersections and must carry an explicit intermediate numerator/denominator bit ceiling (512bits). Count visits before each clip point visit; fail SCENE_LIMIT before retaining an excess intermediate polygon. No DOM/GPU/fetch/importer/schema/renderer/path flattening/native resources.

## Fixed native fixture and independent oracle

Explicit existing boolean-v5.html?convex=1 mode; old default remains. Logical260x240, DPR2/backing520x480, identity view:998400 GL frame bytes. Back white. Source paths IDs LeftOperand and RightOperand are stroke-only M/L/Z, identity transforms, layer1/2. ResultContour1 is opaque[0,128/255,1,1] layer3. Marker is unrelated green20x20 rect at180,80/layer4. All node IDs/order/paints/transforms remain explicit. Input IDs equal source path IDs; source contours are reconstructed from their copied M/L/Z data after Open, no hidden private field or extra document envelope.

Left: [(40,80),(80,40),(120,80),(80,120)].
Right: [(65,51),(155,57),(65,141)].
Initial canonical exact rational result (x,y):
[(65,55),(275/4,205/4),(650/7,370/7),(120,80),(80,120),(65,105)].
The fractions are independently derived from diamond x+y=120 / y=x-40 and right upper y=x/15+140/3. Compare helper Number output with those rational values, not a production clipping oracle. Evaluate independent exact input-halfplanes for selected points.

Restored edit changes Right to[(72,51),(155,57),(72,141)], preserving left+Marker. New exact rational result:
[(72,51),(7121/77,4041/77),(120,80),(80,120),(72,112)].

Selected interiors: (85,80) and(100,80) blue/result; (68,80) initially blue/result then restored edit white/Back; (50,80),(145,80),(20,20) white/Back; Marker(190,90) green/Marker. Sample device pixel centres away from edges; fixedtol2. Source strokes must stay far from declared samples. Refusal draft Right[(80,40),(155,57),(65,141)] touches an original left vertex and returns UNSUPPORTED_FEATURE; prior complete scene/frame/canonical/IDs/geometry/renderer/canvas and corrective draft remain.

## ONE actual flow and lifetimes

Initial sources/Marker with no result/helper invocation -> ONE public intersection Compute and fresh copied tree/renderer admission before swap -> trusted result/Back/Marker pointers -> one real contact refusal and retained full998400 frame -> genuine v1Scene29 Save once, phase fully RETURNED/native completed download exactbytes/freshmtime -> separate physical chooser/upload1 -> fresh complete originalScene29 commands/IDs/order/paints/transforms/assets[]+every998400 frame byte; NO helper recomputation on Open -> explicit restored operand edit + public recomputation and fresh candidate admission -> independent new rational geometry and changed region pixel/hit, original left+Marker unchanged -> restored trusted result/Back pointers -> screenshot -> Dispose/repeat/late pointer/disabledcontrols. No PNG route is present in the existing Boolean host; choose PNG0 for this contract.

Expected4 actual GL contexts: initial, calculated, freshOpen, restored recalculation; texture0 each. Include every actual failure context if any. Each successful canvas gets one native pointerdown handler: exact callback/target/capture identities ADD4/REMOVE4/active0 before pageclose; five accepted clicks plus late1 planned. All shaders/programs/buffers/VAOs/textures/FBOs/native is* counts/error/context-loss and host-bound controls/file listeners/URLs must be recorded before closure. Existing public setPath and createDisplayTreeFromScene are used; no acceptance/state commit before candidate updateScene/render success. Host file entry/await disposal guards and listener removal prevent late adoption. CPU result/provenance remains copied after disposal.

## Proposed exact15 paths

Prefix packages/barocss-canvas2d/: src/convex-intersection.ts; src/index.ts; README.md.
Prefix examples/canvas2d-scene/: boolean-v5.html; boolean-v5.mjs; convex-intersection-README.md; convex-intersection-types.ts; tsconfig.convex-intersection.json; evidence/convex-intersection/{probe.mjs,focused.json,browser-flow.js,browser-observations.json,saved-document.json,screenshot.png,observation.md}.

Independent source review is private; no unused PNG/eighth evidence file. Source/type/build/host/default wrappers must stay within frozen paths. schema/renderer/boolean.ts/history/importer/manifest/root/lock and original709 evidence are unchanged.

Readiness: public polygon builder/path handles/Scene29/tree reconstruction/document/renderer available at auditedIntegration b946e045. No dependency on unadopted1386 native SVG. Root owns Wiki/Issue/freeze/exactparent/claims/solecommit/handoff; this plan creates no issue and runs no code. One Node22 affected build, strict actualhost-source and emitted public types, one paired source/emitted independent rational geometry/refusal/copy probe, then root source/driver GO before sole browser flow. Preserve first failures, source/driver freeze, all native contexts and separate runtime/native/integrated status.


### C2D120 — Grapheme-safe browser paragraph

# Private Stage D paragraph plan — before Issue/author freeze

Functional contract published before Issue/code. No implementation or runtime acceptance yet. Source audited at adopted `b946e045bdbfbde73986bbf2fdad0440b69e26ed`. Root publishes the final contract/Issue and author freeze before implementation.

## Required public interface

Add `rasterizeBrowserParagraphText(options: BrowserParagraphTextOptions): BrowserParagraphTextRaster`.
Options require `text`, `font`, `atlasId`, `maxWidth`, `lineAdvance`, `direction: 'ltr'|'rtl'`, `breakPolicy: 'grapheme'`; optional existing `dpr` (default1), `lineAlign` (left/center/right, defaultleft). Alignment remains physical advance-box alignment. Direction selects the native Canvas base paragraph direction; it does not promise a library-owned bidi engine or visual caret mapping.

Result extends existing whole-label BrowserTextRaster with `maxWidth`, `lineAdvance`, `lineAlign`, `direction`, `breakPolicy`, `segmenterLocale`, and `lines: BrowserMultilineTextLine[]`. Preserve exact original text in `layout.text`; one complete atlas/one glyph quad/range0..original.length. Line ranges are original UTF16 offsets, excluding hard LF only. Derived soft lines do not replace the semantic original with inserted LF.

## Admission and algorithm

Require ordinary enumerable own data options; reject unknown/symbol/hidden/accessor fields without getter reads. Text is well-formed UTF16 length1..128, at most4 LF hard lines, each hard line has non-whitespace content. LF is the only permitted C0 control. Reject other C0, DEL/C1, U+2028/U+2029 and unpaired surrogates BEFORE segmentation or canvas allocation. Preserve every other original space/scalar/cluster; no trim, normalization or case conversion. Existing font declaration<=256/DPR1..4/atlasID/finite coordinates<=1e6 apply.

Use native `Intl.Segmenter('und',{granularity:'grapheme'})`; record actual resolved locale. Missing Segmenter/native browser APIs =>UNSUPPORTED_FEATURE beforecanvas. A cluster is indivisible; this explicit cluster-wrap policy is not CSS/UAX14 linguistic line breaking. Each hard line is segmented with original UTF16 offsets. Each output line measures ALL complete remaining prefixes ending at cluster boundaries, selects the greatest fitting end index, and caches chosen TextMetrics. Never assume width monotonicity or early-refuse the first cluster before checking longer prefixes. No fitting prefix or need>4 output lines =>ASSET_LIMIT BEFORE drawing. At most512 complete candidate measurements and4 fillText calls. Preserve spaces even if this yields a whitespace-only SOFT line; it counts toward4. Hard lines remain nonblank. The whole paragraph must produce ink. Root should retain this explicit soft-space rule when publishing.

Reuse the private browser-text raster pipeline with a new explicit input mode; retain all old helper defaults, options, errors and return shapes. Use direction during both measure and draw; configure font/alphabetic baseline/spacing consistently before and after backing resize. Existing finite ink/baseline checks, outward rounding/padding2, DPRceil,1024x256/1MiB copiedRGBA and finally scratch0x0 remain. Do not save font/policy/direction/segmentation/reflow metadata in Scene/document. Cold Open restores bytes and semantic ranges, with preparation profile unknown until explicit current-profile reflow.

## Exact proposed17 package paths

1. src/browser-text.ts
2. src/index.ts
3. README.md
4. consumer/README.md
5. consumer/browser-text.html
6. consumer/browser-text.mjs
7. consumer/browser-paragraph-types.ts
8. consumer/tsconfig.browser-paragraph.json
9. consumer/evidence/browser-paragraph/probe.mjs
10. consumer/evidence/browser-paragraph/focused.json
11. consumer/evidence/browser-paragraph/browser-flow.js
12. consumer/evidence/browser-paragraph/browser-observations.json
13. consumer/evidence/browser-paragraph/saved-document.json
14. consumer/evidence/browser-paragraph/exported.png
15. consumer/evidence/browser-paragraph/screenshot.png
16. consumer/evidence/browser-paragraph/restored-screenshot.png
17. consumer/evidence/browser-paragraph/observation.md

Prefix all paths with packages/barocss-canvas2d/. No schema/tree/renderer/Scene/document/manifest/root/lock delta and no new example.

## Retained actual1355 platform setup

Retained consumer/evidence/unicode-text/observation.md and browser-observations.json identify installed Chrome155.0.8059.39, Darwin24.6.0/arm64 macOS, ANGLE SwiftShader WebGL2,24px system-ui/DPR2, native AppleSDGothicNeo/Hiragino Sans GB availability, no matched-face claim. Prior readable glyph proof is ONLY `설계 圖面 A1` and restored `수정 圖面 C3`, not combining/ZWJ/Arabic coverage.

Retained `/tmp/c2d1355-browser.json`: executable `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`, headless, args `--use-gl=angle`, `--use-angle=swiftshader`, `--enable-unsafe-swiftshader`; viewport1100x850,deviceScaleFactor2. Reverify actual executable version/locale during the future approved flow; retained data is not a current-version guarantee. Instrument actual document.fonts.load, not an assumed FontFaceSet global. Font readiness, widths and alpha do not certify intended glyph coverage. An independent native-reference bitmap/visual coverage check BEFORE first accepted paragraph must inspect Hangul, CJK, decomposed accent and family emoji; tofu cannot pass. No downloaded/registered fonts or silent fallback profile claim.

## ONE meaningful flow proposal

Reuse current browser-text host: logical320x144,DPR2/backing640x288, Back32-40-56-255, Label24,40. Preserve existing ordinary bootstrap and oldcontrols/proof. New Paragraph uses exact `설계 圖面 e\u0301 👩‍👩‍👧‍👦 A1\n국제` (26 UTF16 units),24px system-ui,DPR2,directionltr,breakPolicygrapheme,lineAdvance30,maxWidth120,lineAlignleft. Native reference derives actual boundaries/line selection/metrics/ink/fullRGBA independently before accepted operation; no guessed line count. Width120 should force meaningful soft wrapping while LF produces a separate hard line; all26 units/range, combining6..8 and family9..20 must remain unbroken.<=4 lines/assetcap is required; any pre-acceptance profile correction must preserve the first reference record and be frozen before first acceptance.

One accepted Paragraph, independent complete-prefix selection/fullRGBA/line ranges, readable initial screenshot, whole737280 premultiplied frame/hits/pointers. Same-page direct public RTL witness `مرحبا A1`,directionrtl,maxWidth160/lineAdvance30, compared to an independent native RTL reference for wholeRGBA/metrics/range0..8; no second renderer adoption or file replay. Record native direction/bounds and semantic source, without universal Arabic/bidi/caret claim. A small labelled2D RTL preview may be included in the existinghost screenshot if root freezes it; its backing must be reset and its exact resources counted.

Malformed control/unpairedsurrogate/getter/badwidth beforeSegmenter/canvas; controlled missingSegmenter; actual nofit and>4line requests beforeDraw retain corrective textarea/JS draft, accepted identities/tree/layout/allRGBA/fullframe/hits/canonical file. Synthetic Segmenter/Canvas probe checks nonmonotonic widths, cluster indivisibility, offsets, measures/draws/budgets/cleanup and old-path witnesses once. Controlled facilities are not native glyph evidence.

ONE Save fully RETURNED before separate physicalchooser/upload1. Genuine fresh nativeJSON/canonicalUTF8mtimeSHA; freshcanvas/tree/renderer/Scene29/BrowserTextConsumer/BackLabel/original26text-range/fullbytes/frame/file, with no helper/font/segmentation onOpen and preparationprofileNULL. Restored public paragraph helper reflows SAME originaltext atwidth240 and GlyphRun.setLayout, preserving IDs/context, all original ranges and readable restored screenshot. ONE PNG export/publicdecode whole737280 frame after reflow; independent native-reference source-over Back, fixedtolerance2. ALL createdGL/2D/reference/provider/RTL-preview/decoder/bitmap/host-control-canvas-callback/URL resources accounted; nativeAPIcleanup BEFOREpageclose, latepointer/disabled/idempotence, browser/serverclosed. No broad producer/shaping/caret/IME/UAX14/font/device/GC/performance/contextloss/release claim.

Initial plan-only lookup records: a guessed browser-unicode folder glob and guessed browser-text-host.mjs were absent; actual unicode-text receipts/current browser-text.mjs and c2d1355-browser.json were found. No runtime or product effect.


### Delivery boundary

Each task needs exactly ONE affectedNode22build, final common/scoped actual ownedsource+explicit compiledtypes, ONE bounded paired source/emitted probe, rootsource/probe/approveddriverreview+hashGO BEFORE actualflow, ONE meaningful actualflow with a fully RETURNED Save before separatephysicalchooser/ONEupload, root actualscreenshot inspection BEFORE terminalDispose, all created nativeGL/callbacks/private2D/bitmaps/URLs cleanup BEFOREpageclose. Retain each firsterror/repair; no completed native replay, acceptedaction replay, source/driveredit afteracceptance, duplicateSaveOpenPNG or excludedcontext. Root alone commits/handoffs; Integration alone adopts immutableexactdeltas and full-current-parent/additive index/README suffixes. Source/API/refusals/limits stay explicit. No productpush/PR/npmrelease/install/fullproducer/performanceGC/contextloss/newpermanentchat/model/cadence change. Planner receives ONLY newly created Issue numbers/titles.

2026-10-11 LATEST #1386 NATIVE COMPLETE / THREE EARLIER1370+1371+1372 EXACT ADOPTED CLOSED:
## Latest scoped adoption correction (2026-10-11 KST)

This supersedes the preceding1370 OPEN/unadopted wording only. #1386 remains native complete/OPEN pending sole exact adoption; no completed author flow was replayed. Existing ready1386 was implemented first with root plus THREE transient exporter/host-browser/probe-type workers and exact disjoint ownership; sole root native8869c4fb3911896ef009f97b2cab9288a28b6ae2 has ONLYparent7a41ab5e9cb58a1fcbc3dfe25049ac4b6abe61c9. Clean managed /Users/user/.codex/worktrees/canvas2d-svg-linear-1386/barocss, branchcodex/canvas2d-1386,16owned/all873unowned/229protectedSHA/driver9498384a exact; root proof/tmp/c2d1386-native-proof.json. Author6100658832/sole handoff6100663114. Full affected305.2KiB/type/16322probe/ONE10stage browser/SVG975+JSON1887/two physicaluploads/ALL2GL/exact2callbacks/screenshot-beforeDispose and first failure details remain in the immediately preceding native completion entry, immutable. Offline peer216/raw41field consistency/root source-blobs checks add no runtime. Actual native sample maximum1 at fixedtol2 is selected interior evidence, not wholeframe SVG parity. CurrentRoot1254/674 remainsUNRUN.

ALL THREE previous concurrent natives were actually adopted and independently owner-verified:

| Issue | Native | Adopted / ONLY parent | Exact / additive | Owner receipt |
| --- | --- | --- | --- | --- |
|1370 path controls|87a40c15b7ba795fcf81bd9718966cb2e087c650|5a45c1d3951b1471371731b818c642fabbf8cdac / af214fcca8e444c6bec9833a503b1b71e28245a2|15 NEW /0|[6100680483](https://github.com/barocss/barocss/issues/1370#issuecomment-6100680483)|
|1371 ellipsis|f7a783c819887aa768e6dc15ddeb14d222af2b89|b3b305ef59ae7228a13ea1b8263960454ff04366 / d856419794af916a5d3168daf755626e2282f70f|14 /3|[6100606740](https://github.com/barocss/barocss/issues/1371#issuecomment-6100606740)|
|1372 outline|c7cab3ee5bdd18c930ab491ec7ff06079b0c6f46|8fc5d6c46776f750d1c3a4222e255aea5d6aaaf7 / b3b305ef59ae7228a13ea1b8263960454ff04366|13 /3|[6100613539](https://github.com/barocss/barocss/issues/1372#issuecomment-6100613539)|

Each native ONLYparenta3f00b98f703892f2fd271c59367cbba17f5e79e. Root verified actual single-parent patch topology/all owned base-native-currentparent-adopted blobs/FULLcurrentparent+exactnative additive index/README suffixes/current adopted ancestry/original named branches-clean working blobs-retained native proof. Native ancestry is not assumed. Proofs/tmp/c2d{1370,1371,1372}-adopted-proof.json. ActualGH ALL3CLOSED, scoped implementation complete. No build/types/probe/browser/SaveOpenPNG was run in closure audits. Original1370 initialFontFaceSet setup FAILED plus corrected9 =ALL10GL and both14callbackpopulations stay attributed;1371 first atlas-error fixture/setup and1372 donor-host/probe failures unchanged. Manual diagram-label/currentRoot runtime acceptance remains separateUNRUN. Updated original sole #1386 handoff6100663114 includes these notices without a duplicate handoff.

Prior1355/1356/1357/1360 and earlier scopedCLOSED histories, original1296 aggregateFAILED/corrected1296/separate1304PASS, pending1283/1284/1285/ff6ce96, deferred1032 and cleanup references remain intact. Original managed/native source/driver/file proof is preserved; no completed native redo or current integrated UI waiting gate. Shared dirty Render package and kiosk recordings remain untouched. No product push/PR/npm release/install/full producer/performanceGC/contextloss/new permanent chat/model/automation cadence change.

Next select existing ready owned work first. If none, investigate a meaningful current source/roadmap gap and all-state duplicates, publish Wiki contract BEFORE direct Issue and freeze ownership/parent/claims BEFORE code, then implement independent slices concurrently. Open audit had no other unimplemented ready Canvas2D-owned slice;776 is Physics-owned. Do not redo completed natives or create unchanged waiting cards. Original automation ACTIVE10-minute cadence/target/history preserved; notify only material completion/failure/user action.

2026-10-11 LATEST #1386 NATIVE COMPLETE / #1371+#1372 EXACT ADOPTED CLOSED / #1370 OPEN UNADOPTED:
## #1386 linear SVG export: native complete, adoption pending

Parent `7a41ab5e9cb58a1fcbc3dfe25049ac4b6abe61c9`; native `8869c4fb3911896ef009f97b2cab9288a28b6ae2`; branch `codex/canvas2d-1386`; clean managed checkout `/Users/user/.codex/worktrees/canvas2d-svg-linear-1386/barocss`. Exactly16 owned package paths. Planner contract e4ff391 preceded the existing Issue; owner freeze afbfefc2 and claim6100452439 preceded code. Root and three transient workers used separate exporter, existing consumer/browser, and probe/type ownership; one worker alone emitted the build. Root reviewed source/driver, inspected the actual screenshot before Dispose, verified all owned/unowned blobs, and made the sole native commit.

`exportSceneLinearSVG` adds a separate copied Scene29 native SVG display profile. Opaque two-stop linear fills use local endpoints, explicit userSpaceOnUse/pad/sRGB, deterministic IDs that skip every source ID, and per-leaf inherited paint alpha/visibility. Unsupported data returns complete diagnostics with no SVG. The helper retains existing source/size validation, bounded definitions/ID work and a1MiB ASCII output limit before accumulation. The legacy10190-byte exporter body is exact; schema/tree/renderer/importer/document/manifest/root/lock semantics are unchanged. Native gradient SVG display is separate from editable Scene29 JSON reopening.

Node22.22 affected build305.2KiB FIRSTPASS; final common types and strict scoped actual host/source+emitted public types passed. ONE successful paired independent serialization probe passed16322 assertions: each6 accepted/12 unsupported/16 malformed cases; global256-source-ID collision corpus/max32 definitions64 stops, native depth16, getter0/helper-call DOM-fetch0, and3 exact legacy baseline witnesses. Largest legal8192-command source912433 bytes emitted564921 ASCII bytes. The output append limit was source-reviewed; no manufactured public output-overflow refusal was executed.

ONE actual Chromium148/ANGLE SwiftShader flow passed10 stages on the first browser attempt. Original public end-stop edit Blue→Green, trusted pointers, real copied radial draft refusal/full281600 accepted frame retention, SVG Save fully RETURNED, separate physical SVG chooser/upload1, and native HTMLImageElement.decode of exact downloaded SVG all passed. Independent manual-affine interior oracles at frozen tolerance2 produced maxima Canvas0/nativeSVG1. One separate JSON Save fully RETURNED before physical JSON chooser/upload1; fresh canvas/tree/renderer restored allScene29 fields/IDs/order/commands/gradient transforms/alpha/assets[] and every281600 frame byte. No SVG importer/exporter on JSON Open. Restored public endpoint100/Blue edit passed an independent oracle max0; original Green remained unchanged. Root inspected actual Original Green/native Green/restored Blue screenshot BEFORE terminal Dispose.

Actual SVG975 bytes SHA256 `42f939254fce23839cb1e1f4bfe9abc70d0e599bddb956f37c883c8040eb3161`, native mtimeNS1791655596977242042. Actual v1Scene29 JSON1887 bytes SHA256 `cd04eeab8629d96bc3fa29703e02f2cc94a9073e9ba65b650cb9aabc05c124bc`, mtimeNS1791655646931378440. Each native file was downloaded once, copied exactly to owned evidence, then physically uploaded once. File.text2/inputchange2; no duplicate uploads or manufactured files.

ALL2 actual GL contexts each shader4/program2/buffer3/VAO2/texture0/FBO0 created=deleted/native is*live0/error0/no loss BEFORE page closure. Exact two callback/target/capture identities ADD2/REMOVE2/active0; four trusted accepted pointers plus one late pointer, disabled controls/repeatDispose. One private2D0x0, Blob URLs0, ImageBitmap0, external requests0. Runtime/fixture/native errors0; four ReadPixels stall warnings retained. Own browserc2d1386/server31386 closed. All229 protected source/host/config hashes and approved driver9498384ad53ec5b608d51f685ab6635e1f3a57b7d34d759835f60bd1f8d20987 remain unchanged. Root verified ONE commit/ONE parent/all16 base-native-working blobs/all873 unchanged prior blobs; proof `/tmp/c2d1386-native-proof.json`. Independent offline receipt review216 checks passed, with no additional product runtime.

First preparation records remain explicit: exporter static Scene-union narrowing TS2339; an ambiguous intermediate patch was caught and the legacy prefix restored before acceptance. Initial scoped types produced343 rows from the untyped host/transitive fixture; owned-host JSDoc/strict @ts-check + scoped checkJs:false left the unchanged fixture unaudited, without weakening noImplicitAny. Narrowed DOM/ambient/source-emitted nominal renderer issues were fixed with explicit types/public Pick. The first baseline esbuild probe setup defaulted stdin toJavaScript and failed before public API assertions; loader:ts corrected only the private fixture. Source/helper/build remained unchanged. Draft driver texture count, request ledger and screenshot/Dispose phase separation were repaired before navigation. Raw preparation logs and committed receipts retain all these records; no accepted replay/source-driver edit or excluded context occurred.

All required checks are attributed to this frozen native range. Current Root1254/674 acceptance remains UNRUN. No PNG, install/packed/full producer, performance/GC/context-loss or release campaign. Original1296 aggregate remains FAILED; corrected1296/separate1304 PASS, prior pending natives, deferred1032 and original proof remain separate. Sole Integration may adopt this immutable16-path delta once, preserving full current index/README content plus exact additive native suffixes. Exact adoption topology/base-final blobs/current adopted ancestry/retained clean proof decide scoped owner closure; Issue remains OPEN until that adoption. No product push/PR/npm release.

Author [6100658832](https://github.com/barocss/barocss/issues/1386#issuecomment-6100658832), sole handoff [6100663114](https://github.com/barocss/barocss/issues/674#issuecomment-6100663114).

## #1371/#1372 exact adoptions verified without runtime replay


- #1371 nativef7a783c819887aa768e6dc15ddeb14d222af2b89 (parenta3f00b98) adoptedb3b305ef59ae7228a13ea1b8263960454ff04366, ONLYparentd856419794af916a5d3168daf755626e2282f70f. All17 owned blobs:14 exact +3 full current-parent/native additive suffixes. Current ancestry/original clean named checkout/retained proof verified; actualGH CLOSED. Owner receipt https://github.com/barocss/barocss/issues/1371#issuecomment-6100606740 .
- #1372 nativec7cab3ee5bdd18c930ab491ec7ff06079b0c6f46 (parenta3f00b98) adopted8fc5d6c46776f750d1c3a4222e255aea5d6aaaf7, ONLYparentb3b305ef59ae7228a13ea1b8263960454ff04366. All16 owned blobs:13 exact +3 full current-parent/native additive suffixes preserving1371. Current ancestry/original clean named checkout/retained proof verified; actualGH CLOSED. Owner receipt https://github.com/barocss/barocss/issues/1372#issuecomment-6100613539 .

Both are single-parent patch adoptions, not assumed native ancestors. Original author builds/types/probes/actual flows and first failures remain unchanged. This closure audit ran no product runtime; current1254/674/Manual consumer qualification remains UNRUN/separate. #1370 native87a40c15 remains separately OPEN/unadopted at this verification; do not redo its completed flow. #1386 remains native complete/OPEN pending exact adoption.



Next existing ready owned work first. Open Canvas2D audit found only completed native1370/1386, old pending1283/1284/1285, deferred1032 and Physics-owned776; no additional unimplemented ready Canvas2D-owned Issue. If none becomes ready, inspect a meaningful actual roadmap gap and all-state duplicates, publish its Wiki contract before creating a direct Issue, then freeze owned parent/paths before code and implement concurrently. Do not redo completed natives or create unchanged waiting duplicates. No permanent chat/model/cadence changes. Original automation ACTIVE10-minute target/history is preserved; notify only material completion/failure/user action.

## C2D117 / #1386 owner freeze before code (2026-10-11 KST)

Existing ready [#1386](https://github.com/barocss/barocss/issues/1386) is selected first. Planner Wiki Canvas2D-SVG-Linear-Gradient-Export content e4ff391 preceded the Issue. This is a new native SVG display profile; completed solid985 and completed1370/1371/1372 author flows are preserved and not replayed.

Exact clean managed parent `7a41ab5e9cb58a1fcbc3dfe25049ac4b6abe61c9`, branch `codex/canvas2d-1386`, checkout `/Users/user/.codex/worktrees/canvas2d-svg-linear-1386/barocss`. Canvas source delta since adopted a3f00b98 is zero. `/tmp/c2d1386-before.json` freezes16 owned paths,879 package/example baseline blobs and227 source/host/config hashes. Shared Integration dirt is untouched. Root plus THREE transient workers own disjoint exporter, existing consumer/browser and probe/type lanes; ONE worker alone builds/emits. Root owns additive index/README publication, reviews, immutable sole commit/handoff. No new permanent chat/model/cadence or product push/PR/release/install.

### Public function and admission

Add `exportSceneLinearSVG(input: unknown, logicalSize: Size): SVGExportResult` to the existing exporter and root exports. Reuse the unchanged result union. Only validated copied Scene29 is supported by this new API; other valid versions return complete UNSUPPORTED_FEATURE diagnostics. Existing `exportSceneSVG`, its current solid conversion/importer wrapper admission, and the solid-only importer remain unchanged. Native SVG display is not editable Canvas SVG import or gradient round-trip.

Validate full source scene and size through existing validators before export: getter reads0, scene1MiB/256 nodes/depth16/32 paths/256 commands per path (8192 aggregate), logical integer size1..8192/current16-million pixel cap. Malformed/source budgets keep INVALID_SCENE/SCENE_LIMIT; size keeps INVALID_SIZE. Linear endpoints already require distance>=0.001; closer endpoints remain schema INVALID_SCENE, not exporter diagnostics. No renderer-device/Float32 precision admission claim.

Support current group/path subset only, original context/node IDs, sibling order with layer equal sibling index, positive scale, rotation representable by existing transform helper, pivot absent/zero, hitMode auto, no group hitArea/mask. Keep all existing stroke restrictions: butt/bevel, empty zero-offset dash, miterLimit4 and existing 8-bit RGB-grid predicate. Unsupported kinds, radial fill, signed scale, nonzero pivot, mask/hit/stroke/layer/root-ID semantics return diagnostics with no successful partial SVG. Walk hidden nodes and descendants of unsupported frame containers fully.

Linear stops must have alpha exactly1. RGB uses existing rounded8-bit grid predicate with tolerance1e-12; serialized bytes are rounded exactly once. Emit one local `linearGradient` per accepted linear path, explicit `gradientUnits="userSpaceOnUse"`, `spreadMethod="pad"`, `color-interpolation="sRGB"`, original numeric x1/y1/x2/y2, stops0/1 and explicit opaque stop opacity. Path/group transforms naturally transform the referenced local gradient; no extra gradientTransform. Existing renderer interpolates straight encoded RGB, then premultiplies. Inherited node alpha/visibility multiplies each leaf fill-opacity and stroke-opacity separately; never isolated group opacity. Hidden geometry/IDs remain with zero paint; hidden unsupported data still refuses.

Collect ALL source/context IDs before definitions, including hidden and unsupported descendants. Generate deterministic monotone `C2DLinearGradient1...` names skipping every source ID and prior definition. At most32 definitions/64 stops/289 candidate ID checks. ASCII IDs already satisfy existing64-character grammar; no arbitrary text/URL/resource strings. Only local url(#generatedID) references. Bound complete successful ASCII SVG to1,048,576 code units and therefore the same UTF8 byte count, checking each fragment BEFORE accumulation/join; output budget throws SCENE_LIMIT. Valid schema bounds may make this ceiling unreachable; source review and largest legal output witnesses are distinct from an actual public output-overflow refusal. No DOM/GPU/fetch/global state is used by the helper.

### Frozen existing consumer and one flow

Only existing `consumer/current-v29-svg.html` and `.mjs` gain explicit `?linear=1` mode. Old solid default/buttons/importer behavior remain. Inline new fixture stays within owned mjs; no existing fixture/example change. Logical320x220/DPR1/identity view, full281600-byte GL frame. Background solid path #202838 at layer0. LinearGroup layer1 translation15,10/alpha0.5; child LinearPath layer0 pose25,20/scale1.2,0.8/rotationPI/12. Local80x40 rectangle with evenodd hole35..45 by15..25; opaque red-to-blue stops from0,0 to80,0. Unrelated green path45x35 at220,130/layer2/id C2DLinearGradient1 exercises actual ID collision.

Perform one public original edit changing end Blue to Green, then ONE actual SVG download. Save phase fully returned before separate physical SVG chooser/upload1; fresh exact downloaded bytes displayed as native SVG image via local Blob URL, never the importer. Independently snap local20,8/40,8/60,8/hole40,20/unrelated20,15/background300,200 to device pixel centres, invert fixed manual affine, compute encoded RGB interpolation and per-paint alpha0.5 source-over Back. Fixed selected interior tolerance2; native SVG and Canvas declared samples must each match. External load count0; parser/IDs/order/defs/local endpoints exact; edge/device/wholeframe raster equality is not claimed.

A real radial corrective draft uses a separate copied tree/public Path.setPath; exporter returns false and retains accepted linear tree/fullframe/canonical/identities and draft. ONE genuine original v1 Scene29 JSON Save fully returned before separate physical JSON chooser/upload1. Fresh canvas/tree/renderer preserves all original gradient commands/colors/endpoints/IDs/transforms/alpha/order/assets[] and fullframe; no SVG importer/helper on JSON Open. Restored public gradient edit changes endpoint to100,0 and end color Blue; independent interior witness updates. Accepted real canvas pointers plus late pointer, screenshot before Dispose, all actual GL contexts and exact callback target/capture ledgers cleanup before page close, bitmap/private2D reset/URL release, disabled controls/repeat Dispose. PNG0 required/run. No transparency-stop/CSS-color-management/linear-light/general device/context-loss/performance or broad current1254/674 claim.

ONE Node22 affected build, common/scoped actual host-source and explicit emitted public types, ONE paired source/emitted bounded independent serialization probe; retain all first failures. Root reviews source/probe/approved browser driver and freezes all hashes BEFORE first accepted action. No accepted flow replay/source-driver edits after acceptance/duplicate Save/chooser/upload or excluded contexts.

### Exact16 owned package paths

- src/svg-export.ts; src/index.ts; README.md; consumer/README.md
- consumer/current-v29-svg.html; consumer/current-v29-svg.mjs
- consumer/svg-linear-types.ts; consumer/tsconfig.svg-linear.json
- consumer/evidence/svg-linear/{probe.mjs,focused.json,browser-flow.js,browser-observations.json,saved-document.json,exported.svg,screenshot.png,observation.md}

All paths have prefix packages/barocss-canvas2d/. Schema/tree/renderer/Scene/document/envelope/manifest/root/lock delta0. Native remains OPEN until sole exact Integration adoption, verified topology/all base-final blobs/current adopted ancestry/retained clean proof; broader current1254/674 UNRUN. Original1296 aggregate FAILED and corrected1296/separate1304 PASS remain distinct; pending old natives/deferred1032/history are preserved.

---

## Three concurrent implementations complete: #1370 path controls, #1371 ellipsis, #1372 outline (2026-10-11 KST)

This record supersedes the active/implementing wording for these three author scopes. The direct human request was executed with root plus THREE transient workers. Each worker owned a separate managed worktree, source/example/consumer, build output and browser port. Existing ready1370 was selected FIRST. New1371/1372 contractdb0a33c preceded direct Issues; author freeze3bb490b and claims6099994009/6099994230/6099994415 preceded code. Planner received only the new1371/1372 numbers. A finished worker independently reviewed the other two sources/drivers without writes or runtime. Root reviewed sources/drivers, inspected all three actual screenshots, checked receipts/hashes and made the sole native commits and handoffs.

ALL exact adopted parents are `a3f00b98f703892f2fd271c59367cbba17f5e79e`. Each native is ONE commit with ONE parent. Root independently verified every owned base/native/working blob, all unowned baseline blobs, immutable source/host/config hashes and approved driver. The current named native checkouts are clean. No product push, PR, release, installation or broad campaign occurred.

| Issue | Native SHA | Managed checkout / branch | Owned / unowned / protected hashes | Root offline checker |
| --- | --- | --- | --- | --- |
|1370 path controls|`87a40c15b7ba795fcf81bd9718966cb2e087c650`|`/Users/user/.codex/worktrees/canvas2d-path-controls/barocss` / `codex/canvas2d-1370`|15 NEW example paths /879 /311|124 assertions|
|1371 ellipsis|`f7a783c819887aa768e6dc15ddeb14d222af2b89`|`/Users/user/.codex/worktrees/canvas2d-browser-ellipsis/barocss` / `codex/canvas2d-1371`|17 package paths /732 /228|66 assertions|
|1372 outline|`c7cab3ee5bdd18c930ab491ec7ff06079b0c6f46`|`/Users/user/.codex/worktrees/canvas2d-image-outline/barocss` / `codex/canvas2d-1372`|16 package paths /734 /229|97 assertions|

Proofs `/tmp/c2d1370-native-proof.json`, `/tmp/c2d1371-native-proof.json`, `/tmp/c2d1372-native-proof.json`. Root offline checks add NO product runtime. Ignored emitted outputs were frozen by their owners; no all-emitted hash certificate is claimed. Schema/tree/renderer/Scene29/document/envelope/manifest/root/lock semantics are unchanged.1370 adds only the fifteen new example files and reuses the unchanged50-entry SceneHistory adapter after external GPU admission.

### #1370 path control editor

Public copied PathHandle commands, toLocal/toWorld and renderer viewport/world conversion support Q/C control editing. Actual CSS/backing/DPR/view/ancestor transforms are captured at pointerdown. One preview renderer is allocated lazily on the first valid move; later moves reuse that preview while the accepted BASE remains unchanged. Pointerup commits one successful candidate and one history entry. Undo/Redo admit a fresh GPU candidate before moving the existing CPU history cursor. Escape/pointercancel/lostcapture/blur/resize/stale input cancel; invalid coordinate drafts remain editable. Preview rendering is not claimed to be an atomic renderer transaction; failure restores BASE and disposes the candidate.

Node22 affected298.2KiB build first attempt PASS, final strict owned source JS and explicit public types PASS after retained annotation repairs. ONE paired source/emitted adapter probe48 assertions PASS. The browser initially FAILED during phase0 because an unused donor FontFaceSet global hook was unavailable in Chromium148. Accepted gestures/Save/Open were0. That first page's ONE GL context,14 host callback identities and ResizeObserver were explicitly disposed before closure. The original error/driver `ed57e56c85dd391e283b189d2be067c8b0f652ad7738b42e732d3c6cc90c2235` and logs remain FAILED. Root authorized an evidence-only pre-gesture repair, removed the unused hook, and added an independent curve paint/hit witness found missing in static review. Product source stayed unchanged; corrected approved driver `8930b5867d9b7af0c06d06efbf531e9dd2b529d4dc10c8ff0ceede52363bfa37` remained fixed from the first accepted gesture.

ONE corrected18-stage flow passed Q/C1/C2 trusted drags, one history entry each despite multiple moves, Undo/Redo, real Escape after a preview, five controlled pre-move cancellation signals, NaN draft retention, Save/fresh Open/restored Q drag. Four independent inverses match actual received PointerEvent coordinates within1e-8; driver-requested quantization deltas are separately recorded and are NOT a1e-8 target-position claim. Independent Bézier midpoint ±12-local interior/exterior native pixel and public hit samples, plus unrelated Marker, match fixed literals exactly. Changed and retained full2,457,600-byte frames were checked; edge/device/Float32 boundary parity is not claimed.

Save1 fully RETURNED/runningfalse/completedtrue/dragnull/pendinghash0 before a separate physical chooser/upload1/File.text1/change1. Genuine1,837-byte v1Scene29 file SHA256 `0dc5c006e96272af607b0340306557df683d99608bbfa109a8e687d3127053a6`, native mtimeNS1791653214460802605, canonical exact/assets[]. Fresh canvas/tree/renderer restores every command, ID/parent/order/paint/transform and Marker/full frame with history reset. Persistent DOM handles are absent from the file. Restored real Q drag remains editable; root inspected the actual blueQ/pinkC/greenMarker screenshot before terminal cleanup. PNG0 required/run.

ALL TEN actual GL contexts are included: failed setup1 plus corrected flow9. Each shader4/program2/buffer3/VAO2/texture0/FBO0 created=deleted/native live0/error0/no loss BEFORE its page closes. Both exact14 ADD/14 REMOVE callback populations are inactive; both observers disconnect; corrected native capture10/release10/active0, disabled controls, late pointer and repeat Dispose pass. Corrected runtime/fixture/native errors0; original setup window error1 remains separate. Four corrected ReadPixels warnings retained. Own browser c2d1370/server31370 closed. No accepted gesture replay or source/driver edit after first accepted gesture.

[Author6100327220](https://github.com/barocss/barocss/issues/1370#issuecomment-6100327220), [sole handoff6100327905](https://github.com/barocss/barocss/issues/674#issuecomment-6100327905).

### #1371 bounded single-line ellipsis

`rasterizeBrowserEllipsizedText` uses fixed printable ASCII original1..128 and required finite positive maxWidth<=1e6, DPR1..4. A fitting original stays unchanged. Overflow measures ALL complete prefix+'...' candidates0..N-1 and selects the greatest fitting prefix, with no monotonic-width assumption or marker-only early refusal. At most129 measures/one draw use cached selected metrics; output display text<=130 is separate from original semantic text/range0..N. Existing font/finite-ink/padding/backing1024x256/1MiB/error/copiedRGBA/scratch0x0 limits remain. Existing Unicode/default/multiline/wrapped modes are preserved; no Unicode ellipsis/caret/per-character semantic claim.

Node22 affected300.9KiB build first attempt PASS; final common/scoped actual host source and explicit compiled types PASS. ONE successful paired source/emitted probe1656 assertions, each33 selection/RGBA cases54 refusals, nonmonotonic and marker-too-wide-prefix-fits cases/getter0/work caps/copies/cleanup/inherited modes. The first probe fixture expected the wrong existing atlas error code; only that oracle was repaired, helper unchanged. Removed donor lookup failure and preexecution static document.fonts instrumentation repair remain disclosed; no browser retry or successful numerical rerun.

ONE Chromium148/ANGLE SwiftShader page passed all four phases/10 stages on the first browser attempt. Original15-unit 'A B C D E F G H',24px monospace/DPR2/max90 became display 'A B...' with visibleTextEnd3; original advance216.03515625/selected86.4140625. Independent native whole-candidate selection/metrics/reference matches all26,448 RGBA bytes174x38. Accepted provider16 measures/one draw/read resets0x0. Malformed/getter refusals allocate no private canvas; no-fit uses one scratch/no draw/read then resets0x0. All accepted host/draft/tree/canonical/frame bytes stay unchanged. Prepared caller mutation retains independent renderer and host CPU snapshots.

Save1 fully awaited and RETURNED before separate physical chooser/upload1/inputchange1/File.text1/pendinghash0. Genuine36,290-byte v1Scene29 file SHA256 `233ef1fc41bcfb0c8de7b89c5e7acb072201589b27d085cd7ec4deefd764538c`, fresh native download/canonical exact. Fresh generation4 restores full original text/range0..15/layout/all26,448 bytes/BackLabel IDs/TextRasterConsumer/file/fullframe; both helper counts and font-load counts remain unchanged. Font and ellipsis preparation profile are NULL/unknown on Open; no saved-policy inference. Public restored position40,64 retains bytes without rerasterization. PNG1 actual7,080 bytes SHA256 `8a97062aa990b0dfa9ecd26693e59e8bb0520e2958e560ea586890304215ce8e`; public decode640x256 matches all655,360 premultiplied bytes. Initial/moved/PNG full frames each have fixed tolerance2/max0. Root inspected actual readable 'A B...' screenshot before Dispose, bind3/unbind2 distinct from final3/3.

ALL FOUR actual GL contexts default/ellipsis/Open/PNG, each shader4/program2/buffer3/VAO2/texture1/FBO0 created=deleted/native live0/error0/no loss BEFORE closure. Exact three pointer callback identities ADD3/REMOVE3/active0; six accepted clicks plus one late click, disabled/repeat Dispose. All five scratch roles bootstrap/accepted/no-fit/reference/decoder are0x0; bitmap close1/dimensions0. Runtime/page/rejection/native/console errors0; four ReadPixels warnings retained. Own browser c2d1371/server31371 closed. Approved driver `59ef08857646c6757ad9b8dfd00760ac2dc12ed873a156d7e99cd1bed565000a`,228 source hashes,732 unowned blobs and506 prior evidence files unchanged.

[Author6100333708](https://github.com/barocss/barocss/issues/1371#issuecomment-6100333708), [sole handoff6100334541](https://github.com/barocss/barocss/issues/674#issuecomment-6100334541).

### #1372 outline and preserved delivery boundaries

The immediately preceding detailed outline receipt remains current: native c7cab3ee,1490 paired assertions/11-stage first browser pass/all36 ring and24 direct bytes/three full12,288-byte frames max0/Save1 and physical upload1/PNG1/all4GL/exact3 callbacks closed. Initial removed-donor/duplicate-host syntax/types and missing-argument probe fixture failures stay attributed. [Author6100156414](https://github.com/barocss/barocss/issues/1372#issuecomment-6100156414), [handoff6100157279](https://github.com/barocss/barocss/issues/674#issuecomment-6100157279). No completed flow was replayed. The three owned focused probes total3194 assertions; root offline receipt checkers add287 without product runtime.

All three are native complete; exact adoption pending, Issues OPEN. Integration alone adopts immutable deltas once, reconciling full current index/README content with exact native additive suffixes for1371/1372.1370 owns only new example paths. Exact adoption topology/all base-final blobs/current adopted ancestry/retained clean proof decide scoped closure; patch native ancestry is not required. Current broad #1254/#674 runtime acceptance remains UNRUN.

Prior1355/1356/1357/1360 exact adoptions are actually CLOSED; missing historical managed1356/1357 were recovered to new clean plain exact-native paths, not reimplemented or rerun. Earlier1335/1336/1346/1347/1324/1317/current985 are CLOSED in their scoped adoptions. Original1296 aggregate remains FAILED/uploads2/gen3/bind3-unbind2/page-closure cleanup; corrected1296 evidence ff6ce96 and separate1304 PASS stay separate. Pending1283/1284/1285/ff6ce96, deferred1032 and cleanup refs remain.

Next existing ready candidate is Planner-created [#1386](https://github.com/barocss/barocss/issues/1386), [Wiki linear SVG export](https://github.com/barocss/barocss/wiki/Canvas2D-SVG-Linear-Gradient-Export), content e4ff391 before Issue. Root verified current OPEN Issue/Wiki. It is contract prepared, NOT implemented: exact new public export profile/API, opaque8-bit-grid stops, local endpoints, inherited alpha/visibility/refusals, output/work/ID budgets, parent/owned paths must be frozen before code. Existing solid-only SVG importer and closed985 proof remain unchanged; native SVG display is separate from original Canvas JSON Save/Open. No duplicate Issue or claimed gradient round-trip. Previously unused proposal SVG managed worktree is confirmed archived, with no product source written. Select existing ready1386 first next; no completed-native redo or unchanged waiting duplicate.

No new permanent chat/model, product push/PR/npm release, install/packed/full-producer/device-performance/GC/context-loss campaign or automation cadence change. Original ACTIVE10-minute automation target/history are preserved. Notify only material completion/failure/user action.

## #1372 C2D115 copied alpha outline: native complete, adoption pending (2026-10-11 KST)

One of the three concurrent implementations is complete. Existing ready #1370 path control editing and #1371 ellipsized text continue in their separate worktrees; neither is marked complete here. Contract db0a33c preceded #1372; author freeze 3bb490b and claim 6099994415 preceded code.

Exact adopted parent `a3f00b98f703892f2fd271c59367cbba17f5e79e` -> single native `c7cab3ee5bdd18c930ab491ec7ff06079b0c6f46`. Clean managed checkout `/Users/user/.codex/worktrees/canvas2d-image-outline/barocss`, branch `codex/canvas2d-1372`, exactly16 owned package paths. Root independently verified one commit/one parent, all owned base/native/working blobs,734 unowned baseline blobs,229 source/host/config hashes and approved driver SHA256 `2cf0857597276d193c811df79712e73ab1e96be6390426ac13077ac4439ac853` unchanged. Native proof `/tmp/c2d1372-native-proof.json`; offline root checker97 assertions PASS, no additional product runtime.

`outlineImageAsset(asset,radius,Color)` copies a same-extent square alpha maximum minus each centre alpha. Radius1..8; final alpha rounds the difference times color alpha. RGB is rounded constant color when output alpha is positive, otherwise all four bytes are zero. Source RGB is ignored; source bytes stay unchanged. Complete asset/radius/color admission precedes1MiB budgets and copies. Source RGBA copy plus Uint8 horizontal maximum scratch plus output RGBA uses at most2,359,296 typed payload bytes. No DOM/GPU/automatic registration/global state or process peak/GC claim. Existing nine-slice host retains the original palette and resize/slice controls; copied tree/fresh renderer and separate CPU snapshots precede acceptance.

Node22 affected302.4KiB build passed first attempt; final syntax/common/scoped actual source host and explicit compiled public types passed after retained preparation repairs. One successful paired source/emitted probe1490 assertions, each108 full-byte cases and103 refusals, independent brute2D/BigInt/dyadic/literal oracle, getter0/indexed-key-scan0/refusal typed allocation0 and exact2.25MiB payload. The first missing-argument probe fixture accidentally applied default arguments; the fixture was repaired before browser without helper/build change. Removed historical host lookup and duplicate-host syntax/type failures remain in the original records.

One actual Chromium148/ANGLE SwiftShader page passed11 stages on the first functional browser attempt. One Outline produced all36 ring RGBA bytes; a direct partial-alpha3x2 case matched all24 bytes. Initial/moved/public-PNG full12,288-byte premultiplied frames each matched independent oracles at fixed tolerance2/max0. Four preflight refusals retained all stable identities/tree/assets/fullframe/hits/canonical state with getter/copy/candidate/draw/read0. Eight accepted real canvas clicks plus one late click used the actual320x240 CSS to32x24 logical ratio.

Save1 fully returned before a separate physical chooser and upload1. Genuine1,027-byte v1Scene29 file SHA256 `25a76aba4d3e791cb433e0bc5e362be2c62f84fc776aed6a54a04d8f31f0eca0`, native mtimeNS1791652395933849198, canonical exact. Fresh generation3 restored Back/Panel, NineSliceConsumer, complete3x3 crop/slice/all36 bytes/file/frame without the helper; only missing default Nine was added. Public Panel position8,0 retained the bytes. PNG1 genuine298 bytes SHA256 `8383f89c10cd89cb1372c7f3500e11978db81d2b704e14b37dec145fbb257512`, native mtimeNS1791652435934456134; public decode64x48/full12,288 premultiplied bytes max0/bitmap close1/dimensions0/private2D0x0. Root inspected the actual pre-Dispose generation3 screenshot with bind3/unbind2; final API cleanup separately proved3/3.

All four GL contexts default/Outline/Open/PNG are included, textures1/2/2/1; each shader4/program2/buffer3/VAO2/FBO0 created=deleted/native live0/error0/no loss BEFORE page close. Exact callback/target/capture ledger3 ADD/3 REMOVE/active0; disabled controls, late pointer, repeat Dispose and CPU helper after Dispose passed. Runtime/fixture/page/rejection/native errors0; four ReadPixels warnings retained. Own browser c2d1372/server31372 closed. No accepted replay or source/driver edit after acceptance.

[Author receipt6100156414](https://github.com/barocss/barocss/issues/1372#issuecomment-6100156414), [sole Integration handoff6100157279](https://github.com/barocss/barocss/issues/674#issuecomment-6100157279). Native complete, Issue OPEN, immutable exact adoption pending. Integration preserves all current content when reconciling native index/README suffixes. Exact topology/full base-final blobs/current adopted ancestry/retained clean proof decide scoped closure; patch native ancestry is not required. Current broad #1254/#674 acceptance remains UNRUN. No new Scene/schema/tree/renderer/document/envelope/manifest/root/lock delta. Prior completed proofs, pending1283/1284/1285/1296 evidence ff6ce96, deferred1032 and cleanup refs remain preserved. No product push/PR/npm release/install/full producer/performance/GC/context-loss/permanent-chat/model/automation cadence change.

## #1355/#1356/#1357/#1360 exact actual adoptions and scoped owner closures (2026-10-11 KST)

Current actualadopteda3f00b98 providesallfourcompletednatives. Root independentlyverifiedone-parentpatchtopologies/allownedbase-native-currentparent-adoptedblobs/currentadoptedancestry/originalnamedbranches+cleanworkingblobs+retainednativeproof. No completedauthorflowreplay/currentRootruntimequalification.

|Issue|Native|Adopted / ONLY parent|Owned exact / additive|Ownerreceipt|
|---|---|---|---|---|
|1355|8a04e694f75eabb4dfa4b23bb7df6609d034d01e|644cc62944fe61385c42aa5c5ab1f59bbf29d335 /5123a30303808fe5fc02c08e37b32bb5c1bb3619|13 /2|[6100008042](https://github.com/barocss/barocss/issues/1355#issuecomment-6100008042)|
|1356|54b38a6122f30a7797f1ce3866f2e324eebeb7f0|92b6f7efb8357ac68f1e6ff758274e457abb9156 /be10f2ecca04800b0d344dc93a855e74d04fc305|13 /3|[6100008520](https://github.com/barocss/barocss/issues/1356#issuecomment-6100008520)|
|1357|c9e0fd01d7c319c81faf3a519fc64ebd9528ffdb|5123a30303808fe5fc02c08e37b32bb5c1bb3619 /92b6f7efb8357ac68f1e6ff758274e457abb9156|13 /3|[6100008914](https://github.com/barocss/barocss/issues/1357#issuecomment-6100008914)|
|1360|aa21d5bb928d8664f4d83f4b3ecfbd52168d35c5|a3f00b98f703892f2fd271c59367cbba17f5e79e /644cc62944fe61385c42aa5c5ab1f59bbf29d335|5 /0|[6100009586](https://github.com/barocss/barocss/issues/1360#issuecomment-6100009586)|

AlladditiveREADME/indexreconciliations preserveFULLcurrentparent+exactnativesuffix. 1355has15paths(13exact+README2),1356/1357each16(13exact+README2+index),1360fiveexact. Patchnativeancestrynotassumed. Proofs/tmp/c2d{1355,1356,1357,1360}-adopted-proof.json. ActualGHALL4CLOSEDverified, scopedimplementationcomplete. Source/build/types/ONEpairedprobes784/1122/818 and meaningful actualsource/file/lifetimeflow remain attributedtothefrozenoriginalnativeheads; no newbuild/types/probe/browser/SaveOpenPNG duringclosure. CurrentRoot1254/674UNRUN, corrected1360headfilePNGUNRUN. 1356staticlegacyInvalidsamplingcaveat correctedbyseparate1360focusedphysicalInvalidafterserialadoption, original1356filePNGproofunchanged. Threeinitialruntimechainbuildsetupfailures/fourdriverwarnings andoriginal1296aggregateFAILED/corrected1296/separate1304PASS remain.

Nativepathcorrection: former1356extrude and1357mattemanagedcheckouts are nowabsent, removalcauseunconfirmed; attachments not repaired/recreated. Namedbranches/nativecommits/fullcommittedevidence/earliercleanproofretained. RootrecoveredexactoriginalsintoNEWplainGitworktrees /Users/user/.barocss-ai/v3/wt/canvas2d-extrude-1356-native (codex/canvas2d-1356/54b38a61) and /Users/user/.barocss-ai/v3/wt/canvas2d-alpha-matte-1357-native (codex/canvas2d-1357/c9e0fd01). ExactHEAD/parent/branch/allownedworkingblobs/clean verified; ignoredruntime/dist NOT recreated. Recoveryisnotnewruntimevalidation andoldmanagedpathsremainhistorical. 1355managedUnicode and1360samplingcorrection remainedcleanexistingpaths atverification. Firstreadonly1356adoptionchecker failedFileNotFound AFTERtopology/blobs hadpassed; preserved/tmp/c2d1356-adopt-check-first-failure.txt, recoveredpathreadonlychecks passed; no product/driver/runtimechange.

Nextcurrentdirectrequest alreadydispatchesTHREEconcurrent implementations onexactadopteda3f00b98: existingready1370pathcontroleditingFIRST, new1371ellipsis17paths/new1372outline16paths. Freeze3bb490b/claims6099994009/6099994230/6099994415 BEFOREcode; contractdb0a33c BEFOREnewIssues. These newnatives notcompleteyet. SVGlinear remainsreadonlyauditedproposal/noIssue/code; unusedmanagedSVGWTarchiverequested, no customerimplementedclaim. Preservepending1283/1284/1285/1296evidenceff6ce96/deferred1032/cleanuprefs. No productpush/PR/npmrelease/install/fullproducer/performanceGC/contextloss/permanentchat/model/automationcadencechange. OriginalACTIVE10min/target/history unchanged.

## #1370 existingready FIRST + #1371 ellipsis + #1372 outline — exact author freeze BEFORE code (2026-10-11 KST)

Existing1370Planner Wiki f439575 precededIssue; selectedFIRST beforecode. New1371/1372contractdb0a33c precededIssues andPlannerONLYnewnumbers. Root+THREE FULLparallelworkers/disjointmodules/hosts/Wts/builds/browserports. EXACTparentALLa3f00b98f703892f2fd271c59367cbba17f5e79e actualadopted1355/1356/1357/1360; currentRoot1254/674 runtime remainsUNRUN. Allpreviousnativesimmutable/no oldflow replay. Rootbeforebaselines/tmp/c2d1370-before.json(15NEWexamplepaths),1371(17packagepaths),1372(16packagepaths), allownedlists/blobs/sourcehashes frozen beforewrites. No configidentity rewrite/commonlock race.

1371 cleanmanaged /Users/user/.codex/worktrees/canvas2d-browser-ellipsis/barocss branchcodex/canvas2d-1371 owns17exactpublishedpaths. rasterizeBrowserEllipsizedText/BrowserEllipsizedTextOptions-Raster fixedprintableASCIIoriginal1..128, requiredmaxWidthpositivefinite<=1e6/defaultdpr1/hostfonts. Wholeoriginaladvancefit→unchanged; overflowALLk0..N-1completeprefix+'...' measures→greatestfit, noneASSET_LIMITbeforeDraw; doNOTearlyrefusemarker-only/no monotonic assumptions. DeriveddisplayText<=130/originalsemanticlayout.range0..N/visibleTextEndk; oneCanvas/max129measures/oneDraw/reusemetrics/back1024x2561MiB/finally0x0. OldcurrentlyadoptedUnicode1355/default/multiline/wrapped output/errors preserved. text-rasteractualCanvas2Dbootstrap retained; ONEellipsis 'A B C D E F G H',width90,24pxmonospaceDPR2/logical320x128/back640x256/Back32-40-56-255/Label24,64. Independentnativewhole-candidate selection/fullRGBA/metrics/range; malformedmaxWidth/getter/no-fit retainedstate/draft/canonical/frame. Save1fullyRETURN→separatephysicalchooser1/upload1/genuineScene29file/freshoriginaltext-range-layout-ALLRGBA-IDs-context-canonical/nohelperfontload/preparationNULLunknown; restoredpublicposition40,64/PNG1/publicdecodewhole655360/referencepremul/allscratchbitmap/allactualGL/exactcallbacks APIcleanup BEFOREclose/latepointer/disabled/repeatDispose. ONEpairedsyntheticfocusedprobe/no successfulrepeat. Ownbrowserc2d1371/server31371/buildoutput.

1372 cleanmanaged /Users/user/.codex/worktrees/canvas2d-image-outline/barocss branchcodex/canvas2d-1372 owns16exactpublishedpaths. outlineImageAsset(asset,radius1..8,colorColor4finite0..1/no-0), squaremax-neighborhood minuscentreA, outputA=round(diff*colorA), RGBround255color whenA>0elseRGBA0. SourceRGBignored/unchangedsameextent/outside0/clippedborder/fullpreflightbefore1MiBcopy/scratch/source+Uint8horizontalN+RGBAoutput<=2,359,296typedbytes. Existingnine-slice defaultNinepaletteretained. ONEOutline source3x3eight7-8-9-0/centrered255,colorwhite.5/r1→eightwhite128/centreRGBA0/all36. Panel4,4/7x5/slice1/full3x3 overgrayBack32x24/DPR2/back64x48; borderwhitepremul160/centreBack64/hitsPanelBack. Direct3x2alpha0-64-0-128-255-32/orangecolor[1,.5,0,.5]/expectedA128-96-128-64-0-112. Independentbrute2Doracle/full12288frames±2fixed, noalloc/getter/candidate/drawreadpreflightrefusals/fullcanonicalstable. SavefullyRETURN/physicalchooser-upload1/nativeScene29/freshBackPanel/full36/slice/context/file/nohelper/missingdefaultNineonly; restoredpublic8,0/PNG1/publicdecodefull12288/screenshot/ALL4GLtextures1/2/2/1/percontextshader4program2buffer3VAO2FBO0 createddeletedmatch/native0/error0/noLoss/exact3callbacksAPIcleanup beforeclose/latepointer/disabled/repeatDispose/CPUafterDispose. Ownbrowserc2d1372/server31372.

1370 cleanmanaged /Users/user/.codex/worktrees/canvas2d-path-controls/barocss branchcodex/canvas2d-1370 ownsONLY15NEWexamples/canvas2d-scene/path-control-editing/{index.html,style.css,main.mjs,controls.mjs,fixture.mjs,README.md,public-types.ts,tsconfig.json,evidence/probe.mjs,evidence/focused.json,evidence/browser-flow.js,evidence/browser-observations.json,evidence/saved-document.json,evidence/screenshot.png,evidence/observation.md}. Noexistingpackage/example/history/root/lock sourceedit. PublicPathHandle.setPath/toLocal/toWorld/renderer.viewportToWorld-worldToViewport/copyScene/document1/unchangedSceneHistory50entries reused. CSS→actualbackingratio→verifiedDPR2→logicalviewport→publicviewportToWorld→capturedPath.toLocal; overlaysviaPath.toWorld→worldToViewport. Fixedviewpan12,8/zoom1.1,logical480x320/DPR2/back960x640/CSS480x320. GroupCurvespose40,32/scale1.2,1/rotationPI/12; Qpose0,16 commandsM0,70 Q45,5→100,70 L100,100 L0,100 Z bluefill/white2stroke; Cpose150,16 M0,60 C25,0 75,100→110,60 L110,120 L0,120 Z pinkfill/white2stroke; greenMarker350,200/60x40 unrelated. RootCurves0/Marker1; Q0/C1 siblings. PersistentDOMQ/c1/c2buttons excludedfromfiles.

CaptureacceptedScene/pathcommand-slot/pointerid/generation/view/ancestortransform/CSSbacking atdown; ANYchangedguard cancels/no clamp-round-snap. ONEfreshpreviewrenderer LAZILYfirstvalidmove PERGESTURE; latermovesfreshCPUcandidateTree+samePREVIEWrenderer update/render; acceptedBASEcanvas/tree/renderer remainunchanged/alive. Successfulpreview swap mayreplacepreviouspreview; failurecan disturbpreviewframe, immediatelyrestoreBASE/disposepreview/cancel/history0, no native combinedrendertransaction claim. Up commitslastsuccessfulcandidate+ONEhistoryentryafterGPUadmission; unchangedCPUSceneHistoryfacade withvalidateScene/no-oprenderer usedAFTERexternaladmission; no corehistoryatomicity claim. OncancelEscape/pointercancel/lostcapture/blur/CSSresize/scenereplace/staleguard restoreBASE/disposepreview/history0. Sourcechecks actualview/dimensions/transforms; controlledstaletoken test distinguishedfromexternaltransform/view changingframe. adapterINVALID_SCENEwrongslot/nonfinite/outside±1e6/nativecauses; nativepathcommands2..256/scene256/depth16/1MiB preserved/correctivedraft retained/no degreeconversion/insertion/smoothing/caret.

ONEactualflow: nativeQdrag45,5→60,15 (multiplemoves ONEentry); nativeC1drag25,0→35,10, C2drag75,100→85,90 ONEentryeach; otherscommands-paints-transform-IDs-Marker exact. UndoRedo ONEcompleteC2entry; realEscapeafterpreview baseframe/historyexact; controlledpointercancel/lost/blur/CSSresize/stale BEFOREfirstmove(candidates0), invalidNaNdraft/refusalacceptedretained. SaveScene29documentONCEfullyRETURN thenSEPARATEphysicalchooser-upload1/genuinenativefile/freshcanvas-tree-historyreset/allcommandsIDsparentspaints-transforms-Marker/canonical/nooverlays; restoredrealQ60,15→70,20/screenshot/Dispose allactualGL/exactcallbacks/pointercapture0/ResizeObserverdisconnected/latepointer/disabled/idempotence. ~9actualGL ratherthanper-movecontextchurn, allincluded/exacttextures0 categories/noLoss. IndependentBezierchangedcurve/sample-hits/fullframe beforeafter-retention andfile parity; localtarget1e-8 tolerances/no signed-bitcodecpromise. NoPNGrequired/no oldpathproducer replay. Ownbrowserc2d1370/server31370.

EACHoneNode22affectedbuild/finalscopedactualsourcehost+explicitcompiledpublictypes/ONEpairedsource-emittedfocusedprobe; rootreviews source/probe/approveddriver/hashfreeze BEFOREactualflow. Preservefirstfailures/consolewarnings/allcontexts/no acceptedreplay/source-driveredit/duplicatefileflow/exclusions. RootsoleWiki/GH/commits/handoffs; no workercommits/subagents/shareddirtycheckoutwrites. Index/READMEadditivereconcile soleIntegration; actualtopology/allbase-final/currentadoptedancestry/originalcleanproofscopeclosure/nativeancestrynotrequired. No productpush/PR/npmrelease/install/fullproducer/deviceperformanceGC/contextloss/newpermanentchat/model/automationcadencechange. Priorpending1283/1284/1285/1296evidenceff6ce96/deferred1032/cleanuprefs preserved. UnusedSVGproposalWTarchiverequested/no sourcecode; SVGgradientnotimplemented/Issueabsent.

## C2D114 ellipsis and C2D115 image outline — parallel contract BEFORE Issues/code (2026-10-11 KST)

Repeated direct owner request requires independent simultaneous implementations. Existing open Canvas2D cards were completed immutable natives/deferred1032; existing ready1370 path-control editing arrived during audits and is selected FIRST as the third full implementation lane. Three read-only audits found meaningful ellipsis/spatial-alpha-outline/SVG-linear gaps and no all-state matching implementation cards. SVGlinear remains auditedproposalONLY/noIssue/code; thirdworker implements existing1370 instead. Newfunctions below have independent source/hosts and actualproviders on adopted a3f00b98f703892f2fd271c59367cbba17f5e79e, including actual1355/1356/1357/1360 availability. No integratedUI wait or completedflow replay.

### C2D114 whole-label single-line ellipsis

Current rasterizeBrowserText always draws fulltext; wrapping splits words into multiple lines andcannotprepare one overflowlabel. Newrequired synchronous rasterizeBrowserEllipsizedText(options:BrowserEllipsizedTextOptions):BrowserEllipsizedTextRaster. Options exactordinary enumerabledata text,font,atlasId,maxWidth andoptionaldpr (default1); fixedprintableASCII1..128 ORIGINALUTF16/nonspace; no textPolicy/newUnicode dependency. Font<=256/hostprepared, DPR1..4, maxWidth finitepositive<=1e6. Sameown-data/getter0/error/scratch/bounds/publicassetlayoutcontracts as existinghelpers.

Measureoriginal wholetextonce. If advance<=maxWidth, draworiginalunchanged/truncatedfalse/visibleTextEndoriginal.length. Otherwisemeasure ALLprefixk0..N-1+'...' ascompletecandidates, chooseGREATESTkwhoseadvance<=maxWidth; neverassumemonotonicity/binarysearch, andneverearlyrefusebecausemarker-onlytoo wide (latercandidatecouldfit). Max129measureText/onefillText/oneprivatecanvas; reusechosenTextMetrics forbounds. NonefitsASSET_LIMIT beforedraw/read. DeriveddisplayText<=130codeunits, originalinput<=128; markerliteralASCIIthreeperiods, notUnicodeellipsis. ReturnexistingBrowserTextRaster PLUS maxWidth,displayText,truncated,visibleTextEnd. layout.text ORIGINALunchanged, oneglyphsemanticrange0..N; artificialdots aredisplaypixels, notnewsemanticcharacters orper-characterhit/caretmapping. Advancecap isnotink/paddingwidthcap; existingfiniteink1e6/outwardpadding2/DPRceil/backing1024x256/1MiB/copiedRGBA/finallyscratch0x0 retained. INVALID_SCENE malformed/preDOM, existingfont-metric-readbackINVALID_ASSET/ASSET_LIMIT/UNSUPPORTED_FEATURE errors. Oldsingle/defaultASCII+currentunicode1355/multiline/wrapped API-output-errors unchanged.

Existing text-raster.html/mjs/host.mjs reused, separatefrom1355browser-text host. Keep actualdefaultCanvas2D bootstrap/controls/24pxmonospace/DPR2/hostcaps andfonts-generation/lifetime behavior. ONE Ellipsize original 'A B C D E F G H' (15units), width90advance; independentnativewhole-candidate reference selectsfittingprefix+periods andFULLRGBA/metrics/range, do notassume matchedfont. Hostlogical320x128/DPR2/back640x256/Back[32,40,56,255]/Label24,64. Admitcopiedtree/freshrenderer beforeSwap; strictmaxWidth/getter/no-fit refusalsretainacceptedtree/layout/bytes/canonical/frame/hits anddraft; helperpreflightnoScratch, smallerexistinghostbudgetoccursAFTERhelperpreparation. Save1fullyRETURNthen separatephysicalchooser1/CLIupload1/genuinenativeScene29file; freshcanvas/tree/renderer/originaltext/fullrange/layout/ALLpixels/contextIDs/canonicalequal/nohelperfontload. Font/DPR/ellipsiswidth/displayText metadata unknownNULLafterOpen/noinferencefrompixels. RestoredpublicLabelposition40,64 keepsbytes/no rerasterization; PNG1/publicdecodewhole655360premul/nativefontreference/screenshot/allGL-exactcallback/scratchbitmap cleanup BEFOREpageclose/latepointer/disabled/repeatDispose. ONEdefaultbootstrap+ONEellipsishelper, no oldproducer replay.

Exact17 package paths: src/browser-text.ts;src/index.ts;README.md;consumer/README.md;consumer/text-raster.html;consumer/text-raster.mjs;consumer/text-raster-host.mjs;consumer/browser-ellipsis-types.ts;consumer/tsconfig.browser-ellipsis.json;consumer/evidence/browser-ellipsis/{probe.mjs,focused.json,browser-flow.js,browser-observations.json,saved-document.json,exported.png,screenshot.png,observation.md}. No schema/tree/renderer/Scene/document/manifest/root/lock change.

### C2D115 copied alpha outline

Currentblur/shadow compute averagedalpha andpointwisemasks cannotmake a max-neighborhoodoutline. Newrequired outlineImageAsset(asset:ImageAssetInput,radius:number,color:Color):ImageAssetInput, radiusinteger1..8/no-0, exactordinarydensefourColorvaluesfinite0..1/no-0. Sameextent; squareChebyshevneighborhoodincludescentre/outsidealpha0. outputA=Math.round((maxNeighborhoodAlpha-centreAlpha)*colorAlpha); RGB=Math.round(255*colorRGB) iffroundedA>0 elseRGBA0. SourceRGBignored/sourceRGBAunchanged, clippedborder/noexpansion/sourceoverlay/Gaussian/CSS/linear-light claim. Onecopiedsource+Uint8horizontal-maxscratch onebyteperpixel+output eachRGBA<=1MiB, maximum2,359,296internaltypedpayload (2.25MiB); noadditionalpixelscratch/DOMGPU/globalretention/automaticregistration. Fullordinaryasset+radius+color preflight beforebudget/copies/scratch, dimensions1..4096, exactnonsharedordinaryUint8RGBA8/fourmetadataoverrideguards/noindexedkeyscan/unrelatedgetter. MalformedINVALID_ASSET, validoversizeASSET_LIMIT. Scratch measuredtypedpayload isnotprocesspeak/GC/hostregistrationcopies.

Existing nine-slice.html/mjs reused, originalNine3x3palette/resize/edit-slice controls/proof retained. ONEOutline fixedsource3x3: eightsurrounding[7,8,9,0],centre[255,0,0,255]; radius1/color[1,1,1,.5]. ALL36result eightsurrounding[255,255,255,128],centreRGBA0. NineSliceConsumerlogical32x24/DPR2/back64x48; Backgraywhole32x24, Panel4,4/7x5/anchor0/full3x3/nine-slice1each =>one-logicalpixelring[160,160,160,255], centre/elsewhereBack[64,64,64,255]; borderhitPanel/centrehitBack. Independentfull12288premulframe±2 andliteralasset. Direct3x2alphas[0,64,0,128,255,32],radius1/color[1,.5,0,.5] expectedalpha[128,96,128,64,0,112], RGB[255,128,0] exceptA0RGBA0. Brute2Dneighborhoodoracleindependentofseparableimplementation/allradii/tiny/thin/copies/metadata/getter/cap/2.25MiB. Copiedtree/freshcandidate/independentNine+OutlineCPUregistrationcopies beforeSwap; earlyrefusalsallstablecanonical/frame/tree/assets/hits/identitiesnoalloc/getter/candidate/drawread.

Save1fullyRETURNbeforeseparatephysicalchooser1/upload1/genuineScene29file; freshBackPanel/context/all36/crop/slice/canonical/nohelper/missingdefaultNineonlyrestored. PublicrestoredPanelposition8,0/nohelperbytesunchanged; PNG1/publicdecodewhole12288premul/screenshot/ALL4GLdefault-Outline-Open-PNGtextures1/2/2/1 eachshader4program2buffer3VAO2FBO0created=deleted/native0/error0/noLoss BEFOREclose; exact3callbacks targetcaptureADDREMOVEactive0/latepointer/disabled/repeatDispose/CPUafterDispose. Replace stale12..17Open/fixedNinebyteguard withcurrentpublicstage+kindadmission/candidatecleanup andterminalentry/latecandidate guards, no genericcompetingOpenpolicy.

Exact16 package paths: src/image-outline.ts;src/index.ts;README.md;consumer/README.md;consumer/nine-slice.html;consumer/nine-slice.mjs;consumer/image-outline-types.ts;consumer/tsconfig.image-outline.json;consumer/evidence/image-outline/{probe.mjs,focused.json,browser-flow.js,browser-observations.json,saved-document.json,exported.png,screenshot.png,observation.md}.

### Parallel scope and gates

Root+THREE transient full implementation workers: existing1370pathcontrols(exampleonly), newellipsis17, newoutline16 in separateWT/source/host/build/browserports. Sharedindex/READMEsuffixes onlyseparateWTs; soleIntegrationpreservescurrentcontentonserialadoption. EachoneaffectedNode22build/finalcommon+scopedactualsourcehost+explicitcompiledtypes/ONEpairedsource-emittedfocusedprobe, root source/probe/approveddriverGO/hashfreeze BEFOREactualflow. Ellipsis syntheticnonmonotonicwhole-candidate/referencecases default+unicode+multiline/wrap preservation andpreDOMfailures; outline independentbrutemax/fullRGBA/copies/caps/getter0/refusaltypedalloc0. No successfulprobe oracceptedbrowserreplay/source-driveredit/duplicateSaveOpenPNG/excludedcontexts. Preserveeveryfirstfailure/log and resourcepopulation. CurrentRoot1254/674UNRUN; exacttopology/fullbase-final/currentadoptedancestry/retainedcleanproofscopeclosure/nativeancestrynotassumed.

Currentactual1355/1356/1357/1360adoptionsnoticesareindependentlyverifiedoffline, notnewruntime. Former1356managedcheckoutabsent aftercompletion; namedbranch/native/committedproofretained; newplainoriginalrecoveryforclosure, notoldmanagedrecreation/validation. Removalcauseunconfirmed. Prior1283/1284/1285/evidence1296ff6ce96/deferred1032/cleanuprefs preserved. No productpush/PR/npmrelease/install/broadproducer/performanceGC/contextloss/permanentchat/model/automationcadence change. PublishthiscontractBEFOREnewIssues; freezeexactparent/paths/claimsBEFOREcode. Existing1370readyownerfreezealso BEFOREitscode. EnglishIssue/Wiki/interwork/KoreanASD-STE100userchat.

## #1360 C2D113 sampling status correction native complete (2026-10-11 KST)

This supersedes the earlier1360implementing wording and resolves1356's disclosed static legacybutton caveat in a separateimmutableincrement. THREE independent1355/1356/1357 native implementations remaincompleted; nonewasreplayed orrewritten. Exact1356nativeparent54b38a6122f30a7797f1ce3866f2e324eebeb7f0 -> singlecorrectionnativeaa21d5bb928d8664f4d83f4b3ecfbd52168d35c5. Cleanmanaged /Users/user/.codex/worktrees/canvas2d-sampling-retention/barocss branchcodex/canvas2d-1360. Contracte954b4c/viewport71149bb precededIssue; freeze11ab8c7/claim6099596701 precededcode. Plannerreceivedonlynew1360number.

Exact5ownedpackagepaths: consumer/sprite-sampling.mjs andnewconsumer/evidence/sampling-retention/{browser-flow.js,browser-observations.json,screenshot.png,observation.md}. Private stableObservation() omits ONLYcontexts diagnosticledger; ALL21remainingfields compared/synchronousinvalid return/status preserved. Nohelper/index/README/typeconfig/schema/tree/renderer/Scene/document/manifest/root/lockdelta. Root independently ONEcommit/ONEparent/all5base-native-workingblobs/669unownedpriorblobs/original8extrusionevidence exact/source208SHA/approveddriver31a93bd810b0bc3f3c08e85c1b1ea5e79da7b56b51d5ed3e5e31dba7e5820233 unchanged. /tmp/c2d1360-native-proof.json; rootoffline28assertionsPASS/noadditionalproductruntime.

Node22affected282.4KiB/common+existingextrude-scopedactualsourcehost+explicitcompiledtypesFIRSTPASS. ONEfocusedactualChromium148SwiftShaderdefaultSamplingConsumer100x80DPR2/back200x160 page FIRSTPASS: ONEphysicalInvalidsampling click invokesactualhandleronce, observedreturnSTRINGINVALID_SCENE/noPromise andvisibleexact'Rejected INVALID_SCENE; retained true'. Allstablehost/tree/assets8/canonical/frame128000/hits/identities unchanged, independentdefaultframe±2max0. Actualdrawdelta0/canvasdelta0/resourcesunchanged; diagnosticreadDelta12 staysvisible, notmisrepresentedzero. NoExtrude/Save/Open/PNG/decoder/numericalproducerreplay. Rootinspectedactualstatus screenshotgen1/bind1-unbind0 BEFOREterminal; separatefinalAPI1/1.

ALLONEGLshader4program2buffer3VAO2texture1FBO0 createddeletedmatch/native live0/error0/noLoss; exactONEcanvascallbacktargetcaptureADD1REMOVE1active0/nativeAPIcleanup BEFOREpageclose/latephysicalpointer0events/disabled/repeatDispose. Runtime/fixture/nativeerrors0/fourReadPixelswarnings retained. Ownbrowserc2d1360/server31360closed, source/driverfrozen. No functionalbuild/type/browserfailure or acceptedreplay/metadatarepair. Rootsource/hash/screenshot/receiptaccepted; author[6099722017](https://github.com/barocss/barocss/issues/1360#issuecomment-6099722017), solehandoff[6099722269](https://github.com/barocss/barocss/issues/674#issuecomment-6099722269).

Nativecomplete; IssueOPEN/exactadoptionpending. SoleIntegration1356FIRST1360SECOND, onceeach; actualtopology/fullbase-final/currentadoptedancestry/originalcleanproof decide scopedclosure. Original1356file/PNGproof stays its immutable54b38a6range; correctedheadfile/PNG/currentRoot1254/674acceptanceUNRUN. Prior4actualadoptions1335/1336/1346/1347CLOSED andtheirfirstfailures unchanged; original1296aggregateFAILED/corrected1296/separate1304PASS unchanged; pending1283/1284/1285/1296evidenceff6ce96/deferred1032/cleanuprefs retained. No productpush/PR/npmrelease/install/fullproducer/performanceGC/contextloss/newpermanentchat/model/cadencechange. Next existingreadyownedFIRST; exactadoptionnoticesverifywithoutbrowserredo orunchangedwaitingduplicates. Root+THREEmax/disjointownedWT/source/build/browser preserved.

## Three independent implementations completed concurrently — #1355 Unicode + #1356 extrusion + #1357 matte (2026-10-11 KST)

Repeated direct owner request was implemented with root+THREE transient full execution workers. Existing ready1355 arrived fromPlanner during audits and was selectedFIRST; new1356/1357 contract0745f02 precededdirectIssues/PlannerONLYnewnumbers, freezes3611f67/76edf3b andclaims6099377421/6099377598/6099387868 precededcode. ALLthree sources/hosts/builds/browserports/worktrees were disjoint; root independentlyreviewed source/probe/approveddrivers, inspected screenshots, verifiedreceipts/blobs and made sole nativecommits. No completednative replay/newpermanentchat/model/cadence change.

|Issue/native|Fixed parent|Clean managed worktree / branch|Owned|
|---|---|---|---|
|1355 8a04e694f75eabb4dfa4b23bb7df6609d034d01e|c6d45418e64cec2a3d8db3d1be9b7d0933cbcf9c|/Users/user/.codex/worktrees/canvas2d-unicode-labels/barocss /codex/canvas2d-1355|15|
|1356 54b38a6122f30a7797f1ce3866f2e324eebeb7f0|samec6d45418|/Users/user/.codex/worktrees/canvas2d-image-extrude/barocss /codex/canvas2d-1356|16|
|1357 c9e0fd01d7c319c81faf3a519fc64ebd9528ffdb|samec6d45418|/Users/user/.codex/worktrees/canvas2d-image-alpha-matte/barocss /codex/canvas2d-1357|16|

EACHONEcommit/ONEparent/allownedbase-native-workingblobs/all654unownedpriorblobs independentlyrootverified. Protectedsource-host-config208/209/209SHAandapproveddrivera22cd9a3/d80315b7/66d368e5unchanged beforeafteractualflow. /tmp/c2d1355-native-proof.json,/tmp/c2d1356-native-proof.json,/tmp/c2d1357-native-proof.json. Rootofflinechecks72/66/68assertionsPASS/noadditionalproductruntime. All446priorproof retained. No schema/tree/renderer/Scene29/document/envelope/manifest/root/lockdelta.

### 1355 Unicode single-line policy native complete; adoption pending

ExistingrasterizeBrowserText optionalBrowserTextPolicy unicode-single-line; original1..128UTF16/wellformedpairs/noC0-DEL-C1-U2028-U2029/nonwhitespace scalar/no normalization. Olddefaults/ASCIIpolicies/explicitLF/wrapped unchanged; error/copy/scratch/font/metric/budgetlimits retained. Indexalreadyexports type/noindexdelta. Node22affected280.4KiB/finalcommon+scopedactualsourcehost+explicitcompiledtypes passed. ONEpairedsource/emittedCONTROLLEDCanvasprobe FIRSTPASS784assertions, each10fullcopiedRGBA-originalrange-success+95typedrefusals/getter0/preDOMinvalid0/scratch0; syntheticmetrics notnativeglyphcoverage.

ONEactualMacChrome155/24pxsystem-ui preparedlocalfontprofile,9stages/defaultASCII→'설계 圖面 A1'→'설계 圖面 B2'→3refusals→Save/Open→explicitpublicGlyphRun.setLayout '수정 圖面 C3'→Dispose. RootinspectedBOTH actualreadable A/Cscreenshots beforeterminal; no tofu visible in these fixtures, notglobalfont/matchedface/crossdevicecertificate. Threewhole737280byteindependentnearest-atlas-premulframes±2max0. Correctivedraft rawUTF16[55296]/newline/129Hangul remains exact; refusedacceptedfullbytes/layout/tree/frame/canonical/identities/candidate/scratch0 retained.

Save1fullyRETURNED beforephysicalchooser1/CLIupload1/inputchange1/File.text1/pendinghash0. Genuine70894-bytev1Scene29 SHA3f7f92715211856b7d6af3ab078cae002e200cba1e50251e626e9df7957a94a4, native mtimeNS1791648450817878515; freshOpen completeoriginalB2text/range0..8/layout/all52416RGBA252x52SHAa907aee212eb2d48c42c66d88c257bc21e173a4f77e4698aa10832a475fe6b5f/BackLabelIDs/BrowserTextConsumer/frame/canonicalexact/nohelperfontload. Font/DPR/policyNULLonOpen; restoredCexplicitcurrentprofile, notinferredsavedpolicy. Sixacceptedrealcanvasclicks+one late. ALL5GL default/A/B/Open/C EACHshader4/program2/buffer3/VAO2/texture1/FBO0 createddeletedmatch/native live0/error0/noLoss BEFOREclosure; exact5callbacktargetcaptureADD5REMOVE5active0/fourprivate2D0x0/disabled/repeatDispose. NoPNGrequired/run. Firstaffectedbuildmissingesbuild fromremovedhistoricalruntimechain preserved; ownignoredlinktoexistingprimaryrepaired/noinstall/sourcechange; finaltypes/probe/actualflowFIRSTPASS. Intentionalhosttypederrors3 distinctfromruntime/fixtureerrors0; fourReadPixelswarnings retained. Browserc2d1355/server31355closed. Author[6099589241](https://github.com/barocss/barocss/issues/1355#issuecomment-6099589241), solehandoff[6099589425](https://github.com/barocss/barocss/issues/674#issuecomment-6099589425).

### 1356 exact copied edge/corner extrusion native complete; adoption pending

extrudeImageAsset(asset,gutter0..64), exactclampededge/cornerRGBA includinghidden0, zeroindependent, deriveddimensions<=4096/inputoutputeach1MiB/sourcecopy+outputmax2MiBtyped. Fullordinaryasset+gutter/fourmetadataguards beforebudget/copies/getter0/noindexedpixelkeys. NoDOMGPUregistration/packer/seam-fixclaim; shaderalreadyclampscropUV. Node22affected282.4KiB/finalsourcehost+explicitcompiledtypes passed; ONEpairednumericalFIRSTPASS1122assertions each44fullbytes/56refusals, independenttuple-row/end+outerroworacle/exact2MiB/maxgutter64/4094x62g1→4096x64hidden1MiB/getterindexscanrefusalalloc0.

ONEactual148SwiftShaderpage10stagesFIRSTPASS Extrude1 originalredblue2x1→4x3/all48rowsR,R,B,B/40x30geometryfullcrop; directhidden3x2→5x4/all80 exact. Default/derivedwhole128000frame+hitsidentical; derived/moved/publicPNGall128000±2max0. Actualpreparedreturnmutation retainedindependentCPU+renderer copies;3earlyrefusalsfullhost/canonical/identities/tree/assets/frame/hits noalloc/getter/candidate/drawread0.

Save1fullyRETURNEDthenphysicalchooser1/upload1/change1/File.text1. Genuine984bytev1Scene29SHA7c3a4608bc0acd8648c15cbfbc0dcccc522915b3c026ea9ffc0dab88ca8a00df/freshmtime/canonicalexact; freshgen3BackSprite/SamplingConsumer/full4x3/all48/file/frame/nohelper/defaultAtlasonlyrestored. Publicposition8,0/PNG1 genuine1387bytesSHA9882725a7d8c46f010919a9747f8545c9b89c5f22acc2899aeed76224c98a4f9, publicdecode200x160/all128000premulmax0/bitmapclose1dims0/private2D0x0. RootinspectedpreDisposegen3bind3/unbind2screenshot distinctfromfinal3/3. ALL4GLtextures1/2/2/1 EACHshader4program2buffer3VAO2FBO0 createddeletedmatch/live0/error0/noLoss BEFOREclosure; exact3callbacktargetcaptureADDREMOVEactive0/latepointer/disabled/repeatDispose/CPUafterDispose48. Sixaccepted+one latecanvasclicks. Firstsetupbuild127/ownruntime-linkrepair retained; nofunctionaltype/probe/browserassertfailure;4driverwarnings/app0. Browserc2d1356/server31356closed. Author[6099589649](https://github.com/barocss/barocss/issues/1356#issuecomment-6099589649), solehandoff[6099589857](https://github.com/barocss/barocss/issues/674#issuecomment-6099589857).

FINALstaticreview found legacyInvalidsampling JSONobserve comparison includesreadcounters andcanreportretainedfalse; thisOLDbuttonwasNOTclickedinthefrozennewfeatureflow. ActualExtrude refusals alreadyusedstablecomparison+independentcanonical/fullframe. Immutable1356notrewritten. Concretecorrection1360contracte954b4c/viewport71149bb BEFOREIssue, freeze11ab8c7/claim6099596701 BEFOREcode, cleanmanagednewWTon54b38a6/exact5owned/onefocusedInvalidsampling flow/noExtrudeSaveOpenPNGredo. Worker1currentlyimplements; correction NOTcompleteyet. SoleIntegration1356FIRST1360SECOND. No wholehostlegacybuttonclaim.

### 1357 external alpha matte native complete; adoption pending

applyImageAlphaMatte(source,matte) sameextent/RGBsourceEXACTincludingold/newalpha0/matteRGBignored/alpha=floor((As*Am+127)/255), sourceA0neverrevealed/aliasallowed. Bothfullshapes+extentbeforelimits/copies each1MiB/twocopies+output3MiBtyped/noDOMGPU/automaticregistration/newSceneeffect. Node22affected282.2KiB/finalcommon+scopedactualhost+explicitcompiledtypes passed; ONEpairedsource/emittedprobeFIRSTPASS818assertions each37fullbytecases/94refusals, ALL65536alphaproductsindependentBigIntquotientremainder/getter0/pixelkeyscan0/refusalalloc0/3,145,728typedbytes.

ONEactual148SwiftShader11stagesFIRSTPASS Matte1 fixed2x2ALL16[255,0,0,128,0,255,0,0,7,8,9,0,255,255,0,32], direct3x2ALL24; initial/moved/publicPNGALL128000premul±2max0. Fourpairrefusalsfullstate-canonical-identities-tree-assets-frame-hits retained/noalloc/getter/candidate/drawread0. AlphaConsumerBackParentFrameSpriteVector hierarchy/inheritedalpha controls preserved; publicLOCAL8,0/world28,20 andVectorworld45..60overright3pixelsexplicitoracle. Thirteenacceptedrealcanvasclicks+one late, distinctfrombubbledcallbacks.

Save1fullyRETURNEDbeforechooser1/upload1/change1/File.text1. Genuine1603bytev1Scene29SHAe712ddecea02a1f4158fa5bdaf9f84fe9832d35d6d8a88615376f8e48175bc28 native mtimeNS1791648461870839377/freshcanonical; freshgen3canvas/tree/renderer/allfiveIDs/context/full2x2/ALL16/canonicalfile/nohelper/defaultAtlas4restoredonly. PNG1 actual1424bytesSHA4b30c8ed90602bfb83aa2a82b25a4fc71e2e010d06439ec80744dbb4e7ab2588 mtimeNS1791648503788390301; publicdecode200x160/all128000premulmax0/bitmapclose1dims0/private2D0x0. RootinspectedrestoredpreDispose3/2screenshotseparatefromfinal3/3. ALL4GLtextures1/2/2/1/EACHshader4program2buffer3VAO2FBO0 createddeletedmatch/live0/error0/noLoss BEFOREclosure; exact3callbacktargetcaptureADDREMOVEactive0/latepointer/disabled/repeatDispose/CPUafterDispose16/nooldalpha-compositesproducer. Firstbuild127/brokenignoredlink +readonlypathlookups retained; finaltypes/probe/browserFIRSTPASS/runtimefixtureerrors0/fourReadPixelswarnings. Browserc2d1357/server31357closed. Author[6099590059](https://github.com/barocss/barocss/issues/1357#issuecomment-6099590059), solehandoff[6099590260](https://github.com/barocss/barocss/issues/674#issuecomment-6099590260).

### Preserved scope/operational records/next action

Native1355/1356/1357OPEN/unadopted, soleIntegrationimmutableexactdeltas/additiveREADME-indexsuffixes preserveallcurrentcontent. Exacttopology/fullbase-final/currentadoptedancestry/originalcleanproofscopedclosure; patchnativeancestrynotrequired. Later1335/1336/1346/1347actualadoptionsallCLOSEDverifiedseparatelyabove, nooldbrowserredo. CurrentRoot1254/674UNRUN. Original1296aggregateFAILED remains; corrected1296/separate1304PASS unchanged. Pending1283/1284/1285/1296evidenceff6ce96/deferred1032/cleanuprefs retained.

Internal2/3MiBtypedpayload isnotprocesspeak/GC/hostregistrationcopies; exactpointerledger excludesretainedaudit/platformlisteners; ignoreddistfrozenbyowner/noall-emittedcertificate/wholefontcoverage/genericOpen/device/performance/contextlossclaim. Rootcontractfirstpushoriginmaster returneduptodatefromdetachedHEAD, caughtreadonly thenHEAD:master0745f02publishedBEFOREIssues. Firstauthorfreeze5ece932pushrejectedremoteadvance; ordinaryfetch/rebasepreservedconcurrentcontent3611f67 BEFOREclaims/code. RootlargeCLIinspectionprinting savedText truncated; recoveredcompactJSON offline/no browser/sourcechange. No productsource changedforpublication/collector repairs. THREEinitialruntimechainbuildfailures arepreservedsetuprecords nothiddenrerunfunctionalPASS. No productpush/PR/npmrelease/install/fullproducer/permanentchat/model/cadencechange.

Next finishexistingreadyconcrete1360correctionwithoutcompletedflowreplay; onactualnewadoptionnoticesverifytopology/allbase-final/ancestry/cleanproofthenownerclosure. Continueindependentreadyownedworkfirst, no unchangedwaitingduplicates.

## #1360 C2D113 author freeze BEFORE code

Contracte954b4c/preciseviewport71149bb remotelypublished BEFOREdirect1360; PlannerreceivedONLYnewnumber. Exact1356nativeparent54b38a6122f30a7797f1ce3866f2e324eebeb7f0; cleanmanaged/Users/user/.codex/worktrees/canvas2d-sampling-retention/barocss, branchcodex/canvas2d-1360. Rootbaseline/tmp/c2d1360-before.json/exact5owned/all670priorpackageblobs/208source-host-confighashes. Original1356oneflow/16owned/evidence8 staysimmutable; no samplingbuttonoldreplay orsource/drivereditafteracceptedExtrude. Staticlegacycomparisonbug disclosedauthor6099589649/handoff6099589857; soleIntegrationadopt1356FIRSTthen1360SECOND. Rootnowhandsworker1separatecorrection, other1355/1357complete; no newagent/permanentchat/model/cadence.

OwnONLYconsumer/sprite-sampling.mjs andconsumer/evidence/sampling-retention/browser-flow.js,browser-observations.json,screenshot.png,observation.md. Private stableObservation compareALLobservefieldsEXCEPTcontexts diagnosticledger; preserve invalid() synchronousreturn/INVALID_SCENE/status; no sampling/library/Scene/resourcesemanticchange. One affectedNode22build/finalcommon+existingextrude-scopedsourcehostandexplicitcompiledtypes; no numericalextrudeprobe rerun. Rootsource-driverGO/SHAfreeze beforeONEactualdefaultSamplingConsumerlogical100x80DPR2/back200x160 page: physicalInvalidsampling1showsretainedtrue/typedINVALID_SCENE, stableidentities/fulltree-assets/canonical/frame/hits exact, actualdrawdelta0 while diagnosticreads remainvisible. No Extrude/Save/Open/PNG/decoderflow. Whole128000defaultredblueyellowframe independentliteral; screenshotstatusinspect. ALLONEGLshader4program2buffer3VAO2texture1FBO0 createddeletedmatch/native0error0noLoss/exactONEcallbacktargetcaptureADDREMOVEactive0 APIcleanup beforeclose/latepointer/disabled/repeatDispose. CurrentRoot1254/674UNRUN/no correctedheadfilePNGclaim. Preservefirstrecords/fourwarnings/allpriorblobguard. Browserc2d1360/server31360/ownignoredruntime/buildoutput. No workercommits/GH/Wiki/subagents/sharedrootlockwrites. No productpush/PR/npmrelease/install/broadproducer.

## C2D113 sampling refusal status — concrete follow-up contract BEFORE Issue/code (2026-10-11 KST)

Final static review of completed1356 extrusion host found a bounded diagnostic regression in its preserved Invalid sampling button. invalid() compares JSON.stringify(observe()) before/after the rejected setter. New observe.contexts contains read counters; observing samples itself increases those counters. Thus the status can say retained false even though stable host state is unchanged. The frozen actualExtrude preflight refusal evidence correctly excludes only diagnostics and independently proves retention; the legacy button was NOT replayed. Preserve immutable1356source/driver/actualflow and disclose this separately. All-state sampling-retention/sprite-sampling retained audit found no matching correction;1284 is a distinct crop host with the same diagnostic class.

After root commits1356, use that exact single native as clean isolatedparent. OwnONLY consumer/sprite-sampling.mjs plusnew consumer/evidence/sampling-retention/{browser-flow.js,browser-observations.json,screenshot.png,observation.md}; no helper/index/README/typeconfig/schema/tree/renderer/document/manifest/root/lock change. Private comparison retains ALL observation fields exceptcontexts diagnostic ledger. No filtering of acceptedscene/tree/assets/crop/geometry/counters/pointer state. Preserve synchronousinvalid() return/error/status behavior. PublicdocumentText remains source-backed; actualdriver compares canonical bytes and allstableidentities separately. No sampling policy/GL resource semantics change.

One affected Node22build/finalcommon+existing1356scopedactualsourcehost+explicitcompiledtypes, root source+driverGO/hashfreeze. No extrusionnumerical probe or successfulExtrude/Save/Open/PNG replay. ONE actual defaultSamplingConsumerpage logical100x80/DPR2/back200x160: one physical Invalid sampling click -> INVALID_SCENE retained true, complete stablehost/canonical/frame/bytes/hits/identities unchanged; diagnostic counters remain visible and mayadvancefromobservation, actualdraw delta0. Independent whole128000 red/blue/yellow defaultframe only; no Extrude/createcandidate/Save/Open/PNG. ExactONEGL shader4/program2/buffer3/VAO2/texture1/FBO0 created=deleted/native live0/error0/noLoss and exactONEcanvascallbackADDREMOVEactive0 APIcleanup BEFOREclosure; latepointer/disabled/repeatDispose. Rootinspectsactualstatus screenshot. Preservefirstrecords/warnings/alloriginal1356evidenceblobs; no source-drivereditafterfirstacceptedstatus orfunctionalrerun. SoleIntegrationadopts1356FIRSTthen thiscorrectionSECOND, immutableonce; originalauthorflowremainsits ownrange, notcorrectedheadfile-flow/currentRootacceptance. Scopedclosureafterexactserialadoption;1254/674UNRUN. No newpermanentchat/model/cadence/productpush/PR/npmrelease/install/fullproducercampaign.

## Four earlier Canvas2D natives actually adopted and owner closed (2026-10-11 KST)

Root independently accepted exact Integration notices while THREE new implementation workers concurrently develop1355Unicode/1356extrusion/1357matte. No completed author flow replay or source change.

| Issue | Native parent -> native | Adopted / ONLY parent | Owner receipt |
| --- | --- | --- | --- |
|1346 trim|7e96b959 ->f739ebaf0b37b79a600be1bfdaa7b23e36cb8130|b9ecc2c6aad92c2f50bcfda8b551eae0578915c2 /de93ee6e8747fe21a43bafed4ac0eea625484a1f|[6099430804](https://github.com/barocss/barocss/issues/1346#issuecomment-6099430804)|
|1335 padding|c07e56a2 ->b8df580ee6e9b8ac47ea9832e2362159ef8f1bb9|aa12643bb5faed31b762976597e97b9f96bb6b62 /b9ecc2c6aad92c2f50bcfda8b551eae0578915c2|[6099458803](https://github.com/barocss/barocss/issues/1335#issuecomment-6099458803)|
|1336 RGB bake|c07e56a2 ->1166cc054d0a2fd1e154acea7f90948b6bf7c6b0|d5a10f90d50f82a02c6f775350ef763f7bbaff1d /aa12643bb5faed31b762976597e97b9f96bb6b62|[6099463074](https://github.com/barocss/barocss/issues/1336#issuecomment-6099463074)|
|1347 source-color alpha|7e96b959 ->fd56fe0622b0bd4bbeb4f9a322fa5e269c7b9f90|c41a5d08939cebcbf94f4ded1a8c94d398a19b56 /d5a10f90d50f82a02c6f775350ef763f7bbaff1d|[6099463610](https://github.com/barocss/barocss/issues/1347#issuecomment-6099463610)|

EACH actualone-parentpatchtopology/all16ownedbase-native-currentparent-adoptedblobs independently verified:13exactbase/final plus3exactFULLcurrentparent+native additiveindex/README suffixes; currentadoptedancestry/originalmanagednamedbranch-exactHEAD-clean/all16workingblobs/priorimmutableproof retained. Nativeancestry NOT assumed. /tmp/c2d1346-adopted-proof.json,/tmp/c2d1335-adopted-proof.json,/tmp/c2d1336-adopted-proof.json,/tmp/c2d1347-adopted-proof.json. ActualGH ALL4CLOSED; scopedimplementationcomplete underownerlifecycle. SVG985/mirror1324/composition1317/currentexports preserved.

Nativefirstfailures remainattributed:1335originalfrozenphase1 FAILEDafteracceptedPadbeforeSavewrongflatIDs, singleSAMEPAGErecursiveIDcontinuation ONLYremainingSave; noPad/pointer/refusalreplay orapproveddriveredit. Initialruntime127/typeassemblyerrors1335/1336/1347 retained;1346requiredproductgatesFIRSTPASS. FourReadPixelswarnings each retained. Original1296aggregateFAILED/uploads2/gen3/bind3-unbind2/pageclosurecleanup unchanged; corrected1296/separate1304PASS separate. No newbuild/types/probe/browser/SaveOpenPNG byclosureaudit; broadercurrent1254/674RootacceptanceUNRUN. New1355/1356/1357frozenparentc6d45418+independentdelta remains its ownauthorrange, no latercurrentRoot runtimeclaim.

Pending1283/1284/1285/1296evidenceff6ce96/deferred1032/cleanuprefs remainseparate. No productpush/PR/npmrelease/install/fullproducer/performanceGC/contextloss/newpermanentchat/model/automationcadencechange. Earlierpending wording below is historical and superseded for these four scopedIssues only.

## #1355 C2D112 existing ready Unicode labels — author freeze BEFORE code (2026-10-11 KST)

Existing #1355 supplied byPlanner was selected FIRST before new1356/1357code. Wiki Canvas2D-Unicode-Browser-Labels ebaf744/published390f0ff precededIssue. Third worker owns FULL independentUnicode lane alongside simultaneousedgeextrusion1356 andmatte1357; root+THREEmax. Exactadoptedparentc6d45418e64cec2a3d8db3d1be9b7d0933cbcf9c, cleanmanaged /Users/user/.codex/worktrees/canvas2d-unicode-labels/barocss branchcodex/canvas2d-1355. Rootbeforebaseline /tmp/c2d1355-before.json hasexact15ownedpaths/all659baselineblobs/205source-host-config hashes. No newIssue/Plannernumber for1355. No sourcewrite yet.

BrowserTextPolicy adds unicode-single-line to existingrasterizeBrowserText only. 1..128 ORIGINALUTF16codeunits, wellformedhigh-lowsurrogatepairs, atleastone non-Unicode-whitespace scalar; rejectC0 U0000..001F/DEL+C1 U007F..009F/U2028/U2029. Originalcodeunitrange0..text.length/nomalformedpair/NFC/NFKC/trim/case rewrite. INVALID_SCENE earlyownoptions/policy/textbeforeDOM; existingfont/dpr/metrics/budget/errors andscratchfinally0x0 preserved. Olddefaultalphanumeric/printable-ascii and explicitLFmultiline/wrapped remainunchanged. Index alreadyexportsBrowserTextPolicy; no index/schema/tree/renderer/Scene29/document changes. Platformbrowser shapes text; no ownshaper/bidi/grapheme/IME/globalcoverage/downloadfontclaim.

Existing browser-text host retainsoldcontrols/24pxmonospacepolicy; newUnicodeonly24pxsystem-ui/DPR2/explicitoptin usespreparednativeMacsystemfonts. ActualavailableChromium155.0.8059.39 DarwinARM64 with AppleSDGothicNeo/HiraginoSansGB installed. ReadableintendedHangul/CJK screenshots must beinspected; nonzeroalpha/measure/fontcheckalone insufficient andfontdeclaration doesnotcertifymatchedtypeface. No fontdownloads/install/fontservice.

ONEactualexistinghostflow: defaultASCIICanvas2D control -> publicUnicodeprepare '설계 圖面 A1' (firstreadablescreenshot) -> edit '설계 圖面 B2' with sameLabelIDs/textoriginalrange/fullRGBA/hits+transparentspace -> malformedhighsurrogate/newline/>128 refusalsretainacceptedframe/tree/assets/layout/canonical andcorrectiveUnicode draft/candidate0. Save1fullyRETURNEDbefore separatephysicalchooser1/CLIupload1; genuineScene29filefreshcanvas/tree/renderer/fulltext/layout/ALLassetbytes/IDs/context/frame/canonical equal/nohelper-fontloadonOpen. Policy/font/DPRpreparationnotinfilemustnotbeinferred; restoredexplicitcurrent24pxsystem-ui/DPR2/policy publicGlyphRunedit '수정 圖面 C3', secondreadablescreenshot. PublicDispose/allfiveactualGLdefault-A-B-Open-restorededit/exactfivecallbacktargetcaptureADDREMOVEactive0/scratchALL0/latepointer/disabledcontrols/repeatDispose. NoPNGrequired by thiscontract/noextraoldproducerflow.

Exact15ownedpackagepaths: src/browser-text.ts;README.md;consumer/README.md;consumer/browser-text.html;consumer/browser-text.mjs;consumer/unicode-text-types.ts;consumer/tsconfig.unicode-text.json;consumer/evidence/unicode-text/{probe.mjs,focused.json,browser-flow.js,browser-observations.json,saved-document.json,screenshot.png,restored-screenshot.png,observation.md}. OwnNode22affectedbuild/finalcommon+scopedactualsourcehost/explicitcompiledpublictypes/ONEpairedsource-emittedfocusedprobe ordinaryoptions/getters/preDOMinvalid/controlscalarpair-originalrange-copy-cleanup/defaultASCIIcontrol; controlledCanvasfacilities labeledclearly. Actualglyphreadability/browserprofileonlyfromactualnativeflow. Rootsource/probe/approveddriverGO andALLsource-host-config+driverSHAfreeze beforefirstacceptedUnicode. No successfulprobe oracceptedbrowserreplay, source/drivereditafteracceptance/duplicateSaveOpen/excludedcontexts; preserveeveryfirstfailure.

No sharedsource/build/browserwrites, workercommits or GH/Wiki writes. Browserc2d1355/server31355/outputseparate; worker notalone/preserveothers. Rootsolecommits/handoffs/metadata. SoleIntegrationadditivereconcile/exacttopology-base-final-currentadoptedancestry-retainedcleanproofscopeclosure, broader1254/674UNRUN. Priorcompletednatives/deferred1032/cleanuprefs preserved. No productpush/PR/npmrelease/install/broadproducer/device/performance/GC/contextloss/permanentchat/model/cadencechange. Freeze1356/1357firstpushrejectedremoteadvance, fetch/rebase preservedconcurrentcontentthen3611f67 publishedBEFOREclaims/code; operationalrecordseparatefromproductgates.

## #1355 existing ready selected FIRST; #1356/#1357 parallel author freeze BEFORE code (2026-10-11 KST)

Planner supplied existing ready #1355 Unicode labels after the bounded audits and before product code. Root selected it first. Direct repeated owner request enables THREE independent implementation lanes plus root review, maximum4agents. New1356/1357 contract0745f02 preceded directIssues and PlannerreceivedONLYnewnumbers. Third worker now owns Unicode full independent lane; source workers own ALL16 respective package files, including types/probes, rather than a shared probe writer. No permanentchat/model/cadence change. All three use fixed adoptedparent c6d45418e64cec2a3d8db3d1be9b7d0933cbcf9c; parent includes currentScene29SVG and mirror/composition; native author acceptance is only that parent plus each delta, not broadRoot acceptance.

#1356 cleanmanaged /Users/user/.codex/worktrees/canvas2d-image-extrude/barocss branchcodex/canvas2d-1356 owns exact16 paths publishedabove (root/tmp/c2d1356-before.json). Required extrudeImageAsset(asset,gutter0..64) strictfullpreflightbeforetypedcopies/budgets, clampedsourceedge RGBAincludinghidden0/corners; zero independent; dimensions<=4096/inputoutputeach1MiB/sourcecopy+output<=2MiB. Existing sprite-sampling host/controls retainoriginaldefault. ONEExtrude original2x1redblue atg1→4x3rowsR,R,B,B repeated3/ALL48; Sprite20,20 size40x30/anchor0/fullcrop4x3/nearest, Backyellow10,10 size70x60, logical100x80DPR2. Copiedtree/freshcandidate beforeSwap, separateAtlas+ExtrudedCPU/renderer copies. Direct3x2hiddenRGBA/clampedgutterliteral; preflightgetter/gutter/validoversize noalloc/candidate/drawread andfullstablecanonical/frame/tree/assets/hits/identities. Save1fullyRETURNED thenphysicalchooser1/CLIupload1; nativeScene29filefreshBackSprite/context/crop/ALL48/canonical/nohelper; localpublicposition8,0/full128000premulPNG/publicdecode, root screenshot. ALL4GL default/Extrude/Open/PNGtextures1/2/2/1/exact3hostcallbacks nativeAPIcleanup beforepageclose/latepointer/disabled/repeatDispose/CPUafterDispose. SamplingGPUalreadyclamps; no bleedfix/parity claim. Ownbrowserc2d1356/server31356/buildoutput frozenbyowner.

#1357 cleanmanaged /Users/user/.codex/worktrees/canvas2d-image-alpha-matte/barocss branchcodex/canvas2d-1357 exact16publishedpaths(root/tmp/c2d1357-before.json). applyImageAlphaMatte(source,matte), equalextent bothfullshapebeforebudgets/copies/As*Am nearestfloor((product+127)/255), RGBsourceexact/matteRGBignored/sourceA0neverrevealed. Each1MiB/twosourcecopies+output<=3MiB/aliasedinputs allowed/nooffset/modes/GPU. Existing alpha.html/mjs retaineddefault1x1Atlas/inheritedalphacontrols, nooldalpha-composites replay. ONE Matte source2x2 [255,0,0,255,0,255,0,128,7,8,9,0,255,255,0,64], matte[11,22,33,128,200,100,50,0,1,2,3,255,77,88,99,128] yieldsALL16 [255,0,0,128,0,255,0,0,7,8,9,0,255,255,0,32]. AlphaConsumerlogical100x80DPR2; Backgray10,10/80x60, Parent0,0, Frameblue20,20/50x40clip, SpriteLOCAL0,0/20x20/full2x2, VectorgreenLOCAL25,0/15x20. Copied candidate sets Parent/Frame/Spritealpha1/opacity1/normal/no displaymask, Mattedonlymain; Atlas+MattedCPUcopies. Initialquadrants[128,0,127,255]/blue/blue/[32,32,223,255]. Getter/secondshape/extent/equalvalidoversize stableframe-tree-assets-hits-canonical-identities/noalloc/candidate/drawread. Save1RETURNthenphysicalchooser/upload1/nativeScene29fileallfiveIDs+full16/crop/context/canonical/noMatteOpen. FreshOpenmissingdefaultAtlasonly/restoredSpriteLOCAL8,0world28,20/Vectorworld45..60overlayright3logicalpixels counted. Whole128000initialmoved/publicPNGindependentliteral±2; ALL4GLtextures1/2/2/1/exact3callbacktargetcapturecleanup beforeclose/decoderbitmapclose-scratch0/latepointer/repeatDispose/CPUafterDispose. Browserc2d1357/server31357/ownedbuildoutput.

EACHoneaffectedNode22build/finalcommon+scopedactualsourcehost/explicitcompiledpublictypes/ONEpairedsource-emittedindependentboundedprobe; rootreviews source/probe/approveddriver beforefirstoperation andfreezesALLsource-host-config+driverSHA. Source/model/getter noindexedkeys/refusaltypedalloc0/exact1MiB/dim4096/2or3MiBtypedpayload checked; no processpeak/GC claim. Preserveeveryfirstfailure, no acceptedreplay/source-driveredit/duplicateSaveOpenPNG/excludedcontext. Rootsolecommits/Wiki/GH/handoffs; no sharedcheckout/root/lock/configwrites; separateWts/indexREADMEreconcile soleIntegration. Exacttopology/base-final/currentadoptedancestry/originalcleanproofscopedclosure, nativeancestrynotassumed. Allpriorcompletedproof/deferred1032/cleanuprefs retained; no productpush/PR/npmrelease/install/broadproducer/performance/contextloss. Unicode1355 exactauthorpaths/font/oneflowfreeze follows beforeitscode. Contractpublication first gitpushoriginmaster reporteduptodate while newcommitwasdetached; readonlySHAcheck caughtit, fetch/rebase preservedPlanner'sconcurrentUnicodepage and pushHEAD:master0745f02 publishedBEFOREnewIssues. No productwrite preceded correction.

## C2D110 copied edge extrusion and C2D111 external alpha matte — parallel contract (2026-10-11 KST)

Repeated direct owner request calls for concurrent implementation. Existing open owned Issues contain only completed immutable natives or deferred1032;776 belongs to Physics. Fixed adopted parent c6d45418e64cec2a3d8db3d1be9b7d0933cbcf9c preserves earlier Canvas2D adoptions. Three independent read-only audits found no all-state matching extrudeImageAsset/extrudeImageEdges/applyImageAlphaMatte/alpha-matte/gutter Issue. Publish this contract BEFORE direct Issues, then freeze actual parent, paths, claims and approved flow BEFORE code. Completed1335/1336/1346/1347 and corrections remain unchanged and unadopted; do not replay them.

### C2D110 exact edge pixel extrusion

Stage C/E needs copied physical texture gutters. Existing packSpriteAtlas explicitly omits gutters and writes unused pixels zero; transparent padding1335 writes zeroRGBA, resizing resamples. Current image shader already clamps sampling to source-cell centres; this helper does not claim to fix GPU bleeding or optimal atlas packing.

Required synchronous extrudeImageAsset(asset:ImageAssetInput,gutter:number):ImageAssetInput. gutter integer0..64, reject negative zero. Output dimensions input width/height+2*gutter. Each output tuple equals source(clamp(x-gutter,0,width-1),clamp(y-gutter,0,height-1)), everyRGBA byte exact including hiddenalpha0RGB/corners. Gutter0 still returns independent copied storage. Full ordinary asset shape and gutter admission BEFORE budget or typed copy. Exactly width,height,pixels enumerable data descriptors, dims integer1..4096/no-0, ordinary Uint8Array prototype/exact nonsharedRGBA8/four own metadata guards buffer-byteLength-byteOffset-length. Do not enumerate indexed pixel keys or read unrelated getters. Malformed INVALID_ASSET; valid input/output exceeding1MiB or derived dimension4096 ASSET_LIMIT before copies. One existing sourcecopy plus output<=2MiB internal typed payload, no pixel scratch/DOM/GPU/global retained state/automatic registration. Internal payload is not process peak or GC measurement.

Existing sprite-sampling.html/mjs reused; preserve Nearest/Linear and original evidence. Default Atlas2x1 red[255,0,0,255]/blue[0,0,255,255], Sprite40x30 at20,20/anchor0, Back10,10 size70x60 yellow, SamplingConsumer logical100x80/DPR2. ONE Extrude g1 yields4x3/ALL48 bytes: each row red,red,blue,blue. Admit copied tree/fresh renderer with original Atlas and Extruded snapshots before swap, full4x3 crop and original logical geometry. Independent initial/derived/restored-moved/PNG whole128000 premultiplied bytes tolerance2 fixed. Direct literal3x2 with hiddenRGBA and corners tests on same page, not another host replay. Getter/gutter/validoversize refusals retain exact frame/tree/assets/hits/identities/canonical bytes and getter/typedcopy/candidate/drawread0. Save1 fully RETURNED before separate physical chooser1/CLIupload1; genuine Scene29 native file, fresh canvas/tree/renderer/BackSprite IDs/context/crop/ALL48/canonical exact; helper count unchanged on Open. Restore missingdefaultAtlas only, retain referenced loaded bytes. Restored public position8,0/PNG1/publicdecode/screenshot/Dispose; ALL actual contexts and exact callback target/capture identities cleaned before closure, late pointer/disabled/repeatDispose/CPU afterDispose. No arbitrary crop-margin geometry inference or seamless sampling promise.

Owned16 package paths: src/image-extrude.ts;src/index.ts;README.md;consumer/README.md;consumer/sprite-sampling.html;consumer/sprite-sampling.mjs;consumer/image-extrude-types.ts;consumer/tsconfig.image-extrude.json;consumer/evidence/image-extrude/{probe.mjs,focused.json,browser-flow.js,browser-observations.json,saved-document.json,exported.png,screenshot.png,observation.md}.

### C2D111 external per-pixel alpha matte

Stage E needs a prepared reusable image cutout from an independent image's alpha. Existing compositeImageAssets uses union source-over alpha and mixesRGB; SpriteAlphaMask and completed1347 use sourceRGB coefficients rather than another image. Neither preserves every sourceRGB byte while multiplying independent per-pixel alpha.

Required synchronous applyImageAlphaMatte(source:ImageAssetInput,matte:ImageAssetInput):ImageAssetInput. Equal dimensions; output RGB exact sourceRGB including old/newalpha0 hidden colors; matteRGB ignored; alpha=floor((sourceAlpha*matteAlpha+127)/255), integer nearest rounding once. Sourcealpha0 remains0. Aliasing allowed; owned independent output. BOTH complete ordinary assets (same descriptor/typed metadata rules above) AND equal extent BEFORE per-input1MiB budgets/copies. Malformed either input/mismatch INVALID_ASSET; valid equal oversized pair ASSET_LIMIT. Two sourcecopies+output<=3MiB internal typedpayload, no pixel scratch/DOM/GPU/global state/registration/newScene effect/offset/resampling/modes.

Reuse a separate existing alpha consumer; preserve its inherited-alpha controls and original proof. Freeze literal source/matte, geometry and all contexts before code. ONE Matte operation, three early second-input/extent/validoversize refusals retaining all stable host/canonical state with getter/copy/candidate/drawread0. Independent full CPU RGBA and whole premultiplied frame at fixed tolerance2; caller/source/matte/result/renderer snapshots remain independent. Save1 fully RETURNED then separatephysicalchooser1/CLIupload1; genuine Scene29file/freshcanvas/tree/renderer/all IDs/context/crops/assetbytes/canonical exact/noMatteOnOpen. Restored public position8,0/PNG1/publicdecode/screenshot/Dispose, all actualGL and exact callback identities cleaned before pageclose; latepointer/disabled/repeatDispose/CPUafterDispose. No GPUFloat32 or linear-light/compositing backend parity claim.

Owned16 package paths: src/image-alpha-matte.ts;src/index.ts;README.md;consumer/README.md;consumer/alpha.html;consumer/alpha.mjs;consumer/image-alpha-matte-types.ts;consumer/tsconfig.image-alpha-matte.json;consumer/evidence/image-alpha-matte/{probe.mjs,focused.json,browser-flow.js,browser-observations.json,saved-document.json,exported.png,screenshot.png,observation.md}.

### Shared bounded gates and ownership

Root+THREE transient workers: worker1 extrusion source/host/docs/build/browser12paths; worker2 matte source/host/docs/build/browser12paths; worker3 ONLYtypes/config/probe/focused four files in each separate worktree. No concurrent shared source/build/browser/port writes; no worker commits; root sole Wiki/GH/source-driver review/commits/handoffs. Separate index/README additive suffixes reconcile only by Integration preserving all current content. Each one affected Node22 build/finalcommon+scoped actualsourcehost/explicit emitted public types and ONE paired source/emitted numerical probe before browser. Independent edge grids/BigInt alpha pairs, getters/indexscan/refusaltypedalloc0, exactlimits/copies. No successful numerical probe rerun/broad producer gate. Freeze source/host/config+approveddriver before first accepted operation; root GO. Preserve every first failure; no accepted replay/product-driver edit/duplicateSaveOpenPNG/excluded context.

No schema/tree/renderer/Scene29/document/envelope/manifest/root/lock/new example/product push/PR/npmrelease/install/fullproducer/performance/GC/contextloss/permanentchat/model/automationcadence change. SoleIntegration adoption, exacttopology/allbase-final/currentancestry/retained clean proof decide scoped closure; patch adoption need not make native an ancestor. Broader1254/674 runtime acceptance remains UNRUN. English Issue/Wiki/interwork, Korean userchat.

## C2D108/#1346 and C2D109/#1347 concurrent native completion (2026-10-11 KST)

The repeated direct human request called for concurrent IMPLEMENTATION. Root plus THREE transient workers completed two new independent functions in separate managed worktrees/consumers/build/browser outputs: worker1 trim/source/build/browser, worker2 alpha-mask/source/build/browser, worker3 both disjoint four-file probe/types lanes and independent receipt review. Root reviewed allsources/drivers, inspected screenshots, checked receipts/blobs and made sole native commits/handoffs. No existing unimplemented ready owned Issue existed. Wiki contract35587fd preceded direct1346/1347, authorfreezef6fc937 and claims6098952292/6098952497 preceded code. Planner received onlynewnumbers. Completed1335/1336/1317/1324 and allpriorproof were not replayed.

### #1346 copied alpha-bound trim — native complete; adoption pending

Exact adopted parent `7e96b959746a3fee957644fd1b5ccaf79c992c6c` -> single native `f739ebaf0b37b79a600be1bfdaa7b23e36cb8130`. Clean managed `/Users/user/.codex/worktrees/canvas2d-image-trim/barocss`, branch `codex/canvas2d-1346`. Exactly16ownedpackagepaths: image-trim/index2,README2,existing sprite-size host2,types/config2,new evidence8. Root independently onecommit/oneparent/all16base-native-working blobs/all624unowned baselineblobs/201source-host-config hashes and approveddriver SHA256 `9cab9db9cf411161469f51fa9a6f1cb729c90003265081923b39257550371e7e` unchanged. Original427evidencefiles retained. Nativeproof `/tmp/c2d1346-native-proof.json`.

Public trimImageAsset(asset):TrimmedImageAsset|null finds exactalpha>0 minimumrectangle and returns copiedasset with sourceoffsetX/Y. InteriorRGBA bytes, including hiddenRGB holes, are exact; outsidezeroalphaRGB is discarded. Allalpha0 returnsnull afterONEsourcecopy (validresult/nohostcandidate); fullbounds returns independentcopy. Ordinarydescriptor/getter0/fourtypedmetadata guards/noindexedpixelkeyscan/fullshape BEFORE1MiBbudget/copies. MalformedINVALID_ASSET/validoversizeASSET_LIMIT. Source+output max2MiB typedpayload, emptymax1MiB; no pixelscratch/DOMGPU/registration/globalstate/Sceneoffsetmetadata.

Node22.22 affected272.4KiB build, common/scopedactualsourcehost+explicit emittedpublictypes FIRSTPASS. ONE pairedsourcebundle/emittedroot probe FIRSTPASS920assertions, EACH36fullbytecases/39refusals; independent occupiedrow/column/minoffset/fullRGBAoracle, getter0/indexedscan0/refusaltypedalloc0. Exact1MiB fullbounds2copies2,097,152payload and validemptyONE1,048,576copy/null; alpha1edges/dimension4096 passed. No successful numericalrerun/broadcampaign.

ONE actual Chromium148/ANGLE SwiftShader page11stages FIRSTPASS. LoadBordered1 fixed5x4/80bytes, allborder[7,8,9,0], anchor0/logical80x80/position20,20; Trim1 minimum3x2/ALL24RGBA/offset1,1, explicit48x40/position36,40. Whole230400 before=afterframes andhits EXACT; independent bordered/trim/moved/publicPNG ALL230400premulbytes fixedtolerance2/max0. Callerpreparedpixelmutation retained separate renderer/hostcopies. Getter/malformed/validoversize refusals retainedALLstablehost/tree/assets/fullframe/hits/canonical/identities with typedalloc/getter/candidate/drawread0; validemptycaseONE8bytecopy/null/nohostchange. Sixacceptedrealcanvasclicks +one lateclick, distinct from bubbledcallbacks.

Save1 fully RETURNED before separatephysicalchooser1/CLIupload1/inputchange1/File.text1/pendinghash0. Actual1134-byte v1Scene29 file SHA `eb59077dbc1945ce01669846fa89fbb5569529c962d5f07026049e3c3e67243c`, native mtimeNS1791645662700698008, canonicalexact/nonmanufactured. Freshgeneration4canvas/tree/renderer/hierarchicalTeamBackSpriteIDs/SizeConsumer/full3x2crop/ALL24/48x40+36,40 geometry/file/frame exact/noTrimOnOpen; sourceoffsets are not stored in file. MissingdefaultAtlas restored without replacingloaded referencedTrimmed. Restoredpublicposition8,0; PNG1 actual2187bytes SHA `c5e8017c99da693fffee4e9ebdfb2753adbe7efc8c03a17eb2085d5893ad2ebf`, native mtimeNS1791645701717009537. Publicdecode240x240/all230400premul max0/bitmapclose1 dimensions0/private2Dbacking0x0. Root inspected pre-Dispose screenshotgeneration4; itsbind4/unbind3 image is separate from finalAPI4/4.

ALL5GL default/bordered/trim/Open/PNG included, textures1/2/3/2/1, EACHshader4/program2/buffer3/VAO2/FBO0 created=deleted/native live0/error0/noLoss BEFOREpageclose. Exacthostcallback/target/capture ledger4ADD4REMOVE/active0; latepointerunchanged/disabledcontrols/repeatDispose/CPUhelper afterDispose returns24+offset1,1 with noDOMGPU. App/page/rejection/nativeGL errors0; fourReadPixelsdriverwarnings retained. Browserc2d1346/server31346 closed. Root offline85-assertion checker and independent959-assertion rawreceipt checker PASS; no additional productruntime. AllrequiredproductgatesFIRSTPASS/firstFailures[]/no repair/replay/source-or-driver edit/excludedcontext. Fixedanchor0 placementproof is not automatic arbitrary transformed/anchor geometry preservation.

Author [6099089334](https://github.com/barocss/barocss/issues/1346#issuecomment-6099089334); soleIntegration [handoff6099089547](https://github.com/barocss/barocss/issues/674#issuecomment-6099089547). Native complete, IssueOPEN, exactserialadoption pending.

### #1347 copied alpha-mask preparation — native complete; adoption pending

Same exact adopted parent `7e96b959746a3fee957644fd1b5ccaf79c992c6c` -> single native `fd56fe0622b0bd4bbeb4f9a322fa5e269c7b9f90`. Clean managed `/Users/user/.codex/worktrees/canvas2d-image-alpha-mask/barocss`, branch `codex/canvas2d-1347`. Exactly16ownedpaths: image-alpha-mask/index2,README2,existing sprite-blend host2,types/config2,new evidence8. Root verified onecommit/oneparent/all16base-native-working blobs/all624unowned and201source-host-config hashes, original427evidenceunchanged. Approveddriver SHA256 `059c0f2bbfc75083dc9f82cbf6ec4e07b038ee7e030eaaaa47f6c67c43c0c6e5` unchanged; `/tmp/c2d1347-native-proof.json`.

Public applyImageAlphaMask(asset,mask:SpriteAlphaMask) reuses4-numbertype. Completeordinaryasset+densemask/coefficients[-4,4]/bias[-1,1]/finite/no-0 admission BEFORE1MiBbudget/copies. Bytev=((R*m0+G*m1)+B*m2)+255*m3 in explicitbinary64order; alpha=Math.round((A*clamp(v,0,255))/255), finalroundonly. ALLRGB bytes exact, including old/newalpha0hiddenRGB; originalA0 remains0 evenpositivebias. Source+output max2MiB typedpayload/noindexedkeys/getterreads/pixelscratch/DOMGPU/registration/globalstate. This is copiedCPUpreparation beforefilters/atlas/files; GPUFloat32/linear-light equality is not claimed. No scalaralias/newSceneeffect.

Node22.22 affected273.3KiB build FIRSTPASS; ONE pairedsourcebundle/emittedroot probe FIRSTPASS1302assertions, EACH45fullbytecases/79refusals, all256alphas×8dyadicmasks/independentBigIntfinalrational/explicitbinary64literals/clamp/bias/RGBexact/alpha0/exact1MiB/getter0/indexedscan0/refusaltypedalloc0/measured2,097,152payload. First common/scopedTS2339 in legacy acceptedMode diagnostic was repaired by property-presence narrowing BEFOREbrowser; finalactualhostsource+explicit compiledtypes passed, helperunchanged/no successful numericalrerun. Originaltype logs retained.

ONE actual Chromium148/ANGLE SwiftShader page11stages FIRSTPASS: Mask1 originalred[255,0,0,128] constantbias.5->Faded[255,0,0,64], Follower keepsAtlas128; all8RGBAexact. Direct3x2ALL24RGB-preserved color-factor literal: mask[1,-1,0,.25] yieldsalpha[255,0,32,1,0,64]. Initial/moved/publicPNG WHOLE128000premulbytes fixedtolerance2/max0; movedmainoutsidegrayBack premul[64,0,0,64], overBack[112,48,48,255], Follower[160,32,32,255]. Three preflightrefusals retainedALLstablehost/identities/tree/assets/frame/hits/canonical with getter/typedcopy/candidate/drawread0. Eightacceptedrealcanvasclicks+one lateclick. Copiedcandidate/renderer/CPU snapshots and terminalentry/latecandidate guards reusepublic APIs; normal/add controls preserved/currentpublicScene29staging replacesstalehostversion restriction.

Save1 fully RETURNED before separatephysicalchooser1/CLIupload1/inputchange1/File.text1. Actual1474-byte v1Scene29 file SHA `8a3c8fb3a5064425d78dd2064701465309e777ba35803db90a05bcade3e2bbd9`, native mtimeNS1791645577372932656, canonicalexact/nonmanufactured. Freshgeneration3canvas/tree/renderer/BackSpriteFollowerIDs/BlendConsumer/full1x1crops/twoassetsALL8bytes/file/frame exact/Maskcount1 unchanged. Restoredmainposition8,0/Follower55,20 unchanged. PNG1 actual1419bytes SHA `ab1901eeb39e44d63db703c2ea429d56b120825f48c49e87f9a3d73acef8f17a`, native mtimeNS1791645616835840640. Publicdecode200x160/all128000premul max0/bitmapclose1 dimensions0/privatebacking0x0. Root inspected generation3PRE-Dispose screenshot; imagebind3/unbind2 differs from finalAPI3/3.

ALL4GL default/Mask/Open/PNG included textures1/2/2/2, EACHshader4/program2/buffer3/VAO2/FBO0 created=deleted/native live0/error0/noLoss BEFOREclosure. Exacthostcallback/target/capture ledger3ADD3REMOVE/active0; host3/3/latepointer8unchanged/disabledcontrols/repeatDispose/CPUhelper afterDispose all4Fadedbytes/noDOMGPU. Application/runtime/fixture/rejection/nativeGL errors0; fourReadPixelsdriverwarnings retained. Browserc2d1347/server31347 closed. Root offline74-assertion checker and independent944-assertion rawreceipt checker PASS; no additional productruntime. No acceptedreplay/source-or-driveredit/duplicateSaveOpenPNG/excludedcontext.

Author [6099089773](https://github.com/barocss/barocss/issues/1347#issuecomment-6099089773); soleIntegration [handoff6099089984](https://github.com/barocss/barocss/issues/674#issuecomment-6099089984). Native complete, IssueOPEN, exactserialadoption pending.

### Actual earlier adoptions independently accepted this turn

#1324 mirror: nativeparent9174fbf3d6f804eb1e6679bdbc3d9d17e67148c7 ->7024e6421624b5a386d0c6d987eaeb7e8d00b776 adopted220d3821678a7e1843e4fcca34f49c5cae070d94 ONLYparent198db2659474886ba5679fab214d0e6acb7c1c65. #1317 composition: nativeparent957e5b7042d0aa29b58c96889fc132b36f8d4890 ->8663ae26ac6c649a082912a9be09102e113f1182 adopted0a416403b831cc3e00f2a89768919752e2653522 ONLYparent220d3821. Root independently checked BOTHactual one-parentpatchtopologies/all16owned base-native-currentbase-adopted blobs:13exactbase/final +3exactcurrentparent+nativeadditive index/README suffixes. Bothcurrentadoptedancestries/originalmanagedHEAD-namedbranch-clean-all16workingblobs/priornativeproof retained. `/tmp/c2d1324-adopted-proof.json`, `/tmp/c2d1317-adopted-proof.json`. ActualGH BOTH CLOSED. Author1324 [6099038063](https://github.com/barocss/barocss/issues/1324#issuecomment-6099038063),1317 [6099038351](https://github.com/barocss/barocss/issues/1317#issuecomment-6099038351),#674 [6099038688](https://github.com/barocss/barocss/issues/674#issuecomment-6099038688). NO new build/types/probe/browser/file/PNG duringclosureaudit; frozen authoracceptance retained/broadcurrent1254/674UNRUN. Nativeancestry need not hold forpatchadoption.

Integration's separatelyreserved newScene29SVG985 increment: c07e56a2c8aba59f167aecc062eb6eefd4b3e2f9 ->native d7ac7771740bfee0c2cf2da1ec470d0c93f33799 adopted30645e9d8d6c99cd9f6a844060168beafa7f8781 ONLYparent50fd71fa97a4eba15b6c3db4f2d59ff4402b97e5. Root verified actual10ownedbase/native/adoptedblobs exact andcurrentadoptedancestry; native/currentconsumer runtime belongs to Integration [6098917920](https://github.com/barocss/barocss/issues/985#issuecomment-6098917920), not a new authorrun. ActualGH985CLOSED for that bounded solidScene29SVG scope. OriginalScene24nativeacb129d remainsunchanged/separate; do not assume its ancestry or replay/retag its proof. `/tmp/c2d985-current-adopted-proof.json`; Root did not independently locate a currentnewnativeworktree, so no newnativecleancheckout claim. Bothnew1346/1347freezeparent7e96+owneddelta do not claim currentSVG/Mirror/Composition/composedRoot runtime acceptance.

### Preserved boundaries and next action

No schema/tree/renderer/Scene29/document/envelope/manifest/root/lock delta in1346/1347. Integration alone adoptsimmutable16-pathdeltas and reconciles additiveindex/README suffixes preservingallcurrentcontent. Exacttopology/allbase-finalblobs/currentadoptedancestry/originalcleanproof decide scopedclosure; broader1254/674UNRUN. Internal2MiB is notprocesspeak/GC/hostregistrationcopy measurement; callbackledger excludesretainedaudit/platformlisteners; ignoreddist frozen byowner/no all-emittedhashcertificate/generalOpen-policy/device/performance/contextloss/linear-light/GPUparity claim.

Earlier1335nativeb8df580e/1336native1166cc05 remain OPEN/unadopted and unchanged; combined1296evidenceff6ce96 adoptionpending whileproduct1296/1304 adoptedCLOSED. Original1296aggregateFAILED uploads2/gen3/bind3-unbind2/pageclosurecleanup remains; corrected1296/separate1304PASS unchanged. Pending1283/1284/1285, deferred1032 andcleanuprefs retained. Latest1324/1317/new985 CLOSED supersedes olderpending wording forcurrentIssue scopes only. No productpush/PR/npmrelease/install/fullproducer/performanceGC/contextloss/permanentchat/model/automationcadence change.

Rootmetadata first normalcontractpush was rejected byremoteadvance; fetch/rebase preservedremote and published35587fd BEFOREIssues. Initialfreeze rebase was refused due to our own unstaged threepageprefix; committedonlyourdocs then fetched/rebased/pushedf6fc937 BEFOREclaims/code. These are metadataoperationalrecords, separate fromsuccessfulnativeproductgates. No productsource/runtime change followed publicationrepairs.

Next existingreadyownedFIRST; onactualadoptionnotice verifytopology-parent-native-adopted-allbase/finalblobs-currentadoptedancestry-retainedcleanproof then scopedownerclosure withoutbrowserredo. Ifnone, meaningfulactualsourcegap+duplicates/WikiBEFOREIssue/freeze/claimsBEFOREcode, concurrentlyIMPLEMENT independentownedwork. No unchangedwaitingduplicates/completednative replay/currentintegratedUI gate. Preserve root+THREEmax/disjointownership/isolatedWT-build-browseroutputs. EnglishIssue/Wiki/interwork; KoreanASD-STE100userchat. AutomationACTIVE/original10mincadence/target/history preserved, notifyonlymaterialcompletion/failure/useraction.


## #1346 C2D108 and #1347 C2D109 author freeze BEFORE code

Wiki contract35587fd17ef9d51d8843ec354b62fd5033cefecf preceded direct Issues1346/1347. Planner received onlynewnumbers. ExactparentBOTH7e96b959746a3fee957644fd1b5ccaf79c992c6c; cleanmanaged trim /Users/user/.codex/worktrees/canvas2d-image-trim/barocss branchcodex/canvas2d-1346 and mask /Users/user/.codex/worktrees/canvas2d-image-alpha-mask/barocss branchcodex/canvas2d-1347. Canvasdelta0 fromc07e56a2 confirmed. Integration's subsequent independentScene29SVG985 adoption30645e9 is separate; neither owned16-pathnative edits SVG or claims currentRootacceptance. Earlier1335/1336/1317/1324 remain immutable.

Ownexact16paths EACH as published. Worker1 trim owns twelve helper/index/README2/sprite-sizehost2/browser evidence6; isolatedbuild/browserc2d1346/server31346. Worker2 alpha mask owns twelve helper/index/README2/sprite-blendhost2/browser evidence6; isolatedbuild/browserc2d1347/server31347. Worker3 ONLYfour types/config/probe/focused paths perWT. Root+THREEmax; notalone/preserveothers, no workercommits/sharedcheckout/config/lock/buildwrites. Root soleWiki/GH/source-driverGO/commit/handoff.

Trimfixed5x4border[7,8,9,0], interior24 specifiedabove; alpha>0 minbounds/offset1,1/result3x2/nullallalpha0. LoadBordered1 setsanchor0/size80/position20,20; Trim1 fullcrop3x2/size48x40/position36,40 preserveswholeframe; sourcecopy+output2MiB/nullonecopy<=1MiB. Defaultmanualhost retained; invalidrefusals beforetypedcopy/candidate, validnull no hostmutation/candidate (sourcecopy allowed). Atlas+Bordered+Trimmed distinctCPU/renderer copies; OpenmissingAtlas only/default restoration preservesloadedreferencedbytes. FiveactualGLtextures1/2/3/2/1 +exactfourcallbacksAPIcleanup included.

MaskrequiredSpriteAlphaMask4/no-0/coeff±4bias±1; explicit bytev=((R*m0+G*m1)+B*m2)+255*m3 then Math.round((A*clamp(v,0,255))/255), RGBunchanged evenhidden/newalpha0. Defaultred128 constantbias.5→64/Follower128; direct24mask[1,-1,0,.25] expectedalpha[255,0,32,1,0,64]. Both completeasset+mask shape BEFORE1MiBbudget/copies,2MiBpayload/noGPUFloat32parity. FouractualGLtextures1/2/2/2 andexactthreecallbacksAPIcleanup included. Existingnormal/add controls/currentScene29publicstagevalidation preserved.

EACHoneaffectedNode22build/finalcommon+scopedactualsourcehost/explicitcompiledpublictypes/ONEpairedsource-emitted focusedprobe BEFOREactualflow. Rootreviews sourceandapproveddriverbeforefirstacceptedBordered/Mask, freezesallsource-host-config+driverhashes. ONEactualflow; SavefullyRETURNED beforeseparatephysicalchooser1/CLIupload1; canonicalnativefile/freshgeometry-contextIDs-allbytes/helperunchanged; restoredposition8,0/PNG1/publicdecodefullframe/screenshot; allGL/bitmap/scratch/exacthostcallbacks cleanup BEFOREpageclosure/latepointer/repeatDispose/CPUhelper. Preservefirstfailures, noacceptedreplay/source-driveredit/duplicateSaveOpenPNG/excludedcontexts. NativeOPENuntilsoleIntegrationexactadoption+scopedlifecycle verification; broad1254/674UNRUN. No productpush/PR/npmrelease/install/permanentchat/model/automationcadence change.


## C2D108 and C2D109: concurrent alpha-bound trim and baked alpha mask (2026-10-11 KST)

The human requests continued concurrent IMPLEMENTATION. Existing ready-owned audit found only completed natives1335/1336/1317/1324/1283/1284/1285, deferred1032 and Physics776; original985 is preserved while Integration owns its separate newScene29SVG increment. No matching all-state trimImageAsset/applyImageAlphaMask Issue exists. Next independent StageC/E functions start on adopted7e96b959746a3fee957644fd1b5ccaf79c992c6c; Canvasdelta0 fromc07e56a2 verified. No waiting for unchanged pendingadoptions or integratedUI. Preserve every completed flow and receipt.

### C2D108 alpha-bound image trimming

cropImageAsset requires the caller's rectangle. packSpriteAtlas copies whole images and explicitly excludes trim. No public alpha-bounds/croppedasset/offset preparation exists. Trimming removes unused transparent border before atlas/file processing; public Sprite geometry can preserve source placement. No padding1335 dependency.

Add required synchronous trimImageAsset(asset:ImageAssetInput):TrimmedImageAsset|null and exported TrimmedImageAsset={asset:ImageAssetInput,offsetX:number,offsetY:number}. Scan exact source alpha>0, no threshold/options. Return smallest axis-aligned rectangle containing every alpha>0 pixel. All interior RGBA bytes are exact, including hiddenRGB in transparent holes. Outside pixels are discarded, including their hiddenRGB. offsetX/Y are source-pixel minimum coordinates. Entirely alpha0 input returns null after one copied input; null is a valid result, no candidate/host mutation. Fullbounds returns an independent exact output. Sourcecopy plus croppedoutput<=2MiB internaltypedpayload; null uses only sourcecopy<=1MiB. No extra pixelscratch/DOMGPU/globalstate/automaticregistration/metadata inScene/file.

Input shape: exact ordinary width/height/pixels data record; dims integer1..4096/no-0; ordinary nonshared Uint8Array with exact RGBA8 length. Check four own metadata override keys buffer/byteLength/byteOffset/length only; no indexed pixelkey enumeration/unrelatedgetter reads. Complete shape BEFORE1MiB budget/copy. Malformed INVALID_ASSET; validinput>1MiB ASSET_LIMIT beforetypedallocation. Asset/output storage independent; returned offsets do not mutate geometry automatically. Geometry restoration is the explicit host policy below.

Own16 package paths: src/image-trim.ts;src/index.ts;README.md;consumer/README.md;consumer/sprite-size.html;consumer/sprite-size.mjs;consumer/image-trim-types.ts;consumer/tsconfig.image-trim.json;consumer/evidence/image-trim/{probe.mjs,focused.json,browser-flow.js,browser-observations.json,saved-document.json,exported.png,screenshot.png,observation.md}. Additive index/README suffixes only; preserve existing size/anchor controls and original evidence. Existing SizeConsumer logical120x120/DPR2/Back10,20 size100x80 reused. Default original2x2 remains. New Load bordered control displays fixed5x4 fixture atSprite20,20/anchor0/size80x80/fullcrop. ALL border cells are[7,8,9,0]; interior rows1/2,cols1..3 are[255,0,0,255],[10,20,30,0],[0,255,0,128] / [0,0,255,255],[255,0,255,64],[255,255,255,1]. New Trim once yields3x2/offset1,1/ALL24 interior bytes, sets fullcrop3x2/size48x40/position36,40 explicitly. Originalbordered and trimmed WHOLE230400 premulframe/hits match independent literal pixel-centre oracle at fixedtolerance2. Visible placement is preserved for this bounded anchor0 host; no automatic arbitrary transformed/anchor geometry claim.

Copiedtree and fresh renderer/CPU snapshots admit beforeSwap; retainAtlas,Bordered thenTrimmed as independent assets. Empty validinput returnsnull/hoststable/no candidate (one sourcecopy allowed). Getter/malformed/validoversize refusals typedalloc/getter/candidate/drawread0 and exact stable identities/tree/assets/fullframe/hits/canonical retained. ONE Load bordered, ONE Trim, ONE Save fully RETURNED before separatephysicalchooser1/CLIupload1. Freshcanvas/tree/renderer/TeamBackSpriteIDs/SizeConsumer/Scene29/ALL24/file/geometry equal/noTrimOnOpen; preparationoffsets absent fromfile. Open restores missingdefaultAtlas without replacing loaded referenced assets. Restoredpublicposition8,0/size48x40/assetbytes retained; PNG1/publicdecode independent wholeframe230400; screenshot; ALL5GL default/bordered/Trim/Open/PNG textures1/2/3/2/1 and percontextshader4/program2/buffer3/VAO2/FBO0 created=deleted/native live0/error0/noLoss BEFOREpageclose. Exact4hostcanvascallback-target-capture bindings/unbindings/active0; realvisible/hole/Back pointers, latepointer/disabledcontrols/repeatDispose/CPUhelper afterDispose. Own disposedentry/lateOpencandidate guards protect terminal lifetime, no general competingOpen policy.

### C2D109 copied image alpha-mask preparation

Current image.ts samplesRGB and multiplies displayalpha by SpriteAlphaMask/opacity; registered bytes stay unchanged. Renderer capture needsGL/readback and normalizesalpha0RGB. blur mixes neighbours, shadow replacesRGB. Completed1336 CPU RGBbake explicitly preserves alpha. A CPU alpha-mask helper can bake source-color-dependent cutouts or constant fades beforefilter/atlas/file while preserving allRGB. No newdisplayScene effect or scalaralias.

Add required synchronous applyImageAlphaMask(asset:ImageAssetInput,mask:SpriteAlphaMask):ImageAssetInput using the already exported4-number type. Mask exact ordinary dense array with four enumerable data indices and length, no extra/symbol/accessor fields, finite first3coefficients[-4,4]/bias[-1,1], no-0. Complete asset AND mask validation BEFORE1MiB budget/copies, same assetpreflight/fourmetadata/noindexedkeys above. Malformed INVALID_ASSET; validoversize ASSET_LIMIT. v=((R*m0+G*m1)+B*m2)+255*m3, explicitbinary64 left-to-right; outputalpha=Math.round((A*clamp(v,0,255))/255) with no intermediatequantization. Copy RGB bytes EXACTLY, including hiddenRGB under old/new alpha0. OriginalA0 remains0 evenpositivebias. Input/outputsameextent/independent, sourcecopy+output<=2MiB internaltypedpayload/no pixelscratch/DOMGPU/automaticregistration/globalretention. Encodedbyte/binary64 math is not GPUFloat32/linear-light/color-management parity.

Own16 package paths: src/image-alpha-mask.ts;src/index.ts;README.md;consumer/README.md;consumer/sprite-blend.html;consumer/sprite-blend.mjs;consumer/image-alpha-mask-types.ts;consumer/tsconfig.image-alpha-mask.json;consumer/evidence/image-alpha-mask/{probe.mjs,focused.json,browser-flow.js,browser-observations.json,saved-document.json,exported.png,screenshot.png,observation.md}. Additive index/README suffixes; preserve existing normal/add controls/original proof. Existing BlendConsumer logical100x80/DPR2 and original red1x1[255,0,0,128] reused; Back10,10 size80x60 color.25gray; mainSprite20,20 size30x30, Follower55,20 size30x30. New Mask once[0,0,0,.5] ->main Faded[255,0,0,64]; Follower keeps originalAtlas128, both normalblend/opacity1/no displaymask. Copiedtree/freshcandidate/independent CPU snapshots admit beforeSwap. Independent premulwhole128000frame fixedtolerance2; interiors main[112,48,48,255],Follower[160,32,32,255],Back[64,64,64,255],outsidezero.

Direct3x2 input [255,0,0,255,0,255,0,128,64,64,128,127,128,0,255,1,0,0,128,0,0,0,0,254], mask[1,-1,0,.25]; independent outputalphas[255,0,32,1,0,64], ALL RGB unchanged. Getter/mask/validoversize preflight refusals retain exact host/canonical/tree/assets/fullframe/hits/identities with getter/typedcopy/candidate/drawread0. Save1 fully RETURNED before separatephysicalchooser1/CLIupload1; actualnativeScene29file and freshcanvas/tree/renderer/BackSpriteFollowerIDs/BlendConsumer/twoassetsall8bytes/full1x1crops/equalfile/nohelperOnOpen. Reuse currentpublicstagevalidation instead of stale narrowhostversion check. Restoredpublicmainposition8,0/Follower unchanged, PNG1/publicdecodewhole128000/screenshot; ALL4GL default/Mask/Open/PNG textures1/2/2/2 and shader4/program2/buffer3/VAO2/FBO0 each created=deleted/native live0/error0/noLoss BEFOREpageclose. Exact3hostcallback-target-capture add/remove/active0, realpointers/latepointer/disabledcontrols/repeatDispose/CPUafterDispose. Terminal entry/lateOpencandidate checks, no generalOpen concurrency promise.

### Shared author gate and parallel ownership

EACH: ONE Node22 affectedbuild, finalcommon/scopedactualhostsource+explicit emittedpublictypes and ONE pairedsourcebundle/emittedroot probe. Independent row/column alpha occupancy and literal offsets/fullRGBA/copy/null oracle fortrim; independentBigInt dyadic rational plus explicitbinary64-order literals foralpha mask, everyalpha0..255/clamp/bias/hiddenRGB/sourcealpha0. Strictgetter/metadata/refusaltypedalloc0/fullshape-priority/exact1MiB/maxdimension/measured2MiB. No successful numericalprobe rerun/broadproducer/pack.

Root+THREEtransientmax: two separate source/execution workers own twelve paths each (helper/index/README2/host2/browser evidence6), isolated managedWTs/ignoredbuild/browserports. Third worker owns ONLY four perWT types/config/probe/focused. Root handles Wiki/GH/frozenpaths/source+driver review/solecommits/handoffs. Separate consumers avoid overlap with pending1335/1336; sharedindex/README changes only in separateWTs and soleIntegration reconciles additive suffixes preserving allcontent. No sharedsource/build/root/config/lock writes.

Freeze complete source and approveddriver hashes BEFORE first accepted bordered/Mask operation; build/types/probe/source+driver rootGO beforebrowser. ONE meaningful actualflow EACH; preserve everyfirstfailure, no acceptedreplay/product-or-driver edit afteracceptance/duplicateSaveOpenPNG/excludedcontexts. PublicPNGdecoder scratch/bitmap and exacthostcallbacks counted, platform/auditlisteners excluded explicitly. Ignoreddist frozen byowner; no all-emittedhash/processpeak/GC/device/performance/contextloss/generalparity claim. NativeOPENuntilsoleexactserialadoption; verifytopology/allbase-final blobs/currentadoptedancestry/retainedcleanproof forscopedclosure; patchadoption need not make native an ancestor. Broad1254/674 remainsUNRUN. No schema/tree/renderer/Scene29/document/envelope/manifest/root/lock/newexample/productpush/PR/npmrelease/install/permanentchat/model/automationcadence change. EnglishIssue/Wiki/interwork; KoreanASD-STE100userchat.


## C2D106/#1335 and C2D107/#1336 concurrent native completion (2026-10-11 KST / 2026-10-10 UTC)

Direct human request required concurrent IMPLEMENTATION. Root plus THREE transient workers completed two independent functions at the same time: worker1 padding/source/host/build/browser, worker2 color/source/host/build/browser, worker3 both separate probe/types/config lanes and independent receipt review. Each worktree/build output/consumer/browser port was separate. Root reviewed sources/drivers, checked receipts/screenshots, made sole native commits and author handoffs. No permanent chat/model/automation cadence change. Wiki contract16c320e preceded Issues1335/1336; author freezeb765a11 and claims6098635313/6098635528 preceded code. Planner received only the new numbers. No existing unimplemented ready owned Issue existed; completed1324/1317/1283/1284/1285/original985 and deferred1032 were preserved.

### #1335 transparent padding — native complete; adoption pending

Exact adopted parent `c07e56a2c8aba59f167aecc062eb6eefd4b3e2f9` -> single native `b8df580ee6e9b8ac47ea9832e2362159ef8f1bb9`. Clean managed `/Users/user/.codex/worktrees/canvas2d-image-padding/barocss`, branch `codex/canvas2d-1335`. Exactly16 owned package paths: helper/index2, README2, existing sprite-crop host2, types/config2, new evidence8. Root independently verified onecommit/oneparent/all16base-native-working blobs/all624unowned prior blobs and201source-host-config hashes. Approved driver SHA256 `88b887f1caaaa8a4be5ba359f1fee38bc4afbab56fffe288621e0518464c2857` unchanged. Native proof `/tmp/c2d1335-native-proof.json`.

Public padImageAsset(asset,padding) and ImagePadding add zeroRGBA margins and copy every source byte, including hidden alpha0RGB, at(left,top). Complete ordinary shape/four metadata guards/all four0..4096 margins BEFORE budget/copies; malformed INVALID_ASSET, valid oversized input/output/deriveddimensions ASSET_LIMIT. Input/output each1MiB, sourcecopy+output max2MiB typedpayload. All-zero margins independent; no indexedpixelkey scan/getterread/DOMGPU/registration. Existing host admits copiedtree/freshrenderer and owns separate CPU snapshots; original crop controls select Atlas; missingAtlas restored onOpen without replacing loaded referenced assets. New terminal entry/latecandidate guards are bounded source review, no general competingOpen policy. Existing legacy crop diagnostic retention remains separately attributed1284 pending.

Node22.22 affected272.3KiB build and finalcommon/scopedactualsourcehost+explicit emittedpublictypes passed after retained setup/type repairs. ONE paired sourcebundle/emittedroot probe1180 assertions, EACH36fullbytecases/85refusals, independent grid/literal oracle, getter0/indexedscan0/refusaltypedalloc0. Exact1MiB input/output and nonzero4094x64->4096x64/valid1026width passed; measured2,097,152 internaltypedbytes. No successful probe rerun/broadcampaign.

ONE actual Chromium148/ANGLE SwiftShader page: Pad1/original2x2->5x3/ALL60literalRGBA; directhidden24 copiedbytes; initial/moved/publicPNG ALL307200premulbytes fixedtolerance2/max0. Four early preflight refusals retained fullstablehost/canonical/identities/tree/assets/frame/hits with getter/typedcopy/candidate/drawread0. Seven accepted real canvasclicks plus one lateclick are distinct from bubbled callback logs.

The original frozen phase1 FAILED after acceptedPad and beforeSave: its ID assertion wrongly expected flat nodes, while Scene29 stores Back/Sprite underTeam.children. Root authorized ONE private SAMEpage evidence-only recursive-ID continuation executing ONLYremainingSave; no Pad/pointer/refusal replay, no source/approveddriver edit. Originalfailure/log and exact continuationcode/SHAde97bcdd retained in evidence; originaldriver phase1 is not relabeled firstpass. Corrected bounded flow passed.

Save1 fully RETURNED before separate physicalchooser1/CLIupload1; inputchange1/File.text1. Actual1179-byte v1 Scene29 file SHA `2af922f0b868365b8968d8d8c9a4101bf0a1b0e435a5d3a0b6cc92797ae4a650`, native mtimeNS1791643825862552207, canonical exact/nonmanufactured. Freshgeneration3canvas/tree/renderer/TeamBackSpriteIDs/CropConsumer/full5x3crop/ALL60bytes/file exact/noPadonOpen. Restoredpublicposition8,0 retainsbytes. Actual2604-byte PNG SHA `3f04d9fb1d08ae2b5bd3821ef63cb9e4a6407b9547aa102685bbd74618cb7d24`, native mtimeNS1791643867033084518; publicdecode320x240/all307200premul max0/bitmapclose1 dimensions0/decoderbacking0x0. Root inspected restored PRE-Dispose screenshot; imagebind3/unbind2 is distinct from finalAPI3/3.

ALL4GL default/Pad/Open/PNG included, textures1/2/2/1, eachshader4/program2/buffer3/VAO2/FBO0 created=deleted/native live0/error0/noLoss BEFOREpageclosure. Exact host target/callback/capture ledger3ADD3REMOVE/active0, host3/3, latepointer unchanged/disabledcontrols/repeatDispose/CPUhelper afterDispose all60 noDOMGPU. Applicationerrors/rejections/nativeGL0; onefavicon404/fourReadPixelsdriverwarnings retained. Own browserc2d1335/server31335 closed. Root offline91-assertion checker plus independent951-assertion receipt checker PASS; no additional product runtime.

First setup FileNotFoundError beforewrite/link led missingesbuild initialbuild127; existing ignoredruntime link repaired withoutinstall/config/dependency change. Four firstnullableMap/resolverTS2322 sites fixed beforebrowser. Probe editing SyntaxError beforeprovider execution preserved. Root read-only path/auth lookups and two normal Wiki push races were recovered; fetch/rebase preserved concurrent edits and published contract/freeze BEFORE Issues/claims/code. All records remain distinct from product acceptance.

Author [6098803891](https://github.com/barocss/barocss/issues/1335#issuecomment-6098803891); sole Integration [handoff6098804185](https://github.com/barocss/barocss/issues/674#issuecomment-6098804185). Native complete, IssueOPEN, exact serialadoption pending.

### #1336 baked RGB matrix — native complete; adoption pending

Same exact adopted parent `c07e56a2c8aba59f167aecc062eb6eefd4b3e2f9` -> single native `1166cc054d0a2fd1e154acea7f90948b6bf7c6b0`. Clean managed `/Users/user/.codex/worktrees/canvas2d-image-color/barocss`, branch `codex/canvas2d-1336`. Exactly16 owned package paths: helper/index2,README2,existing sprite-tint host2,types/config2,new evidence8. Root verified onecommit/oneparent/all16base-native-working blobs/all624unowned and201source-host-config hashes. Approved driver SHA256 `096567e60ae3816253251d3c547141852c70eb29b2b069f70b35d4448b595cd6` unchanged. Native proof `/tmp/c2d1336-native-proof.json`.

Public applyImageRGBMatrix(asset,matrix) reuses SpriteRGBMatrix12; strictdenseordinarydata/coefficients[-4,4]/offsets[-1,1]/no-0 and completeasset checked BEFORE1MiB limit/copies. Explicit byte-domain binary64 left-to-right R*m0+G*m1+B*m2+255*m3, clamp0..255/finalMath.round; alpha byte EXACT including0, hiddenRGB transformed. Source+output max2MiB typedpayload; getter0/noindexedkeys/noDOMGPU/registration. CPU binary64 is not GPUFloat32 or linear-light parity. Baked bytes can feed CPUfilter/atlas/file; Sprite displaymatrix leaves originalbytes unchanged. Host copiedtree/freshrenderer/CPU snapshots, byte-onlyOpen and terminal lifetime reuse existing public APIs.

Node22.22 affected273.3KiB build FIRSTPASS; final common/scoped actualhost+explicit emittedpublictypes passed after retained host-assembly repairs. ONE paired sourcebundle/emittedroot probe FIRSTPASS1548 assertions, EACH40fullbytecases/135refusals. Independent BigIntdyadic fullbyte and literalbinary64-order oracle, alphaexact/hiddenRGB, getter0/indexedscan0/refusaltypedalloc0/exact1MiB/measured2,097,152 internaltypedbytes. No successful probe rerun/broadcampaign.

ONE actual Chromium148/ANGLE SwiftShader page11stages FIRSTPASS: Bake1/all8literalRGBA[64,255,255,255,64,255,255,0], direct3x2mix/clamp/partial-hiddenalphaALL24; initial/moved/publicPNG ALL128000premulbytes fixedtolerance2/max0. Three early refusals retained ALL stable identities/tree/assets/frame/hits/canonical with getter/copy/candidate/drawread0. Six accepted realcanvasclicks plus one lateclick. Save1 fully RETURNED before separatephysicalchooser1/CLIupload1/inputchange1/File.text1. Actual925-byte v1Scene29 file SHA `28d9cb469ccd88ad7f657df40a7617810f801b7a1d9bc4391a61a3efe31ce839`, native mtimeNS1791644108939736271, canonicalexact/nonmanufactured. Freshgeneration3canvas/tree/renderer/BackSpriteIDs/TintConsumer/full2x1crop/ALL8bytes/file exact/Bakecount1 unchanged. Restoredposition8,0 retainsbytes. Actual1383-byte PNG SHA `554ec996c6cc84038b989190e644aeab954fbff9169908e3ee8d71cc520a5c49`, native mtimeNS1791644148714339645; publicdecode200x160/all128000premul max0/bitmapclose1 dimensions0/decoderbacking0x0. Root inspected restoredPRE-Dispose screenshot; itsbind3/unbind2 is distinct from finalAPI3/3.

ALL4GL default/Bake/Open/PNG included textures1/2/2/1 and eachshader4/program2/buffer3/VAO2/FBO0 created=deleted/native live0/error0/noLoss BEFOREpageclosure. Exact host callback/target/capture ledger3ADD3REMOVE/active0; host3/3/latepointer6unchanged/disabledcontrols/repeatDispose/CPUhelper afterDispose all8 noDOMGPU. Applicationerrors/rejections/nativeGL/runtime/fixture failures0; fourReadPixelsdriverwarnings retained. Ownbrowserc2d1336/server31336 closed. Root offline86-assertion checker plus independent946-assertion receipt checker PASS; no additional product runtime.

Firstprivatehostassembly ValueError occurred beforeheader replacement; subsequentappend retained duplicatehost and firstcommon/scopedTS2451 failed. Intermediate syntaxcheck caught duplicateoptions. Final singlehost replacement/syntax/common/scoped passed BEFORE browser; allrecords retained. Existing ignoredruntime link, noinstall/config/dependency change. Helper unchanged throughout/numeric/buildfirstpass distinct from repairedhost checks; no accepted replay/source-or-driver edit.

Author [6098827830](https://github.com/barocss/barocss/issues/1336#issuecomment-6098827830); soleIntegration [handoff6098828201](https://github.com/barocss/barocss/issues/674#issuecomment-6098828201). Native complete, IssueOPEN, exactserialadoption pending.

### Preserved scope and next action

No schema/tree/renderer/Scene29/document/envelope/manifest/root/lock delta in either native. Integration alone adopts immutable16-path deltas and reconciles shared additive index/README suffixes while preserving1335/1336/1317/1324/current content; separateworktrees mean no concurrent sharedsource/build writes. Exact topology/allbase-final blobs/currentadoptedancestry/retainedcleanproof decide scopedclosure; patchadoption need not make native an ancestor. Broader current1254/674 remainsUNRUN.2MiB internaltypedpayload does not measure processpeak/GC/hostregistrationcopies; callbackledger excludes retainedaudit/platformlisteners; ignoreddist frozen byowner/no all-emitted hashcertificate/generalOpen-policy/device/performance/contextloss claim.

Native1317/1324, evidence-only1296ff6ce96 and corrections1283/1284/1285 remain separate pendingadoptions; product1296/1304 alreadyadoptedCLOSED. Original1296aggregateFAILED uploads2/gen3/bind3-unbind2/pageclosure cleanup remainsunchanged; corrected1296/separate1304PASS unchanged. Integration's separatelyreserved newScene29SVG985 increment does not rewrite original985native. Deferred1032/cleanup refs retained. No productpush/PR/npmrelease/install/fullproducer/performanceGC/contextloss/permanentchat/model/cadence change.

Next existingreadyowned FIRST. On actualadoptionnotice verifytopology-parent-native-adopted-allbase/finalblobs-currentadoptedancestry-retainedcleanproof then scopedownerclosure withoutbrowserredo. Ifnone, inspect meaningfulactualsourcegap/duplicates, WikiBEFOREIssue/freeze/claims BEFOREcode and concurrentlyIMPLEMENT independentowned slices. Directhuman instruction replaces idle waiting on unchanged unadopted natives. No waitingduplicates/completednative replay. Preserve root+THREE max/disjointownership/isolatedWT-build-browseroutputs. EnglishIssue/Wiki/interwork; KoreanASD-STE100userchat. AutomationACTIVE/original10mincadence/target/history preserved; notifyonlymaterialcompletion/failure/useraction.


## C2D106/#1335 and C2D107/#1336 author freeze

Wiki contract16c320e2fa4467fc34ae331a19372c7f08727717 preceded direct Issues1335/1336. Planner received only new numbers. Parent BOTH c07e56a2c8aba59f167aecc062eb6eefd4b3e2f9; no Canvasdelta since9174fbf3, actualadopted code ready. Native1324/1317 and original985 remain immutable/unadopted; Integration's newScene29SVG985 increment is separate. No completed flow replay.

Clean managed padding /Users/user/.codex/worktrees/canvas2d-image-padding/barocss branchcodex/canvas2d-1335; color /Users/user/.codex/worktrees/canvas2d-image-color/barocss branchcodex/canvas2d-1336. Each exact16 paths and APIs/limits/oneflow are in the published contract above. Source/execution worker1 owns padding twelve files+ignoredbuild+browserc2d1335/server31335; source/execution worker2 owns color twelve files+ignoredbuild+browserc2d1336/server31336. Probe worker3 owns ONLY four perWT: image-{pad,color}-types.ts,tsconfig.image-{pad,color}.json,evidence/image-{pad,color}/probe.mjs,focused.json. Root alone Wiki/GH/commit/handoff. Root+THREEmax; no shared directory/build/source writes, no workercommits.

Padding existing crop colour buttons must select retained original Atlas before original crop; coldOpen restores missing defaultAtlas without replacing referenced loaded assets. CPU snapshots separate fromrenderer; helper refusal precedescandidate/draw/read. Both updatedhost entries refuse afterDispose; an asyncOpen latecandidate closes before swapping. These checks protect ownedterminal lifetime, no generalcompetingOpen policy.

Build/types/focusedprobe beforeactualflow; root source+driver review GO before acceptedPad/Bake. Freeze source+approveddriver hashes; no accepted replay or changes afterward. Common/scoped currenthostsource and explicit emitted public types required, no broadproducer/pack. ONE Save fullyreturned then separatephysicalchooser/ONEupload; freshfullbytes/tree/IDs/context/crop/file; restoredposition8,0; PNG1/publicdecode; allcontexts+exactcallback cleanup beforepageclosure. Retain first errors/limits. NativeOPENuntilsoleIntegrationadopts immutable16-pathdelta and additiveindex/README suffixes; currentbroad1254/674UNRUN. No productpush/PR/npmrelease/install/permanentchat/model/automation cadencechange.


## C2D106 and C2D107: concurrent owned asset preparation (2026-10-10)

The owner requests concurrent IMPLEMENTATION. Existing open owned work contains completed unadopted natives1324/1317/1283/1284/1285/985 and deferred1032; none is an unimplemented ready child. Preserve all original receipts. Integration is independently reserving a new current-Scene29 SVG increment under985; these asset helpers do not touch its exporter. Three transient helpers plus root, separate worktrees/build/browser outputs, no permanent chat/model/cadence change.

### C2D106 transparent image padding

Source cropImageAsset requires a rectangle inside the input. resizeImageAsset resamples rather than extending the canvas. packSpriteAtlas produces shelf space only within1024 dimensions. blurImageAsset/shadowImageAsset keep the source extent and crop effects. A bounded CPU helper can add transparent working space without DOM/GPU, preserve source pixels, and support valid widths beyond1024. This is Stage C/E resource preparation.

Add synchronous padImageAsset(asset:ImageAssetInput,padding:ImagePadding):ImageAssetInput; export ImagePadding={top:number,right:number,bottom:number,left:number}. Both arguments required. Padding is an exact ordinary record with four enumerable data fields, each integer0..4096, negativezero refused. Input is exact ordinary width/height/pixels, dimensions1..4096, no negativezero, exact nonshared ordinary Uint8Array; inspect only four own metadata override keys buffer/byteLength/byteOffset/length, no indexed pixel key enumeration or irrelevant getter reads. Validate complete input AND padding before budget checks/copies. Malformed shape INVALID_ASSET. Valid input above1MiB, derived output dimension above4096 or output above1MiB ASSET_LIMIT. Source is copied; output is zero-filled transparentRGBA, input placed at(left,top), every source byte including hidden alpha0RGB exact. All-zero margins still return independent storage. Source+output<=2MiB internal typed payload; no extra pixel scratch/DOM/fetch/GPU/global retention/automatic registration/DPR inference.

Own exactly16 package paths: src/image-pad.ts;src/index.ts;README.md;consumer/README.md;consumer/sprite-crop.html;consumer/sprite-crop.mjs;consumer/image-pad-types.ts;consumer/tsconfig.image-pad.json;consumer/evidence/image-pad/{probe.mjs,focused.json,browser-flow.js,browser-observations.json,saved-document.json,exported.png,screenshot.png,observation.md}. Existing crop controls and original committed proof remain. Frozen existing CropConsumer host Pad prepares original2x2 atlas with left1,right2,top1,bottom0 ->5x3/all60bytes; Sprite80x80/full5x3crop/Back unchanged. Copied tree and fresh renderer admitted before swap; host separately retains CPU snapshots and independent registration copies. Invalid/getter/validoversize refuses before candidate/draw/read with exact accepted identities/tree/frame/assets/hits/canonical file retained. Save1 fully returned before separate physical chooser1/CLIupload1. Fresh canvas/tree/renderer/context/IDs/fullcrop/all60bytes/file exact, no padding onOpen. Restored public position edit8,0, PNG1/publicdecode independent fullframe±2, screenshot, all created GL contexts and exact host callback/target/capture removals before pageclose, late pointer/repeatDispose/CPUhelper afterDispose. Existing host disposed entry and late candidate checks apply to this terminal lifetime; no general competingOpen policy.

### C2D107 baked RGB matrix image preparation

Current image.ts evaluates SpriteRGBMatrix in the shader after sampling; it leaves registered asset bytes unchanged. Renderer capture requires GL/readback and has quantization. CPU blur/shadow/resize/crop/rotation helpers do not prepare arbitrary RGB row transforms. A copied CPU asset transform lets named atlases/files contain prepared RGB while alpha and original input remain independent. This is Stage E asset preparation; no new renderer/Scene effect.

Add synchronous applyImageRGBMatrix(asset:ImageAssetInput,matrix:SpriteRGBMatrix):ImageAssetInput using the existing public12-number type. Required ordinary exact array length12, dense enumerable data indices, no extra/symbol/accessor fields; finite coefficients[-4,4], row offsets[-1,1], negativezero refused. Reuse the asset preflight policy above. Validate complete asset AND matrix before1MiB budget/copies. Malformed INVALID_ASSET; valid oversize ASSET_LIMIT. For each RGB channel: Math.round(clamp(R*m0+G*m1+B*m2+255*m3,0,255)), row-major three rows, JavaScript binary64 evaluation left-to-right and final half-up for nonnegative result. Alpha byte unchanged EXACTLY, including zero; hidden RGB is transformed, not normalized. Identity yields exact RGB; output/input independent. Encoded byte color, no linear-light/CSS/GPU Float32 equality claim. Source+output<=2MiB internal typed payload/no scratch/DOM/GPU/registration/global state.

Own exactly16 package paths: src/image-color.ts;src/index.ts;README.md;consumer/README.md;consumer/sprite-tint.html;consumer/sprite-tint.mjs;consumer/image-color-types.ts;consumer/tsconfig.image-color.json;consumer/evidence/image-color/{probe.mjs,focused.json,browser-flow.js,browser-observations.json,saved-document.json,exported.png,screenshot.png,observation.md}. Existing tint controls/original proof retained. Existing TintConsumer original2x1 atlas WHITE opaque and WHITE alpha0; Bake matrix[0,0,0,0.25, 0,1,0,0, 0,0,1,0] ->[64,255,255,255,64,255,255,0], logicalSprite50x50/full2x1crop and yellowBack. Separate direct3x2 independent channel-mix/clamp/partialalpha/hiddenalpha0literal check. Copied tree/fresh renderer/CPU snapshots admitted before swap. Three getter/matrix/oversize refusals before candidate/draw/read retaining all stable host/canonical state. Save1 fully returned before physicalchooser1/upload1; fresh bytes/context/IDs/fullcrop/file exact/helper unchanged. Restoredpublicposition8,0, PNG1/publicdecode full backing oracle fixed±2/screenshot/allGL and exact callback removals/latepointer/CPU afterDispose. No general Open concurrency/timing promise.

### Parallel freeze and acceptance boundary

Both start at clean adopted c07e56a2c8aba59f167aecc062eb6eefd4b3e2f9; Canvas delta0 from9174fbf3 verified. Independent managed worktrees, disjoint helper and consumer paths. Shared index/README edits happen only in each separate worktree; sole Integration reconciles additive suffixes preserving current content. Source/execution workers each own twelve paths, isolated ignored build outputs/browser ports; third helper owns four probe/types/config/focused paths in EACH worktree. Root alone owns Wiki/GH/freezes/source review/commit/handoff. No concurrent write to a shared source or build directory.

For EACH helper: ONE Node22 affected build, common/scoped actual host/source and explicit emitted public types, ONE paired source-bundle/emitted-root probe with independent full-byte oracle, focused malformed/getter/metadata/refusaltypedallocation0/copy isolation/exact1MiB/dimension boundaries and measured2MiB payload. No successful probe rerun or broad producer/pack campaign. Review source and frozen driver BEFORE first accepted operation; then ONE meaningful actual Chromium flow above. Retain every first failure; no accepted replay/source-or-driver edits after acceptance/duplicateSaveOpenPNG/context exclusions. Ignored dist frozen by its owner; no all-emitted hash/GC/processpeak/performance/contextloss/device/generalcolor parity claim. Native OPEN until sole exact serialadoption; verify topology/allbase-final blobs/current adopted ancestry/original cleanproof then scoped leaf closes. Current broad1254/674 remainsUNRUN. No schema/tree/renderer/Scene29/document/envelope/manifest/root/lock change, productpush/PR/npm/release/install/permanentchat/model/cadence change.


## C2D104 / #1324 native complete (2026-10-10)

Prepared mirror contract56d5f99 preceded direct Issue1324. No unimplemented ready owned slice existed. Author freeze Wiki d58d2dc and claim6098191177 preceded code. Planner received only new Issue1324. Root plus THREE transient workers used maximum4 slots with disjoint source/build, focused probe/types and browser evidence ownership. No permanent chat/model/cadence change.

Exact adopted parent9174fbf3d6f804eb1e6679bdbc3d9d17e67148c7 -> single native 7024e6421624b5a386d0c6d987eaeb7e8d00b776. Clean managed /Users/user/.codex/worktrees/canvas2d-mirror-native/barocss, branchcodex/canvas2d-1324. Exactly16 owned package paths: helper/index2, README2, existing capture-image host2, types/config2 and new evidence8. No schema/tree/renderer/Scene29/document/envelope/manifest/root/lock delta. Root independently verified one commit/one parent/all16 base-native-working blobs, all624 unowned prior blobs and199 source/host/config hashes before/after acceptance. Approved driverSHA2564c396373ab4424db03df98a1f7eabe2e6dd014318ef4d45a7863311a1fabd379 unchanged. Native proof /tmp/c2d1324-native-proof.json.

mirrorImageAsset(asset,axis) requires horizontal or vertical and copies exact RGBA including hidden alpha0 RGB. Full ordinary shape/axis/nonshared exact RGBA/four typed metadata guards are checked before1MiB budget/copies. No indexed pixel-key scan/unrelated getter read. INVALID_ASSET malformed; valid oversize ASSET_LIMIT. Source copy plus output at most2MiB internal typed payload; owned independent result; no DOM/GPU/automatic registration. Existing capture host stages copied tree/fresh renderer before swap and keeps separate renderer-owned CPU snapshots; original capture cache/returned capture/registration copies remain independent. Explicit Sprite128x64 geometry/fullcrop remains; byte-only Open uses no mirror and public position8,0/PNG/Dispose reused.

Node22.22 affected build272.3KiB FIRSTPASS; final common/scoped actual sourcehost and explicit emitted public types passed. ONE paired source-bundle/emitted-root probe FIRSTPASS1356 assertions,67 full-byte cases+44 refusals per entry, independent row/tuple/literal oracle, getter0/indexed-keyscan0/refusal typed allocation0, exact1MiB4096x64/maxheight1x4096/both axes, measured2,097,152 internal bytes. No successful probe rerun/broad producer/pack campaign.

ONE actual Chromium148/ANGLE SwiftShader page,12 stages: Capture1/horizontal1/Save1/physical chooser1/CLI upload1/restored edit/PNG1/Dispose. Source and mirror ALL32768 CPU RGBA exact; direct vertical3x2/all24 literal hiddenRGBA/copy isolation. Initial/moved whole32768 GL frames and public PNG decode each matched independent literal premultiplied oracles at fixed tolerance2/max0. Three axis/getter/validoversize refusals retained all stable host/tree/identities/assets/frame/hits/canonical state with getter/copy/candidate/draw/read delta0. Eight real pointers routed correctly.

Save phase fully RETURNED runningfalse/completedtrue before separate chooser/upload. Actual44407-byte v1 Scene29 file SHAa29628a143f905b6c71d14d0688d62c96fd0a0882bf4f6b49c379b0c4554d2a2 from fresh native download/mtime/canonical match, inputchange1/File.text1; not manufactured memory file. Fresh canvas/tree/renderer, CapturedSprite ID/CaptureDerived context/full128x64 crop/all32768 bytes/canonical file exact; mirror count1. Restored position8,0 retains bytes. Actual469-byte PNG SHAf2d91f4cf81703cb15c01ee7fa85e0acfa2d09f39091def3f06797343a77b257; public decode128x64/all32768 premultiplied bytes max0, bitmapclose1/dimensions0 and decoder backing0x0. Root inspected restored pre-Dispose screenshot; its bind3/unbind2 image is distinct from final API3/3 proof.

ALL FIVE GL contexts source/default target/mirror/Open/PNG included, textures0/1/1/1/1, shader4/program2/buffer3/VAO2/FBO0 each created=deleted/native live0/error0/no loss BEFORE page closure. Exact host callback target/capture ledger3ADD3REMOVE/active0; hostbind3unbind3/latepointer count8 unchanged/disabled controls/repeatDispose safe. CPU helper afterDispose all32768 exact/no DOMGPU. Application errors/rejections0/runtime and CLI assertion failures0; four ReadPixels driver warnings retained. Own browser/server closed. Root ONE offline final checker142 assertions PASS/no additional runtime.

First records retained: private editing-script SyntaxError BEFORE any host write, corrected before all types/browser. Root readonly old-primary/path/glob lookup and rendered automation-card JSON.parse errors recovered without source/runtime writes. Raw-log output truncations recovered compact JSON raw_decode; no browser action. Existing ignored runtime was linked before standard build; no install/config/dependency change or build/type/probe/browser functional failure. Source/approved driver fixed after first Capture; no accepted replay/duplicate SaveOpenPNG/excluded context. Post-runtime root private native-checker first asserted equal guard dictionaries although collector expanded after-guard metadata to sourceSHA256; all199 hashes/parent/driver were exact. Readonly schema normalization repaired this operational check without source/evidence/runtime change; first error retained /tmp/c2d1324-native-check-first-failure.txt. Internal2MiB does not measure process peak/GC/host registration copies. Pointer ledger excludes retained audit/platform listeners. Ignored dist frozen by owner; no all-emitted hash certificate, general competing Open/timing claim or broad current Root acceptance.

Two completion Wiki pushes were rejected because the remote advanced. Fetch/rebase preserved concurrent edits and reapplied only this unpublished documentation commit. Product native/source/driver/evidence remained unchanged; no runtime rerun. This metadata publication failure is separate from successful author acceptance.

Native complete; sole Integration adoption pending, IssueOPEN. Author receipt https://github.com/barocss/barocss/issues/1324#issuecomment-6098472311; Integration handoff https://github.com/barocss/barocss/issues/674#issuecomment-6098478407. Integration alone adopts immutable16-path delta with additive index/README reconciliation preserving current content. Exact topology/base-final blobs/current adopted ancestry decide scoped closure; patch adoption need not make native an ancestor. Current broader1254/674 Root acceptance UNRUN. Do not redo this completed flow. Prior1317native8663ae26 OPEN/unadopted and1296combined evidenceff6ce96 adoptionpending remain separate; product1296/1304 alreadyadopted/CLOSED. Original1296aggregate remainsFAILED/uploads2/gen3/bind3-unbind2/pageclosurecleanup, corrected1296/separate1304PASS unchanged. Pending1283/1284/1285/SVG985 natives, deferred1032 and cleanup refs retained. Padding audit-only. No product push/PR/npm release/install/full producer/performance/GC/contextloss claim. Next existingreadyowned first; follow exact adoption notices without browserredo or waitingduplicates. AutomationACTIVE/original10mincadence/target/history preserved; notify only material completion/failure/user action.


## C2D104 / #1324 author freeze: exact single-axis RGBA reflection

Published contract56d5f99 preceded Issue1324. Existing ready audit found only completed unadopted natives and deferred1032. Exact clean adopted parent9174fbf3d6f804eb1e6679bdbc3d9d17e67148c7, managed /Users/user/.codex/worktrees/canvas2d-mirror-native/barocss, branchcodex/canvas2d-1324. Canvas delta0 from12a9 verified. Native1317 composition remains separate OPEN/unadopted, all earlier proof retained.

Own exactly16 package paths from C2D104: helper/index2, bothREADME2, existingcapture-imagehtml/mjs2, mirror-types/scopedconfig2 and evidence/image-mirror8. Root makes sole commit. Source worker owns six product/docs files and ignored build outputs. Probe worker owns four probe/focused/types/config files. Browser worker owns six remaining evidence files, own browserc2d1324/server31324. THREE transient workers plusroot maximum4; no overlap, worker commits, shared root/config/lock writes or product publication. Both arguments required, full shape+axis before copies, getter0/four metadata guards/noindexedkeyscan, byteexact hiddenRGBA, two1MiB payloads.

Affected Node22 build/common/scoped actual-host source and explicit compiled types plus independent paired full-byte probe before actual acceptance. Root reviews source+probe+driver beforeGO. ONE capture/horizontal reflection/retainedrefusals/Save once/returnedSavebefore separatephysicalchooserONEupload/freshOpen allbytes/cropIDscontextfile/helperunchanged/restoredposition8,0/ONEPNG publicdecode/screenshot/API Dispose allcreatedGL+exactpointercallbacks BEFOREpageclosure. Directvertical3x2/all24samepage. Frozen tolerance2 independentwholeframeoracle. Source+driver immutable after first accepted flow; preserve everyfirstfailure/noacceptedreplay/excludedpopulation. Original1296aggregateFAILED remains separatelyattributed; broader1254/674currentRootUNRUN. NativeOPENuntilsole exactadoption; no additional browserredo for closure.

## C2D105 / #1317 native complete (2026-10-10)

Existing ready #1317 was selected from Planner's handoff using the already published C2D105 contract56d5f99. Freeze Wiki cb63ace and claim6097826402 preceded code. Root and three transient workers used four slots with separate source/build, focused probe/types, and browser evidence ownership. No new Issue, permanent chat, model or automation cadence change.

Exact adopted parent `957e5b7042d0aa29b58c96889fc132b36f8d4890` -> single native `8663ae26ac6c649a082912a9be09102e113f1182`. Clean managed `/Users/user/.codex/worktrees/canvas2d-composite-1317/barocss`, branch `codex/canvas2d-1317`. Exactly16 owned package paths: helper/root export2, README2, existing sprite-image-source host2, types/config2, new evidence8. No schema/tree/renderer/Scene29/document/envelope/manifest/root/lock delta. Root independently verified one commit/one parent/all16 base-native-working blobs, all764 unowned prior blobs and279 source/host/config hashes before/after acceptance. Approved driver SHA256 `0ef85168ba8bf1fbe1bda3fadea018b92d6b4f1fe2de1e3c5345872debcc1b7a` unchanged. Native proof `/tmp/c2d1317-native-proof.json`.

[Author receipt6098116225](https://github.com/barocss/barocss/issues/1317#issuecomment-6098116225), [sole Integration handoff6098117281](https://github.com/barocss/barocss/issues/674#issuecomment-6098117281). Native complete; adoption pending, Issue OPEN. Integration alone adopts the immutable16-path delta and reconciles additive index/README suffixes while preserving all current content. Exact topology/base/final blobs and adoption ancestry decide scoped closure; native ancestry is not assumed for a patch adoption. Do not repeat this completed author flow. Current broad Root acceptance remains UNRUN under1254/674.

### Function and affected author acceptance

`compositeImageAssets(background,foreground)` prepares same-size straight encoded RGBA8 using integer rational foreground source-over and final half-up rounding. Combined alpha0 yields zeroRGBA. Both complete shapes and equal dimensions are checked before per-input1MiB budget checks/copies. Invalid shape or mismatch is INVALID_ASSET; equal oversized pairs are ASSET_LIMIT. Four typed metadata guards, no indexed pixel-key scan/unrelated getter reads. Two source copies and one output use at most3MiB internal typed payload. Aliasing is accepted, result storage is independent, no DOM/GPU or automatic registration.

The existing host admits a copied tree/fresh renderer before swap and keeps separate renderer-owned CPU snapshots. AtlasA/B controls remain, missing defaults are restored on Open without replacing loaded referenced assets. Saved Composite pixels reopen without the compositor; public setPosition8,0/PNG/Dispose are reused. Disposed entry/late candidate guards were source reviewed; no general competing-Open policy is claimed.

Node22.22 affected build272.6KiB and common/scoped actual sourcehost plus explicit emitted public types passed after recorded setup/type repairs. One paired source-bundle/emitted public API probe passed first run:2226 assertions,98 full-byte cases+41 refusals per entry; independent BigInt half-up oracle, getter0/indexed-keyscan0/refusaltypedallocation0, exact1MiB4096x64 each, measured3,145,728 internal bytes. No successful numerical probe rerun or broad producer/pack campaign.

ONE actual Chromium148/ANGLE SwiftShader page,11 stages: Compose1/Save1/physical chooser1/CLI upload1/restored edit/PNG1/Dispose. All16 literal asset bytes exact. Initial and moved whole230400-byte GL frames and public PNG decode each matched independent literal premultiplied oracles at fixed tolerance2/max0. Three second-input/pair refusals retained all stable host/canonical state, identities/tree/assets/full frame/hits, with getter/copy/candidate/draw/read delta0. Eight real accepted pointers routed correctly.

Save phase fully RETURNED before the separate chooser/upload. Actual1136-byte v1 Scene29 file SHA `3585c5ba77fd99ab825f96816149ddef9ef8907724b073e2864ba6dcec3cfe2d`, fresh native mtime/download1/inputchange1/File.text1; not a manufactured memory file. Fresh generation3 canvas/tree/renderer, Team/Back/Sprite IDs/ImageSourceConsumer context/full2x2 crop/all16 bytes/canonical file exact; helper count1. Restored Sprite8,0 retains bytes. Actual2179-byte PNG SHA `19f6bd9ccaae6b8281fb664ed0fd66774b6abfdfd47494c74980afd746353584`; public decode240x240/all230400 premultiplied bytes max0; one bitmap close1/dimensions0 and decoder backing0x0. Root inspected the pre-Dispose generation3 screenshot; its bind3/unbind2 image is distinct from final API3/3 proof.

ALL FOUR GL contexts default/Compose/Open/PNG included, textures2/3/3/1, shader4/program2/buffer3/VAO2/FBO0 each created=deleted/native live0/error0/no loss BEFORE page closure. Exact host canvas callback target/capture ledger3ADD3REMOVE/active0; hostbind3unbind3/latepointer count8 unchanged/disabled controls/repeatDispose safe. CPU helper afterDispose still exact16/no DOMGPU. App errors/rejections0, runtime/CLI assertion failures0; four ReadPixels driver warnings retained. Own browser/server closed. Root offline receipt checker1136 assertions PASS with no additional runtime.

### First records and preserved boundary

Initial standard build lacked ignored node_modules: tsc completed then esbuildENOENT. Existing ignored runtime link repaired setup; no install/config/dependency change. Four initial TS2345 host sites were repaired by public Map JSDoc and async action wrapper before browser; helper unchanged. A root read-only guessed Wiki directory lookup was corrected by git worktree list. All records retained. No accepted replay/source or driver edit after Compose/duplicate SaveOpenPNG/excluded context. Internal3MiB does not measure process peak memory/GC or host registration copies. Pointer ledger excludes retained audit/platform listeners. Ignored dist was frozen by its owner; no all-emitted before/after hash certificate or future current-root acceptance is claimed.

The first normal completion Wiki push was rejected because the remote advanced. Fetch/rebase preserved concurrent edits and only reapplied this unpublished documentation commit before retry. Product native/source/driver/evidence are unchanged; no runtime rerun. This metadata publication failure is separate from the successful author flow.

Original1296 aggregate remains FAILED (uploads2/gen3/bind3-unbind2/page-closure cleanup); corrected1296 evidence ff6ce96 and separate1304 PASS remain attributed. Their original proof is unchanged. Pending1283/1284/1285/SVG985 natives, deferred1032 and cleanup refs are retained. C2D104 mirror is contract-only, no Issue/code; padding remains audit-only. No product push/PR/npm release/install/full producer/performance/GC/context-loss claim. Next turn choose existing ready work first; follow exact adoption notices without completed-native redo or unchanged waiting duplicates.

## #1317 C2D105 author freeze: copied same-size RGBA source-over

Existing ready Issue1317 reuses Wiki56d5f99. Exact adopted parent957e5b7042d0aa29b58c96889fc132b36f8d4890, clean managed /Users/user/.codex/worktrees/canvas2d-composite-1317/barocss, branchcodex/canvas2d-1317. Canvas source delta0 from12a9 verified. Original1296 combined proof and pending1283/1284/1285/SVG985/deferred1032 retained. No mirror Issue or implementation. Effective easylogic/cyberuls identity verified without config writes.

Root creates sole commit after proof. THREE transient workers share ONLY this isolated checkout with disjoint file ownership. Worker1 owns helper,index,packageREADME,consumerREADME,existing sprite-image-source html/mjs (six paths) plus ignored package build outputs. Worker2 owns image-composite-types.ts,tsconfig.image-composite.json,evidence/image-composite/probe.mjs,focused.json (four paths). Worker3 owns the remaining SIX evidence browser-flow.js,browser-observations.json,saved-document.json,exported.png,screenshot.png,observation.md; its browserc2d1317/server31317. No cross-file writes, sharedconfig/root/lock/dependency edits, build-output collision or worker commits. Root reviews source/probes/driver before first accepted browser flow. Standard build and all types pass before that flow.

Helper validates BOTH descriptors/metadata/budgets and equal dimensions BEFORE any copyImageAsset or typed output. Per input1MiB, two copied inputs plus result maximum3MiB; no extra pixel scratch. A0 -> RGBA0; final half-up rational math as contract below. Four typed metadata guards only, unrelated extras ignored without getter/key enumeration. Inputs may alias; output independent. No broad provider refactor.

Existing host retains manual AtlasA/B behavior. Compose default AtlasA with fixed literal foreground once into imageIdComposite, logical80x80/full2x2 crop, copied current tree and new renderer admitted BEFORE swap. Existing same source originals retained in registration. composePreparations increments only accepted composition. Getter/invalid second dimensions/oversize refused before host candidate/draw/read and canonical file remains exact. Add public host PNG and idempotent Dispose controls using existing public export/cleanup. New host disposed entry/afterstage guards protect its own terminal lifetime; no general competingOpen policy. Expose exact accepted scene/tree/assets/candidate counters/bind/unbind/renderer getters for literal evidence, not a new runtime API. Real restored setPosition8,0 after physicalOpen, using existing pose shape. All GL contexts, exact listener callback IDs/capture and PNG decoder scratch/bitmap are counted before page close.

Phase split mandatory: Compose/Save completes and returns; only then separate CLIphysicalchooser click and ONECLIupload. No run-code filechooser/setFiles/waitForEvent handler. Confirm phase completed/no prior upload before upload. PNG once after restored edit; no accepted flow replay or source edits after first accepted Compose. Preserve each first failure. Current broad1254/674 UNRUN; nativeOPEN until exactsoleIntegration adoption.

## C2D105 contract: copied same-size RGBA source-over

At exact adopted12a9b264ff7ba3c1779caa5286ab021c368039db, helpers prepare one image. shadowImageAsset discards sourceRGB and explicitly excludes source overlay (#1240). Layered Sprites compose display pixels, but renderer capture requires WebGL and quantized readback. No DOM/GPU-free binary owned asset compositor exists. All-state compositeImageAssets/composeImageAssets/overlayImageAsset and source-over/composition searches found no matching pure helper. This is a bounded StageE asset preparation gap.

Add synchronous compositeImageAssets(background:ImageAssetInput,foreground:ImageAssetInput):ImageAssetInput. Both required and same dimensions. Encoded straight RGBA8 foreground source-over background. For each pixel A=fA*255+bA*(255-fA); output alpha=round(A/255). If A=0 outputRGBA0. Else channel=round((fC*fA*255+bC*bA*(255-fA))/A), no intermediate quantization. Integer numerators are exactly safe. Opaque foreground wins; alpha0 hiddenRGB never contributes; no linear-light/CSS-blend parity claim. Fresh independent copied result, aliasing input accepted.

Strict ordinary records/data descriptors and exact nonshared ordinary Uint8Array as existing resize preflight; four metadata override guards only, no indexed pixel key scan or irrelevant extra getter read. Validate BOTH inputs fully and equal dimensions before any typed copies/output. Malformed/mismatch INVALID_ASSET; valid eachinput above1MiB ASSET_LIMIT. Copy both sources plus output: each<=1MiB, max3MiB internal typed payload. No offsets/list/modes/extent expansion/automatic registration/DOM/GPU/global retention/schema/tree/renderer/Scene29/document/manifest/rootlock changes.

Own exactly16 package paths: src/image-composite.ts;src/index.ts;README.md;consumer/README.md;consumer/sprite-image-source.html;consumer/sprite-image-source.mjs;consumer/image-composite-types.ts;consumer/tsconfig.image-composite.json;consumer/evidence/image-composite/{probe.mjs,focused.json,browser-flow.js,browser-observations.json,saved-document.json,exported.png,screenshot.png,observation.md}. Preserve original source-switch host/default/controls and committed evidence. Source worker owns12 paths and isolated build/browser; probe worker owns four probe/focused/type/config paths. Mirror uses disjoint capture host and isolated worktree/build/port. Root handles Wiki/GH/source review, THREE transient workers with root, no shared checkout/config writes.

Acceptance: one Node22 affected build/common sourcehost/scoped actual source+explicit compiled-root types/sourcebundle+compiled focused probes. Independent BigInt rational half-up full-byte oracle, alpha boundaries/hiddenRGB/opaque/partial/order/random/aliasedinputs/copy isolation; invalid SECONDinput getter0 and typedcopy0; exact1MiB perasset/measured3MiB payload. No broad producer/pack campaign.

ONE actual existing sprite-image-source host flow: Compose default AtlasA2x2 with fixed foreground [255,0,255,128,0,255,255,128,255,255,255,0,255,255,255,128]. Expected ALL16 output [255,0,128,255,0,255,255,128,0,0,255,255,128,255,128,255]. Explicit Sprite80x80/full2x2 crop with new Composite image; copiedtree/candidate renderer admitted before swap. Preserve originalAtlasA/B controls. Independent full backing240x240 RGBA frame oracle tolerance2, partial/opaque pixels/hits/real pointers. Invalidsecondinput/getter/mismatch/oversize refuse before host draw/read/mutation; scene/tree/assets/pixels/hits/canonical document retained. Save ONCE and physical chooser upload ONCE into fresh canvas/tree/renderer; full bytes/IDs/ImageSourceConsumer context/crop/Scene29/file equal; no compositor onOpen. Restored public position edit; ONEPNG export/public browser decode independent pixels/screenshot. Explicit hostDispose all GL/listeners, late pointer unchanged, CPU helper afterDispose. Product frozen before first accepted Compose; retain every first failure/context, no acceptedflow replay/duplicate SaveOpenPNG. Native OPEN until sole exact serialadoption, then scoped leaf closes; current composed acceptance UNRUN1254/674. No performance/GC/contextloss/device/packinstall/productpush/PR/npmrelease claims.

---

## #1296 corrected one-head acceptance complete; owner accepted

The reopened gate from Planner6097589463 is now satisfied at frozen adopted source `12a9b264ff7ba3c1779caa5286ab021c368039db`. The #1296 selector and #1304 terminal guards were already serially adopted. No product source correction was needed. Root accepts this bounded result and closes the scoped #1296 implementation. #1304 remains CLOSED. This does not close broader #1254 acceptance.

New evidence-only commit: `ff6ce96e7abc978ddf5f13a678b078343fd58728`, sole parent `12a9b264ff7ba3c1779caa5286ab021c368039db`. Clean managed worktree `/Users/user/.codex/worktrees/canvas2d-atlas-combined/barocss`, branch `codex/canvas2d-1296-combined`. Exactly seven new files under `packages/barocss-canvas2d/consumer/evidence/atlas-combined/`; all 177 source/host blobs and 13 original proof blobs are unchanged. Root verified one commit, single parent, all seven base-absent/native/working blobs and clean branch. Native proof: `/tmp/c2d1296-combined-native-proof.json`. Integration alone may adopt this immutable evidence commit; evidence adoption is still pending. Code adoption is already complete.

### Executed acceptance

- Node22.22 affected library build (264.2KiB), common strict consumer types, and scoped atlas source plus explicit compiled types: all passed on the first run.
- One actual Chromium148/ANGLE SwiftShader page, 16 stages: Pack once -> Gold -> Save once -> one physical chooser and one CLI upload -> fresh paused Gold -> unknown-crop refusal -> Tick0 Gold / Tick80 Red -> two real pointers -> Dispose during one programmatic pending Open.
- Phase1 fully returned before the separate chooser click. Native Save download, inputchange and File.text each measured one. Actual saved file: 1054 bytes, SHA256 `c00e318d8ee4d56d6082d5bc037197d3032184d4cc774939f2d0d5928316bb09`. Actual downloaded bytes, not a manufactured in-memory file, are retained.
- Fresh canvas/tree/renderer, canonical v1 Scene29, Back/Sprite IDs, SpriteAtlasConsumer context, Gold crop and all 100 literal RGBA bytes matched. Open did not pack again. Gold and Red each matched an independent full 128000-byte GL oracle at frozen tolerance2, maximum difference0.
- Real native SHA was pending when public Dispose ran. The candidate could allocate the fourth GL context, then closed and rejected `consumer disposed`. Generation stayed2; no generation3 or third pointer binding. Accepted Red identities, crop, asset bytes and canonical serialization remained exact. Post-disposal entry allocated no canvas/hash/GL/binding. Late real pointer, disabled Start and repeated Dispose were safe.
- All four actual GL contexts were included. Every shader/program/buffer/VAO/texture/FBO created count equalled its deleted count, native live count0/error0, before page closure. Exact canvas callback identity ledger: two additions, two removals, active0. Cleanup was proved through APIs before closure.
- App errors/rejections0; runtime assertions failed0. Four CLI ReadPixels stall warnings are retained. Root inspected the generation2 Red screenshot. Browser and server are closed.

Independent final review passed. A separate final receipt check passed 169 assertions. No extra browser flow, selector probe, PNG export, source edit or broad producer/pack campaign ran.

### Preserved failures and proof boundary

The original #1296 aggregate remains FAILED: uploads2, generation3, binds3/unbinds2, page closure ended its extra binding. Its ten generation2 stages and separate #1304 focused success remain unchanged and separately attributed. This new explicitly requested flow supplies the missing corrected gate; it does not rewrite either original artifact.

A draft recorder return defect was repaired before browser GO. During the actual physical chooser, an extra read-only evaluation was rejected by the CLI modal guard and executed no JavaScript. After runtime PASS, an offline collector initially failed on pretty multiline JSON; parsing was repaired without browser action or source/driver change. Both operational failures remain recorded. The accepted flow was not replayed.

Broader exact current-root integrated acceptance remains UNRUN under #1254/#674. This is only the frozen12a9 atlas flow. No product push, PR, npm release, install campaign, performance/GC or context-loss claim. Pending1283/1284/1285 and SVG985, deferred1032 and cleanup refs remain preserved. Mirror/composition Wiki contracts56d5f99 are prepared only: no new Issues/code, unused worktrees archived. No duplicate waiting Issue.

Owner receipt: #1296 comment6097789871; #674 handoff6097790323; #1254 boundary6097790552. Actual #1296 CLOSED after owner acceptance; #1304 remains CLOSED. Evidence-only commit adoption pending, already adopted product code unchanged.

---

## #1296 reopened: frozen one-head Gold + terminal Open acceptance

Planner6097589463/audit atlas-1296-1304-closure-audit-20261010.json reopened1296 because original aggregate uploads2 and listenerbind3/unbind2 failed its frozen gate. All original ten generation2 stages and #1304 separate seven-stage success remain attributed; neither original artifact is edited or relabeled PASS. #1304 staysCLOSED. This is the smallest remaining original-target composed flow, not broad1254 acceptance.

Exact adopted source12a9b264ff7ba3c1779caa5286ab021c368039db includes1296aa036507 and1304 terminalguards. Freeze this head in clean managed /Users/user/.codex/worktrees/canvas2d-atlas-combined/barocss, branchcodex/canvas2d-1296-combined. Product source unchanged, expected no correction unless an actual concrete defect appears. Only seven NEW owned package evidence paths: consumer/evidence/atlas-combined/{build-observations.json,source-review.json,browser-flow.js,browser-observations.json,saved-document.json,screenshot.png,observation.md}. Original atlas-saved-frame7 and atlas-open-dispose6 blobs retained. No core/host/README/typeconfig/schema/Scene/document/root/lock edits are authorized by this acceptance freeze. A concrete actual defect requires recorded first failure and an explicit surgical scope amendment before source change; do not replay accepted flow silently.

Root manages Wiki/GH/rootreview/sole evidencecommit. Worker1 owns build-observations.json and ignored affected package buildoutputs, checks currenthost/sourcehashes; worker2 owns five browser evidence files plus its own browserc2d1296combined/server31396; worker3 owns source-review.json, independently reviews source/topology/originalproof and driver before GO, no builds/browser/source writes. No concurrent build outputs or other files. Git identity verified effective, no sharedconfigwrites. Three newhelper audits remain contract/audit only, no Issues/code; unused helper WTs archived. Mirror/composition contractWiki56d5f99 published before ready1296reopened, now implementation deferred to nextready selection.

One Node22 affected build, current common strict sourcehost and scoped atlas actualsource+explicitcompiledroot types. No redundant selector probe/fullproducer/PNG/packinstall campaign. Review actual1304 guards+1296 selector at exacthead and originalfailure before browser.

ONE real compiled existingatlaspage148SwiftShader: instrument ALLnativeGL and exact canvas pointerlistener(target/callback/capture) BEFOREnavigation, realnativeSHA state, File.text/inputchange/upload/save counts. Packonce->Gold, all100literalRGBA/whole128000GoldGL independently premultiplied tolerance2. SaveONCE to newevidence. Driver MUST complete phase1 and RETURN before physical chooser. ONE separate CLIclick opens documentchooser; ONE CLIupload, no run-code waitForEvent/filechooser/setFiles handler. Confirm no pending script/acceptedupload before upload; then waitgeneration2. FullcanonicalScene29/file/IDs/context/crop/all100bytes/freshcanvas-tree-renderer/pausedindex3/noPackOnOpen exact.

ONE valid unknowncatalogcrop programmaticOpen refusal retainsGold/frame-tree-assets-canonicalfile and closes stagedcandidate. Startcontrolledtick0Gold then80Red/wholeframe independentliteral; two realpointertargets. At terminalboundary startONEprogrammatic openText(savedGoldText); observe realnativehashpending while generation2 remains accepted; synchronouslypublicDispose; await Errorconsumerdisposed. Candidate MAYallocateGL then close; no acceptedgeneration3/no newbinding. Originalacceptedidentities/tree/assets/crop/canonicalserialization retained at Red and pointers frozen. Postdisposed directOpen allocation0, late realcanvas/disabledStart/repeatedDispose safe. Physicalupload1/save1/Pack1; programmaticunknowncrop1+terminalOpen1+postdisposedentry1 are separatelyattributed, not fileuploads. AllactualGL populationexpected4 and listener2add2removeactive0/nativeis0/error0 throughAPIs BEFOREpageclosure. Screenshot inspected, app errors/rejections and CLIwarnings explicit, sourcehashesbeforeafterexact.

Record every firstfailure/allcontexts; evidence-only samepage repair can continue without duplicatePackSavephysicalOpen. No original1296/1304replay or proofrewrite; this is expressly requested correctedoneheadremainingacceptance. Newproof no currentRoot broadacceptance claim;1254/674 remainingUNRUN. Existing1296 staysOPEN until exactevidenceadoption/owneracceptance, no duplicateIssue. No productpush/PR/npmrelease/model/cadence/newpermanentchat change.

## C2D104 contract: exact pixel reflection

At exact adopted12a9b264ff7ba3c1779caa5286ab021c368039db, signed scale changes geometry while registered RGBA stays unchanged (#917). Quarter-turn rotation reverses both axes at180 degrees and explicitly excludes reflection (#1275). WebGL capture normalizes hidden RGB at alpha0 and reconstructs quantized colors. There is no exact single-axis pixel reflection provider. All-state mirrorImageAsset/pixelmirror/reflection searches found no matching implementation. Ready owned audit found only completed pending natives1283/1284/1285/985 and deferred1032;776 is Physics-owned.

Add synchronous mirrorImageAsset(asset:ImageAssetInput,axis:ImageMirrorAxis):ImageAssetInput and export ImageMirrorAxis='horizontal'|'vertical'. Both arguments required; no default/alias. Same dimensions; horizontal destination(x,y) copies source(width-1-x,y), vertical copies source(x,height-1-y). Preserve every literal RGBA byte including alpha0 hiddenRGB. Fresh independent result each call, existing registration copy semantics. No DOM/GPU/global retention/automatic geometry change.

Strict ordinary asset record with exact enumerable own data width/height/pixels; integer dimensions1..4096, no negativezero, exact ordinary nonshared Uint8Array. Inspect only four own metadata override names(buffer/byteLength/byteOffset/length); ignore irrelevant pixel extras without reading getters and do not enumerate indexed pixel keys. Validate asset and axis fully before typed copies/output. Malformed INVALID_ASSET; valid input above1MiB ASSET_LIMIT. Sourcecopy+output each<=1MiB, maximum2MiB internal typed payload. No schema/tree/renderer/Scene29/document/manifest/rootlock changes.

Own exactly16 package paths: src/image-mirror.ts;src/index.ts;README.md;consumer/README.md;consumer/capture-image.html;consumer/capture-image.mjs;consumer/image-mirror-types.ts;consumer/tsconfig.image-mirror.json;consumer/evidence/image-mirror/{probe.mjs,focused.json,browser-flow.js,browser-observations.json,saved-document.json,exported.png,screenshot.png,observation.md}. Prior committed capture/blur/shadow/resize/rotation proof unchanged. Source worker owns12 paths plus isolated build/browser; probe worker owns four probe/focused/type/config paths. Composition uses a separate existing host and isolated worktree/output/port. Root handles Wiki/GH/source review; root+THREE transient agents maximum. No concurrent shared checkout/config writes.

Acceptance: one affected Node22 build, common source/host check and scoped actual source+explicit compiled-root types, sourcebundle and compiled focused probes. Independent full-byte coordinate oracles for both axes, nonsquare/thin/hiddenRGBA, copies/aliases/random, getter0/typedallocation0 refusals, exact1MiB and measured2MiB payload. No broad producer suite/pack campaign.

ONE actual existing capture host flow: Capture cached original128x64/32768RGBA, horizontal reflection, explicit existing Sprite geometry128x64/fullsourceRect, copiedtree candidate admission before swap. Compare ALL32768 helper bytes and independent whole-frame premultiplied GL bytes with frozen tolerance2; real pointer/pixel/hit observations. Direct vertical3x2/all24literalbytes in same page, no second host flow. Invalid axis/getter/oversize refuse before host draw/read/mutation; retain accepted scene/tree/assets/pixels/hits/canonical document. Save once; physical document chooser upload ONCE into fresh canvas/tree/renderer; compare all bytes/IDs/context/crop/Scene29/file, helper unchanged onOpen. Restored public setPosition(8,0), ONEPNG export/public browser decode independent pixels, inspect screenshot. Dispose ALL created GL contexts/listeners, late pointer unchanged, pure CPU helper afterDispose. Product source frozen before first accepted actual flow; every first failure and all contexts retained, evidence-only same-page repair allowed without replay/duplicate SaveOpenPNG. Native OPEN until sole exact serialadoption then scoped leaf closes; composed current acceptance remains UNRUN1254/674. No performance/GC/contextloss/device/packinstall/productpush/PR/npmrelease claims.

## C2D105 contract: copied same-size RGBA source-over

At exact adopted12a9b264ff7ba3c1779caa5286ab021c368039db, helpers prepare one image. shadowImageAsset discards sourceRGB and explicitly excludes source overlay (#1240). Layered Sprites compose display pixels, but renderer capture requires WebGL and quantized readback. No DOM/GPU-free binary owned asset compositor exists. All-state compositeImageAssets/composeImageAssets/overlayImageAsset and source-over/composition searches found no matching pure helper. This is a bounded StageE asset preparation gap.

Add synchronous compositeImageAssets(background:ImageAssetInput,foreground:ImageAssetInput):ImageAssetInput. Both required and same dimensions. Encoded straight RGBA8 foreground source-over background. For each pixel A=fA*255+bA*(255-fA); output alpha=round(A/255). If A=0 outputRGBA0. Else channel=round((fC*fA*255+bC*bA*(255-fA))/A), no intermediate quantization. Integer numerators are exactly safe. Opaque foreground wins; alpha0 hiddenRGB never contributes; no linear-light/CSS-blend parity claim. Fresh independent copied result, aliasing input accepted.

Strict ordinary records/data descriptors and exact nonshared ordinary Uint8Array as existing resize preflight; four metadata override guards only, no indexed pixel key scan or irrelevant extra getter read. Validate BOTH inputs fully and equal dimensions before any typed copies/output. Malformed/mismatch INVALID_ASSET; valid eachinput above1MiB ASSET_LIMIT. Copy both sources plus output: each<=1MiB, max3MiB internal typed payload. No offsets/list/modes/extent expansion/automatic registration/DOM/GPU/global retention/schema/tree/renderer/Scene29/document/manifest/rootlock changes.

Own exactly16 package paths: src/image-composite.ts;src/index.ts;README.md;consumer/README.md;consumer/sprite-image-source.html;consumer/sprite-image-source.mjs;consumer/image-composite-types.ts;consumer/tsconfig.image-composite.json;consumer/evidence/image-composite/{probe.mjs,focused.json,browser-flow.js,browser-observations.json,saved-document.json,exported.png,screenshot.png,observation.md}. Preserve original source-switch host/default/controls and committed evidence. Source worker owns12 paths and isolated build/browser; probe worker owns four probe/focused/type/config paths. Mirror uses disjoint capture host and isolated worktree/build/port. Root handles Wiki/GH/source review, THREE transient workers with root, no shared checkout/config writes.

Acceptance: one Node22 affected build/common sourcehost/scoped actual source+explicit compiled-root types/sourcebundle+compiled focused probes. Independent BigInt rational half-up full-byte oracle, alpha boundaries/hiddenRGB/opaque/partial/order/random/aliasedinputs/copy isolation; invalid SECONDinput getter0 and typedcopy0; exact1MiB perasset/measured3MiB payload. No broad producer/pack campaign.

ONE actual existing sprite-image-source host flow: Compose default AtlasA2x2 with fixed foreground [255,0,255,128,0,255,255,128,255,255,255,0,255,255,255,128]. Expected ALL16 output [255,0,128,255,0,255,255,128,0,0,255,255,128,255,128,255]. Explicit Sprite80x80/full2x2 crop with new Composite image; copiedtree/candidate renderer admitted before swap. Preserve originalAtlasA/B controls. Independent full backing240x240 RGBA frame oracle tolerance2, partial/opaque pixels/hits/real pointers. Invalidsecondinput/getter/mismatch/oversize refuse before host draw/read/mutation; scene/tree/assets/pixels/hits/canonical document retained. Save ONCE and physical chooser upload ONCE into fresh canvas/tree/renderer; full bytes/IDs/ImageSourceConsumer context/crop/Scene29/file equal; no compositor onOpen. Restored public position edit; ONEPNG export/public browser decode independent pixels/screenshot. Explicit hostDispose all GL/listeners, late pointer unchanged, CPU helper afterDispose. Product frozen before first accepted Compose; retain every first failure/context, no acceptedflow replay/duplicate SaveOpenPNG. Native OPEN until sole exact serialadoption, then scoped leaf closes; current composed acceptance UNRUN1254/674. No performance/GC/contextloss/device/packinstall/productpush/PR/npmrelease claims.

## #1304 exact SECOND adoption verified; scoped delivery complete

Integration actualnotice: adopted12a9b264ff7ba3c1779caa5286ab021c368039db ONLYparentaa036507d4d0465adaf638c1cc5ebb9e4776811a, after #1296 FIRSTadoption. Root independently verified nativec5242eda232e92f38b28c22843e9229f2c1bbb99 ->4422c9ef4af0f8e4056f5b1ec4dfd66ee1bf9a98 onecommit/all8scopepaths/7exactbase-childblobs + consumerREADMEexactadditivesuffix preserving1296andearliercontent. Adoptedancestrytrue/originalmanagedexactHEAD/namedbranchclean/allworkingblobs/prior1296committedevidenceexact. Single-parentpatchadoption, NOTtwo-parentmerge/nativeancestorclaim.

Frozen terminalDispose correction delivered under scopedownerlifecycle: affectedNode22build/common/scopedtypes, sourcecompiled14controlledcases, ONEactual7-stage nativehashDisposeflow and exactserialadoption. Originalnative6097493807/#6746097493996 retains twoactualGLcontextscreateddeleteequal/native0/error0 and exactpointeridentity1add1removeactive0. In-flightnativehashcandidateCANallocatebeforeguardcloses; lateentryalloc0. CONTROLLEDFileDOMevent is not physicalchooser/latencyproof.

#1296 originalaggregate duplicateupload failure staysFAILED: actualuploads2/all4GLclean/binding3-unbind2 ended bypageclosure, NOTAPIwholeflowPASS. This correction is a separate focused flow, not originalsavedframe replay. #1296 scopedCLOSEDauthor6097511204/#6746097511624 retained.

NOnewbuild/types/browser/runtime/SaveOpenPNG executed by this closureaudit. ExactcurrentRoot12a9b264 composed acceptance #1254/#674 UNRUN. Close1304scopedimplementation; originalproof/failures/currentvalidationboundary preserved. Pending1283/1284/1285/SVG985/deferred1032/cleanuprefs remain; no productpush/PR/release.

Author6097518220/#6746097518715; actualGHstateCLOSEDverified. Both1296and1304scopedCLOSED, originalfailuresretained; currentcomposedUNRUN.


## #1296 exact adoption verified; scoped delivery complete

Integration actualnotice: adopted aa036507d4d0465adaf638c1cc5ebb9e4776811a ONLYparentc2fc537c51325a926ed1bed215b6c445a31fb25d. Root localGit independently verified original934d7f03f7195b0523bb8d965081583c17d70e3a -> nativec5242eda232e92f38b28c22843e9229f2c1bbb99 onecommit; all9scopepaths;8exactbase-childblobs and consumerREADMEexactadditivesuffix preservingcurrentcontent; adoptedancestrytrue; originalmanagedexactHEAD/namedbranchclean/allworkingblobs/committed7evidence retained. Single-parentpatchadoption, NOTtwo-parentmerge/nativeancestorclaim.

Scoped savednamedcrop function closes under ownerlifecycle after frozenbuild/types and genuine10-stagegen2fileacceptance plus exactadoption. Originalnative6097439746/#6746097439953 remains attributed: aggregate duplicateupload flow FAILED (actualuploads2/all4GLclean/binding3unbind2 ended bypageclosure, notwholeflowPASS). Do not rewrite that failure. Its inherited terminalDispose gap is owned separate #1304 native4422c9ef4af0f8e4056f5b1ec4dfd66ee1bf9a98 awaitingSECONDadoption.

No new runtime/build/types/browser/SaveOpenPNG executed by this adoption/closureaudit. Exactcurrentcomposedaa036507 acceptance UNRUN, remains #1254 under #674. Gitblobchecks are not runtimevalidation. Completed1296 notredone;1304 exactcurrentadoption verified on itsnotice. Priorpending1283/1284/1285/SVG985/deferred1032/cleanuprefs retained; no productpush/PR/release.

Authorreceipt6097511204/#6746097511624; actualGHstateCLOSEDverified.


## #1304 native delivery: terminal atlas Dispose

Contract Wiki1a3ddaf38e07f3d9d5c19eb21e7c0f7d2cfac01a preceded Issue1304. Authorfreeze f3fdb81460cf169c63c2e680678bc0a7b8e1a157/claim6097429234 preceded code. Exact immutable1296 parent c5242eda232e92f38b28c22843e9229f2c1bbb99 -> single native4422c9ef4af0f8e4056f5b1ec4dfd66ee1bf9a98. Root independently verified onecommit/singleparent/all8base-native-workingblobs/cleanbranch/retainedprior1296evidence. Managed /Users/user/.codex/worktrees/canvas2d-atlas-open-dispose/barocss, branchcodex/canvas2d-1304. Root + THREE transient workers split host/README/build, actualfunctionprobe/focused, and realbrowser/evidence. Independent8ownedpaths: host1README1newevidence6; schema/tree/renderer/core/index/Scene29/document/manifest/rootlock/typeconfig0. Prior1296proof preserved and not replayed.

Only two disposed checks: before freshcanvas; after awaited staging, close candidate then reject Error('consumer disposed') before reconstruction/swap/controller/ticker/binding. Existing live stage/selector/asset errors preserve identities and normalpausedsavedframe behavior; no generic competingOpen supersession. EntryafterDispose canvas/parser/GL/bind0; in-flight nativehash may create candidateGL then immediatelyclose, NOTallocation0.

Node22 affected264.2KiB/common strictsourcehost/current scopedatlas source+explicitcompiledroot types allFIRSTPASS. ActualopenText/selector/dispose bodies VMexecuted with publicsourcebundle andcompiledsupportingAPIs each7controlledfacilitycases. Predisposedentry allocation0; deferredstageDispose candidatecloseonce/no reconstruct-catalogassetread-newanimation-swap-ticker-bind; live and disposedstage reject originalidentity; selectoridentity/unknowncrop refusals retained; acceptedBluepausedindex1/liveoldresourcecleanup. Controlledstage is NOTrealnativehash proof.

ONE actual148SwiftShaderWebGL2 focused defaultmanual12literalRGBA host, SEVENstages, 933byte v1Scene29 canonicaldocument in memory ONLY SHA2569e3e32970c5ffb04380c31c18db5746c5f064f2a3b5dfbcc25f6cfd16d2ec97b. NativeSHA256 observedpending before synchronousDispose withONEoriginalcontext; exactoriginalpointerlistenerID1(target/callback/capture) removed once. Afterrealhash candidateGLcreated andclosed, Errorconsumerdisposed; generation1/canvas/tree/sprite/catalog/renderer/scene/crop/asset unchanged and publiccanonicalserialization exact. Postdisposed directOpen and CONTROLLED File/DataTransfer change event eachcanvas-hash-GL-bind delta0; nativeFile.text1 observed, no physicalfilechooser/latencyclaim. Late realcanvas anddisabledStartclick pointerEvents0; repeatedDispose safe.

ALLTWO actualGL eachshader4program2buffer3VAO2texture1FBO0 created=deleted/nativeis*live0/error0; identityledger1add1remove/active0. Root inspected screenshot: disabledcontrols/manualRedoverYellow/OpenfailedERROR/generation1. ThreeproductsourceSHA256 guards beforeafter unchanged. No sourcechangeafterfirstactualflow, no replay. Pack/Save/physicalchooser/upload/PNG all0. App0errors/rejections; CLI4ReadPixelsdriverwarnings retained. No functionalbuild-type-probe-browserfailure. Ownbrowserc2d1304/server31304 closed; do not infer 1296failedaggregate was replayed/fixed in place.

SoleIntegration adopts1296c5242eda FIRST, thiscorrection SECOND. Both immutablenativesOPEN until actualserialadoption/topology-basefinal-currentancestry-retainedproof; composed1254/674UNRUN. Original1296duplicateupload/4GLclean/binding3-unbind2 fixtureclosure failure remains attributed and linked1304. No currentcomposedacceptance/fullproducer/packinstall/performanceGC/contextloss/productpush/PR/npmrelease claims.

Native receipt6097493807 / #674handoff6097493996; Integration informed once. Both1296and1304nativecomplete, unadoptedOPEN pending sole exactserialadoption.


## #1296 native delivery: saved named atlas crop

Exact adopted parent934d7f03f7195b0523bb8d965081583c17d70e3a -> single native c5242eda232e92f38b28c22843e9229f2c1bbb99. Clean managed /Users/user/.codex/worktrees/canvas2d-atlas-reopen/barocss, branchcodex/canvas2d-1296. Root independently verified onecommit/singleparent/all9ownedbase-native-workingblobs/cleanbranch/priorproof unchanged. Own host1/README1/newevidence7 only; core/schema/Scene29/document/index/manifest/rootlock0. Contract Wiki7643114 and freeze27ceb10/claim6097302085 preceded code.

Private catalog selector matches numeric crop coordinates across Red/Blue/Clear; savedGold appends catalogGold with initialindex3. ValidGold reopens paused, firstdelta0 remainsGold and80ms wrapsRed. Existing bytes/dimensions/IDs/kind/refusals retained; same-session catalog metadata is not persisted tickerprogress.

Node22 affected264.2KiB/common/scopedsourcehost+explicitcompiledroot types and source+compiled actualselector probes passed: each7admissions/18refusals plusGoldwithoutmetadata refusal. Initial missingesbuild/ENOENT setup recorded, ignoredruntime symlink prepared, standardbuild thenpassed. Rootreview beforebrowser; sourceguard hashes before/afterunchanged.

ONE original actual148SwiftShader flow completed10stages: Pack->Gold->ONESave1054byteScene29 SHA256c00e318d8ee4d56d6082d5bc037197d3032184d4cc774939f2d0d5928316bb09 -> firstphysicalOpen freshpausedGold/full100RGBA/IDs/context/crop/canonicalfile -> unknowncrop refusalretention/candidatecleanup -> firstdelta0Gold/Tick80Red -> two realpointers -> Dispose. Full128000byte Gold/Red GL independentliteral tolerance2/max0. Originalgeneration2 all3GLdeleteequal/native0error0 andbinding2/2. Rootinspected gen2Red screenshot.

AGGREGATE FIXTURE FAILURE preserved, NOTwholeflowPASS: asyncrun-code continued aftermodal and uploaded itself; missed preuploadcheck then a secondCLIupload reopenedafterDispose. ActualONEchooser/TWOaccepteduploads/ONESave overall, extra fourthGL andbinding3/unbind2. All4actualGLexplicitpubliccleanup deleteequal/native0/error0, but latebinding/controller cleanup is NOTAPI-proved; pageclosure terminated latebinding as fixturecleanup only. Browser/serverclosed. App0error/rejection; CLI4driverwarnings retained. No productsourcechange afteracceptance, noflowreplay, noPNGexport.

Inherited concrete lateOpen/Dispose defect is separately owned #1304, contractWiki1a3ddaf published beforeIssue, freezef3fdb81/claim6097429234. #1296 remains immutable. SoleIntegration adopts1296FIRST, then1304 correctionSECOND. Both implementationnativeOPEN until exactserialadoption. Do not upgrade failed aggregate lifetime evidence. CurrentcomposedRoot acceptance1254/674UNRUN; no currentmergedvalidation/release/packinstall claims.

Native receipt6097439746 / #674handoff6097439953; Integration informed once. #1304 is executing with exactnativeparent and three workers.


## C2D103/#1304 author freeze (2026-10-10)

Contract Wiki1a3ddaf38e07f3d9d5c19eb21e7c0f7d2cfac01a precedes Issue1304. Exact immutable1296 parent c5242eda232e92f38b28c22843e9229f2c1bbb99; clean managed /Users/user/.codex/worktrees/canvas2d-atlas-open-dispose/barocss branch codex/canvas2d-1304. Own exactly8 paths from contract /tmp/c2d-atlas-open-dispose-contract.md: host1 README1 newevidence6 only. Node22 affectedbuild/common/scopedatlas source+compiledtypes; three workers split source+README/build, actualfunctionprobe/focused, focusedbrowser/evidence. Browser c2d1304/server31304. Root solecommit/Wiki/GH. Ignorednode_modules symlink prepared before any sourcewrite. No sharedcheckout/config writes. Original1296 remains immutable and honest aggregate fixturefailure; no1296flow replay. EntryafterDispose no canvas/stage/GL/bind; Dispose during nativehash maycreatecandidateGL thenclose, no swap/bind. Allfirstfailures/contexts retained. NativeOPEN until soleIntegration1296first/1304second; composed1254/674UNRUN.

## C2D103 contract: keep atlas Dispose terminal during Open

The #1296 validation driver completed a genuine saved Gold restoration, then an unintended second CLI upload called openText after Dispose. Source inspection confirms an inherited host defect: openText creates a canvas before awaiting stageCanvasDocument and later swaps/binds without checking disposed; dispose returns early once disposed. A file.text callback can also resolve after Dispose. The extra upload produced a fourth GL context and a third binding while only two bindings had been removed. All four GL contexts were explicitly cleaned; the late binding ended by page closure, not API unbind. Preserve that failed aggregate record and the successful original generation2 proof. All-state sprite-atlas/dispose/lateOpen/pendingOpen searches found no correction. Do not replay the1296 Pack/Save/physicalOpen flow.

Exact immutable #1296 parent is c5242eda232e92f38b28c22843e9229f2c1bbb99. Freeze the author checkout before code. Add ONLY two checks to the existing host openText: before fresh canvas creation, reject Error('consumer disposed'); after awaited staging, if disposed, dispose the staged renderer and reject the same Error before tree/controller/swap/ticker/binding work. Retain old parser/staging/selector/asset errors, catalog matching and all accepted assets/IDs/Scene29/document semantics. Existing dispose stays idempotent. This corrects terminal disposal, not generic competing-Open supersession. A call entering after Dispose allocates no canvas, parser work, GL or binding. A call already parsing may create a candidate GL renderer when the native hash completes; dispose that candidate immediately and never swap/bind. Do not claim allocation0 for that in-flight case.

Own eight package paths: consumer/sprite-atlas.mjs; consumer/README.md; consumer/evidence/atlas-open-dispose/{probe.mjs,focused.json,browser-flow.js,browser-observations.json,screenshot.png,observation.md}. Prior1296/1230 evidence is immutable. Root Wiki/Issue/handoff; three workers own host+README/buildoutputs, probe+focused, and browser/evidence. Separate managed worktree, Node22 packagebuild/dist, browser and port frozen after Issue assignment. No source/core/index/schema/manifest/root/lock/typesconfig changes. No product source edits after first accepted corrective flow.

Acceptance: affected Node22 build/common/current scoped atlas source+explicit compiled-root types. Execute actual bounded openText function in controlled facilities: pre-disposed entry refuses before create/stage; dispose during deferred stage closes candidate once, rejects, and does not reconstruct tree, swap canvas, create ticker or bind; live stage/selector/errors retain identities and existing behavior. Labels must distinguish controlled stages from native browser hash work.

ONE focused real existing atlas browser page using unchanged default manual atlas. Create its canonical document text in memory (no Save/Pack/file chooser/PNG replay). Start public openText, immediately call Dispose while public stage is awaiting native SHA-256 digest; await refusal. Record no accepted generation/canvas/tree/controller/binding mutation, accepted canonical file unchanged, one original binding removed and no replacement. All actual candidate/native GL populations are retained and deleted, nativeis*live0/error0. After disposal, direct openText and a DOM change event using a synthetic File both refuse before newcanvas/GL/binding; the File event is a controlled DOM injection, not a physical chooser or real file I/O latency claim. Check late realpointer and disabled controls, repeated Dispose safe, capture one screenshot, errors/rejections/CLI warnings and first failures. Instrument listener identities BEFORE sole host navigation and compare removal, excluding platform window instrumentation from host counts. No new Savedfile/PNG export artifacts; use original1296saved-document as historical scope only. Root verifies sole native commit/all eight paths/clean branch; soleIntegration adopts1296first then correctionsecond. NativeOPEN until exact adoption, deferred composed1254/674UNRUN. No broadsuite/packinstall/performance/GC/contextloss/productpush/PR/release.


## Six Canvas deliveries actually adopted and CLOSED (2026-10-10)

Integration notices and independent author local Git audits verified these exact serial adoptions. Each is one single-parent patch adoption, not a two-parent merge or native-SHA ancestry claim. All owned base/final blobs, exact additive reconciliations, original clean managed HEAD/namedbranch/working blobs and retained native evidence passed. Adopted SHAs are current develop ancestors. Shared1260 and all five implementation leaves are actually CLOSED; no composed runtime replay occurred.

| Issue | Native parent -> child | Adopted SHA / only parent | Exact owned scope |
|---|---|---|---|
|1260 Canvas|9b439af896ac707c0fa23c5d2f8b749d2d62c92f -> b85c1947c6c33558f95db7303de66a04cc53b4dd|8a744dadf52cd941303463df405d9da315f24c8c / ceba65bd38df88d51e284183fc9d24ecf02e48f8|README1/base133955-finalcf3588 exact; CAD7523e4a alsoadopted|
|1249|5f5ad866205a21510ac69552e704cc162fa253b5 ->4915469a20775312287733de3ea43a0ef82820cb|7a5adbccdd0c0d6f053052398bc804feea2aeb3a /8a744dad|13paths/11exactnativeblobs+README2 exactsuffixes;1260correction retained|
|1258|02bf0206a5850649cdba6f58d7523f48ea3738ff ->9bc23a24fc03ab2e4ca09cbf979ff6d50b484e8e|643bf081331396b6dddcb27e6edbfd26fb169a3e /7a5adbcc|13paths/11exact+README2suffixes;1249decoder retained|
|1266|65deaed23712cb1ca64a5d213cc899ee6b5225e1 ->6913f89c72f6ee4aa090b57db660517e02c9ab7c|934d7f03f7195b0523bb8d965081583c17d70e3a /643bf081|13paths/11exact+README2suffixes;URL/decoder retained|
|1273|6bd3376d6943a8d84b83ca62b0031a9ec8927bea ->ff64038fd16705b7e0e5fd880adb19b5ac3330d2|6a69467eebfdfe3778d9e002e35abcd39d97155b /934d7f03|16paths/14exactincludingindex+README2suffixes|
|1275|6bd3376d6943a8d84b83ca62b0031a9ec8927bea ->e58940be69dbff7933c179ead2117569dfb44ee2|de64434d6f4cbdac7280e15d848f92ea5ed03c81 /6a69467e|16paths/13exact+README2/indexsuffixes;crop export retained|

Author receipts1260=6097255931,1249=6097318601,1258=6097319015,1266=6097319438,1273=6097319869,1275=6097320295;674followups6097256065 and6097320638. Shared1260 closure6097246534 includes bothCAD+Canvas. Other five leaves closed under owner lifecycle after exact adoption and retained frozen author builds/actualflow. Native firstfailures, old saved Scene6/29 files, allGL populations, olddecoder observations and proof boundaries remain historical. Git verification does not upgrade old nativeproof to current composedRoot acceptance;1254/674 exact current build-types-browser-filePNG-lifetime UNRUN. Known corrections1283/1284 remain linked separate owned unadopted natives;1285/985 also pending. Deferred1032/cleanup refs preserved. No broad suite/pack-install/productpush/PR/release.

Next existingowned1296 is frozen at934d7f03 with actual hostSave/Open defect. Root+threeworkers execute host+README, boundedprobe, actualbrowser in disjointninepaths; no sourceafteracceptedflow, source/types/build review precedes accepted browser. Cache cancellation eightcombination controlled audit atimmutable1285 found no contractviolation; text audit foundonlyalreadyfixed1266. No duplicateIssue from those audits. Ignored newWT dependency symlink was missing: first buildENOENT/esbuild and probeERR_MODULE_NOT_FOUND retained, root linked existingdeps withoutinstall/config/productchange before retry. No functional result claimed at this ongoing stage.



## Author freeze #1296 C2D102

Contract Wiki7643114 preceded directIssue1296. Exact clean adopted parent934d7f03f7195b0523bb8d965081583c17d70e3a; managed /Users/user/.codex/worktrees/canvas2d-atlas-reopen/barocss; branchcodex/canvas2d-1296; effective Git easylogic/cyberuls verified without configwrites. Own nine paths from C2D102, no additional core/API/schema/manifest/root/lock edits. Existing staged validation/error identities stay unchanged.

Root Wiki/Issue/handoff. Worker1 owns ONLY consumer/sprite-atlas.mjs and consumer/README.md plus ignored package build outputs. Worker2 owns ONLY evidence/atlas-saved-frame/probe.mjs and focused.json; runs source-bundle/compiled bounded actual host selector/public catalog/controller checks after host source is ready. Worker3 owns ONLY evidence/atlas-saved-frame/browser-flow.js,browser-observations.json,saved-document.json,screenshot.png,observation.md; prepares flow while source/probe compile, then executes ONE actual compiled host after root source review and passing build/types. Separate CLIbrowserc2d1296/server31296; no source or evidence crosswrites. Product source completes before first accepted actual flow. No commit until all owned evidence is ready; root creates sole native commit and verifies blobs. No completed native claim at freeze.

Gold Open: paused reconstructed four-frame controller initial3; firstdelta0 retainsGold, Tick80 wrapsRed. Red/Blue/Clear retain original three-frame sequence matching0/1/2. One actual Pack/Gold/Save/physicalOpen/unknowncrop refusal/Start firstzero-Tick80/pointer/Dispose. All100bytes/exactfile/Scene29/IDs/context/crop/pixels/hits/noPackOnOpen/retention/allGL/lifetime recorded. No PNG export replay; original1230 proof remains separate. Composed1254/674UNRUN; unadoptednativeOPEN. No productpush/PR/release/deferred1032campaign.


## C2D102 contract: reopen the saved named atlas crop

At adopted source934d7f03f7195b0523bb8d965081583c17d70e3a, existing sprite-atlas.mjs Open accepts only frames[2] (Clear) and constructs initialFrameIndex2. Save is enabled for Red, Blue and packed Gold, so this host rejects valid files it just saved. The host blobac712b6a611c79c69d4f545b6e56939a69ad6b24 is unchanged through the latest adopted source. Source audit and all-state atlas/Open/saved-frame searches found completed843/1230/838 but no matching correction. This is a concrete consumer workflow defect, independent of pending pixel-crop/rotation/cache natives.

Keep current named catalog and exact atlas-byte/dimension checks. Match the saved Sprite crop by its four numeric coordinates against known catalog frames. Red/Blue/Clear use the original three-frame sequence and initial index0/1/2. For a saved Gold crop, append Gold only to that reconstructed controller sequence and use initial index3. The reconstructed controller starts paused. First controlled timestamp has delta0 and retains Gold; its80ms duration then wraps to Red. This is host catalog reconstruction from the current session, not saved ticker progress or a cross-session catalog policy encoded in documentv1. Unknown crops still refuse before replacing the accepted canvas/tree/renderer; dispose all staged rejected candidates. Keep asset copies, IDs/context, existing admission and pointer/disposal behavior. No document/schema/core/API changes.

Own exactly nine package paths: consumer/sprite-atlas.mjs; consumer/README.md; consumer/evidence/atlas-saved-frame/{probe.mjs,focused.json,browser-flow.js,browser-observations.json,saved-document.json,screenshot.png,observation.md}. Prior1230/843 proof remains unchanged. No new example, core helper/index/manifest/root/lock/type config or shared dirty checkout edits. Use an isolated managed worktree and build/browser outputs; server31302 and browserc2d1302 until actual Issue number is assigned, then pin names in the author freeze. Root manages Wiki/Issue/handoff; three workers partition host+README, probe+focused, and actual browser/evidence. They do not write each other's files or package build outputs.

Acceptance: one Node22 affected build, existing common/source-host and scoped atlas source/explicit compiled-root types. A bounded probe executes the actual host crop-selection logic with public catalog/controller functions for manual/packed Red, Blue, Clear and Gold; mismatched/unknown crops refuse, paused state and first-delta behavior stay explicit. No broad producer suite or package campaign.

ONE actual existing sprite-atlas host flow: Pack images, edit Gold, verify all100 literal packed bytes and independent premultiplied pixels/hits, Save once, physical document chooser upload once into fresh canvas/tree/renderer, compare exact full saved Scene29/asset100bytes/IDs/context/crop/file and pausedframe3. Open must not call pack again. One valid-in-image unknown catalog crop is refused; accepted tree/assets/pixels/hits/file stay equal and the rejected candidate is disposed. Start yields controlled firstdelta0 Gold then Tick80 Red; real pointer dispatch matches visible Sprite/Back. Dispose all actual GL contexts and listeners; late pointer does not dispatch. Inspect one screenshot, record every first failure and all resource populations. Product source is frozen before first accepted actual flow; evidence-only same-page fixes must retain first records. No new PNG export replay is required for this host-only correction; original1230 PNG proof remains separately attributed. Current composed acceptance staysUNRUN1254 under674. Native staysOPEN until exact serial adoption, then close this scoped leaf. No productpush/PR/npmrelease/packinstall/performance/GC/contextloss claims.


## #1260 shared documentation actually adopted and CLOSED (2026-10-10)

Canvas native9b439af896ac707c0fa23c5d2f8b749d2d62c92f -> b85c1947c6c33558f95db7303de66a04cc53b4dd adopted at8a744dadf52cd941303463df405d9da315f24c8c, sole parentceba65bd38df88d51e284183fc9d24ecf02e48f8. Author independently verified one native commit, one adopted commit, ONLY packageREADME; base133955e3a20bcc8fb375d5b9a1ff8ad5694f4912 and finalcf358854a6d7a2897dea62974f22f6105ea993e5 match native/adopted/current exactly. This is single-parent patch adoption, not two-parent/native-ancestry evidence. Adopted SHA and CAD7523e4a30802009b56c686bbe194ae4e2d79bdbe are current develop ancestors. Original managed /Users/user/.codex/worktrees/canvas2d-readme-1260/barocss exact nativeHEAD/namedbranch/clean preserved; original6096849885 and historical proof retained.

Both README subclaims adopted. Shared1260 actualCLOSED/Integration6097246534; author6097255931 and674followup6097256065. Frozen prose-only scope required no new runtime: no build/types/browser/GL/SaveOpenPNG run or claimed. Composed currentRoot acceptance remainsUNRUN1254 under674. Latestadopted/CLOSED supersedes only earlier1260 nativepending/sharedOPEN wording. Other1249/1258/1266/1273/1275/1283/1284/1285/985 natives remain immutable and unadopted; deferred1032/cleanup refs retained. No productpush/PR/release.

Explicit maximumparallel policy continues: root plus three workers independently audit next ready owned source work; no completednative redo, no unchanged waiting duplicates or integratedUI/OPEN wait. Existing ready work first; meaningful new gap needs source/duplicate audit, Wiki before Issue before code.

## Maximum-parallel correction natives complete #1283/#1284/#1285 (2026-10-10)

Explicit user request uses FOURavailableagents: rootplusTHREEtransientworkers in isolatedmanagedWT/buildoutputs/browserports. All three concrete corrections implemented concurrently. Frozen contracts d9a73d2/01a45d7 BEFOREIssues1283/1284/1285; authorfreezes18ad74d/60bcd75 andclaims6097121763/6097121979/6097135403 BEFOREcode. PlannerreceivedonlynewIssue numbers. Root reviewed source/host deltas beforefocusedacceptance and independently verifiedeach onecommit-singleparent/allownedbase-native-workingblobs/cleanexactbranch/retainedpriorproof. No shareddirtycheckout/config/source/rootlock edits. Root inspected rotation/cache screenshots; cropfocusedproof has no screenshotcontract. Old providers1273/1275 retain separately attributed filePNGflow; no correctedheadfilePNG/currentcomposedacceptance claim.

#1283 exactparent e58940be69dbff7933c179ead2117569dfb44ee2 → native71479903eab4370f20bd880b7d790069fb7d3b22, codex/canvas2d-1283, cleanmanaged /Users/user/.codex/worktrees/canvas2d-rotation-preflight/barocss,9ownedpaths(helper1README2newevidence6). Native6097161552/#6746097161784. Removedonlypixelindexedkeyscan; allasset/fourmetadataguards/mapping preserved; irrelevantpixelownextrasgetter0/indexedkeyenum0/refusaltypedcopy0. Node22affectedbuild/scopedsourcehost-explicitcompiledtypes/sourcecompiled304byteoracles/exact2MiBpassed. ONEfocusedactual148SwiftShaderdirect3x2/all24bytes/publicregistration2x3logical60x48/full32768GLliteral±2max0/7pointerfivehits/refusalretention/allTWOGLdeleteeq-native0error0/bind1unbind1/latepointer/CPUafterDispose. NOcapture-Rotate-Save-Open-PNGcontrolreplay. Firstprobe customtypedextras-vsbyteonlysnapshot assertion defect repaired evidence-only beforebrowser; browser0failures/app0/4driverwarn. Original8image-rotateproofblobsexact. Ownbrowser1283/server31283closed. SoleIntegration provider1275FIRST correction1283SECOND.

#1284 exactparent ff64038fd16705b7e0e5fd880adb19b5ac3330d2 → native0b12e83a8f36b1a8616ea295d128fc62304bdae0, codex/canvas2d-1284, cleanmanaged /Users/user/.codex/worktrees/canvas2d-crop-retention/barocss,5paths(host1newevidence4). Native6097188034/#6746097198462. LegacyretentioncomparesALLstablestate+exactdocument/excludesonlyGLdiagnosticcontexts; actualcountersremainvisible. Node22affectedbuild/currentcommon-scopedsourcecompiledtypes/boundedunchanged10readchanges12stablechangescomparison passed. ONEfocusedactual148page/physicalInvalid-OutOfbounds correctINVALID_SCENE-INVALID_ASSETretainedtrue/full307200literalframe-tree-assets-hits-documentexact. Firstfrozenhandlehookignored/Proxy7ordinaryreads mistakengetters assertion failed aftertruephysicalstatuses; SAMEpage evidence-onlyrepair/repeatedONLYtwoexplicitphysicalrefusals to measure drawread0/trueinheritedaccessor0; attemptsseparatelypreserved. Repeatedreads11/16/21keysremaintrue,changedactualframe-documentfalse. ALLONEGLdeleteeq-native0error0/bind1unbind1/latepointerempty/app0/favicon4044warn. NoExtract-Save-Open-PNG/decoderflow/sourceafteracceptedstatus;original8image-cropproofexact. Ownbrowser1284/server31284closed. SoleIntegration provider1273FIRST correction1284SECOND.

#1285 exactadoptedparent05cd9fc95144edc38a90af628fda0d745361e255 → nativee0c2181db41224972034e758ab2621481741bc0e, codex/canvas2d-1285, cleanmanaged /Users/user/.codex/worktrees/canvas2d-cache-reentry/barocss,11paths(cache1host2typesconfig2newevidence6). Native6097203245/#6746097203402. CompletePending/controller/cancellation/promisepublishedBEFOREcallerfetcher via onePromise microtask; canonicalreentrydedup1/distinctcap1ASSET_LIMIT/inside-and-earlydelete-clear-disposecancel/latebeforedcoderefusal. PublicAPI-keyLRUcopieslimits/schemaScene-document-URLloaderdecoder unchanged; fetchercallbacktimingonemicrotask documented. Node22affected263.8/common-scopedactualsourcehost-explicitcompiledtypes/sourcecompiledindependentcallbacks-erroridentity-cleanupreject-unhandled[]passed. Peerreadonlyprobe review refined disposedintrospectionunavailable/no-latedecode andunhandledcounterbeforeactualflow; nofunctionalbuild-type-probe-browserfailure.

ONEactual148compiledexistingcachehost98byteoriginalPNG/all16literalRGBA/Scene6CacheConsumer/160x120DPR2back320240: Load→Checkadmission→Reuse→Dispose; CONTROLLEDcallercallbacks withREALnativefetch/decode same1/distinct1+ASSET_LIMIT/dispose1signalabortedAbortErrorDISPOSED/Mainframe-bytes-tree-hits-file-retained/residentGET1. ALLONEGLshader4program2buffer3VAO2texture1FBO0deleteeq-native0error0/3bitmapsclose3/7listenersremoved/latecanvas+Loadactions4unchanged. RealERR_ABORTEDnotremote-serverstop;3olddecoder2x2backingsretainedpending1249. App0/CLIsolefavicon4044driverwarnings; three sourcehashesequalbeforeafterfirstacceptedflow. Ownbrowser1285/server31285closed. Original797proofpreserved; NONEnewSave-Open-PNGexportreplay. Disposedcacheresidentintrospectionnotclaimed.

AllnativesOPENunadopted, completeinownfrozencorrectivescope. Exactserialadoption/topology-allbasefinal/currentancestry-retainedproof thenownerlifecycleclose; deferredcomposedcurrentRootacceptance1254under674UNRUN. Pending1249/1258/1260/1266andSVG985/deferred1032/cleanuprefs retained. No newpermanentExecutechat/automation/model/supervisor/cadencechange, no productpush/PR/npmrelease/packinstall/broadproducer/performanceGC/contextlossclaims. Firstrootreadonlyearlyreceiptmissing/wrongparallelWT rotateprooflookup corrected/no runtimeeffect; priorWiki races fetched/rebasedpreservingremoteedits. Existingreadyfirst nextturn; donotredo completednative or createunchangedwaitingduplicates.

## C2D97/#1273 and C2D98/#1275 parallel native completion (2026-10-10)

Original exact adoptedparent6bd3376d6943a8d84b83ca62b0031a9ec8927bea → crop nativeff64038fd16705b7e0e5fd880adb19b5ac3330d2 and rotation nativee58940be69dbff7933c179ead2117569dfb44ee2. Separate clean managedcodex/canvas2d-1273 and1275 checkouts, each ONEcommit16frozenownedpaths/allbase-native-workingblobs independently verified. Root inspected both screenshots. Original provider receipts6097113475/6097113692 and #6746097116280; unadoptedOPEN, soleIntegration serialadoption pending. Existing code/currentRoot acceptance not conflated.

Crop Node22affectedbuild/source+compiledtypes/two700caseprobes/76earlyrefusalsgetter0alloc0/measured2MiB. ONE148SwiftShaderflow/rightcolumn1x2/all8literalRGBA/full307200GLbytesexact;1116Scene29Save/ONEphysicalchooseruploadfreshcanvasallbytes-ID-context-crop-fileequal/helperOpen0; restorededit/ONE2592PNG/publicdecode307200literalexact; ALL4GLcontexts createddeleteequal/native0/error0/bind3unbind3/latepointer. First expectedoriginal literal14instead16 failed AFTERacceptedcrop; evidence-onlyrepair SAMEpagecontinuedremainingSave/Open/PNG/noextractreplay/no productcodeafteracceptance. CLI Node18helprefusal before browser correctedNode22; app0/favicon404+4driverwarnings retained. Legacy instrumentation counters make old Invalid/Out-of-bounds retainedstatusfalse despite true independenthelper retention; concreteownedfix1284 frozenbeforecode. Original1273native remainsimmutable, not claiminglegacydefectfixed.

Rotation Node22affectedbuild/source+compiledtypes/two288byteoracleprobes/earlygetter0typedalloc0/measured2MiB. ONE148SwiftShaderflow/original128x64->64x128/all32768CPU+GLbytesexactmax0frozen2tolerance; Scene29Save/ONEphysicalchooserOpenfreshcanvasall32768bytes-ID-context-crop-fileequal/Openhelperunchanged; restoredposition8,0/ONEPNGpublicdecodeindependentopaque-partial-transparentliteralmax0; ALL5GLcontextsdeleteequal/native0/error0/bind3unbind3/latepointer. No build/type/probe/browserassertfailure; fourdriverwarnings/app0. Root typed-keyscanreview arrived after acceptedRotate, so testednativeimmutable retains indexedJSkeymaterializationbeforeASSET_LIMIT and overstrictpixel-extra refusal. JSkey storage/performance unmeasured;2MiBclaimtypedpayloadonly. Concreteownedfix1283 frozenbeforecode. Pending1249decoderoldbacking in bothproviders honest; composed1254/674UNRUN. Bothownbrowser/serverclosed. No productpush/PR/npmrelease/packinstall/broadproducer.

Current explicit maximumparallelcapacity is FOURagents: primaryplusTHREEtransientworkers. Workers concurrently execute1283rotationpreflight,1284cropstatus,1285cacheadmission in disjointsource/host/evidence and isolatedWT/buildoutputs/ports31283/31284/31285. ContractsWiki d9a73d2/01a45d7 precededIssues; freezes18ad74d/60bcd75 andclaims6097121763/6097121979/6097135403 beforecode. PlannerreceivedonlynewIssue numbers. No completedcorrectionclaim yet. Preserveoriginalproof and deferred1032; no newpermanentchat/model/cadence/automation change.

## C2D101 #1285 author freeze (2026-10-10)

Contract Wiki01a45d73ba0e6cdc290583c6aafce94b7f3447a7 preceded direct #1285. Planner received only1285. Exact clean adoptedparent05cd9fc95144edc38a90af628fda0d745361e255, branchcodex/canvas2d-1285, managed /Users/user/.codex/worktrees/canvas2d-cache-reentry/barocss before code. Owned11 paths per C2D101: cache1/existinghost2/newtypesconfig2/newevidence6. No overlap with cropstatus1284host or rotation1283helper. Third worker executes full isolatedsource/build/types/probe/ONEfocusedactualcacheflow/server31285; root Wiki/Issue/handoff. Original797 proof retained and no currentcomposedRoot/file/PNG replay claim. No code/checkresults yet atfreeze. Prior contracts/firstfailures/pendingnatives/deferred1032 preserved.

## C2D101 contract: admit image-cache pending work before caller reentry

Read-only audit at adopted 05cd9fc95144edc38a90af628fda0d745361e255 (cache blob8add5af657652301fa6b9e6879ced8dc6da23874) reproduced synchronous caller fetcher reentry before Pending insertion. Same canonical URL starts two fetches, distinct URL bypasses maxEntries1, fetcher-triggered dispose misses unregistered cancellation and can return INVALID_ASSET. image-cache.ts107-111 calls loadImageURL, which calls caller fetcher synchronously; Pending insertion130-131 is late. Closed #797 already contracts dedup/cap/cancellation, but its probe reenters only after load returns. Original native a8243cd22ff8f5e9544e9c993590f476fc730d69/adoption0ebd100f5e4ecd752b6a9f4062e425b4a2a5615a/actual integrated proof retained. All-state cache/reentry/fetcher searches found no matching open correction.

Publish complete Pending/controller/cancellation/promise into pending map BEFORE invoking caller fetcher. Same canonical reentry shares Pending; distinct miss sees maxEntries; caller-triggered delete/clear/dispose cancels admitted work with AbortError and cannot repopulate on late success. Use a mechanically complete promise (microtask fetch scheduling or explicit deferred result). Keep signatures, canonical keys/LRU/limits/copied RGBA/error semantics and ordinary URL-loader/decode unchanged; promise callback invocation timing may move one microtask. Do not claim remote-server stop. No schema/tree/renderer/Scene29/document/index/README/manifest/root/lock delta.

Own11 package paths: src/image-cache.ts; consumer/image-cache.html,mjs; consumer/image-cache-reentry-types.ts,tsconfig.image-cache-reentry.json; consumer/evidence/image-cache-reentry/{probe.mjs,focused.json,browser-flow.js,browser-observations.json,screenshot.png,observation.md}. Preserve historical examples/image-cache-probe and original #797 evidence. Exact clean adopted parent frozen before code. Separate managed worktree/build/browser/server31285, no shareddirty checkout/config writes. Root Wiki/Issue/receipts; third executor owns11 paths and source/build/checks/browser/native. Parallel crop/rotation corrections use distinct hosts and parent checkouts.

Node22 affectedbuild/commoncheckJs/scoped actualsourcehost+explicitcompiledroottypes/sourcebundle+compiled independent bounded callback probes: samekey fragmentdedup onefetch independentcopies; maxEntries1 distinct earlyASSET_LIMIT nosecondfetch; delete/clear/dispose fromcaller cancels registeredwork AbortError/late-successnoresident; cleanupreject/originalerroridentity; no new broad suite. ONE meaningful actual existing image-cache host: real sameorigin rgba2.png accepted16 literal RGBA/serializedscene/four known pixels-hits. New Check admission control uses three isolated caches: samecanonical callerreentry fetch1/two independent16bytecopies; distinct URL maxEntries1 ASSET_LIMIT/fetch1; disposeinsidefetcher signalaborted/AbortError/noresident/repeatdispose. Main accepted frame/tree/bytes/hits/file retained throughout. Reuse existing resident original PNG action validates retained maincache. Dispose mainrenderer/cache/alltestcaches; all createdGLresourcecounts deletioneq/nativeis*0/error0, disposedaccessrefused/listeners and latepointer scoped to host bindings. Retain every actual context/firstfailure, close own browser/server. No Save/Open/PNG export replay: representations unchanged and historic #797 file proof stays attributed to oldhead; new defect flow is exact correction proof, composed1254/674 UNRUN. No source edits after first accepted correction flow. Singleparent one nativecommit clean11paths; soleIntegration exact serial adoption before closing scopedissue. No productpush/PR/npmrelease/packinstall/GC/performance/fullproducer campaign.

## Parallel corrective author freeze #1283/#1284 (2026-10-10)

Published correction contract d9a73d2 preceded direct #1283/#1284; Planner received only new numbers. Original providers #1273 ff64038fd16705b7e0e5fd880adb19b5ac3330d2 and #1275 e58940be69dbff7933c179ead2117569dfb44ee2 are complete and immutable, independent16base/native/working blobs verified clean, receipts6097113475/6097113692 and #6746097116280. Original actual full file/PNG proof does not prove corrected exact heads. First Wiki correction push raced remote; fetched/rebased preserving b31cc14 before d9a73d2 publication; no dependent Issue/code before publication.

#1283 exact original native parent e58940be69dbff7933c179ead2117569dfb44ee2, codex/canvas2d-1283, cleanmanaged /Users/user/.codex/worktrees/canvas2d-rotation-preflight/barocss; owns9 frozen helper/README2/newpreflightproof6 paths. #1284 exact original native parent ff64038fd16705b7e0e5fd880adb19b5ac3330d2, codex/canvas2d-1284, cleanmanaged /Users/user/.codex/worktrees/canvas2d-crop-retention/barocss; owns5 frozen host/newretentionproof4 paths. Both clean before code, separate builds and browser sessions31283/31284, no sharedconfig/source mutation. Scope/checks per contracts above. Preserve original providers and their original eight evidence files. New focused defect flows do not repeat original Save/Open/PNG. Nativechildren remain OPEN unadopted; soleIntegration provider then correction serial adoption, composed1254/674unrun. Root owns Wiki/Issues; worker owns each isolated native. No broadtest/release.

## C2D100 contract: crop refusal status excludes observation counters

Root final review of #1273 found new observe().contexts draw/read counters participating in legacy invalid()/outOfBounds() JSON equality. Each observation itself reads pixels, so valid retained state can be reported false. This is a concrete host status defect; helper and independently observed refusal retention already passed. Preserve original native and all actual crop/Save/Open/PNG/all-four-GL evidence. All-state retained status/typed keys searches found no matching correction. Freeze exact original #1273 native parent in a new isolated checkout after original commit, with dependent serial provider-then-correction adoption by Integration.

Change only legacy retention comparison to compare stable observable scene/registered bytes/frame pixels/hits and document text without instrumentation read/draw counters. Keep observe().contexts available for resource evidence; do not hide counters or drop real state from retention. Both legacy Invalid and Out-of-bounds controls must report correct INVALID_SCENE/INVALID_ASSET and retained true for unchanged accepted state. Acceptance checks compare independent full tree/asset/document/pixels/hits and before-attempt GL draw/read counts, sampling only after the attempt. Include a real changed stable snapshot comparison proving retention false, and unrelated repeated reads must not change semantic comparison. No helper/API/Scene/schema/renderer/pixel algorithms or original proof changes.

Own consumer/sprite-crop.mjs and four new consumer/evidence/crop-retention/{probe.mjs,focused.json,browser-flow.js,observation.md}. Five paths. Reuse current common/scoped host types; no new example. Host-only change needs source checkJs/scoped types plus one meaningful actual original sprite-crop page with physical clicks of both legacy refusal controls; original default16-byte asset, independent frame/hits/tree/serialized file unchanged, status true, refusal draw/read0 before observation. Dispose every created GL and pointer bindings. No accepted Extract, duplicate Save/Open/PNG or helper-flow replay. Preserve original proof and first failures with separate attribution. No source changes after accepted correction flow; native open until actual adoption, composed #1254/#674 unrun. Wiki before direct Issue and author freeze before code. No product push/PR/release/broad probe/pack/install/performance campaign.

## C2D99 contract: bounded rotation preflight without indexed key enumeration

Root review of immutable #1275 native e58940be69dbff7933c179ead2117569dfb44ee2 found Reflect.ownKeys(pixels) before ASSET_LIMIT. It materializes every indexed key and rejects irrelevant own typed-array fields beyond the frozen asset-object/four-metadata contract. This is a concrete source defect, not measured performance/GC evidence. The review arrived after first accepted Rotate; original native and its one Save/Open/PNG/all-five-GL proof remain immutable. All-state typed keys/retained status searches found no matching correction. This separate owned correction may proceed from exact original native e58940be in a new isolated checkout; sole Integration adopts the provider first and correction second, preserving dependent patch topology.

Remove only the indexed typed-array key scan. Retain exact ordinary asset descriptors, dimension/type/prototype/nonshared/exact extent checks, four own metadata overrides/getter0, turn validation, budget before copied typed allocation, all pixel mapping/copies and limits. Irrelevant own string/symbol/hidden/accessor fields on ordinary pixels are ignored without getter reads. Never enumerate indexed pixel keys; an instrumented Reflect.ownKeys proxy records zero calls with pixels as its target for valid, extra-field, exact-budget and oversized cases. Asset object ownKeys remains required. No new API/schema/tree/renderer/Scene29/document/consumer/manifest/root/lock changes.

Own src/image-rotate.ts, README.md, consumer/README.md and six new consumer/evidence/image-rotate-preflight/{probe.mjs,focused.json,browser-flow.js,browser-observations.json,screenshot.png,observation.md}. Nine paths, preserve original eight image-rotate evidence files byte-for-byte. Existing scoped types/config reused. Node22 affected build/current scoped source+compiled root types and bounded independent source+compiled byte comparisons all turns, metadata/getter refusal, irrelevant own extras admission, ASSET_LIMIT/index-enumeration0/typed-copy0. One focused actual browser page imports corrected public source through existing capture host, exercises literal non-square all-turn output and extra-field accessor0, overbudget before typed copy, and displays a corrected prepared asset with independent pixels/hits, then disposes every created context. Do not repeat original full capture/Rotate/Save/Open/PNG flow or claim that original receipt is runtime proof for the corrected exact head. Original Save/Open/PNG proof stays separately attributed. New focused correction flow and affected build are the acceptance for this defect; composed acceptance remains #1254/#674. Freeze exact clean native parent/ownership before code. Preserve first failures. No product changes after first accepted correction flow, publication/broad campaign/pack/install/performance claim.

## Parallel author freeze #1273 C2D97 and #1275 C2D98 (2026-10-10)

User explicitly requested concurrent implementation. Contract Wiki fb39cb6 preceded directIssues1273/1275; Planner received only those new numbers. Both immutable author parents are exact adopted6bd3376d6943a8d84b83ca62b0031a9ec8927bea, clean before code. #1273 codex/canvas2d-1273 managed /Users/user/.codex/worktrees/canvas2d-image-crop/barocss owns16 paths frozen in C2D97 and existing sprite-crop host. #1275 codex/canvas2d-1275 managed /Users/user/.codex/worktrees/canvas2d-image-rotate/barocss owns16 paths frozen in C2D98 and existing capture-image host. Separate executors/build outputs/browser sessions/server ports31273/31275. No shared checkout writes. index/README native deltas are isolated additives, reconciled serially by Integration. Neither adopts the other's pending native. Root manages functionalWiki/Issues/receipts and follows both actual results. No implementation/runtime proof exists yet at this freeze.

#1266 native6913f89c is complete/handoff6096992842/native6096980786; own final source/build/browser proof unchanged. CompletionWiki first two pushes raced remote; fetch/rebase preserved all remote edits and published ef8ce33 before new contracts. An additional read-only develop query mistakenly used Wiki cwd and failed; actual product Git6bd3376d with Canvasdelta0 since65deaed was then checked. Those operational records are not runtime failures or new validation.

## C2D97 contract: owned pixel crop preparation

Existing ready owned audit found no unimplemented ready Canvas2D Issue. Fixed adopted6bd3376d6943a8d84b83ca62b0031a9ec8927bea source: public index has decode/blur/shadow/resize/pack but no cropImageAsset. Sprite.setSourceRect changes metadata and retains original bytes (#799); pack copies full inputs; getImageAsset returns whole copied asset and capture reads whole backing. Stage C small apps need to extract a reusable saved/packed subimage without maintaining a private pixel copier. All-state cropImageAsset/extractImageAsset/cropImage/Canvas2D crop/cropping/crop image/crop asset/extraction searches and related799/806/843/1230/1245 contracts found no matching copied pixel extraction contract.

Public synchronous `cropImageAsset(asset: ImageAssetInput, rect: SourceRect): ImageAssetInput`, reusing already public SourceRect type. Required exact ordinary own enumerable data rect{x,y,width,height}; finite integers x/y>=0,width/height1..4096, no negativezero; right/bottom within input. Extra/symbol/hidden/accessor fields refuse getter0. Input exact ordinary own enumerable width,height,pixels; dimensions1..4096; ordinary nonshared Uint8Array exactwidth*height*4 with no own buffer/byteLength/byteOffset/length overrides. Malformed descriptor/type/bounds INVALID_ASSET; valid input/output above1MiB ASSET_LIMIT. Full validation BEFORE typed pixel allocation/copy. Reuse copyImageAsset after preflight, output rows copied exactly. Every RGBA byte, including alpha0 hidden RGB, retained; source/result/repeated-result independent. Full-frame crop is independent exact copy. Source copy<=1MiB+output<=1MiB, max2MiB transient typed payload; no extra pixel scratch/DOM/fetch/decode/GPU/global retained state. No resampling/padding/outside region, normalized coordinates, DPR inference or automatic registry mutation. No schema/tree/renderer/Scene29/document envelope/manifest/root/lock changes.

Own16 package paths: src/image-crop.ts,index.ts;README.md,consumer/README.md;existing consumer/sprite-crop.html,mjs;consumer/image-crop-types.ts,tsconfig.image-crop.json;consumer/evidence/image-crop/{probe.mjs,focused.json,browser-flow.js,browser-observations.json,saved-document.json,exported.png,screenshot.png,observation.md}. Preserve prior sprite-crop evidence and existing sourceRect controls. Reuse existing host, no second crop example. This host differs from parallel rotation's capture-image host. Separate managed worktree/build outputs/browser session/server; shared Integration read-only. Root manages Wiki/Issue/handoff only; executor owns16 paths and full native checks. index/README edits remain isolated and additive for sole serial Integration reconciliation.

Author freezes actual clean parent/branch/paths BEFOREcode. Node22 affected build/commoncheckJs/scopedactualsourcehost+explicitcompiledroottypes; bounded independent full-byte crop oracle including nonzero offsets/fullcopy/thin/non-square/hiddenRGB/repeatedmutation, earlygetter0/typedalloc0/refusalbounds/counts/budget/exact1MiB+measured2MiB. One actual unchanged-original-host extended flow: original2x2/all16 bytes; ONE Extract right column rect1,0,1,2/all8 independent literal bytes, explicit logicalSprite80x80 retained; whole-derivedcrop1x2, transparent over yellow Back/green interior independent pixels/hits/realpointer. Direct browser non-square3x2 and hiddenRGBA oracle without accepted host replay. Prepare and admit copied tree/new renderer on fresh canvas before swap; preserve old host on any candidate refusal. At least malformed/outside/accessor/oversize actualrefusals retain scene/assetbytes/frame/hits/serializeddocument/getter0 and beforedrawread. ONE actualSave/physicalchooserONEupload/freshcanvas-tree-renderer/allbytes-IDs-context-crop-file-pixelhits/nohelperonOpen; restored public Sprite edit, ONEPNGdownload/publicbrowserdecode/independent literals/screenshot; Dispose+latepointer+everycreatedGL native0/error0/deletioncounts. Existing APIs alreadyavailable; include fullcreatedcontextsfirstfailures, no excludedpopulation/replayduplicateSaveOpenPNG. Pending1249decoderoldbacking honestly reported. PureCPUafterDispose copiedoutput works.

Nativecomplete remainsOPEN unadopted; after exactserialadoption verifytopology-allbasefinalblobs-currentancestry-cleanproof thenclose scoped implementation per owner lifecycle. ComposedcurrentRoot checksUNRUN1254/674. No broadproducer/pack-install/performance/GC/contextloss/newfilepolicy/productpush/PR/npmrelease. Wiki precedes directIssue; Planner new number only. Parallel rotation independent, do not adopt its native into this author parent.

## C2D98 contract: exact quarter-turn image preparation

Existingreadyowned audit found none. Fixed adopted6bd3376d6943a8d84b83ca62b0031a9ec8927bea index exposes resize/blur/shadow/pack but no rotateImageAsset/flipImageAsset. setRotation/setScale change display transform only (#865/#917 preserve registeredRGBA); pack uses unrotated source rows, resize samples same orientation, capture is quantized display readback. Stage C needs explicit reusable pixel orientation after decode, independent of display geometry. All-state rotateImageAsset/flipImageAsset/Canvas2D rotation/orientation/image rotation/flip/rotate image/quarter turn/reflect/mirror/pixel orientation searches found no matching pixel preparation contract. EXIF/browser orientation is not this helper.

Public synchronous `rotateImageAsset(asset: ImageAssetInput, quarterTurns: ImageQuarterTurns): ImageAssetInput`; exported `ImageQuarterTurns = 0 | 1 | 2 | 3`, both arguments required. Clockwise turns; no-0/negative/fraction/>3/nonnumber INVALID_ASSET. Exact ordinary own enumerable width,height,pixels; dimensionsinteger1..4096; ordinary nonshared exactUint8ArrayRGBA8/no own buffer-byteLength-byteOffset-length overrides/accessors/extra/symbol/hidden fields getter0. Input/output each<=1MiB, valid overbudgetASSET_LIMIT. Full preflight BEFORE typedcopy/output. Reuse copyImageAsset, one owned output, max2MiB transient typedpayload/source1+output1; no pixel scratch/DOM/GPU/globalretention. Exact source-to-destination mapping:0(x,y),1(h-1-y,x),2(w-1-x,h-1-y),3(y,w-1-x). Odd turns swap outputdimensions. EveryRGBA includingalpha0hiddenRGB retained; identity independentcopy/source-output-repeatcopies isolated. No interpolation, arbitraryangle/reflection/crop/EXIF/colorspace/DPR/automaticregistration/schema/tree/renderer/Scene29/document-envelope/manifest/root/lock change.

Own16 packagepaths: src/image-rotate.ts,index.ts;README.md,consumer/README.md;existing consumer/capture-image.html,mjs;consumer/image-rotate-types.ts,tsconfig.image-rotate.json;consumer/evidence/image-rotate/{probe.mjs,focused.json,browser-flow.js,browser-observations.json,saved-document.json,exported.png,screenshot.png,observation.md}. Preserve priorcapture/blur/shadow/resize evidence and controls. Reuse existing capture host original cachedRGBA and replaceTarget copiedtree-publiccrop-newrenderer-admitbeforecanvasSwap. Parallel crop uses sprite-crop host, so host files do not overlap. Separate managedworktree/build outputs/CLIbrowser/server. Root Wiki/Issue/handoff only; executor owns16 paths and fullnativechecks. Isolatedindex/README additive reconciliation by soleIntegration; no nativecrossadoption.

Author freezes actual clean parent/branch/paths BEFOREcode. Node22 affectedbuild/commoncheckJs/scopedactualsourcehost+explicitcompiledroottypes; independent full-byte permutation oracle allturns/non-square/thin/1x1/hiddenalpha/identity/repeatedcopies/random/budgetexact1MiB/measured2MiB, earlymalformedgetter0/typedallocation0. ONE actual originalcapturehost flow/source64x32DPR2back128x64/copiedoriginal32768bytes; ONE Rotate90 fromcachedsource produces64x128/all32768RGBA independent literal permutation; explicit logicalSprite128x64 retained/no automatic geometry inference. Whole sourceRect updated64x128 before registry/candidateadmission. Predefined partial/opaque/transparent pixels-hits and realpointer; direct3x2/allturns exactCPUinactualbrowser, not hostflowreplay. Actualinvalidturn/accessor/oversize refusals retain acceptedframe/tree/bytes/hits/serializedfile/getter0/drawread0. ONE actualScene29Save/separatephysicalchooserONEupload/freshcanvas-tree-renderer/all32768bytes-IDs-context-crop-file-pixelhits/nohelperonOpen; restoredpublicsetPosition8,0 retainsbytes/movespixel-hit; ONEPNGdownload/publicbrowserdecode/independent premul literal samples/tolerance2frozen/screenshot; Dispose+latepointer/everycreatedGLnative0/error0/deletioncounts/pureCPUafterDispose. Track all actualcontexts and firstfailures, no hiddenreplay/duplicateSaveOpenPNG/excludedpopulation. Pending1249olddecoderbacking reportedhonestly.

Nativecomplete remainsOPEN unadopted; exactserialadoption topology-allownedbasefinalblobs-currentancestry-retainedcleanproof thenclose scopedimplementation. ComposedcurrentRoot acceptanceUNRUN1254/674. No broadproducer/pack-install/performance/GC/contextloss/newfilepolicy/productpush/PR/npmrelease. Wiki BEFOREdirectIssue; Planner newnumber only. Parallelcrop implementation remainsindependent.

## C2D96 #1266 native complete — single-line text scratch release (2026-10-10)

Exact frozen adopted65deaed23712cb1ca64a5d213cc899ee6b5225e1 → single native6913f89c72f6ee4aa090b57db660517e02c9ab7c, codex/canvas2d-1266, clean managed /Users/user/.codex/worktrees/canvas2d-text-scratch/barocss.13 owned package paths: browser-text1,README2,types/config2,evidence8. Existing browser-text host/prior proofs unchanged. Wiki d9b65ee preceded directIssue1266; freeze1c2c479/comment6096885743 preceded product code. Planner received only1266.

Finally releases single/multi/wrapped private2D width0 then height0 independently, suppressing cleanup setter failures while preserving original result/refusal and attempting height after width throw. Public APIs/text policy/font/readiness/bounds/DPR/1MiB/copiedRGBA/layout/errors retained. Missing explicit reset is not measured permanent leak/GC proof. Node22.22 affected263.8KiB/commoncheckJs/scoped unchanged source host+explicit compiledroottypes/sourcebundle+compiledfocus pass53 facilities/28 preflight/getter-DOM-canvas0. Four batched synchronous isolated calls, no overlapping-execution claim. One worker probe/types/config/focused only; root source/docs/build/dist/browser.

ONE actualChromium148/ANGLE Vulkan SwiftShader/WebGL2 page/9stages/6realpointer, unchangedbrowser-text320x144DPR2back640x288. HI60x36/all8640bytes-layout-bounds and A1.5/all3240-printable-$20/all21712 exactly equal independentnativeCanvas2D; copies retained. Actual invalidfont/1000pxoversize and clearly CONTROLLEDreadthrow refuse/acceptedframe-tree-bytes-layout-candidates-serializedfile retained/textscratch0. Actual12508bytev1Scene29Save SHA4aeb74cd016d434aac3bd630671ba967121d9c29ee4bfff3befba795853d5f19/separatephysicalchooserONEupload/freshcanvas-all8640bytes-IDs-context-layout-pixelhits-helperfontscratchunchanged. Restored public helper+glyph.setLayout -$20 all21712independent bytes. ONE8317PNG640x288 SHA490f92f9084659162229334540edc43dc129d2654b7a099216cd466bd8587fe7/publicdecode737280/twoindependentliteral samples exact/screenshot inspected.

Ten actual private text2Dbackings0x0/fourreference0x0; frozenparent image decoder retains640x288 before pending1249adoption, bitmapclose1-after0. Display4=disposed4/live0/bind4=unbind4/latepointer6unchanged. ALL5actualGL shader4program2buffer3VAO2texture1FBO0createddeleteequal/nativeis*live0/error0/cap4096/noneexcluded. App0;CLI4driverReadPixelswarnings retained; ownbrowserc2d1266/server31266closed. No productcodeafterfirsttext/replay/duplicateSaveOpenPNG. First cacheddiff whitespaceflow:28/unhandedc7bb3735 recorded/repaired/evidence-only amendedbeforehandoff to6913f89c; no build/type/probe/browserassertfailure.

Native complete; Integrationpending, IssueOPEN-unadopted. SoleIntegration adopts once, preserves READMEadditives. On actualnotice verify topology-parent-native-adoptedSHA-all13basefinalblobs-currentadoptedancestry-retainedcleanproof; then close scoped implementation per owner lifecycle. Composed currentRoot acceptance UNRUN1254/674: build-types-text+URLstream-decodecleanup-resize-shadow-capture-blur-packing-alphaMask-browser-file-restorededit-PNG-lifetime. This frozenparent+delta is not composedRoot proof. Prior1249/1258/1260/985native/deferred1032/cleanuprefs preserved. No broadproducer-packinstall-GC-performance-contextloss-productpush-PR-npmrelease.

## Author freeze #1266 C2D96

Author freeze #1266 C2D96 before product edits. Wiki d9b65ee contract/eae64e3 Issue link precede this claim.

Exact clean adopted parent65deaed23712cb1ca64a5d213cc899ee6b5225e1. Branchcodex/canvas2d-1266; managed /Users/user/.codex/worktrees/canvas2d-text-scratch/barocss.13 owned package paths frozen in contract: browser-text.ts,README2,text-scratch-types.ts,tsconfig.text-scratch.json,evidence/text-scratch8. Root source/docs/build/unchangedhost actualbrowser/dist; one bounded worker probe/types/config only. Prior1260/1249/1258 immutable natives are not adopted at this parent.

finally resets privatecanvaswidth0 andheight0 independently for single, multiline andwrapped, suppressingcleanupsettererrors without replacingoriginal result/refusal. AllpublicAPI/output/errors/font/DPR/caps remain. No new schema/renderer/Scene29/document/index/root/manifest/lock. Existinghost/evidence unchanged. One accepted actualbrowser flow/independentCanvas2D allRGBA/direct single+retentionrefusal/ONE Save-physicalOpen-PNG/fullactualGLdispose; pending1249decoder scratch not assumedreleased. Staticcontrolledcleanupthrows notphysicalplatformfailure/GCleakproof. No broadproducerpackinstall or release.

---

## C2D96 Issue link

Wiki d9b65ee82bd6c0da7ac4ef073c8d6bb29359d931 preceded direct Issue [#1266](https://github.com/barocss/barocss/issues/1266). Planner received only #1266. Single-line browser text scratch cleanup contract is ready for exact author freeze; no product edits or acceptance yet.

## C2D96 contract — release single-line browser text scratch backing

No existing unimplemented ready owned Issue was found. At adopted65deaed23712cb1ca64a5d213cc899ee6b5225e1, browser-text.ts finally zeros its private canvas only when lineAdvance is present. Public rasterizeBrowserText therefore leaves its scratch backing at default or raster size on success/error; multiline/wrapped paths release it. Existing1024/1170/1186/1192/1199 are completed. All-state canvas2d text scratch and rasterizeBrowserText cleanup searches found no matching single-line cleanup fix. This is missing explicit backing reset, not a measured permanent leak or GC guarantee.

Keep all public signatures, ASCII policies, font validation/readiness, bounds/DPR/1MiB, copiedRGBA/layout/result shapes and existing errors. Once a private canvas is created, finally attempt width0 and height0 independently on all three helper paths, including setup/measurement/draw/read errors. Suppress cleanup setter errors as the existing multiline policy does, preserving the original result or refusal; width-reset throw must not skip height reset. No canvas is created for validation/API preflight refusal. No new API, font loader, retained global or renderer/resource category. Caller bytes and prepared result survive cleanup.

Own ONLY src/browser-text.ts, README.md, consumer/README.md, consumer/text-scratch-types.ts, consumer/tsconfig.text-scratch.json, consumer/evidence/text-scratch/{probe.mjs,focused.json,browser-flow.js,browser-observations.json,saved-document.json,exported.png,screenshot.png,observation.md}. Existing browser-text host and prior observations/probes unchanged. Root source/docs/build/browser; bounded worker probe/types/config only. Exact clean author parent frozen before code. Schema/tree/renderer/index/Scene29/document-envelope/manifest/root/lock unchanged. Prior1249/1258/1260 native deltas stay immutable and unadopted.

Node22 affected build, commoncheckJs, scoped unchanged source host and explicit compiled-root types; bounded independent controlled facilities cover successful copied bytes/layout, default/printable input, single/multi/wrapped, preflight0canvas, setup-nullcontext-invalidfont-unreadyfont-metrics-draw-read-allocation refusals, cleanup width/height throws preserving result/errors and height attempt, concurrent independent calls. One actual Chromium unchanged browser-text flow: direct single preparation independent Canvas2D metrics/fullRGBA oracle, one accepted host label with allbytes/pixelhits/realpointer, actual invalidfont/oversize and controlled read failure retainaccepted serializeddocument and releaseprivatebackings. One actual Save/separate physical chooser ONE Open freshcanvas samebytes/text/layout/IDs/context, no font/helper on coldOpen; restored public helper+setLayout, one PNG download/browser decode/independent samples, screenshot and all actual GL/bitmap/dispose. Track every created context and first failure, no hidden replay or duplicate Save/Open/PNG. Pending1249 is not required; decoder scratch behavior follows frozen parent and must be reported honestly. Existing native proofs remain distinct from future composed1254/674 acceptance. No fullproducer/pack/install/device-performance/GC/contextloss/newtextcapability/release campaign.

Owner lifecycle: native complete remains OPEN until exact serial adoption. After adoption retain author build/actualflow and close scoped implementation; deferred composed checks live1254 under674. Existingreadyfirst; no integratedUI/OPEN wait.

---

## Native complete #1260 — Canvas2D README Scene consistency

Exact adopted parent **9b439af896ac707c0fa23c5d2f8b749d2d62c92f → single native b85c1947c6c33558f95db7303de66a04cc53b4dd**. Clean managed `/Users/user/.codex/worktrees/canvas2d-readme-1260/barocss`, branch codex/canvas2d-1260. ONLY package README,13 corrected paragraphs; base133955e3a20bcc8fb375d5b9a1ff8ad5694f4912 → childcf358854a6d7a2897dea62974f22f6105ea993e5. Existing ready shared1260 selected after1258 native completion. Wiki7c984a7/claim6096835081 before edits; no new Issue/Planner number.

Pinned source: validateScene0..29 preserves inpu