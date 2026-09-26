# BaroCSS

Direction: [Vision](Vision) · [Human directives](Human-Directives).
BaroCSS generates utility CSS from class names. The project provides `@barocss/kit` for CSS generation, `@barocss/browser` for browser use, and `@barocss/server` for server use.

## Published version

As of September 23, 2026, npm has published **0.11.0** (2026-09-27, Tailwind 4.3.3 property order; earlier: 0.10.3, 0.10.2, 0.10.1, 0.10.0, 0.9.0, 0.8.2, 0.8.1, earlier: 0.8.0, 0.7.0, 0.6.0, 0.5.0, 0.4.0) for `@barocss/kit`, `@barocss/browser`, and `@barocss/server`; [PM reconciled the public release](https://github.com/barocss/barocss/pull/92#issuecomment-5793372228). The [manual release Action](https://github.com/barocss/barocss/actions/runs/35849259315) created the packages, tags, and GitHub Releases but remains red because its final verification ran before npm registry metadata finished appearing. Do not rerun publication. The live [Quick Start](https://barocss.com/guide/quick-start) still pins 0.0.3 examples and calls 0.4.0 a candidate; its [0.0.3 browser examples passed live smoke](https://github.com/barocss/barocss/pull/92#issuecomment-5793205551). [Docs PR #94](https://github.com/barocss/barocss/pull/94) prepared updated wording and 0.4.0 examples in `develop`. [PM withdrew the earlier GO for PR #96](https://github.com/barocss/barocss/pull/96#issuecomment-5796733837), and that PR closed without merge. No updated Docs content has reached `main` or the live site.

## Development status

The earlier 0.0.4 candidate was merged into `develop` through [PR #71](https://github.com/barocss/barocss/pull/71) but was **not published**. [Version PR #90](https://github.com/barocss/barocss/pull/90) prepared the linked 0.4.0 packages, and [release PR #92](https://github.com/barocss/barocss/pull/92) was manually merged into `main@9d0ab73`. [Main CI](https://github.com/barocss/barocss/actions/runs/35848469116) and [Pages deployment](https://github.com/barocss/barocss/actions/runs/35848469099) passed. The [separately authorized manual npm run](https://github.com/barocss/barocss/actions/runs/35849259315) created the three public 0.4.0 packages and matching tags/Releases, but its postflight check failed. See [Release Status](https://github.com/barocss/barocss/wiki/Release-Status) for the exact state and remaining reconciliation.

## Verified compatibility scope

The current comparison uses **Tailwind CSS 4.1.13** and 15 selected class fixtures. Eight CSS structures matched, seven differed, and none produced an empty BaroCSS rule. Four selected browser behaviors were checked in Chromium 153. These results do not measure overall Tailwind compatibility or other browsers. See [Mirror Issue #67](https://github.com/barocss/barocss/issues/67) and the [version policy decision](https://github.com/barocss/barocss/discussions/70#discussioncomment-18561456) for the measured scope.

The [Compatibility Matrix](https://github.com/barocss/barocss/wiki/Compatibility-Matrix) lists each tested syntax, its CSS structure result, and the selected browser effect checks.

The [Ship acceptance record](https://github.com/barocss/barocss/issues/68#issuecomment-5789949953) covers package and CI checks for the merged 0.0.4 development commit. It does not record an npm release.

See [Release Status](https://github.com/barocss/barocss/wiki/Release-Status) for the current publication gates. [AI UI Research and PoC](https://github.com/barocss/barocss/wiki/AI-UI-Research-and-PoC) separates the proposed model-backed research from the measured deterministic mock PoC.
