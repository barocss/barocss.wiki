# Applied native Surface point

Issue: [#1143](https://github.com/barocss/barocss/issues/1143). [Native receipt](https://github.com/barocss/barocss/issues/1143#issuecomment-6093370643).

Status: **merged; integration validation pending**. Exact availability: `b097ba52ab6c27e6698816c8949c86dd0a9f4540`. Native receipts and first failures remain unchanged.

## User workflow

Choose the Surface row. Open Source point. Enter U and V within the shown native ranges. Select Inspect point to read original X, Y and Z in millimeters. The result names the applied original model and Surface. Controls and results use the existing Surface Inspector, with one collapsed section. Help → Source point explains the query scope and returns focus to Help.

The query reads the applied original Surface. Pending source, Surface selection and Position edits stay drafts. Apply checks and updates the whole preview. Apply, Undo, Open and other accepted document changes clear the previous result. The query does not add a marker, select pixels or edit geometry.

Raw U/V and results stay local. Invalid local query text disables Inspect only. It does not create document changes or block Apply/File commands. Existing invalid source, camera and Position drafts still require correction. Hide/show and Help keep same-context local fields and results. New original document/ref/domain contexts show their real midpoint defaults, with no previous result. Parameters are not clamped or silently converted from empty text to zero.

## Authority and API

`queryRenderMixedSurfacePoint(document:unknown,u:number,v:number):RenderMixedSurfacePointResult` is an additive root export. It runs actual complete `prepareRenderMixedDocument`, resolves the original selected Source0 Surface, and calls public CAD `surfaceDomain` and `evaluateSurface`. It returns copied, deeply frozen original mm coordinates, native U/V/domain, model/Surface IDs, and declared current document/asset association. Revisions describe this input association; they do not certify historical content.

Original source is the authority for poles, rational weights, knots, native IDs and unshown objects. U/V and weights have no unit. The existing native evaluation uses Float64. GPU display geometry remains sampled and approximate. A source point is not a pixel or precision certificate. The query changes no authored source/ref/dirty/history/camera/display/viewport/file data. Actual qualification and evaluation causes remain available on errors. No duplicate math kernel, AST writer, inverse camera picking, geometry mutation or engine extension is added.

The reusable panel derives the current domain from the actual accepted prepared CAD Surface. The public query still requalifies the complete original document. Both session and presentation disposal disable the controls in source; this branch does not add a disposal browser acceptance claim.

## Desktop scope

The minimum supported workspace is **1000 × 760 CSS pixels**. At this size, the right Inspector scrolls. Source Apply, topbar Open/Save and footer Applied/Draft state remain reachable. The native flow observed normal point output, invalid U input, draft/applied reference separation and a real hidden-position file refusal at this size. Existing smaller CSS rules do not establish mobile acceptance. There is no size-blocking overlay.

## Immutable native result

| Item | Evidence |
| --- | --- |
| Frozen parent | `716e84428bd0f5145b6c6aac9c0a63254b14a5fa` |
| Clean child | `c776e14e7f81fec43330389c720eb5d126202bfd` |
| Native commits / paths | Two easylogic commits; nine owned package/app paths |
| Branch | `codex/render-editor-surface-point-1143` |
| Worktree | `/Users/user/.codex/worktrees/render-editor-surface-point-1143/barocss` |
| Package / app builds | Both passed at `6bdde6c2`; all product blobs match final child; only the flow changed |
| Actual final flow | Passed at clean `c776e14e`; source inputs208, own dist inputs0; actual Chrome/WebGL2/native picker/download/fresh Open |
| Native oracle | Genuine weighted degree1 two-Surface + Curve source; endpoints, center `[6,2.2,14]`, interior `[-2.5,7.333333333333333,14]` matched independent rational formula |
| Refusals | Eight actual input/domain/source/ref qualification cases; copied/frozen DTO |
| Inspection isolation | Accepted source/revision, pixels, Undo/Redo and real downloaded bytes unchanged |
| Draft distinction | Pending native front Z24 and rear selection still queried applied front Z14; Apply16 rear Z-8; Undo17 front with old result cleared |
| Existing guard | Hidden raw Position `-` refused real file Apply, no download; Cancel/Dismiss/correction preserved the draft |
| Real files |1825-byte original / inspection-only byte equality / Save17 / fresh picker Open17 / display re-edit Apply18 / Save1825 |
| Cold authority | Complete original source/F64 model/weights/knots/native IDs/stored Curve signed zero and asset revision1 preserved |
| Local state | Fresh Open did not restore the query; same-ref display Apply cleared its old result; source point stayed `[6,2.2,14]` mm |
| Manifest | `/Users/user/.barocss-ai/v3/render-editor-1143/handoff-c776e14e.json` |
| Manifest SHA256 | `82f80fa6aea37196348fdff58ff6de77d6a78d63bff6120eb18b5b42130bd8d3` |

The first CPU flow failed its error-type assertion before Chrome started. It expected RangeError, but actual CAD basis throws Error with `Parameter is outside the knot domain`. The assertion now checks the actual cause. The first failed receipt and final passed receipt are both retained. This repair changes the flow only. Both first build runs passed.

Evidence directory: `/Users/user/.barocss-ai/v3/render-editor-1143/evidence/`. Final receipt: `native-cause-flow/surface-point-flow.json`. First receipt: `first-native-flow/surface-point-flow.json`. Rerun with installed Node22 and the existing `PLAYWRIGHT_CLI_PATH`: `node apps/render-editor/surface-point-flow.mjs --output <new-directory>`. The bounded flow owns and cleans port52059. It downloads no dependencies.

## Adoption and limits

The frozen parent predates Title1136 merge `0013d25d`. Title is not a code dependency. Its completed retained scene file is evidence input only. Sole Integration receives this exact immutable delta once; preserve both Title and Source point Help/menu/manual changes during conflict resolution. Do not copy or reapply the Title native range. Restored1130 preview52055 and nativeTitle preview52057 remain separate.

The existing mixed profile still admits one Sphere and one selected native Surface. Broader native composition, Curve display, materials, physics, display poses, geometry authoring and picking remain separate Issues and profiles. No integrated UI/file/recovery, compiled-reader, packed-consumer, device, mobile, global geometry or publication acceptance follows from this native result.
