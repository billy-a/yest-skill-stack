# State — `<slug>`

- **Master Spec (Optional):** `<path/to/external-spec.md or None>`
- **Brief (Phase 0):** `.agent-work/<slug>/brief.md` (`Draft` | `Locked`)
- **Plan (Phase 1):** `.agent-work/<slug>/plan.md` (`Pending` | `Approved` | `Active Milestone: <id>`)
- **Host / Mode:** `<gitlab | github | local>` | `<mode-A | mode-B>`
- **Parent Issue:** `<#id or Pending>`
- **Active Slice:** `<id / N>` (`<branch-name or Pending>`)
- **Active Base SHA:** `<short-sha or ->`
- **Spec Guardrails:** `<None, or concise rules from Master Spec e.g. <=400 LOC/file, <=80 LOC/fn>`

## Stack Registry

| Slice | Branch | Target | Weight | Last Tip SHA | Issue | MR/PR | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `<branch-1>` | `main` | `Light` | `-` | `-` | `-` | `Pending` |
| 2 | `<branch-2>` | `<branch-1>` | `Medium` | `-` | `-` | `-` | `Pending` |

## Verified Evidence (Latest)
- `<exact verification command>` -> `<PASS/FAIL summary, exit code>`

## Rulings (Deviations from Plan)
- None yet.

## Next Action (Exact)
- `<One unambiguous next step, including active phase and slice>`
