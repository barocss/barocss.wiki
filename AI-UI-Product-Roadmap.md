# Interactive AI UI product research

Research checkpoint: **2026-10-01, Asia/Seoul**. Planner inspected committed local develop
`ae9e3fb9c8ae4df48667b4f5b480670871f254b3`. This page records product direction and executable
work. Publication and deployment results remain in [Release Status](Release-Status).

## Intended product

A user requests a screen. AI returns structured UI. The application validates and displays it
with BaroCSS. The user enters data or selects an action. The host sends the current state and
that action to the same AI session, then displays its next valid screen. This loop continues
through edits, review and completion; it cannot end automatically after one button press.

```mermaid
flowchart LR
    A[User request] --> B[Server-side Codex CLI session]
    B --> C[Structured screen data]
    C --> D[Host contract validation]
    D --> E[Registered React components]
    E --> F[BaroCSS styles and visible UI]
    F --> G[User input or action]
    G --> H[Host state and revision check]
    H --> B
```

AI proposes screen data. The application controls data, callbacks and allowed transitions.
The renderer checks the declared screen contract and renders registered components. The
browser runtime generates utility CSS. A model response does not grant execution permissions.

## What the current evidence proves

| Evidence | Proven result | Limit |
|---|---|---|
| [#460 actual run](https://github.com/barocss/barocss/issues/460#issuecomment-5862705075) | A real Codex form, a host save action, and a real resumed confirmation preserved the entered name | One two-response profile session; first visible screen 10,364 ms, next visible screen 8,139 ms; N=1 per stage |
| [#458 final corpus](https://github.com/barocss/barocss/issues/458#issuecomment-5863178898) | 18 actual valid responses, nine initial/next pairs, reproducible same-data comparisons | Existing narrow profile contract; complete responses, not progressive UI |
| [#469 outcome](https://github.com/barocss/barocss/issues/469#issuecomment-5906698564) | Retained native initialization/session-response evidence and documented profile rejection before model dispatch | Zero new accepted profile sessions, model turns or UI samples; no new latency result |
| [0.12.0 consumer postflight](https://github.com/barocss/barocss/pull/477#issuecomment-5912848789) | Public package payloads, installation and authored browser consumers were checked | Publication and authored checks do not establish broader AI generation or live streaming |
| Planner's 2026-10-01 authored source probe | Existing INITIAL passes; `/draft/name` and `review` fail; a second action at revision2 gets 409 | No model invoked; this identifies current product boundaries rather than a runtime regression |

Historical private raw output and corpus identities remain private. Do not add the #460
calibration pair to #458's count a second time. A replay or authored fixture never becomes a
new live observation. Existing paid allowances are spent.

## Integrated product result: #488

[#488 completion evidence](https://github.com/barocss/barocss/issues/488#issuecomment-5923325853)
binds task `9ecc4fe0f4c6fc5486efd44a278a66b709827953` and local develop merge
`0741e4869337234fb3ecdb90482246cf3d6cf7af`. Planner inspected the integrated source and tests.
The contract is `{ textBindings: ['/draft/name', '/draft/topic'], actions: ['review', 'edit', 'confirm'] }`.
Call `validateSpec(candidate, contract)` and pass that same contract to `Renderer`. Generic
`RenderContract`, `ScreenSpec` and `ComponentRegistry` types support the configured consumer.
The host still owns binding access, current state and transitions.

Required pre/post-merge verification passed: 42 runtime-contract tests, 6 built-package
consumer tests, 13 legacy tests and the package build/exports/types/CDN guard. The authored
browser consumer checks independent fields and each callback's current state; page errors
and external requests are zero. Own function handlers are required before rendering.
This closes the binding/action capability gap and enables #489. It does not prove repeated
AI interactions, a new actual-model run, early useful display or publication of these changes.

## Integrated repeated-session result: #489

[#489 completion evidence](https://github.com/barocss/barocss/issues/489#issuecomment-5923420517)
binds task `1210a70772cfa1b5caf49166d7b80fb7e73fe1ba` and local merge
`37d67b5e2ba7bafe9fc989e9b5118c6adfc11332`. Mandatory pre/post-merge logs show 16 session
tests and 5 unchanged historical controller tests passing, with no failures/skips. The authored
five-display path retains Korean name 민지 and changed topic 차 두 잔 through review/edit/review/confirm.
The session validates declared actions, screen exposure and destination transitions separately.
Detached host state and session/revision/request IDs control commits; cancellation/restart invalidate
late results. The source and tests support this scoped protocol result, not live AI quality or latency.

The next application consumes `createRequestSession({ generate })`, `session.contract`, snapshots,
input updates and named actions. Its `start({ input })` currently accepts only name/topic. A user
screen request is absent from the generation payload. #490 therefore adds a bounded request-text
path through the server generation boundary and tests that it reaches the transport unchanged.
Authored mode must remain explicit: carrying request text is not evidence that AI understood it.
Actual initial/resumed generation, a useful styled browser screen and its timing remain unproven.

## Source research and product decision

The inspected upstream json-render snapshot is
[`c2600d73908ed505e6d726f5b6f969ba8f597ce7`](https://github.com/vercel-labs/json-render/blob/c2600d73908ed505e6d726f5b6f969ba8f597ce7/README.md).
Its official README describes host-defined component/action catalogs, registered renderers,
dynamic state expressions and SpecStream compilation. This supports reusing the host-contract
pattern. It does not establish a BaroCSS performance advantage or require reproducing the full
framework. Earlier local comparisons used pinned json-render 0.21.0; no dependency upgrade or
new upstream benchmark was performed in this checkpoint.

At the initial inspected baseline, `@barocss/render` had five component types, fixed style
choices and only `/name` and `save`. Integrated #488 now permits host-declared text bindings
and named actions while retaining those defaults. The historical host controller still
permits only an initial response and one next response. Closed #489 adds a separate repeated
application session without changing that historical runner. The next product step is its runnable
browser integration and user screen-request path. New component families,
general expressions, unrestricted generated CSS and streaming remain separate research decisions.

Detailed delivery research: [Useful screen latency](AI-UI-Latency-and-Delivery) distinguishes
transport bytes, a valid candidate, useful presentation and authoritative action release.
This adds observation requirements to #491; it does not authorize streaming implementation.

## Execution queue

| Position | Issue | Outcome | Dependency / readiness |
|---|---|---|---|
| DONE, priority10 | [#488 host-approved bindings/actions](https://github.com/barocss/barocss/issues/488) | Two declared text bindings and distinct callbacks, with legacy compatibility and rejection tests | Closed v3:done; local merge `0741e486`; mandatory pre/post-merge checks passed |
| DONE, priority20 | [#489 repeated sessions](https://github.com/barocss/barocss/issues/489) | Form -> review -> edit -> revised review -> confirmation, with authoritative state/revisions | Closed v3:done; local merge `37d67b5e`; pre/post-merge verification passed |
| NOW, priority30 | [#490 runnable application](https://github.com/barocss/barocss/issues/490) | One documented local server/browser application consuming built package exports and preserving the user screen request | Ready against the integrated #489 session protocol |
| NEXT, priority40 | [#491 Codex validation packet](https://github.com/barocss/barocss/issues/491) | Exact CLI adapter, finite launch packet, private data lineage and no-model process checks | Blocked on #490; preparation makes no paid call |

Every Issue body specifies scope, acceptance, relevant paths, risk, integer priority,
dependencies and executable verification commands. Proposed test files must be implemented;
their absence cannot count as a passing check. After each dependency closes with task/merge
SHAs and post-merge results, Planner checks the resulting API/behavior, updates any changed
scope, and enables the next eligible Issue. Execute chooses the highest-priority ready Issue.
No routine assignment message is required.

Existing kiosk Issues [#434](https://github.com/barocss/barocss/issues/434) and
[#444](https://github.com/barocss/barocss/issues/444) remain a separate example lane. #434's
four-persona actual-model acceptance is unresolved; the new deterministic work neither fills
that evidence gap nor silently changes its acceptance. [#301](https://github.com/barocss/barocss/issues/301)
remains lower-priority streamed SSR research, not a dependency of this AI UI loop.

## Evidence that will be required for the full objective

1. A usable application produces an actual AI-generated first screen from the user's request.
2. Multiple distinct actions, including an edit branch and a final confirmation, produce
   subsequent actual screens in the same session using the current host-owned values.
3. Validation, styling, keyboard/input continuity and cancellation/stale-action behavior work
   in a browser. Invalid responses preserve the last valid screen and cannot execute code.
4. Generation, validation and first styled display are measured separately. A realtime or
   early-display claim needs actual stream/paint evidence, with sample counts and a same-session
   comparison where relevant. Previous synthetic 144-screen replay does not prove that claim.
5. The retained request/output/action/state/visible-screen chain explains how data changes at
   each boundary. Public documentation describes supported use and limitations truthfully.

The current work establishes the next product path; it does not mark the full objective done.
If five component types do not express the next real scenario, research the specific missing
component and host contract before selecting its implementation. Do not replace the objective
with another profile-only benchmark or an endless protocol-fix experiment.

## Research loop and release boundary

Planner maintains direction and Issues/Wiki independently. After completed work, inspect exact
results and changed behavior, record what was learned, and select the next smallest useful
step toward the interaction objective. Keep one to three genuinely ready items and three to
five concrete follow-ups; idle is valid when evidence does not justify another capability.

Review is inactive under the current 2026-10-01 policy. Consequential API/CSS/security changes
still require compatibility rationale and the mandatory local verification script. Execute
alone owns implementation, serial local no-ff integration and post-merge checks. Development
stays local until a final release; completed Issues do not require routine pushes or PRs.

Planner will consolidate future scope, exact candidate SHAs, acceptance results and remaining
gates in one release Issue, then record one handoff to the existing Release Work. Its current
approved 0.12.2 work is preserved. This research queue creates no duplicate release dispatch,
new scheduler or paid model allowance.

## Reproduce the current binding/action limitation

From the inspected local develop commit, this read-only probe invokes no model:

```sh
node --input-type=module <<'JS'
import { validateSpec } from './packages/barocss-render/src/contract.mjs';
import { INITIAL } from './scripts/barocss-render-prototype/fixture.mjs';
const binding = structuredClone(INITIAL);
binding.elements.name.props.value.$bindState = '/draft/name';
const action = structuredClone(INITIAL);
action.elements.save.on.press.action = 'review';
console.log({
  legacy: validateSpec(INITIAL),
  alternateBinding: validateSpec(binding),
  alternateAction: validateSpec(action),
});
JS
```

Observed at this checkpoint: legacy ok=true; alternateBinding and alternateAction ok=false.
The controller's literal `state.turn !== 1` condition explains the separately observed second
action rejection. These are baseline observations; after #488/#489, preserve their default
compatibility controls and record the new explicitly configured behavior separately.
