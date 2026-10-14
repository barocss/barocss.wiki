# Native Surface material transfer: #1577 closure

## Result

The selected Native Surface portable material import/export contract in [#1577](https://github.com/barocss/barocss/issues/1577) is complete. The implementation was adopted in [`0b662981`](https://github.com/barocss/barocss/commit/0b662981de31545b4fa42a9f78d5056f11f312bd). Source/provider and actual MaterialApp component tests cover captured target identity, atomic source and uniforms, file limits, stale reads, no-op, revisions, focus and refusal. The later real browser run covers saved material import/export and scene Save/fresh Open, Preview/Cancel/Apply, Undo/Redo and WebGL2 pixels.

## Physical browser result

At develop `78e84bf55391cc82b9552b3bec84559a2be388bf`, Chrome 155 on macOS/WebGL2 ANGLE Metal exported a 393-byte material file, imported that saved file to a different selected Surface, then previewed a change confined to that Surface (17,262 pixels). Cancel restored the original image; Apply advanced one material and one scene revision. Undo/Redo restored the matching original/applied images. Material Export did not change the scene saved revision. A 5,234-byte scene file reopened in a fresh Chrome process; the raw GPU image and material export matched. An invalid uniform file was refused without changing accepted state. [Original physical Issue receipt](https://github.com/barocss/barocss/issues/1577#issuecomment-6162180111) preserves the full sequence, files, screenshots, hashes and first helper failure.

## Current-source audit

The independent audit at develop `96356fc44a2a4f0a65a3ef3e3333920bd938e1b7` compared every source file listed in the physical provenance report and found byte-identical content. Node 22 package type-check/build, app build, existing Native preview regression, source/provider transfer flow and MaterialApp component-event flow passed. Additional cases covered stale chooser, oversized file and buffer, fatal UTF-8, omitted defaults and signed zero, accessor refusal, and foreign/stale/forged snapshot atomicity. One jsdom replay first failed at focus after Add cancellation; the same source passed on rerun without product changes. The first failure is retained.

## Evidence

- [Physical receipt](https://raw.githubusercontent.com/wiki/barocss/barocss/evidence/gpu-screen-qa-2026-10-14/native-material-transfer-78e84bf5/receipt.json) and [verified comparisons](https://raw.githubusercontent.com/wiki/barocss/barocss/evidence/gpu-screen-qa-2026-10-14/native-material-transfer-78e84bf5/verification.json).
- [Current-source audit summary](https://raw.githubusercontent.com/wiki/barocss/barocss/evidence/render-editor-1577-audit-2026-10-14/verification-summary.json), [source match](https://raw.githubusercontent.com/wiki/barocss/barocss/evidence/render-editor-1577-audit-2026-10-14/provenance-match.json), [verification log](https://raw.githubusercontent.com/wiki/barocss/barocss/evidence/render-editor-1577-audit-2026-10-14/verification.json), [first test failure](https://raw.githubusercontent.com/wiki/barocss/barocss/evidence/render-editor-1577-audit-2026-10-14/harness-first-failure.txt) and [manifest](https://raw.githubusercontent.com/wiki/barocss/barocss/evidence/render-editor-1577-audit-2026-10-14/manifest.json).

## Limit

Browser file-chooser events used real saved files. Native macOS dialog pointer automation was not performed. The result does not qualify driver crash recovery, other browsers, Light workbench material transfer, complete #1565/#1049, global #1254/#674 or release acceptance.
