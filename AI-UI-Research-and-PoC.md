# AI UI Research and PoC

See [AI UI Data Flow](AI-UI-Data-Flow) for the current data-lineage map, evidence inventory and stage exit.

**Current product checkpoint, 2026-10-01:** [Interactive AI UI product research](AI-UI-Product-Roadmap)
supersedes the historical NOW/NEXT assignments and role gates below. Source inspection and
authored probes show that `/name`, `save` and the two-response host ceiling are current limits.
[#488](https://github.com/barocss/barocss/issues/488) prepares host-declared bindings/actions;
#489–#491 cover repeated sessions, a runnable package consumer and a bounded future Codex packet.
Review is inactive; local scripted validation remains required. Historical measured results
retain their original scope and must not be reported as new model observations.

Last verified: September 23, 2026. This page records the proposed research path and the measured mock run separately.

## Research direction

[Discussion #69](https://github.com/barocss/barocss/discussions/69) proposes a constrained flow: UI JSON, registered components, and immediate CSS for validated BaroCSS classes. A model provider, product scope, and data-processing terms still require decisions. The proposed two-week measurements include schema validity, rendered structure and text, first styled frame, unsupported-class reporting, security rejection cases, and cost. These targets are **proposals, not measured model results**.

The earlier [Tailwind-Figma JSON Bridge #55](https://github.com/barocss/barocss/issues/55) and [Tailwind Config to JSON Converter #54](https://github.com/barocss/barocss/issues/54) are closed data-conversion work; they do not establish completion of this AI UI experiment.

## Deterministic mock PoC

[PR #74](https://github.com/barocss/barocss/pull/74) is an open mock PoC using fixed inputs and mock responses. Its [independent Guard review](https://github.com/barocss/barocss/pull/74#issuecomment-5788464045) reports 20 normal fixtures run three times in Chromium 153: 60/60 schema, structure/text, and specified style checks passed. Ten prohibited inputs returned the expected errors in the [earlier independent run](https://github.com/barocss/barocss/pull/74#issuecomment-5787986716). The [Discussion follow-up](https://github.com/barocss/barocss/discussions/69#discussioncomment-18561807) records the scope.

The [exact-head CI](https://github.com/barocss/barocss/actions/runs/35853241634) passed for PR head `833373d`. [Guard's exact-head review](https://github.com/barocss/barocss/pull/74#issuecomment-5794909560) found no new mock PoC blocker on the then-current `develop` base; it did not repeat the earlier browser benchmark. The PR remains open without an approving GitHub review. [PM withdrew the earlier #96 main-merge GO](https://github.com/barocss/barocss/pull/96#issuecomment-5796733837), and #96 closed without merge. Verified Docs and package fixes now precede a combined Changesets version PR and one final user-merged `develop` to `main` PR. PM must recheck #74's base, scope, CI, and branch gates in that queue; the earlier #74 hold did not grant integration. The mock PoC is separate from the published 0.4.0 packages.

[PM's scope decision](https://github.com/barocss/barocss/pull/74#issuecomment-5796006997) keeps this PR on its existing `UiNode.classes[]` input and fixed fixture contract. The separate Pulse [PR #101](https://github.com/barocss/barocss/pull/101) adds synchronous preloading of literal `json-render` `Spec.elements[*].props.className` tokens before UI mount. Its [exact-head CI](https://github.com/barocss/barocss/actions/runs/35870831060) passed at `80ac708`, and [Guard's focused review](https://github.com/barocss/barocss/pull/101#issuecomment-5796245895) checked the jsdom pre-mount behavior and package exports. An [isolated combined-tree rehearsal](https://github.com/barocss/barocss/pull/101#issuecomment-5796539179) passed checks and packed-consumer tests but did not run a real browser. The host still must validate the Spec, size, class allowlist and support, and runtime state; the helper's `void` return does not prove CSS readiness. [PM holds #101 integration](https://github.com/barocss/barocss/pull/101#issuecomment-5796565125) because the final #85-combined base lacks the required real-browser evidence. The blocked local-file and Playwright attempts are test-execution limits, not product failures; 0.4.1 inclusion remains undecided. Neither PR is merged. A json-render adapter or example can be proposed after that API is verified and integrated; it is not part of #74's current evidence. These records do not authorize a model call, Pages deployment, or merge.

This run did **not** measure model generation quality, streaming, network delay, or model cost. Its results cannot be used as those measurements. A model-backed PoC remains a separate decision and execution task.

## Research agenda (V3 Planner, 2026-09-25)

Standing question: what does an AI UI system need that only BaroCSS can provide? Each item is a measurement with a concrete output; an empty "gap" list is a valid answer.

| question | Issue |
|---|---|
| Which AI UI systems exist, and how does each deliver styling? | [#192](https://github.com/barocss/barocss/issues/192) |
| Does the runtime JSON spec flow need BaroCSS beyond the zero-build runtime? | [#182](https://github.com/barocss/barocss/issues/182) |
| Does streamed UI (partial tokens, first styled frame) need BaroCSS changes? | [#193](https://github.com/barocss/barocss/issues/193) |
| Can untrusted model-generated classes make BaroCSS emit harmful CSS? | [#194](https://github.com/barocss/barocss/issues/194) |
| Do weaker generators make a resolution report matter? | [#184](https://github.com/barocss/barocss/issues/184) |
| Does BaroCSS have a role when AI UI targets a mobile app? | [#202](https://github.com/barocss/barocss/issues/202) |
| AI UI beyond the web page (email, PDF, OG images, design tools) | [Discussion #203](https://github.com/barocss/barocss/discussions/203) |
| BaroCSS vs `@tailwindcss/browser` for model-emitted no-build HTML | [#198](https://github.com/barocss/barocss/issues/198) |
| What do real models emit for no-build MCP App HTML? | [#199](https://github.com/barocss/barocss/issues/199) |
| Can an agent explain an element's styling from the browser alone (O3)? | [#183](https://github.com/barocss/barocss/issues/183) |

Established so far: strong generators emit valid Tailwind 4.1.13 (0/218 invalid, #181), so for them first-try correctness is parity; parity coverage on the AI-output corpus is tracked by `tests/compat/parity-corpus.test.ts` (#188).

### Landscape (#192, 2026-09-26)
- Code-gen tools (v0, Lovable, Bolt, shadcn) ship Tailwind v4 through a build → BaroCSS fit is parity at most. Bolt already runs a WASM Tailwind compiler in the browser.
- Protocol runtimes keep class strings away from the model (A2UI: CSS vars and hints, rejects className; AI SDK and CopilotKit: host components) → no fit.
- Unique fit only where a model emits HTML or classes with no build: MCP-UI `rawHtml` / MCP Apps HTML resources, and json-render catalogs if they expose className. Direct competitor: `@tailwindcss/browser` (measured in #198).

### No-build HTML runtimes (#198, 2026-09-26)
In BaroCSS's best-fit scenario (model-emitted HTML in MCP Apps, spec default CSP: inline styles allowed, no eval), BaroCSS's runtime is **not unique**. `@tailwindcss/browser` reaches 100% parity, handles classes added after load (~7 ms) and needs no eval. BaroCSS: 92.3% by default (the browser runtime ships no preflight, #204), 98.1% with preflight, 37 KB gz vs 69 KB. Under a strict CSP (no inline style) both fail; `adoptedStyleSheets` works, but no real host is known to require that (ChatGPT and Claude don't publish their CSP). Remaining candidate differentiators: size, strict-CSP delivery, class → rule provenance (O3, #183), built-app + runtime-class hybrid (#182), non-web targets (#202, Discussion #203).

### Mobile (#202, 2026-09-26)
BaroCSS's mobile role is **only via WebView** (MCP Apps inside mobile chat apps; #198 carries over unchanged). Native React Native is already covered by NativeWind, twrnc and Uniwind (≈28/30 of the top corpus classes each). Mapping BaroCSS output to RN would need a converter layer (oklch, calc line-height, logical properties, em, box-shadow), which is exactly what those libraries already are. No native follow-up.

### Host CSP (#206, 2026-09-26)
No real MCP Apps host found that blocks inline styles: ext-apps, Goose, VS Code, MCPJam and the MCP-UI proxy all allow `style-src 'unsafe-inline'`, so strict-CSP delivery (`adoptedStyleSheets`) stays hypothetical. Hosts do diverge on honouring declared resource/connect domains (VS Code once dropped resourceDomains; Claude drops frameDomains), so a runtime inlined into the resource is more portable than a CDN load, which is a small argument for BaroCSS's smaller size (37 KB vs 69 KB gz). Not checked: Cloudflare, Vercel, Postman, Nanobot.

### What models emit for MCP App HTML (#199, 2026-09-26)
With a neutral MCP App prompt (no styling library named), opus and haiku emitted utility classes **0 of 10** times: every output was a self-contained `<style>` with semantic class names, and none used a CDN. A class runtime adds nothing there except preflight side effects (BaroCSS's unlayered preflight broke 2/10 layouts, #208; semantic names like `container`/`grid`/`hidden` collide with utilities in 3/10). BaroCSS's MCP Apps fit is therefore conditional on the server asking for Tailwind classes, measured in #209.

### Built app + runtime classes (#182, 2026-09-26)
A runtime **is** needed when a Tailwind-built app (shadcn / json-render) receives model-generated `className` at runtime: build-only parity is 0.82. `@tailwindcss/browser` reached 0.978 but injected a second preflight that visibly overrode the app's base layer (14 cells). BaroCSS reached 0.989 with pixels identical (pre-#204 default, no preflight), 37 KB vs 69 KB gz, and 0 ms mount→styled with PR #101's preload (vs ~180 ms). Gaps: injected rules are unlayered (#208) and re-inject classes the build already has (≈24 KB, #210). Direction candidate: Discussion (runtime companion to a Tailwind build).

### MCP Apps asking for Tailwind (#209, 2026-09-26)
The MCP Apps fit is real only when the server prompts for Tailwind or its renderer takes model classes. FastMCP/Prefab ships exactly that with `@tailwindcss/browser`, but it's a minority pattern (~1/10 surveyed). Prompted models write the v3 Play CDN (`cdn.tailwindcss.com` + inline `tailwind.config`) 10/10, which host CSPs block. BaroCSS 0.83–0.995 vs `@tailwindcss/browser` 1.000 (8/10). The biggest gap is the missing root font-family in preflight (serif text). Inline v3 config colours are lost in every arm (idea: Discussion).

### Testing the positioning (from 2026-09-26)
Positioning (human decision, Discussion #211): production runtime companion to a Tailwind build. The next research tries to disprove it:
- [#218](https://github.com/barocss/barocss/issues/218): can the build pre-generate AI classes (`@source inline()`) and make the runtime unnecessary?
- [#219](https://github.com/barocss/barocss/issues/219): do runtime classes use the app's own theme (shadcn tokens) like the build does?

### Streaming (#193, 2026-09-26)
No BaroCSS change is needed for streamed UI: final parity 1.0 in every arm, and styling lands in ≈1 frame at 30–300 tok/s. Plain `innerHTML` streaming never exposes partial class tokens. The one BaroCSS-specific cost: with "repaired-prefix" renderers it keeps rules for invalid partial tokens (+14% bytes, ~60 rules), which #213's rejection of unknown values likely reduces. Unstyled frames in json-render-style streams come from delivery order (APP-owned) and are identical across runtimes. Preload helps batch mounts (#182), not streaming.

### Untrusted classes (#194, 2026-09-26)
BaroCSS matched or beat Tailwind in 9/10 categories; a typical MCP CSP blocked all fetches in both runtimes. One BaroCSS-only weakness (selector escape via malformed arbitrary-variant values) is being fixed in #220. Details stay private until then.

### Pre-generation vs runtime (#218, 2026-09-26)
Pre-generation (`@source inline()`) replaces the runtime **only for bounded output**: a `families` set reaches spec parity 1.0 at 144 KB gz. For open-ended model output, even a `wide` set (6.5 MB raw, 342 KB gz) leaves about 12% of #209's class uses unstyled (long-tail roots, modifiers, arbitrary values, invented names), and a set built from the exact #188 corpus covers only 73%. This supports the positioning, with a boundary: fixed catalogs should pre-generate; the runtime is for open-ended classes.

### App theme at runtime (#219, 2026-09-26)
Runtime classes match a shadcn app's theme **only via config**: pointing `theme.extend` at the raw `:root` vars gets 28/28, the default gets 3/28. `var(--color-*)` fails because `@theme inline` never emits `--color-*`. `@tailwindcss/browser` needs a duplicated `<style type="text/tailwindcss">` @theme too. Mixed build (`--tw-*`) + runtime (`--baro-*`) composites don't compose (#222). A preset to remove the duplication: #223.

### Companion mode today (2026-09-26, local develop)
Next to a Tailwind build, the runtime is configured with: `cssVarPrefix: 'tw'`, so build and runtime composites share variable names (#222: box-shadow, transform and border-style compose 8/8, 10/10, 8/8; filter and gradients still wait on #229); `skipExisting`, so it injects only what the build lacks (#210: duplicates 47 → 0); the `shadcnTheme` preset, so runtime classes use the app's tokens (#223: 28/28); `preloadJsonRenderClasses`, for 0 ms mount→styled (#212); and a layered preflight, so the app's base wins (#208). Known remaining gap: BaroCSS's untyped `@property` registrations win over the build's typed ones under the `tw` prefix, which affects only transitions on those vars.

### What models write for single-file HTML (#249, 2026-09-26)
Unprompted, models use plain `<style>`: 16/16 single-file outputs (landing pages, prototypes), 0 used the Tailwind Play CDN. Together with #199 (MCP Apps 0/10 utilities), the pattern is consistent: **models write utility classes only when the surrounding ecosystem asks for them** (shadcn, json-render, a prompt or template that says Tailwind). BaroCSS's relevance follows those ecosystems, which is why the build-companion positioning (#182, #231) is where the evidence is.

### Parity comparator (#245)
Var-only classes are now judged by their effective partner value. Tuned corpus: still 100% (it had no var-only classes). Held-out: 94.5% → 97.7%; 21/22 var-only classes match. Remaining held-out gaps: #246 / #247 / #248.

### HTML email (#250, 2026-09-26)
No BaroCSS role: 0/10 neutral email outputs used utility classes. With explicit Tailwind, BaroCSS server output fails 7/8 static email-compat rules (vars, oklch, @property). A resolved-literal mode would be needed, and it isn't small. Existing inliners were compared from docs only. Same pattern as #199/#249: no ecosystem pull, no utility classes.

### Where runtime classes reach production (#252, 2026-09-26; desk, L0/L1)
Runtime classes reach production **wherever content or design is loaded as data after the build**. The top leads: Plasmic Loader + Tailwind (the vendor tells users to safelist by hand), and CMS HTML / rich text with editor- or AI-written utilities (Hyvä, Payload, Sanity, HubSpot; several workarounds, including Hyvä's documented in-browser compile). Not a fit: v0, Lovable and shadcn MCP, which rebuild on publish.

### SSR (#266, 2026-09-26)
Server-rendered pages with runtime classes **need a server companion**. The client runtime alone leaves 270–340 ms of unstyled CMS blocks (4× CPU slowdown, Fast 3G). `@barocss/server` as-is reaches 0.80 at first paint, and 1.0 with app-side fixes, at 7–10 ms per request. Gaps: only `--color-*` vars defined, repeated root/@property blocks, no variant ordering, no dedupe against the build (#267), plus no API for "CSS for this HTML minus the build" and no client handoff (#268).

### Runtime cost at scale (#265, 2026-09-26)
Insertion is production-ready at scale (the ~45 ms to styled first reported was a probe artifact; #270 measured 0.9 ms for one element and 16 ms for 100 elements / 500 new classes, all generation CPU, with no scheduling delay) up to 20k classes, 0 long tasks, lower heap than `@tailwindcss/browser` (which blocks at 20k: TBT 668 ms, a 105 ms long task). But rules are never reclaimed: 5 minutes of churn grew BaroCSS from 6.1k to 289k rules (19 MB CSS, 144 MB heap), and `@tailwindcss/browser` leaks the same way. Rule GC landed in #269 (review by the Review session): after 5 min of churn, rules 289k → 10.6k and heap 144 → 8.8 MB, with 0 unstyled frames. `@tailwindcss/browser` still leaks.

### Real-world demand (#264, 2026-09-26; desk, low-medium confidence)
Public reports concentrate in **Tailwind v4 apps with database/CMS-driven classes** (v4 dropped the `safelist` config) and in Magento/Hyvä, whose vendor built its own CMS JIT. Page builders and AI UI show ~0 public bug reports. Workarounds: ~55% safelist, ~22% compile on save, ~11% vars/inline styles, ~11% Play CDN / sandbox, 0% gave up.
**Planner decision:** O4's primary scenario is a Tailwind v4 site with CMS/DB-driven classes, server-rendered, which is exactly the #266 → #267 / #268 path. AI-written content is one source of those classes. A deeper demand pass isn't needed to pick this; revisit if adoption stalls.

### Embedded AI widgets / Shadow DOM (#320, 2026-09-26)
Embedded widgets work **partly** today: a runtime with `insertionPoint` inside the shadow root, `preflight: false` and `observe(wrapper)` styles utilities and dynamic classes inside the root with 0/9 host damage. Gaps: preflight always goes to `document.head` (useless in the root, and it restyles the host 8/9); no sheet sharing across roots (20 widgets = 664 KB / 743 ms); host font and colour leak in. `@tailwindcss/browser` has no root option at all, so this is a differentiator (#327).

### Zero-config companion: inferring config from built CSS (#375, 2026-09-26)
Inferable from the page's built CSS: the `tw` prefix / `cssVarPrefix`, `@property`, preflight (yes); `@theme` / `@theme inline` tokens, the dark selector, static `@utility`, breakpoints (partly: only what the build used); custom variants, `important`, functional `@utility` (no). A spike inferring config reached 256/282 matches vs 281 with the hand-written recipe and 203 with none, **closing 68% of the gap in 7–52 ms per page**. Every remaining miss needs the *source* CSS (tree-shaken tokens, `@theme inline` overrides of default names, unused `dark:` / `@utility`, cross-origin sheets). **Planner decision:** no new capability now; an opt-in `inferConfig` helper is the minimum if O6 proceeds, and it's parked until real-user signal says config friction is what blocks adoption.

### Should BaroCSS build its own UI layer? (#376, 2026-09-26)
The same 6 requests generated by a real model as json-render specs, A2UI messages, free HTML + classes (BaroCSS companion), and a sketch of a BaroCSS-native spec. Visual fidelity / expressible share / error rate: json-render 0.93 / 0.83 / 0; A2UI 0.33 / 0.17 / 0.33 (no styling hook; strict icon names rejected whole messages); companion 0.96 / 1.00 / 0; native sketch 0.98 / 1.00 / 0. **Verdict: no BaroCSS-native UI layer**; the marginal gain doesn't justify another spec format. The only BaroCSS-owned gap is checking classes against the site's theme, which is O7. Safety: only the constrained native sketch blocked overlay shapes (element-scoped but visually covering the page); companion and json-render `className` let them through, and A2UI fetched an image URL. Overlay policy is now part of O7's measurement (#385). Caveats: one output per cell; references written by the worker. Cost $1.84.

## Unresolved classes in AI output (#426, 2026-09-27)

Unique class tokens that generate no CSS in five committed corpora: #182 0/93, #253 0/211, #364 0/161, #209 (Tailwind asked) 18/311, and #199 (no Tailwind asked) 124/127. The #209 misses are 13 extraction fragments, 4 app-defined classes, and one invented `text-md`; #199 has 123 app-defined classes and one extraction fragment. All misses are also unknown to Tailwind 4.3.3, so this sample has no confirmed parity gap. The existing `createContext`/`generateCss` API can list no-op classes in four lines. Verdict for this sample: AGENT/APP; no BaroCSS runtime diagnostic is supported. The method extracts static, double-quoted class attributes in recorded outputs; it does not render the DOM or evaluate generated JavaScript. See the [merged evidence PR #433](https://github.com/barocss/barocss/pull/433), [protected-develop CI](https://github.com/barocss/barocss/actions/runs/36289095143), and [accepted Issue #426](https://github.com/barocss/barocss/issues/426#issuecomment-5852038582).

## #415 streaming (provisional)

0 junk rules; final style <1 ms after the last token; <1% wrong intermediate samples (APP-owned: set classes when a tag closes). N=3–7 over 2 runs; a confirming run waits for a quiet host.

### Multi-turn json-render deterministic replay (#446, 2026-09-27)

Owner-directed AI UI research continues beyond #376. [Accepted evidence](https://github.com/barocss/barocss/issues/446#issuecomment-5853522675): Review ACCEPT on `58a26be0ca50533aff6b4567bb7e9fc0eed83cf7`; local develop integration `bac630545effe919c745ca0b3543870a96cd4830`. Official json-render 0.21.0 and Chromium 148 replayed hand-authored settings, dashboard and kiosk specs through four stages, four styling arms and two repeats (96 rows; 48 screenshots).

Fixed catalog, bounded props and utility classes with existing BaroCSS preload each passed measured layout checks in 24/24 rows. The matched initial-build-only utility control passed 6/24; later tokens lacked CSS persistently. All arms passed the measured DOM, input, focus, action, theme and host checks. Review reproduced results and screenshots. Bundle hashes vary across checkout paths because of esbuild source labels; measurement and screenshot equality does not imply cross-path bundle equality.

Planner adopts the narrow conclusion: existing preload handles new utility tokens absent from build CSS. No advantage over fully compiled fixed/bounded variants, new UI layer/API need, or live-model reliability was established. State preservation is renderer/store/host behavior. Coverage is limited to hand-authored specs, selected style/host properties, one browser and synchronous preload; it does not establish arbitrary streaming, accessibility or model-generation quality.

Earlier research decision after #446: evaluate whether real model-generated repeated edits benefit from extra styling freedom, using the frozen comparison and independent scoring. Before paid execution, prepare verified provider/model availability, billing route, full-context token budget and enforceable cost limit for owner approval. The report's $5.20 is provisional planning only, not an approved budget. An existing-helper example is a possible follow-up, not a reason to add a package. No timers, paid generation or release are authorized by this record.

### Long-lived chat after style-segment reclamation (#431, 2026-09-27)

[Completed evidence](https://github.com/barocss/barocss/issues/431#issuecomment-5855257563): five serial Chromium 148 arms, 2,000 synthetic messages each, sampled every 100 messages, plus post-integration count verification. Virtualization with GC settled at 516 CSSOM rules and 24 style elements, reclaiming 5,850 classes. Virtualization without GC and both retained-DOM runtime arms held 6,366 rules. The retained-DOM no-runtime control had the same 86,600 descendants and zero CSSOM rules/operations. Retained messages keep classes referenced; GC cannot reclaim live references.

Planner adopts observed bounded rule/style counts for this workload with virtualization and GC after #440. This is not an indefinite memory bound or a causal timing/heap result. Timing window means are descriptive and do not support performance claims without same-session median/spread. No additional runtime change follows. Review accepted research commit `06f0a6e3cafd117d4ae34a83710020c2676a4817`; final task `0893e179572f80c7e3e4b547a8df49cdd0ec6385` adds a documentation clarification on GC CSSOM deletion counts. Review confirmed final-SHA ACCEPT on `0893e179572f80c7e3e4b547a8df49cdd0ec6385` after independently checking the clarification. Execute integrated it at `740a9157afba9b1fc57b6b1e50c814c31950c7b3`. #431 is closed.

### Authored design-expression comparison (#438, 2026-09-27)

[Accepted and closed evidence](https://github.com/barocss/barocss/issues/438#issuecomment-5855500012): Review task SHA `89bc13fc3faeab150cfca6450c018553b2f476c4`, local develop merge `139e72fe564e9bf9dd9f064c335241781bd6a539`. Same HTML/theme controls compared BaroCSS runtime with Tailwind4.3.3 in Chromium148: 42 technique tiles produced 36 computed/pixel matches, one visual match with a computed transition-property namespace difference, and five visual differences. Three authored static kiosk/chat/dashboard showcase pairs had 0% pixel difference at the recorded threshold. Pixel equality means no pixel exceeded RGB-channel delta8, not byte identity.

The five visual findings cover missing gradient interpolation, invalid multi-layer arbitrary background composition, missing linear/radial mask stop utilities, and dark text rule ordering. Planner prioritizes [#448 dark text precedence](https://github.com/barocss/barocss/issues/448) as the first bounded product fix. Other gaps remain documented findings; do not infer they were repaired by research closure. The transition-property namespace difference is not a demonstrated visual defect.

Independent review corrected inactive aspect-ratio/line-clamp controls before acceptance. The final evidence demonstrates those effects are active. Scope is hand-authored static rendering in one browser and fixed environments, not AI generation success, responsive/cross-browser equivalence or production performance. Nested transform-3d depth remains untested. No new UI layer or API is justified by this comparison alone.


### Accepted: bounded CSS variables versus runtime classes (#457, 2026-09-27)

[Issue #457](https://github.com/barocss/barocss/issues/457) compares bounded presets, typed/range-validated CSS variables with precompiled utilities, utility classes with existing BaroCSS preload, and the matching frozen-build control. [Independent Review ACCEPT](https://github.com/barocss/barocss/issues/457#issuecomment-5856697701) applies to exact task commit `15260623bef5d6b4a311d5238958bf16ae141f5f`. [Integration and closure evidence](https://github.com/barocss/barocss/issues/457#issuecomment-5856723332): local develop `904d38a8efe7098c23e968e09a2940b0297b6e61`; the Issue verification and separate 192-cell replay passed after integration. Issue #457 is closed with `v3:done`. The corrected manifest is `b5c47fbda88ff4063728dccea902f05f262b50daf2d9eab30df9c251ae8fc4ef`.

Twelve authored requirements across settings, dashboard and kiosk were tested in two viewports and two repeats: 192 cells and screenshots, plus eight equal initial baseline cells. Review independently replayed all 192 cells; rows, policy probes, hashes and summaries matched, and all screenshots were byte-identical. All cells preserved DOM, state, focus, actions, theme and host styles. Six invalid variable-prop probes were rejected before mutation.

| Arm | Frozen-rule supported passes / 48 | Observed requirement matches / 48 |
| --- | ---: | ---: |
| Bounded presets | 20 | 20 |
| Presets plus typed CSS variables | 36 | 36 |
| Classes plus BaroCSS preload | 48 | 48 |
| Matched frozen utility build | 0 | 4 |

The build control's four observed matches are dashboard one-column results: removing the compiled two-column rule exposes the browser's one-column default. The requested new class was absent. This distinction remains explicit; the visual requirement succeeded in those cells without a generated rule. Unsupported cells remain in all denominators.

**Planner decision:** No new BaroCSS API or UI package is justified. An application with known edits can use named layout choices, finite numeric padding/gap/radius props in closed ranges, and precompiled state templates. The renderer formats validated values as CSS variables. Four fractional-value requirements passed with no generated CSS. When a new rule arrives after the build, the app can add a reviewed catalog/build rule or use existing BaroCSS preload with controlled class inputs. Preload added 1–3 rules / 35–152 serialized CSSOM bytes per authored edit. These are incremental rule bytes, not total payload or timing measurements.

Hover italic, three columns and uppercase button were absent from the bounded vocabulary but worked with preload. These could also be compiled into a future catalog; the result does not establish runtime uniqueness. The narrow three-column title overflow shows that representability is not a UI-quality verdict. Variable-policy probes are not a general arbitrary-class/spec security audit.

This is deterministic representability of 12 selected requirements, not live-model accuracy, population frequency, performance or cross-browser evidence. The first diagnostic run's rows/screenshots were overwritten; only actual summary/probe/row-ID remnants survive. They are disclosed and excluded from final conclusions. The corrected authoritative dataset is complete and independently reproduced. Freeze/case/radius/schema-boundary corrections are documented in the research RUN-LOG and BASELINE files.

The completed #447 preparation remains separate: synthetic checks do not establish model performance, and its paid direct-API route/account/billing remain unapproved. The old $5.20 preliminary estimate is not an approved budget. #457 used existing approved dependencies, made no paid model calls, and requires no package release.

### NOW: actual Codex generation and edit pilot (#458)

The owner approved proceeding with the proposed local Codex CLI pilot: [#458](https://github.com/barocss/barocss/issues/458). Three synthetic scenarios, two styling arms (bounded typed variables and existing BaroCSS preload), and initial generation plus three edits yield six sessions and at most 24 attempted invocations. This is exploratory, not a population-level comparison. A loopback artifact viewer will show requests, captured outputs, screenshots and checks.

Reuse #447 capture/replay concepts and #457 controls; their prior evidence remains read-only. Execute owns implementation and serial generation/integration; Review must accept the exact frozen implementation/plan before calls and the final evidence before integration. The owner authorized existing ChatGPT CLI authentication for this pilot, not the earlier Anthropic API proposal. No new downloads, paid API fallback, credits purchase, automated retry, larger phase, product package or release. Read-only preflight found CLI 0.156.1 logged in via ChatGPT with ordinary usage allowed; capacity and actual usage must be observed, not assumed unlimited. Failed/ambiguous attempts count toward the cap and halt under the Issue rules. All scheduled failures/skips remain visible. No live results are claimed yet.

**#458 live gate update:** The installed CLI investigation did not establish an enforceable pre-dispatch tool-denial boundary. Planner paused live generation and further isolation exploration. Prepared capture commit `5d25edede25e61f61dea60b08e6028f3172c0b46` hard-blocks live calls; reported 10 tests and 24 stub slots are harness evidence only. Execute continues no-model replay/scoring/viewer preparation and Review will assess that exact preparation separately. The Issue stays open and blocked for live collection. The owner is being asked to choose API-plan preparation, manual-output import, or continued deferral. No API call or additional spending is authorized by this update.

**#458 preparation review:** [Preparation-only ACCEPT](https://github.com/barocss/barocss/issues/458#issuecomment-5857277081) applies to `93bf9c3903a8d2e9dff4c2c84614c7cf054952e9`. Review independently passed 22 tests, including normal browser replay and injected focus-loss replay, and verified saved-report rescoring. Earlier transport-status, provenance, focus and CSS-variable-arm findings are resolved. Synthetic evidence includes 24 scheduled cells, 21 requests and three declared abstentions; narrow three-column overflow remains visible. These are harness checks, not model-success observations. Planner authorized serial local integration of incomplete preparation only. Live generation stays hard-blocked and #458 remains open pending the owner's collection-route decision.

**#458 preparation integrated:** Accepted task `93bf9c3903a8d2e9dff4c2c84614c7cf054952e9` was merged into local develop `1320cdb99b3f655957ab68455a89b2635e93c6e9`. [Post-integration evidence](https://github.com/barocss/barocss/issues/458#issuecomment-5857298445): 22 tests passed; fresh 24-slot synthetic capture/replay and 48 screenshots completed; viewer page and screenshot responses were HTTP 200. Local capture/replay directories are `/private/tmp/baro-458-integrated-stub` and `/private/tmp/baro-458-integrated-replay`. From the integration checkout, launch the artifact-only viewer with `node scripts/json-render-458/viewer.mjs --capture /private/tmp/baro-458-integrated-stub --replay /private/tmp/baro-458-integrated-replay`. No live model call occurred. The hard live block remains and the Issue stays open/blocked; this is preparation completion only. Inherited kiosk recordings were preserved.

**#458 next step (2026-09-28):** The owner asked to continue with the recommended no-tool API-plan preparation. The Issue now authorizes a minimal OpenAI Responses adapter, stub verification and an independently reviewed run packet, reusing the 24-cell pilot and viewer. Candidate remains `gpt-6-sol`/high; exact supported request settings, complete-history limits and aggregate cost reservations must be verified before presenting the packet. This is API model-output research, not a measurement of the Codex CLI agent. Planner found no API key/project variables in its process and made no authenticated request. Paid calls and new downloads remain unapproved; the CLI live block remains. Execute prepares, Review checks, Planner presents the concrete account/cost decision when ready. Issue #458 stays open/blocked for live execution.

**#458 API preparation accepted:** [Independent preparation ACCEPT](https://github.com/barocss/barocss/issues/458#issuecomment-5857708647) binds exact commit `8624409e79e913990de93ba588d6fa94eee5ff08` and API-plan hash `6e7015895c92d6fe278f6ab02935c7a4736300e2f167c6692ef6eb1f68b551dd`. The reviewed gated command binds a single approval to one run, verifies API source/artifacts in all consumers, records elapsed time, and enforces a $10 aggregate token-charge ceiling with $5.372880 reserved before each attempt and strictly validated settlement. It can stop before all 24 slots. This is not account readiness or spending approval. Planner authorized preparation integration and presented the concrete $10 owner decision; API account/project/key facts remain unresolved. No model calls have occurred.

**#458 API preparation integrated (corrected):** Final local develop merge is `7d6df2bc59a15284a43539fc7060442a4065e3ba`; independently accepted task `8624409e79e913990de93ba588d6fa94eee5ff08` is its second parent. The earlier fast-forward integration reference is superseded. [Corrected integration evidence](https://github.com/barocss/barocss/issues/458#issuecomment-5857737728) reports the same 32 passes and one browser-environment skip after rerunning at the merge HEAD, with unchanged API-plan hash and no code edits. [Integration evidence](https://github.com/barocss/barocss/issues/458#issuecomment-5857722910) reports 32 passed tests, one browser-environment skip and zero failures; the API plan hash remains `6e7015895c92d6fe278f6ab02935c7a4736300e2f167c6692ef6eb1f68b551dd`. The skipped check is not claimed as passed. The concrete packet is `scripts/json-render-458/API-RUN-PACKET.md` in the integration checkout. No API/account request or spending occurred. Owner budget approval and verified private account configuration remain pending; #458 stays open/blocked.

**Latest owner correction — Codex CLI only:** The owner explicitly declined OpenAI API testing and requested testing the Codex command only. All earlier API preparation/spend proposals are inactive; the pending $10 approval request is withdrawn. No API key is required for the selected existing ChatGPT CLI route. #458 now measures the actual Codex agent workflow, including observable permitted tool use, rather than tool-free model output. Planner's prior absolute no-tools experimental constraint is superseded; actual sandbox restrictions and automatic approval denials remain binding. Execute will prepare a supported isolated CLI launch with evaluator/evidence protection and no answer leakage; Review checks the exact revised launch before the approved maximum24-attempt pilot. Existing capture/replay/viewer is reused, with no API fallback or new downloads. Prior synthetic/API preparation results remain historical and are not live Codex findings.

**#458 actual CLI pilot: stopped, research incomplete.** [Independent stopped-run verdict](https://github.com/barocss/barocss/issues/458#issuecomment-5859893256) on `537bc9c5db14fc5192c60939c3dee07c9f6b2c20` accepts accounting/provenance only: one recorded CLI attempt and 23 skipped slots, no completed response or usage. Evidence digest is `f35918b08538b7a03fa77a09f341b37bb7e8be1b0ec0d7c8f415056e90291c8b`. The collector discarded the unexpected error payload/stderr before persistence; the cause cannot be attributed to provider, authentication or sandbox from surviving data. Replay's six invalid-spec and18skipped-chain labels are harness consequences, not demonstrated model failures. No model-success or planned-study-completion claim is supported. Planner keeps the Issue open, preserves source/evidence binding, and authorizes a separate no-model diagnostic-retention fix with private bounded errors and public redacted summaries. No repeat pilot is authorized.

**#458 collector correction accepted:** [Collector-only Review ACCEPT](https://github.com/barocss/barocss/issues/458#issuecomment-5860618129) applies to `1bb1ee92ae7b057c11398a50e701b40d5a089158`, plan `5037532f3139e7ffdb7ab1bc1852fe9d1292e37edb85b48bd6b2f5b88ccca961`;14independent tests passed. Hidden-reasoning exclusion and multi-error verification findings are resolved. Original stopped-run source/evidence remain unchanged and its cause remains unknowable. Planner authorized collector integration and no-model verification only. A separately bounded one-invocation Codex diagnostic is the proposed next step; no restart,24-cell expansion or API fallback is authorized by this acceptance. The research remains incomplete.


### Current product direction: interactive AI UI loop (2026-09-28)

The owner requested a local `@barocss/render` prototype and clarified the full objective: AI produces a visible screen, the user interacts with it, and the AI uses that action/input to produce the next screen. A renderer comparison alone does not complete this objective.

- **NOW — [#459](https://github.com/barocss/barocss/issues/459):** private React renderer in `packages/barocss-render/`, per the owner's package-placement correction. Local comparison, authored fixtures and evidence live in `scripts/barocss-render-prototype/`. Compare against installed pinned json-render plus BaroCSS on the same interactive screen. Verify state/focus, themes/styles, validation and actual application integration work. Execute owns implementation and serial integration; Review independently accepts the exact commit.
- **NEXT — [#460](https://github.com/barocss/barocss/issues/460):** local Codex CLI -> validated browser UI -> registered user action/input -> next actual generated UI. Require two real generations with captured lineage, plus deterministic cancellation, stale-response and unauthorized-request tests. Record observed latency and actual streaming granularity. No API fallback. Review checks the exact bridge/launch packet before authorized live execution and the captured evidence afterward.
- **Completion boundary:** authored fixtures, recorded replay and real AI generations must remain distinct. A successful fixture comparison or mock loop cannot establish the requested real AI interaction. Package publishing and public deployment are not part of this local prototype milestone.
- **Open limitation:** #458 has not established successful real Codex JSON generation. Preserve its historical captures and do not reuse consumed single-invocation authority. #460 uses a concrete bounded two-generation packet, not the old 24-slot study. Its technical preparation can follow #459 without waiting for that whole study.

The earlier research conclusions remain valid within their measured scope. The new package is an owner-directed experiment, not a claim that prior comparisons proved a missing renderer capability or a market advantage.


### #459 accepted and locally integrated (2026-09-28)

[Independent ACCEPT](https://github.com/barocss/barocss/issues/459#issuecomment-5862016673) binds task commit `a3b8fa8d81dba31a6d036ff14531584d4b3a82c3`. [Post-merge evidence](https://github.com/barocss/barocss/issues/459#issuecomment-5862042226) records local develop `2066ac677bfd8213127bc846efab861132a2a33c`: 15 contract/browser checks passed, library build and type-check passed, lint had zero errors, and existing published-package checks passed. Review found and verified a fix for repeated saved-JSON replay. The package README now explains validation, registry, React identity, host state/actions, CSS ownership and the planned AI loop, with checked JSON and JSX examples.

The authored one-screen comparison preserved input/focus and produced byte-identical paired screenshots for initial, edited and narrow views in its recorded environment. App adapter counts are 18 lines for the prototype and 40 for json-render; these exclude renderer and shared policy/harness work and do not establish total effort or product superiority. Current shared harness is 147 lines and verification is 230; the checked-in older accounting snapshot is historical. The bounded comparison recommends the existing thin adapter for that screen. Planner retains the owner-directed private renderer as the #460 candidate to test the actual interaction goal; this is not a claim that #459 proved a general library advantage.

No live AI success or release follows from #459. NEXT implementation is #460 after the verified local integration, using the direct independent Review route and a concrete new two-generation launch packet. Existing #458 capture authority is not reused.


### Current: real Codex interaction proof and saved corpus (2026-09-28)

This checkpoint supersedes earlier NOW/NEXT and launch-limit statements above. [#460 post-live ACCEPT](https://github.com/barocss/barocss/issues/460#issuecomment-5862705075) verifies task `a2cdd935f884f9a592d9b651e4827ffda23841d7`. [Local integration and closure](https://github.com/barocss/barocss/issues/460#issuecomment-5862718091) records develop `e6629a2b9c48c107ee47f3d5902f91dd213b61eb`, with 24/24 no-model tests passing and no ESLint errors.

Actual Codex CLI output produced a profile form. The browser entered Bea and invoked its registered save action. A second actual response in the same CLI session produced a confirmation containing Bea. Both outputs passed the strict schema. Saved raw responses, session lineage and screenshots received independent Review. This proves one bounded interaction loop. It does not establish arbitrary UI generation or a finished realtime UI product.

First-screen visibility took 10,364 ms; action-to-next-screen visibility took 8,139 ms. Each stage has one observation. The host applies a complete response, without progressive node or token rendering. Latency and broader interaction coverage remain unresolved.

**NOW:** [#458](https://github.com/barocss/barocss/issues/458) collects a saved corpus using the accepted bridge and the predeclared profile-form matrix. The owner's renewed CLI-only collection has an aggregate ceiling of 20 dispatches. Four are consumed: one startup abort, one completed schema-invalid prompt-v1 response and two valid prompt-v2 responses. At most 16 remain. Preserve failures and separate prompt cohorts. Freeze the runner and scoring before exact pre-launch Review, then collect real responses. Replay identical valid outputs in both renderer arms at 1200px and 390px; keep model latency separate from renderer time. No API or release.

**Next decision:** use the collected evidence to identify failures in requested content, supported layouts, action/input continuity and rendering. Then select the smallest experiment that improves the full interaction objective. More profile-form samples alone cannot establish general multi-step UI capability. Progressive presentation and latency need separate observed evidence before any realtime claim.


### Next research candidate: progressive delivery through local Codex (2026-09-28)

The collected profile responses use complete-response publication; the observed 18 generation durations range from 7,123 to 10,827 ms (median 9,072.5 ms). These are descriptive generator measurements, not time-to-first-visible or production performance. Final corpus evidence Review remains pending.

[Official Codex App Server documentation](https://learn.chatgpt.com/docs/app-server) describes a local stdio JSONL transport, `item/agentMessage/delta`, per-turn `outputSchema`, and `turn/interrupt`. The installed Codex 0.156.1 independently generated matching JSON schemas: agent-message deltas carry thread, turn, item and delta fields; turn start accepts an output schema; interrupt identifies thread and turn. Generating schemas made no model request. This establishes an available transport contract, not actual progressive UI behavior or a latency gain.

The next question is whether validated useful UI can become visible before final completion while preserving the last committed screen, input and action correctness. Reuse existing json-render streaming support where sufficient; do not add a BaroCSS-core API without evidence of a unique gap. First inspect the installed helper and prepare a small local no-model protocol/replay test with saved corpus bytes. Synthetic chunk timing must stay labelled synthetic. Then prepare a concrete bounded live packet for independent Review; the exhausted #458 allowance cannot be reused. A new live experiment must record a fresh scoped decision before dispatch. No OpenAI API route, package release or public deployment is implied.

Planner recorded this bounded follow-up as [#461](https://github.com/barocss/barocss/issues/461), NEXT after #458 final Review and integration. It prepares existing-helper reuse, no-model stream replay and a separately reviewable live packet. It does not extend the exhausted corpus allowance.


### #458 accepted, integrated and closed; #461 NOW (2026-09-28)

[Final independent ACCEPT](https://github.com/barocss/barocss/issues/458#issuecomment-5863178898) verified exact task `c6521e11443a943eeea1f52f93e728b3f497d27f`: nine authentic prompt-v2 pairs, 18 valid responses, original 72 screenshots and an independent saved-only replay of all 36 paired comparisons. Prior 4 plus new 16 equals 20 dispatches; historical startup and prompt-v1 failures remain charged. Row 10 was skipped at the ceiling. Local develop merge is `f884df9868838733c0f3f88e328d9702aec8a63b`; post-merge 15/15 tests, frozen plan and claim checks passed, lint had no errors. #458 is closed with v3:done. No release occurred.

The supported samples preserved input, action and next-screen names in both renderers, with equal paired screenshots/layout/state. This supports the local interaction route within the five-component profile contract. It does not establish a unique new renderer advantage or a completed realtime product. Median initial/next generation times were 10,095/8,058 ms (nine observations per stage); full UI still waits for a complete response.

**NOW:** #461 preparation was assigned to Execute after the dependency resolved. Reuse installed stream helpers, distinguish synthetic delivery from actual model streams, preserve validated state/action boundaries, and prepare a concrete separately reviewed live packet. No new model dispatch is authorized by this preparation; the #458 allowance is exhausted.


### #461 corrected preparation accepted; executable experiment next (2026-09-30)

[Independent ACCEPT](https://github.com/barocss/barocss/issues/461#issuecomment-5902436128) covers exact preparation `4cc298252fde3426361991ec956c1448db387ded` and plan SHA-256 `ff9df0ba9c16c08e13a087978009ab4d3dbb6ed031620a6461d9d27493684141`. The durable allowance, duplicate terminal event and authoritative final-item defects are fixed. Review passed 13 focused tests, additional concurrency/final-item probes and all 144 synthetic screenshot hashes. Observed local develop merge is `501d6a11326179005371a286444b7e7979b37f70`; Execute owns final post-merge checks and closure.

The current complete specJson envelope yields no SpecStream patches. Preview requires a complete valid candidate. These synthetic checks establish correctness only; actual early-screen delivery and latency remain unproven.

**NEXT:** [#462](https://github.com/barocss/barocss/issues/462) prepares the executable local app-server launcher with fake stdio tests and exact independent Review. Its fixed proposal uses `gpt-6.1-sol` with `high` reasoning, two sessions and at most four new turns. No live dispatch during preparation. A fresh explicit owner GO is required after the runnable launcher is reviewed. #458's allowance remains exhausted; its historical model labels and evidence remain intact. No API, downloads, release or deployment. The realtime UI objective stays open.


### #462 accepted and closed; launch environment decision pending (2026-09-30)

[Exact launcher ACCEPT](https://github.com/barocss/barocss/issues/462#issuecomment-5903099044) covers `8c0130ca6844313551ee5fbf99988deb1143d52c`. Execute reports local develop merge `c48d4b6204c4728d63204cf1a76d58ab1888de76`, post-merge 57/57 no-model tests, frozen-plan and whitespace checks, and scoped lint with zero errors. #462 is closed with v3:done. No actual app-server or model was launched; early live UI remains unproven.

The current inherited-configuration guard rejects the host. A version switch or profile layer alone does not remove inherited base settings. Execute proposed an owner-provisioned disposable macOS environment preserving the reviewed paths and independent normal owner login. Planner asked Review to assess a smaller documented per-process configuration option before recommending new host provisioning. This is a feasibility question; the accepted launcher and guards remain intact. No environment provisioning, global settings or authentication change is authorized by this record. A concrete compatible environment and fresh scoped owner GO are required before the proposed four-turn experiment. Historical allowances remain closed.


### Owner approves one current-host live experiment (2026-09-30)

After the current-host configuration blocker was explained, the owner explicitly approved proceeding with the experiment in the Planner chat. [#464](https://github.com/barocss/barocss/issues/464) records the new scope: current Mac, existing ChatGPT CLI login, `gpt-6.1-sol`/`high`, two profile sessions and at most four new turns including failed or uncertain starts. The prior configuration-only no-server research scope does not apply to this newly approved live task.

Execute prepares the smallest explicit current-host mode, retaining the default #462 rejection path, managed policy and all accounting/terminal/browser boundaries. A new exact candidate and frozen packet receive independent Review; Planner then issues one scoped GO using this owner decision, without another generic approval request. No global configuration/authentication changes, HOME/CODEX_HOME reassignment, API keys, downloads, VM provisioning, release or deployment. Remaining startup-effect limitations must be reported honestly. Prior #458 allowance stays exhausted.


### #464 sole current-host dispatch: observed startup failure (2026-09-30)

[Exact launch ACCEPT](https://github.com/barocss/barocss/issues/464#issuecomment-5903750393) covers `e5038a0b7232294f3e194ef0edb624ff0883e57b`. Independent affected tests passed 44/44; Execute's full no-model suite passed 75/75. Both sessions reserve their initial slot before initialization. Planner verified a clean accepted worktree and unchanged private host fingerprint, then recorded the sole immutable scoped GO tied to the direct owner approval.

Execute performed the real local Codex app-server dispatch. The process exited during initialization with `invalid transport` during effective MCP configuration loading. The retained error does not establish that the original inherited entry was malformed; the generated CLI overrides are being checked separately. Original stdout was empty; the retained stderr contained the configuration error. Only the `initialize` request was sent. One startup reservation was consumed; zero sessions, model turn requests, completed outputs or accepted screens were observed. UI timing and same-session baseline therefore have N=0. This is a startup failure, not a model/UI quality result or an observed approval refusal. API keys are not required for the approved existing ChatGPT CLI-login route.

The original private report, raw bytes and durable claim are retained. No retry, reset, fallback, global settings or authentication change is permitted under this spent single-launch decision. Final independent evidence Review and serial integration/closure are pending. A smallest supported configuration-compatibility follow-up can be prepared without model calls; any new live dispatch requires a separately reviewed concrete packet and fresh scoped decision. The realtime UI objective remains open.


### #464 accepted bounded failure; #465 native-key correction next (2026-09-30)

[Final independent ACCEPT](https://github.com/barocss/barocss/issues/464#issuecomment-5903933286) covers evidence commit `bc9ddeee008f0bb44bfe08b3bb9d718d67c2a9f8`. Local develop integration is `b4a1037f6f058c4b693907c0abe858943b1626b8`; post-merge 75/75 no-model tests, both plan checks and whitespace checks passed, scoped lint had no errors. The bounded experiment records one real failed startup and zero model/UI timing samples. The one-launch decision remains consumed.

The source-supported defect is in our generated override encoding. Pinned native CLI preserves quoted dotted-key segment characters, while the helper inserted JSON quotes around MCP names. This can create new enabled-only registrations with no command/url; native typed transport validation precedes the enabled flag. The evidence does not establish an original inherited registration defect. No corrected encoding has yet been tested against the native binary.

Planner selected [#465](https://github.com/barocss/barocss/issues/465) as the next bounded preparation: correct supported key encoding, reject unsupported names before startup accounting, add native-parser-faithful no-model tests, and prepare a separately reviewed packet. Execute owns code/integration; existing Review owns exact verdicts. This task authorizes no new app-server/model call or reactivation of the spent #464 decision. The broader actual progressive UI experiment remains open; no release or deployment occurred.


### #465 correction accepted and integrated; fresh live decision pending (2026-09-30)

[Independent preparation ACCEPT](https://github.com/barocss/barocss/issues/465#issuecomment-5904209043) covers exact `937593ca8780e08204105785db9062df76010d05`. [Execute closure](https://github.com/barocss/barocss/issues/465#issuecomment-5904231542) records local develop merge `3a0fc36c539630dcf44f032b4a8b1b712fc59f1b`, post-merge 80/80 no-model tests, both freeze checks and scoped lint/whitespace passes. #465 is closed with v3:done.

Supported native key segments now target original registrations without adding quoted aliases. Unsupported names reject before claim/spawn. Corrected plan SHA-256 is `31dafc46de475fe7de3160e51bc5a6426e8bdadfdfbe0760b03e1d369a3ccb34`; profile is `11e4608299ac6c7ff85b2ddb1af1f842e65abad9c729d09250a4cfc7db1d0656`. The original #464 private bytes, decision and consumed claim remain unchanged. No extra native/config-only probe, app-server/model run, retry, release or deployment occurred. Installed-native compatibility and real UI timing remain unmeasured.

The concrete future proposal retains two profile sessions, gpt-6.1-sol/high, at most four new turns including failed/uncertain starts, 180 seconds per turn and 720 seconds total, one launch and no retry. Existing ChatGPT CLI login is used; no API key or global configuration/authentication changes are needed. The prior single-launch decision was consumed by initialization failure. Planner must obtain fresh scoped owner authority, bind the accepted candidate/plan/profile and current private fingerprint, and coordinate exact launch review before a new dispatch.


### #466 freshly approved native run: initialization passed, startup phase stopped (2026-09-30)

The owner directly approved a new current-Mac gpt-6.1-sol/high experiment with two sessions, at most four NEW reservations including failed/uncertain starts, 180 seconds per turn, 720 seconds total and one launch/no retry. [Exact runtime ACCEPT](https://github.com/barocss/barocss/issues/466#issuecomment-5904304807) verified corrected runtime `937593ca8780e08204105785db9062df76010d05`, its plan/profile and fresh private host fingerprint. Planner then recorded a distinct immutable scoped GO tied to that new direct human approval. Prior #464 stayed spent.

The sole actual native dispatch returned an initialize response, demonstrating native configuration loading/initialization for the inspected host and corrected key encoding. A retained `thread/start` attempt had no accepted response. Source-defined global startup status/account notifications then hit the client's pre-turn ownership guard. Remote-control status was disabled; the messages were notifications, not model/tool requests or an observed approval denial. Native session creation remains uncertain and charged. One startup reservation was consumed; model `turn/start` requests, accepted sessions/turns, UI observations and static-baseline samples are all zero. No UI/model latency statistics or early-delivery conclusion are supported. Original bytes/provenance and both spent claims remain private and unchanged. No retry occurred.

[Final evidence ACCEPT](https://github.com/barocss/barocss/issues/466#issuecomment-5904516011) covers `92c54d162650ee557042660aa3bd3c3e2fce72e4`. [Closure](https://github.com/barocss/barocss/issues/466#issuecomment-5904532098) records serial local develop merge `971e1ed28e5668be11d04a204c8274c3ee2c5f49`, unchanged runtime and passing required plan/whitespace checks. #466 is closed with v3:done; the broader actual realtime UI objective remains open. No release/deployment occurred.

Planner selected [#467](https://github.com/barocss/barocss/issues/467) next: audit startup/session/turn protocol phases against retained real native bytes and pinned schemas/source; narrowly handle validated passive startup metadata while retaining unknown/tool/active-control/identity failure boundaries; add saved-only replay and negative regressions; prepare an independently reviewed corrected packet. Execute owns this local preparation after #466 closure. No new native process, app-server/model call, connection, retry or GO is authorized by #467; neither spent decision may be reused.


### #467 preparation closed; source-confirmed rate metadata gate before next live run (2026-09-30)

[Final preparation ACCEPT](https://github.com/barocss/barocss/issues/467#issuecomment-5905047009) covers `7347c7ea8dfe1b5ef7cfc9ffdc3539aa9d93f093`. The saved-replay UTF-8/envelope findings were corrected and independently checked: 19/19 focused tests and unchanged actual three-frame startup replay passed. [Closure](https://github.com/barocss/barocss/issues/467#issuecomment-5905081149) records local develop merge `27d69fd64af044421c9506fdcc31821c9bf9230c`, post-merge 107/107 affected no-model tests, both plan checks, scoped lint/whitespace checks and saved replay. #467 is closed with v3:done. Both real spent claims and original private provenance remain unchanged. No new native/model run occurred.

A targeted prospective runtime check found a separate concrete gate before seeking another paid-run approval. Pinned Codex 0.156.1 bespoke event handling routes TokenCount to `handle_token_count_event`, which can emit global `account/rateLimits/updated` when rate limits are present. Its schema has rateLimits metadata without thread/turn identity. The current passive allowlist omits it and the active identity guard rejects it. The [independent emission, routing and wire proof](https://github.com/barocss/barocss/issues/468#issuecomment-5905226635) establishes possible normal emission when rate-limit data is present, not a guarantee for every turn or a new native observation. Prospective runtime eligibility for the existing packet is held on this specific gap; startup preparation remains accepted.

Planner assigned [#468](https://github.com/barocss/barocss/issues/468) to Execute: narrowly validate passive rate-limit metadata, retain phase/ceiling/tool/unknown/identity failure rules, add schema-shaped no-model regressions and saved-startup continuity, then freeze/review/integrate the corrected packet. Existing Review owns the independent exact verdict. This task authorizes no native process/model/server/connection probe, retry, GO, global/auth change, release or deployment. Actual native session/high-effort/model/UI timing remains unmeasured and the broader realtime objective stays open.


### #468 preparation closed; corrected live packet pending runtime gate (2026-09-30)

[Independent preparation ACCEPT](https://github.com/barocss/barocss/issues/468#issuecomment-5905398584) covers exact `693dc5a6336cddb930fdfd368b4cf1df5901b753`. [Closure](https://github.com/barocss/barocss/issues/468#issuecomment-5905452382) records serial local develop merge `98f196f87d7ed93289d9aa34b6b47fcacc4fbccf`, post-merge 39/39 targeted no-model tests, both plan checks, scoped lint/whitespace passes and unchanged actual three-frame saved startup replay. #468 is closed with v3:done. Conditional rate-limit metadata now receives schema validation before the owned-turn gate and remains informational; it cannot advance session/turn/UI state or authorize dispatch. Both actual spent decisions and original private provenance remain unchanged.

PACKET-468.md binds corrected plan `2a9f1db5a180a45c19bc9f9e58d2fad285fb6f048e0f67fb566ad41667dc89ea` and profile `7404fdd3cdc5ecb49185bad38487e675e84e367338aaac27003d3ac7aaef2ace`. Planner has requested separate prospective exact runtime Review using retained evidence before seeking another owner decision. Proposed bounds remain current Mac, pinned Codex 0.156.1, existing ChatGPT CLI login, gpt-6.1-sol/high, two sessions, max four NEW reservations including failed/uncertain starts, 180 seconds per turn, 720 seconds total, one launch and no retry/fallback. Fresh scoped owner authority, matching current host evidence and immutable GO are separate future launch conditions. Neither prior decision can be reused.

No native/model/server run, connection probe, release or deployment occurred. The rate notification fix is source/fixture evidence, not a native rate-update observation. Actual native session/high-effort/model/UI timing remains unmeasured; the broader realtime UI objective remains open.


### #468 conditional prospective runtime ACCEPT; owner decision pending (2026-09-30)

[Separate prospective runtime ACCEPT](https://github.com/barocss/barocss/issues/468#issuecomment-5905476770) binds exact `693dc5a6336cddb930fdfd368b4cf1df5901b753` and PACKET-468.md plan/profile. Review reused retained preparation evidence and checked exact clean HEAD, freezes and the live path; it did not repeat broad tests or run native/model processes. No further concrete runtime defect was established within this bounded review. Unknown/control/tool/identity/ceiling failures still stop and charge. Source validity is not native session/high-effort/model/UI evidence.

Planner's fresh read-only host inspection matches the retained private host fingerprint. Review acknowledges that as Planner evidence, not its own independent inventory run. Fresh direct scoped owner authority is still absent; no GO or renewed allowance exists. Planner will ask for one new current-Mac gpt-6.1-sol/high experiment, two sessions, at most four NEW reservations including failed/uncertain starts, 180 seconds per turn, 720 seconds total, one launch/no retry. Exact clean task HEAD and fresh pre-GO/dispatch fingerprint checks remain mandatory. Both previous decisions stay spent; the actual progressive UI objective stays open.


### #469 bounded native outcome accepted; measurement stage ends (2026-09-30)

The owner directly approved the reviewed one-launch/four-reservation packet in Planner, then asked when experiments end and what data is retained/transformed. Planner created [#469](https://github.com/barocss/barocss/issues/469), recorded a distinct immutable GO after fresh matching host/clean-candidate checks, and delegated the sole dispatch to Execute. Runtime remained `693dc5a6336cddb930fdfd368b4cf1df5901b753`; prior decisions stayed spent.

The native initialize and thread/start responses were observed. The approved profile rejected the native session: one instruction source where the contract requires none, and source vscode where it requires appServer. Other checked session settings match. One launch and one startup reservation were consumed. Two request attempts were recorded; no turn/start was sent. Accepted profile sessions, model/UI turns, actions and baseline samples are zero. The 6.764-second elapsed observation includes startup/cleanup and is not model latency. Raw bytes, six parsed frames, request metadata, chunk/event provenance, private claims and derived audit records remain private and intact. Missing successful-turn artifacts are recorded explicitly.

[Exact independent outcome/data-lineage ACCEPT](https://github.com/barocss/barocss/issues/469#issuecomment-5906698564) covers documentation candidate `3d325f146a92a263b78bd0864ef489c44664cadd`, unchanged runtime/package/frozen sources, private preservation, truthful counts, request-body reconstruction limits and stage exit. Review independently verified the historical 18 valid complete outputs; the #460 calibration pair is included, not counted again. Execute's separately retained authored-demo browser/controller evidence passes 12/12; Review reused it without broad browser retesting. [Closure](https://github.com/barocss/barocss/issues/469#issuecomment-5906731371) records local no-ff merge `f2931530193ef6835b1ba27e5aadfd1966793427` and passing post-integration plan/corpus/private-preservation/diff checks plus 12/12 authored-demo tests. #469 is closed with v3:done; Execute has claimed #470 as v3:running.

This measurement stage ends with the bounded negative outcome. Planner does not select an automatic further paid/protocol-fix loop. The remaining app-server accepted-session/model-turn gap stays documented. [AI UI Data Flow](AI-UI-Data-Flow) maps captured bytes, parsed/validated data, host state/actions and visual results; it distinguishes actual, synthetic, saved and source-shaped evidence.

The next concrete delivery milestone is [#470](https://github.com/barocss/barocss/issues/470): make the existing private renderer locally consumable with built exports/types, an example and a separate consumer, serial after #469 closure. Keep the five-component screen contract and privacy. Preserve historical frozen baseline evidence rather than silently rewrite it for new docs/build changes. No new model call, external download, public package publication or deployment is part of that task.


### #470 local library delivery accepted, integrated and closed (2026-09-30)

The measurement stage has produced a usable local library milestone. [Exact independent ACCEPT](https://github.com/barocss/barocss/issues/470#issuecomment-5907282193) covers `9ef4cc17723e2908e17a578c3f3f4195eaff0c66`. [Closure](https://github.com/barocss/barocss/issues/470#issuecomment-5907347535) records serial local develop merge `eb6b3d96a0d9126c54577377e46442d805592028`, independent and post-integration 3/3 consumer checks with zero skips, zero page errors/external requests, scoped lint/diff and unchanged progressive freezes. The three existing published packages' local pack/type/import checks also pass against retained builds; no published runtime change is part of this milestone.

`packages/barocss-render` builds private ESM JavaScript and declarations with root exports Renderer, validateSpec and classesFor. A separate consumer imports only copied package metadata/dist and installed peers, not repository source JSX or research scripts. The example uses host-owned state/actions, error handling and last-valid-screen retention. Renderer/validator implementation bytes and the five-component screen contract are unchanged. Build and browser evidence is authored/form-compatible data with zero model calls, distinct from the historical 18 actual responses and #469 startup failure.

The README now describes the actual built exports, inner-screen data input, host parsing/state/action/CSS-runtime ownership and prototype limits. Its intentional historical #458 checksum mismatch is documented; original freezes, claims, private outputs and the retained clean 18-valid baseline remain preserved. New exact build evidence does not inherit model execution authority. #470 is closed v3:done. No new native/model call, download, public package publication, release or deployment occurred. This is a private local consumer milestone, not a general UI catalog or live generation/latency verdict.
