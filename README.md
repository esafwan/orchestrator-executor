# orchestrator-executor

> **Extend frontier model output with a low-cost, high-token executor.** A capable reasoning model (Claude, agy, Codex) stays small and judgment-dense while Kimi does the bulk exploration, edits, tests, and verification.

---

## What this does

Large reasoning models are powerful but expensive and context-limited. When you ask them to review a 100-file PR, migrate a module, or audit a codebase, they burn tokens on reading, editing, and running commands — and they often run out of room before the job is done.

This pattern solves that by splitting the work:

- **Orchestrator (frontier model)**: plans, decomposes, triages, and reviews.
- **Executor (cheap, high-token CLI agent)**: does exploration, file edits, merges, tests, and writes bulky logs.

The orchestrator authors a prompt for each phase; the executor runs it non-interactively and returns a compact summary. Context flows through durable files, not through the orchestrator's chat window.

---

## Why Kimi?

Kimi is the primary executor supported today because it combines three things that make it ideal for this pattern:

1. **Large token budget** — it can absorb big repositories and long phase prompts.
2. **Low cost** — you can afford to let it do the heavy lifting.
3. **Scriptable non-interactive mode** — `kimi -p "PROMPT"` runs one-shot and exits.

You still get frontier-level judgment, but you multiply its effective reach by offloading execution to Kimi.

### Supported executors today

| Agent | Invocation | Status |
|-------|------------|--------|
| **Kimi Code CLI** | `kimi -p "PROMPT"` | Fully supported and tested |
| **Codex** | `codex exec "PROMPT"` | Planned |
| **OpenCode** | `opencode run "PROMPT"` | Planned |
| **Cursor** | `cursor-agent -p "PROMPT"` | Planned |

> **Current support is Kimi-only.** The pattern is generic, and we will add documented examples for Codex, OpenCode, and Cursor next.

---

## When to use this pattern

- The task spans many files, many steps, or long investigation.
- You want to save orchestrator tokens by delegating bulk work.
- You need a merge-readiness pass: conflicts, lint, tests, static checks.
- You are doing a migration, audit, or broad refactor.

If the task is small enough to finish in a few tool calls, skip this pattern and do it directly.

---

## Quick start

1. Copy or symlink `SKILL.md` into your agent's skills directory:

   ```bash
   ln -s /path/to/orchestrator-executor/SKILL.md \
         ~/.kimi-code/skills/orchestrator-executor/SKILL.md
   ```

2. Create a durable state directory for the task:

   ```bash
   mkdir -p ongoing/<task-slug>/prompts
   ```

3. Write `STATE.md` with ground facts, a phase table, and a decisions log.

4. Run the canonical flow:

   ```
   Recon (executor/Kimi)
     → Triage (orchestrator)
     → Execute sub-phases (executor/Kimi)
     → Verify (executor/Kimi)
     → Final report (orchestrator)
   ```

5. Each executor prompt must include: ground facts, read-first files, task IDs,
   resolution policies, hard gates, scope guards, output path, and a one-line
   reply contract.

See `SKILL.md` for the full prompt contract, worked example, and safety rails.

---

## The mirror pattern

This repo is the **forward** pattern: the orchestrator decides, the executor works.

For the **reverse** pattern — where the executor holds runtime but consults a
frontier orchestrator for every decision, with fallback chaining — see:

**[`esafwan/executor-orchestrator`](https://github.com/esafwan/executor-orchestrator)**

Use that when you want:

- Frontier approval before every edit.
- Resilience against the orchestrator hitting its token cap.
- A cheap high-token executor like Kimi or OpenCode/MiniMax driven by Claude Opus or Fable.

---

## Repository layout

```
orchestrator-executor/
├── SKILL.md      # The agent skill file (frontmatter + full pattern)
└── README.md     # This file
```

`SKILL.md` is the source of truth. Install it where your agent can load it.

---

## Future plans

- Add sample `STATE.md` templates for PR reviews, migrations, and audits.
- Add shell helpers for dispatching phases and updating `STATE.md`.
- Document Codex, OpenCode, and Cursor executor invocation patterns.
- Provide worked examples for security audits and large refactor passes.

---

## License

MIT

---

## See also

- [`esafwan/executor-orchestrator`](https://github.com/esafwan/executor-orchestrator) — reverse pattern with orchestrator fallback.
- [`esafwan/swarm-plus-plus`](https://github.com/esafwan/swarm-plus-plus) — resilient multi-agent orchestration and agent ladders.
