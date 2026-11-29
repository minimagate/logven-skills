---
name: plan
description: Plan technical implementation, debugging or refactoring before Haiku builders start. Resolve routine choices, take technical and architectural decisions to the advisor, and proceed without an approval gate.
---

# Plan technical work

Turn the request into a small, verifiable contract, then build it through [how-we-work](../how-we-work/SKILL.md#delegate-and-verify). Design requests go straight to [design](../rails/references/design.md).

## Establish the outcome

Read the owners, callers, tests and instructions involved. State the requested behavior, the current failure and observable success. Resolve routine choices; ask the user only for a missing material decision. Tell the user a short recommendation and a few plain steps (what, why, how it is checked); keep schema, routes, file ownership and commands for the briefs.

## Define ownership

Separate intrinsic invariants from product choices: who validates, chooses defaults, composes, starts effects. One owner per responsibility. Before adding glue, ask whether the representation, owner or edit flow is wrong. Derive technical schemas from domain facts; prefer native framework contracts. Distinguish a shared lifecycle from different interactions; name the entity each list represents. Include structural edits and error recovery in acceptance criteria when relevant.

## Ask the advisor

Take every technical or architectural decision to the advisor before building on it: data shapes, identifiers, contracts, permissions, concurrency, a new subsystem, or a change of approach. Bring it these questions:

| Lens | Question |
|---|---|
| Simplicity | What exceeds the requirement? Can an existing owner or a direct method replace it? |
| Reversibility | Which data shapes, identifiers, permissions or external contracts are expensive to change? What cheap provision is justified now? |
| Failure | Which reachable input, race, retry, partial failure or tenant boundary breaks the plan? |
| Fit | Do placement, reuse, sequencing and verification match the repository? Do foundations own invariants while callers own policy? |

Triage the answer: adopt verified defects and scope cuts; add a cheap provision only when it is cheap now and costly to reverse later; defer plausible extras with a trigger; reject speculative machinery. If advice contradicts evidence you hold, raise the conflict with the advisor again instead of switching silently.

## Sequence the work

Least code that satisfies the contract. Ordered slices, one focused commit each, with owned files, a check per slice and superseded paths to remove; no speculative options or adjacent cleanup. Each slice goes to a Haiku builder with a self-contained brief. Independent slices get disjoint files; dependent slices run in order. Out-of-scope discoveries become findings, not plan growth.

## Done

Ready when outcome, owners, slices and checks are clear; complete when the full result is verified. Re-plan when evidence changes the approach. Checks follow [tests](../rails/references/tests.md); delivery follows [deliver](../deliver/SKILL.md).
