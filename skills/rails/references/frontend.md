# Frontend

ERB, Rails helpers, Turbo and small Stimulus controllers on the project's stack; components, tokens and themes per [rails](../SKILL.md#components-helpers-and-classes). Appearance work also follows [design](design.md).

## Compose

- Fewest clear lines: existing primitives and native HTML, then server rendering, Turbo and partials; Stimulus only for behavior the server cannot express; a ViewComponent for meaningful reusable structure.
- Domain rules and queries stay with their model. Templates compose explicit values; helpers format small values. Prefer safe deterministic formatting to display settings when no real user choice is lost.
- Reuse the canonical typed-field renderer instead of rebuilding inputs per page; express real presentation differences through a small explicit contract, not a global mode that rewrites every input. Resource partials use strict locals and serve both pages and streams; no mode flags making one partial serve unrelated layouts.
- Generic primitives know only their mechanics (a dialog opens and closes; the caller supplies title, content, actions). Feature behavior lives in feature adapters; no shared controller branching on page IDs or domain types. Domain shells keep mandatory approval and error controls; custom content fills bounded slots and cannot replace them.

## One form state

Native `form_with`/`fields_for`, nested attributes and server-rendered previews before bespoke draft state. Coherent form and URL state with per-boundary allowlists: edits keep child IDs and destruction markers; preview and copy endpoints do not accept those identities automatically. No parallel state in hidden helpers or JavaScript. One DOM-id helper everywhere; preserve morph identifiers, refresh conventions and genuinely permanent client state. Forms follow the nested routes.

## Interactions

- Streams use action templates and the same partials as pages; normal navigation redirects; broadcast only where background changes warrant it.
- Stimulus owns its declared targets, values and actions and releases timers, listeners and instances on disconnect. Independent behaviors compose through explicit events: sorting changes order, autosave decides persistence through bubbling change events when the form owns saving. Adding or removing unsaved rows refreshes derived and preview state just like editing an input. Pagination must not teach unrelated components that a stream means load-more.

## Access and style

Native accessible controls first; custom ones support labels, keyboard, escape, outside click, focus restoration and ARIA state. Styling with a single owner stays with its markup; promote to `components/` only for real shared primitives. Reuse semantic tokens and existing state and tone helpers.

## Verify

Asset build, then the affected flow in the browser against the [design](design.md#verify) checklist. No UI or DOM tests ([tests](tests.md#hard-boundary)); extracted non-visual rules get unit tests.
