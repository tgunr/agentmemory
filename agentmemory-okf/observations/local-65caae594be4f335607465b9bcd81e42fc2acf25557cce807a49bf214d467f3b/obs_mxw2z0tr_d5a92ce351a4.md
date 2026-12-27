---
type: CommandRun
title: Inspected test HTTP server and StateStore loader
description: Ran sed on tests/support.py and grep on opportunity_scanner/state.py in kanban workspace
resource: agentmemory://observation/obs_mxw2z0tr_d5a92ce351a4
tags: ["test HTTP server fixture", "StateStore JSON deserialization", "corrupt file quarantine", "commandrun"]
timestamp: 2026-12-20T16:48:58.095603+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 5
confidence: 1
---
# Summary

A terminal command inspected test utilities and the state persistence layer. The output shows a throwaway HTTP server context manager used in tests and the StateStore.load() method that deserializes JSON state with corrupt-file backup and graceful degradation to a fresh store.

## Facts
- Working directory: /home/davec/.hermes/kanban/workspaces/t_8742a3cd/base
- tests/support.py lines 30-90 define a serve() context manager running ThreadingHTTPServer on 127.0.0.1:0 with routes including /slow and /empty
- opportunity_scanner/state.py StateStore.load() classmethod signature: load(cls, path, *, window_days=30, clock=time.time) -> StateStore
- load() reads JSON state file, quarantines unreadable files to {name}.corrupt-{timestamp}, warns on non-mapping data, returns fresh store on missing file
- Tool call succeeded with status ok, duration 117ms

## Concepts
- test HTTP server fixture
- StateStore JSON deserialization
- corrupt file quarantine

## Files
- `tests/support.py`
- `opportunity_scanner/state.py`

_Importance: 5 · Confidence: 1_
