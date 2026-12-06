# Pending deck update — methodology revision 2026-12-06.3

The deck was **not rebuilt** for this revision. The build is `presentation/build_pptx_copilot.py`
(one `s_*()` function per slide, 42 slides, the count is deliberate). Every change below is an
in-place text edit inside an existing slide: **no slide is added or removed.** After editing, rebuild
with `uv run --with python-pptx --with pillow python presentation/build_pptx_copilot.py` and check
the output still says `(42 slides)` and that no text overflows its panel (the rows are fixed-height).

The deck is English only; there are no Spanish-keyed translation lines in this volume's build. The
Spanish speaker guide (`GUIA_PRESENTACION.md`) and the English one (`no_subir/SPEAKER_GUIDE.md`) are
keyed by slide number — the matching notes are listed per slide.

What changed and why: [`../docs/ai-agents-code-methodology/METHODOLOGY_REVISION.md`](../docs/ai-agents-code-methodology/METHODOLOGY_REVISION.md).

---

## Slide 26 — `s_flow` — "The real 11-stage flow" (§12)

| Row | Current text | New text |
|---|---|---|
| 6 | `Implement: TDD RED → GREEN, minimal` | `Implement: RED → GREEN; RED is frozen (integrity gate)` |
| 11 | `Bot review + persist lessons` | `Bot review + persist: knowledge items, KG request` |

Speaker guides, slide 26: add one sentence — "Once a test is RED it is frozen: the agent that wrote the
fix may not weaken its own test; a gate checks the diff and only the human approves a weakening."
(Spanish: "Cuando un test está en RED queda congelado: el agente que escribe el arreglo no puede
debilitar su propio test; una puerta revisa el diff y solo la persona aprueba un debilitamiento.")

## Slide 27 — `s_gate` — "The outbound gate is FIVE checks" (§12)

| Element | Current text | New text |
|---|---|---|
| Row `0 · Instrument` detail | `Run every _diag_/_sweep_ against a KNOWN-ANSWER case first; record it` | `KNOWN-ANSWER case first — and canary the NEGATIVE: prove "nothing found" can change` |
| Bottom line, red part | `Five ways a green gate proves nothing: ` | unchanged |
| Bottom line, muted part | `a broken instrument · a total that matches · a gate that couldn't fail · a canary that never applied the real perturbation · a structural check read as a semantic one.` | `a broken instrument · a total that matches · a gate that couldn't fail · a canary that never applied the real perturbation · a test the author quietly weakened.` |
| Quote | `Same gate as in Claude Code and Cursor — only the agent running it changes.` | `An instrument that cannot report a problem looks exactly like one reporting there is none.` |

Speaker guides, slide 27: introduce "the failure that looks like success" (README section of the same
name) in two sentences; cite the 0/20 vs 20/20 boundary-generator figure to the article's author, not
to any vendor.

## Slide 32 — `s_holes` — "New holes — and how merge stays human" (§14)

| Row | Current detail | New detail |
|---|---|---|
| `CLI /pr create \| auto \| automerge` | `First-party commands that can merge; hook coverage UNVERIFIED → instructions + test` | `Can merge; close it in settings: auto-merge off + required human review` |
| `Code review can APPROVE (preview)` | `Counts toward required approvals; off by default — keep it off` | `Keep it off; ruleset counts human approvals only` |

Speaker guides, slide 32: point to COPILOT_ADAPTATION §8, table "Closing both holes".

## Slide 33 — `s_ops` — "From transporting (tarball) to sharing (S3)" (§15)

| Card | Current bullet | New bullet |
|---|---|---|
| B · Day to day | `Dry-run by default; guard BOTH directions` | `Dry-run; guard v2: pull keeps your edits (exit 6), push refuses (exit 4)` |
| Agent-specific | `day skill = start/end routine; optional sessionStart prompt hook runs /day start (CLI)` | `day skill: start/end, kit check, knowledge items at day end; sessionStart hook can run it (CLI)` |

Quote unchanged. Speaker guides, slide 33: "A pull is a write too" — the guard keeps a local edit and
reports a both-sides edit; `--mark-merged` records the hand merge.

## Slide 37 — `s_kg_usage` — "Using it from Copilot" (§16c)

| Card | Current bullet | New bullet |
|---|---|---|
| kg / kg-refresh under Copilot, bullet 1 | `Skills in .github/skills/ (repo) or ~/.copilot/skills/ — the CLI won't find ~/.claude/skills` | `This repo ships day, kg, evidence, atlassian in .github/skills/ — the CLI won't read ~/.claude/skills` |
| Where it hooks in, bullet 3 | `Points to WHAT to read; doesn't replace reading` | `Corpus = records + knowledge items (with a domain); says WHAT to read` |

## Slide 41 — `s_equiv` — "Claude Code → Cursor → Copilot" (appendix)

No change. The grid has no test-first row, and adding a row would push it past the slide's bottom
edge (10 rows at 0.4 in already fill it). The integrity gate is covered on slides 26 and 27.

## Not changed

Slides 1–25 (Session 1, the tool) and 38–40 (field test 2026-10-28: a dated report, kept as it was) are
unaffected by this revision. The graph figures on slide 36 are a dated measurement and are not touched.
