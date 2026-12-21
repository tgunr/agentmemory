---
type: CommandRun
title: Environment check: osascript, process tree, Neo.app, writable bin dirs
description: macOS diagnostics run before modifying agent tooling; all checks passed with exit code 0
resource: agentmemory://observation/obs_mt5jzdgb_822350afad18
tags: ["macOS environment diagnostics", "osascript / AppleScript automation", "process tree and daemon supervision", "PATH writability and local bin shims", "memory_pressure / memory headroom", "commandrun"]
timestamp: 2026-08-23T08:36:31.832612+00:00
source: agentmemory
session_id: 20260823_033321_4f95ae
importance: 4
confidence: 1
---
# Summary

A macOS environment audit confirmed that shell automation (osascript) works, that the agentmemory "iii" server is running as a daemon with its Node child process, and that Neo.app is installed. It also verified writable bin directories and healthy memory headroom, establishing the constraints and safe install locations for the next tooling changes.

## Facts
- osascript is reachable and functional (probe returned "osascript_ok"), so AppleScript/JXA automation is available.
- Process 1301 is the long-running "iii" agentmemory server launched as `/Users/davec/.local/bin/iii --config /Users/davec/MCP_Local/agentmemory/iii-config.yaml` with PPID 1 (daemonized/supervised); its child PID 1841 is `node dist/index.mjs`.
- `/Applications/Neo.app` exists and its Info.plist CFBundleName is "Neo".
- Both `/Users/davec/.local/bin` and `/usr/local/bin` are writable, so CLI installs/shims can be placed there.
- PATH is heavily duplicated and includes pyenv shims, bun, cargo, nvm node v20.19.1, homebrew, conda/miniconda, dotnet, go, Hermes/ACLI/LM Studio bin dirs, plus the system cryptex bootstrap dirs.
- Memory pressure is acceptable: system-wide memory free 81%, Pageouts 198813.

## Concepts
- macOS environment diagnostics
- osascript / AppleScript automation
- process tree and daemon supervision
- PATH writability and local bin shims
- memory_pressure / memory headroom

## Files
- `/Applications/Neo.app`
- `/Users/davec/MCP_Local/agentmemory/iii-config.yaml`
- `/Users/davec/.local/bin`
- `/usr/local/bin`

_Importance: 4 · Confidence: 1_
