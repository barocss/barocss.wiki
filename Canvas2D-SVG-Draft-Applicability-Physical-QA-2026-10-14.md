# Canvas2D SVG sample draft applicability physical QA — 2026-10-14

Issue: [#1567](https://github.com/barocss/barocss/issues/1567). The five-path software fix was adopted at `04c50d60d16712c31a58ff0cc5b24c47db69e2f9`. This later physical run used develop `a82d8a994d7c40fcd474b7f0a365a7c9aaa8f9dd`; Node 22 Canvas2D build passed.

Headed Chromium 155/WebGL2 on macOS used the actual OS file chooser to upload the supported Polygon SVG (SHA-256 `618a7595e5069c439bcc93adbea7cbd0fb69e0bd531c2ad33f93f042a9b9dc5f`) to `svg-v5.html?arcs=1`. The visible **Check sample draft refusals** button was clicked once. The UI retained `Operation refused` with `UNSUPPORTED_FEATURE` and the sample-applicability message.

Before/after comparison found the accepted Scene, canonical source, source5, raw SVG, diagnostics, IDs, generation, fields, refusal rows, tree/renderer/canvas references unchanged. All 2,880,000 frame bytes matched. During the rejected operation, instrumented DOMParser parsed zero documents, getContext was called zero times, and GL create/draw/read counts were zero; import/candidate/accepted counters stayed at 1/2/2. The screenshot was captured before Dispose. Afterwards, two owned disposals, two bind/unbind pairs and two subscription/removal pairs were observed; UI controls were disabled. No application console error or warning occurred; an unrelated favicon request returned 404.

- [Full receipt](evidence/canvas2d-svg-draft-1567-2026-10-14/receipt.json), SHA-256 `4f8fd2dea39b702f3e9b4a7da146e2179d192af50f16f94814e8ef2df50d272b`.
- [Refusal screenshot](evidence/canvas2d-svg-draft-1567-2026-10-14/refusal-before-dispose.png), SHA-256 `9faaf3e27b06acf2fc96290335d8eabf2537cf313ed912a4b6076884ba857ad7`; [browser snapshot](evidence/canvas2d-svg-draft-1567-2026-10-14/refusal-snapshot.yml).
- Two initial driver failures are preserved in the receipt: an unquoted `?` in a shell URL, then host Node 18/npm failure before browser launch. The successful run used Node 22.22.0.

The original applicable three sample recipes were not rerun. Save/Open, hardware reclamation and other Canvas2D issues were outside this check. This evidence closes #1567's inapplicable-draft refusal gate while [#1254](https://github.com/barocss/barocss/issues/1254) and [#674](https://github.com/barocss/barocss/issues/674) retain broader integrated acceptance.
