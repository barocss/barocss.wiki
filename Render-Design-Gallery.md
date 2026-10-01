# Render design gallery

## Purpose and current evidence

The owner requested a cumulative gallery of screen JSON and rendered images on 2026-10-01.
[#496](https://github.com/barocss/barocss/issues/496) prepares a local implementation; this page
does not claim that the gallery or its initial captures already exist.

Planner inspected local develop `a8cf436634ef5946349ee5ff12985942ba3a06ba`:
`packages/barocss-render/src/contract.mjs`, package README, authored examples and current request host.
A read-only helper validated six existing authored specimens against the current contract: profile
initial/edited/saved and request form/review/confirmed. This establishes schema compatibility only;
new gallery browser captures are still required.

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

Each durable gallery record should pair:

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

## Execution and decision boundary

#496 starts with at least 12 authored specimens across six categories and 24 actual-browser images.
It adds local start/append/capture commands, live replay and durable provenance, with no model calls,
new renderer API or publication. Future curated model-derived records may be accumulated only with
explicit source/privacy review; a caller's model label alone is not proof of actual generation.

[#495](https://github.com/barocss/barocss/issues/495), the exact five-display Codex experiment, still
needs the direct owner's pending approval. Gallery work does not grant it or change its frozen
candidate. Public gallery/Docs deployment belongs to a later release scope. Missing design primitives
should be selected from observed gallery gaps and actual user scenarios, rather than silently adding
components to make screenshots appear broader.
