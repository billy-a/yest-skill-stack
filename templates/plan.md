# Technical Plan — `<slug>`

- **Master Spec (Optional):** `<path/to/external-spec.md or None>`
- **Brief:** `.agent-work/<slug>/brief.md`
- **Active Milestone:** `<All | Milestone ID>`
- **Host / Issue Mode:** `<gitlab | github | local>` | `<mode-A | mode-B>`
- **Base Branch:** `<main>`
- **Total Slices (Active Milestone):** `<N>` (each `<=300 LOC`, independently testable)
- **Spec Guardrails:** `[None, or concrete limits/invariants inherited from Master Spec]`

## Discovery Summary (Layered Search)
- **Project conventions & commands:** `[test / lint / typecheck / build commands from AGENTS.md or repo config]`
- **Affected areas:** `[concise module/directory notes from layered search]`

---

## Slice 1 — `[Short Title]`
- **Branch:** `<type>/<id>-<slice-1>` -> **Target:** `<main>`
- **Estimated Size & Weight:** `~[LOC] LOC` | **Session Weight:** `<Light | Medium | Heavy>`
- **Maps to Brief Criteria:** `[Acceptance criteria #1, #2]`
- **File Allowlist:**
  - `Create`: `[path/to/new-file]`
  - `Modify`: `[path/to/file:line-start-line-end]`
  - `Test`: `[path/to/test-file]`
- **Key Signatures & Spec Values:**
  - `[Interface / function signature / exact constant or rule]`
- **Steps:**
  1. `[Concrete test-first step]`
  2. `[Concrete minimal implementation step]`
- **Verification Command & Expected Result:**
  - `<exact command>` -> `exit 0`, `[expected passing tests/checks]`
- **MR/PR Technical Summary Bullets:**
  - `[Concise bullet by module; start reading at <file>]`

---

## Slice 2 — `[Short Title]`
- **Branch:** `<type>/<id>-<slice-2>` -> **Target:** `<slice-1-branch>` *(Draft while Slice 1 unmerged)*
- **Estimated Size & Weight:** `~[LOC] LOC` | **Session Weight:** `<Light | Medium | Heavy>`
- **Maps to Brief Criteria:** `[Acceptance criteria #3]`
- **File Allowlist:**
  - `Create`: `[none or path]`
  - `Modify`: `[path/to/file:line-start-line-end]`
  - `Test`: `[path/to/test-file]`
- **Key Signatures & Spec Values:**
  - `[Interface / function signature]`
- **Steps:**
  1. `[Concrete test-first step]`
  2. `[Concrete minimal implementation step]`
- **Verification Command & Expected Result:**
  - `<exact command>` -> `exit 0`, `[expected passing tests/checks]`
- **MR/PR Technical Summary Bullets:**
  - `[Concise bullet by module; start reading at <file>]`

---

## 5-Point Inline Self-Review
- [x] **Brief coverage:** Every acceptance criterion in `brief.md` maps to a slice; zero Non-Goals added.
- [x] **Type & signature consistency:** Shared types and signatures match across slices.
- [x] **No vague steps:** Every step names concrete behavior and files (zero TBD).
- [x] **Failure-mode tests:** Top 3 failure modes have explicit test assertions.
- [x] **Slice discipline:** Every slice is `<=300 LOC` and independently verifiable on top of its target branch.
