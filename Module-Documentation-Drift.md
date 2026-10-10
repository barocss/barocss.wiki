# Current module documentation drift

## Source-backed findings — 2026-10-10

Observed canonical local Integration head: `02bf0206a5850649cdba6f58d7523f48ea3738ff`. The native Manual portal #1248 already follows actual public source rather than outdated prose. Manual #1259 owns its app-local public signature/drift reference; module READMEs remain module-owned.

Two current README statements contradict the actual public implementation:

- Canvas2D README's polygon-mask section says current snapshots are v26 and editable reconstruction admits v6–v26. Actual schema and display-tree snapshot creation use Scene29. Retain each historic version-specific mask refusal contract, but state the current snapshot and actual admitted reconstruction versions from source.
- CAD Editor README earlier complete-source and pole editing paragraphs describe Curve editing as absent/read-only. Later README section describes actual original Curve pole handles; public session/type source exposes `stageCurvePoleField`. Reconcile the earlier general statements with the actual supported original Curve edit/apply/history/file contracts. Preserve genuinely unsupported and hidden/read-only profile limits; do not replace every occurrence of read-only.

## Bounded ownership and acceptance

Canvas2D owns only its package README correction. CAD Editor owns only its package README correction. Both use a linked documentation Issue and may select this work after their active feature by their own roadmap order. No package runtime, exports, schema, root/lock, workflow, old CSS docs or release change is required. Execute Integration alone serially adopts exact native documentation deltas.

Acceptance is a small source/README consistency review against a pinned current parent, using existing original implementation/run receipts. No additional product runtime or broad test campaign is needed for these prose corrections. Scope the current supported profile and historical limitations accurately; documentation must not promote public types or native proof into unrun consumer/physics/graphics acceptance.

Manual's app-local drift tooling may detect these inconsistencies, but does not take module ownership. This work does not authorize npm/site/product publication.

## Canvas2D frozen subclaim #1260

Canvas2D subclaim for shared #1260, frozen before product edits.

Exact clean adopted parent 9b439af896ac707c0fa23c5d2f8b749d2d62c92f; branch codex/canvas2d-1260; managed checkout /Users/user/.codex/worktrees/canvas2d-readme-1260/barocss. Own ONLY packages/barocss-canvas2d/README.md. CAD owns its separate README. Native1249/1258 remain immutable and unadopted; prior1245 closure and1254/674 deferred acceptance remain recorded.

Pinned source evidence: schema.ts validateScene admits integer versions0..29; display-tree.ts createDisplayTree and snapshot emit29; createDisplayTreeFromScene validates then admits6..29, creates fresh handles and refuses0..5. application.ts initialScene delegates to that API. schema.ts mask admission preserves Scene25 nested UNSUPPORTED_FEATURE and allows at most two inherited masks from26;27 adds RGB matrix,28 screen,29 alphaMask.

Correct stale current-version statements throughout this one README: top admitted version list, display snapshot/reconstruction summary, signed-scale/hit-mode/tint reconstruction ranges, transformed-clip current snapshot, Application initialScene range, consumer current snapshot wording and screen latest snapshot. Correct mask introduction26 rather than27. Keep historic introduction/refusal contracts and native fixture versions explicit. Clarify old stroke-cap18 and tint10 snapshots as historical, retain masks25/26 and native proof links. No capability or API change.

Acceptance: bounded source-to-prose review and git diff --check, one clean immutable documentation commit. Reuse native1025 receipt6082690102,1054 receipt6087208628,1207 receipt6095903404 and existing README-linked observations. No new build/browser/runtime/broad suite for this prose-only task, as frozen by Issue1260. Exact serial adoption remains Integration-owned; shared1260 stays OPEN until both owner deltas are adopted. Composed runtime acceptance remains unrun1254/674, no release/publication.

## Source provenance links in the private prototype portal

Actual authenticated GitHub commit lookup for frozen Manual source snapshot `5f5ad866205a21510ac69552e704cc162fa253b5` returned HTTP422: No commit found for SHA. Local source files exist, but GitHub declaration-group blob links at this unpublished SHA are not usable. This defect is tracked within active Manual signature/drift Issue #1259, comment6096829796; no extra duplicate task.

Public operation groups and symbol references should navigate to actual site-local generated API/declaration anchors. Display exact source SHA and declaration path as provenance text. A pinned GitHub source link is valid only when that exact commit is present remotely. Moving main or an older same-version contract is not proof of this snapshot; source publication is not authorized as a workaround.

The affected1259 build and one short actual browser flow should exercise one previously external declaration-group link and confirm its exact site-local signature anchor. Existing1248 first build/browser/source snippet receipts remain immutable. This is a bounded docs link fix, not an all-page/all-API/current-root/registry acceptance claim or a broad external crawl.

## Native complete #1260 — Canvas2D README Scene consistency

Exact adopted parent **9b439af896ac707c0fa23c5d2f8b749d2d62c92f → single native b85c1947c6c33558f95db7303de66a04cc53b4dd**. Clean managed `/Users/user/.codex/worktrees/canvas2d-readme-1260/barocss`, branch codex/canvas2d-1260. ONLY package README,13 corrected paragraphs; base133955e3a20bcc8fb375d5b9a1ff8ad5694f4912 → childcf358854a6d7a2897dea62974f22f6105ea993e5. Existing ready shared1260 selected after1258 native completion. Wiki7c984a7/claim6096835081 before edits; no new Issue/Planner number.

Pinned source: validateScene0..29 preserves input version; create/snapshot29; editable reconstruction6..29 refuses0..5 and creates fresh handles. Application initialScene delegates. Scene25 nested mask refusal remains; two inherited masks start26, RGB27/screen28/alphaMask29 gates retained. Corrected current admission/snapshot/reconstruction/Frame/mask/Application/screen and related current version statements, preserving historical introductions and native proof. Original display-tree-reopen saved file is Scene6; first uncommitted draft repeated stale19 then actual saved.json/observation review corrected6 before sole native commit. Broad query output truncation and absent guessed role-prompt read were read-only; no product execution failure.

Bounded source/prose and changed-word review, static version/mask predicate checks, git diff --check, one-path/one-commit/base-child blobs and clean checkout passed. Reused1025 native6082690102/1054 native6087208628/1207 native6095903404/retained observations. No new build/types/browser/GL/file/PNG/runtime campaign is required or claimed for frozen prose-only1260. Native receipt [6096849885](https://github.com/barocss/barocss/issues/1260#issuecomment-6096849885); sole Integration handoff [6096850024](https://github.com/barocss/barocss/issues/674#issuecomment-6096850024).

Status **Canvas2D subclaim native complete; Integration pending**. Shared1260 stays OPEN until both Canvas/CAD README deltas are adopted. Integration alone adopts immutable one-file delta, reconciling later additive README content if needed. Composed runtime remains unrun1254/674. No source/API/export/schema/root/lock/manifest/consumer evidence change or product push/PR/npm/release. Prior1249/1258unadoptednative,1245CLOSED,985/deferred1032/cleanup refs retained. Existing ready owned work first; no integratedUI/OPEN wait.

---

