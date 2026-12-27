---
type: FileRead
title: Quick command execution with credential sanitization in TUI gateway
description: Read lines 455-474 of methods_tools.py (offset 455, limit 20)
resource: agentmemory://observation/obs_mt34mln1_337eef31d098
tags: ["credential leakage prevention", "subprocess environment sanitization", "TUI gateway quick command execution", "Windows locale encoding handling", "fileread"]
timestamp: 2026-08-21T15:51:09.320475+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

The agent read a security-sensitive section of the TUI gateway where quick commands are executed. The code deliberately strips the subprocess environment of credentials before running user-defined shell commands with shell=True, and includes Windows-safe lossy UTF-8 decoding to avoid crashes on locale mismatches. This matters because the TUI server process holds all API keys in os.environ.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py, 2588 total lines, 101056 bytes
- Quick command execution path sanitizes environment via build_subprocess_env() before running shell commands
- Purpose: prevent API keys/credentials in os.environ from leaking into the TUI server subprocess
- Uses subprocess.run with shell=True, timeout=30, stdin=DEVNULL, capture_output=True
- UTF-8 decoding with errors="replace" for Windows locale-mismatch resilience (issue #53137)
- Windows-specific hide flags imported from hermes_cli._subprocess_compat
- Read was truncated; hint suggests offset=475 to continue

## Concepts
- credential leakage prevention
- subprocess environment sanitization
- TUI gateway quick command execution
- Windows locale encoding handling

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
