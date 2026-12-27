---
type: task
title: Removed sandbox restriction end-to-end across imgtagplus
description: kanban_complete task t_9a0b8774, run 55; 51/51 tests pass on Python 3.13
resource: agentmemory://observation/obs_mupvhav5_783843c8cd95
tags: ["sandbox restriction removal", "server.py browse_directory Path.home() default", "CLI argparse flag removal", "TUI single start action", "frontend sandbox-warning banner removal", "PermissionError to 403 mapping", "task"]
timestamp: 2026-10-01T18:33:29.914399+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 8
confidence: 1
---
# Summary

The sandbox restriction was removed end-to-end from the imgtagplus codebase. Server-side sandbox enforcement (FFSA_ENABLED, SANDBOX_ROOT, _assert_sandbox) was eliminated, browse now defaults to Path.home() while keeping the "sandbox": False frontend contract, and the CLI/TUI persisted server-mode layer and frontend sandbox-warning banner were removed. All docs and tests were updated accordingly, with the full pytest suite passing 51/51 on Python 3.13.

## Facts
- server.py: deleted FFSA_ENABLED, SANDBOX_ROOT, _assert_sandbox and 4 call sites; browse_directory defaults to Path.home(), keeps "sandbox": False contract and ".." parent row; PermissionError maps to 403 "Permission denied reading directory"
- cli.py: deleted STATE_FILE, _normalize/_load/_save/_clear_server_config; de-parameterized start/restart_server_daemon; removed IMGTAGPLUS_FFSA/IMGTAGPLUS_SANDBOX_DIR env injection; removed --ffsa/--sandbox/--sandbox-dir argparse flags; menu [2] hidden from display but dispatch keeps choice '2' → start_server_daemon; removed unused json import
- tui.py: collapsed to single action_start_server/_do_start_server; bindings '1'/'2' both start; btn-action-2 deleted; status/notify de-moded
- main.js: removed sandboxWarning ref and data.sandbox conditional; index.html: removed sandbox-warning banner div
- Docs rewritten: README.md, SPEC.md, CONTRIBUTING.md, docs/API.md, docs/ARCHITECTURE.md, docs/OPERATIONS.md describe unrestricted access
- Tests: test_cli.py and test_server_browse.py rewritten for new contract; test_server_tagging.py and test_server_images.py de-sandboxed using work_dir fixture; 403-outside-sandbox tests deleted; full suite passes 51/51
- Residual 'sandbox' hits intentional: browse "sandbox": False contract, its test assertion, negative env assertion in test_cli.py, historical CHANGELOG entry; build/ and imgtagplus.egg-info/ left untouched

## Concepts
- sandbox restriction removal
- server.py browse_directory Path.home() default
- CLI argparse flag removal
- TUI single start action
- frontend sandbox-warning banner removal
- PermissionError to 403 mapping

## Files
- `imgtagplus/server.py`
- `imgtagplus/cli.py`
- `imgtagplus/tui.py`
- `imgtagplus/static/main.js`
- `imgtagplus/static/index.html`
- `tests/test_cli.py`
- `tests/test_server_browse.py`
- `tests/test_server_tagging.py`
- `tests/test_server_images.py`
- `README.md`
- `SPEC.md`
- `CONTRIBUTING.md`
- `docs/API.md`
- `docs/ARCHITECTURE.md`
- `docs/OPERATIONS.md`

_Importance: 8 · Confidence: 1_
