# AI UI Research and PoC

Last verified: September 23, 2026. This page records the proposed research path and the measured mock run separately.

## Research direction

[Discussion #69](https://github.com/barocss/barocss/discussions/69) proposes a constrained flow: UI JSON, registered components, and immediate CSS for validated BaroCSS classes. A model provider, product scope, and data-processing terms still require decisions. The proposed two-week measurements include schema validity, rendered structure and text, first styled frame, unsupported-class reporting, security rejection cases, and cost. These targets are **proposals, not measured model results**.

The earlier [Tailwind-Figma JSON Bridge #55](https://github.com/barocss/barocss/issues/55) and [Tailwind Config to JSON Converter #54](https://github.com/barocss/barocss/issues/54) are closed data-conversion work; they do not establish completion of this AI UI experiment.

## Deterministic mock PoC

[PR #74](https://github.com/barocss/barocss/pull/74) is an open mock PoC using fixed inputs and mock responses. Its [independent Guard review](https://github.com/barocss/barocss/pull/74#issuecomment-5788464045) reports 20 normal fixtures run three times in Chromium 153: 60/60 schema, structure/text, and specified style checks passed. Ten prohibited inputs returned the expected errors in the [earlier independent run](https://github.com/barocss/barocss/pull/74#issuecomment-5787986716). The [Discussion follow-up](https://github.com/barocss/barocss/discussions/69#discussioncomment-18561807) records the scope.

The [exact-head CI](https://github.com/barocss/barocss/actions/runs/35829913897) passed for `25a67d3`. [Guard's post-base review](https://github.com/barocss/barocss/pull/74#issuecomment-5790580505) found no new behavior or safety regression in that update. [PM is holding the merge](https://github.com/barocss/barocss/pull/74#issuecomment-5790601627) until the separate 0.0.4 exact-SHA release path is complete. The mock PoC is not part of the 0.0.4 package release. There is no model-service or Pages-deployment approval from this review.

This run did **not** measure model generation quality, streaming, network delay, or model cost. Its results cannot be used as those measurements. A model-backed PoC remains a separate decision and execution task.
