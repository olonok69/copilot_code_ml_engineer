---
name: kg
argument-hint: "<ticket-or-topic> | <A> <B> | find <substring>"
description: >-
  History-first ticket knowledge-graph lookup. Use at session start or whenever
  orienting on a bug/area — before grepping data/changes/. Surfaces related
  prior tickets and danger zones from the graphify-built index (or STATUS fallback).
---

# kg — ticket knowledge graph query

## When to use

- Stage **1 Orient** of the methodology.
- User mentions a ticket id, symptom area, extractor, or “have we seen this before?”.
- Before broad reads under `data/changes/`.

## Procedure

1. **Locate the script** — walk up from the current folder (works when the session was opened in a
   subfolder). Course copy: `docs/knowledge-graph/`; in a project it usually lives under the gitignored
   `data/knowledge-graph/`.

```bash
KG=""; d="$PWD"
while [ "$d" != "/" ]; do
  for c in data/knowledge-graph docs/knowledge-graph; do
    if [ -f "$d/$c/kg_query.sh" ]; then KG="$d/$c"; break 2; fi
  done
  d="$(dirname "$d")"
done
[ -n "$KG" ] || echo "No knowledge graph in this repo (kg_query.sh not found) - use the fallback."
```

2. **Run the query:**

```bash
bash "$KG/kg_query.sh" "<ticket-or-topic>"     # neighbours (explain)
bash "$KG/kg_query.sh" "<A>" "<B>"            # shortest path between two tickets/topics
bash "$KG/kg_query.sh" find <substring>       # discover exact node names
```

   Tokens are fuzzy-matched. Wrong node → `find` for the exact id, then re-query. It needs a Python 3.10+
   that can `import graphify` (the script tries the interpreter pinned in `$KG/graphify-out/.graphify_python`
   first); without it the script says *"graphify package not importable"* and `find` still works. Never a bare
   `pip install` into the system Python — use a venv. On Windows PowerShell run the same script via `bash`/`wsl`.

3. Read **only** the files/nodes the query says to read (related tickets + sharp-edge / danger zone).
4. Also check live state: `git branch -a`, `gh pr list` (read-only — status-first).
5. Summarize for the human: prior art, locked invariants, suggested base branch — **do not start coding**.

Graph missing or stale: pull first (`day start`). Still stale → file a refresh request
(`bash "$KG/kg_refresh.sh" request "<why>"`) and push it. Only the **publisher** machine runs `kg-refresh`.

## Fallback (no graph)

If query tools/artifacts are missing:

1. Search `data/changes/STATUS.md` for the topic / symptom terms.
2. Open the newest matching `data/changes/<id>/<id>.md`.
3. Skim `data/changes/SHARP_EDGES.md`.
4. Use `git log --oneline -- <paths>` for file-overlap history.

State clearly that you used the fallback.

## Output format

```text
KG / history-first
- Query: …
- Related tickets: …
- Danger zones / sharp edges: …
- Live status (branch/PRs): …
- What to read next: …
- Recommendation: (base / constraints / whether to proceed to triage)
```

## Notes

- Freshness: the graph is only as current as the last refresh. A task filed this week may not be a node
  yet — say so if a lookup for a recent ticket comes up empty.
- Confidentiality: node labels can carry customer names → keep the graph under the gitignored `data/`, and
  never paste raw node labels into a PR or a public doc.
- Related: `kg-refresh` (rebuild — publisher only, needs subagents); CodeGraph is the analog for *code*.

---

## Invocation per surface (GitHub Copilot)

All surfaces that can run `bash` + Python (CLI, VS Code, cloud agent if the graph is committed — it usually is not, because it lives under gitignored `data/`).

- **Copilot CLI:** type `/kg` or let the agent pick it from the `description`. Manage with `/skills` or `copilot skill list|add|remove`.
- **VS Code (Copilot or Local harness):** `/kg` in chat; manage in **Chat: Open Customizations**.
- **Copilot cloud agent / code review:** automatic selection only (by `description`).
- ⚠️ The Copilot CLI does **not** read `~/.claude/skills/` (VS Code does). A personal copy goes in `~/.copilot/skills/kg/` (or `~/.agents/skills/`), or register the folder with `copilot skill add <dir>` / `COPILOT_SKILLS_DIRS`. Project copy: `.github/skills/kg/SKILL.md`.
- Frontmatter is Copilot-valid: `name` equals the folder name (lowercase-hyphen — VS Code silently drops a mismatch), `description` ≤ 1024 characters, no `trigger:` key.

Deterministic, no LLM at query time: a direct port of the Claude Code / Cursor skill.
