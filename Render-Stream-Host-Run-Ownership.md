# Render Stream host ownership during delayed final admission

Status: planned next bounded example for the existing Execute Render Stream lane. No implementation, API expansion, durable storage or live-model proof is claimed.

## Actual gap and duplicate audit

#1366 is now adopted at d8a1bbcd with shared importer registration618d9dca. Its public createCompiledResponse receives identity,contract,source,signal,includePreview andacceptFinal. Source/output validation precedes acceptFinal; cancellation races its awaited callback and cannot undo arbitrary callback side effects. The host owns current-run authority and atomic/idempotent save. Native1366 proves one authored run, EOF-only final, duplicate409 and cancel/invalid-tail retention. It does not establish a delayed previous run's final callback cannot replace a newer accepted host state.

Fresh all-state render-stream+final, stale+final+stream and host-run searches found no matching leaf. Existing1352 is component-data Fetch host reuse, not this delayed host admission;1338 is an existing Render example's same-revision form synchronization. Preserve both completed research and pending1338 scope. This example reuses the actual existing package and does not reimplement its transport.

## Ownership and before-code freeze

Execute Render Stream owns only NEW examples/render-stream-package/host-run-ownership/**. No package/source/manifest/root/lock/compiler/runtime/other-example change. Choose a clean parent containing actual1366 code and registered importer. Freeze exact paths, current package source/emitted/DTS, two literal source inputs, identity/revisions, delay and cancellation boundaries, host accepted-state/CSS/input/Save-ledger schema, exact callback result/error precedence and one actual flow before code.

## Smallest functional contract

One host starts authored run A and lets its valid source reach EOF while its acceptFinal callback is held before any host mutation. Start run B with a different actual identity; cancel A through the owned signal/current-run transition. B reaches valid EOF and the host accepts its complete data once. Release A's held callback afterwards. A must check its received owned signal and current-run token immediately before any side effect and return false/refuse without overwriting B or adding a Save. The host also refuses a duplicate current final admission.

Both responses come from real createCompiledResponse and normal public decoding/compiler APIs. Host guard code stays explicit and small. No adapter rollback, package-owned database/authentication or guaranteed durable save is inferred. Use a bounded in-memory accepted/Save ledger and label it as such. Preview and local input/CSS retention follow the existing authored example; a controlled delay is test orchestration, not production latency evidence.

## One actual acceptance

Build/type or syntax-check only affected example code with actual emitted package imports; then one authored local HTTP Fetch/browser flow. Record real source reads, EOF, callback entry, signal transition, current identity, final admissions and ledger writes before assertions. Observe useful preview for A; delayed old admission; B current acceptance/once Save; released A refusal with B screen/CSS/input/data unchanged; duplicate rejection; Dispose/abort/listener/server cleanup. Include one invalid-tail control without a new host state. No source/model network service or broad prior campaign.

Keep exact first failure and partial receipts; repair only concrete host/harness faults at a new clean child before a new bounded attempt. Freeze limits from actual existing protocol and chosen files. Do not retune package constants or add more core lifecycle abstractions. Native example completion, exact local adoption, currentRoot1254/674 and publication remain separate.

## Excluded scope

No hostile-code execution/isolation, production CSP/auth, persistent storage, distributed ordering, actual model calls, UI Compiler or Runtime composition, optimistic server transaction, new public client/controller API or release. The later opaque JSX package composition remains a different roadmap requirement.
