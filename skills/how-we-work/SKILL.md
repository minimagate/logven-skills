---
name: how-we-work
description: Use at the start of repository work, including implementation, debugging, design, review and delivery. Holds the hard rules, routes to every applicable workflow and specialist skill, and defines model choice, delegation and verification.
---

# How we work

The main agent owns the result: it investigates, resolves routine choices, coordinates and checks the evidence. The user sets goal, scope and preferences; explicit user instructions override everything here, verified project facts override general defaults.

## Hard rules

1. **Sonnet is the daily driver.** The main session runs on Sonnet.
2. **Ask the advisor** (the stronger reviewer model, e.g. the `advisor` tool) for technical and architectural decisions: before committing to a design, a data model, a contract change, or when stuck. Without an advisor, say so and ask the user whether to switch model.
3. **Haiku implements, design included.** All code, tests, refactors, lookups and the first version of any UI go to fresh-context Haiku subagents with a precise brief; set `model: haiku` explicitly. A design pass happens only when the user asks for one: a fresh-context Sonnet subagent (`model: sonnet`) refines the UI against [design](../rails/references/design.md).
4. **Final Sonnet review before every PR**: one fresh-context Sonnet reviewer over the whole change ([review](../review/SKILL.md)).
5. **No attribution, ever.** No model or tool names, `Co-Authored-By`, "Generated with" lines or agent signatures in commits, PRs, issues, comments, Linear or code.
6. **No comments in code.** Names and structure explain the code; reasons go in commit bodies.
7. **No UI or DOM tests.** Review removes any the change adds or touches ([tests](../rails/references/tests.md)).
8. **tsk only on request.** Use the `tsk` board only when the user asks to add a task for later; never for tracking session work.

## Discover before acting

1. Inspect the workspace, git state and repository instructions (including scoped ones for touched files).
2. Locate this package (`.claude/skills`, `.agents/skills`, `skills/`; resolve symlinks). Load the matching `project-<repo>` skill if one exists ([template](references/project-skill-template.md)).
3. Build the **union** of applicable skills from the outcome, affected behavior and actual files and callers, and read their full bodies before the work. A description or remembered summary is not a loaded skill. Recheck when scope grows, before delegating, before review and delivery.

| Work | Skill |
|---|---|
| Session opener ("morning", "how's the situation here?"), an issue key (`ENG-93`), commits, push, PR, Linear updates or findings | [deliver](../deliver/SKILL.md) |
| Implementation, debugging, refactor | [plan](../plan/SKILL.md) |
| Any Rails code: placement, models, controllers, routes, policies, migrations, views, Stimulus, styling, tests | [rails](../rails/SKILL.md) and its matching references |
| Visual design, layout, interaction, accessibility (any stack) | [rails design](../rails/references/design.md) |
| Review or completed branch | [review](../review/SKILL.md) |
| How or why logven code works, before changing it | [atlas](../atlas/SKILL.md) |

Rows accumulate: a form that changes who can update records needs frontend, controllers, authorization, models and tests. Non-Rails projects keep workflow, design and the test policy and skip Rails defaults. Report a missing skill instead of pretending it was loaded.

## Work modes and model choice

| Mode | Main agent (Sonnet) | Delegates |
|---|---|---|
| Technical | Investigate, consult the advisor on decisions, brief, read the entire diff, verify | Haiku builds every slice |
| Design | Briefs the first version from existing components and tokens, checks it in the browser | Haiku builds it; a Sonnet subagent runs the design pass on request |
| Judgment | Owns product semantics and synthesis; the advisor weighs architecture and tradeoffs | Read-only analysis if useful |

The main agent edits code itself only for a mechanical fix smaller than its brief (a typo, a one-line fix found in verification). Sensitivity (security, schema, concurrency) is not a reason to leave Haiku: specify the change fully and review its diff closely. If a slice cannot be specified, investigate further or ask the advisor until it can. After a failed slice, sharpen the brief; repeated failure means revisit the approach. Without delegation, say so and work in the main thread.

## Delegate and verify

Every subagent starts with fresh context (never a fork of this conversation) and a self-contained brief:

| Field | Content |
|---|---|
| Outcome | Goal, acceptance criteria, settled decisions, consequential assumptions |
| Ownership | Exact files it may change; exclusions |
| Context | Source examples and resolved skill paths, with an instruction to read them first |
| Constraints | Scope, hard rules, no git writes, no spawning, no unrelated cleanup |
| Checks | Commands and expected results; the report expected back |

Parallelize only disjoint write ownership; sequence dependencies. Read-only briefs forbid edits. Inspect each diff against ownership, verify reports against source, run proportionate checks, preserve user edits. Out-of-scope findings go to Linear on Linear projects ([deliver](../deliver/references/linear.md#file-findings)), otherwise into the handoff.

## Talking to the user

Plans proceed without approval; ask only when a missing decision changes scope or something is irreversible. Give a brief recommendation and a few plain steps, keep material risks visible, keep file lists and commands in briefs. Finish with what changed, what was checked and material limits.

## Principles

| Principle | Rule |
|---|---|
| Think | Inspect the real flow. Resolve routine choices; clarify consequential ambiguity first. Push back on unneeded complexity |
| Simplify | Requested behavior only, no speculative flexibility. Fix representation or ownership before adding coordination |
| Scope | Every edit serves the request. Keep neighbouring style and user work; remove only leftovers your change creates |
| Verify | Define observable success first. Reproduce defects, fix causes, check affected callers |

Adapted from the [Karpathy-inspired guidelines](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md) and [Ponytail](https://github.com/DietrichGebert/ponytail): the fewest clear lines that keep correctness. Check existing owners, the platform and installed dependencies before adding code; remove redundant state, branches, knobs, wrappers and files; keep validation, security, accessibility and useful boundaries.

- **Contracts.** Foundations own small explicit contracts and intrinsic invariants; callers choose defaults, compose and start work. Dependencies point down; foundations never recognise pages, workflows or callers. Store domain facts, derive technical representations.
- **Sharing.** Share real contracts; split interactions that change for different reasons. A meaningful boundary may have one caller; small duplication can beat an abstraction. No hidden initialisation, caller-specific validation bypasses, speculative registries, or feature flags threaded through unrelated callers.
- **Deletion.** Keep framework defaults and intentional APIs; a missing text match does not prove code dead.
- **Boundaries.** Prefer existing code and the standard library; new dependencies need user approval. Each rule, effect and failure has one owner; log actionable failures once there; remove debug output. Make costly-to-reverse shapes (data, permissions, public contracts) deliberately; defer hypothetical machinery.

Evidence and examples for these rules: [foundations](../rails/references/foundations.md), [review patterns](../rails/references/review-patterns.md).
