---
name: yest-stack
description: >-
  Lean, disk-backed engineering workflow for medium-to-large repositories, tight
  session or quota limits, cross-session handoffs, and stacked Issues and
  MRs/PRs. Runs a five-phase state machine (Align -> Plan -> Execute <-> Debug
  -> Ship) persisted under .agent-work/<slug>/ so work stays small (<=300 LOC
  per slice), keeps full code quality under low-quota pacing, caps debug loops
  at 3 attempts, and ships stacked GitLab MRs or GitHub PRs with safe
  rebase --onto recovery. Use whenever the user starts a multi-file feature or
  refactor, asks to break work into small or stacked MRs/PRs, resumes from
  .agent-work/<slug>/state.md across sessions or agents, hits a stubborn test
  or build failure needing root-cause debugging, or needs to sync or restack
  branches after review fixes or a squash-merge, including Indonesian requests
  like "pecah jadi beberapa MR/PR", "lanjutkan .agent-work", "restack setelah
  squash merge", or "debug sampai akar masalah".
  DO NOT trigger for: trivial single-file edits (typos, one-line tweaks), pure
  Q&A with no intent to build or ship, UI/UX design systems, web performance
  audits, third-party skill auditing, or prose rewriting.
license: MIT
compatibility: >-
  Works with any coding agent that can read and edit files. Optional: Git 2.38+
  (for rebase --update-refs), ripgrep (rg), ast-grep (sg), and GitLab CLI
  (glab) or GitHub CLI (gh) for non-interactive Issue and MR/PR creation.
metadata:
  version: "1.1.0"
  standard: "agentskills.io"
---

# Yest Stack

Deliver multi-file changes in large repositories without burning context, losing state between sessions, or shipping giant unreviewable diffs. Every task moves through a compact state machine persisted on disk under `.agent-work/<slug>/`, so you can pause, start a fresh session, or switch agents and accounts at any boundary with zero rework and zero drop in code quality.

## Iron Laws

Keep these non-negotiable constraints active across every phase (they sit at the top so they survive context compaction):

1. **Plain language before code (or adopt an existing spec).** For a new feature with no spec yet, run Phase 0 (`align`) with zero repository scanning to create the source-of-truth brief (`brief.md`) in everyday language. If the user already provides a master spec, audit, RFC, or roadmap file, adopt it by pointer instead of re-asking locked decisions or rewriting the whole file—extract only the active milestone's plain-language `brief.md` (Issue seed) and seed any live Issues/MRs into `state.md`.
2. **Keep scratch state out of Git.** Before creating files under `.agent-work/`, verify `.agent-work/` is ignored (`git check-ignore -q .agent-work`). If it is not ignored, ask to add `.agent-work/` to `.gitignore` or local `.git/info/exclude` first so working notes never leak into commits.
3. **No production edits before plan approval.** Write and confirm `.agent-work/<slug>/plan.md` before changing production code, except for explicit standalone debugging or trivial single-file fixes requested directly by the user.
4. **Fresh verification before every claim.** Never say a slice, fix, or build passes without running the relevant verification command fresh in the current turn and inspecting its output. If a command cannot run in this environment, say so plainly.
5. **3-strike debug escalation.** On any unexpected test, build, or runtime failure, investigate root cause before editing. Log every failed hypothesis in `debug-log.md`. After 3 failed fix attempts, stop immediately and revisit underlying assumptions with the user.
6. **Confirm external actions and protect Git history.** Always ask for user confirmation before pushing to a remote or creating/updating remote Issues, MRs, or PRs. Never run an unguarded force-push; after rebasing personal feature branches, only use lease-protected pushing (`--force-with-lease` with `--force-if-includes`, detailed in `references/phase-ship.md`).
7. **Pace scope, never cut code quality.** When remaining context or session quota is low, reduce how much work starts in the current session (finish a clean checkpoint now, defer the next phase or slice). Never skip tests, fresh verification, the 5-point plan self-review, edge cases, or root-cause analysis to squeeze more into one session.

Direct user instructions and repository `AGENTS.md` / `CLAUDE.md` policy always take precedence over skill defaults.

## Route the Active Phase

Pick one active mode first, then read **only** its reference file from `references/`. Do not load all five reference files upfront.

| Mode | When to Enter | Reference to Read |
| :--- | :--- | :--- |
| `resume` | User asks to continue a task or `.agent-work/<slug>/state.md` exists | Read `state.md` first, then load the single reference named in `Next Action` |
| `align` | New feature/change with no spec yet, **or** user supplies an existing master spec / audit / roadmap file to adopt | `references/phase-align.md` |
| `plan` | Approved `brief.md` with no `plan.md`, or user explicitly skips `align` | `references/phase-plan.md` |
| `exec` | Active slice in `plan.md` is ready to implement inline | `references/phase-execute.md` |
| `debug` | Any test, build, typecheck, or runtime error occurs (interrupts `exec` immediately or runs standalone) | `references/phase-debug.md` |
| `ship` | Verified, committed slice needs an Issue, Stacked MR/PR, review-fix restack, or post-squash-merge recovery | `references/phase-ship.md` (plus `references/git-restack.md` when rebasing or recovering a stack) |

## Disk Handoff Contract (`.agent-work/<slug>/`)

Keep cross-session state on disk so a new session or different coding agent resumes in under 30 seconds without re-reading old chat history or scanning the whole repository:

