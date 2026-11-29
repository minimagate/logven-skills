# Tests and verification

Read before choosing checks, even when no test file changes. The UI boundary holds in every stack; commands and helpers are Rails-specific.

## Hard boundary

Never add, expand or keep tests of presentation or browser behavior, whatever the file name or framework. Forbidden: `assert_select`, `css_select`, Nokogiri or other DOM parsing, HTML or rendered-text assertions, CSS classes, element attributes, templates and partials, component rendering, snapshots, screenshots as assertions, system, Capybara or Playwright tests. This applies inside request, helper, component, mailer and model tests too. Never run `bin/rails test:system`. Existing UI tests are not a precedent; [review](../../review/SKILL.md#mandatory-findings) removes any that the change adds or touches, replacing them with a non-visual contract only where real logic needs one. Only a later explicit user instruction changes this.

A request test may assert status, redirects, authorization, persisted state, side effects and a non-visual API payload or media type, never HTML or Turbo Stream markup. UI-only changes are verified in the browser plus the asset build.

## Choose the contract

- Read the nearest tests and `test_helper` first: Minitest, existing auth and setup helpers, fixtures; mirror source paths.
- Test the narrowest public boundary: model invariants, policy permissions and tenant isolation, non-visual HTTP behavior, job and mail effects, external API contracts. Not framework mechanics; not one contract in several layers.
- A bug gets the smallest non-visual regression test, then a fix of the cause and a check of shared callers.
- Cover distinct changed behavior, material denial and failure paths, and relevant retry, idempotency or concurrency risks. No test per file, getter, page or extracted class: every case protects a real failure.

## Keep evidence direct

- Linear arrange, act, assert; repeated plain setup is fine. Exact observable outcomes; reload persisted state. No helpers, factories or combinatorial cases that hide behavior; public setup APIs only, never instance-variable poking.
- Stub only external providers and nondeterminism, never the subject's logic; never call live providers. Rails mail and job helpers for enqueues, deliveries and arguments, not rendered bodies.
- Scenario and eval cases assert the known business result, not just "doesn't crash", with setup, input and expected outcome readable together.
- Order-independent and parallel-safe: no fixed IDs, shared mutable state or clock races.

## Failure integrity

Reproduce narrowly and decide whether the application, test, requirement or environment is wrong. When the test states the requested behavior, fix the application. Never weaken assertions, skip tests or over-stub for a pass; change expectations only on evidence. Tests-only work that exposes an app bug reports it without widening scope.

Run changed tests and the linter, then broader checks proportionate to impact (`bin/ci` only before shipping). Report exact results and limits.
