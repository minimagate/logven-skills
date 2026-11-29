# Linear

Linear is the team's record of what needs doing, why and how far it got; teammates follow milestones there, not every step. Use the Linear connection (normally the Linear MCP server). If it is missing or unauthenticated, ask the user to connect it, carry on with work that does not need it, and report the pending updates; never claim they were made.

**Authorized writes:** status moves, PR links and attachments, screenshots, progress comments on the issue being worked on, backlog issues for findings, evidence comments on existing issues. Anything else (title, description, priority, assignee, labels, closing, deleting) waits for the user. Delegates never write to Linear; they return evidence for the main agent to post.

## Open the session

In a Linear-tracked repo (its instructions say so, or the workspace has a team or project for it), a greeting or status question ("morning", "how's the situation here?", "where are we?") gets the Linear picture first. Email and calendar briefs stay with the user's personal instructions.

1. List the team's unstarted issues (normally `Todo`) by priority, then started and in-review ones.
2. Check local state: current branch and open PRs, so work already in motion is recognised.
3. Report compactly: in progress or in review (with PR state), then Todo, one line each (key, title, priority, assignee if not the user). Flag blocked, overdue or waiting-on-user items; end with a recommendation for what to pick next.

The opener only reads: no moves, assignments or comments.

## Start from an issue

1. Read it in full: title, description, status, priority, labels, project, assignee, parent and sub-issues, related issues, attached PRs and links, every comment. Open related issues and documents when they change scope.
2. Inspect the code it touches ([atlas](../../atlas/SKILL.md) in logven), then open the discussion: the problem in plain words, what the code does today, open questions, a recommended approach.
3. Discussion changes nothing. Once work is agreed, the branch follows the project's naming (e.g. `eng-93-short-slug`).

## Keep the issue in step

List the team's workflow states before the first move and use its real names, matched by type (backlog, unstarted, started, completed). Only move forward; leave an issue that is already at or past the target, or that someone else moved since you read it.

| Moment | Status | Comment |
|---|---|---|
| Discussion, planning | No change | None |
| Agreed implementation starts | In progress | Approach and planned PRs, in a few lines |
| Milestone: slice pushed, blocker, scope change agreed | No change | What landed or changed, what is next |
| PR opened (draft included) | PR linked; in review | What it does, link, how it was verified, screenshots |
| Review fixes or material PR update | No change | What changed since the last update |
| PR merged | Done, normally via the GitHub integration; set it yourself only if the user says the work is complete | Only if follow-up remains |

Comments are in English, short and factual, for a teammate who missed the session: outcomes and evidence, not plans or tool output, nothing already said. No signature, model or tool name.

## Screenshots

For visible changes, capture during browser verification: the new state, plus the old one when a before/after explains it better. Crop to the affected area; seeded, non-sensitive data only, never credentials, tokens, personal data or customer content. Attach them with the PR-opened comment via the connection's file upload; if it cannot upload, embed them in the PR body and say so in the comment.

## Link the PR

The title starts with the key (`ENG-93: Short summary`); the body has `Fixes ENG-93` on its own line, or `Part of ENG-93` for every PR of a stack but the last, so the GitHub integration links it. After opening, reread the issue: if the PR is not attached or the status did not move, attach the URL and set the review state yourself, then post the PR-opened comment.

## File findings

On a Linear-tracked project, a bug outside the current PR becomes a Linear issue. Fix in-scope defects as usual; filing does not authorize fixing.

1. Search the team's open issues; on a match, comment the new evidence instead of duplicating.
2. Otherwise create it in the same team, backlog state, unassigned, with a concrete title. Description: observed behavior and consequence, `path:line` or reproduction, confirmed or suspected, a suggested next step, and where it was found (issue key, branch or PR). No signature.
3. Relate it to the originating issue and mention it in the handoff.

Use the team the project's other issues live in; ask once if unclear.
