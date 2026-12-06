# The real workflow with GitHub Copilot

> Same 11-stage methodology as in Claude Code and Cursor; only the agent surface changes.
> Principle: **disciplined collaborator, not autopilot.** The human owns decisions and external actions.

## The project (sanitized context)

- Document extraction service (serverless function, Python 3.12).
- Own repo + read-only context repos.
- **Output contract** = `status endpoint` JSON. Bugs are reproduced and verified there.

## The 11 stages

![Workflow — 11 stages](./flow.png)

> Diagram: [`flow.png`](./flow.png). Source: [`flow.mmd`](./flow.mmd) · `python render_flow.py`.

1. **Orient — history-first AND status-first.** Skill **`kg`** (or STATUS fallback) + `STATUS.md` +
   `git`/`gh`. In Copilot: `AGENTS.md` + `.instructions.md` point at these ledgers ([`../agents-md/`](../agents-md/));
   a `sessionStart` prompt hook can run `/day start` first ([`../hooks/session-start-day.json`](../hooks/session-start-day.json)).
2. **Inbound triage** — symptom on the contract (Playwright/F12). If not → push back, no code.
3. **Regression vs. pre-existing** — repro on prior baseline.
4. **Investigate** — CodeGraph → Serena → oracle `_diag_*.py` before spending the model on diagnosis.
5. **Plan** — Copilot **plan mode** (`/plan`, Shift+Tab; edits blocked at the tool layer); explicit human
   agreement; rejected options written down.
6. **Implement** — leave plan mode; TDD RED → GREEN; minimal change. Once RED, the test is **frozen**:
   run the test-integrity gate ([`scripts/test_integrity_gate.py`](../../docs/ai-agents-code-methodology/scripts/test_integrity_gate_USAGE.md))
   against the RED sha before claiming GREEN; only the human approves a weakening. Optional `agentStop` "verify before
   stop" hook ([`../hooks/agent-stop-verify.json`](../hooks/agent-stop-verify.json)).
7. **Verify** — unit + scoped + regression; outbound (**five checks**): validate the instrument ·
   wrapper · local JSON (member list, not a total) · Docker image · look at the output.
8. **Document** — write-once under `data/changes/`.
9. **Sanitise** — skill `sanitise-diff` on **added** lines of the staged diff.
10. **Handoff** — the agent does **not** push/PR/merge/deploy (`preToolUse` hook
    [`.github/hooks/block-external-git.json`](../../.github/hooks/block-external-git.json) + instructions; CLI
    `/pr create|auto|automerge` are human-only by rule). Prepares branch + handover.
11. **Bot review + persist** — triage Copilot code review findings (keep "Copilot approvals" **off**); `FOLLOWUPS` / `PLAYBOOK`;
    durable lessons as **knowledge items** (one file each, with a `domain:`) in the shared record; a `kg-refresh` request if the corpus moved.

## The working day — who does each moment, per tool

| Moment | What happens | Claude Code | Cursor | **Copilot** |
|---|---|---|---|---|
| Start | pull (overwrite guard: keeps local edits, exit 6 on a two-sided edit) · kit check · activity · failures last 24 h (counts only) · resume point | `/day start` | `/day start` (skill) | `/day start` (`.github/skills/day/`); a `sessionStart` prompt hook can enforce it (CLI, new interactive sessions) |
| Orient | prior art before grep | `/kg <topic>` | `kg` skill | `/kg <topic>` (`.github/skills/kg/`) |
| Ticket / wiki | read live status, links, a page diff — **read-only** | `/atlassian` | `atlassian` skill | `/atlassian` — each person's own token; writes stay with the person |
| A failed run | collect the run's evidence — **read-only** | `/evidence` | `evidence` skill | `/evidence` — local only (needs the read-only profile); not the cloud agent |
| See it | before/after in the real preview page | `/preview` | `preview` skill | `/preview` — local only (Docker + setup); keep it personal (`~/.copilot/skills/`) |
| Implement | frozen RED + test-integrity gate | rule in `CLAUDE.md` | rule + stage-6 row | rule in `AGENTS.md`; enforce with pre-commit/CI for the cloud agent |
| Hand off | human pushes / opens PR / merges | permissions deny | rule | `preToolUse` hook denies `git push`, `gh pr create`, `gh pr merge`; `/pr automerge` closed in repo settings |
| End | write down · knowledge items · preview push · push (exit 4 → merge, `--mark-merged`) · KG request | `/day end` | `/day end` | `/day end` |
| Weekly / queue ≥ 5 | KG rebuild (publisher only) | `/kg-refresh` | `kg-refresh` skill | `kg-refresh` via CLI `/fleet`, or run it from Claude Code (needs subagents) |

## Cost per stage (same philosophy)

| # | Stage | Facts without a model call | Agent inference |
|---|---|---|---|
| 1 | Orient | `kg` · STATUS · git/gh | synthesize what to read |
| 2–3 | Triage / provenance | contract · baseline | classify |
| 4 | Investigate | CodeGraph · Serena · `_diag` | write diag + root cause |
| 5–7 | Plan / code / verify | pytest · Docker · Playwright | **expensive** (decide and create) |
| 8–11 | Docs / sanitise / handoff / persist | grep · bot · kg-refresh | write / triage |

## Two-level memory

**Level 1 — always-on:** `AGENTS.md` + `.github/copilot-instructions.md` + `.github/instructions/*.instructions.md`
(small, pointers).

**Level 2 — on-demand:** `data/changes/` (STATUS, SHARP_EDGES, PLAYBOOK, per-ticket, …).

Write-once: always-on **points**, does not copy. Ticket graph: skill `kg` over graphify artifacts
([`../../docs/KNOWLEDGE_GRAPH.md`](../../docs/KNOWLEDGE_GRAPH.md)).

Pack: [`../../docs/ai-agents-code-methodology/COPILOT_ADAPTATION.md`](../../docs/ai-agents-code-methodology/COPILOT_ADAPTATION.md).
