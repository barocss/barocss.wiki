# Lism CSS: property classes and AI-facing design vocabulary

## Status and evidence (2026-10-02)

Owner supplied the [hover documentation](https://lism-css.com/en/docs/property-class/hov/).
This is a bounded review of official documentation and current local BaroCSS source at
`0c1d3c828e2e58e3b6035a85b107b94bef0e34a0`. It establishes documented mechanisms and a comparison
question, not browser equivalence, model quality, performance or an adopted package/API change.
No dependencies, MCP servers or models were installed or executed.

## Documented mechanisms

| Mechanism | Documented example | Meaning |
|---|---|---|
| Property/value class | `-bgc:brand` | A background token selection |
| Variable-consuming property | `-bgc` with `--bgc` | The class supplies the property rule; a variable supplies its value |
| Property hover | `-hov:-bgc` with `--hov-bgc` | Changes the background on hover |
| Named hover preset | `-hov:underline` | Applies a predefined hover effect |
| Parent-driven child hover | `set--hov` and `-hov:in:zoom` | Inherited internal state variables drive a child effect |
| Layout primitive | `l--withSide` | A side/main arrangement that can wrap vertically |

[Property classes](https://lism-css.com/en/docs/property-class/) use abbreviated property names,
optional named values, and separate breakpoint variable consumers. Token utilities and variable
consumers are distinct forms. A number such as `20` in `-p:20` selects a spacing token; it is not a
literal promise of 20px. [Naming conventions](https://lism-css.com/en/docs/naming/) separate layout,
trait, set and utility prefixes and distinguish token variables from element property variables.

The [hover page](https://lism-css.com/en/docs/property-class/hov/) defines variable-driven property
changes, presets and parent-driven child effects. Its shown direct-hover CSS uses
`@media (any-hover: hover)`; parent effects consume inherited internal state variables. A React
`hov` object can emit both a class and a CSS variable. The interesting structure is separation of
state, affected property and destination value; the colon itself does not create browser behavior.

[WithSide](https://lism-css.com/en/docs/primitives/l--withSide/) declares the desired side width and
main-content minimum through variables. Flex wrapping changes the arrangement when space is
insufficient, without media/container queries for that primitive. This expresses layout intent
rather than requiring a caller to choose a viewport breakpoint.

The official [MCP documentation](https://lism-css.com/en/docs/mcp/) describes component references,
property mapping, tokens, document search and CSS-to-Lism suggestions for coding tools. This is
AI access to design knowledge, not proof of enforced JSON validation or successful model output.

## BaroCSS comparison and ownership

Current local source already contains `hover:` and `group-hover:` variants and variable-valued
background utilities: see `packages/barocss/src/presets/variants/`,
`packages/barocss/tests/engine.basic.test.ts` and `packages/barocss/tests/compat/corpus.ts`.
No new comparison suite was run in this review. Lism's `any-hover` and BaroCSS's documented
`hover: hover` wrapping must not be treated as equivalent on hybrid input devices without testing.
A colon-prefixed alternative would also interact with BaroCSS's existing variant parser.

The current `@barocss/render` contract permits only Layout/Card/Text/Input/Button and fixed style
choices. It does not accept a `hov` property, arbitrary classes, token objects or CSS variables.
#498's host table/navigation/preset is separate from those public Specs. General CSS engine
capabilities do not automatically become AI-controlled render fields.

## Product interpretation and next decision

Inference: a small vocabulary of layout intent, semantic tokens and named interaction presets may
help an AI choose consistent screens. Short abbreviations alone do not establish lower token cost,
fewer errors or better design. A new CSS grammar is not required to evaluate that idea.

Record this as research, not a ready implementation Issue. The smallest candidate comparison is
three authored gallery cases (interactive button, parent/child card, side/detail layout), rendered
with an existing BaroCSS host preset. Inspect normal/hover/focus and narrow/touch behavior, compare
expected styling and permitted choices, and record JSON/screenshots with exact provenance. A static
screenshot cannot prove hover or keyboard behavior. Only an observed missing scenario should lead
to a bounded render contract proposal; actual model comparisons still require their own authority.
