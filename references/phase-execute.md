# Phase 2: Inline Single-Slice Execution (`exec`)

Implement **exactly one slice** from `.agent-work/<slug>/plan.md` inline in the current session, verify it fresh, commit cleanly, and leave `.agent-work/<slug>/state.md` ready for either `ship` or a seamless cross-session handoff.

## Rules

1. **One slice inline per pass.** Do not spawn implementer or per-task reviewer subagents, and do not silently roll into Slice `N+1` without updating `state.md` and confirming checkpoint pacing with the user.
2. **Surgical edits inside the File Allowlist.** Touch only files listed in the active slice's File Allowlist. Do not do drive-by refactors, reformatting, or cleanup in unrelated files—extra edits bloat the MR/PR diff and create rebase conflicts in upper slices. If an unlisted file genuinely must change, record why in `state.md` under `Rulings` (or stop and ask if it breaks the plan's scope).
3. **Fresh verification before completion.** Never claim the slice is complete without running the slice's exact verification command(s) fresh in this turn and inspecting the exit code and output.
4. **Redirect noisy logs.** When test or build commands produce long output, redirect output to `.agent-work/<slug>/logs/last-verify.log` and inspect only failure lines or the last ~80 lines (works in both Bash via `> .agent-work/<slug>/logs/last-verify.log 2>&1` and PowerShell via `*> .agent-work/<slug>/logs/last-verify.log`).
5. **Keep full quality under low quota.** Always run the planned tests, typechecks, and fresh verification—never drop checks or hack around types because quota is tight. Finish the active slice at full quality or pause cleanly before starting a new slice.

## 30-Second Startup / Resume Protocol

When entering `exec` (especially in a fresh session or after switching agents/accounts):

1. Read `.agent-work/<slug>/state.md` first, then `.agent-work/<slug>/brief.md` (if present), then **only** the active slice section of `.agent-work/<slug>/plan.md`. Do not re-read old chat transcripts or scan unrelated folders.
2. Run `git status -sb` and `git log -n 5 --oneline` to confirm actual repo state on disk.
3. Verify the active Git branch matches `state.md`:
   - **Independent slice (`Target: main` or default branch):** Cut from `main` (`git switch -c <slice-branch> main`), even if another unrelated slice is currently in review.
   - **Stacked slice (`Target: <prev-branch>`):** Cut from the declared previous slice branch (`git switch -c <slice-branch> <prev-branch>`), never from `main`.
   - Record `Active Base SHA` (`git rev-parse HEAD` before edits) in `state.md`.

## Execution Loop

1. **Follow slice steps in order with pragmatic TDD:**
   - For new behavior or bug fixes, write or update the targeted test first and verify it fails for the expected reason (RED) when the project has a working test harness.
   - Implement the minimal clean code to make it pass (GREEN), matching existing project conventions and types.
   - If the repository lacks a test harness for that layer, state so clearly and run the strongest available check (typecheck, lint, build, or targeted runtime check).
2. **Interrupt immediately on unexpected failure:**
   - If a test, typecheck, build, or runtime command fails unexpectedly, **stop guessing** and switch immediately to `references/phase-debug.md` (`debug` mode). Return to `exec` only after the root cause is verified fixed.
3. **Log small adaptations as `Ruling:` instead of stalling on trivia:**
   - If a minor detail differs from `plan.md` (for example, reusing an existing helper or adjusting an internal parameter name) without changing behavior or scope, apply the smallest spec-compliant decision and record one line in `state.md`:
     `Slice N: Ruling: <decision> — <reason>`
4. **Pause to ask the human ONLY on the 4 hard gates:**
   - Destructive or irreversible actions (dropping data, deleting branches with unmerged work, overwriting untracked changes).
   - Security-sensitive changes (auth bypasses, secret handling, permission model changes not approved in `plan.md`).
   - External side effects (pushing to remote, creating/updating Issues/MRs/PRs, merging, deploying).
   - A fundamentally broken plan where continuing would require guessing architecture or contradicting `brief.md`.

## Slice Closeout & Handoff

1. Run the full slice verification command(s) fresh (targeted tests + lint/typecheck if defined in `plan.md` or `AGENTS.md`). Confirm exit code `0` and inspect the output.
2. Inspect `git diff --stat <Active-Base-SHA>..HEAD` (or `git diff --stat` before committing):
   - Confirm zero leftover debug statements (`console.log`, temporary printouts).
   - Confirm every touched file matches the active slice's File Allowlist (or has an explicit `Ruling:`), and confirm any `Spec Guardrails` in `plan.md` (such as max file/function length or no-wrapper rules) are satisfied.
   - Confirm `.agent-work/` is not staged (`git status -sb`).
3. Commit with a clean conventional commit message (for example, `feat(auth): add refresh token rotation schema`).
4. Update `.agent-work/<slug>/state.md` (keep `<80` lines):
   - Record the new commit SHA (`Last Tip SHA`), updated slice status (`Verified — Ready to Ship`), exact fresh verification command + observed result, and any `Ruling:` lines.
   - Set `Next Action` clearly (either `Run Phase 3 (ship) for Slice N` or `Start Slice N+1 (<branch>, Weight: <Light|Medium|Heavy>)`).
5. Report a compact closeout summary + **Checkpoint & Pacing** note:
   - What changed, exact verification command + result, commit SHA.
   - Next step and its Session Weight, plus the exact resume line (`continue .agent-work/<slug>/state.md`) so the user can ship now, continue to Slice `N+1`, or pause/switch agents cleanly.

## Exit Criteria

- Active slice passes fresh verification with zero unapproved out-of-allowlist edits.
- Clean local commit created on the slice branch.
- `state.md` updated with verified proof, commit SHA, and exact `Next Action`.
