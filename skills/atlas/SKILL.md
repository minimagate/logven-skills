---
name: atlas
description: Atlas, the local map and decision history of logven at origin/main, read through the `atlas` CLI. Use in the logven repo to learn how or why something works, before changing code, when a change makes a structural choice, for an Atlas or Paul-style (psguazz) review, or when the user asks to sync Atlas.
---

# Atlas

Atlas maps logven at `origin/main`: subsystems, flows, types and files, linked to the decisions, conventions and Paul's (`psguazz`) review patterns behind them, down to the commit that shaped each line. Atlas says where to look and why; the code says what is true.

| Task | Resource |
|---|---|
| Review a branch or diff against Atlas, Paul-style | [review](references/review.md) |
| Sync Atlas, only when the user asks | [sync](references/sync.md) |

## Navigate

1. `atlas ask "<question>"`: ranked addresses plus matching code and doc sections.
2. `atlas show <address>`: the page, then **Code** (`path:line · symbol`) and **Next** (linked addresses). Follow Next rather than guessing.
3. Answer from both sources: Atlas for history and where to look; the code and repo docs (`README.md`, `AGENTS.md`) for what holds now. Open the Code lines behind every claim and follow each step to where it is enforced. A why answer pairs the recorded decision with the rule enforcing it today.

Addresses: `workers` (subsystem) · `flow/worker-run` · `type/Workers::Workflow` · `D-268-3` · `app/models/workers/run.rb[:40-60]` · `#268` · `history/workers` · `playbook` · `pattern/<slug>` · `convention/<slug>` · `feature/<slug>` · `doc/<name>` · `person/<handle>` · `note/<sha>`.

| Need | Route |
|---|---|
| How X works | ask → flow or subsystem → open the Code lines, follow each step to its checks |
| Why X is built so | ask → `D-…` → quote stated reasons with source link, confirm what enforces them today |
| Why these lines exist | `atlas why <path>:<from>-<to>`: commits that last shaped them (verbatim), their decisions (`→ D-…`), notes, PRs |
| How a file or subsystem got here | `atlas history <path|subsystem>` |
| Changing a file | the edit hook injects its rules and the reasons behind replaced lines; `atlas show <path>` for the rest, including co-changing files |
| What Paul would flag | `atlas show playbook` → `pattern/<slug>`; for a diff, [review](references/review.md) |
| Overview | `atlas map` or `atlas map --brief` |

## Read records correctly

- **Status:** `active` binds; `possibly-stale` means the code under it changed, so check first; `superseded` → follow `superseded_by`; `deprecated` means its code was deleted.
- **Evidence:** `stated` came from a PR body, review comment or commit message, so quote it with its URL. `inferred` is Atlas's deduction (confidence ≤ 0.6): label it, never present it as the author's reason.
- **Notes** (`note/<sha>`) quote a commit's stated reason for a local choice no decision covers; they explain, they do not bind.
- **Decision pages** list lines on main still from the decision's commits; "No lines remain" means rewritten, so recheck against today's code.
- **Line history** shows the last meaningful commit per line, skipping dependabot, bare lint or format commits and wide renames. A terse subject is only a what; when the last touch is a small fix, go further back with `git log -L <from>,<to>:<path> origin/main`.
- **Freshness:** pages print `main@<sha>`; if `git rev-parse origin/main` is ahead, say Atlas may lag.
- **Hooks:** session start prints the brief map; the first edit of a file adds its subsystem, top rules, decisions, Paul's flags and co-changing files; every edit adds the reasons behind replaced lines. Respect them or overturn them explicitly. It is a digest, not the full record.
- **Usually changes with:** files changed in the same commits at least a third of the time; when you touch a file, check its partners (often its tests).

## Rules

- Cite only code opened this session; Atlas line numbers describe main, not your branch.
- Active decisions bind. If the task conflicts, stop: quote it (id, source, stated or inferred) and propose a supersession.
- Never copy Atlas text into code or comments.

## Write back

- **New structural choice** (architecture, data-model, type-system, api-contract, convention, dependency, performance, security, testing, naming, ux): `atlas pending add --title … --statement … --rationale … --kind … --subsystem … [--path …] [--symbol …] [--alternative …] [--supersedes D-…] [--by <handle>]`. It waits on the pending branch for the code branch and becomes `D-<pr>-P<n>` on merge; `atlas pending list` shows what waits.
- **Commit messages feed line history:** opening a PR rebuilds the branch into small commits whose bodies say why ([deliver](../deliver/SKILL.md#open-a-pr)).
