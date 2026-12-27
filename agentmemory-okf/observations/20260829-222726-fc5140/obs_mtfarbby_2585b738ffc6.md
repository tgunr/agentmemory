---
type: Search
title: Search finds crash logging and error handling in tui_gateway server.py
description: Matches for exception/traceback patterns in server.py error handling code
resource: agentmemory://observation/obs_mtfarbby_2585b738ffc6
tags: ["error handling", "crash logging", "exception hook", "TUI gateway", "Python sys.excepthook", "search"]
timestamp: 2026-08-30T04:16:01.050605+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

A search for error-handling patterns in the TUI gateway server revealed comprehensive crash logging infrastructure. The server.py file defines _panic_hook and _thread_panic_hook that write formatted tracebacks to a crash log file and route stderr through the TUI as activity lines. Results were truncated at 230 total matches, indicating more patterns exist beyond the shown offset.

## Facts
- Path searched: /Users/davec/.hermes/hermes-agent/tui_gateway/server.py
- Pattern: "except Exception|internal error|traceback|def _dispatch|method_ctx|jsonrpc"
- Total count: 230 matches; results truncated
- _panic_hook (lines 75-101) writes unhandled exception tracebacks to tui_gateway_crash.log
- Crash log path: os.path.join(_hermes_home, "logs", "tui_gateway_crash.log")
- sys.excepthook is set to _panic_hook at line 101
- _thread_panic_hook (lines 104-120) handles threading.exceptions via threading.excepthook
- Stderr routes through TUI as a gateway.stderr Activity line; full stack remains in log file
- try/except Exception blocks swallow errors around prefetch_update_check (line 139)

## Concepts
- error handling
- crash logging
- exception hook
- TUI gateway
- Python sys.excepthook

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 5 · Confidence: 1_
