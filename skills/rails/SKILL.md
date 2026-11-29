---
name: rails
description: Ruby on Rails conventions for Logven-style apps - placement and naming, models, plain resourceful controllers and REST routes, Pundit, migrations, ERB/Turbo/Stimulus, ViewComponents, Tailwind tokens and themes, interface design, and minimal non-visual tests. Use for any Rails code, review or verification choice.
---

# Rails

Rails 8 with ERB, Turbo, Stimulus via importmap, ViewComponent, Tailwind v4, Pundit and Minitest. Retain the project's stack; no parallel client framework, npm pipeline or services layer. Read the matching reference before working on a layer:

| Layer | Reference |
|---|---|
| Records, queries, invariants, lifecycle, jobs and effects | [models](references/models.md) |
| Routes, request flow, params, responses | [controllers](references/controllers.md) |
| Policies, scopes, tenant isolation | [authorization](references/authorization.md) |
| Schema, indexes, constraints, rollout | [migrations](references/migrations.md) |
| ERB, partials, components, Turbo, Stimulus, CSS | [frontend](references/frontend.md) |
| Visual design, layout, states (any stack) | [design](references/design.md) |
| Verification and tests | [tests](references/tests.md) |
| Why: Paul's rewrites and recurring review corrections | [foundations](references/foundations.md), [review patterns](references/review-patterns.md) |

## Where code lives

- **Domain** in `app/models/<domain>/`: Active Record models and plain Ruby objects together, no `app/services`. Namespaced AR modules set `self.table_name_prefix`. Shared model capabilities are concerns in `app/models/concerns` (`Auditable`, `Meterable`, …).
- **Generic infrastructure** in `lib/` (e.g. `lib/runtime`), independent of app models and product vocabulary.
- **Namespaces mirror**: controllers, views and their tests follow the route (`Workspaces::Sheets::RecordsController`, `app/views/workspaces/sheets/records/`); policies follow the model (`Sheets::Record` → `app/policies/sheets/record_policy.rb`); tests mirror source paths. Mailers and jobs use the Rails directories.
- **One class per file**; constants live on their owning class. Templates, SQL, prompts and other assets sit beside their owner (`builder/prompts/`).
- **Names** state the domain role without repeating the namespace; operations are named specifically. Rename before building on a wrong concept; keep pure moves apart from edits.

## Controllers and routes

- Controllers are **plain Ruby with the seven REST actions only**, inheriting the namespace base (`Workspaces::BaseController` loads and authorizes the workspace and operation). Flow: load through the authorized parent, `authorize`, call domain behavior, respond. `section :sheets` marks the nav section.
- Routes are **only `resources` / `resource` with explicit `only:`**, nested under their owner, grouped with `scope module:` and `namespace`. Never bare `get`/`post`/`patch` routes, `member`/`collection` blocks or custom action names; the only exceptions are framework endpoints (health, PWA manifest).
- A distinct operation is its own singular resource with its own controller and policy: `resource :build, only: :create`, `resource :review, only: :update`, `resource :theme, only: :update`, never `post :build` or a branch inside `update`.
- Strong params via one private `*_params` with `params.expect`. Invalid input re-renders with `:unprocessable_entity`; in-place changes use action-named `*.turbo_stream.erb` templates.

## Components, helpers and classes

- **ViewComponents** (`app/components/<name>_component.rb` + `.html.erb`) for reusable structure with slots (`renders_one`, `renders_many`): `DialogComponent`, `MenuComponent`, `PageComponent` (cursor pagination with lazy Turbo frames). Generic components know only their mechanics; callers supply content and actions.
- **Partials** under the resource they render, with strict locals, reused by pages and streams.
- **Helpers** format small values directly (`time_helper`, `meter_helper`); no formatter class behind a helper. `ApplicationFormBuilder` is the form builder (pending labels like "Saving…" on submit).
- **Stimulus** controllers in `app/javascript/controllers/<name>_controller.js`, one behavior each; new importmap pins are dependencies and need approval.
- **Icons** are Lucide, saved unchanged in `app/assets/images/icons` and rendered with `svg_tag "icons/<name>"`; never drawn by hand.

## Tokens and themes

Tailwind v4 sources in `app/assets/tailwind/`, imported by `application.css` in this order:

| Layer | Holds |
|---|---|
| `tokens/palette.css` | Raw colors: `--color-*: initial`, a neutral scale and hues, each `light-dark(light, dark)` |
| `tokens/semantic.css` | Roles built on the palette: `page`, `card-surface`, `dialog-surface`, `field`, `divider`, `ink`/`ink-soft`/`ink-faint`, `primary`, `success`, `warning`, `danger` with `-text`/`-surface` |
| `tokens/features.css` | Feature tokens derived from semantic ones (charts, sheet grid, map, filter chips) |
| `tokens/scale.css` | Font (Geist), named text sizes (`heading`, `label`, `meta`, `caption`), weights, leading, radii (`well` < `ctl` < `card` < `composer`), spacing |
| `base/` → `components/` → `layout/` → `features/` → `content/` | `@layer components` classes (`.btn`, `.btn-primary`, `.card`, `.tag`) via `@apply`, then shell/page layout, feature styles, prose |

Markup uses semantic utilities (`bg-page`, `text-ink-faint`, `rounded-ctl`, `text-meta`), never raw hex or palette steps. A new color is a semantic or feature token, defined with `light-dark()` so both themes work. Themes: `<html class="<%= current_user.theme %>">` sets `light`/`dark`; with no choice, `prefers-color-scheme` applies through the custom `dark` variant. Check every UI change in both themes.

## Boundaries

Foundations expose small explicit contracts; higher owners compose them and choose policy. Mechanisms integrate locally without leaking their transport into unrelated consumers. Avoid template → helper hash → component translation chains, caller detection, thread-locals, monkeypatches and speculative registries. Prefer an existing owner or direct method to a new file or layer; extract an object for a coherent responsibility even with one caller, inline wrappers that add nothing. Share a resource interface only when identity and lifecycle match; independent options stay attributes; polymorphism (STI) only for real types. Reuse existing casting, validation, identifiers and policies; small duplication beats coupling unrelated domains.

Required configuration via `ENV.fetch` or credentials; user-facing strings follow the existing localisation approach and the product vocabulary. Keep framework authentication and bootstrap defaults without a concrete reason. Before deleting apparently unused code, check framework, dynamic and public callers; text search is not proof. **No code comments.**

## Verify

The project linter (`bin/standardrb`), `bin/rails zeitwerk:check`, focused tests per [tests](references/tests.md), `bin/rails routes` for route changes, and the browser for UI.
