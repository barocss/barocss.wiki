# Canvas2D: export linear path fills to native SVG

Tracked candidate: [#1386](https://github.com/barocss/barocss/issues/1386). Planned; owner freezes exact contract before code and selects ready order.

## Actual gap and scope

Planned child of #664/#660, related completed #965 and #985. At inspected Integration472429d3 the renderer supports two-stop linear fills, but exportSceneSVG rejects all gradient fills. #985 is CLOSED for its actual solid group/path subset; preserve that receipt. The module roadmap already names the missing paint export proposal; all-state searches found no matching executable leaf.

Add an explicit new export profile or separate named API, owner-frozen before code. Preserve current legacy exporter/importer behavior. Initial linear path fills use two opaque endpoint colors on the existing 8-bit RGB grid. Local logical-pixel endpoints map to SVG linearGradient with gradientUnits=userSpaceOnUse and spreadMethod=pad. Define explicit color-interpolation matching the actual renderer transfer and retain original fill rule. Gradient transforms compose with the referencing path's current local transform. These are proposed mapping requirements based on [SVG2 paint servers](https://www.w3.org/TR/SVG2/pservers.html#LinearGradients), not a current native SVG compatibility result.

Keep the actual supported Scene29 group/path subset, source IDs, commands, layer order, positive transforms and original scene data. Freeze inherited alpha/visibility semantics against the real renderer; unsupported compositing must refuse instead of claiming equivalent isolated-group opacity. No radial/multi-stop paints, images, masks, patterns, external resources or scene-version widening by assertion. Existing unsupported paint/stroke/hit/pivot diagnostics remain truthful.

## Data and output contract

A new export request/profile explicitly distinguishes native browser-readable SVG from the old solid-only importer round-trip profile. The unchanged importer accepts solids only: no gradient round-trip is claimed and no importer needs to change in this leaf.

Own-copy and validate complete source scene before export; do not mutate or flatten away original gradient intent. Preserve original sourceIdMap, and use deterministic collision-free internal gradient IDs that cannot collide with context/node IDs. Escape/validate all identifiers under the actual existing policy; local url(#id) references only. Freeze unique definition count, maximum output UTF8/code units, arrays/depth and work budget before code. Reject an unsupported scene atomically with complete diagnostics and unchanged accepted scene/frame; no partial successful SVG.

Canvas owns narrow svg-export/types/README/docs and one consumer export example. Reuse native paint/tree/geometry validators, actual path command export and existing host/file controls. No renderer kernel, font engine, image utility or shared/root/lock change. Primary combines public exports/final gates; helpers own disjoint mapping and example/flow files. Integration alone adopts.

## One actual flow

Create and edit a native two-stop linear-filled path with a nontrivial positive transform and a second unrelated path. Export and actually Download the SVG. Freshly reopen those exact bytes for native browser SVG display; compare declared selected interior colors and geometry against the Canvas renderer under a frozen view/size/background/transfer and explicit predeclared tolerance. Keep edge antialiasing/device/browser differences outside that local claim. Verify source IDs/order/definitions/local endpoint mapping and absence of external loads.

A real radial/unsupported paint refusal retains authored tree/accepted display and corrective draft. Save/Open the original Canvas document independently to prove gradient intent survives; this is not re-import of the exported SVG. One affected build, actual public source/emitted export and short browser/file flow with original failures/clean native SHA. General SVG import/round-trip, transparency/color management, font/device/performance/packed campaigns and publication remain separate.
