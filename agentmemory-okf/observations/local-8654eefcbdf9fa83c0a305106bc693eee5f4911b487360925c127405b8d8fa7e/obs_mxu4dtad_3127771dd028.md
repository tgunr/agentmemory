---
type: CommandRun
title: Searched RK_ env vars and helper run() implementation
description: Explored reminders-kanban plugin to map configuration constants and helper IPC behavior
resource: agentmemory://observation/obs_mxu4dtad_3127771dd028
tags: ["helper IPC", "subprocess timeout handling", "atomic response file", "macOS open command", "environment configuration", "commandrun"]
timestamp: 2026-12-19T07:52:55.429457+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

An exploratory terminal command in the reminders-kanban plugin enumerated RK_* environment variables and inspected the helper's run() function. The key finding is that helper operations communicate via request/response JSON files in a temp dir, and timed-out writes require reconciliation with a fresh read before retrying. This informs how the agent should safely invoke or retry helper operations that modify data.

## Facts
- Repo is reminders-kanban at /home/davec/.hermes/plugins/reminders-kanban; grep found RK_* config constants: RK_ARCHIVE_PASSPHRASE (helper_setup.py:200), RK_SIGNING_IDENTITY (helper_setup.py:96), RK_MACOS_TARGET (helper.py:118), RK_COMPILE_ONLY (helper.py:160), RK_TAILSCALE_CLI (links/setup.py:142), RK_TEST_LIST_WAIT and RK_TEST_LIST_OWNER (test_lists.py:85-86).
- helper.py line 248 defines run(op: str, timeout: float = 60, **fields: Any) -> Any, which runs one helper op and returns its result or raises HelperError.
- Docstring states a timeout raises HelperError("uncertain", ...) because the helper may have saved; callers that write must reconcile against a fresh read before retrying.
- run() imports MESSAGES and prerequisite from helper_setup; if prerequisite() returns a status it raises HelperError(status, MESSAGES[status]).
- run() creates a temp dir via tempfile.mkdtemp(prefix=FOLDER_PREFIX), writes request.json containing {"op": op, **fields}, and the helper writes response.json atomically.
- Comment explains open -W is deliberately not used because it races with the helper's fast exit and reports failure; the existence of response.json is the completion signal.
- run() invokes subprocess ["open", "-n", str(app), "--args", str(request), str(response)] with capture_output=True, check=True, timeout=timeout, and env=child_env() (output truncated at that point).

## Concepts
- helper IPC
- subprocess timeout handling
- atomic response file
- macOS open command
- environment configuration

## Files
- `/home/davec/.hermes/plugins/reminders-kanban/reminders_kanban/reminders/helper.py`
- `/home/davec/.hermes/plugins/reminders-kanban/reminders_kanban/reminders/helper_setup.py`
- `/home/davec/.hermes/plugins/reminders-kanban/reminders_kanban/links/setup.py`
- `/home/davec/.hermes/plugins/reminders-kanban/reminders_kanban/reminders/test_lists.py`

_Importance: 4 · Confidence: 1_
