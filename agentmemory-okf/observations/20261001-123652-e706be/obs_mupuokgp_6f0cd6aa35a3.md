---
type: file_edit
title: Simplify restart_server_daemon signature, remove config handling
description: Patch applied to imgtagplus/cli.py
resource: agentmemory://observation/obs_mupuokgp_6f0cd6aa35a3
tags: ["function signature simplification", "server daemon restart", "parameter removal", "Pyright type checking", "file_edit"]
timestamp: 2026-10-01T18:11:09.334765+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

A patch simplified restart_server_daemon by dropping its ffsa and sandbox_dir parameters and the associated server config load/save logic, and removed _clear_server_config from stop_server_daemon. start_server_daemon is now called without arguments. Although lint passes, Pyright reports call-site errors indicating other code still passes ffsa/sandbox_dir to start_server_daemon.

## Facts
- Removed _clear_server_config() call from stop_server_daemon()
- Changed restart_server_daemon(ffsa: bool | None = None, sandbox_dir: str | None = None) to restart_server_daemon() -> None
- Removed _load_server_config/_normalize_server_config logic and ffsa/sandbox_dir arguments from the start_server_daemon() call
- Lint status: ok
- Pyright errors at cli.py:397:13 and cli.py:398:13 report "No parameter named ffsa" and "No parameter named sandbox_dir" (reportCallIssue)

## Concepts
- function signature simplification
- server daemon restart
- parameter removal
- Pyright type checking

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 5 · Confidence: 1_
