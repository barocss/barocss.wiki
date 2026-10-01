# AG-UI and the BaroCSS AI UI host

## Final owner decision — research ended (2026-10-01)

The owner decided that the current findings are sufficient and no further AG-UI research is needed.
#497 remains complete and closed. Preserve the source audit as reference. The earlier adapter
recommendation and fixed-event experiment below are historical, deferred candidates, not active work.
Do not investigate AG-UI further, implement an adapter or separate package, run reproduction/integration
experiments, or assign follow-up work automatically. A future explicit owner decision is required to
reopen this direction. Unrelated BaroCSS development continues. The transient AG-UI source helper
had already completed; its result is preserved.

## Core summary

Research [#497](https://github.com/barocss/barocss/issues/497), 2026-10-01. Official source was read,
not merely listed. Upstream is pinned to
[`015baf5`](https://github.com/ag-ui-protocol/ag-ui/tree/015baf5dc1504898193f86943b6d85950bacb86d).
The inspected behavioural specification is 1.0; the pinned TypeScript core/client manifests declare
1.0.1. These are source declarations, not verification of installed or published package contents.
Local comparison uses `67f76a623bcf420491cf06e727a909a5b768b59d`, #489–496 and the earlier #446
transport/renderer distinction. This research changes no product code and runs no event experiment.

AG-UI defines the agent/application event connection. It does not define BaroCSS's five-component
screen Spec, React registry or class-to-CSS runtime. The default wire binding is a JSON POST with an
SSE response. Events can carry streaming text, tool proposals, state snapshots/deltas and run outcomes.
A BaroCSS screen could travel in a bounded custom event, but that mapping is a proposed application
adapter, not an upstream standard or tested integration.

**Historical research recommendation (superseded by the final owner decision): investigate a partial adapter; defer product adoption.**
Keep screen validation, host input, action permissions, revisions and owned runtime unchanged.
A fixed-event comparison can establish compatibility before any dependency or model experiment is
considered. AG-UI can reduce bespoke transport formats and allow backend interchange. It does not
by itself demonstrate better design, faster useful screens or safe execution.

## Current-source comparison

| Area | Observed AG-UI requirement or source behavior | Current BaroCSS boundary / implication |
|---|---|---|
| Transport and streaming | POST run input; SSE `data` carries complete protocol-event JSON. Text and tool arguments can arrive as deltas. [HTTP binding](https://github.com/ag-ui-protocol/ag-ui/blob/015baf5dc1504898193f86943b6d85950bacb86d/docs/spec/1.0/basic/transports/http-sse.mdx) | Current host polls snapshots and accepts one complete correlated `specJson`. Streaming events need bounded assembly; partial JSON is not a mountable screen. |
| State synchronization | Snapshot replaces state; RFC 6902 delta applies atomically to current baseline. Failed applicable patches preserve prior value and warn; state travels back on the next run. [State](https://github.com/ag-ui-protocol/ag-ui/blob/015baf5dc1504898193f86943b6d85950bacb86d/docs/spec/1.0/events/state.mdx), [patch rules](https://github.com/ag-ui-protocol/ag-ui/blob/015baf5dc1504898193f86943b6d85950bacb86d/docs/spec/1.0/basic/patterns/snapshots.mdx) | Host draft values remain authoritative. Do not give remote snapshots write access to session/revision/permissions or user input. Proposed agent state needs its own restricted namespace. |
| Identity/order | Thread/run/message/tool IDs and lifecycle/stream rules identify ordered work. Protocol IDs do not authenticate a sender. | Retain current session/revision/request envelope and cancellation epoch. Adapter must explicitly match the active request, reject stale generations and prevent duplicate action effects. |
| Screen validation | Protocol validation checks event shape; shared state and custom payloads still cross a trust boundary. [Processing](https://github.com/ag-ui-protocol/ag-ui/blob/015baf5dc1504898193f86943b6d85950bacb86d/docs/spec/1.0/basic/processing.mdx) | Parse bounded complete Spec, call built-root `validateSpec`, then check allowed stage, fields/actions and exact accepted summaries before commit. |
| Frontend tool calls | Agent proposes; application supplies frontend results in a subsequent run. Closed arguments are complete, not necessarily valid. [Tool rules](https://github.com/ag-ui-protocol/ag-ui/blob/015baf5dc1504898193f86943b6d85950bacb86d/docs/spec/1.0/events/tool-calls.mdx) | Existing named UI actions are host-approved transitions, not arbitrary model tools. An emitted tool name/argument never directly invokes a handler. |
| Approval/interrupt | Interrupted run ends with interrupts; next run answers each by ID. Consumer enforces complete coverage and expiry decisions. [Interrupt rules](https://github.com/ag-ui-protocol/ag-ui/blob/015baf5dc1504898193f86943b6d85950bacb86d/docs/spec/1.0/basic/patterns/interrupt-resume.mdx) | A payload claiming approval is not trusted human consent. Owner authority and session-bound permission checks remain app responsibilities. No authority for #495 follows. |
| Cancellation | Producer reports cancelled outcome; delivered state is not rolled back. Consumer closing a stream is truncation, not proof of producer cancellation. [Lifecycle](https://github.com/ag-ui-protocol/ag-ui/blob/015baf5dc1504898193f86943b6d85950bacb86d/docs/spec/1.0/events/lifecycle.mdx) | Existing abort/epoch preserves the last valid screen and rejects late completion. Preserve that transactional screen rule separately from streamed agent progress. |
| Errors | Pre-run failures use HTTP errors; opened-stream failures use `RUN_ERROR`. HTTP 200 does not imply success. | Preserve last valid screen/input; classify protocol, transport, Spec and host-permission failures separately. Never mount an invalid candidate. |
| Reconnection | Default SSE binding explicitly has no `Last-Event-ID` resumption. New attempt is a new run carrying retained state/messages. | Reconnect is a new authenticated request, not blind replay. No automatic retries or exactly-once tool execution can be inferred. |
| Rendering/CSS | Generative UI schema is a separate layer. [Official boundary](https://docs.ag-ui.com/concepts/generative-ui-specs) | `@barocss/render` owns its constrained Spec/registry; browser runtime generates its classes. Gallery #496 still has five types and authored captures. |

## Permission and continuity constraints

Protocol state/events are untrusted remote input. Keep application data and agent proposals separate;
validate both shape and permitted meaning. Tool arguments need the declared application schema,
allowlisted handlers and actual consent for side effects. Tool output text cannot grant user authority.
Do not insert generated HTML/CSS/URLs, infer approval from a run outcome, or copy secrets into shared
state that is round-tripped. Existing host token/origin/body limits and CSP still apply.

Interrupt continuation preserves thread/messages/state by supplying them in the next run. It is not
an in-stream answer channel. Cancellation preserves delivered protocol state; it does not undo
application actions. Transport reconnect does not guarantee replay safety. Application request IDs,
authoritative revisions, permission checks and an effect ledger would still be needed where effects
can occur. This study proposes no new effect implementation.

## Adoption advantages, constraints and cost

- **Advantages (source-supported):** common event vocabulary, typed streaming/tool/state boundaries,
  middleware and multiple backend integrations. **Hypothesis:** a small adapter may make our current
  host interchangeable with an AG-UI producer; this has not been tested.
- **License:** repository MIT; preserve notices for copied material. Verify actual chosen package
  versions and transitive licenses before a later installation.
- **Compatibility:** protocol version and SDK package version differ. Pin both and backend behavior.
  Older peers can lose unsupported content/outcomes during translation; warnings are not permission
  to downgrade approval or cancellation semantics. Do not rely on the README's approximate event
  count as the current schema inventory.
- **Maintenance:** another event state machine, dependencies, version/downgrade tests, payload bounds,
  request mapping, cancellation/EOF policy and state ownership validation. These belong at the
  example/application adapter first; moving them into renderer/CSS packages would couple unrelated
  responsibilities. No maintenance-time or performance estimate is established by source inspection.
- **Not verified:** backend-specific cancellation acknowledgement, durable reconnection, multiclient
  state conflict resolution, Codex compatibility and useful-screen latency. The overview labels some
  building blocks as current/upcoming; that list is not evidence each backend implements them.

AG-UI is agent↔application transport; MCP is agent↔tools/data and A2A is agent↔agent. A2UI and other
screen descriptions are generative-UI layers. json-render and BaroCSS rendering/CSS concerns remain
separate. This study reads AG-UI's official layer descriptions and reuses #446; it does not certify
other projects' current SDK compatibility or claim automatic interoperability.

## Pinned TypeScript implementation audit

Read-only source audit; no SDK runtime or conformance test was run.

| Source evidence | Observed implementation / remaining application work |
|---|---|
| [HTTP agent](https://github.com/ag-ui-protocol/ag-ui/blob/015baf5dc1504898193f86943b6d85950bacb86d/sdks/typescript/packages/client/src/agent/http.ts#L53), [SSE parser](https://github.com/ag-ui-protocol/ag-ui/blob/015baf5dc1504898193f86943b6d85950bacb86d/sdks/typescript/packages/client/src/transform/sse.ts#L20) | POST/fetch/AbortController; parser ignores SSE ID/retry. Abort does not acknowledge server work cancellation. Base connect is unimplemented. No automatic durable reconnect follows. |
| [Enforcement](https://github.com/ag-ui-protocol/ag-ui/blob/015baf5dc1504898193f86943b6d85950bacb86d/sdks/typescript/packages/client/src/enforce/enforce.ts#L50), [verifier](https://github.com/ag-ui-protocol/ag-ui/blob/015baf5dc1504898193f86943b6d85950bacb86d/sdks/typescript/packages/client/src/verify/verify.ts#L938) | Event shape enforcement follows middleware; verifier checks lifecycle/open entities. Static inspection found no request run/thread identity comparison or EOF terminal check in that verifier. Adapter checks are still required; this is not an end-to-end disconnect test. |
| [State reducer](https://github.com/ag-ui-protocol/ag-ui/blob/015baf5dc1504898193f86943b6d85950bacb86d/sdks/typescript/packages/client/src/apply/default.ts#L710) | JSON Patch uses validation and non-mutating application; failure warns and does not assign the patch result. Subscriber mutations run before this, so app callbacks also need scrutiny. No automatic resynchronization was found here. Warning text includes state/patch; redact sensitive diagnostics. |
| [Tool reducer](https://github.com/ag-ui-protocol/ag-ui/blob/015baf5dc1504898193f86943b6d85950bacb86d/sdks/typescript/packages/client/src/apply/default.ts#L550) | Final malformed argument JSON falls back to an empty object for the callback. An empty callback value is not proof of valid empty arguments. Validate raw accumulated argument text before any handler. |
| [Interrupt checks](https://github.com/ag-ui-protocol/ag-ui/blob/015baf5dc1504898193f86943b6d85950bacb86d/sdks/typescript/packages/client/src/agent/agent.ts#L611), [generated schemas](https://github.com/ag-ui-protocol/ag-ui/blob/015baf5dc1504898193f86943b6d85950bacb86d/sdks/typescript/packages/core/src/generated/schemas.ts#L687) | SDK tracks pending interrupts and coverage. Tool parameter descriptions and resume payloads remain arbitrary data; response schema is not itself an approval check. Durable storage/authentication and declared schema validation remain app concerns. |

Pinned [client dependencies](https://github.com/ag-ui-protocol/ag-ui/blob/015baf5dc1504898193f86943b6d85950bacb86d/sdks/typescript/packages/client/package.json#L38)
include RxJS, Zod, JSON Patch, UUID and protocol encoder/protobuf packages. The
[deprecation registry](https://github.com/ag-ui-protocol/ag-ui/blob/015baf5dc1504898193f86943b6d85950bacb86d/DEPRECATIONS.md)
records compatibility translation expiry; do not rely indefinitely on 0.x shims. Repository
[MIT license](https://github.com/ag-ui-protocol/ag-ui/blob/015baf5dc1504898193f86943b6d85950bacb86d/LICENSE)
and source versions were read; installed package integrity and runtime behavior remain untested.

## Historical fixed-event experiment candidate — deferred; do not dispatch

Use an isolated research example and already available dependencies/browser only. A synthetic local
producer emits fixed AG-UI 1.0 events into a bounded adapter for the existing #489–494 host. An inert
custom event named `barocss.screen` carries the complete existing correlation envelope/Spec; no
frontend tool has an external side effect. Do not add a renderer primitive or replace browser polling
in the first experiment. If required official SDK dependencies are absent, record that cell blocked
and propose a separate pinned installation; do not quietly substitute a mock SDK.

Compare the existing authored transport with the adapter on the same five-display form→review→edit
→revised review→confirmed trace, including both user edits. Freeze the exact source/build/fixture/
contract and repeat both arms twice in one environment. Add eleven negative traces: fragmented
payload; wrong/stale correlation; malformed known protocol field; unknown event; invalid Spec;
atomic failing patch; forbidden state path; malformed/unadvertised tool; uncovered/expired interrupt;
producer cancellation with late output; and truncated stream followed by a new run/replayed IDs.
These form twelve named trace groups including the normal trace; combine subcases explicitly rather
than counting them as independent model samples.

Measurable success conditions:

1. Normal trace produces five validated displays with identical host draft summaries, revisions and
   action outcomes in both arms; generated CSS and input/focus checks pass at 1200px and 390px.
2. Invalid/stale/forbidden data commits zero screens and invokes zero handlers; all negative traces
   preserve the last usable screen and authoritative input where one exists.
3. No tool handler runs before complete validated arguments and an allowed host decision; missing,
   expired or fabricated approval never permits an action. Replayed tool IDs cause zero duplicate
   handler effects in the bounded test stub.
4. Failed patch changes zero fields and records a diagnostic. Cancellation/truncation have distinct
   terminal classifications; missing terminal events never count as success. A new run uses retained
   state and active correlation without claiming resumed SSE.
5. Record event bytes/order, protocol outcome, adapter verdict, host snapshot/commit count, action
   ledger, computed styles and paired screenshots. Capture same-clock useful-screen timings with N
   and min/median/max; scripted timings are not model latency or a real-time product verdict.

This is a candidate specification only. No fixed-event replay, dependency installation, paid/CLI
model execution or product integration occurred under #497. A later bounded Issue needs explicit
selection and concrete commands before Execute receives it. Existing #495 and release ownership
remain unchanged.
