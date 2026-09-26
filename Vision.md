# Vision

BaroCSS is UI infrastructure for an era where AI generates, understands, modifies and verifies UI
(Human ↔ AI ↔ UI). Tailwind compatibility is strategically useful, not the product boundary. BaroCSS owns
only what it alone knows or does (class → rule resolution, theme/config semantics, runtime generation,
provenance), and only once evidence shows it is needed. Finding that no new BaroCSS code is needed counts
as progress.

## Positioning (human decision, 2026-09-26)
The production runtime companion to a Tailwind build, for UI classes that arrive from AI at runtime: small, layered, filling in only what the build lacks. Evidence: #182 (Discussion #211). Boundary (#218): for bounded output (a fixed catalog, known families) pre-generating at build time beats the runtime (spec parity 1.0 at 144 KB gz); the runtime is for open-ended model classes, where even a 342 KB-gz pre-generated set leaves ~12% of uses unstyled.

## Outcomes
- **O1 (done):** an agent modifies and verifies styling on a running BaroCSS page with no BaroCSS-specific help.
- **O2 (done, 2026-09-26, human decision):** an AI generates new UI with BaroCSS classes that renders as intended on the first try. Evidence: parity 100% on a tuned and a held-out corpus (#241, #247); real-model end-to-end runs in built apps (json-render #231: 0.904; CMS content #253/#254: 1.000); an agent sets it up from the docs (#242); released as 0.5.0.
- **O4 (done, 2026-09-26, human decision):** the BaroCSS companion runtime is production-ready and reaches real apps where Tailwind classes arrive after the build (page builders, CMS content, json-render). Primary scenario (#264): Tailwind v4 sites with CMS/DB-driven classes, server-rendered (SSR companion #267/#268, rule GC #269). **Adoption evidence (#289, L3):** fresh agents given only the published 0.7.0 and its docs added BaroCSS to a real starter (AstroPaper, Tailwind 4.3). A strong model reached first paint 0.983 and hydrated 1.0 with 0 damage; the other strong run 0.933/0.95 on the static recipe; a weaker model was usable 1 of 2 times (the other invented an API). After the doc fixes (#306), a weaker model succeeded 2 of 2 times (first paint 0.983 / 0.958, hydrated 1.0 / 0.975, 0 damage, no invented API). Closed with: the doc fixes (#306), Tailwind 4.3 parity (#304 → #307–#314, released in 0.8.0). Real external users are not claimed (no outreach yet).
- **O5 (done, 2026-09-26, human decision):** BaroCSS is a runtime you can trust with untrusted AI class input and embed inside other pages: every emitted rule is valid, scoped to its element, and bounded in cost, even under adversarial or random input; and it works when AI UI is embedded in a host page (Shadow DOM, scoped roots). Why: three BaroCSS-only security findings came from audits (#220, #224, #273), and embedded AI widgets are a real delivery path besides iframes. **Evidence (#364, L3):** a hand-written chat widget with one shadow root per message, on a strict-CSP host with hostile host CSS, rendering real model-generated UI (opus and haiku) with published 0.10.0: parity 1/1, widget→host damage 0, no CSS-caused CSP violations beyond blocked `url()` forms (0 cross-origin loads), 22 adversarial shapes styled nothing, nothing written to the document head. `@tailwindcss/browser`: parity 0/0 (it can't reach shadow roots). Caveats: Chromium only (cross-engine check: #374), one run per block, no widget library. Built on: the fuzz campaign (#319; 7.66M inputs → #332, #333, #334), the guards (#220, #224, #273, #323, #332), Shadow DOM mode (#327), strict CSP (#347).
- **O3 (not needed for now):** an AI explains why an element looks the way it does. #183: the browser plus CDP already answers what BaroCSS's APIs answer; no BaroCSS-specific surface needed.

- **O6 (active):** zero-config companion. Next to an existing Tailwind 4 build, BaroCSS matches the site (theme tokens, dark-mode selector, custom utilities and variants, prefix) **without the app re-describing its build in JS config**. Why: every adoption and theme experiment (#219, #239, #255, #282, #283, #289) found the same friction, the duplicated config, and wrong or missing settings were the main cause of misses. Existing capability first: what can be read from the page's own built CSS at runtime (emitted theme variables, `@custom-variant` output, `@utility` rules, prefix), and what can't (e.g. `@theme inline`)?
## Stable findings
- For generation, silent class → rule parity misses are a correctness gap: in E-007 the agent's own checks caught 1 of 8 and shipped "done" over the rest. Families: ring composition (fixed), preflight border style (fixed), single-axis translate, theme-var names (`leading-*`, bare `shadow`).
- Per-family patching reaches exact Tailwind 4.1.13 parity (E-008, E-010).
- A per-class resolution report shown to the agent removed first-try misses in one run (E-011); but a strong generator emits no genuinely invalid tokens (0/218, #181); every catch was a BaroCSS parity gap. For strong generators, first-try correctness = Tailwind 4.1.13 parity. Weaker generators are the open case ([Discussion #180](https://github.com/barocss/barocss/discussions/180), #184).

- First-try correctness is tracked as a number: frequency-weighted parity over a 334-class corpus of AI UI output (shadcn + E-007/E-011), `pnpm --filter @barocss/kit exec vitest run tests/compat/parity-corpus.test.ts`. Baseline 92.3% of 2743 uses (2026-09-25, #188); 96.5% after #176-#178. Tailwind 4.1.13 and 4.3.3 are equivalent on this corpus (#196). Human directive (2026-09-26): support Tailwind 4.3 syntax too. **100% (338/338) on 2026-09-26 (#241)**: KNOWN_FAILURES is empty. The held-out corpus of real model output plus fresh shadcn is also **100% (567/567)** (#243 → #247).

- As a no-build runtime, BaroCSS is not unique against `@tailwindcss/browser` in the MCP Apps HTML scenario (#198); being a runtime is not by itself the differentiator.

- **L3 evidence for the positioning (#231):** real opus and haiku json-render specs in a built shadcn app. Share of elements matching the reference: build only 0.16, `@tailwindcss/browser` 0.00 (it alters the app shell), BaroCSS companion mode 0.86 with the shell untouched and mount→styled 0.5 ms. 0 invented classes, 0 theme misses. The remaining misses are the model overriding component classes, as tailwind-merge intends (not counted as gaps), plus `space-*` (#238).

- Browser support floor (#237): Chrome 85+, Safari/iOS 16.4+, Firefox 128+, the engines with `@property`. No `@property` fallback block (Tailwind's is 327 B gz); document the floor instead.

- Second companion scenario (#253, AI-written CMS content in a built site): BaroCSS 0.938 (haiku 1.000) vs safelist 0.695, `@tailwindcss/browser` 1.000 with 2 site elements changed; BaroCSS damaged 0. The one miss cause is runtime breakpoint order (#254).

Where work stands: Issues. What is being considered: Discussions. Workflow: `docs/autonomy-v3.md`.
