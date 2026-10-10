# Package documentation portal

Direct owner request, 2026-10-10: create one existing-project Execute Manual for public-facing package documentation. This specific new Work is authorized; it does not authorize other permanent Works, automations or deployment. Owner also requests Issue backlog cleanup. English docs/Issues/Wiki; concise Korean user messages.

## Existing source and chosen architecture

Existing apps/barocss-docs is VitePress^1.6.4 for @barocss/kit/browser/server with its own published-version pins and Pages workflow. Keep those files, routes, deployment and Release0.12.2 evidence intact. Its local published-version.json is0.11.2; this snapshot is not a claim of latest registry version. Do not silently update release examples while building new manuals.

Build ONE local package documentation portal in apps/library-docs, using the same VitePress major/platform. The application is private:true; library public configuration is unrelated. Workspace apps/* already covers it. Reuse existing dependency/cache/runtime where available; Integration alone reconciles root importer/lock/policy changes. No Fumadocs/Astro rewrite, new editor framework, version-upgrade campaign or separate site per library is needed for this contract. Domain/hosting changes require later explicit release/deployment authorization.

Current manifest inventory has12 packages: @barocss/kit/browser/server, render, gpu, cad, cad-interop, canvas2d, viewer, physics, cad-editor, render-editor. CoreCSS entries link existing BaroCSS guides; nine remaining entries get real package sections. Source is current local integration manifest/public exports, package README/examples and retained actual Issue/Wiki evidence. Retired independent Motion stays historical; GPU caller-time clips and Viewer derived poses retain their actual owners. Spatial/Interaction are capability requirements until real packages exist; do not invent npm packages or active links.

## Product information structure

Home/library catalog, search, package navigation and shared coordinate/unit/ownership/version/status concepts. Each new package has overview, real quick start, practical guides, supported API/entry reference, runnable examples or honestly labeled references, actual limits/errors/lifecycle and compatibility/version notes. CAD/source/native geometry, derived mesh/GLB/pose and renderer images are distinct. Module reference includes API names/signatures/parameters/return types/errors, ownership/copies/IDs/coordinate frames, declared budgets and actual support boundary. Keep private verifier internals and raw Issue logs out of ordinary tutorials; links can supply implementation provenance.

Wiki remains roadmap/decisions/evidence and maintainers' working knowledge; the site is task-oriented user documentation. Do not mirror every Wiki paragraph or scatter contradictory API contracts. Module owners keep semantics/examples; Manual curates cross-package guides/reference/navigation and tracks missing docs in matching GitHub Issues. Public entry symbols come from actual manifest exports/source/declarations, not private helpers or unqualified native branches. Optional future API generation must use a bounded actual public-symbol surface; no blanket generated prose claiming undocumented support.

Current locally public-configured experimental engines are NOT automatically npm-published. Use real local workspace/source-first development examples and exact compiled publishConfig entry where actually verified. Published npm/CDN instructions require verified actual publication evidence; otherwise state local/experimental. Keep API available, native built/run, locally adopted, consumer verified and published stages distinct. Renderer1183/1184 and planned features are not current supported quickstarts. Do not claim full CAD/commercial/Three.js parity.

## Delivery roadmap

M0: exact manifest/public-entry inventory and page map at a fixed actual local SHA; reuse matching documentation Issues. M1: runnable portal, all12 honest catalog entries, package sections/nav/search and meaningful initial GPU/CAD/Loader usage pages with actual supported imports. A homepage or empty sidebar is not complete documentation. M2: complete new-package quickstarts/guides/examples/API entry reference and conceptual cross-package workflows; owner-supplied examples are verified in a short scoped flow. M3: maintain actual symbol/content drift checks, missing function docs and examples as bounded Issues while modules evolve. Authors choose ready order; no Planner FIFO or approval gate.

Execute Manual owns ONLY apps/library-docs/** and its directly claimed app-local docs scripts/assets/config/package.json. It may directly update Manual roadmap Wiki and documentation Issues. It must not alter other package source/manifests, old CSS docs/site, integration checkout, shared/root lock/workflows/static/policy or approved release pins. Propose necessary minimal root changes with exact evidence to sole Execute Integration. Use a clean isolated managed worktree from actual local develop; never reset/stash/clean shared dirtyWIP. Up to2 transient native helpers with disjoint content versus site/config ownership. No other permanent Work.

## Before-code and actual acceptance

Freeze a bounded first Issue with exact parent, owned app paths/routes/content/API versions/dependencies and one flow. VitePress may not be installed in integration: resolve actual supported Node22+runtime/deps, do not assume cache presence. App-local package scripts: dev=vitepress dev docs, build=vitepress build docs, preview=vitepress preview docs. Integration reconciles minimal root lock/importer separately; no full install/package/workspace validation campaign.

Actual affected docs build must pass; ONE short real browser run checks home→package overview→quickstart→API/example, package switch, local search and internal anchor/link navigation, keyboard navigation/basic layout and no live page errors. Execute one meaningful selected existing public-API snippet/consumer at a declared available source/emitted version; do not replay all module suites/galleries or treat successful Markdown generation as API validation. Record first failures and concrete repairs, exact native SHA and actual limitations in the Issue; hand one immutable completed delta to sole Integration and continue next ready docs Issue.

No product push/PR/npm/deploy/Pages workflow activation/domain change, broad units/readers/packed/archive/fullrepo/wholegallery/Review, model/supervisor/schedule change. Local site preview plus real supported documentation is the initial prototype checkpoint; publication is separate.

## Manual execution checkpoint — 2026-10-10

- First bounded child [#1248](https://github.com/barocss/barocss/issues/1248) freezes M0/M1 before code, from clean local Integration commit `5f5ad866205a21510ac69552e704cc162fa253b5`.
- Isolated managed checkout: `/Users/user/.codex/worktrees/library-docs/barocss`. Only `apps/library-docs/**` is owned. Shared dirty Render metadata and kiosk recordings are excluded.
- Exact clean-parent Render manifest is `0.12.0`, dist-only. The inherited shared working-file prototype version is not the source snapshot.
- Actual reusable VitePress runtime is `1.6.4`; Node `22.22.0`. No framework upgrade or dependency installation. Sole Integration will reconcile the minimal app importer separately.
- M0 manifest inventory exists for all12packages. M1 content/build/browser evidence is in progress. Source material compiler/validation/lowering and syntax refusal ran with222own source inputs and0dist; that CPU flow does not prove rendering.
- First VitePress build correctly refused24links while content helpers were still writing pages. Complete content before retry; retain normal dead-link enforcement.
- No local adoption, site publication or registry release is claimed by this progress note. Next ready documentation scope is exact public-symbol reference and bounded drift maintenance after the portal checkpoint.
