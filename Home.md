# BaroCSS

Direction: [Vision](Vision) · [Human directives](Human-Directives).

BaroCSS generates utility CSS from class names. The project provides `@barocss/kit` for CSS generation, `@barocss/browser` for browser use, and `@barocss/server` for server use.

## Published version

As verified on 2026-09-26 UTC, **0.11.1** is the npm `latest` version of all three packages. The [0.11.1 promotion PR](https://github.com/barocss/barocss/pull/418) merged into `main@26c7ba5`; the separate [npm publish run](https://github.com/barocss/barocss/actions/runs/36259515258) passed, and the [package Releases](https://github.com/barocss/barocss/releases) are present. See [Release Status](Release-Status) for the evidence and earlier releases.

The [Quick Start](https://barocss.com/guide/quick-start) now serves the 0.11.1 install and CDN examples. [Docs PR #423](https://github.com/barocss/barocss/pull/423) merged to `main@6c2bf15`, its [Pages deployment](https://github.com/barocss/barocss/actions/runs/36266525664) passed, and the [PM's live read](https://github.com/barocss/barocss/pull/423#issuecomment-5849740018) checked the Quick Start, Vite + Tailwind guide, companion guide, API index, and homepage. The earlier 0.10.1 pin found by the [onboarding audit](https://github.com/barocss/barocss/issues/414#issuecomment-5848240301) was corrected through [#419](https://github.com/barocss/barocss/issues/419) and [#420](https://github.com/barocss/barocss/issues/420). PR #423 changed Docs only; it did not publish another npm version.

## Evidence and research

The [Compatibility Matrix](Compatibility-Matrix) reports selected, version-specific comparisons and their limits. It is not an overall compatibility score. [Discussion #70](https://github.com/barocss/barocss/discussions/70) records the version policy.

[AI UI Research and PoC](AI-UI-Research-and-PoC) separates measured runtime and model-output evidence from proposed work. [Discussion #69](https://github.com/barocss/barocss/discussions/69) tracks the original research question.
