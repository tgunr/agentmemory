---
type: FileRead
title: Read run() helper function in reminders helper.py
description: lines 248-340 of reminders_kanban/reminders/helper.py
resource: agentmemory://observation/obs_mxu581xq_5471f15de0ba
tags: ["helper op execution via macOS app", "atomic request/response JSON pattern", "HelperError uncertain retry semantics", "reminders-kanban プラグイン", "fileread"]
timestamp: 2026-12-19T08:16:26.318981+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

Read the run() function which orchestrates helper operations by writing a request JSON, launching a macOS helper app via "open -n --args", and polling for an atomic response JSON. The function handles timeouts and launch failures with "uncertain" HelperError, requiring callers to reconcile before retrying. Temp folders are cleaned up unless the op is in KEEP_LATE.

## Facts
- Function run(op, timeout=60, **fields) executes helper ops via a macOS app
- Writes request.json to a temp folder, launches app with "open -n", waits for response.json
- Response file existence signals op completion; uses atomic write pattern
- Timeout or launch failure raises HelperError("uncertain, ..."); callers must reconcile before retrying
- KEEP_LATE ops preserve the temp folder on failure for debugging
- Returns body["result"] if ok, otherwise raises HelperError with error code/message/current
- Command ran in /home/davec/.hermes/plugins/reminders-kanban, duration 131ms, exit code 0

## Concepts
- helper op execution via macOS app
- atomic request/response JSON pattern
- HelperError uncertain retry semantics
- reminders-kanban プラグイン

## Files
- `/home/davec/.hermes/plugins/reminders-kanban/reminders_kanban/reminders/helper.py`

_Importance: 5 · Confidence: 1_
