# Canvas2D Module Plan

## Assigned own library

Owner explicitly assigned [664](https://github.com/barocss/barocss/issues/664) to Execute Canvas2D. Product @barocss/canvas2d is a publicindependentretained2D library; onlynewpackage andexamples/canvas2d-scene owned. Status: active task/setup, publicAPI/implementation/build/browserproof stillpending. Base16dd7c goalheaders/publiccore preserved, GPUsole root/integrator. Use ownGPU2Dcode, externalPixi/Figma designreferences only.

## Proposed contract (not a shipped API)

createCanvas2D(canvas,opts), updateScene, setView, resize, hitTest, render, dispose. Scenev0 context/nodeidentity, groups/frames/rectangles/lines, transforms, painterorder andboundedrectangularclipping. Unitslogicalpx, xright/ydown, explicitpan/zoom/DPR. NotCADmm/Surfaceidentity; no implicitnativeframe orMotion mapping. Own specializedWebGL2 drawlayer permitted; sharedGPU infrastructure onlythroughGPU-owned publicproposal.

Initialbounds256nodes/depth16/16384geometryvertices, finitecoords±1e6logicalpx, RGBA0..1, positive linewidth<=1000, zoom.05..64/DPR.5..4, backingpixels<=16million/actualGLlimits. Worker freezes exactschema/ID/order/transform/color/clip/allocator/errorrules beforecode. Unsupportedclip transforms refuse; hit test respectsactualnode/clip/painterrules. Invalidcandidate retainsacceptedscene/view/frame wherecontextavailable. DisposeonlyownedGPUresources/listeners, idempotent.

## Usable reference prototype

2frames withcoloredrectangles/finitebutt-caplines; actualpanzoom/selection/drag/layer/clipping/sceneSaveOpen. PublicretainedsceneAPI consumesdata, referenceapp ownsinteractionUI. Onecanvas, actualstate/pixels/IDs/knownhit observations, isolatedhost; oneaffectedbuild+shortrealAPI/browser/fileflow. ExistingCAD/Motion/Loader/userhosts untouched.

## Tracked extensions

Text shaping/editing/fonts, arbitraryvectorcurves/clipmasks, images, color-managedoutput/effects, editor-core/UndoRedo/snap/design-document/component/collaboration remainplanned664linkedchildren. A basiccanvasprototype doesnotproveFigma/Pixi/hardwareparity. [Familybacklog](3D-Library-Backlog) · [Specification](3D-Library-Specification).

Allwork actualGitHubIssues; nativeimplementation/integration/npmpublication separate. Broadercampaignsdeferred; noactualregistry/publication/releasechange.

