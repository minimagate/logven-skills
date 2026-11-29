# Design

Applies in any stack. A Haiku builder ships the first version; a Sonnet subagent runs a design pass only when the user asks. Both follow this file; no plan-approval pause. Start from the request, the existing screens, styles, components and any project design reference; for Rails implementation, follow [frontend](frontend.md).

## Start from the product

- Follow the existing design system: palette, typography, spacing, radii, components ([tokens](../SKILL.md#tokens-and-themes)). Improve consistency; never import or invent a competing system. Copy existing components and layouts where they exist.
- Fewest visual elements and layers that deliver the interaction, keeping accessibility and useful content.
- Hierarchy serves the task: context, working content, next action. No arbitrary previews, decorative metrics, invented metadata or redundant containers.
- Render user-entered names verbatim; keep source units, currency and meaningful precision. Never humanise names, guess units or round away differences.

## Hierarchy and space

- Compact, regular spacing: no oversized padding, empty cards, inflated controls or dead zones; keep grouping, touch targets and narrow-screen use.
- Nest geometry: an inner radius fits its parent's curve, usually smaller by the inset. No equal large radii at every level, pill-shaped rectangles, doubled borders or box-in-box clutter; use spacing or surface contrast instead of a meaningless container.
- Semantic colors in every supported theme; consistent status meanings, readable contrast, visible focus, color paired with labels. Restraint with borders, shadows, gradients, icons and motion, without banning established treatments.
- Weight, alignment and proximity before larger type. Align comparable numbers; prioritise useful content at small widths; keep action placement stable across states.

## States

Resolve empty, loading, error, disabled, selected and long-content states. Semantic HTML, accessible names, keyboard navigation, escape and focus restoration.

## Verify

In a real browser at desktop and narrow widths, in light and dark themes: interactions, console errors, asset build. Say honestly when browser verification was not possible. No UI, DOM, snapshot, component or browser tests.
