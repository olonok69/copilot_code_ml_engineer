# Test-integrity gate — usage and wiring

`test_integrity_gate.py` (stdlib only, Python 3.12) compares test files between the RED
commit and the working tree or index and fails when a test was weakened: an assert /
`self.assert*` / `pytest.raises` removed, an assert's literal changed, a skip/skipif/xfail
added, or a `def test_*` deleted. Exit 0 clean, 1 findings, 2 usage or git error (fails
closed). Its own tests: `uv run -q --with pytest pytest scripts/test_test_integrity_gate.py -q`.

```bash
# against the RED commit you recorded in the ticket doc
python3 scripts/test_integrity_gate.py --base <red-sha>
# what you are about to commit, against the branch point
python3 scripts/test_integrity_gate.py --staged          # base = merge-base HEAD origin/development
```

A weakening the human has agreed to goes in `.test-integrity-allow` at the repo root, one per
line, with the reason (the file is committed, so the approval is reviewable in the PR):

```text
tests/test_end.py::test_letter_end_found  marker list changed by agreement; expected 4 not 3
```

or, for one run, `--allow tests/test_end.py::test_letter_end_found:<reason>`. Approved items
print `approved: <reason>` and do not fail. An entry without a reason is an error (exit 2).

## Pre-commit hook (snippet — add to the repo's `.pre-commit-config.yaml` via a PR)

In this volume the script ships under `docs/ai-agents-code-methodology/scripts/`; copy it into the
target repo (e.g. `tools/test_integrity_gate.py`) by PR, then add the hook below.

```yaml
  - repo: local
    hooks:
      - id: test-integrity
        name: test integrity (no weakened tests since branch point)
        entry: python3 tools/test_integrity_gate.py --staged
        language: system
        pass_filenames: false
        files: '(^tests/.*\.py$|(^|/)test_[^/]*\.py$|_test\.py$)'
```

The default base is the merge-base with `origin/development`; pass `--base` if your integration
branch has another name. In CI that branch needs to be fetched (`fetch-depth: 0` or an explicit
fetch); without it the gate exits 2, which is the intended fail-closed behaviour.

## Note for GitHub Copilot sessions (CLI, VS Code agent, cloud agent)

Once a test is confirmed RED, record the RED commit sha in the task doc and run the gate
with `--base <red-sha>` before claiming GREEN. A finding is not something to work around:
restore the test, or stop and ask the human. Only the human adds an allow-list line, and the
session says out loud which test is being weakened and why before it is added. Never edit
`.test-integrity-allow` on the agent's own initiative. The cloud agent has no human in the
loop mid-run, so for it the pre-commit hook (or a CI job running the gate) is the enforcement,
not the instruction.
