# AI UI Research and PoC

Last verified: September 23, 2026. This page records the proposed research path and the measured mock run separately.

## Research direction

[Discussion #69](https://github.com/barocss/barocss/discussions/69) proposes a constrained flow: UI JSON, registered components, and immediate CSS for validated BaroCSS classes. A model provider, product scope, and data-processing terms still require decisions. The proposed two-week measurements include schema validity, rendered structure and text, first styled frame, unsupported-class reporting, security rejection cases, and cost. These targets are **proposals, not measured model results**.

The earlier [Tailwind-Figma JSON Bridge #55](https://github.com/barocss/barocss/issues/55) and [Tailwind Config to JSON Converter #54](https://github.com/barocss/barocss/issues/54) are closed data-conversion work; they do not establish completion of this AI UI experiment.

## Deterministic mock PoC

[PR #74](https://github.com/barocss/barocss/pull/74) is an open mock PoC using fixed inputs and mock responses. Its [independent Guard review](https://github.com/barocss/barocss/pull/74#issuecomment-5788464045) reports 20 normal fixtures run three times in Chromium 153: 60/60 schema, structure/text, and specified style checks passed. Ten prohibited inputs returned the expected errors in the [earlier independent run](https://github.com/barocss/barocss/pull/74#issuecomment-5787986716). The [Discussion follow-up](https://github.com/barocss/barocss/discussions/69#discussioncomment-18561807) records the scope.

The [exact-head CI](https://github.com/barocss/barocss/actions/runs/35853241634) passed for current PR head `833373d`. [Guard's exact-head review](https://github.com/barocss/barocss/pull/74#issuecomment-5794909560) found no new mock PoC blocker on the updated `develop` base; it did not repeat the earlier browser benchmark. The PR remains open without an approving GitHub review. [PM is holding integration](https://github.com/barocss/barocss/pull/74#issuecomment-5794923187) until the user manually merges [PR #96](https://github.com/barocss/barocss/pull/96) and its Pages and live Docs checks finish. PM will then recheck the base, scope, CI, and branch gates. The mock PoC is separate from the published 0.4.0 packages.

[PM's scope decision](https://github.com/barocss/barocss/pull/74#issuecomment-5796006997) keeps this PR on its existing `UiNode.classes[]` input and fixed fixture contract. The separate Pulse [PR #101](https://github.com/barocss/barocss/pull/101) adds synchronous preloading of literal `json-render` `Spec.elements[*].props.className` tokens before UI mount. Its [exact-head CI](https://github.com/barocss/barocss/actions/runs/35870831060) passed at `80ac708`, and [Guard's focused review](https://github.com/barocss/barocss/pull/101#issuecomment-5796245895) checked the jsdom pre-mount behavior and package exports. The host still must validate the Spec, size, class allowlist and support, and runtime state; the helper's `void` return does not prove CSS readiness. [PM requires real-browser evidence on the final combined base](https://github.com/barocss/barocss/pull/101#issuecomment-5796428343) before integration. Neither PR is merged. A json-render adapter or example can be proposed after that API is verified and integrated; it is not part of #74's current evidence. These records do not authorize a model call, Pages deployment, or merge.

This run did **not** measure model generation quality, streaming, network delay, or model cost. Its results cannot be used as those measurements. A model-backed PoC remains a separate decision and execution task.
