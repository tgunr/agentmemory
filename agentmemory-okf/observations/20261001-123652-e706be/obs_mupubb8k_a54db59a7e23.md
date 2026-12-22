---
type: FileRead
title: ImgTagPlus CLI server daemon lifecycle
description: Read cli.py lines 131-260 covering background Web UI server start, stop, restart, and interactive menu.
resource: agentmemory://observation/obs_mupubb8k_a54db59a7e23
tags: ["Python daemon lifecycle management", "subprocess.Popen", "PID file management", "HTTP health check", "CLI menu", "file access modes", "ImgTagPlus", "fileread"]
timestamp: 2026-10-01T18:00:50.847986+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

The observed CLI code implements managed background Web UI server lifecycle for ImgTagPlus. It starts a detached subprocess, records its PID and configuration, waits for a health endpoint, and safely stops or restarts only when the PID belongs to the server. This supports menu-driven startup with either sandbox or full file access and headless tagging.

## Facts
- start_server_daemon launches the server with sys.executable and the server script, passes env, suppresses stdout/stderr with subprocess.DEVNULL, and uses start_new_session=True to detach from the terminal.
- After Popen it writes the PID to PID_FILE immediately so later stop/restart commands can recover the process across shells, then saves server config via _save_server_config(ffsa=ffsa, sandbox_dir=sandbox_dir).
- Startup waits for http://127.0.0.1:5000/health through _wait_for_server_ready; success prints the server URL and PID, while failure prints that the process started but health did not become ready in time.
- stop_server_daemon reads the PID and checks whether it is running and whether it is an ImgTagPlus server process; it refuses to stop a non-matching or missing server and cleans up PID/config state.
- For a valid server it sends SIGTERM, sleeps 1 second, sends SIGKILL if the process is still running, then unlinks PID_FILE and clears the saved server config.
- restart_server_daemon loads saved config or normalized defaults, resolves ffsa and sandbox_dir, stops the daemon, sleeps 1 second, then starts it with the resolved settings.
- print_menu shows Running/Stopped status with ANSI colors, URL http://127.0.0.1:5000, Full File Access vs Sandbox Access mode, and optional sandbox directory; menu options include start sandbox, start full file access, stop, restart, run headless tagging prompt, and exit.

## Concepts
- Python daemon lifecycle management
- subprocess.Popen
- PID file management
- HTTP health check
- CLI menu
- file access modes
- ImgTagPlus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 3 · Confidence: 1_
