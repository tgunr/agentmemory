---
type: FileRead
title: Read CUA backend driver file lines 60-119
description: /Users/davec/.hermes/hermes-agent/tools/computer_use/cua_backend_driver.py
resource: agentmemory://observation/obs_mwjg2ulu_6712d1a4334b
tags: ["CUA driver backend", "WSL DrvFS path translation", "MCP stdio server invocation", "driver manifest discovery", "fileread"]
timestamp: 2026-11-16T15:55:09.038369+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 3
confidence: 1
---
# Summary

Read the middle section of cua_backend_driver.py covering WSL Windows-to-POSIX path translation, CUA driver command resolution from PM or installed package, and MCP stdio server invocation. The code dynamically discovers MCP invocation via the driver manifest rather than hardcoding ["mcp"], with a safe fallback to avoid refusing startup over a failed discovery hop.

## Facts
- File has 180 total lines and 9939 bytes; read lines 60-119 (offset 60, limit 60), truncated
- Functions read: _wsl_windows_path_to_posix, resolve_cua_driver_cmd, cua_driver_binary_available, cua_driver_install_hint, _mcp_args_with_overlay_flag, _cua_driver_supports_no_overlay, _resolve_mcp_invocation
- _wsl_windows_path_to_posix translates Windows absolute paths (C:\...) to WSL DrvFS form (/mnt/c/...) when Hermes runs in WSL; non-Windows/non-WSL paths return unchanged
- resolve_cua_driver_cmd reads PM's selected binary or installed cua-driver package without installing; never replaces an explicit override
- _cua_driver_supports_no_overlay probes driver --help once via functools.lru_cache(maxsize=1) to check for --no-overlay support
- _resolve_mcp_invocation queries the driver manifest (cua-driver manifest) for mcp_invocation command and args, falling back to (driver_cmd, ["mcp"]) on discovery failure or older drivers
- References Hermes issue #47072 and trycua/cua#1961 for manifest-based MCP invocation discovery

## Concepts
- CUA driver backend
- WSL DrvFS path translation
- MCP stdio server invocation
- driver manifest discovery

## Files
- `/Users/davec/.hermes/hermes-agent/tools/computer_use/cua_backend_driver.py`

_Importance: 3 · Confidence: 1_
