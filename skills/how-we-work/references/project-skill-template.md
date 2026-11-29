---
name: project-<name>
description: Project facts for <name> only; load alongside how-we-work and the relevant skills when working in this repository.
---

# Project <name>

Copy to `skills/project-<name>/SKILL.md`, fill in verified facts with source paths, drop unused rows, add `agents/openai.yaml` like a neighbouring skill. Facts override general defaults; explicit user instructions still win. No approval gates or scope growth.

| Area | Verified facts |
|---|---|
| Identity | Repository, purpose, stack, branch naming |
| Commands | Setup, focused tests, lint, asset build, full local CI |
| Domain | Owners, namespaces, associations, lifecycle, permission semantics |
| Mechanisms | Reusable primitives, composition points, helpers, legacy patterns to avoid |
| Frontend | Components, tokens, themes, density, asset paths; a design reference only if it exists |
| Tests | Fixtures, authentication, provider stubs; no UI/DOM tests |
| History | Commit and PR conventions that differ from [deliver](../../deliver/SKILL.md) |
