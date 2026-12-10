# Yest Stack Walkthroughs

Five realistic scenarios showing how `yest-stack` keeps work plain-language first (or adopts an existing master spec), small (`<=300 LOC`), verifiable, quota-safe while preserving code quality, and clean to ship as independent or stacked MRs/PRs.

---

## Example 1: New Feature from Plain-Language Align to Stacked MRs (Mode A)

**Prompt:**
> "We need automatic session renewal so users don't get logged out while filling long forms. Break it into small reviewable GitLab MRs."

### Phase 0 (`align`) — Zero Repo Scan, Zero Code Jargon
The agent checks `.agent-work/` ignore status (`git check-ignore -q .agent-work`), asks 3 plain-language questions (idle timeout behavior, behavior if an old session ticket is reused, and whether device management UI is in scope), and writes `.agent-work/session-renewal/brief.md`:

```markdown
# Brief: Automatic Session Renewal Without Interrupting Active Users

## Background & Goal
Users currently get logged out in the middle of filling long forms when their initial session expires. This change renews an active user's session automatically in the background while keeping accounts safe if a device goes idle or an old session ticket is reused.

## User Flow (Concrete Scenarios)
1. A signed-in user works normally inside the app.
2. When the current session is close to expiring and the user is still active, the app renews the session quietly without showing the login screen.
3. If an old, already-replaced session ticket is presented again, the app rejects access immediately and asks the user to sign in again.
4. Clicking Logout ends the session immediately on that device.

## Acceptance Criteria
- [ ] Active users are not interrupted when the initial session window expires.
- [ ] A replaced session ticket cannot be reused a second time.
- [ ] Clicking Logout ends access immediately on that device.
- [ ] Expired sessions show a friendly message and guide the user back to sign in.

## Out of Scope (Non-Goals)
- Redesigning the login page or forgot-password flow.
- Adding an active-devices management screen in user settings.
```

The agent initializes `.agent-work/session-renewal/state.md` and prints a checkpoint note:
> `brief.md` is ready for sign-off. Next is Phase 1 (`plan`, Weight: `Medium` — layered repo search and slicing). Confirm the brief to continue now, or pause/switch agents and say `continue .agent-work/session-renewal/state.md`.

### Phase 1 (`plan`) — Layered Search & Bottom-Up Slicing
After confirmation, the agent reads `AGENTS.md` and `CODEMAP.md`, runs scoped `rg -n -m 20` (reading 50-line windows instead of dumping full files), and writes `.agent-work/session-renewal/plan.md` with 3 slices:
- **Slice 1 (`feat/412-token-schema` -> `main`, ~110 LOC, Weight: `Light`):** Refresh-token family schema and migration + unit test.
- **Slice 2 (`feat/412-token-service` -> `feat/412-token-schema`, ~185 LOC, Weight: `Medium`):** Rotation and reuse-detection service + 6 targeted tests.
- **Slice 3 (`feat/412-token-middleware` -> `feat/412-token-service`, ~140 LOC, Weight: `Medium`):** Silent renewal middleware and logout revocation + integration tests.

The agent completes all 5 inline self-review checks (brief coverage, signature consistency, zero vague steps, top 3 failure modes covered, every slice `<=300 LOC`) before asking to proceed.

### Phase 2 (`exec`) & Phase 3 (`ship`) — Inline Execution + Zero-Duplication Issue/MR
- On Slice 1, the agent edits only the 3 allowlisted files, runs `npm test -- src/auth/token-schema.test.ts` (`PASS 8/8, exit 0`), commits, and updates `state.md`.
- In `ship`, after user confirmation, it creates Parent Issue `#412` directly from `brief.md` via `glab issue create --description-file .agent-work/session-renewal/brief.md --yes`, pushes `feat/412-token-schema`, and opens MR `!88` targeting `main` with `Related to #412`, reading guide, fresh test output, and the Stack Position table.
- On Slice 2, it cuts `feat/412-token-service` from `feat/412-token-schema` (while `!88` is still in review), verifies fresh (`PASS 14/14, exit 0`), and opens MR `!89` targeting `feat/412-token-schema` as `--draft` with `Related to #412`. Only final Slice 3 uses `Closes #412`.

---

## Example 2: Adopting an Existing Multi-Slice Audit / Roadmap Spec

**Prompt:**
> "Use `docs/checkout-audit-plan.md` as our master spec. Slice 1a is already in review (!210, #180). Let's start on Slice 1b next."

**What `yest-stack` does (`align` Path B -> `plan` Just-in-Time):**
1. **Zero codebase scanning during Phase 0 (`align` Path B):** Reads only the overview, delivery order, locked `Decisions` table, and Slice `1b` section of `docs/checkout-audit-plan.md`—never re-asks decisions already locked in the doc and never copies all 6 milestones into `.agent-work/`.
2. **Seeds `.agent-work/checkout-overhaul/state.md` (<80 lines):**
   - `Master Spec: docs/checkout-audit-plan.md`
   - `Spec Guardrails: <=400 LOC/file, <=80 LOC/fn, delete emptied files with no wrapper left behind`
   - Seeds the **Stack Registry** with pre-existing work and marks independent vs. stacked targets:
     - `1a` -> `fix/180-payment-cleanup` -> Target: `main` -> `#180` / `!210` -> `In Review`
     - `1b` -> `fix/181-receipt-status` -> Target: `main` *(independent of `1a`)* -> `Pending`
     - `2`..`6` -> `Queued (Master Spec — plan just-in-time)`
