---
name: orchestrator-executor
description: >
  Token-efficient orchestration pattern for multi-step code tasks using a cheap
  scriptable CLI executor (Kimi `kimi -p`, Codex `codex exec`, OpenCode
  `opencode run`, Cursor `cursor-agent -p`) driven by a scarce reasoning model.
  Use whenever the task is a large review, migration, fix, audit, or
  merge-readiness pass and you want to save orchestrator tokens, "use kimi/codex
  for execution", "save tokens", "orchestrate", "steer the executor",
  "delegate to a cheap agent", or "make this PR merge-ready". Covers durable
  state dirs, the prompt contract, phase sequencing, dispatch mechanics,
  orchestrator review duty, verification honesty, safety rails, and token
  economy. Keywords: orchestrator, executor, cheap agent, token efficiency,
  merge readiness, large PR, review, migration, audit, delegation, durable
  state, phase table, prompt contract, gates.
license: MIT
compatibility: "Claude Code, Cursor CLI, Kimi Code, OpenCode, Codex, Pi, Antigravity."
metadata:
  author: swarm
  version: "1.0"
---

# orchestrator-executor — Token-Efficient Orchestration of a Cheap CLI Executor

Use this skill when you are a capable reasoning model (the orchestrator) facing
a multi-step task — a review, migration, large fix, audit, or merge-readiness
pass — and a cheap, scriptable CLI agent is available to do the bulk work. The
method keeps the orchestrator's context small and judgment-dense while the
executor does exploration, edits, merges, tests, and verification.

The executor is any CLI that runs in non-interactive one-shot mode. Common
choices:

- **Kimi Code CLI**: `kimi -p "PROMPT"` — see `kimi-overview` for exact flags,
  models, and permissions.
- **Codex CLI**: `codex exec "PROMPT"` — no overview skill yet; run
  `codex --help` first, or onboard it with `add-agent`.
- **OpenCode CLI**: `opencode run "PROMPT"` — see `opencode-overview`.
- **Cursor CLI**: `cursor-agent -p "PROMPT"` — see `cursor-overview`.

Do not duplicate the flag docs of those agents here; reference the relevant
overview skill before dispatching an executor you have not used this session.

---

## When to use

Engage this pattern when **any** of these is true:

- The task spans many files, many steps, or long investigation (e.g. a 100+ file
  PR, a migration, a broad refactor).
- You are asked to "use kimi/codex/opencode for execution", "save tokens",
  "orchestrate", "steer the executor", or "delegate".
- You need to triage a large body of findings into blockers vs. non-blockers
  before fixing.
- A merge-readiness pass is needed: merge conflicts, lint, tests, static checks,
  and final verification.

If the task is small enough to finish in a few tool calls, do **not** add this
overhead — just do it directly.

---

## Role split (hard rule)

- **ORCHESTRATOR (you, the scarce model)**: plan, decompose into phases, triage
  findings into blockers/non-blockers, author every executor prompt, spot-check
  the riskiest outputs, write the final report, talk to the user, and make
  push/publish decisions. **Never do bulk file reading or bulk editing yourself.**
- **EXECUTOR (cheap CLI, non-interactive one-shot mode)**: all exploration, code
  search, diffs, merges and conflict resolution, code edits, test writing and
  running, environment probing, and pushes. It starts cold every dispatch — it
  knows only what the prompt tells it.

---

## Setup (before phase 1)

1. Create a **durable state directory** inside the project workspace, e.g.
   `ongoing/<task-slug>/`. Never use OS `/tmp`; it must survive session death.
2. Write `STATE.md` inside it with:
   - **Ground facts** section: verified facts executors must not re-derive
     (paths, SHAs, credentials location, environment quirks).
   - A **phase table**: `# | phase | output file | status`.
   - A **decisions log**.
3. Update the phase-table status after **every** phase transition. `STATE.md` is
   the resume point for a fresh session.
4. Number all outputs: `01-recon.md`, `02-triage.md`, `03a-...`, etc. Each output
   is written by the phase that produced it.
5. Create a `prompts/` subdirectory. Save every dispatched prompt as a file
   there (auditable and re-runnable).

---

## Phase pattern

The canonical flow is:

```
Recon (executor)
  → Triage (ORCHESTRATOR ITSELF — judgment, cheap, high-leverage)
  → Execute in sub-phases sized to one executor run each (executor)
  → Verify (executor, runtime where possible)
  → Final report (ORCHESTRATOR ITSELF)
```

Sequence sub-phases so later ones build on committed earlier work. Example: resolve
merge conflicts **first**, then run fixes on the post-merge tree.

---

## The prompt contract (every executor dispatch MUST contain)

Each prompt file written to `prompts/phaseN.txt` must include:

1. **Ground facts up front**, marked "already verified — do not re-derive".
2. **"Read first"**: paths of prior phase outputs the executor needs.
3. **Exact tasks with stable IDs** (e.g. `B1`, `B2`, ...) so logs and replies can
   reference them.
