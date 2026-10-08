# Canvas2D product specification

Revision: 2026-10-08. Owner: Execute Canvas2D. This page is the current product contract and requirement map. [Earlier planning snapshot](Canvas2D-Planning-History-2026-10-08) is retained as history; its old status and candidate order are not current. [Module status](Canvas2D-Module-Plan) records exact delivery evidence. The [3D library family goal](https://github.com/barocss/barocss/issues/660) is the umbrella, not an executable Canvas2D feature card.

## 1. Product decision

`@barocss/canvas2d` is an independently consumable, retained 2D scene renderer for design-tool hosts. The host supplies a versioned scene and decoded assets, draws it on its canvas, and uses semantic node IDs for visible-object selection. The renderer owns WebGL2 draw state and copied accepted data. The host owns editing commands, files, accessibility controls, font shaping, and document history. This division lets a design editor use the library without treating a demo as the product API.

The first target consumer is the repository's `examples/canvas2d-scene` application. A second consumer must be able to import compiled JS and types, register assets, restore a scene, render, and hit-test without importing the example. A future host document layer must save both the scene and its asset bytes so that cold Open works. A scene JSON file alone is insufficient for images or glyphs.

This is a prototype contract. It does not promise Figma parity, HTML Canvas 2D API compatibility, platform text shaping, SVG completeness, color-managed output, CAD geometry, multi-user editing, a frame-rate target, or npm publication. Browser and device support is stated only by actual receipts.

### Representative user flows

1. A host registers RGBA8 assets, validates a versioned scene, renders it, and selects the top visible node by ID. An invalid candidate leaves the accepted scene and existing frame intact.
2. A host changes the authored scene through an explicit command transaction. Selection, drag, resize, rotation, snapping, undo/redo, keyboard access, and file controls stay outside the renderer.
3. A host saves a document bundle with scene JSON and referenced asset bytes. A fresh host opens the bundle, checks versions and hashes, registers assets, then admits the scene. Missing or incompatible data is reported without a partial document replacement.
4. Optional import/export adapters translate only declared subsets. They report unsupported semantics; they never use a browser SVG or third-party renderer as a silent fallback.

## 2. Current support and evidence snapshot

Snapshot at 2026-10-08; Issue state and local integration can change after this revision. A native commit is not a merged consumer, and a locally integrated package is not a published release.

| Issue | Capability | Delivery stage at snapshot | Evidence |
|---|---|---|---|
| [#664](https://github.com/barocss/barocss/issues/664) | Retained v0 scene, WebGL2 draw/hit, pan/zoom, JSON example | Closed; locally integrated as `0f59fb8d` | Exact API, browser and file receipts in the Issue |
| [#669](https://github.com/barocss/barocss/issues/669) | v1 M/L/Q/C/Z adaptive stroke paths | Closed; locally integrated as `31019361` | Native and merged-head receipts in the Issue |
| [#678](https://github.com/barocss/barocss/issues/678) | v2 even-odd filled paths, hole-aware hit, stencil capability | Closed; locally integrated through `18b6f526` / `b21b65b3` | Native browser and merged-head receipts in the Issue |
| [#684](https://github.com/barocss/barocss/issues/684) | v3 owned RGBA8 images and textures | Closed; locally integrated through `18abd9ff` / `66a1073f` | Native browser/resource and merged-head receipts in the Issue |
| [#691](https://github.com/barocss/barocss/issues/691) | v4 semantic glyph runs using owned RGBA atlases | Closed; native `b4018264`, locally integrated through `ee8ddc42` / `19ccd074` | Native Chromium and merged-head receipts in the Issue |
| [#702](https://github.com/barocss/barocss/issues/702) | Host command history, preview, undo/redo and file-root behavior | Open; native `f35f46c6` complete; local integration pending | [Native command and browser receipt](https://github.com/barocss/barocss/issues/702#issuecomment-6055519505) |
| [#703](https://github.com/barocss/barocss/issues/703) | Host multi-selection, transforms, snap, keyboard and semantic object list | Open; native `3ac8511b` complete; integration after #702 pending | [Native interaction and browser receipt](https://github.com/barocss/barocss/issues/703#issuecomment-6055700875) |
| [#705](https://github.com/barocss/barocss/issues/705) | Versioned Scene and asset document bundle | Closed; locally integrated through task `74f6c0d9` / merge `52c14628` | [Native browser receipt](https://github.com/barocss/barocss/issues/705#issuecomment-6056002889) and [merged-head receipt](https://github.com/barocss/barocss/issues/705#issuecomment-6056207142) |
| [#706](https://github.com/barocss/barocss/issues/706) | Scene v5 bounded nonzero winding fill | Closed; locally integrated through task `36a230e2` / merge `3e001e7b` | [Merged-head receipt](https://github.com/barocss/barocss/issues/706#issuecomment-6055969964) |
| [#707](https://github.com/barocss/barocss/issues/707) | Bounded SVG-to-Scene v5 import | Open; native `10db615a` complete; local integration pending | [Native file and browser receipt](https://github.com/barocss/barocss/issues/707#issuecomment-6056197073) |

The package is configured for public access and produces JS and TypeScript declarations in affected local builds. No npm publication, general device matrix, color accuracy certification, or professional design-editor acceptance is evidenced.

## 3. Normative current renderer profile

### Public API and state

The public surface is `createCanvas2D(canvas, options)` returning a renderer with `updateScene`, `setView`, `resize`, `render`, `hitTest`, `getPathObservation`, `getFillObservation`, `getCapabilities`, `setImageAsset`, `getImageAsset`, `removeImageAsset`, and `dispose`. `parseSceneJSON` and `stringifySceneJSON` handle the bounded scene format. The source package README and declaration build define precise TypeScript signatures. No hidden clock, network fetch, DOM editor state, font parser, or CAD source mutation belongs to this API.

`updateScene`, `setView`, and `resize` validate and stage their candidate before replacing accepted state. The host calls `render` explicitly. Errors use `Canvas2DError.code`: `INVALID_SCENE`, `SCENE_LIMIT`, `INVALID_VIEW`, `INVALID_SIZE`, `WEBGL_UNAVAILABLE`, `CONTEXT_LOST`, `DISPOSED`, `SERIALIZATION`, `UNSUPPORTED_FEATURE`, `INVALID_ASSET`, `ASSET_LIMIT`, or `ASSET_IN_USE`. A bad scene, asset replacement, crop, view, or size does not become a partially accepted document. Context loss preserves CPU state but cannot render until restoration; disposal removes only owned GPU objects and listeners.

### Scene and coordinate contract

A scene is `{version,unit:'logical-px',contextId,nodes}` with exact plain data, unique stable ASCII node IDs, and no extra fields. v0 has groups, frames, rectangles, and lines. v1 adds stroked `path` M/L/Q/C/Z commands. v2 adds path `fill:{color,rule:'evenodd'}` and/or `stroke:{color,width}`. v3 adds `image` nodes referring to separately registered RGBA8 assets. v4 adds `glyphRun` nodes with authored semantic text, baseline, atlas ID, glyph source rectangles and UTF-16 scalar-boundary ranges. Each version preserves older admitted shapes; older versions refuse newer nodes. The v4 local integration receipt is in #691.

The locally integrated v5 extension in #706 adds `path.fill.rule:'nonzero'` while retaining v4 node shapes and v5 `evenodd`. Versions v2–v4 still refuse `nonzero`. A nonzero contour must be a closed simple ring with nonzero area after the accepted Float32 transform; up to eight strictly nested or disjoint contours are supported. Same-direction nested rings remain filled and opposite-direction rings make holes. Self-crossing, backtracking, touching and crossing contours return `UNSUPPORTED_FEATURE` before accepted state changes. GPU signed stencil coverage and CPU winding hit use the same Float32 contours. A context without enough stencil bits refuses admission. Native and merged-head Chromium observations cover interior pixels/hits, clip and invalid candidate retention; native observation also covers zoom/DPR and context restore. They do not establish arbitrary topology or device support.

Coordinates are logical pixels, x right and y down. Node transform is `parent × translate × rotate × scale`; view is `screen = pan + zoom × world`; DPR changes backing pixels. Siblings paint by layer then input order; hit testing reverses the paint order and samples visible alpha for image/glyph nodes. Frame clipping is axis-aligned and intersects inherited clips. Unsupported rotated frame clipping is refused. Source colors are straight RGBA channels in `[0,1]`; shader output is premultiplied source-over. ICC/P3/HDR and linear-light correctness are not certified.

Assets use a separate ID namespace and copied top-to-bottom RGBA8 bytes. The host decodes images and fonts. Scene JSON stores references, crop and glyph metadata, not pixel bytes. `setImageAsset` copies input; `getImageAsset` returns a copy; removing an asset referenced by the accepted scene fails. Glyph runs draw only host-positioned quads and retain text; the renderer does not shape, wrap, perform BiDi, manage IME, or compute a caret.

The native #705 document adapter defines `CanvasDocumentV1` as `{format:'barocss-canvas-document',version:1,scene,assets}`. `scene` is canonical Scene JSON as a string; `assets` contains only referenced image and glyph-atlas IDs, sorted by ID. Each exact entry has `{id,width,height,byteLength,sha256,pixelsBase64}` with lowercase SHA-256 of straight top-to-bottom RGBA8 bytes and standard padded base64. Limits are 16 assets, 32 MiB decoded bytes, 48 MiB UTF-8 file, and the Scene's 1 MiB limit. Full parse/hash validation precedes rendering on a fresh canvas; the host replaces its visible canvas only after staging succeeds. One v4 image+glyph file and Chromium Open/Save flow verified exact bytes, pixels, hits, and atomic corrupt-hash/missing-atlas refusal. This adapter is locally integrated; the merged-head Node file/API probe passed, and the native Chromium file flow is recorded separately. Scene JSON itself still contains references only.

The native #707 importer accepts an SVG namespace `Element` from a host XML parser and returns `{scene: SceneV5, diagnostics}`. Its fixed subset is one root with unitless integer logical-pixel `width`/`height`, finite `viewBox`, default centered meet or explicit `preserveAspectRatio="none"`; nested `g` and `path`; ordered translate, rotate in degrees and positive scale; explicit uppercase absolute M/L/Q/C/Z path data; local `#RRGGBB`/`none` paint, nonzero/evenodd fill and separate fill/stroke alpha. IDs are stable: valid SVG IDs are preserved and absent IDs are generated without collision. SVG sibling order maps to Scene layers; a transparent frame clips the viewport. The importer does not fetch resources or use the browser's SVG renderer. Unsupported elements, attributes, arcs, relative or implicit commands, CSS, inherited group paint, external references, filters, text, images, skew/matrix/pivot transforms, negative scale and object opacity other than 1 return a location-bearing `UNSUPPORTED_FEATURE`. Scene admission limits still apply. One Chromium file flow verified same-direction fill, opposite-direction hole, transformed curves, IDs, four pixel/hit samples, Save and cold reopen of the derived 2,246-byte Scene JSON. Three unsupported fixtures retained the prior visible canvas. This is native complete and awaits Integration; it does not promise general SVG compatibility or round-trip of omitted SVG metadata. [The native observation](https://github.com/barocss/barocss/issues/707#issuecomment-6056197073) gives exact samples and limits.

The prototype limits are 256 nodes, depth 16, 32 paths, 32 glyph runs, 64 glyphs per run, 512 UTF-16 units per run, 16,384 total draw/mask vertices, 1 MiB scene JSON, 16 assets and 32 MiB copied RGBA8 bytes, asset dimensions at most 4096 and the actual GL limit, 16 million backing pixels, and the bounds in the package README. These are admission limits, not product scale targets. Authored path flattening and hit testing use accepted Float32 display geometry; they are not exact CAD predicates.

A Canvas node ID is a Canvas identity, not a CAD Curve/Face/Edge ID. Any CAD projection adapter must keep native source IDs, original parameters, declared frame/unit conversion, and approximation status outside the Canvas scene. Editing a display path does not modify native CAD geometry.

## 4. Requirement and Issue map

The status column describes capability coverage at this snapshot, not Issue closure. Each planned card must freeze its own exact input/output examples, compatibility, refusal policy, and one affected build plus short actual consumer before implementation.

| Requirement | User-visible result and acceptance boundary | Owner / dependency | Status / Issue |
|---|---|---|---|
| C2D-01 retained display | Strict scene, stable IDs, paint/hit/clip, explicit lifecycle and JSON | Canvas2D; WebGL2 | Prototype integrated [#664](https://github.com/barocss/barocss/issues/664) |
| C2D-02 vector stroke/fill | Authored curves; even-odd closed fills and holes with observed pixels/hits | Canvas2D; C2D-01 | Prototype integrated [#669](https://github.com/barocss/barocss/issues/669), [#678](https://github.com/barocss/barocss/issues/678) |
| C2D-03 image resources | Host-owned decoded bytes, crop/filter/alpha, cold-registry refusal, restore/dispose | Canvas2D; C2D-01 | Prototype integrated [#684](https://github.com/barocss/barocss/issues/684) |
| C2D-04 text presentation | Semantic text plus host-shaped atlas quads, visible hits and cold-registry refusal | Canvas2D; C2D-03 | Prototype integrated [#691](https://github.com/barocss/barocss/issues/691) |
| C2D-05 command transactions | Host scene commands, atomic rejected edit, undo/redo and stable ID retention | Canvas2D example host; C2D-01–03 | Native complete, integration pending [#702](https://github.com/barocss/barocss/issues/702) |
| C2D-06 interaction/accessibility | Multi-selection, drag/resize/rotate, explicit snap, keyboard and semantic DOM object list | Canvas2D example host; C2D-05 | Native complete, integration pending [#703](https://github.com/barocss/barocss/issues/703) |
| C2D-07 text editing adapter | Host caret/selection/IME/shaping boundary with semantic text and atlas regeneration | Host adapter; C2D-04/05 | Open [#704](https://github.com/barocss/barocss/issues/704) |
| C2D-08 durable document | Versioned scene+asset bundle, integrity check and atomic cold Open | Canvas2D owned adapter; C2D-03/04 | Prototype integrated [#705](https://github.com/barocss/barocss/issues/705) |
| C2D-09 nonzero fill | Nonzero winding draw/hit and old even-odd compatibility | Canvas2D core; C2D-02 | Prototype integrated [#706](https://github.com/barocss/barocss/issues/706) |
| C2D-10 bounded SVG import | Declared paths/fills/transforms/viewBox subset, IDs, unsupported-feature report | Canvas2D owned adapter; C2D-09 | Native complete, integration pending [#707](https://github.com/barocss/barocss/issues/707) |
| C2D-11 export | Explicit raster output and bounded vector subset with loss diagnostics | Canvas2D owned adapter; C2D-08/10 | Open [#708](https://github.com/barocss/barocss/issues/708) |
| C2D-12 vector Boolean | Supported 2D contour operations with topology/refusal/lineage contract | Canvas2D core; C2D-09 | Open [#709](https://github.com/barocss/barocss/issues/709) |
| C2D-13 scale/backends | Measured scene/upload/hit bottleneck and one targeted optimization | Canvas2D core; real C2D-05/08 consumer | Open [#710](https://github.com/barocss/barocss/issues/710) |

## 5. Delivery rules and open decisions

Priority: integrate C2D-05's completed native command slice, then integrate C2D-06's native host controls while C2D-08 is locally integrated. C2D-09 is locally integrated. C2D-10 is native complete on that prerequisite and awaits serial Integration adoption. Remaining work follows measured consumer needs and the dependencies above; issue numbers are not a forced implementation order. Each new feature has a frozen Issue before code. The current user request assigns Canvas2D specification and Issue creation to Execute Canvas2D; Planner receives the created Issue numbers for awareness.

Every Issue must state its owner and paths, prerequisite commit/API, scene/file version effects, units/identity, asset/resource ownership, accepted and rejected examples, explicit limits, old-version compatibility, and one actual build/consumer observation. An implementation report separates native commit, local integration, actual consumer evidence, full validation, and publication. A new prototype receipt does not certify older browsers, hardware, fonts, color, performance, or Figma parity.

Open product decisions stay with the corresponding Issue: future SVG subset expansion beyond C2D-10; vector export's representable subset (C2D-11); Boolean tolerance and ambiguous topology refusal (C2D-12); and performance targets after a real representative scene is measured (C2D-13). None of these is silently fixed by the current demo.
