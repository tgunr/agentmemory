---
type: CommandRun
title: test_runner rerun duplicate-lead tests fail
description: Python unittest suite for runner module in kanban workspace t_8742a3cd
resource: agentmemory://observation/obs_mxw312mz_90bb69ab232e
tags: ["Python unittest", "test discovery", "duplicate lead detection", "rerun idempotency", "CLI report generation", "commandrun"]
timestamp: 2026-12-20T16:50:33.755193+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 5
confidence: 1
---
# Summary

Most runner tests pass, but two rerun tests fail because duplicate detection reports zero duplicates on rerun. This indicates the rerun/report deduplication logic is not counting existing leads, so rerun behavior is still broken.

## Facts
- Ran `python3 -m unittest discover -s tests -p 'test_runner.py' -v` from `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base` with output piped through `tail -80`; 12 tests ran in 7.324s with 2 failures.
- `test_cli_once_produces_report_and_rerun_adds_no_leads` failed at `tests/test_runner.py:332` because `payload["summary"]["items_duplicate"]` was 0 and expected greater than 0.
- `test_rerun_does_not_duplicate_leads` failed at `tests/test_runner.py:186` because `second.summary.leads_duplicate` was 0 and expected greater than or equal to 1.
- The command included `cd .../base && python3 ... 2>&1 | tail -80`; the reported exit_code 0 is tail's status, not unittest's, so the true exit code needs a rerun without the pipe.

## Concepts
- Python unittest
- test discovery
- duplicate lead detection
- rerun idempotency
- CLI report generation

## Files
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/tests/test_runner.py`

_Importance: 5 · Confidence: 1_
