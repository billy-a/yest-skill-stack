# Phase 1: Technical Plan & Slicing (`plan`)

Translate the confirmed `.agent-work/<slug>/brief.md` (or direct technical request when the user explicitly skips Phase 0) into a crisp, stackable execution plan under `.agent-work/<slug>/plan.md` without dumping large files into context.

## Rules

1. **Honor `brief.md` as the behavioral contract.** Every acceptance criterion in `brief.md` must map to at least one slice, and no slice may introduce work listed under Non-Goals.
2. **Never dump files over 250 lines during discovery.** Use the 4-layer search protocol below and read targeted 40-80 line windows around matches.
3. **Size every slice to `<=300 LOC` and independently testable.** Each slice must compile, pass its targeted tests on top of the previous slice branch, and map cleanly to 1 reviewable MR/PR.
4. **No subagent plan-review overhead.** Run the 5-point inline self-review yourself before presenting the plan; do not spawn separate reviewer agents per slice.
5. **Do not edit production code in Phase 1.** Produce `plan.md` and update `state.md`, then confirm the plan with the user before entering `exec`.

## 4-Layer Large-Repo Search Protocol

Move down layers only when the previous layer is not enough:

- **Layer 0 — Static Project Map (Read Once):** Check `AGENTS.md`, `CLAUDE.md`, and `CODEMAP.md` (if present) for exact test/lint/typecheck/build commands, project conventions, `issue_mode` (`mode-A` or `mode-B`), and module layout.
- **Layer 1 — Exact Scoped Search (Default):** Use your file-search tool or `rg --files` and `rg -n -m 20` scoped to relevant directories while excluding `node_modules`, `vendor`, `dist`, `build`, and lockfiles. Read only 40-80 line windows around hits.
- **Layer 2 — Structural AST Search (When Needed):** When tracking call sites, decorators, or syntax patterns across many files where plain text search hits noisy comments or strings, use `ast-grep` (`sg`) if installed.
- **Layer 3 — Semantic Symbols (Optional):** Use LSP symbol lookup (`goToDefinition`, `findReferences`) only if already active in the environment. Never depend on it as the sole discovery path.

## Procedure

1. **Orient cheaply:** Read `.agent-work/<slug>/brief.md` (if present), plus Layer 0 project docs. Ask technical clarifying questions only if an architectural choice has a real trade-off that `brief.md` cannot answer.
2. **Build the File Allowlist:** Locate exact target files using Layers 1-3 and record:
   - `Create`: new files to add
   - `Modify`: existing files with target line ranges and key function/type signatures
   - `Test`: test files to add or update
3. **Slice bottom-up for clean stacking:**
   - Order slices so lower branches provide foundations that upper branches build on without breaking compilation or tests (for example: Slice 1 schema/types -> Slice 2 core service/domain logic -> Slice 3 API/UI wiring).
   - Keep each slice `<=300 LOC` of net meaningful diff. If a slice looks larger, split it before writing `plan.md`.
   - Assign each slice a **Session Weight** (`Light`, `Medium`, or `Heavy`) based on allowlist file count, estimated LOC, and test/build cost.
   - Omit full function bodies in `plan.md` whenever type signatures, spec values, and test assertions already make the implementation unambiguous.
4. **Detect Git host and Issue mode:**
   - Inspect `git remote -v` (if in a Git repo) to note `gitlab` vs `github` (or `local/unknown`).
   - Check `AGENTS.md` / `CLAUDE.md` for `issue_mode`; default to `mode-A` (`1 Parent Issue : N Stacked MRs/PRs`) unless strict `mode-B` (`1 Issue : 1 MR/PR`) is configured or requested.
5. **Write `.agent-work/<slug>/plan.md` and update `state.md`:**
   - Follow `templates/plan.md` and `templates/state.md`.
   - Ensure `state.md` stays under 80 lines, registers every planned slice in the Stack Registry as `Pending`, and sets `Next Action` to Slice 1.
6. **Run the 5-Point Inline Self-Review (Mandatory before replying):**
   Verify every item yourself and fix any gap before showing the plan:
   - **Brief coverage:** Every acceptance criterion from `brief.md` maps to a specific slice, and nothing violates Non-Goals.
   - **Type & signature consistency:** Interfaces, payloads, and helper signatures match across slices.
   - **No vague steps:** Zero placeholders like `"handle edge cases"`, `"wire up"`, or `"TBD"`. Every step names concrete behavior and files.
   - **Failure-mode test coverage:** Top 3 realistic failure modes or edge cases have explicit tests planned.
   - **Slice discipline:** Every slice is `<=300 LOC`, independently testable, and has a concrete verification command + expected outcome.
7. **Summarize and present pacing checkpoint:**
   - Summarize the slice stack in `<=12` lines (slice title, branch name, target branch, estimated LOC, Session Weight, and verification command).
   - Add a **Checkpoint & Pacing** note:
     - State the Session Weight of Slice 1 and the total stack.
     - Tell the user they can approve and run Slice 1 now, or start a fresh session / switch to a lighter model or another agent using `continue .agent-work/<slug>/state.md` (since signatures and the File Allowlist are now locked).
     - If the user reported low quota, recommend which slice(s) fit cleanly now at full quality and which to defer—never suggest dropping tests or self-review to fit more slices.

## Exit Criteria

- `.agent-work/<slug>/plan.md` passes all 5 inline self-review checks.
- `.agent-work/<slug>/state.md` is updated (<80 lines) with the Stack Registry and `Next Action`.
- User approves the plan before Phase 2 (`exec`) begins.
