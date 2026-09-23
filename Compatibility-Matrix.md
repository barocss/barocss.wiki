# Compatibility Matrix

Last verified: September 23, 2026. This is a selected test matrix, not an overall Tailwind compatibility percentage.

## Measured baseline

The comparison pins **Tailwind CSS 4.1.13**. It supplies matching test theme values, parses both generated CSS outputs with PostCSS, and ignores formatting and comments. Selectors, declarations, nesting, and at-rules remain part of the comparison. The 15 committed fixtures produced **8 matching CSS structures, 7 different structures, and 0 empty BaroCSS rules**. The comparison tests passed. See the [comparison method and raw observations](https://github.com/barocss/barocss/blob/develop/packages/barocss/docs/tailwind-compatibility.md) and [Mirror Issue #67](https://github.com/barocss/barocss/issues/67).

This sample covers selected utilities and the `focus`, `hover`, and `md` variants. It uses a fixed test theme; it does not assess full theme or default-style output. Build scanning, plugins, class ordering, and other browser lifecycle behavior are outside this matrix. The measured BaroCSS code was merged into `develop` in [PR #71](https://github.com/barocss/barocss/pull/71). To reproduce the CSS sample from the repository root, run `pnpm install --frozen-lockfile` and `pnpm --filter @barocss/kit exec vitest run tests/compat/compare.test.ts`.

| Syntax | CSS structure | Evidence and limit |
| --- | --- | --- |
| `block`, `hidden`, `overflow-hidden`, `text-center`, `bg-red-500`, `bg-[#ff0000]`, `grid-cols-2`, `field-sizing-content` | Match (8 fixtures) | Same parsed structure with the test theme. |
| `p-4`, `-mt-4` | Different (2 fixtures) | Tailwind inlines the spacing value; BaroCSS uses a theme variable. Browser effects were not checked in this comparison. |
| `focus:block` | Different | Nested versus flat selector. Browser effects were not checked. |
| `hover:block` | Different | Both outputs contain `@media (hover: hover)` after the Core fix; nesting differs. |
| `md:block` | Different | Both fixtures use `48rem`; media query syntax and nesting differ. The earlier `768px` comparison used mismatched inputs. |
| `inset-ring-2` | Different | Shadow variables and property structure differ. |
| `mask-linear-from-50%` | Different | BaroCSS emits a rule after the fix, but the supporting property structure differs. |

## Browser effect checks

[Guard's Chromium 153 review](https://github.com/barocss/barocss/issues/67) checked four selected behaviors: `hover:block` before and after desktop hover and after a touch-mode tap; `md:block` at 767, 768, and 769px; and the default computed styles and 100×100 PNG output for `inset-ring-2` and `mask-linear-from-50%`. The compared effects matched in those tested states. CSS structure differences above remain. Firefox, WebKit, other themes, and wider class combinations were not measured.

Tailwind CSS 4.3.3 is a proposed future comparison target, **not a verified row**. The [version policy decision](https://github.com/barocss/barocss/discussions/70#discussioncomment-18561456) requires exact versions, fixtures, output, environment, and separate CSS structure and browser effect judgments before adding a claim.
