# Human directives (standing)

Product-level instructions from the human that still apply under V3. Each came from a `directive` Issue, closed on 2026-09-26 when this page took over. Process-level V1 directives (contracts, draft PRs, lanes) were retired with V1.

- **Both target flows.** Target code generation (AI writes React + Tailwind, v0/Lovable) *and* runtime JSON/HTML specs rendered at runtime (json-render, A2UI, MCP Apps). A claim holds for both only when both were measured. (#170)
- **Rank parity by what AI UI platforms emit.** Parity fixes are ordered by frequency in v0/shadcn-style output, today via the corpus coverage test (`tests/compat/parity-corpus.test.ts`). Keep O3 (styling provenance) separate from O2. (#169)
- **Product code reaches GitHub only with human approval.** In V3 that means the human approves merging each checkpoint PR into `develop`. (#162)
- **Positioning (2026-09-26, Discussion #211):** BaroCSS is the production runtime companion to a Tailwind build, for UI classes that arrive from AI at runtime. PR #101's json-render preload is revived as part of it (#212).
- **O2 done; keep researching (2026-09-26).**
- **O4 done; keep researching (2026-09-26).**
- **O5 done; keep researching (2026-09-26).**
- **Prepare the external launch (2026-09-26):** drafts and demos only (#378, #379); nothing is published or posted without the human's approval, and no `main` merge deploys them until then.
- **Next outcome: candidate 1, design-system enforcement (O7) (2026-09-26, Discussion #380).**
- **Re-research the Vision's bigger direction (2026-09-26),** including whether BaroCSS should build a json-render-like UI layer (#376, #377).
- **Support Tailwind 4.3 syntax too (2026-09-26).** The parity target **moves to Tailwind 4.3.x** (primary; 4.1.13 kept for comparison), because BaroCSS runs next to the user's build and must match the version they run (real starters use ^4.3.2). Utilities and syntax added in 4.2/4.3 are in scope (#304).
- **Releases are delegated to the Planner (2026-09-26):** every release step, including merging the checkpoint / version / main / sync PRs and publishing, when `pnpm check`, CI and required reviews are green.
- **New:** the Planner keeps creating Issues for new directions, especially research on AI-based UI systems (2026-09-25/26, in conversation).

- **Public render release and Docs (2026-09-30, owner conversation):** prepare and complete the next release including `@barocss/render` and update the documentation website. The existing delegated release gates apply; additional live model calls are not implied.
