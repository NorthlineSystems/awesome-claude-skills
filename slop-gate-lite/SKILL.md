---
name: slop-gate-lite
description: Run deterministic local checks on a git diff for undeclared imports, debug leftovers, truncation stubs, and oversized changes before committing.
---

# Slop Gate Lite

Run four offline, deterministic pre-merge checks on a git diff before committing or opening a pull request. Built for repositories where Claude Code, Cursor, Codex, or other coding agents generate changes.

- **Repository:** https://github.com/NorthlineSystems/slop-gate-lite
- **Browser demo (no upload):** https://northlinesystems.pages.dev/slop-gate-demo
- **Runtime:** Python 3.8+, standard library only, zero external dependencies, read-only, no network calls.

## When to Use This Skill

- Before committing or pushing code written or edited by an AI coding agent.
- As a pre-commit hook or CI step to catch hallucinated package imports (slopsquatting risk) and silently truncated files.
- When reviewing a large agent-generated diff and you want deterministic findings before manual review.

## What This Skill Does

Runs four read-only checks over added lines in a git diff (Python and JavaScript/TypeScript):

1. **SG01 — Hallucinated / undeclared imports (FAIL):** Flags imports that are not in the standard library, not a local module, and not declared in `package.json`, `requirements.txt`, or `pyproject.toml`.
2. **SG02 — Debug leftovers (FAIL / WARN):** Flags `debugger`, `breakpoint()`, and `pdb` as FAIL, and `console.log` / `print()` as WARN.
3. **SG03 — Placeholder & truncation slop (FAIL / WARN):** Flags truncation comments (such as `// ... rest of the code unchanged`), new TODOs, and stub implementations.
4. **SG05 — Oversized diffs (WARN / FAIL):** Flags changes whose line or file count exceeds configurable review thresholds (defaults: 400 changed lines, 15 files).

Exit codes: `0` (no FAIL findings), `1` (at least one FAIL), `2` (usage error), `3` (no changed lines to check).

**Scope note:** Slop Gate Lite is static analysis and never issues a merge approval. It does not check test changes (such as removed assertions or `.only`); review test edits directly.

## How to Use

### Basic Usage

Clone the repository once and run `slopgate_lite.py` against your project:

```bash
git clone https://github.com/NorthlineSystems/slop-gate-lite.git
cd your-project
python3 /path/to/slop-gate-lite/scripts/slopgate_lite.py .            # working tree vs HEAD
python3 /path/to/slop-gate-lite/scripts/slopgate_lite.py . --staged   # staged changes only
```

### Advanced Usage

Check against a base branch, pipe a diff from stdin, or wire it into a pre-commit hook:

```bash
python3 /path/to/slop-gate-lite/scripts/slopgate_lite.py . --base main
git diff main | python3 /path/to/slop-gate-lite/scripts/slopgate_lite.py . --diff -
```

Pre-commit hook:

```bash
printf '#!/bin/sh\npython3 /path/to/slop-gate-lite/scripts/slopgate_lite.py . --staged\n' > .git/hooks/pre-commit && chmod +x .git/hooks/pre-commit
```

## Example

**User**: "Before committing my staged changes, run slopgate_lite.py and fix any FAIL findings."

**Output**:
```text
$ python3 scripts/slopgate_lite.py . --diff change.diff
Result: 1 problem to fix in 4 completed Lite checks.
Counts: checks PASS 3 · WARN 0 · FAIL 1 · SKIPPED 0 · not in Lite 8   findings: FAIL 1 · WARN 0 · INFO 0   files: 1   +6 / -0 lines

[FAIL] SG01 Hallucinated / undeclared imports - 1 finding(s)
    FAIL src/server.js:2  Package 'dayjs' is imported but not declared in any package.json
```

**Credit:** Maintained by [Northline Systems](https://github.com/NorthlineSystems/slop-gate-lite).

## Tips

- An undeclared import is not proof that a package was invented — it may be a missing install step or a monorepo alias. Always verify package names on npm or PyPI before installing.
- Use `--staged` in pre-commit hooks so untracked scratch files do not trigger false positives.
- Test the same four rules on any diff in the browser with zero setup at https://northlinesystems.pages.dev/slop-gate-demo.

## Common Use Cases

- Catching hallucinated npm or PyPI package imports before running `npm install` or `pip install`.
- Blocking agent-introduced truncation comments (`// ... rest of the code unchanged`) that silently delete existing logic.
- Enforcing diff-size limits and stripping `breakpoint()` / `debugger` statements before opening a PR.
