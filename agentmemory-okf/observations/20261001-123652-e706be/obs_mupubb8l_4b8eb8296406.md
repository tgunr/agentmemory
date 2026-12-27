---
type: FileRead
title: Read imgtagplus CLI server daemon management code
description: imgtagplus/cli.py lines 1-108
resource: agentmemory://observation/obs_mupubb8l_4b8eb8296406
tags: ["CLI entry points", "server daemon management", "PID file persistence", "health check polling", "fileread"]
timestamp: 2026-10-01T18:00:50.848782+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

Read the first ~108 lines of imgtagplus/cli.py, revealing the CLI's server daemon lifecycle management. The module persists server PID and config (ffsa flag, sandbox dir) in temp files keyed by UID, validates existing processes via psutil cmdline matching, and polls a health endpoint before reporting startup success. This is core infrastructure for the headless Web UI server mode.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py
- Module provides CLI entry points for interactive manager and headless tagging mode
- PID_FILE and STATE_FILE are stored in tempdir with uid-based suffix: imgtagplus_server_{uid}.pid and .json
- Functions include _get_server_pid, _load_server_config, _save_server_config, _clear_server_config, _is_process_running, _is_imgtagplus_server_process, _wait_for_server_ready, start_server_daemon
- start_server_daemon spawns a detached Web UI server process, persists PID, and reuses existing server if config matches
- _wait_for_server_ready polls a health endpoint with up to 20 attempts at 0.25s delay
- _is_imgtagplus_server_process verifies cmdline contains both "imgtagplus" and "server.py"
- Dependencies imported: argparse, json, os, signal, subprocess, sys, tempfile, time, urllib, pathlib.Path, psutil, imgtagplus.__version__

## Concepts
- CLI entry points
- server daemon management
- PID file persistence
- health check polling

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 4 · Confidence: 1_