4. **Resolution policies** for foreseeable judgment calls (e.g. "union-merge
   DocType JSONs", "prefer `develop`'s version when it is a superset, then
   re-apply feature-side additions").
5. **Hard gates** that must pass before committing (compile/lint, no conflict
   markers, JSON validates, tests run) — listed as commands.
6. **Scope guards**: "work ONLY in `<worktree>`", "do NOT touch `<dirty
   checkout>`", "DO NOT push".
7. **Output instruction**: write a detailed log to
   `<state-dir>/NN-<phase>.md`.
8. **Reply contract**: "reply ONLY with: `<sha>`, `<counts>`, `<verdict>` — do
   not paste file contents" (keeps orchestrator-side token cost near zero).

---

## Dispatch mechanics

- Write the prompt to `prompts/phaseN.txt`, then run:

  ```bash
  <executor> -p "$(cat prompts/phaseN.txt)"
  ```

  (Use the executor's actual invocation from its overview skill: `kimi -p`,
  `codex exec`, `opencode run`, `cursor-agent -p`, etc.)

- Long phases run in the background; checkpoint `STATE.md` as **IN PROGRESS**
  with the task id so a fresh session can find it.
- **One phase = one executor session.** Chain context through files, not through
  executor session resume.

---

## Orchestrator review duty (after every executor phase)

- Read the executor's one-line reply plus the tail of its transcript.
- Spot-check the **1–3 riskiest diffs** personally with targeted commands
  (`git show <sha> -- <file>`, `rg` for claimed symbols).
- Verify claims against source (e.g. do seeded names in `install.py` actually
  match the strings the fix looks up?).
- Never accept "done" on faith for: SQL parameter ordering, permission-check
  reordering, anything with security implications, or anything the executor
  flagged as uncertain.
- Found a problem → dispatch a corrective micro-task; do not fix it yourself
  unless it is a one-liner judgment call.

---

## Verification honesty ladder

Rank every claim by verifiability:

```
runtime-verified > statically-verified > unverifiable
```

Label every claim with its level. If a risky change is unverifiable in **all**
available environments (try the production-like container before concluding
this), defensively **confine** it — for example, make the risky code path
conditional so the common path keeps the original battle-tested shape — and
flag it in the report. **Never ship unverifiable risk on a hot path.**

---

## Safety rails

- Do all work in a **dedicated git worktree**; never in a checkout with dirty
  state.
- Keep commits local until the user approves push.
- Push is **fast-forward-only**: run `git merge-base --is-ancestor` check first.
  **Never force-push.**
- Outward-facing actions (push, comment, publish) require explicit user
  approval. Ask once with clear options.

---

## Token economy rules

- Executor replies are summaries; details always go to files.
- The orchestrator writes triage and the final report directly (small,
  judgment-dense). The executor writes everything bulky.
- Prior phase outputs become "read first" inputs to later prompts — context
  flows through the state dir, not through the orchestrator's context window.

---

## Worked example: PR-282 merge-readiness pass

A 157-file PR needs to be made merge-ready at low orchestrator token cost.

**Setup:**

```
ongoing/pr282-merge-readiness/
├── STATE.md
├── prompts/
│   ├── 01-recon.txt
│   ├── 03a-merge-conflicts.txt
│   ├── 03b-lint-fixes.txt
│   └── 04-verify.txt
├── 01-recon.md
├── 02-triage.md
├── 03a-merge-conflicts.md
├── 03b-lint-fixes.md
└── 04-verify.md
```

`STATE.md` starts as:

```markdown
# Ground facts
- Target PR: #282, branch `feature/ui-v2`.
- Base branch: `develop` at SHA `abc1234`.
- Worktree: `/Users/safwan/Code/Huf/workspace/Tracks/UIv2/ongoing/pr282-merge-readiness/worktree`.
- Credentials: `.env.example` only; no real keys in repo.
- Executor: Kimi (`kimi -p`).

# Phase table
| # | phase | output | status |
|---|-------|--------|--------|
| 1 | recon | 01-recon.md | pending |
| 2 | triage | 02-triage.md | pending |
| 3a | merge conflicts | 03a-merge-conflicts.md | pending |
| 3b | lint fixes | 03b-lint-fixes.md | pending |
| 4 | verify | 04-verify.md | pending |

# Decisions log
(empty)
```

**Phase 1 — Recon** (executor). `prompts/01-recon.txt`:

```
GROUND FACTS (already verified — do not re-derive):
- Work ONLY in /Users/safwan/.../pr282-merge-readiness/worktree.
- Base develop SHA: abc1234. Feature branch: feature/ui-v2.
- DO NOT push. DO NOT touch the original feature checkout.

READ FIRST: none.

TASKS:
R1. Fetch latest develop and feature/ui-v2; report SHAs.
R2. Attempt a merge of develop into the worktree; if conflicts, list every
    conflicted file and the conflict sides.
R3. Run the project's lint command and capture the first 50 errors/warnings.
R4. Run the fastest relevant test command and capture failures.

POLICIES:
- If the merge succeeds, leave it committed in the worktree.
- If it fails, stop after listing conflicts; do not resolve them yet.

GATES (must pass before finishing):
- git status is clean of uncommitted changes other than the merge attempt.
- Output files are written, not pasted into the reply.

OUTPUT: write detailed log to ongoing/pr282-merge-readiness/01-recon.md.

REPLY ONLY with: <worktree HEAD SHA>, <conflict count>, <lint issue count>,
<test status>, <verdict>.
```

Dispatch:

```bash
cd ongoing/pr282-merge-readiness
kimi -p "$(cat prompts/01-recon.txt)"
```

The orchestrator updates `STATE.md`: phase 1 done, phase 2 in progress, reads
`01-recon.md`, writes `02-triage.md` (blockers vs. non-blockers, phase order,
policies), then proceeds through `03a`, `03b`, and `04` with each executor
prompt pointing at the prior outputs.

---

## TL;DR

1. Create a durable state dir with `STATE.md` and `prompts/`.
2. Run Recon → Triage (orchestrator) → Execute sub-phases (executor) → Verify
   (executor) → Final report (orchestrator).
3. Every executor prompt follows the contract: ground facts, read-first, task
   IDs, policies, gates, scope guards, file output, and a one-line reply.
4. Review the riskiest 1–3 diffs after each executor phase.
5. Label verification level honestly; confine unverifiable risk.
6. Keep commits local; push only with explicit user approval and a
   fast-forward check.