3. **Distills a plain-language Issue Quick Brief (`.agent-work/checkout-overhaul/brief.md`) for Slice `1b` only:** Zero internal function names or file paths—ready to pass straight to `glab issue create` in Phase 3.
4. **Plans Slice `1b` just-in-time (`plan`):** Uses layered search only for Slice `1b` (~85 LOC, `Light`, targeting `main`), leaving Slice `2` (a larger milestone that will later split into stacked sub-slices `2a` -> `2b` -> `2c`) untouched until Slice `1b` is done.
5. **Executes & ships independently:** Cuts `fix/181-receipt-status` from `main` (not `1a`), checks `Spec Guardrails` at closeout alongside the File Allowlist, and opens `!211` targeting `main` as **ready for review** (not `--draft`).

---

## Example 3: Low-Quota Pacing & Cross-Session Handoff (Zero Quality Drop)

**Prompt:**
> "Continue `.agent-work/order-export/state.md` — heads up, my 5h limit is almost up."

**What `yest-stack` does:**
1. Reads `.agent-work/order-export/state.md` (58 lines) and `git status -sb` + `git log -n 5 --oneline` in seconds—zero repo rescan.
2. Sees `plan.md` has 2 remaining slices:
   - Slice 1 (`feat/209-csv-formatter`, `~95 LOC`, 2 files, fast unit tests) — **Weight: `Light`**
   - Slice 2 (`feat/209-export-endpoint`, `~240 LOC`, 5 files + DB integration tests) — **Weight: `Heavy`**
3. Recommends a **Do Now / Defer** split that protects full code quality:
   > **Quota Checkpoint:** Your remaining budget is tight, so let's keep full quality instead of rushing both slices:
   > - **Do now (`Light`):** Complete Slice 1 (`feat/209-csv-formatter`) with its full test suite, fresh verification, clean commit, and updated `state.md`.
   > - **Defer (`Heavy`):** Leave Slice 2 (`feat/209-export-endpoint`) for after your quota resets or another agent/account via `continue .agent-work/order-export/state.md`.
   > - *(We will not skip tests or verification on Slice 1 to try fitting Slice 2.)*
4. Executes Slice 1 cleanly, verifies `npm test -- src/export/csv-formatter.test.ts` (`PASS 11/11, exit 0`), commits `7a3c9e1`, updates `state.md` (`Next Action: Run Phase 3 (ship) for Slice 1 or start Slice 2`), and stops cleanly at the verified checkpoint.

---

## Example 4: 3-Strike Root-Cause Debug Interrupt & Escalation

**Situation:** During Slice 2 of an invoice feature, `npm test -- src/billing/tax.test.ts` fails on `expected 19.99, received 20.00`.

**What `yest-stack` does:**
1. Immediately interrupts `exec` and loads `references/phase-debug.md`—no trial-and-error patching.
2. **Investigate & Compare:** Reads full assertion output, runs the single failing test, and compares against the working discount calculator in `src/billing/discount.ts` (40-80 line window).
3. **Attempt 1 (logged to `debug-log.md`):**
   - Hypothesis: Root cause is rounding before summing line items instead of rounding after summing.
   - Experiment: Changed subtotal aggregation to round at invoice total.
   - Observed: Single-item test passed, multi-currency test broke (`expected 19.99, received 19.98`).
   - Verdict: Disproven.
4. **Attempt 2 (logged to `debug-log.md`):**
   - Hypothesis: Root cause is JavaScript float precision in `rate * cents`.
   - Experiment: Switched to integer basis points with half-up rounding.
   - Observed: Still `20.00` on the tax-inclusive EU fixture.
   - Verdict: Disproven.
5. **Attempt 3 (logged to `debug-log.md`):**
   - Hypothesis: Root cause is fixture tax mode defaulting to `exclusive` instead of `inclusive`.
   - Experiment: Verified fixture input payload; mode is already `inclusive`, but the upstream pricing table stores pre-rounded gross values differently than the spec assumes.
   - Verdict: Disproven.
6. **3-Strike Hard Stop:** Does **not** try Fix #4. Stops, summarizes all 3 disproven hypotheses from `debug-log.md`, and flags the underlying architectural conflict (stored gross price precision vs. line-level inclusive tax spec) for the user to decide before any further edits.

---

## Example 5: Post-Squash-Merge Stack Recovery (`git rebase --onto`)

**Prompt:**
> "Approver just squash-merged MR !88 (`feat/412-token-schema`) into `main`. Restack the rest of the stack and mark !89 ready."

**What `yest-stack` does:**
1. Reads `.agent-work/session-renewal/state.md` to confirm the stack topology:
   - Slice 1: `feat/412-token-schema` (`!88`, saved `Last Tip SHA`: `9f8e7d6`)
   - Slice 2: `feat/412-token-service` (`!89`, `Draft`, targeting `feat/412-token-schema`)
   - Slice 3: `feat/412-token-api` (`!90`, `Draft`, targeting `feat/412-token-service`)
2. Avoids plain `git rebase origin/main` (which would replay squashed Slice 1 commits and cause false conflicts). Instead runs:
   ```bash
   git fetch origin
   git switch feat/412-token-api
   git rebase --onto origin/main feat/412-token-schema --update-refs
   ```
3. Switches to `feat/412-token-service` and runs fresh verification (`npm test -- src/auth/token-service.test.ts` -> `PASS 14/14, exit 0`).
4. Asks user confirmation showing the exact safe force-push and `glab` update commands:
   ```bash
   git push --force-with-lease --force-if-includes origin feat/412-token-service feat/412-token-api
   glab mr update feat/412-token-service --state opened --target-branch main --ready
   ```
5. After confirmation and push success, deletes local `feat/412-token-schema`, updates `state.md` (`!88` = `Merged`, `!89` = `In Review` targeting `main`, new tip SHAs), and reports the updated stack table.
