# Interrupt: Systematic Root-Cause Debugging (`debug`)

Trigger immediately whenever a test fails unexpectedly, a build/typecheck breaks, or runtime behavior diverges from expectations—either as an interrupt during `exec` or as a standalone debugging request. Symptom patches and guess-and-check loops waste quota and hide real defects.

## Iron Law

**No code fixes before root-cause investigation.** Understand *why* the failure happens before changing production code, and stop after 3 failed fix attempts.

## Four Mandatory Phases

### 1. Investigate
- Read the complete error message and stack trace (exact file, line, failing assertion, or exit code). Never guess from a truncated snippet.
- Reproduce the failure reliably with the smallest possible command (a single test file or minimal reproducer). Redirect noisy output to `.agent-work/<slug>/logs/debug-repro.log` if needed and inspect the actual failure lines.
- Check recent context: `git status -sb`, `git diff`, and `git log -n 5 --oneline`.
- For multi-component flows (UI -> API -> service -> DB), inspect boundary inputs and outputs to pinpoint which layer actually broke before editing any file.

### 2. Compare
- Find a working reference in the same codebase using scoped exact search (`rg -n -m 20`, reading 40-80 line windows—never dumping whole huge files).
- List concrete differences between the working path and the failing path (types, config, middleware order, env assumptions, async lifecycle, edge inputs).

### 3. Hypothesize
- Write **one explicit, falsifiable hypothesis** in `.agent-work/<slug>/debug-log.md` (create the folder/file if running standalone, after confirming `.agent-work/` is ignored):
  ```markdown
  ### Attempt <1|2|3>
  - **Hypothesis:** Root cause is <X> because <Y>.
  - **Command / Experiment:** `<exact smallest test or check>`
  - **Observed Result:** <actual output / exit code>
  - **Verdict:** Confirmed | Disproven
  ```
- Test only **one variable at a time** with the smallest possible change. Bundling three speculative edits hides which one mattered and creates new bugs.

### 4. Fix & Verify
- Write or update a failing reproduction test that captures the root cause (when a test harness exists).
- Apply one minimal root-cause fix inside the proper boundary (no broad workarounds or silent error swallowing).
- Run the failing test plus the active slice's verification command fresh in this turn. Confirm exit code `0` and record the verified resolution in `debug-log.md`.
- If running as an interrupt during `exec`, update `state.md` with the verified proof and resume `references/phase-execute.md`.

## 3-Strike Architecture Escalation Gate

- Log **every** failed attempt (hypothesis + command + observed output) in `.agent-work/<slug>/debug-log.md`. If the user pauses or switches agents/accounts, the next session reads `debug-log.md` first and never wastes turns repeating a disproven path.
- **If 3 fix attempts fail, STOP immediately. Do NOT attempt Fix #4.**
- Present a concise escalation summary to the user:
  1. The exact failing command and symptom.
  2. The 3 disproven hypotheses and what each experiment proved.
  3. Which underlying architectural assumption, environment constraint, or spec detail looks wrong, plus 1-2 concrete options for the user to decide.
- Update `state.md` (`Next Action: Awaiting architecture decision after 3 debug attempts — see debug-log.md`). If the user's quota is low, note that switching to a stronger reasoning model or revisiting after reset is ideal before the next attempt.
