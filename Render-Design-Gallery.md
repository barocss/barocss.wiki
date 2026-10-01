# Render design gallery

## Purpose and current evidence

The owner requested a cumulative gallery of screen JSON and rendered images on 2026-10-01.
[#496](https://github.com/barocss/barocss/issues/496) is complete and locally integrated at
`67f76a623bcf420491cf06e727a909a5b768b59d`. The local gallery is available at
`http://127.0.0.1:5175`; it has not been deployed to the public Docs site.

Planner inspected local develop `a8cf436634ef5946349ee5ff12985942ba3a06ba`:
`packages/barocss-render/src/contract.mjs`, package README, authored examples and current request host.
A read-only helper validated six existing authored specimens against the current contract: profile
initial/edited/saved and request form/review/confirmed. This establishes schema compatibility only;
this earlier inspection did not establish browser appearance. The completed gallery now has fresh
browser captures from its exact merged build, described below.

## Current design boundary

| Area | Current supported choices | Limit |
|---|---|---|
| Components | Layout, Card, Text, Input, Button | Unknown types/props are rejected |
| Layout | Single column or responsive one/two-column grid; nested valid trees; two gap choices | No arbitrary column counts, widths or positioning in Spec |
| Card | Two padding choices; light/dark tones; optional Card containers | No arbitrary color, border, radius, shadow or background-image props |
| Text | Plain text and labels, 1–300 characters each | No rich-text/heading/typography variants in Spec |
| Input/action | Host-declared text paths and named callbacks, up to 32 unique declarations each | No undeclared handler or generated executable code |
| Graph | Layout root; 2–32 reachable nodes with one parent each | Cycles, missing/unreachable nodes and extra fields are rejected |
| Possible compositions | Information/help cards, text-only metric summaries, forms, preferences, review and confirmation | These are compositions, not new chart/table/modal components |

The rendered appearance combines three different inputs: validated Spec choices, the host's
authored component/style preset, and BaroCSS CSS generation. A gallery must label each input.
Host React components can add fixed utility classes, but that does not make those classes
AI-controlled Spec fields. Arbitrary generated HTML, JavaScript, CSS, class strings and external
URLs remain rejected. Image, Icon, Chart, Table, Modal, checkbox/select/date controls and unrestricted
style tokens are not part of the current package contract.

## Accumulated sample record

Each durable gallery record pairs:

- Stable sample/revision ID, category, feature tags, title and known limitations.
- Exact screen Spec, explicit host contract and synthetic initial state.
- Declared component/style preset and built package/runtime provenance.
- Source kind and source path/SHA; authored, fake and reviewed model-derived records stay distinct.
- Actual 1200px and 390px screenshots, viewport/browser/capture provenance and image digests.
- Validation, input/action outcomes and visible content/style/error results.

Store immutable capture batches separately from source records. Appending a sample or a new capture
must preserve earlier JSON/image bytes and their associations. Missing/conflicting/digest-mismatched
assets are failures, not repaired successful previews. JSON key order and ID-only renames do not
establish design variation. Gallery filtering and detail replay should expose supported choices and
missing capabilities together.

## Existing reusable sources and exclusions

Reusable authored sources include package profile/request examples, `examples/ai-ui/scenario.mjs`,
the prototype initial/edited fixture and the authored saved screen. Adapt them through the built
package root export; the gallery must not depend on historical research adapters. Retain MIT notices
with substantial copied source.

Three committed prototype renderer screenshots are historical authored captures. They cannot replace
new captures from the gallery's exact current build. The historical #458 study has 18 actual valid
model screens and 72 private screenshots. Those files remain private and are not automatically copied
into this gallery. Upstream json-render comparison shots, general BaroCSS HTML design-ceiling shots and
kiosk recordings must not be represented as this renderer's supported output.

## Completed gallery and verification

The gallery supports search, category filters, live replay and inspection of exact Spec, contract,
synthetic state, current input, named local actions, source and desktop/mobile captures.
Its one authored `gallery-v1` preset supplies typography and control appearance. Action labels do
not implement application persistence or business operations; the example records values locally.

The durable dataset lives at `~/.barocss-ai/v3/render-gallery-496-67f76a62/`:

- `index.json` associates versioned sample records with immutable capture batches.
- `samples/ID-rREVISION.json` stores the complete screen record.
- `captures/BATCH/batch.json` stores exact candidate/build/browser/viewport provenance and digests.
- Each capture batch stores paired PNGs at 1200×900 and 390×900 viewports.

Original sample and image bytes are preserved when records are appended. Conflicts, missing images,
corrupt images, mismatched state and incomplete viewport pairs fail validation. A claimed
`model-derived` source remains unverified and cannot replay or produce a successful capture.
All 13 retained records are authored synthetic data; this dataset is not actual model output.

Execute recorded pre/post integration library builds, the three-file gallery suite (6/6 pass),
and `git diff --check`. Tests include actual browser capture, immutable append, filtering, input and
current action values, overflow/CSP/external-request checks and owned-runtime cleanup. Planner
independently reloaded the retained dataset through its digest/provenance validator, confirmed
13 records / 26 images / two batches, opened the live gallery and inspected an actual capture.

Reproduction commands are in `examples/render-gallery/README.md` on local develop. The live server
uses the clean exact checkout `~/.barocss-ai/v3/wt/verify-496`. Completion evidence:
[#496 result](https://github.com/barocss/barocss/issues/496#issuecomment-5924774014).

## Execution and decision boundary

#496 delivered 12 authored specimens across six categories and 24 actual Chromium images.
The retained append adds one specimen and two images: **13 samples, 26 images and two immutable
batches**. Both batches use capture SHA `67f76a623bcf420491cf06e727a909a5b768b59d`.
It adds local start/append/capture commands, live replay and durable provenance, with no model calls,
new renderer API or publication. Future curated model-derived records may be accumulated only with
explicit source/privacy review; a caller's model label alone is not proof of actual generation.

[#495](https://github.com/barocss/barocss/issues/495), the exact five-display Codex experiment, still
needs the direct owner's pending approval. Gallery work does not grant it or change its frozen
candidate. Public gallery/Docs deployment belongs to a later release scope. Missing design primitives
should be selected from observed gallery gaps and actual user scenarios, rather than silently adding
components to make screenshots appear broader.


## Relational workflow improvement — completed locally

Owner request (2026-10-01): improve the simple gallery using complex related data and working
operations. [#498](https://github.com/barocss/barocss/issues/498) is closed (`v3:done`) and locally
integrated at `0c1d3c828e2e58e3b6035a85b107b94bef0e34a0`. The owner’s composite business UI
clarification was delivered within the same Issue. Historical first-milestone captures remain
preserved; final committed-head results are recorded below.

The bounded scope is two authored workspaces: Orders joins customers/products and implements
search, status/customer filters, date/total sort, selected detail and allowed local status changes;
Projects joins assignees/subtasks and implements grouped task views, due-date sort, search/filter,
selection and guarded task/subtask changes. Fixtures contain 40–64 orders and 20–32 tasks plus
linked entities, long bilingual text, optional values, missing dates/assignees and empty/error cases.
Per-workspace views and mutations survive workspace/specimen changes within a browser session.

Orders becomes the improved landing page: functional left navigation, top search with status/customer
filters, a central paginated six-column table with row selection and atomic permitted bulk status
actions, and a right detail panel with overview, line-item and status-history tabs. These regions
share host state; filters, selection, selected sets, tabs and mutations survive workspace switches.
Mobile rearranges rows into usable labelled records and stacks the detail panel.

Existing five-type Specs remain unchanged. Native semantic Table/navigation/tabs/filter/selection
controls belong to the authored host, not the public render Spec. Substantive summary/detail and
project panels use the built-root Renderer, each validated and bounded to 32 nodes/declarations,
with at most four identified panels per workspace. Inspectable Spec/contract/state and explicit
host/preset attribution prevent a richer host from overstating renderer capability. Domain data
and projected workflow evidence are separately versioned; original JSON/image bytes and initial
capture invariants stay intact.
The baseline gallery remains on 5175; a new loopback host defaults to 5176 and does not stop it.

First milestone: the working composite Orders screen at a new URL with durable 1200×900 and
390×900 PNG paths. Evidence must cover filter → row selection → detail/tabs → status mutation,
simultaneous counts/table/detail changes, atomic bulk rejection and preserved view state. Existing
Library screenshot transfer is reported when available and does not block implementation.
The authoritative Issue contains full acceptance and
mandatory pre/post verification. No new public renderer/API, models, dependencies, remote product
push/PR/deployment/release or AG-UI follow-up is authorized by this improvement.


### Historical first composite Orders checkpoint

Execute recorded the first Orders workspace at `http://127.0.0.1:5176` in
[#498 milestone evidence](https://github.com/barocss/barocss/issues/498#issuecomment-5926249597).
Planner independently received HTTP 200 from both 5176 and preserved baseline 5175, inspected the
actual desktop/mobile images, and checked all eight PNG and canonical JSON association hashes.
The separate artifact validator also passed. This does not replace final implementation tests.

Durable artifacts: `~/.barocss-ai/v3/render-workflows-498-orders-composite/`.
`workflow-index.json` associates eight PNG/JSON pairs for normal, rejected transition, mutated and
empty-search states. `orders-normal-1200.png` and `orders-normal-390.png` show the composite
workspace; these are full-page screenshots taken with 1200×900 and 390×900 viewports, so PNG height
can exceed 900. Records include state, current projected Specs/contracts, fixture/build/preset
digests, browser observations and operation traces. The observed panels contain 7–12 nodes each.

The data includes 48 fictional orders, 12 customers and 16 products. Execute reports actual
related-name filtering, selected line details/totals, rejected transitions, status/count/list/detail
updates, atomic valid bulk changes and view-state preservation. Recorded before/after counts change
from 24 queued / 12 packed / 12 dispatched to 23 / 13 / 12 after one permitted mutation.
All eight records report no horizontal overflow and zero page/CSP/external-request errors.

These historical captures came from the working tree based on `67f76a62`, bound to bundle hashes;
they do not claim that the new implementation was committed or integrated at that base SHA. At
that checkpoint, Projects, mixed-status bulk rejection, density refinements, final committed
captures and pre/post integration gates were unfinished. The completion below supersedes that
status without changing those earlier bytes. No actual model generation or public deployment occurred.


### Completed Orders and Projects gallery

[#498 final evidence](https://github.com/barocss/barocss/issues/498#issuecomment-5926408985) records
task `92ce8f8d63a6a3e68799b6bbb1034f67a489f8ee` and local merge
`0c1d3c828e2e58e3b6035a85b107b94bef0e34a0`. The live host at
`http://127.0.0.1:5176` runs from the exact clean `~/.barocss-ai/v3/wt/verify-498` checkout.

Final durable directory: `~/.barocss-ai/v3/render-workflows-498-0c1d3c82/`.
`workflow-index.json` associates **18 immutable PNG/JSON pairs**, all with the exact merged SHA:
Orders normal/error/mutated/empty/mixed-bulk-error and Projects normal/error/mutated/empty, each
at desktop and mobile viewport sizes. Representative images are `orders-normal-1200.png`,
`orders-normal-390.png`, `projects-normal-1200.png` and `projects-normal-390.png`. Full-page PNG
height can exceed the 900px viewport. Existing preliminary and original gallery files remain intact.

Delivered data: 48 fictional orders, 12 customers, 16 products, three projects, 24 tasks and six
assignees. Both screens implement related-data search, combined filters, stable sorting, pagination,
selected detail and permitted local mutations. Orders includes real detail tabs, known-ID/revision
checks and atomic mixed-status bulk rejection. Projects includes grouped tasks, due-date/null handling,
subtask changes and guarded completion. Queries, filters, page, selection, Orders checked set/tab and
accepted entity changes persist across workspace/reference switches; reload resets the session.

Execute's mandatory pre/post checks passed: library build, 12 workflow tests, six original gallery
tests and diff check. Planner independently confirmed closed/v3:done status and the local merge,
validated all 18 artifact associations using the evidence validator, confirmed their candidate SHA,
inspected actual final Orders/Projects desktop and Projects mobile images, and received HTTP 200
from both 5175 and 5176. All final records report no overflow or page/CSP/external-request errors.
This independent inspection complements the scripted operation/runtime checks; it does not claim
additional live-model evidence.

The host table/navigation/tabs/controls and authored preset remain distinct from substantive
validated Renderer panels. No public renderer contract or package API changed. Original 13/26
gallery data, stopped AG-UI work, blocked #495 and existing Release ownership are preserved.
Zero model calls/downloads/private imports/public deployment occurred. Reproduction and append/
capture commands are in `examples/render-gallery/README.md` at the exact local merge.
