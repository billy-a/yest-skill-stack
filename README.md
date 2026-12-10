# Yest Stack

A lean, disk-backed Agent Skill for medium-to-large repositories, tight session or quota limits, cross-session handoffs, and stacked Issues and MRs/PRs.

Instead of installing a heavy multi-skill pack that bloats every prompt and spawns dozens of subagents, `yest-stack` puts one compact state machine (`Align -> Plan -> Execute <-> Debug -> Ship`) into a single portable skill, with each phase loaded on demand and live progress persisted under `.agent-work/<slug>/`.

## What It Does

- **Plain language before code — or adopt an existing Master Spec (Phase 0 `align`):** Starts blank-slate features in everyday words with **zero repository scanning** (`brief.md` doubles as your Issue Quick Brief). Already have a long RFC, audit report, or multi-slice roadmap doc? `yest-stack` adopts it by pointer in `state.md`, honors locked decisions without re-asking, seeds already-open MRs/Issues, carries over doc-level `Spec Guardrails` (such as file/function size caps), and plans **one active milestone at a time**.
- **Cheap large-repo discovery & <=300 LOC slicing (Phase 1 `plan`):** Uses a 4-layer search protocol (`AGENTS.md`/`CODEMAP.md` -> scoped `rg` + 40-80 line windows -> `ast-grep` -> optional LSP) instead of dumping whole files. Produces an exact **File Allowlist**, supports both **independent (`main`)** and **stacked (`<prev-branch>`)** slices (`<=300 LOC`, auto-splitting large milestones into `2a`/`2b` sub-slices), and runs a 5-point inline self-review with no subagent overhead.
- **Inline single-slice execution (Phase 2 `exec`):** Implements one slice cleanly inside its File Allowlist (no drive-by refactors), logs minor adjustments as `Ruling:`, redirects verbose test logs, requires fresh verification before every commit, and updates `<80`-line `state.md`.
- **3-strike root-cause debugging (`debug` interrupt):** Interrupts immediately when tests or builds fail. Follows a 4-phase investigation logged to `debug-log.md` and enforces a hard stop after 3 failed attempts so agents stop burning quota on guesswork.
- **Stacked Issues & MRs/PRs with squash-merge recovery (Phase 3 `ship`):** Auto-detects GitLab (`glab`) or GitHub (`gh`) with a paste-ready markdown fallback when no CLI is installed. Keeps Issues (What & Why) and MRs/PRs (How & Proof) completely free of duplication, supports **Mode A** (`1 Parent Issue : N Stacked MRs`, default) and **Mode B** (strict `1:1`), opens upper slices as `--draft`, and handles review-fix restacks and post-squash-merge `git rebase --onto --update-refs` recovery safely.
- **Quota-aware pacing while keeping full code quality:** Tags phases and slices with objective `Light` / `Medium` / `Heavy` weights and offers clean **Do Now / Defer** checkpoints when your session limit is low—shrinking scope per session, never dropping tests, verification, or self-review.
- **30-second handoff across sessions, agents, or accounts:** Start a fresh session or switch coding agents and simply say `continue .agent-work/<slug>/state.md`.
- **Understands English and Bahasa Indonesia requests** and works across agents that support the open `SKILL.md` standard (Antigravity, Claude Code, Cursor, Codex, OpenCode, and more).

## Install

### Universal CLI (recommended)

```bash
npx skills add billy-a/yest-skill-stack
```

### Manual Install by Agent

Clone or download this repository into your agent's skills directory:

| Agent | Workspace Path | Global Path |
| --- | --- | --- |
| **Antigravity (`agy`) / Universal** | `.agents/skills/yest-stack/` | `~/.agents/skills/yest-stack/` |
| **Claude Code** | `.claude/skills/yest-stack/` | `~/.claude/skills/yest-stack/` |
| **Cursor** | `.cursor/skills/yest-stack/` | `~/.cursor/skills/yest-stack/` |
| **Other Agents** | Point your agent to `SKILL.md` | Paste or reference `SKILL.md` |

### Optional Extras

The skill works with plain file access and Git. These make it even smoother:

- **Git 2.38+** for `git rebase --update-refs` and safe force-push defaults:
  ```bash
  git config --global rebase.updateRefs true
  git config --global push.useForceIfIncludes true
  git config --global push.autoSetupRemote true
  ```
