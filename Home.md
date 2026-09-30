# BaroCSS

Direction: [Vision](Vision) · [Human directives](Human-Directives).

BaroCSS generates utility CSS from class names. The project provides `@barocss/kit` for CSS generation, `@barocss/browser` for browser use, and `@barocss/server` for server use.

## Published version

As verified on 2026-09-27 UTC, **0.11.2** is npm `latest` for all three packages. [Release PR #451](https://github.com/barocss/barocss/pull/451) merged to `main@0f3560a3`; the separate [OIDC publish run](https://github.com/barocss/barocss/actions/runs/36321835125) succeeded. [Independent package/tag/Release verification](https://github.com/barocss/barocss/pull/451#issuecomment-5856240655) and [fresh consumer checks](https://github.com/barocss/barocss/pull/451#issuecomment-5856245732) passed. See [Release Status](Release-Status) for included fixes, evidence and remaining limits.

Docs now serves **0.11.2** install examples. [Docs promotion #455](https://github.com/barocss/barocss/pull/455), its [Pages deployment](https://github.com/barocss/barocss/actions/runs/36322856669), and [live checks](https://github.com/barocss/barocss/pull/455#issuecomment-5856338460) passed. The explicit published-version setting prevents install links from advancing before npm packages are available.

## Evidence and research

The [Compatibility Matrix](Compatibility-Matrix) reports selected, version-specific comparisons and their limits. It is not an overall compatibility score. [Discussion #70](https://github.com/barocss/barocss/discussions/70) records the version policy.

[AI UI Research and PoC](AI-UI-Research-and-PoC) separates measured runtime and model-output evidence from proposed work. [Discussion #69](https://github.com/barocss/barocss/discussions/69) tracks the original research question.

[AI UI Data Flow](AI-UI-Data-Flow) maps retained raw bytes, validated JSON, host state/actions and browser artifacts. It also defines the bounded experiment exit and next demo decision.
