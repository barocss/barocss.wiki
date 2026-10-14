# Canvas2D crop refusal retention physical QA — 2026-10-14

Issue: [#1284](https://github.com/barocss/barocss/issues/1284). The focused software correction was adopted at `4056a63adc0df465365f2956f80f516edba9c13e`. That exact commit's full CI was blocked by inherited CAD lint errors, while later descendant required CI succeeded. This real headed Chromium 155/WebGL2 run used develop `ec7b5cd8517ee4510730192e0e6086a86e1d82af`; Node 22 Canvas2D library build passed.

The actual `sprite-crop.html` **Invalid crop** button reported `INVALID_SCENE; retained true`. **Out of bounds** reported `INVALID_ASSET; retained true`. After each physical click, the canonical 1121-byte document, scene/tree, 16 atlas bytes, identities, five sampled pixels/hits and the entire 307,200-byte frame were unchanged; GL error was zero. Draw calls increased by zero. Each click recorded 15 pixel reads from the page's three built-in observations of five pixels each; the refusal itself added no read or draw. The corrected retention comparison excludes diagnostic read/draw counters while leaving semantic state in the comparison.

A subsequent real trusted pointer routed Sprite → Team → stage. Physical Dispose stopped the page, matched one bind/unbind pair, disabled 13 buttons and left shader/program/buffer/VAO/texture/FBO tracked live counts and canvas pointer listeners at zero, GL error zero.

- [Machine receipt](evidence/canvas2d-crop-retention-1284-2026-10-14/receipt.json), SHA-256 `94df64185a20f8e13df3c0a3dbdbf762882076f794d2436b52e8c9c172abbb51`.
- The initial browser navigation landed on `about:blank` and was corrected before baseline. Page, element, CDP and native screenshot attempts timed out; **no screenshot was produced**. These attempts and the unrelated favicon 404 are recorded in the receipt.

The original issue explicitly excluded a duplicate accepted Extract/Save/Open/PNG campaign from this correction. The later comment's “physical file” wording did not add a file contract to the frozen issue body. This receipt closes the two-control real browser/GL gate; file behavior, broader [#1254](https://github.com/barocss/barocss/issues/1254)/[#674](https://github.com/barocss/barocss/issues/674) integration and release remain separate.
