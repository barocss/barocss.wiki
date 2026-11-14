# BaroCSS

CAD documentation and development have moved to the [BaroCSS CAD wiki](https://github.com/barocss/cad/wiki).

[Dedicated Studio Execute chats and ownership](Studio-Execute-Operations) — owner-authorized startup on 2026-10-17; Rendering first, four separate app paths.

## Four Studio planning — 2026-10-17

[Rendering / Game / World / Virtual roadmap](https://github.com/barocss/barocss/wiki/Studio-Product-Roadmap) · [First step: CAD → new Rendering Editor](https://github.com/barocss/cad/wiki/CAD-to-Rendering-Connection-Plan).

Planning only. New Rendering Editor replaces the legacy Render Editor direction. CAD Studio is excluded except for engine and data contracts. No implementation or deletion starts from this publication.

[CAD Editor precise roadmap](https://github.com/barocss/cad/wiki/CAD-Editor-Product-Roadmap) · [Render Editor precise roadmap](Render-Editor-Product-Roadmap) — new module packages and separate shadcn apps.

[CAD and Render Editor architecture proposal](https://github.com/barocss/cad/wiki/3D-Editor-Architecture) — source-backed roles and first workflows in #1029.

[Development source and published entry conventions](https://github.com/barocss/cad/wiki/3D-Library-Development-Conventions) — owner-approved #1010 conversion, implementation pending.

[Module-owned Issue selection](https://github.com/barocss/cad/wiki/3D-Library-Execution-Queues) · [Canvas2D detailed product specification](Canvas2D-Product-Specification) · [Canvas2D product roadmap](Canvas2D-Product-Roadmap)

[Current Integration roadmap and continuous delivery](https://github.com/barocss/cad/wiki/3D-Library-Integration-Roadmap) · [Current integration operating proposal](https://github.com/barocss/cad/wiki/3D-Library-Integration-Proposal) · [Six-module progress](https://github.com/barocss/cad/wiki/3D-Library-Progress)

# BaroCSS

[Current cross-Execute progress and exact dependencies](https://github.com/barocss/cad/wiki/3D-Library-Progress)

## Own public 3D library family — current direction

[Product vision and goal #660](https://github.com/barocss/cad/wiki/3D-Library-Product-Vision) · [Living API/status specification](https://github.com/barocss/cad/wiki/3D-Library-Specification) · [Implementation backlog](https://github.com/barocss/cad/wiki/3D-Library-Backlog) · [Physics product roadmap](https://github.com/barocss/cad/wiki/Physics-Product-Roadmap). Editor, gallery and demo apps verify independent libraries. Commercial CAD #503 remains the deeper CAD work.

- [CAD manual](https://github.com/barocss/cad/wiki/CAD-Manual) and [GPU manual](https://github.com/barocss/cad/wiki/GPU-Manual).
- [Native Loader and interop manual](https://github.com/barocss/cad/wiki/Loader-Manual) · [Detailed Loader product roadmap](https://github.com/barocss/cad/wiki/Loader-Product-Roadmap).
- [Physics manual](https://github.com/barocss/cad/wiki/Physics-Manual). The [Motion manual](https://github.com/barocss/cad/wiki/Motion-Manual) is retained as history.
- [Canvas2D module plan](Canvas2D-Module-Plan) and [Viewer module plan](https://github.com/barocss/cad/wiki/Viewer-Module-Plan), explicitly owner-assigned664/665.

Viewer pose migration [#749](https://github.com/barocss/barocss/issues/749), independent Motion retirement [#750](https://github.com/barocss/barocss/issues/750), and Physics v0 [#751](https://github.com/barocss/barocss/issues/751) are locally integrated. The next Physics work follows the ordered roadmap. No Physics npm publication or professional simulation validation is reported. New functionality, validation work and consumer adoption use GitHub Issues.

## Historical checkpoint records

The chronology below preserves oldevidence andformerassignments. Earlier private-only/app-only/activeissue descriptions are supersededbycurrentgoal660 andlive specification.

---

Direction: [Vision](Vision) · [Human directives](Human-Directives).

## Working CAD prototype

[Open the Box workspace](http://127.0.0.1:51208/workspace.html#box): create, edit dimensions, orbit, save native intent, reopen and edit again. Prototype546 build/actual browser run passed; broad validation is deferred by direct owner. GPU implements CAD edge display560 next; CAD implements filled region preview562.

## CAD and GPU manuals

- [CAD feature manual](https://github.com/barocss/cad/wiki/CAD-Manual): source/parameters, geometry/D1, profiles/arcs, extrusion, topology/solids, preview/workspace, projects/history, editable feature documents, IGES/STEP and sketch constraints.
- [GPU feature manual](https://github.com/barocss/cad/wiki/GPU-Manual): scene language/styles, compiler/diagnostics, mesh packets, cameras/orbit and renderer lifecycle.
- [CAD → GPU transfer manual](https://github.com/barocss/cad/wiki/CAD-GPU-Manual-Transfer): actual geometry/packet/units/indices/normals/bounds and resource lifetime.

Each page records usage, executable examples, expected output, input/errors, limits and evidence. Availability distinguishes planned, active, native verified and fully integrated features. Both packages remain private experimental.

Current engine direction: [CSS GPU and CAD engines](https://github.com/barocss/cad/wiki/CSS-GPU-and-CAD-Engines), [native modelling specification](https://github.com/barocss/cad/wiki/CAD-Native-Model-Spec), [agreed feature inventory](https://github.com/barocss/cad/wiki/CAD-Feature-Backlog) and [goal #503](https://github.com/barocss/barocss/issues/503). The current verified gallery/camera checkpoint is #556 at `1e887191`; local root has canvas + Example, with existing authoring tools at `/workspace.html`. GPU is serially integrating native #553/#554/#555/#557/#558; CAD implements bounded driving axis dimensions #559. These active tasks are not completed application features. Render/kiosk/release and #495's live-model boundary remain separate.

Transport research: [AG-UI and the current AI UI host](AG-UI-Research) — completed source audit
([#497](https://github.com/barocss/barocss/issues/497)). Owner ended this research; follow-up is deferred.

Current design scope and sample accumulation: [Render Design Gallery](Render-Design-Gallery).
[#496](https://github.com/barocss/barocss/issues/496) delivered a local gallery with 13 authored
samples and 26 actual desktop/mobile captures at local merge `67f76a62`. It is independent of
the pending live-model experiment. The current Spec supports five component types and fixed styles.
[#498](https://github.com/barocss/barocss/issues/498) is complete at local merge `0c1d3c82`.
The composite Orders and Projects workflows run on local port 5176 with 18 committed-head
desktop/mobile PNG/JSON pairs. Pre/post builds and 12 workflow + six baseline tests passed.
Host table/navigation/tabs remain distinct from validated Renderer panels; public deployment is
not claimed. Original 5175 gallery and 13/26 records remain unchanged.

Current product planning (2026-10-01): [Interactive AI UI product research](AI-UI-Product-Roadmap).
[#488–#494](AI-UI-Product-Roadmap) preparation is closed and locally integrated. #494 passed 47
checks with zero actual model calls. [#495](https://github.com/barocss/barocss/issues/495) holds the
exact five-display actual experiment, blocked until a fresh direct owner's decision.
This queue expands the existing profile-only flow into repeated host-controlled
interactions. Current development uses Planner and Execute, local commits/integration and
mandatory scripted validation; Review is inactive. Final publication belongs to Release Work.

BaroCSS generates utility CSS from class names. The project provides `@barocss/kit` for CSS generation, `@barocss/browser` for browser use, and `@barocss/server` for server use.

## Recorded publication checkpoint (2026-09-30)

As verified on 2026-09-30 UTC, **0.12.0** was npm `latest` for kit/browser/server/render. [Release PR #477](https://github.com/barocss/barocss/pull/477) merged to main4f63396f. The original OIDC run accepted all four publications but failed its bounded visibility verifier; all four public records, integrity-checked canonical tarballs, exact-main tags and Releases were [reconciled](https://github.com/barocss/barocss/pull/477#issuecomment-5912648976). A requested rerun was cancelled before a second publication step. [Fresh consumer postflight passed](https://github.com/barocss/barocss/pull/477#issuecomment-5912848789). [#478](https://github.com/barocss/barocss/issues/478) is now closed; its closure alone is not proof of every originally planned Docs gate. Subsequent publication/deployment evidence belongs in [Release Status](Release-Status) and the existing Release Work. Render remains an experimental five-component React renderer; published artifacts do not establish live model output quality.

The earlier recorded Docs checkpoint served **0.11.2** install examples. [Docs promotion #455](https://github.com/barocss/barocss/pull/455), its [Pages deployment](https://github.com/barocss/barocss/actions/runs/36322856669), and [live checks](https://github.com/barocss/barocss/pull/455#issuecomment-5856338460) passed. This is historical evidence, not a fresh live-site check. The explicit published-version setting prevents install links from advancing before npm packages are available.

## Evidence and research

The [Compatibility Matrix](Compatibility-Matrix) reports selected, version-specific comparisons and their limits. It is not an overall compatibility score. [Discussion #70](https://github.com/barocss/barocss/discussions/70) records the version policy.

[AI UI Research and PoC](AI-UI-Research-and-PoC) separates measured runtime and model-output evidence from proposed work. [Discussion #69](https://github.com/barocss/barocss/discussions/69) tracks the original research question.

[AI UI Data Flow](AI-UI-Data-Flow) maps retained raw bytes, validated JSON, host state/actions and browser artifacts. It also defines the bounded experiment exit and next demo decision.

[Lism CSS Research](Lism-CSS-Research) records the owner-supplied framework’s property/variable
syntax, layout intent and AI documentation channel. Findings are source-based; adoption and
renderer contract changes are not implied.
