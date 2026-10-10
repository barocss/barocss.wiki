# Manual: browser-prepared Unicode Canvas2D labels

## Existing tracking and actual gap

Planned follow-up within Manual #1247; no new Issue or Work. Adopted and CLOSED Canvas #1355 exports `rasterizeBrowserText` with `textPolicy:'unicode-single-line'`. At observed Integration `0f4ae421`, the public package maps use src for workspace development and dist in publishConfig. The portal's older pinned 5f ASCII reference/runner remains a valid historical profile. It has no guide for this newer Unicode label capability.

Freeze one explicit newer Canvas source/native profile, exact public imports and guide/example app paths before code. Manual owns apps/library-docs only; no Canvas/core/renderer/font-system change. Preserve current procedural UV shader and all old examples/receipts. The owner selects its next ready guide.

## User-facing usage and actual limits

A browser host prepares its local fonts and calls the public helper. It returns copied RGBA and one whole-label layout in logical pixels. Input text is 1..128 UTF16 units with valid surrogate pairs and no controls/newlines. Font text<=256 characters, DPR1..4, raster<=1024x256 and<=1MiB. Confirm exact options/defaults/errors from the frozen public API before writing examples.

Explain semantic text versus copied label pixels. There is no per-grapheme caret, matched-face guarantee, remote font download, universal glyph coverage, shaping/IME/bidi or full design-tool text-engine claim. Font readiness alone does not prove every glyph exists. Native saved documents retain text/layout/pixels; Open does not restore font preparation/policy or rerasterize the label.

## One actual example and completion

Use ordinary public package imports in one bounded browser guide/example. Prepare `설계 圖面 A1` with a declared local font and show both semantic text and actual label. Malformed input preserves the accepted label and corrective draft. Reuse the docs UI/navigation; keep evidence/implementation explanations outside product controls.

One affected documentation build and guide/example navigation flow must show the real label and actual limits. Record exact source/profile/commit, actual errors and native/consumer/integration stages. Do not replay the old producer, perform a font/device/gallery campaign, change the old pinned 5f runner, or claim currentRoot1254/674/release/publication acceptance. Private Physics reference experiments remain outside public quickstarts.
