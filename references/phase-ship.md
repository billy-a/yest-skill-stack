# Phase 3: Ship Issues & Stacked MRs/PRs (`ship`)

Publish verified slices cleanly without stalling while earlier MRs/PRs await approval. Supports both **GitLab (`glab`)** and **GitHub (`gh`)**, with a clean paste-ready markdown fallback when neither CLI is installed or authenticated.

For review-fix restacks or post-squash-merge recovery (`git rebase --onto --update-refs`), read `references/git-restack.md`.

## Iron Laws

1. **Verify before shipping.** Never push or create/update an MR/PR until fresh tests pass in this turn and `git diff --stat` has been inspected for leftover debug logs and allowlist compliance.
2. **Always confirm remote actions.** Show the exact target branch, Issue/MR title, host/mode, and commands to the user and wait for confirmation before running `git push`, `glab`, or `gh` write commands.
3. **Lease-protected push only after rebases.** Never run an unguarded force-push; follow the lease-protected restack workflow in `references/git-restack.md`.
4. **Keep upper stacked MRs/PRs in Draft.** Open Slice 2+ as `--draft` while Slice 1 is unmerged. This prevents premature approvals that get wiped when GitLab auto-retargets the MR to `main` after Slice 1 merges.

## Issue vs. MR/PR Content Contract (Zero Duplication)

Separate product context from technical diff context so reviewers and approvers never wade through duplicated walls of text:

| Artifact | Audience | Source & Required Contents | Strictly Excluded |
| :--- | :--- | :--- | :--- |
| **Issue** (`What & Why`) | Approvers, PM, QA, long-term tracker | Reuse `.agent-work/<slug>/brief.md` directly: 2-3 sentence background/goal, user flow, acceptance criteria checklist, non-goals | Stack traces, internal file/function names, raw code dumps |
| **MR / PR** (`How & Proof`) | Code reviewers reading the diff | Generated from `plan.md` + `state.md` using `templates/mr-pr.md`: technical summary by module, reading guide (*"start at file X"*), fresh verification output summary, **Stack Position table** (`MR k/N`, target branch, blocking MR/PR), and Issue link | Repeating the business story from the Issue |

### Issue-to-MR Linking Modes

Read `issue_mode` from repo `AGENTS.md` / `CLAUDE.md` or `state.md` (default: `mode-A`):

- **Mode A (Default — `1 Parent Issue : N Stacked MRs/PRs`):**
  - One Parent Issue holds `brief.md`.
  - Slices `1..(N-1)` reference the issue with `Related to #<id>` (or close an optional child task if the team uses GitLab Child Tasks).
  - **Only the final slice (`N/N`)** uses `Closes #<id>` so the Parent Issue closes only when the whole stack lands.
- **Mode B (Strict `1:1` — `1 Issue : 1 MR/PR per Slice`):**
  - Used when company SOP or audit rules require one Issue per MR/PR.
  - Each slice gets a concise plain-language sub-brief Issue and an MR/PR with `Closes #<slice-issue-id>`.
  - Link sequential Issues explicitly with `Blocked by #<prev-issue-id>` (or GitLab quick action `/blocked_by #<prev-issue-id>`).

## One-Time Recommended Git Config (Git >= 2.38)

Before stacking or restacking, check or suggest these safe Git defaults (never overwrite global Git config without user approval):

```bash
git config --global rebase.updateRefs true
git config --global push.useForceIfIncludes true
git config --global push.autoSetupRemote true
```

Avoid experimental plugins such as `glab stack`; native Git (`--update-refs`, `--onto`) plus standard non-interactive `glab` / `gh` commands is predictable across versions and hosts.

## Workflow: Detect Host & Open Issue + Stacked MR/PR

1. Read `.agent-work/<slug>/state.md` for `prev_branch`, `prev_mr`, `parent_issue`, `issue_mode`, and latest verified evidence.
2. Detect host from `git remote -v`:
   - GitLab host -> use `glab` (verify `glab auth status` if unsure).
   - GitHub host -> use `gh` (verify `gh auth status` if unsure).
   - If the matching CLI is missing or unauthenticated, do **not** fail silently: write `.agent-work/<slug>/issue.md` (or reuse `brief.md`) and `.agent-work/<slug>/mr-N.md` cleanly and give the user the exact copy-paste content and push command.
3. Write the technical MR/PR body to `.agent-work/<slug>/mr-N.md` (using `templates/mr-pr.md`). Always pass bodies via `--description-file` + `--yes` (`glab`) or `--body-file` (`gh`) so the CLI never hangs waiting on an interactive text editor.
4. Set target/base branch and draft state from `state.md`'s Stack Registry:
   - **Independent slice (`Target: main` or repo default branch):** targets `main`, opened **ready for review** (even if another unrelated slice is also open in review).
   - **Stacked slice (`Target: <prev-branch>`, while `prev_mr` is unmerged):** targets `<prev-branch>` (never `main`) so the diff stays isolated to that slice, and opens as `--draft`.
5. Ask user confirmation, then run the matching commands:

**GitLab (`glab`):**
```bash
# Issue (once in Mode A, or per slice in Mode B)
glab issue create --title "<plain-language title>" \
  --description-file .agent-work/<slug>/brief.md --yes

# Slice 1 targeting main
git push -u origin <slice-1-branch>
glab mr create --source-branch <slice-1-branch> --target-branch main \
  --title "<conventional title>" \
  --description-file .agent-work/<slug>/mr-1.md --remove-source-branch=true --yes

# Slice 2 stacked on Slice 1 (opened as Draft)
git push -u origin <slice-2-branch>
glab mr create --source-branch <slice-2-branch> --target-branch <slice-1-branch> \
  --title "<conventional title>" \
  --description-file .agent-work/<slug>/mr-2.md --draft --remove-source-branch=true --yes
```

**GitHub (`gh`):**
```bash
# Issue
gh issue create --title "<plain-language title>" \
  --body-file .agent-work/<slug>/brief.md

# Slice 1 targeting main
git push -u origin <slice-1-branch>
gh pr create --base main --head <slice-1-branch> \
  --title "<conventional title>" \
  --body-file .agent-work/<slug>/mr-1.md

# Slice 2 stacked on Slice 1 (opened as Draft)
git push -u origin <slice-2-branch>
gh pr create --base <slice-1-branch> --head <slice-2-branch> \
  --title "<conventional title>" --draft \
  --body-file .agent-work/<slug>/mr-2.md
```

6. Record the created Issue/MR/PR numbers, URLs, and tip SHAs into `.agent-work/<slug>/state.md`.
