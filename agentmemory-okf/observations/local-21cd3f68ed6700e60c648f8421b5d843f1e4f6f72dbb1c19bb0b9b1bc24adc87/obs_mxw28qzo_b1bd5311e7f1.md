---
type: CommandRun
title: Unit test suite failed with multiple assertion errors
description: Ran full tests in t_a432cdc0; exit 1 with truncated output
resource: agentmemory://observation/obs_mxw28qzo_b1bd5311e7f1
tags: ["Python unittest", "unittest discovery", "HTML link extraction", "CLI error handling", "keyword filtering", "BrokenPipeError", "local HTTP test server", "test assertions", "commandrun"]
timestamp: 2026-12-20T16:28:32.292427+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 6
confidence: 1
---
# Summary

The full unittest suite ran in workspace `/home/davec/.hermes/kanban/workspaces/t_a432cdc0` but exited with code 1. It exposed at least three concrete failures around empty HTML link extraction, missing `404` in CLI failure output, and blank include keywords not being ignored, plus a test-server broken pipe. The captured log is truncated, so remaining failures need a fuller test run or inspection before fixing.

## Facts
- Command was `cd /home/davec/.hermes/kanban/workspaces/t_a432cdc0 && python3 -m unittest discover -s tests 2>&1` with timeout 300s.
- Execution completed in 12349 ms and exited with code 1; the unittest summary showed multiple failure/error markers and the captured output was truncated.
- `test_html_extract.ListingPageTests.test_best_link_first` failed at `tests/test_html_extract.py:42` with `IndexError: list index out of range` while evaluating `self.links[0]` and `self.links[-1]`, indicating the links list was empty.
- `test_cli.CliTests.test_every_source_failing_exits_1` failed at `tests/test_cli.py:117`: stderr contained `\n1 of 1 source(s) failed; others were unaffected.\n` but did not contain the expected `404`.
- `test_filters.MatchTests.test_blank_keywords_ignored` failed at `tests/test_filters.py:56`: `match_text("x", include=["", "  "]).keep` was False, but the test expected True.
- A test HTTP server in `tests/support.py:62` raised `BrokenPipeError: [Errno 32] Broken pipe` while writing to `wfile` for a request from `127.0.0.1:60820`.
- Output was truncated after a further failure mentioned as `test_item_list_li...`, so additional failures may exist and were not captured.

## Concepts
- Python unittest
- unittest discovery
- HTML link extraction
- CLI error handling
- keyword filtering
- BrokenPipeError
- local HTTP test server
- test assertions

## Files
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/tests/test_html_extract.py`
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/tests/test_cli.py`
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/tests/test_filters.py`
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/tests/support.py`

_Importance: 6 · Confidence: 1_
