---
type: CommandRun
title: cua-driver version and process status check
description: Terminal command verifying CLI version, daemon PID, and cache directory
resource: agentmemory://observation/obs_mwjfyxc3_dc92103ad404
tags: ["CLI version check", "daemon process monitoring", "Unix socket IPC", "macOS application cache", "commandrun"]
timestamp: 2026-11-16T15:52:05.902732+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 2
confidence: 1
---
# Summary

Ran a terminal command to check the installed cua-driver version, verify the daemon process is alive via its PID file, and list the cache directory contents. Version 0.28.2 is installed, the serve process (PID 10263) is active, and a Unix socket is present for inter-process communication.

## Facts
- cua-driver version is 0.28.2
- Daemon PID 10263 is running, elapsed time 04:03, command: /Applications/CuaDriver.app/Contents/MacOS/cua-driver serve
- PID file at ~/Library/Caches/cua-driver/cua-driver.pid contains 10263
- Unix socket exists at ~/Library/Caches/cua-driver/cua-driver.sock

## Concepts
- CLI version check
- daemon process monitoring
- Unix socket IPC
- macOS application cache

## Files
- `~/Library/Caches/cua-driver/cua-driver.pid`
- `~/Library/Caches/cua-driver/cua-driver.sock`
- `/Applications/CuaDriver.app/Contents/MacOS/cua-driver`

_Importance: 2 · Confidence: 1_
