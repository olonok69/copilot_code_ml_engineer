# Methodology revision

| | |
|---|---|
| **Revision** | 2026-12-06.3 |
| **Date** | 2026-12-06 |
| **Previous revision in this volume** | 2026-11-01 ("knowledge items carry a domain") |
| **Edition** | GitHub Copilot (this volume) |

The canonical source of the methodology is the team's internal shared record (the methodology folder
and its agent kit). This volume is a public, genericised **edition** of it for GitHub Copilot: the
content is ported, the tool-specific wording, paths and mechanisms are Copilot's. Names, identifiers
and environment details from the internal record are deliberately left out.

## What changed since 2026-11-01

1. **The author does not move its own goalposts.** Once a test is confirmed RED its assertions are
   frozen; a weakening needs the human's recorded approval. New, stdlib-only
   [`scripts/test_integrity_gate.py`](scripts/test_integrity_gate_USAGE.md) (+ its 18-case test suite and
   usage). README guardrail, TECHNICAL §4 subsection (English and Spanish), COPILOT_ADAPTATION §4a.
2. **Property tests at the edges.** "Generic solutions only" now says how to state the class: for a pure
   helper over input shapes, a property test whose generators include boundary values — canaried by
   planting the bug.
3. **Canary the negative.** "Validate the instrument" extended: a clean result is the reading that must be
   proven capable of changing. New README section *The failure that looks like success*.
4. **Two new guardrails:** *Make an overwrite reversible before you make it*, and *A name is not an
   identity across system boundaries*.
5. **Step 11 Persist** writes durable lessons as **knowledge items** (one file each, with a domain) in the
   shared record; memory stays personal and in-flight. TECHNICAL_ES caught up with the 2026-11-01 content
   (what the graph reads, a pull is a write, knowledge items in the checklist).
6. **Sync overwrite guard v2** in the example scripts (`examples/methodology/s3-sync/`, new
   `_sync_guard.py`): pull keeps local edits and exits 6 on a both-sides edit; push refuses (exit 4) for
   every file, skips stale copies, and records a hand merge with `--mark-merged`. `delete.sh --find`
   (paths from a listing, never typed); deletion excludes limited to what exists on the source side.
7. **Activity ledger records tool runs** (`tool:atl`, `tool:evidence`: exit code only, never arguments);
   `activity.sh` shows a "last tool" column per machine. `validate.sh` checks the issue-tracker token
   without printing it. New `examples/methodology/tools/activity_ledger.py`.
8. **Read-only tools, tightened.** The evidence read-only client now also refuses private API calls and
   write paginators. Skills `atlassian`, `evidence`, `preview` state their limits (read-only; writes stay
   with a person; each person's own token; `discover --list` downloads nothing; preview needs local setup).
9. **`day` skill (kit 2026-12-06.3):** kit-version check, ticket groups, the end-of-day knowledge step,
   "is a KG refresh due?" (weekly or 5+ requests) and the refresh-request block that counts knowledge
   items. `kg` locates its script by walking up and documents its Python requirement.
10. **Copilot specifics:** `day`, `evidence`, `atlassian` and `kg` are now also project skills in this
    repo's `.github/skills/` (the Copilot CLI does not read `~/.claude/skills/`); `kg` added to
    `examples/skills-plugins/`; COPILOT_ADAPTATION §8 now lists the repository settings that close
    `/pr automerge` and Copilot code-review approvals; the working-day table in
    `examples/methodology/WORKFLOW.md` has a Copilot column.

## Not ported (on purpose)

- The `knowledge-capture` skill and its tool, and the ticket-card tool: internal, environment-bound. The
  `day` skill describes their steps generically and makes them optional.
- The decks (`presentation/`) are not rebuilt in this revision; the pending slide text is in
  [`../../presentation/_PENDING_DECK_UPDATE_2026-12-06.md`](../../presentation/_PENDING_DECK_UPDATE_2026-12-06.md).
