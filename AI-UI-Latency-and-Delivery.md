# Useful screen latency and delivery boundaries

LATER question: [Discussion #492](https://github.com/barocss/barocss/discussions/492).

Source research checkpoint: **2026-10-01, Asia/Seoul**, inspected local develop
`ae9e3fb9c8ae4df48667b4f5b480670871f254b3`. This uses current source and existing recorded
outcomes. It adds no model call or timing sample.

## Current paths

| Path | When screen data can reach the browser | Action boundary | Evidence limit |
|---|---|---|---|
| Complete-response CLI route, #460 | After process close, successful turn and final-message/file checks | Host revision and one allowed save | Actual two-response proof, no progressive delivery |
| Progressive host, #461 | Complete outer envelope and complete inner contract-valid screen, even when deltas arrive | Completed item may queue an action; matching authoritative turn completion releases it | Authored/synthetic correctness, no useful actual early display |
| Native attempt, #469 | No screen reached delivery; profile rejection preceded model turn/start | No action/model sample | Zero accepted model/UI turns |

Source locations: `scripts/barocss-render-loop/cli-transport.mjs` and
`scripts/barocss-render-progressive/delivery.mjs`. The former returns after final checks.
The latter's `readScreen` parses `specJson` twice, then validates the complete graph. Truncated
JSON prefixes do not become previews. Receiving streamed events alone cannot prove that the
current UI is useful before completion.

This is a **source-based inference**, not a measurement of time spent in transport, parsing,
React or BaroCSS. Actual #460 observations remain first visible screen 10,364 ms and
action-to-next visible screen 8,139 ms, N=1 each, in its
[accepted run evidence](https://github.com/barocss/barocss/issues/460#issuecomment-5862705075).

## Required observation fields

| Field | Meaning | Producer / qualification |
|---|---|---|
| requestAccepted | Host accepts request or revision-bound action | Server monotonic clock |
| firstByteReceived | First transport bytes for the turn | Server clock; not visible UI |
| firstValidCandidate | Full candidate passes the declared contract | Server clock; not paint |
| firstUsefulPresentation | Required content and style checks present in browser | Browser clock; state presentation/paint measurement method |
| committed | Matching authoritative completed turn accepted for one revision | Server clock |
| actionReleased | Queued/committed action dispatched once | Server clock, if applicable |

Unavailable fields are null/not observed, never zero latency. Associate each with revision,
action kind and authored/saved/actual mode. Preserve raw transport and derived validation data
separately. Do not subtract server/browser clocks without a measured mapping. Report durations
within one clock domain or document the correlation method. A requestAnimationFrame callback
alone is a presentation proxy; it does not prove compositor paint, correct CSS or useful content.

Current #491 preparation must measure valid generated structures using the accepted spec root
and declared Layout/Card nodes. Literal fixture layout/card IDs and the presence of a Card are
not host requirements. A supported structural variant must not silently lose presentation data.
The browser userActionSent timestamp, if recorded, is distinct from server actionReleased.
Initial generation, rejected actions and cancellation before dispatch have no released action;
restart must not carry an obsolete click or action timestamp into a new lineage.
These are open preparation criteria, not claims that the adapter has passed them.

Predeclare scenario requirements: meaningful text, required input/choices, expected styles
and clear pending/ready state. An empty root, spinner, raw token or merely parseable fragment
does not satisfy useful first screen. Initial/action-triggered screens need separate samples.
Use counts and same-session baselines; avoid cross-session or cross-machine speed claims.

## Product sequence and next decision

[#488](https://github.com/barocss/barocss/issues/488) extends allowed fields/actions;
[#489](https://github.com/barocss/barocss/issues/489) extends repeated sessions;
[#490](https://github.com/barocss/barocss/issues/490) supplies the browser application.
The [#491 packet](https://github.com/barocss/barocss/issues/491) must carry these observation
fields and preserve actual/authored distinctions. Preparation invokes no model.

Then determine whether the installed selected transport exposes useful candidates early.
Complete validated responses remain the demonstrated route. If another output grammar or
helper is needed, compare it with complete-response delivery using the same scenario, final
screen and environment. Tie actions to authoritative commits and test invalid-final rollback.
This page selects no CSS-core API, app-server repair, paid allowance, upgrade or implementation.

The requested realtime product remains incomplete until actual repeated interaction and
honest first-useful-screen evidence establish the supported experience.
