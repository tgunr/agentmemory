---
type: CommandRun
title: Remote test execution failed
description: Running tagged tests on remote server via SSH
resource: agentmemory://observation/obs_mx9iqg4o_49b5367a2e2f
tags: ["CLI argument mismatch", "argparse error", "remote test execution", "integration testing", "commandrun"]
timestamp: 2026-12-04T21:51:29.832928+00:00
source: agentmemory
session_id: 20261204_154937_0baf33
importance: 7
confidence: 1
---
# Summary

The remote test suite execution failed because the test script test_tagged.py attempts to pass a --review-file argument to render_panels.py, which does not recognize this argument. This indicates a mismatch between the test requirements and the CLI implementation of the rendering script.

## Facts
- Command: tar and ssh used to transfer and run tests on 10.1.2.1
- Tests failed: test_actual_tag_and_known_reason, test_bad_tag_aborts_before_publication, test_gray_and_exclude_and_tag_removal_on_reuse, test_missing_or_invalid_review_keeps_real_badge, test_stale_unknown_and_untagged_records_never_leak
- Root cause: render_panels.py error: unrecognized arguments: --review-file
- The script render_panels.py is missing the --review-file argument in its argparse configuration

## Concepts
- CLI argument mismatch
- argparse error
- remote test execution
- integration testing

## Files
- `render_panels.py`
- `test_tagged.py`

_Importance: 7 · Confidence: 1_
