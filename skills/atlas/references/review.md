# Atlas review

Review a logven branch or diff the way Paul (`psguazz`) would. Uses [atlas](../SKILL.md) addresses, statuses and evidence types; complements the general [review](../../review/SKILL.md).

1. `atlas review <branch|file.diff>`: per touched subsystem, invariants, extension points, active decisions, conventions, Paul's patterns and mechanical flags (added code comments).
2. Read the full diff against `origin/main`; `atlas show <path>` for touched files and `atlas show D-…` for decisions you rely on.
3. For each hunk that rewrites or deletes lines, `atlas why <path>:<from>-<to>` on main's line numbers. If a commit or decision gives a reason, check the change honours it or overturns it deliberately; silently undoing a stated choice is a finding.
4. Compare each touched file's "usually changes with" partners with the diff; an untouched partner (often its test) deserves a look, not automatically a finding.
5. Report most severe first: `file:line` · what · why (address, source URL, stated or inferred) · fix. Keep broken invariants or decisions apart from "Paul would likely flag". Say plainly when nothing is wrong.
6. If the branch intentionally changes a decision, recommend `atlas pending add … --supersedes D-…`.
