# Stacked Branch Restack & Squash-Merge Recovery (`ship` — Restack)

Load this reference when syncing review-fix commits up a stack, rebasing onto an updated `main`, or recovering upper stacked branches after an approver **squash-merges** the bottom MR/PR.

Always confirm remote pushes and MR/PR updates with the user first, and run fresh verification on the affected slice before pushing. Never run an unguarded force-push; use lease-protected pushing (`--force-with-lease --force-if-includes`) on personal feature branches only.

## Scenario 1: Sync Review Revisions on a Lower Branch vs. `main` Advancing

Never confuse these two cases:

- **Case A — Only `origin/main` advanced (linear stack intact):**
  ```bash
  git fetch origin
  git switch <top-branch>
  git rebase --update-refs origin/main
  ```
- **Case B — You added review-fix commits to a lower branch `<lower>`:**
  - Do **not** squash mid-review (reviewers rely on seeing incremental fix commits).
  - Record `<old-lower-sha>` **before** committing fixes on `<lower>` (or read the saved `Last Tip SHA` for `<lower>` in `state.md`):
    - Bash: `OLD_TIP=$(git rev-parse <lower>)`
    - PowerShell: `$OLD_TIP = git rev-parse <lower>`
  - Commit review fixes on `<lower>`, verify fresh, then transplant all upper branches in one command:
    ```bash
    git switch <top-branch>
    git rebase --onto <lower> <old-lower-sha> --update-refs
    ```
  - Ask confirmation, then push the shifted branches with lease protection:
    ```bash
    git push --force-with-lease --force-if-includes origin <lower> <slice-2-branch> <top-branch>
    ```

## Scenario 2: Post-Squash-Merge Recovery (Bottom MR/PR Merged)

When an approver **squash-merges** Slice 1 (`<old-branch>`) into `main`, `main` receives a brand-new commit SHA. Running a plain `git rebase origin/main` replays old Slice 1 commits and triggers false conflicts.

1. Keep the local `<old-branch>` ref (or read Slice 1's saved `Last Tip SHA` from `state.md`) until restack succeeds.
2. Fetch `origin` and transplant Slice 2..N directly onto `origin/main`, skipping everything up through `<old-branch>`:
   ```bash
   git fetch origin
   git switch <top-branch>
   git rebase --onto origin/main <old-branch> --update-refs
   ```
   *(If `<old-branch>` was already deleted locally, pass Slice 1's saved `Last Tip SHA` from `state.md` in place of `<old-branch>`.)*
3. Run fresh verification on the new bottom slice (`<slice-2-branch>`).
4. Ask user confirmation, then push remaining branches with lease protection, verify Slice 2 targets `main`, and mark it ready for review:
   ```bash
   git push --force-with-lease --force-if-includes origin <slice-2-branch> <top-branch>

   # GitLab:
   glab mr update <slice-2-branch> --state opened --target-branch main --ready

   # GitHub:
   gh pr edit <slice-2-branch> --base main
   gh pr ready <slice-2-branch>
   ```
5. Delete the merged local branch (`git branch -D <old-branch>`) only after the push succeeds, and update `state.md` with new SHAs, statuses (`Merged` / `In Review`), and `Next Action`.

## Conflict Recovery

If any `git rebase --onto` hits a real conflict:
- Do not guess blindly or discard upstream logic.
- Inspect conflicted hunks against `plan.md` and `origin/main`, resolve cleanly, run `git rebase --continue`, and run fresh verification before pushing.
- If a rebase goes sideways, abort cleanly with `git rebase --abort` and report the exact conflict to the user.
