# logven-skills

Agent guidance behind [Logven](https://github.com/logvenhq/logven), which centralises teams' data work into one data lake. Sibling repositories link it as `.claude/skills` and `.agents/skills`. Facts about the Logven product belong in that repository's README and `AGENTS.md`.

## Hard rules

Sonnet is the daily driver; the advisor takes technical and architectural decisions; Haiku implements; one fresh-context Sonnet review before every PR. No attribution anywhere, no code comments, no UI or DOM tests. tsk only when the user asks to add a task for later. Details in [how-we-work](skills/how-we-work/SKILL.md#hard-rules).

## Skills

| Skill | Covers | Resources |
|---|---|---|
| [how-we-work](skills/how-we-work/SKILL.md) | Entry point: hard rules, routing, models, delegation, principles | [project template](skills/how-we-work/references/project-skill-template.md) |
| [plan](skills/plan/SKILL.md) | Outcome, ownership, advisor questions, slices | |
| [review](skills/review/SKILL.md) | One adversarial Sonnet review; mandatory removals | |
| [deliver](skills/deliver/SKILL.md) | Session opener, Linear issues, commits, PR practice, publication boundaries | [linear](skills/deliver/references/linear.md) |
| [rails](skills/rails/SKILL.md) | Placement, REST controllers and routes, components, tokens and themes | [models](skills/rails/references/models.md), [controllers](skills/rails/references/controllers.md), [authorization](skills/rails/references/authorization.md), [migrations](skills/rails/references/migrations.md), [frontend](skills/rails/references/frontend.md), [design](skills/rails/references/design.md), [tests](skills/rails/references/tests.md), [foundations](skills/rails/references/foundations.md), [review patterns](skills/rails/references/review-patterns.md) |
| [atlas](skills/atlas/SKILL.md) | Logven map and decision history | [review](skills/atlas/references/review.md), [sync](skills/atlas/references/sync.md) |

The cycle: orient, plan (advisor for decisions), build (Haiku slices, UI included; Sonnet design pass on request), verify, review (one Sonnet reviewer), deliver. Plans need no approval; commits and publication need authorization.

## Installation

From a sibling project root, without replacing existing directories or links:

```sh
mkdir -p .claude .agents
ln -s ../../logven-skills/skills .claude/skills
ln -s ../../logven-skills/skills .agents/skills
```

Add to the target's always-loaded instructions (`AGENTS.md`, imported by `CLAUDE.md` with `@AGENTS.md`):

```text
Inspect the workspace first. Before repository work, read
.claude/skills/how-we-work/SKILL.md (other hosts: .agents/skills/…) and follow its
routes. Read every applicable skill body before its work; pass resolved paths to fresh delegates.
```

Claude selects skills by frontmatter description; `agents/openai.yaml` configures Codex. Check `/memory` for the bootstrap and `/context` for listing cost; if a skill is missing, inspect its root, symlink and frontmatter. After workflow changes, exercise a mixed-layer task in a fresh session and check which skills were actually read. Docs: [skills](https://code.claude.com/docs/en/skills), [memory](https://code.claude.com/docs/en/memory), [subagents](https://code.claude.com/docs/en/sub-agents).

## Maintaining

One responsibility per skill: short purpose, tables for contracts, numbered steps for sequences, depth in `references/`. No repeated rules, no product-specific UI systems in general guidance, model mappings only in how-we-work. Keep `name`/`description` frontmatter, discriminating triggers, working relative links and aligned `agents/openai.yaml`. Validate with skill-creator's `scripts/quick_validate.py`, check links, run `git diff --check`.
