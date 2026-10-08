# Canvas2D module plan and current status

Revision: 2026-10-08. Read the [canonical product specification](Canvas2D-Product-Specification) for requirements, supported profiles, exclusions and the Issue map. The [earlier module-plan snapshot](Canvas2D-Module-Plan-History-2026-10-08) is retained for historical context; its old pending/proposed status is not current.

## Actual local state

The Canvas2D-specific Issues [#664](https://github.com/barocss/barocss/issues/664), [#669](https://github.com/barocss/barocss/issues/669), [#678](https://github.com/barocss/barocss/issues/678), [#684](https://github.com/barocss/barocss/issues/684), [#691](https://github.com/barocss/barocss/issues/691), [#705](https://github.com/barocss/barocss/issues/705) and [#706](https://github.com/barocss/barocss/issues/706) are closed and locally integrated in `develop`. Their exact native, merge, build, file and browser receipts remain in each Issue. The latest Canvas2D merge is `52c14628` (#705). This is an experimental prototype package with compiled JS and declarations. It has not been published to npm or accepted as a professional design editor.

The renderer currently supports versioned retained scenes through v5, rect/line/path vector drawing, even-odd and bounded nonzero fills, copied RGBA8 image assets, host-positioned glyph atlas runs, visible hit testing, axis-aligned frame clips, pan/zoom/DPR, strict JSON, and owned WebGL2 lifecycle. The locally integrated example provides basic pointer drag and Save/Open. Multi-selection and transform controls are implemented natively in the host example at `3ac8511b` but await serial integration. The durable document adapter is locally integrated through `52c14628`. The bounded SVG importer is implemented natively at `10db615a` and awaits serial integration. Font shaping, general SVG beyond the declared subset, Boolean, and a measured scale target remain planned.

Host command history is implemented natively at `f35f46c6` in [#702](https://github.com/barocss/barocss/issues/702), with a compiled probe and one Chromium interaction/file flow. Host multi-selection and controls are implemented natively at `3ac8511b` in [#703](https://github.com/barocss/barocss/issues/703), with a second probe and two Chromium passes. The v1 document adapter is implemented natively at `16b23180` in [#705](https://github.com/barocss/barocss/issues/705), with a real v4 image+glyph file and Chromium atomic Open/Save flow. The #702/#703 host work and native #707 SVG importer at `10db615a` await serial local Integration adoption, so they are not merged-head or published product claims. The #707 browser file flow saved and reopened derived Scene JSON after testing holes and transformed curves; unsupported arc, filter and external-use fixtures retained the prior canvas. Bounded v5 nonzero winding fill is locally integrated under #706.

## Ready and dependent work

| Requirement | Issue | Dependency and boundary |
|---|---|---|
| Host atomic commands and undo/redo | [#702](https://github.com/barocss/barocss/issues/702) | Native complete; serial integration pending; example host, renderer remains stateless |
| Host selection/transform/accessibility controls | [#703](https://github.com/barocss/barocss/issues/703) | Native complete at `3ac8511b`; integrate after #702; bounded example host |
| Text editing adapter | [#704](https://github.com/barocss/barocss/issues/704) | Needs #691 and #702; bounded host shaping policy |
| Scene and asset bundle | [#705](https://github.com/barocss/barocss/issues/705) | Closed; integrated `52c14628`; merged-head file/API probe and native Chromium file flow |
| Nonzero fill | [#706](https://github.com/barocss/barocss/issues/706) | Closed; integrated `3e001e7b`; bounded v5 winding contract |
| SVG subset importer | [#707](https://github.com/barocss/barocss/issues/707) | Native complete at `10db615a` on integrated #706; serial integration pending; unsupported semantics refuse |
| Raster/vector export | [#708](https://github.com/barocss/barocss/issues/708) | Needs #705/#707; derived output, source document retained |
| Simple polygon Boolean | [#709](https://github.com/barocss/barocss/issues/709) | Needs #706; not CAD B-Rep Boolean |
| Measured scaling optimization | [#710](https://github.com/barocss/barocss/issues/710) | Needs a real #702/#705 consumer and baseline measurement |

Issue numbers show prepared work, not a forced order. Execute Canvas2D selects a ready owned Issue, freezes its exact API/file and refusal policy in the claim, implements it, runs one affected build and short real consumer, then reports the native result. Execute Integration alone adopts original deltas into `develop` and reports the merged-head check. Execute Canvas2D directly maintains this Wiki specification and creates its own Issues under the user's latest instruction; Planner receives the Issue numbers and status for awareness.

Canvas2D owns `packages/barocss-canvas2d/**` and `examples/canvas2d-scene/**`. Shared root, lock, static product policy and serial integration stay with Execute Integration. No Issue here authorizes a new Work, unrelated module edit, npm publication, product push, PR, deployment or release.
