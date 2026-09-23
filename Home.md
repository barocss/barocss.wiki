# BaroCSS

BaroCSS generates utility CSS from class names. The project provides `@barocss/kit` for CSS generation, `@barocss/browser` for browser use, and `@barocss/server` for server use.

## Published version

As of September 23, 2026, npm publishes version **0.0.3** of all three packages. See the [API documentation](https://barocss.com/api/). The live [Quick Start](https://barocss.com/guide/quick-start) has browser `bootStart` examples that [fail against the published bundles](https://github.com/barocss/barocss/pull/77#issuecomment-5790639403). Corrected source exists in `develop`, but its [Pages update remains on hold](https://github.com/barocss/barocss/pull/77#issuecomment-5790880188).

## Development status

The earlier 0.0.4 candidate was merged into `develop` through [PR #71](https://github.com/barocss/barocss/pull/71). [CI passed on the merge commit](https://github.com/barocss/barocss/actions/runs/35824907418). Version 0.0.4 was **not published**. The [current release target is 0.4.0 for all three packages](https://github.com/barocss/barocss/pull/81#issuecomment-5792323703); the synchronized `develop` manifests still say 0.0.4, so a validated version change is required. Neither target has been promoted to `main` or published to npm.

## Verified compatibility scope

The current comparison uses **Tailwind CSS 4.1.13** and 15 selected class fixtures. Eight CSS structures matched, seven differed, and none produced an empty BaroCSS rule. Four selected browser behaviors were checked in Chromium 153. These results do not measure overall Tailwind compatibility or other browsers. See [Mirror Issue #67](https://github.com/barocss/barocss/issues/67) and the [version policy decision](https://github.com/barocss/barocss/discussions/70#discussioncomment-18561456) for the measured scope.

The [Compatibility Matrix](https://github.com/barocss/barocss/wiki/Compatibility-Matrix) lists each tested syntax, its CSS structure result, and the selected browser effect checks.

The [Ship acceptance record](https://github.com/barocss/barocss/issues/68#issuecomment-5789949953) covers package and CI checks for the merged 0.0.4 development commit. It does not record an npm release.

See [Release Status](https://github.com/barocss/barocss/wiki/Release-Status) for the current publication gates. [AI UI Research and PoC](https://github.com/barocss/barocss/wiki/AI-UI-Research-and-PoC) separates the proposed model-backed research from the measured deterministic mock PoC.
