# Release Status

Last verified: September 23, 2026.

| Track | Status | Evidence |
| --- | --- | --- |
| npm packages | **0.0.3 published** for `@barocss/kit`, `@barocss/browser`, and `@barocss/server` | [kit](https://www.npmjs.com/package/@barocss/kit), [browser](https://www.npmjs.com/package/@barocss/browser), [server](https://www.npmjs.com/package/@barocss/server) |
| 0.0.4 code | Merged into `develop`; **not published** | [PR #71](https://github.com/barocss/barocss/pull/71) and [merge commit CI](https://github.com/barocss/barocss/actions/runs/35824907418) |
| Release preflight and guarded automation code | Merged into `develop`; code integration only | [PR #73](https://github.com/barocss/barocss/pull/73), [PR #77](https://github.com/barocss/barocss/pull/77), and [PR #77 merge commit CI](https://github.com/barocss/barocss/actions/runs/35829555143) |
| Main promotion and npm publication | **NO-GO** | [PM's tokenless OIDC scope](https://github.com/barocss/barocss/pull/77#issuecomment-5790772624) and [Pages gate update](https://github.com/barocss/barocss/pull/77#issuecomment-5790880188) |

The 0.0.4 package and CI checks closed [Ship Issue #68](https://github.com/barocss/barocss/issues/68). Closing that issue and merging release automation do not establish a release. The CI run on the PR #77 merge commit passed the develop `Test and Build` job; the main-only `build`, `test`, and npm publication jobs were skipped.

The live Quick Start currently imports and calls `bootStart` in its browser ESM and UMD examples. [Ship reproduced](https://github.com/barocss/barocss/pull/77#issuecomment-5790639403) failures against both published 0.0.3 and packed 0.0.4: neither bundle exports `bootStart`. The already merged `develop@73293f1` source uses `baroStart`, but [generated-site checks found other errors](https://github.com/barocss/barocss/pull/77#issuecomment-5790880188): a site-wide custom runtime boot syntax error, a favicon 404, and three missing anchors. Docs opened [hotfix PR #80](https://github.com/barocss/barocss/pull/80) for an exact-head recheck. Pages deployment requires separate user approval and a live smoke test afterward. This remains a pre-publication documentation gate.

The user selected **tokenless npm Trusted Publishing (OIDC)** for all three packages. This [supersedes the token and `npm whoami` setup plan](https://github.com/barocss/barocss/pull/77#issuecomment-5790772624). Before a promotion or publication decision, the GitHub App installation and workflow, an App-authored protected `main` pull request with an exact-head `easylogic` approval, required main checks, a protected npm environment, per-package Trusted Publisher configuration and direct-publish permission, and a separate PM release-ready SHA/version record must be established. The OIDC path needs a supported Node/npm runner, `id-token: write`, the correct calling workflow identity, and exact repository URLs in all three package manifests. The legacy manual token-based publish route on `main` must be disabled; no token fallback is accepted. No promotion, npm publication, tag, GitHub Release, or Pages deployment has been approved by these integration checks.
