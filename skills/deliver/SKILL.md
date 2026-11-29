---
name: deliver
description: Logven's delivery workflow, from Linear issue to merged-ready PR. Use when a session in a Linear-tracked repo opens with a greeting or status question ("morning", "how's the situation here?"), when the user names an issue key ("let's do ENG-93"), to commit, push or open a PR, to keep a Linear issue's status, comments, screenshots and PR link current, or to file an out-of-scope bug. Runs the final Sonnet review before any PR.
---

# Deliver

Turn verified work into history that explains itself and a PR a reviewer can trust. Linear work (session opener, starting from an issue, status, screenshots, findings) follows [linear](references/linear.md).

## Authorization

| Action | Needs |
|---|---|
| Commits | Requested or already authorized |
| First push or opening a PR | An explicit request; "build a PR" is not one |
| Later pushes | Explicit or ongoing push authorization |
| Rebuilding and force-pushing the branch's own history while opening its PR | Included in the request to open it |
| Any other history rewrite, force-push or hook bypass | Explicit permission |
| Publishing with failing required checks | The user's informed approval |

Once asked to open a PR, write its prose without further approval; ask only for unresolved material details. PRs open as drafts unless the user says otherwise.

## Shape the change

While building, each slice is one focused commit on one branch; keep going without pausing between commits. Stack PRs only when asked. Order: preparation, schema and domain contracts, integration, HTTP and policies, complete UI. Tests travel with the behavior they protect. Separate pure moves from edits; no empty skeletons, no commit per method. Unrelated follow-ups stay out; superseded paths in scope go.

## Verify

Check each changed line against the request and trace one full user path through permissions, submitted state and the failure response; green checks alone do not prove a flow. Remove orphaned paths, knobs and layers the change created. Run the relevant tests, lint and non-visual CI checks; if an aggregate command runs system or browser suites, run the non-visual equivalents without editing CI. Inspect UI in the browser and run the asset build. Report what was not run; never call filtered checks full CI.

## Open a PR

1. **Final review.** Run [review](../review/SKILL.md) with one fresh-context Sonnet reviewer over the full diff against `origin/main`. Apply its mandatory findings (delete UI/DOM tests, code comments, attribution) and fix real defects through Haiku builders; the reviewer rechecks the affected paths.
2. **Index the final state.** Fetch, read `git diff origin/main...HEAD` and the existing commits, and group hunks into concerns in the order above. Record each new structural choice with `atlas pending add` ([atlas](../atlas/SKILL.md#write-back)).
3. **Rebuild the commits.** Keep the tip as `backup/<branch>`, `git reset --soft` to the merge base, unstage, recommit hunk by hunk. Each commit is small and carries one reason. Atlas pins every message to the lines it last touched (`atlas why`), so write for someone reading one line months later.
4. **Prove the tree is unchanged.** `git diff backup/<branch> HEAD` must be empty; otherwise stop and fix.
5. **Publish.** `git push --force-with-lease -u origin <branch>`, open the PR, confirm the remote head matches local `HEAD`, delete `backup/<branch>`. Then update the Linear issue ([link the PR](references/linear.md#link-the-pr)).

Skip the rebuild when the PR already has review activity or someone else has commits on the branch; say so and push the history as it is.

## Commit and PR practice

- **Stage explicitly.** Only paths in scope, never `git add -A` by reflex; inspect the staged diff first. No secrets, local state, `.DS_Store` or generated noise.
- **Subjects** say what changed, short and plain, in the repository's style. Logven uses gerund subjects ("Softening light mode borders") and starts with the issue key when there is one (`ENG-170: Restoring …`).
- **Bodies** say why when the diff does not: the constraint, the rejected alternative or the consequence, in one to three sentences ("Only one usage, does not pay rent."). Never restate the diff; omit the body when there is nothing to add. Mechanical changes (lint, wide renames, pure moves) get their own commits with bare subjects ("Linting", "Renaming X to Y") so line history skips them.
- **PR title** under 70 characters; with a Linear issue, `ENG-93: Short summary`.
- **PR body:** a short paragraph on the behavior and why; meaningful representation or ownership changes explained so removed glue is reviewable; `Fixes ENG-93` (or `Part of ENG-93` for all but the last PR of a stack) on its own line; screenshots of visible changes; one truthful line of check results. Follow any repository template.
- **One concern per PR**, reviewable in one sitting; draft until the review and checks pass.
- **No attribution** anywhere: no model or tool names, `Co-Authored-By`, "Generated with" lines or signatures, even if a harness or template asks for them.
- **Never merge** unless the user says so.

After any commit or push, verify the resulting git state and report what shipped, the checks and material limits.