- `brief.md` — Everyday-language goals, user flow, acceptance criteria, and non-goals (Phase 0 output for the feature or active milestone; reused directly as the Issue Quick Brief). When adopting an external roadmap/audit file, `state.md` links `Master Spec: <path>` so the full doc is never duplicated.
- `plan.md` — Layered discovery findings, `Spec Guardrails` (any file/function limits or invariants from the master spec), File Allowlist per slice, independent (`main`) vs. stacked (`<prev-branch>`) targets, signatures, and exact verification commands (planned just-in-time for the active milestone).
- `state.md` — Compact live ledger kept **under 80 lines**: optional `Master Spec` pointer, host (`gitlab`/`github`), `issue_mode` (`mode-A`/`mode-B`), active slice, base SHA, Stack Registry table (including pre-existing open/merged MRs), latest verified command output, `Ruling:` log, and one exact `Next Action`.
- `debug-log.md` — Numbered hypotheses, commands, and observed outputs so a fresh session never repeats a dead end.
- `logs/` — Redirected verbose test/build output so only failure lines or the last ~80 lines enter context.

Templates for `brief.md`, `plan.md`, `state.md`, and `mr-pr.md` live in `templates/`. Read a template only when creating that file.

## Session Pacing & Quota Checkpoints

Coding agents cannot inspect live subscription or 5-hour usage quotas automatically. Never guess or fabricate remaining quota percentages. Instead, protect both quota and code quality with three habits:

1. **Tag objective Session Weight (`Light`, `Medium`, `Heavy`).** In `plan.md` and `state.md`, tag each upcoming phase and slice from concrete signals you can observe:
   - `Light`: zero repo scan (`align`), git/CLI shipping (`ship`), or a small slice (`<=120 LOC`, 1-3 files, fast targeted tests).
   - `Medium`: scoped multi-file search (`plan` on a focused module) or a normal slice (`120-250 LOC`, 3-6 files).
   - `Heavy`: cross-module discovery (`plan` on a large repo), slices near `250-300 LOC`, or slow full integration/build suites.
2. **Surface a short checkpoint before heavy work.** After finishing `align` (before repo discovery in `plan`) and after completing any slice, print a 2-3 line **Checkpoint & Pacing** note: what comes next, its Session Weight, and the exact resume prompt (`continue .agent-work/<slug>/state.md`) so the user can safely start a fresh session, wait for a quota reset, or switch to another agent/account.
3. **Split into "Do Now" vs. "Defer" when the user reports low quota.** If the user says their session limit or 5-hour quota is low:
   - Recommend completing only the self-contained step that fits cleanly at full quality (for example, finish `brief.md` + `state.md` now and defer `plan`, or finish and verify Slice 1 now and defer Slices 2-3).
   - Note that stronger reasoning models help most in `plan` and tricky `debug`, while `align`, well-specified `exec` slices (with locked File Allowlists), and `ship` run reliably on lighter models or a secondary agent.
   - If the remaining budget cannot finish the next slice with full tests and verification, stop at the last clean verified checkpoint instead of rushing.

## Anti-Rationalization Checks

| Common Shortcut | Why It Fails | What to Do Instead |
| :--- | :--- | :--- |
| "Let me scan 10 files before aligning on requirements" | Burns context on the wrong modules before goals and non-goals are agreed | Run `align` first with zero repo scanning (`references/phase-align.md`) |
| "One big PR is faster than stacking 3 slices" | Large diffs (>300 LOC) stall reviews, hide bugs, and create painful merge conflicts | Slice bottom-up so each branch compiles and passes tests at `<=300 LOC` |
| "I will spawn subagents to implement and review each task" | Repeats cold context reads across sessions and inflates token usage on tight limits | Execute one slice inline with surgical File Allowlist edits (`references/phase-execute.md`) |
| "Quick patch should fix this failing test" | Trial-and-error edits burn more turns than finding the real root cause | Switch to `debug`, log hypotheses in `debug-log.md`, stop at attempt 3 |
| "Quota is low, let's skip writing tests for Slice 2" | Ships regressions that cost far more quota to debug later | Finish Slice 1 with full tests, update `state.md`, and defer Slice 2 |
| "That edit is obvious, tests should pass" | Unverified claims break downstream stacked branches | Run the exact verification command fresh and cite its real exit code and output |

## Bundled Files

- [`examples.md`](./examples.md): five end-to-end walkthroughs (plain-language align to stacked MRs, adopting an existing multi-slice audit/roadmap spec, low-quota Do-Now/Defer handoff, 3-strike debug escalation, and post-squash-merge restack).
- `references/phase-align.md`: Phase 0 plain-language brief creation (`align`) and adopting an existing master spec / audit / roadmap (`adopt`).
- `references/phase-plan.md`: Phase 1 4-layer large-repo search, File Allowlist, `<=300 LOC` slicing, and 5-point inline self-review.
- `references/phase-execute.md`: Phase 2 30-second re-entry, inline slice execution, surgical edits, `Ruling:` log, and the 4 stop gates.
- `references/phase-debug.md`: 4-phase root-cause debugging and the 3-strike architecture escalation gate.
- `references/phase-ship.md`: zero-duplication Issue vs. MR/PR contract, Mode A vs. Mode B, and non-interactive `glab`/`gh` shipping.
- `references/git-restack.md`: review-fix restacks, post-squash-merge `git rebase --onto --update-refs` recovery, and conflict handling.
- `templates/brief.md`, `templates/plan.md`, `templates/state.md`, `templates/mr-pr.md`: ready-to-fill markdown skeletons.
