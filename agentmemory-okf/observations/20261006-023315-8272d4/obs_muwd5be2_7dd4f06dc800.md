---
type: FileRead
title: Read imgtagplus/cli.py CLI entry point module
description: Tool usage observation: post_tool_call hook for read_file on imgtagplus/cli.py
resource: agentmemory://observation/obs_muwd5be2_7dd4f06dc800
tags: ["CLI entry point", "server process management", "port configuration", "PID/state file persistence", "fileread"]
timestamp: 2026-10-06T07:34:40.865636+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 5
confidence: 1
---
# Summary

Read the imgtagplus CLI module which manages server lifecycle, port configuration, and process persistence. The module uses PID and state files in the temp directory keyed by user ID, defaults to port 5002 to avoid macOS AirPlay conflicts on port 5000, and includes health-check polling before reporting server readiness.

## Facts
- File defines CLI entry points for both interactive manager and headless tagging mode
- DEFAULT_SERVER_PORT = 5002 because port 5000 is taken by macOS AirPlay Receiver on modern macOS
- PID_FILE and STATE_FILE stored in temp directory with UID-specific suffix (imgtagplus_server_{uid}.pid/.json)
- Server config persistence functions: _normalize_server_config, _load_server_config, _save_server_config, _clear_server_config
- Process management helpers: _get_server_pid, _is_process_running, _is_imgtagplus_server_process (checks cmdline contains 'imgtagplus' and 'server.py')
- Port resolution order: IMGTAGPLUS_PORT environment variable, else DEFAULT_SERVER_PORT (5002)
- _wait_for_server_ready polls health endpoint with 20 attempts at 0.25s delay to confirm UI is answering requests
- Imports include argparse, json, os, signal, subprocess, sys, tempfile, time, urllib, pathlib, psutil

## Concepts
- CLI entry point
- server process management
- port configuration
- PID/state file persistence

## Files
- `imgtagplus/cli.py`

_Importance: 5 · Confidence: 1_
