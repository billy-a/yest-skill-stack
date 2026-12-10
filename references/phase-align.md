# Phase 0: Align (`align`) — Create or Adopt the Master Spec

Phase 0 establishes the shared source of truth for **what** we want to deliver and **why** before scanning code or writing slices. It supports two clean paths:

- **Path A — From Scratch (No spec yet):** Create `.agent-work/<slug>/brief.md` as your lightweight master spec in plain everyday language with **zero repository scanning**.
- **Path B — Adopt an Existing Spec (`Master Spec`):** When the user hands you an existing audit, RFC, PRD, or multi-slice refactoring roadmap file, adopt it by pointer in `state.md` without re-asking locked decisions or copying the whole document.

Both paths stay `Light` weight and produce a crisp, plain-language `.agent-work/<slug>/brief.md` ready to serve as the Issue Quick Brief in Phase 3 without rewriting.

## Rules

1. **Zero codebase scanning.** Do not read repository source files, `CODEMAP.md`, or run search commands (`rg`, `grep`, `find`) during Phase 0. (In Path B, read **only** the user-supplied spec file—preferably its overview, delivery order, decisions table, and active milestone section—never the wider codebase.)
2. **Plain everyday language in `brief.md`.** Keep `brief.md` free of file paths, function or class names, database tables, API endpoints, or raw code dumps so approvers, PMs, and reviewers can read the Issue quickly. Technical references stay in the external Master Spec (Path B) or Phase 1 `plan.md`.
3. **Check that `.agent-work/` is excluded by Git before writing.** Run `git check-ignore -q .agent-work` (if inside a Git repo). If `.agent-work/` is not ignored, ask the user whether to add `.agent-work/` to `.gitignore` or local `.git/info/exclude` before creating `.agent-work/<slug>/`.
4. **Match the user's language.** Write questions and `brief.md` in the language the user used (English or Bahasa Indonesia) unless they specify otherwise.

## Path A: From Scratch (Create `brief.md`)

1. **Clarify only what is ambiguous.**
   - If the goal, user flow, acceptance criteria, or boundaries are unclear, ask **3 to 5 concise questions in plain everyday words** (no code terms, no multi-part walls of text).
   - If the user's prompt already states the goal, behavior, and boundaries clearly, skip the questions and draft `brief.md` right away.
2. **Draft `.agent-work/<slug>/brief.md`** using `templates/brief.md`:
   - **Background & Goal:** 2-3 plain sentences explaining the problem and expected benefit.
   - **User Flow (Concrete Scenarios):** Step-by-step observable behavior from the user's perspective, including key error or edge outcomes.
   - **Acceptance Criteria:** Checkable list (`- [ ] ...`) of observable conditions that prove the change works.
   - **Out of Scope (Non-Goals):** Explicit list of adjacent changes intentionally left out so scope stays tight.
3. **Initialize `.agent-work/<slug>/state.md`** using `templates/state.md`:
   - Mark `Brief (Phase 0)` as `Draft (Pending sign-off)` (update to `Locked` once approved).
   - Set `Next Action` to `Confirm brief.md, then run Phase 1 (plan)`.

## Path B: Adopt an Existing Master Spec / Audit / Roadmap

Use this path whenever the user provides a markdown spec, audit report, ADR, or multi-milestone refactoring plan:

1. **Read only what is needed to orient.** Inspect the document's summary, delivery order / slice table, locked `Decisions` section, and the specific milestone/slice the user wants to work on next. Do not copy or summarize all future milestones into `.agent-work/`.
2. **Honor locked decisions.** Never re-ask questions the document already decided. Ask 1-3 short questions **only** if the target milestone to run next is unclear or if a genuine ambiguity blocks planning.
3. **Capture live state and guardrails into `.agent-work/<slug>/state.md`:**
   - Record `Master Spec: <path-to-doc>` (and commit/revision note if stated in the doc).
   - Seed the **Stack Registry** with any slices already `Merged` or `In Review` (including existing Issue/MR/PR numbers from the doc) plus the next active milestone(s), marking each slice's target cleanly as either **independent (`main`)** or **stacked (`<prev-branch>`)**.
   - Record doc-level **Spec Guardrails** (for example, max file length, max function length, no-wrapper rules, or environment safety invariants) so Phase 1 and Phase 2 enforce them automatically.
4. **Distill a clean Issue Quick Brief (`.agent-work/<slug>/brief.md`) for the active milestone only:**
   - Translate the active milestone's goals, observable behavior, acceptance criteria, and non-goals into plain everyday language (zero code/file/table dumps), so Phase 3 can open a crisp Issue directly from `brief.md`.
   - For multi-milestone roadmaps, plan **just-in-time**: lock `brief.md` and `plan.md` for the active milestone (e.g., Slice `1b` or Slice `2`), leaving later milestones (`3`..`N`) as `Queued (Master Spec)` in `state.md` until it is their turn.

## Sign-Off & Pacing Checkpoint (Both Paths)

- Present the plain-language `brief.md` summary (and in Path B, the seeded Stack Registry + extracted `Spec Guardrails`) for quick confirmation.
- Add a brief **Checkpoint & Pacing** line:
  - Note that Phase 1 (`plan`) will be `Medium` to `Heavy` (layered repository discovery and `<=300 LOC` slicing for the active milestone).
  - Remind the user they can continue straight into `plan` now, pause for a quota reset, or switch to another agent/account and say: `continue .agent-work/<slug>/state.md`.
- If the user reported low quota, recommend locking `brief.md` + `state.md` now (`Light`, full quality) and deferring `plan` until after reset or on another agent/account.

## Exit Criteria

- `.agent-work/<slug>/brief.md` exists for the feature or active milestone, contains zero technical/code leakage, and is confirmed by the user.
- `.agent-work/<slug>/state.md` exists (with `Master Spec` pointer, seeded Stack Registry, and `Spec Guardrails` when adopting a doc) and points `Next Action` to Phase 1 (`plan`).
