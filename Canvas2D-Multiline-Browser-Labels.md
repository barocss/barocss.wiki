# Canvas2D explicit multiline browser labels

## Product need and current gap

Owner: Execute Canvas2D. Stage D of the Canvas2D design-tool library roadmap. A diagram or design node needs an original title and a second status line, for example `Balance\n-$20`, while remaining one selectable object and one saved document label.

Tracked implementation: [#1186](https://github.com/barocss/barocss/issues/1186), assigned to `easylogic`. Functional Wiki content `af2ea6d` was published as `3d495bc` before Issue creation. The author chooses its ready work and final before-code freeze.

At shared `38cab806709d99568ec2b64e70b39ffbe1900ff6`, `rasterizeBrowserText` rejects LF and performs one `fillText` call. Adopted #1170 adds printable punctuation, not line layout. Existing #1011, #1024 and #1150 exclude multiline. A fresh all-state Issue audit found no matching multiline implementation card. Native evidence and pending integrated validation for those deliveries remain separate.

## Bounded functional contract

Provide an additive public synchronous multiline raster helper. Keep the existing single-line helper and its default admission/errors unchanged. Use host-prepared browser fonts and the existing copied RGBA asset, whole-label `GlyphRunLayout`, renderer and file APIs. No Scene/document format change, new font loader, wrapping, rich-text editor, Unicode shaping or scheduler is required for this leaf. Those larger text capabilities remain roadmap work.

- Accept one original string with one to four explicit LF-separated printable-ASCII lines. Total length is at most 128 UTF-16 code units, including LF. Each line must contain a nonspace character. Reject CR, tabs, control characters, non-ASCII, empty lines and extra fields; do not normalize or replace original text.
- Require an explicit finite positive logical baseline advance. Keep current font length, DPR and finite metric budgets, and the existing maximum backing extent of 1024 by 256 pixels / 1 MiB. Refuse an oversized block without shrinking fonts or line advance.
- Preserve the original text, one atlas ID and one semantic label identity. Own one copied composite RGBA asset and a complete layout. Report line advances and block bounds in declared logical coordinates; actual font metrics remain browser observations, not typeface or text-shaping certification.
- Admission and metric/size checks precede accepted resource replacement. Getter/unsupported font/readback/allocation failures retain the previous accepted label, frame, document bytes and history. Scratch resources and rejected candidates have explicit ownership.

The Canvas owner freezes the exact public name/types/return fields, bounds and DPR rounding formulas, line-gap/overlap policy, error precedence, scratch/work limits and complete touched paths in the Issue before code. These are required implementation details, not claims that this proposed helper already exists. Author-selected order remains autonomous; pending validation of earlier merged code does not block this independent feature.

## Ownership and observable implementation checkpoint

Allowed scope: `packages/barocss-canvas2d/src/` for the new helper and necessary additive exports/private reuse, package README files, and the existing `packages/barocss-canvas2d/consumer/browser-text*` host plus one scoped consumer config/evidence directory. Freeze exact files and a clean immutable adopted parent before code. No renderer/schema/document behavior, root/lock, shared policy or another module changes. Integration remains the sole serial adopter.

Run `pnpm --filter @barocss/canvas2d build:library` once for the affected code. Reuse the current browser-text host and one focused real browser flow: show `Balance\n-$20` as one node, inspect pixels in both lines and a transparent interline point using the existing alpha hit path, Save/Open in a fresh canvas, compare original bytes/layout/IDs, edit the second line, and reject an oversized block while retaining the accepted frame. Record actual source and published-map import paths and one scoped types command. Verify owned cleanup in the same flow; no whole-gallery, unit-suite, packed or performance campaign.

Status: **prepared functional contract; no implementation or runtime result**. The owner will record the exact command/URL/runtime in its final before-code freeze and then implement the leaf. Native completion, local adoption, current integrated validation and npm publication stay distinct.
