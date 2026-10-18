---
work_id: issue-2098
artifact_type: backlog-index
status: ready_for_build
owner_role: BaroCSS Planner
source_request: https://github.com/barocss/barocss/issues/2098
last_updated: 2026-10-18
---

# Rendering Studio — Issue and Wiki index

## Environment Preview — #2164 native bounded complete, 2026-10-18

[Owner completion receipt](https://github.com/barocss/barocss/issues/2164#issuecomment-6244213191). [Planner P1 scope](https://github.com/barocss/barocss/issues/2164#issuecomment-6244205950). Current12/13 **Shaded → Scene → Environment → Preview environment** explicitly inspects sky/ground illumination, ambient, exposure multiplier, ACES/None, background and AO before accepting. Raw-only input, mountedcontrols/nativefocus, lastvalid/outofdate/invalidcorrections stay intact. Cancel/Escape restores acceptedsettings, Apply is one historycommand; samevaluePreview/no-op retainsredo. This is the next bounded F12/RS4 interpretation of generic Preview→Apply workflow, not a retroactive promise from completed2116 Apply/Cancel.

Beforecode262df141/fixture3cfb9f75; product **f3bfd9a902c3141eac0095e45819ea93adb03dea**; provider **7bd82291afe9fedaedd7b92b940623604209ec70**; software6ebe34a2142e13cba5df961484ddbd956599edd4; firstfreeze8b1ad99a/retryf493a833/driver **2884bd35bc0e9624749bdc46a17567acb5e59a18f18a592427e4a3e63a2baeba**; native/independent/visual **45eb41100c9434343b47fbe5e484a92d083cdf0f**; docs31765a204b0480c7e537be96fdd917b950490219; seal **eccee241bf603f3d49fd75cfbe5d0e1a8733fb83**,70manifest SHA **abf3c068f63e5efbae7a9fe6d0ea8445d54d4b0243bb6c2567576ed60f87ea93**, actual+immutableexact (exclude only original2foreignVPtypinglines by explicitnormalization; workingwholee03d9c28). Existingstrict52078/session86971/exactqualifiedsource retained. No provider/CAD/codec/schema/root/lock/deps/install/resources/GPUcampaign/productpush/merge/deploy/release.

338tests/type/build PASS;573exactapp/2897actualprovider blobs reverifiedafter native; Node22/TS5.9.2/Vite7.1.5/existingdeps. No observedsoftwarefailure; source-reviewexplicitrequiredAOvalidationfixed before native; existingbundleadvisory. FinalheadedChrome155/Playwright1.62.1/nonfallbackWebGPU mapped spruce5groups PASS,8explicitPreviews,25PNGs=21opaque1280×800frames+4UIscreens;20wholeRGBAcomparisons15exact/5contrasts. Literal env4477cc/c3a58e/ambient1.3/exposure1.8/ACES/bg183244; AOoff.02/1 thenon.06/1.4. Environment/backgroundchange affects1,024,000pixels; **AO-onlyatfixedenvironment64,746pixels**. Repeat/invalid8.01/emptyAOradius retainlastvalidactualpixels/raw; Cancel/Escape/Undo/freshoriginalvaluesPreview exact999d. ApplyPNG exactcandidate; Redo/samevaluePreview/freshCancel exactauthored. No masks/pixeltolerance.

SunSolo/rig/source/material/camera/shots/selection/checkpoint preserved through PreviewCancel. Supporting publiccapturePng duringactualSolo+AOoncandidate produces original999d/acceptedfullrig, then restores exactcandidate/Solo/camera/DPR. NativeUIExport remainsdraftlocked; do not promote supportingAPIproof to nativeExportadmission. NativeColor/labeledsupportingactualmodal syntheticfields/stale-invalidpublicAPI refusals preserveauthority; no privateepoch/token/acceptedwrites or fabricatedstaleDOMevents. Three actualfull13downloads: beforeoriginal49dda16876B; final/fresh16878B **6ac4b30b9e9ac2701aac5b80206565db9091e16518400db9bbf8fb529aa7f0f1**, independentlychangesONLYenvironment/background/AO. WholeCADf91fb470/64×64PNG40e061d2/CRC/everyotherauthoredfield/manualcheckpoint exact. FreshnativeOpen/re-editPreview/Cancel/PNG/Saveexact; current1.25 CSS932×822→1165×1028/fresh3 CSS808×822→2424×2466. No page/console/hook/cleanup errors; ownedbrowserexit0.

**First failures preserved:** firstdriver2c4d636d passedraw/Preview/AOoff-on64746/CancelEscape, then receipt.rigs.push failed frommissinginitializer. Retain firstreceipt/screens/driver/freeze. Onlydriver rigs:[]/freshunusedretryoutput changed; product/threshold/oracles unchanged. Independentcheckerthen wronglyrequired same-name corrective-input UI screens acrossruns toequalbytes. Preservefirstchecker/log; narrowedcross-runcheck to actualRGBAframes(all8overlapbyteexact); eachUIkeepsownSHA/size/CRC/rootreview. Wholecorrectedcheckerpasses; no newnative rerun/productrepair/firstnativepassclaim. RootactualAOcontrol/acceptedoutput/fresh3Preview reviewpasses; SceneInspector scrolls, no simultaneouswholeInspectorclaim.

![Actual environment and AO Preview controls](images/rendering-studio/2164-environment-preview.png)
![Actual accepted saved-shot environment output](images/rendering-studio/2164-environment-output.png)
![Fresh DPR3 source-original temporary Preview with native focus](images/rendering-studio/2164-environment-fresh.png)

Current12/13admissionnative13treeproof; older5–11Previewexcluded/sourcepreserved,nooldnativecampaign. ExistingAOviewdependence/exposuremultiplier/hemispherecolor remaintruthful. F12/RS4HDRI/IBL/GI/catcher/widerquality/artistic/photometry/photorealism/capacity/physicaldisplay, Integration/release remainseparate. Shared2137–2141/GPU2107/2144 keepowners. Nextserialreadinessreview: GroundPreview is potentialindependentF12/RS4 authoringwork but mustfirstfreezeacceptedStage/output/resource-restorationcontract; custommateriallibraries needseparatecatalog/lifetimecontract. Neither is an activeleaf. No routineACK/approvalwait.

## Directional light from view — #2163 native bounded complete, 2026-10-18

[Owner completion receipt](https://github.com/barocss/barocss/issues/2163#issuecomment-6244089891). [Frozen P1 scope](https://github.com/barocss/barocss/issues/2163#issuecomment-6244044365). Current complete12/13 **Shaded**, select directional light → **Use view direction** copies normalized local camera target-minus-position into only three direction raw fields. Preview/Apply remain explicit; other corrective raw text, last valid Preview and saved camera stay intact. Actual pinned shader uses negative authored direction for surface-to-light; incoming-ray sign is explicit. This replaces vector magnitude with1, not attachment/positioning/pointspot aiming. Older1–11/pointspot excluded in source.

Before-code8bda1690; product **59f84879cdf640b8e82e3c28a7cfa582e10c21d9**; provider **7bd82291afe9fedaedd7b92b940623604209ec70**; consumer2c720368; driver **bfd433fe7e45ec513882b82f8af0beba423fb1b0382f40031a6805cf6ec070a9**; native/independent/visual **927ede0493f3e51ebfd51f2667fbfae264dc1bcf**; docsbb9f1e42; seal **6a7603b59c97bef720c32a37c751570ff122b5f8**,44-entry manifestSHA **490da6283cce21b41717a9c81273d24676d95d19e7c44cb38c0aed3176820bfd**, actual+immutable exact. Dedicated worktree and strict52077/session57605 retained. Foreign wholeViewportf50d8074/originaltwo typing lines unchanged; no provider/CAD/codec/schema/dependency/root/lock edits/install.

335tests/type/build pass on570 exactapp/2897actualprovider files. First TS2531 raw-null-narrowing failure retained and corrected before native; no native failure/retry. First headed Chrome155/Playwright1.62.1/nonfallbackWebGPU mapped spruce flow4groups pass:16PNGs (11opaque1280×800RGBAframes+5UI),10wholeframecomparisons/7exact. Independent defaultcamera literal incomingvector matches within1e-15 decimal arithmetic tolerance only; raw3-only/nodeidentity/nativefocus/repeat invariance verified. DefaultPreview changes427358pixels, Cancel exactoriginal999d. SoloPreview changes427380pixels; invalidintensity8.01 survivescopy/refusedPreview with lastvalidpixels, Cancel exactacceptedSolo.

NativeRight+X preserves target/distance/projection/FOV and gives exact[-1,0,0]/positivezero; one direction-only Apply changes accepted savedshot PNG386776pixels. Undo exactoriginal/Redo exactauthored. SubsequentintensityApplyUndo/sameRightno-opApply retainsredo/whole scene. Three actual full13downloads: before49dda16876B; final/fresh16869B/SHA **81aea4c083bd6f70d4f45d36f5243f6c7bcbc81b95769d4392df1255e74b4504**, independent whole-object transform changes only sun direction. SourceCADf91fb470/embedded64×64PNG40e061d2/everyotherfield/manualcheckpoint exact. FreshnativeOpen/currentviewre-editCancel exactauthoredPNG. Current1.25 CSS932×822→1165×1028; fresh3 CSS808×822→2424×2466. No page/console/hook/cleanup errors, ownedChromeexit0. Independent stdlib wholefile/PNGCRC/RGBA/HiDPI checker and rootactualimage review pass.

![Actual directional action with native keyboard focus](images/rendering-studio/2163-direction-control.png)
![Actual accepted saved-shot PNG after Right incoming direction](images/rendering-studio/2163-direction-output.png)
![Fresh DPR3 current-view raw re-edit while accepted Right lighting stays visible](images/rendering-studio/2163-direction-fresh.png)

**Planner final evidence check — 2026-10-18 KST:** Matched all 44 manifest entries against immutable seal `6a7603b59c97bef720c32a37c751570ff122b5f8` and current bytes. Checked all three actual complete downloads: original49dda, final/fresh81aea4c0 exact pair; every JSON field matches original except `tree-sun.direction = [-1,0,0]`. Source and embedded PNG digests stay exact. All three public Wiki PNGs return HTTP200 and match retained bytes. Reviewed native direction control and accepted Right-lighting output. Owner records 335software/type/build, four native groups, ten image comparisons and current1.25/fresh3 proof. First TS2531 narrowing failure is retained; native first passed. New-action stale gating remains source-reviewed as explicitly stated, not a fabricated native action. Planner ran no new browser campaign. Bounded native #2163 is complete; #2164 environment Preview is now the sole current task above, with final proof pending. Shared owners, Integration, physical-display and release gates remain separate.

NativeColor/actualmodal synthetic disabled-control refusals are labeled. New-action stalebase/token gating source-reviewed; existingpublic stalePreview rejection is supporting API proof, not a fabricated stale-button event. Narrow numericinputs visually truncate decimals while verified raw values remain exact. No masks/pixel tolerances/newGPU/resourcecampaign. One F10/RS4 convenience; wider gizmos/rigs/HDRI/IBL/area/IES/GI, artistic/photometry/physicaldisplay/capacity/photorealism, Integration/release stay separate. Shared2137–2141/GPU2107/2144 retain owners/dependencies. Product local only, no push/merge/deploy/release. Next serial step: review ready unmet rendering/pro-tool requirements against exact provider, then freeze one bounded independent leaf; no second active task or routine ACK.

## Intended PNG preview — #2162 native bounded complete, 2026-10-18

[Completion receipt](https://github.com/barocss/barocss/issues/2162#issuecomment-6243985248). [Planner P1 scope](https://github.com/barocss/barocss/issues/2162#issuecomment-6243961420). In current complete12/13, **Export PNG → Render preview** displays the actual encoded/decoded accepted-shot PNG before download, with actual dimensions. It uses current output settings/full scene/full rig and downloads nothing. **Export PNG** independently renders current settings and downloads as before. Settings/start/Close/Escape/invalidate/pagehide/projectclear remove/revoke the one Preview URL. CSScheckerboard displays transparent pixels only, never encoded.

Contract46395861 / product `000a22f3cba2009b8ee80b511afb78de14c9d37f` / softwareb44bae00 / consumer07f02b52 / provider `7bd82291afe9fedaedd7b92b940623604209ec70`; predecessor checkpoint6d4c0313. Native/files/checker `63024191279b4e2c2a14293925ee6897f84a8388`; result/F15/RS6 docs `66dda7f62f1e1aa4f66942ca6f83303c371015e4`; seal `0f238872fe08343035af74da307c043da25c3738`,39-entry manifestSHA `c74c45380d912ab1456b80800137922e96d79b348655c4efa8acd321a31e40af`, actual/immutable bytes exact. Strict52076/session46520/native-first/driver67684deb retained. Only output-panel.ts/style.css product changes; whole foreign Viewportf50d8074 unchanged.

332tests/type/build PASS on567committed app files/2897actual pinned provider blobs. First headed Chrome155/Playwright1.62.1 actualmappedtree run3groups PASS:8real decoded Preview BlobURLs fetched unchanged,3independent nativePNG downloads/1publicSolo readback,17PNGs/12decoded1280×800frames/5reviewedworkspaces.11wholeRGBAcomparisons:9exact/2predeclared >=100pixel contrasts. Preview/repeat/retry/fresh fullrig exact999d; localSolo differs335525pixels yet restores exactly. Customgradient#1b2b3d/#e6b879 changes597680pixels; repair/reopen/Export exact. TransparentPreview/Export exact:596600alpha0/426320opaque/1080partial; checkerboard not encoded.

Native keyboardfocus/repeat/settings/rawinvalid/Escape/Close/reopen, actual fulfilled encoderBlobCancel/drain, labeled nullencodererror/realPreviewretry and controlled public invalidation on another heldBlob prevent late image/download. One-running phase gate refuses synthetic competing operations/settings and restores raw. These are labeled defensive tests; first software and first native run passed, no unobserved failure/retry inferred. NativeURL forwarding traces11PNGURLs, peakcombinedlivePNGURL1/context and0remaining; all8PreviewURLs created/revoked once. Three actual complete13Save files before/after/freshOpen stay16876B exactoriginal49dda152; every project/source/image byte/digest/manualcheckpoint retained. CurrentDPR1.25 CSS932×822→1165×1028, fresh3 CSS808×822→2424×2466. Independent stdlib files/imageCRC/frames/alpha/URLtrace/HiDPI/foreignworkfile checker passes, no product/driver imports. No page/console errors; owned Chrome exit0/clean cleanup.

![Actual accepted full-rig PNG Preview with native keyboard focus](images/rendering-studio/2162-scene-preview.png)
![Actual transparent PNG displayed on a display-only checkerboard](images/rendering-studio/2162-transparent-preview.png)
![Actual custom-gradient preview PNG, exact separate Export pixels](images/rendering-studio/2162-gradient-output.png)

**Planner final evidence check — 2026-10-18 KST:** Matched all 39 manifest entries against immutable seal `0f238872fe08343035af74da307c043da25c3738` and current bytes. All three actual complete downloads retain original49dda bytes and source/embedded PNG digests. All three public Wiki PNGs return HTTP200 and match retained bytes. Reviewed scene and transparent Preview dialogs: actual dimensions/result caption and display-only checkerboard are visible. Owner records 332software/type/build, three native groups, eight successful Preview blobs, 11URL lifetimes/zero remaining, 11RGBAcomparisons and current1.25/fresh3 proof. First software/native passed; defensive null-error/stale controls remain labeled. Planner ran no new browser campaign. Bounded native #2162 is complete; subsequent #2163 is now native bounded complete above. Integration/physical-display/release remain separate.

Current12/13 admission has native13 proof; old1–11 Preview hidden/refused and oldexports source-preserved. No wider old-format/native, physical-display, capacity, photometric/photorealism/artistic-final or fullproUI claim. F15/RS6 wider formats/batch/video/pathtracing/HDRI/IBL/GI remain partial. Shared2137–2141/GPU2107/2144 retain owners. Native, Integration and release separate; no productpush/merge/deploy/release, main/Viewport/engine/CAD/provider/schema/codec/dependency changes or second leaf. Fresh next readiness review required.

## Local light Solo — #2161 native bounded complete, 2026-10-18

[Completion receipt](https://github.com/barocss/barocss/issues/2161#issuecomment-6243883262). [Planner P1 scope](https://github.com/barocss/barocss/issues/2161#issuecomment-6243876075). Complete12/13 **Shaded** selected enabled light has **Solo light / Show all lights**. The local viewport filters one exact direct-light ID; ambient/AO/environment remain and accepted enabled flags/history/files stay unchanged. A named canvas note states **PNG uses full rig**. Existing light Preview/Cancel works within Solo; selection/Color/acceptedApply/history/Open clears it. Scene tab retains it. PNG uses the whole accepted rig/saved shot and restores the same local Solo after success/Cancel/error Retry.

Predecessor checkpoint `a39eb089abea4ac302a612f365a3cbcc96ecafe0`; contract2252e2de / product `242a608e3241756635061f4b84d00b8e07729192` / consumerb4ee737b / provider `7bd82291afe9fedaedd7b92b940623604209ec70`. Native/files/checker `df3902aa9a043f7ecb89d7bec7fd939b34b5aaf4`; result/F10/F11/RS4 docs `ee008d08fa9e9973946a5dae81d32dfbaa08a2d6`; seal `65d628abeefad448c8824021bd07355246c7b64e`.46-entry manifestSHA `13cd23f7161aa2dc017e8881c48687228b19ae377b494b4a20cecaf8bf9c2d30` matches actual/immutable blobs; own committed Viewport matches actual served qualification while the foreign two-line workfile diff remains excluded/preserved. Strict52075/session94962/native-first/drivera7bd9707 retained.

332tests/type/build PASS on566committed app files/2897actual pinned provider blobs. First headed Chrome155/Playwright1.62.1 actual mapped-tree flow6groups/14rigs passes: native keyboardtoggle/focus, sun/fill Solo/Scene retention, raw/.35Preview/invalid8.01/last-valid/Cancel, selection/Color exits, oneApply/UndoRedo/finalUndo, guarded phases/staleepoch. Controlled HTMLDialog.showModal and synthetic disabled/publicstale calls are labeled; no native authoring action is inferred from them.19actualPNGs include15decoded1280×800frames (5nativePNG downloads/10public opaque readbacks) and4reviewedworkspaces.15wholeRGBAcomparisons:12exact and3contrasts, sunSolo335525/fillSolo386607/Solo.35Preview386501changedpixels. No masks/tolerance. Fill-only removes the nonselected sun shadow; ambient remains.

Three actual full13Save files before/duringSolo/freshOpen stay original49dda152 byte-exact (16876B), with every project/source/image field and manual checkpoint retained. Actual PNG underSolo remains exact original999d fullrig; actual fulfilled encoderBlob Cancel/drain emits no download/restoresSolo. Labeled null encoding failure restoresSolo; real nativeRetry emits exactfullrig/restoresSolo. FreshOpen starts whole rig/noSolo. CurrentDPR1.25 CSS932×822→1165×1028, fresh3 CSS808×822→2424×2466. Independent stdlib file/source/imageCRC/14literalrig/19PNGhashCRC/15frame/DPR/foreignidentity check passes. No page/console errors; owned Chrome exits0.

![Native keyboard sun Solo with contribution and local-view note](images/rendering-studio/2161-sun-solo.png)
![Fill Solo without the nonselected sun shadow](images/rendering-studio/2161-fill-solo.png)
![Actual PNG during Solo still uses accepted full lighting](images/rendering-studio/2161-full-rig-output.png)

**Planner final evidence check — 2026-10-18 KST:** Matched all 46 manifest entries against immutable seal `65d628abeefad448c8824021bd07355246c7b64e` and current bytes. All three actual complete downloads retain original49dda bytes and original source/embedded PNG digests. All three public Wiki PNGs return HTTP200 and match retained bytes. Reviewed actual sun-Solo and fill-Solo workspaces; the contribution difference, omitted sun shadow and full-rig-PNG guidance are visible. Owner records six native groups/14 rigs, 332software/type/build, 15wholeRGBAcomparisons and current1.25/fresh3 proof. The first TS2315 alias failure and before-native source relocation remain; first native passed. Planner ran no new browser campaign. Bounded native #2161 is complete; #2162 is the sole current task. Integration/physical-display/release remain separate.

First TS2315 alias failure is retained: new cache pointed at root TypeScript5.6.2 instead of existing app5.9.2; only that new alias was corrected, no install/source change. Before-native render-path relocationca7bcee→242a608e and initial332pass remain. First native run passed; no native failure/retry inferred.

Point/spot filtering has pure tests; this native fixture uses two directional lights. Current12/13 admission has native13 proof; old1–11 controls are source preserved. This is not dark-room/photometry, physical-display/capacity/photorealism/artistic acceptance. Wider rigs/lightgizmos/HDRI/IBL/area/IES/shadows/physicalGI and broader F17 remain partial. Shared2137–2141/GPU2107/2144 retain owners/dependencies. Native, Integration and release remain separate; no productpush/merge/deploy/release or second leaf. Subsequent #2162 intended PNG preview is native bounded complete above; #2163 is now native bounded complete above.

## Contextual Inspector — #2160 native bounded complete, 2026-10-18

[Completion receipt](https://github.com/barocss/barocss/issues/2160#issuecomment-6243776578). Selected Light shows its own fields/actions. Complete12/13 no-selection shows **Nothing selected** and one Scene-list instruction. Single-object placement/reset/material/shadow commands, noncontiguous multi-selection Move and Scene controls keep their existing contexts. Pending LightPreview survives a Scene/Light tab roundtrip and nativeCancel restores accepted lighting. Existing material-draft tab guards remain. Older1–11 no-item upgrade affordances are preserved by source review.

Product `d33175d1d4c319c668bb6b4392ace5f826c6acd6`; provider `7bd82291afe9fedaedd7b92b940623604209ec70`. Native/files/independent check `0942e6aa518d301587f2dad1ed08f3a46bda47ed`; result/F17 docs `8676336091419dd12299948547265ae24d855f38`; seal `b46b7485c2ade71fab972059f8e8554152f2bf8a`,31-entry manifest SHA256 `f075605bee32c72505293478696c2298026bbedc1e666321125d7a8e7a1283e1`. Existing329tests/type/build pass on563committed app files/2897actual pinned provider blobs.

First headed Chrome155/Playwright1.62.1 mapped-tree flow passes4groups/13contexts: relevant-only commands, native keyboard tab/input focus, Preview0.35/raw/effective rig→Scene→Light→Cancel, Shift-selected pair, native blank-canvas empty state, exact reselect, material-draft disabled-Scene guard/Cancel. One labeled synthetic click tests only the disabled guard. Three actual complete13 Save files remain original49dda152 byte-exact; every project/source/image field and manual checkpoint retained. Four actual1280×800outputPNGs remain exact intended999d full-RGBA. One public Preview observation changes386524pixels then nativeCancel returns exactly. Eleven actualPNGs include six reviewed workspace screenshots. Current1.25 CSS932×822→1165×1028; fresh3 CSS808×822→2424×2466. Fresh Open selects normal Trunk. Independent artifact recheck passes; no page/console errors; owned Chrome exits0. First native run passed, no retry/failure inferred.

![Selected Light with only light fields and actions](images/rendering-studio/2160-light-inspector.png)
![Clean empty Inspector after native blank-canvas selection clear](images/rendering-studio/2160-empty-inspector.png)
![Noncontiguous pair retains the common Move Inspector](images/rendering-studio/2160-multi-inspector.png)

**Planner final evidence check — 2026-10-18 KST:** Matched all 31 `MANIFEST.json` entries against actual bytes and immutable seal `b46b7485c2ade71fab972059f8e8554152f2bf8a`. All three actual complete downloads retain original `49dda152` bytes and original source/embedded PNG digests. All three public Wiki PNGs return HTTP200 and match retained evidence. Reviewed the selected-Light and empty Inspector screenshots: irrelevant object controls are absent and the empty selection instruction is visible. Owner records four native groups/13 contexts, existing 329 software tests/type/build, exact intended-shot outputs and current1.25/fresh3 HiDPI. First native flow passed. Planner ran no new browser campaign. Bounded native #2160 is complete; broader F17 remains partial. At that review #2161 was the sole current task; its bounded native completion is now recorded above. Retain current shared owners and separate Integration/physical-display/release gates.

F17 remains partial: broader help/shortcuts/recovery/accessibility/professional UI are not closed by this bounded cleanup. Native current13 proof is not a wider older-format/physical-display/capacity/photorealism/artistic-quality claim. Engine/CAD/shared dependencies retain owners. Integration adoption/product publication/release remain separate. Foreign Viewport WIP/old servers/evidence/other authors preserved. No second leaf activated; inspect fresh Issues/roadmap/provider support before the next task.

## Authored-light Preview — #2159 native bounded complete, 2026-10-18

[Completion receipt](https://github.com/barocss/barocss/issues/2159#issuecomment-6243661328). [Planner P1 scope](https://github.com/barocss/barocss/issues/2159#issuecomment-6243622841). Complete12/13 Light Inspector now has explicit **Preview light**. Whole candidate validation precedes temporary public light replacement. Raw edits do not render; repeated Preview evaluates new values. Invalid raw/error keeps the last valid preview. **Cancel edits** restores accepted lights; **Apply light** keeps one history command; no-op Apply retains redo. Color view disables Preview with Shaded guidance. Stable rig IDs/order/kinds/enabled meaning and accepted directional-shadow identity stay fixed. No source, image, mesh, material, placement, visibility, camera, history, file or checkpoint changes during Preview/Cancel.

Product `19318cd48eb19c954dc241de094d890c0302a19b`; native/file/independent `a99b9e5a20aab186a515e8d109b909c4d1470deb`; finaldocs `238fe01c08d71ce0c05adbd84318a2dff15cc30c`; finalseal `a1dc57c9efcbf07e215a160293e80aacfaa6ad95`. Manifest58 SHA `f110d87558917d8a2ddff1d4c52f278890b527d7453c9c4afd0724309f65e4c7` matches actual files and immutable blobs. Provider remains `7bd82291afe9fedaedd7b92b940623604209ec70`. Before-code7e02137e/consumer1f1550b1/drivercbfa1cb9/strict52073/session42566 are retained. Foreign Viewport two-line WIP and earlier evidence/hosts remain. No engine/CAD/shared/schema/dependency change or product push/merge/deploy/release.

329software/typecheck/build PASS on562exact committed non-evidence app files, with2897provider files checked. Seven actual native groups pass: sun/fill repeated Preview and invalid-last-valid/Cancel; Color/modal/stale guards; point Add/PreviewCancel/UndoAdd; spot equivalent; real fulfilled File/output timing refusals; Apply/Undo/no-opRedo/Redo/Save; freshOpen/re-edit/Cancel/PNG. HeadedChrome155/nonfallback/exit0/no page/console/cleanup errors. The **first native flow passed**; no retry/failure exists. This is separate from shared GPU construction/lifecycle acceptance.

Real mapped spruce Preview changes whole-frame pixels: sun0.35→386524; repeat0.6→385760; fill1.4/#88bfff→335525; point0.4→355278; spot0.6→129724; fresh0.6→385760. All exceed the source-frozen100-pixel minimum.25fullRGBAcomparisons include19exact restores/accepted matches and6meaningful changes.34actualPNGs retain29frames and5UIcaptures. Root reviewed readable Preview/error/fresh controls and actual accepted output. No masks, tolerance or processed successful image.

Three actual full13downloads: original16876B equals49dda152...; applied/fresh16877B are exact pair **176595808c768987167bc781518b93aa1923039feead71b56fa6debd3df4d1c3** and differ from original only by sunintensity0.35. SourceCADf91fb470.../embeddedPNG40e061d2.../complete otherJSON/checkpoint stay exact. Accepted nativePNG equals temporary Preview and freshOpen output. Independent stdlib checker verifies17rigs from fixed original/contract values, fullfiles/source/image/PNGCRC+inflate,34imagehashes/29RGBAhashes/25wholeframecomparisons, DPR/driver/exit/errors/foreignpatch without product helpers or driver expected arrays. CurrentDPR1.25 CSS932×822→1165×1028; fresh3 CSS808×822→2424×2466; output1280×800. Public raw observations restore actual camera/selection/anchor/currentDPR.

![Temporary cool fill Preview on the real mapped tree](images/rendering-studio/2159-fill-preview.png)
![Actual accepted output with sun intensity0.35](images/rendering-studio/2159-accepted-sun035.png)
![Fresh DPR3 Open and a temporary light re-edit](images/rendering-studio/2159-fresh-preview.png)

**Planner final evidence check — 2026-10-18 KST:** Matched all 58 manifest entries against actual bytes and immutable final seal `a1dc57c9efcbf07e215a160293e80aacfaa6ad95`. Checked all three actual complete downloads: original file is exact `49dda152`; applied/fresh files are exact `17659580` and every JSON field matches the original except `tree-sun.intensity = 0.35`. Source and embedded PNG digests remain exact. All three public Wiki PNGs return HTTP200 and match retained bytes. Reviewed actual fill-preview workspace and accepted sun0.35 output. Owner records seven native groups, 329 software tests/type/build, 25 image comparisons and current1.25/fresh3 HiDPI. First native flow passed; no failure or retry is inferred. Planner ran no new browser campaign. Bounded native #2159 is complete; the owner is auditing one next functional task. Shared owners, Integration, physical-display and release gates remain unchanged.

The darker0.35shot is functional contrast, not an artistic final or photometric/photorealistic/physical-display certification. Preview admission is12/13; this native fixture uses13. Older codecs unchanged; older lighting entries keep Apply/Cancel with Preview hidden. Lightgizmos/HDRI/IBL/area/IES/wider rigs/shadows/physicalGI and broader F17/RS4/product remain partial. #2137–2141 shared contracts and GPU2107/2144 retain owners/dependencies. Native completion, Integration adoption and release remain separate. No second leaf activated; next work needs fresh roadmap/Issue/provider review.

## Scene-list object name search — #2158 native bounded complete, 2026-10-18

[Completion receipt](https://github.com/barocss/barocss/issues/2158#issuecomment-6243453118). Native **Search objects** and **Clear** filter placed labels literally by trimmed case-insensitive substring, with120UTF-16 committed-input bound. Source group/order/exact object IDs and light rows remain. Count/no-match/selected-outside guidance makes the list-only effect clear. Typing/clear preserve selected IDs/anchor, Inspector, Canvas visibility, isolation, history/dirty/checkpoint and full files. Native Shift toggles fixed noncontiguous IDs; Rename/Undo recompute matches. Accepted same-IDOpen/New clear query; actual waiting-file/candidate Cancel retains it. Existing raw/modal/pointer/read/candidate/output phases disable/refuse edits and restore refused synthetic input. Persistent input/caret and transient composition are preserved; composition-event simulation is explicitly separate from unverified physical IME.

Product `0d6b9cfce4d99d6f048b5da809a417bed54c331e`; native/file/independent `b0ca31cc22be93199c45fa3587ae6a87af926706`; finaldocs `87a973c0469ec9690b0c14a569dbed374abc8b32`; finalseal `d5cec257887fff04a9d52d7f67466fcb0010fbd9`. Provider remains `7bd82291afe9fedaedd7b92b940623604209ec70`. Manifest36 SHA `2e4443ba01aeeb2d11802404b3010d7482d80ef0f41ed1d1fb3968b12b5a1f92` matches actual files and immutable blobs. Only owned app files changed; foreign Viewport WIP, prior43sealedartifacts and existing hosts remain.

324software tests/exact typecheck/build PASS on559exact committed non-evidence app files with2897provider files verified. Storage~438MiB at entry led to app-only qualification and existing pinned dependency/provider symlinks.6finite native groups (5core+1visible supplement),46query observations/6unsafe-phase refusals pass. Actual7object/1source/2light spruce:3full13 downloads each16876bytes equal original49dda152..., preserving sourceCADf91fb470.../embeddedPNG40e061d2.... Three actual1280×800 PNG outputs are full-RGBA exact to old999d intended shot,0changedpixels (RGBAb21bb37a...). Manual checkpoint exact. Root independent stdlib checker recomputes all46rows from fixed labels/source-fixed Rename phase, whole files/source/imageSHA/PNGCRC+inflate/fullRGBA/driverSHA/DPR/error/foreignWIP checks PASS.

CurrentDPR1.25 CSS932×822→1165×1028; fresh3 CSS808×822→2424×2466, native freshOpen/Save/same-IDOpen/New pass. Root reviewed actual filtered/selected-outside/no-match/focusedClear/freshUI and exported-tree images. Core firstflow passed; supplement adds missing screenshots without product/oracle changes. Coredriverc5e40792/current0848c675; strict52072/session8966 remains. HeadedChrome155/nonfallback/bothownedexits0/no page or console errors. One mistyped software cwd was rejected before execution and is retained in software.json; no failed native result was hidden.

![Search keeps the filtered-out lower bough selected in the Canvas and Inspector](images/rendering-studio/2158-selected-outside.png)
![No matches keeps the scene and selected object while lights remain available](images/rendering-studio/2158-no-matches.png)
![Fresh DPR3 Open restores the complete unfiltered scene list](images/rendering-studio/2158-fresh-unfiltered.png)

**Planner final evidence check — 2026-10-18 KST:** Matched all 36 manifest entries against actual bytes and immutable final seal `d5cec257887fff04a9d52d7f67466fcb0010fbd9`. All three actual complete downloads retain original `49dda152` bytes, source digests and embedded PNG digests. All three public Wiki PNGs return HTTP200 and match retained bytes. Reviewed selected-outside and no-match workspaces: the selected object/Inspector remain, lights remain available, and list-only guidance is visible. Owner records 324 software tests/type/build, six native groups and 46 query observations. The first rejected software working-directory command and separate visual supplement remain recorded. Planner ran no new browser campaign. Bounded native #2158 is complete. The subsequent light-preview contract is now frozen in #2159; it is the sole current task above, with native proof pending. Integration, physical IME/display and release remain separate.

F03 label search is bounded complete; groups/last-source removal and wider organization remain. F17 broader help/RS2/product remain partial. One-source finite proof is not multi-source/capacity/performance/physicalIME/display/photorealism certification. #2137–2141 shared modeling and GPU2107/2144 retain named owners/dependencies. Integration/adoption/merge/deploy/release are separate. No second leaf was activated; the next task requires fresh roadmap/Issue/provider readiness review.

## Relative Move/Rotate snapping — #2157 native bounded complete, 2026-10-18

[Completion receipt](https://github.com/barocss/barocss/issues/2157#issuecomment-6243257063). Current complete12/13 **Snap 1 cm /15°** applies relative world-Move/local-Euler-Rotate steps from the captured drag start. Off-grid originals retain their offset. Center/source-origin, common multi-Move, literal zero/no-op redo and one-command history remain coherent. Native Space, frozen active preference, guarded/synthetic refusal and actual Open/New reset pass. Scale and Snap-off stay continuous. No setting enters files/history/checkpoints. [P1 scope](https://github.com/barocss/barocss/issues/2157#issuecomment-6243075567).

Product `65d337b2dcc5961c97f3af113c89ec81541fd2d5`; native19b7c084; resultdocs7fc05601/currentroadmap72a2e7f3/finalbf2131f8. Provider stays `7bd82291afe9fedaedd7b92b940623604209ec70`.319software tests and exact type/build PASS;6543 committed app blobs exclude foreign ViewportWIP. Eight new pure groups cover both projections/signed decimal-half band/adjacent steps/off-grid/no accumulation/center/q/origin/range/recovery/Scale/off/multi. No main/Viewport/CSS/codec/provider/CAD/shared/dependency change.

Four finite native groups pass:16pointer transactions,196matrix observations,two actual CPU/GPU source witnesses,8PNGs/four comparisons. Six signed XYZMove/Rotate change72843actual pixels. Undo/zero/Redo and freshOpen/re-editUndo give three full-RGBA exact comparisons. Actual raw/modal/waiting-file/candidateCancel and pending/draining fulfilled encoder Cancel refuse checkbox changes and preserve preference, scene and checkpoint. Native fractionalDPR1.25 CSS932×822→1165×1028 and fresh3 CSS808×822→2424×2466 pass; PNG1280×800. Browser155/nonfallback/exit0/noerrors. Root reviewed actual modified mapped bough, Move/Snap UI and fresh workspace.

Two actual16974-byte complete13 files are exact pair SHA152164f3bb1f069ca4e268b4ce834d4faa68519a4b1223d70ea05f93c87366d4. Root independent scalar Python recomputes all16 delivered-pointer camera/ray/plane/ring/step/center cases and reachable prior poses without product/helper expected fields; full unchanged JSON/source/image/factor/flag data and PNG SHA/CRC/inflate pass. Actual freshOpen starts Snap off, native re-editUndo/Save/PNG, same-ID Open and New resets pass.

First native66d88ee1 FAIL remains: source-origin max-separation ring point hit actual #fit. Retryba905a36 only chooses an exposed intended-SVG midpoint from the same64 source candidates, keeping >7CSSpx ring separation; rejected/chosen hit targets and pointerdown are recorded. Same product/inputs/oracles/thresholds; no force/hide/reframe/product fix. Final driver1faa0bdb, strict52071/session30195/fresh native-retry-actionable-ring. First independent checker variable shadowing also remains with original code/empty stdout/stderr; variable rename only, identical16traces/files then PASS. Manifest43 SHA232b8622c634ef0154e26c6fab6ac5cd16dd8b174c6e70f0def3aa403bb914eb matches immutable blobs.243 prior artifacts/foreignWIP/hosts remain.

This completes fixed relative Move/Rotate steps only. Grid/surface/vertex/custom/Scale snapping, groups/arbitrarypivot/multiScale and wider F05/RS2/render quality remain partial. This geometric bough-rotation exercise is functional proof, not an artistic/photorealistic result or physical-display certification. #2137–2141 and GPU2107/2144 retain owners/dependencies. Integration/adoption/merge/deploy/release remain separate. The subsequent #2158 Scene-list object search is native bounded complete above.

![Native Move with relative step control and modified mapped bough](images/rendering-studio/2157-snap-workspace.png)
![Actual saved-shot result after pointer edits](images/rendering-studio/2157-snapped-tree-result.png)
![Fresh DPR3 Open and snapping re-edit](images/rendering-studio/2157-fresh-snap.png)

**Planner final evidence check — 2026-10-18 KST:** Matched all 43 manifest entries against actual bytes and immutable final seal `bf2131f817852663bdcd030b9e8b6d1a5f48febb`. Both actual complete downloads have the same `152164f3` full-file digest; their original source and embedded PNG digests match. All three published Wiki PNGs return HTTP200 and match retained bytes. Reviewed actual Move/Snap workspace and edited-tree PNG. Owner receipts record four native groups, 16 pointer transactions, 319 software tests and exact type/build. The first covered-ring target failure and checker-variable error remain. Planner ran no new browser campaign. Bounded native #2157 is complete; At that review, #2158 was supplied as the next task; its native completion is now recorded above. Integration and release remain separate.

## Selected-object local isolation — #2156 native bounded complete, 2026-10-18

[Completion receipt](https://github.com/barocss/barocss/issues/2156#issuecomment-6243032686). One authored-visible complete12/13 object can use **Isolate selected**, then **Show all objects**. The named local-view note and Outliner distinguish this from authored visibility. Ground and lights remain. Other-object/Shift selection or accepted edit/history ends isolation; blank/same selection, no-op Apply and material Preview/Cancel retain it. Hidden texture bases stay hidden. The [P1 scope](https://github.com/barocss/barocss/issues/2156#issuecomment-6242952904) remains bounded to this F06 increment.

Product `ecdaea02d6984d68e6c5cc4b687aebf95c158662`; native `9e6ddb9c3a794b5db0664332023071b6051d17a1`; docs2ec80a62/final evidencefd697f31. Provider stays `7bd82291afe9fedaedd7b92b940623604209ec70`.311existing software tests/exact type/build pass;6486 committed app blobs exclude both foreign Viewport working lines. No engine/CAD/shared/codec or dependency change.

Six finite native groups pass:18PNGs,12 image comparisons (11full-RGBA exact),91133 local changed pixels and0 changes among484590 independently source-projected background pixels. Four actual CPU/GPU source-witness pairs prove selected geometry and excluded-object absence. Native Fit/Color/material Cancel/no-op/selection/hidden/draft/modal/read refusals and Apply/Undo pass. All five full-scene output/retry/fresh PNGs equal original999d9048 bytes exactly, including isolated Color/Fit inspection. Actual fulfilled native encoder Cancel/drain publishes nothing; labeled null encoder failure and native Retry restore exact isolated Color. Same live epoch restores isolation before selection.

Three actual16876-byte complete13 downloads before/while/fresh isolation equal original49dda152 bytes. Root independent checker verifies every JSON field, source SHA and embedded PNG SHA/CRC/inflate. Actual freshDPR3 Open starts Show all; native re-isolate/re-edit/Undo/Save/PNG pass. CurrentDPR1.25 CSS932×822→1165×1028 and fresh3 CSS808×822→2424×2466; PNG1280×800. Browser155/nonfallback/exit0/noerrors. Root viewed actual isolated/fresh workspaces and full-scene output.

First62401891 FAIL remains: the intended blank CSS point was under the existing Scale toolbar. Native actionability correctly timed out. Retry06d8c71c changed only that blank coordinate and fresh output; same product/fixtures/IDs/state/pick/image oracles and thresholds. Final driver0646415a, strict52070/session93330, fresh native-retry-blank-coordinate. Manifest52 SHA322ef8a6 verifies immutable blobs.191 prior artifacts and inherited WIP/servers remain.

This closes single-object local isolation only. Broader F06/RS5, groups/clipping/isolated PNG, material/render quality and shared mesh/sculpt remain partial; #2137–2141 and GPU#2144 keep their owners/dependencies. Native Chrome DPR emulation is not physical-display proof. Geometric spruce results do not qualify photorealism. Integration/adoption/merge/deployment/release are separate. The subsequent #2157 snapping task is native bounded complete above; #2158 is now native bounded complete above.

![Actual isolated mapped tree and local-view guidance](images/rendering-studio/2156-isolated-tree.png)
![Full accepted scene PNG exported while isolated](images/rendering-studio/2156-full-scene-output.png)
![Fresh DPR3 Open and native re-isolation](images/rendering-studio/2156-fresh-isolation.png)

**Planner final evidence check — 2026-10-18 KST:** Matched all 52 manifest entries against actual bytes and immutable final seal `fd697f314ff948650d39b3faa039dc1d406735aa`. The three complete downloads retain the original full-file hash, source digests and three embedded PNG digests. All three published Wiki PNGs return HTTP200 and match retained bytes. Reviewed the actual isolated-tree workspace and full-scene PNG. Owner evidence records six native groups and 311 software tests/type/build; the first blank-coordinate failure remains. This confirms bounded native #2156 completion. No new browser run, Integration adoption, physical-display or release acceptance is claimed. #2157 above is the sole next task.

## Local XYZ canvas Scale — #2155 native bounded complete, 2026-10-18

[Completion receipt](https://github.com/barocss/barocss/issues/2155#issuecomment-6242840482). Current complete12/13single-objectScale offers localXYZsquares plus uniformS. FullRzRyRx axes, signed captured CSS gain, shared numeric center compensation, candidate factors and placement+factor Cancel/no-op/onecommandhistory keep the gizmo coherent. CurrentS uses a clear deterministic diagonal; olderuniform-onlygeometry/filemeaning remain. [Planner P1 scope](https://github.com/barocss/barocss/issues/2155#issuecomment-6242666908), c32fde68 and the read-guard amendment are the contracts.

Finalproduct `314876c283290ab50fedacfb720323078b7552f2`; featureec47b571; native `11ff16d2`; final `af84760a`; consumerfreeze585cff19/driver49297338, strict52069/freshnative-retry-read-guard. Provider7bd82291 unchanged.311software checks/exacttype/build and6458appblobs pass excludingbothforeignViewportworkinglines. No newcodec/engine/CAD/shared/provider or GPUcampaign.

Four actual finite groups pass: sixsignedXYZcenterdrags; real waiting-file input refusal; originq-only/no-opredo/Cancel/Escape/invalidpivotcrossing/uniformS/fullSave; freshDPR3Open/re-editUndo/source/map/image/pick/intendedPNG.13pointertransactions/11PNGs show9575actualchangedtreepixels and fourexactrestoration/freshcomparisons. Independentmatrix/bounds/projection and threeactualCPU/GPU source-landmarkpicks pass. Two complete13files are17000bytes/SHA cdb5c02eb60e2b68ebb7cff4f52de0342778bb06640cac43412bc38eccd40883, byteexact afterfreshOpen. Root independentPythonrecomputes pointermath/reachableposes/fullJSON/sourceimageSHA/PNGCRCinflate without product/browser expectedfields. CurrentHiDPI1.25/fresh3 verified; browserexit0/noerrors. Root reviewed actualXYZ/S, scaledmappedtree andfreshworkspace.

Firstnative1eb9af9bFAILdisabledDOMtiming and4f4c0945FAILlateselection remain immutable. The latter is a real appdefect: an underlyingcanvaspick could startattheremovedhandle whilefilebyteswaited. Mainnow synchronouslysyncs controls, refuseswaitingselection andcapture-blocksonlycanvas/gizmo/toolsinput beforepickstarts. Actualreadbytes/candidateCancel/delayedselection/fullstate assertions stay unchanged and nowpass. No forcedselection/privategeneration/provider/threshold change.

Manifest55SHA `fa5b22b78eeefa33c11de0a8115a73b88ef70345b2a085a85c3afce35a3c72f7`, immutableGitblobsverified;136priorclosedartifacts/exactownedoldfilediff/foreignViewportbytes preserved. F05/RS2currentrows below now record completion. Snapping/arbitrarypivot/groups/multiScale andsharedmodeling/sculpting remain later. Next: refresh existingrequirements/enginecapabilities andselectone readyfunctional leaf, withno duplicateIssue or GPUstatuscampaign. Integration/productpush/merge/deploy/release remain separate.

![Actual local XYZ and uniform S handles](images/rendering-studio/2155-local-xyz-handles.png)
![Actual accepted resized tree output](images/rendering-studio/2155-scaled-tree.png)
![Actual fresh DPR3 handle workspace](images/rendering-studio/2155-fresh-handles.png)

**Planner final evidence check — 2026-10-18 KST:** Matched all55 manifest entries against actual bytes and immutable final seal `af84760a2582807d79bc057456e9f3ff1435d784`, all2 complete downloads and2 embedded PNG digest records. All3 published Wiki PNGs return HTTP200 and match retained bytes. Reviewed actual localXYZ/S handle workspace and accepted resized-tree output. Four native groups and311software/type/build pass after the file-wait canvas-selection repair; both original native failures remain. No forced selection/private generation/provider or threshold change is inferred. Bounded native completion is separate from Integration, physical display and release; #2156 above is the sole next leaf.

## Gradient PNG backdrop — #2153 native bounded complete, 2026-10-18

[Completion receipt](https://github.com/barocss/barocss/issues/2153#issuecomment-6242539634). **Custom gradient** in Export PNG has independent Top/Bottom corrective colors, a copied/frozen pending pair and conditional native fields. The image backdrop changes; scene lighting, project files and history stay unchanged. Product `3f4ce90e922efb379e137ce20225c56c349d10db`; native `7cf15b17`; final `0edaed74`; combined public gate `a7e8fc4c`. Provider `7bd82291afe9fedaedd7b92b940623604209ec70` unchanged.302software checks/exact-source type/build pass;6361appblobs exclude both foreignViewport working lines.

Successful consumer on52067/freshnative-retry-sample-admission records20PNGs/13exact full-RGBA comparisons and four byte-exact complete13Save/freshOpen files. Actual opaque/all.55 neutral/warm, originalFine neutral and freshDPR3 outputs match independent public references. Raw correction, keyboard Top-to-Bottom, conditional controls, pending nestedpair/synthetic sync, real fulfilled capture Cancel/drain/Retry, labeled nullencoder failure/nativeRetry, visibleColor/inspection restoration, manualcheckpoint and actualNew/native sample admission/default reset pass. Initialfilepairs49dd/43ef remain byteexact; root independent fullJSON/source+imageSHA/PNGCRCinflate checks pass. CurrentHiDPI1.25/fresh3 verified; browserexit0/noerrors. Root reviewed actual dialog, tree outputs and freshworkspace.

Manifest101files SHA `89e6afd54659d29a951f4ab7ad5766b0411b06a55a9ce8cdbcdf8ed0a5e1d142`; immutable Git blobs verified. First consumer `f31f24f4` remains FAIL because its driver omitted sample candidate approval. Minimal admission repair5b63b67f passes without product/reference/oracle/threshold changes. Both prior public aggregate FAILs and first source-preparation failure remain. Originalopaque/Fine references are reused only after #2154 neutraldefault actualPNG equality. See local GRADIENT-OUTPUT.md and evidence/gradient-output/RESULT.md.

F15/RS6 current rows below now include transparent/catcher, Fine and gradient options; HDRI, additional formats, batch/video and path tracing remain separate. Next: refresh existing Issues/Wiki and actual engine capabilities, then select one ready functional leaf. No duplicate gradient Issue or parallel implementation. Native completion does not imply Integration, productpush,merge,deployment or release.

![Native gradient controls](images/rendering-studio/2153-gradient-dialog.png)
![Actual opaque tree neutral gradient](images/rendering-studio/2153-tree-neutral.png)
![Actual translucent tree warm gradient](images/rendering-studio/2153-tree-translucent-warm.png)

**Planner final evidence check — 2026-10-18 KST:** Matched all101 manifest entries against actual bytes and immutable final seal `0edaed747a88293093fe06b4ace6c5a9414812ed`, all4 complete downloads and4 embedded PNG digest records. All3 published Wiki PNGs return HTTP200 and match retained bytes. Reviewed the actual opaque neutral and translucent warm tree PNGs.302software/type/build and finite native output/control/Cancel-error-Retry/file/HiDPI evidence pass; first preparation, public aggregate and consumer-admission failures remain. This closes bounded native gradient output, with Integration/physical display/release separate. Existing #2155 is the sole next interaction leaf above; no duplicate gradient work.

## Current opacity and emission repair — #2154 native bounded complete, 2026-10-18

[Completion receipt](https://github.com/barocss/barocss/issues/2154#issuecomment-6242365337). Product `e6883b05550a3c4d991afed0fdd545e4d0f4f312`; native09d3b4d4; final89769b28; manifest35files SHA `f6febbcf2a7f985ed0fd2bc4ea940f2b16e3dd69e0519f5ce583c610a4b56cf9`. The single existing material-effects version predicate now includes13. No engine/schema/file changes.297software checks and exact-source type/build pass. First actual browser passes fivegroups/19PNGs/13comparisons(10exact)/fourfull13files with independent source+imageSHA/embeddedPNGCRCinflate/fullJSON/literalbytes checks.

Authored.55 now reaches all7visiblepublicmaterials and11864partial-alpha source interiors;484590backgroundwitnesses havealpha0. Native emission.8 andopacity.35 edit onlytargetpixels insidefrozenbounds; Preview/Cancel/Apply/UndoRedo,map/base transitions,Color inspection/normalShadedPNG and freshSave/Open/re-edit pass. Initialpair43efca77; editedpaird3487f63. NeutraldefaultPNG remains byteexact999d9048. CurrentHiDPI1.25andfresh3verified; browserexit0/noerrors.6305baselinepaths and bothforeignViewportWIP preserved exceptscopedpredicate/testregistration beforedocs. Root reviewedactualimages. One independent checker initially expectedcompactJSON instead of indentedactualfiles; correctedliteralexpectedbytes passes. Native first run itself passed.

The two failed gradient gates were caused by the omitted current13effects version, not an accepted renderer or fixture change. Earlier coverage hypothesis is superseded; older receipts stay immutable. Integration/productpush/merge/deploy/release remain separate.

![Actual transparent tree](images/rendering-studio/2154-tree-transparent.png)
![Actual emission output](images/rendering-studio/2154-tree-emission.png)
![Fresh DPR3 received material effects](images/rendering-studio/2154-fresh-effects.png)

**Planner final repair check — 2026-10-18 KST:** Matched all35 manifest entries against actual bytes and immutable corrected-docs commit `89769b28c7831c99c28bf8b1202fe62af3ad8df1`, all4 complete downloads and4 embedded PNG digest records. All3 published Wiki PNGs return HTTP200 and match retained bytes. Reviewed actual emission/translucent tree output. Five native groups and297software/type/build pass; the checker-format correction is retained. Bounded native repair is complete, with Integration/physical display/release separate. #2153’s prerequisite is resolved; its combined public entry PASS above does not close the gradient product feature.

## Current-project four directions — #2152 native bounded complete, 2026-10-18

[#2152](https://github.com/barocss/barocss/issues/2152) restores existing **Front+Z / Back-Z / Left-X / Right+X** inspection buttons in complete12/13. The handler already supported these versions; only the parent row's hidden predicate still stopped at11. One main.ts predicate is repaired. Camera math, four actions, files/guards/renderers remain unchanged. [Planner P1 scope](https://github.com/barocss/barocss/issues/2152#issuecomment-6241934472) and original#2130/RS5/F06 remain the requirements. No Top/Bottom/new camera profile or rendering technique.

[Completion receipt](https://github.com/barocss/barocss/issues/2152#issuecomment-6241968235). Product `68b6ca0c69ff19bc5e34fe1574f21b09136f8b2c`; final evidence `23b7164b409348ba6305ad2330612b87585b07c1`; native `6762a76edd3bba94c3180915cd56bb80d4c3726d`; provider `7bd82291afe9fedaedd7b92b940623604209ec70`.293software/type/build and6233exactcommittedappblobs pass, excluding both foreign Viewport working lines. Old helper and five pure math tests stay exact. Strict native52065, driver123fd361 frozen60cb8586, Node22.22.0/existingPW1.62.1/Chrome155.0.8059.80.

Old-source reproduction on immutable609c/52064 has four enabled children inside a hidden parent row, recorded atadbf4151 with originalb648driver/contract snapshots. It is a reproduced defect, not passing feature acceptance. The one-line repair/qualification ran in parallel with source preparation before oldnative; oldsource/server stayed immutable. New-source consumer passed first time, without a post-native product fix.

Finite current12/current13/legacy6-and-New cases pass:14passing records including11independent native camera orientations and identical repeats. Native clicks/Enter/Space match independent target±same-distance sceneX/Z positions within1e-12, with exact projection/fov/Y-up. Only inspection camera changes; authored bytes/history/file/dirty/source/image/selection/mesh/map/base/floor/flags/mode stay.13Color remainsColor,12Shaded staysShaded. Representative materialrawdraft and actualmodal disable/refuse synthetic commands; Cancel preserves inspection. Legacy6 remainsvisible and sourcefreeNew remainshidden.

Eight actual PNG artifacts include two intended-shot downloads, each0changedRGBApixels against prior qualified saved-shot references. PNG restores inspected camera/mode/DPR. Four actual complete downloads (current/fresh12,current/fresh13) equal original complete bytes. Independent duplicate-key JSON/full-file/source/imageSHA/embedded PNG CRC+inflate/filter checks pass.12SHA `f30f601ea99b33c5c7b81a1d7ff5e82a0743dc2305647328a98e251a782cc964`;13SHA `49dda152fb12b09d3767f89799fa96dd2ce680ddd29ee76273b3e5510847c560`. Fresh native Open startsShaded and allfourbuttons work. HiDPI1.25 CSS932×822/backing1165×1028 and both fresh3 CSS808×822/backing2424×2466 pass. No page/console/cleanup errors, browserexit0. Root reviewed actual13ColorRight/fresh3ShadedFront workspaces, with readable row below framing controls. Chrome emulation is not physical-monitor/other-hardware proof.

![Original complete13 hid the ready direction buttons](images/rendering-studio/2152-original-hidden-directions.png)

![Current complete13 Color view exposes the four existing directions](images/rendering-studio/2152-current-directions.png)

![Fresh DPR3 Open exposes Front Back Left Right](images/rendering-studio/2152-fresh-directions.png)

Manifest36artifacts SHA `f00ea093b339ca953e51d1dce227998b752f35983663d55ceb211f64ff049158` matches immutable/actual bytes.6231baseline files retain6228exact/3declared changes (main/README/inventory); both foreign Viewport changes/oldhelpers/oldcodecs/public/provider/CAD/shared/otherStudios/evidence/hosts remain. Native bounded completion, Integration and release remain separate. No GPUcampaign/productpush/merge/deploy/release. Current saved-camera contract requires Y-up and rejects vertical rays; Top/Bottom need an explicit future app contract. Next leaf needs fresh Issue/Wiki/provider/duplicate review. No second leaf active.

**Planner final evidence check — 2026-10-18 KST:** Independently matched all36 manifest entries against actual and immutable evidence `23b7164b409348ba6305ad2330612b87585b07c1`, all4 complete downloads and4 embedded PNG digest records. All3 published Wiki images return HTTP200 and match retained bytes. Reviewed the actual current13Color workspace with the visible four-direction row. Native orientation/repeat/guard/output/file/HiDPI evidence and293software/type/build are recorded; old-source defect reproduction remains separate. This closes the bounded native repair, not Integration, physical display or release.

## Shaded / Color viewport inspection — #2151 native bounded complete, 2026-10-18

[#2151](https://github.com/barocss/barocss/issues/2151) now adds a transient **View → Shaded / Color** selector at the viewport's upper right. Color displays existing material/image colors without surface lighting or AO; exposure/tone mapping remain. The note explicitly says **PNG uses Shaded**. Same-project material/map/source editing and Undo/Redo retain Color; actual Open (even same ID), New and manual Restore reset Shaded. No new project/schema/file/history/dirty/checkpoint field.

[Native completion receipt](https://github.com/barocss/barocss/issues/2151#issuecomment-6241869731). Product `609cfe7bd25b5112d45f588f2ab115d95cc77979`; final evidence `d6f07d9db3d8aace303456e691b1a5745bbb0eb9`; native `c794f5d8`; provider `7bd82291afe9fedaedd7b92b940623604209ec70`. [Planner P1 scope](https://github.com/barocss/barocss/issues/2151#issuecomment-6241827610), contractf26b4917 and narrow upper-right layout amendment remain. Public pre-code gate3d0d209e:14images, AOoff/on Color each changes427400pixels/all21514model interiors, background484590/outsideROI0; repeats/Shaded restore/cross-case Color exact. Already captured Shaded AO variants differ100010pixels; no extra GPU run.

293software tests and exact-source type/build pass;6182committed app blobs qualified, excluding both foreign Viewport working lines. Ten actual consumer groups pass,34PNGs/30comparisons (27zero-pixel exact; UV11297/map removal40340/native replacement40241 meaningful changed pixels). Native keyboard/multi-selection/inspection/strict and stale mode refusal, draft/modal/pending-read/output locks, material Preview/Cancel/Apply/Undo, mapped/base reuse/replacement/removal, floor recreation and actual CAD refresh pass. Normal Standard/Fine/transparent/AO PNGs match independent Shaded references while declared Color and its effective state restore after success, actual fulfilled encoder Cancel/drain and labeled null-encoder failure/real Retry. One isolated public dispose during held actual encoding proves stale finally leaves immediate post-dispose public state unchanged; it is not cleanup/device-loss qualification.

Two actual16876Bcomplete13downloads, Color Save and fresh Open/Save, both equal retained input SHA `49dda152fb12b09d3767f89799fa96dd2ce680ddd29ee76273b3e5510847c560`. Independent duplicate-key JSON/full-file/source/image SHA/PNG CRC+decode passes. Original CAD, image, ordered flags, local axes and all authored appearance remain. Actual manual checkpoint remains exact outside explicit initial Keep. Native currentDPR1.25 CSS932×822/backing1165×1028; fresh3 CSS808×822/backing2424×2466. This is installed Chrome emulation, not physical monitor/other-hardware proof. Node22.22.0/PW1.62.1/Chrome155.0.8059.80, no page/console/cleanup errors, browser exit0. Root reviewed actual Color workspace/fresh3/Shaded tree.

![Actual native Color inspection with two selected tree parts](images/rendering-studio/2151-color-inspection.png)

![Fresh DPR3 saved project in Color with PNG guidance](images/rendering-studio/2151-fresh-color-workspace.png)

![Actual Shaded PNG exported while the viewport choice was Color](images/rendering-studio/2151-accepted-shaded-output.png)

First native failure remains under native-first, product0272eaa2/drivera8c763de: public mode stayed Color but the disabled select's synthetic DOM value was Shaded. Existing document capture guards stopped the target listener's display restoration during multi-select modal isolation. Product609cfe7b syncs the disabled control before refusing captured changes. The four original images/receipt/driver/diagnosis remain. Retryf081d05d changes only product pin/URL/fresh output; all assertions/references/scene/camera/thresholds remain. Manifest96artifacts SHA `7306fea3eeceec5b92046ffa8b4d844a619735b27ec4769671f8a9d53b688311` matches actual/committed bytes.6140baseline files retain6132exact/8declared changes; old1–13codecs/project-codec/public entries/providers/CAD/shared/other Studios, both inherited Viewport WIP lines and prior evidence/hosts/tabs remain.

Native bounded completion is separate from Integration adoption/release. This is color inspection, not raw-image RGB, a physical lighting feature or photorealistic-model acceptance. Wider rendering work remains incomplete. No second leaf is active; audit current Issues/Wiki/exact public support before selecting the next app-owned outcome. No product push/merge/deploy/release.

**Planner final evidence check — 2026-10-18 KST:** Matched all96 manifest entries against immutable evidence `d6f07d9db3d8aace303456e691b1a5745bbb0eb9`. The retained evidence files match current bytes; current main.ts contains the declared subsequent #2152 predicate repair and current viewport.ts contains the preserved foreign WIP, so current working source is not substituted for the qualified #2151 source. Both complete downloads/2 embedded PNG digest records match the retained input. All3 published Wiki images return HTTP200 and match retained PNG bytes. Reviewed actual Color multi-selection and accepted Shaded output. Ten native groups and293software/type/build pass after the disabled-select display repair; the first failed consumer remains. Native completion is separate from Integration, physical display and release.

## Per-object directional shadow controls — #2150 native bounded complete, 2026-10-18

[#2150](https://github.com/barocss/barocss/issues/2150) adds **Object → Object shadows → Cast shadow / Receive shadow**. Preview is temporary; Cancel/Escape restores accepted flags and focus. Apply adds one whole-project history command. The common **File → Create editing copy…** now admits complete6–12 directly to strict13, with one final UUID and neutral defaults. Original CAD/images, axis factors and authored appearance remain. Current13 is already editable. Duplicate inherits flags; new placements use true/true. Refresh, remove, material/map edits, history, files and manual recovery retain ordered per-instance flags. Active mapped and hidden base flags stay coherent through map reuse/replacement/removal.

[Completion receipt](https://github.com/barocss/barocss/issues/2150#issuecomment-6241553012). Product `659942e0c73f9251df097509079f24a3bfb06235`; final evidence `c2c2b30158f49d0e050dcc71692f35c7c6ffca1b`; main native `83fe3670`; provider `7bd82291afe9fedaedd7b92b940623604209ec70`. Frozen app contract `c7dff9989` and [P1 scope](https://github.com/barocss/barocss/issues/2150#issuecomment-6241338352).289software tests/type/build and6,066 exact app blobs pass, excluding both inherited Viewport working lines.

The public effect gate passed before product code at `fa7341251bf45267d624d4232e1296f3afe41c5d`: Cast OFF changes3,722 pixels/all928 exclusive ground witnesses; Receive OFF changes16,821/all5,272 selected receiver witnesses while its928 ground-cast witnesses stay exact. Original scene/ROIs, controls and on/off/on full-image restoration pass. Planner previously matched11passing and4first-failure images and read the separately frozen analytic clearance amendment. This gate is reused; no GPU status/resource/loss campaign was repeated.

Main native6groups plus actual13Keep/Restore supplement pass:37actual PNGs,24exact image comparisons and5complete files. Native checkbox Space/Tab/focus, independent Preview/Cancel/Escape, modal/stale/wrong-type/multi refusal, whole UndoRedo/no-op redo, texture/base lifecycle, Duplicate/new/remove/refresh, Save/fresh Open/re-edit and Fine/transparent output retain all flags. Actual13Keep → different flag Apply → Restore/discard restores the complete scene and exact public image; recovered retains Downloadneeded. Independent full-file/source SHA/PNG CRC+decode checks and byte-exact fresh/recovery files pass. Initial/fresh saved receiver-OFF SHA `285444b5637712859665b42bcd3a17062a06dd6358fc48d4f160180c32ab7ef3`; fresh Cast-OFF and both recovery files SHA `49dda152fb12b09d3767f89799fa96dd2ce680ddd29ee76273b3e5510847c560`.

![Actual native Cast shadow preview on the mapped spruce](images/rendering-studio/2150-cast-shadow-preview.png)

![Actual native Receive shadow preview retains the ground cast](images/rendering-studio/2150-receive-shadow-preview.png)

![Actual fresh DPR3 project with saved object shadow controls](images/rendering-studio/2150-fresh-object-shadows.png)

CurrentDPR1.25 CSS932×822/backing1165×1028 and freshDPR3 CSS808×822/backing2424×2466 pass. This is installed Chrome emulation, not physical monitor/other-hardware proof. Node22.22.0/PW1.62.1/Chrome155.0.8059.80. Both final native runs exit0/no page/console/cleanup errors. Root reviewed actual tree/draft/fresh/recovered images.

First public10-pixel center-ray control failure remains at `0ff568d45`; source-only .02m finite-clearance correction keeps original witnesses/scene/ROIs/exact thresholds and2,722unshadowed controls. Firstsoftware286/289 stale unsupported13sentinels and firstconsumer v12-field helper error remain; exact narrow oracle/test corrections pass without a post-native product fix. The extra independent checker expectation correction and initial Wiki fetch-first rejection are recorded. Manifest102artifacts SHA `13c37f067537e69f0e348756e46ae1f9b76f79a2693db3e17169214090fcf811` matches actual/committed bytes.6,001 of6,032 prior files stay exact;31declared app paths changed. Both foreign Viewport lines, old1–12codecs/project-codec/publicscene/views/providers/CAD/shared/other Studios, evidence/hosts/tabs remain.

Opacity<1 does not cast; image alpha does not cut out the depth shadow. GI/soft/point/spot/area shadows remain separate. Portable material exchange is unchanged. Native bounded completion, Integration adoption and release are separate; no product push/merge/deploy/release. Next selection must audit current Issues/Wiki/public support and freeze one app-owned outcome; no second leaf is active.

**Planner final evidence check — 2026-10-18 KST:** Independently matched all102 manifest artifacts against actual bytes and immutable evidence `c2c2b30158f49d0e050dcc71692f35c7c6ffca1b`, all5 complete downloads and5 embedded PNG digest/ID records. All3 published Wiki PNGs return HTTP200 and match retained bytes. Reviewed the actual separate Cast-OFF and Receive-OFF inspector/tree images. Main6native groups and the separate v13 Keep/Restore supplement have committed passing receipts;289software tests and exact source qualification are recorded. Original public-control, software and first-consumer failures remain. This verifies the bounded native contract, not Integration adoption, physical-display acceptance, general shadow quality or release. The owner is auditing a separate supported material/texture display mode; it is not admitted here as another implementation leaf.

## One complete editing copy — #2149 native bounded complete, 2026-10-18

[#2149](https://github.com/barocss/barocss/issues/2149) now adds **File → Create editing copy…**. One confirmation moves admitted completev6–v11scenes directly to the existingv12tools. It makes one independent root/name, preserves authored appearance/originalCAD/image capabilities and adds only missing neutral defaults. The actualv10tree no longer needs unrelated planar/axis-copy dialogs. Existingv12shows an already-current reason; older1–5workflows remain. This does not addv13 or per-objectshadowflags.

[Owner completion receipt](https://github.com/barocss/barocss/issues/2149#issuecomment-6241089796). Product `77f0f4cc86294e0742385effc4eea1d765361e65`; evidence `72a06117986a4cd371d56e3031c6a5486fb0d764`; provider `7bd82291afe9fedaedd7b92b940623604209ec70`. Frozen contract `1b07dd0bfe137cf969e6fae200a29b81dbc41775` and [P1 scope](https://github.com/barocss/barocss/issues/2149#issuecomment-6240923494). Initiala182puremodule/integration passes276software tests/type/build; a pre-native review then finds pendingfileread admission. Finalownedmainonlyguard/syncfix passes exacttype/build and reuses unchanged276pure/software checks.5983qualifiedappblobs exclude both inheritedViewportworkinglines.

First actual native run passes4groups/19actualPNGdownloads/16exact full-RGBA comparisons and2existing-axis edits(13,888/11,917changedpixels). Original/copy Standard/Fine/shadow-only tree outputs match frozen public references; earliercompletev6before/after/wholeUndoRedo images stay exact. ActualCancel/Escape/close/focus, appearance/outputbusy/competing/closedconfirm guards, oneUUID/historyUndoRedo/newID, manualcheckpoint, immediateXYZedit/Undo, Save/freshDPR3Open/reedit/Save/UndoRedo/PNG pass. ActualfulfilledFile.arrayBuffer bytes are held unchanged: copy isdisabled/forgedcommand refuses withoutcancelingwaitingtoken; release→existingcandidate→actualCancel preservesoriginal. Noacceptedstate/rendereridentity injection or newGPUcampaign. Finalbrowserexit0/no page/console/timing/cleanup errors.

![Actual single editing-copy confirmation](images/rendering-studio/2149-editing-copy-dialog.png)

![Actual copied tree retains the original PNG appearance](images/rendering-studio/2149-editing-copy-tree.png)

![Actual fresh-open copy with existing Local X editing](images/rendering-studio/2149-editing-copy-workspace.png)

Fouractualcompletefiles/3embeddedPNGoccurrences pass independent originalfield/literaldefault/UUID/order/CAD/SHA/CRC/RGBA checks. Initial/fresh treecopy16,095B/SHA `f30f601ea99b33c5c7b81a1d7ff5e82a0743dc2305647328a98e251a782cc964` is byte-identical. Manualcheckpoint remains the originaltree. CurrentDPR1.25 CSS932×822/backing1165×1028 and freshDPR3 CSS808×822/backing2424×2466 pass, fixedPNG1280×800. Chromeemulation is not physicalmonitor/otherhardware proof.56artifactmanifest SHA `04abfc66ecbbe871889dbd7cb6540e6a78b5ea6f41b8fd48eca7e994258c77b6` matches actual/committed bytes.5,970priorpaths retain5,966exact/4declaredoldchanges; oldcodecs1–12/publicscene/views/Viewport/provider/CAD/shared/otherStudios and alloldhosts/tabs/evidence stay preserved.

Firstsoftware275/276failure was the newtest expectingouter6MiB while unchangedinnerprojection correctlyrefuses3MiB; onlyexactexpectation changed, UUID0/rejection retained. Pendingfileread gap was found/fixed before native execution and actualheldread proof passes. No nativefailure hidden/overwritten. Recovered-origin Downloadneeded wording retains its existingpolicy. Nativecompletion, Integration and release are separate; no productpush/merge/deploy/release. Nextcandidateper-objectcast/receive needs its own frozenpersistedcontract and actualtree/provider gate using this commoncopyroute; no parallelleaf is activated.

**Planner final evidence check — 2026-10-18 KST:** Independently matched all56 manifest artifacts against actual bytes and immutable evidence `72a06117986a4cd371d56e3031c6a5486fb0d764`, all4 complete downloads and their3 embedded PNG byte/digest records. Reviewed the actual confirmation and fresh copied-tree workspace with Local X editing. All3 published Wiki images return HTTP200 and match the retained PNG bytes. The276 software checks belong to the unchanged pure/module baseline; the later pending-file-read main guard has its exact type/build plus actual held-read native proof. This does not claim a full software rerun on that final guard. Native completion remains separate from Integration, physical display and release. The owner is preparing separate cast/receive capability evidence; it is not a completed next product feature.

## PNG directional shadow detail — #2148 native bounded complete, 2026-10-18

[#2148](https://github.com/barocss/barocss/issues/2148) now adds **Standard/Fine** to the existing Export PNG dialog. The choice uses the supported directional shadow map only for that image and returns the editing preview afterward. Fine requires finite enabled Ground and an eligible enabled directional shadow light; unavailable Fine resets to Standard with a corrective reason. Same-project reopen remembers the choice; fresh Open starts Standard. No file field is added.

[Owner completion receipt](https://github.com/barocss/barocss/issues/2148#issuecomment-6240755557). Local product `59a1070c1ca15c684ed1eae0a9f78ae6381b00b9`; evidence `2fe8a6aa0bf1085414fc0f70af687cbf525e7d24`; provider remains `7bd82291afe9fedaedd7b92b940623604209ec70`. Contract `e94b22298`, native driver `c40814fd9987aeacc77702d2c399398f036839b41c9ece6bca18a2f65d4f52d0`, exact5913app blobs,263software tests/typecheck/build pass. The pre-code public gate5checks/13images/native depth-map replacement remains qualified at7d2c1cd8; Planner independently matched all13images ([entry review](https://github.com/barocss/barocss/issues/2148#issuecomment-6240614745)). It is reused, not another GPU status/device-loss campaign.

Final native consumer passes6groups/10actual UI PNGs and9exact full-RGBA comparisons plus1meaningful comparison: Standard/Fine change12,920pixels,0across484,590source-disjoint background controls. Opaque/transparent shadow-only, held fulfilled native readback/Blob Cancel/drain/Retry, explicit one-null encoder fault/Retry, Ground reason/refusal/actual Undo correction pass. Map1024, inspection view, whole selected set/anchor/outlines, accepted scene/materials/sources/images/history/dirty/file state restore. Final browserexit0/no page/console/cleanup errors.

![Actual Standard directional shadow output](images/rendering-studio/2148-shadow-standard.png)

![Actual Fine directional shadow output](images/rendering-studio/2148-shadow-fine.png)

![Actual output dialog with Fine and native keyboard focus](images/rendering-studio/2148-shadow-output-dialog.png)

Complete before/after/fresh Save15,285B/SHA `858e7af2a2a869ccd1a3147975a30ddac59a32e7dbecbfa5e63a89a0b4ac1a81` equals the original tree. All6retained complete downloads/6embedded PNG occurrences pass independent bytes/SHA/CRC/decode/CAD checks. CurrentDPR1.25 CSS932×822/backing1165×1028 and freshDPR3 CSS808×822/backing2424×2466 pass; fixed output1280×800. Chrome emulation is not physical monitor/other-hardware proof.78artifact manifestSHA `e9040bf8a10b41d3fce0dd8cb13accb4ecbed53447c88899b60fc5c36325d181` matches actual/committed bytes.5,885prior paths retain5,875exact/10declared old changes; both inherited Viewport lines stay working-only/excluded, all prior evidence/hosts/tabs preserved.

Three first native failures stay separate: two popup ArrowDown paths did not commit Fine (firstcontextclose20stimeout thenbrowserexit0); closed-select actual typeahead f→Tab passes with trusted events/focus. Third run retains2positive groups/3exactPNGs before an observer calls guarded Viewport.cameraState while output owns it; final observer reads the same public Camera.state. No product fix/threshold reduction. Software first expected-default failure and inherited mixed-treeTS2352 remain recorded.

Fine changes sampling and the provider's texel-relative normal offset. It does not promise universally better contacts, soft/area/point/spot shadows, GI or photorealism. #2144/#2107 and engine/CAD ownership remain unchanged. Native completion, Integration and release are separate; no product push/merge/deploy/release. The subsequent dependency audit selected only #2149 editing copy above. Per-object shadow settings remain a later inactive candidate; no parallel activation.

**Planner final evidence check — 2026-10-18 KST:** Matched all78 manifest artifacts against both actual bytes and immutable evidence `2fe8a6aa0bf1085414fc0f70af687cbf525e7d24`, plus all6 complete downloads/6 embedded PNG byte/digest records. Final17 image records matched; actual Fine tree and focused output dialog were reviewed. All3 published Wiki PNGs return HTTP200 and match the retained bytes. Six native groups and263 software checks are bounded native proof; first keyboard/observer/software failures remain. Integration adoption, physical display acceptance and release remain separate.

## Multi-selection and common world Move — #2147 native bounded complete, 2026-10-18

[#2147](https://github.com/barocss/barocss/issues/2147) is native bounded complete. Complete formats6–12 now support visible selected IDs/anchor, Outliner/canvas Shift/Ctrl/Command toggles and native Space/Enter. The existing inspector and Move handles apply one common world delta as one Undo/Redo. Public union bounds center the gizmo and Fit; all selected meshes have warm outlines. Single-object commands cannot accidentally act on the anchor. Full files retain only existing positions, original CAD and images; selection is transient.

[Owner completion receipt](https://github.com/barocss/barocss/issues/2147#issuecomment-6240401436). Final local product `193c031fa9e5826ab29abbaff31f4381df272d25`; evidence `2ef470a2753fe2935646e48be1dc3d07290f7c7d`; provider stays `7bd82291afe9fedaedd7b92b940623604209ec70`. Public provider gate48checks, native selection1group, core4groups/142checks and focused final3groups/48checks pass. Core/final22actual UI PNG downloads and22exact full-image comparisons plus1 source-only selected-footprint comparison;64,809changed pixels/0outside, including4,628exact unselected controls/1,350same-binding sibling pixels. Two delivered-native worldX gestures, whole-set invalid refusal/modal rollback/no-op redo, union Fit and full Save/freshDPR3Open/re-edit pass.5 actual complete files/5 independently decoded embedded PNG occurrences retain CAD/image/factor arrays exactly.

![Actual saved tree after moving two selected placements](images/rendering-studio/2147-selection-move.png)

![Final multi-selection inspector and union-centered Move gizmo](images/rendering-studio/2147-selection-workspace.png)

Actual complete/native-world-x-primary/fresh Save16,131B/SHA `611407219eeee1ba5ca64446f79d80e9f11cf32dfd1b73402603b78b9af8ae18`. Actual PNG SHA `084842eef2a3f06a429bf4a9bcd98cb5fdbae3681745ae697df1e28213af7193`. Final screenshot shows both outlines/count/anchor, full164px pivot label and33px themed fields; native TabXYZ/2px focus and locked guidance pass. Current DPR1.25 CSS932×822/backing1165×1028 and freshDPR3 CSS808×822/backing2424×2466; fixed output1280×800. Chrome emulation is not physical OS/monitor/other-hardware proof. This is a recognizable CAD tree fixture, not photorealism acceptance.

258software tests pass; final exact type/build/5,864app blobs pass.107tracked manifest artifacts match bytes/SHA256; manifest `9e42423330b04302bbf4999ee5409a1e27c0993ab216d9cb91213b435ffb2149`.5,769protected prior paths and both inherited Viewport working lines remain exact;7declared old paths only. All4native first failures and focused source fixes are retained. First context-close timeout then browserexit0 are both recorded; final runs exit0/no page/console/cleanup errors. Old codecs1–12/publicscene/views/providers/CAD/shared/root/lock/other Studios and old tabs/servers remain.

Only common Move: no persistent groups, box select, multi Rotate/Scale, bulk Duplicate/Delete or modeling expansion. Precise single positions now accept valid decimals within±10m. Wider RS2/RS3/product, Integration/adoption/merge/deploy/release remain partial/separate. Existing #2144 and #2137–2141 retain owners/dependencies. No next leaf is activated; the next overnight selection must audit current Issues/Wiki/actual provider readiness. This supersedes the earlier #2147 READY scope below.

**Planner evidence check — 2026-10-18 KST:** Independently matched all 107 manifest artifacts, all 5 complete-file downloads and their 5 embedded PNG byte/digest records, and 44 retained image records across the public gate, native selection, core workflow and focused final continuation. Both published images return HTTP 200 and match the retained PNG bytes. Reviewed the actual full tree output and final selection workspace. The final eight native groups include retained earlier passes and focused repairs; this is not a claim that all 258 software checks ran again on the final UI-only fix. The four first failures remain in the receipt. Native completion is separate from Integration adoption, physical display testing and release. The owner is auditing a next shadow-detail output slice; no second implementation leaf is admitted by this check.

## Prior admitted scope — #2147 before native execution

[#2147](https://github.com/barocss/barocss/issues/2147) was admitted for Rendering Execute, priority1, after native #2146; its bounded completion is recorded above. It covers the explicit remaining RS2/F05 multi-selection gap: select several visible placements and move them by one world XYZ delta with one Undo/Redo, retaining their relative arrangement. Existing complete v12 source/image/axis-scale data is preserved; selection is transient and adds no saved groups or file version.

Freeze exact selected-ID/anchor/toggle/keyboard rules, public per-mesh outlines, union-bounds Move gizmo/Fit, full-set candidate validation and rollback before code. Multiple selected targets must not send single-object material/Rotate/Scale/Rename/Delete actions to an arbitrary anchor. Prove actual native selection/Move/Cancel/Apply/history, one-target-invalid whole-set refusal, untouched same-source sibling, full Save/fresh Open/re-edit/PNG and currentDPR1.25/3. Only Move is admitted; no persistent grouping, bulk delete/duplicate, multi-rotate/scale, new scene graph or provider/CAD/shared edits. One current leaf; #2144 and modeling/shared mesh items retain their owners.

## Local XYZ resize — #2146 native bounded complete, 2026-10-18

Planner independently matched all 103 retained artifact byte counts/SHA-256 values, all six complete v12 downloads and all six embedded PNG digest/ID occurrences. All retained provider/authored/UI image records match their files. Planner reviewed the complete resized arrow PNG and final axis-field/gizmo workspace. The four published PNG/workspace URLs return HTTP 200 and exactly match native bytes. [Final owner receipt](https://github.com/barocss/barocss/issues/2146#issuecomment-6239839475). This confirms bounded local file/image/UI evidence; Integration and release remain separate.

[#2146](https://github.com/barocss/barocss/issues/2146) now lets one selected placement change its local X/Y/Z factors in the existing object inspector. A confirmed independent completev12 copy preserves the entire CAD/image/material/scene/shot state. Centered Preview/Cancel/Apply and one-command history, existing uniform gizmo, Duplicate inheritance, deliberate identity Reset, source membership, checkpoint and full Save/fresh Open/re-edit/PNG are verified. CAD bytes/geometry/UV identities stay unchanged. This supersedes the earlier #2146 READY statement.

Product `59661c1d3e991740f20b1d762cb8883ffa4aa7ff`; final scoped CSS product `312b35a4159a5f71fa218c4cb41c3b032f7e5c96`. Only runtime source difference is the axis-field/action stylesheet; all TypeScript is exact. Provider stays `7bd82291afe9fedaedd7b92b940623604209ec70`. Native evidence `5210c2c3`, all10 software logs retained at `23b7dc6ba54044727d36d3712ddddd7c22459954`. All103 manifest artifacts are tracked and match exact bytes/SHA256; manifest SHA `05e48408f508b53a83c009123d0282891fa37d50187d4298b96fa20c5ca23bad`. Final5,700 app blobs/typecheck/250software/build pass.5,637 protected prior tracked files remain exact,29 authorized prior paths; foreign Viewport type/cast WIP stays two working-only lines. No oldcodec/provider/CAD/shared/root/lock/other Studio changes.

Before product edits the actual public provider gate passed44 checks: full transformed-versus-independent-world-baked images exact, prepared-source bounds/CPU+GPU pick and inverse-transpose side normals verified, original restoration exact. The separately frozen166 oblique side witness pixels distinguish correct normal lighting from naive model normals. This is a finite provider qualification, not repeated GPU status work.

Actual authored6groups/102checks use width-only plaque[1.6,1,1] and UI-rotated lit extruded arrow[1.4,.65,1.8].25 exact decoded RGBA comparisons and2 source-conservative target changes pass;0 pixels change outside the predicted target union, including sibling.29 actual UI PNG downloads and6 complete Savefiles/6 verified embedded PNG occurrences are retained. FreshDPR3 Open/re-edit/save/PNG, actual uniform pointer drags, centered gizmo/picking/selected Fit, Duplicate/Reset/Undo and manual checkpoint pass. Scoped final UI correction adds21 focused checks for33px themed fields, action row, Tab/focus, Preview/Escape/Cancel and two additional exact saved-shotPNG downloads. All owned browser runs exit0; no native page/console/cleanup errors. Root reviewed both final workspaces and full arrow image.

![Actual resized rotated mapped arrow — lit side faces and unchanged sibling](images/rendering-studio/2146-axis-arrow.png)

![Final local axis inputs and centered uniform gizmo](images/rendering-studio/2146-axis-arrow-workspace.png)

Actual arrow PNG31,830bytes/SHA `468c7c271b6e0dbbcd8ce39df8b99e64384c2f530678b5129fb8d0c781b37d8f`; plaque23,380bytes/SHA `5933066f50376c922eccef5138352e395c85b3a992f266934597f32974c14973`. Actual full arrow file8,206bytes/SHA `43f9102cdc7d51433ea2dd8f29e9dd9fa6623f45a881704eb0661ddc4be6357a`; plaque6,721bytes/SHA `e874f42f3a28886eb4e14cfc953259d57eaaf836590e6616855d66b52deb28da`. Fresh saves are byte-identical. [Published image manifest](https://raw.githubusercontent.com/wiki/barocss/barocss/images/rendering-studio/2146-axis-manifest.json) records all4 native images/workspaces; all4 plusmanifest returnHTTP200 and match retained bytes at Wiki image commit `4d41dea`. Complete local receipts/contracts/commands/first failures are in `apps/rendering-editor/AXIS-SCALE.md` and `evidence/axis-scale/`.

**Bounded scope and next selection:** factors0.1–10 multiply uniform0.01–100; center/source-origin pivot is explicit, no mirror/shear/negative/zero/clamp or CAD bake. No axis-specific canvas handles/snapping/groups/multi-select. #2145 finite mapping surfaces and6MiB/image/history budgets remain. Fixtures show real geometric rendering, not photorealism. Current DPR1.25/3 is nativeChrome emulation, not physicalOS/other-hardware proof. Initial software/orchestration errors remain; review corrected modal UI restoration and numerical boundary before acceptance. Wider RS2/RS3/product, Integration/adoption/clean-install/merge/deploy/release remain separate. #2144 and #2137–2141 keep their owners/dependencies. Next overnight selection must audit current Issues/Wiki/actual provider readiness; no duplicate or second parallel leaf ran. Existing tabs/servers and current-chat continuation remain.

## Imported flat Part mapping — #2145 native bounded complete, 2026-10-18

Planner independently verified all 114 retained artifact byte counts/SHA-256 values, all nine downloaded complete project files, and all nine embedded PNG digest/ID occurrences. The canonical and continuation image records match their retained files; the original failed run remains failed. Planner reviewed the complete lit plaque/arrow outputs. Both published Wiki PNGs return HTTP 200 and exactly match the retained native images. [Final owner receipt](https://github.com/barocss/barocss/issues/2145). Native file/image proof is separate from Integration and release.

The new Rendering Studio now projects a local PNG onto supported user-imported straight-extruded rectangle/polygon CADParts. Actual object-local X/Z bounds determine the mapping; source digest, output name and spruce coordinates no longer select this new profile. A confirmed independent completev11 copy retains the entire scene and existing legacy assignments. Material Preview/Cancel/Apply/history, shared immutable images with independent instance mappings, complete Save/fresh Open/re-edit and saved-shot PNG pass. [Issue #2145](https://github.com/barocss/barocss/issues/2145) records the frozen predicate, file contract and exact receipt.

Product `8b766f09`; immutable served app `de42e72bdc26a62e2a36d96065d150af90dcdca0`; observed continuation driver `2c05bb20`/SHA `570873d886a4240e5564255e3d10350c9d4e535bb336426efb35e64e3b2e9cd8`; native evidence `73ed4144`, final preservation receipt `cd0d6669`. Public provider stays `7bd82291afe9fedaedd7b92b940623604209ec70`.5,555 exact app blobs/0mismatch; immutable typecheck/240software/build pass, plus1 focused metadata/checkpoint/reset/source-removal software case. No engine/CAD/shared/publicscene/views/oldcodec changes; foreign Viewport WIP remains two working-only hunks.

Actual native chooser imports a24vertex/12triangle notice plaque and42vertex/24triangle asymmetric arrow with different source bytes/names/origins/dimensions. Source-only neutral oracles use explicit white/emission1 fixtures; the app never silently changes base color/unlit. Separate lit scenes preserve original material/effects/rig and match a test-only public mapped reference exactly. Full scene setup is explicitly fixture-authored and opened through the native chooser after raw CAD admission, not injected accepted state. Root reviewed both actual lit PNGs and the editing workspace.

![Imported asymmetric arrow — lit mapped target and unchanged same-source sibling](images/rendering-studio/2145-planar-arrow.png)

![Imported notice plaque — lit mapped target and unchanged same-source sibling](images/rendering-studio/2145-planar-plaque.png)

These are actual1280×800 UI PNG downloads. Arrow27,082bytes/SHA `cebcb014ab7c9cb4c93b53eb5d91c35994f65ea0ece5442a23848616778e0a45`; plaque23,356bytes/SHA `89f1f259d1ea487cb47ea6d97b508050a613ffa026b2acb63aa377a5e62dbcb9`. [Published image manifest](https://raw.githubusercontent.com/wiki/barocss/barocss/images/rendering-studio/2145-planar-manifest.json) retains exact sizes/hashes. Actual lit fullfiles: arrow7,882bytes/SHA `05bb3b26f34b336ee16a86d9f1dc6580e991479693bba032f99b9946cd9daeb7`; plaque6,398bytes/SHA `bb5e9b0e21153a29bc91e8546fe54ecb4b268864e7f4ce06b0491ba7b00f585f`; their fresh saves are byte-identical.

Six completed continuation groups combine retained successful plaque assertions with only remaining cases:40checks,38exactdecodedcomparisons/0changedpixels,32×49 independent samples/maxerror0 against frozen2/255,44actual UI PNGdownloads and9complete Savefiles/9embeddedPNGoccurrences. Both mapped-source changes, canceled late image read and unsupported circle/zeroarea native input refuse without accepted damage. Shared-image Paste/Duplicate/selected replacement and no-op redo pass. Old sprucev10 Open/Save and explicitv11 copy retain exact pixels/assignments. DPR1.25/3 backing remains current; output stays1280×800. No page/console/cleanup errors; browser exit0. No deliberate GPU-loss/broad resource campaign was needed for this projection-only delta.

First integration/futureversion, canonical-zero and nested-summary driver failures remain preserved. The continuation verifies/reuses all19 second-run image artifacts (including failureworkspace),2fullfiles,18checks,16patches and10exactcomparisons instead of repeating successful work. Previous8,656artifact hashes and5,494protectedbaselinefiles (28 authorized prior paths, including final README/roadmap updates) remain exact. Existing tabs/servers and the Execute's current-chat continuation schedule remain. The initial #2145 READY statement is superseded by this bounded result; no other leaf ran in parallel.

**Limits:** `part-local-xz-v1` supports the current CADPart straight-prism +Y cap. Whole-mesh projection is explicit; side/back appearance remains unqualified. No curved/native-surface/face-only/unwrap/painting/PBR-map support.64KiB CPU identity/reference and256KiB/project plus existing image/capability/history/6MiB file limits apply; exact geometry is reconstructed from original CAD on Open. #2144 factory retention and #2137–2141 shared mesh/modeling retain owners/dependencies. RS3 and the whole product remain partial. Integration/adoption/merge/deploy/release are separate. Next selection must inspect actual current roadmap dependencies.

## PNG color textures — #2135 Gate B native bounded complete, 2026-10-18

The local Rendering Studio now imports a PNG onto the supported spruce lower body, edits scale/offset, uses the same Material Preview/Cancel/Apply and Undo/Redo, and saves a complete v10 file that reopens without the original image. Immutable images are shared by Copy/Paste and Duplicate; selected replacement stays independent. Old base-value presets/files retain texture/effects. Mapped-source byte or geometry changes refuse Refresh. [Issue #2135](https://github.com/barocss/barocss/issues/2135) contains the scope and final owner receipt.

Planner verification: independently matched all 193 retained artifact sizes/SHA-256 values, all six complete v10 Save files, and both actual IAB downloads against the qualified QA bytes. The seven embedded PNG occurrences across those six files decode from base64 to their declared content digest/ID. Planner reviewed the full lit-tree PNG and the fresh-open editing workspace. Both published Wiki PNGs return HTTP 200 and match the retained bytes. [Final owner receipt](https://github.com/barocss/barocss/issues/2135#issuecomment-6238857320). This verifies the bounded local file/image result; Integration and release remain separate.

Final product `27da211cc8a5ae22bedabdc858a3676838f102c1`; authored/atomic-Paste child `9c04d222b65ba9a51cf5b5e61c1b6755dcda42ab`; evidence `5b175747790b041bf14cacfb6291347a5d5133dd`. Provider stays `7bd82291afe9fedaedd7b92b940623604209ec70`. Final qualification matches5,323 app blobs with zero mismatches. Typecheck,231 software tests and build pass. Five authored groups have20 checks,23 exact decoded RGBA comparisons,6 actual complete Save downloads and43 image records. The neutral image has an explicit authored white/emission1 setup for independent four49-pixel color/orientation patches within2/255. The real lit tree retains green base color, lights and effects; its ordinary/alpha pixels equal the independent public mapped reference exactly. Conservative sibling/source pixels stay exact. Actual fresh Open at DPR3 saves identical full-file bytes and permits re-edit.

Seven focused negative/recovery groups cover six bad PNGs, three saved-file digest/CRC/decoded-budget failures, held-read Cancel/new-input authority, assigned-source Refresh refusal, atomic alpha Paste, modal commands and one authored mapping-Preview GPU loss. The first negative driver passed3 groups, then failed to open Refresh inside collapsed CAD sources; its first log, initial-only receipt and raw artifacts stay intact. A corrected4-group continuation verifies/reuses those12 prior exact accepted PNGs and completes the rest without repeating them. Final recovery keeps the same Viewer/snapshot/capabilities/history, retires draft geometry/maps and restores the accepted PNG exactly. No unrelated GPU matrix was repeated.

Actual IAB tab11 at `http://127.0.0.1:52050/` opens the saved file, re-edits and saves again. It ends with No changes and an accepted image label. Project15,285bytes/SHA `858e7af2a2a869ccd1a3147975a30ddac59a32e7dbecbfa5e63a89a0b4ac1a81`; PNG73,671bytes/SHA `677c2e9012c53151974c9fb63459b68b653fd9c7f5a3599290e9b8ca0c8a4c5a`. Both equal QA bytes. HiDPI passes at DPR1.25/2/3; actual IAB CSS808×642 uses1616×1284 backing. Fixed output is1280×800. The5,273 protected old tracked files and8,656 prior artifacts stay exact; foreign Viewport WIP and older tabs/servers remain.

**Qualified boundary:** PNG8-bit RGB/RGBA non-interlaced; at most8 immutable images/references,1MiB aggregate encoded/4MiB decoded,6MiB complete file. `spruce-lower-xz-v1` pins the known source and exact display geometry; only the front cap is qualified. Whole-mesh planar projection is not automatic unwrap or face-only assignment. Partial image alpha requires explicit material opacity below1. The bounded caller-owned public constructor route passes101 candidates and exact cleanup; #2144 remains the separate GPU-owner factory-retention backlog, not closed or reassigned. Wider material/render quality and RS3 remain partial. Integration, clean install, merge, deployment and release remain separate. The #2135 leaf is complete; the next selected leaf is #2145 above. This section supersedes older #2135 blocked/active states below.

![Actual lit tree with a saved color texture](https://raw.githubusercontent.com/wiki/barocss/barocss/images/rendering-studio/2135-gate-b-lit.png)

The asymmetric neutral proof below makes scale/offset and color orientation visible. The white/emission1 setup is explicitly authored in that test scene; the product does not silently whiten or unlight materials.

![Explicit neutral orientation and scale proof](https://raw.githubusercontent.com/wiki/barocss/barocss/images/rendering-studio/2135-gate-b-adjusted.png)

## Opacity and emission — native #2143 complete, 2026-10-18

[Final native receipt](https://github.com/barocss/barocss/issues/2143#issuecomment-6237703287). Product `d8f979074eabbe337de7a322150e5aef86aacbe4`; frozen browser driver `e6c32f3d0`; evidence/docs `85326bb85a96c2c4655a5b30fc7997366e14d29b`. The same selected-object Material draft now supports opacity 0–1 and emission 0–4 with Preview, Cancel, Apply and Undo/Redo. Confirmed complete v6/v7/v8 Materials copy saves an independent strict v9 scene. Five-value Copy/Paste and exact-instance Duplicate inheritance are included. Old presets and portable material files still change only their three base values. Old codecs and public scene/views remain unchanged.

The actual spruce and dark perspective fixture pass 134 public feasibility assertions and 8 focused authored browser groups. Typecheck, 208 software tests and build pass on 5,216 exact immutable app blobs with zero mismatches. Actual full files fresh Open and re-edit at opposite DPR 1.25/3. There are 37 actual 1280×800 UI PNG downloads, 35 exact decoded comparisons with zero changed pixels, and four two-background composites with maximum channel error 1/255 (limit 2/255). Both projections and current HiDPI pass. Exactly one deliberate renderer recreation during Preview restores accepted material and identical PNG; no broad unchanged GPU campaign.

Actual IAB tab 10 at `http://127.0.0.1:52046/` shows the selected middle canopy with opacity 0.5 and emission 1.5. Its project and PNG downloads equal QA bytes exactly. Project: 13,955 bytes, SHA `0ab03f7057cd8d7ed2f8eb6a900ada6d969e11cc0f64f152d23a3f0f9bb4344c`. PNG: 121,823 bytes, SHA `f188a452f6674363b60f47e64a49dccccd81d233dc5bf8cec284d10d5ea73849`. Final state has no changes; DPR 2 uses 1402×2084 backing for 701×1042 CSS. Workspace screenshot and full receipts remain in local `apps/rendering-editor/evidence/material-effects/`.

The initial archive preparation lacked the dependency link required by the frozen paths. Its failed log remains. Adding the same parent links fixed preparation without product changes. Inherited Viewport type/cast WIP remains unstaged. The 5,167 protected old tracked files and 8,452 earlier artifacts remain exact; old tabs/servers are preserved.

This is native bounded completion. Transparency uses whole-mesh sorting without transparent surface depth-write/AO or directional shadow casting. Zero opacity remains pickable. Emission brightens the local base color; it does not create bloom, GI or nearby illumination. Wider material quality remains partial. #2135 stays gated on UV/mapping/image assets; modeling/sculpting retains its existing owners. Integration, clean install, physical OS/other hardware, merge, deployment and release remain separate. No next implementation leaf started.

Planner independently matched all six retained file downloads and all 37 UI PNG byte counts/SHA-256 values. Both actual IAB downloads also match their retained files and QA hashes. Planner reviewed the complete tree PNG and dark-background composite. The selected middle canopy is visibly translucent and brighter; the tree remains recognizable. This confirms the bounded local result above and does not establish Integration or release.

## Gate B activation history — public ownership qualification first, 2026-10-18

This section records the earlier phase. The completed result above supersedes its active/WIP statements.

The latest direct human instruction in Rendering chat (`01a14b0b-a21b-7121-b60e-1ca93bffc8dd`) requests #2135 Gate B: image storage/lifetime contracts, texture editing, complete Save/fresh Open, real tree output and always-on HiDPI. The [owner contract](https://github.com/barocss/barocss/issues/2135#issuecomment-6238347910) is now the active next slice. Parent `7e99b594bbf75fa2cc72a3b4421350f44ab9d250`; existing app source and provider are unchanged.

**Ownership gate passed; product implementation active:** [owner result](https://github.com/barocss/barocss/issues/2135#issuecomment-6238466031), frozen test commit `6cf1dd8bbf51f00ab08826b8b840949d131c49f8`. The bounded caller-owned constructor test passes 34/34 native assertions and four software tests across 101 distinct candidates. Live app-test resource roles peak at two (one accepted plus one candidate); the provider factory sets remain 0 textures/5 geometries. Exact caller cleanup before Viewer disposal leaves zero live test-owned roles. Shared accepted maps remain intact through Cancel; one real device loss keeps the same Viewer and restores the live texture/geometry without resurrecting retired resources. Planner checked the retained receipt (`61df5fe47e853e000b904f7764a18ff8cbb96647cfb5a1394af64f4d9cbac55a`) and matched all 10 retained image hashes. These are explicit test-owner/resource observations, not GC timing, total VRAM, a factory repair or blanket support for every future app resource graph. Product code must preserve this ownership contract and receive its own final qualification.

The previously source-visible constructor route now has the bounded test result above. #2144 remains the separate existing GPU-owner factory-retention backlog, not closed or dispatched by this result. The public route is not a provider endorsement or a change to factory disposal semantics. No private-registry cleanup, unbounded factory fallback or per-image Viewer recreation is admitted.

**Current product work in the same contract:** strict app-private v10 with embedded verified PNG/image identity, exact bytes/digest/decode convention and total budgets; the named known planar mapping; existing material Preview/Cancel/Apply/history; independent sibling/Duplicate/Paste semantics; actual complete Save/fresh Open/re-edit and saved-shot PNG. The owner freezes <=1MiB aggregate encoded images, <=4MiB accepted decoded data plus one <=4MiB draft, and the existing 6MiB full-file cap. Old codecs 1–9 and old material files retain their meaning. The v10/image/material/panel code is currently uncommitted work. No final product commit, complete saved texture file or authored PNG acceptance is verified yet. One active Rendering slice only; other Studio, GPU, CAD, shared and Integration ownership stays unchanged.

## Texture mapping — completed Gate A evidence, 2026-10-18

[Final #2135 Gate A decision](https://github.com/barocss/barocss/issues/2135#issuecomment-6238101871). Evidence `c917618e600dc5deaddf1923ceac594bb848c5ea`; final affected driver/controls `1b7fc33d20cd1669844eaf201623f6fb1d41501f`; publication `7e99b594bbf75fa2cc72a3b4421350f44ab9d250`. The served product remains `d8f979074eabbe337de7a322150e5aef86aacbe4`, source tree `3e1730586df582c5a73a45e5ccd283b69196029a`, public provider `7bd82291afe9fedaedd7b92b940623604209ec70`. Only the activated test/fixture/evidence/document paths changed. This is mapped-image feasibility, not product texture editing or portable saved appearance.

The exact supported profile is `known-spruce-lower-extrusion-front-cap-xz-v1`, target `tree-lower-front`. The actual admitted CAD mesh has no texture UVs; the normal upload uses zero UVs. Explicit instance X/Z projection gives correct asymmetric image orientation and finite scale/offset on the known planar front cap. Four geometric 49-pixel color patches have zero channel error. Both mapped PNGs match byte-for-byte at DPR 1.25 and 3. The final conservative geometry-only comparison keeps 25,218 other-instance pixels exact, including 1,350 pixels from the same-binding sibling. Whole-mesh projection is not per-face assignment; side/back/curved/trimmed/arbitrary CAD profiles remain unqualified. White unlit material isolates mapping and does not qualify lit texture quality.

First failures remain visible: JSON zero versus admitted negative-zero stopped the initial driver before images. The corrected full phase passed 37/39 checks; the original sibling mask failed on six boundary pixels. An independent geometric MSAA calculation explained those six pixels. A frozen full-pixel/triangle-disjoint conservative mask then passed 24/24 affected-only checks. The old failed assertions remain failed; no product repair is claimed. Negative-map, explicit alpha and one actual device-recreation checks were not repeated. Cleanup restores accepted untextured data/output; test-only CPU rebind is not saved texture recovery.

Planner independently matched all 26 retained image hashes across the full and affected phases, and reviewed the complete identity/adjusted tree outputs. Original source, accepted state, prior artifacts and inherited Viewport WIP remain preserved. Existing software qualification is reused because this slice changes no product source.

**Remaining work / current blocker:** [#2144](https://github.com/barocss/barocss/issues/2144) records the existing GPU-owner dependency: disposed GPU image textures still retain their CPU source through the live Viewer's registry until whole-Viewer disposal. GPU disposal counts do not prove CPU release or measured VRAM leakage. A qualified public release or finite reuse contract is required before repeated image replacement. #2144 is BACKLOG, not assigned/READY/dispatched. Gate B also needs exact image bytes/digest/MIME/dimensions, decode/alpha convention, mapping identity, file-version/budget, draft/history/refresh and recovery ownership contracts. The newer human-directed ownership qualification above is active. Product source/UI/save-format work remains conditional on that result and the frozen Gate B data contract; modeling/sculpting and other Studio owners remain unchanged. Integration, clean install and release remain separate.

[View the two qualified planar mapping images](Rendering-Studio-Roadmap#qualified-planar-mapping-images).

## Current delivery order — material expression after transparent output, 2026-10-18 KST

The latest human request puts the professional workspace and misplaced gizmo first. [#2136](https://github.com/barocss/barocss/issues/2136) is now native bounded complete. AO #2134 is also native bounded complete. Keep representative rendering/image review and size verification to changed behavior and actual failures.

| Order | Feature | Current status and completion condition |
|---|---|---|
| Completed | [#2136 centered gizmo and editing workspace](https://github.com/barocss/barocss/issues/2136#issuecomment-6236378815) | Native bounded complete. Product51935841; evidence1785be26. Actual centered edits/history,1440/1280 UI,HiDPI,full scene/PNG and recognizable spruce rendering pass. Wider product and Integration remain incomplete. |
| Completed | [#2133 material value files](https://github.com/barocss/barocss/issues/2133) | Native bounded complete. Final owner receipt and 10 retained file hashes checked. This transfers three existing material values; it does not add a rendering technique. |
| Completed | [#2134 authored ambient occlusion](https://github.com/barocss/barocss/issues/2134#issuecomment-6236639278) | Native bounded complete. Productb0dd74b5,evidenced97d6073. Explicit v8copy,EnvironmentAO/Apply/history,actual contact/recess/tree images,fullfiles/freshOpen/savedshotPNG/currentHiDPI pass. Wider rendering quality remains partial. |
| Completed | [#2142 transparent PNG and optional shadow-only ground](https://github.com/barocss/barocss/issues/2142#issuecomment-6237201555) | Native bounded complete. Product07591567; evidence08f0711a. Real tree/contact RGBA, two-background composites, fullSave/freshOpen,Cancel/error/Retry/staleauthority and currentHiDPI pass. Same publicprovider,transientoutputonly. Exact5080sourceblobchecks/0mismatches;191software/typecheck/build. Wider rendering and Integration remain partial. |
| Completed | [#2143 per-instance opacity and emissive appearance](https://github.com/barocss/barocss/issues/2143#issuecomment-6237703287) | Native bounded complete. Product d8f97907; evidence 85326bb8. Same Material draft, confirmed strict complete v9 copy, actual tree/contact rendering, Save/fresh Open, five-value history/clipboard and always-on HiDPI pass. 208 software tests and 8 focused browser groups; wider material quality and Integration remain partial. |
| Native bounded complete | [#2135 PNG color texture authoring](https://github.com/barocss/barocss/issues/2135) | Named spruce lower projection, image lifetime, complete v10 Save/fresh Open and actual tree PNG pass. #2144 factory retention and wider materials remain separate. No next active leaf. |
| Provider-dependent | HDRI/IBL, GI/path tracing, physical refraction and wider shadows | Required support and owner contracts are not yet verified. They remain roadmap gaps, not promised current engine capabilities. |

Responsible Execute: Rendering `01a14863-c0f3-7fc0-baca-021ff57396d3`, owning `apps/rendering-editor/**`. The #2133 flow is complete. #2136 is complete; #2134 is complete. The #2142 transparent PNG/shadow-only ground workflow is now native bounded complete. The #2143 opacity/emissive appearance workflow is now native bounded complete. The #2135 Gate A mapping decision and Gate B PNG texture authoring are now native bounded complete. The v10 full Save/fresh Open, actual tree PNG and app-owned lifetime contract pass. #2144 factory ownership remains separate. No implementation leaf is active. Scene search and more file convenience work no longer lead this queue. Later candidates require their own finite scope review before issue supply.

Recorded Modeling/Sculpting roadmap: [#2137](https://github.com/barocss/barocss/issues/2137) links original editable mesh assets [#2138](https://github.com/barocss/barocss/issues/2138), public geometry refresh [#2139](https://github.com/barocss/barocss/issues/2139), sphere component editing [#2140](https://github.com/barocss/barocss/issues/2140) and bounded head sculpting [#2141](https://github.com/barocss/barocss/issues/2141). These remain dependency work until exact shared-module/provider owners and paths are frozen. Their presence does not dispatch a new lane or authorize this app owner to change engine/CAD/shared files. No Modeling/Sculpting implementation was part of #2142; no new lane is dispatched.

AO is a screen-space approximation. At develop `7bd82291afe9fedaedd7b92b940623604209ec70`, the public [Environment contract](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-gpu/src/viewer/lights.ts#L12-L19) exposes world-radius and strength. Studio now stores explicit AO in app-privatev8, separate from the unchanged old Environment record; the bounded actual image/file/output workflow passes above. Preserve old v1–v7 files and immutable downstream scene/views contracts. Engine/CAD ownership stays with existing owners.

Camera [#2119](https://github.com/barocss/barocss/issues/2119), saved-shot PNG [#2120](https://github.com/barocss/barocss/issues/2120), size presets [#2129](https://github.com/barocss/barocss/issues/2129), and finite ground/shadows [#2128](https://github.com/barocss/barocss/issues/2128) have bounded native receipts below. Broader rendering quality remains incomplete. Native results do not establish Integration adoption or release.

For each next feature, start with the visible image result and relevant saved state. Then check affected Undo/Cancel, output and current HiDPI. Run broader GPU/lifecycle checks only when ownership changes, the feature requires them, or a concrete regression needs them. AO changes the renderer environment, so one focused recreation and empty-scene check remains appropriate. A repeated all-feature recovery matrix is not the default. Record first failures and the limits of injected tests.


## Transparent PNG and shadow-only ground — native #2142

### Final tree composition review

Planner verified #2142's 7 actual fullscene files, native/QA PNG and two composite hashes, and inspected both full tree images. See the [two published tree composites and exact final acceptance boundary](Rendering-Studio-Roadmap#transparent-tree-composites). Light `#f2ece2` and dark `#15324d` both have maximum1/255 channel error and0pixels over2. The1280×800 native PNG has934670clear/3433partial/85897opaquepixels. Dense black shadow cores remain a support limit; local native proof is separate from Integration/release.


**[#2142](https://github.com/barocss/barocss/issues/2142#issuecomment-6237201555) is native bounded complete.** Exact parentfaeeaf8980f4fba77954a51a85ff41c123de1ee4; finalproduct07591567be6bd4307aa005ad0ae55ac7069a5582; driver-onlycontinuationf537e48f0df5c84ee0ff4f8df69a3c1370b25a07; evidence/docs08f0711ad7d9464766aa11b782a00d340ffc6671. Provider7bd82291 and oldcodecs/publicscene/views unchanged; app-only scope. Public-alpha gate6236973378 preceded product work.

Output now offers Transparent plus default-Off Shadow-only ground, only for acceptedv7/v8 enabledfiniteground and exactenabledchosendirectionalshadowlight. Existingreceiver/size/height/light/AO/shot/source remain; only temporaryblackshadowOnly/opacity1material. Exactly-once premultipliedsRGB→straightRGBA beforePNG, explicitordinarymaterialreset, sameOutputAttempt/abort/drain/URL and epochguarded restoration. Options neverenter scene/history/checkpoint; projectboundaries reset them.

191software/typecheck/build pass. Exactservedproduct5080appblobchecks/0mismatches,manifestSHAaf05e847a54498e8d2ecaf3fd891ef5b94a6493bd7801db6ca5befa0d08dc1b5. First0blobwrongclone/182oldtests are rejected qualification and preserved; correctedclone TS2769 got a type-only fix. Four realtree/contactimage/filegroups passed before a test-onlyinspectioncapture omittedhostrender; originaltimeout/driver/images remain. Driver-onlyrepair ran remaining10focusedlifetime/eligibilitygroups withpassed:true,not a repeatedimagecampaign. Source075 is unchanged across finaldriverchild.

Sevenactualfullscenefiles retainexactsource/AO/shot/stage;16actualUIPNGdownloads. EightfullimageCPUcomposites over#f2ece2/#15324d versuspublicsolidreferences maxchannel1/255 (frozenlimit2);19exactdecodedcomparisons0changedpixels. Cancelbeforecapture/heldencoding,oneencoderfailure+actualRetry,oneforcedstaleprojectpublicationfault and exactlyoneactualdevice.destroy retainordinaryreceiver and currentHiDPI(DPR1.25/3). Oldv6/disabledground/missingcaster/disabledchosencaster showreason and rejectforgedtrue before readback. Fullimage review showsrecognizable spruce/contact,color/edges retained,no bakedfloorrectangle/fringe/halo. Fixedblackdensecores and fractionalexistingfiltering are statedlimits,not a newsoft-shadow/GIcapability.

ActualIABtab9/52045 transparentcatcherPNG is1280×800/114225bytes/SHA b7bbd44b3f9682635492f227d51911896bb54402a8a5c6a08f947766af3fd2b0; exactQAbytes/RGBA.934670clear/3433partial/85897opaquepixels. Originalordinaryfloor/selection/Nochanges andDPR2backing1616×1284 return. Existingtabs/servers/foreignViewportWIP and8332priorartifacts retained. ENOSPC onlyremovedtasktemporarytars; no user/evidencecleanup. HeadedChrome155/AppleMetal3 nonfallback,CDPfocus declared. Integration/cleaninstall/physicalOS/otherhardware/merge/deploy/release remainseparate. No nextleafstarted; material-expression/UV/imageasset contractaudit is nextcandidate and#2135staysgated.

## Authored ambient occlusion — native #2134

Planner verification: final receipt6236639278 and committed RESULT at `d97d6073ca49aa2e56446084cccfffca44835e18` inspected. Independently matched 8 actual fullscene downloads plus 1 native-IAB PNG by byte count/SHA-256, and viewed the actual default AO tree PNG. Current docs checkpoint `b5e7da9670fd260fabf7b00dbf49879ecc026948` has a publication-only child `faeeaf898`; the next owner must freeze its exact latest parent. This closes the bounded AO dependency, not all rendering quality or release.

**[#2134](https://github.com/barocss/barocss/issues/2134#issuecomment-6236639278) is native bounded complete.** Post-UI parent `1bc10970e9960122891f9d68d787544c528fa763`; final product/driver/fixtures `b0dd74b5aab3ad8be6a548382ed16c352d2dfe5a`; evidence/docs `d97d6073`; feature inventory child `b5e7da96`. Scope amendment6236437151 preserved the pre-UI contract/input bytes and used a separate immutable52044 URL. No other leaf was started.

Actual public AO contact/recess and representative tree feasibility passed before implementation. Explicit independent new-ID v8copy from completev6/v7 adds defaultoff enabled/radius(.001..1m)/strength(0..2) with strictown-data/disabled-value/6MiB validation. Environment input stays a rawdraft until Apply;Cancel/invalid/no-op/UndoRedo keep accepted-state/history authority. Current complete camera/scene/source/material/light/ground/metadata/recovery/output adapters retainAO/staging. Oldv1–v7codecs/publicscene/views remain unchanged;old render paths explicitlyAO=false. No engine/import/CAD change.

Final182software/typecheck/build and8focusednativegroups/21imagecontrols pass;0page/consoleerrors,Chrome155/nonfallbackApple,DPR1.25/3. Actual Filechooser/copy/Apply/Cancel/invalid/no-opredo/UndoRedo,7fullv8downloads/freshOpen/oppositeDPR/savedshotPNG,oneexposure-ground-Setshot continuation,emptyv6copy/on/off and exactlyone deliberate realdevice.destroy recreation pass.26equaldecodedcomparisons each0changedpixels;no broadoldGPUcampaign. Fixedcontactregions196..1616darkpixels,mean4.49..7.44/255;flat/backgroundexact0.

Root reviewed recognizable spruce off/default/adjusted images:branch/contact depth increases,shape/materials/directionalgroundshadow stay recognizable;no broadbackgroundhalo/leak. Defaulttree13666darkpixels/27844changed,adjusted24721/45990. The actual IAB52044 savedv8tree was edited to.02m/1,applied,saved andexported1280×800;this8thscene download andnativePNG are retained. IABvsQAdefaultPNG has0changedpixels. User52040,dirty52042 andtree52043 remain preserved.

AO is a view/depth-based approximation. Fixed-sample grain remains visible at stronger settings;this does not add physicalGI/pathtracing or newquality/sample controls. Same-device scopedtimings are noisy samples,not a universalFPS claim. Firstsoftware2message-regex failures and allprior artifacts remain. Preservation4941trackedpaths/8231priorartifacts,originalAOprep/preUIcontract andforeignViewportchangedlines pass;onlyindex/hunkpositionsshiftaroundownedAOlines. MixedtreeTS2352 is explicit/excluded onlyinimmutablequalification. Existing#2097native saved-profile gap/#2107 retainowners. Integration/adoption/install/PR/merge/deploy/release remain separate.

**Next quality candidate:** transparent PNG and shadow catcher. Audit actual publicbackground/alpha/shadow-only support and existingIssues before freezing a bounded asset/file/output contract. No implementationleaf is active from this receipt. Materialexpression/textures,HDRI/IBL,physicalrefraction andGI/pathtracing remain separate. Small numerical fixtures and recognizable subject/actualPNG review are both required for rendering changes.

## Centered workspace and representative subject — native #2136

Planner review: read the final [owner receipt6236378815](https://github.com/barocss/barocss/issues/2136#issuecomment-6236378815), inspected the committed RESULT and actual tree PNG/workspace, and independently matched all 16 retained fullscene download sizes/SHA-256 values (14 core plus 2 tree) at evidence `1785be26f4c34ebc2ed82fdef503a6123a3842f6`. AO was supplied again after this predecessor completed. Use this post-UI checkpoint or its explicitly recorded documentation-only child, refresh the exact contract/leased test URL, and preserve user52040/dirty52042/tree52043. The representative scene complements the frozen contact/recess numerical fixture; it does not replace that oracle or require duplicated GPU campaigns.

**[#2136](https://github.com/barocss/barocss/issues/2136#issuecomment-6236378815) is native bounded complete.** Final product `51935841348a4d48dd6d4cd14ffe5af0d5c33ddd`; core evidence/docs `c61dbc36`; representative tree fixture/driver `d9f2cac3`; final evidence/docs `1785be26f4c34ebc2ed82fdef503a6123a3842f6`. Object-center display-bounds pivot is the default; explicit Source origin remains. Actual rotate/scale compensate translation and preserve the world center. Numeric placement and Reset identity keep existing meanings. File/history/save, canvas tools/navigation and selected properties are grouped; primary material values precede secondary actions. No source/schema/engine/Viewport change.

Final168software/typecheck/build and6focused workspace groups pass: both projections/DPR1.25and3,66independent projected anchors(max3.41e-13CSSpx),center error(max5.55e-17m),actual native gestures/UndoRedo/Escape/bodypick/modal fences,14fullfiles/freshOpen/re-edit/PNG,38equal decoded comparisons with0changedpixels. Matched immutable-parent/current fullUI screenshots at1440×900 and1280×800 retain the before/after. File-menu Escape regression and insufficient document-bubble repair remain; final menu-local handler passes unchanged driver. No repeated fullGPUrecovery campaign. Existing8056artifacts/4746tracked paths/8AOpreparation files and foreignViewportWIP are preserved; mixed-treeTS2352 remains explicit and excluded only in committed-archive qualification.

**Owner's representative-scene instruction is now part of rendering acceptance.** A recognizable stylized spruce has trunk,three shaped canopy tiers,green/brown materials,two lights,finiteground and actual directionalshadow. Existing admitted polygon/extrude route produces4CADoutputs/7instances; actual1280×800PNG and complete1440/1280UI were reviewed. Two extra tree groups pass: centered canopy rotate changes15646pixels;Undo/Redo/resize/actual saved-file freshOpen each compare exact pixels. IAB52043 holds the example; earlier dirty52042/user52040 remain. Keep small mathematical fixtures and representative subject/output review together. This is not photorealism,foliage-alpha/general character/texture/animation support.

A rational native-Surface conifer actually stages,but fullscene v2–v7 rejects nativeassets;exact source/conversion/validation refusals remain in fixtures/workspace-tree/native-staging-receipt.json. Wider source-profile/character-mesh contracts remain under existing#2097/future bounded scope. The later #2134 completion above supersedes this earlier preparation-only status. Integration/adoption/release remain separate.

## Portable material values — native #2133

**[#2133](https://github.com/barocss/barocss/issues/2133) is native bounded complete. F09/RS3 and the product remain partial.** Final product `16abf5896137c3a08f2d5497bd17caf373d3c294`,observed core driver `17848ea9`,final guard driver `22c4de20`,actual10 downloaded files `0fcbd8d1`,final cold provider `22c4de20`,evidence `1db2a689930ed39fad7179b7e3039c4e8cbaccf8`. MATERIAL-FILE.md and evidence/material-file/RESULT.md record scope and limits.

A visible selected v6/v7 object's accepted color/roughness/metallic exports as a deterministic146-byte local value file. A real chooser imports it into another project's existing detached draft;Preview/Cancel/Apply stay explicit. Exact target authority,strictUTF8/duplicate/exactfield4KiB validation,one canceled/draining native read,one timed/invalidated export URL and safe literal basename/error limits apply. Existing presets/CopyPaste/history/fullscene/source/shot/stage/checkpoint authority and current HiDPI remain. No library/sharedidentity,engine/codec/CAD/provider/Viewport change.

Final159software/typecheck/build and7core+9guard new groups pass with0page errors. At1280×800 fixed source-projected regions,Preview/Apply changes2158target pixels and0outside;the same file changes1562sibling pixels and0outside. All12equal decoded comparisons have0changedpixels. Actual10downloadbytes equal committed fixtures;freshOpen/re-edit/one-sourcev6/stagedv7/checkpoint/acceptedshotPNG/DPR1.25and3/pick/recovery cases pass. Coldscene13/views14 retaincanonicalhashes. Earlier56affected groups passed at458d78f9;they were not broadly rerun after the narrow file-control close fix,following the owner's rendering-tech priority correction.

A confirmed newer-modal close availability bug is repaired by a stable direct native close listener,including detached dialogs. The final guard waits the actual queued close event. Original timeouts/diagnostics/insufficient toggle/microtask attempts remain. One earlier core GPU recovery interruption has unknown cause;final observed core records only deliberateGPU.destroy. No unknownGPU/pointer/materialCancel repair claim. Prior7480artifacts/4121protectedcommitted/4120working paths and inheritedViewportWIP are exact. Immutable archive52041/existingdeps excludes that WIP;Integration/install/release remain separate.

**AO #2134 is now native bounded complete** with [final receipt](https://github.com/barocss/barocss/issues/2134#issuecomment-6236639278),productb0dd74b5/evidenced97d6073. The post-UI contact/recess/tree feasibility and actual authored-file/output tests satisfy the bounded contract. Transparent output/catcher is the next scope-audit candidate;#2135textures remains gated onUV/imageasset contracts. No parallel leaf starts.

## Rendering quality priorities — owner correction, 2026-10-18

The owner asked why repeated GPU state checks were displacing rendering technology. The preceding queue over-weighted basic editor/file actions and broad safety campaigns. A passing GPU check is not a new rendering capability. #2133 is now complete with its affected functional checks; do not launch another broad GPU campaign merely because this is a new editor action. Preserve previous receipts and unknown failures.

Current Studio already exposes opaque color/roughness/metallic, directional/point/spot lights, hemisphere sky/ground ambient, exposure/ACES, finite opaque ground and one directional shadow. The product remains partial.

Next quality candidates, in order, require bounded Issues before implementation:

1. **Screen-space ambient occlusion (AO) — delivered #2134.** Explicit v8copy persists enabled/radius/strength; actual contact/recess and representative-tree output, Apply/Cancel/history/files/HiDPI pass in the receipt above. Screen-space/fixed-sample limitations remain; this is not GI/pathtracing.
2. **Transparent image output and shadow catcher.** Current Viewer BackgroundInput and Material.shadowOnly support these concepts. Current Studio output uses scene/solid background and staged ground is opaque. Qualify real alpha and shadow-only pixels through output/file authority; do not call a hidden opaque floor a catcher.
3. **Material appearance beyond three scalars.** Current Viewer Material exposes opacity, emissive and a UV colour map. Studio import/material files deliberately do not. Separate alpha blending/emission from physically based glass; check actual CAD UV availability and bounded local texture ownership before texture UI.

HDRI/IBL, physically based refraction, GI/path tracing and area-light/soft-shadow expansions need separate engine support audits and owner scopes. The current Viewer Environment contract only exposes hemisphere/exposure/tone mapping/AO; it does not establish HDRI/IBL support. Do not present a desired capability as engine-ready.

For each quality leaf, lead acceptance with an observable image effect and authored Save/Open where applicable, then relevant Undo/Cancel and current HiDPI. Run GPU loss/lifecycle campaigns when GPU resource ownership changes, the feature requires them, or an observed regression needs diagnosis. Repeating every existing GPU flow on a file/UI-only change is not the default. AO #2134 is now bounded complete above; #2097/#2107 and Integration/release retain their owners.

Current source audit: packages/barocss-gpu/src/viewer/lights.ts Environment; viewer/shaders.ts outputWGSL/occlusion; viewer/viewer.ts Material/ViewerOptions/occlusionFrame; apps/rendering-editor/src/project-v5.ts AuthoredEnvironment and src/environment-panel.ts. Existing requirements: #2098/RS3/RS4, #2116, #2128 and Rendering-Studio-Roadmap. All display canvases retain explicit current DPR, including values above2.

Planner verification: independently matched all 10 retained download sizes and SHA-256 values at evidence `1db2a689930ed39fad7179b7e3039c4e8cbaccf8`. Docs checkpoint `a2cffa15cef7f0c837fdf91105258ec98fd0aa70`. The #2133 predecessor is satisfied. The owner subsequently recorded the AO contract at6235954491. The newer human UI/gizmo request now puts #2136 first; resume AO after the correction with a fresh immutable parent and actual feasibility result. No new human approval or broad GPU campaign is required.

## Selected placement reset — native #2132

**[#2132](https://github.com/barocss/barocss/issues/2132) is native bounded complete for one visible v6/v7 scene placement. F05/RS2 and the product remain partial.** Product `e36963a889d1e17b00b053f9da90e8c66ae71eb5`,final core driver `3e230a0cdfad7b5ab66e5ea3c45f0d5ff452e30e`,guards driver `bec5e93b27d82739094c966004a3323425ae287c`,actual14filefixtures/cold provider `5850c5eca46cf9c7840567f58d67a86021535f4e`. Evidence `ce09c8ec9689aade8cc43a7c86009ff8e7da98fc`. PLACEMENT-RESET.md and evidence/placement-reset/RESULT.md record the finite scope and proof.

The Object inspector confirms full instance/asset/binding identity and name before changing only position[0,0,0]metres/Euler[0,0,0]degrees/uniformscale1. This removes Rendering placement offsets;it does not center/reimport source geometry or restore a duplicate's initial pose. One existing history command supports complete Undo/Redo while source bytes/IDs/bindings/otherplacements/materials/rig/environment/shots/v7stage stay exact. Already identity,including−0,is a true no-op retaining exact accepted refs/signs/redo/checkpoint with0Viewport.apply. Cancel/Escape retains accepted data,pixels,inspection and selection. All5drafts/transform/anymodal/source-removal/outputdrain/GPU and exactsnapshot/project/instance/binding/pose/token guards apply. Changed/lost/pagehidden targets permanently stale;late reads cannot reset another scene or resurrect a removed source. Newer modal focus/controls remain;unavailable/missing triggers return Cancel focus to Canvas. Existing validation/history/Viewport Mesh.transform are reused;no engine/codec/provider/importer/Viewport change.

150software checks,type-check/build,7core+7guard new groups and54affected transforms5/instances7/source-removal7+guards7/Camera8/output8/ground5/recovery7 groups pass,0finalpage errors. Chrome155/Apple Metal3 nonfallback,always-on HiDPI DPR1.25/3. Independent closed-form RzRyRx/uniformscale/translation checks28actual4×4matrices at1e-12. Frozen source-corner targetold∪identity region changes4517pixels,same-binding clone0,outside0 at1280×800;v7expected target/shadow movement5483. All16equal decoded-image comparisons have0changedpixels. Actual4GPU picks,numeric and3nativecanvasre-edits,14retaineddownloaded fullfiles/freshOpen,actual#2131one-source continuation,manualoriginal/resetv7 recovered-unsaved checkpoints and realGPU/lifecycle guards pass. Coldscene13/views14 retain canonical hashes. Immutable app52040/existing dependencies excludes unchanged ViewportWIP;known mixed-tree TS2352 stays explicit. Prior7036artifacts/3651protected committed paths/3650working paths remain exact,with declared unchanged working Viewport exception. First preflight filename typo and strict intendedscale failures remain:actual Chrome nativefloat32 endpoints explain1.200000255578365vs1.2;finaldriver asserts deliveredendpoints exactly and independent radialratio1e-12,without product/image/matrix tolerance changes. Earlier pointer/materialCancel causes remain unconfirmed. Multi-select/groups/pivot/snap/nonuniform/component/all-scene/original-pose reset remain. Integration/install/release stay separate;no parallel latercard.

## Retained source removal — native #2131

**#2131 is native bounded complete for v6/v7. F03/RS2 and the product remain partial.** Product `ef2e5e016e45f2b97be70cd7f9f37c004bdf3e95`,core driver `9bcadbbc93101496d35665c2473a3ebb363d2843`,guards driver `d6e0be687a6c7418d69311d4ba3d22a1aeba761a`,selection driver `043e3f6a1cbf191ee590ed1577b7419dacc74d1c`,actual17downloads/cold provider `40b19b2e0e9014d188dd91ea62445f0817001d47`. Evidence `0c450e9df8a90c6c55324e9a2f18cf57c38be66d`. ASSET-REMOVAL.md and evidence/asset-removal/RESULT.md record the finite contract and proof.

The Active source controls offer confirmed2→1 retained-source removal,including all matching hidden/cloned placements. Full asset/source IDs,name and count are shown safely. One existing history command restores complete original source/IDs/placements through Undo/Redo. Remaining source bytes/digest/revision/bindings/instances/materials/scene/rig/environment/shots/v7stage stay exact. Existing AddCAD can fill the freed slot. Zero-placement target and zero remaining placements work;Place source body can continue an empty scene. Last-source removal and older formats visibly refuse. Exact snapshot/project/asset/source/selection/renderer-token authority,all5drafts/transform/modal/source/output/drain/GPU fences,late-read cancellation and preaccept failure restoration apply. A newer dialog retains its focus and controls while removal stays stale. Existing selection normalization remains;no selection history is added. No new schema/importer/Viewport/engine/CAD change.

142software checks,type-check/build,16new browser groups and60affected instances7/import8/Camera8/orientations8/output8/ground5/recovery7/source-report9 groups pass with0finalpage errors. Chrome155/Apple Metal3 nonfallback,always-on HiDPI DPR1.25/3. Fixed1280×800 stage-free source-projected regions show3706target changedpixels,0remaining and0outside;v7expected object/shadow change3844. All13equal decoded-image comparisons have0changedpixels. Actual5new GPU picks,fullfiles/freshOpen/re-edit,manualoriginal/removedcheckpoint recovered-unsaved continuation,realGPU recovery and bounded current mesh/geometry cycles pass. Coldscene13/views14 retain canonical hashes. Immutable app archive52039/existing dependencies excludes the preserved Viewport type/cast WIP;the mixed-tree TS2352 remains explicit. First port collision,obsolete import-error selector and unreachable selection-assumption failures stay preserved;the latter two needed driver corrections,not product fixes. Multi-select/groups/search,last-source/zero-source format and broader scene authoring remain. Integration/installation/release stay separate;no parallel latercard.

## Horizontal inspection directions — native #2130

**[#2130](https://github.com/barocss/barocss/issues/2130) is native bounded complete for v6/v7. The product and broader camera/composition work remain incomplete.** Product `024cb64cef05037ec48da708a45c2abd39de76fc`,final main driver `c5f2d1515c3e058dbf29d7100b170c2363723d4e`,staged continuation driver `c327c65b809baaba85228411ac6c6fce55497ff3`,actual19files/cold provider `21844df5a816d9870aab1825e74598ecc9b25a3d`,evidence `08366503e0cf8cae16520f4ce298e860d89ab090`. ORIENTATIONS.md and evidence/orientations/RESULT.md record scope,proof and first failures.

The canvas offers Front +Z,Back −Z,Left −X,Right +X in scene coordinates with +Y up. Each local view retains target,distance,projection and field of view. It preserves saved shots,selection,full accepted bytes,history/redo,dirty/download/recovered state and manual checkpoint. Restore returns the accepted shot. Existing explicit Set/Add captures the local view in one command;ordinary camera-field edits keep their existing Apply behavior. Fit all/selected retain the new direction. Existing validated Viewport.cameraState/setCamera and public Camera state are reused;no Viewport/engine/provider/codec/importer change. All drafts,dialogs/source candidates,output/drain,transform,busy/GPU and exact project/Viewport/token guards apply. Invalid camera/candidate refuses before mutation;repeating the same view does not call setCamera. Old v1–v5 behavior stays gated;valid retained-source empty v6 can orient.

134 software checks,type-check/build,8main+3staged browser groups and59affected Camera8/Fit6/transforms5/output8/presets11/ground5/recovery7/source-report9 groups pass. Chrome155/Apple Metal3 nonfallback,0finalpage errors. The32pose matrix covers4directions×2projections×2aspects×DPR1.25/3. Independent vector tolerance1e-12,fixed disjoint source-projected landmarks,72actual exact-ID GPU picks and72color patches passing25/25 pixels validate visible direction. All113 decoded image comparisons have0 changed pixels,including fixed1280×800 accepted-shot PNGs,inspection restoration,Restore and staged floor/shadow retention. Actual19fullfiles,explicitSet/Add Undo/Redo,Save/freshOpen/re-edit and v7checkpoint recovered-unsaved continuation pass. Always-on Canvas HiDPI remains current through aspect/output/recovery changes. Coldscene13/views14 retain canonical hashes.

Immutable committed app archive52035/existing dependencies excludes the unchanged inherited Viewport type/cast WIP;existing mixed-tree TS2352 remains explicit. Prior5378artifacts and1925protected committed paths remain exact (1924working paths plus one WIP exception). Initial nonexistent parallel-axis handle,old screenshot disabled-row1964pixels (0outside row),and transient recovery-status wait remain preserved. Exact final adapters omit only the new HTML row during geometry snapshots and use actual current recovery state;all native PNG/fullscene assertions remain. Product source stayed024cb64c. Holds/reentrantfaults/focus emulation are declared,not physical OS proof. Earlier material Cancel/pointer-start causes remain unconfirmed. No engine/CAD/shared/root/lock/install/productpush/PR/merge/deploy/release. #2097/#2107 retain owners/gates. The next task needs a fresh existing-Issue/source/scope review;no parallel feature is activated. Top/bottom,roll,viewcube,physical lens,hierarchy and broader composition remain separate.


## PNG size presets and aspect lock — native #2129

**[#2129](https://github.com/barocss/barocss/issues/2129) is native bounded complete. F15/RS6 has the requested preset/lock increment;the product and broader output remain incomplete.** Product `b3efb024e272edb7f2e5b7a458212d94c1714c1d`,final driver `d5044d08c49125aa8a4258809a2589429bd6dac0`,actual9downloaded files/cold provider `4cf299cb956fa6f78d3edd154650f43dfef0300a`,evidence `d23ca85fbc1b5c6f6e5696ea9c28daa67377470b`. OUTPUT-PRESETS.md and evidence/output-presets/RESULT.md record scope,proof and first failures.

Four fixed transient sizes:Default1280×800,Landscape1920×1080,Portrait1080×1920,Square1024². Numeric matching shows the named preset or Custom. Default-Off lock captures the current reduced positive ratio. Either entered side stays raw;only its counterpart rounds nearest/ties-up from the captured ratio. Manual matching never recaptures it;explicit preset selection replaces it. Invalid raw/derived zero/out-of-side/over-budget pairs stay visible and corrective,with no clamp,fallback or output. Existing side4096/pixels8388608/raw32/Blob40MiB/oneattempt/oneURL budgets remain. Controls retain across close/success/Cancel/errors/same-project edits/rename/Savecopy and reset at existing explicit Open/New/recovery/copy-adoption/ID-version boundaries. No file/history/checkpoint schema change. Pending/draining injected edits restore controls and cannot alter the captured attempt.

129software checks,type-check/build,11new real browser groups and37existing output8/Camera8/ground5/recovery7/source-report9 groups pass. Coldscene13/views14 retain canonical hashes. Chrome155/Apple Metal3 nonfallback,0finalpage errors. Actual square/landscape/portrait/1000×563PNG dimensions match IHDR,and all4manual-equivalent pairs have0decodedpixeldifferences. Nine exact image-retention comparisons pass;v7finitefloor contributes324114pixels and original ground flow rechecks directional shadows. Different local inspection still exports the accepted shot and returns exact inspection. EmptyRGB[171,60,114],actual9fullfiles/freshOpen/re-edit/checkpoint/GPUrecovery and always-on Canvas HiDPI DPR1.25/3 pass. Transient controls never alter accepted scene/shot/history/redo/dirty/file/recovered/checkpoint state.

Immutable committed app archive52034/existing dependencies excludes inherited Viewport type/cast WIP;the mixed-tree TS2352 remains explicit. Prior5060evidence artifacts and1593protected committed paths stay exact (1592working paths plus one unchanged WIP exception). First source-free New driver timeout and two setup/manifest assumptions remain preserved;no product fix was required afterb3efb024. Holds,error injections and focus emulation are declared,not physical OS proof. Existing material Cancel/pointer causes remain unconfirmed. No Viewport/main/provider/codec/importer/engine/CAD/shared/root/workspace/lock/install/productpush/PR/merge/deploy/release changes. #2097/#2107 keep owners/gates. The following#2130 horizontal inspection increment is now bounded complete above. This earlier#2129 receipt is retained;the next feature needs a fresh source/scope review.


Start at the [current product roadmap](Rendering-Studio-Roadmap). Read the [18-feature implementation audit](Rendering-Studio-Feature-Inventory) for the source-grounded feature matrix. This index is a navigation and requirement map, not a second execution queue or a transfer of old implementations/claims. Product Issue [#2098](https://github.com/barocss/barocss/issues/2098) owns new Editor execution; [#2097](https://github.com/barocss/barocss/issues/2097) owns the source boundary.



## Actual source provenance and candidate diagnostics — native #2123

**#2123 is native bounded complete for current two-Part v6 and stage-enabled v7. F01/F16/RS1 and the product remain partial.** Existing source-details/candidate UI and current StagedSource/editorSource/refreshDiagnostics authority are extended;no second importer or invented diagnostic codes. Final product/main driver `2a38a42bdfd3146952316d97a7ad10189daf4627`,actual final downloads/cold provider `ea636766db5197b2c5fe546c004a1ea53e4169d2`,evidence `71eac4700aeedfb32522d38b4bb6a22a15f87421`. SOURCE-REPORT.md and evidence/source-report/RESULT.md record the contract and exact proof.

Full exact asset/source IDs,revision,SHA-256,profile,original mm/up axis,existing once-applied conversion,retained source-body bindings/placed count and original-mm/unplaced-m tessellated display bounds are readable. Equal hostile names render literally and do not identify a source. Bounds are not exact CAD dimensions or placed-world bounds. Unknown facts are unavailable;topology/manifold/solid checks are not performed by this report.

Existing CAD Open/Add/refresh/project Open modal now shows captured operation,actual phase,known exact source identity and correction. App-known byte/UTF-8/absent-source/copy-required/binding cases are assigned only at their actual boundaries;other thrown messages stay generic,with no raw/path/stack or text-derived cause/category. Existing matched/added/missing/incompatible rules still control acceptance. One report caps24fields/512characters per value or key/16rows/2048prose characters/16384UTF-8 visible bytes. No report history/raw copies/serialization/automatic retry/accept/remap. Cancel,new operation/project/history/GPU or newer modal invalidates it,including a newer confirmation canceled before the late file read returns.

122 software tests,type-check/build,9 real main groups+2 explicit missing-target/newer-modal boundary groups,and36 old import/ground/Camera/output/recovery groups pass. Cold committed scene13/views14 retain their canonical hashes. Chrome155/Apple Metal3 nonfallback,0 final page errors. Fixed full1280x800 saved-shot comparisons have10 exact retention pairs;actual corrected refresh changes geometry. Actual8 final and8 first downloaded files retain complete identities/rig/shot/staging;fresh Open/manual re-edit/PNG/GPU recovery pass. Matching clones and deleted/unplaced/added-body rules are preserved. 100mm source X→.1m unplaced display X within1e-6m;XYZ correspondence is explicit. Always-on HiDPI DPR1.25/3 and readable1440/1280-width full IDs/digests pass.

Exact immutable app archive52033/existing dependencies excludes the preserved inherited Viewport type/cast WIP;mixed-tree TS2352 is not hidden. Prior4491 evidence artifacts and993 protected tracked committed paths stay exact (one declared working Viewport exception). First3 test-assumption failures,duplicate-helper preflight and actual late-read/new-confirmation focus failure remain;the latter is fixed at the native dialog-open/gate boundary and reproduced passing afterward. Deliberate holds/unknown errors/unavailable controls and focus emulation are labeled,not physical OS proof. Earlier material Cancel/pointer capture causes remain unconfirmed;no general GPU/pointer repair. No imports/codec/provider/Viewport/engine/CAD/shared/root/lock/other-Studio/install/product push/PR/merge/deploy/release. #2097/#2107 keep owners/gates. Next feature requires a fresh existing-Issue/source/scope review;no follow-on implementation is activated here.


## Actual finite ground and directional shadows — native #2128

**Ordered item7 is native bounded complete. Ordered1–7 are complete within their stated profiles;F12/RS4/the product remain partial.** Existing lighting/staging requirements from Render-Editor-Product-Roadmap and Render-Editor-Authored-Light-Objects-Plan were checked against actual public Viewer support. Final product/driver `f856801fdcd9758d0cb24949443eda82e6eb825e`,actual full download fixtures/cold provider `1f7d30a117147589c2a732dbe87b32e0c1eb3eb2`,evidence `19eff6ec1ace550bcaf600f97db55fe4f13ff678`. One explicit confirmed independent v7 copy retains complete v6 source/placement/material/rig/environment/shot records and adds strict finite staging. Old codecs/consumer meanings remain exact.

Scene Ground settings save enable,height±10m,square size0.1–20m,color and one exact directional light ID. One reused opaque nonpickable/noncasting floor receives shadows. Raw Apply/Cancel/Escape,corrective input,one-command/no-op history,and selected-light removal/reference clearing with Undo remain coherent with all existing tools,Save-copy/source refresh/manual recovery/accepted-shot PNG. Disabled ground suppresses its shadows but retains ID;disabled chosen light shows a reason. Point/spot shadows have no public API. Default Fit uses visible CAD bounds;ground is not an Outliner/pick/selected-Fit object. Always-on HiDPI remains.

115 software tests,type-check/build,5 final real ground groups,33 existing preset/transform/Camera/output/recovery groups,and immutable cold scene13/views14 pass. Chrome155/Apple Metal3 nonfallback,0 final page errors. The fixed public-camera geometric oracle requires100 floor pixels above12/255 and0 unrelated background pixels. Original directional3951 pixels,changed-direction isolated shadow573,second chosen directional1721;all0 background. Independent same-light Off/On pairs show314.063px shadow centroid displacement. Actual full files/fresh edit/checkpoint restore/PNG,device destruction/recreation,DPR1.25/3,CAD-only Fit and GPU picks pass. fixtures/ground/manifest.json and evidence/ground/file-image-proof.json preserve IDs/cameras/hashes/regions.

Qualification uses the immutable committed app archive at52032 and existing unchanged package/dependency links. The inherited two Viewport type/cast line contents remain unstaged and excluded;mixed-tree TS2352 is not hidden. Prior4103 evidence artifacts and575 protected tracked files remain exact. First93-pixel failure and two driver failures remain. One initial old-preset Cancel failure recurred without a device-loss record;its cause remains unconfirmed,and identical final driver retry passes. No general GPU/pointer repair or physical OS-focus claim. Fixed1024 map/engine PCF/bias;4MiB logical depth texels is not measured GPU memory,and off may retain cached map. HDRI/AO/catcher/opacity/point-spot shadows/softness/bias/frustum/general quality controls remain. No engine/CAD/root/lock/workspace/other-Studio/install/product push/PR/merge/deploy/release. #2107/#2097 retain owners/gates;#2123 is now native bounded complete above. Next feature needs a fresh source/scope review;no parallel card is activated.


Additional v7 canvas proof:unchanged final product atf856801f and exact driver retry commit Move X with accepted ground/shadow retained;Undo/Redo/full Save/PNG pass. Supplemental evidence `ea1afe490f2f80f2846dc1ea5433806bb6eb8431` (evidence/ground/SUPPLEMENT.md). First extra gesture-start timeout is preserved;cause remains unconfirmed,no pointer repair claim. At that earlier checkpoint,#2123 became READY. Its later native completion is recorded above;the earlier supplement did not implement this scope.


## Current product records

| Record | Meaning for the new Editor |
|---|---|
| [#2097](https://github.com/barocss/barocss/issues/2097) / [CAD connection](CAD-to-Rendering-Connection-Plan) | Actual supported input profiles, source authority and remaining producer approval. |
| [#2098](https://github.com/barocss/barocss/issues/2098) / [Roadmap](Rendering-Studio-Roadmap) | Product scope, next feature and milestone exits. |
| [#2106](https://github.com/barocss/barocss/issues/2106) | Completed bounded two-Part v2 authoring/file increment. |
| [#2109](https://github.com/barocss/barocss/issues/2109) | Completed two-view v1 authoring/data increment; final UI repair remains recorded. |
| [#2113](https://github.com/barocss/barocss/issues/2113) | Native bounded complete: authored directional/point/spot light objects and complete v3 project files. Source-safe instances also have native proof in #2114; the bounded material leaf #2115 is also native complete; Environment #2116 is native complete; Camera #2119 is native bounded complete; Image output #2120 is also bounded native complete. |
| [#2114](https://github.com/barocss/barocss/issues/2114) | Native bounded complete: independent Duplicate/Rename/Remove; full retained sources/rig,0..8 placements, v4 full/empty files and matching-refresh preservation. |
| [#2115](https://github.com/barocss/barocss/issues/2115) | Native bounded complete: copied scalar/color values, exact-ID target draft, real Preview/Cancel/Apply, history/no-op and existing v4 files. Always-on HiDPI and fixed-size PNG verified. Code `f14adca49b14a44ea04712e7a9dfaa3d6c97d046`, evidence `453ee27a25127446a5a9349fc91c282cfc6fe1fc`. Remaining library/transfer/textures stay visible; Environment,Camera and Image output are also bounded native complete. |
| [#2116](https://github.com/barocss/barocss/issues/2116) | Native bounded complete: explicit full v5 saved environment, corrective Apply/Cancel/history, real six-control image/file/empty/recovery/HiDPI proof. Code `5a99864a5ba8972f4a62a8856ca28786bf8b0fc3`, evidence `a5c9cfde25164068229127eb97d444920a2417d9`. Ground/shadows/HDRI/AO remain; Camera and Image output are also bounded native complete. |
| [#2119](https://github.com/barocss/barocss/issues/2119) | Native bounded complete: full v6 named render shots/local inspection, explicit capture/return/commands/files, actual saved-shot PNG equality despite different inspection, pick/HiDPI/recovery. Code `d12ca0180cf625e5c1521f9b8cf91916598a861d`, evidence `7427c760bd087f087db1bf8357224a3353df6a55`. Broader composition remains; Image output #2120 is also bounded native complete. |
| [#2120](https://github.com/barocss/barocss/issues/2120) | Native bounded complete: accepted-shot PNG size/aspect,scene/custom-solid background,real progress,Cancel/drain/Retry,stale-result/refusal and latest HiDPI. Code/actual fixtures `d86749f20aaaaddaebed3964b7692e814108a449`, final evidence `5f1b2f2234216f2043458f15129b0987569634b2` (includes the correction to first evidence `ad55e5ee2a291fa6e1cc4456e4bd7df02c309686`). Actual8 output groups/65 software tests,old readers/fixtures preserved. Transient settings; wider output/basic-project features and full acceptance remain. |
| [#2121](https://github.com/barocss/barocss/issues/2121) | Native bounded complete: v6 name-only history and independent named new-root-ID copy download/fresh Open/re-edit/PNG,original history/checkpoint/view/settings retained. Code/actual downloaded fixtures `f26324f38ace665d6b236df16803f5af2ef43f8a`, final evidence `a9be779815570b71fe0eaddd70fea8be17f2dc4f` (validation-only child `56e39eed9bb83e00d8ca870edc31e4543f07e44c`; original evidence `83ed4065509fb55902a33c0e058aa42b385bdb7c`). First two ordered basic actions complete; remaining save-state/recovery scope stays separate. |
| [#2126](https://github.com/barocss/barocss/issues/2126) | Native bounded complete: v6 file states and one explicit local checkpoint/Keep/Replace/Restore/Clear;actual IDB/reload/unsaved/download/fresh Open/PNG and cross-tab stale guards. Final code `93435c6fb34930b0e8ac03c5b269b092c221512f`, actual fixtures `6c06f2b7c29396b5135ac614ff7e7359b60f08a5`, final evidence `4c1396fbb7d78f7445faeb4cb9f89ede345ba523` (initial evidence `b7856e679f9de8fb1f47286a6e499b1a6256a20e`). Wider recovery remains. |
| [#2124](https://github.com/barocss/barocss/issues/2124) | Native bounded complete: exact visible-instance Fit selected over actual transformed world bounds,local inspection only,real margin/pick/file/PNG/redo and current recovery/modal guards. Code `93bd778af7e2a9034fb2e3d48675a5c90af280c0`, validation `e4202051e9200d6108e7b2bd1d327cbe17ea4005`, evidence `dd162988dc29be1828993dbccd76e56a729dba90`. Broader composition remains. |
| [#2127](https://github.com/barocss/barocss/issues/2127) | Native bounded complete ordered5:world XYZ Move,local Euler XYZ Rotate and Uniform scale,real preview/one-command history/Cancel/PNG/files/current HiDPI. Final code `a2f93e75ab15f6ad1149c4af2e174ab3e1e47532`,evidence `b9ab197fe8153d9a55324b3cd8006d8ee36eeaf2`. Wider F05/RS2 remains partial;ordered6 #2125 is now bounded complete;next is ordered7 support review. |
| [#2125](https://github.com/barocss/barocss/issues/2125) | Native bounded complete ordered6:four fixed v6 opaque material presets,explicit draft/Preview/Cancel/Apply,independent values,actual target-only GPU pixels/history/files/PNG/HiDPI. Code `34a6b1e4dbece31d73a70a42c6d5338c35f3be68`,driver `b1377a3e233907f86fba1d99dfdb0fbedcf35a90`,evidence `7183aa2a98aebcb043c3d8128ac399eb29426a84`. F09/RS3 remains partial. |
| [#2104](https://github.com/barocss/barocss/issues/2104) | Immutable read-only one-asset data handoff. Supporting dependency, not the whole product. |
| [#2107](https://github.com/barocss/barocss/issues/2107) | Existing GPU owner's real rejected-construction cleanup blocker. |
| [#2096](https://github.com/barocss/barocss/issues/2096) / [Operations](Studio-Execute-Operations) | Four-product coordination and unchanged path ownership. |

World #2099/#2108/#2111, Game #2100/#2103 and Virtual #2101/#2105/#2112 are downstream work. They do not replace the new Rendering backlog or prevent independent Editor feature delivery.

The human-requested [ordered work list](Rendering-Studio-Roadmap#ordered-work-list--human-request-2026-10-17) now has ordered1–7 bounded complete:Rename/copy #2121,manual checkpoint #2126,selected framing #2124,direct transforms #2127,built-in material presets #2125. Ordered7 #2128 is now bounded complete. Next feature requires a fresh source/scope review. No bulk future cards.

Existing #2123 is now native bounded complete above. #2125 completes ordered6 within its fixed value-catalog profile;F09/RS3 remains partial. Ordered7 #2128 has actual engine/file/pixel proof. Next feature requires a fresh source/scope review. Do not create duplicates or parallel features.

## Historical Issue map

Title inventory: **103 Render Editor Issues, 8 open and 95 closed**, checked on2026-10-17. Topic grouping uses titles for navigation. Each original Issue remains authoritative for its historical source, actual scope and evidence. An old CLOSED status does not implement that capability in the new app; OPEN does not automatically authorize work or transfer its owner. Recheck the original and current code before selecting a new bounded requirement.

The separate umbrella #1029 adds one OPEN requirement source: **104 catalogued legacy/umbrella Issues total (9 open/95 closed)**. It is intentionally outside the103 title-matched rows below. This reconciles the Execute source ledger with this navigation index.

Eight open historical cards (#1048/#1049/#1050/#1236/#1332/#1445/#1565/#1872) retain their failures and original ownership. They are not the current Studio queue. Current public WebGPU source takes precedence over their removed renderer assumptions. CAD control-point/geometry features remain outside Rendering even when their old title contains Render Editor.

### CAD geometry authoring — outside Rendering scope

| Issue | Snapshot state | Historical requirement/evidence |
|---|---|---|
| [#1143](https://github.com/barocss/barocss/issues/1143) | CLOSED | feat(render-editor): inspect an applied native Surface point by its original parameters |
| [#1180](https://github.com/barocss/barocss/issues/1180) | CLOSED | feat(render-editor): edit mixed Sphere radius position and color in the inspector |
| [#1210](https://github.com/barocss/barocss/issues/1210) | CLOSED | feat(render-editor): author GPU scene primitives with structured object tools |
| [#1541](https://github.com/barocss/barocss/issues/1541) | CLOSED | feat(render-editor): edit original Native Surface control points |
| [#1546](https://github.com/barocss/barocss/issues/1546) | CLOSED | feat(render-editor): select and move original Surface control points on Canvas |
| [#1555](https://github.com/barocss/barocss/issues/1555) | CLOSED | feat(render-editor): preview Native Surface deformation during pole drags |
| [#1861](https://github.com/barocss/barocss/issues/1861) | CLOSED | feat(render-editor): edit selected original Surface control points in Light workbench |
| [#1879](https://github.com/barocss/barocss/issues/1879) | CLOSED | docs(render-editor): guide original Surface control-point editing in Light workbench |

### Later scope decisions — motion and behavior

| Issue | Snapshot state | Historical requirement/evidence |
|---|---|---|
| [#1050](https://github.com/barocss/barocss/issues/1050) | OPEN | feat(render-editor): preview authored rigid Physics with truthful edit play reset state |
| [#1255](https://github.com/barocss/barocss/issues/1255) | CLOSED | feat(render-editor): author and play original Source translation keyframes |

### RS1 / RS7 — Source and file contracts

| Issue | Snapshot state | Historical requirement/evidence |
|---|---|---|
| [#1047](https://github.com/barocss/barocss/issues/1047) | CLOSED | feat(render-editor): add reusable module and shadcn scene source application |
| [#1048](https://github.com/barocss/barocss/issues/1048) | OPEN | feat(render-editor): retain native CAD assets in qualified Viewer scenes |
| [#1092](https://github.com/barocss/barocss/issues/1092) | CLOSED | feat(render-editor): retain original sources in bounded mixed scene documents |

### RS2 / RS7 — Scene authoring, workspace and files

| Issue | Snapshot state | Historical requirement/evidence |
|---|---|---|
| [#1058](https://github.com/barocss/barocss/issues/1058) | CLOSED | fix(render-editor-app): retain viewport dimensions when edits are refused |
| [#1066](https://github.com/barocss/barocss/issues/1066) | CLOSED | fix(render-editor): distinguish retained preview errors from unavailable display |
| [#1099](https://github.com/barocss/barocss/issues/1099) | CLOSED | feat(render-editor): apply and save bounded mixed scenes in the shadcn app |
| [#1113](https://github.com/barocss/barocss/issues/1113) | CLOSED | feat(render-editor): import original native Surface sources into mixed scenes |
| [#1122](https://github.com/barocss/barocss/issues/1122) | CLOSED | feat(render-editor): position the native Surface on all three display axes |
| [#1130](https://github.com/barocss/barocss/issues/1130) | CLOSED | feat(render-editor): show the inspector for the selected mixed object |
| [#1136](https://github.com/barocss/barocss/issues/1136) | CLOSED | feat(render-editor): rename mixed scene titles without changing native identity |
| [#1153](https://github.com/barocss/barocss/issues/1153) | CLOSED | feat(render-editor): duplicate mixed workspace scenes with independent document identity |
| [#1196](https://github.com/barocss/barocss/issues/1196) | CLOSED | feat(render-editor): arrange a professional viewport-first authoring workbench |
| [#1205](https://github.com/barocss/barocss/issues/1205) | CLOSED | feat(render-editor): reduce workbench spacing and expand the canvas |
| [#1236](https://github.com/barocss/barocss/issues/1236) | OPEN | spec(render-editor): prepare authored-mesh EngineScene viewport adoption |
| [#1242](https://github.com/barocss/barocss/issues/1242) | CLOSED | feat(render-editor): manipulate scene objects with real transform gizmos |
| [#1276](https://github.com/barocss/barocss/issues/1276) | CLOSED | fix(render-editor): select rotation axes and scale local box dimensions independently |
| [#1306](https://github.com/barocss/barocss/issues/1306) | CLOSED | fix(render-editor): use direct gizmo handles without axis selection toolbar |
| [#1315](https://github.com/barocss/barocss/issues/1315) | CLOSED | feat(render-editor): duplicate selected Source1 objects with independent identity |
| [#1332](https://github.com/barocss/barocss/issues/1332) | OPEN | fix(render-editor): select applied Source1 objects with a Canvas click |
| [#1380](https://github.com/barocss/barocss/issues/1380) | CLOSED | feat(render-editor): prepare complete authored native scene document files |
| [#1465](https://github.com/barocss/barocss/issues/1465) | CLOSED | fix(render-editor): select native Surface bodies from Canvas clicks |
| [#1471](https://github.com/barocss/barocss/issues/1471) | CLOSED | feat(render-editor): edit native body position and scale in Inspector |
| [#1481](https://github.com/barocss/barocss/issues/1481) | CLOSED | feat(render-editor): duplicate selected native Surface bodies |
| [#1484](https://github.com/barocss/barocss/issues/1484) | CLOSED | feat(render-editor): remove native Surface bodies with scene history |
| [#1495](https://github.com/barocss/barocss/issues/1495) | CLOSED | feat(render-editor): add native Surfaces from original CAD source |
| [#1501](https://github.com/barocss/barocss/issues/1501) | CLOSED | feat(render-editor): make native Canvas the primary workbench |
| [#1506](https://github.com/barocss/barocss/issues/1506) | CLOSED | feat(render-editor): add focused Native viewport W E R and F shortcuts |
| [#1535](https://github.com/barocss/barocss/issues/1535) | CLOSED | feat(render-editor): choose Native origin or bounds-center transform pivot |
| [#1573](https://github.com/barocss/barocss/issues/1573) | CLOSED | fix(render-editor): qualify reliable arrow control and core editing workflow |
| [#1723](https://github.com/barocss/barocss/issues/1723) | CLOSED | fix(render-editor): hide projected axis handles that cannot be picked |
| [#1739](https://github.com/barocss/barocss/issues/1739) | CLOSED | fix(render-editor): show hovered gizmo axis over generic profile status |
| [#1893](https://github.com/barocss/barocss/issues/1893) | CLOSED | docs(render-editor): explain staged selected-body transform reset |
| [#1908](https://github.com/barocss/barocss/issues/1908) | CLOSED | docs(render-editor): explain accepted whole-asset CAD source export |
| [#1947](https://github.com/barocss/barocss/issues/1947) | CLOSED | feat(render-editor): focus selected Body editing through task commands |
| [#1950](https://github.com/barocss/barocss/issues/1950) | CLOSED | docs(render-editor): explain selected Body task editing and correction routes |
| [#1961](https://github.com/barocss/barocss/issues/1961) | CLOSED | fix(render-editor): recover when delayed Open confirmation blocks the file chooser |

### RS3 — Materials

| Issue | Snapshot state | Historical requirement/evidence |
|---|---|---|
| [#1049](https://github.com/barocss/barocss/issues/1049) | OPEN | feat(render-editor): edit qualified opaque materials uniforms light and camera |
| [#1402](https://github.com/barocss/barocss/issues/1402) | CLOSED | feat(render-editor): preflight authored native scene appearance through Viewer |
| [#1565](https://github.com/barocss/barocss/issues/1565) | OPEN | feat(render-editor): preview and cancel qualified Native material drafts |
| [#1577](https://github.com/barocss/barocss/issues/1577) | CLOSED | feat(render-editor): import and export selected Native Surface materials |
| [#1636](https://github.com/barocss/barocss/issues/1636) | CLOSED | feat(render-editor): edit body-bound scalar uniforms in the light workbench |
| [#1638](https://github.com/barocss/barocss/issues/1638) | CLOSED | docs(render-editor): explain body-bound scalar uniform authoring |
| [#1676](https://github.com/barocss/barocss/issues/1676) | CLOSED | feat(render-editor): import and export body materials in the Light workbench |
| [#1681](https://github.com/barocss/barocss/issues/1681) | CLOSED | docs(render-editor): explain Light workbench material Import and Export |
| [#1819](https://github.com/barocss/barocss/issues/1819) | CLOSED | test(render-editor): gate Native material Preview Cancel Apply on owned Host |
| [#1836](https://github.com/barocss/barocss/issues/1836) | CLOSED | test(render-editor): cover material preview atomic restore refusal and Cancel retry |
| [#1850](https://github.com/barocss/barocss/issues/1850) | CLOSED | test(render-editor): fence Material Preview after foreign owner or camera drift |
| [#1917](https://github.com/barocss/barocss/issues/1917) | CLOSED | feat(render-editor): copy accepted material between Light bodies |
| [#1920](https://github.com/barocss/barocss/issues/1920) | CLOSED | docs(render-editor): guide accepted material copies between bodies |

### RS4 — Lighting and staging

| Issue | Snapshot state | Historical requirement/evidence |
|---|---|---|
| [#1443](https://github.com/barocss/barocss/issues/1443) | CLOSED | feat(render-editor): connect native body gizmos to existing light and file flow |
| [#1445](https://github.com/barocss/barocss/issues/1445) | OPEN | feat(render-editor): add editable authored scene light objects |
| [#1582](https://github.com/barocss/barocss/issues/1582) | CLOSED | feat(render-editor): persist versioned native directional light scenes |
| [#1585](https://github.com/barocss/barocss/issues/1585) | CLOSED | feat(render-editor): add async directional-light transaction history |
| [#1616](https://github.com/barocss/barocss/issues/1616) | CLOSED | feat(render-editor): expose directional light authoring workbench |
| [#1618](https://github.com/barocss/barocss/issues/1618) | CLOSED | feat(render-editor): explicitly import legacy scenes into light workbench |
| [#1624](https://github.com/barocss/barocss/issues/1624) | CLOSED | feat(render-editor): author directional or point lights in one workbench |
| [#1628](https://github.com/barocss/barocss/issues/1628) | CLOSED | feat(render-editor): author scene camera in the light workbench |
| [#1630](https://github.com/barocss/barocss/issues/1630) | CLOSED | feat(render-editor): edit body position and scale in light workbench |
| [#1633](https://github.com/barocss/barocss/issues/1633) | CLOSED | docs(render-editor): document the native light authoring workbench |
| [#1646](https://github.com/barocss/barocss/issues/1646) | CLOSED | feat(render-editor): navigate the light workbench without editing scene camera |
| [#1648](https://github.com/barocss/barocss/issues/1648) | CLOSED | docs(render-editor): explain local Light workbench navigation |
| [#1650](https://github.com/barocss/barocss/issues/1650) | CLOSED | feat(render-editor): frame accepted Light workbench bodies |
| [#1654](https://github.com/barocss/barocss/issues/1654) | CLOSED | feat(render-editor): select Light workbench bodies from Canvas clicks |
| [#1672](https://github.com/barocss/barocss/issues/1672) | CLOSED | docs(render-editor): explain qualified Canvas selection and owned light APIs |
| [#1693](https://github.com/barocss/barocss/issues/1693) | CLOSED | feat(render-editor): rotate Light scene bodies with degree controls |
| [#1705](https://github.com/barocss/barocss/issues/1705) | CLOSED | docs(render-editor): document Light body rotation controls |
| [#1734](https://github.com/barocss/barocss/issues/1734) | CLOSED | feat(render-editor): duplicate and remove bodies in Light workbench |
| [#1780](https://github.com/barocss/barocss/issues/1780) | CLOSED | feat(render-editor): qualify Native body duplicate/remove in Light document bridge |
| [#1789](https://github.com/barocss/barocss/issues/1789) | CLOSED | docs(render-editor): explain Light body Duplicate and Remove |
| [#1797](https://github.com/barocss/barocss/issues/1797) | CLOSED | test(render-editor): run existing Light workbench React flow in CI |
| [#1809](https://github.com/barocss/barocss/issues/1809) | CLOSED | feat(render-editor): add original Surface files to Light workbench |
| [#1852](https://github.com/barocss/barocss/issues/1852) | CLOSED | docs(render-editor): guide Light original-Surface file addition |
| [#1868](https://github.com/barocss/barocss/issues/1868) | CLOSED | feat(render-editor): duplicate selected authored light in Light workbench |
| [#1881](https://github.com/barocss/barocss/issues/1881) | CLOSED | feat(render-editor): stage selected body transform reset in Light workbench |
| [#1882](https://github.com/barocss/barocss/issues/1882) | CLOSED | feat(render-editor): toggle selected authored light enabled state |
| [#1901](https://github.com/barocss/barocss/issues/1901) | CLOSED | feat(render-editor): export selected original asset source from Light workbench |
| [#1927](https://github.com/barocss/barocss/issues/1927) | CLOSED | feat(render-editor): edit and save Light scene titles |
| [#1944](https://github.com/barocss/barocss/issues/1944) | CLOSED | feat(render-editor): focus the Light workspace on the active scene target |

### RS5 — Camera and composition

| Issue | Snapshot state | Historical requirement/evidence |
|---|---|---|
| [#1163](https://github.com/barocss/barocss/issues/1163) | CLOSED | fix(render-editor): protect applied unsaved scenes before navigation |
| [#1169](https://github.com/barocss/barocss/issues/1169) | CLOSED | feat(render-editor): orbit pan and zoom the applied mixed camera |
| [#1228](https://github.com/barocss/barocss/issues/1228) | CLOSED | feat(render-editor): navigate GPU scene cameras by drag pan and zoom |
| [#1290](https://github.com/barocss/barocss/issues/1290) | CLOSED | feat(render-editor): adopt a studio layout and local viewport camera workflow |
| [#1323](https://github.com/barocss/barocss/issues/1323) | CLOSED | feat(render-editor): frame all and selected Source1 objects in the local viewport |
| [#1477](https://github.com/barocss/barocss/issues/1477) | CLOSED | fix(render-editor): keep native viewport navigation separate from scene camera |
| [#1531](https://github.com/barocss/barocss/issues/1531) | CLOSED | feat(render-editor): frame selected Native bodies and clarify gizmo pivot |
| [#1651](https://github.com/barocss/barocss/issues/1651) | CLOSED | docs(render-editor): explain accepted-body framing controls |
| [#1915](https://github.com/barocss/barocss/issues/1915) | CLOSED | feat(render-editor): focused viewport front/right/top camera shortcuts |

### RS8 — Reliability and historical test evidence

| Issue | Snapshot state | Historical requirement/evidence |
|---|---|---|
| [#1060](https://github.com/barocss/barocss/issues/1060) | CLOSED | fix(render-editor): dispose the lost viewport before context restoration |
| [#1747](https://github.com/barocss/barocss/issues/1747) | CLOSED | test(render-editor): run Native gizmo React flow in normal CI |
| [#1769](https://github.com/barocss/barocss/issues/1769) | CLOSED | test(render-editor): gate Native gizmo authored Save/Open/re-edit CPU flow |
| [#1872](https://github.com/barocss/barocss/issues/1872) | OPEN | ci: render-editor test run repeatedly terminated by GitHub runner |
| [#1924](https://github.com/barocss/barocss/issues/1924) | CLOSED | ci: diagnose recurring runner cancellation during Render Editor suite |
| [#1985](https://github.com/barocss/barocss/issues/1985) | CLOSED | fix(render-editor): clear tracked app lint blockers for required full CI |

## Wiki reading order and historical pages

1. [Rendering Studio roadmap](Rendering-Studio-Roadmap): current product sequence and exits.
2. [CAD connection plan](CAD-to-Rendering-Connection-Plan): actual input/source contract and blockers.
3. [Studio Execute operations](Studio-Execute-Operations): ownership and routing.
4. The topical pages below: historical requirement/evidence references. They are not new-app implementation guides. Preserve source/first-failure receipts and follow current product Issues for execution.

The old [Render Editor product roadmap](Render-Editor-Product-Roadmap) remains intact as history and links back here. No historical page, Issue evidence, CAD module or current CAD Studio workspace is deleted or reassigned.

### CAD geometry authoring — outside Rendering scope

- [Render Editor Applied Surface Point](Render-Editor-Applied-Surface-Point)
- [Render Editor Native Control Point Handles Plan](Render-Editor-Native-Control-Point-Handles-Plan)
- [Render Editor Native Control Point Plan](Render-Editor-Native-Control-Point-Plan)
- [Render Editor Native Pole Live Preview Plan](Render-Editor-Native-Pole-Live-Preview-Plan)
- [Render Editor Parametric Primitives V3](Render-Editor-Parametric-Primitives-V3)

### Later scope decisions — motion and behavior

- [Render Editor Source Animation](Render-Editor-Source-Animation)

### RS1 / RS7 — Source and file contracts

- [Render Editor Native Source Import](Render-Editor-Native-Source-Import)

### RS2 / RS7 — Scene authoring, workspace and files

- [Render Editor Applied Unsaved Scene](Render-Editor-Applied-Unsaved-Scene)
- [Render Editor Authored Mesh Consumer](Render-Editor-Authored-Mesh-Consumer)
- [Render Editor Axis Interaction](Render-Editor-Axis-Interaction)
- [Render Editor Canvas Selection](Render-Editor-Canvas-Selection)
- [Render Editor Direct Gizmos](Render-Editor-Direct-Gizmos)
- [Render Editor Interaction Composition Audit](Render-Editor-Interaction-Composition-Audit)
- [Render Editor Mixed Object Inspector](Render-Editor-Mixed-Object-Inspector)
- [Render Editor Mixed Scene Duplicate](Render-Editor-Mixed-Scene-Duplicate)
- [Render Editor Mixed Scene Title](Render-Editor-Mixed-Scene-Title)
- [Render Editor Native Body Duplicate Plan](Render-Editor-Native-Body-Duplicate-Plan)
- [Render Editor Native Body Gizmos 1443](Render-Editor-Native-Body-Gizmos-1443)
- [Render Editor Native Body Remove Plan](Render-Editor-Native-Body-Remove-Plan)
- [Render Editor Native Body Selection Plan](Render-Editor-Native-Body-Selection-Plan)
- [Render Editor Native Canvas Scene](Render-Editor-Native-Canvas-Scene)
- [Render Editor Native Local Viewport Plan](Render-Editor-Native-Local-Viewport-Plan)
- [Render Editor Native Pivot Choice Plan](Render-Editor-Native-Pivot-Choice-Plan)
- [Render Editor Native Scene Document](Render-Editor-Native-Scene-Document)
- [Render Editor Native Surface Add Plan](Render-Editor-Native-Surface-Add-Plan)
- [Render Editor Native Transform Inspector Plan](Render-Editor-Native-Transform-Inspector-Plan)
- [Render Editor Native Workbench Plan](Render-Editor-Native-Workbench-Plan)
- [Render Editor Object Duplicate Plan](Render-Editor-Object-Duplicate-Plan)
- [Render Editor Object Duplicate](Render-Editor-Object-Duplicate)
- [Render Editor Parametric Object Commands](Render-Editor-Parametric-Object-Commands)
- [Render Editor Parametric Scene Document](Render-Editor-Parametric-Scene-Document)
- [Render Editor Primitive Scene V1](Render-Editor-Primitive-Scene-V1)
- [Render Editor Primitive Scene V2](Render-Editor-Primitive-Scene-V2)
- [Render Editor Product Roadmap](Render-Editor-Product-Roadmap)
- [Render Editor Professional Workbench](Render-Editor-Professional-Workbench)
- [Render Editor Scene Object Tools](Render-Editor-Scene-Object-Tools)
- [Render Editor Scene Transform Gizmos](Render-Editor-Scene-Transform-Gizmos)
- [Render Editor Source Studio](Render-Editor-Source-Studio)
- [Render Editor Sphere Properties](Render-Editor-Sphere-Properties)
- [Render Editor Surface Display Position](Render-Editor-Surface-Display-Position)

### RS3 — Materials

- [Render Editor Material Authoring](Render-Editor-Material-Authoring)
- [Render Editor Material Language Consumer Plan](Render-Editor-Material-Language-Consumer-Plan)
- [Render Editor Native Appearance Preflight](Render-Editor-Native-Appearance-Preflight)
- [Render Editor Native Material Preview Plan](Render-Editor-Native-Material-Preview-Plan)
- [Render Editor Native Material Transfer Closure 2026 10 14](Render-Editor-Native-Material-Transfer-Closure-2026-10-14)

### RS4 — Lighting and staging

- [Render Editor Authored Light Objects Plan](Render-Editor-Authored-Light-Objects-Plan)

### RS5 — Camera and composition

- [Render Editor Mixed Camera Navigation](Render-Editor-Mixed-Camera-Navigation)
- [Render Editor Native Selected Framing Plan](Render-Editor-Native-Selected-Framing-Plan)
- [Render Editor Native Viewport Shortcuts Plan](Render-Editor-Native-Viewport-Shortcuts-Plan)
- [Render Editor Source Camera Navigation](Render-Editor-Source-Camera-Navigation)
- [Render Editor Source Framing Plan](Render-Editor-Source-Framing-Plan)


## Current leaf admission — ordered6

**Earlier completed: [#2125 built-in material presets](https://github.com/barocss/barocss/issues/2125),ordered6,native bounded.** Final product code `34a6b1e4dbece31d73a70a42c6d5338c35f3be68`,driver `b1377a3e233907f86fba1d99dfdb0fbedcf35a90`,evidence `7183aa2a98aebcb043c3d8128ac399eb29426a84`. Four values seed only current v6 draft;actual pixels/history/Cancel/files/PNG and guards pass. F09/RS3 remains partial;next is ordered7 engine-support/scope review. No parallel card.

## Current active ordered7

**Earlier completed leaf: [#2128 finite ground and one directional shadow](https://github.com/barocss/barocss/issues/2128),ordered7,native bounded complete.** Product/driver `f856801fdcd9758d0cb24949443eda82e6eb825e`,actual fixtures `1f7d30a117147589c2a732dbe87b32e0c1eb3eb2`,evidence `19eff6ec1ace550bcaf600f97db55fe4f13ff678`. Full v7/file/pixel/tool/recovery/HiDPI proof is recorded above. Prior [dependency admission](https://github.com/barocss/barocss/issues/2128#issuecomment-6233789071) remains historical. No active parallel card;next scope review remains to be agreed. #2123 is now native bounded complete above;#2107/#2097 keep owners/gates.

## Source-report leaf after ordered1–7

**Earlier completed leaf: [#2123 source provenance and candidate diagnostics](https://github.com/barocss/barocss/issues/2123),native bounded.** Code/driver `2a38a42bdfd3146952316d97a7ad10189daf4627`,actual fixtures `ea636766db5197b2c5fe546c004a1ea53e4169d2`,evidence `71eac4700aeedfb32522d38b4bb6a22a15f87421`. Original READY scope remains in the Issue;actual v6/v7 identity/refusal/stale/modal/refresh/files/PNG/HiDPI proof is recorded above. F01/F16/RS1 remain partial beyond reporting. No new active parallel card;#2097/#2107 and Integration/release keep owners/gates.

## Next admitted output leaf

**Earlier completed leaf: [#2129 PNG presets/aspect lock](https://github.com/barocss/barocss/issues/2129).** Native proof and exact pins are above. The following#2130 is now bounded complete above.

## Current horizontal inspection leaf

**Earlier completed leaf: [#2130 horizontal inspection](https://github.com/barocss/barocss/issues/2130).** Exact native proof is above. The next feature requires a fresh existing-Issue/source/scope review;no parallel feature is active.

## Retained-source removal leaf

**Earlier completed leaf [#2132](https://github.com/barocss/barocss/issues/2132) is native bounded complete.** Selected placement identity reset/Cancel/UndoRedo/no-op and actual matrix/pixel/file/lifetime proof are recorded above. F05/RS2 and the product remain partial. The next serial task requires a fresh existing-Issue/source/scope review;no parallel latercard,Integration adoption or release is activated.

## Selected placement reset admission

**Historical ready scope (superseded by the #2132 completion above): [#2132 reset one selected placement](https://github.com/barocss/barocss/issues/2132),priority10,sole Rendering Execute.** Current parent `26190a89bdf72a2e6c37521653b8058553064216`;#2131 boundedcomplete product `ef2e5e016e45f2b97be70cd7f9f37c004bdf3e95`,actual17files `40b19b2e0e9014d188dd91ea62445f0817001d47`,evidence `0c450e9df8a90c6c55324e9a2f18cf57c38be66d`. Planner independently verified17downloadhashes. Existing #2132 follows the remaining RS2/F05 reset requirement,not a newcard. Confirmed exact visible instance resets only position[0,0,0],Euler[0,0,0],uniformscale1 through existing project/history;sourcegeometry/IDs/siblings/material/shots/v7stage remain exact. Alreadyidentityincluding signedzero is no-op without snapshot normalization/redo/checkpoint change. This is source-relative placement identity,no model centering/implicitFit/camerareset. At this earlier scope checkpoint, actual matrix/pixels/picks/Cancel/UndoRedo/files/freshOpen/re-edit/remaining-sourcev6/stagedv7/checkpoint/HiDPI/guard proof was pending; the completed receipt above supersedes this readiness state. Newer-dialog/stale authority and inheritedViewportWIP qualification boundaries remain. No parallelfutureleaf,codec/engine/CAD/shared adoption or releaseclaim.

## Portable single-material transfer leaf

**Historical ready scope (superseded by the #2133 completion above): [#2133 portable opaque material values](https://github.com/barocss/barocss/issues/2133),priority10,sole Rendering Execute.** #2132 boundedcomplete product `e36963a889d1e17b00b053f9da90e8c66ae71eb5`,actual14files `5850c5eca46cf9c7840567f58d67a86021535f4e`,evidence `ce09c8ec9689aade8cc43a7c86009ff8e7da98fc`,currentparent `eeafde3846a9d47f063923a9993f0bb0c502d985`;Planner independently verified14downloadhashes. Existing F09/RS3 explicitly leaves portable import/export;#2115/#2125 only provide Copy/Paste/built-in presets. #2133 exports one accepted color/roughness/metallic value file (strict private material-filev1,≤4KiB) and imports into another exact v6/v7 target's existing draft,with explicit Preview/Cancel/Apply. No automatic apply,shared materialidentity,library platform or scene codec change. At that earlier readiness checkpoint, cross-project file/download/freshOpen/pixel/history/HiDPI/cancel/stale/newer-modal/GPU proof was pending; the completed receipt above supersedes it. Preserve inheritedViewportWIP/archivequalification and original failures;no engine/CAD/shared adoption or releaseclaim. No parallel implementation; the top table selects the AO contract next.
