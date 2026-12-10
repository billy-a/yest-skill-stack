# Phase 0: Align (`align`)

Lock what the change should do and why it matters in plain everyday language **before** touching or scanning the codebase. This keeps context tiny (`Light` weight) and produces `.agent-work/<slug>/brief.md`, which feeds directly into the Issue Quick Brief in Phase 3 without rewriting.

## Rules

1. **Zero repository scanning.** Do not read source files, `CODEMAP.md`, configs, or run search commands (`rg`, `grep`, `find`) during `align`. Reading code before agreeing on behavior wastes tokens on the wrong modules and biases the brief toward implementation details.
2. **Zero technical jargon.** Do not mention file paths, function or class names, database tables, API endpoints, libraries, or framework mechanics. Describe everything strictly in terms of user actions, business rules, and observable outcomes so a reviewer, PM, or approver can read it effortlessly.
3. **Check that `.agent-work/` is excluded by Git before writing.** Run `git check-ignore -q .agent-work` (if inside a Git repo). If `.agent-work/` is not ignored, ask the user whether to add `.agent-work/` to `.gitignore` or local `.git/info/exclude` before creating `.agent-work/<slug>/`.
4. **Match the user's language.** Write questions and `brief.md` in the language the user used (English or Bahasa Indonesia) unless they specify otherwise.

## Procedure

1. **Clarify only what is ambiguous.**
   - If the goal, user flow, acceptance criteria, or boundaries are unclear, ask **3 to 5 concise questions in plain everyday words** (no code terms, no multi-part walls of text).
   - If the user's prompt already states the goal, behavior, and boundaries clearly, skip the questions and draft `brief.md` right away.
2. **Draft `.agent-work/<slug>/brief.md`** using `templates/brief.md`:
   - **Background & Goal:** 2-3 plain sentences explaining the problem and expected benefit.
   - **User Flow (Concrete Scenarios):** Step-by-step observable behavior from the user's perspective, including key error or edge outcomes.
   - **Acceptance Criteria:** Checkable list (`- [ ] ...`) of observable conditions that prove the change works.
   - **Out of Scope (Non-Goals):** Explicit list of adjacent changes intentionally left out so scope stays tight during planning and execution.
3. **Initialize `.agent-work/<slug>/state.md`** using `templates/state.md`:
   - Mark `Brief (Phase 0)` as `Draft (Pending sign-off)` (update to `Locked` once approved).
   - Set `Next Action` to `Confirm brief.md, then run Phase 1 (plan)`.
4. **Present for quick sign-off + pacing checkpoint:**
   - Show the plain-language summary (keep it scannable) and ask for confirmation or edits.
   - Add a brief **Checkpoint & Pacing** line:
     - Note that Phase 1 (`plan`) will be `Medium` to `Heavy` (layered repository discovery and slice design).
     - Remind the user that once `brief.md` is confirmed, they can continue straight into `plan` now, pause for a quota reset, or switch to another agent/account and say: `continue .agent-work/<slug>/state.md`.
   - If the user already said their quota is low, explicitly recommend locking `brief.md` + `state.md` now (`Light`, full quality) and deferring `plan` until after reset or on another agent/account.

## Exit Criteria

- `.agent-work/<slug>/brief.md` exists, contains zero technical/code leakage, and is confirmed by the user.
- `.agent-work/<slug>/state.md` exists and points `Next Action` to Phase 1 (`plan`).
