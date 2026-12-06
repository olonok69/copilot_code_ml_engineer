---
name: day
argument-hint: "start|end|status|baton"
description: >-
  Start-of-day and end-of-day routine for the shared record. Run `day start` before any
  work (pull the team's latest, then a briefing) and `day end` before stopping (publish
  today's writeups). Also: who synced recently, and moving the KG publisher role for travel.
---

# day — open and close the working day

Kit version: 2026-12-06.3 <!-- compared by step 2b; kept in the body because `version:` is not a documented Copilot frontmatter key (to re-verify) -->

> **Why this is a skill and not just a doc.** The rule "pull at the start, push at the end"
> sat in an operations doc for months and was not being followed on the publisher machine —
> nothing recorded a sync, so nothing could show the drift. Documentation cannot enforce a
> habit; a callable routine can. Read this for the **shape**, not the commands: every
> dangerous step answers a question first, and where the answer is ambiguous it **stops and
> asks**.

The shared record under `data/` is only as current as the last sync, and nothing else
prompts it. Two moments, packaged:

```
day start     # pull the team's latest, then a short orientation briefing
day end       # publish today's work, and flag the KG if the corpus moved
day status    # who pulled/pushed recently, across machines; who holds the KG baton
day baton     # hand the publisher role to another machine (travel, leave, handover)
```

Everything below runs on **macOS, Linux and WSL** — plain `bash`, no PowerShell.
Course copy of the scripts: `examples/methodology/s3-sync/` (start from
`config.env.example` — **never** ship a real `config.env`).

## Step 1 — find the sync folder and read this machine's role

The role decides what you are allowed to do. Read it **before** any bucket write.

```bash
S3=""
d="$PWD"
while [ "$d" != "/" ]; do
  if [ -f "$d/data/changes/s3-sync/data-pull.sh" ]; then S3="$d/data/changes/s3-sync"; break; fi
  d="$(dirname "$d")"
done
if [ -z "$S3" ]; then echo "No shared-record sync in this repo (open <your-repo> root)."; fi
sed -n '1,20p' "$S3/IDENTITY.md"
```

No `IDENTITY.md`, or it looks stale? Regenerate — it is what the agent reads to learn its
role, and a stale card once named an AWS profile that had been deleted:

```bash
(cd "$S3" && ./identity.sh --write)
```

If `S3` is empty, tell the user this repo has no shared record and STOP.

## Step 2 — `day start`

1. **⚠️ Check for unpublished local work FIRST.** With the overwrite guard v2 a pull no
   longer overwrites a file edited here: it keeps your copy when the bucket's is older, and
   stops with exit 6 when both sides changed it. The check still matters — unpublished work
   is invisible to teammates, and a file renamed locally is still re-created under its old
   name. (Before the guard, plain `aws s3 sync` replaced any file whose **size differed**,
   newer or not.)

   ```bash
   (cd "$S3" && ./data-push.sh --root changes)   # dry run — anything listed is local-only work
   ```

   `--root changes` limits the sweep to the only root that moves day to day (measured
   212s → 123s: a trim, not an order of magnitude). Fine for this check; use the full
   sweep when publishing.

   ⚠️ **Publisher holding an unpublished graph build** (`knowledge-graph/` rebuilt or its
   scripts edited, not yet pushed): `changes` is then NOT the only root that moved. Check both
   (`./data-push.sh --root changes --root knowledge-graph`) and, until the graph is published,
   pull with `./data-pull.sh --go --root changes`. A pull is a write too.

   Nothing listed → go on. Something listed → say what it is and offer to publish it
   first; do **not** pull past it without the user's explicit go-ahead.

2. **Pull.** Never `--delete`. The script now protects you, but you must READ what it says.

   ```bash
   (cd "$S3" && ./data-pull.sh --go)
   ```

   Before applying anything it dry-runs, runs the **overwrite guard** on every file it would
   replace, **snapshots** those files into `data/_prepull/<timestamp>/`, and lists them. It then
   downloads only the files it checked. What to act on:

   - **"keep <file> (edited here; the bucket copy is older)"** — your unpushed edit was kept,
     not reverted. Nothing to do; it goes up at day end.
   - **"⚠️ N existing local file(s) will be REPLACED"** — files you did not edit here, replaced
     by a teammate's newer copy (snapshot kept). Read the list to the user; no merge is needed.
     To undo the whole pull: `cp -a data/_prepull/<ts>/. data/`
   - **"same-size update the sync could not see"** — a teammate's edit that kept the byte size
     (the CLI never downloads those); fetched one by one, snapshot first.
   - ⛔ **Exit 6, "edited BOTH here and in the bucket"** — everything else was pulled; the named
     files were left as yours. Read them out, diff each against the bucket copy, fold theirs
     into yours, then mark it merged when you publish:
     `aws s3 cp "s3://$BUCKET/$PREFIX/<root>/<path>" - --profile "$PROFILE" | diff - <local>` →
     merge → `./data-push.sh --go --mark-merged <root>/<path>`. Never `--allow-clobber` unasked:
     on a pull it takes theirs wholesale (yours goes to the snapshot).
   - ⛔ **Exit 4, "the overwrite guard could not run"** — almost always an expired token:
     re-login (below) and run it again.
   - **Exit code 3, "CASE-COLLIDING FILES"** — two bucket objects differ only in
     capitalisation and map to one file on this machine. **Stop.** The pull would pick a
     winner at random. Delete the wrong-cased key in the bucket first; canonical casing for
     ticket docs is lowercase `tkt-NNNN.md` (placeholder pattern).

   Credential error? **Re-login before concluding anything** — an expired cached token
   looks exactly like a permissions problem: `aws sso logout && aws sso login`.

2b. **Is this machine's agent kit current?** The pull brings the canonical skills; it does not
   install them. Compare this skill's `Kit version:` line with the kit's:

   ```bash
   KIT="$(dirname "$S3")/ai-agent-methodology/agent-kit"
   echo "kit: $(cat "$KIT/VERSION.txt" 2>/dev/null)"
   R="$(git rev-parse --show-toplevel)"
   grep -m1 '^Kit version:' "$R/.github/skills/day/SKILL.md" 2>/dev/null   # project copy
   grep -m1 '^Kit version:' ~/.copilot/skills/day/SKILL.md 2>/dev/null     # personal copy
   ```

   Different (or no line) → tell the user to re-copy the kit's Copilot skills into
   `.github/skills/` (or `~/.copilot/skills/`). Never install it silently. If the pull rebuilt
   a shared client-name list (`.sanitise-names`), quote its `client-name list: N name(s)` line
   in the briefing; a warning there means names are missing.

3. **See who else has been active:** `(cd "$S3" && ./activity.sh)` — one row per machine:
   last pull, last push, and the last **tool** run (`atlassian`, `evidence`) with its exit
   code when non-zero. Tool adoption is measured from this ledger, not assumed.

3b. **Refresh the ticket status table** (seconds; ≤ 5 lines — paste them into the briefing). Optional: only if
   the project keeps a status table generated from the tracker + Git host.

   ```bash
   (cd "$(dirname "$S3")/tools" && uv run -q --with openpyxl python ticket_status/sync.py)
   ```

   Publisher: rewrites the status workbook and the `.md` made from it, from Jira (status, type, links) and GitHub
   (PR, merge date, first release). Contributor: same summary, **writes nothing** — a binary workbook with two
   writers is last-writer-wins. `skipped — workbook is open` → ask the user to close it and re-run.
   `CANARY FAILED` → nothing was written; read the run log before anything else.

3c. **Service failures in the last 24 h** (≈1 min; counts only, downloads nothing — paste the group lines into the
   briefing):

   ```bash
   T="$(dirname "$S3")/tools/evidence"
   (cd "$T" && uv run -q --with boto3 python evidence.py discover --env dev --since 24h --list; \
               uv run -q --with boto3 python evidence.py discover --env stg --since 24h --list)
   ```

   `--list` exists because the first live run found ~240 problem runs in 24 h on dev: a downloading discover would
   trip its own `--max-runs` guard every morning. Exit 2 → re-login first. Exit 6 → the bucket stopped keeping old
   versions: tell the user. To collect evidence for a group, use the **evidence** skill (`fetch --doc <id>`, or
   `discover --since 2h` without `--list`).

3d. **Ticket groups** (optional — only if the record keeps ticket cards). Every ticket belongs to
   a group (e.g. product / platform / methodology), taken from its ticket card's `group:`, else a
   `TICKET_GROUPS.tsv` table, else the repository of its PR. The knowledge graph reads it.

   ```bash
   TC="$(dirname "$S3")/tools/ticket_card/ticket_card.py"; C="$(dirname "$S3")"
   python3 "$TC" validate "$C" --table "$C/TICKET_GROUPS.tsv" | tail -1
   python3 "$TC" missing  "$C" --table "$C/TICKET_GROUPS.tsv" --status "$C/STATUS_Tickets.md"
   ```

   `FAIL` → run `validate` without `tail` and fix the named card or table line. `group missing: N`
   above 0 → ask the user each listed ticket's group; write it into the ticket's card (own
   tickets) or as a row in `TICKET_GROUPS.tsv`.

4. **Orient — history first, status second.** Newest `data/changes/_RESUME_*.md` (older days: `_PENDING_*.md`), then
   `data/changes/STATUS.md` for your area, then `git fetch --all --prune` and
   `git status -sb`. Use the **kg** skill for prior art before designing anything — never
   a grep of `data/changes/` as the first move.

5. **Publisher machines only** (`IDENTITY.md` says PUBLISHER): check the baton and the
   refresh queue.

   ```bash
   (cd "$S3" && ./publisher.sh status)
   bash data/knowledge-graph/kg_refresh.sh queue
   (cd "$S3" && ./delete.sh --check)            # deleted files that came back (report only)
   ```

   Report what is pending; do **not** start a refresh unasked — it is ~100 naming
   judgements and a full hour, and a half-named graph passes no gate.

5b. **Is a knowledge-graph refresh due?** Publisher only. Standing rule until a scheduled
   (nightly) refresh replaces it:

   ```bash
   KGQ="$(dirname "$S3")/../knowledge-graph/refresh_queue"
   echo "KG refresh requests: $(ls "$KGQ"/*.request 2>/dev/null | wc -l) · today: $(date +%A)"
   ```

   **Due** on the team's fixed weekday (we use Thursday — run it at day end) or when the queue
   holds **5 or more** requests (run it today). Due → say "KG refresh due: <weekday | N requests>"
   and propose a slot; the user picks the time, never start it unasked (~1 h). Not due → one
   line: "KG: N request(s), next refresh <weekday>." The refresh itself needs subagents — run
   `kg-refresh` from the CLI (`/fleet`) or from Claude Code, as the `kg-refresh` skill says.

6. **Brief the user in a few lines**, then stop. `day start` prepares the machine; it
   does not choose the work.

## Step 3 — `day end`

1. **Write the day down before publishing it**: the ticket doc under
   `data/changes/<ticket>/`, a `STATUS.md` row, any follow-up in `FOLLOWUPS.md`. Work with
   no written record is indistinguishable from work that never happened.

1b. **Capture today's durable knowledge.** The rule: agent memory holds only personal,
   in-flight state (Copilot Memory, `/chronicle` and VS Code `/memories` included). Anything
   someone else would be worse off not knowing — a lesson, a constraint, a design decision, a
   convention — goes into the shared record, once, as **one file per item** under
   `data/changes/knowledge/<owner>/`.

   a. Ask the user: *"What did today produce that someone else would be worse off not
      knowing?"* Draft candidate items from the day's work; the user confirms, edits or drops
      each one. **Zero items is a valid answer**; say so in the closing summary.
   b. **Memory sweep.** Anything durable you stored in agent memory today is promoted as an
      item, and the memory entry trimmed to a one-line pointer to the item file.
   c. Write each item as `<YYYY-MM-DD>-<slug>.md` in your own owner folder — **only ever edit
      your own**. Every item carries `domain:`, a list: `[product]` (how the system behaves),
      `[methodology]` (how we work), or both only when a reader of EACH would be worse off
      without it. Propose it per item; the user confirms it.
   d. **Client names.** Ask whether today met a name that is not yet in the shared
      sanitisation list; new names go one per line into a file named for today and this machine
      (never edit another machine's file).
   e. **Gates before the preview push:** if the record ships a knowledge-capture tool, run its
      `validate` and `names-check` on your folder. `BLOCKED` → rewrite the item by role ("a
      representative contract"), never by name.

2. **Preview, and read the file list.** This is the sanitisation moment — no keys, no
   secrets, nothing that should not enter the shared record.

   ```bash
   (cd "$S3" && ./data-push.sh)
   ```

   ⚠️ Watch for **fixture files** (`.docx`/`.pdf` under fixture / issue / sample dirs).
   An extractor run re-saves fixtures in place, and a re-saved fixture can keep its exact
   byte size while its hash changes. Do not push over the bucket's pristine copy — restore
   yours from the bucket instead.

3. **Publish.** Never `--delete`.

   ```bash
   (cd "$S3" && ./data-push.sh --go)
   ```

   A contributor push that reports it **skipped `knowledge-graph/`** is correct, not an
   error — only `refresh_queue/` goes up from a contributor machine.

   The overwrite guard v2 checks **every** file, not only the hub files:
   - **"stale … skipped"** — a teammate changed it since this machine last pulled and we did
     not touch it: our copy is old, so it is not uploaded. Correct; pull tomorrow as usual.
   - ⛔ **Exit 4 — "REFUSED"** — a file we edited was ALSO changed in the bucket since our last
     pull. `aws s3 sync` has no merge, so pushing would replace theirs. **Read the named files
     out to the user, diff each against the bucket copy, merge, then push with `--mark-merged`.**
     Do NOT pass `--allow-clobber` on your own initiative — it is for "the user has confirmed
     ours supersedes theirs", nothing less. Exit 4 with "the overwrite guard could not run" is
     an expired token: re-login and retry.

   ```bash
   (cd "$S3" && source ./config.env && \
     aws s3 cp "s3://$BUCKET/$PREFIX/changes/STATUS.md" - --profile "$PROFILE" | diff - ../STATUS.md)
   # after merging theirs into ours:
   (cd "$S3" && ./data-push.sh --go --mark-merged changes/STATUS.md)
   ```

   Measured 2026-09-18: a push four minutes after a colleague closed his day destroyed his
   entire `STATUS.md` section AND his activity ledger — and nothing on this machine looked
   wrong afterwards, so it went a full day unnoticed. The guard does not fire when our copy
   is byte-identical to the bucket's, so a file we just pulled is never a collision.

4. **Flag the graph if its inputs moved.** The graph reads ticket folders, the hub files, the
   main documents of topic folders **and knowledge items**. If today added or materially
   changed any of them — a knowledge item written in step 1b counts — file one request and
   push it:

   ```bash
   bash data/knowledge-graph/kg_refresh.sh request "<what changed, and why it matters>"
   (cd "$S3" && ./data-push.sh --go)
   ```

   One file per request, so two people never overwrite each other. Contributors never refresh.

4b. **Publisher only — is the refresh due today?** (as in `day start` step 5b). Due → ask the
   user: *"Run the KG refresh now (~1 h)?"* Yes → the `kg-refresh` skill; after its checks pass,
   `kg_refresh.sh queue --clear`, then push **all roots** (`knowledge-graph/` included). No →
   write "KG refresh overdue: <reason>" into the resume file so tomorrow's `day start` raises it.

5. **Confirm it landed:** `(cd "$S3" && ./activity.sh)` — this machine's push should read
   minutes old.

## `day status`

```bash
(cd "$S3" && ./activity.sh)          # last pull/push per machine
(cd "$S3" && ./activity.sh --log)    # full event stream
(cd "$S3" && ./publisher.sh status)  # who may rebuild and publish the KG
```

⚠️ It reports what was **recorded**. A machine that has never run the instrumented scripts
shows nothing; absence of a record is not evidence of no activity.

## `day baton` — moving the publisher role

One machine publishes the knowledge graph, because `aws s3 sync` is last-writer-wins with
no merge: two publishers silently destroy each other's hand-authored community names. The
baton is an advisory lock kept **in the bucket**, so either machine can check it.

```bash
(cd "$S3" && ./publisher.sh status)
(cd "$S3" && ./publisher.sh release)            # outgoing machine, FIRST
(cd "$S3" && ./publisher.sh claim "why")        # incoming machine, SECOND
```

The receiving machine must also set `MACHINE_ROLE="publisher"` in `config.env` and re-run
`./identity.sh --write`, or its agent keeps reading CONTRIBUTOR and declines the work it
now owns. `claim --force` overrides a held baton — confirm with the user every time.

## Rules that hold in every branch

- **Never `--delete`.** Publisher-only, deliberate, and only right after a fresh pull.
- **Deleting from the shared store** is `./delete.sh` (publisher), never `aws s3 rm` or `--delete` —
  otherwise the other machines upload it again on their next push.
- **Never push `knowledge-graph/` from a contributor.** The tool enforces it; do not work
  around it.
- **Re-login before diagnosing an access error** — the error describes your cached token.
- **The human owns outward actions.** This skill syncs the shared record; it does not push
  branches, open PRs, deploy, or message anyone.

---

## Invocation per surface (GitHub Copilot)

CLI and VS Code only. **Not for the cloud agent**: it needs `~/.aws`, the local `config.env` and a persistent machine identity, none of which exist in its ephemeral sandbox.

- **Copilot CLI:** type `/day` or let the agent pick it from the `description`. Manage with `/skills` or `copilot skill list|add|remove`.
- **VS Code (Copilot or Local harness):** `/day` in chat; manage in **Chat: Open Customizations**.
- **Copilot cloud agent / code review:** automatic selection only (by `description`).
- ⚠️ The Copilot CLI does **not** read `~/.claude/skills/` (VS Code does). A personal copy goes in `~/.copilot/skills/day/` (or `~/.agents/skills/`), or register the folder with `copilot skill add <dir>` / `COPILOT_SKILLS_DIRS`. Project copy: `.github/skills/day/SKILL.md`.
- Frontmatter is Copilot-valid: `name` equals the folder name (lowercase-hyphen — VS Code silently drops a mismatch), `description` ≤ 1024 characters, no `trigger:` key.

Optional enforcement (CLI, new interactive sessions only): a `sessionStart` hook of type `prompt` — `{"type":"prompt","prompt":"/day start"}` — runs the routine automatically. With the CLI sandbox on, the S3 endpoints and `~/.aws` must be reachable (path grants UNVERIFIED — check `/sandbox policy`).
