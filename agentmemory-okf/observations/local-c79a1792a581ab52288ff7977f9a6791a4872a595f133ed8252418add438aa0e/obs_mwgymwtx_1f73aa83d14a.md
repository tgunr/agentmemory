---
type: CommandRun
title: Repo check log shows 5 failed checks: no-tmp, install-root, profile-archives, ruff, health
description: Grepping /tmp/check.log for check headers and failure markers in hermes-agent
resource: agentmemory://observation/obs_mwgymwtx_1f73aa83d14a
tags: ["repo check script", "no-tmp literal lint", "scratch dir abstraction", "install-root guard", "ruff lint failures", "profile archives check", "pipe masking exit codes", "commandrun"]
timestamp: 2026-11-14T22:11:19.600579+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 5
confidence: 1
---
# Summary

Inspecting the saved check log revealed that the repo-wide check script reports 19 checks with 5 failures: no-tmp, install-root, profile-archives, ruff, and health. The no-tmp failure alone flags 561 literal /tmp paths, which should instead route through hermes_constants.get_scratch_dir() or $TMPDIR/tempfile, with explicit `no-tmp: ok` annotations for deliberate cases. The piped exit code 0 is misleading and comes from head rather than the check script itself.

## Facts
- Command run from /Users/davec/.hermes/hermes-agent: grep -n for '^[check]', '^== ', '^FAIL', '✗', and keywords no-tmp/install-root/profile-archives/ruff piped to head -40
- scripts/check summary line: "19 checks, FAILED: no-tmp, install-root, profile-archives, ruff, health" (line 938)
- no-tmp check failed (line 12): 561 literal /tmp paths flagged (line 575)
- Fix guidance from no-tmp: resolve scratch space via hermes_constants.get_scratch_dir() or $TMPDIR/tempfile; mark deliberate lines with `no-tmp: ok — <why>` (same line or line above); see scripts/check_no_tmp_literals.py
- install-root check failed (line 577), reporting "new install-root sites:" (line 578)
- profile-archives check failed (line 583); ruff check failed (line 592)
- Exit code 0 is from head, not the check run; the hook hints the run should be treated as FAILED

## Concepts
- repo check script
- no-tmp literal lint
- scratch dir abstraction
- install-root guard
- ruff lint failures
- profile archives check
- pipe masking exit codes

## Files
- `/Users/davec/.hermes/hermes-agent/scripts/check`
- `/Users/davec/.hermes/hermes-agent/scripts/check_no_tmp_literals.py`
- `/tmp/check.log`

_Importance: 5 · Confidence: 1_
