## Summary (Technical)
- **[Module / Layer]:** [Concise change summary — do not repeat the business story from the Issue.]
- **Start reading at:** `[path/to/primary-file]`

## Issue Link
- [Mode A middle slice: `Related to #<parent-id>` | Mode A final slice or Mode B: `Closes #<issue-id>`]

## Stack Position

| Slice | Branch | Target | MR/PR | Status |
| :--- | :--- | :--- | :--- | :--- |
| 1 / N | `<branch-1>` | `main` | `[!id / #id]` | `Ready for Review` |
| 2 / N | `<branch-2>` | `<branch-1>` | `[!id / #id]` | `Draft (Blocked by Slice 1)` |

## Verification
- `<exact verification command run fresh in this turn>` -> `PASS ([count], exit 0)`
- `git diff --stat <base>..HEAD` -> `[files changed, insertions/deletions]` (zero stray debug logs)

## Notes / Rulings
- [None, or concise Ruling lines from `state.md`]
