# Atlas sync

Maintenance. Run only when the user asks. It also runs daily at 09:00 (launchd `com.minimagate.atlas-sync`, `tools/daily.sh`): sync from logven `main`, then push the Atlas repo's `main`; log in `reports/daily.log`.

1. **Main only.** Refuse to sync any other branch; the Atlas repo itself must be on `main`.
2. **`atlas sync`** (locked, idempotent, resumable). It:
   - fetches the mirror and finds PRs merged into main and direct commits since the cursor in `~/.atlas/logven/state.json`;
   - harvests, triages and extracts only new items;
   - re-blames main into line history, looking through mechanical commits;
   - links self-explaining commits to their PR's decisions or records them as notes (`note/<sha>`), verbatim quotes only;
   - scores Atlas against Paul's new review comments before learning from them (`reports/paul-eval.md`, holdout);
   - regenerates map pages (subsystems, types, flows, data model, runtime) whose code changed and re-checks every `path:line`;
   - promotes `pending/<branch>` decisions whose PR merged (adjusted to what actually merged) and archives pending branches whose code branch closed;
   - re-checks decisions whose scope changed (supersede, deprecate, or `possibly-stale`), never deleting records;
   - refreshes Paul's patterns and playbook on new comments, commits `records/`, `raw/`, `evals/`, `reports/` and `state.json` to the Atlas repo's `main`, rebuilds the index and moves the cursor. A manual sync does not push; `git -C ~/.atlas/logven push origin main` does.
3. **Report** from `~/.atlas/logven/reports/sync-<date>.md` (plus `paul-eval.md` when Paul commented): map changes, new decisions, NEEDS HUMAN items, possibly-stale decisions, how well Atlas predicted Paul.
4. On an LLM usage-limit failure, say so; re-running later resumes.
