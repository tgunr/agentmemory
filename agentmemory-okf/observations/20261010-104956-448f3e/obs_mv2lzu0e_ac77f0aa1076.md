---
type: CommandRun
title: Investigated shallow clone forward-only checkout fix in commit dce1e9b3
description: grep on test file and git show stat for hermes_cli source_releases fix
resource: agentmemory://observation/obs_mv2lzu0e_ac77f0aa1076
tags: ["shallow clone", "git merge-base --is-ancestor", "forward-only stable checkout", "_head_containing", "hermes_cli/source_releases.py", "commandrun"]
timestamp: 2026-10-10T16:28:58.665987+00:00
source: agentmemory
session_id: 20261010_104956_448f3e
importance: 7
confidence: 1
---
# Summary

Inspected the test file and commit dce1e9b37581 to understand a fix where shallow or offline checkouts ahead of a stable release were incorrectly moved back to it. The root cause was _head_containing interpreting merge-base --is-ancestor exit 1 as proof HEAD lacks the release, which is unreliable in shallow clones. The fix makes unknown history preserve HEAD instead of rolling back.

## Facts
- Command ran: grep for forward_only/_head_containing/_resolve_stable/resolve_source_target/import in tests/hermes_cli/test_stable_forward_only_shallow.py, then git show dce1e9b37581 --stat
- Test file imports: subprocess, pytest, source_check and source_releases from hermes_cli
- Test asserts _head_containing([\"git\"], clone, shas[0], \"o/r\") returns shas[2], None, or shas[0] in various cases
- Commit dce1e9b37581 by Teknium, dated 2026-10-09: \"fix(update): a shallow or offline checkout ahead of the release is never moved back to it\"
- Bug: _head_containing treated merge-base --is-ancestor exit 1 as proof HEAD lacks release; in shallow clones that exit is only a guess at the history boundary
- Fix: only proof (exit 1 on full history, or GitHub saying behind/diverged) moves checkout; unknown history keeps HEAD
- Changed files: hermes_cli/source_releases.py (16 insertions, 5 deletions) and tests/hermes_cli/test_stable_forward_only_shallow.py (51 insertions)

## Concepts
- shallow clone
- git merge-base --is-ancestor
- forward-only stable checkout
- _head_containing
- hermes_cli/source_releases.py

## Files
- `tests/hermes_cli/test_stable_forward_only_shallow.py`
- `hermes_cli/source_releases.py`

_Importance: 7 · Confidence: 1_
