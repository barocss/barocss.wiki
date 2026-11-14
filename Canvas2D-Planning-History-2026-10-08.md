# Canvas2D product specification and execution roadmap

Owner request: a reusable own GPU-backed2D canvas suitable for design-tool consumers, with an executable next Issue and coherent later roadmap. This is implementation guidance, not a claim that a Figma-class editor is complete. [Family660](https://github.com/barocss/barocss/issues/660), [execution queues](https://github.com/barocss/cad/wiki/3D-Library-Execution-Queues).

## 1. Current evidence and boundaries

| Category | Authoritative fact | Limit |
|---|---|---|
| Implemented | #664 retained own WebGL2 scene; #669 M/L/Q/C/Z adaptive strokes, file versions0/1 | No filled paths, images, text or genericSVG importer |
| Locally integrated | #669 nativee9959e42 -> task8eb23938 -> merge31019361; current owned Canvas tree inspected atb90b5aa0 | Public configured/dist JS+types; npm not published |
| Actually run | Current compiled build/v0-v1 file flow0/0; original native headed pixels/handle drag/clip/zoom/DPR/SaveOpen/resource proof retained in #669 | Current integration browser was not rerun; no device/Figma/color/performance parity |
| Inference/design | Filled paths are the next visual primitive; assets and interaction make the library useful to design applications | Inference from missing APIs/use cases, not a customer study or measured implementation |
| Planned | #678 fills/hit/capabilities; #684 image resources; later nonzero/SVG/text/interaction/Boolean/scalability | Future work stays under660/linked Issues and is not advertised as supported |

The current renderer owns its shaders/buffers/VAO/listeners and copies accepted scene data. The host owns DOM/canvas, pointer/keyboard, animation, files and application history. Geometry lives in logical pixels, X-right/Y-down; transform=parent*translate*rotate*scale; screen=pan+zoom*world; DPR changes backing pixels. Layers then input order determine paint; reverse order determines visible hit. Axis-aligned Frame clips intersect; rotated frame/ancestor clips refuse. RGB numbers are current shader channels, straight alpha input/premultiplied output with source-over; ICC/P3/HDR/linear-light correctness is not certified.

Current limits:256 nodes/depth16,32 paths,256 commands/path,1024 segments/path,16384 total vertices,1MiB JSON,16M backing pixels, authored/pan±1e6 and composed±1e9,scale.01..100,rotation±2pi,zoom.05..64,DPR.5..4 and actualGL limits. These are explicit prototype capacities, not the final professional design-canvas target.

## 2. Product structure and ownership

| Layer | Responsible module | Contract |
|---|---|---|
| Data/paint | Canvas2D | Versioned owned Scene, strict plain data, deterministic paint/hit/clip, serialization and resource registry |
| Rendering | Canvas2D specialized own WebGL2 passes | Flat vector/image/glyph primitives; no Pixi/Skia runtime or CAD packet fabrication. GPU shared capability is proposed to GPU if genuinely needed |
| Interaction/document | Host initially; future Interaction only when separately authorized | Selection/commands/undo/snapping/accessibility; does not become hidden state inside renderer |
| Import/export | Optional own bounded adapters | SVG or document assets translated to supported Scene; unsupported semantics refused, no browserSVG substitute renderer |
| Native3D/CAD bridge | Explicit host adapter using CAD/GPU/Viewer | Original mm/XYZ source remains authoritative; projection produces display nodes and qualified source bindings separately |
| Integration | Execute Integration | Serial original deltas/sharedrootlock; no module feature implementation |

A Canvas node ID is a Canvas/context identity, not a CAD Curve/Face/Edge ID. A projected sampled outline is not a certified native boundary. Any bridge must retain native model/geometry IDs, original parameters, declared projection/frame/mm-to-pixel conversion and approximation status separately. Editing a Canvas path does not silently regenerate nativeCAD. Native edits call the CAD API and publish a new explicit display snapshot.

## 3. Immediate stage: closed fills and holes — assigned #678

Use case: arbitrary closed icon/shape fills, cutouts and nested islands. SceneV2 adds PathV2 commands plus optional fill{rule:evenodd,color} and stroke{width,color}, at least one paint, explicit Z for all filled contours. Oldv0/v1/types remain supported. Same pixels/transform/layer/ownership as baseline. Strict JSON and existing negative-zero refusal continue.

Rendering design: own stencil-parity mask from accepted adaptive Float32 contour fans, one color cover then stroke. Check actual context stencil capability, never assume a requested context has usable bits; old scenes remain usable on existing no-stencil context and filled admission refuses explicitly. Correct stencil/color-mask resets and scissor intersections across paths are part of the contract. CPU parity hit uses the same accepted contours, transparent paint and clip/layer rules. getFillObservation returns copied counts/contours/flatness; getCapabilities states availability. Self-crossing parity is display semantics, not topology certification.

Dependencies:actual669 code, platform WebGL2; no GPU/CAD/third-party implementation dependency. Ownership:Canvas package/example. Limits:8 contours/path and old256commands/1024segments/32paths/16384 combined fan+cover+stroke vertices; oldJSON/backing/transform bounds. Atomic admission/view/resize, CPU scene retained across loss, ownedGPU disposal. No nonzero winding, Boolean,SVG or antialias/color portability claim.

Executable acceptance: affectedCanvas build, fill-probe.mjs, one isolated actual WebGL browser. Curved concave outer/hole/nested island, self-crossing fill, underlying color and clip; known pixels/hits, control drag, DPR/zoom, v0/v1/v2 SaveOpen, real no-stencil refusal and one budget/open-contour refusal retaining frame. Capture actual URL/pixels/console/resources. No broad baseline rerun. [Exact678 contract](https://github.com/barocss/barocss/issues/678).

## 4. Next stage: local image assets — preassigned #684

Use case:design composition with image/background/icon assets. Core takes copied decoded RGBA8 pixels, not URLs/DOM objects. SceneV3 references asset IDs with logical size,opacity,sampling and optionalpixel crop; v0-v2 stay intact. Host decoder/file picker is explicit; core does not fetch or download assets.

APIs:setImageAsset/getImageAsset/removeImageAsset with immutable copied input/output; stage replacement allocation before adoption, reject removal while referenced, missing/unsafe image/crop retains prior state. Pixel rows are X-right/Y-down; shader verifies orientation and premultiplied composition. Accepted UV/filter/alpha semantics also drive image hit. Each texture is owned, replaced/disposed safely and rebuilt from retained CPU data after restore.

Dependencies:clean native678 and existing texture-capable WebGL2, no new package. Limits:16 assets/32MiB total pixels,dim<=4096/actualMAX_TEXTURE_SIZE,oldnode/vertex/backing budgets. SceneJSON saves references only; a host-provided asset bundle is needed for cold restoration. Do not claim that SceneJSON contains image bytes. Exactresource/error/context-loss policy frozen in684claim.

Acceptance:one affectedbuild/compiledresource flow and actual asymmetrical2x2RGBA/checker browser; orientation/alpha/crop/rotation/clip/hit, caller-byte mutation independence, valid replacement/invalid retention, SceneJSON with provided registry, context/disposal. [Exact684 contract](https://github.com/barocss/barocss/issues/684).

## 5. Later phases, priority and executable completion conditions

These are planned work items under parent660, not currently implemented support. Canvas2D chooses the order and creates/defines necessary child Issues before implementation. Planner supplies candidates and maintains overall direction.

| Priority/phase | Use case and candidate public/data boundary | Render/hit/clip/save/resource contract | Prerequisite and small actual acceptance |
|---|---|---|---|
| P1 interaction/document | Host command controller:selection,multi-select,drag/resize/rotate,undo/redo and explicit snapping | Renderer stays stateless about editor history; immutable accepted Scene transactions, consistent clipping/visible hit; save authored scene/history separately | Corefill/image API; actualpointer+keyboard edit/undo/file reopen retaining IDs; oneinvalidtransaction keepsframe. Consider separateInteraction only with realreuse and ownerauthorization |
| P1 basic text presentation | GlyphRun nodes from explicit font/atlas/layout assets; baseline/advances/positions and semantic text separately | Own glyph draw/clip/hit with resource IDs; do not claim complex-script shaping from bitmap glyphs; asset bundle required | Imageresources; actual readable string/asymmetricbaseline/zoom, caret/selection host semantics. Font decoding/shaping/Unicode/BiDi/IME need their own bounded contracts; browser host shaping is declared adapter, not an own shaping claim |
| P2 nonzero fill andSVGsubset | Own nonzero winding then optionalSVG->Scene importer, explicitviewBox/userunits/transforms/IDs | Correct defaultSVG nonzero rule; unsupportedtags/filter/font/arc/transform semantics refuse. No SVG-as-renderer fallback or silentevenodd substitution | Measuredfillbackend; one realSVGsubset file withholes/transforms roundtrip and knownpixels/hit; no genericall-SVGclaim |
| P2 export/document assets | Versioned Scene+asset package and own boundedvector/raster export | Separate originalScene from renderedpixels; semanticIDs/assetlinks, durable coldOpen with actual files | Imagetextresource contracts; produce realbundle, reopen inclean host, knownpixels/IDs/bytes; OSdownload delivery separately observed |
| P3 vectorBoolean/detail | Own contour arrangements/intersections/union/intersection/difference and strokeoffsets | Exact supported2Dgeometry/uncertainty/refusal policies; sampled display is not automatically exactcurveBoolean. New nativepath result/lineage saved | Stablecontours/nonzero/sourceparam; one real concave/hole Boolean known topology and visible result; ambiguous/degenerate refused atomically. Never use CADBRep identity withoutbridge |
| P3 scalability/backends | Measured batches/spatialhit/dirtybounds/resourcepooling; optionalownGPUsharedkernel/OffscreenCanvas/WebGPU | Change onlyafter actualbottleneck; preserve paint/hit/file/lifetime semantics; actualbrowser/device supportmatrix | Functionalapps with realdataset; measuredframe/upload/memory and specificregressionrisk. No current60fps/thousands-of-nodes/hardwareparitypromise |

Keyboard access and semantic DOM state start in every reference app:focusable toolbar/filecontrols and a host object list with selection/name/status. The core returns semantic IDs/state needed by that adapter; pixels alone are not accessibility. Full screen-reader/IME/platform conformance is a later actual validation phase, not declared complete. Compatibility baseline is actually run Chromium/WebGL2 only when a receipt says so; otherbrowsers/backends/devices remain planned.

## 6. Common contract for every phase

- Version-awareownedScene and resource namespace; strictfields/budgets/getters/IDs, oldversions retained. Existingv0/v1 JSON duplicate-member behavior follows JSON.parse; do not advertise strictduplicate rejection without a separately implementedreader.
- updateScene/setView/resize stage beforeadoption; render is explicit; failedcandidate doesnotreplace prioraccepteddata/frame. Generated Float32/hit/raster approximations are documented.
- Resource ownership andlost/restored/disposed transitions explicit; no callerCanvas/listener/file/player/CAD source disposal. Only own GPUresources/listeners are removed.
- Exports/input commands anddependencyversion recorded beforecode. Implement -> one affectedbuild -> one short actualconsumer -> nextreadyIssue. Evidence labelsimplemented/integrated/actuallyused/fullyvalidated/npm separate.
- ALL concrete work/bugs/deeper validation tracked in678/684/660 or linkedchild. No fillerresearch, staticmock-onlycompletion, repeatedoldtests, broadpackaged/reader/parity/fullguards/campaigns/verify-local.py. No productpublication/release/newWork/schedule/model/supervisor approval follows from this design.

## 7. Platform evidence versus our design

Current source evidence is the integrated package's schema.ts/path.ts/renderer.ts/README and original#664/#669receipts. Platform reference: [Khronos WebGL2 specification](https://registry.khronos.org/webgl/specs/latest/2.0/) (editor draft; actualcontext parameters require inspection). Stencil parity/fan/CPUhit integration is our proposed algorithm and needs actual678pixel/capability evidence. No external project's geometry/render kernel is used.
