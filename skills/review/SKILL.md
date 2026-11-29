---
name: review
description: One adversarial review of a branch, PR or diff by a single fresh-context Sonnet reviewer, and the mandatory final review before any PR opens. Challenges behavior, assumptions and integration beyond repository rules; strips UI/DOM tests and code comments.
---

# Adversarial review

Find substantiated defects and consequential design risks in the complete change and its integration. Repository rules inform the review; they do not limit what counts as a bug.

## Contract

- **One reviewer, whole scope:** a fresh-context Sonnet subagent. Never the agent that built the change, never split by lens, never a Haiku pass.
- **Read-only:** no edits, commits or subreviewers. It returns findings; the main agent fixes them (through Haiku builders) and has the same reviewer recheck the affected paths.
- **Before every PR:** [deliver](../deliver/SKILL.md#open-a-pr) runs this review first.
- **Someone else's branch or PR:** the review ends with findings, mandatory ones included; fixes and removals happen only on your own pre-PR review or when asked.

## Mandatory findings

Report these every time, whatever else the review finds. The main agent applies them before the PR.

1. **UI and DOM tests:** every test in the diff or in a test file it touches that asserts markup, DOM, rendered text, CSS classes, templates, components, snapshots or runs system/browser tests ([boundary](../rails/references/tests.md#hard-boundary)). Remedy: delete it; keep or add a non-visual contract only if real logic needs one.
2. **Code comments** added or kept in changed lines. Remedy: delete; move a real reason into the commit body.
3. **Attribution:** model, tool or agent names, co-author trailers or signatures anywhere in the change, its commits or the PR text.

## Establish actual behavior

Pin the request, the intended behavior and the exact diff and base. Read the full diff, affected callers, consumers, data model, tests and relevant runtime and dependency contracts; load applicable skills via [how-we-work](../how-we-work/SKILL.md#discover-before-acting). Form your own account of what the code does and challenge the plan's assumptions, not just compliance.

## Challenge and falsify

Trace plausible counterexamples; read unchanged code when that proves an integration defect. Questions, not separate assignments:

- **Intent:** Does it solve the actual request? Which assumptions or product decisions could be wrong even with every convention followed?
- **Boundaries:** Can another tenant, role or hostile input reach this path? Indirect lookups, mass assignment, injection, secrets, sensitive logging. UI restrictions are not authorization.
- **Time and failure:** Twice, out of order, concurrently, after a timeout, between transaction and side effect, during recovery? Prove that locks, constraints and idempotency actually protect it.
- **Integration:** Do callers, protocols, persistence and deploy order still agree? Can old data or a partial rollout break the new assumptions? Trace deletion and ownership chains.
- **Load:** Memory, query count, latency, external calls for a named plausible workload; no invented scale.
- **Composition:** Does a capability work through a local boundary or force unrelated components to learn its transport? Are canonical typed controls reimplemented? Can add/remove/reorder or invalid unsaved input leave stale state? Can custom content drop mandatory controls?
- **Representation:** Does each query return the entity and cardinality the page shows, using canonical predicates and metrics? Are protocol variants unambiguous and defaults truthful? One fact with several mutable copies? Known entities hidden in blobs? Primitives choosing caller policy, or callers duplicating intrinsic rules?
- **Complexity:** Can an existing API, native feature or direct method replace machinery? Do types, options, controllers, wrappers and configuration earn their place? Keep meaningful single-caller boundaries and real user choices.
- **Evidence:** Would the tests catch this failure? Verify logic and HTTP effects; inspect UI by hand. Never weaken a correct regression test.

Then try to disprove each candidate through guards, callers, framework guarantees and coverage; run safe reproductions when useful. Before calling an API dead or a default wrong, check framework and dynamic callers and history. A missing rule cannot dismiss a concrete defect; a rule violation alone is not a catastrophic bug. Drop speculation and taste. [Review patterns](../rails/references/review-patterns.md) are examples, not limits.

## Report

Findings first, by impact: `path:line`, trigger, consequence, evidence, smallest remedy. Mark demonstrated defects, tradeoffs and open questions; keep pre-existing defects apart from regressions. State scope, checks and gaps. No quota: say so when nothing survives.
