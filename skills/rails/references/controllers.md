# Controllers and routes

Load, authorize, invoke domain behavior, respond. The route and controller rules in [rails](../SKILL.md#controllers-and-routes) apply first.

## Load and authorize

Find nested records through their authorized parent; authorize every action; scope indexes through `policy_scope` ([authorization](authorization.md)). Base controllers may load shared context; route nesting alone grants nothing.

## Compose the request

- If controller glue grows, question the model, constraints and request contract first; fix the mismatch instead of adding coercion, fallback branches or adapters. Keep happy and failure paths direct.
- Domain rules stay in [models](models.md). Controllers may pick defaults and compose request inputs without teaching primitives about the page. Expose one coherent object to the view, not many computed instance variables.
- Params: one private `*_params` with `params.expect`; nested arrays and hashes declared explicitly, never `permit!`; the same keys across sibling forms. Use assignment, nested IDs and `_destroy` rather than manual reconciliation or delete-and-recreate loops.

## Resources

- Standard resources with explicit `only:`; a distinct state-changing operation gets a singular resource, controller and policy instead of custom actions or operation dispatch in `update`.
- Controllers match the route hierarchy. Ownership context lives in the URL; sessions may remember a preference but never silently pick a different owner. Query params carry filters, pagination, sort and transient form or view state. Plain identifiers; no needless `controller:`, `as:` or constraints. Reuse an existing page or form.
- Consolidate genuinely shared lifecycles; split different use cases rather than adding caller flags. Preview by rendering the form of the real unsaved model; persist only on explicit save. GETs apply URL state in memory and never write.

## Respond

Ordinary flows redirect; invalid submissions render with `:unprocessable_entity`. Add formats only for real callers. In-place changes use action-named Turbo Stream templates that reuse the canonical record and form partials ([frontend](frontend.md)); no pagination-specific frame or stream branches scattered across unrelated controllers. A route change updates redirects, links, forms, templates and request tests together. Never log params or records.

## Verify

`bin/rails routes`, narrow request tests (status, redirects, permissions, effects; no markup, per [tests](tests.md)), lint.
