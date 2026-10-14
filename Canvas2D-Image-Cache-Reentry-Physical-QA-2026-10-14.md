# Canvas2D image-cache reentry: physical QA — 2026-10-14

[#1285](https://github.com/barocss/barocss/issues/1285) corrects a synchronous fetcher callback that could reenter the image cache before its Pending record existed. The bounded product correction was adopted on `develop` at `a05c412254de2a4a23acd4ccc07b0d293116c4c3`. Its source and emitted CPU controls passed 40 calls across 11 scenarios. The original exact-adoption CI stopped at inherited CAD lint errors; it is not described as a green run.

A clean `develop` `c86e465702a3f57cea702943575e04f27abe53e2` checkout built Canvas2D and passed [current CI 38574774611](https://github.com/barocss/barocss/actions/runs/38574774611). Actual Chrome 155/WebGL2 loaded the same-origin PNG from an HTTP 200 response. The host kept the expected 16 RGBA bytes, four pixel samples and hits, accepted scene and full Canvas frame. Reentry with the same canonical URL made one fetch and returned independent copies. A distinct URL under `maxEntries:1` returned `ASSET_LIMIT` before another fetch. Fetcher-triggered delete, clear and dispose each aborted both waiters with `AbortError`, marked the signal aborted and left no resident asset.

The host saved a real 746-byte document and opened it in a fresh host. Its SHA-256 `b26656ae7866646751cb83d2db66d92508ec9dd5008142d3d7fdc5ec80ce0556` matched the tracked `cache-document.json`. The prior main renderer and cache disposed; the reopened host retained the same pixels, hits and frame. Seven tracked GL resource categories returned to zero live handles, with GL and browser-console errors at zero. A separate transient renderer also returned to baseline on Dispose, refused access after disposal and tolerated repeated Dispose.

- [Browser report](evidence/canvas2d-1285/1285-result.json), SHA-256 `0903b602776c39adfb36fa02cfc47254c95f41d529a097c8ac29e545b0afa673`.
- [Main-host disposal and cold Open report](evidence/canvas2d-1285/1285-host-dispose-result.json), SHA-256 `457b40295a52b9cc0dd56bece2c335d261259fc3df4e37e581090154551e4b46`.
- [First CLI failure](evidence/canvas2d-1285/first-cli-failure.txt): the first browser launch used the wrong Node/npm environment. Node 22 recovered without a product change.

![Actual PNG host after the reentry checks](images/canvas2d-1285/final-page.png)

This closes the focused #1285 cache admission/browser gate. It does not certify composed #1254/#674 integration, pack/npm release, remote-server cancellation or general device recovery.