- **ripgrep (`rg`)** and optional **ast-grep (`sg`)** for fast, low-noise search in large repos.
- **GitLab CLI (`glab`)** or **GitHub CLI (`gh`)** for non-interactive Issue and MR/PR creation (if absent, `yest-stack` outputs ready-to-paste markdown files instead).
- **Optional repo policy** in `AGENTS.md` (exact test/lint commands, `issue_mode: mode-A` or `mode-B`) and a short `CODEMAP.md` for large codebases.

## Usage

Ask in plain English or Bahasa Indonesia:

- *"Use `docs/checkout-audit-plan.md` as our master spec. Slice 1a is already in review (!210, #180)—let's plan and run Slice 1b next."*
- *"Add automatic session renewal so active users don't get logged out mid-form. Plan it as small stacked MRs."*
- *"Continue `.agent-work/session-renewal/state.md` — my 5h limit is almost up, let's only do what fits cleanly."*
- *"Pecah fitur ekspor invoice ini jadi beberapa PR kecil yang gampang di-review."*
- *"Approver just squash-merged MR !88 into main. Restack the remaining branches and mark !89 ready."*
- *"This billing test keeps failing after two tries—debug it systematically from root cause."*

## How the State Machine Runs

```text
  [ New Request ]
         |
         v
  Phase 0: align  (0 repo scan, plain language -> brief.md)
         |
         v
  Phase 1: plan   (4-layer search, <=300 LOC slices, 5-pt self-review -> plan.md)
         |
         v
  Phase 2: exec  <======>  Interrupt: debug (4 phases, hard stop at 3 fails -> debug-log.md)
         |  (1 slice inline, File Allowlist, fresh verify -> commit + state.md)
         v
  Phase 3: ship   (Issue from brief.md, Stacked MR/PR, review sync & --onto recovery)
```

Every phase persists its handoff state in `.agent-work/<slug>/state.md` (`<80` lines), so you can pause or switch agents cleanly at any arrow.

See [`examples.md`](./examples.md) for five complete walkthroughs.

## Files

```text
yest-skill-stack/
├── SKILL.md                    # State-machine router, 7 Iron Laws, handoff & pacing rules
├── README.md                   # Overview, install, usage
├── examples.md                 # Five walkthroughs (feature, master-spec adopt, low-quota handoff, 3-strike debug, restack)
├── LICENSE                     # MIT License
├── references/                 # Loaded on demand (only the active phase)
│   ├── phase-align.md          # Phase 0: plain-language brief & adopting an existing Master Spec
│   ├── phase-plan.md           # Phase 1: 4-layer large-repo search, just-in-time slicing, inline self-review
│   ├── phase-execute.md        # Phase 2: 30s re-entry, inline slice execution, guardrails, Ruling log, 4 stop gates
│   ├── phase-debug.md          # Interrupt: 4-phase root-cause debugging & 3-strike escalation
│   ├── phase-ship.md           # Phase 3: Issue/MR contract, Mode A/B, non-interactive glab/gh shipping
│   └── git-restack.md          # Review-fix restacks, post-squash-merge rebase --onto, conflict recovery
└── templates/
    ├── brief.md                # Everyday-language brief / Issue Quick Brief skeleton
    ├── plan.md                 # Technical slice plan + File Allowlist + Spec Guardrails skeleton
    ├── state.md                # <80-line cross-session handoff registry + Master Spec pointer skeleton
    └── mr-pr.md                # Technical MR/PR + Stack Position table skeleton
```

## More Yest Skills

- [yest-skill-web-boost](https://github.com/billy-a/yest-skill-web-boost): Measure-first web performance across Core Web Vitals, APIs, SQL, caching, and AI latency.
- [yest-skill-ui-blueprint](https://github.com/billy-a/yest-skill-ui-blueprint): Research-first UI blueprints (`DESIGN.md` + design tokens) with anti-slop guardrails.
- [yest-skill-adapter](https://github.com/billy-a/yest-skill-adapter): Audits third-party Agent Skills for security and license compliance, then distills them into lean project skills.
- [yest-skill-humanizer](https://github.com/billy-a/yest-skill-humanizer): Bilingual (Bahasa Indonesia + English) humanizer that keeps every fact intact.

## License

MIT © [Billy](https://github.com/billy-a)
