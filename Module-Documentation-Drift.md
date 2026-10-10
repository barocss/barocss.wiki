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
