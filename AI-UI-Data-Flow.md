# AI UI data flow and stage exit

## Current product boundary

`@barocss/render` is an experimental React library with built ESM exports and type declarations. The [0.12.0 public-package postflight](https://github.com/barocss/barocss/pull/477#issuecomment-5912848789) verifies publication and consumers. It accepts a validated screen specification and a host-supplied component registry, state and actions. It does not call a model. The research host calls the local Codex CLI using the existing ChatGPT login; no OpenAI API key is required for this selected route.

The integrated local contract supports only Layout, Card, Text, Input and Button, with 2–32 reachable nodes and fixed styles. Closed [#488](https://github.com/barocss/barocss/issues/488#issuecomment-5923325853), local merge `0741e486`, adds host-declared text bindings and named actions while retaining `/name` and `save` as defaults. Arbitrary generated HTML, scripts, class strings and CSS are not accepted. [Current product research](AI-UI-Product-Roadmap) records this authored result and closed #489 at local merge `37d67b5e`, which adds the repeated application session protocol. Closed #490 at local merge `96fa880f` adds the runnable browser application and bounded user screen request. #491 Codex adapter preparation is closed at local merge `64053846`; #494 provides the runnable experiment command; #495 awaits direct live authority. Actual generation remains unproven. None of these authored checks is a new live-model observation.

The experiment and Review procedures below are historical records of their respective runs.
Current 2026-10-01 development uses independent Planner/Execute ownership and mandatory local
script verification; Review is inactive. Existing raw evidence and spent live allowances remain
unchanged. A new actual-model experiment needs a concrete fresh packet and direct authority.

## Historical progressive experiment flow

```mermaid
flowchart TD
    A[Frozen scenario, prompt, schema and run profile] --> B[Host sends Codex JSON-RPC requests]
    B --> C[Private original stdout and stderr bytes]
    C --> D[UTF-8 and JSON-RPC parsing; response and identity checks]
    D --> E[Accumulate owned agent message text]
    E --> F[Parse outer response: specJson string]
    F --> G[Parse inner screen: root and elements]
    G --> H[Validate component, style, binding and graph contract]
    H --> I[Registered React components and fixed BaroCSS classes]
    I --> J[Browser measurements, screenshots and action checks]
    J --> K[Host retains input; one save action; next turn in same session]
    K --> B
    D --> L[Reject: preserve original evidence and last committed screen]
    H --> L
```

The JSON response uses two parse steps: an outer object containing a `specJson` string, then the inner screen object. This is an explicit serialization envelope. It does not translate unrestricted prose or generated code into safe UI.

The progressive host has three screen stages. A complete valid accumulated candidate can be previewed. An identical authoritative completed agent item becomes action-ready. Only a successful final turn with matching authoritative items commits the screen and permits the queued action. Incomplete or rejected completion keeps the last committed screen. The host owns input and actions throughout.

The current prompt requests a complete response, not JSON patches. Its partial byte prefixes do not produce json-render SpecStream patches. Preview may therefore arrive too late to offer useful earlier display. That is a measured question, not an assumed benefit.

## Host contract and generation prompt

The inspected complete-response CLI host already sends its screen contract to Codex. `scripts/barocss-render-loop/cli-profile.mjs` puts the allowed five component types, exact properties, styles, `/name` binding and `save` action into `buildCliPrompt`. Initial requests include the user request; resumed requests include the current revision, action and bounded input. This is the frozen two-screen research profile, not a general application contract.

`scripts/barocss-render-loop/output.schema.json` checks only the outer object and its `specJson` string. It does not validate the screen inside that string. The controller parses the inner JSON and calls `validateSpec`; runtime rendering validates again. Prompt instructions help generation, but host validation determines whether a screen can be used. These are source observations, not new model-run results.

The configured application in [#488](https://github.com/barocss/barocss/issues/488) through [#491](https://github.com/barocss/barocss/issues/491) must derive the generation prompt and validation inputs from the same host-owned contract. Each request records the contract version or digest, current revision, bounded input and permitted action. App-defined bindings/actions must be presented consistently to the model and validator. Model output cannot add a binding, handler or transition that the host did not approve.

Integrated preparation tests in #491 reject a valid outer envelope containing malformed or disallowed inner UI and check that configured prompt declarations match runtime validation. A rejected candidate preserves the last valid screen and input. This requirement does not authorize a new live model run or change the historical frozen experiment packets.

## Repeated-session request and result boundary

The integrated #489/#490 application receives `{ kind, sessionId, revision, requestId, action, target, input, screenRequest, signal, contract }` at its injected transport. Results must echo sessionId, revision and requestId and contain one bounded `specJson` string. The host parses/validates that string and checks the destination stage's fields/actions and exact host-owned summaries before committing. `snapshot()` returns detached data. Input updates do not dispatch generation; accepted actions dispatch once. Failed/cancelled updates preserve the previous screen/draft and advance revision; restart invalidates the old session and pending results.

The authored session and actual browser tests are reproducible from `examples/ai-ui/`.
Closed #490 forwards accepted 1–300 UTF-16-code-unit screenRequest text unchanged on initial
and resumed calls; restart clears it. The server validates host/origin/token, bounded bodies
and process-option rejection before dispatch. These tests prove transport/state behavior,
not that a model understood the request. The default generator returns authored fixtures.

The present application flow is:

```mermaid
flowchart TD
    A[Bounded user request and draft] --> B[Loopback server checks]
    B --> C[Host session: contract, action, revision and input]
    C --> D[Injected generator: authored by default]
    D --> E[Correlated envelope and inner JSON parsing]
    E --> F[Renderer contract and host stage validation]
    F --> G[Commit host snapshot]
    G --> H[React Renderer and owned BaroCSS runtime]
    H --> I[User input and allowed action]
    I --> C
    F --> J[Reject and retain last valid screen]
```

Closed [#491](https://github.com/barocss/barocss/issues/491#issuecomment-5923981595), local merge
`640538462e10a8fb95cd286f34c7504d5c3bc240`, implements the Codex adapter, imported packet-controlled
app entry and browser mode labels. buildPrompt sends host declarations, accepted request,
current input/action/stage and a stage template. The same contract and stage rules validate the
inner generated screen. Closed [#494](https://github.com/barocss/barocss/issues/494#issuecomment-5924164317),
local merge `a8cf436634ef5946349ee5ff12985942ba3a06ba`, adds the executable runner and browser evidence
collector with zero model calls. Its private preparation freezes the same committed command,
candidate/digests and request/input edits; --run requires fresh exact direct-owner authority.
No live call is authorized by preparation. Public results must distinguish request transmission,
model generation, validation and useful presentation. The browser timestamp is a navigation-relative
rAF/content/style-check proxy, not physical paint. #494 correlates a separate browser action
send point with useful presentation in the same navigation to report action-to-screen duration.

## Browser CSS lifecycle in the application

Planner inspected committed local develop `0741e4869337234fb3ecdb90482246cf3d6cf7af` for the #490 application boundary. `packages/barocss-browser/src/baro-boot.ts` exports `getRuntime` and `baroStart`. `getRuntime` creates a document runtime on first use, recreates it after destruction and can update its configuration. A later mismatched nonce or constructable option is warned about and ignored; those options must be supplied on first creation. `baroStart` observes the document body with an initial scan and defers boot to DOMContentLoaded if the body is absent. Its document overload does not return the runtime; the host obtains the owned instance through `getRuntime`.

`BrowserRuntime.destroy()` disconnects change detection, cancels its owned garbage-collection work, cleans styles/caches and sets `getStats().isDestroyed`. This is existing runtime behavior. No CSS-core change is selected from this inspection.

[#490 completion evidence](https://github.com/barocss/barocss/issues/490#issuecomment-5923626321)
records actual-browser checks at 1200px and 390px. Planner inspected the integrated tests and
post-merge results: initial/later computed styles, zero CSP violations, disposal/remount and
foreign-runtime preservation passed. The app uses a dedicated BrowserRuntime configured with
nonce and constructable=false at first creation, rather than owning the shared singleton.
This is browser/runtime integration evidence with authored data; it is not model-latency evidence.

## Codex CLI adapter checkpoint

On 2026-10-01, Planner ran only `codex --version`, `codex exec --help` and `codex exec resume --help`. The installed version was **0.156.1**. Both command help pages advertise stdin prompt input (`-`), JSONL events (`--json`), a final-response schema (`--output-schema`) and a final-message file (`--output-last-message`). Resume accepts an explicit session ID. These observations prove local syntax only; no model was started and no new account/model acceptance was established. Recheck the installed version when #491 freezes its exact packet.

The [official non-interactive documentation](https://learn.chatgpt.com/docs/non-interactive-mode) describes JSONL thread/turn events, schema-constrained final output and resuming a specific session ID. A stream of CLI events is not, by itself, a stream of valid visible UI.

The existing complete-response `cli-transport.mjs` reads the Codex UUID from `thread.started.thread_id` and verifies that resumed results retain it. In contrast, #489's `createRequestSession` generates its own host UUID and owns revision/request IDs. Those identity domains are separate. #491 records a private host-to-Codex mapping, resumes that exact validated Codex ID and constructs the host correlation envelope independently of generated screen content. It must never use `--last`, infer equality between the two UUIDs or attach restarted/cancelled host work to an obsolete Codex session. Fake-process tests must use distinct IDs and reject missing/drifting lineage before any new live run is requested.

## Retained data and transformations

Files below refer to the bounded progressive launcher. They are created only when the corresponding stage is reached. A failed startup does not produce a successful turn record.

| Stage | Retained data | Transformation or check | Boundary |
|---|---|---|---|
| Plan | Frozen scenario/prompt hashes, schema, model/effort, candidate/plan/profile hashes | Match reviewed code and exact approved bounds | A plan is not an observed result |
| Authority | Private immutable GO and durable launch/turn reservations | Bind direct human authority and charge failed/uncertain starts | A spent launch cannot be reused |
| Request | `requests.jsonl` with request ID, method and host-send time; scratch schema copy | Record request order; reconstruct prompts and params from frozen contracts and exact reviewed code | Outbound request bodies are not captured in this log; model dispatch is distinct from initialization/session start |
| Transport | Original `stdout.bin`, `stderr.bin`; `chunks.jsonl` with receipt time, byte length and cumulative offset | Fatal UTF-8, newline JSON-RPC parsing and bounded buffers | Bytes are preserved; malformed data is not repaired into a sample |
| Protocol | Raw wire frames, session/turn identity and status in private result evidence | Route validated passive metadata separately; only owned model notifications reach delivery | Account/rate metadata cannot advance UI or grant dispatch |
| Candidate | Accumulated agent text and authoritative final message | Parse outer `specJson`, parse inner `root`/`elements`, run `validateSpec` | Invalid/incomplete candidates never count as accepted UI |
| Screen | Successful `turn-N.json`: ordinal, rowId, kind, timing stages, final items, observations, baseline and spec digest | Verify identical completed text and final turn items; commit one revision | This artifact is absent when a turn does not complete successfully |
| Interaction | Host state/action snapshots and browser checks | Preserve supplied name, queue/release one save, verify next confirmation | Model output does not execute arbitrary actions |
| Visual result | Private browser artifacts/screenshots, viewport/layout/state/action/error checks | Compare renderer and same-session static baseline with the identical valid screen | Saved replay measures reproducibility; synthetic timing is not model timing |
| Aggregate | `report.json`: status, sessions, completed turns, reservations, byte totals, elapsed time, failure and supported statistics | Distinguish attempted, accepted, completed and useful early paint counts | N=0 has no UI latency median/range |
| Public record | English Issue result, accepted commit/integration SHAs, Review verdict and this Wiki | Publish aggregate counts, conclusions, data lineage and limitations | Actual private identities/account values and low-entropy raw digests stay private |

Raw bytes and the derived JSON are separate evidence. Derived screen data removes transport metadata from the UI path; it does not replace the original bytes. Each transform has a validation boundary. Public documentation uses generic shapes, not private model output or account identity.

## Evidence inventory

| Work | Actual data retained | What it establishes |
|---|---|---|
| #458 | 18 verified real responses, nine initial/next pairs, private corpus and paired browser replay | Complete-JSON generation and repeatable same-data renderer comparison |
| #460 | One real two-turn CLI form-to-confirmation calibration session, included in the #458 corpus | Host-controlled interaction with complete responses; do not add this pair twice |
| #461 | Saved #458 response replay; 144 synthetic stage/viewport screens | Deterministic delivery correctness; no genuine model-stream timing |
| #464 | One real failed native startup, original bytes and consumed reservation | Configuration startup failure; zero model/UI samples |
| #466 | Real initialize response and attempted session start, three saved frames and consumed reservation | Initialization success; session creation uncertain; zero model turns/UI samples |
| #465/#467/#468 | Pinned source/schema fixtures, targeted tests and unchanged saved-byte replay | Corrected host preparation; no new native/model samples |
| #469 | Fresh approved actual launch; final aggregate failed, one consumed reservation, initialization and native thread/start responses, zero model requests/accepted profile sessions/completed UI turns | No new model/UI timing sample; profile mismatches and lineage independently accepted; integrated and closed |
| #470 | Three independent and post-merge built-package consumer checks, authored form-compatible data, zero model calls | Local package imports/types/browser state and actions; no new actual model sample |

Do not combine these rows into one timing sample. #458 used an earlier model/profile; saved/synthetic/source-shaped data cannot be counted as new gpt-6.1-sol/high model output.

## Exit from the current experiment stage

The owner approved [#469](https://github.com/barocss/barocss/issues/469) after the [exact runtime Review](https://github.com/barocss/barocss/issues/468#issuecomment-5905476770). Bounds are one launch, two sessions, at most four NEW reservations including failed/uncertain starts, 180 seconds per turn and 720 seconds total, with no retry/fallback. This closes the present measurement stage after the bounded outcome and exact evidence/documentation Review, even if the outcome is negative.

- If real valid outputs and useful earlier paints are observed, record N and same-session timing. A four-turn result supports only this small profile; it does not establish general UI coverage.
- If outputs complete but useful early display is absent, use complete validated JSON for the next demo scope. Do not add patch streaming just to continue experiments.
- If native data remains insufficient or the launch fails, preserve the failure, record one concrete remaining integration gap and verify the next deterministic demo with the existing valid corpus. Do not claim live completion or launch another paid run under this approval.
- A demo stage should replay retained valid JSON, show the resulting form, accept host-owned input/save, and show the confirmation while preserving the last valid screen on a rejected candidate. This makes the present capability reviewable without a new model call.

Planner owns the delivery decision and durable Wiki. Execute owns actual dispatch, data manifest, repository README/results, integration and Issue closure. Review checks exact evidence and data lineage. No automatic larger corpus run, public package release or deployment is authorized by this stage.

## Latest observation: #469

Planner read the final aggregate and request-method metadata without altering the run. Execute reports the actual initialize and native thread/start responses, four notifications and preserved private bytes. The native session response is observed; the allowed profile is not accepted. Its session source is `vscode` where the frozen contract requires `appServer`, and it contains one instruction source where the contract requires an empty list. Model/openai/high/readOnly/no-network/never/auto_review settings match. Instruction contents and identities remain private. This is a profile validation stop, not an observed tool request or approval denial. [Independent outcome/lineage ACCEPT](https://github.com/barocss/barocss/issues/469#issuecomment-5906698564) binds evidence/docs candidate `3d325f146a92a263b78bd0864ef489c44664cadd`. This verdict validates the failed outcome and stage exit, not a session/model/UI result.

Only `initialize` and `thread/start` were requested; no `turn/start` was sent. One reservation was consumed, accepted profile sessions and completed UI/baseline samples are zero. Startup/cleanup took about 6.764 seconds; that is not model latency. No retry or further paid/protocol-preparation loop is selected. The traceable manifest/result docs are independently accepted and [closed](https://github.com/barocss/barocss/issues/469#issuecomment-5906731371), integrated locally at `f2931530193ef6835b1ba27e5aadfd1966793427`. Post-integration plan/corpus/private-preservation checks and 12/12 authored demo tests pass. This measurement stage ends with the bounded negative outcome; the existing complete-response/corpus evidence remains available for the next deterministic demo.

## Next delivery work: local library consumer

[#470](https://github.com/barocss/barocss/issues/470) is independently accepted, locally integrated and closed after #469. [Exact Review](https://github.com/barocss/barocss/issues/470#issuecomment-5907282193) covers `9ef4cc17723e2908e17a578c3f3f4195eaff0c66`; [closure](https://github.com/barocss/barocss/issues/470#issuecomment-5907347535) records merge `eb6b3d96a0d9126c54577377e46442d805592028`. The deliverable is an existing-contract local package build, explicit exports/types, a small usage example and a separate consumer that does not import research-only source JSX. Package privacy and current five-component/state/action boundaries remain intact. This is a concrete consumer milestone rather than another model experiment. No new model call, external download, public publication or progressive transport expansion is authorized. Execute owns implementation and integration; Review owns the exact API/build/consumer verdict.


The package root now exports Renderer, validateSpec and classesFor; type declarations include ScreenSpec, ComponentRegistry and FormState. Output files are dist/index.js and dist/index.d.ts. The local example imports only the package root and React. The host still parses the outer specJson envelope and inner JSON, runs validateSpec, manages the last valid screen/state/actions and starts the BaroCSS browser runtime. Renderer revalidates and throws on invalid data; it does not store a previous screen. Types do not replace runtime graph/ID/text validation.

Independent and post-integration consumer suites each pass 3/3 with no skips. Checks cover strict types, isolated built package/browser input/save/invalid-screen retention/complete updates and a standalone Node import. Page errors and external requests are zero. New evidence uses authored data with zero model calls. Package remains private, ESM-only and prototype-only; no publication/stable API is claimed. Historical README checksum changes are explicit, with original frozen plans/corpus and the retained 18-valid-output baseline preserved. New consumer evidence is bound to this new candidate/merge, not an inherited live-run allowance.
